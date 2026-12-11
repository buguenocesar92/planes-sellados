# Plan: filament-shield 4.2.0 → 4.3.1 en feria sin cambiar ninguna clave de permiso

## Datos de cliente: no
El plan no contiene datos personales ni de clientes: solo configuración, claves de permisos y tests.

## Objetivo
Subir `bezhansalleh/filament-shield` a `~4.3.1` sin que cambie NINGUNA clave de permiso. Las claves se calculan para
recursos, páginas, widgets y permisos custom, y se escriben en la BD con `shield:generate`.

Producción corre `shield:generate` en cada arranque (`docker/docker-entrypoint.prod.sh:92`) y en
`database/seeders/PermisosRolesSeeder.php:33`. Si una clave cambia, el rol pierde el permiso sin que nadie lo note.
Es zona sensible: autorización.

## Diagnóstico
- `composer.json:14`: `"bezhansalleh/filament-shield": "~4.2.0"`. El lock está en 4.2.0.
- `config/filament-shield.php:56-60`: `separator => '_'`, `case => 'snake'`.
  - En 4.3.1, `FilamentShield::validateSeparatorCaseCompatibility()` (`src/FilamentShield.php:218-236`) lanza
    `InvalidArgumentException` con `_` + snake. Se llama en `buildPermissionKey()` (:242), ANTES del closure. Es el
    fallo de #166.
  - Fuente leída por el arquitecto: tarball del tag 4.3.1 de GitHub. El constructor la confirma en su vendor (Tarea 2,
    paso 5).
- `app/Providers/AppServiceProvider.php` (bloque `$this->app->extend('filament-shield', …)`, ~:96-101): el closure
  `buildPermissionKeyUsing` arma todas las claves de recursos, páginas y widgets, y NO usa `$case`.
  - Por eso `case` puede pasar a un valor que el validador acepte (`pascal`) sin cambiar esas claves.
  - En 4.3.1, `case` solo se usa en `buildPermissionKey` (:242, :253, :268) y en la ruta custom
    (`src/Concerns/HasEntityTransformers.php:100`).
