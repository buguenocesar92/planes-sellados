# Plan: personas-graneros de Laravel 12.72.0 a Laravel 13.44.1

Solo local. Nada de push, PR, merge ni despliegue: commits locales en la rama
`bugfix/claude-laravel13-personas-20261129` del worktree
`/home/cesar/ai-worktrees/plataforma-graneros-laravel13` (base `origin/develop` = `d8eb0ff`).

Objetivo aprobado por César: subir `personas-graneros/` (monorepo `muni-graneros/plataforma-graneros`) de Laravel
12.72 a Laravel 13 en su última versión (13.44.1, la primera de la rama 13 con soporte de PHP 8.6). No se cambia el
PHP con que corre el servicio. Entidad: Municipalidad de Graneros; este servicio es el maestro de personas (PII de
vecinos).

## Diagnóstico

Todas las rutas son relativas a la raíz del repo. La guía contrastada es la oficial
(`https://laravel.com/docs/13.x/upgrade`) y el código fuente de `laravel/framework` v12.72.0 y v13.44.1.

### Estado de partida

- `personas-graneros/composer.json:21` pide `"laravel/framework": "^12.0"`; el lock trae `v12.72.0`.
- `personas-graneros/composer.json:15` pide `"php": "^8.2"`. Laravel 13 exige `^8.3`. El CI corre 8.4
  (`.github/workflows/ci.yml:132`) y la imagen es `muni-php-runtime:…-php8.4` (`personas-graneros/Dockerfile:30`):
  el PHP que corre ya cumple. Lo que está mal es lo declarado, y se corrige en la Tarea 1 junto con el chequeo
  `>= 8.2` de `personas-graneros/app/Console/Commands/Doctor.php:74-76`.
- Paquetes de primera parte: ya aceptan Laravel 13 en la versión que está en el lock, no se mueven:
  `laravel/octane v2.24.0` (`^12.69.0|^13.30.0`), `laravel/reverb v1.12.0`, `laravel/sanctum v4.3.3`,
  `laravel/tinker v3.1.0` (`composer.json:22-25`).
- Filament: el servicio usa `filament/filament v3.3.56`, `livewire/livewire v3.8.10` y
  `bezhansalleh/filament-shield 3.9.10` (`composer.json:18-19`). Esa combinación resuelve e instala con Laravel
  13.44.1 (medido abajo). **Laravel 13 no exige subir Filament.**

### Qué arrastra el bump (medido con `composer update --dry-run`, 2026-11-29)

