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
- Los párrafos que justificaban dejarlos en las rutas son hoy FALSOS («este scaffold no cachea rutas»). Rangos exactos
  a borrar (no pasan al provider):
  - `routes/terreno.php:89-94` (y la línea `|` 88 que los separa del párrafo anterior);
  - `routes/consola.php:136-145` SOLAMENTE. La `:147` «Vigilado por «ConsolaLimitaPeticionesTest».» documenta el
    limitador y NO es la justificación falsa: se mueve con el limitador al provider. No dejar dos líneas `|` seguidas;
  - `routes/api.php:68-69` SOLAMENTE (y la línea `|` 67, para que no quede una línea vacía antes de `*/`).
- Referencias que quedarían colgando (verificadas con grep; números del archivo actual, antes de editar; el
  constructor las localiza por el texto, no por el número). Texto de reemplazo literal:

  | Archivo:línea | Texto actual | Texto nuevo |
  |---|---|---|
  | `routes/terreno.php:52` | `\| - «throttle:terreno» le pone techo a las peticiones. Ver el limitador de abajo.` | `\| - «throttle:terreno» le pone techo a las peticiones. Ver `AppServiceProvider::registrarLimitadores()`.` |
  | `routes/consola.php:50` | `\| - «throttle:consola» le pone techo a las peticiones. Ver el limitador de abajo.` | `\| - «throttle:consola» le pone techo a las peticiones. Ver `AppServiceProvider::registrarLimitadores()`.` |
  | `routes/terreno.php:241-242` | `// código, se puede usar para recorrer el padrón. Ver el limitador` / `// de arriba.` | `// código, se puede usar para recorrer el padrón. Ver` / `// `AppServiceProvider::registrarLimitadores()`.` |
  | `routes/terreno.php:252` | `// aparte. Ver el limitador de arriba.` | `// aparte. Ver `AppServiceProvider::registrarLimitadores()`.` |
  | `routes/terreno.php:275` | `// padrón sin que nada lo frene. Ver el limitador de arriba.` | `// padrón sin que nada lo frene. Ver `AppServiceProvider::registrarLimitadores()`.` |
  | `routes/terreno.php:331-332` | `\| una pantalla podía inundar el buzón de una persona. Ver el` / `\| limitador de arriba.` | `\| una pantalla podía inundar el buzón de una persona. Ver` / `\| `AppServiceProvider::registrarLimitadores()`.` |

  Se conserva la sangría de cada línea. Al terminar, `grep -rn 'limitador de \(arriba\|abajo\)' routes` no devuelve nada.
- En la suite las rutas no están cacheadas, así que ningún test vio el problema.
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
    los párrafos falsos en los rangos exactos del Diagnóstico, aplicar la tabla de referencias colgantes y ajustar los
    `use` según la lista de abajo. Nada más.
  - `tests/Unit/LimitadoresConRutasCacheadasTest.php` (nuevo, sin base de datos)
  - `tests/Feature/LimitadoresEnPeticionRealTest.php` (nuevo, con base de datos; lo corre el arquitecto)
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
  mismas lecturas de `Config::integer(...)` / `config(...)`, mismo orden de ramas. Se mueven con ellos solo los párrafos
  que explican el tope y la llave (incluida la línea «Vigilado por…» de consola); los que dicen «se define acá y no en
  AppServiceProvider» o «no se cachean rutas» se borran.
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
sino con `(int) config(..., 30)`; el test compara contra esa misma expresión. Los topes configurables se comparan
contra la llamada exacta de la tabla, nunca contra un número.

