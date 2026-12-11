# Plan: silencios de PHPStan a mínimo y huecos de tests P1 (carril mejora-phpstan-baseline)

Spec: `docs/superpowers/specs/2026-12-01-mejora-phpstan-baseline-design.md`.
Entidad Hefesto. Base `origin/develop` a62d497a. Rama `feature/mejoras-nucleo-specs`, worktree `~/ai-worktrees/hefesto-mejoras`.
El diagnóstico se hizo **sin medir en vivo**: no se corrió PHPStan, Pest ni composer, por la prioridad de carga de `seguridad-graneros` del 1-dic. La primera corrida real ocurre en la Tarea 1.

## Diagnóstico

- No existe `phpstan-baseline.neon`, ni en el worktree ni en `origin/develop`. `phpstan.neon` no incluye ninguno. Hay 0 `@phpstan-ignore*` en `app/ tools/ generador/ presets/`. El CI corre PHPStan (`.github/workflows/ci.yml:157,209`). La deuda real son los silencios escritos a mano en `phpstan.neon`.
- `phpstan.neon`, `ignoreErrors`, 4 entradas:
  1. `class.notFound` `#Hefesto\\Declarativo\\#` en `tools/motor-declarativo/runtime-php.php`. **Queda.** `tools/` viaja al proyecto generado y `packages/` no (`generador/Operaciones/Exclusiones.php:114`). Decisión D2 de la spec.
  2. `class.notFound` Inertia/Ziggy en `presets/inertia-react/archivos/app/*`. Se va en la Tarea 4.
  3. `staticMethod.notFound` `EventoData::collect()` en `presets/inertia-react/archivos/app/Http/Controllers/Consola/EventosController.php:92`. Se va en la Tarea 4.
  4. `isset.offset` en `tools/usar-paquete-compartido.php`. Se va en la Tarea 1. El `isset` es el de `:214`:
     - `$cfg['clases']` (`:190-194`) y `$archivoDe` (`:206-210`) tienen las mismas 3 claves literales, así que `isset($archivoDe[$clase])` es siempre verdadero para PHPStan;
     - si el error resultara estar en otra línea (`:80`, `:198` o `:324`), corregir esa línea con el mismo criterio: sin ignore, haciendo que el tipo diga la verdad.
- `excludePaths.analyse`, 8 entradas. La Tarea 4 reincorpora `presets/inertia-react/archivos/app/Http/Middleware/HandleInertiaRequests.php` y `presets/inertia-react/archivos/app/Data`. Se quedan fuera `TypeScriptTransformerServiceProvider.php`, `archivos/{routes,config,database,tests}` y `presets/rust-wasm/archivos/config`.
- Símbolos externos que usa el PHP del preset Inertia: `Inertia\Inertia::render` (`EscritorioController.php:58`, `EventosController.php:91`), `Inertia\Response`, `Inertia\Middleware` (`HandleInertiaRequests.php:24,34` `$rootView`, `:47-49` `version`, `:57-65` `share`), `Tighten\Ziggy\Ziggy` (`:143`, `new Ziggy` + `toArray()`) y `Spatie\LaravelData\Data` (`EventoData.php:19`, `IndicadorData.php:17`, `UsuarioDeConsolaData.php:18`, con `::collect`). Las versiones están fijadas en `tools/aplicar-frontend-inertia-react.php:120-132`: inertia-laravel `^3.3`, laravel-data `^4.23`, ziggy `^2.6`.
- `tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php:64-65` exige que el neon generado conserve `identifier: isset.offset` y `path: tools/usar-paquete-compartido.php`. Ese test cambia en la Tarea 1. `:126-141` exige que `excludePaths:` desaparezca entera del proyecto generado, así que toda entrada nueva de `excludePaths` y la clave `scanFiles:` entera van **dentro** de un bloque `# >>> sólo-en-el-scaffold … # <<< sólo-en-el-scaffold`. `:171` exige que toda línea con `presets/` esté protegida.
- Huecos de tests P1 (búsqueda por nombre, ruta, alias, firma artisan y subcomando; ver la spec §2):
  - `app/Filament/Resources/HeadlessApiTokenResource.php:42-45` (`canViewAny` con `view_any_user`), `:87-100` (acción `revoke`) y `.../Pages/ListHeadlessApiTokens.php:23-61` (acción `issueToken`): sin ningún test.
  - `app/Filament/Widgets/MovimientoReciente.php:42-91` (`cambios`) y `:103-115` (`modelosQuePuedeVer`, el filtro por `canViewAny` de cada recurso): sin ningún test.
