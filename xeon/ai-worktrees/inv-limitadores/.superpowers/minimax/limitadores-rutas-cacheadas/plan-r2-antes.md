# limitadores-rutas-cacheadas: los limitadores no pueden vivir en routes/*.php

## Diagnóstico
Incidente en producción (6-dic): tras el despliegue, `/terreno` responde 500 con «Rate limiter [...terreno] is not
defined». Cerebro lo destrabó a mano con `route:clear` + `octane:reload`; vuelve en cada despliegue.
- El despliegue cachea las rutas: `.github/workflows/desplegar.yml:811` y `docker/docker-entrypoint.prod.sh:80` corren
  `php artisan route:cache`. Con la caché, Laravel NO ejecuta `routes/*.php` al arrancar: todo lo que esos archivos
  hacen además de declarar rutas se pierde.
- Limitadores declarados hoy en archivos de rutas (los 10 se pierden con `route:cache`):
  - `routes/api.php:71` `api-inventario`, `:81` `api-inventario-escritura`, `:91` `api-salud`, `:98` `ocr-activos`;
  - `routes/consola.php:148` `consola`;
  - `routes/terreno.php:96` `terreno`, `:120` `terreno-maestro`, `:150` `terreno-escritura`, `:187` `terreno-mfa-envio`;
  - `routes/web.php:89` `qr-legado`.
  El único bien ubicado es `broadcasting-auth` (`app/Providers/AppServiceProvider.php:317`).
- Los comentarios que justificaban dejarlos en las rutas son hoy FALSOS («este scaffold no cachea rutas»):
  `routes/terreno.php:89-94`, `routes/consola.php:136-146`, `routes/api.php:68-69`. Hay además referencias que
  quedarían colgando: `routes/terreno.php:52` y `routes/consola.php:50` («Ver el limitador de abajo»),
  `routes/terreno.php:241-242`, `:250` y siguientes («Ver el limitador de arriba» o similares).
- En la suite las rutas no están cacheadas, así que ningún test vio el problema.
- En local no hay base de datos para el constructor (el `CLAUDE.md` del repo exige `tools/dev/test-aislado.sh`, que usa
  Docker). Por eso el test nuevo del constructor NO toca la base; las pruebas con base las corre el arquitecto.

## Datos de cliente: no
Solo se mueve configuración de límites; no se tocan datos.

## Patrones de diseño (Refactoring Guru)
**No**: es mover once declaraciones a un método; no hay estructura que modelar.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `app/Providers/AppServiceProvider.php`
  - `routes/api.php`, `routes/consola.php`, `routes/terreno.php`, `routes/web.php`: quitar los `RateLimiter::for`, borrar
    los párrafos falsos citados en el Diagnóstico, corregir las referencias colgantes para que remitan a
    `AppServiceProvider::registrarLimitadores()`, y quitar los `use` que queden sin uso. Nada más.
  - `tests/Unit/LimitadoresConRutasCacheadasTest.php` (nuevo, sin base de datos)
  - `tests/Feature/LimitadoresEnPeticionRealTest.php` (nuevo, con base de datos; lo corre el arquitecto)
- Prohibido: Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa,
  Playwright, push y `claude-arquitecto.sh`. Nunca editar `verificacion.txt` ni el plan. Nunca leer `.env`.
- Los cuerpos de los limitadores se mueven **idénticos**: mismos nombres, mismos `Limit`, mismas claves `by(...)`,
  mismas lecturas de `Config::integer(...)`, mismo orden de ramas. Se mueven con ellos solo los párrafos que explican
  el tope y la llave; los que dicen «se define acá y no en AppServiceProvider» o «no se cachean rutas» se borran.
- Ningún test existente se edita. Si el arquitecto encuentra uno rojo, se replanifica.
- Nunca dejar `bootstrap/cache/routes-v7.php` en el árbol.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks activos,
  sin atribución a ninguna IA.

## Tarea 1: caracterizar los once limitadores (antes de mover nada)
`tests/Unit/LimitadoresConRutasCacheadasTest.php`, con `uses(Tests\TestCase::class)` y SIN ningún trait de base de
datos. Primera parte, **caracterización**: un dataset con los 11 nombres. Para cada uno se construye la petición con
`Request::create('/x', 'GET', [], [], [], ['REMOTE_ADDR' => '10.0.0.1'])` y, para la variante con usuario,
`$r->setUserResolver(fn () => User::factory()->make(['id' => 7]))`. Se llama `RateLimiter::limiter($nombre)($r)` y se
afirma `maxAttempts`, `decaySeconds` y `key` exactos del `Limit` devuelto (si devuelve un arreglo de `Limit`, todos).
- Los valores esperados se escriben copiándolos de los cuerpos actuales en `routes/*.php` (líneas del Diagnóstico).
  Los topes configurables se comparan contra la misma `config(...)` que lee el cuerpo
  (p. ej. `config('inventario.api.limite_por_minuto')`), no contra un número.