| Variante | Operaciones sobre el lock |
|---|---|
| `composer update laravel/framework --with-all-dependencies --minimal-changes` | 1 actualización (`laravel/framework v12.72.0 → v13.44.1`), 1 alta (`symfony/polyfill-php86 v1.43.0`), 1 baja (`symfony/polyfill-php83 v1.43.0`). Sin conflictos. |
| `composer update laravel/framework --with-all-dependencies` (lo que hizo dependabot en #112) | 28 actualizaciones, 2 altas, 1 baja. Mueve diez paquetes de Symfony de 7.4 a 8.1/8.2 (`error-handler`, `finder`, `http-foundation`, `http-kernel`, `mailer`, `mime`, `process`, `routing`, `uid`, `var-dumper`), `brick/math 0.14.8 → 1.0.0` y `guzzlehttp/uri-template 1.0.11 → 2.0.1`. Sin conflictos. |
| Lo anterior más `filament/filament:^5.0` y `bezhansalleh/filament-shield:^4.0` | **No resuelve.** Filament 5.12.1 exige `livewire/livewire ^4.4.9`; lo bloquean `filament/support v3.3.56` (`^3.5`) y `pestphp/pest-plugin-livewire v3.0.0` (`^3.5.6`). |

Se usa la primera variante: es el mínimo. Los saltos mayores transitivos de la segunda (Symfony 8, brick/math 1,
uri-template 2) no los exige Laravel 13 y quedan fuera de alcance.

### La PR #112 de dependabot

`build(deps): bump laravel/framework from 12.72.0 to 13.44.1 in /personas-graneros` (cabeza `6b2e911`, base
`721fb2a`), CI en verde (job `personas`: Pint, PHPStan, auditoría y Pest con 378 pasadas). Solo toca
`composer.json` y `composer.lock`, con la segunda variante de la tabla. **Sirve como evidencia** de que la suite pasa
con 13.44.1, pero no como punto de partida: arrastra los saltos mayores transitivos y no trata ninguno de los
cambios de comportamiento de abajo. No se hace cherry-pick; queda superada cuando esta rama llegue a `develop`.

### Cambios que exige la guía en este servicio

1. **Dependencias (impacto alto en la guía).** `personas-graneros/composer.json:21`: `^12.0` → `^13.44.1`, y su
   `composer.lock`. `laravel/tinker ^3.0` ya está (`composer.json:25`). La guía también lista `phpunit ^12` y
   `pest ^4` (`composer.json:43-45`): Laravel 13 no los exige (la suite pasa con Pest 3.8.7 y PHPUnit 11.5.56), así
   que quedan fuera de alcance.
2. **PHP mínimo declarado.** `composer.json:15` (`^8.2` → `^8.3`) y `app/Console/Commands/Doctor.php:74-76`
   (`'8.2.0'` y el mensaje «se requiere >= 8.2»). Con `^8.3` en `composer.json` cambia la sección `platform` del
   lock y su `content-hash`; las operaciones sobre paquetes siguen siendo las mismas tres.
3. **Manifiesto de proveedores versionado.** `personas-graneros/bootstrap/cache/services.php` está en git. Laravel
   13 agrega `Illuminate\Image\ImageServiceProvider` y cinco comandos diferidos, así que el primer arranque lo
   reescribe solo (medido: 650 líneas distintas en formato `array (`; 108 tras pasarle Pint). Si no se commitea queda
   como cambio sin commitear en cada corrida. `bootstrap/cache/packages.php`, también versionado, no cambia.
4. **Protección CSRF: renombrado y cambio de comportamiento (impacto alto en la guía).** `VerifyCsrfToken` y
   `ValidateCsrfToken` pasan a ser alias obsoletos de `Illuminate\Foundation\Http\Middleware\PreventRequestForgery`,
   y `validateCsrfTokens()` un método obsoleto que delega en `preventRequestForgery()`. Sitios que los nombran:
   - `personas-graneros/bootstrap/app.php:31` — `$middleware->validateCsrfTokens(except: […])`.
   - `personas-graneros/app/Providers/Filament/AdminPanelProvider.php:26` (import) y `:113` (pila del panel).
   - `personas-graneros/config/sanctum.php:4` (import) y `:84` (`'validate_csrf_token'`).

   **El cambio de comportamiento entra con el bump (Tarea 1), no con el renombrado.** Los alias son subclases
   vacías del middleware nuevo, y `PreventRequestForgery::handle()` deja pasar una petición que cambia estado si
   `hasValidOrigin()` devuelve verdadero, es decir si trae `Sec-Fetch-Site: same-origin`, **sin mirar el token**.
   Medido sobre el bump, con el atajo de pruebas apagado: un `POST` con `Sec-Fetch-Site: same-origin` y sin token
   devuelve la respuesta del controlador («PASA»); en Laravel 12 lanzaba `TokenMismatchException`.

   **Decisión: se neutraliza a propósito.** Este servicio es el maestro de PII y no cambia su protección por una
   subida de versión: conserva el comportamiento de Laravel 12 con una subclase propia,
   `App\Http\Middleware\ExigirTokenCsrf`, cuyo `hasValidOrigin()` devuelve siempre `false`. Reemplaza al middleware
   del framework en el grupo «web» y en la pila del panel (Tarea 3). Entre el commit de la Tarea 1 y el de la
   Tarea 3 la rama acepta `same-origin` sin token: son commits locales de una misma rama y no se publica ninguno
   por separado.

   **Sanctum: `validate_csrf_token` es config muerta acá.** Esa llave solo la lee
   `Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful`, y este servicio no lo registra: no hay
   `statefulApi()` en `bootstrap/app.php` y el grupo `api` medido es solo
   `[Illuminate\Routing\Middleware\SubstituteBindings]`. La API de servicios se autentica con bearer
   (`routes/api.php:66`, `auth:sanctum`). La llave se apunta igual a la subclase, para que no nombre un alias
   obsoleto y para que no herede el atajo si algún día se activa.

   En el panel la autenticación corre antes que el CSRF (el router ordena por prioridad): `POST /admin/logout` sin
   sesión redirige al login y no llega al middleware. Las pruebas del panel van con un administrador autenticado.
5. **Prefijos de caché y de Redis, y nombre de la cookie de sesión (impacto bajo en la guía, alto acá).** La guía
   dice que solo afecta a quien no publica esos archivos de config. Es este caso: no existen
   `personas-graneros/config/cache.php`, `config/database.php` ni `config/session.php`, y `.env.example` no define
   `CACHE_PREFIX`, `REDIS_PREFIX` ni `SESSION_COOKIE`. Medido con `APP_NAME="Sistema Boilerplate"`
   (`personas-graneros/.env.example:1`):

   | Llave | Laravel 12.72.0 | Laravel 13.44.1 sin fijar |
   |---|---|---|
   | `cache.prefix` | `sistema_boilerplate_cache_` | `sistema-boilerplate-cache-` |
   | `database.redis.options.prefix` | `sistema_boilerplate_database_` | `sistema-boilerplate-database-` |
   | `session.cookie` | `Str::slug(APP_NAME, '_').'_session'` | `Str::snake(APP_NAME).'_session'` |

   La cookie coincide con ese `APP_NAME`, pero no con uno que lleve guion o tilde: `Personas-Graneros` da
   `personas_graneros_session` en 12 y `personas-_graneros_session` en 13; `Plataforma Central — Graneros` da
   `plataforma_central_graneros_session` y `plataforma_central—_graneros_session`. El `APP_NAME` de producción no
   se leyó (vive en el `.env` del servidor).

   Qué rompe en producción si no se fija: el worker corre `queue:work redis`
   (`personas-graneros/docker/supervisord.conf:14`) y las llaves de la cola llevan el prefijo de Redis, así que los
   trabajos encolados antes del despliegue (`app/Jobs/NotificarCambioPersona.php:20`, la sincronización hacia los
   demás sistemas) quedan sin procesar y sin error. Con el prefijo de caché se olvidan los códigos TOTP ya usados
   (`app/Services/TwoFactorService.php:56`), el estado del rescate del segundo factor
   (`app/Support/RescateDelSegundoFactor.php:56`) y los contadores de intentos
   (`app/Livewire/VerificarMfa.php:83`, `app/Livewire/ConfigurarMfa.php:79`). Con la cookie se cierran todas las
   sesiones. En el Redis del ensayo quedó a la vista: una llave escrita entre el bump y la Tarea 2 se llama
   `sistema-boilerplate-database-sistema-boilerplate-cache-…`, al lado de las de siempre
   (`sistema_boilerplate_database_sistema_boilerplate_cache_…`).

   `LoadConfiguration` mezcla el archivo propio sobre el de fábrica con `array_merge` y solo vuelve a mezclar
   `connections` en `database` y `stores` en `cache`: un `config/database.php` propio tiene que traer el bloque
   `redis` completo.

### Otros valores de fábrica que cambian en 13.44.1, revisados

El servicio tampoco publica `config/logging.php` ni `config/queue.php`, así que también hereda estos. Ninguno
cambia comportamiento y no se fija ninguno:

- `logging.channels.daily`: la llave pasó de `days` a `max_files`, con la misma variable `LOG_DAILY_DAYS` y el
  mismo valor por omisión (14). `LogManager.php:331` lee `$config['max_files'] ?? $config['days'] ?? 7`. Medido en
  la aplicación arrancada: `max_files: 14`.
- `database.connections.*.mask_bindings_in_exception_messages`: nueva, `env('DB_MASK_BINDINGS', false)`. Medido
  `false` en `mariadb`: los mensajes de excepción siguen como en 12. Activarla interesa a este servicio (oculta los
  valores del SQL), pero es una decisión aparte.
- `cache.stores.storage` y `queue.connections.background`: entradas nuevas, aditivas. `cache.default` y
  `queue.default` no cambian (medido `redis` con el `.env` del ejemplo).
- `database.redis.*.command_retries`: nueva, por omisión 0. Va copiada en el bloque `redis` propio de la Tarea 2.
- `broadcasting.connections.mercure` y el driver de mantenimiento `array`: aditivos.

### Puntos de la guía revisados que no exigen cambio

- `cache.serializable_classes` (impacto medio): sin `config/cache.php` propio que la defina vale `null`
  (`CacheManager.php:473` de 13.44.1, `?? null`) y no se restringe nada, igual que en 12. Medido: `NULL`. El
  `config/cache.php` de la Tarea 2 no la define.
- `session.serialization`: el valor por omisión del código sigue siendo `php` (`SessionManager.php:204`). Medido:
  `NULL` en config, sin cambio de comportamiento.
- `upsert` con MySQL/MariaDB: no hay ninguna llamada. `app/Http/Controllers/Api/PersonaServicioController.php:159`
  es un método propio con ese nombre.
- Scopes globales quitados dentro de un `where` anidado: los tres `withTrashed()` van sobre el constructor externo
  (`app/Services/CrucesService.php:84` y `:134`, `PersonaServicioController.php:177`).
- Sin uso en `app/`, `bootstrap/`, `config/`, `routes/`, `database/` ni `tests/`: `JobAttempted`, `QueueBusy`,
  `extend()` de managers, fábricas de `Str`, vistas `pagination::`, `Js::from`, `array_first`/`array_last`,
  `Route::domain`, `withScheduling`, pivotes polimórficos, `Container::call`, `boot()` de modelos, `DELETE` con
  `JOIN`, `MustVerifyEmail`, ni implementaciones propias de `Store`, `Queue`, `Dispatcher` o `ResponseFactory`.

### Línea base y ensayo, medidos

Medido el 2026-11-29, commit `d8eb0ff`, PHP 8.4.28, MariaDB 11 y Redis 7 en contenedores propios, con los mismos
comandos del job `personas` del CI (`.github/workflows/ci.yml:164-185`).

Línea base, en el worktree:

| Comando | Resultado |
|---|---|
| `composer install` (lock de develop) | código 0, `Laravel Framework 12.72.0` |
| `./vendor/bin/pint --test` | `passed` |
| `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` | `[OK] No errors` |
| `composer audit --no-dev --locked --format=plain` | `No security vulnerability advisories found.` |
| `php -d memory_limit=1G ./vendor/bin/pest` | `Tests: 2 risky, 381 passed (2197 assertions)`, 21,71 s |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO, código 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO, código 0 |

Las dos «risky» son de la base y no se tocan: «los workflows tampoco fijan una versión de Node fuera de soporte»
y «las llaves foráneas del diagrama existen y referencian la tabla…». El último CI verde de `develop` (`7ffa50e`)
dio 378 pasadas; la diferencia son las pruebas de `tests/Unit/CiSinTokenEnDiscoTest.php`, que entraron en `d8eb0ff`.

Ensayo del plan completo, tarea por tarea, en una copia desechable fuera de `/tmp` (ya borrada):

| Paso | Rojo de la prueba nueva | Verde de la prueba nueva | Suite completa | Pint / PHPStan / auditoría |
|---|---|---|---|---|
| Tarea 1 | `Tests: 3 failed (2 assertions)` | `Tests: 3 passed (7 assertions)` | `2 risky, 384 passed (2204 assertions)` | `passed` / `[OK] No errors` / 0 avisos |
| Tarea 2 | `Tests: 6 failed, 1 passed (9 assertions)` | `Tests: 7 passed (17 assertions)` | `2 risky, 391 passed (2221 assertions)` | `passed` / — / — |
| Tarea 3 | `Class "App\Http\Middleware\ExigirTokenCsrf" not found` | `Tests: 19 passed (33 assertions)` | `2 risky, 410 passed (2254 assertions)` | `passed` / `[OK] No errors` / 0 avisos |

Segundo rojo de la Tarea 3, medido para saber qué pruebas discriminan: con la clase creada pero vacía (sin apagar
el atajo) y sin registrarla en ningún sitio, `Tests: 11 failed, 8 passed (28 assertions)`. Fallan las cuatro de
declaración, las dos del middleware llamado directo que mandan `same-origin`, las cuatro de la tubería HTTP que
esperan 419 (responden 302 tres y 404 una) y la de la llave de Sanctum. Las ocho que pasan son las de
comportamiento que ya valía y tiene que seguir valiendo.

Al final del ensayo: `composer check-platform-reqs --lock` código 0, `composer validate` válido,
`php artisan route:list` código 0, `queue:work redis --once --stop-when-empty` código 0 con la cola vacía y, tras
encolar un `NotificarCambioPersona`, `RUNNING` y `DONE` con la llave `sistema_boilerplate_database_queues:default`.
`bootstrap/cache/` quedó igual después de cada suite.

Lo que el ensayo no cubre: no se levantó la aplicación con Octane ni Reverb sobre Laravel 13, y no se probó contra
un Redis con datos de producción. Los comandos de verificación de abajo se ejecutaron en su forma directa (el
comando y su resultado); el envoltorio `| tee /dev/stderr | grep -E …` que fija el conteo exacto no se corrió
literal. La ruta `auth/sso/backchannel` solo se registra con `SSO_ENABLED=true`, apagado en las pruebas: la exención
se prueba con un doble registrado en el mismo grupo «web» y con la misma URI.

### Entorno de pruebas del constructor

`vendor/` ya quedó instalado en el worktree con el lock de la base, y `personas-graneros/.env` creado desde
`.env.example` con su `APP_KEY` (los dos ignorados por git). Antes de la Tarea 1, desde la raíz del repo:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"

docker rm -f l13p-db l13p-redis 2>/dev/null
docker run -d --rm --name l13p-db -p 127.0.0.1:33113:3306 --tmpfs /var/lib/mysql \
  -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sistema_pass \
  -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11
docker run -d --rm --name l13p-redis -p 127.0.0.1:36413:6379 redis:7-alpine
lista=0; for i in $(seq 60); do docker exec l13p-db healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && { lista=1; break; }; sleep 2; done
test "$lista" = 1 || { echo "MariaDB no levantó en 120 s"; exit 1; }
docker exec l13p-redis redis-cli ping | grep -qx PONG || { echo "Redis no responde"; exit 1; }

(cd personas-graneros && { [ -f .env ] || { cp .env.example .env && php artisan key:generate --force; }; })
(cd personas-graneros && DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413 php artisan migrate --force)
```

Las credenciales de `ENT` son las de prueba que ya están en `.github/workflows/ci.yml:97-100` y `:119-120`; la
base vive en memoria en un contenedor propio de este carril.

Reglas del entorno, todas comprobadas al medir:

- Las variables `S`, `C` y `ENT` no sobreviven entre llamadas de shell: cada bloque de este plan las vuelve a
  definir en sus tres primeras líneas, y la primera verificación de cada tarea es `test -n "$ENT"`. Un `$ENT`
  vacío haría que Pest corriera contra el `.env` (host `db`, que acá no existe).
- Base de test propia: no usar el MariaDB de `127.0.0.1:3306` ni el Redis de `127.0.0.1:6379`, que son de otros
  carriles. `phpunit.xml` fuerza `DB_DATABASE=sistema_test`; el aislamiento lo da el contenedor.
- Composer siempre con `--ignore-platform-reqs --no-scripts`. Sin `--no-scripts` corre `package:discover` y reescribe
  `personas-graneros/bootstrap/cache/packages.php` (versionado) en otro formato aunque el contenido sea el mismo. Si
  aparece modificado en `git status`, se restaura con
  `git -c core.fsmonitor= checkout -- personas-graneros/bootstrap/cache/packages.php`.
- El token de los paquetes privados va solo en `COMPOSER_AUTH` del comando que lo necesita y nunca dentro de un
  comando pasado a `verificar.sh` (quedaría escrito en `verificacion.txt`).
- Nunca `php artisan config:cache`: `tests/bootstrap.php` aborta la suite si existe `bootstrap/cache/config.php`.
- Nada de copias de `vendor/` bajo `/tmp`: un limpiador borra ahí los archivos de fecha antigua (borró la primera
  copia de ensayo a mitad de la corrida).
- Lo pesado (composer, suite completa, PHPStan, Pint) va con `/home/cesar/bin/carga-segura lar13-plataforma --`.
  La fila puede tardar más que el comando: en la medición esperó 27 y 22 minutos. Esos comandos se lanzan en
  segundo plano, o con el timeout máximo de la herramienta, y se espera su resultado; un timeout de la fila no es
  un fallo de la verificación y no se registra como tal.
- Una clase nueva bajo `app/` se carga sin `composer dump-autoload` (medido).
- Commits desde la raíz del repo con `git -c core.fsmonitor= commit --only -- <rutas>`, mensaje en español, sin
  atribución a ninguna IA.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una subida de versión de una dependencia, tres archivos de
  configuración y una subclase de una línea que apaga un atajo del framework; no aparece ningún acoplamiento nuevo
  ni tres casos repetidos que un patrón resuelva.

## Tarea 1

Subir `laravel/framework` a `^13.44.1` con el cambio mínimo del lock, declarar el PHP mínimo que eso exige y
commitear el manifiesto de proveedores que Laravel 13 regenera.

Archivos: `personas-graneros/composer.json`, `personas-graneros/composer.lock`,
`personas-graneros/bootstrap/cache/services.php`, `personas-graneros/app/Console/Commands/Doctor.php`,
`personas-graneros/tests/Unit/PhpMinimoDeclaradoTest.php` (nuevo).

Primero el test, completo, en `personas-graneros/tests/Unit/PhpMinimoDeclaradoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Console\Commands\Doctor;

/*
|--------------------------------------------------------------------------
| El PHP mínimo declarado es el que exige Laravel 13
|--------------------------------------------------------------------------
|
| Laravel 13 exige PHP 8.3. composer.json decía `^8.2` y `app:doctor` daba por
| bueno un 8.2: los dos sitios afirmaban algo que el lock ya no permite
| instalar. Se fijan juntos para que no vuelvan a separarse.
|
*/

it('composer.json declara el PHP mínimo de Laravel 13', function (): void {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true);

    expect($composer['require']['php'])->toBe('^8.3')
        ->and($composer['require']['laravel/framework'])->toStartWith('^13.');
});