- Patrones de test del repo:
  - Filament: `tests/Feature/UserResourceEliminacionTest.php` (`Pest\Livewire\livewire`, `callTableBulkAction`, `assertNotified`).
  - Widgets: `tests/Feature/WidgetActividadTest.php:24-55` (roles `super_admin` y `administrator`, `access_panel_admin`, sesión `auth.two_factor_verified`, `PermissionRegistrar::forgetCachedPermissions()`, `Filament::setCurrentPanel(Filament::getPanel('admin'))`).
- Modelo de token: `HeadlessApiToken::issue(string, list<string>, ?list<string>): array{plainTextToken: string, token: self}`, `findValid(string): ?self`, `revoke()`. Guarda solo `token_hash` (sha256); castea `abilities` y `allowed_ips` a array.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son correcciones de tipos, stubs de análisis estático y tests; no hay ramas por tipo ni una jerarquía nueva.
- **Strategy**, revisada con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh patron strategy`. Su regla de conveniencia dice: «Conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if basta.» El mapa `$archivoDe` tiene 3 entradas, pero son datos (clase → archivo), no algoritmos intercambiables. Se arregla unificando el dato, no con clases.
- Los stubs de la Tarea 4 no son un Proxy ni un Adapter: no se cargan en runtime, solo declaran símbolos a PHPStan (`scanFiles`).

## Global

- **Prohibido**: añadir `@phpstan-ignore*`, crear o ampliar un baseline (`phpstan-baseline.neon` o un `includes:` de uno), bajar `level` de 8, agregar entradas nuevas a `ignoreErrors` y agregar rutas a `excludePaths` (salvo el archivo de stubs de la Tarea 4, que se escanea y no se analiza). Si un error no se puede arreglar sin eso, escribirlo en `bloqueo.md` y seguir con las otras tareas.
- PHPStan **siempre completo**, nunca acotado a rutas: `~/bin/carga-segura mejoras-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`.
- Pest local con SQLite en memoria: prefijo `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`, y siempre por `~/bin/carga-segura mejoras-pest -- …`.
- Carga:
  - todo lo pesado (composer, pest, phpstan, pint) va por `~/bin/carga-segura`;
  - no tocar `CARGA_MAX_TRABAJOS` ni `CARGA_MAX_HOLGADO`;
  - nunca `pkill -f` ni `pgrep -f`; nada de docker.
  - Si sigue vigente una pausa de carga dictada por César (prioridad de otro repo), esperar a que termine antes de la Tarea 1.
- Si falta `vendor/` en el worktree:
  - comprobar que no haya otro `composer` corriendo sobre `~/ai-worktrees/hefesto-mejoras`;
  - correr `~/bin/carga-segura mejoras-composer -- composer install --no-interaction --no-progress` antes de la Tarea 1 (no cuenta como tarea).
- **Worktree compartido.** Otros carriles escriben en este worktree: `mejora-brecha-erp`, `mejora-rendimiento-nucleo`, `mejora-i18n-nucleo` y `mejora-primer-uso`.
  - No tocar sus archivos ni sus carpetas `.superpowers/minimax/<carril>`.
  - Commitear siempre con `git commit --only -- <rutas>`, sin `git add -A` y sin `git stash`.
  - Si `phpstan.neon` aparece modificado por otro carril, editar solo las líneas de este plan.
- Commits en español, sin atribución a IA. Sin push.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Tarea 1 — Quitar `isset.offset` y poner el candado de silencios

**Archivos:**
- `tools/usar-paquete-compartido.php:212-217`. Reemplazar el bucle por:
```php
// Si alguien agrega una clase a «clases» y no su archivo acá, PHPStan da
// offsetAccess.notFound: la desincronización es un error del análisis, no un
// archivo que en silencio queda sin borrar.
$aBorrar = array_map(
    static fn (string $clase): string => $dest.'/'.$archivoDe[$clase],
    array_keys($cfg['clases']),
);
```
  (Si PHPStan marca el `isset` en otra línea, ver Diagnóstico.)
- `phpstan.neon`: borrar la entrada `isset.offset` completa, con su comentario.
- `tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php:64-65`: reemplazar las dos aserciones de `isset.offset` por las del silencio que sí viaja:
```php
        ->and($resultado)->toContain('path: tools/motor-declarativo/runtime-php.php');