- Novedad de 4.3.0 (upstream #739): los permisos custom también pasan por el closure
  (`HasEntityTransformers::resolveCustomPermissionKey()`), con `entity: 'custom'`, `affix: null` y `subject` igual al
  nombre crudo del permiso.
  - El closure actual declara `string $affix`: con `null` lanza `TypeError`.
  - Si el closure devuelve `null`, la clave se formatea con `case`. Eso no pasa si
    `permissions.format_custom_permission_keys` es `false`: se lee en `HasEntityTransformers.php:91` y por omisión es
    `true`.
- `shield:generate` escribe exactamente lo que devuelven `getResources/getPages/getWidgets/getCustomPermissions`
  (4.3.1 `src/Commands/GenerateCommand.php:174-208` y `:309`; `Support/Utils.php:293-304`). La instantánea de la
  Tarea 1 cubre esa misma fuente, y además la Tarea 2 trae un test con BD para el CI.
- `resources.manage` (`config/filament-shield.php:87-95`, con RoleResource y 5 métodos) se mezcla con los métodos por
  omisión porque `policies.merge => true` (`:64`): RoleResource calcula 12 permisos. No se toca.
- La resolución de `RolePolicy` (`Utils::getRolePolicyPath()`) es idéntica en 4.2.0 y 4.3.1. `enforcePolicies()` es
  nueva y opt-in, así que no aplica.
- Las claves se calculan sin BD: `tests/Feature/NomenclaturaPermisosShieldTest.php` corre en local. Solo falla su caso
  `cada permiso que exigen páginas y widgets existe en la BD` (:50), que consulta `Permission`.

## Patrones de diseño (Refactoring Guru)
No se introduce ningún patrón. El closure ya es una Strategy que provee Shield (`buildPermissionKeyUsing`); solo se
amplía para el caso `custom`. El test nuevo es de caracterización (instantánea, *golden master*).

## Entorno
- `P=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH`.
  - Todo `php`, `composer` y `git commit` va con `PATH=$P`. `COMPOSER_NO_INTERACTION=1`.
- El `.env` se prepara en la Tarea 1, paso 1. No se commitea ni se imprime.
- Formato: el CI corre `./vendor/bin/pint --test` (`.github/workflows/ci.yml:136-137`).
  - Antes de cada commit: `PATH=$P php vendor/bin/pint <rutas PHP de la tarea>`.
  - Después: `verificar.sh shield-43 <N> 'PATH=<P expandido> php vendor/bin/pint --test <rutas PHP de la tarea>'` tiene
    que salir 0.
  - Si Pint cambia el formato de un bloque marcado «exactamente así», se acepta el cambio y se anota en `reporte.md`.
- Base fija: `60014e9dbcd75fcea1bd0ba79c674b12fe946151` (merge de #168 en develop). No hacer `git fetch`, `rebase`
  ni `merge`. `lock-solo-shield.sh` compara contra esa base.
- Sin Docker. Sin push ni PR. No tocar `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- No correr `shield:generate`, `shield:install`, `shield:setup` ni nada que escriba policies o en la BD local.
- Commit: `PATH=$P git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  - Mensaje en español y sin atribución a IA. Nunca `--no-verify`.
- Toda verificación va con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh shield-43 <1|2|final> [--rojo] '<comando>'`.
  - `verificacion.txt` es de solo anexar.
- `T` = `PATH=<P expandido> php vendor/bin/pest --colors=never`. Escribir el PATH literal en cada comando.
- Si un comando falla con «No queda espacio en el dispositivo» (`/tmp` sin inodes): `bloqueo.md` y detenerse. No
  borrar nada en `/tmp`.

## Tarea 1: instantánea de las claves con 4.2.0 (sin tocar dependencias)

### Pasos
0. Herramientas:
   `verificar.sh shield-43 1 'bash -c "test -d /tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer && test -d /tmp/pest-privado-develop-verde/bin && PATH=<P expandido> command -v php composer && PATH=<P expandido> php -r \"exit(PHP_VERSION_ID>=80400?0:1);\""'`.
   Tiene que salir 0. Si no: `bloqueo.md` y detenerse.
   - Antes del install, anotar en `reporte.md` la salida de `git config --get core.hooksPath`.
   - `post-install-cmd` (`composer.json:84-86`) hace `git config core.hooksPath .githooks` en el `.git/config` compartido.
   - Después del install, comprobar que sigue igual. Si cambió: `bloqueo.md` y detenerse, sin revertirlo a mano.
1. Preparar el entorno, en este orden:
   - Si no hay `.env`: `cp .env.example .env` y
     `sed -i 's/^BACKUP_NOTIFICATION_EMAIL=$/BACKUP_NOTIFICATION_EMAIL=ci@example.invalid/' .env`. Sin esa variable,
     `spatie/laravel-backup` aborta el arranque.
   - `PATH=$P composer install`.
   - Si el `.env` no tiene `APP_KEY`: `PATH=$P php artisan key:generate`.
2. `mkdir -p tests/Fixtures` y luego
   `APP_ENV=testing PATH=$P php -d display_errors=stderr .superpowers/minimax/shield-43/claves-shield.php > tests/Fixtures/claves-permisos-shield.json`.
   - El generador ya está escrito y no se modifica.
   - `APP_ENV=testing` hace que coincida con el entorno del test (`phpunit.xml:23`).
   - `display_errors=stderr` evita que un aviso ensucie el JSON.
3. Comprobar la instantánea:
   `verificar.sh shield-43 1 'python3 .superpowers/minimax/shield-43/instantanea-ok.py'`.
   - El script ya está escrito y no se modifica.
   - Exige los 9 FQCN de recurso exactos, 12 métodos en cada uno, `view_any_user` y `view_any_role`, y los nombres
     exactos de páginas, widgets y custom.
   - Si falla: `bloqueo.md` y detenerse.
   - Origen de los datos: el arquitecto corrió este mismo generador con 4.2.0 sobre `origin/develop` + #168 (worktree
     `feria-menores-sin-shield`). Salieron 9 recursos (Feria, Fiscalizacion, Fiscalizador, Puesto, Rubro, User,
     VistaFeria, OnboardingTour y Role), cada uno con 12 métodos. También 2 páginas (`page_AnalisisFeria`,
     `page_EscanerCedula`), 3 widgets (`widget_FeriaStatsWidget`, `widget_PatenteVsMorosidadChart`,
     `widget_RubrosComunesChart`) y los 5 custom.
4. Crear `tests/Feature/ClavesPermisosShieldTest.php` exactamente así:

```php
<?php

use BezhanSalleh\FilamentShield\FilamentShield;

/**
 * Candado de TODAS las claves de permisos que calcula Shield (recursos, páginas, widgets y custom).
 *
 * Las claves viven en la BD de producción, asignadas a roles, y `shield:generate` (que corre en
 * cada arranque) escribe exactamente estas. Si una actualización de filament-shield, o un cambio
 * de config o del closure, cambia una sola, el rol pierde ese permiso en silencio. La instantánea
 * `tests/Fixtures/claves-permisos-shield.json` se tomó con 4.2.0: cambiarla es una decisión de
 * autorización, no un ajuste de test.
 *
 * @return array{resources: array<string, array<string, string>>, pages: list<string>, widgets: list<string>, custom: list<string>}
 */
function clavesPermisosShield(): array
{
    $shield = app(FilamentShield::class);

    $recursos = [];
    foreach ($shield->getResources() ?? [] as $r) {
        $metodos = [];
        foreach ($r['permissions'] as $metodo => $p) {
            $metodos[$metodo] = $p['key'];
        }
        ksort($metodos);
        $recursos[$r['resourceFqcn']] = $metodos;
    }
    ksort($recursos);

    $claves = fn (?array $entidades): array => collect($entidades ?? [])
        ->flatMap(fn (array $e): array => array_keys($e['permissions']))
        ->sort()->values()->all();

    $custom = array_keys($shield->getCustomPermissions() ?? []);
    sort($custom);

    return [
        'resources' => $recursos,
        'pages' => $claves($shield->getPages()),
        'widgets' => $claves($shield->getWidgets()),
        'custom' => $custom,
    ];
}

/** @return array<string, mixed> */
function instantaneaClavesShield(): array
{
    return json_decode(
        (string) file_get_contents(base_path('tests/Fixtures/claves-permisos-shield.json')),
        true,
        flags: JSON_THROW_ON_ERROR,
    );
}

it('calcula exactamente las claves de permisos de la instantánea', function () {
    expect(clavesPermisosShield())->toBe(instantaneaClavesShield());
});

it('mantiene las mismas claves tras recrear Shield como hace Octane', function () {
    $antes = clavesPermisosShield();

    app()->forgetScopedInstances();

    expect(clavesPermisosShield())->toBe($antes)->toBe(instantaneaClavesShield());
});

it('deja los permisos custom tal cual están en la config', function () {
    expect(clavesPermisosShield()['custom'])->toBe([
        'acceso_panel_feria',
        'editar_configuracion_feria',
        'gestionar_fiscalizadores',
        'reembolsar_pagos',
        'usar_app_feria',
    ]);
});
```

5. `verificar.sh shield-43 1 '<T expandido> tests/Feature/ClavesPermisosShieldTest.php'`: salida 0 (3 pasan) con 4.2.0.
   - Si no sale 0: `bloqueo.md` con la salida y detenerse.
   - No regenerar la instantánea con otro `APP_ENV`.
6. Se comprueba en el paso 7b, cuando estén los tres archivos nuevos.
   - Si `filament:upgrade` (post-autoload-dump del paso 1) tocó `public/`: `git checkout -- public/` y anotarlo en
     `reporte.md`.
   - Cualquier otro cambio: `bloqueo.md`.
6b. Crear `tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php` con el contenido exacto del bloque PHP de la
   Tarea 2, paso 8 (se escribe aquí, con 4.2.0, para que el CI lo pruebe primero sin la subida). Comprobar que carga:
   - `verificar.sh shield-43 1 'PATH=<P expandido> php -l tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php'`:
     salida 0.
   - `verificar.sh shield-43 1 'bash -c "<T expandido> --list-tests tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php 2>&1 | grep -qiE \"shield.generate.escribe\""'`:
     salida 0.
7. Formatear con Pint `tests/Feature/ClavesPermisosShieldTest.php tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php`
   y verificar con `pint --test` (ver Entorno).
7b. `git status --short --untracked-files=all` tiene que mostrar exactamente:
   `?? tests/Feature/ClavesPermisosShieldTest.php`, `?? tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php` y
   `?? tests/Fixtures/claves-permisos-shield.json`.
   - Si `filament:upgrade` tocó `public/`: `git checkout -- public/` y anotarlo en `reporte.md`.
   - Cualquier otro cambio: `bloqueo.md`.
8. Commit: `test(permisos): instantánea de las claves de Shield antes de subir a 4.3`.
   - Rutas: `tests/Feature/ClavesPermisosShieldTest.php tests/Fixtures/claves-permisos-shield.json tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php`.

## Tarea 2: subir a 4.3.1 con las mismas claves

### Pasos
1. En `composer.json`, cambiar SOLO `"bezhansalleh/filament-shield": "~4.2.0"` por `"~4.3.1"`.
2. Actualizar sin scripts y reconstruir el registro de paquetes:
   - `PATH=$P composer update bezhansalleh/filament-shield --no-scripts`, sin `-W` ni `--with-dependencies`.
   - Después, `verificar.sh shield-43 2 'PATH=<P expandido> php artisan package:discover'`. Si sale distinto de 0:
     `bloqueo.md` con la salida y detenerse.
   - Si Composer exige actualizar otro paquete: `bloqueo.md` y detenerse.
3. Alcance del lock: `verificar.sh shield-43 2 'bash .superpowers/minimax/shield-43/lock-solo-shield.sh'` tiene que
   salir 0. El script ya está escrito y no se modifica.
4. Rojo esperado, todavía sin tocar config ni closure:
   - Primero, que el texto del error exista en el vendor instalado:
     `verificar.sh shield-43 2 'grep -rn "cannot be used with the" vendor/bezhansalleh/filament-shield/src'` debe
     salir 0. Si no: `bloqueo.md`.
   - `verificar.sh shield-43 2 --rojo '<T expandido> tests/Feature/ClavesPermisosShieldTest.php'`.
   - Además, el motivo exacto:
     `verificar.sh shield-43 2 'bash -c "<T expandido> tests/Feature/ClavesPermisosShieldTest.php 2>&1 | grep -q \"cannot be used with the\""'`
     tiene que salir 0.
   - Si el rojo es por otra causa: `bloqueo.md` y detenerse.
5. Evidencia del vendor instalado:
   - Usos de `case`:
     `verificar.sh shield-43 2 'grep -rnE "(->case\b|permissions\.case|.case.\s*=>|case:)" vendor/bezhansalleh/filament-shield/src'`.
     Tiene que salir 0, porque al menos `buildPermissionKey` lo usa. Si sale 1: `bloqueo.md`.
   - Nombres que inyecta la ruta custom:
     `verificar.sh shield-43 2 'grep -rn -A12 "function resolveCustomPermissionKey" vendor/bezhansalleh/filament-shield/src'`.
     Tiene que salir 0. Si los nombres inyectados no están todos en {`entity`, `affix`, `subject`, `case`,
     `separator`}: `bloqueo.md` con la salida y detenerse, sin adaptar el closure por cuenta propia. Copiar en
     `reporte.md` los nombres inyectados (el closure tiene valores por omisión para
     `case` y `separator`, por si no se inyectan).
   - Las tres piezas de la ruta custom:
     `verificar.sh shield-43 2 'bash -c "grep -rn format_custom_permission_keys vendor/bezhansalleh/filament-shield/src && grep -rnE \"affix.?\s*(=>|:)\s*null\" vendor/bezhansalleh/filament-shield/src && grep -rnE \"entity.?\s*(=>|:)\s*.custom\" vendor/bezhansalleh/filament-shield/src"'`
     tiene que salir 0.
   - En `reporte.md`, justificar cada resultado de `case` que aparezca fuera de `buildPermissionKey`,
     `defaultPermissionKeyBuilder`, `transformCustomPermissions` y `resolveCustomPermissionKey`.
   - Si alguno arma o separa claves de recursos, páginas o widgets sin pasar por el closure: `bloqueo.md` y detenerse.
6. `config/filament-shield.php`: REEMPLAZAR el comentario de las líneas 52-55 («IMPORTANTE: snake + '_' reproduce…») y
   el bloque `permissions` por esto. No dejar el comentario viejo: con `pascal` sería falso.

```php
    // IMPORTANTE: las claves deben seguir en el formato de la BD (view_any_user, page_X, acceso_panel_feria).
    // Antes era 'snake'; filament-shield 4.3 prohíbe el separador '_' con 'snake' (lo valida ANTES del closure).
    // Las claves NO las arma `case`: las arma el closure buildPermissionKeyUsing de
    // AppServiceProvider, que lo ignora. 'pascal' solo satisface la validación.
    // format_custom_permission_keys=false: los permisos custom quedan tal cual
    // (acceso_panel_feria, …) aunque el closure dejara de manejarlos; con true, 4.3 los pasaría a PascalCase.
    'permissions' => [
        'separator' => '_',
        'case' => 'pascal',
        'generate' => true,
        'format_custom_permission_keys' => false,
    ],
```

7. `app/Providers/AppServiceProvider.php`: el closure de `buildPermissionKeyUsing` pasa a ser:

```php
            fn (FilamentShield $shield): FilamentShield => $shield->buildPermissionKeyUsing(
                fn (string $entity, ?string $affix, string $subject, string $case = 'snake', string $separator = '_'): string => match (true) {
                    // 4.3 también pasa los permisos custom por aquí (affix null): se guardan tal cual.
                    $entity === 'custom' || $affix === null => $subject,
                    in_array($affix, ['page', 'widget'], true) => $affix.$separator.$subject,
                    default => Str::of((string) $affix)->snake().$separator.Str::of($subject)->snake()->toString(),
                }
            )
```

   Además, justo después de la línea 88 (`// los referencian roles, policies y tests; los recursos siguen el v4 (snake_case).`)
   agregar:
   `// Desde Shield 4.3 los permisos custom también pasan por este closure (entity 'custom', affix null): se devuelven tal cual (acceso_panel_feria, …).`
   `resources.manage` NO se toca.
8. `tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php` YA se creó en la Tarea 1 (paso 6b) y aquí NO se
   modifica. Necesita BD y se ejecuta en el CI. Volver a comprobar que carga con 4.3.1:
   - `verificar.sh shield-43 2 'PATH=<P expandido> php -l tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php'`:
     salida 0.
   - `verificar.sh shield-43 2 'bash -c "<T expandido> --list-tests tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php 2>&1 | grep -qiE \"shield.generate.escribe\""'`:
     salida 0.

   Contenido exacto:

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\DatabaseTransactions;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\PermissionRegistrar;

uses(DatabaseTransactions::class);

// La caché de Spatie no debe quedar con IDs que el rollback de la transacción borra.
afterEach(fn () => app(PermissionRegistrar::class)->forgetCachedPermissions());

/*
 * Lo que de verdad importa es lo que `shield:generate` ESCRIBE en la BD: producción lo corre en cada
 * arranque (docker/docker-entrypoint.prod.sh) y lo corre el seeder de roles. El CI ya sembró permisos
 * antes de Pest, así que se vacía la tabla DENTRO de la transacción (se revierte al terminar) y se
 * exige que generar escriba exactamente las claves de la instantánea, ni una más ni una menos.
 */
it('shield:generate escribe en la BD exactamente las claves de la instantánea', function () {
    Permission::query()->delete();
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(Artisan::call('shield:generate', [
        '--all' => true,
        '--panel' => 'feria',
        '--option' => 'permissions',
        '--no-interaction' => true,
    ]))->toBe(0);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    $instantanea = json_decode(
        (string) file_get_contents(base_path('tests/Fixtures/claves-permisos-shield.json')),
        true,
        flags: JSON_THROW_ON_ERROR,
    );
    $esperadas = collect($instantanea['resources'])
        ->flatMap(fn (array $metodos): array => array_values($metodos))
        ->merge($instantanea['pages'])
        ->merge($instantanea['widgets'])
        ->merge($instantanea['custom'])
        ->unique()->sort()->values()->all();

    expect(Permission::query()->distinct()->pluck('guard_name')->all())->toBe(['web'])
        ->and(Permission::query()->count())->toBe(count($esperadas))
        ->and(Permission::query()->pluck('name')->sort()->values()->all())->toBe($esperadas);
});
```

9. Verde local (sin BD):
   - `verificar.sh shield-43 2 '<T expandido> tests/Feature/ClavesPermisosShieldTest.php'`: salida 0, 3 pasan.
   - `NomenclaturaPermisosShieldTest` corre completo en el CI. En local no se corre: su caso con BD falla sin BD, y
     `ClavesPermisosShieldTest` ya cubre las claves de páginas y widgets, incluido el caso Octane.
   - Cualquier otro resultado: `bloqueo.md`.
   - La instantánea `tests/Fixtures/claves-permisos-shield.json` NO se edita en esta tarea. Si no coincide:
     `bloqueo.md` con el diff y detenerse.
10. `git status --short --untracked-files=all`: se comprueba en el paso 11c, después del CHANGELOG.
    - Si algo cambió en `public/`: `git checkout -- public/` y anotarlo.
    - Cualquier otro archivo: `bloqueo.md`.
11. `verificar.sh shield-43 2 'bash -c "PATH=<P expandido> composer audit --locked --no-dev"'`: salida 0.
    - Si sale distinto de 0, revisar los paquetes de los avisos. El lock solo cambia filament-shield (lo garantiza
      `lock-solo-shield.sh`), así que un aviso de otro paquete ya estaba en develop.
    - Si ningún aviso es de `bezhansalleh/filament-shield`, anotarlos en `reporte.md` y seguir.
    - Si no: `bloqueo.md`.
11b. `CHANGELOG.md`: bajo `## Sin publicar`, ANTES de `### 2026-12-05 · Dependencias`, agregar:
```markdown
### 2026-12-06 · Dependencias

- **`bezhansalleh/filament-shield` sube de `~4.2.0` a `~4.3.1` sin cambiar ninguna clave de permiso.** 4.3 prohíbe el separador `_` con `case => 'snake'`, así que `permissions.case` pasa a `pascal` solo para pasar esa validación: las claves las sigue armando el closure de `AppServiceProvider`, que ignora `case`. Se agrega `format_custom_permission_keys => false` y el closure maneja también los permisos custom, que en 4.3 pasan por él.
  **Al desplegar:** `composer install` sobre el lock nuevo. Sin migraciones; `shield:generate` sigue siendo idempotente y escribe las mismas claves.
- **Se agregan los candados `ClavesPermisosShieldTest` (instantánea de todas las claves, tomada con 4.2.0) y `ShieldGenerateEscribeLasMismasClavesTest` (lo que `shield:generate` escribe en la BD).**
```
11c. `git status --short --untracked-files=all` tiene que mostrar solo modificados (` M`):
    `composer.json composer.lock config/filament-shield.php app/Providers/AppServiceProvider.php CHANGELOG.md`.
    - Si algo cambió en `public/`: `git checkout -- public/` y anotarlo.
    - Cualquier otro archivo: `bloqueo.md`.
12. Formatear con Pint `config/filament-shield.php app/Providers/AppServiceProvider.php`
    y verificar con `pint --test` (ver Entorno). Después, repetir el comando verde del paso 9.
13. Commit: `fix(deps): filament-shield 4.3.1 sin cambiar claves de permisos (separador _ con case pascal y closure para custom)`.
    - Rutas: `composer.json composer.lock config/filament-shield.php app/Providers/AppServiceProvider.php CHANGELOG.md`.

## Verificación final
- `verificar.sh shield-43 final 'bash .superpowers/minimax/shield-43/lock-solo-shield.sh'`
- `verificar.sh shield-43 final '<T expandido> tests/Feature/ClavesPermisosShieldTest.php'`
- `verificar.sh shield-43 final 'red-team-fuzzer --base 60014e9dbcd75fcea1bd0ba79c674b12fe946151 .'`
- `verificar.sh shield-43 final 'universal-pattern-detector --with-semgrep --base 60014e9dbcd75fcea1bd0ba79c674b12fe946151 .'`
- En el CI del PR corren PHPStan nivel 8 y las suites con BD:
  - `ShieldGenerateEscribeLasMismasClavesTest`;
  - `MatrizRolesProduccionTest`;
  - `PermisosPersonalizadosDeShieldTest`;
  - `AccesoRolesTest`;
  - `CandadoDeShieldPorPaginaYWidgetTest`;
  - `RolesHacenSuTrabajoTest`;
  - `PermisosVisibilidadPanelTest`;
  - `ConvencionPermisosPanelTest`;
  - el caso con BD de `NomenclaturaPermisosShieldTest`.
- `.superpowers/minimax/shield-43/reporte.md` con las salidas tal cual y `git diff --stat 60014e9dbcd75fcea1bd0ba79c674b12fe946151...HEAD`.
- `reporte.md` incluye una sección `Riesgo de producción: shield:generate || true` que cite
  `docker/docker-entrypoint.prod.sh:92` y explique el riesgo descrito en «Crítica del plan». No se cambia en este PR.

## Verificación en GitHub (arquitecto, después de construir)
- Primero, el arquitecto publica solo el commit de la Tarea 1
  (`git push origin <sha-tarea-1>:refs/heads/bugfix/claude-filament-shield-43-20261206`) y corre `ci-github.sh` sobre
  ese SHA. `ShieldGenerateEscribeLasMismasClavesTest` tiene que pasar con 4.2.0. Si falla, se abre `-r2` sobre el
  test, no sobre la subida.
- Después, el arquitecto publica la rama, abre el PR a develop y corre
  `ci-github.sh --repo Graneros-Municipalidad/feria-graneros --sha <cabeza> --intervalo 120`.
- La aprobación final queda condicionada a que pasen en verde el job de tests completo (con
  `ShieldGenerateEscribeLasMismasClavesTest`) y PHPStan nivel 8.
- Si falla, se abre una ronda `-r2` con el motivo.
- Si el guard del panel no es `web` y la aserción `guard_name` falla, se corrige en esa ronda: no es un cambio de
  claves.

## Fuera de alcance
- Restringir los permisos de RoleResource.
- Migrar a la nomenclatura de v4.
- Policies.
- muni-ui y cualquier otro paquete.
- Workflows.
- Los repos control-acceso, licencias y credenciales: tendrán planes propios.

## Crítica del plan
- `case => 'pascal'` es un valor que no se usa. Si mañana se borra el closure, las claves pasarían a PascalCase.
  - El riesgo ya existía con `snake`.
  - Lo cubre la instantánea: cualquier cambio de clave rompe `ClavesPermisosShieldTest` en local y
    `ShieldGenerateEscribeLasMismasClavesTest` en el CI.
- Primer sellado objetado por Opus. Se corrigieron sus 8 puntos:
  - El diagnóstico de `manage` estaba mal: se borró el paso que lo tocaba.
  - `.env` con `BACKUP_NOTIFICATION_EMAIL` ficticio.
  - `composer update --no-scripts`.
  - Evidencia por grep del vendor y test con BD de `shield:generate`.
  - Opción `format_custom_permission_keys` verificada en el código fuente de 4.3.1.
  - Rojo con el motivo literal.
  - `APP_ENV=testing` en el generador.
  - Verde sin `--filter`, con el resumen exacto.
- No se puede probar en local la escritura en BD: la cubre el CI con MariaDB.
- Segunda ronda de Opus, 7 puntos corregidos:
  - El test con BD vacía la tabla dentro de la transacción, exige salida 0 y compara por igualdad exacta.
  - `(string) $affix` para PHPStan.
  - (el criterio de verde se reemplazó en la tercera ronda).
  - Criterio para `composer audit`.
  - Origen de los conteos.
  - Los puntos 2 y 3 quedan como riesgos aceptados (abajo).
- Tercera ronda de Opus, 9 puntos corregidos:
  - Orden `.env` → `composer install` → `key:generate`.
  - Pint antes de cada commit.
  - Verde separado por archivo, sin aceptar `6 passed`.
  - Instantánea validada con nombres exactos (`instantanea-ok.py`).
  - `display_errors=stderr`.
  - grep de `case` y de la ruta custom con regex tolerante.
  - `php -l` y `--list-tests` del test con BD.
  - Sección de riesgo de producción en `reporte.md`.
- Cuarta ronda de Opus:
  - Base fija 60014e9, sin fetch ni rebase.
  - El comentario viejo de la config se reemplaza.
  - El texto del error se comprueba en el vendor.
  - Comentario exacto del closure.
  - `NomenclaturaPermisosShieldTest` queda solo en el CI (el filtro local era ambiguo).
  - El borrado en cascada está verificado: `database/migrations/2026_06_01_164859_create_permission_tables.php:60,84,104,109`
    tienen `onDelete('cascade')`.
- Quinta ronda de Opus:
  - Valores por omisión de `case` y `separator` en el closure.
  - grep de los nombres inyectados en la ruta custom.
  - Regex tolerante en `--list-tests`.
  - Salida esperada del grep de `case`.
  - Guard y cantidad exacta en el test con BD.
  - Verificación en GitHub como condición de aprobación.
- Octava ronda de Opus:
  - CI de la Tarea 1 con 4.2.0 antes de publicar la subida.
  - `git status` con `--untracked-files=all` y en el orden correcto.
  - El test Octane resuelve, olvida y vuelve a resolver.
- Séptima ronda de Opus:
  - Entrada en `CHANGELOG.md`.
  - `afterEach` que limpia la caché de Spatie.
  - El test con BD se crea en la Tarea 1, con 4.2.0, para que el CI lo pruebe antes de la subida.
- Sexta ronda de Opus:
  - Paso 0 que comprueba las herramientas.
  - `core.hooksPath` vigilado.
  - Corte si falla `package:discover`.
  - Corte si los nombres inyectados no son los esperados.
- Riesgo aceptado: los permisos custom tienen dos defensas, la rama `custom` del closure y
  `format_custom_permission_keys=false`. No hay un test que pruebe cada una por separado.
  - En 4.3.1, `buildPermissionKey` es privada y `resolveCustomPermissionKey` protegida, así que no se pueden llamar
    desde un test.
  - Lo que sí queda cubierto es el resultado: la instantánea y el test con BD exigen los nombres crudos.
- Riesgo conocido de producción, fuera de alcance de este PR:
  - `docker/docker-entrypoint.prod.sh:92` corre `shield:generate … || true`. Si una config incompatible (como la de
    #166) hiciera fallar el comando, el arranque lo ignora y los permisos nuevos no se crean.
  - `PermisosRolesSeeder.php:33` sí lo llamaría y detendría el despliegue.
  - Hay que reportarlo en el informe de cierre para que César decida si quita el `|| true`.
- Crítica del plan al sellar: `ARQ_CRITICOS=copilot,deepseek,opus`.

PLAN_LISTO
