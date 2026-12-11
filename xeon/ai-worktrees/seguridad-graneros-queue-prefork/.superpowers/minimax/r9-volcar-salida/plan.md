# Plan: volcar completa la salida de Horizon cuando falla el test de integración de queue-prefork

## Diagnóstico
- En el CI de #374 (HEAD 315e1e10) `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php:204` falla con «en 60 s no apareció el template…», pero Pest recorta los mensajes de las expectativas en su salida compacta («'en 60 s no apareció el templa…tfd]'»): la salida de Horizon concatenada al mensaje no llega al log y el motivo se pierde.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: un helper de diagnóstico en un test.

## Tarea 1 — helper que vuelca la salida a STDERR antes de cada expectativa que puede fallar
En el archivo del test, agregar una función `volcarSalidaDeHorizonQueuePrefork(Process $horizon, string $momento): void` que haga `fwrite(STDERR, "\n===== queue-prefork / Horizon ({$momento}) STDOUT =====\n".$horizon->getOutput()."\n===== STDERR =====\n".$horizon->getErrorOutput()."\n===== fin =====\n")`, aplicando antes a ambos textos un filtro que reemplace por `[omitido]` el valor de `--jitconfig`, `--token`, `--password` y `--secret` (reutilizar el método `sinSecretos` de `tests/Fixtures/QueuePrefork/RegistrarProcesoDelWorker.php` si es estático y accesible; si no, extraerlo a una función compartida en el mismo archivo del fixture y usarla en ambos lugares).
Llamarla solo cuando la condición ya falló: si `$template === null` justo antes de la expectativa de la línea ~204; si la salida contiene `runs as before` o `stock mode` antes de esas expectativas; y si `count($resultados) < 2` antes de la de los jobs.
Actualizar `tests/Unit/QueuePreforkSinArgvAjenoTest.php` solo si su barrido exige registrar la nueva función como permitida.
Verificación: `~/bin/carga-segura seg-r9-volcar -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-graneros-queue-prefork tests/Feature/QueuePrefork tests/Unit` → 0 failed.
Commit: `test: vuelca completa la salida de Horizon cuando falla el test de prefork` con `git commit --only -- <rutas>`. Pint sobre lo tocado. Sin push.

## Fuera de alcance
vendor, config, ci.yml, cualquier otro archivo.

PLAN_LISTO
