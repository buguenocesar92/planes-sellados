# ESTADO dte-d0-ci: pausado el 2026-12-06 hasta el jueves, por orden de César vía dev-8e

- **Plan:** `plan.md`, ronda 1. **No sellado**: en el `sellar` con `ARQ_CRITICOS=copilot,opus`, Opus lo objetó (rc=2). Ver `critica-plan.md`.
- **Constructor:** no se lanzó. El worktree está limpio en `3f9835da` (rama `spike/dte-d0-r2`, igual a `origin/spike/dte-d0`).
- **Objetivo:** clasificar `dte-spike-d0` en `WORKFLOWS_HOSPEDADOS` y declarar `dte-spike-d0/spike` en `JOBS_SOLO_EN_GITHUB`, para que `CiDelNucleoTest` quede en verde en el PR #230. Lo decidió dev-8e. El PR #230 no se fusiona.
- **Objeciones abiertas de Opus:**
  1. Los comandos de verificación dejan a medio armar la expansión de `$CLAS` y `$PINT`. Hay que escribirlos completos y literales.
  2. El `gitleaks git` con un rango de un solo commit pasa siempre. Hay que cambiarlo por algo que sí pueda fallar, o quitarlo.
  3. El diagnóstico dice que solo el test usa la constante, pero `:373-376` también la recorre. Además, `$CLAS` cubre tres de las cinco reglas. Falta agregar `! grep -qE "ubuntu-latest|--test-directory=packages/hefesto-php/tests" .github/workflows/dte-spike-d0.yml`.
  4. (obs) El push a `spike/dte-d0` vuelve a disparar el spike contra el sandbox con los secretos de `dte-sandbox`. Hay que decirlo en el cierre.
  5. (obs) El paso 3 (Pint) necesita un check de numstat `2\t2` antes del commit.
- **Chequeo local:** `~/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/clasificacion.php`. El arquitecto lo probó: da rojo en la base y verde con el cambio.
- **Al retomar:** aplicar las 5 objeciones, resellar, construir con haiku, revisar con Copilot 2 u Opus, hacer push, correr `ci-github --intervalo 120` y mandar el hito a dev-8e.

## Decisión de dev-8e (2026-12-06), se ejecuta el jueves
- Se aplican las objeciones 1, 2, 3 y 5.
- **La 4 cambia el alcance.** Un push NO puede volver a disparar el spike contra el sandbox sin la aprobación de César.
  - `dte-spike-d0.yml` pasa a correr solo con `workflow_dispatch`, o con un environment que exija aprobación. Lleva un test en `CiDelNucleoTest` que lo comprueba.
  - Por eso «el workflow no se toca» deja de valer: hay que reescribir el Diagnóstico, el Fuera de alcance, la Tarea 1 (dos archivos) y el numstat.
  - Opción preferida: solo `workflow_dispatch`. Es verificable en el repo; la protección del environment no se ve desde el código.