```
- Nuevo `tests/Generador/PhpstanSinSilenciosNuevosTest.php`:

```php
<?php

declare(strict_types=1);

/**
 * Los silencios de PHPStan solo pueden achicarse.
 *
 * No hay baseline: la deuda son las entradas escritas a mano en `ignoreErrors`
 * y las rutas de `excludePaths`. Cada una tiene su razón en un comentario. Este
 * candado fija cuáles existen. Una nueva exige editar esta lista a la vista de
 * quien revisa, y quitar una obliga a quitarla también de acá, así que la lista
 * no puede quedar con entradas muertas.
 */

/** El texto de `phpstan.neon` sin comentarios ni líneas vacías. */
function neonSinComentarios(): string
{
    $lineas = explode("\n", (string) file_get_contents(base_path('phpstan.neon')));

    return implode("\n", array_filter(
        $lineas,
        static fn (string $l): bool => trim($l) !== '' && ! str_starts_with(ltrim($l), '#'),
    ));
}

/** @return list<string> "identificador@ruta" de cada entrada de ignoreErrors. */
function silenciosDelNeon(): array
{
    $neon = neonSinComentarios();
    $desde = strpos($neon, "\n    ignoreErrors:");
    expect($desde)->not->toBeFalse('phpstan.neon perdió la clave ignoreErrors');

    $bloque = substr($neon, (int) $desde + strlen("\n    ignoreErrors:"));
    $entradas = preg_split('/^\s{8}-\s*$/m', $bloque) ?: [];

    $silencios = [];
    foreach ($entradas as $entrada) {
        if (trim($entrada) === '') {
            continue;
        }
        preg_match('/identifier:\s*(\S+)/', $entrada, $id);
        preg_match('/path:\s*(\S+)/', $entrada, $ruta);
        $silencios[] = ($id[1] ?? '?').'@'.($ruta[1] ?? '?');
    }
    sort($silencios);

    return $silencios;
}

/** @return list<string> Las rutas de excludePaths.analyse. */
function exclusionesDelNeon(): array
{
    $neon = neonSinComentarios();
    $desde = strpos($neon, "\n        analyse:");
    $hasta = strpos($neon, "\n    ignoreErrors:");
    expect($desde)->not->toBeFalse()->and($hasta)->not->toBeFalse();

    preg_match_all('/^\s+-\s+(\S.*)$/m', substr($neon, (int) $desde, (int) $hasta - (int) $desde), $m);
    $rutas = array_map('trim', $m[1]);
    sort($rutas);

    return $rutas;
}

it('ignoreErrors solo tiene los silencios permitidos', function () {
    $permitidos = [
        'class.notFound@presets/inertia-react/archivos/app/*',
        'class.notFound@tools/motor-declarativo/runtime-php.php',
        'staticMethod.notFound@presets/inertia-react/archivos/app/Http/Controllers/Consola/EventosController.php',
    ];
    sort($permitidos);

    expect(silenciosDelNeon())->toBe($permitidos);
});

it('excludePaths solo tiene las rutas permitidas', function () {
    $permitidas = [
        'presets/inertia-react/archivos/app/Data',
        'presets/inertia-react/archivos/app/Http/Middleware/HandleInertiaRequests.php',
        'presets/inertia-react/archivos/app/Providers/TypeScriptTransformerServiceProvider.php',
        'presets/inertia-react/archivos/config',
        'presets/inertia-react/archivos/database (?)',
        'presets/inertia-react/archivos/routes',
        'presets/inertia-react/archivos/tests',
        'presets/rust-wasm/archivos/config',
    ];
    sort($permitidas);

    expect(exclusionesDelNeon())->toBe($permitidas);
});

