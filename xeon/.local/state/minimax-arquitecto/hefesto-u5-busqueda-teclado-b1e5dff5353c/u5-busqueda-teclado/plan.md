# Plan u5-busqueda-teclado — búsqueda global viva, acciones masivas en Actions y hoja de atajos

Repo: `hefesto-scaffold` (entidad Hefesto) · Worktree `~/ai-worktrees/hefesto-u5-busqueda-teclado` · Rama
`feature/u5-busqueda-teclado` (desde `origin/develop` a62d497) · Spec:
`docs/superpowers/specs/2026-11-29-u5-busqueda-teclado-design.md` (léela antes de empezar: decisiones y superficies).

Objetivo: que Ctrl/⌘+K encuentre registros de verdad respetando policies, que un candado obligue a cada Resource a
decidir si entra a la búsqueda, que la tabla de usuarios tenga «Asignar rol» y «Exportar selección» apoyadas en
Actions de dominio reutilizables, y que el panel tenga cuatro atajos de teclado con su hoja `?`.

Reglas para el constructor:
- Código, clases y métodos nuevos en inglés (salvo donde el archivo vecino ya usa español); textos al usuario y
  comentarios en español. `declare(strict_types=1)` en los archivos PHP nuevos de `app/`.
- Los tests de aceptación de abajo se copian **literales** a las rutas indicadas. No se editan para que pasen. Única
  excepción: si un test falla por el nombre o la firma de un helper de pruebas de Filament/Livewire (no por
  comportamiento), se ajusta solo esa llamada y se anota en `reporte.md` qué se cambió y por qué. Si un test parece
  contradecir la spec, se deja `bloqueo.md` con el motivo.
- Pest SIEMPRE con `bash .superpowers/minimax/u5-busqueda-teclado/pest.sh <rutas>` (PostgreSQL 17 propio del carril;
  con `U5_DB=mariadb` delante, MariaDB 11 propia) y por `~/bin/carga-segura`. PHPStan y Pint con
  `bash .superpowers/minimax/u5-busqueda-teclado/php.sh …`. Nada pesado si `free -g` da < 8 GB disponibles o la carga
  pasa de 30.
- Cada verificación se registra con `bash $S/verificar.sh u5-busqueda-teclado <N|final> '<comando>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- Commit por tarea: `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en
  español con el porqué, sin atribución a IA. Nunca push, PR ni merge. No leer `.env`. Nunca `git stash`.
- Sin dependencias nuevas de Composer ni de npm. Sin Vue ni jQuery. Alpine, solo el que trae Livewire.
- No tocar `app/Policies/UserPolicy.php`, `app/Support/GuardaDeRolAdministrador.php` ni el formulario de
  `UserResource` (zona del carril U2).

## Diagnóstico

- `app/Providers/Filament/AdminPanelProvider.php:89` define `->globalSearchKeyBindings(['command+k', 'ctrl+k'])`, pero
  ningún Resource declara `$recordTitleAttribute` ni `getGloballySearchableAttributes()`:
  `app/Filament/Resources/UserResource.php:31-47`, `OnboardingTourResource.php:29-45`, `ActivityResource.php:15-31`,
  `HeadlessApiTokenResource.php:24-40`.
- Filament 5.11.0 instalado, `vendor/filament/filament/src/Resources/Resource/Concerns/HasGlobalSearch.php`:
  - `:38-52` `canGloballySearch()` = `$isGloballySearchable && count(getGloballySearchableAttributes()) && canAccess()`;
  - `:57-66` sin `$recordTitleAttribute` los atributos son `[]` → la búsqueda no devuelve nada;
  - `:90-124` `getGlobalSearchResultUrl()`: a quien puede ver pero no editar le arma `?tableAction=view`, acción que
    la tabla de usuarios no tiene (`UserResource.php:141`);
  - `:133-162` un resultado sin URL se descarta; `:126-129` límite por `$globalSearchResultsLimit` (50 de fábrica);
  - `:264-267` `getGlobalSearchEloquentQuery()` es el punto para el `with()`.
- `vendor/filament/filament/src/GlobalSearch/Providers/DefaultGlobalSearchProvider.php:12-38`: categoría =
  `getPluralModelLabel()` («Usuarios», «Tours de onboarding»).
- Policies: `app/Policies/UserPolicy.php:34-49` (`update` niega al delegado la cuenta de un super_admin y la propia);
  `OnboardingTour` y `Activity` se registran a mano en `app/Providers/AppServiceProvider.php:275-282`.
- Acciones masivas: solo borrar (`UserResource.php:142` y `:181-195`; `OnboardingTourResource.php:107-111`).
- Roles: el formulario solo restringe el rol que lo puede todo (`UserResource.php:115-116`); la guarda de modelo vive en
  `app/Support/GuardaDeRolAdministrador.php:42-61` y depende de `auth()->user()`. La anotación de auditoría de roles
  está en `UserResource.php:236-255` (`activity()->…->log('cambio de roles')`).
- `App\Models\User` (`app/Models/User.php:103-125`): `$hidden` = `password`, `remember_token`, `two_factor_code`;
  `direccion` es dato personal y no se muestra en la tabla.
- No existen `app/Actions` ni `app/Data`; `spatie/laravel-data` no está en `composer.json`.
- Panel: el botón «Ayuda» se dibuja en `AdminPanelProvider.php:120-147` (hook `USER_MENU_BEFORE`); los scripts del
  cuerpo llevan `data-navigate-once` por `->spa()` (`:77-86`, `:184-188`). Estáticos sin compilar:
  `public/css/panel.css` (se enlaza en `:174-177` con `App\Support\AssetVersionado`) y `public/js/onboarding.js`.
  La CSP del panel permite scripts de `'self'` (`app/Support/Csp/PoliticaDelPanel.php:36`).
- Kit `hefesto/laravel-ui` 0.1.0: `vendor/hefesto/laravel-ui/resources/views/components/modal.blade.php` — diálogo
  accesible (Alpine + Focus), se abre con el evento de ventana `hf-modal-open` y `detail.id`, cierra con Esc y devuelve
  el foco; pensado para funcionar dentro de un panel Filament.
- Tests: Pest extiende `Tests\TestCase` en `tests/Feature` y `tests/Generador` (`tests/Pest.php:16-18`); `TestCase`
  hace `withoutVite()`. Patrón de test de acción masiva: `tests/Feature/UserResourceEliminacionTest.php:44-60`
  (`livewire(ListUsers::class)->callTableBulkAction('delete', [$registro])`). Patrón de página del panel:
  `tests/Feature/EscritorioTest.php:19-38` (`config()->set('mfa.enabled', false)`).
- `tests/Feature` viaja al proyecto generado; `tests/Generador` no (`tests/Generador/LosCandadosDelNucleoNoViajanTest.php`).
  El candado de búsqueda va en `tests/Feature` a propósito.
- Motor de base: `config/database.php:26` cae a `mariadb`; Hefesto usa PostgreSQL por omisión. El carril prueba en los
  dos (`pest.sh`).
- Versiones: PHP 8.4, Laravel 13.42, Filament 5.11.0, Livewire 4.4.8, Pest 4.7.8, Larastan nivel 8 (`phpstan.neon:5`,
  analiza `app`), spatie/laravel-permission 7.4.2, spatie/laravel-activitylog 4.12.3.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son dos operaciones de dominio de un solo paso (asignar un rol,
  armar un CSV), un escritor de CSV sin estado y un intérprete de teclas de cuatro casos. Las Actions son clases de
  servicio de un método (`handle`) para que Filament, la futura app Inertia y la API llamen a lo mismo; no se encolan,
  no se deshacen ni se componen, que es cuando Command paga su costo. No hay variantes intercambiables (Strategy) ni
  familias de objetos (Factory). Agregar un patrón acá sería estructura sin problema que resolver.

## Tarea 1 — Búsqueda global en los recursos y candado que la exige

Archivos:
- Editar `app/Filament/Resources/UserResource.php`:
  - `protected static ?string $recordTitleAttribute = 'name';`
  - `protected static int $globalSearchResultsLimit = 8;`
  - `getGloballySearchableAttributes(): array` → `['name', 'email']`
  - `getGlobalSearchEloquentQuery(): Builder` → `parent::getGlobalSearchEloquentQuery()->with('roles')`
  - `getGlobalSearchResultDetails(Model $record): array` → `['Correo' => email, 'Roles' => nombres separados por ', ']`
  - `getGlobalSearchResultUrl(Model $record): ?string` → la página `edit` solo si `static::canEdit($record)`; si no, `null`.
- Editar `app/Filament/Resources/OnboardingTourResource.php`: `$recordTitleAttribute = 'name'`,
  `$globalSearchResultsLimit = 8`, `getGloballySearchableAttributes()` → `['name']`, detalle
  `['Rol' => role, 'Superficie' => etiqueta]`. La etiqueta de superficie sale del mismo mapa que usa el `Select` del
  formulario (`:69-73`): extraerlo a un método estático y usarlo en los dos lados.