## Tarea 1: caracterizar los once limitadores (antes de mover nada)
`tests/Unit/LimitadoresConRutasCacheadasTest.php`, con `uses(Tests\TestCase::class)` y SIN ningún trait de base de
datos. Primera parte, **caracterización**: un dataset con las filas de la tabla de arriba (dos por limitador, una para
`api-salud` y `qr-legado`: 20 filas). Para cada una se construye la petición como dice la tabla, se llama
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
  `$env = ['APP_ROUTES_CACHE' => $cache, 'APP_ENV' => 'testing']`.
  1. `Process::path(base_path())->env($env)->run([PHP_BINARY, 'artisan', 'route:cache'])` → `successful()` (mensaje del
     `expect` con `errorOutput()`), y `file_exists($cache)`.
  2. `Process::path(base_path())->env($env)->run([PHP_BINARY, '-r', $script])`, con `$script` en nowdoc (`<<<'PHP'`):
     `require 'vendor/autoload.php'; $app = require 'bootstrap/app.php';
     $app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap(); echo json_encode(['cacheadas' =>
     $app->routesAreCached(), 'faltan' => array_values(array_filter([<los 11 nombres>], fn ($n) =>
     Illuminate\Support\Facades\RateLimiter::limiter($n) === null))]);`
  3. En este orden: `successful()` (mensaje con `errorOutput()`), `cacheadas === true`, y por último
     `expect($salida['faltan'])->toBe([])` (con `toBe`, para que el fallo imprima la lista).
  4. `@unlink($cache)` en `finally`.
  El subproceso no abre conexión a base.
  **Criterio del rojo:** el rojo válido es SOLAMENTE el de la afirmación 3 final: `successful()` verdadero,
  `cacheadas === true` y `faltan` igual a los 10 nombres de `routes/` (todos menos `broadcasting-auth`). La salida de
  `verificar.sh --rojo` debe mostrar esa lista. Si `route:cache` o el script fallan con otro error (`successful()`
  falso, o `cacheadas` falso), es un fallo de entorno: detenerse y reportar la salida de error. Prohibido `skip`,
  `markTestSkipped` o `try/catch` que lo oculte.
- **Estructura:**
  1. Recorrer `base_path('routes')` de forma recursiva (`RecursiveDirectoryIterator`) y afirmar que ningún `.php`
     contiene `RateLimiter::for`.
  2. Con `new ReflectionMethod(AppServiceProvider::class, 'registrarLimitadores')`: existe, `isPrivate()`, y su tipo
     de retorno es `void`. Con `new ReflectionMethod(AppServiceProvider::class, 'boot')`, leer las líneas
     `getStartLine()`..`getEndLine()` de `getFileName()` y afirmar que contienen `$this->registrarLimitadores()`.
  (No se usa como criterio que el provider contenga `RateLimiter::for('<nombre>'`: ya se cumple hoy con
  `broadcasting-auth` y lo satisface un comentario.)