it('el nivel sigue en 8 y no hay baseline', function () {
    $neon = neonSinComentarios();

    expect($neon)->toMatch('/^\s+level:\s*(8|max)\s*$/m')
        ->and(str_contains($neon, 'baseline'))->toBeFalse('phpstan.neon incluye un baseline');

    expect(glob(base_path('*baseline*.neon')) ?: [])->toBe([]);
});

it('ningún archivo analizado silencia PHPStan en línea', function () {
    $encontrados = [];
    foreach (['app', 'tools', 'generador', 'presets'] as $raiz) {
        $iter = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path($raiz), FilesystemIterator::SKIP_DOTS));
        foreach ($iter as $archivo) {
            if ($archivo->isFile() && $archivo->getExtension() === 'php'
                && str_contains((string) file_get_contents($archivo->getPathname()), '@phpstan-ignore')) {
                $encontrados[] = substr($archivo->getPathname(), strlen(base_path()) + 1);
            }
        }
    }

    expect($encontrados)->toBe([]);
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh mejora-phpstan-baseline 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura mejoras-pest -- ./vendor/bin/pest tests/Generador/PhpstanSinSilenciosNuevosTest.php'`. Debe fallar solo «ignoreErrors solo tiene los silencios permitidos», porque `isset.offset` sigue ahí.
2. Arreglar `usar-paquete-compartido.php`, quitar la entrada del neon y ajustar `GeneradorNoLlevaPresetsAPhpstanTest.php:64-65`.
3. Verde: `bash $S/verificar.sh mejora-phpstan-baseline 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura mejoras-pest -- ./vendor/bin/pest tests/Generador/PhpstanSinSilenciosNuevosTest.php tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php tests/Generador/UsarPaqueteCompartidoOrdenaImportsTest.php tests/Generador/UsarPaqueteCompartidoPintaLaLandingTest.php tests/Generador/ElPaqueteCompartidoPodaElReadmeTest.php'`
4. PHPStan completo: `bash $S/verificar.sh mejora-phpstan-baseline 1 '~/bin/carga-segura mejoras-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash $S/verificar.sh mejora-phpstan-baseline 1 '~/bin/carga-segura mejoras-pint -- ./vendor/bin/pint --test tools/usar-paquete-compartido.php tests/Generador/PhpstanSinSilenciosNuevosTest.php tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php'`
6. Commit (`git commit --only -- tools/usar-paquete-compartido.php phpstan.neon tests/Generador/PhpstanSinSilenciosNuevosTest.php tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php`): `fix(phpstan): quita el silencio isset.offset y fija la lista de silencios permitidos`.

## Tarea 2 — Tests de emisión y revocación de tokens Headless desde el panel (P1)

Solo se agregan tests; no se cambia el código de la app. Si un test revela un defecto, documentarlo en `bloqueo.md` y no arreglarlo en este carril: la autorización de la emisión es la decisión D3 de la spec.

### Test de aceptación — `tests/Feature/HeadlessApiTokensDelPanelTest.php`