- Editar `app/Filament/Resources/ActivityResource.php` y `HeadlessApiTokenResource.php`:
  `protected static bool $isGloballySearchable = false;` con un comentario que diga por qué (spec §3.1).
- Crear `tests/Feature/BusquedaGlobalTest.php` y `tests/Feature/BusquedaGlobalDeRecursosTest.php` (literales, abajo).

`tests/Feature/BusquedaGlobalTest.php`:

```php
<?php

use App\Filament\Resources\ActivityResource;
use App\Filament\Resources\HeadlessApiTokenResource;
use App\Filament\Resources\OnboardingTourResource;
use App\Filament\Resources\UserResource;
use App\Models\OnboardingTour;
use App\Models\User;
use Filament\Facades\Filament;
use Filament\GlobalSearch\GlobalSearchResult;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

/**
 * La búsqueda global del panel (Ctrl/⌘ + K).
 *
 * El atajo estaba definido en «AdminPanelProvider» y no buscaba nada: ningún
 * recurso declaraba qué atributo mostrar ni por cuáles buscar, y Filament sin
 * eso no tiene con qué. Estas pruebas la ejercitan por el mismo proveedor que
 * usa el campo del panel, con cuentas de distinto rol, porque un buscador que
 * cruza todos los recursos es el camino más corto para ver lo que una pantalla
 * no te deja ver.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Filament::setCurrentPanel(Filament::getPanel('admin'));

    Role::findOrCreate('super_admin', 'web');

    foreach (['access_panel_admin', 'view_any_user', 'view_user', 'update_user'] as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    $encargado = Role::findOrCreate('encargado_de_personal', 'web');
    $encargado->givePermissionTo(['access_panel_admin', 'view_any_user', 'view_user', 'update_user']);

    $lector = Role::findOrCreate('lector', 'web');
    $lector->givePermissionTo(['access_panel_admin']);

    $this->jefatura = User::factory()->create(['name' => 'Julia Jefatura', 'email' => 'julia@hefesto.test']);
    $this->jefatura->assignRole('super_admin');

    $this->delegado = User::factory()->create(['name' => 'Diego Delegado', 'email' => 'diego@hefesto.test']);
    $this->delegado->assignRole($encargado);

    $this->lector = User::factory()->create(['name' => 'Laura Lectora', 'email' => 'laura@hefesto.test']);
    $this->lector->assignRole($lector);

    $this->buscada = User::factory()->create(['name' => 'Marta Buscada', 'email' => 'marta.buscada@ejemplo.test']);
    $this->buscada->assignRole($encargado);

    // Lo que ve quien escribe en el campo: categoría => títulos, por el mismo
    // proveedor que usa el panel.
    $this->buscar = function (string $texto): array {
        $resultados = Filament::getPanel('admin')->getGlobalSearchProvider()?->getResults($texto);

        return collect($resultados?->getCategories() ?? [])
            ->map(fn ($grupo): array => collect($grupo)
                ->map(fn (GlobalSearchResult $resultado): string => (string) $resultado->title)
                ->values()
                ->all())
            ->all();
    };
});

it('encuentra una cuenta por nombre y por correo', function () {
    $this->actingAs($this->jefatura);

    expect(($this->buscar)('Marta'))->toBe(['Usuarios' => ['Marta Buscada']])
        ->and(($this->buscar)('marta.buscada@ejemplo'))->toBe(['Usuarios' => ['Marta Buscada']]);
});

it('el resultado lleva a la ficha y muestra correo y roles', function () {
    $this->actingAs($this->jefatura);

    $resultado = UserResource::getGlobalSearchResults('Marta')->first();

    expect($resultado)->toBeInstanceOf(GlobalSearchResult::class)
        ->and($resultado->url)->toBe(UserResource::getUrl('edit', ['record' => $this->buscada]))
        ->and($resultado->details)->toBe([
            'Correo' => 'marta.buscada@ejemplo.test',
            'Roles' => 'encargado_de_personal',
        ]);
});

it('solo busca por nombre y correo, nunca por un dato reservado', function () {
    $this->buscada->forceFill([
        'two_factor_code' => '987654',
        'direccion' => 'Pasaje Reservado 4821',
    ])->save();

    $this->actingAs($this->jefatura);

    expect(UserResource::getGloballySearchableAttributes())->toBe(['name', 'email'])
        ->and(($this->buscar)('987654'))->toBe([])
        ->and(($this->buscar)('Pasaje Reservado'))->toBe([]);
});

it('un delegado no encuentra por la búsqueda las cuentas que no puede administrar', function () {
    // «UserPolicy::update» le niega al delegado la cuenta de un super_admin y
    // la suya propia. Si el buscador se las mostrara, sería la forma de llegar
    // a lo que la tabla no le deja tocar.
    $this->actingAs($this->delegado);

    expect(($this->buscar)('Julia'))->toBe([])
        ->and(($this->buscar)('Diego'))->toBe([])
        ->and(($this->buscar)('Marta'))->toBe(['Usuarios' => ['Marta Buscada']]);
});

it('quien no puede ver la lista de usuarios no encuentra a nadie', function () {
    $this->actingAs($this->lector);

    expect(UserResource::canGloballySearch())->toBeFalse()
        ->and(($this->buscar)('Marta'))->toBe([])
        ->and(($this->buscar)('hefesto.test'))->toBe([]);
});

it('no hace una consulta por resultado', function () {
    $this->actingAs($this->jefatura);

    $consultas = 0;
    DB::listen(function () use (&$consultas): void {
        $consultas++;
    });

    $contar = function (string $texto) use (&$consultas): int {
        $antes = $consultas;
        UserResource::getGlobalSearchResults($texto)->all();

        return $consultas - $antes;
    };

    User::factory()->count(2)->create(['name' => 'Lote Chico'])
        ->each(fn (User $cuenta) => $cuenta->assignRole('encargado_de_personal'));
    User::factory()->count(7)->create(['name' => 'Lote Grande'])
        ->each(fn (User $cuenta) => $cuenta->assignRole('encargado_de_personal'));

    // La primera pasada calienta la caché de permisos; no se mide.
    $contar('Lote Chico');

    expect($contar('Lote Grande'))->toBe($contar('Lote Chico'));
});

it('muestra a lo más ocho resultados por recurso', function () {
    User::factory()->count(12)->create(['name' => 'Cuenta Repetida']);

    $this->actingAs($this->jefatura);

    expect(($this->buscar)('Cuenta Repetida')['Usuarios'] ?? [])->toHaveCount(8);
});

it('encuentra un tour por su nombre, solo para quien puede administrarlo', function () {
    $tour = OnboardingTour::create([
        'name' => 'Bienvenida al panel',
        'system' => 'default',
        'role' => 'super_admin',
        'surface' => 'panel',
        'active' => true,
    ]);

    $this->actingAs($this->jefatura);

    $resultado = OnboardingTourResource::getGlobalSearchResults('Bienvenida')->first();

    expect(($this->buscar)('Bienvenida'))->toBe(['Tours de onboarding' => ['Bienvenida al panel']])
        ->and($resultado->url)->toBe(OnboardingTourResource::getUrl('edit', ['record' => $tour]))
        ->and($resultado->details)->toBe(['Rol' => 'super_admin', 'Superficie' => 'Panel de administración']);

    $this->actingAs($this->delegado);

    expect(($this->buscar)('Bienvenida'))->toBe([]);
});

it('la auditoría y los tokens no entran a la búsqueda global', function () {
    activity()->log('acceso reservado de prueba');

    $this->actingAs($this->jefatura);

    expect(ActivityResource::canGloballySearch())->toBeFalse()
        ->and(HeadlessApiTokenResource::canGloballySearch())->toBeFalse()
        ->and(($this->buscar)('reservado'))->toBe([]);
});
```

`tests/Feature/BusquedaGlobalDeRecursosTest.php`:

