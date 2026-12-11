# Plan: casos de contenido y exportador de la instantánea firmada

Spec: `portafolio@feature/backend-redes-spec:docs/superpowers/specs/2026-11-29-backend-contenido-y-redes-design.md`,
secciones 6.2, 6.3 y 7. Este plan cubre **solo el lado del backend** y **solo los casos**: el modelo `Caso`, su
pantalla en el panel y el exportador que escribe la instantánea que ya sabe leer el sitio
(`portafolio@feature/contenido-instantanea`, 822a6ee). Rama: `feature/contenido-exportador` (base `develop`, 6ea8958).

## Diagnóstico

- El proyecto es la base del scaffold sin dominio propio: `app/Models/` solo tiene `User`, `Persona`, onboarding y
  los modelos de la API headless. No hay modelo de contenido ni helper de campos bilingües.
- La API headless (`config/headless.php:21`, `HEFESTO_HEADLESS_API_ENABLED`) no se usa: el sitio no habla con el
  backend. Este plan no la toca ni registra `Caso` en `headless.allowed_resources` (`config/headless.php:51`).
- `ext-sodium` está en la imagen (firma Ed25519 sin dependencias nuevas). `composer.json` no cambia.
- Patrón de Resource a seguir: plano, `app/Filament/Resources/OnboardingTourResource.php` (`form(Schema)` :47,
  `table(Table)` :82, `getPages()` :122, páginas en `<Resource>/Pages/`).
- Reglas que la suite impone a lo nuevo: Resource con Policy descubrible (`tests/Feature/ArquitecturaDelPanelTest.php:84`),
  toda policy niega sin permiso y concede con él (`tests/Feature/PoliciesCubrenTodoTest.php`, lee los permisos del
  código con `can('…')`), migraciones sin SQL crudo (`tests/Feature/MigracionesPortablesTest.php:151`), modelo nuevo
  con factory (`CLAUDE.md:189`), barreras de negocio en eventos del modelo y no en la policy (`.ai/rules/policies.md:9-22`).
- Leer antes de editar: `.ai/rules/index.md` y las reglas que apliquen (`policies.md`, `tests.md`, `configuracion.md`,
  `octane.md`).

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: El exportador es una función de un solo paso (consultar, serializar, firmar, escribir)
con un único formato y un único destino configurable por el disco de Laravel, que ya es la abstracción de
almacenamiento. Un Strategy o un Builder serían una capa sin segunda variante que la justifique
(https://refactoring.guru/es/design-patterns/strategy: «úsalo cuando tengas muchas clases similares que solo se
diferencian en cómo ejecutan cierto comportamiento»; aquí hay una).

## Contrato de la instantánea (versión 1) — no se cambia

Un directorio `instantaneas/<AAAAMMDD-HHMMSS>-<12 primeros hex del sha256 de contenido.json>/` con:

- `contenido.json`:
  `{"esquema":1,"generado_en":"<UTC AAAA-MM-DDTHH:MM:SSZ>","casos":[…],"medios":[]}`; cada caso:
  `{"slug","categoria","criticidad","titulo":{"es","en"},"resumen":{"es","en"},"cuerpo":{"es","en"},"stack":[…],"publicado_en":"AAAA-MM-DD"}`.
- `manifiesto.json`:
  `{"esquema":1,"generado_en":"<igual>","archivos":{"contenido.json":"<sha256 hex minúsculas>"},"conteo":{"casos":<n>}}`.
- `manifiesto.sig`: firma Ed25519 de los **bytes exactos** de `manifiesto.json`, en base64, una sola línea terminada
  en `\n`.

Y en `instantaneas/`: `actual.json` = `{"esquema":1,"instantanea":"<nombre del directorio>","generado_en":"<igual>"}`
y `actual.sig` (misma forma de firma, sobre los bytes de `actual.json`).