it('app:doctor exige el mismo mínimo que composer.json', function (): void {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true);

    expect(Doctor::PHP_MINIMO)->toBe('8.3.0')
        ->and('^'.implode('.', array_slice(explode('.', Doctor::PHP_MINIMO), 0, 2)))->toBe($composer['require']['php']);
});

it('app:doctor compara contra esa constante y la nombra en el mensaje', function (): void {
    $fuente = (string) file_get_contents(dirname(__DIR__, 2).'/app/Console/Commands/Doctor.php');

    expect($fuente)->toContain('version_compare(PHP_VERSION, self::PHP_MINIMO, \'>=\')')
        ->and($fuente)->toContain('se requiere >= \'.self::PHP_MINIMO')
        ->and($fuente)->not->toContain('8.2');
});
```

Rojo, antes de tocar nada más:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
bash $S/verificar.sh laravel13 1 "test -n \"$ENT\""
bash $S/verificar.sh laravel13 1 --rojo 'cd personas-graneros && php -d memory_limit=1G ./vendor/bin/pest tests/Unit/PhpMinimoDeclaradoTest.php'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && php -d memory_limit=1G ./vendor/bin/pest tests/Unit/PhpMinimoDeclaradoTest.php | tee /dev/stderr | grep -E "Tests: +3 failed"'
```

Después, los cambios. En `personas-graneros/composer.json:15`:

| Antes | Después |
|---|---|
| `"php": "^8.2",` | `"php": "^8.3",` |

En `personas-graneros/app/Console/Commands/Doctor.php`, tres cambios (líneas 21, 74 y 76 de hoy):

```diff
 {
+    /** El PHP mínimo de Laravel 13; es el mismo `php` de composer.json. */
+    public const PHP_MINIMO = '8.3.0';
+
     protected $signature = 'app:doctor';
```

```diff
     private function checkPhp(): void
     {
-        version_compare(PHP_VERSION, '8.2.0', '>=')
+        version_compare(PHP_VERSION, self::PHP_MINIMO, '>=')
             ? $this->markPass('PHP', PHP_VERSION)
-            : $this->markFail('PHP', PHP_VERSION.' (se requiere >= 8.2)');
+            : $this->markFail('PHP', PHP_VERSION.' (se requiere >= '.self::PHP_MINIMO.')');
     }
```

Y el bump, desde la raíz del repo, con `composer.json:15` ya en `^8.3`:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
cd personas-graneros
COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" \
  $C require "laravel/framework:^13.44.1" --no-update --no-interaction --ignore-platform-reqs --no-scripts
COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" \
  /home/cesar/bin/carga-segura lar13-plataforma -- $C update laravel/framework --with-all-dependencies --minimal-changes \
  --no-interaction --prefer-dist --no-progress --ignore-platform-reqs --no-scripts
