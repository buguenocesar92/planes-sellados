# Plan: modelos `Proyecto` y `Entrada` con su pantalla en el panel

Rama: `feature/proyectos-y-entradas`, creada desde `feature/fase1-filament-5-12-2` (`dd6b8ec`).
Spec: `docs/superpowers/specs/2026-11-29-backend-contenido-y-redes-design.md` §7 (en la rama
`feature/docs-portafolio-al-dia-20261130`). Las dos pantallas nuevas quedan en esta rama: César las ve antes de
integrarlas.

## Diagnóstico

- El único contenido que existe es `Caso`: `app/Models/Caso.php:29-112` (barreras en `saving`, campos bilingües
  `{es, en}`, slug estricto, scope `publicados`), `app/Filament/Resources/CasoResource.php:35-166`,
  `app/Policies/CasoPolicy.php`, `database/factories/CasoFactory.php`,
  `database/migrations/2026_11_29_234934_create_casos_table.php`.
- La normalización bilingüe (`Caso.php:86-97`) y el patrón de slug (`Caso.php:33`) son privados de `Caso`; la excepción
  `app/Support/Contenido/CasoInvalido.php` y `CasoResource::traducirErrores()` (`CasoResource.php:147-154`) llevan el
  nombre del caso. Copiarlos dos veces más dejaría tres versiones de la misma barrera.
- `database/seeders/RolesSeeder.php:116-119` y `:148` dan a `administrator` los permisos de `Caso` con una constante.
- `tests/Feature/EsquemaDiagramaTest.php:10-13` y `:22-25` vigilan columnas y claves únicas por tabla.
- Los nombres de función de ayuda de las pruebas son globales en Pest: `usuarioDeContenidoCon` ya existe en
  `tests/Feature/Contenido/CasoResourceTest.php:14` y `usuarioDeCasos` en `CasosConTotpTest.php:10`; no se pueden
  redeclarar.

## Patrones de diseño (Refactoring Guru)

