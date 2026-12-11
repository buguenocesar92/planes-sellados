# limitadores-rutas-cacheadas: los limitadores no pueden vivir en routes/*.php

## Diagnóstico
Incidente en producción (6-dic): tras el despliegue, `/terreno` responde 500 con «Rate limiter [...terreno] is not
defined». Cerebro lo destrabó a mano con `route:clear` + `octane:reload`; vuelve en cada despliegue.
- El despliegue cachea las rutas: `.github/workflows/desplegar.yml:811` y `docker/docker-entrypoint.prod.sh:80` corren
  `php artisan route:cache`. Con la caché, Laravel NO ejecuta `routes/*.php` al arrancar (tampoco el `then:` de
  `bootstrap/app.php:32-42`): todo lo que esos archivos hacen además de declarar rutas se pierde.
- Limitadores declarados hoy en archivos de rutas (los 10 se pierden con `route:cache`):
  - `routes/api.php:71` `api-inventario`, `:81` `api-inventario-escritura`, `:91` `api-salud`, `:98` `ocr-activos`;
  - `routes/consola.php:148` `consola`;
  - `routes/terreno.php:96` `terreno`, `:120` `terreno-maestro`, `:150` `terreno-escritura`, `:187` `terreno-mfa-envio`;
  - `routes/web.php:89` `qr-legado`.
  El único bien ubicado es `broadcasting-auth` (`app/Providers/AppServiceProvider.php:317`).
- Los bloques de comentario de los limitadores se MUEVEN al provider: se borran del archivo de rutas, no se copian.
  Dentro de ellos, los párrafos que justificaban dejarlos en las rutas son hoy FALSOS («este scaffold no cachea rutas»)
  y NO viajan (se borran sin más):
  - `routes/terreno.php:88-94`: la línea 88, que solo contiene `|`, y las líneas 89-94 (desde `| Se define acá y no en
    «AppServiceProvider» para que el preset sea` hasta `| esta definición se muda a «AppServiceProvider::boot()» y nada
    más cambia.`). En el bloque movido, `| uso normal se termina quitando, y entonces no protege de nada.` queda
    seguido directamente de `*/`;
  - `routes/consola.php:136-145`: las líneas 136-144 (desde `| Se define acá y no en «AppServiceProvider» para que el
    preset sea autocontenido` hasta `| «AppServiceProvider::boot()» y nada más cambia.`) y la línea 145, que solo
    contiene `|`. En el bloque movido, `|` (`:135`) queda seguido directamente de `| Vigilado por
    «ConsolaLimitaPeticionesTest».` (`:146`), que documenta el limitador y SÍ viaja;
  - `routes/api.php:67-69`: la línea 67, que solo contiene `|`, y las líneas 68-69 (`| Los limitadores se definen acá
    y no en «AppServiceProvider» por la misma` y `| razón que en routes/terreno.php (este proyecto no cachea rutas).`).
    Este bloque (API v1) se QUEDA en `api.php`: `| que no tiene cuenta. Solo entrega booleanos y tiene su propio tope
    por IP.` queda seguido directamente de `*/`.
- Comentarios que se MUEVEN al provider (rangos verificados con lectura, archivo actual), cada uno justo encima de su
  `RateLimiter::for`, dentro de `registrarLimitadores()`. Regla única de formato: se trasladan las líneas del rango
  TAL CUAL, con su `|` inicial, incluidas las líneas `|---…---|` y el título; solo se antepone la sangría de 8
  espacios del cuerpo del método. Los bloques `/* … */` se abren con `/*` y se cierran con `*/` en líneas propias; los
  comentarios `//` (`routes/api.php:95-97`, `AppServiceProvider.php:307-316`) siguen siendo `//`.
  Ejemplo, `routes/terreno.php:65-67` antes (columna 0):
  ```
  /*
  |--------------------------------------------------------------------------
  | El limitador de la app de terreno
  ```
  y después, dentro de `registrarLimitadores()` (y ya no en `routes/terreno.php`):
  ```
          /*
          |--------------------------------------------------------------------------
          | El limitador de la app de terreno
  ```
  Rangos:
  - `routes/terreno.php:65-87` (bloque «El limitador de la app de terreno»; su cierre `*/` es `:95`) → sobre `terreno`;
    `:106-119` → sobre `terreno-maestro`; `:130-149` → sobre `terreno-escritura`; `:160-186` → sobre `terreno-mfa-envio`;
  - `routes/consola.php:106-135` más `:146-147` (bloque «El limitador de la consola», con «Vigilado por…» y su cierre)
    → sobre `consola`;
  - `routes/api.php:95-97` → sobre `ocr-activos`;
  - `app/Providers/AppServiceProvider.php:307-316` viaja con `broadcasting-auth`.
  Se QUEDAN en su archivo: `routes/web.php:83-88` (describe la ruta `/legacy/qr`, no el limitador) y el bloque
  `routes/api.php:42-70` (describe el grupo API v1), del que solo se borra `:67-69`. `api-inventario`,
  `api-inventario-escritura`, `api-salud` y `qr-legado` no llevan comentario propio en el provider.