php artisan about > /dev/null || exit 1   # el arranque regenera bootstrap/cache/services.php; si falla, no se sigue
./vendor/bin/pint bootstrap/cache/services.php
cd ..
```

Criterios de aceptación:

- `composer.json`: cambian solo la línea 15 (`"php": "^8.3",`) y la 21 (`"laravel/framework": "^13.44.1",`).
- `composer.lock`: exactamente `laravel/framework v12.72.0 → v13.44.1`, alta de `symfony/polyfill-php86 v1.43.0` y
  baja de `symfony/polyfill-php83 v1.43.0`, y `platform.php` en `^8.3`. Composer debe imprimir
  `Lock file operations: 1 install, 1 update, 1 removal`. Referencia: `content-hash`
  `bdb3d0743e592db59d2f48e46d2c97c5`. Si aparece cualquier otro paquete, no se commitea: se escribe `bloqueo.md`.
- `bootstrap/cache/services.php` queda en el formato de arreglos cortos del resto del repo, con
  `Illuminate\Image\ImageServiceProvider`, sin ningún `array (`, y no vuelve a cambiar al correr la suite.
- `bootstrap/cache/packages.php` sin cambios.
- Pint, PHPStan y auditoría iguales a la base; Pest con las 381 de la base más las 3 nuevas.

Verificación (cada una con verificar.sh … 1):

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
bash $S/verificar.sh laravel13 1 "test -n \"$ENT\""
bash $S/verificar.sh laravel13 1 'cd personas-graneros && php artisan --version | grep -F "Laravel Framework 13.44.1"'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && git -c core.fsmonitor= show d8eb0ff:personas-graneros/composer.lock | python3 -c "import json,sys; f=lambda d:{(p[\"name\"],p[\"version\"]) for k in (\"packages\",\"packages-dev\") for p in d[k]}; a=f(json.load(sys.stdin)); n=json.load(open(\"composer.lock\")); b=f(n); d=sorted(a^b); print(d, n[\"platform\"]); sys.exit(0 if d==[(\"laravel/framework\",\"v12.72.0\"),(\"laravel/framework\",\"v13.44.1\"),(\"symfony/polyfill-php83\",\"v1.43.0\"),(\"symfony/polyfill-php86\",\"v1.43.0\")] and n[\"platform\"]=={\"php\":\"^8.3\"} else 1)"'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && grep -c "ImageServiceProvider" bootstrap/cache/services.php'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && grep -c "array (" bootstrap/cache/services.php bootstrap/cache/packages.php; test $? -eq 1'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && ./vendor/bin/pint --test bootstrap/cache/services.php bootstrap/cache/packages.php'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && php -d memory_limit=1G ./vendor/bin/pest tests/Unit/PhpMinimoDeclaradoTest.php | tee /dev/stderr | grep -E "Tests: +3 passed"'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && /home/cesar/bin/carga-segura lar13-plataforma -- ./vendor/bin/pint --test'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && /home/cesar/bin/carga-segura lar13-plataforma -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh laravel13 1 'cd personas-graneros && php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'
bash $S/verificar.sh laravel13 1 "cd personas-graneros && $ENT /home/cesar/bin/carga-segura lar13-plataforma -- php -d memory_limit=1G ./vendor/bin/pest | tee /dev/stderr | grep -E 'Tests: +2 risky, 384 passed'"
```

Salida esperada, en orden: código 0; `Laravel Framework 13.44.1`; la lista con los cuatro pares y
`{'php': '^8.3'}`, código 0 (sobre la base imprime `[]` y sale 1); `3`; `…services.php:0` y `…packages.php:0` con
código 0; `{"tool":"pint","result":"passed"}`; `Tests: 3 passed (7 assertions)`; `passed`; `[OK] No errors`;
`No security vulnerability advisories found.`; `Tests: 2 risky, 384 passed (2204 assertions)`.

Commit, y después del commit la comprobación de que la suite no dejó tocado el manifiesto:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
git -c core.fsmonitor= add -- personas-graneros/tests/Unit/PhpMinimoDeclaradoTest.php
git -c core.fsmonitor= commit --only -m "personas: sube Laravel a 13.44.1 con el cambio mínimo del lock

Laravel 13.44.1 es la primera versión de la rama con soporte de PHP 8.6. Se
actualiza solo el framework: Symfony, Filament 3 y Livewire 3 quedan donde
estaban. Laravel 13 exige PHP 8.3, así que composer.json y app:doctor dejan de
declarar 8.2. El manifiesto de proveedores versionado se regenera porque
Laravel 13 agrega el proveedor de imágenes." -- personas-graneros/composer.json personas-graneros/composer.lock personas-graneros/bootstrap/cache/services.php personas-graneros/app/Console/Commands/Doctor.php personas-graneros/tests/Unit/PhpMinimoDeclaradoTest.php
bash $S/verificar.sh laravel13 1 'git -c core.fsmonitor= diff --exit-code -- personas-graneros/bootstrap/cache'
```

## Tarea 2

Fijar el prefijo de caché, el prefijo de Redis y el nombre de la cookie de sesión con la fórmula de Laravel 12,
para que el despliegue no cambie las llaves de un Redis que ya tiene datos ni cierre las sesiones.

Archivos nuevos: `personas-graneros/tests/Feature/NombresDeFabricaEstablesTest.php`,
`personas-graneros/config/cache.php`, `personas-graneros/config/database.php`,
`personas-graneros/config/session.php`.

Primero el test, completo, en `personas-graneros/tests/Feature/NombresDeFabricaEstablesTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Arr;
use Illuminate\Support\Str;

/*
|--------------------------------------------------------------------------
| Los nombres que Laravel 13 cambió de fábrica quedan como estaban
|--------------------------------------------------------------------------
|
| Este servicio no publica config/cache.php, config/database.php ni
| config/session.php completos: vive de los valores de fábrica del framework.
| Laravel 13 cambió tres de ellos:
|
|   prefijo de caché     Str::slug(APP_NAME, '_').'_cache_'    → Str::slug(APP_NAME).'-cache-'
|   prefijo de Redis     Str::slug(APP_NAME, '_').'_database_' → Str::slug(APP_NAME).'-database-'
|   cookie de sesión     Str::slug(APP_NAME, '_').'_session'   → Str::snake(APP_NAME).'_session'
|
| Subir de versión sin fijarlos cambia las llaves de un Redis que ya tiene
| datos: `queue:work redis` deja de ver los trabajos encolados antes del
| despliegue (NotificarCambioPersona, que es la sincronización hacia los demás
| sistemas), se olvidan los códigos TOTP ya usados y los contadores de intentos
| del segundo factor, y con un APP_NAME con guion o tilde la cookie de sesión
| cambia de nombre y cierra todas las sesiones abiertas.
|
| Cada archivo se evalúa con un APP_NAME que distingue las dos fórmulas y se arma
| como lo hace Illuminate\Foundation\Bootstrap\LoadConfiguration: la config de
| fábrica del framework y, encima, el archivo propio si existe.
|
*/

/**
 * Corre $leer con las variables de entorno dadas (null = ausente) y deja el
 * entorno como estaba. env() lee $_SERVER, $_ENV y getenv(): se fijan y se
 * restauran los tres, cada uno con su valor previo.
 *
 * @template T
 *
 * @param  array<string, string|null>  $deseado
 * @param  Closure(): T  $leer
 * @return T
 */
function conEntornoDeNombres(array $deseado, Closure $leer): mixed
{
    $fijar = static function (string $variable, ?string $servidor, ?string $entorno, ?string $proceso): void {
        if ($servidor === null) {
            unset($_SERVER[$variable]);
        } else {
            $_SERVER[$variable] = $servidor;
        }

        if ($entorno === null) {
            unset($_ENV[$variable]);
        } else {
            $_ENV[$variable] = $entorno;
        }

        putenv($proceso === null ? $variable : $variable.'='.$proceso);
    };

    $previo = [];

    foreach ($deseado as $variable => $valor) {
        $proceso = getenv($variable);
        $previo[$variable] = [
            isset($_SERVER[$variable]) ? (string) $_SERVER[$variable] : null,
            isset($_ENV[$variable]) ? (string) $_ENV[$variable] : null,
            $proceso === false ? null : $proceso,
        ];
        $fijar($variable, $valor, $valor, $valor);
    }

    try {
        return $leer();
    } finally {
        foreach ($previo as $variable => [$servidor, $entorno, $proceso]) {
            $fijar($variable, $servidor, $entorno, $proceso);
        }
    }
}

/**
 * Config de un archivo con otro APP_NAME y sin los tres nombres explícitos,
 * para medir el valor por omisión.
 *
 * @return array<string, mixed>
 */
function configDeFabricaMasPropia(string $archivo, string $nombreDeApp): array
{
    return conEntornoDeNombres(
        ['APP_NAME' => $nombreDeApp, 'CACHE_PREFIX' => null, 'REDIS_PREFIX' => null, 'SESSION_COOKIE' => null],
        static function () use ($archivo): array {
            $raiz = dirname(__DIR__, 2);
            $fabrica = require $raiz."/vendor/laravel/framework/config/{$archivo}.php";
            $propio = is_file($raiz."/config/{$archivo}.php") ? require $raiz."/config/{$archivo}.php" : [];

            return array_merge($fabrica, $propio);
        },
    );
}

it('el prefijo de caché sigue siendo el de Laravel 12', function (): void {
    expect(configDeFabricaMasPropia('cache', 'Plataforma Central — Graneros')['prefix'])
        ->toBe('plataforma_central_graneros_cache_');
});

it('el prefijo de Redis, que es el de la cola y el de los contadores, sigue siendo el de Laravel 12', function (): void {
    expect(configDeFabricaMasPropia('database', 'Plataforma Central — Graneros')['redis']['options']['prefix'])
        ->toBe('plataforma_central_graneros_database_');
});

it('la cookie de sesión no cambia de nombre aunque el nombre de la app lleve guion o tilde', function (): void {
    expect(configDeFabricaMasPropia('session', 'Plataforma Central — Graneros')['cookie'])
        ->toBe('plataforma_central_graneros_session');

    expect(configDeFabricaMasPropia('session', 'Personas-Graneros')['cookie'])
        ->toBe('personas_graneros_session');
});

it('una variable de entorno explícita sigue mandando sobre el valor fijado', function (): void {
    $raiz = dirname(__DIR__, 2);

    $casos = [
        ['cache', 'CACHE_PREFIX', 'prefix'],
        ['database', 'REDIS_PREFIX', 'redis.options.prefix'],
        ['session', 'SESSION_COOKIE', 'cookie'],
    ];

    foreach ($casos as [$archivo, $variable, $llave]) {
        $valor = conEntornoDeNombres(
            [$variable => 'valor_explicito'],
            static fn (): mixed => Arr::get(require $raiz."/config/{$archivo}.php", $llave),
        );

        expect($valor)->toBe('valor_explicito', $variable);
    }
});

it('el bloque redis propio solo se aparta del de fábrica en el prefijo', function (): void {
    // config/database.php propio reemplaza el bloque `redis` ENTERO (LoadConfiguration
    // solo vuelve a mezclar `connections`): si el framework agrega una opción nueva y
    // acá no se copia, se pierde sin aviso. Esta prueba lo avisa.
    $raiz = dirname(__DIR__, 2);
    $fabrica = (require $raiz.'/vendor/laravel/framework/config/database.php')['redis'];
    $propio = (require $raiz.'/config/database.php')['redis'];

    expect($propio['options']['prefix'])->not->toBe($fabrica['options']['prefix']);

    $fabrica['options']['prefix'] = $propio['options']['prefix'];

    expect($propio)->toBe($fabrica);
});

it('la aplicación arrancada usa esos mismos valores', function (): void {
    $nombre = Str::slug((string) config('app.name'), '_');

    expect(config('cache.prefix'))->toBe($nombre.'_cache_')
        ->and(config('database.redis.options.prefix'))->toBe($nombre.'_database_')
        ->and(config('session.cookie'))->toBe($nombre.'_session');
});

it('fuera de esas tres llaves la config arrancada es la de fábrica', function (): void {
    // Los archivos propios traen UNA llave cada uno. Si alguno pisara otra (un
    // driver, una conexión, un store), acá se nota: se compara la config que
    // usa la aplicación con la de fábrica evaluada en el mismo entorno.
    $raiz = dirname(__DIR__, 2);
    $fabrica = static fn (string $archivo): array => require $raiz."/vendor/laravel/framework/config/{$archivo}.php";

    expect(Arr::except(config('session'), ['cookie']))->toEqual(Arr::except($fabrica('session'), ['cookie']))
        ->and(Arr::except(config('cache'), ['prefix']))->toEqual(Arr::except($fabrica('cache'), ['prefix']))
        ->and(Arr::except(config('database'), ['redis']))->toEqual(Arr::except($fabrica('database'), ['redis']))
        ->and(array_keys(config('database.connections')))->toBe(array_keys($fabrica('database')['connections']))
        ->and(array_keys(config('cache.stores')))->toBe(array_keys($fabrica('cache')['stores']));
});
```

Rojo, con el test escrito y sin los tres archivos de config:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
bash $S/verificar.sh laravel13 2 "test -n \"$ENT\""
bash $S/verificar.sh laravel13 2 --rojo "cd personas-graneros && $ENT php -d memory_limit=1G ./vendor/bin/pest tests/Feature/NombresDeFabricaEstablesTest.php"
bash $S/verificar.sh laravel13 2 "cd personas-graneros && $ENT php -d memory_limit=1G ./vendor/bin/pest tests/Feature/NombresDeFabricaEstablesTest.php | tee /dev/stderr | grep -E 'Tests: +6 failed, 1 passed'"
bash $S/verificar.sh laravel13 2 "cd personas-graneros && $ENT php -d memory_limit=1G ./vendor/bin/pest tests/Feature/NombresDeFabricaEstablesTest.php | grep -F -e plataforma-central-graneros-cache- -e plataforma-central-graneros-database- -e sistema-boilerplate-cache-"
```

Después, los tres archivos de config. Cada uno trae **solo** la llave que fija; el resto sigue saliendo de fábrica.

`personas-graneros/config/cache.php`:

```php
<?php

use Illuminate\Support\Str;

/*
|--------------------------------------------------------------------------
| Solo el prefijo de caché
|--------------------------------------------------------------------------
|
| El resto de la config de caché sigue saliendo de fábrica del framework
| (LoadConfiguration mezcla este archivo encima de la suya). Se fija el prefijo
| con la fórmula de Laravel 12 porque Laravel 13 la cambió a «app-cache-»: con
| el Redis de producción ya poblado, eso olvidaba los códigos TOTP usados y los
| contadores de intentos del segundo factor en el momento del despliegue.
| Ver tests/Feature/NombresDeFabricaEstablesTest.php.
|
*/

return [

    'prefix' => env('CACHE_PREFIX', Str::slug((string) env('APP_NAME', 'laravel'), '_').'_cache_'),

];
```

`personas-graneros/config/session.php`:

```php
<?php

use Illuminate\Support\Str;

/*
|--------------------------------------------------------------------------
| Solo el nombre de la cookie de sesión
|--------------------------------------------------------------------------
|
| El resto de la config de sesión sigue saliendo de fábrica del framework. Se
| fija el nombre con la fórmula de Laravel 12 porque Laravel 13 pasó de
| Str::slug(APP_NAME, '_') a Str::snake(APP_NAME): con un APP_NAME con guion o
| tilde la cookie cambiaba de nombre y cerraba todas las sesiones abiertas.
| Ver tests/Feature/NombresDeFabricaEstablesTest.php.
|
*/

return [

    'cookie' => env('SESSION_COOKIE', Str::slug((string) env('APP_NAME', 'laravel'), '_').'_session'),

];
```

`personas-graneros/config/database.php` (el bloque `redis` es copia literal del de `laravel/framework` 13.44.1,
`config/database.php`, con una sola línea distinta: `prefix`):

```php
<?php

use Illuminate\Support\Str;

/*
|--------------------------------------------------------------------------
| Solo el bloque de Redis
|--------------------------------------------------------------------------
|
| Las conexiones de base de datos y la tabla de migraciones siguen saliendo de
| fábrica del framework. El bloque `redis` va completo porque LoadConfiguration
| no lo mezcla llave por llave: lo reemplaza entero. Es copia del de Laravel
| 13.44.1 con UNA diferencia, el prefijo, que conserva la fórmula de Laravel 12
| («app_database_» y no «app-database-»): ese prefijo va delante de las llaves
| de la cola (`queue:work redis`) y cambiarlo dejaba sin procesar los trabajos
| encolados antes del despliegue.
| Ver tests/Feature/NombresDeFabricaEstablesTest.php, que también avisa si el
| framework agrega una opción que acá falte.
|
*/

return [

    'redis' => [

        'client' => env('REDIS_CLIENT', 'phpredis'),

        'options' => [
            'cluster' => env('REDIS_CLUSTER', 'redis'),
            'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel'), '_').'_database_'),
            'persistent' => env('REDIS_PERSISTENT', false),
        ],

        'default' => [
            'url' => env('REDIS_URL'),
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port' => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_DB', '0'),
            'max_retries' => env('REDIS_MAX_RETRIES', 3),
            'backoff_algorithm' => env('REDIS_BACKOFF_ALGORITHM', 'decorrelated_jitter'),
            'backoff_base' => env('REDIS_BACKOFF_BASE', 100),
            'backoff_cap' => env('REDIS_BACKOFF_CAP', 1000),
            'command_retries' => env('REDIS_COMMAND_RETRIES', 0),
        ],

        'cache' => [
            'url' => env('REDIS_URL'),
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port' => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_CACHE_DB', '1'),
            'max_retries' => env('REDIS_MAX_RETRIES', 3),
            'backoff_algorithm' => env('REDIS_BACKOFF_ALGORITHM', 'decorrelated_jitter'),
            'backoff_base' => env('REDIS_BACKOFF_BASE', 100),
            'backoff_cap' => env('REDIS_BACKOFF_CAP', 1000),
            'command_retries' => env('REDIS_COMMAND_RETRIES', 0),
        ],

    ],

];
```

Criterios de aceptación:

- Antes de crear los tres archivos fallan seis pruebas y pasa una. Cuatro fallan por el valor de Laravel 13
  (`plataforma-central-graneros-cache-`, `plataforma-central-graneros-database-`,
  `plataforma_central—_graneros_session` y, en la aplicación arrancada, `sistema-boilerplate-cache-`) y dos porque
  falta el archivo (`config/cache.php` y `config/database.php`). La que pasa es «fuera de esas tres llaves la config
  arrancada es la de fábrica», que tiene que valer antes y después.
- Con los tres archivos pasan las siete: `Tests: 7 passed (17 assertions)`.
- Una variable explícita (`CACHE_PREFIX`, `REDIS_PREFIX`, `SESSION_COOKIE`) sigue mandando sobre el valor fijado.
- La config arrancada es igual a la de fábrica fuera de `session.cookie`, `cache.prefix` y `database.redis`, y
  conserva las mismas llaves en `database.connections` y en `cache.stores`.
- Ningún otro archivo de `config/` cambia.

Verificación (cada una con verificar.sh … 2):

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
bash $S/verificar.sh laravel13 2 "test -n \"$ENT\""
bash $S/verificar.sh laravel13 2 "cd personas-graneros && $ENT php -d memory_limit=1G ./vendor/bin/pest tests/Feature/NombresDeFabricaEstablesTest.php | tee /dev/stderr | grep -E 'Tests: +7 passed'"
bash $S/verificar.sh laravel13 2 'cd personas-graneros && /home/cesar/bin/carga-segura lar13-plataforma -- ./vendor/bin/pint --test'
bash $S/verificar.sh laravel13 2 "cd personas-graneros && $ENT /home/cesar/bin/carga-segura lar13-plataforma -- php -d memory_limit=1G ./vendor/bin/pest | tee /dev/stderr | grep -E 'Tests: +2 risky, 391 passed'"
bash $S/verificar.sh laravel13 2 'git -c core.fsmonitor= diff --exit-code -- personas-graneros/bootstrap/cache'
```

Salida esperada: código 0; `Tests: 7 passed (17 assertions)`; Pint `passed`;
`Tests: 2 risky, 391 passed (2221 assertions)`; el `diff` no imprime nada y sale 0.

Commit:

```bash
git -c core.fsmonitor= add -- personas-graneros/tests/Feature/NombresDeFabricaEstablesTest.php personas-graneros/config/cache.php personas-graneros/config/database.php personas-graneros/config/session.php
git -c core.fsmonitor= commit --only -m "personas: conserva los prefijos de caché y Redis y la cookie de sesión de Laravel 12

Laravel 13 cambió los tres valores de fábrica y este servicio no publicaba esos
archivos de config. Sin fijarlos, el despliegue dejaba sin procesar los trabajos
ya encolados en Redis, olvidaba los códigos TOTP usados y podía cerrar todas las
sesiones." -- personas-graneros/tests/Feature/NombresDeFabricaEstablesTest.php personas-graneros/config/cache.php personas-graneros/config/database.php personas-graneros/config/session.php
```

## Tarea 3

Conservar la protección CSRF de Laravel 12: el token es obligatorio siempre, también para las peticiones del mismo
origen. Y dejar de nombrar los alias obsoletos.

Archivos: `personas-graneros/tests/Feature/ProteccionContraFalsificacionDePeticionesTest.php` (nuevo),
`personas-graneros/app/Http/Middleware/ExigirTokenCsrf.php` (nuevo), `personas-graneros/bootstrap/app.php`,
`personas-graneros/app/Providers/Filament/AdminPanelProvider.php`, `personas-graneros/config/sanctum.php`.

Primero el test, completo, en
`personas-graneros/tests/Feature/ProteccionContraFalsificacionDePeticionesTest.php`:

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\ExigirTokenCsrf;
use App\Models\User;
use Filament\Facades\Filament;
use Illuminate\Contracts\Http\Kernel;
use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Illuminate\Routing\Middleware\SubstituteBindings;
use Illuminate\Session\TokenMismatchException;
use Illuminate\Support\Facades\Route;
use Illuminate\View\Middleware\ShareErrorsFromSession;
use Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful;
use Spatie\Permission\Models\Role;

/*
|--------------------------------------------------------------------------
| Protección contra falsificación de peticiones (CSRF) en Laravel 13
|--------------------------------------------------------------------------
|
| Laravel 13 renombró el middleware a PreventRequestForgery y le agregó un
| atajo: con `Sec-Fetch-Site: same-origin` la petición pasa SIN token. Este
| servicio conserva el comportamiento de Laravel 12 con una subclase propia,
| App\Http\Middleware\ExigirTokenCsrf, que apaga ese atajo.
|
| La protección se declara en dos sitios que no se heredan entre sí: el grupo
| «web» (bootstrap/app.php) y la pila propia del panel de Filament
| (AdminPanelProvider, que NO pasa por «web»). Estas pruebas fijan que los dos
| usan la subclase, en su posición, y que la tubería real responde 419.
|
| En las pruebas el middleware se salta solo (runningUnitTests): acá se ejecuta
| con ese atajo apagado, directo o atándolo en el contenedor para las pruebas
| HTTP.
|
*/

uses(RefreshDatabase::class);

/** La subclase del servicio sin el atajo que la desactiva durante las pruebas. */
final class ExigirTokenCsrfSinAtajoDePruebas extends ExigirTokenCsrf
{
    protected function runningUnitTests()
    {
        return false;
    }
}

function middlewareCsrfSinAtajoDePruebas(): ExigirTokenCsrf
{
    // Resolver el kernel HTTP aplica la configuración de bootstrap/app.php (las
    // rutas exentas), igual que una petición real.
    app(Kernel::class);

    return new ExigirTokenCsrfSinAtajoDePruebas(app(), app('encrypter'));
}

/** Las peticiones HTTP de la prueba pasan por la protección de verdad. */
function apagarAtajoCsrfDeLasPruebasHttp(): void
{
    app()->bind(
        ExigirTokenCsrf::class,
        static fn ($app): ExigirTokenCsrf => new ExigirTokenCsrfSinAtajoDePruebas($app, $app->make('encrypter')),
    );
}

/**
 * @param  array<string, string>  $cabeceras
 */
function peticionQueCambiaEstado(string $ruta, array $cabeceras = []): Request
{
    $peticion = Request::create($ruta, 'POST');
    $peticion->setLaravelSession(app('session.store'));
    $peticion->session()->regenerateToken();

    foreach ($cabeceras as $nombre => $valor) {
        $peticion->headers->set($nombre, $valor);
    }

    return $peticion;
}

describe('dónde se declara', function (): void {
    it('ningún archivo propio nombra los alias obsoletos del middleware CSRF', function (): void {
        $raiz = dirname(__DIR__, 2);
        $archivos = [$raiz.'/bootstrap/app.php'];

        foreach (['app', 'config', 'routes'] as $carpeta) {
            $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz.'/'.$carpeta));
            foreach ($it as $archivo) {
                if ($archivo->isFile() && str_ends_with($archivo->getFilename(), '.php')) {
                    $archivos[] = $archivo->getPathname();
                }
            }
        }

        $culpables = [];

        foreach ($archivos as $archivo) {
            if (preg_match('/\b(VerifyCsrfToken|ValidateCsrfToken|validateCsrfTokens)\b/', (string) file_get_contents($archivo))) {
                $culpables[] = str_replace($raiz.'/', '', $archivo);
            }
        }

        expect($culpables)->toBe([]);
    });

    it('la subclase apaga el atajo de origen y no toca nada más', function (): void {
        $metodos = array_map(
            static fn (ReflectionMethod $m): string => $m->getName(),
            array_filter(
                (new ReflectionClass(ExigirTokenCsrf::class))->getMethods(),
                static fn (ReflectionMethod $m): bool => $m->getDeclaringClass()->getName() === ExigirTokenCsrf::class,
            ),
        );

        expect(is_subclass_of(ExigirTokenCsrf::class, PreventRequestForgery::class))->toBeTrue()
            ->and(array_values($metodos))->toBe(['hasValidOrigin']);
    });

    it('el panel declara la subclase entre los errores de sesión y los bindings, en ese orden', function (): void {
        $pila = array_values(Filament::getPanel('admin')->getMiddleware());
        $posicion = array_search(ShareErrorsFromSession::class, $pila, true);

        expect($posicion)->not->toBeFalse()
            ->and(array_slice($pila, (int) $posicion, 3))->toBe([
                ShareErrorsFromSession::class,
                ExigirTokenCsrf::class,
                SubstituteBindings::class,
            ])
            ->and($pila)->not->toContain(PreventRequestForgery::class);
    });

    it('el grupo web declara la subclase en el lugar del middleware del framework', function (): void {
        $grupo = array_values(app('router')->getMiddlewareGroups()['web']);
        $posicion = array_search(ShareErrorsFromSession::class, $grupo, true);

        expect($posicion)->not->toBeFalse()
            ->and(array_slice($grupo, (int) $posicion, 3))->toBe([
                ShareErrorsFromSession::class,
                ExigirTokenCsrf::class,
                SubstituteBindings::class,
            ])
            ->and($grupo)->not->toContain(PreventRequestForgery::class);
    });

    it('las únicas rutas exentas siguen siendo el back-channel de Keycloak y el reporte de CSP', function (): void {
        $exentas = middlewareCsrfSinAtajoDePruebas()->getExcludedPaths();
        sort($exentas);

        expect($exentas)->toBe(['auth/sso/backchannel', 'csp-report']);
    });
});

describe('el middleware, llamado directo', function (): void {
    it('una petición del mismo origen sin token se rechaza, como en Laravel 12', function (): void {
        expect(fn () => middlewareCsrfSinAtajoDePruebas()->handle(
            peticionQueCambiaEstado('/dashboard/perfil', ['Sec-Fetch-Site' => 'same-origin']),
            fn () => response('ok'),
        ))->toThrow(TokenMismatchException::class);
    });

    it('sin token se rechaza venga de donde venga', function (): void {
        $middleware = middlewareCsrfSinAtajoDePruebas();

        foreach ([[], ['Sec-Fetch-Site' => 'cross-site'], ['Sec-Fetch-Site' => 'same-site'], ['Sec-Fetch-Site' => 'none']] as $cabeceras) {
            expect(fn () => $middleware->handle(peticionQueCambiaEstado('/dashboard/perfil', $cabeceras), fn () => response('ok')))
                ->toThrow(TokenMismatchException::class);
        }
    });

    it('un token incorrecto se rechaza aunque la petición sea del mismo origen', function (): void {
        $middleware = middlewareCsrfSinAtajoDePruebas();

        foreach ([[], ['Sec-Fetch-Site' => 'same-origin'], ['Sec-Fetch-Site' => 'cross-site']] as $cabeceras) {
            $peticion = peticionQueCambiaEstado('/dashboard/perfil', $cabeceras);
            $peticion->headers->set('X-CSRF-TOKEN', 'token-que-no-es-el-de-la-sesion');

            expect(fn () => $middleware->handle($peticion, fn () => response('ok')))
                ->toThrow(TokenMismatchException::class);
        }
    });

    it('con el token de la sesión la petición pasa', function (): void {
        $peticion = peticionQueCambiaEstado('/dashboard/perfil');
        $peticion->headers->set('X-CSRF-TOKEN', $peticion->session()->token());

        expect(middlewareCsrfSinAtajoDePruebas()->handle($peticion, fn () => response('ok'))->getContent())->toBe('ok');
    });

    it('las dos rutas exentas pasan sin token', function (): void {
        $middleware = middlewareCsrfSinAtajoDePruebas();

        foreach (['/auth/sso/backchannel', '/csp-report'] as $ruta) {
            expect($middleware->handle(peticionQueCambiaEstado($ruta), fn () => response('ok'))->getContent())->toBe('ok');
        }
    });
});

describe('la tubería HTTP real', function (): void {
    beforeEach(function (): void {
        apagarAtajoCsrfDeLasPruebasHttp();
    });

    it('POST /logout sin token responde 419', function (): void {
        $this->post('/logout')->assertStatus(419);
    });

    it('POST /logout del mismo origen sin token también responde 419', function (): void {
        $this->withHeader('Sec-Fetch-Site', 'same-origin')->post('/logout')->assertStatus(419);
    });

    it('POST /livewire/update sin token responde 419', function (): void {
        $this->post('/livewire/update')->assertStatus(419);
        $this->withHeader('Sec-Fetch-Site', 'same-origin')->post('/livewire/update')->assertStatus(419);
    });

    it('POST /admin/logout sin token responde 419 a un administrador con sesión', function (): void {
        // En el panel la autenticación corre antes que el CSRF: sin sesión
        // redirige al login y no llega a este middleware.
        Role::create(['name' => 'super_admin', 'guard_name' => 'web']);
        $admin = User::factory()->create();
        $admin->assignRole('super_admin');

        $this->actingAs($admin)->withSession(['auth.two_factor_verified' => $admin->id])
            ->post('/admin/logout')->assertStatus(419);

        $this->actingAs($admin)->withSession(['auth.two_factor_verified' => $admin->id])
            ->withHeader('Sec-Fetch-Site', 'same-origin')
            ->post('/admin/logout')->assertStatus(419);
    });

    it('POST /csp-report no pide token', function (): void {
        expect($this->postJson('/csp-report', ['csp-report' => ['violated-directive' => 'script-src', 'blocked-uri' => 'inline']])->status())
            ->not->toBe(419);
    });

    it('POST /auth/sso/backchannel no pide token', function (): void {
        // La ruta real solo se registra con SSO_ENABLED=true (routes/web.php), que
        // en las pruebas está apagado. Se registra un doble en el mismo grupo
        // «web» y con la misma URI: lo que se prueba es la exención, no el
        // controlador de Keycloak.
        if (! Route::has('sso.backchannel')) {
            Route::post('/auth/sso/backchannel', fn () => response('ok'))->middleware('web');
        }

        expect($this->post('/auth/sso/backchannel')->status())->not->toBe(419);
    });
});

describe('la API de servicios no depende del CSRF', function (): void {
    it('el grupo api no trata las peticiones como de primera parte con cookie', function (): void {
        // `sanctum.middleware.validate_csrf_token` solo lo lee
        // EnsureFrontendRequestsAreStateful, que este servicio no registra: esa
        // llave de config no gobierna nada. La API se autentica con bearer.
        expect(app('router')->getMiddlewareGroups()['api'])->not->toContain(EnsureFrontendRequestsAreStateful::class);
    });

    it('la llave de Sanctum apunta a la subclase, por si algún día se activa', function (): void {
        expect(config('sanctum.middleware.validate_csrf_token'))->toBe(ExigirTokenCsrf::class);
    });

    it('POST /api/servicios/v1/personas sin bearer responde 401', function (): void {
        $this->postJson('/api/servicios/v1/personas', [])->assertStatus(401);
        $this->withHeader('Sec-Fetch-Site', 'same-origin')->postJson('/api/servicios/v1/personas', [])->assertStatus(401);
    });
});
```

Rojo, con el test escrito y sin nada más (la clase todavía no existe, así que el archivo entero no carga):

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
bash $S/verificar.sh laravel13 3 "test -n \"$ENT\""
bash $S/verificar.sh laravel13 3 --rojo "cd personas-graneros && $ENT php -d memory_limit=1G ./vendor/bin/pest tests/Feature/ProteccionContraFalsificacionDePeticionesTest.php"
bash $S/verificar.sh laravel13 3 "cd personas-graneros && $ENT php -d memory_limit=1G ./vendor/bin/pest tests/Feature/ProteccionContraFalsificacionDePeticionesTest.php 2>&1 | grep -E 'Class .*ExigirTokenCsrf.* not found'"
```

Después, la clase, completa, en `personas-graneros/app/Http/Middleware/ExigirTokenCsrf.php`:

```php
<?php

namespace App\Http\Middleware;

use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Illuminate\Http\Request;

/**
 * Protección CSRF que exige SIEMPRE el token, como en Laravel 12.
 *
 * Laravel 13 renombró el middleware a PreventRequestForgery y le agregó un
 * atajo: una petición que cambia estado y trae la cabecera
 * `Sec-Fetch-Site: same-origin` pasa SIN token (`hasValidOrigin()`). La
 * cabecera la pone el navegador y un script de página no puede falsearla, pero
 * este servicio es el maestro de personas del municipio y no cambia su
 * protección por una subida de versión: el token de la sesión sigue siendo la
 * única prueba que se acepta. Acá el atajo queda apagado.
 *
 * Va en lugar del middleware del framework en los dos sitios que lo declaran y
 * que no se heredan entre sí: el grupo «web» (bootstrap/app.php) y la pila
 * propia del panel (AdminPanelProvider). Las rutas exentas se siguen
 * configurando con `$middleware->preventRequestForgery(except: …)`.
 *
 * Ver tests/Feature/ProteccionContraFalsificacionDePeticionesTest.php.
 */
class ExigirTokenCsrf extends PreventRequestForgery
{
    /**
     * @param  Request  $request
     */
    protected function hasValidOrigin($request): bool
    {
        return false;
    }
}
```

Y los reemplazos exactos. No se toca ningún otro comentario ni otra línea.

`personas-graneros/bootstrap/app.php`:

| Línea | Antes | Después |
|---|---|---|
| 3 (se agrega debajo) | `use App\Http\Middleware\CabecerasDeEndurecimiento;` | la misma, y debajo `use App\Http\Middleware\ExigirTokenCsrf;` |
| 11 (se agrega debajo) | `use Illuminate\Foundation\Configuration\Middleware;` | la misma, y debajo `use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;` |
| 31 | `$middleware->validateCsrfTokens(except: ['auth/sso/backchannel', 'csp-report']);` | el bloque de abajo |

```php
        $middleware->preventRequestForgery(except: ['auth/sso/backchannel', 'csp-report']);

        // Laravel 13 deja pasar SIN token las peticiones con `Sec-Fetch-Site:
        // same-origin`. Acá el token sigue siendo obligatorio siempre, como en
        // Laravel 12: el grupo «web» usa la subclase que apaga ese atajo. El panel
        // declara la misma clase en su propia pila (AdminPanelProvider).
        $middleware->web(replace: [
            PreventRequestForgery::class => ExigirTokenCsrf::class,
        ]);
```

`personas-graneros/app/Providers/Filament/AdminPanelProvider.php`:

| Línea | Antes | Después |
|---|---|---|
| 10 (se agrega debajo) | `use App\Http\Middleware\CabecerasDeEndurecimiento;` | la misma, y debajo `use App\Http\Middleware\ExigirTokenCsrf;` |
| 26 | `use Illuminate\Foundation\Http\Middleware\VerifyCsrfToken;` | se borra la línea |
| 113 | `VerifyCsrfToken::class,` | `ExigirTokenCsrf::class,` |

`personas-graneros/config/sanctum.php`:

| Línea | Antes | Después |
|---|---|---|
| 3-4 | `use Illuminate\Cookie\Middleware\EncryptCookies;` + `use Illuminate\Foundation\Http\Middleware\ValidateCsrfToken;` | `use App\Http\Middleware\ExigirTokenCsrf;` + `use Illuminate\Cookie\Middleware\EncryptCookies;` |
| 84 | `'validate_csrf_token' => ValidateCsrfToken::class,` | `'validate_csrf_token' => ExigirTokenCsrf::class,` |

`preventRequestForgery()` se llama solo con `except:`. No se activan `originOnly` ni `allowSameSite`. Las rutas
exentas se guardan en una propiedad estática de la clase del framework que la subclase hereda, así que valen para
las dos.

Criterios de aceptación:

- Antes de crear la clase el archivo de pruebas no carga: `Class "App\Http\Middleware\ExigirTokenCsrf" not found`.
- Con la clase y los reemplazos pasan las diecinueve: `Tests: 19 passed (33 assertions)`.
- `same-origin` sin token: `TokenMismatchException` en el middleware y 419 en `POST /logout`,
  `POST /livewire/update` y `POST /admin/logout` (este último con un administrador autenticado).
- Token incorrecto en `X-CSRF-TOKEN`: `TokenMismatchException` sin cabecera de origen, con `same-origin` y con
  `cross-site`.
- En la pila del panel y en el grupo «web», `ShareErrorsFromSession`, `ExigirTokenCsrf` y `SubstituteBindings` van
  consecutivos y en ese orden, y `PreventRequestForgery` no aparece.
- Las rutas exentas siguen siendo exactamente `auth/sso/backchannel` y `csp-report`, y ninguna responde 419.
- El grupo `api` no contiene `EnsureFrontendRequestsAreStateful` y `POST /api/servicios/v1/personas` sin bearer
  responde 401, con y sin `Sec-Fetch-Site: same-origin`.
- La subclase declara un solo método, `hasValidOrigin`.

Verificación (cada una con verificar.sh … 3):

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
bash $S/verificar.sh laravel13 3 "test -n \"$ENT\""
bash $S/verificar.sh laravel13 3 "cd personas-graneros && $ENT php -d memory_limit=1G ./vendor/bin/pest tests/Feature/ProteccionContraFalsificacionDePeticionesTest.php | tee /dev/stderr | grep -E 'Tests: +19 passed'"
bash $S/verificar.sh laravel13 3 'cd personas-graneros && grep -rnE "VerifyCsrfToken|ValidateCsrfToken|validateCsrfTokens" app bootstrap/app.php config routes; test $? -eq 1'
bash $S/verificar.sh laravel13 3 'cd personas-graneros && /home/cesar/bin/carga-segura lar13-plataforma -- ./vendor/bin/pint --test'
bash $S/verificar.sh laravel13 3 'cd personas-graneros && /home/cesar/bin/carga-segura lar13-plataforma -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh laravel13 3 "cd personas-graneros && $ENT /home/cesar/bin/carga-segura lar13-plataforma -- php -d memory_limit=1G ./vendor/bin/pest | tee /dev/stderr | grep -E 'Tests: +2 risky, 410 passed'"
bash $S/verificar.sh laravel13 3 'git -c core.fsmonitor= diff --exit-code -- personas-graneros/bootstrap/cache'
```

Salida esperada: código 0; `Tests: 19 passed (33 assertions)`; el `grep` no imprime nada y la línea sale 0 (sobre
la base imprime cinco líneas y sale 1); Pint `passed`; PHPStan `[OK] No errors`;
`Tests: 2 risky, 410 passed (2254 assertions)`; el `diff` no imprime nada y sale 0.

Commit:

```bash
git -c core.fsmonitor= add -- personas-graneros/tests/Feature/ProteccionContraFalsificacionDePeticionesTest.php personas-graneros/app/Http/Middleware/ExigirTokenCsrf.php
git -c core.fsmonitor= commit --only -m "personas: el token CSRF sigue siendo obligatorio con Laravel 13

Laravel 13 deja pasar sin token las peticiones con Sec-Fetch-Site: same-origin.
El maestro de personas conserva la protección de Laravel 12 con una subclase
que apaga ese atajo, registrada en el grupo web y en la pila del panel, que no
se heredan entre sí. De paso deja de nombrar los alias obsoletos. Las rutas
exentas no cambian." -- personas-graneros/tests/Feature/ProteccionContraFalsificacionDePeticionesTest.php personas-graneros/app/Http/Middleware/ExigirTokenCsrf.php personas-graneros/bootstrap/app.php personas-graneros/app/Providers/Filament/AdminPanelProvider.php personas-graneros/config/sanctum.php
```

## Tarea 4

Corregir la documentación del servicio que cita la versión de Laravel. Sin cambio de comportamiento, sin test.

Reemplazos exactos:

| Archivo:línea | Antes | Después |
|---|---|---|
| `personas-graneros/CLAUDE.md:14` | ``| php | `^8.2` | 8.3+ |`` | ``| php | `^8.3` | 8.3+ |`` |
| `personas-graneros/CLAUDE.md:15` | ``| laravel/framework | `v12.69.3` | `v13.20`–`v13.25` |`` | ``| laravel/framework | `v13.44.1` | `v13.20`–`v13.25` |`` |
| `personas-graneros/docs/WIKI.md:27` | `Laravel 12 + Filament 3 + Livewire (hub SPA/PWA), …` | `Laravel 13 + Filament 3 + Livewire (hub SPA/PWA), …` (solo cambia `12` por `13`) |
| `personas-graneros/README.md:1` | `# Scaffold Laravel 11 + Filament 3 + PWA + Docker (FrankenPHP)` | `# Scaffold Laravel 13 + Filament 3 + PWA + Docker (FrankenPHP)` |
| `personas-graneros/README.md:42` | `1. **Framework:** Laravel 11 (Worker mode/Octane con FrankenPHP).` | `1. **Framework:** Laravel 13 (Worker mode/Octane con FrankenPHP).` |

Y dos líneas nuevas en `personas-graneros/CLAUDE.md`. Se inserta después de la línea 18 (la línea en blanco que
sigue a la tabla), seguido de una línea en blanco. Resultado: fila de `filament/filament` (17), línea en blanco
(18), las dos líneas nuevas, línea en blanco, `**No copiar código…**`. El texto:

```markdown
Laravel se igualó al resto el 2026-11-29 (13.44.1). Livewire y Filament siguen una versión mayor atrás: todo lo
de abajo sigue vigente.
```

El título de esa sección y las filas de `livewire/livewire` y `filament/filament` no se tocan.

Criterios de aceptación: los seis cambios y ninguno más en esos tres archivos.

Verificación (cada una con verificar.sh … 4):

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
bash $S/verificar.sh laravel13 4 "test -n \"$ENT\""
bash $S/verificar.sh laravel13 4 'cd personas-graneros && grep -n "v13.44.1" CLAUDE.md && grep -n "Laravel 13" docs/WIKI.md README.md'
bash $S/verificar.sh laravel13 4 'cd personas-graneros && grep -nE "Laravel 1[12]( |$)|v12\.69\.3|\^8\.2" CLAUDE.md docs/WIKI.md README.md; test $? -eq 1'
```

Salida esperada: código 0; la primera imprime la fila de `CLAUDE.md`, la línea 27 de `WIKI.md` y las líneas 1 y
42 de `README.md`, código 0 (sobre la base sale 1); la segunda no imprime nada y la línea sale 0 (sobre la base
imprime cinco líneas y sale 1).

Commit:

```bash
git -c core.fsmonitor= commit --only -m "personas: la documentación del servicio dice Laravel 13

El CLAUDE.md del servicio advertía que Laravel iba una versión mayor atrás; ya
no. Livewire y Filament siguen atrás y esa advertencia se conserva." -- personas-graneros/CLAUDE.md personas-graneros/docs/WIKI.md personas-graneros/README.md
```

## Final

Con las cuatro tareas commiteadas, desde la raíz del repo:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
C="php /home/cesar/ai-worktrees/dev26/composer/composer.phar"
ENT="DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33113 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT=36413"
bash $S/verificar.sh laravel13 final "test -n \"$ENT\""
bash $S/verificar.sh laravel13 final "cd personas-graneros && $ENT /home/cesar/bin/carga-segura lar13-plataforma -- php -d memory_limit=1G ./vendor/bin/pest | tee /dev/stderr | grep -E 'Tests: +2 risky, 410 passed'"
bash $S/verificar.sh laravel13 final 'cd personas-graneros && /home/cesar/bin/carga-segura lar13-plataforma -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh laravel13 final 'cd personas-graneros && /home/cesar/bin/carga-segura lar13-plataforma -- ./vendor/bin/pint --test'
bash $S/verificar.sh laravel13 final 'cd personas-graneros && php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'
bash $S/verificar.sh laravel13 final 'cd personas-graneros && php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish'
bash $S/verificar.sh laravel13 final 'cd personas-graneros && php /home/cesar/ai-worktrees/dev26/composer/composer.phar check-platform-reqs --lock'
bash $S/verificar.sh laravel13 final "cd personas-graneros && $ENT php artisan route:list > /dev/null"
bash $S/verificar.sh laravel13 final "cd personas-graneros && $ENT QUEUE_CONNECTION=redis php artisan queue:work redis --once --stop-when-empty"
bash $S/verificar.sh laravel13 final 'red-team-fuzzer .'
bash $S/verificar.sh laravel13 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh laravel13 final 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
docker rm -f l13p-db l13p-redis
```

Criterios:

- Suite del servicio sin fallos nuevos frente a la base: `Tests: 2 risky, 410 passed (2254 assertions)`. Son las
  381 de la base más 3 de la Tarea 1, 7 de la Tarea 2 y 19 de la Tarea 3; las dos «risky» son las mismas dos de la
  base.
- PHPStan nivel 8 sin baseline: `[OK] No errors`.
- Pint: `{"tool":"pint","result":"passed"}`.
- `composer audit --no-dev --locked`: `No security vulnerability advisories found.`, código 0.
- `composer validate`: `./composer.json is valid`.
- `composer check-platform-reqs --lock`: código 0 (medido con el PHP 8.4.28 de este equipo, que trae todas las
  extensiones del lock). Si en otro equipo fallara solo por una extensión que no esté instalada localmente, se
  anota cuál en `verificacion.txt` y se compara con las del CI (`.github/workflows/ci.yml:133`); un fallo por la
  versión de PHP sí bloquea.
- `php artisan route:list`: código 0, la aplicación arranca y arma todas las rutas con Laravel 13.
- `queue:work redis --once --stop-when-empty` contra `l13p-redis`: código 0, el worker conecta con el prefijo
  fijado y termina con la cola vacía.
- `red-team-fuzzer .`: 0 hallazgos ALTO, código 0. `universal-pattern-detector --with-semgrep .`: 0 hallazgos
  ALTO, código 0. Un hallazgo alto se corrige; no se silencia.
- Árbol sin cambios pendientes (en particular `bootstrap/cache/packages.php` y `bootstrap/cache/services.php`).
- Ningún contenedor `l13p-*` corriendo al terminar.
- El diff total contra `d8eb0ff` toca solo, todos bajo `personas-graneros/`: `composer.json`, `composer.lock`,
  `bootstrap/cache/services.php`, `app/Console/Commands/Doctor.php`, `app/Http/Middleware/ExigirTokenCsrf.php`,
  `config/cache.php`, `config/database.php`, `config/session.php`, `config/sanctum.php`, `bootstrap/app.php`,
  `app/Providers/Filament/AdminPanelProvider.php`, los tres tests nuevos, `CLAUDE.md`, `docs/WIKI.md` y
  `README.md`.

La Tarea 3 toca middleware de autenticación: es zona sensible y la aprobación de la revisión queda provisional
hasta que la confirme otra casa.

### Comprobación del despliegue (no la corre el constructor)

Es de quien despliegue, en el contenedor de la aplicación de producción, y no forma parte de la entrega local. La
Tarea 2 fija la fórmula, pero la prueba de que el Redis de producción sigue viendo sus llaves es comparar los tres
valores reales:

1. **Antes** de desplegar, con la imagen actual (Laravel 12), capturar la salida de:

   ```bash
   php artisan tinker --execute='echo config("cache.prefix"), " | ", config("database.redis.options.prefix"), " | ", config("session.cookie"), PHP_EOL;'
   ```

2. **Después** de desplegar, con la imagen nueva, correr el mismo comando.
3. Las dos salidas tienen que ser **idénticas** carácter por carácter. Si difieren en cualquiera de los tres, se
   vuelve atrás antes de reabrir el tráfico: hay trabajos encolados y sesiones que la versión nueva no vería.

Si el `.env` de producción ya define `CACHE_PREFIX`, `REDIS_PREFIX` o `SESSION_COOKIE`, esos valores mandan en las
dos versiones y la comparación lo confirma igual.

## Fuera de alcance

- Los otros servicios del monorepo: `registro-accesos-graneros/`, `escaneo-archivos-graneros/`,
  `mensajeria-graneros/`, `firma-graneros/`, los micros Python (`ocr/`, `analytics/`, `tts/`) y la infraestructura
  (`deploy/`, `proxy/`, `ops/`, `.github/`). No se toca ningún archivo fuera de `personas-graneros/`.
- El cambio de PHP: la versión con que corre el servicio, la imagen (`Dockerfile:30`) y el CI
  (`.github/workflows/ci.yml:132`) siguen en 8.4. Lo único que cambia es lo declarado (`composer.json:15` y
  `Doctor.php`), que pasa a decir el mínimo real de Laravel 13.
- `spatie/laravel-activitylog` 5 (PR #111 de dependabot): espera a César. La 4.12.3 funciona con Laravel 13.
- Filament 3 → 5: Laravel 13 no lo exige y no es un bump menor. Arrastra Livewire 3 → 4, `filament-shield` 3 → 4,
  `pest-plugin-livewire` 3 → 4 (y con él Pest 4 y PHPUnit 12) y la reescritura de 35 archivos de `app/Filament`, 7
  componentes Livewire y las vistas del panel, con revisión visual y de accesibilidad. Es un carril propio que
  decide César.
- Pest 4 y PHPUnit 12, que la guía lista entre las dependencias pero Laravel 13 no exige.
- Los saltos mayores transitivos que trae la PR #112: Symfony 7.4 → 8.x, `brick/math` 1.0 y
  `guzzlehttp/uri-template` 2.0.
- Endurecimientos opcionales de Laravel 13 que cambian comportamiento: `cache.serializable_classes => false`,
  `session.serialization => json` (cierra las sesiones activas) y `DB_MASK_BINDINGS`.
- Registrar `EnsureFrontendRequestsAreStateful` o cualquier otro uso de Sanctum con cookie.
- Dejar de versionar `bootstrap/cache/packages.php` y `bootstrap/cache/services.php`.
- Push, PR, merge, despliegue, migraciones (no hay ninguna) y cerrar la PR #112.
- Leer o cambiar el `.env` de producción.

> Crítica del plan (29-nov): la hizo un crítico Fable independiente (dos rondas: 13 objeciones y luego 2 de redacción, todas incorporadas; CSRF de Laravel 12 conservado con ExigirTokenCsrf). Copilot no está habilitado en muni-graneros, Antigravity sin cuota (~4-dic), Codex y DeepSeek sin cuota: por eso se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
