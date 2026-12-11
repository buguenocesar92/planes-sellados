# seg-hc-prefork-ci — el test del healthcheck no dispara el guardián de /cmdline

Worktree `/home/cesar/ai-worktrees/seg-hc-prefork`, rama `bugfix/healthcheck-horizon-prefork` (PR #390). Base = HEAD actual. Sin push (lo hace el arquitecto).

## Diagnóstico

- El CI del PR #390 (run 46366441400) falla en un solo test: `tests/Unit/QueuePreforkSinArgvAjenoTest.php:50-75`. Ese test exige que todo archivo de `tests/` que contenga el texto `/cmdline` pase por `sinSecretos(` o esté en su lista de permitidos.
- `tests/Unit/HealthcheckDeHorizonConPreforkTest.php` no lee ningún proceso: solo prueba el patrón de `pgrep` contra líneas fijas. Pero sus comentarios contienen `cmdline`, en `:9` (`/proc/<pid>/cmdline`) y en `:25` («argumentos de cmdline»), y el de `:9` dispara el guardián.
- La corrección correcta es redactar esos comentarios sin la cadena `/cmdline`. Agregar el archivo a la lista de permitidos o meter un `sinSecretos(` falso sería debilitar el guardián.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se cambia el texto de dos comentarios.

## Tarea 1 — Redactar los comentarios sin la cadena del guardián

1. **Rojo:** registrar el guardián fallando tal como está:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-hc-prefork-ci 1 --rojo '~/bin/carga-segura seg-hcci-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-hc-prefork tests/Unit/QueuePreforkSinArgvAjenoTest.php'`
2. En `tests/Unit/HealthcheckDeHorizonConPreforkTest.php`:
   - `:9`: reemplazar `/proc/<pid>/cmdline` por «la línea de comandos del proceso (en /proc)», sin escribir `cmdline`.
   - `:25`: reemplazar «argumentos de cmdline» por «argumentos del proceso».
   - Nada más cambia: ni el código, ni las aserciones, ni otros archivos. **No tocar** `QueuePreforkSinArgvAjenoTest.php`.

Verificación (verde):
- `verificar.sh seg-hc-prefork-ci 1 '~/bin/carga-segura seg-hcci-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-hc-prefork tests/Unit/QueuePreforkSinArgvAjenoTest.php tests/Unit/HealthcheckDeHorizonConPreforkTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php'`
- `verificar.sh seg-hc-prefork-ci 1 '! grep -q cmdline tests/Unit/HealthcheckDeHorizonConPreforkTest.php && git diff --exit-code HEAD -- tests/Unit/QueuePreforkSinArgvAjenoTest.php docker-compose.yml docker-compose.prod.yml'`

Commit: `test(cola): el test del healthcheck no menciona la ruta que vigila el guardián de argv`, con `git commit --only -- tests/Unit/HealthcheckDeHorizonConPreforkTest.php`.

## Verificación final

- `verificar.sh seg-hc-prefork-ci final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-hc-prefork-ci final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano.

## Fuera de alcance

Todo lo demás. Push, PR y merge.

## Crítica del plan

Cambio de dos comentarios; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