- Estado final de cada archivo de rutas en la zona de los limitadores (verificado con lectura; números actuales):
  - `routes/terreno.php`: se borran `:65-196` (bloques y limitadores, más la línea en blanco 196). El `*/` de `:63`
    queda seguido de una línea en blanco (`:64`) y `Route::prefix('terreno')` (hoy `:197`).
  - `routes/consola.php`: se borran `:106-157`. El `*/` de `:104` queda seguido de una línea en blanco (`:105`) y
    `Route::prefix('consola')` (hoy `:158`).
  - `routes/api.php`: se borran `:67-69` y `:71-106`. El `*/` del bloque API v1 (hoy `:70`) queda seguido de una línea
    en blanco (hoy `:107`) y `Route::prefix('v1')` (hoy `:108`).
  - `routes/web.php`: se borran `:89-91`. El `*/` de `:88` queda seguido de una línea en blanco (`:92`) y
    `Route::get('/legacy/qr', …)` (hoy `:93`).
  Frases distintivas de los bloques movidos (hoy solo aparecen en esos bloques, verificado con grep sobre `routes/`):
  «El limitador de la» (`terreno.php:67`, `consola.php:108`), «El limitador del maestro» (`terreno.php:107`),
  «El tope de ESCRITURA» (`terreno.php:131`), «El tope de ENVÍO» (`terreno.php:161`), «El OCR tiene su propio tope»
  (`api.php:95`).
- Pint sobre los originales: el coordinador corrió el 6-dic `./vendor/bin/pint --test routes/api.php routes/consola.php
  routes/terreno.php routes/web.php app/Providers/AppServiceProvider.php` → `{"result":"passed"}`. Por eso correr
  `pint` sobre esos archivos no debería reescribir nada fuera del alcance.
- Referencias que quedarían colgando (verificadas con lectura contra el archivo actual; el constructor las localiza
  por el texto, no por el número). Hoy dicen «Ver el limitador de abajo» (`routes/terreno.php:52`,
  `routes/consola.php:50`) o «Ver el limitador [de] arriba» (`routes/terreno.php:241-242`, `:252`, `:275`, `:331-332`).
  Líneas finales EXACTAS, en ese orden, sin escapes: lo que hay dentro del bloque se escribe tal cual en el archivo,
  con su sangría (0 espacios en `:52` y `consola.php:50`; 16 espacios en `:241-242`, `:252`, `:275`; 9 espacios en
  `:331-332`). En los bloques `/* | … */` se cita con «», en los comentarios `//` con comillas invertidas, como ya
  usa cada archivo (bloque cercado en la columna 0 para que la sangría se lea tal cual):
```
| - «throttle:terreno» le pone techo a las peticiones. Ver «AppServiceProvider::registrarLimitadores()».
| - «throttle:consola» le pone techo a las peticiones. Ver «AppServiceProvider::registrarLimitadores()».
                // código, se puede usar para recorrer el padrón. Ver
                // `AppServiceProvider::registrarLimitadores()`.
                // aparte. Ver `AppServiceProvider::registrarLimitadores()`.
                // padrón sin que nada lo frene. Ver `AppServiceProvider::registrarLimitadores()`.
         | una pantalla podía inundar el buzón de una persona. Ver
         | «AppServiceProvider::registrarLimitadores()».
```
  Correspondencia, línea a línea del bloque: 1 → `terreno.php:52`; 2 → `consola.php:50`; 3-4 → `terreno.php:241-242`;
  5 → `:252`; 6 → `:275`; 7-8 → `:331-332`. El resto de cada línea no cambia.

  Al terminar, `grep -rn 'limitador de \(arriba\|abajo\)' routes` no devuelve nada.
- En la suite las rutas no están cacheadas, así que ningún test vio el problema.
- Ningún test ni documento depende de que los limitadores vivan en `routes/`: el coordinador barrió `tests/`, `e2e/`,
  `docs/` y `.ai/` buscando `RateLimiter::for`, «no cachea rutas», «autocontenido» y «Ver el limitador», con cero
  coincidencias de dependencia. Las únicas menciones a `routes/consola.php` y `routes/terreno.php`
  (`ConsolaSinCacheTest:88`, `ConsolaRespondeInertiaTest:17,23`, `docs/FRONTEND-INERTIA-REACT.md`,
  `.ai/rules/cabeceras-y-csp.md`) hablan de middleware, CSP y props, no de limitadores. Nada pasa a «Fuera de alcance».
- `throttle:` con nombre que existen hoy (barrido del coordinador sobre `routes/`, `app/`, `config/`, `bootstrap/` y
  `vendor/`): son 14 nombres. Los 11 de este plan, más `filament:auth` (`vendor/filament/filament/routes/web.php:82`,
  definido en `FilamentServiceProvider.php:147`; el nombre lleva dos puntos), `muni-mfa-passkey` y
  `muni-mfa-telegram-webhook` (definidos en `MuniMfaServiceProvider.php:205` y `:231`). Los demás son numéricos
  (`throttle:N`). Los tres de paquetes se registran en un provider, así que sobreviven a `route:cache`. Matiz:
  `muni-mfa-passkey` y `muni-mfa-telegram-webhook` no se registran en `boot()` sino con
  `callAfterResolving(RateLimiter::class, …)` (`vendor/muni-graneros/laravel-muni-mfa/src/MuniMfaServiceProvider.php:202-231`);
  `RateLimiter::limiter()` resuelve la clase y dispara el callback, así que el verde no se rompe. La ruta del webhook de
  Telegram solo existe si hay token y secreto (`vendor/muni-graneros/laravel-muni-mfa/routes/web.php:98-105`): en el
  subproceso, sin tokens, `muni-mfa-telegram-webhook` puede no aparecer en las rutas cacheadas, y no es un fallo.