Con el código actual estos casos deben estar ROJOS (el del subproceso con `faltan` = los 10 nombres; el estructural
porque `routes/` contiene `RateLimiter::for` y `registrarLimitadores` no existe). Recién entonces:
1. Crear en `AppServiceProvider` un método privado `registrarLimitadores(): void`, llamado desde `boot()`, con los 11
   limitadores (los 10 movidos + `broadcasting-auth`, que se traslada al mismo método). Encima, el comentario: «Aquí y
   no en routes/*.php: el despliegue corre `route:cache`, y con la caché esos archivos no se ejecutan; el limitador no
   existiría y la ruta daría 500 (incidente del 6-dic).» Agregar `use Illuminate\Support\Facades\Config;` y
   `use App\Models\User;` si faltan.
2. Quitar de `routes/*.php` lo indicado en las Reglas y el Diagnóstico.

Test aparte `tests/Feature/LimitadoresEnPeticionRealTest.php` (regresión, con base; lo corre el arquitecto, no prueba
el incidente porque la suite no cachea rutas): `uses(LazilyRefreshDatabase::class)`. Un solo camino para el usuario:
`$this->seed(RolesSeeder::class); $usuario = EscenarioDeAuditoria::usuario(Roles::AUDITOR_TERRENO);`
(`tests/Support/Inventario/EscenarioDeAuditoria.php:45`; `Roles` en `app/Support/Roles.php:33`). Usar `$this->seed(...)`,
no un `seed(...)` suelto. NO usar `conLosRoles` (es una función global de `tests/Feature/Terreno/AmbitoDeterministaTest.php:47`,
depende del orden de carga) ni volver a declararla. Luego `conSegundoFactorSuperado()` (`tests/Pest.php:69`), `actingAs`
y `get(route('terreno.escaner'))->assertOk()`.
Salud: `Http::fake(['*' => Http::response('', 200)])` antes de la petición (la sonda llama por HTTP al OCR,
`SaludController.php:46`); `$respuesta = $this->getJson(route('api.v1.health'))`;
`expect($respuesta->status())->toBeIn([200, 503])` (503 si alguna sonda, p. ej. Redis, falla:
`SaludController.php:34,50`) y `$respuesta->assertJsonStructure(['ok', 'db', 'redis', 'cola', 'ocr'])`.

Verificación de la Tarea 2 (primero `--rojo`, después en verde):
`bash -c 'set -e; ./vendor/bin/pest tests/Unit/LimitadoresConRutasCacheadasTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app/Providers/AppServiceProvider.php routes/api.php routes/consola.php routes/terreno.php routes/web.php tests/Unit/LimitadoresConRutasCacheadasTest.php tests/Feature/LimitadoresEnPeticionRealTest.php; for f in routes/api.php routes/consola.php routes/terreno.php routes/web.php; do php -l $f; done; ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Providers; test ! -e bootstrap/cache/routes-v7.php'`

## Verificación final
- `bash $S/verificar.sh limitadores-rutas-cacheadas final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh limitadores-rutas-cacheadas final 'universal-pattern-detector --with-semgrep .'`.
- El arquitecto (no el constructor), con el stack local arriba:
  `bash $S/verificar.sh limitadores-rutas-cacheadas final 'tools/dev/test-aislado.sh limitadores tests/Feature/LimitadoresEnPeticionRealTest.php tests/Feature/Terreno tests/Feature/Consola/ConsolaLimitaPeticionesTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Unit/LimitadoresConRutasCacheadasTest.php --fail-on-skipped --fail-on-incomplete'`.
- El arquitecto (no el constructor) registra la regla en `.ai/rules/`, como manda la sección «Project Rules» del
  `CLAUDE.md` del repo (`:159`: «Record durable rules with `record-rule` … Pass a `glob` …, a short `title`, and a
  few-line `note`. Always use `record-rule`, never your native memory»). `record-rule` es la tool del MCP de Boost
  (`.ai/rules/reglas-y-boost.md:47`), con: `glob` = `routes/**`, `title` = «RateLimiter::for solo en
  AppServiceProvider::registrarLimitadores», `note` = «El despliegue corre `route:cache`; con la caché, routes/*.php no
  se ejecuta al arrancar y un limitador declarado ahí no existe (500 en /terreno, 6-dic). Vigilado por
  LimitadoresConRutasCacheadasTest.» Commit propio del arquitecto con `.ai/rules/` (y `index.md` si `record-rule` lo toca).
- El arquitecto: push, PR a develop, `ci-github.sh` (suite completa en GitHub), merge, release a main (autorizada por
  César) y verificación en el VPS tras el despliegue:
  - `php artisan tinker --execute` dentro del contenedor: `app()->routesAreCached()` es `true` y
    `RateLimiter::limiter()` no es null para los 11 nombres;
  - `GET /api/v1/health` → código distinto de 500 y JSON con la clave `ok` (con el bug daba 500: no exige sesión y pasa
    por `throttle:api-salud`). El 200 solo se exige si las cinco sondas están sanas (con el OCR caído responde 503);
  - `GET /legacy/qr?id=MUNG-000001` → distinto de 500;
  - `/up` → 200 e imagen del merge.

## Fuera de alcance
- Quitar `route:cache` del despliegue: se mantiene (rendimiento).
- El enlace del panel a terreno (`panel-acceso-terreno`): va después.
- Propagar a `hefesto-scaffold`: su preset (consola/terreno/api) sigue declarando los limitadores en `routes/` por la
  regla «autocontenido» (el aplicador no toca los proveedores), así que cada sistema generado que cachee rutas
  reproduce este bug. Corresponde propagar el cambio allá, en un slug propio de ese repo; no se toca desde este plan.

PLAN_LISTO