```php
<?php

use App\Filament\Resources\ActivityResource;
use App\Filament\Resources\HeadlessApiTokenResource;
use App\Filament\Resources\OnboardingTourResource;
use App\Filament\Resources\UserResource;
use App\Models\User;
use Filament\Facades\Filament;
use Filament\Resources\Resource;
use Illuminate\Support\Facades\Gate;

/**
 * Candado: todo recurso del panel decide POR ESCRITO si entra a la búsqueda
 * global (Ctrl/⌘ + K).
 *
 * El atajo estuvo meses definido sin buscar nada, porque Filament no avisa
 * cuando un recurso no declara su título: simplemente no lo busca. Este test
 * viaja al sistema generado (por eso vive en tests/Feature) y falla cuando un
 * recurso nuevo no decide. Hay dos respuestas válidas, las dos en la propia
 * clase del recurso:
 *
 *   a) entra:    protected static ?string $recordTitleAttribute = 'nombre';
 *                public static function getGloballySearchableAttributes(): array
 *   b) no entra: protected static bool $isGloballySearchable = false;
 *                (con un comentario que diga por qué)
 *
 * Y si entra, no puede buscar por datos reservados, su modelo necesita policy
 * y tiene que haber una página a la que llevar el resultado.
 */

/**
 * @param  class-string<Resource>  $recurso
 * @return list<string> Lo que le falta al recurso; vacío si está en regla.
 */
function problemasDeBusquedaGlobal(string $recurso): array
{
    $clase = new ReflectionClass($recurso);
    $esPropia = fn (string $propiedad): bool => $clase->getProperty($propiedad)->getDeclaringClass()->getName() === $recurso;

    if ($esPropia('isGloballySearchable') && $clase->getProperty('isGloballySearchable')->getValue() === false) {
        return [];
    }

    $titulo = $esPropia('recordTitleAttribute') ? $clase->getProperty('recordTitleAttribute')->getValue() : null;
    $declaraAtributos = $clase->getMethod('getGloballySearchableAttributes')->getDeclaringClass()->getName() === $recurso;

    if (blank($titulo) || ! $declaraAtributos) {
        return ["{$recurso} no decide si entra a la búsqueda global: declara \$recordTitleAttribute y getGloballySearchableAttributes(), o \$isGloballySearchable = false con el motivo."];
    }

    $problemas = [];
    $modelo = $recurso::getModel();
    $instancia = new $modelo;
    $ocultos = $instancia->getHidden();
    $conversiones = $instancia->getCasts();

    $atributos = collect($recurso::getGloballySearchableAttributes())->flatten()->push($titulo)->unique()->values();

    foreach ($atributos as $atributo) {
        $columna = (string) str((string) $atributo)->afterLast('.');
        $esRelacion = str_contains((string) $atributo, '.');

        $nombreReservado = preg_match('/pass|token|secret|hash|remember|two_factor|clave|codigo|(^|_)code$|(^|_)key$/i', $columna) === 1;
        $oculto = ! $esRelacion && in_array($columna, $ocultos, true);
        $cifrado = ! $esRelacion && preg_match('/encrypt|hashed/i', (string) ($conversiones[$columna] ?? '')) === 1;

        if ($nombreReservado || $oculto || $cifrado) {
            $problemas[] = "{$recurso} busca por «{$atributo}», que es un dato reservado (oculto, cifrado o con nombre de secreto).";
        }
    }

    if (Gate::getPolicyFor($modelo) === null) {
        $problemas[] = "{$recurso} entra a la búsqueda global y su modelo {$modelo} no tiene policy: Filament lo dejaría abierto.";
    }

    $urlPropia = $clase->getMethod('getGlobalSearchResultUrl')->getDeclaringClass()->getName() === $recurso;

    if (! $urlPropia && ! $recurso::hasPage('edit') && ! $recurso::hasPage('view')) {
        $problemas[] = "{$recurso} entra a la búsqueda global sin página «edit» ni «view»: sus resultados se descartan en silencio.";
    }

    return $problemas;
}

/** Un recurso que nadie decidió: el caso que dejó el atajo muerto. */
final class RecursoDePruebaSinDecidir extends Resource
{
    protected static ?string $model = User::class;
}

/** Un recurso que busca por el código del segundo factor. */
final class RecursoDePruebaQueBuscaUnSecreto extends Resource
{
    protected static ?string $model = User::class;

    protected static ?string $recordTitleAttribute = 'name';

    public static function getGloballySearchableAttributes(): array
    {
        return ['name', 'two_factor_code'];
    }
}

/** Un recurso que dijo que no, por escrito. */
final class RecursoDePruebaFueraDeLaBusqueda extends Resource
{
    protected static ?string $model = User::class;

    protected static bool $isGloballySearchable = false;
}

beforeEach(function () {
    Filament::setCurrentPanel(Filament::getPanel('admin'));
});

it('cada recurso del panel decide por escrito si entra a la búsqueda global', function () {
    $recursos = collect(Filament::getPanel('admin')->getResources())
        ->filter(fn (string $recurso): bool => str_starts_with($recurso, 'App\\Filament\\Resources\\'))
        ->values();

    expect($recursos)->not->toBeEmpty();

    $problemas = $recursos->flatMap(fn (string $recurso): array => problemasDeBusquedaGlobal($recurso))->all();

    expect($problemas)->toBe([], implode("\n", $problemas));
});

it('los recursos del núcleo quedaron decididos: usuarios y tours entran, auditoría y tokens no', function () {
    expect(UserResource::getGloballySearchableAttributes())->toBe(['name', 'email'])
        ->and(OnboardingTourResource::getGloballySearchableAttributes())->toBe(['name'])
        ->and(ActivityResource::getGloballySearchableAttributes())->toBe([])
        ->and(HeadlessApiTokenResource::getGloballySearchableAttributes())->toBe([]);
});

it('el candado acusa a un recurso que no decide', function () {
    expect(problemasDeBusquedaGlobal(RecursoDePruebaSinDecidir::class))
        ->toHaveCount(1)
        ->and(problemasDeBusquedaGlobal(RecursoDePruebaSinDecidir::class)[0])
        ->toContain('no decide si entra a la búsqueda global');
});

it('el candado acusa a un recurso que busca por un dato reservado', function () {
    $problemas = implode("\n", problemasDeBusquedaGlobal(RecursoDePruebaQueBuscaUnSecreto::class));

    expect($problemas)->toContain('«two_factor_code»')
        ->and($problemas)->toContain('sin página «edit» ni «view»');
});

it('el candado acepta a un recurso que se declara fuera', function () {
    expect(problemasDeBusquedaGlobal(RecursoDePruebaFueraDeLaBusqueda::class))->toBe([]);
});
```

Nota: `ActivityResource` y `HeadlessApiTokenResource` no declaran título, así que su
`getGloballySearchableAttributes()` heredado ya devuelve `[]`; lo que el candado les exige es el
`$isGloballySearchable = false` propio.

Verificación (rojo antes de implementar, verde después):

```bash
~/bin/carga-segura u5-t1 -- bash .superpowers/minimax/u5-busqueda-teclado/pest.sh tests/Feature/BusquedaGlobalTest.php tests/Feature/BusquedaGlobalDeRecursosTest.php
```

Commit: `búsqueda(u5): Ctrl/⌘+K encuentra usuarios y tours, y un candado obliga a cada recurso a decidir`.

## Tarea 2 — CSV seguro y Actions de dominio (asignar rol, exportar selección)

Archivos nuevos (ninguno importa `Filament\…`):

- `app/Support/Csv/SafeCsv.php` — `final class SafeCsv`:
  - `public const SEPARATOR = ';';` · `public const BOM = "\xEF\xBB\xBF";`
  - `public static function cell(mixed $value): string` — `null` → `''`; escalar o `Stringable` → cadena; otra cosa →
    `''`. Si, ignorando espacios iniciales, empieza con `=`, `+`, `-`, `@`, o si empieza con tabulador, retorno de
    carro o salto de línea, se le antepone `'`.
  - `public static function line(array $cells): string` — cada celda pasa por `cell()`; `fputcsv` sobre
    `php://memory` con separador `;`, comillas `"`, `escape: ''` y fin de línea `"\r\n"`.
  - `public static function document(array $header, iterable $rows): string` — `BOM` + línea de cabecera + una línea
    por fila.
- `app/Actions/Users/BulkResult.php` — `final readonly class BulkResult` con `public int $applied`,
  `public int $unchanged`, `public int $skipped` (constructor con argumentos con nombre).
- `app/Actions/Users/CsvExport.php` — `final readonly class CsvExport` con `public string $filename`,
  `public string $content`, `public int $rows`, `public int $skipped`.
- `app/Actions/Users/AssignRoleToUsers.php` — `final class AssignRoleToUsers`:
  - `public function grantableRoles(User $actor): array` (`list<string>`, orden alfabético): todos los roles del guard
    `web` si `$actor` tiene el rol que lo puede todo (`config('filament-shield.super_admin.name', 'super_admin')`);
    si no, solo los que `$actor` ya tiene.
  - `public function handle(User $actor, iterable $users, string $roleName): BulkResult`:
    1. rol inexistente (guard `web`) → `ValidationException::withMessages(['role' => 'Ese rol no existe.'])`;
    2. `$roleName` fuera de `grantableRoles($actor)` → `Illuminate\Auth\Access\AuthorizationException`
       («Solo se reparten los roles que ya tienes.»);
    3. por cada cuenta: sin `Gate::forUser($actor)->allows('update', $user)` → `skipped`; si ya tiene el rol →
       `unchanged`; si no, `assignRole()` → `applied` y una anotación
       `activity()->causedBy($actor)->performedOn($user)->withProperties(['antes' => […], 'despues' => […], 'origen' => 'accion_masiva'])->log('cambio de roles')`
       (listas de nombres ordenadas);
    4. todo el paso 3 dentro de `DB::transaction()`.
    Nunca usa `auth()`: quien actúa llega por parámetro, para que sirva igual desde Filament, Inertia o la API.