- `route:cache` arranca sin base de datos: el coordinador corrió en este worktree, el 6-dic a las 16:56,
  `APP_ROUTES_CACHE=<tmp> APP_ENV=testing DB_CONNECTION=sqlite DB_DATABASE=:memory: php artisan route:cache` → rc=0
  («Routes cached successfully»), archivo de 188 KB, sin cambios en el árbol. Es la base de la prueba de la Tarea 2.
- En local no hay base de datos para el constructor (el `CLAUDE.md` del repo exige `tools/dev/test-aislado.sh`, que usa
  Docker). Por eso el test nuevo del constructor NO toca la base; las pruebas con base las corre el arquitecto.
- `phpstan.neon:20-22` no incluye `routes/`: PHPStan no detecta un `use` sobrante ni uno faltante en esos archivos.

## Datos de cliente: no
Solo se mueve configuración de límites; no se tocan datos.

## Patrones de diseño (Refactoring Guru)
**No**: es mover once declaraciones a un método; no hay estructura que modelar.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `app/Providers/AppServiceProvider.php`
  - `routes/api.php`, `routes/consola.php`, `routes/terreno.php`, `routes/web.php`: quitar los `RateLimiter::for`, borrar
    los párrafos falsos en los rangos exactos del Diagnóstico, aplicar el bloque de referencias colgantes y ajustar los
    `use` según la lista de abajo. Nada más.
  - `tests/Unit/LimitadoresConRutasCacheadasTest.php` (nuevo, sin base de datos)
- `use` de los archivos de rutas (verificado con grep: tras quitar los limitadores no queda ningún otro uso de estos
  símbolos en el archivo, ni en código ni en `@var`):
  - `routes/web.php`: quitar `Illuminate\Cache\RateLimiting\Limit`, `Illuminate\Support\Facades\Config` e
    `Illuminate\Support\Facades\RateLimiter`. **Conservar** `Illuminate\Http\Request` (lo usa `/logout`, `:56`) y
    `Illuminate\Support\Facades\Auth`.
  - `routes/api.php`: quitar `App\Models\User`, `Limit`, `Request`, `Config` y `RateLimiter`.
  - `routes/consola.php`: quitar `App\Models\User`, `Limit`, `Request` y `RateLimiter`.
  - `routes/terreno.php`: quitar `App\Models\User`, `Limit`, `Request` y `RateLimiter`.
  - Comprobarlo después con `grep -nE '\b(User|Limit|Request|RateLimiter|Config)\b' routes/<archivo>.php` (solo debe
    quedar `Request` en `web.php`) y `php -l` de cada archivo. PHPStan no sirve para esto (no analiza `routes/`).
- Prohibido: Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa,
  Playwright, push y `claude-arquitecto.sh`. Nunca editar `verificacion.txt` ni el plan. Nunca leer `.env`.
- Los cuerpos de los limitadores se mueven **idénticos**: mismos nombres, mismos `Limit`, mismas claves `by(...)`,
  mismas lecturas de `Config::integer(...)` / `config(...)`, mismo orden de ramas. Qué comentario viaja, cuál se
  queda y cuál se borra lo fijan los rangos exactos del Diagnóstico; no se decide bloque por bloque.
- Ningún test existente se edita. Si el arquitecto encuentra uno rojo, se replanifica.
- En los archivos de test nuevos: prohibido declarar funciones globales (`function x()` a nivel de archivo); si hiciera
  falta un ayudante, closure local o nombre único con prefijo `limitadoresRutasCacheadas`. Prohibido `skip`,
  `markTestSkipped`, `markTestIncomplete` y `try/catch` que oculten un fallo.
- Nunca dejar `bootstrap/cache/routes-v7.php` en el árbol.
- Commits: para archivos nuevos, primero `git add -- <ruta-nueva>` (sin `add` previo, `git commit --only` falla con
  «pathspec did not match»); luego `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`,
  con hooks activos, sin atribución a ninguna IA.

## Tabla de los once limitadores (valores esperados de la caracterización)
Petición: `Request::create('/x', 'GET', [], [], [], ['REMOTE_ADDR' => '10.0.0.1'])`. Variante con usuario:
`$r->setUserResolver(fn () => User::factory()->make(['id' => 7]))`. `sha1(ip)` = `sha1('10.0.0.1')`. `decaySeconds`
de `Limit::perMinute(n)` = 60; de `Limit::perMinutes(5, 3)` = 300. Cada limitador devuelve un solo `Limit`.