Reglas: `slug` cumple `^[a-z0-9]+(-[a-z0-9]+)*$`; `criticidad` ∈ `low|medium|high|critical`; un campo bilingüe es
un objeto con `es` y `en`, cada uno cadena no vacía o `null`; `titulo` y `cuerpo` tienen al menos un idioma no nulo;
`resumen` puede tener ambos nulos. JSON con `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES`. Los casos van
ordenados por `publicado_en` descendente y luego `slug` ascendente. Solo entran casos en estado `publicado`.

## Tarea 1 — Modelo `Caso`

**Archivos:** `database/migrations/<fecha>_create_casos_table.php`, `app/Models/Caso.php`,
`app/Support/Contenido/EstadoDeContenido.php`, `app/Support/Contenido/Criticidad.php`, `database/factories/CasoFactory.php`,
`tests/Feature/Contenido/CasoTest.php`.

- Tabla `casos`: `id`, `slug` (string, único), `categoria` (string), `criticidad` (string), `titulo` (json),
  `resumen` (json, nullable), `cuerpo` (json), `stack` (json), `estado` (string, por omisión `borrador`, con índice),
  `publicado_en` (date, nullable), timestamps. Sin SQL crudo.
- `App\Support\Contenido\EstadoDeContenido`: `Borrador='borrador'`, `Publicado='publicado'`, `Archivado='archivado'`.
  `App\Support\Contenido\Criticidad`: `Low='low'`, `Medium='medium'`, `High='high'`, `Critical='critical'`.
- `Caso`: casts (`titulo`, `resumen`, `cuerpo`, `stack` → array; `estado` y `criticidad` → enum; `publicado_en` → date),
  `scopePublicados`. En el evento `saving`:
  1. normaliza cada campo bilingüe a exactamente las claves `es` y `en`, con `trim` y cadena vacía → `null`
     (`resumen` nulo → `{es:null,en:null}`);
  2. lanza `DomainException` si el `slug` no cumple el patrón;
  3. si `estado` es `publicado`: lanza `DomainException` si falta `publicado_en` o si no hay ningún idioma con
     `titulo` y `cuerpo` ambos no nulos.
- `CasoFactory`: por omisión un borrador válido con ambos idiomas; estado `publicado()` (fija `estado` y
  `publicado_en`).

Tests de aceptación (`tests/Feature/Contenido/CasoTest.php`, tal cual):

```php
<?php

use App\Support\Contenido\EstadoDeContenido;
use App\Models\Caso;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('normaliza los campos bilingües a es/en y vacío a null', function () {
    $caso = Caso::factory()->create([
        'titulo' => ['es' => '  Título  ', 'en' => ''],
        'resumen' => null,
        'cuerpo' => ['es' => 'Texto'],
    ]);

    expect($caso->fresh()->titulo)->toBe(['es' => 'Título', 'en' => null])
        ->and($caso->fresh()->resumen)->toBe(['es' => null, 'en' => null])
        ->and($caso->fresh()->cuerpo)->toBe(['es' => 'Texto', 'en' => null]);
});

it('rechaza un slug que no sirve de ruta', function (string $slug) {
    expect(fn () => Caso::factory()->create(['slug' => $slug]))->toThrow(DomainException::class);
})->with(['Con-Mayúscula', 'con espacio', '-guion-inicial', 'doble--guion', '../escape']);

it('no deja publicar sin fecha', function () {
    expect(fn () => Caso::factory()->create([
        'estado' => EstadoDeContenido::Publicado,
        'publicado_en' => null,
    ]))->toThrow(DomainException::class);
});

it('no deja publicar sin un idioma completo', function () {
    expect(fn () => Caso::factory()->publicado()->create([
        'titulo' => ['es' => 'Solo título', 'en' => null],
        'cuerpo' => ['es' => null, 'en' => 'Only body'],
    ]))->toThrow(DomainException::class);
});

it('deja guardar un borrador incompleto', function () {
    $caso = Caso::factory()->create([
        'titulo' => ['es' => 'Idea', 'en' => null],
        'cuerpo' => ['es' => null, 'en' => null],
    ]);

    expect($caso->estado)->toBe(EstadoDeContenido::Borrador);
});

it('el scope publicados deja fuera borradores y archivados', function () {
    Caso::factory()->publicado()->create(['slug' => 'visible']);
    Caso::factory()->create(['slug' => 'borrador']);
    Caso::factory()->publicado()->create(['slug' => 'archivado'])
        ->update(['estado' => EstadoDeContenido::Archivado]);

    expect(Caso::publicados()->pluck('slug')->all())->toBe(['visible']);
});
```