- `app/Actions/Users/ExportUsersToCsv.php` — `final class ExportUsersToCsv`:
  - `public const MAX_ROWS = 1000;`
  - `public function handle(User $actor, iterable $users): CsvExport`:
    1. sin `Gate::forUser($actor)->allows('viewAny', User::class)` → `AuthorizationException`;
    2. más de `MAX_ROWS` cuentas → `ValidationException::withMessages(['records' => 'Se pueden exportar hasta 1.000 cuentas a la vez. Filtra la lista y vuelve a intentarlo.'])`;
    3. se cargan los roles una sola vez (`loadMissing('roles')` sobre una colección Eloquent; las cuentas sin guardar se
       dejan tal cual); cada cuenta sin `Gate::forUser($actor)->allows('view', $user)` → `skipped`;
    4. cabecera `['Nombre', 'Correo', 'Roles', 'Creado']`; fila `[name, email, roles separados por ', ', created_at en d-m-Y o '']`;
       todo por `SafeCsv::document()`;
    5. anotación `activity()->causedBy($actor)->withProperties(['cantidad' => filas, 'omitidos' => skipped, 'ids' => […]])->log('exportación de usuarios')`
       — sin nombres ni correos;
    6. `filename` = `'usuarios-'.now()->format('Y-m-d').'.csv'`.
- Tests (literales, abajo): `tests/Feature/SafeCsvTest.php` y `tests/Feature/AccionesDeUsuariosTest.php`.

`tests/Feature/SafeCsvTest.php`:

```php
<?php

use App\Support\Csv\SafeCsv;

/**
 * Un CSV que sale del sistema lo abre una planilla, y una planilla ejecuta lo
 * que empiece con «=», «+», «-» o «@». Un nombre de usuario como
 * «=HYPERLINK(...)» es código en la pantalla de quien exporta.
 */
it('neutraliza las celdas que una planilla tomaría por fórmula', function (mixed $cruda, string $esperada) {
    expect(SafeCsv::cell($cruda))->toBe($esperada);
})->with([
    'igual' => ['=1+1', "'=1+1"],
    'más' => ['+56 9 1234', "'+56 9 1234"],
    'menos' => ['-2+3', "'-2+3"],
    'arroba' => ['@SUM(A1:A9)', "'@SUM(A1:A9)"],
    'tabulador' => ["\t=1+1", "'\t=1+1"],
    'retorno de carro' => ["\r=1+1", "'\r=1+1"],
    'espacios antes de la fórmula' => ['  =1+1', "'  =1+1"],
    'texto corriente' => ['Marta Buscada', 'Marta Buscada'],
    'signo en medio' => ['a=b', 'a=b'],
    'correo' => ['marta@ejemplo.test', 'marta@ejemplo.test'],
    'vacío' => ['', ''],
    'nulo' => [null, ''],
    'entero' => [42, '42'],
    'arreglo' => [['=1'], ''],
]);

it('arma una línea con punto y coma, comillas dobles y fin de línea de Windows', function () {
    expect(SafeCsv::line(['Marta', 'a;b', '=1']))->toBe("Marta;\"a;b\";'=1\r\n");
});

it('una celda con comillas y saltos de línea vuelve intacta al leer el CSV', function () {
    $celda = "dijo \"hola\"\ny se fue; después volvió";
    $linea = rtrim(SafeCsv::line(['uno', $celda]), "\r\n");

    expect(str_getcsv($linea, SafeCsv::SEPARATOR, '"', ''))->toBe(['uno', $celda]);
});

it('el documento empieza con BOM y lleva cabecera y filas', function () {
    $documento = SafeCsv::document(['Nombre', 'Correo'], [
        ['Marta', 'marta@ejemplo.test'],
        ['=cmd', 'x@ejemplo.test'],
    ]);

    expect(str_starts_with($documento, SafeCsv::BOM))->toBeTrue()
        ->and(substr($documento, strlen(SafeCsv::BOM)))
        ->toBe("Nombre;Correo\r\nMarta;marta@ejemplo.test\r\n'=cmd;x@ejemplo.test\r\n");
});
```

`tests/Feature/AccionesDeUsuariosTest.php`:

```php
<?php

use App\Actions\Users\AssignRoleToUsers;
use App\Actions\Users\BulkResult;
use App\Actions\Users\CsvExport;
use App\Actions\Users\ExportUsersToCsv;
use App\Models\User;
use App\Support\Csv\SafeCsv;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Validation\ValidationException;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

/**
 * Las acciones de dominio sobre cuentas, sin ninguna pantalla de por medio.
 *
 * El panel Filament (staff), la app del cliente y la API van a llamar a estas
 * mismas clases, así que la autorización vive ACÁ y por registro: una pantalla
 * que se olvide de comprobar no abre nada. Por eso quien actúa llega por
 * parámetro y estas pruebas casi nunca inician sesión.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Role::findOrCreate('super_admin', 'web');
    Role::findOrCreate('administrator', 'web');
    Role::findOrCreate('inspector', 'web');

    foreach (['view_any_user', 'view_user', 'update_user'] as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    $encargado = Role::findOrCreate('encargado_de_personal', 'web');
    $encargado->givePermissionTo(['view_any_user', 'view_user', 'update_user']);

    $mirador = Role::findOrCreate('mirador', 'web');
    $mirador->givePermissionTo(['view_any_user']);

    $this->jefatura = User::factory()->create(['name' => 'Julia Jefatura']);
    $this->jefatura->assignRole('super_admin');

    $this->delegado = User::factory()->create(['name' => 'Diego Delegado']);
    $this->delegado->assignRole($encargado);

    $this->ana = User::factory()->create(['name' => 'Ana Uno', 'email' => 'ana@ejemplo.test']);
    $this->beto = User::factory()->create(['name' => 'Beto Dos', 'email' => 'beto@ejemplo.test']);

    $this->filasDe = function (CsvExport $exportacion): array {
        $cuerpo = substr($exportacion->content, strlen(SafeCsv::BOM));

        return array_map(
            fn (string $linea): array => str_getcsv($linea, SafeCsv::SEPARATOR, '"', ''),
            array_values(array_filter(explode("\r\n", $cuerpo), fn (string $linea): bool => $linea !== '')),
        );
    };
});

// ── Asignar rol ───────────────────────────────────────────────────────────

it('asigna el rol a varias cuentas sin quitarles los que ya tenían', function () {
    $this->ana->assignRole('administrator');

    $resultado = app(AssignRoleToUsers::class)->handle($this->jefatura, [$this->ana, $this->beto], 'inspector');

    expect($resultado)->toBeInstanceOf(BulkResult::class)
        ->and([$resultado->applied, $resultado->unchanged, $resultado->skipped])->toBe([2, 0, 0])
        ->and($this->ana->fresh()->getRoleNames()->sort()->values()->all())->toBe(['administrator', 'inspector'])
        ->and($this->beto->fresh()->hasRole('inspector'))->toBeTrue();
});

it('cuenta aparte a quien ya tenía el rol', function () {
    $this->ana->assignRole('inspector');

    $resultado = app(AssignRoleToUsers::class)->handle($this->jefatura, [$this->ana, $this->beto], 'inspector');

    expect([$resultado->applied, $resultado->unchanged, $resultado->skipped])->toBe([1, 1, 0]);
});

it('nadie reparte un rol que no tiene', function () {
    expect(fn () => app(AssignRoleToUsers::class)->handle($this->delegado, [$this->ana], 'inspector'))
        ->toThrow(AuthorizationException::class);

    expect(fn () => app(AssignRoleToUsers::class)->handle($this->delegado, [$this->ana], 'administrator'))
        ->toThrow(AuthorizationException::class);

    expect(fn () => app(AssignRoleToUsers::class)->handle($this->delegado, [$this->ana], 'super_admin'))
        ->toThrow(AuthorizationException::class);

    expect($this->ana->fresh()->getRoleNames()->all())->toBe([]);
});

it('un delegado reparte su propio rol, pero no sobre un super_admin ni sobre sí mismo', function () {
    $resultado = app(AssignRoleToUsers::class)->handle(
        $this->delegado,
        [$this->ana, $this->jefatura, $this->delegado],
        'encargado_de_personal',
    );

    expect([$resultado->applied, $resultado->unchanged, $resultado->skipped])->toBe([1, 0, 2])
        ->and($this->ana->fresh()->hasRole('encargado_de_personal'))->toBeTrue()
        ->and($this->jefatura->fresh()->hasRole('encargado_de_personal'))->toBeFalse();
});

it('sin permiso para editar cuentas no se asigna nada, aunque se tenga el rol', function () {
    $inspectora = User::factory()->create();
    $inspectora->assignRole('inspector');

    $resultado = app(AssignRoleToUsers::class)->handle($inspectora, [$this->ana], 'inspector');

    expect([$resultado->applied, $resultado->unchanged, $resultado->skipped])->toBe([0, 0, 1])
        ->and($this->ana->fresh()->hasRole('inspector'))->toBeFalse();
});

it('rechaza un rol que no existe', function () {
    expect(fn () => app(AssignRoleToUsers::class)->handle($this->jefatura, [$this->ana], 'rol_inventado'))
        ->toThrow(ValidationException::class);
});

it('ofrece solo los roles que quien actúa puede repartir', function () {
    expect(app(AssignRoleToUsers::class)->grantableRoles($this->delegado))->toBe(['encargado_de_personal'])
        ->and(app(AssignRoleToUsers::class)->grantableRoles($this->jefatura))
        ->toBe(['administrator', 'encargado_de_personal', 'inspector', 'mirador', 'super_admin']);
});

it('deja en la auditoría quién asignó el rol y qué cambió', function () {
    app(AssignRoleToUsers::class)->handle($this->jefatura, [$this->ana], 'inspector');

    $anotacion = Activity::query()
        ->where('description', 'cambio de roles')
        ->where('subject_id', $this->ana->getKey())
        ->first();

    expect($anotacion)->not->toBeNull()
        ->and((int) $anotacion->causer_id)->toBe($this->jefatura->getKey())
        ->and($anotacion->properties->get('antes'))->toBe([])
        ->and($anotacion->properties->get('despues'))->toBe(['inspector'])
        ->and($anotacion->properties->get('origen'))->toBe('accion_masiva');
});

it('no anota nada por las cuentas que no cambiaron', function () {
    $this->ana->assignRole('inspector');

    app(AssignRoleToUsers::class)->handle($this->jefatura, [$this->ana], 'inspector');

    expect(Activity::query()->where('description', 'cambio de roles')->count())->toBe(0);
});

// ── Exportar selección ────────────────────────────────────────────────────

it('exporta la selección con nombre, correo, roles y fecha', function () {
    $this->travelTo('2026-11-29 10:00:00');
    $this->ana->assignRole('inspector');

    $exportacion = app(ExportUsersToCsv::class)->handle($this->jefatura, [$this->ana, $this->beto]);

    expect($exportacion)->toBeInstanceOf(CsvExport::class)
        ->and($exportacion->filename)->toBe('usuarios-2026-11-29.csv')
        ->and([$exportacion->rows, $exportacion->skipped])->toBe([2, 0])
        ->and(str_starts_with($exportacion->content, SafeCsv::BOM))->toBeTrue()
        ->and(($this->filasDe)($exportacion))->toBe([
            ['Nombre', 'Correo', 'Roles', 'Creado'],
            ['Ana Uno', 'ana@ejemplo.test', 'inspector', $this->ana->created_at->format('d-m-Y')],
            ['Beto Dos', 'beto@ejemplo.test', '', $this->beto->created_at->format('d-m-Y')],
        ]);
});

it('un nombre con forma de fórmula sale neutralizado', function () {
    $this->ana->forceFill(['name' => '=HYPERLINK("http://malo.test";"clic")'])->save();

    $exportacion = app(ExportUsersToCsv::class)->handle($this->jefatura, [$this->ana]);
    $fila = ($this->filasDe)($exportacion)[1];

    expect($fila[0])->toBe('\'=HYPERLINK("http://malo.test";"clic")');
});

it('nunca exporta contraseñas, códigos ni direcciones', function () {
    $this->ana->forceFill(['two_factor_code' => '987654', 'direccion' => 'Pasaje Reservado 4821'])->save();

    $exportacion = app(ExportUsersToCsv::class)->handle($this->jefatura, [$this->ana]);

    expect($exportacion->content)->not->toContain('987654')
        ->and($exportacion->content)->not->toContain('Pasaje Reservado')
        ->and($exportacion->content)->not->toContain((string) $this->ana->fresh()->getRawOriginal('password'));
});

it('quien no puede ver la lista de usuarios no exporta', function () {
    $sinPermiso = User::factory()->create();

    expect(fn () => app(ExportUsersToCsv::class)->handle($sinPermiso, [$this->ana]))
        ->toThrow(AuthorizationException::class);
});

it('omite las cuentas que quien exporta no puede ver una por una', function () {
    $mirador = User::factory()->create();
    $mirador->assignRole('mirador');

    $exportacion = app(ExportUsersToCsv::class)->handle($mirador, [$this->ana, $this->beto]);

    expect([$exportacion->rows, $exportacion->skipped])->toBe([0, 2])
        ->and(($this->filasDe)($exportacion))->toBe([['Nombre', 'Correo', 'Roles', 'Creado']]);
});

it('no exporta más de mil cuentas de una vez', function () {
    $muchas = User::factory()->count(ExportUsersToCsv::MAX_ROWS + 1)->make();

    expect(fn () => app(ExportUsersToCsv::class)->handle($this->jefatura, $muchas))
        ->toThrow(ValidationException::class);
});

it('deja en la auditoría quién exportó y cuántas cuentas, sin datos personales', function () {
    app(ExportUsersToCsv::class)->handle($this->jefatura, [$this->ana, $this->beto]);

    $anotacion = Activity::query()->where('description', 'exportación de usuarios')->first();

    expect($anotacion)->not->toBeNull()
        ->and((int) $anotacion->causer_id)->toBe($this->jefatura->getKey())
        ->and($anotacion->properties->get('cantidad'))->toBe(2)
        ->and($anotacion->properties->get('omitidos'))->toBe(0)
        ->and($anotacion->properties->get('ids'))->toBe([$this->ana->getKey(), $this->beto->getKey()])
        ->and(json_encode($anotacion->properties))->not->toContain('ana@ejemplo.test')
        ->and(json_encode($anotacion->properties))->not->toContain('Ana Uno');
});

// ── Forma ─────────────────────────────────────────────────────────────────

it('el dominio no depende de Filament ni de la sesión', function () {
    $archivos = [
        ...(glob(app_path('Actions/Users/*.php')) ?: []),
        app_path('Support/Csv/SafeCsv.php'),
    ];

    expect(count($archivos))->toBeGreaterThanOrEqual(5);

    foreach ($archivos as $archivo) {
        $fuente = (string) file_get_contents($archivo);

        expect(str_contains($fuente, 'Filament\\'))->toBeFalse(basename($archivo).' importa Filament: el dominio no conoce pantallas')
            ->and(preg_match('/\bauth\(\)|Auth::/', $fuente))->toBe(0, basename($archivo).' lee la sesión: quien actúa llega por parámetro');
    }
});
```

Verificación:

```bash
~/bin/carga-segura u5-t2 -- bash .superpowers/minimax/u5-busqueda-teclado/pest.sh tests/Feature/SafeCsvTest.php tests/Feature/AccionesDeUsuariosTest.php
```

Commit: `usuarios(u5): asignar rol y exportar selección como acciones de dominio con autorización por registro`.

## Tarea 3 — Acciones masivas del panel que solo invocan las Actions

Archivos:
- Editar `app/Filament/Resources/UserResource.php` (solo `table()` y métodos privados nuevos; el formulario no se toca):
  `->toolbarActions([BulkActionGroup::make([self::assignRoleBulkAction(), self::exportSelectionBulkAction(), self::deleteBulkAction()])])`.
  - `assignRole` (`Filament\Actions\BulkAction`): etiqueta «Asignar rol», icono `heroicon-o-user-plus`; visible solo si
    `static::quienEdita()?->can('update_user')`; formulario con un `Select::make('role')` requerido, etiqueta «Rol»,
    opciones = `AssignRoleToUsers::grantableRoles(quienEdita())` (clave y etiqueta iguales), ayuda «Solo aparecen los
    roles que tú tienes.»; la acción llama a `app(AssignRoleToUsers::class)->handle(...)` y notifica:
    - `applied > 0` → éxito, título `Rol asignado a 1 cuenta` / `Rol asignado a N cuentas`;
    - `applied === 0` → aviso, título `No se asignó el rol a ninguna cuenta`;
    - cuerpo (si corresponde, en este orden): `1 ya lo tenía.` / `N ya lo tenían.` y
      `1 omitida: no tienes permiso sobre ella.` / `N omitidas: no tienes permiso sobre ellas.`;
    - `AuthorizationException` → peligro, título `No puedes asignar ese rol`, cuerpo `Solo se reparten los roles que ya tienes.`;
    - `ValidationException` → peligro, título `No se pudo asignar el rol`, cuerpo con los mensajes.
    `->deselectRecordsAfterCompletion()`.
  - `exportSelection` (`BulkAction`): etiqueta «Exportar selección», icono `heroicon-o-arrow-down-tray`; visible solo
    si quien edita puede `view_any_user` y `view_user`; llama a `app(ExportUsersToCsv::class)->handle(...)` y devuelve
    `response()->streamDownload(fn () => print($exportacion->content), $exportacion->filename, ['Content-Type' => 'text/csv; charset=UTF-8'])`.
    Si `skipped > 0`, además un aviso `N cuentas quedaron fuera: no tienes permiso para verlas.`. `AuthorizationException`
    y `ValidationException` → notificación de peligro `No se pudo exportar` con el motivo, sin descarga.
  - Ninguna regla de autorización se escribe en el Resource más allá de la visibilidad del botón: la decisión es de
    las Actions.