| Nombre (origen) | Con usuario (id 7): maxAttempts / decaySeconds / key | Sin usuario (IP 10.0.0.1): maxAttempts / decaySeconds / key |
|---|---|---|
| `api-inventario` (`api.php:71`) | `Config::integer('inventario.api.limite_por_minuto')` / 60 / `'api-inventario:7'` | 30 / 60 / `'api-inventario:ip:'.sha1('10.0.0.1')` |
| `api-inventario-escritura` (`api.php:81`) | `Config::integer('inventario.api.limite_escritura_por_minuto')` / 60 / `'api-inventario-escritura:7'` | 5 / 60 / `'api-inventario-escritura:ip:'.sha1('10.0.0.1')` |
| `api-salud` (`api.php:91`) | — (solo mira la IP; una sola fila) | `Config::integer('inventario.api.limite_salud_por_minuto')` / 60 / `'api-salud:'.sha1('10.0.0.1')` |
| `ocr-activos` (`api.php:98`) | 30 / 60 / `'ocr-activos:7'` | 5 / 60 / `'ocr-activos:ip:'.sha1('10.0.0.1')` |
| `consola` (`consola.php:148`) | 120 / 60 / `'consola:7'` | 30 / 60 / `'consola:invitado:'.sha1('10.0.0.1')` |
| `terreno` (`terreno.php:96`) | 120 / 60 / `'terreno:7'` | 30 / 60 / `'terreno:invitado:'.sha1('10.0.0.1')` |
| `terreno-maestro` (`terreno.php:120`) | 10 / 60 / `'terreno-maestro:7'` | 3 / 60 / `'terreno-maestro:ip:'.sha1('10.0.0.1')` |
| `terreno-escritura` (`terreno.php:150`) | 20 / 60 / `'terreno-escritura:7'` | 5 / 60 / `'terreno-escritura:ip:'.sha1('10.0.0.1')` |
| `terreno-mfa-envio` (`terreno.php:187`) | 3 / 300 / `'terreno-mfa:7'` | 3 / 300 / `'terreno-mfa:ip:'.sha1('10.0.0.1')` |
| `qr-legado` (`web.php:89`) | — (solo mira la IP; una sola fila) | `Config::integer('inventario.api.limite_qr_legado_por_minuto')` / 60 / `'qr-legado:'.sha1('10.0.0.1')` |
| `broadcasting-auth` (`AppServiceProvider.php:317`) | `(int) config('broadcasting.limite_auth_por_minuto', 30)` / 60 / `'broadcasting-auth:7'` | `(int) config('broadcasting.limite_auth_por_minuto', 30)` / 60 / `'broadcasting-auth:ip:'.sha1('10.0.0.1')` |

Notas: la clave de `terreno-mfa-envio` NO lleva el sufijo `-envio`. `broadcasting-auth` no lee con `Config::integer`
sino con `(int) config(..., 30)`. Cómo se afirma cada tope configurable lo fija «Centinelas» (Tarea 1): contra el
centinela escrito a mano; las dos filas de `broadcasting-auth` afirman `maxAttempts` con `toBe(1205)`.

## Tarea 1: caracterizar los once limitadores (antes de mover nada)
`tests/Unit/LimitadoresConRutasCacheadasTest.php`, con `uses(Tests\TestCase::class)` y SIN ningún trait de base de
datos. Primera parte, **caracterización**: un dataset con las filas de la tabla de arriba (dos por limitador, una para
`api-salud` y `qr-legado`: 20 filas). Pest arma los datasets al cargar el archivo, antes de `setUp()`, así que cada
fila lleva SOLO 5 escalares: `(nombre, userId, maxAttemptsEsperado, decaySeconds, keyEsperada)`. `userId` es `7` o
`null` (rama sin usuario); `maxAttemptsEsperado` es el centinela (1201..1205) en las filas configurables y el literal
de la tabla en las fijas; `keyEsperada` lleva `sha1('10.0.0.1')` ya calculado (`sha1()` es PHP puro, no necesita
la app). Prohibido poner `Config::integer(...)`,
`config(...)` o `User::factory()->make(...)` en el dataset: se evalúan dentro del `it`.
- **Centinelas.** Los valores reales de config chocan entre sí y con los literales (30 en
  `config/inventario.php:152,154`, `config/broadcasting.php:47`, `routes/api.php:78,102`): leer la clave equivocada o
  escribir un 30 a mano pasaría. Por eso, en TODAS las filas (también las de tope literal), el `it` fija antes de
  llamar al limitador, con un solo `config([...])`, las cinco claves que leen los limitadores (revisados los 11 cuerpos:
  son las únicas; `inventario.telemetria.*` no la lee ninguno), cada una con su centinela único:
  - `inventario.api.limite_por_minuto` → 1201 (la lee `api-inventario`, rama con usuario);
  - `inventario.api.limite_escritura_por_minuto` → 1202 (`api-inventario-escritura`, con usuario);
  - `inventario.api.limite_salud_por_minuto` → 1203 (`api-salud`);
  - `inventario.api.limite_qr_legado_por_minuto` → 1204 (`qr-legado`);
  - `broadcasting.limite_auth_por_minuto` → 1205 (`broadcasting-auth`, ambas ramas).
  Claves fijadas por fila: las cinco en las 20 filas (mismo arreglo, centralizado en un `beforeEach`). Las filas con
  tope configurable afirman `maxAttempts` contra su centinela escrito a mano (`toBe(1202)`), no contra
  `Config::integer($clave)`. Las filas con tope literal (`api-inventario` y `api-inventario-escritura` sin usuario,
  `ocr-activos`, `consola`, `terreno`, `terreno-maestro`, `terreno-escritura`, `terreno-mfa-envio`) afirman el literal
  de la tabla: si alguien cambia ese cuerpo para leer cualquiera de las cinco claves, el test da el centinela y falla.
  El dataset no lleva clave de config: el `beforeEach` fija las cinco para todas las filas. Para cada fila se construye la petición como dice la tabla, se llama