```php
<?php

use App\Filament\Resources\HeadlessApiTokenResource;
use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
use App\Models\HeadlessApiToken;
use App\Models\User;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

use function Pest\Livewire\livewire;

/**
 * El panel emite y revoca las credenciales de la API Headless. Hasta ahora
 * ningún test pasaba por esas dos acciones: un cambio que dejara el token en
 * claro en la base, o una revocación que no cortara el acceso, habría pasado
 * en verde.
 */
uses(RefreshDatabase::class);

covers(HeadlessApiTokenResource::class, ListHeadlessApiTokens::class);

beforeEach(function () {
    Role::findOrCreate('super_admin', 'web');
    Permission::findOrCreate('view_any_user', 'web');
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    $this->withSession(['auth.two_factor_verified' => true]);
});

function operadorDeTokens(bool $conPermiso): User
{
    $usuario = User::factory()->create();
    if ($conPermiso) {
        $usuario->givePermissionTo('view_any_user');
    }
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    return $usuario->refresh();
}

it('sin view_any_user no se entra al listado de tokens', function () {
    $this->actingAs(operadorDeTokens(false));

    expect(HeadlessApiTokenResource::canViewAny())->toBeFalse();
    livewire(ListHeadlessApiTokens::class)->assertForbidden();
});

it('emitir un token guarda solo su hash y los permisos elegidos', function () {
    $this->actingAs(operadorDeTokens(true));

    livewire(ListHeadlessApiTokens::class)
        ->callAction('issueToken', data: [
            'name' => 'astro-ssg-prueba',
            'abilities' => ['read:ssg'],
            'allowed_ips' => [],
        ])
        ->assertHasNoActionErrors()
        ->assertNotified('Token emitido (cópialo ahora)');

    $token = HeadlessApiToken::query()->where('name', 'astro-ssg-prueba')->sole();

    expect($token->token_hash)->toMatch('/^[0-9a-f]{64}$/')
        ->and($token->abilities)->toBe(['read:ssg'])
        ->and($token->revoked_at)->toBeNull();
});

it('el token en claro no queda en la base', function () {
    $emitido = HeadlessApiToken::issue('en-claro', ['read:ssg'], null);

    $fila = (array) DB::table((new HeadlessApiToken)->getTable())->where('id', $emitido['token']->getKey())->first();

    expect(json_encode($fila, JSON_THROW_ON_ERROR))->not->toContain($emitido['plainTextToken']);
});

it('revocar desde el panel corta el token en el acto y oculta la acción', function () {
    $this->actingAs(operadorDeTokens(true));
    $emitido = HeadlessApiToken::issue('revocable', ['read:ssg'], null);

    expect(HeadlessApiToken::findValid($emitido['plainTextToken']))->not->toBeNull();

    livewire(ListHeadlessApiTokens::class)
        ->callTableAction('revoke', $emitido['token'])
        ->assertNotified('Token revocado inmediatamente');

    expect($emitido['token']->refresh()->revoked_at)->not->toBeNull()
        ->and(HeadlessApiToken::findValid($emitido['plainTextToken']))->toBeNull();

    livewire(ListHeadlessApiTokens::class)->assertTableActionHidden('revoke', $emitido['token']);
});
```

Ajustes permitidos sin cambiar la intención:
- nombres de métodos de prueba de Filament de la versión instalada (`callAction`/`callTableAction`/`assertTableActionHidden`, comprobados con context7 o el vendor);
- el nombre exacto del panel, si no es `admin`.

No se permite debilitar las aserciones.

### Pasos
1. Esta tarea solo agrega tests, así que no hay rojo de código. Rojo de sanidad: antes de escribir el test, `bash $S/verificar.sh mejora-phpstan-baseline 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura mejoras-pest -- ./vendor/bin/pest tests/Feature/HeadlessApiTokensDelPanelTest.php'` (falla porque el archivo no existe).
2. Escribir el test. Para confirmar que detecta fallos, cambiar temporalmente `$record->revoke();` por un no-op y verlo caer. Restaurar.
3. Verde: `bash $S/verificar.sh mejora-phpstan-baseline 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura mejoras-pest -- ./vendor/bin/pest tests/Feature/HeadlessApiTokensDelPanelTest.php'`
4. PHPStan completo, con el mismo comando literal de la Tarea 1 y `verificar.sh … 2`.
5. Commit: `test(headless): emisión y revocación de tokens desde el panel`.

## Tarea 3 — Test del filtro por permiso de `MovimientoReciente` (P1, datos personales)

Solo tests; el mismo criterio que en la Tarea 2 si aparece un defecto.

### Test de aceptación — `tests/Feature/MovimientoRecienteFiltraPorPermisoTest.php`

