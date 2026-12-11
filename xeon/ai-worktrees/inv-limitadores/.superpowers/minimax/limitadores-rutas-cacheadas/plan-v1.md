# limitadores-rutas-cacheadas: los limitadores no pueden vivir en routes/*.php

## Diagnóstico
Incidente en producción (6-dic): tras el despliegue, `/terreno` responde 500 con «Rate limiter [...terreno] is not
defined». Cerebro lo destrabó a mano con `route:clear` + `octane:reload`, pero vuelve en cada despliegue.
- El despliegue cachea las rutas: `.github/workflows/desplegar.yml:811` y `docker/docker-entrypoint.prod.sh:80` corren
  `php artisan route:cache`. Con la caché, Laravel NO ejecuta `routes/*.php` al arrancar, así que todo lo que esos
  archivos hacen además de declarar rutas se pierde. El propio `routes/terreno.php:91` lo advierte.
- Limitadores declarados hoy fuera del arranque (todos se pierden con `route:cache`):
  - `routes/api.php:71` `api-inventario`, `:81` `api-inventario-escritura`, `:91` `api-salud`, `:98` `ocr-activos`;
  - `routes/consola.php:148` `consola`;
  - `routes/terreno.php:96` `terreno`, `:120` `terreno-maestro`, `:150` `terreno-escritura`, `:187` `terreno-mfa-envio`;
  - `routes/web.php:89` `qr-legado`.
- El único bien ubicado es `broadcasting-auth`, en `AppServiceProvider::boot()` (`app/Providers/AppServiceProvider.php:317`).
- Los tests no lo detectan porque en la suite las rutas no están cacheadas: los `routes/*.php` se ejecutan y los
  limitadores existen.

## Datos de cliente: no
Solo se mueve configuración de límites; no se tocan datos.

## Patrones de diseño (Refactoring Guru)
**No**: es mover diez declaraciones a otro archivo; no hay estructura que modelar.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `app/Providers/AppServiceProvider.php`
  - `app/Providers/LimitadoresServiceProvider.php` (nuevo, opcional; ver Tarea 1)
  - `bootstrap/providers.php` (solo si se crea el provider nuevo)
  - `routes/api.php`, `routes/consola.php`, `routes/terreno.php`, `routes/web.php` (solo quitar los `RateLimiter::for`,
    sus comentarios propios y los `use` que queden sin uso)
  - `tests/Feature/LimitadoresConRutasCacheadasTest.php` (nuevo)
- Prohibido: Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa,
  Playwright, push y `claude-arquitecto.sh`. Nunca editar `verificacion.txt` ni el plan. Nunca leer `.env`.
- Los cuerpos de los limitadores se mueven **idénticos** (mismos nombres, mismos `Limit`, mismas claves `by(...)`,
  mismo orden de ramas). Ningún valor cambia. Los comentarios explicativos se mueven con ellos.
- Ningún test existente se edita. Si alguno queda rojo, anotarlo en
  `.superpowers/minimax/limitadores-rutas-cacheadas/bloqueo.md` con comando y salida, y detenerse.
- Nunca dejar `bootstrap/cache/routes-v7.php` (ni ningún archivo de caché de rutas) en el árbol: el test escribe la
  caché en un temporal (ver abajo).
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks activos,
  sin atribución a ninguna IA.

