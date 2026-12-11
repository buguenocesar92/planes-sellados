# plat-dependabot-runner: Dependabot deja de ir al runner apagado del Xeon

## Diagnóstico
El runner `xeon-ci` está apagado desde el 2-dic. Hoy, todo job que lanza Dependabot pide ese runner y queda en cola para siempre.
La causa es `|| github.actor == 'dependabot[bot]'` en el `runs-on`:
- `.github/workflows/ci.yml`: 6 jobs (`seguridad`, `personas`, `servicios`, `shell`, `python-lint` y `micros`);
- `.github/workflows/secretos.yml`: 1 job.
Por eso los 7 PR de Dependabot (#133, #134, #136, #137, #139, #140 y #145) no pueden pasar CI.
El #142 trae este mismo cambio, pero está frenado por la compuerta de Trivy de monitoreo (min-release-age, se retoma el 12-dic).
Este PR saca de él solo la parte de runs-on. Base: `origin/develop` `5c91a0b`.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: es un cambio de una expresión en YAML.

## Reglas del constructor
- Solo se modifican `.github/workflows/ci.yml` y `.github/workflows/secretos.yml`, y se crea `deploy/tests/dependabot-runner.bats`.
- Prohibido:
  - Docker, `carga-segura`, `CARGA_MAX*`, `composer`, `npm`, `make` y push;
  - `claude-arquitecto.sh`;
  - editar `verificacion.txt` o el plan, y leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks activos, sin `--no-verify` y sin atribución a una IA.
- No se toca ninguna otra línea de los workflows: ni `imagen-*.yml` ni las condiciones `github.actor != 'dependabot[bot]'` o `workflow_run.actor.login != 'dependabot[bot]'` de los jobs de publicación, que son guardas de seguridad y se quedan.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: runs-on sin Dependabot
En las 7 líneas `runs-on:` de `ci.yml` y `secretos.yml`, reemplazar
`(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')` por `(vars.RUNNER_CI == 'xeon')`.
El resto de cada expresión queda idéntico, byte a byte.

Test nuevo `deploy/tests/dependabot-runner.bats` (bats puro: sin Docker, sin red y solo lectura, con la ruta de los workflows
resuelta desde `BATS_TEST_DIRNAME/../../.github/workflows`). Casos:
1. Ninguna línea que empiece con espacios y `runs-on:`, en ningún `*.yml` de `.github/workflows/`, contiene `dependabot`.
2. `ci.yml` tiene exactamente 6 líneas `runs-on:` que contienen `(vars.RUNNER_CI == 'xeon') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest'`, y `secretos.yml` exactamente 1 (cadena fija, con `grep -cF`).
3. Siguen presentes las guardas de publicación:
   - `imagen-monitoreo.yml` contiene `github.actor != 'dependabot[bot]'`;
   - `imagen-escaneo-archivos.yml` e `imagen-registro-accesos.yml` contienen `workflow_run.actor.login != 'dependabot[bot]'`.
4. Ningún mensaje de fallo imprime el contenido completo de un workflow: solo el nombre del archivo y el número de línea.

Verificación de la Tarea 1 (primero `--rojo` antes de tocar los workflows, después en verde):
`bash -c 'set -e; bats deploy/tests/dependabot-runner.bats; shellcheck -s bash deploy/tests/dependabot-runner.bats || true; git diff --stat origin/develop -- .github/workflows | tail -1'`
El rojo debe venir de los casos 1 y 2. Además, en verde, `git diff origin/develop -- .github/workflows` tiene que mostrar
exactamente 7 líneas `-` y 7 líneas `+`.

## Verificación final
- `bash $S/verificar.sh plat-dependabot-runner final 'red-team-fuzzer .'` y `bash $S/verificar.sh plat-dependabot-runner final 'universal-pattern-detector .'`.
- El arquitecto empuja la rama, abre el PR a develop y lo fusiona con `ci-github.sh` + `--match-head-commit`.

## Fuera de alcance
- La imagen de monitoreo y sus CVE (#142, se retoma el 12-dic).
- `ImagenOrganizacionTest.php` (vive en el #142).
- Rebasar los PR de Dependabot: lo hace el arquitecto con `@dependabot rebase` después del merge.

## Crítica
`ARQ_CRITICA_PLAN=0`: el cambio es de 7 líneas y lo dictó el coordinador (dev-9e, 6-dic). agy rota sesiones, Copilot no está disponible en muni y Codex no tiene cuota hasta el 10-dic.

PLAN_LISTO