```php
<?php

use App\Filament\Widgets\MovimientoReciente;
use App\Models\OnboardingTour;
use App\Models\User;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

use function Pest\Livewire\livewire;

/**
 * El escritorio muestra los últimos cambios, y solo de lo que cada persona
 * administra: los títulos pueden ser nombres de personas. El filtro
 * (`modelosQuePuedeVer`) no tenía ningún test. Romperlo dejaba a una oficina
 * leyendo lo que tocaron las demás.
 */
uses(RefreshDatabase::class);

covers(MovimientoReciente::class);

beforeEach(function () {
    Cache::flush();
    Role::findOrCreate('super_admin', 'web');
    $this->rolPanel = Role::findOrCreate('administrator', 'web');
    $this->rolPanel->givePermissionTo(Permission::findOrCreate('access_panel_admin', 'web'));
    foreach (['widget_movimiento_reciente', 'view_any_user', 'view_any_onboarding_tour'] as $p) {
        Permission::findOrCreate($p, 'web');
    }
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    $this->withSession(['auth.two_factor_verified' => true]);

    $sujeto = User::factory()->create();
    Activity::query()->create(['log_name' => 'default', 'description' => 'marca-usuario', 'subject_type' => User::class, 'subject_id' => $sujeto->getKey()]);
    Activity::query()->create(['log_name' => 'default', 'description' => 'marca-tour', 'subject_type' => OnboardingTour::class, 'subject_id' => 999999]);
    Activity::query()->create(['log_name' => 'default', 'description' => 'marca-sin-sujeto']);
});

/** @param list<string> $permisos */
function lectorDelEscritorio(array $permisos): User
{
    $usuario = User::factory()->create();
    $usuario->assignRole(test()->rolPanel);
    $usuario->givePermissionTo(['widget_movimiento_reciente', ...$permisos]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    return $usuario->refresh();
}

/** @return list<string> */
function marcasVistas(): array
{
    return livewire(MovimientoReciente::class)->instance()->cambios
        ->pluck('que')
        ->filter(fn (mixed $q): bool => is_string($q) && str_starts_with($q, 'marca-'))
        ->values()->all();
}

it('quien administra usuarios ve los cambios de usuarios y no los de tours', function () {
    $this->actingAs(lectorDelEscritorio(['view_any_user']));

    expect(marcasVistas())->toBe(['marca-usuario']);
});

it('quien administra tours ve los de tours y no los de usuarios', function () {
    $this->actingAs(lectorDelEscritorio(['view_any_onboarding_tour']));

    expect(marcasVistas())->toBe(['marca-tour']);
});

it('sin permiso sobre ningún recurso no ve nada', function () {
    $this->actingAs(lectorDelEscritorio([]));

    expect(marcasVistas())->toBe([]);
});

it('lo que no tiene sujeto no se muestra a nadie', function () {
    $this->actingAs(lectorDelEscritorio(['view_any_user', 'view_any_onboarding_tour']));

    expect(marcasVistas())->not->toContain('marca-sin-sujeto')
        ->and(marcasVistas())->toContain('marca-usuario', 'marca-tour');
});
```

Ajustes permitidos sin cambiar la intención:
- el nombre del permiso del widget, si Shield lo genera distinto (mirar `getWidgetPermission()` de `WidgetDePanel`);
- el permiso real de `OnboardingTourPolicy::viewAny` de `hefesto/laravel-shared`;
- el `subject_id` de tour, si la columna no es entera.

### Pasos
1. Rojo de sanidad: `bash $S/verificar.sh mejora-phpstan-baseline 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura mejoras-pest -- ./vendor/bin/pest tests/Feature/MovimientoRecienteFiltraPorPermisoTest.php'`
2. Escribir el test. Para confirmar que detecta fallos, quitar temporalmente el `->filter(...)` de `modelosQuePuedeVer()` y verlo caer. Restaurar.
3. Verde con el mismo comando, sin `--rojo`.
4. PHPStan completo (`verificar.sh … 3`), con el comando literal de la Tarea 1.
5. Commit: `test(escritorio): el movimiento reciente se filtra por lo que cada persona administra`.

## Tarea 4 — Stubs de símbolos del preset Inertia: 2 silencios y 2 exclusiones menos

Depende de la decisión D1 de la spec. Si `bloqueo.md` o la orden de la sesión dicen «D1 no», saltar esta tarea.