`RateLimiter::limiter($nombre)($r)` y se afirma `maxAttempts`, `decaySeconds` y `key` exactos del `Limit` devuelto.
- Los valores esperados son los de la tabla; si el cuerpo real difiere de la tabla, detenerse y reportar (no adaptar).
- Esta parte debe quedar **VERDE con el código actual** (las rutas no están cacheadas en el test): es la red que
  asegura que mover no cambió ningún valor.

Commit propio de esta tarea.

Verificación de la Tarea 1 (solo en verde; no lleva `--rojo` porque caracteriza lo existente):
`bash -c 'set -e; ./vendor/bin/pest tests/Unit/LimitadoresConRutasCacheadasTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test tests/Unit/LimitadoresConRutasCacheadasTest.php'`

## Tarea 2: registrarlos en el arranque
Agregar al mismo archivo de test (y ver rojo antes de mover):
- **Con rutas cacheadas de verdad, en un proceso aparte.** `$cache = sys_get_temp_dir().'/rutas-'.bin2hex(random_bytes(6)).'.php'`;
  `$env = ['APP_ROUTES_CACHE' => $cache, 'APP_ENV' => 'testing', 'DB_CONNECTION' => 'sqlite', 'DB_DATABASE' => ':memory:']`;
  `$env` es el del paso 1 y del arranque de consola; el arranque HTTP usa
  `$envHttp = $env + ['APP_RUNNING_IN_CONSOLE' => 'false']` (`runningInConsole()` lee esa
  variable antes de mirar `PHP_SAPI`: `vendor/laravel/framework/src/Illuminate/Foundation/Application.php:808-815`;
  sin ella, con `php -r` vale `true` en los dos procesos). Si con esa variable el arranque HTTP falla por otra causa,
  detenerse y reportar.
  (el subproceso no pasa por la salvaguarda de `tests/bootstrap.php:22-27`: así una consulta accidental al arrancar
  nunca toca una base real).
  1. `Process::path(base_path())->env($env)->timeout(120)->run([PHP_BINARY, '-d', 'display_errors=stderr', 'artisan', 'route:cache'])` → `successful()` (mensaje del
     `expect` con `errorOutput()`), y `file_exists($cache)`.
  2. Dos arranques separados, cada uno en su propio proceso, con la misma caché:
     `Process::path(base_path())->env($envProceso)->timeout(120)->run([PHP_BINARY, '-d', 'display_errors=stderr', '-r', $script])`,
     con `$envProceso = $env` en el de consola y `$envProceso = $envHttp` en el HTTP.
     `$script` en nowdoc (`<<<'PHP'`) con un marcador
     `__KERNEL__` que el test reemplaza por `Illuminate\Contracts\Console\Kernel::class` en el primer proceso y por
     `Illuminate\Contracts\Http\Kernel::class` en el segundo (ambos contratos tienen `bootstrap()`:
     `Illuminate/Contracts/Http/Kernel.php:12`, `Foundation/Http/Kernel.php:183`). Ambos procesos llevan
     `APP_ENV=testing`, así que el subproceso NO detecta una guarda por entorno; la guarda alrededor de la llamada la
     detecta la prueba estructural 2. Un segundo marcador, `__PRE__`, se reemplaza en el proceso HTTP por
     `$app->instance('request', Illuminate\Http\Request::create('/', 'GET')); Illuminate\Support\Facades\Facade::clearResolvedInstance('request');`
     y por una cadena vacía en el de consola. No es un atajo: reproduce lo que hace `Kernel::handle()` antes de
     `bootstrap()` (`vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php:164-170`: registra la petición y
     limpia la fachada); en consola lo hace el bootstrapper `SetRequestForConsole` (`Foundation/Console/Kernel.php:134`).
     Sin ella, un proveedor que resuelva `request()` o `url` en `boot()` fallaría por una causa ajena al bug. Script:
     `error_reporting(E_ALL & ~E_DEPRECATED); require 'vendor/autoload.php'; $app = require 'bootstrap/app.php';
     __PRE__ $app->make(__KERNEL__)->bootstrap(); echo '@@JSON@@'.json_encode(['cacheadas' =>
     $app->routesAreCached(), 'faltan' => array_values(array_filter([<los 11 nombres>], fn ($n) =>
     Illuminate\Support\Facades\RateLimiter::limiter($n) === null)), 'faltan_en_rutas' => <ver abajo>]).'@@FIN@@';`
     El test extrae el JSON de `output()` con `preg_match('/@@JSON@@(.*?)@@FIN@@/s', ...)`; si no lo encuentra, falla
     con un mensaje que incluye `output()` y `errorOutput()` completos. Lo decodifica con
     `json_decode($m[1], true, 512, JSON_THROW_ON_ERROR)` y afirma `expect($salida)->toBeArray()` (mismo mensaje).
     `faltan_en_rutas`: recorrer `app('router')->getRoutes()` (las cacheadas) y, de cada ruta, tomar
     `$route->middleware()` (sin argumentos devuelve `(array) $this->action['middleware']`, solo lo declarado, y no
     resuelve controladores: `vendor/laravel/framework/src/Illuminate/Routing/Route.php:1079-1083`). NO usar
     `gatherMiddleware()` (`Route.php:1060-1071`): llama a `controllerMiddleware()`, que puede instanciar controladores
     (Livewire/Filament) y abrir base. Expandir los nombres de grupo con `app('router')->getMiddlewareGroups()`
     (`Router.php:1081`), de forma recursiva por si un grupo contiene otro. De la lista resultante, cada
     middleware: descartar lo que no sea string (`is_string`; un objeto o closure daría `TypeError` con
     `str_starts_with`), resolver el alias con `app('router')->getMiddleware()` (`Router.php:1046`; p. ej.
     `throttle:X` → `Illuminate\Routing\Middleware\ThrottleRequests:X`, separando alias y parámetros en el primer `:`),
     y tratar como limitador con nombre todo lo que, ya resuelto, empiece por
     `Illuminate\Routing\Middleware\ThrottleRequests:` o `Illuminate\Routing\Middleware\ThrottleRequestsWithRedis:`
     (cubre también la forma por clase que deja `ThrottleRequests::using(...)`). Tomar como nombre todo lo que sigue a
     ese prefijo hasta la primera `,` (así `filament:auth` queda entero), descartar los que empiezan con dígito (`throttle:30,1`), quitar duplicados y devolver, ordenados, los que
     dan `RateLimiter::limiter(X) === null`. Detecta un `throttle:<nombre>` sin limitador fuera de la lista de los once
     (archivo de rutas nuevo, `bootstrap/app.php`, errata). La lista de los once se mantiene. El script devuelve además
     `encontrados_en_rutas`: los nombres únicos y ordenados extraídos de las rutas cacheadas ANTES de filtrar por
     `RateLimiter::limiter(X) === null` (el suelo del barrido).
     Por qué el barrido solo vale en el arranque HTTP: los alias (`throttle` →
     `ThrottleRequests`, `vendor/laravel/framework/src/Illuminate/Foundation/Configuration/Middleware.php:875`) y los
     grupos de `bootstrap/app.php` llegan al router con `afterResolving(HttpKernel::class, …)`
     (`Foundation/Configuration/ApplicationBuilder.php:260`) y `syncMiddlewareToRouter()` en el constructor del kernel
     HTTP (`Foundation/Http/Kernel.php:128`). En el arranque de consola el kernel HTTP no se resuelve: `throttle:X` no
     se resuelve a `ThrottleRequests:X`, ningún middleware coincide y `faltan_en_rutas` saldría `[]` por vacío (falso
     verde).
  3. Afirmaciones, en este orden (mensaje con `errorOutput()` y el nombre del kernel; `toBe`, para que el fallo
     imprima la lista):
     - Consola: `successful()`, `cacheadas === true` y `expect($salida['faltan'])->toBe([])`. NO se afirma
       `faltan_en_rutas` aquí.
     - HTTP: `successful()`, `cacheadas === true`, `expect($salida['faltan'])->toBe([])`,
       `expect(array_values(array_diff($losOnce, $salida['encontrados_en_rutas'])))->toBe([])` (el barrido encontró los
       11: todos cuelgan de rutas de `routes/` o de `/broadcasting/auth`, `bootstrap/app.php:58-59`; si en verde falta
       alguno de los 11 en `encontrados_en_rutas`, detenerse y reportar, sin quitarlo de `$losOnce`) y
       `expect($salida['faltan_en_rutas'])->toBe([])`.
     Verde esperado: `faltan === []` en los dos arranques; en el HTTP, además, los 11 en `encontrados_en_rutas` y
     `faltan_en_rutas === []` (los 14 nombres del Diagnóstico tienen limitador). Si en verde `faltan_en_rutas` no da `[]`, detenerse y reportar la lista; prohibido
     ampliar la lista de los once o excluir nombres. Si trae un nombre de un paquete de `vendor/`, detenerse y
     reportar sin tocar el paquete.
  4. `@unlink($cache)` en `finally`.
  El subproceso no abre conexión a base.
  **Criterio del rojo (solo para este `it`, el (a)):** el rojo válido es SOLAMENTE el de la afirmación 3 final: `successful()` verdadero,
  `cacheadas === true` y `faltan` igual a los 10 nombres de `routes/` (todos menos `broadcasting-auth`), en el primer
  arranque que se afirme (consola). La salida de
  `verificar.sh --rojo` debe mostrar esa lista (como falla primero `faltan`, la de `faltan_en_rutas` no se ve en rojo). Si `route:cache` o el script fallan con otro error (`successful()`
  falso, o `cacheadas` falso), es un fallo de entorno: detenerse y reportar la salida de error. Prohibido `skip`,
  `markTestSkipped` o `try/catch` que lo oculte.
