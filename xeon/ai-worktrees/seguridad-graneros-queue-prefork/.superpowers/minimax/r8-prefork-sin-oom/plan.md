# Plan: el test de integración de queue-prefork no debe dejar sin memoria la VM del CI

## Diagnóstico
- El job «Pint + Pest» del PR #374 murió dos veces con «The runner has received a shutdown signal». La consola serie del guest (`/var/lib/ci-xeon/logs/slot-1.20261128-013952.log` y `slot-1.20261128-023203.log`) muestra `Out of memory: Killed process … (php8.5)` justo antes: la VM de 6 GB sin swap se queda sin memoria y systemd detiene la unidad del runner.
- El pico lo pone `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php`: en `beforeEach` (líneas 103-115) lanza `php artisan horizon --environment=local`, y el entorno `local` de `config/horizon.php:503-529` arranca 6 supervisores (~20 procesos, ~1,4 GB RSS + 224 MB de opcache del template), mientras `.github/workflows/ci.yml:382-386` corre la suite con `--parallel` y 5 procesos.
- Secundario: en `afterEach` (líneas 118-143) los descendientes se calculan DESPUÉS de terminar a Horizon, cuando ya fueron adoptados por otro padre: la lista sale vacía.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: son tres ajustes de configuración y de un test; ningún patrón reduce complejidad aquí.

## Tarea 1 — entorno de Horizon mínimo para la prueba
En `config/horizon.php`, dentro de `'environments'`, agregar después de `'local'` el entorno `'prefork-prueba'` con UN solo supervisor:
```php
        // Solo para tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php: un supervisor y un
        // proceso. El entorno `local` levanta seis supervisores y dejaba sin memoria la VM del CI.
        'prefork-prueba' => [
            'supervisor-1' => [
                'queue' => ['default'],
                'minProcesses' => 1,
                'maxProcesses' => 1,
            ],
        ],
```
Antes de editar, busca tests que fijen la lista de entornos o supervisores de Horizon (grep de `environments` y `'local'` en `tests/` junto a horizon) y ajústalos solo si una lista cerrada lo exige, sin cambiar lo que fijan para production/local.
En el test de integración, cambiar `'--environment=local'` por `'--environment=prefork-prueba'` (línea 104).
Verificación: `flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-graneros-queue-prefork tests/Feature/QueuePrefork tests/Unit` → 0 failed (el test de integración debe pasar, no saltarse).

## Tarea 2 — afterEach: lista de pids antes de terminar y guardia de grupo
En `afterEach`, si Horizon corre y `$pid !== null`:
1. Calcular `$descendientes = descendientesDeQueuePrefork($pid)` ANTES de mandar SIGTERM.
2. Mandar SIGTERM a `$pid` y esperar hasta 40 s como hoy.
3. Solo mandar SIGKILL al grupo `-$pid` si `$pid > 1 && posix_getpgid($pid) === $pid && $pid !== posix_getpgrp()`.
4. Después, SIGKILL a cada pid de `$descendientes` (más los que `descendientesDeQueuePrefork($pid)` todavía devuelva) que siga vivo (`posix_kill($p, 0)`), siempre por pid concreto, nunca por patrón.
Mantener la aserción final (línea 157) de que Horizon terminó.
Verificación: la misma de la Tarea 1.

## Tarea 3 — CI: el test de integración fuera de la corrida paralela
En `.github/workflows/ci.yml`, paso «Pest» (línea ~382): agregar `--exclude-group=prefork` al comando con `--parallel`. Agregar justo después un paso nuevo:
```yaml
      # El test de integración de queue-prefork levanta Horizon real: fuera de la corrida en
      # paralelo, para no sumar su memoria al pico de los cinco procesos (OOM en la VM de 6 GB, 28-nov).
      - name: Pest (integración de queue-prefork, sin paralelo)
        run: php -d memory_limit=1G ./vendor/bin/pest --group=prefork
```
Agregar `tests/Unit/QueuePreforkFueraDelParaleloTest.php`, que lea `.github/workflows/ci.yml` como texto y fije: (a) la línea que tiene `pest --parallel` contiene `--exclude-group=prefork`; (b) existe una línea con `pest --group=prefork` que NO contiene `--parallel`.
Verificación: `flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-graneros-queue-prefork tests/Unit/QueuePreforkFueraDelParaleloTest.php` → verde; y `actionlint .github/workflows/ci.yml` si está instalado.

Commits por tarea con `git commit --only -- <rutas>`, mensajes en español con prefijo `fix(ci):` o `test:`. Al final `./vendor/bin/pint` sobre los PHP tocados.

## Fuera de alcance
El paquete en vendor, docker-compose, el CI del host (`~/Dev/scripts/ci-xeon`), cualquier otro test, el CHANGELOG.

PLAN_LISTO