**Archivos:**
- Nuevo `presets/inertia-react/phpstan-stubs.php`. Declara **solo** estos símbolos, con firmas copiadas del código fuente de la versión más alta que cumple el constraint del aplicador:
  - `Inertia\Inertia::render`, `Inertia\Response` y `Inertia\Middleware` (`$rootView`, `version`, `share`);
  - `Tighten\Ziggy\Ziggy` (`__construct`, `toArray`);
  - `Spatie\LaravelData\Data` (`from`, `collect`).

  Para obtener las firmas:
  - resolver el tag con `git ls-remote --tags https://github.com/inertiajs/inertia-laravel` (ídem `tighten/ziggy` y `spatie/laravel-data`);
  - clonar con `--depth 1 --branch <tag>` en el scratchpad, **nunca** dentro del repo;
  - anotar el tag en la cabecera del stub.

  No inventar firmas ni agregar métodos que el preset no usa. Esqueleto (ajustar a la fuente real):
```php
<?php

// Símbolos para PHPStan, NO se cargan en runtime. El scaffold no instala los
// paquetes del preset Inertia (los agrega el aplicador al proyecto destino);
// sin esto PHPStan no ve las clases padre. Firmas copiadas de:
// inertiajs/inertia-laravel <tag>, tighten/ziggy <tag>, spatie/laravel-data <tag>.
// El PHPStan del proyecto generado usa los paquetes reales y es la fuente de verdad.

namespace Inertia {
    class Response implements \Illuminate\Contracts\Support\Responsable
    {
        public function toResponse($request) {}
    }

    class Inertia
    {
        /** @param array<array-key, mixed>|\Illuminate\Contracts\Support\Arrayable<array-key, mixed> $props */
        public static function render(string $component, array|\Illuminate\Contracts\Support\Arrayable $props = []): Response {}
    }

    class Middleware
    {
        /** @var string */
        protected $rootView = 'app';

        public function version(\Illuminate\Http\Request $request): ?string {}

        /** @return array<string, mixed> */
        public function share(\Illuminate\Http\Request $request): array {}
    }
}

namespace Tighten\Ziggy {
    class Ziggy implements \JsonSerializable
    {
        public function __construct(?string $group = null, ?string $url = null) {}

        /** @return array<string, mixed> */
        public function toArray(): array {}

        /** @return array<string, mixed> */
        public function jsonSerialize(): array {}
    }
}

namespace Spatie\LaravelData {
    abstract class Data
    {
        public static function from(mixed ...$payloads): static {}

        public static function collect(mixed $items, ?string $into = null): mixed {}
    }
}
```
- `phpstan.neon`:
  - quitar las entradas `ignoreErrors` de Inertia/Ziggy y de `EventoData::collect()`, con sus comentarios;
  - quitar de `excludePaths.analyse` las entradas `.../HandleInertiaRequests.php` y `.../app/Data`, y ajustar los comentarios que las justificaban;
  - agregar `presets/inertia-react/phpstan-stubs.php` a `excludePaths.analyse`;
  - agregar `scanFiles: [presets/inertia-react/phpstan-stubs.php]` bajo `parameters`, **entre `paths:` y `excludePaths:`**. El candado lee `excludePaths.analyse` hasta `ignoreErrors:`, y `ignoreErrors` hasta el final del archivo: una clave nueva puesta después de cualquiera de las dos se colaría en su lectura.

  Las dos líneas nuevas y la clave `scanFiles:` entera van dentro de bloques `# >>> sólo-en-el-scaffold (tools/quitar-lo-del-generador.php lo quita del proyecto generado)` … `# <<< sólo-en-el-scaffold`.
- `tests/Generador/PhpstanSinSilenciosNuevosTest.php`:
  - quitar de `$permitidos` las dos entradas del preset (queda solo `class.notFound@tools/motor-declarativo/runtime-php.php`);
  - en `$permitidas`, quitar `.../HandleInertiaRequests.php` y `.../app/Data` y agregar `presets/inertia-react/phpstan-stubs.php`.