- **Estructura:**
  1. Recorrer `base_path('routes')` de forma recursiva (`RecursiveDirectoryIterator`) y afirmar que ningún `.php`
     contiene `RateLimiter::for`, ni ninguna de las frases distintivas (búsqueda con `str_contains`, que distingue
     mayúsculas, sobre el texto literal de `file_get_contents`, sin normalizar ni quitar acentos) de los bloques movidos: «El limitador de la»,
     «El limitador del maestro», «El tope de ESCRITURA», «El tope de ENVÍO», «El OCR tiene su propio tope». Así un
     bloque copiado al provider y dejado también en `routes/` da rojo.
  2. Con `new ReflectionMethod(AppServiceProvider::class, 'registrarLimitadores')`: existe, `isPrivate()`, y su tipo
     de retorno es `void`. Con `new ReflectionMethod(AppServiceProvider::class, 'boot')`, leer las líneas
     `getStartLine()`..`getEndLine()` de `getFileName()`, tokenizarlas con `token_get_all('<?php '.$codigo)`, descartar
     los `T_WHITESPACE`, `T_COMMENT` y `T_DOC_COMMENT`, normalizar cada token restante a texto con
     `is_array($t) ? $t[1] : $t`, y afirmar que la lista contiene, seguidos, `'$this'`, `'->'`, `'registrarLimitadores'`,
     `'('`, `')'`, `';'`. Un
     `// $this->registrarLimitadores()` comentado NO debe bastar.
     Además, recorrer los tokens filtrados ANTES de normalizar (para no perder el id de token) contando la profundidad
     de llaves: suma 1 si `$t === '{'` o si `is_array($t) && in_array($t[0], [T_CURLY_OPEN, T_DOLLAR_OPEN_CURLY_BRACES], true)`;
     resta 1 si `$t === '}'`; empieza en 0 antes de la `{` de `boot()`. La secuencia se compara sobre el texto de cada
     token, `is_array($t) ? $t[1] : $t`. Al llegar a la
     secuencia `$this`,`->`,`registrarLimitadores`,`(`,`)`,`;`, la profundidad debe ser exactamente `1` (el cuerpo del
     método), y el token significativo anterior a `$this` debe ser `;` o `}`. Así un `if`, una closure o un
     `booted()` alrededor de la llamada dan rojo.
  (No se usa como criterio que el provider contenga `RateLimiter::for('<nombre>'`: ya se cumple hoy con
  `broadcasting-auth` y lo satisface un comentario.)