Verificación (rojo antes del código, verde después):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido/CasoTest.php`
→ 10 tests pasan (5 del conjunto de slugs + 5).

## Tarea 2 — Firma y exportador

**Archivos:** `config/contenido.php`, `.env.example`, `app/Services/Contenido/FirmanteEd25519.php`,
`app/Services/Contenido/ExportadorDeInstantanea.php`, `app/Console/Commands/ContenidoGenerarClave.php`,
`app/Console/Commands/ContenidoExportar.php`, `tests/Feature/Contenido/FirmanteEd25519Test.php`,
`tests/Feature/Contenido/ExportadorDeInstantaneaTest.php`.

- `config/contenido.php`: `clave_privada_archivo` (`CONTENIDO_CLAVE_PRIVADA_ARCHIVO`, por omisión
  `storage_path('app/private/claves/contenido-ed25519.key')`), `disco` (`CONTENIDO_DISCO`, por omisión `local`),
  `prefijo` (`instantaneas`), `conservar` (`CONTENIDO_CONSERVAR`, por omisión 30). Documentar las tres variables en
  `.env.example` sin valores secretos.
- `FirmanteEd25519` (constructor con la ruta del archivo de clave):
  - el archivo contiene la clave secreta de sodium (64 bytes) en base64; si falta, está vacío, no decodifica o no
    mide 64 bytes → `RuntimeException` cuyo mensaje **no** incluye el contenido del archivo;
  - `firmar(string $bytes): string` → firma separada en base64;
  - `clavePublicaPem(): string` → PEM SPKI (`-----BEGIN PUBLIC KEY-----`, base64 de los 12 bytes
    `302a300506032b6570032100` seguidos de los 32 de la clave pública, `-----END PUBLIC KEY-----`, con `\n` final).
- `contenido:generar-clave`: crea el archivo de clave con permisos `0600` (y su carpeta `0700`), imprime **solo** la
  clave pública en PEM, y falla sin tocar nada si el archivo ya existe (sin opción de forzar).
- `ExportadorDeInstantanea::exportar(): string` → escribe la instantánea en el disco configurado según el contrato y
  devuelve el nombre del directorio. Parte de una **lista cerrada** en una constante de la clase
  (`RECURSOS = ['casos' => Caso::class]`); nada fuera de ella entra. Después de escribir, borra las instantáneas más
  antiguas hasta dejar `conservar` (nunca la vigente). Los `.json` se escriben antes que `actual.json`, que va al final.
- `contenido:exportar`: llama al exportador e imprime el nombre del directorio; falla (código ≠ 0) con un mensaje
  claro si no hay clave.
- La clave privada nunca se registra en logs, salida de comandos ni mensajes de excepción.

Tests de aceptación (`tests/Feature/Contenido/FirmanteEd25519Test.php`, tal cual):

```php
<?php

use App\Services\Contenido\FirmanteEd25519;

function claveDePrueba(): array
{
    $par = sodium_crypto_sign_keypair();
    $ruta = tempnam(sys_get_temp_dir(), 'clave');
    file_put_contents($ruta, base64_encode(sodium_crypto_sign_secretkey($par)));

    return [$ruta, sodium_crypto_sign_publickey($par)];
}

it('firma de forma verificable con la clave pública', function () {
    [$ruta, $publica] = claveDePrueba();

    $firma = (new FirmanteEd25519($ruta))->firmar('bytes exactos');

    expect(sodium_crypto_sign_verify_detached(base64_decode($firma, true), 'bytes exactos', $publica))->toBeTrue();
});