No se aplica ningún patrón del catálogo. Se evaluó Template Method
(https://refactoring.guru/es/design-patterns/template-method: «cuando varias clases contienen algoritmos casi idénticos
con diferencias menores») con una clase base de contenido, y se descarta: los tres modelos comparten dos funciones
puras y un scope, no un algoritmo con pasos; un trait pequeño resuelve la duplicación (smell «Duplicate Code»,
https://refactoring.guru/es/smells/duplicate-code, tratamiento «Extract Method») sin jerarquía.

## Tarea 1 — Base común de contenido (sin cambio de comportamiento)

1. `app/Support/Contenido/ContenidoInvalido.php`: `class ContenidoInvalido extends DomainException` con el mismo
   constructor que hoy tiene `CasoInvalido` (`string $message, public readonly string $campo`).
   `CasoInvalido` pasa a `extends ContenidoInvalido`, sin cuerpo propio (conserva nombre y uso).
2. `app/Models/Concerns/EsContenidoBilingue.php` (trait) con:
   - `public static function normalizarBilingue(mixed $valor): array` — el cuerpo actual de `Caso::normalizarBilingue`;
   - `public static function slugValido(mixed $slug): bool` — `is_string` y el patrón actual `/^[a-z0-9]+(-[a-z0-9]+)*$/D`;
   - `public static function listaDeTextos(mixed $valor): array` — de un arreglo deja solo cadenas, recortadas, no
     vacías, sin repetidos, reindexadas (`list<string>`); cualquier otra cosa da `[]`;
   - `public function scopePublicados(Builder $query): Builder` — el scope actual de `Caso`.
3. `Caso` usa el trait y borra sus copias privadas (`PATRON_SLUG`, `normalizarBilingue`, `scopePublicados`). No cambia
   mensajes, campos ni el tratamiento de `stack`.
4. `app/Filament/Concerns/TraduceErroresDeContenido.php` (trait) con `public static function traducirErrores(Closure $guardar): mixed`
   igual al de `CasoResource` pero capturando `ContenidoInvalido`. `CasoResource` usa el trait y borra su método.

No hay rojo: es una extracción y las pruebas existentes son el candado.

Verde:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido`
→ en verde, sin tocar ninguna prueba.

Commit: los cuatro archivos nuevos o tocados de `app/`.

## Tarea 2 — `Proyecto`

Tabla `proyectos` (migración nueva): `id`, `slug` string único, `nombre` json, `resumen` json nullable, `cuerpo` json
nullable, `stack` json, `enlaces` json, `estado` string por omisión `borrador` con índice, `orden` unsignedInteger por
omisión `0`, `repo_fuente` string nullable, timestamps.

`app/Models/Proyecto.php` (usa `HasFactory` y `EsContenidoBilingue`; `fillable` con todas las columnas menos `id`;
casts: `nombre`, `resumen`, `cuerpo`, `stack`, `enlaces` → `array`; `estado` → `EstadoDeContenido`; `orden` → `integer`).
En `saving`, en este orden, lanzando `ContenidoInvalido(mensaje, campo)`:

1. `nombre`, `resumen`, `cuerpo` → `normalizarBilingue`; `stack` → `listaDeTextos`.
2. Slug inválido → campo `slug` (mismo mensaje que `Caso`).
3. `enlaces`: si no es arreglo → `[]`. Cada elemento debe ser un arreglo con `etiqueta` y `url` cadenas no vacías tras
   recortar; la `url` debe empezar por `https://` (comparación exacta, minúsculas) y `parse_url` debe dar un `host` no
   vacío; no puede contener espacios ni caracteres de control. Si algo falla → campo `enlaces`, mensaje
   «Cada enlace necesita etiqueta y una dirección https válida.». Se guarda como lista de `['etiqueta' => …, 'url' => …]`
   (solo esas dos claves). **Vector:** estos enlaces terminan como `href` en el sitio público; `javascript:` o `data:`
   serían XSS almacenado, por eso la barrera vive en el modelo y no en el formulario.
4. `repo_fuente`: cadena vacía → `null`; si no es `null` debe cumplir `/^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+$/D` → campo
   `repo_fuente`, mensaje «El repositorio va como dueño/nombre.».
5. `orden` negativo → campo `orden`.
6. Si `estado` es `Publicado`: debe haber `nombre` y `resumen` en al menos un mismo idioma → campo `nombre.es`, mensaje
   «Un proyecto publicado necesita nombre y resumen en al menos un idioma.».

`database/factories/ProyectoFactory.php` (borrador válido: slug único, nombre/resumen/cuerpo bilingües, `stack`
`['Laravel']`, `enlaces` `[]`, `orden` 0, `repo_fuente` null) con estado `publicado()`.

`app/Policies/ProyectoPolicy.php`: igual a `CasoPolicy` con los permisos `view_any_proyecto`, `view_proyecto`,
`create_proyecto`, `update_proyecto`, `delete_proyecto`, `delete_any_proyecto`.

`app/Filament/Resources/ProyectoResource.php` y páginas `ListProyectos`, `CreateProyecto`, `EditProyecto`, siguiendo
`CasoResource` y sus páginas: grupo «Contenido», etiqueta «Proyectos», `modelLabel` «proyecto», slug `proyectos`,
`navigationSort` 20, icono `heroicon-o-rectangle-stack`. Formulario: `slug`, `estado`, `orden` (numérico, mínimo 0),
`repo_fuente` (texto, ayuda «dueño/nombre; opcional»), `stack` (TagsInput), `enlaces` (Repeater con `etiqueta` y `url`,
ambos requeridos, `url` con `->url()`), y pestañas Español/English con `nombre`, `resumen` y `cuerpo` (MarkdownEditor
sin `attachFiles`). Tabla: nombre (es, si no en, si no slug), estado como insignia igual que en casos, `orden`
ordenable; orden por omisión `orden` ascendente; filtro por estado; acción editar; borrado en lote. Las páginas de
crear y editar envuelven el guardado con `traducirErrores` (trait de la Tarea 1).

`RolesSeeder`: constante `PERMISOS_DE_PROYECTO` junto a `PERMISOS_DE_CASO` y sumada en el mismo `array_merge`.

`tests/Feature/EsquemaDiagramaTest.php`: añadir a `ESQUEMA`
`'proyectos' => ['id', 'slug', 'nombre', 'resumen', 'cuerpo', 'stack', 'enlaces', 'estado', 'orden', 'repo_fuente'],`
y a `CLAVES_UNICAS` `['proyectos', 'slug'],`.

Pruebas de aceptación (archivos nuevos, tal cual):

`tests/Feature/Contenido/ProyectoTest.php`

```php
<?php

use App\Models\Proyecto;
use App\Support\Contenido\ContenidoInvalido;
use App\Support\Contenido\EstadoDeContenido;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('normaliza los textos bilingües y la lista de tecnologías', function () {
    $proyecto = Proyecto::factory()->create([
        'nombre' => ['es' => '  Nombre  ', 'en' => ''],
        'resumen' => null,
        'cuerpo' => ['es' => 'Texto'],
        'stack' => [' Laravel ', '', 'Laravel', 'Astro', 7],
    ]);

    expect($proyecto->fresh()->nombre)->toBe(['es' => 'Nombre', 'en' => null])
        ->and($proyecto->fresh()->resumen)->toBe(['es' => null, 'en' => null])
        ->and($proyecto->fresh()->cuerpo)->toBe(['es' => 'Texto', 'en' => null])
        ->and($proyecto->fresh()->stack)->toBe(['Laravel', 'Astro']);
});

it('rechaza un slug que no sirve de ruta', function (string $slug) {
    expect(fn () => Proyecto::factory()->create(['slug' => $slug]))->toThrow(ContenidoInvalido::class);
})->with(['Con-Mayúscula', 'con espacio', '-guion-inicial', 'doble--guion', '../escape', "salto\n"]);

it('rechaza enlaces que no son https con host', function (mixed $enlaces) {
    expect(fn () => Proyecto::factory()->create(['enlaces' => $enlaces]))->toThrow(ContenidoInvalido::class);
    expect(Proyecto::count())->toBe(0);
})->with([
    'javascript' => [[['etiqueta' => 'x', 'url' => 'javascript:alert(1)']]],
    'data' => [[['etiqueta' => 'x', 'url' => 'data:text/html,<script>1</script>']]],
    'http plano' => [[['etiqueta' => 'x', 'url' => 'http://ejemplo.cl']]],
    'mayúsculas en el esquema' => [[['etiqueta' => 'x', 'url' => 'HTTPS://ejemplo.cl']]],
    'sin host' => [[['etiqueta' => 'x', 'url' => 'https://']]],
    'con espacio' => [[['etiqueta' => 'x', 'url' => 'https://ejemplo.cl/a b']]],
    'con salto de línea' => [[['etiqueta' => 'x', 'url' => "https://ejemplo.cl/\njavascript:alert(1)"]]],
    'sin etiqueta' => [[['etiqueta' => '  ', 'url' => 'https://ejemplo.cl']]],
    'sin url' => [[['etiqueta' => 'x']]],
    'elemento que no es arreglo' => [['https://ejemplo.cl']],
]);

it('guarda los enlaces válidos solo con etiqueta y url', function () {
    $proyecto = Proyecto::factory()->create([
        'enlaces' => [['etiqueta' => ' Sitio ', 'url' => ' https://ejemplo.cl/ruta?a=1 ', 'onclick' => 'x']],
    ]);

    expect($proyecto->fresh()->enlaces)->toBe([['etiqueta' => 'Sitio', 'url' => 'https://ejemplo.cl/ruta?a=1']]);
});

it('valida el repositorio de origen', function () {
    expect(Proyecto::factory()->create(['repo_fuente' => ''])->repo_fuente)->toBeNull()
        ->and(Proyecto::factory()->create(['repo_fuente' => 'dueno/repo.nombre-1'])->repo_fuente)->toBe('dueno/repo.nombre-1');

    foreach (['solo-nombre', 'a/b/c', 'https://github.com/a/b', 'a/b c', "a/b\n"] as $malo) {
        expect(fn () => Proyecto::factory()->create(['repo_fuente' => $malo]))->toThrow(ContenidoInvalido::class);
    }
});

it('no acepta un orden negativo', function () {
    expect(fn () => Proyecto::factory()->create(['orden' => -1]))->toThrow(ContenidoInvalido::class);
});

it('no deja publicar sin nombre y resumen en un mismo idioma', function () {
    expect(fn () => Proyecto::factory()->publicado()->create([
        'nombre' => ['es' => 'Solo nombre', 'en' => null],
        'resumen' => ['es' => null, 'en' => 'Only summary'],
    ]))->toThrow(ContenidoInvalido::class);
});

it('deja guardar un borrador incompleto y el scope publicados lo deja fuera', function () {
    Proyecto::factory()->create(['slug' => 'borrador', 'resumen' => null, 'cuerpo' => null]);
    Proyecto::factory()->publicado()->create(['slug' => 'visible']);
    Proyecto::factory()->publicado()->create(['slug' => 'archivado'])
        ->update(['estado' => EstadoDeContenido::Archivado]);

    expect(Proyecto::publicados()->pluck('slug')->all())->toBe(['visible']);
});
```

`tests/Feature/Contenido/ProyectoResourceTest.php`

```php
<?php

use App\Filament\Resources\ProyectoResource;
use App\Filament\Resources\ProyectoResource\Pages\CreateProyecto;
use App\Filament\Resources\ProyectoResource\Pages\ListProyectos;
use App\Models\Proyecto;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Filament\Forms\Components\Repeater;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

function usuarioDeProyectosCon(array $permisos, bool $conTotp = true): User
{
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', ...$permisos] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }
    session(['auth.two_factor_verified' => true]);

    return $conTotp ? conAppDeAutenticacion($usuario) : $usuario;
}

it('sin permiso no entra a la lista ni la ve en el menú', function () {
    $this->actingAs(usuarioDeProyectosCon([]));

    $this->get(ProyectoResource::getUrl('index'))->assertForbidden();
    expect(ProyectoResource::canViewAny())->toBeFalse();
});

it('sin TOTP configurado la lista no se muestra: manda a configurarlo', function () {
    $this->actingAs(usuarioDeProyectosCon(['view_any_proyecto'], conTotp: false));

    $this->get(ProyectoResource::getUrl('index'))->assertRedirect();
});

it('con permiso ve la lista con los proyectos', function () {
    $this->actingAs(usuarioDeProyectosCon(['view_any_proyecto']));
    $proyecto = Proyecto::factory()->create(['nombre' => ['es' => 'Proyecto visible', 'en' => null]]);

    $this->get(ProyectoResource::getUrl('index'))->assertOk();
    Livewire::test(ListProyectos::class)->assertCanSeeTableRecords([$proyecto])->assertSee('Proyecto visible');
});

it('crea un proyecto con enlaces desde el formulario', function () {
    $this->actingAs(usuarioDeProyectosCon(['view_any_proyecto', 'create_proyecto']));
    $deshacer = Repeater::fake();

    Livewire::test(CreateProyecto::class)
        ->fillForm([
            'slug' => 'proyecto-nuevo',
            'estado' => 'borrador',
            'orden' => 3,
            'repo_fuente' => 'dueno/repo',
            'stack' => ['Laravel'],
            'enlaces' => [['etiqueta' => 'Sitio', 'url' => 'https://ejemplo.cl']],
            'nombre' => ['es' => 'Nombre', 'en' => 'Name'],
            'resumen' => ['es' => 'Resumen', 'en' => null],
            'cuerpo' => ['es' => 'Texto', 'en' => null],
        ])
        ->call('create')
        ->assertHasNoFormErrors();

    $deshacer();

    $proyecto = Proyecto::where('slug', 'proyecto-nuevo')->firstOrFail();
    expect($proyecto->nombre)->toBe(['es' => 'Nombre', 'en' => 'Name'])
        ->and($proyecto->orden)->toBe(3)
        ->and($proyecto->enlaces)->toBe([['etiqueta' => 'Sitio', 'url' => 'https://ejemplo.cl']]);
});

it('publicar sin resumen es un error de formulario, no un 500', function () {
    $this->actingAs(usuarioDeProyectosCon(['view_any_proyecto', 'create_proyecto']));

    Livewire::test(CreateProyecto::class)
        ->fillForm([
            'slug' => 'sin-resumen',
            'estado' => 'publicado',
            'nombre' => ['es' => 'Nombre', 'en' => null],
            'resumen' => ['es' => null, 'en' => null],
        ])
        ->call('create')
        ->assertHasFormErrors(['nombre.es']);

    expect(Proyecto::where('slug', 'sin-resumen')->exists())->toBeFalse();
});

it('no publica proyectos por la API headless', function () {
    expect(config('headless.allowed_resources'))->not->toContain('proyectos');
});

it('da a administrator los seis permisos de Proyecto y no al rol user', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    Artisan::call('shield:generate', ['--all' => true, '--option' => 'permissions', '--panel' => 'admin', '--no-interaction' => true]);
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    foreach (['view_any_proyecto', 'view_proyecto', 'create_proyecto', 'update_proyecto', 'delete_proyecto', 'delete_any_proyecto'] as $permiso) {
        expect(Role::findByName('administrator', 'web')->hasPermissionTo($permiso))->toBeTrue("administrator sin {$permiso}");
        expect(Role::findByName('user', 'web')->hasPermissionTo($permiso))->toBeFalse("user con {$permiso}");
    }
});
```

Si la API de pruebas del `Repeater` instalada (Filament 5.12.2, mirar `vendor/filament/forms`) exige otra preparación
que `Repeater::fake()`, se ajusta **solo esa preparación**, no las aserciones, y se anota en el reporte.

Rojo (con las dos pruebas escritas y sin el código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido/ProyectoTest.php tests/Feature/Contenido/ProyectoResourceTest.php`
→ falla.

Verde: el mismo comando → en verde. Y
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/EsquemaDiagramaTest.php`
→ en verde con `proyectos` en el conjunto de datos.

Commit: migración, modelo, fábrica, policy, recurso y páginas, seeder, las tres pruebas.

## Tarea 3 — `Entrada` (bitácora)

Tabla `entradas`: `id`, `slug` string único, `titulo` json, `resumen` json nullable, `cuerpo` json, `etiquetas` json,
`estado` string por omisión `borrador` con índice, `publicado_en` date nullable, timestamps.

`app/Models/Entrada.php` (mismos traits; casts: `titulo`, `resumen`, `cuerpo`, `etiquetas` → `array`; `estado` →
`EstadoDeContenido`; `publicado_en` → `date`). En `saving`: normaliza `titulo`, `resumen`, `cuerpo`; `etiquetas` →
`listaDeTextos`; slug inválido → campo `slug`; si `Publicado`: sin `publicado_en` → campo `publicado_en`, mensaje
«Una entrada publicada necesita fecha de publicación.»; sin título y cuerpo en un mismo idioma → campo `titulo.es`,
mensaje «Una entrada publicada necesita título y cuerpo en al menos un idioma.».

`EntradaFactory` (con `publicado()`, fecha `2026-11-01`), `EntradaPolicy` (permisos `*_entrada`),
`EntradaResource` con páginas `ListEntradas`, `CreateEntrada`, `EditEntrada`: grupo «Contenido», etiqueta «Bitácora»,
`modelLabel` «entrada», `pluralModelLabel` «Bitácora», slug `entradas`, `navigationSort` 30, icono
`heroicon-o-pencil-square`. Formulario: `slug`, `estado`, `publicado_en` (ayuda «Obligatoria para publicar.»),
`etiquetas` (TagsInput) y pestañas con `titulo`, `resumen`, `cuerpo`. Tabla como la de casos sin categoría.
`RolesSeeder`: constante `PERMISOS_DE_ENTRADA`, sumada igual.

`EsquemaDiagramaTest`: `'entradas' => ['id', 'slug', 'titulo', 'resumen', 'cuerpo', 'etiquetas', 'estado', 'publicado_en'],`
y `['entradas', 'slug'],`.

Pruebas de aceptación (archivos nuevos, tal cual):

`tests/Feature/Contenido/EntradaTest.php`

```php
<?php

use App\Models\Entrada;
use App\Support\Contenido\ContenidoInvalido;
use App\Support\Contenido\EstadoDeContenido;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('normaliza los textos bilingües y las etiquetas', function () {
    $entrada = Entrada::factory()->create([
        'titulo' => ['es' => '  Título  ', 'en' => ''],
        'resumen' => null,
        'etiquetas' => [' laravel ', 'laravel', '', 'astro', null],
    ]);

    expect($entrada->fresh()->titulo)->toBe(['es' => 'Título', 'en' => null])
        ->and($entrada->fresh()->resumen)->toBe(['es' => null, 'en' => null])
        ->and($entrada->fresh()->etiquetas)->toBe(['laravel', 'astro']);
});

it('rechaza un slug que no sirve de ruta', function (string $slug) {
    expect(fn () => Entrada::factory()->create(['slug' => $slug]))->toThrow(ContenidoInvalido::class);
})->with(['Con-Mayúscula', 'con espacio', 'doble--guion', '../escape']);

it('no deja publicar sin fecha', function () {
    expect(fn () => Entrada::factory()->create([
        'estado' => EstadoDeContenido::Publicado,
        'publicado_en' => null,
    ]))->toThrow(ContenidoInvalido::class);
});

it('no deja publicar sin un idioma completo', function () {
    expect(fn () => Entrada::factory()->publicado()->create([
        'titulo' => ['es' => 'Solo título', 'en' => null],
        'cuerpo' => ['es' => null, 'en' => 'Only body'],
    ]))->toThrow(ContenidoInvalido::class);
});

it('el scope publicados deja fuera borradores y archivados', function () {
    Entrada::factory()->publicado()->create(['slug' => 'visible']);
    Entrada::factory()->create(['slug' => 'borrador', 'cuerpo' => null]);
    Entrada::factory()->publicado()->create(['slug' => 'archivada'])
        ->update(['estado' => EstadoDeContenido::Archivado]);

    expect(Entrada::publicados()->pluck('slug')->all())->toBe(['visible']);
});
```

`tests/Feature/Contenido/EntradaResourceTest.php`

```php
<?php

use App\Filament\Resources\EntradaResource;
use App\Filament\Resources\EntradaResource\Pages\CreateEntrada;
use App\Filament\Resources\EntradaResource\Pages\ListEntradas;
use App\Models\Entrada;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

function usuarioDeEntradasCon(array $permisos, bool $conTotp = true): User
{
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', ...$permisos] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }
    session(['auth.two_factor_verified' => true]);

    return $conTotp ? conAppDeAutenticacion($usuario) : $usuario;
}

it('sin permiso no entra a la lista ni la ve en el menú', function () {
    $this->actingAs(usuarioDeEntradasCon([]));

    $this->get(EntradaResource::getUrl('index'))->assertForbidden();
    expect(EntradaResource::canViewAny())->toBeFalse();
});

it('sin TOTP configurado la lista no se muestra: manda a configurarlo', function () {
    $this->actingAs(usuarioDeEntradasCon(['view_any_entrada'], conTotp: false));

    $this->get(EntradaResource::getUrl('index'))->assertRedirect();
});

it('con permiso ve la lista con las entradas', function () {
    $this->actingAs(usuarioDeEntradasCon(['view_any_entrada']));
    $entrada = Entrada::factory()->create(['titulo' => ['es' => 'Entrada visible', 'en' => null]]);

    $this->get(EntradaResource::getUrl('index'))->assertOk();
    Livewire::test(ListEntradas::class)->assertCanSeeTableRecords([$entrada])->assertSee('Entrada visible');
});

it('crea una entrada bilingüe desde el formulario', function () {
    $this->actingAs(usuarioDeEntradasCon(['view_any_entrada', 'create_entrada']));

    Livewire::test(CreateEntrada::class)
        ->fillForm([
            'slug' => 'entrada-nueva',
            'estado' => 'borrador',
            'etiquetas' => ['laravel'],
            'titulo' => ['es' => 'Título', 'en' => 'Title'],
            'resumen' => ['es' => 'Resumen', 'en' => null],
            'cuerpo' => ['es' => 'Texto', 'en' => 'Text'],
        ])
        ->call('create')
        ->assertHasNoFormErrors();

    $entrada = Entrada::where('slug', 'entrada-nueva')->firstOrFail();
    expect($entrada->titulo)->toBe(['es' => 'Título', 'en' => 'Title'])
        ->and($entrada->etiquetas)->toBe(['laravel']);
});

it('publicar sin fecha es un error de formulario, no un 500', function () {
    $this->actingAs(usuarioDeEntradasCon(['view_any_entrada', 'create_entrada']));

    Livewire::test(CreateEntrada::class)
        ->fillForm([
            'slug' => 'sin-fecha',
            'estado' => 'publicado',
            'publicado_en' => null,
            'titulo' => ['es' => 'Título', 'en' => null],
            'cuerpo' => ['es' => 'Texto', 'en' => null],
        ])
        ->call('create')
        ->assertHasFormErrors(['publicado_en']);

    expect(Entrada::where('slug', 'sin-fecha')->exists())->toBeFalse();
});

it('no publica entradas por la API headless', function () {
    expect(config('headless.allowed_resources'))->not->toContain('entradas');
});

it('da a administrator los seis permisos de Entrada y no al rol user', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    Artisan::call('shield:generate', ['--all' => true, '--option' => 'permissions', '--panel' => 'admin', '--no-interaction' => true]);
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    foreach (['view_any_entrada', 'view_entrada', 'create_entrada', 'update_entrada', 'delete_entrada', 'delete_any_entrada'] as $permiso) {
        expect(Role::findByName('administrator', 'web')->hasPermissionTo($permiso))->toBeTrue("administrator sin {$permiso}");
        expect(Role::findByName('user', 'web')->hasPermissionTo($permiso))->toBeFalse("user con {$permiso}");
    }
});
```

Rojo (pruebas escritas, sin código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido/EntradaTest.php tests/Feature/Contenido/EntradaResourceTest.php`
→ falla.

Verde: el mismo comando → en verde. Y
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido tests/Feature/EsquemaDiagramaTest.php`
→ en verde.

Commit: como en la Tarea 2.

## Tarea final — Verificación completa

La registra el arquitecto con `verificar.sh proyectos-y-entradas final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde.
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `red-team-fuzzer --base develop .` y `universal-pattern-detector --base develop --with-semgrep .` → sin hallazgos altos.
5. `git status --porcelain` vacío.

## Reglas para el constructor

- Un commit por tarea, en español, sin atribución a IA: `PHPSTAN_HOOK_OMITIR=1 git commit --only -- <rutas>`
  (archivos nuevos: `git add -N` antes). Sin push ni PR. No cambiar de rama ni tocar otras ramas.
- No leer ni modificar `.env` ni `auth.json`. No añadir dependencias.
- Comandos PHP con `docker compose exec -T app …`; `artisan make:*` con `--no-interaction`. Mirar la API real de
  Filament 5.12 en `vendor/` antes de escribirla. Formato con `./vendor/bin/pint --dirty`.
- **No correr `shield:generate` contra la base de desarrollo ni commitear lo que regenere** (borra métodos propios de
  las policies, `.ai/rules/policies.md`): las policies se escriben a mano; las pruebas lo corren contra `sistema_test`.
- No correr la suite completa ni los escáneres. PHPStan solo sobre los archivos tocados, si se usa. Las verificaciones
  van en primer plano con `verificar.sh proyectos-y-entradas <N> [--rojo] '<comando literal de este plan>'`.
- No borrar pruebas ni cambiar aserciones existentes. Las pruebas de este plan se escriben tal cual; si una aserción
  resulta incumplible, se reporta con la salida literal y no se debilita.
- No levantar, recrear ni borrar contenedores o volúmenes. No usar variables `CARGA_*`. Un solo trabajo pesado a la vez.
- No tocar la skill, este plan ni `verificacion.txt`.
- Lo que no se pueda cumplir va a `.superpowers/minimax/proyectos-y-entradas/reporte.md` con evidencia.

## Fuera de alcance

- Exportar proyectos y entradas en la instantánea (cambia el contrato con el sitio: plan aparte).
- `Medio`, CV e `Hito`. Rutas nuevas del sitio.
- Integración a `develop`, push y PR (las pantallas las ve César antes).

PLAN_LISTO
