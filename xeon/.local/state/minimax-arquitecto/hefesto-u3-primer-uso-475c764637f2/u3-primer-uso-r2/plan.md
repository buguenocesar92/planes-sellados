# Plan u3-primer-uso-r2 — «Configura tu sistema», Datos del negocio y tours por rol

Repo `hefesto-scaffold` (Hefesto) · worktree `~/ai-worktrees/hefesto-u3-primer-uso` · rama `feature/u3-primer-uso`
(desde `origin/develop` @ `a62d497`). Spec: `docs/superpowers/specs/2026-11-29-u3-primer-uso-design.md` (léela entera:
la sección «Superficies (decisión 29-nov)» manda sobre cualquier duda de dónde va la lógica).

## Por qué este carril repite el plan de `u3-primer-uso`

El carril `u3-primer-uso` llegó a la revisión 6 con el código aprobado (revisiones 4 y 5) y un único
ítem abierto: la evidencia final era del 30-nov, anterior a los últimos commits. Al repetir esa
verificación sobre el árbol actual, la **compuerta de entrega** (`comprobar-entrega.sh`) rechazó la
entrega por una marca escrita a mano el 30-nov (`### VERIFICAR-RETIRADO`, línea 9393 del
`verificacion.txt` del carril original): una marca que `verificar.sh` no emite. Esa marca no cambia
el veredicto de la compuerta (el bloque retirado no cuenta para ningún par), pero la regla es
explícita: **`verificacion.txt` no se edita ni se archiva; ante evidencia que no cumple el protocolo
se rehace con un slug nuevo y evidencia desde cero**.

Por eso este carril `r2`:

- **Mismo diseño, misma base (`a62d497`) y mismo diff** que el carril original: el código no cambia.
- **Evidencia desde cero**: un `verificacion.txt` nuevo, escrito solo por `verificar.sh`, con las
  verificaciones de las cuatro tareas y las seis de la verificación final repetidas sobre el árbol actual.
- El `pest.sh` de este carril corre en la imagen `hefesto-scaffold-app:release-20261122`, reconstruida
  el 11-dic (el runtime del scaffold: misma base y mismos paquetes que la etapa de runtime del
  `Dockerfile`, más `python3` para el harness Python del repo). Contexto y porqué en
  `.superpowers/minimax/u3-primer-uso/anexo-runtime-imagen-20261211.md`.
- El **rojo** de cada tarea (el paso TDD previo al código) ya está registrado en el carril
  `u3-primer-uso` (verificacion.txt de ese slug, marcas `rojo=1`): aquí se repite solo el **verde**,
  que es lo que la compuerta exige por tarea.

## Sello sin crítico de la cadena (11-dic-2026) — `ARQ_CRITICA_PLAN=0`

Este plan se sella con `ARQ_CRITICA_PLAN=0`, con este porqué escrito:

- La cadena de críticos por defecto es `copilot,deepseek,opus`. **Copilot no tiene créditos hoy**
  (`claude-arquitecto.sh estado`: `copilot-gpt-6.1-sol: sin cuota`), **deepseek está sin saldo (402)**
  y además vetado en repos que no son de la entidad de Hefesto, y **opus no se llama desde una
  sesión MiniMax**.
- **Antigravity directo tampoco respondió**: se llamó a las dos cuentas bajo
  `flock ~/.cache/agy1.turno` (cuenta 2 `agy2` y cuenta 1 `agy`, con `--model gemini-4-neon-high`)
  y las dos devolvieron `RESOURCE_EXHAUSTED (429) "Individual quota reached. Resets in 51h57m"`.
- César autorizó esta tarea (10-dic-2026): «puedes crear un plan tú o codex o antigravity o copilot;
  son 5 cuentas que pueden sellar planes», y el brief de este carril acepta sellar con
  `ARQ_CRITICA_PLAN=0` con el porqué escrito.
- El plan **no cambia el diseño**: es el mismo plan del carril `u3-primer-uso`, con el slug
  cambiado y esta nota inicial. Aquel plan pasó seis rondas de revisión (revisiones 4 y 5 con
  APROBADO; la 6 solo pidió repetir la verificación final, que es lo que este carril rehace).

## Reglas del carril

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada verificación se registra con
  `bash $S/verificar.sh u3-primer-uso-r2 <N|final> [--rojo] '<comando>'`.
- Pest SIEMPRE con `~/bin/carga-segura u3-tN -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh <rutas>` (base propia
  del carril; `MOTOR=pgsql` delante de `bash` para Postgres). PHPStan, Pint sobre todo el repo, composer y npm también
  por `~/bin/carga-segura <nombre> -- <cmd>`. No lances nada pesado si `free -g` da menos de 8 GB disponibles o la carga
  pasa de 30.