- Errores reales que aparezcan en `HandleInertiaRequests.php` y en `app/Data/Consola/*.php` al entrar al análisis: se corrigen **en el código**, haciendo que los tipos digan la verdad, sin ignores. Si alguno solo se puede «arreglar» porque el stub no coincide con el paquete real, el stub está mal: corregirlo contra la fuente.
- Docblock de `tests/Feature/HookPreCommitConPhpExcluidoTest.php:12-13`: actualizar la mención de `app/Data/**` y `HandleInertiaRequests.php` como ejemplo de excluidos (solo el comentario).

### Pasos
1. Rojo: editar primero `PhpstanSinSilenciosNuevosTest.php` y `bash $S/verificar.sh mejora-phpstan-baseline 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura mejoras-pest -- ./vendor/bin/pest tests/Generador/PhpstanSinSilenciosNuevosTest.php'`
2. Stub, neon y correcciones.
3. Verde: `bash $S/verificar.sh mejora-phpstan-baseline 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura mejoras-pest -- ./vendor/bin/pest tests/Generador/PhpstanSinSilenciosNuevosTest.php tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php tests/Feature/HookPreCommitConPhpExcluidoTest.php tests/Generador/VersionesDelFrontendInertiaTest.php tests/Generador/GeneradorEligeFrontendTest.php'`
4. PHPStan completo (`verificar.sh … 4`), con el comando literal de la Tarea 1. Tiene que salir `[OK] No errors`. `reportUnmatchedIgnoredErrors` sigue activo, así que un silencio que quedó sin uso también falla.
5. `bash $S/verificar.sh mejora-phpstan-baseline 4 '~/bin/carga-segura mejoras-pint -- ./vendor/bin/pint --test presets/inertia-react/archivos/app tests/Generador/PhpstanSinSilenciosNuevosTest.php'`
6. Commit: `refactor(phpstan): la consola Inertia entra al análisis con stubs de símbolos; dos silencios menos`.

## Verificación final

- `bash $S/verificar.sh mejora-phpstan-baseline final '~/bin/carga-segura mejoras-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh mejora-phpstan-baseline final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura mejoras-pest -- ./vendor/bin/pest tests/Generador/PhpstanSinSilenciosNuevosTest.php tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php tests/Feature/HeadlessApiTokensDelPanelTest.php tests/Feature/MovimientoRecienteFiltraPorPermisoTest.php tests/Feature/HookPreCommitConPhpExcluidoTest.php'`
- `bash $S/verificar.sh mejora-phpstan-baseline final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mejora-phpstan-baseline final 'universal-pattern-detector --with-semgrep .'`

Resultado esperado:
- `ignoreErrors` pasa de 4 a 1 (2, si D1 = no);
- `excludePaths` de reglas pasa de 8 a 6, más el archivo de stubs, que se escanea;
- 0 `@phpstan-ignore` y ningún baseline.

La suite completa con MariaDB y Postgres la corre el CI del PR.

## Fuera de alcance

- El silencio `class.notFound` de `tools/motor-declarativo/runtime-php.php` y decidir si `tools/motor-declarativo` viaja (D2).
- Arreglar la autorización de emisión y revocación de tokens con un permiso propio (D3). Cambia los permisos y el seeder, así que va en un carril de seguridad aparte.
- `TypeScriptTransformerServiceProvider.php` y `archivos/{routes,config,database,tests}` del preset, y `presets/rust-wasm/archivos/config`.
- Tests de `app:doctor`, `EstadoDelSistema` y `ProgressRelationManager`, la cobertura con pcov y la prueba de mutación.
- Los archivos de los carriles `mejora-brecha-erp`, `mejora-rendimiento-nucleo`, `mejora-i18n-nucleo` y `mejora-primer-uso`.
- Push, sellado y PR. Docker. Subir el cupo de carga-segura. `pkill -f`.

> Crítica del plan omitida al sellar (ARQ_CRITICA_PLAN=0, 1-dic): la skill solo critica con DeepSeek, sin saldo, y Gemini aún no está integrado como crítico (dev-86 lo agrega). La revisión de código sí pasa por Codex y Gemini.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
