# Plan: filament-shield 4.2.0 → 4.3.1 en licencias sin cambiar ninguna clave de permiso

Réplica del cambio ya fusionado en feria-graneros (PR #170, merge `d2f175f`, CI verde), medida contra licencias.

## Datos de cliente: no
El plan no contiene datos personales ni de clientes: solo configuración, claves de permisos y tests.

## Objetivo
Subir `bezhansalleh/filament-shield` a `~4.3.1` sin que cambie NINGUNA clave de permiso. Las claves se calculan para
recursos, páginas, widgets y permisos custom, y se escriben en la BD con `shield:generate`.

Producción corre `shield:generate` en cada arranque (`docker/docker-entrypoint.prod.sh:78`, con `|| true`) y otra vez
dentro de `PermisosRolesSeeder` (`database/seeders/PermisosRolesSeeder.php:32-37`), que el mismo entrypoint llama en
`:84` sin `|| true` y con `set -e` (`:9`). Si una clave cambia, el rol pierde el permiso sin que nadie lo note. Es zona
sensible: autorización.

## Diagnóstico
- `composer.json:17`: `"bezhansalleh/filament-shield": "~4.2.0"`. `composer.lock` en 4.2.0.
- `config/filament-shield.php:53-61`: comentario «IMPORTANTE: snake + '_' reproduce…» (`:53-56`) y bloque
  `permissions` con `separator => '_'` (`:58`) y `case => 'snake'` (`:59`). No existe `format_custom_permission_keys`.
  - En 4.3.1, `FilamentShield::validateSeparatorCaseCompatibility()` (`src/FilamentShield.php:218-236`) lanza
    `InvalidArgumentException` con `_` + snake. Se llama en `buildPermissionKey()` (`:242`), ANTES del closure.
  - Medido por el arquitecto en este worktree (subida simulada y revertida): con 4.3.1 y la config actual,
    `ClavesPermisosShieldTest` sale 2 y la salida trae 6 veces «cannot be used with the».
- `app/Providers/AppServiceProvider.php:84-91`: `$this->app->extend('filament-shield', …)` con el closure
  `buildPermissionKeyUsing` en `:87-89`. Arma todas las claves de recursos, páginas y widgets, declara
  `string $affix` y `string $case` y NO usa `$case`. Es idéntico al de feria salvo el comentario de `:73-83`
  (ejemplo `page_MiTurno`) y que en `:97` hay además `$this->app->alias('filament-shield', FilamentShield::class)`,
  que no se toca.
  - Por eso `case` puede pasar a `pascal` (que el validador acepta) sin cambiar esas claves.
  - En 4.3.1, `case` solo se usa en `buildPermissionKey` (`FilamentShield.php:242, :253, :268`) y en la ruta custom
    (`src/Concerns/HasEntityTransformers.php:100, :129`). Medido con el grep de la Tarea 2, paso 5.
- Novedad de 4.3.0: los permisos custom también pasan por el closure
  (`HasEntityTransformers::resolveCustomPermissionKey()`, `:119-131`), con `entity: 'custom'`, `affix: null` y
  `subject` igual al nombre crudo.
  - El closure actual declara `string $affix`: con `null` lanza `TypeError` (medido con `closure-sin-affix.php` sobre
    la base: `FALLA: TypeError … Argument #2 ($affix) must be of type string, null given`, salida 1).
  - La ruta custom es la ÚNICA que pasa `affix: null`, y siempre con `entity: 'custom'` (`:126-127`). Por eso el closure
    nuevo devuelve el sujeto solo si `$entity === 'custom'` y LANZA `InvalidArgumentException` si otra entidad llega
    sin affix: inventar una clave (el sujeto pelado, p. ej. `user`) la escribiría en producción sin error.
  - El closure gana siempre que devuelva algo: `format_custom_permission_keys` solo decide cuando el closure devuelve
    `null`. La config la relee Shield en cada llamada: `Utils::getConfig()` hace `ShieldConfig::init()`, que construye
    la instancia de nuevo desde `config('filament-shield')` y no la memoiza (`src/Support/ShieldConfig.php:52-56`,
    4.3.1). Por eso un test puede activar el formateo con `config([...])` y probar la rama del closure sola.
  - Si el closure devuelve `null`, la clave se formatea con `case` salvo que
    `permissions.format_custom_permission_keys` sea `false` (`HasEntityTransformers.php:91`, por omisión `true`).
  - Licencias tiene UN solo permiso custom: `access_panel_admin` (`config/filament-shield.php:122-124`). Con
    `pascal` y formateo activo pasaría a `AccessPanelAdmin` y el panel quedaría cerrado a todo rol salvo super_admin.
- Claves medidas con 4.2.0 sobre `5700752` (generador `claves-shield.php`, sin archivo de entorno, `APP_ENV=testing`;
  copia en `medida-420.json`):
  - 9 recursos de 12 métodos cada uno: `ActivityResource`, `BloqueHorarioResource`, `HorarioTramiteResource`,
    `OnboardingTourResource`, `RecursoExamenResource`, `SolicitudResource`, `TipoTramiteResource`, `UserResource`
    (todos en `App\Filament\Resources`) y `BezhanSalleh\FilamentShield\Resources\Roles\RoleResource`.
  - 7 páginas: `page_AgendaCalendario`, `page_AnaliticaAvanzada`, `page_AtencionDelDia`, `page_BuscarPorRut`,
    `page_Indicadores`, `page_MiTurno`, `page_ReportesTramites` (`Dashboard` y `Asistente` excluidas en `:105-110`).
  - 3 widgets: `widget_SolicitudesPorEstadoChart`, `widget_SolicitudesPorTipoChart`, `widget_SolicitudesStatsWidget`.
  - 1 custom: `access_panel_admin`. Total: 108 + 7 + 3 + 1 = 119 permisos.
  - Con la Tarea 2 aplicada (4.3.1 + config + closure), el mismo generador da un JSON idéntico byte a byte (`diff`
    vacío, medido).
- `resources.manage` (`config/filament-shield.php:88-96`, RoleResource con 5 métodos) se mezcla con los 12 por omisión
  porque `policies.merge => true` (`:65`): RoleResource da 12. No se toca.
- Panel único `admin` (`app/Providers/Filament/AdminPanelProvider.php:44`), sin `->authGuard(` y sin
  `config/auth.php` propio: guard `web`. Shield se registra en `:226`.
- `shield:generate` escribe exactamente lo que devuelven `getResources/getPages/getWidgets/getCustomPermissions`
  (4.3.1 `src/Commands/GenerateCommand.php:174-208` y `:309`). La instantánea de la Tarea 1 cubre esa fuente y el
  test con BD lo comprueba en el CI.
- `PermisosRolesSeeder.php:52-62` crea con `firstOrCreate` permisos «propios» (`access_panel_admin`, 7 `page_*`,
  5 de `horario_tramite`, 3 de `tipo_tramite`): todos están en la instantánea, así que el seeder no los duplica.
- Diferencias con feria que cambian el plan:
  1. **No hay archivo de entorno y no se puede crear** (el harness lo niega). Medido: `composer install` funciona sin
     él; el generador arranca con `APP_ENV=testing` en la línea de comandos; `ArranqueDeProduccion::comprobar()`
     (`app/Support/ArranqueDeProduccion.php:49-51`) no hace nada sin `APP_KEY`; Pest sale 0 pero phpdotenv deja un
     warning por test («file_get_contents(…/.env): Failed to open stream») y el resumen es `4 warnings (5 assertions)`
     en vez de `4 passed`. Por eso el verde local pasa por `pest-sin-env.sh`, que exige salida 0, el resumen exacto y
     que no haya otro warning.
  2. **Sin BD local**: sin archivo de entorno la conexión cae a sqlite con base `sistema_test`. Medido: el test con
     BD falla en la migración `CREATE TABLE activity_log_archivo LIKE activity_log` (solo MariaDB) y DEJA un archivo
     `sistema_test` en la raíz del repo. Ningún test con `RefreshDatabase` se corre en local.
  3. **El CI no siembra ni genera permisos antes de Pest** (`.github/workflows/ci.yml:186-197`): migra y cada test
     siembra lo suyo con `RefreshDatabase`. El test con BD usa `RefreshDatabase` (patrón del repo, p. ej.
     `tests/Feature/NomenclaturaPermisosShieldTest.php:13`), no `DatabaseTransactions` como en feria.
  4. **El CI no corre en push a ramas `bugfix/*`** (`ci.yml:7-9`: `workflow_dispatch`, push solo a main/develop,
     PR a main/develop). El commit de la Tarea 1 se prueba con `workflow_dispatch`.
  5. `NomenclaturaPermisosShieldTest` es entero con BD (`beforeEach` siembra, `:27`): queda solo para el CI.
  6. El CHANGELOG no usa subtítulos por fecha: son viñetas bajo `## Sin publicar` (`CHANGELOG.md:3-5`) con el formato
     `- **Tema (AAAA-MM-DD): título.** …`.
  7. PHPStan solo analiza `app` (`phpstan.neon:5-7`). El hook `pre-commit` corre PHPStan sobre los `.php` de `app/`
     que se commitean y Pint con `|| true` (`.githooks/pre-commit:38-43, :61-107`). Medido: PHPStan sobre
     `app/Providers/AppServiceProvider.php` con la Tarea 2 aplicada, `[OK] No errors`.
  8. `git commit --only -- <ruta>` falla con archivos sin seguimiento («no concordó con ningún archivo conocido por
     git», medido). En la Tarea 1 hay que hacer antes `git add -- <rutas nuevas>`.

## Patrones de diseño (Refactoring Guru)
No se introduce ningún patrón. El closure ya es una Strategy que provee Shield (`buildPermissionKeyUsing`); solo se
amplía para el caso `custom`. Los tests nuevos son de caracterización (instantánea, *golden master*).

## Entorno
- `P=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH`.
  - Todo `php`, `composer` y `git commit` va con `PATH=$P`. `COMPOSER_NO_INTERACTION=1`.
  - Medido: PHP 8.5.13, Composer 2.11.3.
- **Sin archivo de entorno.** No crear `.env` ni `.env.*` ni `key:generate` (el harness lo niega y no hace falta).
  Lo que necesita entorno se pasa en la línea de comandos (`APP_ENV=testing` en el generador) o lo pone `phpunit.xml`
  (`:22-31`: `APP_ENV=testing`, `CACHE_STORE=array`, `SESSION_DRIVER=array`).
- **Sin BD local.** No correr en local ningún test que use `RefreshDatabase` ni la suite completa. Si aparece un
  archivo `sistema_test` en la raíz, lo creó un test con BD: `rm sistema_test`, anotarlo en `reporte.md` y seguir.
- Formato: el CI corre `./vendor/bin/pint --test` (`.github/workflows/ci.yml:172-173`).
  - Antes de cada commit: `PATH=$P php vendor/bin/pint <rutas PHP de la tarea>`.
  - Después: `verificar.sh lic-shield-43 <N> 'PATH=<P expandido> php vendor/bin/pint --test <rutas PHP de la tarea>'`
    tiene que salir 0. Medido con los archivos de este plan: `{"tool":"pint","result":"passed"}`.
  - Si Pint cambia el formato de un bloque marcado «exactamente así», se acepta el cambio y se anota en `reporte.md`.
- Base fija: `5700752d3d11630a7182c46d22a3b6b25140a02a` (merge de #188 en develop). No hacer `git fetch`, `rebase`
  ni `merge`. `lock-solo-shield.sh` compara contra esa base.
- Sin Docker. Sin push ni PR. No tocar `.githooks` ni `~/.claude`. No escribir fuera del worktree. No borrar nada
  en `/tmp`.
- No correr `shield:generate`, `shield:install`, `shield:setup`, `db:seed`, `migrate` ni nada que escriba policies o
  en una BD.
- Commit: `PATH=$P git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  - Archivos nuevos: antes, `git add -- <rutas nuevas>` (ver Diagnóstico, diferencia 8).
  - Mensaje en español y sin atribución a IA (lo rechaza `.githooks/commit-msg`). Nunca `--no-verify`.
- **Rutas fijas de la evidencia:** `.superpowers/minimax/lic-shield-43/reporte.md` y
  `.superpowers/minimax/lic-shield-43/bloqueo.md` (siempre esas; en este plan «`reporte.md`» y «`bloqueo.md`» se
  refieren a ellas). Prohibido crearlos en la raíz del repo: `.gitignore:19` ignora `/reporte.md`, no aparecería en
  `git status` y `revisar` no lo leería.
- Toda verificación va con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh lic-shield-43 <1|2|final> [--rojo] '<comando>'`
  (en adelante `verificar.sh`).
  - `verificacion.txt` es de solo anexar.
- `T` = `PATH=<P expandido> php vendor/bin/pest --colors=never`. `V` =
  `PATH=<P expandido> bash .superpowers/minimax/lic-shield-43/pest-sin-env.sh`. Escribir el PATH literal en cada
  comando.
- Archivos del arquitecto en `.superpowers/minimax/lic-shield-43/` (no se modifican): `claves-shield.php`,
  `instantanea-ok.py`, `lock-solo-shield.sh`, `pest-sin-env.sh`, `closure-sin-affix.php`, `medida-420.json` (las 119
  claves medidas con 4.2.0, la referencia completa de la instantánea), `ClavesPermisosShieldTest.php.txt` y
  `ShieldGenerateEscribeLasMismasClavesTest.php.txt`.
- Si un comando falla con «No queda espacio en el dispositivo» (`/tmp` sin inodes; medido 79 % usado): `bloqueo.md`
  y detenerse.
- Marcador `sesion`: hay uno viejo de otra sesión (rama `bugfix/claude-onboarding-selector-20261201`, 2026-12-02). No
  se toca; el arquitecto lo resuelve.

## Tarea 1: instantánea de las claves con 4.2.0 (sin tocar dependencias)

### Pasos
0. Herramientas:
   `verificar.sh lic-shield-43 1 'bash -c "test -d /tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer && test -d /tmp/pest-privado-develop-verde/bin && PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:\$PATH command -v php composer && PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:\$PATH php -r \"exit(PHP_VERSION_ID>=80400?0:1);\""'`.
   Tiene que salir 0. Si no: `bloqueo.md` y detenerse.
   - Antes del install, anotar en `reporte.md` la salida de `git config --get core.hooksPath` (medido: `.githooks`).
   - `post-update-cmd` y `post-install-cmd` (`composer.json:80` y `:91`) hacen
     `git config core.hooksPath .githooks` en el `.git/config` compartido.
   - Después del install, comprobar que sigue igual. Si cambió: `bloqueo.md` y detenerse, sin revertirlo a mano.
1. `PATH=$P composer install` (medido: 14 s, sin archivo de entorno; `filament:upgrade` republica `public/` sin dejar
   cambios en git).
2. `mkdir -p tests/Fixtures` y luego
   `APP_ENV=testing PATH=$P php -d display_errors=stderr .superpowers/minimax/lic-shield-43/claves-shield.php > tests/Fixtures/claves-permisos-shield.json`.
   - `APP_ENV=testing` hace que coincida con el entorno del test (`phpunit.xml:22`).
   - `display_errors=stderr` evita que un aviso ensucie el JSON.
3. Comprobar la instantánea:
   `verificar.sh lic-shield-43 1 'python3 .superpowers/minimax/lic-shield-43/instantanea-ok.py'`.
   - Exige los 9 FQCN de recurso exactos, 12 métodos en cada uno, `view_any_user`, `view_any_role`,
     `force_delete_any_bloque_horario`, y los nombres exactos de las 7 páginas, 3 widgets y el custom.
   - Medido: `ok: instantánea igual a la medida con 4.2.0`.
   - Además, la instantánea entera contra la medida del arquitecto (las 119 claves, no solo las muestras de
     `instantanea-ok.py`):
     `verificar.sh lic-shield-43 1 'diff .superpowers/minimax/lic-shield-43/medida-420.json tests/Fixtures/claves-permisos-shield.json'`:
     salida 0 (medido: `diff` vacío).
   - Si alguno falla: `bloqueo.md` y detenerse.
4. `cp .superpowers/minimax/lic-shield-43/ClavesPermisosShieldTest.php.txt tests/Feature/ClavesPermisosShieldTest.php`.
   Contenido (idéntico al `.txt`):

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

it('deja el permiso custom tal cual está en la config', function () {
    expect(clavesPermisosShield()['custom'])->toBe([
        'access_panel_admin',
    ]);
});

it('el closure deja el custom tal cual aunque se active el formateo', function () {
    // Prueba la rama `custom` del closure SIN la otra defensa (format_custom_permission_keys=false):
    // con el formateo activo y case 'pascal', 4.3 daría AccessPanelAdmin si el closure no lo atrapara.
    config(['filament-shield.permissions.format_custom_permission_keys' => true]);
    app()->forgetScopedInstances();

    expect(array_keys(app(FilamentShield::class)->getCustomPermissions() ?? []))->toBe(['access_panel_admin']);
});
```

5. `verificar.sh lic-shield-43 1 '<V expandido> tests/Feature/ClavesPermisosShieldTest.php 4 5'`: salida 0.
   - Medido con 4.2.0: `Tests:    4 warnings (5 assertions)` y `pest-sin-env: ok`. El 4.º caso pasa con 4.2.0
     porque esa versión ignora `format_custom_permission_keys` y formatea el custom en snake, que lo deja igual.
   - Si no sale 0: `bloqueo.md` con la salida y detenerse. No regenerar la instantánea con otro `APP_ENV`.
6. `cp .superpowers/minimax/lic-shield-43/ShieldGenerateEscribeLasMismasClavesTest.php.txt tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php`
   (contenido en la Tarea 2, paso 8; se crea aquí, con 4.2.0, para que el CI lo pruebe primero sin la subida).
   Necesita BD: en local NO se ejecuta. Comprobar que carga:
   - `verificar.sh lic-shield-43 1 'PATH=<P expandido> php -l tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php'`:
     salida 0.
   - `verificar.sh lic-shield-43 1 'bash -c "<T expandido> --list-tests tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php 2>&1 | grep -qiE \"shield.generate.escribe\""'`:
     salida 0 (medido: lista `…it_shield_generate_escribe_en_la_BD…`).
7. Formatear con Pint `tests/Feature/ClavesPermisosShieldTest.php tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php`
   y verificar con `pint --test` (ver Entorno).
7b. `git status --short --untracked-files=all` tiene que mostrar exactamente:
   `?? tests/Feature/ClavesPermisosShieldTest.php`, `?? tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php` y
   `?? tests/Fixtures/claves-permisos-shield.json`.
   - Si `filament:upgrade` tocó `public/`: `git checkout -- public/` y anotarlo en `reporte.md`.
   - Si aparece `sistema_test`: ver Entorno.
   - Cualquier otro cambio: `bloqueo.md`.
8. Commit: `test(permisos): instantánea de las claves de Shield antes de subir a 4.3`.
   - `git add -- tests/Feature/ClavesPermisosShieldTest.php tests/Fixtures/claves-permisos-shield.json tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php`
     y luego el commit `--only` con esas mismas tres rutas.

## Tarea 2: subir a 4.3.1 con las mismas claves

### Pasos
1. En `composer.json:17`, cambiar SOLO `"bezhansalleh/filament-shield": "~4.2.0"` por `"~4.3.1"`.
2. Actualizar sin scripts y reconstruir el registro de paquetes:
   - `PATH=$P composer update bezhansalleh/filament-shield --no-scripts`, sin `-W` ni `--with-dependencies`.
     En licencias `--no-scripts` importa más que en feria: `post-update-cmd` (`composer.json:77-81`) republica con
     `--force` los assets de Laravel y el tema de muni-ui en `public/`, fuera del alcance de este PR.
     Medido: `Upgrading bezhansalleh/filament-shield (4.2.0 => 4.3.1)`, 0 installs, 0 removals,
     `No security vulnerability advisories found`.
   - Después, `verificar.sh lic-shield-43 2 'PATH=<P expandido> php artisan package:discover'`. Medido: salida 0.
     Si sale distinto de 0: `bloqueo.md` con la salida y detenerse.
   - Assets de Filament y de plugins al día con el lock nuevo (`--no-scripts` no corrió `filament:upgrade`; la imagen
     de producción toma `public/` de git, `ci.yml:153-158`, y el control del CI, `ci.yml:160`, solo mira
     `public/{js,css,fonts}/filament`):
     `verificar.sh lic-shield-43 2 'PATH=<P expandido> php artisan filament:assets >/dev/null && git status --porcelain -- public/ && test -z "$(git status --porcelain -- public/)"'`.
     Tiene que salir 0. Si no: `bloqueo.md` con la lista de archivos que imprime y detenerse.
     - Va sin `bash -c` anidado A PROPÓSITO: `verificar.sh` ya corre el comando con `bash -c`. Dentro de un
       `bash -c "… \"$(git status …)\""` el `$(…)` se expandiría ANTES de `filament:assets` y comprobaría el estado
       anterior.
     - Medido con 4.3.1 simulado (y revertido): `filament:assets` sale 0, `public/` queda limpio, salida 0. Caso
       negativo medido: con un archivo de más en `public/` sale 1 y lo lista. Shield 4.3.1 no registra assets propios
       (`grep -rn "FilamentAsset\|Css::make\|Js::make" vendor/bezhansalleh/filament-shield/src` no da nada).
   - Si Composer exige actualizar otro paquete: `bloqueo.md` y detenerse.
3. Alcance del lock: `verificar.sh lic-shield-43 2 'bash .superpowers/minimax/lic-shield-43/lock-solo-shield.sh'` tiene
   que salir 0. Medido: `cambian: bezhansalleh/filament-shield 4.2.0->4.3.1`, salida 0.
4. Rojo esperado, todavía sin tocar config ni closure:
   - Que el texto del error exista en el vendor instalado:
     `verificar.sh lic-shield-43 2 'grep -rn "cannot be used with the" vendor/bezhansalleh/filament-shield/src'` debe
     salir 0 (medido: `FilamentShield.php:228`). Si no: `bloqueo.md`.
   - `verificar.sh lic-shield-43 2 --rojo '<T expandido> tests/Feature/ClavesPermisosShieldTest.php'` (medido: pest
     sale 2, `Tests:    4 failed (0 assertions)`).
   - El motivo exacto:
     `verificar.sh lic-shield-43 2 'bash -c "<T expandido> tests/Feature/ClavesPermisosShieldTest.php 2>&1 | grep -q \"cannot be used with the\""'`
     tiene que salir 0 (medido: el texto sale 6 veces).
   - **El rojo solo vale si se cumplen los dos:** `--rojo` registrado con salida de pest distinta de 0 Y el `grep` de
     arriba con salida 0. Un rojo sin ese texto (por ejemplo una salida 1 por aserción, un `TypeError` o un fallo de
     arranque) NO es el rojo esperado: `bloqueo.md` con la salida completa y detenerse.
5. Evidencia del vendor instalado:
   - Usos de `case`:
     `verificar.sh lic-shield-43 2 'grep -rnE "(->case\b|permissions\.case|.case.\s*=>|case:)" vendor/bezhansalleh/filament-shield/src'`.
     Tiene que salir 0. Medido: `HasEntityTransformers.php:100, :129` y `FilamentShield.php:242, :253, :268`.
     Si sale 1: `bloqueo.md`.
   - Nombres que inyecta la ruta custom:
     `verificar.sh lic-shield-43 2 'grep -rn -A12 "function resolveCustomPermissionKey" vendor/bezhansalleh/filament-shield/src'`.
     Tiene que salir 0. Medido: `entity`, `affix`, `subject`, `case`, `separator` (`:126-130`). Si los nombres
     inyectados no están todos en ese conjunto: `bloqueo.md` con la salida y detenerse, sin adaptar el closure por
     cuenta propia. Copiar en `reporte.md` los nombres inyectados.
   - Las tres piezas de la ruta custom:
     `verificar.sh lic-shield-43 2 'bash -c "grep -rn format_custom_permission_keys vendor/bezhansalleh/filament-shield/src && grep -rnE \"affix.?\s*(=>|:)\s*null\" vendor/bezhansalleh/filament-shield/src && grep -rnE \"entity.?\s*(=>|:)\s*.custom\" vendor/bezhansalleh/filament-shield/src"'`
     tiene que salir 0 (medido: 0).
   - En `reporte.md`, justificar cada resultado de `case` que aparezca fuera de `buildPermissionKey`,
     `defaultPermissionKeyBuilder`, `transformCustomPermissions` y `resolveCustomPermissionKey`.
   - Si alguno arma o separa claves de recursos, páginas o widgets sin pasar por el closure: `bloqueo.md` y detenerse.
6. `config/filament-shield.php`: REEMPLAZAR las líneas 53-61 (comentario «IMPORTANTE: snake + '_' reproduce…» y
   bloque `permissions`) por esto, exactamente. No dejar el comentario viejo: con `pascal` sería falso.

```php
    // IMPORTANTE: las claves deben seguir en el formato de la BD (view_any_user, page_MiTurno, access_panel_admin).
    // Antes era 'snake'; filament-shield 4.3 prohíbe el separador '_' con 'snake' (lo valida ANTES del closure).
    // Las claves NO las arma `case`: las arma el closure buildPermissionKeyUsing de
    // AppServiceProvider, que lo ignora. 'pascal' solo satisface la validación.
    // format_custom_permission_keys=false: los permisos custom quedan tal cual
    // (access_panel_admin) aunque el closure dejara de manejarlos; con true, 4.3 los pasaría a PascalCase.
    'permissions' => [
        'separator' => '_',
        'case' => 'pascal',
        'generate' => true,
        'format_custom_permission_keys' => false,
    ],
```

7. `app/Providers/AppServiceProvider.php`: las líneas 87-89 (el closure de `buildPermissionKeyUsing`) pasan a ser,
   exactamente:

```php
                fn (string $entity, ?string $affix, string $subject, string $case = 'snake', string $separator = '_'): string => match (true) {
                    // 4.3 también pasa los permisos custom por aquí (entity 'custom', affix null): se guardan tal cual.
                    $entity === 'custom' => $subject,
                    // Ninguna otra entidad puede llegar sin affix: inventar una clave (el sujeto pelado) la escribiría en la BD.
                    $affix === null => throw new \InvalidArgumentException("Shield pidió una clave sin affix para la entidad {$entity} ({$subject})."),
                    in_array($affix, ['page', 'widget'], true) => $affix.$separator.$subject,
                    default => Str::of($affix)->snake().$separator.Str::of($subject)->snake()->toString(),
                }
```

   SIN agregar ningún `use`: la excepción va con nombre completo (`\InvalidArgumentException`). Un `use` agregado
   aparte lo borra el hook que limpia imports sin uso si se escribe antes del closure; sin el `\` inicial, el nombre se
   resolvería como `App\Providers\InvalidArgumentException`. Medido con este bloque exacto: `pint --test` pasa (no lo
   convierte en import), PHPStan `[OK] No errors` (sin el cast `(string)`: tras la rama `null`, PHPStan ya sabe que
   `$affix` es `string`) y `closure-sin-affix.php` sale 0.

   Además, justo después de la línea 75 (`        // referencian roles, policies y tests; los recursos siguen el v4 (snake_case).`)
   agregar esta línea:
   `        // Desde Shield 4.3 los permisos custom también pasan por este closure (entity 'custom', affix null): se devuelven tal cual (access_panel_admin).`
   El `alias` de `:97` y `resources.manage` NO se tocan.
8. `tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php` YA se creó en la Tarea 1 (paso 6) y aquí NO se
   modifica. Necesita BD y se ejecuta en el CI. Volver a comprobar que carga con 4.3.1:
   - `verificar.sh lic-shield-43 2 'PATH=<P expandido> php -l tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php'`:
     salida 0.
   - `verificar.sh lic-shield-43 2 'bash -c "<T expandido> --list-tests tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php 2>&1 | grep -qiE \"shield.generate.escribe\""'`:
     salida 0.

   Contenido (idéntico a `ShieldGenerateEscribeLasMismasClavesTest.php.txt`):

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

// La caché de Spatie no debe quedar con IDs que RefreshDatabase borra al terminar.
afterEach(fn () => app(PermissionRegistrar::class)->forgetCachedPermissions());

/*
 * Lo que de verdad importa es lo que `shield:generate` ESCRIBE en la BD: producción lo corre en cada
 * arranque (docker/docker-entrypoint.prod.sh) y lo corre PermisosRolesSeeder. Se vacía la tabla
 * (RefreshDatabase la revierte al terminar) y se exige que generar escriba exactamente las claves de
 * la instantánea, ni una más ni una menos.
 */
it('shield:generate escribe en la BD exactamente las claves de la instantánea', function () {
    Permission::query()->delete();
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(Artisan::call('shield:generate', [
        '--all' => true,
        '--panel' => 'admin',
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
   - `verificar.sh lic-shield-43 2 '<V expandido> tests/Feature/ClavesPermisosShieldTest.php 4 5'`: salida 0. Medido
     con la Tarea 2 aplicada: `Tests:    4 warnings (5 assertions)`, `pest-sin-env: ok`.
   - La instantánea sigue igual a la medida del arquitecto:
     `verificar.sh lic-shield-43 2 'diff .superpowers/minimax/lic-shield-43/medida-420.json tests/Fixtures/claves-permisos-shield.json'`:
     salida 0.
   - El closure no inventa claves:
     `verificar.sh lic-shield-43 2 'APP_ENV=testing PATH=<P expandido> php -d display_errors=stderr .superpowers/minimax/lic-shield-43/closure-sin-affix.php'`:
     salida 0 (medido con el closure nuevo: `excepción esperada: Shield pidió una clave sin affix para la entidad
     resource (User).` y `ok: closure sin affix`; con el closure viejo sale 1 por `TypeError`).
   - La misma instantánea sale del generador con 4.3.1:
     `verificar.sh lic-shield-43 2 'bash -c "APP_ENV=testing PATH=<P expandido> php -d display_errors=stderr .superpowers/minimax/lic-shield-43/claves-shield.php | diff - tests/Fixtures/claves-permisos-shield.json"'`:
     salida 0 (medido: `diff` vacío).
   - PHPStan del archivo de `app/` que cambia:
     `verificar.sh lic-shield-43 2 'PATH=<P expandido> php vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Providers/AppServiceProvider.php'`:
     salida 0 (medido: `[OK] No errors`).
   - `NomenclaturaPermisosShieldTest` y el resto de tests con BD corren en el CI, no en local.
   - Cualquier otro resultado: `bloqueo.md`.
   - La instantánea `tests/Fixtures/claves-permisos-shield.json` NO se edita en esta tarea. Si no coincide:
     `bloqueo.md` con el diff y detenerse.
10. `verificar.sh lic-shield-43 2 'bash -c "PATH=<P expandido> composer audit --locked --no-dev"'`: salida 0 (medido:
    `No security vulnerability advisories found`).
    - Si sale distinto de 0 y ningún aviso es de `bezhansalleh/filament-shield`, anotarlos en `reporte.md` y seguir:
      el lock solo cambia filament-shield (lo garantiza `lock-solo-shield.sh`), así que ya estaban en develop.
    - Si no: `bloqueo.md`.
11. `CHANGELOG.md`: insertar como PRIMERA viñeta bajo `## Sin publicar` (entre la línea en blanco 4 y la viñeta
    `- **Seguridad (2026-12-01): pre-acción del tour.**` de la línea 5), exactamente:

```markdown
- **Dependencias (2026-12-06): `bezhansalleh/filament-shield` sube de `~4.2.0` a `~4.3.1` sin cambiar ninguna clave de permiso.** 4.3 prohíbe el separador `_` con `case => 'snake'`, así que `permissions.case` pasa a `pascal` solo para pasar esa validación: las claves las sigue armando el closure de `AppServiceProvider`, que ignora `case`. Se agrega `format_custom_permission_keys => false` y el closure maneja también los permisos custom (`access_panel_admin`), que en 4.3 pasan por él; sin eso el permiso de entrada al panel pasaría a `AccessPanelAdmin`. Si otra entidad llegara al closure sin affix, ahora lanza una excepción en vez de inventar una clave. **Al desplegar:** `composer install` sobre el lock nuevo. Sin migraciones; `shield:generate` sigue siendo idempotente y escribe las mismas 119 claves. Candados nuevos: `ClavesPermisosShieldTest` (instantánea de todas las claves, tomada con 4.2.0) y `ShieldGenerateEscribeLasMismasClavesTest` (lo que `shield:generate` escribe en la BD).
```

12. `git status --short --untracked-files=all` tiene que mostrar solo modificados (` M`):
    `composer.json composer.lock config/filament-shield.php app/Providers/AppServiceProvider.php CHANGELOG.md`.
    - Si algo cambió en `public/`: `git checkout -- public/` y anotarlo.
    - Si aparece `sistema_test`: ver Entorno.
    - Cualquier otro archivo: `bloqueo.md`.
13. Formatear con Pint `config/filament-shield.php app/Providers/AppServiceProvider.php` y verificar con `pint --test`
    (ver Entorno). Después, repetir el primer comando verde del paso 9.
14. Commit: `fix(deps): filament-shield 4.3.1 sin cambiar claves de permisos (separador _ con case pascal y closure para custom)`.
    - Rutas: `composer.json composer.lock config/filament-shield.php app/Providers/AppServiceProvider.php CHANGELOG.md`.
    - El hook `pre-commit` corre PHPStan sobre `AppServiceProvider.php`; si falla, `bloqueo.md` (nunca `--no-verify`).

## Verificación final
- `verificar.sh lic-shield-43 final 'bash .superpowers/minimax/lic-shield-43/lock-solo-shield.sh'`
- `verificar.sh lic-shield-43 final '<V expandido> tests/Feature/ClavesPermisosShieldTest.php 4 5'`
- `verificar.sh lic-shield-43 final 'python3 .superpowers/minimax/lic-shield-43/instantanea-ok.py'`
- `verificar.sh lic-shield-43 final 'diff .superpowers/minimax/lic-shield-43/medida-420.json tests/Fixtures/claves-permisos-shield.json'`
- `verificar.sh lic-shield-43 final 'test "$(git rev-list --count 5700752d3d11630a7182c46d22a3b6b25140a02a..HEAD -- tests/Fixtures/claves-permisos-shield.json)" = 1'`
  (la instantánea la toca un solo commit desde la base: el de la Tarea 1).
- `verificar.sh lic-shield-43 final 'test "$(git rev-list --count 5700752d3d11630a7182c46d22a3b6b25140a02a..HEAD)" = 2'`
  (exactamente los dos commits del plan). Si hay más (un reintento, un ajuste de Pint), `bloqueo.md`: el arquitecto
  decide, no se reescribe la historia.
  - Medido en un clon desechable con dos commits simulados: ambos salen 0; con un tercer commit que toca el fixture,
    ambos salen 1.
- `verificar.sh lic-shield-43 final 'APP_ENV=testing PATH=<P expandido> php -d display_errors=stderr .superpowers/minimax/lic-shield-43/closure-sin-affix.php'`
- `verificar.sh lic-shield-43 final 'red-team-fuzzer --base 5700752d3d11630a7182c46d22a3b6b25140a02a .'`
  (medido con el cambio sin commitear: `0 ALTO, 0 MEDIO`, salida 0).
- `verificar.sh lic-shield-43 final 'universal-pattern-detector --with-semgrep --base 5700752d3d11630a7182c46d22a3b6b25140a02a .'`
  (medido: salida 0; solo sugiere Extract Method por el largo de `boot()`, que ya existía).
- `.superpowers/minimax/lic-shield-43/reporte.md` con las salidas tal cual y
  `git diff --stat 5700752d3d11630a7182c46d22a3b6b25140a02a...HEAD` (8 archivos esperados).
- `reporte.md` incluye una sección `Riesgo de producción: shield:generate || true` que cite
  `docker/docker-entrypoint.prod.sh:78` (y `docker-entrypoint.sh:91`, el de desarrollo) y explique el riesgo descrito
  en «Crítica del plan». No se cambia en este PR.

## Verificación en GitHub (arquitecto, después de construir)
Cuenta: el remoto es `Graneros-Municipalidad/licencias-graneros` (`git@github-graneros:`). Todo `gh` va con
`GH_TOKEN="$(gh auth token --user muni-graneros)" gh … -R Graneros-Municipalidad/licencias-graneros`; nunca
`gh auth switch`.
- El CI NO corre en push a `bugfix/*` (`.github/workflows/ci.yml:7-9`). Primero, el commit de la Tarea 1 con 4.2.0:
  1. `git push origin <sha-tarea-1>:refs/heads/bugfix/claude-filament-shield-43-20261206`.
  2. `gh workflow run ci.yml --ref bugfix/claude-filament-shield-43-20261206`.
  3. Comprobar que el run despachado tiene `headSha == <sha-tarea-1>` (`gh run list --workflow ci.yml --branch … --json databaseId,headSha,event`)
     y correr `ci-github.sh --repo Graneros-Municipalidad/licencias-graneros --sha <sha-tarea-1> --intervalo 120`.
  4. `ClavesPermisosShieldTest` y `ShieldGenerateEscribeLasMismasClavesTest` tienen que pasar con 4.2.0 (job
     «Pint + Pest»). La instantánea se tomó en local sin archivo de entorno, y el CI corre con `cp .env.example .env`
     (`ci.yml:169`) y otras variables (`MFA_ENABLED`, `OCR_REMOTO_ENABLED`, `SCOUT_DRIVER`): si una página, widget o
     recurso se registra según el entorno, el CI dará otra lista.
     - Si cualquiera de los dos falla: se abre `-r2` sobre la instantánea o el test, identificando qué entidad depende
       del entorno.
     - Prohibido regenerar el fixture en el CI o desde su salida, y prohibido publicar la Tarea 2 (4.3.1) antes de que
       el run de la Tarea 1 quede verde.
- Después, el arquitecto publica la cabeza (`git push origin HEAD:refs/heads/bugfix/claude-filament-shield-43-20261206`,
  avance rápido), abre el PR a `develop` (dispara el CI por `pull_request`) y corre
  `ci-github.sh --repo Graneros-Municipalidad/licencias-graneros --sha <cabeza> --intervalo 120`.
- La aprobación final queda condicionada a que pase en verde el job «Pint + Pest», que incluye Pint, PHPStan nivel 8,
  `composer audit --no-dev` y Pest completo con MariaDB:
  - `ShieldGenerateEscribeLasMismasClavesTest`;
  - `NomenclaturaPermisosShieldTest`;
  - `MatrizRolesProduccionTest`;
  - `PermisosRolesTest`;
  - `ShieldUiSincronizadaTest`;
  - `ShieldGuardarRolTest`;
  - `ConvencionPermisosPanelTest`;
  - `PermisosVisibilidadPanelTest`;
  - `AccesoPanelesTest`;
  - `GateBeforeUnicoTest`;
  - `GestionAgendaFilamentTest` y `BloquesSinPermisoDeEdicionTest`.
- El job `e2e` es `continue-on-error` en PR (`ci.yml:243`) y Trivy también (`:204`): no condicionan.
- Si falla, se abre una ronda `-r2` con el motivo.
- Si el guard del panel no es `web` y la aserción `guard_name` falla, se corrige en esa ronda: no es un cambio de
  claves.

## Fuera de alcance
- Restringir los permisos de RoleResource.
- Migrar a la nomenclatura de v4.
- Policies.
- Quitar el `|| true` de los entrypoints.
- Que `PermisosRolesSeeder` y `ProvisionEnvironment` comprueben el código de salida de `shield:generate`.
- muni-ui, laravel-muni-shared y cualquier otro paquete.
- Workflows.
- Los repos control-acceso y credenciales: tendrán planes propios.

## Crítica del plan
- `case => 'pascal'` es un valor que no se usa. Si mañana se borra el closure, las claves pasarían a PascalCase.
  - El riesgo ya existía con `snake`.
  - Lo cubre la instantánea: cualquier cambio de clave rompe `ClavesPermisosShieldTest` en local y
    `ShieldGenerateEscribeLasMismasClavesTest` en el CI.
- Este plan replica uno aprobado (feria, 8 rondas de crítica de Opus y `revision-1.md` APROBADO). Lo que cambia
  respecto a él está en el Diagnóstico, «Diferencias con feria». Las dos que más riesgo tienen:
  - Sin archivo de entorno, el verde local no es `4 passed` sino `4 warnings`. `pest-sin-env.sh` no acepta cualquier
    warning: solo el de phpdotenv por el archivo ausente, con salida 0 y el número exacto de tests y aserciones.
    Se probó el caso negativo (pedir otra cantidad de aserciones sale 1).
  - El test con BD usa `RefreshDatabase` porque el CI de licencias no siembra antes de Pest. Con tabla ya vacía,
    `Permission::query()->delete()` no hace nada; se deja por si un día el CI siembra antes.
- No se puede probar en local la escritura en BD: la cubre el CI con MariaDB, primero con 4.2.0 (Tarea 1) y después
  con 4.3.1.
- El permiso custom tiene dos defensas: la rama `custom` del closure y `format_custom_permission_keys=false`.
  - La rama del closure se prueba sola con el 4.º caso de `ClavesPermisosShieldTest` (formateo activado por
    `config()`). Medido con 4.3.1 + Tarea 2 y dos mutaciones (revertidas):
    - closure sin rama `custom` que devuelve `null` y deja formatear a Shield, con `format_custom_permission_keys=false`
      en la config: fallan solo el 4.º caso (`1 failed, 3 warnings`). El caso detecta un closure que no maneja el custom.
    - config sin `format_custom_permission_keys=false`, closure nuevo: pasan los 4 (`4 warnings (5 assertions)`). El
      closure basta solo.
  - La defensa de config sola no tiene test propio: el closure siempre gana si devuelve algo, así que solo actúa si el
    closure desaparece; entonces fallaría la instantánea igual. Riesgo aceptado.
- Primera ronda de Opus (`critica-plan.md`, 5 puntos), corregidos todos:
  - Instantánea completa: `diff` contra `medida-420.json` en Tarea 1, Tarea 2 y verificación final, y
    `git diff --exit-code HEAD~1 HEAD -- tests/Fixtures/claves-permisos-shield.json` en la verificación final
    (reemplazado en la segunda ronda).
  - Rutas fijas de `reporte.md` y `bloqueo.md` en `.superpowers/minimax/lic-shield-43/`; prohibido crearlos en la raíz.
  - 4.º caso del test que prueba la rama `custom` con `format_custom_permission_keys=true`. Medido: `ShieldConfig` no
    se memoiza, el caso se aísla; conteos de `pest-sin-env.sh` pasan a `4 5`.
  - Rama `$entity === 'custom' => $subject` y `InvalidArgumentException` para `affix` null en cualquier otra entidad;
    `closure-sin-affix.php` lo comprueba (y con el closure viejo sale 1). La ruta custom pasa `entity: 'custom'`
    (grep del paso 5 de la Tarea 2, medido `HasEntityTransformers.php:126`).
  - El rojo de la Tarea 2 solo vale con el texto «cannot be used with the»; cualquier otro rojo va a `bloqueo.md`.
  - Hallazgo al medir: un script PHP que arranca Laravel sale 0 aunque lance una excepción no capturada (el handler de
    Laravel la pinta y no cambia el código). `closure-sin-affix.php` captura `Throwable` y sale 1. El generador
    `claves-shield.php` no lo hace, pero un error suyo deja texto en el JSON y lo atrapan `instantanea-ok.py` y el `diff`.
- Segunda ronda de Opus (`critica-plan.md`, 4 puntos), corregidos todos:
  - Assets: `filament:assets` y `public/` limpio después de `package:discover` (Tarea 2, paso 2). Medido con 4.3.1:
    salida 0. El comando propuesto con `bash -c "…$(…)…"` comprobaba el estado previo (expansión anticipada): se
    escribió sin `bash -c` anidado y se probó el caso negativo.
  - Si `ClavesPermisosShieldTest` o `ShieldGenerateEscribeLasMismasClavesTest` falla en el CI con 4.2.0: `-r2` sobre la
    instantánea o el test; prohibido regenerar el fixture en el CI o publicar la subida antes.
  - `git diff --exit-code HEAD~1 HEAD` reemplazado por `git rev-list --count` desde la base (fixture tocado por 1
    commit; 2 commits en total). Medido en un clon desechable, también el caso negativo.
  - `\InvalidArgumentException` con nombre completo en el closure, sin `use`. Medido: Pint, PHPStan y
    `closure-sin-affix.php` pasan.
- Riesgo conocido de producción, fuera de alcance de este PR:
  - `docker/docker-entrypoint.prod.sh:78` corre `shield:generate … || true`. Si una config incompatible (como la que
    rompe 4.3 con `snake`) hiciera fallar el comando, el arranque lo ignora.
  - En licencias, `PermisosRolesSeeder` corre después (`:84`, sin `|| true`, con `set -e`) y llama a
    `shield:generate` por `Artisan::call` (`PermisosRolesSeeder.php:32-37`) SIN mirar el código de salida: una
    excepción (como la de 4.3) sí detendría el arranque, pero un fallo que solo devuelva código distinto de 0 no.
    `ProvisionEnvironment.php:34-46` tampoco lo mira.
  - Hay que reportarlo en el informe de cierre para que César decida.
- Crítica del plan al sellar: `ARQ_CRITICOS=copilot,deepseek,opus`.

PLAN_LISTO