- Crear `tests/Feature/UserResourceAccionesMasivasTest.php` (literal):

```php
<?php

use App\Filament\Resources\UserResource\Pages\ListUsers;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * Las acciones masivas de la tabla de usuarios.
 *
 * Solo se podía borrar. Estas pruebas van por la pantalla —el componente
 * Livewire de la lista— para comprobar que el botón llama a la acción de
 * dominio y cuenta lo que pasó; las reglas en sí están probadas en
 * «AccionesDeUsuariosTest».
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);

    Role::findOrCreate('super_admin', 'web');
    Role::findOrCreate('inspector', 'web');

    foreach (['view_any_user', 'view_user', 'update_user', 'delete_user', 'delete_any_user'] as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    $encargado = Role::findOrCreate('encargado_de_personal', 'web');
    $encargado->givePermissionTo(['view_any_user', 'view_user', 'update_user']);

    $observador = Role::findOrCreate('observador', 'web');
    $observador->givePermissionTo(['view_any_user', 'view_user']);

    $this->jefatura = User::factory()->create(['name' => 'Julia Jefatura']);
    $this->jefatura->assignRole('super_admin');

    $this->delegado = User::factory()->create(['name' => 'Diego Delegado']);
    $this->delegado->assignRole($encargado);

    $this->observador = User::factory()->create(['name' => 'Olga Observadora']);
    $this->observador->assignRole($observador);

    $this->ana = User::factory()->create(['name' => 'Ana Uno']);
    $this->beto = User::factory()->create(['name' => 'Beto Dos']);
});

it('asigna un rol a las cuentas seleccionadas y lo cuenta', function () {
    $this->actingAs($this->jefatura);

    livewire(ListUsers::class)
        ->callTableBulkAction('assignRole', [$this->ana, $this->beto], data: ['role' => 'inspector'])
        ->assertHasNoFormErrors()
        ->assertNotified('Rol asignado a 2 cuentas');

    expect($this->ana->fresh()->hasRole('inspector'))->toBeTrue()
        ->and($this->beto->fresh()->hasRole('inspector'))->toBeTrue();
});

it('un delegado no puede elegir un rol que no tiene', function () {
    $this->actingAs($this->delegado);

    livewire(ListUsers::class)
        ->callTableBulkAction('assignRole', [$this->ana], data: ['role' => 'inspector'])
        ->assertHasFormErrors(['role']);

    expect($this->ana->fresh()->hasRole('inspector'))->toBeFalse();
});

it('las cuentas que el delegado no puede administrar quedan fuera, y se le dice', function () {
    $this->actingAs($this->delegado);

    livewire(ListUsers::class)
        ->callTableBulkAction('assignRole', [$this->ana, $this->jefatura], data: ['role' => 'encargado_de_personal'])
        ->assertNotified('Rol asignado a 1 cuenta');

    expect($this->ana->fresh()->hasRole('encargado_de_personal'))->toBeTrue()
        ->and($this->jefatura->fresh()->hasRole('encargado_de_personal'))->toBeFalse();
});

it('quien no puede editar cuentas no ve «Asignar rol», pero sí puede exportar', function () {
    $this->actingAs($this->observador);

    livewire(ListUsers::class)
        ->assertTableBulkActionHidden('assignRole')
        ->assertTableBulkActionVisible('exportSelection');
});

it('exporta la selección como CSV y lo deja en la auditoría', function () {
    $this->travelTo('2026-11-29 10:00:00');
    $this->actingAs($this->jefatura);

    livewire(ListUsers::class)
        ->callTableBulkAction('exportSelection', [$this->ana, $this->beto])
        ->assertFileDownloaded('usuarios-2026-11-29.csv');

    $anotacion = Activity::query()->where('description', 'exportación de usuarios')->first();

    expect($anotacion)->not->toBeNull()
        ->and((int) $anotacion->causer_id)->toBe($this->jefatura->getKey())
        ->and($anotacion->properties->get('cantidad'))->toBe(2);
});

it('el borrado masivo sigue estando', function () {
    $this->actingAs($this->jefatura);

    livewire(ListUsers::class)->assertTableBulkActionExists('delete');
});
```

Verificación (incluye los tests que ya protegían esta tabla):

```bash
~/bin/carga-segura u5-t3 -- bash .superpowers/minimax/u5-busqueda-teclado/pest.sh tests/Feature/UserResourceAccionesMasivasTest.php tests/Feature/UserResourceEliminacionTest.php tests/Feature/CandadoDeRolAdministradorTest.php tests/Feature/EscaladaDeRolesTest.php tests/Feature/EscaladaDePrivilegiosTest.php
```

Commit: `usuarios(u5): asignar rol y exportar la selección desde la tabla, sobre las acciones de dominio`.

## Tarea 4 — Cuatro atajos de teclado y hoja de atajos `?`

Pantalla nueva: se construye en la rama; **no se integra** hasta que César la vea. Antes de escribir la vista, leer la
skill `blade-livewire-design` y el componente del kit `vendor/hefesto/laravel-ui/resources/views/components/modal.blade.php`.

Archivos:
- Crear `public/js/atajos.js` — script clásico (sin `import`, sin compilar), en una IIFE. Contrato exportado con
  `module.exports` cuando existe `module` (para `node --test`), y auto-instalación cuando existe `document`:
  - `esCampoEditable(el)` → `true` si `el.tagName` es `INPUT`, `TEXTAREA` o `SELECT`; si `el.isContentEditable`; si su
    `role` es `textbox`, `combobox`, `searchbox` o `spinbutton`; o si `el.closest` encuentra un ancestro
    `[contenteditable=""]`, `[contenteditable="true"]` o con uno de esos roles. `false` para `null` y para lo demás.
  - `crearInterprete({ ahora, apagados, hayDialogoAbierto })` → objeto con `interpretar(evento)` que devuelve
    `'hoja'`, `'buscar'`, `'crear'`, `'inicio'` o `null`:
    - devuelve `null` (y desarma la secuencia) si `evento.defaultPrevented`, `evento.isComposing`, `evento.repeat`,
      `ctrlKey`, `metaKey` o `altKey`; si `apagados()`; si `hayDialogoAbierto()`; o si
      `esCampoEditable(evento.target)`;
    - `?` → `'hoja'`; `/` → `'buscar'`; `c` o `C` → `'crear'`;
    - `g` o `G` arma la secuencia y devuelve `null`; si la tecla siguiente es `i` o `I` y llega a lo más
      `SECUENCIA_MS` (1500) después, `'inicio'`. Con la secuencia armada y vigente, cualquier otra tecla la desarma y
      devuelve `null` aunque sea un atajo (`g` `c` no crea nada). Vencida la secuencia, la tecla se interpreta como
      si no hubiera habido `g`;
    - una `i` sin `g` antes → `null`.
  - `SECUENCIA_MS` = 1500 y `CLAVE_APAGADOS` = `'hefesto.atajos.apagados'` exportados.
  - Instalación (una sola vez, con guarda en `window`): un `keydown` en `document` que pasa el evento al intérprete y:
    `'hoja'` → `window.dispatchEvent(new CustomEvent('hf-modal-open', { detail: { id: 'atajos-del-panel' } }))`;
    `'buscar'` → enfoca el primer `.fi-ta-search-field input` visible o, si no hay, `.fi-global-search-field input`;
    `'crear'` → `click()` sobre `.fi-header a[href$="/create"]` si existe; `'inicio'` → la URL de
    `[data-atajos-inicio]`, solo si es del mismo origen, con `window.Livewire.navigate(url)` si existe y si no
    `location.assign(url)`. Cuando hay acción, `preventDefault()`.
    `apagados()` lee `localStorage` dentro de `try/catch`. `hayDialogoAbierto()` = algún `[role="dialog"]` o
    `[role="alertdialog"]` visible (`getClientRects().length > 0`).
    Delegación de `change` sobre `[data-atajos-apagar]` para guardar la preferencia, y sincronizar la casilla al abrir
    la hoja. Nada de `eval`, `innerHTML` ni datos del usuario en selectores.