La Tarea 2 agrega exactamente tres `it`: (a) subproceso con rutas cacheadas; (b) `routes/` sin limitadores ni frases
movidas (Estructura 1); (c) `registrarLimitadores` privado, `void` y llamado en `boot()` a profundidad 1 (Estructura 2).
Con el código actual los tres deben estar ROJOS. En (a) se exige el motivo del «Criterio del rojo». En (b) y (c),
cualquier fallo de aserción, o la `ReflectionException` de `registrarLimitadores` inexistente, es un rojo válido.
Recién entonces:
1. Crear en `AppServiceProvider` un método privado `registrarLimitadores(): void`, declarado después de
   `fijarPoliticaDeContrasenas()` (`:389`). En `boot()`, `$this->registrarLimitadores();` va exactamente donde hoy está
   el bloque de `broadcasting-auth` (`AppServiceProvider.php:307-322`), fuera de cualquier `if`. El método lleva los 11
   limitadores (los 10 movidos + `broadcasting-auth`, que se traslada al mismo método), en este orden: primero
   `broadcasting-auth`; después los de `routes/api.php` (`api-inventario`, `api-inventario-escritura`, `api-salud`,
   `ocr-activos`), `routes/consola.php` (`consola`), `routes/terreno.php` (`terreno`, `terreno-maestro`,
   `terreno-escritura`, `terreno-mfa-envio`) y `routes/web.php` (`qr-legado`), en el orden en que aparecen hoy en cada
   archivo. Como PHPDoc del método (regla de
   Boost «Prefer PHPDoc blocks»): «Aquí y no en routes/*.php: el despliegue corre `route:cache`, y con la caché esos
   archivos no se ejecutan; el limitador no existiría y la ruta daría 500 (incidente del 6-dic).» Agregar `use Illuminate\Support\Facades\Config;` y
   `use App\Models\User;` si faltan.
2. Quitar de `routes/*.php` lo indicado en las Reglas y el Diagnóstico (los bloques se mueven, no se copian; estado
   final fijado en el Diagnóstico).
3. Antes de editar, `./vendor/bin/pint --test routes/api.php routes/consola.php routes/terreno.php routes/web.php
   app/Providers/AppServiceProvider.php` sobre los originales; si falla, detenerse y reportarlo en vez de formatear.
   Después, correr `./vendor/bin/pint app/Providers/AppServiceProvider.php routes/api.php routes/consola.php routes/terreno.php routes/web.php tests/Unit/LimitadoresConRutasCacheadasTest.php` antes de verificar.
4. Al cerrar la tarea, `git diff --stat` y `git diff` de `app/Providers/AppServiceProvider.php routes/api.php
   routes/consola.php routes/terreno.php routes/web.php` solo deben mostrar los rangos del plan: los `use` de la lista,
   los rangos borrados del Diagnóstico, las referencias colgantes y, en el provider, el bloque `:307-322` reemplazado
   por la llamada, el método nuevo y sus `use`. Cualquier otra línea tocada se revierte antes del commit.
5. Commit propio de esta tarea: `git add -- tests/Unit/LimitadoresConRutasCacheadasTest.php` solo si no está en
   seguimiento (ya se commiteó en la Tarea 1), luego `commit --only` de las 6 rutas (provider, 4 archivos de rutas y el
   test Unit).

**Decisión: no hay test Feature nuevo** (se descarta `tests/Feature/LimitadoresEnPeticionRealTest.php`). No detecta el
bug, porque la suite no cachea rutas, y duplica lo que ya cubren `tests/Feature/Terreno/*` y
`ConsolaLimitaPeticionesTest`, que siguen como regresión en la verificación final del arquitecto. Prohibido crearlo.

Verificación de la Tarea 2 (primero `--rojo`, después en verde):
`bash -c 'set -e; ./vendor/bin/pest tests/Unit/LimitadoresConRutasCacheadasTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app/Providers/AppServiceProvider.php routes/api.php routes/consola.php routes/terreno.php routes/web.php tests/Unit/LimitadoresConRutasCacheadasTest.php; for f in routes/api.php routes/consola.php routes/terreno.php routes/web.php; do php -l $f; done; ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Providers; test ! -e bootstrap/cache/routes-v7.php'`

## Verificación final
- `bash $S/verificar.sh limitadores-rutas-cacheadas final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh limitadores-rutas-cacheadas final 'universal-pattern-detector --with-semgrep .'`.
- El arquitecto (no el constructor), con el stack local arriba:
  `bash $S/verificar.sh limitadores-rutas-cacheadas final 'tools/dev/test-aislado.sh limitadores tests/Feature/Terreno tests/Feature/Consola/ConsolaLimitaPeticionesTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Unit/LimitadoresConRutasCacheadasTest.php --fail-on-skipped --fail-on-incomplete'`.
- El arquitecto (no el constructor) registra la regla en `.ai/rules/`, como manda la sección «Project Rules» del
  `CLAUDE.md` del repo (`:159`: «Record durable rules with `record-rule` … Pass a `glob` …, a short `title`, and a
  few-line `note`. Always use `record-rule`, never your native memory»). `record-rule` es la tool del MCP de Boost
  (`.ai/rules/reglas-y-boost.md:47`), con: `glob` = `{routes/**,app/Providers/**}` (si `record-rule` no acepta llaves, registrarla dos veces con el
  mismo texto: `routes/**` y `app/Providers/**`), `title` = «RateLimiter::for solo en
  AppServiceProvider::registrarLimitadores», `note` = «El despliegue corre `route:cache`; con la caché, routes/*.php no
  se ejecuta al arrancar y un limitador declarado ahí no existe (500 en /terreno, 6-dic). Van en
  AppServiceProvider::registrarLimitadores(), fuera de cualquier `if` de entorno. Vigilado por
  LimitadoresConRutasCacheadasTest.» Commit propio del arquitecto con `.ai/rules/` (y `index.md` si `record-rule` lo toca).
- El arquitecto: push, PR a develop, `ci-github.sh` (suite completa en GitHub), merge, release a main (autorizada por
  César) y verificación en el VPS tras el despliegue:
  - `$COMPOSE exec -T --user www-data app php artisan tinker --execute '…'` (con `--user www-data`, como
    `desplegar.yml:810-823`; como root deja `storage/` y logs con dueño root y Octane falla después): `app()->routesAreCached()` es `true` y
    `RateLimiter::limiter()` no es null para los 11 nombres;
  - `GET /api/v1/health` → código distinto de 500 y JSON con la clave `ok` (con el bug daba 500: no exige sesión y pasa
    por `throttle:api-salud`). El 200 solo se exige si las cuatro sondas (`db`, `redis`, `cola`, `ocr`) están sanas (con el OCR caído responde 503);
  - `GET /legacy/qr?id=MUNG-000001` → 302 exacto con `Location` `/terreno/activos/MUNG-000001`
    (`QrLegadoController.php:30`);
  - `/up` → 200 e imagen del merge.

## Fuera de alcance
- Quitar `route:cache` del despliegue: se mantiene (rendimiento).
- El enlace del panel a terreno (`panel-acceso-terreno`): va después.
- Propagar a `hefesto-scaffold`: su preset (consola/terreno/api) sigue declarando los limitadores en `routes/` por la
  regla «autocontenido» (el aplicador no toca los proveedores), así que cada sistema generado que cachee rutas
  reproduce este bug. Corresponde propagar el cambio allá, en un slug propio de ese repo; no se toca desde este plan.
- El despliegue no detecta este 500: el chequeo de salud (`/up`, `esperar_salud` en `desplegar.yml`) no pasa por ningún
  `throttle:`. Nota para un PR siguiente: agregar a `esperar_salud` un `GET /api/v1/health` que exija una respuesta
  distinta de 500.

PLAN_LISTO
