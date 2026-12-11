# seg-e2e-r2b-r2 — Los candados de CI que comparaban con un job que pasó a liviano

Worktree `/home/cesar/ai-worktrees/seg-e2e-r2`, rama `fix/e2e-develop-r2`, base = HEAD actual. Sin push.

## Diagnóstico (Gemini, segunda casa sobre r2; reproducido por el arquitecto)

La r2 separó los jobs livianos (pueden ir a GitHub con `vars.RUNNER_CI_LIVIANO == 'github'`) de los pesados, que no cambian. Dos candados existentes comparan el `runs-on` de un job pesado con el de uno que ahora es liviano, y fallan:

- `tests/Feature/EscenariosDeTerrenoEnElCiTest.php:57-62`, «corre en el mismo runner que Pest…»: `escenarios-terreno` (pesado) se compara con `jobs.tests` (liviano).
- `tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php:165-169`, «el job corre en el runner del CI…»: `redis-reinicio` (pesado) toma `jobs.vision` (liviano) como referencia.

Reproducción del arquitecto: `seg-test.sh … EscenariosDeTerrenoEnElCiTest RedisSobreviveAlReinicioEnElCiTest RunnersPropiosDelCiTest JobsLivianosEnGitHubTest` da 2 failed y 61 passed.

Gemini también pidió endurecer `JobsLivianosEnGitHubTest.php`:
- el evaluador de expresiones no comprueba el `)` de cierre ni que se consuman todos los tokens (`:247-253`, `:282-288`, `:594-596`);
- `expresionDeRunnerDeLosJobsLivianos()` (`:68-71`) está muerta;
- faltan casos de borde en la tabla de verdad (`:454-497`).


## Por qué existe este slug (arquitecto, 2-dic)

Es la misma ronda que `seg-e2e-r2b`, que ya está construida en `62835771` y `cf06ddaa`. Se reabre con un slug nuevo por una sola razón: el reinicio del Xeon (~00:20 del 2-dic) cortó dos corridas de la suite final, y el arquitecto las cerró con `_planes/retirar-interrumpidos.py`. Ese script edita líneas existentes de `seg-e2e-r2b/verificacion.txt`: pasa `rojo=0` a `rojo=RETIRADO` e inserta `fin … exit=interrumpida` y una NOTA. Eso viola la regla «`verificacion.txt` es de solo anexar» (César, 2026-12-01). El archivo viejo y su respaldo se conservan como evidencia, sin tocar. Acá se repiten TODAS las verificaciones desde cero, con un `verificacion.txt` nuevo. No hay código nuevo que construir. La base de la revisión es `3a443986` (el plan de r2b, antes de las dos tareas).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque son aserciones de tests de contrato sobre YAML: se cambia la referencia y se endurece un evaluador existente.

## Docker permitido

Solo para la base y Redis de prueba, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Tarea 1 — Los candados comparan pesado con pesado

- En los dos tests, la referencia pasa a ser un job **pesado** de `ci.yml` que no cambió (por ejemplo `e2e`). El mensaje de la aserción dice que el job corre en el runner de los pesados.
- Con los dos tests ya ajustados y sin otro cambio, la Tarea 1 queda en verde.

Verificación (rojo primero: con el HEAD actual, antes de tocar nada, registrar con `--rojo`):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-r2b-r2 1 [--rojo] '~/bin/carga-segura seg-r2b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-r2 tests/Feature/EscenariosDeTerrenoEnElCiTest.php tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php'`

Commit: `test(ci): los candados de escenarios de terreno y de Redis comparan con un job pesado, no con uno que puede ir a GitHub`.

## Tarea 2 — El evaluador de la tabla de verdad no deja pasar expresiones mal formadas

- El evaluador exige `)` después de cada subexpresión y de los argumentos de función; si no está, lanza una excepción.
- La tabla de verdad comprueba que se consumieron todos los tokens.
- Usar `expresionDeRunnerDeLosJobsLivianos()` para exigir coincidencia exacta de la expresión dentro de `${{ … }}` en los 7 jobs livianos, o borrarla si sobra.
- Agregar a la tabla los casos:
  - `inputs.runner=xeon` + PR de fork → `ubuntu-latest`;
  - `dependabot[bot]` + PR de fork → `ubuntu-latest`;
  - `RUNNER_CI_LIVIANO=github` + `inputs.runner=xeon` → `ubuntu-latest`;
  - `RUNNER_CI_LIVIANO=github` + `dependabot[bot]` → `ubuntu-latest`;
  - `RUNNER_CI_LIVIANO` distinto de `github` + `RUNNER_CI=xeon` → `['self-hosted', 'xeon-ci']`.
  Cada valor esperado se toma de lo que hoy resuelve la expresión anterior (la de los pesados) para esos mismos casos. Si alguno no coincide con esta lista, manda lo que dice el workflow vigente para los pesados: anotarlo en `reporte.md` y no cambiar el workflow.
- **Test negativo:** una expresión con un paréntesis de menos lanza una excepción en el evaluador.

Verificación: el mismo comando de la Tarea 1, con el número 2.

Commit: `test(ci): la tabla de verdad de los jobs livianos rechaza expresiones mal cerradas y cubre forks, dependabot y la variable apagada`.

## Verificación final

- `verificar.sh seg-e2e-r2b-r2 final '~/bin/carga-segura seg-r2b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-r2 tests/Feature tests/Unit'`
- `verificar.sh seg-e2e-r2b-r2 final 'red-team-fuzzer .'`
- `verificar.sh seg-e2e-r2b-r2 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- `verificacion.txt` es **de solo anexar**.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- **No tocar los workflows**: solo los tests.
- El candado es `/home/cesar/ai-worktrees/_planes/seg-suite.lock` (con «_planes»).

## Fuera de alcance

Los workflows, otros tests, push, PR y merge.

PLAN_LISTO