it('entrega la clave pública como PEM SPKI de Ed25519', function () {
    [$ruta, $publica] = claveDePrueba();

    $pem = (new FirmanteEd25519($ruta))->clavePublicaPem();

    expect($pem)->toStartWith("-----BEGIN PUBLIC KEY-----\n")->toEndWith("-----END PUBLIC KEY-----\n");
    $der = base64_decode(preg_replace('/-----[A-Z ]+-----|\s/', '', $pem), true);
    expect(bin2hex($der))->toBe('302a300506032b6570032100'.bin2hex($publica));
});

it('falla sin revelar el contenido cuando la clave no sirve', function () {
    $ruta = tempnam(sys_get_temp_dir(), 'clave');
    file_put_contents($ruta, 'c2VjcmV0by1tYWwtZm9ybWFkbw==');

    expect(fn () => (new FirmanteEd25519($ruta))->firmar('x'))
        ->toThrow(function (RuntimeException $e) {
            expect($e->getMessage())->not->toContain('c2VjcmV0by1tYWwtZm9ybWFkbw');
        });
});

it('falla cuando el archivo de clave no existe', function () {
    expect(fn () => (new FirmanteEd25519('/no/existe.key'))->firmar('x'))->toThrow(RuntimeException::class);
});
```

Tests de aceptación (`tests/Feature/Contenido/ExportadorDeInstantaneaTest.php`, tal cual):

```php
<?php

use App\Support\Contenido\EstadoDeContenido;
use App\Models\Caso;
use App\Models\User;
use App\Services\Contenido\ExportadorDeInstantanea;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

beforeEach(function () {
    $par = sodium_crypto_sign_keypair();
    $this->publica = sodium_crypto_sign_publickey($par);
    $ruta = tempnam(sys_get_temp_dir(), 'clave');
    file_put_contents($ruta, base64_encode(sodium_crypto_sign_secretkey($par)));

    config(['contenido.clave_privada_archivo' => $ruta, 'contenido.disco' => 'local', 'contenido.conservar' => 30]);
    Storage::fake('local');
    $this->travelTo('2026-11-29 12:00:00');
});

function leerJson(string $ruta): array
{
    return json_decode(Storage::disk('local')->get($ruta), true, flags: JSON_THROW_ON_ERROR);
}

it('escribe la instantánea con el contrato versión 1', function () {
    Caso::factory()->publicado()->create([
        'slug' => 'caso-demo',
        'categoria' => 'Architecture',
        'criticidad' => 'high',
        'titulo' => ['es' => 'Título', 'en' => 'Title'],
        'resumen' => ['es' => 'Resumen', 'en' => null],
        'cuerpo' => ['es' => "## Contexto\n\nTexto con ñ y /barra.", 'en' => "## Context\n\nText."],
        'stack' => ['Laravel', 'Astro'],
        'publicado_en' => '2026-11-20',
    ]);

    $dir = app(ExportadorDeInstantanea::class)->exportar();

    expect($dir)->toMatch('/^20261129-120000-[0-9a-f]{12}$/');

    $bytes = Storage::disk('local')->get("instantaneas/$dir/contenido.json");
    expect($bytes)->toContain('ñ y /barra');
    expect(str_starts_with($dir, '20261129-120000-'.substr(hash('sha256', $bytes), 0, 12)))->toBeTrue();

    expect(json_decode($bytes, true))->toBe([
        'esquema' => 1,
        'generado_en' => '2026-11-29T12:00:00Z',
        'casos' => [[
            'slug' => 'caso-demo',
            'categoria' => 'Architecture',
            'criticidad' => 'high',
            'titulo' => ['es' => 'Título', 'en' => 'Title'],
            'resumen' => ['es' => 'Resumen', 'en' => null],
            'cuerpo' => ['es' => "## Contexto\n\nTexto con ñ y /barra.", 'en' => "## Context\n\nText."],
            'stack' => ['Laravel', 'Astro'],
            'publicado_en' => '2026-11-20',
        ]],
        'medios' => [],
    ]);

    expect(leerJson("instantaneas/$dir/manifiesto.json"))->toBe([
        'esquema' => 1,
        'generado_en' => '2026-11-29T12:00:00Z',
        'archivos' => ['contenido.json' => hash('sha256', $bytes)],
        'conteo' => ['casos' => 1],
    ]);
});