## Tarea 1: los diez limitadores se registran en el arranque
Implementación:
1. Mover los diez `RateLimiter::for(...)` a un método privado `registrarLimitadores(): void` de
   `AppServiceProvider`, llamado desde `boot()` junto a `broadcasting-auth` (que también se mueve a ese método).
   Si con eso `AppServiceProvider` supera el límite de tamaño o de complejidad que algún test o PHPStan del repo
   imponga, usar en su lugar `App\Providers\LimitadoresServiceProvider` (registrado en `bootstrap/providers.php`) con
   el mismo método. En los dos casos, un comentario breve arriba del método: «Aquí y no en routes/*.php: con
   `route:cache` (el despliegue lo corre) esos archivos no se ejecutan y el limitador no existe → 500.»
2. Quitar de `routes/*.php` los `RateLimiter::for`, sus bloques de comentario propios y los `use` que queden sin uso
   (`Limit`, `RateLimiter`, `Request`, `User` solo si ya no se usan en ese archivo).

Test `tests/Feature/LimitadoresConRutasCacheadasTest.php`:
- **Con las rutas cacheadas de verdad, en un proceso aparte.** Con `Illuminate\Support\Facades\Process`, y
  `$cache = sys_get_temp_dir().'/rutas-'.bin2hex(random_bytes(6)).'.php'`:
  1. `Process::path(base_path())->env(['APP_ROUTES_CACHE' => $cache, 'APP_ENV' => 'testing'])->run(['php', 'artisan',
     'route:cache'])` → `successful()` y `file_exists($cache)`.
  2. Con el mismo `env`, `run(['php', '-r', $script])`, donde `$script` hace: `require 'vendor/autoload.php'; $app =
     require 'bootstrap/app.php'; $app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();` y luego
     imprime `json_encode(['cacheadas' => $app->routesAreCached(), 'faltan' => array_values(array_filter(<los 11
     nombres>, fn ($n) => Illuminate\Support\Facades\RateLimiter::limiter($n) === null))])`.
  3. Afirmar `successful()`, `cacheadas === true` y `faltan === []`.
  4. En un `finally` (o `afterEach`), `@unlink($cache)`.
  Los 11 nombres: los 10 del Diagnóstico más `broadcasting-auth`.
  Este test debe estar **ROJO antes del cambio** (`faltan` trae los 10 de `routes/*.php`) y verde después.
- **Los limitadores dan el mismo Limit que antes.** Para `terreno`, con un `Request::create('/terreno')` y
  `setUserResolver` de un `User::factory()->make(['id' => 7])`: `RateLimiter::limiter('terreno')($request)` es un
  `Limit` con `maxAttempts === 120` y `key === 'terreno:7'`. Sin usuario y con `REMOTE_ADDR` `10.0.0.1`:
  `maxAttempts === 30` y `key === 'terreno:invitado:'.sha1('10.0.0.1')`. Igual para `api-inventario` y `consola`,
  con los valores que tienen hoy en `routes/api.php:71-80` y `routes/consola.php:148-...` (copiarlos de ahí).
- **Estructura:** ningún archivo de `routes/` contiene `RateLimiter::for` (recorrer `glob(base_path('routes/*.php'))`).
- **Petición real:** un usuario con rol de inventario y segundo factor superado (patrón de
  `tests/Feature/IngresoDelAuditorDeTerrenoTest.php`) hace `GET /terreno` → `assertOk()` (no 500).

Verificación de la Tarea 1 (primero `--rojo`, después en verde):
`bash -c 'set -e; ./vendor/bin/pest tests/Feature/LimitadoresConRutasCacheadasTest.php tests/Feature/IngresoDelAuditorDeTerrenoTest.php tests/Feature/Terreno tests/Feature/Consola/ConsolaLimitaPeticionesTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app/Providers routes tests/Feature/LimitadoresConRutasCacheadasTest.php; ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Providers; test ! -e bootstrap/cache/routes-v7.php'`

## Verificación final
- `bash $S/verificar.sh limitadores-rutas-cacheadas final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh limitadores-rutas-cacheadas final 'universal-pattern-detector --with-semgrep .'`.
- El arquitecto: push, PR a develop, `ci-github.sh` sobre la cabeza (la suite completa corre en GitHub), merge, release
  a main y verificación en el VPS: imagen del merge, `/up` 200 y `/terreno` sin 500 tras el despliegue (que corre
  `route:cache`).

## Fuera de alcance
- Quitar `route:cache` del despliegue: se mantiene (es rendimiento); el arreglo es que nada dependa de ejecutar
  `routes/*.php`.
- El enlace del panel a terreno (`panel-acceso-terreno`): va después.

PLAN_LISTO