- Crear `resources/views/filament/atajos.blade.php` — recibe `$inicio`:
  - un contenedor `<div data-atajos data-atajos-inicio="{{ $inicio }}">`;
  - dentro, `<x-hefesto::modal id="atajos-del-panel" title="Atajos de teclado" max-width="520px">`;
  - una tabla `class="pb-atajos"` con `<caption class="pb-solo-lector">Atajos de teclado del panel</caption>`, cabeceras
    `Atajo` y `Qué hace` con `scope="col"`, y estas filas (teclas en `<kbd class="pb-tecla" aria-hidden="true">` y, al
    lado, el nombre de la tecla en `<span class="pb-solo-lector">`):

    | Teclas | Nombre para lector de pantalla | Qué hace |
    |---|---|---|
    | `Ctrl` `K` | Control más K, o Comando más K | Buscar en todo el sistema |
    | `?` | Signo de interrogación | Abrir esta hoja de atajos |
    | `/` | Barra | Ir a la búsqueda de la lista |
    | `C` | Letra C | Crear un registro en la lista que estás viendo |
    | `G` `I` | Letra G y después letra I | Ir al inicio |
    | `Esc` | Escape | Cerrar esta hoja |

  - debajo, una casilla nativa con su `<label>`: `<input type="checkbox" data-atajos-apagar>` «Desactivar los atajos de
    una tecla» y una ayuda «Ctrl/⌘ + K sigue funcionando.»;
  - ningún `<script>` ni `style=""` con datos; ningún texto del servidor dentro de una expresión de Alpine.
- Editar `public/css/panel.css`: bloque `/* Hoja de atajos */` con `.pb-atajos`, `.pb-tecla`, `.pb-solo-lector` (texto solo para lector de
  pantalla: recorte de 1 px, sin `display:none`) y la casilla, usando los
  tokens `--hf-*` del kit (nunca un hex nuevo), contraste AA en claro y oscuro, área de la casilla ≥ 24×24 px, foco
  visible, y `@media (prefers-reduced-motion: reduce)` sin transiciones. `[data-atajos-abrir]` se oculta bajo 1024 px
  (en un teléfono no hay teclado y la barra superior no tiene lugar: `e2e/tests/movil.spec.ts` vigila los desbordes).
- Editar `app/Providers/Filament/AdminPanelProvider.php`:
  - en el hook `USER_MENU_BEFORE` (`:120-147`), junto a «Ayuda», un segundo `x-filament::button` gris `size="sm"` con
    icono `heroicon-m-command-line`, texto «Atajos», `data-atajos-abrir`, `aria-keyshortcuts="?"` y
    `x-on:click="$dispatch('hf-modal-open', { id: 'atajos-del-panel' })"`;
  - un hook `BODY_END` nuevo que, **solo con sesión iniciada**, devuelve la vista `filament.atajos` con
    `['inicio' => Escritorio::getUrl()]` seguida de
    `<script data-navigate-once src="{{ AssetVersionado::url('js/atajos.js') }}"></script>`. Sin sesión devuelve `''`.
- Crear `tests/Feature/AtajosDelPanelTest.php` y `tests/js/atajos.test.cjs` (literales, abajo).
- Editar `CHANGELOG.md`, sección «Sin publicar»: una entrada «Panel: búsqueda global viva, acciones masivas y atajos»
  con lo que cambió en las cuatro tareas, en el estilo de las entradas vecinas.

`tests/Feature/AtajosDelPanelTest.php`:

```php
<?php

use App\Filament\Pages\Escritorio;
use App\Models\User;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;

/**
 * La hoja de atajos de teclado del panel («?»).
 *
 * Lo que se puede comprobar desde el servidor: que la hoja llega con cada
 * pantalla del panel, en español, como diálogo accesible, con forma de apagar
 * los atajos de una tecla (WCAG 2.1.4) y sin scripts en línea. Lo que hacen
 * las teclas se prueba en tests/js/atajos.test.cjs.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);

    Role::findOrCreate('super_admin', 'web');
    $this->jefatura = User::factory()->create();
    $this->jefatura->assignRole('super_admin');
});

it('la hoja de atajos llega con el panel, en español y como diálogo', function () {
    $this->actingAs($this->jefatura)
        ->get(Escritorio::getUrl())
        ->assertOk()
        ->assertSee('id="atajos-del-panel"', false)
        ->assertSee('role="dialog"', false)
        ->assertSee('Atajos de teclado')
        ->assertSee('Buscar en todo el sistema')
        ->assertSee('Abrir esta hoja de atajos')
        ->assertSee('Ir a la búsqueda de la lista')
        ->assertSee('Crear un registro en la lista que estás viendo')
        ->assertSee('Ir al inicio')
        ->assertSee('Cerrar esta hoja');
});

it('cada tecla tiene nombre para quien usa lector de pantalla', function () {
    $html = $this->actingAs($this->jefatura)->get(Escritorio::getUrl())->getContent();

    expect(substr_count($html, '<kbd class="pb-tecla" aria-hidden="true">'))->toBeGreaterThanOrEqual(8)
        ->and($html)->toContain('Signo de interrogación')
        ->and($html)->toContain('Letra G y después letra I')
        ->and($html)->toContain('<caption class="pb-solo-lector">Atajos de teclado del panel</caption>');
});

it('los atajos de una tecla se pueden apagar desde la misma hoja', function () {
    $this->actingAs($this->jefatura)
        ->get(Escritorio::getUrl())
        ->assertSee('data-atajos-apagar', false)
        ->assertSee('Desactivar los atajos de una tecla');
});

it('hay un botón visible para abrir la hoja, además de la tecla', function () {
    $html = $this->actingAs($this->jefatura)->get(Escritorio::getUrl())->getContent();

    expect($html)->toContain('data-atajos-abrir')
        ->and($html)->toContain('aria-keyshortcuts="?"')
        ->and($html)->toContain('hf-modal-open');
});

it('el script va como archivo propio, una sola vez, y sabe dónde queda el inicio', function () {
    $html = $this->actingAs($this->jefatura)->get(Escritorio::getUrl())->getContent();

    expect(preg_match('#<script data-navigate-once src="[^"]*/js/atajos\.js(\?v=[0-9a-f]{8})?"></script>#', $html))->toBe(1)
        ->and($html)->toContain('data-atajos-inicio="'.e(Escritorio::getUrl()).'"');
});

it('la vista de la hoja no trae scripts en línea', function () {
    $html = view('filament.atajos', ['inicio' => '/admin'])->render();

    expect($html)->not->toContain('<script');
});

it('sin sesión no se entrega ni la hoja ni el script', function () {
    $this->get(Filament::getPanel('admin')->getLoginUrl())
        ->assertOk()
        ->assertDontSee('atajos-del-panel', false)
        ->assertDontSee('js/atajos.js', false);
});

it('el script no depende de librerías ni evalúa texto', function () {
    $fuente = (string) file_get_contents(public_path('js/atajos.js'));

    expect($fuente)->not->toContain('jQuery')
        ->and($fuente)->not->toContain('Vue')
        ->and($fuente)->not->toContain('innerHTML')
        ->and(preg_match('/\beval\(|new Function\(|^\s*import\s/m', $fuente))->toBe(0)
        ->and($fuente)->toContain('hefesto.atajos.apagados');
});

it('la hoja respeta a quien pidió menos movimiento y no ocupa la barra del teléfono', function () {
    $css = (string) file_get_contents(public_path('css/panel.css'));

    expect($css)->toContain('.pb-atajos')
        ->and($css)->toContain('.pb-tecla')
        ->and($css)->toContain('[data-atajos-abrir]')
        ->and(preg_match('/\.pb-(atajos|tecla)[^{]*\{[^}]*#[0-9a-fA-F]{3,8}/', $css))->toBe(0);
});
```

`tests/js/atajos.test.cjs`:

```js
'use strict';

/**
 * Qué tecla hace qué, y cuándo NO hace nada.
 *
 * La regla que más importa es la segunda: un atajo de una sola tecla que se
 * dispara mientras alguien escribe su nombre le borra el trabajo.
 *
 *   node --test tests/js/
 */
const test = require('node:test');
const assert = require('node:assert/strict');
const path = require('node:path');

const { esCampoEditable, crearInterprete, SECUENCIA_MS, CLAVE_APAGADOS } =
    require(path.join(__dirname, '..', '..', 'public', 'js', 'atajos.js'));

const elemento = (tagName, extra = {}) => ({
    tagName,
    isContentEditable: false,
    getAttribute: (nombre) => (extra.atributos || {})[nombre] ?? null,
    closest: () => extra.ancestro ?? null,
    ...extra,
});

const tecla = (key, extra = {}) => ({
    key,
    ctrlKey: false,
    metaKey: false,
    altKey: false,
    shiftKey: false,
    isComposing: false,
    defaultPrevented: false,
    repeat: false,
    target: elemento('BODY'),
    ...extra,
});

const interprete = (opciones = {}) => {
    const reloj = { t: 0 };
    const i = crearInterprete({
        ahora: () => reloj.t,
        apagados: () => false,
        hayDialogoAbierto: () => false,
        ...opciones,
    });

    return { i, reloj };
};

test('las constantes públicas', () => {
    assert.equal(SECUENCIA_MS, 1500);
    assert.equal(CLAVE_APAGADOS, 'hefesto.atajos.apagados');
});

test('reconoce los campos donde se escribe', () => {
    assert.equal(esCampoEditable(elemento('INPUT')), true);
    assert.equal(esCampoEditable(elemento('TEXTAREA')), true);
    assert.equal(esCampoEditable(elemento('SELECT')), true);
    assert.equal(esCampoEditable(elemento('DIV', { isContentEditable: true })), true);
    assert.equal(esCampoEditable(elemento('DIV', { atributos: { role: 'textbox' } })), true);
    assert.equal(esCampoEditable(elemento('DIV', { atributos: { role: 'combobox' } })), true);
    assert.equal(esCampoEditable(elemento('DIV', { atributos: { role: 'searchbox' } })), true);
    assert.equal(esCampoEditable(elemento('SPAN', { ancestro: elemento('DIV', { isContentEditable: true }) })), true);
});

test('lo que no es un campo no lo es', () => {
    assert.equal(esCampoEditable(null), false);
    assert.equal(esCampoEditable(undefined), false);
    assert.equal(esCampoEditable(elemento('BODY')), false);
    assert.equal(esCampoEditable(elemento('BUTTON')), false);
    assert.equal(esCampoEditable(elemento('A')), false);
});

test('los cuatro atajos', () => {
    const { i } = interprete();

    assert.equal(i.interpretar(tecla('?', { shiftKey: true })), 'hoja');
    assert.equal(i.interpretar(tecla('/')), 'buscar');
    assert.equal(i.interpretar(tecla('c')), 'crear');
    assert.equal(i.interpretar(tecla('C', { shiftKey: true })), 'crear');
    assert.equal(i.interpretar(tecla('g')), null);
    assert.equal(i.interpretar(tecla('i')), 'inicio');
});

test('una tecla cualquiera no hace nada', () => {
    const { i } = interprete();

    for (const key of ['a', 'x', 'i', 'Enter', 'Escape', 'Tab', ' ', 'ArrowDown']) {
        assert.equal(i.interpretar(tecla(key)), null, key);
    }
});

test('nunca intercepta mientras se escribe', () => {
    const { i } = interprete();
    const campos = [
        elemento('INPUT'),
        elemento('TEXTAREA'),
        elemento('SELECT'),
        elemento('DIV', { isContentEditable: true }),
        elemento('DIV', { atributos: { role: 'textbox' } }),
    ];

    for (const target of campos) {
        for (const key of ['?', '/', 'c', 'g']) {
            assert.equal(i.interpretar(tecla(key, { target })), null, `${target.tagName} ${key}`);
        }
    }

    // Una «g» escrita en un campo no deja armada la secuencia para después.
    assert.equal(i.interpretar(tecla('g', { target: elemento('INPUT') })), null);
    assert.equal(i.interpretar(tecla('i')), null);
});

test('no pisa las combinaciones del navegador ni del sistema', () => {
    const { i } = interprete();

    assert.equal(i.interpretar(tecla('c', { ctrlKey: true })), null);
    assert.equal(i.interpretar(tecla('c', { metaKey: true })), null);
    assert.equal(i.interpretar(tecla('/', { altKey: true })), null);
    assert.equal(i.interpretar(tecla('k', { ctrlKey: true })), null);
});

test('ignora la composición de texto, las repeticiones y lo que otro ya atendió', () => {
    const { i } = interprete();

    assert.equal(i.interpretar(tecla('?', { isComposing: true })), null);
    assert.equal(i.interpretar(tecla('c', { repeat: true })), null);
    assert.equal(i.interpretar(tecla('/', { defaultPrevented: true })), null);
});

test('apagados, no hacen nada', () => {
    const { i } = interprete({ apagados: () => true });

    for (const key of ['?', '/', 'c']) {
        assert.equal(i.interpretar(tecla(key)), null, key);
    }

    assert.equal(i.interpretar(tecla('g')), null);
    assert.equal(i.interpretar(tecla('i')), null);
});

test('con un diálogo abierto no hacen nada', () => {
    const { i } = interprete({ hayDialogoAbierto: () => true });

    for (const key of ['?', '/', 'c']) {
        assert.equal(i.interpretar(tecla(key)), null, key);
    }
});

test('la secuencia «g» «i» vence', () => {
    const { i, reloj } = interprete();

    assert.equal(i.interpretar(tecla('g')), null);
    reloj.t = SECUENCIA_MS;
    assert.equal(i.interpretar(tecla('i')), 'inicio');

    assert.equal(i.interpretar(tecla('g')), null);
    reloj.t += SECUENCIA_MS + 1;
    assert.equal(i.interpretar(tecla('i')), null);
});

test('otra tecla en medio desarma la secuencia', () => {
    const { i } = interprete();

    assert.equal(i.interpretar(tecla('g')), null);
    assert.equal(i.interpretar(tecla('x')), null);
    assert.equal(i.interpretar(tecla('i')), null);

    // Y «g» «c» no crea nada por accidente: la «c» consume la secuencia.
    assert.equal(i.interpretar(tecla('g')), null);
    assert.equal(i.interpretar(tecla('c')), null);
    assert.equal(i.interpretar(tecla('c')), 'crear');
});

test('una secuencia usada no queda armada', () => {
    const { i } = interprete();

    assert.equal(i.interpretar(tecla('g')), null);
    assert.equal(i.interpretar(tecla('i')), 'inicio');
    assert.equal(i.interpretar(tecla('i')), null);
});
```

Verificación:

```bash
~/bin/carga-segura u5-t4 -- bash .superpowers/minimax/u5-busqueda-teclado/pest.sh tests/Feature/AtajosDelPanelTest.php tests/Feature/EscritorioTest.php tests/Feature/CabecerasSeguridadPanelTest.php
node --test tests/js/
```

Commit: `panel(u5): cuatro atajos de teclado y hoja «?» que se puede apagar`.

## Verificación final

Cada comando por `verificar.sh u5-busqueda-teclado final '<comando>'`:

```bash
# 1. Lo del carril en PostgreSQL (por omisión) y en MariaDB
~/bin/carga-segura u5-final-pg -- bash .superpowers/minimax/u5-busqueda-teclado/pest.sh tests/Feature/BusquedaGlobalTest.php tests/Feature/BusquedaGlobalDeRecursosTest.php tests/Feature/SafeCsvTest.php tests/Feature/AccionesDeUsuariosTest.php tests/Feature/UserResourceAccionesMasivasTest.php tests/Feature/AtajosDelPanelTest.php
~/bin/carga-segura u5-final-maria -- env U5_DB=mariadb bash .superpowers/minimax/u5-busqueda-teclado/pest.sh tests/Feature/BusquedaGlobalTest.php tests/Feature/BusquedaGlobalDeRecursosTest.php tests/Feature/SafeCsvTest.php tests/Feature/AccionesDeUsuariosTest.php tests/Feature/UserResourceAccionesMasivasTest.php tests/Feature/AtajosDelPanelTest.php
# 2. La suite que viaja al proyecto generado, entera (MariaDB: el motor por omisión de config/database.php)
~/bin/carga-segura u5-final-suite -- env U5_DB=mariadb bash .superpowers/minimax/u5-busqueda-teclado/pest.sh --testsuite=Feature,Unit
# 3. Teclas
node --test tests/js/
# 4. Estático
~/bin/carga-segura u5-final-stan -- bash .superpowers/minimax/u5-busqueda-teclado/php.sh vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura u5-final-pint -- bash .superpowers/minimax/u5-busqueda-teclado/php.sh vendor/bin/pint --test app/Actions app/Support/Csv app/Filament/Resources app/Providers/Filament tests/Feature/BusquedaGlobalTest.php tests/Feature/BusquedaGlobalDeRecursosTest.php tests/Feature/SafeCsvTest.php tests/Feature/AccionesDeUsuariosTest.php tests/Feature/UserResourceAccionesMasivasTest.php tests/Feature/AtajosDelPanelTest.php
```

Si la suite entera (paso 2) trae rojos que ya estaban en `origin/develop` a62d497 sin este carril, se anotan en
`reporte.md` con el nombre del test y la evidencia de que fallan igual en la base; no se arreglan acá.

## Fuera de alcance

- **Desactivar usuarios** (`SoftDeletes`, restaurar, aviso «Deshacer»), invitaciones y roles en español: carril U2.
- Igualar el formulario de usuario (`UserResource.php:115`) a la regla «solo repartes roles que tienes»: pregunta
  abierta para César; toca la zona de U2.
- Búsqueda y atajos de la **app del cliente** (Inertia + React): fase posterior, depende de U7.
- Data classes (`spatie/laravel-data`) y cualquier dependencia nueva.
- Acciones masivas de `OnboardingTourResource`; exportación en cola o a Excel (depende de U1).
- Búsqueda global de recursos de paquetes (Shield, panel ARCOP).
- Permiso propio `export_user`; página de solo lectura de usuarios; atajos configurables.
- E2E Playwright y capturas de la hoja (claro/oscuro, escritorio): se hacen en la parada con César, antes de integrar.
- Push, PR, merge y cualquier cambio en `UserPolicy`, `GuardaDeRolAdministrador` o el generador (`generador/`, `tools/`).

PLAN_LISTO