it('firma los bytes exactos del manifiesto y del puntero', function () {
    Caso::factory()->publicado()->create();

    $dir = app(ExportadorDeInstantanea::class)->exportar();
    $disco = Storage::disk('local');

    foreach (["instantaneas/$dir/manifiesto", 'instantaneas/actual'] as $base) {
        $firma = $disco->get("$base.sig");
        expect($firma)->toEndWith("\n")->and(substr_count($firma, "\n"))->toBe(1);
        expect(sodium_crypto_sign_verify_detached(
            base64_decode(trim($firma), true),
            $disco->get("$base.json"),
            $this->publica,
        ))->toBeTrue();
    }

    expect(leerJson('instantaneas/actual.json'))->toBe([
        'esquema' => 1,
        'instantanea' => $dir,
        'generado_en' => '2026-11-29T12:00:00Z',
    ]);
});

it('solo exporta lo publicado, ordenado por fecha y slug', function () {
    Caso::factory()->publicado()->create(['slug' => 'b-viejo', 'publicado_en' => '2026-01-01']);
    Caso::factory()->publicado()->create(['slug' => 'z-nuevo', 'publicado_en' => '2026-06-01']);
    Caso::factory()->publicado()->create(['slug' => 'a-nuevo', 'publicado_en' => '2026-06-01']);
    Caso::factory()->create(['slug' => 'borrador']);
    Caso::factory()->publicado()->create(['slug' => 'archivado'])
        ->update(['estado' => EstadoDeContenido::Archivado]);

    $dir = app(ExportadorDeInstantanea::class)->exportar();

    expect(array_column(leerJson("instantaneas/$dir/contenido.json")['casos'], 'slug'))
        ->toBe(['a-nuevo', 'z-nuevo', 'b-viejo']);
});

it('parte de una lista cerrada: nada de usuarios ni tokens llega a la instantánea', function () {
    User::factory()->create(['email' => 'filtrado@ejemplo.cl', 'name' => 'Nombre Filtrado']);
    Caso::factory()->publicado()->create();

    $dir = app(ExportadorDeInstantanea::class)->exportar();

    expect(ExportadorDeInstantanea::RECURSOS)->toBe(['casos' => Caso::class]);
    foreach (Storage::disk('local')->allFiles('instantaneas') as $archivo) {
        expect(Storage::disk('local')->get($archivo))
            ->not->toContain('filtrado@ejemplo.cl')
            ->not->toContain('Nombre Filtrado');
    }
    expect(array_keys(leerJson("instantaneas/$dir/contenido.json")))
        ->toBe(['esquema', 'generado_en', 'casos', 'medios']);
});

it('conserva solo las últimas instantáneas y nunca borra la vigente', function () {
    config(['contenido.conservar' => 2]);
    $exportador = app(ExportadorDeInstantanea::class);

    $caso = Caso::factory()->publicado()->create(['slug' => 'uno']);
    $primera = $exportador->exportar();
    $this->travel(1)->minutes();
    $caso->update(['categoria' => 'Otra']);
    $segunda = $exportador->exportar();
    $this->travel(1)->minutes();
    $caso->update(['categoria' => 'Otra más']);
    $tercera = $exportador->exportar();

    $dirs = array_map('basename', Storage::disk('local')->directories('instantaneas'));
    sort($dirs);

    expect($dirs)->toBe([$segunda, $tercera])
        ->and(leerJson('instantaneas/actual.json')['instantanea'])->toBe($tercera)
        ->and($dirs)->not->toContain($primera);
});

it('el comando exporta e informa el directorio', function () {
    Caso::factory()->publicado()->create();

    $this->artisan('contenido:exportar')->assertSuccessful();

    expect(Storage::disk('local')->exists('instantaneas/actual.json'))->toBeTrue();
});