- Ejemplos que deben quedar así: `terreno` con usuario → 120 / 60 / `terreno:7`; sin usuario → 30 / 60 /
  `terreno:invitado:`.sha1('10.0.0.1'). `terreno-mfa-envio` → `decaySeconds === 300`, `maxAttempts === 3`, llaves
  `terreno-mfa:7` y `terreno-mfa:ip:`.sha1('10.0.0.1').
- Los limitadores que solo miran la IP (`api-salud`, `qr-legado`) llevan una sola fila.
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
  3. `successful()` (mensaje con `errorOutput()`), `cacheadas === true` y `faltan === []`.
  4. `@unlink($cache)` en `finally`.
  El subproceso no abre conexión a base: si fallara por base, es un error de entorno, no el rojo esperado.
- **Estructura:** recorrer `base_path('routes')` de forma recursiva (`RecursiveDirectoryIterator`) y afirmar que ningún
  `.php` contiene `RateLimiter::for`. Contraejemplo: `app/Providers/AppServiceProvider.php` contiene
  `RateLimiter::for('<nombre>'` para cada uno de los 11.

Con el código actual estos dos casos deben estar ROJOS (`faltan` trae los 10 nombres de `routes/`). Recién entonces:
1. Crear en `AppServiceProvider` un método privado `registrarLimitadores(): void`, llamado desde `boot()`, con los 11
   limitadores (los 10 movidos + `broadcasting-auth`, que se traslada al mismo método). Encima, el comentario: «Aquí y
   no en routes/*.php: el despliegue corre `route:cache`, y con la caché esos archivos no se ejecutan; el limitador no
   existiría y la ruta daría 500 (incidente del 6-dic).» Agregar `use Illuminate\Support\Facades\Config;` si falta.
2. Quitar de `routes/*.php` lo indicado en las Reglas.

Test aparte `tests/Feature/LimitadoresEnPeticionRealTest.php` (regresión, con base; lo corre el arquitecto, no prueba
el incidente porque la suite no cachea rutas): `uses(LazilyRefreshDatabase::class)`; `seed(RolesSeeder::class)`;
usuario con `Roles::AUDITOR_TERRENO` (patrón de `tests/Feature/Terreno/AmbitoDeterministaTest.php`, helper
`conLosRoles` o `EscenarioDeAuditoria::usuario`); `conSegundoFactorSuperado()` (`tests/Pest.php:69`); `actingAs` y
`get(route('terreno.escaner'))->assertOk()`. Y `getJson(route('api.v1.health'))` → no 500.

Verificación de la Tarea 2 (primero `--rojo`, después en verde):
`bash -c 'set -e; ./vendor/bin/pest tests/Unit/LimitadoresConRutasCacheadasTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app/Providers/AppServiceProvider.php routes tests/Unit/LimitadoresConRutasCacheadasTest.php tests/Feature/LimitadoresEnPeticionRealTest.php; ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Providers; test ! -e bootstrap/cache/routes-v7.php'`

## Verificación final
- `bash $S/verificar.sh limitadores-rutas-cacheadas final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh limitadores-rutas-cacheadas final 'universal-pattern-detector --with-semgrep .'`.
- El arquitecto (no el constructor), con el stack local arriba:
  `bash $S/verificar.sh limitadores-rutas-cacheadas final 'tools/dev/test-aislado.sh limitadores tests/Feature/LimitadoresEnPeticionRealTest.php tests/Feature/Terreno tests/Feature/Consola/ConsolaLimitaPeticionesTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Unit/LimitadoresConRutasCacheadasTest.php --fail-on-skipped --fail-on-incomplete'`.
- El arquitecto: push, PR a develop, `ci-github.sh` (suite completa en GitHub), merge, release a main (autorizada por
  César) y verificación en el VPS tras el despliegue:
  - `php artisan tinker --execute` dentro del contenedor: `app()->routesAreCached()` es `true` y
    `RateLimiter::limiter()` no es null para los 11 nombres;
  - `GET /api/v1/health` → 200 (con el bug daba 500: no exige sesión y pasa por `throttle:api-salud`);
  - `GET /legacy/qr?id=MUNG-000001` → distinto de 500;
  - `/up` → 200 e imagen del merge.

## Fuera de alcance
- Quitar `route:cache` del despliegue: se mantiene (rendimiento).
- El enlace del panel a terreno (`panel-acceso-terreno`): va después.

PLAN_LISTO