- Commit por tarea: `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en
  español con el porqué, **sin atribución a IA** (ni `Co-Authored-By` ni firmas).
- Nunca push, PR ni merge. Nunca `git stash`. No leas `.env`. No mezcles nada municipal. No cambies dependencias
  (`composer.json`, `package.json` quedan como están).
- **Los tests de aceptación ya están escritos y commiteados** en `.superpowers/minimax/u3-primer-uso-r2/aceptacion/`. En
  cada tarea se **copian literales** con `cp` a `tests/Feature/Negocio/` y no se editan para que pasen: la verificación
  final hace `diff` contra el original. Si un test resulta imposible de cumplir por la API real de Filament 5 o Laravel
  13, no lo toques: escribe `.superpowers/minimax/u3-primer-uso-r2/bloqueo.md` con el error literal y sigue con las tareas
  independientes.
- Antes de escribir código de Filament/Livewire/Laravel consulta la API instalada (`vendor/`, Boost `search-docs`,
  context7): Filament `^5.10`, Laravel 13, Livewire 4, Pest 4, Shield `~4.2`, PHP 8.4. Sigue el `CLAUDE.md` del repo
  (sección «Permisos del panel»): `HasPageShield` obligatorio y test «sin permiso no se ve ni en el menú».
- Textos en español, comentarios con el porqué al estilo del repo. PHPStan nivel 8 limpio.
- Capas (decisión de César 29-nov): **la lógica vive en `app/Actions/Negocio/`, `app/DTOs/` y `app/Policies/`**; la
  página de Filament, la fuente de avisos y las vistas solo llaman a las Actions. Las Actions reciben al actor como
  argumento (`Illuminate\Contracts\Auth\Authenticatable`) y **no** usan `Auth::user()`, `auth()` ni `request()`.
  No crees guard de cliente, tenant, páginas Inertia ni API: eso es U7/U3b.

## Diagnóstico

- `resources/views/filament/widgets/requiere-tu-atencion.blade.php:27-31`: cuando no hay avisos la tarjeta dice «Todo
  al día · nada pendiente». `app/Providers/AppServiceProvider.php:57` registra `RegistroDeFuentes` vacío y ningún
  sistema nuevo trae fuentes: el día uno el escritorio afirma que está todo al día sobre un sistema sin configurar.
- `app/Filament/Widgets/RequiereTuAtencion.php:138-150` (`fuentesVisibles()`) resuelve cada fuente con `app($clase)` y
  la filtra con `visiblePara($usuario)`; `resolver()` (`:124-135`) valida el id contra los avisos vigentes de quien
  hace clic. El contrato está en `app/Avisos/FuenteDeAvisos.php:18-34` y el valor en `app/Avisos/Aviso.php:19-31`.
- `config/sitio.php:41-53`: nombre, descripción, dirección, teléfono y correo del negocio salen de `env()`. No hay
  horario ni logo. Los leen `resources/views/components/sitio/layout.blade.php:13`, `seo.blade.php:15-32` (JSON-LD en
  `:49`, ya con `JSON_HEX_TAG|JSON_HEX_AMP|JSON_HEX_APOS|JSON_HEX_QUOT`), `cabecera.blade.php:15` y `pie.blade.php:6-21`.
- Los correos usan `config('app.name')`, no el nombre del negocio:
  `app/Notifications/Auth/RestablecerContrasenaNotification.php:42`, `MfaCodeNotification.php:21`,
  `BienvenidaUsuarioNotification.php:17` y las vistas `resources/views/emails/auth/{bienvenida,mfa,restablecer-contrasena}.blade.php`.
  `tests/Feature/CorreosDeCuentaTest.php:43-51` fija que, sin nada guardado, el asunto lleva `config('app.name')` leído
  al momento de armar el correo: ese comportamiento se conserva.
- `tests/Feature/Sitio/PortadaTest.php:24-31` fija que `config()->set('sitio.nombre', …)` en caliente cambia el título:
  la lectura nueva debe consultar `config('sitio')` en cada llamada (solo se cachea lo que viene de la base).
- `app/Providers/AppServiceProvider.php:177-206`: `FileUpload::configureUsing` acepta por omisión
  `config('seguridad.tipos_de_archivo_aceptados')` (`config/seguridad.php:120-126`: incluye AVIF, GIF y PDF) y 20 MB:
  demasiado ancho para un logo, el campo declara los suyos.
- `database/seeders/RolesSeeder.php:117-138`: `administrator` recibe los permisos de TODAS las páginas y widgets salvo
  `SOLO_SUPER_ADMIN`; no recibe permisos de recursos (`create_user` es de `super_admin`, `app/Policies/UserPolicy.php:23-26`).
  La página nueva queda de `administrator` sin tocar el seeder. `tests/Feature/NingunPermisoHuerfanoTest.php` lo vigila.
- `app/Models/User.php:43-49`: patrón de auditoría del repo (`LogsActivity`, `logOnly`, `logOnlyDirty`,
  `dontSubmitEmptyLogs`).
- `database/seeders/OnboardingToursSeeder.php:15-68`: un solo tour (`system=admin`, `role=super_admin`,
  `surface=panel`). `database/migrations/2026_06_07_000001_create_onboarding_system_tables.php:16` declara `role` NOT
  NULL y único por `(system, role, surface)` (`:22`): no existen tours «generales».
- `app/Http/Controllers/OnboardingController.php:52`: `whereIn('role', $roles)->first()` devuelve el tour que la base
  entregue primero cuando la persona tiene varios roles; `:55` limita el respaldo a `app` y `hub`, así que en el panel
  un rol sin tour propio no recibe nada (se conserva: es lo que evita mostrarle a `user` el tour de `super_admin`).
  El panel pide el tour con `system=admin` y `surface=panel` (`app/Providers/Filament/AdminPanelProvider.php:150`).
- El núcleo no tiene tenant, guard de cliente ni `spatie/laravel-data` (solo en `presets/inertia-react/Preset.php:37`).
- Rojo confirmado por el arquitecto antes de sellar: los cinco archivos de aceptación fallan por clases inexistentes
  (`App\Actions\Negocio\…`, `App\Models\DatosDelNegocio`, `App\Avisos\ConfiguraTuSistema`) y `ToursPorRolTest` por
  faltar los tours de `administrator` y `user`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: se reutiliza el registro de fuentes que ya existe
  (`RegistroDeFuentes` + `FuenteDeAvisos`) y se agregan tres Actions planas y una interfaz chica; son tres pasos fijos
  en una lista, sin familia de algoritmos intercambiables ni acoplamiento probado que justifique un patrón nuevo.

## Tarea 1 — Dominio de «Datos del negocio» y su página delgada de staff

Tests (copiar literales): `cp .superpowers/minimax/u3-primer-uso-r2/aceptacion/DatosDelNegocioDominioTest.php
.superpowers/minimax/u3-primer-uso-r2/aceptacion/PaginaDatosDelNegocioTest.php tests/Feature/Negocio/` (crear la carpeta).

Archivos nuevos:

1. `database/migrations/2026_11_29_000001_create_datos_del_negocio_table.php` — tabla `datos_del_negocio`: `id`,
   `nombre` string(80), y nulos `descripcion` string(160), `correo` string(254), `telefono` string(20), `direccion`
   string(160), `horario` string(120), `logo` string(255); `timestamps`. Solo tipos portables (Postgres y MariaDB).
2. `app/Models/DatosDelNegocio.php` — `protected $table = 'datos_del_negocio'`; `$fillable` con los siete campos;
   `LogsActivity` con `logOnly([...los siete])->logOnlyDirty()->dontSubmitEmptyLogs()` (patrón de `User.php:43-49`).
3. `app/DTOs/DatosDelNegocioData.php` — `final readonly class` con `public string $nombre, $descripcion, $correo,
   $telefono, $direccion, $horario` y `public ?string $logo` (ruta relativa en el disco `public`, p. ej.
   `negocio/abc.webp`). Métodos: `logoUrl(): ?string` (ruta relativa a la raíz, `'/storage/'.$logo`; nunca el host de
   la petición) y `toArray(): array` con exactamente esas siete claves.
4. `app/Actions/Negocio/LeerDatosDelNegocio.php` — clase **no final**, constructor sin parámetros.
   - `public const CACHE = 'negocio:datos';`
   - `public function registro(): ?DatosDelNegocio` — `DatosDelNegocio::query()->orderBy('id')->first()`. Es el ÚNICO
     punto que resuelve «el negocio de esta instalación» (el día que exista tenant, solo cambia este método).
   - `public function guardados(): array` — atributos guardados (los siete campos) o `[]`; cachea con
     `Cache::rememberForever(self::CACHE, …)` un **array** (no el modelo). Llama a `$this->registro()`. Si lanza
     cualquier `Throwable` (tabla ausente en un despliegue a medio migrar), escribe `Log::warning` sin el mensaje de la
     excepción, **no cachea** y devuelve `[]`.
   - `public function ejecutar(): DatosDelNegocioData` — lo guardado encima de la configuración, leída en cada llamada:
     `nombre` ← `config('sitio.nombre')`, `descripcion` ← `config('sitio.descripcion')`, `correo`/`telefono`/`direccion`
     ← `config('sitio.entidad.*')`, `horario` ← `''`, `logo` ← `null`. Un campo guardado vacío o nulo cae al respaldo.
   - `public function nombreParaCorreos(): string` — el nombre guardado si lo hay; si no, `config('app.name')`.
5. `app/Actions/Negocio/GuardarDatosDelNegocio.php` —
   `public function ejecutar(Authenticatable $actor, array $datos, ?UploadedFile $logo = null, bool $quitarLogo = false): DatosDelNegocioData`
   en este orden:
   1. `Gate::forUser($actor)->authorize('update', $registro ?? new DatosDelNegocio)` → `AuthorizationException`.
   2. Lista blanca: solo `nombre, descripcion, correo, telefono, direccion, horario` de `$datos` (cualquier otra clave,
      incluida `logo`, se descarta); `trim` y cadena vacía → `null`.
   3. Validación (lanza `ValidationException` con las claves **sin prefijo**: `nombre`, `correo`, `logo`…), mensajes en
      español:
      ```php
      $texto = 'not_regex:/[<>\x00-\x1F\x7F]/u';
      [
          'nombre' => ['required', 'string', 'max:80', $texto],
          'descripcion' => ['nullable', 'string', 'max:160', $texto],
          'correo' => ['nullable', 'string', 'max:254', 'email:rfc'],
          'telefono' => ['nullable', 'string', 'max:20', 'regex:/^\+?[0-9 ()\-]{6,20}$/'],
          'direccion' => ['nullable', 'string', 'max:160', $texto],
          'horario' => ['nullable', 'string', 'max:120', $texto],
          'logo' => ['nullable', 'file', 'max:512', 'mimes:png,jpg,jpeg,webp',
              'mimetypes:image/png,image/jpeg,image/webp', 'dimensions:max_width=2000,max_height=2000'],
      ]
      ```
   4. Logo: **nunca se guarda el archivo recibido**. Se decodifica con GD (`imagecreatefromstring`), se conserva la
      transparencia y se recodifica con `imagewebp` (calidad 90) a `negocio/<Str::random(40)>.webp` en
      `Storage::disk('public')`. Si GD no puede decodificarlo → `ValidationException` en `logo`. Nada se escribe en el
      disco si la validación falla.
   5. Persistencia en transacción: `updateOrCreate` sobre el registro único (nunca más de una fila). El autor de la
      auditoría es `$actor` aunque no haya sesión: fijarlo con `Spatie\Activitylog\Facades\CauserResolver::setCauser($actor)`
      y **restaurarlo en `finally`** (Octane reutiliza el proceso).
   6. Tras confirmar: borrar el logo anterior si se reemplazó o si `$quitarLogo`; si la transacción falla, borrar el
      archivo nuevo. Guardar sin logo y sin `$quitarLogo` conserva el actual. `Cache::forget(LeerDatosDelNegocio::CACHE)`.
   7. Devuelve `app(LeerDatosDelNegocio::class)->ejecutar()`.
6. `app/Policies/DatosDelNegocioPolicy.php` — `public const PERMISO = '<llave de Shield de la página>'` (compruébala con
   `FilamentShield::getPages()`; con la nomenclatura v4 del repo es `view_datos_del_negocio`). `view()` y `update()`
   aceptan el modelo como segundo argumento opcional y devuelven `$usuario->can(self::PERMISO)`. Laravel la descubre por
   convención (`App\Models\DatosDelNegocio` → `App\Policies\DatosDelNegocioPolicy`); el test comprueba que quedó registrada.
7. `app/Filament/Pages/DatosDelNegocio.php` + `resources/views/filament/pages/datos-del-negocio.blade.php` — página
   **delgada** con `HasPageShield` (patrón de `app/Filament/Pages/SaludDelSistema.php:30-42`): título y etiqueta de menú
   «Datos del negocio», icono `heroicon-o-building-storefront`, slug por omisión (`datos-del-negocio`).
   - Formulario de Filament 5 con `statePath('data')`; `mount()` lo llena con `LeerDatosDelNegocio::guardados()`.
   - Campos con label y ayuda en español: Nombre (obligatorio), Descripción corta, Correo de contacto (`email`),
     Teléfono (`tel`), Dirección, Horario de atención (ayuda: «Ej.: Lunes a viernes, 9:00 a 18:00»),
     `FileUpload::make('logo')` con `->storeFiles(false)`, `->acceptedFileTypes(['image/png', 'image/jpeg', 'image/webp'])`,
     `->maxSize(512)`, sin `->disk()` ni `->directory()` (el archivo lo guarda la Action, recodificado), y una casilla
     «Quitar el logo actual» visible solo si hay logo. Bajo el formulario, una nota: «Los cambios pueden tardar hasta 5
     minutos en verse en la portada» (la portada se sirve con `s-maxage=300`).
   - `public function guardar(): void` — obtiene el estado, separa el archivo del logo y llama a
     `GuardarDatosDelNegocio::ejecutar(auth()->user(), …)`. Si la Action lanza `ValidationException`, la relanza con las
     claves prefijadas con `data.` para que cada error salga en su campo; al terminar, notificación de éxito de Filament
     («Datos guardados») y recarga el formulario.
   - Prohibido en la página (lo comprueba el test): `Validator::`, `DB::`, `->save(`, `::create(`, `Storage::`,
     `activity(`, la palabra `svg`, `->disk(`, `->directory(`.
   - Diseño: skill `blade-livewire-design` y componentes del kit `hefesto/laravel-ui` (`vendor/hefesto/laravel-ui`);
     sin CSS suelto si el kit ya trae el componente. WCAG 2.2 AA: label en cada campo, error en texto, foco visible,
     botón «Guardar» de al menos 24×24 px, contraste 4.5:1 en claro y oscuro.

Verificación:
- Rojo: `~/bin/carga-segura u3-t1 -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/Negocio/DatosDelNegocioDominioTest.php tests/Feature/Negocio/PaginaDatosDelNegocioTest.php`
  → falla (clases inexistentes).
- Verde: el mismo comando → `0 failed`; y
  `~/bin/carga-segura u3-t1 -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/PoliciesDelPanelTest.php`
  → `0 failed`.

Criterios: un solo registro; autorización, validación, logo y auditoría en la Action; página sin lógica; el permiso de
la página lo recibe `administrator` y no `user`.

### Test `tests/Feature/Negocio/DatosDelNegocioDominioTest.php`

```php
<?php

use App\Actions\Negocio\GuardarDatosDelNegocio;
use App\Actions\Negocio\LeerDatosDelNegocio;
use App\DTOs\DatosDelNegocioData;
use App\Filament\Pages\DatosDelNegocio as PaginaDatosDelNegocio;
use App\Models\DatosDelNegocio;
use App\Models\User;
use BezhanSalleh\FilamentShield\FilamentShield;
use Filament\Facades\Filament;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Illuminate\Validation\ValidationException;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

/**
 * Los datos del negocio, como dominio.
 *
 * Nombre, contacto, dirección y horario vivían en config/sitio.php y el .env:
 * cambiarlos exigía un desarrollador y un despliegue. Acá se prueba la capa que
 * comparten el panel de staff, la app del cliente y la API: las Actions, el
 * objeto de datos y la Policy. Ninguna de estas pruebas pasa por Filament.
 */
uses(RefreshDatabase::class);

/** El permiso de Shield de la página, sin escribir su nombre a mano. */
function permisoDeDatosDelNegocio(): string
{
    if (Filament::getCurrentPanel() === null) {
        Filament::setCurrentPanel(Filament::getPanel('admin'));
    }

    // La llave de getPages() no siempre es la clase (ver NingunPermisoHuerfanoTest).
    $pagina = collect(app(FilamentShield::class)->getPages())->first(
        fn (array $entrada, string $llave): bool => ($entrada['class'] ?? $llave) === PaginaDatosDelNegocio::class,
    );

    expect($pagina)->not->toBeNull('Shield no conoce la página «Datos del negocio»: ¿le falta HasPageShield?');

    return (string) array_key_first($pagina['permissions']);
}

function quienAdministraElNegocio(): User
{
    $rol = Role::findOrCreate('administrator', 'web');
    $rol->givePermissionTo(Permission::findOrCreate(permisoDeDatosDelNegocio(), 'web'));

    $usuario = User::factory()->create();
    $usuario->assignRole($rol);

    return $usuario;
}

/** @return array<string, string> */
function datosValidosDelNegocio(): array
{
    return [
        'nombre' => 'Panadería Lucero',
        'descripcion' => 'Pan amasado y pasteles por encargo en Rancagua.',
        'correo' => 'hola@panaderialucero.cl',
        'telefono' => '+56 72 222 3344',
        'direccion' => 'Av. Central 123, Rancagua',
        'horario' => 'Lunes a sábado, 7:30 a 20:00',
    ];
}

beforeEach(function () {
    Storage::fake('public');
});

it('sin nada guardado, lee lo que dice la configuración', function () {
    config()->set('sitio.nombre', 'Sistema de Fábrica');
    config()->set('sitio.entidad.telefono', '+56 2 2000 0000');

    $datos = app(LeerDatosDelNegocio::class)->ejecutar();

    expect($datos)->toBeInstanceOf(DatosDelNegocioData::class)
        ->and($datos->nombre)->toBe('Sistema de Fábrica')
        ->and($datos->telefono)->toBe('+56 2 2000 0000')
        ->and($datos->logo)->toBeNull();
});

it('lo guardado manda sobre la configuración, y un campo vacío vuelve a ella', function () {
    config()->set('sitio.entidad.direccion', 'Dirección de la configuración');

    app(GuardarDatosDelNegocio::class)->ejecutar(quienAdministraElNegocio(), [
        ...datosValidosDelNegocio(),
        'direccion' => '',
    ]);

    $datos = app(LeerDatosDelNegocio::class)->ejecutar();

    expect($datos->nombre)->toBe('Panadería Lucero')
        ->and($datos->correo)->toBe('hola@panaderialucero.cl')
        ->and($datos->horario)->toBe('Lunes a sábado, 7:30 a 20:00')
        ->and($datos->direccion)->toBe('Dirección de la configuración');
});

it('guarda un solo registro por instalación aunque se guarde varias veces', function () {
    $actor = quienAdministraElNegocio();

    app(GuardarDatosDelNegocio::class)->ejecutar($actor, datosValidosDelNegocio());
    app(GuardarDatosDelNegocio::class)->ejecutar($actor, [...datosValidosDelNegocio(), 'nombre' => 'Lucero Pastelería']);

    expect(DatosDelNegocio::query()->count())->toBe(1)
        ->and(app(LeerDatosDelNegocio::class)->ejecutar()->nombre)->toBe('Lucero Pastelería');
});

it('la lectura no queda pegada a la caché después de guardar', function () {
    $actor = quienAdministraElNegocio();

    // Primera lectura: llena la caché con lo de la configuración.
    app(LeerDatosDelNegocio::class)->ejecutar();

    app(GuardarDatosDelNegocio::class)->ejecutar($actor, datosValidosDelNegocio());

    expect(app(LeerDatosDelNegocio::class)->ejecutar()->nombre)->toBe('Panadería Lucero');
});

it('quien no tiene el permiso no puede guardar, aunque llame a la Action directo', function () {
    $cualquiera = User::factory()->create();

    expect(fn () => app(GuardarDatosDelNegocio::class)->ejecutar($cualquiera, datosValidosDelNegocio()))
        ->toThrow(AuthorizationException::class);

    expect(DatosDelNegocio::query()->count())->toBe(0);
});

it('autoriza al actor que recibe, no a quien tenga la sesión abierta', function () {
    // La Action sirve a tres superficies (panel, app del cliente, API): no puede
    // depender del guard en curso.
    $this->actingAs(quienAdministraElNegocio());

    expect(fn () => app(GuardarDatosDelNegocio::class)->ejecutar(User::factory()->create(), datosValidosDelNegocio()))
        ->toThrow(AuthorizationException::class);
});

it('rechaza lo que no es un dato de contacto', function (string $campo, string $valor) {
    $actor = quienAdministraElNegocio();

    try {
        app(GuardarDatosDelNegocio::class)->ejecutar($actor, [...datosValidosDelNegocio(), $campo => $valor]);
        $this->fail('Debió rechazar «'.$campo.'».');
    } catch (ValidationException $e) {
        expect($e->errors())->toHaveKey($campo);
    }

    expect(DatosDelNegocio::query()->count())->toBe(0);
})->with([
    'nombre vacío' => ['nombre', ''],
    'nombre con marcado' => ['nombre', 'Lucero <script>alert(1)</script>'],
    'nombre demasiado largo' => ['nombre', str_repeat('a', 81)],
    'descripción con cierre de script' => ['descripcion', '</script><script>alert(1)</script>'],
    'descripción demasiado larga' => ['descripcion', str_repeat('a', 161)],
    'correo que no es correo' => ['correo', 'no-es-un-correo'],
    'teléfono con letras' => ['telefono', 'llamar al 123'],
    'teléfono con marcado' => ['telefono', '<b>123456</b>'],
    'dirección con marcado' => ['direccion', '<img src=x onerror=alert(1)>'],
    'dirección con salto de línea' => ['direccion', "Av. Central 123\nRancagua"],
    'horario demasiado largo' => ['horario', str_repeat('a', 121)],
]);

it('descarta las claves que no conoce en vez de asignarlas', function () {
    app(GuardarDatosDelNegocio::class)->ejecutar(quienAdministraElNegocio(), [
        ...datosValidosDelNegocio(),
        'id' => 99,
        'logo' => '../../.env',
        'created_at' => '2001-01-01 00:00:00',
    ]);

    $registro = DatosDelNegocio::query()->sole();

    expect($registro->logo)->toBeNull()
        ->and($registro->created_at->year)->not->toBe(2001);
});

it('el logo se guarda recodificado a WebP, con nombre propio y en el disco público', function () {
    $datos = app(GuardarDatosDelNegocio::class)->ejecutar(
        quienAdministraElNegocio(),
        datosValidosDelNegocio(),
        UploadedFile::fake()->image('Mi Logo (final).png', 300, 100),
    );

    expect($datos->logo)->toStartWith('negocio/')
        ->and($datos->logo)->toEndWith('.webp')
        ->and($datos->logo)->not->toContain('Mi Logo');

    Storage::disk('public')->assertExists($datos->logo);

    $contenido = Storage::disk('public')->get($datos->logo);

    expect(substr($contenido, 0, 4))->toBe('RIFF')
        ->and(substr($contenido, 8, 4))->toBe('WEBP');
});

it('lo que venga pegado a la imagen no llega al disco', function () {
    $imagen = imagecreatetruecolor(40, 40);
    ob_start();
    imagepng($imagen);
    $png = (string) ob_get_clean();

    $datos = app(GuardarDatosDelNegocio::class)->ejecutar(
        quienAdministraElNegocio(),
        datosValidosDelNegocio(),
        UploadedFile::fake()->createWithContent('logo.png', $png.'<?php echo "carga"; ?>'),
    );

    expect(Storage::disk('public')->get((string) $datos->logo))->not->toContain('<?php');
});

it('rechaza un logo que no es una imagen admitida', function (Closure $archivo) {
    try {
        app(GuardarDatosDelNegocio::class)->ejecutar(quienAdministraElNegocio(), datosValidosDelNegocio(), $archivo());
        $this->fail('Debió rechazar el archivo.');
    } catch (ValidationException $e) {
        expect($e->errors())->toHaveKey('logo');
    }

    expect(Storage::disk('public')->allFiles())->toBe([]);
})->with([
    'SVG con script' => [fn () => UploadedFile::fake()->createWithContent(
        'logo.svg',
        '<svg xmlns="http://www.w3.org/2000/svg"><script>alert(1)</script></svg>',
    )],
    'texto con nombre de imagen' => [fn () => UploadedFile::fake()->createWithContent('logo.png', '<?php echo 1; ?>')],
    'PHP declarado como imagen' => [fn () => UploadedFile::fake()->create('logo.php', 10, 'image/png')],
    'GIF' => [fn () => UploadedFile::fake()->image('logo.gif', 50, 50)],
    'más de 512 KB' => [fn () => UploadedFile::fake()->image('logo.png', 100, 100)->size(600)],
    'más de 2000 px de lado' => [fn () => UploadedFile::fake()->image('logo.png', 2400, 50)],
]);

it('al reemplazar o quitar el logo, el anterior se borra del disco', function () {
    $actor = quienAdministraElNegocio();
    $guardar = app(GuardarDatosDelNegocio::class);

    $primero = $guardar->ejecutar($actor, datosValidosDelNegocio(), UploadedFile::fake()->image('a.png', 50, 50))->logo;
    $segundo = $guardar->ejecutar($actor, datosValidosDelNegocio(), UploadedFile::fake()->image('b.jpg', 60, 60))->logo;

    expect($segundo)->not->toBe($primero);
    Storage::disk('public')->assertMissing((string) $primero);
    Storage::disk('public')->assertExists((string) $segundo);

    // Guardar sin tocar el logo lo conserva.
    expect($guardar->ejecutar($actor, datosValidosDelNegocio())->logo)->toBe($segundo);

    $sinLogo = $guardar->ejecutar($actor, datosValidosDelNegocio(), null, true);

    expect($sinLogo->logo)->toBeNull();
    Storage::disk('public')->assertMissing((string) $segundo);
});

it('cada cambio queda en la auditoría con quién lo hizo y qué cambió', function () {
    $actor = quienAdministraElNegocio();

    // Sin sesión abierta a propósito: el autor es el actor que recibe la Action.
    app(GuardarDatosDelNegocio::class)->ejecutar($actor, datosValidosDelNegocio());
    app(GuardarDatosDelNegocio::class)->ejecutar($actor, [...datosValidosDelNegocio(), 'telefono' => '+56 9 8765 4321']);

    $ultimo = Activity::query()
        ->where('subject_type', (new DatosDelNegocio)->getMorphClass())
        ->latest('id')
        ->firstOrFail();

    expect($ultimo->causer_id)->toBe($actor->id)
        ->and($ultimo->properties['attributes'])->toHaveKey('telefono', '+56 9 8765 4321')
        ->and($ultimo->properties['attributes'])->not->toHaveKey('nombre');
});

it('el objeto de datos se puede serializar para la app del cliente sin exponer el modelo', function () {
    app(GuardarDatosDelNegocio::class)->ejecutar(quienAdministraElNegocio(), datosValidosDelNegocio());

    $arreglo = app(LeerDatosDelNegocio::class)->ejecutar()->toArray();

    expect(array_keys($arreglo))->toEqualCanonicalizing(
        ['nombre', 'descripcion', 'correo', 'telefono', 'direccion', 'horario', 'logo'],
    );
});
```

### Test `tests/Feature/Negocio/PaginaDatosDelNegocioTest.php`

```php
<?php

use App\Actions\Negocio\LeerDatosDelNegocio;
use App\Filament\Pages\DatosDelNegocio as PaginaDatosDelNegocio;
use App\Models\DatosDelNegocio;
use App\Models\User;
use App\Policies\DatosDelNegocioPolicy;
use BezhanSalleh\FilamentShield\FilamentShield;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Storage;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * La página «Datos del negocio» del panel de staff.
 *
 * Es una vista delgada: arma el formulario y llama a las Actions. La validación,
 * la autorización, el logo y la auditoría se prueban en
 * DatosDelNegocioDominioTest; acá, que la página exista, que el permiso se
 * aplique de verdad (CLAUDE.md del repo: «sin permiso NO se ve, ni en el menú»)
 * y que no se le haya colado lógica propia.
 */
uses(RefreshDatabase::class);

function permisoDeLaPaginaDelNegocio(): string
{
    if (Filament::getCurrentPanel() === null) {
        Filament::setCurrentPanel(Filament::getPanel('admin'));
    }

    $pagina = collect(app(FilamentShield::class)->getPages())->first(
        fn (array $entrada, string $llave): bool => ($entrada['class'] ?? $llave) === PaginaDatosDelNegocio::class,
    );

    expect($pagina)->not->toBeNull('Shield no conoce la página: ¿le falta HasPageShield?');

    return (string) array_key_first($pagina['permissions']);
}

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Storage::fake('public');

    $rol = Role::findOrCreate('administrator', 'web');
    $rol->givePermissionTo(
        Permission::findOrCreate('access_panel_admin', 'web'),
        Permission::findOrCreate(permisoDeLaPaginaDelNegocio(), 'web'),
    );

    $this->administrador = User::factory()->create();
    $this->administrador->assignRole($rol);

    $sinPermiso = Role::findOrCreate('editor', 'web');
    $sinPermiso->givePermissionTo('access_panel_admin');

    $this->editor = User::factory()->create();
    $this->editor->assignRole($sinPermiso);
});

it('quien tiene el permiso la abre y la ve en el menú', function () {
    $this->actingAs($this->administrador);

    expect(PaginaDatosDelNegocio::canAccess())->toBeTrue()
        ->and(PaginaDatosDelNegocio::shouldRegisterNavigation())->toBeTrue();

    $this->get(PaginaDatosDelNegocio::getUrl())
        ->assertOk()
        ->assertSee('Datos del negocio');
});

it('sin el permiso no se abre ni aparece en el menú', function () {
    $this->actingAs($this->editor);

    expect(PaginaDatosDelNegocio::canAccess())->toBeFalse()
        ->and(PaginaDatosDelNegocio::shouldRegisterNavigation())->toBeFalse();

    $this->get(PaginaDatosDelNegocio::getUrl())->assertForbidden();
});

it('la Policy del modelo está registrada y decide por el mismo permiso', function () {
    expect(Gate::getPolicyFor(DatosDelNegocio::class))->toBeInstanceOf(DatosDelNegocioPolicy::class)
        ->and(Gate::forUser($this->administrador)->allows('update', new DatosDelNegocio))->toBeTrue()
        ->and(Gate::forUser($this->editor)->allows('update', new DatosDelNegocio))->toBeFalse()
        ->and(Gate::forUser($this->editor)->allows('view', new DatosDelNegocio))->toBeFalse();
});

it('el permiso lo recibe administrator al sembrar los roles', function () {
    Artisan::call('shield:generate', ['--all' => true, '--option' => 'permissions', '--panel' => 'admin']);
    $this->seed(RolesSeeder::class);

    expect(Role::findByName('administrator', 'web')->hasPermissionTo(permisoDeLaPaginaDelNegocio()))->toBeTrue()
        ->and(Role::findByName('user', 'web')->hasPermissionTo(permisoDeLaPaginaDelNegocio()))->toBeFalse();
});

it('el formulario abre con lo que ya está guardado', function () {
    DatosDelNegocio::query()->forceCreate(['nombre' => 'Panadería Lucero', 'telefono' => '+56 72 222 3344']);
    $this->actingAs($this->administrador);

    livewire(PaginaDatosDelNegocio::class)
        ->assertSchemaStateSet(['nombre' => 'Panadería Lucero', 'telefono' => '+56 72 222 3344']);
});

it('guardar persiste por la Action y avisa', function () {
    $this->actingAs($this->administrador);

    livewire(PaginaDatosDelNegocio::class)
        ->fillForm([
            'nombre' => 'Panadería Lucero',
            'correo' => 'hola@panaderialucero.cl',
            'horario' => 'Lunes a sábado, 7:30 a 20:00',
        ])
        ->call('guardar')
        ->assertHasNoFormErrors()
        ->assertNotified();

    $datos = app(LeerDatosDelNegocio::class)->ejecutar();

    expect($datos->nombre)->toBe('Panadería Lucero')
        ->and($datos->horario)->toBe('Lunes a sábado, 7:30 a 20:00');
});

it('los errores de la Action se muestran en el campo, en texto', function () {
    $this->actingAs($this->administrador);

    livewire(PaginaDatosDelNegocio::class)
        ->fillForm(['nombre' => 'Lucero <script>alert(1)</script>', 'correo' => 'no-es-un-correo'])
        ->call('guardar')
        ->assertHasFormErrors(['nombre', 'correo']);

    expect(DatosDelNegocio::query()->count())->toBe(0);
});

it('el campo del logo no guarda el archivo por su cuenta: se lo entrega a la Action', function () {
    // Si Filament guardara el archivo tal cual llegó, se saltaría la
    // recodificación a WebP que hace GuardarDatosDelNegocio (ver
    // DatosDelNegocioDominioTest: «lo que venga pegado a la imagen no llega al disco»).
    $fuente = (string) file_get_contents(app_path('Filament/Pages/DatosDelNegocio.php'));

    expect($fuente)->toContain('FileUpload::make(\'logo\')')
        ->and($fuente)->toContain('->storeFiles(false)')
        ->and($fuente)->toContain("'image/png'")
        ->and($fuente)->toContain("'image/jpeg'")
        ->and($fuente)->toContain("'image/webp'")
        ->and($fuente)->not->toContain('svg')
        ->and($fuente)->not->toContain('->directory(')
        ->and($fuente)->not->toContain('->disk(');
});

it('la página no trae lógica de dominio propia', function () {
    $fuente = (string) file_get_contents(app_path('Filament/Pages/DatosDelNegocio.php'));

    expect($fuente)->toContain('GuardarDatosDelNegocio')
        ->and($fuente)->toContain('LeerDatosDelNegocio')
        ->and($fuente)->toContain('HasPageShield')
        ->and($fuente)->not->toContain('Validator::')
        ->and($fuente)->not->toContain('DB::')
        ->and($fuente)->not->toContain('->save(')
        ->and($fuente)->not->toContain('::create(')
        ->and($fuente)->not->toContain('Storage::')
        ->and($fuente)->not->toContain('activity(');
});
```

## Tarea 2 — La portada, el JSON-LD y los correos leen los datos del negocio

Test (copiar literal): `cp .superpowers/minimax/u3-primer-uso-r2/aceptacion/DatosDelNegocioConsumidoresTest.php tests/Feature/Negocio/`.

Archivos a modificar (todos resuelven la Action por el contenedor, `app(LeerDatosDelNegocio::class)`, para que el test
pueda sustituirla; ninguno lee `config('sitio.nombre')`, `config('sitio.descripcion')` ni `config('sitio.entidad.*')`
de contacto directo):

- `resources/views/components/sitio/layout.blade.php:13` — título con `->ejecutar()->nombre`.
- `resources/views/components/sitio/seo.blade.php:15-32` — `name`, `telephone`, `email`, `address` y descripción por
  omisión desde el objeto de datos; agrega `logo` con `\App\Support\Sitio\Direccion::absoluta($datos->logoUrl())` cuando
  hay logo. `@type` y `url` siguen saliendo de `config('sitio.entidad.tipo')` y `config('app.url')`. La línea 49
  (`json_encode` con `JSON_HEX_*`) **no se toca**: es la que impide cerrar el `<script>`.
- `resources/views/components/sitio/cabecera.blade.php:14-16` — si hay logo, `<img src="{{ $datos->logoUrl() }}" alt=""
  width="40" height="40" …>` (decorativo: el nombre va escrito al lado; medidas fijas y `object-contain` para no mover
  la página al cargar) seguido del nombre; sin logo, solo el nombre y ningún `<img>`.
- `resources/views/components/sitio/pie.blade.php:6-21` — nombre, dirección, teléfono, correo y, nuevo, horario; un
  dato vacío no deja rótulo.
- `app/Notifications/Auth/{RestablecerContrasenaNotification,MfaCodeNotification,BienvenidaUsuarioNotification}.php` y
  `resources/views/emails/auth/{restablecer-contrasena,mfa,bienvenida}.blade.php` — donde hoy dice
  `config('app.name')` va `app(LeerDatosDelNegocio::class)->nombreParaCorreos()` (pásalo a la vista como dato desde la
  notificación; un método protegido en `app/Notifications/SystemNotification.php` evita repetirlo).
- La portada sigue sin sesión, sin cookies, sin JavaScript y sin depender del host de la petición.

Verificación:
- Rojo: `~/bin/carga-segura u3-t2 -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/Negocio/DatosDelNegocioConsumidoresTest.php` → falla.
- Verde: `~/bin/carga-segura u3-t2 -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/Negocio/DatosDelNegocioConsumidoresTest.php tests/Feature/Sitio tests/Feature/CorreosDeCuentaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/MfaCorreoEnmascaradoTest.php`
  → `0 failed`.

Criterios: lo guardado se ve en título, cabecera, pie, JSON-LD y correos; sin nada guardado todo queda como hoy; un
`</script>` en la base no rompe el JSON-LD; la portada responde aunque la lectura falle.

### Test `tests/Feature/Negocio/DatosDelNegocioConsumidoresTest.php`

```php
<?php

use App\Actions\Negocio\LeerDatosDelNegocio;
use App\Models\DatosDelNegocio;
use App\Models\User;
use App\Notifications\Auth\BienvenidaUsuarioNotification;
use App\Notifications\Auth\MfaCodeNotification;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Livewire\Livewire;

/**
 * Quién lee los datos del negocio: la portada, su JSON-LD y los correos.
 *
 * Se escribe directo en la tabla, sin pasar por la Action de guardar, para
 * probar a los consumidores con lo peor que podría haber en la base: la
 * validación es una barrera y el escapado al salir es otra.
 */
uses(RefreshDatabase::class);

function sembrarNegocio(array $atributos = []): DatosDelNegocio
{
    $registro = DatosDelNegocio::query()->forceCreate([
        'nombre' => 'Panadería Lucero',
        'descripcion' => 'Pan amasado y pasteles por encargo.',
        'correo' => 'hola@panaderialucero.cl',
        'telefono' => '+56 72 222 3344',
        'direccion' => 'Av. Central 123, Rancagua',
        'horario' => 'Lunes a sábado, 7:30 a 20:00',
        ...$atributos,
    ]);

    Cache::forget(LeerDatosDelNegocio::CACHE);

    return $registro;
}

/** @return array<string, mixed> */
function jsonLdDeLaPortada(string $html): array
{
    preg_match('#<script type="application/ld\+json"[^>]*>(.*?)</script>#s', $html, $partes);

    return json_decode($partes[1] ?? 'null', true, flags: JSON_THROW_ON_ERROR);
}

beforeEach(function () {
    // Ver PortadaTest: el flag estático de Livewire se vacía a mano.
    Livewire::flushState();
});

it('la portada muestra el nombre, el contacto y el horario guardados', function () {
    config()->set('sitio.nombre', 'Nombre de la configuración');
    sembrarNegocio();

    $this->get('/')
        ->assertOk()
        ->assertSee('<title>Inicio · Panadería Lucero</title>', false)
        ->assertSee('Av. Central 123, Rancagua')
        ->assertSee('+56 72 222 3344')
        ->assertSee('hola@panaderialucero.cl')
        ->assertSee('Lunes a sábado, 7:30 a 20:00')
        ->assertDontSee('Nombre de la configuración');
});

it('el JSON-LD sale de los datos guardados', function () {
    sembrarNegocio(['logo' => 'negocio/abc123.webp']);

    $datos = jsonLdDeLaPortada($this->get('/')->getContent());

    expect($datos['name'])->toBe('Panadería Lucero')
        ->and($datos['telephone'])->toBe('+56 72 222 3344')
        ->and($datos['email'])->toBe('hola@panaderialucero.cl')
        ->and($datos['address']['streetAddress'])->toBe('Av. Central 123, Rancagua')
        ->and($datos['logo'])->toEndWith('/storage/negocio/abc123.webp')
        ->and($datos['logo'])->toStartWith((string) config('app.url'));
});

it('un cierre de script guardado en la base no rompe el JSON-LD ni inyecta marcado', function () {
    $carga = '</script><script>alert(1)</script>';
    sembrarNegocio(['nombre' => 'Lucero'.$carga, 'direccion' => 'Calle 1'.$carga, 'horario' => 'L-V'.$carga]);

    $html = $this->get('/')->getContent();

    expect($html)->not->toContain('<script>alert(1)</script>')
        ->and(substr_count(strtolower($html), '<script'))->toBe(1)
        ->and(jsonLdDeLaPortada($html)['name'])->toBe('Lucero'.$carga);
});

it('la cabecera lleva el logo con texto alternativo y medidas, y sin logo lleva solo el nombre', function () {
    $sinLogo = $this->get('/')->getContent();
    expect($sinLogo)->not->toContain('<img');

    sembrarNegocio(['logo' => 'negocio/abc123.webp']);

    $html = $this->get('/')->getContent();

    expect($html)->toContain('/storage/negocio/abc123.webp');

    preg_match('#<img\b[^>]*negocio/abc123\.webp[^>]*>#', $html, $img);

    expect($img[0] ?? '')->toContain('alt="')
        ->and($img[0])->toMatch('/\bwidth="\d+"/')
        ->and($img[0])->toMatch('/\bheight="\d+"/');
});

it('la portada no depende del host de la petición para armar la dirección del logo', function () {
    sembrarNegocio(['logo' => 'negocio/abc123.webp']);

    $html = $this->get('/', ['Host' => 'evil.example'])->getContent();

    expect($html)->not->toContain('evil.example');
});

it('la portada sigue respondiendo si la tabla todavía no existe', function () {
    // Un despliegue a medio migrar no puede botar la única página pública.
    // No se bota la tabla de verdad: en MariaDB un DDL confirma la transacción
    // de RefreshDatabase y dejaría a los tests siguientes sin tabla.
    config()->set('sitio.nombre', 'Nombre de la configuración');
    Cache::forget(LeerDatosDelNegocio::CACHE);

    app()->instance(LeerDatosDelNegocio::class, new class extends LeerDatosDelNegocio
    {
        public function registro(): ?DatosDelNegocio
        {
            throw new RuntimeException('SQLSTATE[42S02]: la tabla datos_del_negocio no existe');
        }
    });

    $this->get('/')
        ->assertOk()
        ->assertSee('<title>Inicio · Nombre de la configuración</title>', false);
});

it('la portada sigue sin arrancar sesión ni emitir cookies', function () {
    sembrarNegocio();

    expect($this->get('/')->headers->get('set-cookie'))->toBeNull();
});

it('los correos de cuenta se firman con el nombre del negocio', function (Closure $notificacion) {
    config(['app.name' => 'Sistema de Fábrica']);
    sembrarNegocio();

    $correo = $notificacion()->toMail(User::factory()->create());

    expect($correo->subject)->toContain('Panadería Lucero')
        ->and($correo->subject)->not->toContain('Sistema de Fábrica')
        ->and((string) $correo->render())->toContain('Panadería Lucero');
})->with([
    'bienvenida' => [fn () => new BienvenidaUsuarioNotification],
    'restablecer contraseña' => [fn () => new RestablecerContrasenaNotification('un-token')],
]);

it('el correo del código de acceso también lleva el nombre del negocio', function () {
    config(['app.name' => 'Sistema de Fábrica']);
    sembrarNegocio();

    $correo = (new MfaCodeNotification('123456'))->toMail(User::factory()->create());

    expect($correo->subject)->toContain('Panadería Lucero')
        ->and($correo->subject)->not->toContain('Sistema de Fábrica')
        ->and((string) $correo->render())->toContain('Panadería Lucero');
});

it('sin nada guardado, los correos siguen llevando el nombre del sistema', function () {
    config(['app.name' => 'Sistema de Fábrica']);

    $correo = (new RestablecerContrasenaNotification('t'))->toMail(User::factory()->create());

    expect($correo->subject)->toContain('Sistema de Fábrica');
});
```

## Tarea 3 — «Configura tu sistema»: pasos calculados del estado real

Test (copiar literal): `cp .superpowers/minimax/u3-primer-uso-r2/aceptacion/ConfiguraTuSistemaTest.php tests/Feature/Negocio/`.

Archivos nuevos:

1. `app/DTOs/PasoDeConfiguracion.php` — `final readonly class` con `public string $clave, $titulo, $detalle` y
   `public bool $listo`.
2. `app/Actions/Negocio/CalcularPasosDeConfiguracion.php` —
   `public function ejecutar(Authenticatable $actor): array` (`list<PasoDeConfiguracion>`), en este orden y solo los
   pasos que `$actor` puede resolver (autorización con `Gate::forUser($actor)`, nunca con la sesión en curso):

   | `clave` | `titulo` | `listo` cuando | Lo ve quien |
   |---|---|---|---|
   | `negocio` | Completa los datos de tu negocio | `LeerDatosDelNegocio::guardados()` trae `nombre` y además `correo` o `telefono` (lo de `config`/`.env` NO cuenta) | `allows('update', DatosDelNegocio::class)` |
   | `equipo` | Suma a tu equipo | `User::query()->count() > 1` | `allows('create', User::class)` |
   | `correo` | Comprueba que el correo sale | `config('mail.default')` no es `log` ni `array` | tiene el permiso de Shield de `SaludDelSistema` (compruébalo con `FilamentShield::getPages()`) |

   `detalle` en una frase que diga para qué sirve el paso. No existe ninguna columna, caché ni endpoint que marque un
   paso como hecho: se calcula en cada lectura.
3. `app/Avisos/FuenteConPasos.php` — interfaz con `public function pasos(): array;` (`list<PasoDeConfiguracion>` de
   quien mira).
4. `app/Avisos/ConfiguraTuSistema.php` — `implements FuenteDeAvisos, FuenteConPasos`. Es el adaptador del **panel**:
   toma a quien mira de `Auth::user()` y le pasa el actor a la Action.
   - `visiblePara($usuario)`: verdadero si la Action devuelve al menos un paso para esa persona.
   - `pasos()`: todos los pasos de quien mira (cumplidos y pendientes).
   - `avisos()`: un `Aviso` por paso **pendiente**: `id: 'configura:'.$clave`, `seccion: 'Configura tu sistema'`,
     `urgente: false`, `orden: 900 + posición` (el trabajo real del día va antes que la puesta en marcha), `accion` en
     imperativo («Completar», «Invitar», «Revisar») y `url` del panel: `DatosDelNegocio::getUrl()` (la página),
     `UserResource::getUrl('create')`, `SaludDelSistema::getUrl()`.
   - `resolver()`: no hace nada (los pasos llevan enlace; no hay forma de darlos por hechos a mano).

Archivos a modificar:

- `app/Providers/AppServiceProvider.php:57` — a continuación del singleton:
  `$this->app->afterResolving(RegistroDeFuentes::class, fn (RegistroDeFuentes $r) => $r->registrar(ConfiguraTuSistema::class));`
- `app/Filament/Widgets/RequiereTuAtencion.php` — nuevo método computado `pasosDeConfiguracion(): Collection` que reúne
  `pasos()` de las fuentes visibles que implementen `FuenteConPasos` (por la interfaz, nunca por la clase concreta),
  dentro del mismo manejo de errores del widget; `olvidarLoCalculado()` también lo olvida.
- `resources/views/filament/widgets/requiere-tu-atencion.blade.php` — mientras quede **algún paso pendiente**, debajo
  de la lista un bloque «Configuración inicial · {hechos} de {total} listos» (texto exacto del contador: `1 de 3`) con
  los pasos cumplidos así: icono de check `aria-hidden="true"`, `<s>Título del paso</s>` y la palabra visible «Listo»
  (el tachado y el color nunca son el único portador). Sin pasos pendientes el bloque no se dibuja y vuelve «Todo al
  día · nada pendiente». Reutiliza las clases `pb-*` que ya usa la vista y los componentes del kit; respeta
  `prefers-reduced-motion`; contraste 4.5:1 en claro y oscuro también para el texto tachado.

Verificación:
- Rojo: `~/bin/carga-segura u3-t3 -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/Negocio/ConfiguraTuSistemaTest.php` → falla.
- Verde: `~/bin/carga-segura u3-t3 -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/Negocio/ConfiguraTuSistemaTest.php tests/Feature/EscritorioTest.php tests/Feature/PoliciesDelPanelTest.php`
  → `0 failed`.

Criterios: el escritorio no dice «Todo al día» con pasos pendientes; los pasos se cumplen solos; cada persona ve solo
los suyos; nada se puede marcar desde el navegador.

### Test `tests/Feature/Negocio/ConfiguraTuSistemaTest.php`

```php
<?php

use App\Actions\Negocio\CalcularPasosDeConfiguracion;
use App\Actions\Negocio\LeerDatosDelNegocio;
use App\Avisos\Aviso;
use App\Avisos\ConfiguraTuSistema;
use App\Avisos\FuenteConPasos;
use App\Avisos\FuenteDeAvisos;
use App\Avisos\RegistroDeFuentes;
use App\DTOs\PasoDeConfiguracion;
use App\Filament\Pages\DatosDelNegocio as PaginaDatosDelNegocio;
use App\Filament\Pages\SaludDelSistema;
use App\Filament\Widgets\RequiereTuAtencion;
use App\Models\DatosDelNegocio;
use App\Models\User;
use BezhanSalleh\FilamentShield\FilamentShield;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * «Configura tu sistema»: la lista del primer día.
 *
 * El escritorio decía «Todo al día · nada pendiente» sobre un sistema recién
 * instalado. Los pasos se calculan del estado real en cada lectura: no hay
 * ninguna marca «hecho» que alguien pueda falsear ni un endpoint que la escriba.
 */
uses(RefreshDatabase::class);

function permisoDeShield(string $clase): string
{
    if (Filament::getCurrentPanel() === null) {
        Filament::setCurrentPanel(Filament::getPanel('admin'));
    }

    $shield = app(FilamentShield::class);

    $entrada = collect($shield->getPages())->merge($shield->getWidgets())->first(
        fn (array $entrada, string $llave): bool => ($entrada['class'] ?? $llave) === $clase,
    );

    expect($entrada)->not->toBeNull("Shield no conoce «{$clase}»");

    return (string) array_key_first($entrada['permissions']);
}

/** @param  list<string>  $permisos */
function usuarioConPermisos(array $permisos): User
{
    $rol = Role::findOrCreate('rol_'.md5(implode('|', $permisos)), 'web');

    foreach ($permisos as $permiso) {
        $rol->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }

    $usuario = User::factory()->create();
    $usuario->assignRole($rol);

    return $usuario;
}

function negocioCompleto(): void
{
    DatosDelNegocio::query()->forceCreate(['nombre' => 'Panadería Lucero', 'correo' => 'hola@panaderialucero.cl']);
    Cache::forget(LeerDatosDelNegocio::CACHE);
}

/** @return array<string, bool> clave => listo */
function estadoDeLosPasos(User $actor): array
{
    return collect(app(CalcularPasosDeConfiguracion::class)->ejecutar($actor))
        ->mapWithKeys(fn (PasoDeConfiguracion $paso): array => [$paso->clave => $paso->listo])
        ->all();
}

beforeEach(function () {
    config()->set('mfa.enabled', false);

    Role::findOrCreate('super_admin', 'web');
    $this->jefe = User::factory()->create();
    $this->jefe->assignRole('super_admin');
});

it('en un sistema recién instalado los tres pasos están pendientes', function () {
    config()->set('mail.default', 'log');

    expect(estadoDeLosPasos($this->jefe))->toBe(['negocio' => false, 'equipo' => false, 'correo' => false]);
});

it('cada paso se da por listo solo, cuando el estado real cambia', function () {
    config()->set('mail.default', 'log');

    negocioCompleto();
    expect(estadoDeLosPasos($this->jefe))->toBe(['negocio' => true, 'equipo' => false, 'correo' => false]);

    User::factory()->create();
    expect(estadoDeLosPasos($this->jefe))->toBe(['negocio' => true, 'equipo' => true, 'correo' => false]);

    config()->set('mail.default', 'smtp');
    expect(estadoDeLosPasos($this->jefe))->toBe(['negocio' => true, 'equipo' => true, 'correo' => true]);
});

it('un nombre sin ninguna forma de contacto no cuenta como negocio configurado', function () {
    DatosDelNegocio::query()->forceCreate(['nombre' => 'Panadería Lucero']);
    Cache::forget(LeerDatosDelNegocio::CACHE);

    expect(estadoDeLosPasos($this->jefe)['negocio'])->toBeFalse();
});

it('lo que diga la configuración de fábrica no da por hecho el paso del negocio', function () {
    // El paso mira lo que alguien guardó, no el respaldo del .env.
    config()->set('sitio.nombre', 'Sistema de Fábrica');
    config()->set('sitio.entidad.correo', 'contacto@ejemplo.cl');

    expect(estadoDeLosPasos($this->jefe)['negocio'])->toBeFalse();
});

it('cada persona ve solo los pasos sobre los que puede hacer algo', function () {
    $soloNegocio = usuarioConPermisos([permisoDeShield(PaginaDatosDelNegocio::class)]);
    $soloEquipo = usuarioConPermisos(['create_user']);
    $soloSalud = usuarioConPermisos([permisoDeShield(SaludDelSistema::class)]);
    $nadie = User::factory()->create();

    expect(array_keys(estadoDeLosPasos($soloNegocio)))->toBe(['negocio'])
        ->and(array_keys(estadoDeLosPasos($soloEquipo)))->toBe(['equipo'])
        ->and(array_keys(estadoDeLosPasos($soloSalud)))->toBe(['correo'])
        ->and(estadoDeLosPasos($nadie))->toBe([]);
});

it('en el panel cada paso pendiente dice qué hacer y lleva a una pantalla del propio sistema', function () {
    config()->set('mail.default', 'log');
    $this->actingAs($this->jefe);

    $avisos = collect(app(ConfiguraTuSistema::class)->avisos());

    expect($avisos->map(fn (Aviso $aviso): string => $aviso->id)->all())
        ->toBe(['configura:negocio', 'configura:equipo', 'configura:correo']);

    foreach ($avisos as $aviso) {
        expect($aviso->titulo)->not->toBe('')
            ->and($aviso->detalle)->not->toBe('')
            ->and($aviso->accion)->not->toBe('')
            ->and($aviso->seccion)->toBe('Configura tu sistema')
            ->and($aviso->urgente)->toBeFalse()
            ->and(parse_url((string) $aviso->url, PHP_URL_PATH))->toStartWith('/admin');
    }
});

it('los pasos cumplidos dejan de ser avisos pero siguen en la lista de pasos', function () {
    config()->set('mail.default', 'log');
    negocioCompleto();
    $this->actingAs($this->jefe);

    $fuente = app(ConfiguraTuSistema::class);

    expect(collect($fuente->avisos())->map(fn (Aviso $aviso): string => $aviso->id)->all())
        ->toBe(['configura:equipo', 'configura:correo'])
        ->and(collect($fuente->pasos())->map(fn (PasoDeConfiguracion $paso): string => $paso->clave)->all())
        ->toBe(['negocio', 'equipo', 'correo']);
});

it('la fuente está registrada y cumple los dos contratos', function () {
    expect(app(RegistroDeFuentes::class)->todas())->toContain(ConfiguraTuSistema::class)
        ->and(is_subclass_of(ConfiguraTuSistema::class, FuenteDeAvisos::class))->toBeTrue()
        ->and(is_subclass_of(ConfiguraTuSistema::class, FuenteConPasos::class))->toBeTrue();
});

it('el escritorio ya no dice «Todo al día» en un sistema sin configurar', function () {
    config()->set('mail.default', 'log');

    $this->actingAs($this->jefe);

    livewire(RequiereTuAtencion::class)
        ->assertSee('Completa los datos de tu negocio')
        ->assertSee('Suma a tu equipo')
        ->assertSee('Comprueba que el correo sale')
        ->assertSee('Configura tu sistema')
        ->assertDontSee('Todo al día');
});

it('los pasos cumplidos se muestran tachados y con la palabra «Listo», no solo con color', function () {
    config()->set('mail.default', 'log');
    negocioCompleto();
    $this->actingAs($this->jefe);

    $html = livewire(RequiereTuAtencion::class)->html();

    expect($html)->toContain('1 de 3')
        ->and($html)->toMatch('#<s\b[^>]*>\s*Completa los datos de tu negocio\s*</s>#u')
        ->and($html)->toContain('Listo')
        ->and($html)->not->toMatch('#<s\b[^>]*>\s*Suma a tu equipo\s*</s>#u');
});

it('con todo configurado el bloque desaparece y «Todo al día» vuelve a ser verdad', function () {
    config()->set('mail.default', 'smtp');
    negocioCompleto();
    User::factory()->create();
    $this->actingAs($this->jefe);

    livewire(RequiereTuAtencion::class)
        ->assertSee('Todo al día')
        ->assertDontSee('Configura tu sistema')
        ->assertDontSee('Completa los datos de tu negocio');
});

it('quien no puede actuar sobre ningún paso no ve la lista de configuración', function () {
    config()->set('mail.default', 'log');

    $operador = usuarioConPermisos([permisoDeShield(RequiereTuAtencion::class)]);
    $this->actingAs($operador);

    livewire(RequiereTuAtencion::class)
        ->assertSee('Todo al día')
        ->assertDontSee('Completa los datos de tu negocio')
        ->assertDontSee('Suma a tu equipo');
});

it('un paso no se puede dar por resuelto desde el navegador', function () {
    config()->set('mail.default', 'log');
    $this->actingAs($this->jefe);

    // Los pasos llevan enlace, no botón: «resolver» no debe cambiar nada.
    livewire(RequiereTuAtencion::class)->call('resolver', 'configura:negocio');

    expect(estadoDeLosPasos($this->jefe)['negocio'])->toBeFalse();

    livewire(RequiereTuAtencion::class)->assertSee('Completa los datos de tu negocio');
});

it('un id que no es de esta persona se rechaza', function () {
    config()->set('mail.default', 'log');

    $operador = usuarioConPermisos([permisoDeShield(RequiereTuAtencion::class)]);
    $this->actingAs($operador);

    livewire(RequiereTuAtencion::class)->call('resolver', 'configura:negocio')->assertForbidden();
});
```

## Tarea 4 — Un tour para cada rol del panel

Test (copiar literal): `cp .superpowers/minimax/u3-primer-uso-r2/aceptacion/ToursPorRolTest.php tests/Feature/Negocio/`.

Archivos a modificar:

- `database/seeders/OnboardingToursSeeder.php` — tres definiciones (`system=admin`, `surface=panel`), sembradas en un
  bucle con el `updateOrCreate` actual (`:65-79`), idempotente:
  - `super_admin`: el tour de hoy, sin cambios de contenido.
  - `administrator` («Panel · Primeros pasos»): bienvenida; menú lateral (`.fi-sidebar`); el escritorio y «Requiere tu
    atención», que explica que ahí aparece «Configura tu sistema»; Datos del negocio
    (`[href$="/admin/datos-del-negocio"]`); Salud del sistema (`[href$="/admin/salud-del-sistema"]`); menú de usuario
    (`.fi-user-menu`); botón de ayuda (`.fi-topbar`). No señala usuarios, auditoría, guías, roles, respaldos ni
    componentes: `administrator` no los ve.
  - `user` («Panel · Lo básico»): bienvenida; menú lateral; menú de usuario (perfil y contraseña); botón de ayuda. Sin
    selectores de pantallas de administración.
  - Títulos y descripciones en español, sin `<` ni `>` y sin emojis nuevos.
- `app/Http/Controllers/OnboardingController.php:51-52` — entre los tours cuyos roles tiene la persona gana el de mayor
  jerarquía: `super_admin`, luego `administrator`, luego el resto por `id`. El respaldo de `:55` (solo `app` y `hub`)
  queda igual.

Verificación:
- Rojo: `~/bin/carga-segura u3-t4 -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/Negocio/ToursPorRolTest.php` → falla.
- Verde: `~/bin/carga-segura u3-t4 -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/Negocio/ToursPorRolTest.php tests/Feature/OnboardingControllerTest.php tests/Feature/OnboardingXssTest.php tests/Feature/PoliciesDeOnboardingTest.php tests/Feature/SeederSinCuentasDemoTest.php`
  → `0 failed`.

Criterios: cada rol recibe su tour; varios roles → el de mayor jerarquía; un rol sin tour propio no hereda el de otro.

### Test `tests/Feature/Negocio/ToursPorRolTest.php`

```php
<?php

use App\Models\OnboardingTour;
use App\Models\User;
use Database\Seeders\OnboardingToursSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;

/**
 * Un tour para cada rol del panel.
 *
 * El seeder traía uno solo, para super_admin, y el respaldo «cualquier tour»
 * no aplica a la superficie del panel: administrator y user entraban sin guía.
 */
uses(RefreshDatabase::class);

function usuarioConRoles(string ...$roles): User
{
    $usuario = User::factory()->create();

    foreach ($roles as $rol) {
        $usuario->assignRole(Role::findOrCreate($rol, 'web'));
    }

    return $usuario;
}

beforeEach(function () {
    $this->withSession(['auth.two_factor_verified' => true]);

    foreach (['super_admin', 'administrator', 'user'] as $rol) {
        Role::findOrCreate($rol, 'web');
    }

    $this->seed(OnboardingToursSeeder::class);
});

it('siembra un tour activo del panel para cada rol', function (string $rol) {
    $tour = OnboardingTour::query()
        ->with('steps')
        ->where(['system' => 'admin', 'surface' => 'panel', 'role' => $rol, 'active' => true])
        ->sole();

    expect($tour->steps->count())->toBeGreaterThanOrEqual(3);

    foreach ($tour->steps as $paso) {
        expect(trim((string) $paso->title))->not->toBe('')
            ->and(trim((string) $paso->description))->not->toBe('');
    }
})->with(['super_admin', 'administrator', 'user']);

it('sembrar dos veces no duplica tours ni pasos', function () {
    $pasosAntes = OnboardingTour::query()->withCount('steps')->pluck('steps_count', 'role')->all();

    $this->seed(OnboardingToursSeeder::class);

    expect(OnboardingTour::query()->count())->toBe(3)
        ->and(OnboardingTour::query()->withCount('steps')->pluck('steps_count', 'role')->all())->toBe($pasosAntes);
});

it('cada rol recibe SU tour al entrar al panel', function (string $rol) {
    $this->actingAs(usuarioConRoles($rol))
        ->getJson(route('onboarding.tour', ['system' => 'admin', 'surface' => 'panel']))
        ->assertOk()
        ->assertJsonPath('tour.role', $rol)
        ->assertJsonPath('completed', false);
})->with(['super_admin', 'administrator', 'user']);

it('con varios roles gana el de mayor jerarquía, no el orden de la base', function (array $roles, string $esperado) {
    $this->actingAs(usuarioConRoles(...$roles))
        ->getJson(route('onboarding.tour', ['system' => 'admin', 'surface' => 'panel']))
        ->assertOk()
        ->assertJsonPath('tour.role', $esperado);
})->with([
    'user + administrator' => [['user', 'administrator'], 'administrator'],
    'administrator + user' => [['administrator', 'user'], 'administrator'],
    'user + super_admin' => [['user', 'super_admin'], 'super_admin'],
    'administrator + super_admin' => [['administrator', 'super_admin'], 'super_admin'],
]);

it('un rol sin tour propio sigue sin recibir el de otro rol en el panel', function () {
    $this->actingAs(usuarioConRoles('editor'))
        ->getJson(route('onboarding.tour', ['system' => 'admin', 'surface' => 'panel']))
        ->assertOk()
        ->assertJsonPath('tour', null);
});

it('el tour de administrator lleva a Datos del negocio y al escritorio', function () {
    $selectores = OnboardingTour::query()
        ->where(['system' => 'admin', 'role' => 'administrator'])
        ->sole()
        ->steps
        ->pluck('element_selector')
        ->filter()
        ->implode(' | ');

    expect($selectores)->toContain('datos-del-negocio');
});

it('ningún tour señala una pantalla que ese rol no ve', function () {
    // RolesSeeder entrega a administrator los permisos de páginas y widgets,
    // no los de recursos: usuarios, auditoría, guías y roles son de super_admin.
    $soloDeSuperAdmin = ['/admin/onboarding-tours', '/admin/activities', '/admin/users', 'shield', 'respaldos', 'componentes'];
    $soloDeQuienAdministra = [...$soloDeSuperAdmin, 'datos-del-negocio', 'salud-del-sistema'];

    $selectoresDe = fn (string $rol): string => OnboardingTour::query()
        ->where(['system' => 'admin', 'role' => $rol])
        ->sole()
        ->steps
        ->pluck('element_selector')
        ->filter()
        ->implode(' | ');

    foreach ($soloDeSuperAdmin as $ruta) {
        expect($selectoresDe('administrator'))->not->toContain($ruta);
    }

    foreach ($soloDeQuienAdministra as $ruta) {
        expect($selectoresDe('user'))->not->toContain($ruta);
    }
});

it('los pasos sembrados no llevan marcado', function () {
    foreach (OnboardingTour::query()->with('steps')->get() as $tour) {
        foreach ($tour->steps as $paso) {
            expect($paso->title.$paso->description)->not->toContain('<')->not->toContain('>');
        }
    }
});
```

## Verificación final

`bash $S/verificar.sh u3-primer-uso-r2 final '<comando>'` para cada uno:

1. `diff -r .superpowers/minimax/u3-primer-uso-r2/aceptacion tests/Feature/Negocio` → sin salida (los tests de aceptación
   están literales).
2. `~/bin/carga-segura u3-final -- bash .superpowers/minimax/u3-primer-uso-r2/pest.sh` → suite completa en MariaDB,
   `0 failed`.
3. `~/bin/carga-segura u3-final-pg -- env MOTOR=pgsql bash .superpowers/minimax/u3-primer-uso-r2/pest.sh tests/Feature/Negocio`
   → `0 failed` en Postgres.
4. `~/bin/carga-segura u3-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
5. `./vendor/bin/pint --test app database resources tests/Feature/Negocio` → sin cambios pendientes.
6. `~/bin/carga-segura u3-fuzzer -- red-team-fuzzer .` y
   `~/bin/carga-segura u3-upd -- universal-pattern-detector --with-semgrep .` → salida 0.

Deja además `.superpowers/minimax/u3-primer-uso-r2/reporte.md` con: qué se hizo por tarea, commits, y qué quedó sin probar
en navegador (las capturas y la parada de diseño con César las hace el arquitecto después).

## Fuera de alcance

- Guard de cliente, cuentas de cliente, tenant y membresía (U7). Páginas Inertia + React del cliente y endpoints de API
  para datos del negocio o la checklist (U3b, después de U7). `spatie/laravel-data` en el núcleo base.
- Invitaciones y bienvenida al equipo (U2), importadores y datos de ejemplo (U4), rescate de MFA (U6).
- Editar claim, bajada o servicios de la portada (no es un CMS); logo dentro de los correos; horario estructurado.
- Cambios en `config/sitio.php`, en `RolesSeeder`, en dependencias, en CI o en el preset `inertia-react`.
- Push, PR, merge o despliegue: la integración queda parada hasta que César vea el diseño.

PLAN_LISTO