it('el comando falla con mensaje claro si no hay clave', function () {
    config(['contenido.clave_privada_archivo' => '/no/existe.key']);

    $this->artisan('contenido:exportar')->assertFailed();

    expect(Storage::disk('local')->exists('instantaneas/actual.json'))->toBeFalse();
});

it('generar-clave crea el archivo con 0600, imprime solo la pública y no pisa una existente', function () {
    $ruta = sys_get_temp_dir().'/claves-'.bin2hex(random_bytes(4)).'/contenido.key';
    config(['contenido.clave_privada_archivo' => $ruta]);

    $this->artisan('contenido:generar-clave')
        ->expectsOutputToContain('-----BEGIN PUBLIC KEY-----')
        ->assertSuccessful();

    expect(substr(sprintf('%o', fileperms($ruta)), -4))->toBe('0600');
    $secreta = file_get_contents($ruta);

    $this->artisan('contenido:generar-clave')->assertFailed();
    expect(file_get_contents($ruta))->toBe($secreta);
});
```

Verificación:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido`
→ todos pasan (rojo registrado antes de escribir el código).

## Tarea 3 — Pantalla de casos en el panel

**Archivos:** `app/Filament/Resources/CasoResource.php` y `CasoResource/Pages/{ListCasos,CreateCaso,EditCaso}.php`,
`app/Policies/CasoPolicy.php`, lo que Shield y `RolesSeeder` necesiten para los permisos,
`tests/Feature/Contenido/CasoResourceTest.php`.

- Resource plano como `OnboardingTourResource`, grupo de navegación `Contenido`, etiqueta `Casos`. Usar los
  componentes de Filament y los de `hefesto/laravel-ui` que ya usa el panel; nada de estilos propios.
- Formulario: `slug`, `categoria`, `criticidad` (select del enum), `stack` (TagsInput), `estado` (select del enum),
  `publicado_en`, y por cada idioma (pestañas «Español» / «English») `titulo`, `resumen` (textarea) y `cuerpo`
  (MarkdownEditor **sin** subida de archivos). Todo campo con etiqueta; los errores de `DomainException` del modelo
  se muestran como error de validación en texto, no como excepción 500.
- Tabla: título en español (o inglés si falta), categoría, estado como insignia con texto, `publicado_en`; filtro
  por estado; orden por omisión `publicado_en` descendente.
- `CasoPolicy` con permisos de Shield (`view_any_caso`, `view_caso`, `create_caso`, `update_caso`, `delete_caso`,
  `delete_any_caso`), siguiendo `app/Policies/UserPolicy.php`. `administrator` los recibe por el camino normal de
  `RolesSeeder` (no va en `SOLO_SUPER_ADMIN`).
- `Caso` **no** se añade a `headless.allowed_resources`.

Tests de aceptación (`tests/Feature/Contenido/CasoResourceTest.php`, tal cual):

