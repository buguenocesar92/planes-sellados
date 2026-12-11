# Plan: ningún test registra ni imprime la línea de comandos de procesos ajenos

## Diagnóstico
- `tests/Fixtures/QueuePrefork/RegistrarProcesoDelWorker.php:65-85` sube por los ancestros hasta el pid 1 y guarda la línea de comandos COMPLETA de cada uno (`/proc/<pid>/cmdline`). En el CI eso incluye el proceso del runner de GitHub con `--jitconfig <credencial>`, que terminó en el log del job 140950124602.
- `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php:50-53` (`lineaDeComandoDeQueuePrefork`) también lee `cmdline` de pids arbitrarios; hoy solo se usa para buscar `hp-template`, pero nada impide que termine en un mensaje.
- El commit 6953e4b3 recorta el mensaje a 4 ancestros; falta cortar en el origen.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: un límite de recorrido y un filtro en un fixture de test.

## Tarea 1 — el fixture se detiene en el maestro de Horizon y no guarda argumentos sensibles
En `RegistrarProcesoDelWorker::lineasDeComandoDeLosAncestros()`:
1. Dejar de subir apenas se registra el proceso cuya línea contiene `artisan horizon` sin `:` después de `horizon` (el maestro), es decir, la línea que coincide con `/artisan horizon(\s|$)/`. Ese proceso se incluye; sus ancestros (Pest, el runner, la shell) no.
2. Antes de guardar cada línea, pasarla por un método privado `sinSecretos(string $linea): string` que reemplace por `[omitido]` el valor de cualquier argumento `--jitconfig`, `--token`, `--password` o `--secret`, en las formas `--x valor` y `--x=valor`.
Actualizar el docblock («hasta el maestro de Horizon, no hasta el pid 1»).
Verificación: `~/bin/carga-segura seg-r9-argv -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-graneros-queue-prefork tests/Feature/QueuePrefork tests/Unit` → 0 failed (el test de integración debe seguir pasando: la búsqueda de `[hp-template:` está entre el worker y el maestro).
OJO: el lock es `/home/cesar/ai-worktrees/_planes/seg-suite.lock` (con «planes», no «plans»).

## Tarea 2 — test que lo fije
`tests/Unit/QueuePreforkSinArgvAjenoTest.php`:
(a) instanciar el fixture por reflexión no hace falta: probar `sinSecretos` vía `ReflectionMethod` con `--jitconfig abc123 --x`, `--jitconfig=abc123`, `--token t0k`, y comprobar que `abc123`/`t0k` no aparecen y sí `[omitido]`;
(b) leer como texto todos los `.php` bajo `tests/` y fijar que cualquier archivo que lea `/cmdline` (excepto este mismo test) contenga `sinSecretos(` o esté en una lista explícita de permitidos con motivo (`HorizonPreforkProcesaJobsTest.php`: solo busca `hp-template`, nunca lo imprime) y que en ese archivo `lineaDeComandoDeQueuePrefork(` no aparezca dentro de un argumento de `expect(`/`toBe`/`toContain` ni concatenado en un mensaje (buscar que ninguna línea contenga a la vez `lineaDeComandoDeQueuePrefork(` y `"`).
Verificación: la de la Tarea 1 más `tests/Unit/QueuePreforkSinArgvAjenoTest.php`.

Commits por tarea con `git commit --only -- <rutas>`, mensajes en español con prefijo `test:`. `./vendor/bin/pint` sobre los PHP tocados. Sin push.

## Fuera de alcance
vendor, config, ci.yml y cualquier otro archivo.

PLAN_LISTO