```php
<?php

use App\Support\Contenido\EstadoDeContenido;
use App\Filament\Resources\CasoResource;
use App\Filament\Resources\CasoResource\Pages\CreateCaso;
use App\Filament\Resources\CasoResource\Pages\ListCasos;
use App\Models\Caso;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;

uses(RefreshDatabase::class);

function usuarioCon(array $permisos): User
{
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', ...$permisos] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }
    session(['auth.two_factor_verified' => true]);

    return $usuario;
}

it('sin permiso no entra a la lista ni la ve en el menú', function () {
    $this->actingAs(usuarioCon([]));

    $this->get(CasoResource::getUrl('index'))->assertForbidden();
    expect(CasoResource::canViewAny())->toBeFalse();
});

it('con permiso ve la lista con los casos', function () {
    $this->actingAs(usuarioCon(['view_any_caso']));
    $caso = Caso::factory()->create(['titulo' => ['es' => 'Caso visible', 'en' => null]]);

    $this->get(CasoResource::getUrl('index'))->assertOk();
    Livewire::test(ListCasos::class)->assertCanSeeTableRecords([$caso])->assertSee('Caso visible');
});

it('crea un caso bilingüe desde el formulario', function () {
    $this->actingAs(usuarioCon(['view_any_caso', 'create_caso']));

    Livewire::test(CreateCaso::class)
        ->fillForm([
            'slug' => 'caso-nuevo',
            'categoria' => 'Architecture',
            'criticidad' => 'high',
            'stack' => ['Laravel'],
            'estado' => 'borrador',
            'titulo' => ['es' => 'Título', 'en' => 'Title'],
            'resumen' => ['es' => 'Resumen', 'en' => null],
            'cuerpo' => ['es' => 'Texto', 'en' => 'Text'],
        ])
        ->call('create')
        ->assertHasNoFormErrors();

    $caso = Caso::where('slug', 'caso-nuevo')->firstOrFail();
    expect($caso->titulo)->toBe(['es' => 'Título', 'en' => 'Title'])
        ->and($caso->estado)->toBe(EstadoDeContenido::Borrador);
});

it('publicar sin fecha es un error de formulario, no un 500', function () {
    $this->actingAs(usuarioCon(['view_any_caso', 'create_caso']));

    Livewire::test(CreateCaso::class)
        ->fillForm([
            'slug' => 'sin-fecha',
            'categoria' => 'Architecture',
            'criticidad' => 'low',
            'estado' => 'publicado',
            'publicado_en' => null,
            'titulo' => ['es' => 'Título', 'en' => null],
            'cuerpo' => ['es' => 'Texto', 'en' => null],
        ])
        ->call('create')
        ->assertHasFormErrors(['publicado_en']);

    expect(Caso::where('slug', 'sin-fecha')->exists())->toBeFalse();
});

it('no publica casos por la API headless', function () {
    expect(config('headless.allowed_resources'))->not->toContain('casos');
});
```

Si el helper `usuarioCon` choca con el modo en que la suite autoriza el panel (ver
`tests/Feature/AccesoPanelesTest.php:12-47`), se ajusta **solo el helper** y se anota en el reporte; las aserciones
no cambian.

Verificación:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido/CasoResourceTest.php`
→ 5 tests pasan.

## Tarea final — Verificación completa

Registrar cada una con `verificar.sh contenido-exportador final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde (incluye `ArquitecturaDelPanelTest`, `PoliciesCubrenTodoTest`,
   `NingunPermisoHuerfanoTest`, `MigracionesPortablesTest`).
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgos altos.
5. `git grep -nE 'BEGIN (OPENSSH |EC |RSA )?PRIVATE KEY' -- . ':!.superpowers'; test $? -eq 1` → ninguna clave en el repo.

## Reglas para el constructor

- Un commit por tarea, en español, sin atribución a IA: `git commit --only -m "…" -- <rutas>`. Sin push ni PR.
- No leer ni modificar `.env` ni `auth.json`. No añadir dependencias (`composer.json` y `package.json` no cambian).
- Lo pesado por `~/bin/carga-segura`, **sin** `CARGA_MAX_TRABAJOS` ni ninguna variable `CARGA_*`.
- No modificar los tests de este plan (salvo el helper indicado en la Tarea 3), ni los tests existentes, ni la skill.
- Si un test del plan contradice el contrato o el framework, no inventar: dejarlo en
  `.superpowers/minimax/contenido-exportador/reporte.md` con la evidencia.
- No levantar, recrear ni borrar contenedores o volúmenes; los contenedores ya están arriba.

## Fuera de alcance

- Subida a R2, `publicar-sitio.yml`, retiro de `deploy.yml`, disparo automático al cambiar contenido y compuerta
  contra instantáneas antiguas (plan siguiente).
- `Medio`, `Proyecto`, `Entrada`, CV e `Hito`; migración de los casos `.md` actuales.
- TOTP y perímetro de Tailscale (plan propio).
- Rechazo de slugs duplicados en el lector del sitio (la base ya lo impide con el índice único).
- Cualquier cambio en el repo `portafolio`.

PLAN_LISTO
