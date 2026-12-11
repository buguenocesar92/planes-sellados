Revisión de la implementación del carril `cicd2` contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-cicd-db3383ff31b7/cicd2/plan.md):

### Cumplimiento del plan y criterios de aceptación
- **[.github/workflows/ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml)**:
  - `on.push.branches` cambiado a `[main, develop]` manteniendo `workflow_dispatch` y `pull_request` ([ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml#L3-L7)).
  - Cabecera de runner reescrita según el plan y sin ninguna aparición restante de `ubuntu-latest` ni `RUNNER_CI` en todo el archivo ([ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml#L18-L20), [ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml#L117-L118)).
  - Los 5 jobs (`servicios`, `deploy`, `web`, `scripts` y `gate`) fijan `runs-on: [self-hosted, xeon-ci]` e incluyen justo antes la condición de salto para PRs de forks; en `gate` queda combinada en una sola línea con `!cancelled()` ([ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml#L32-L33), [ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml#L73-L74), [ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml#L100-L101), [ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml#L121-L122), [ci.yml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/workflows/ci.yml#L143-L144)).
  - Jobs, matriz, acciones fijadas por SHA y CD permanecen intactos.
- **[scripts/tests/ci_workflow.bats](file:///home/cesar/Dev/worktrees/hhs-cicd/scripts/tests/ci_workflow.bats)**:
  - Reemplaza los tests de disparo y runner conservando `jobs_del_workflow` para `n` y el chequeo de `! grep -q 'pull_request_target'` ([ci_workflow.bats](file:///home/cesar/Dev/worktrees/hhs-cicd/scripts/tests/ci_workflow.bats#L55-L60), [ci_workflow.bats](file:///home/cesar/Dev/worktrees/hhs-cicd/scripts/tests/ci_workflow.bats#L76-L84)).
  - Actualiza la aserción de `gate` a la nueva línea combinada ([ci_workflow.bats](file:///home/cesar/Dev/worktrees/hhs-cicd/scripts/tests/ci_workflow.bats#L112)), ajuste necesario al haberse combinado el `if:` con `!cancelled()`.
- **[.github/actionlint.yaml](file:///home/cesar/Dev/worktrees/hhs-cicd/.github/actionlint.yaml)**:
  - Archivo nuevo no listado explícitamente en `plan.md`, pero documentado en [reporte.md](file:///home/cesar/Dev/worktrees/hhs-cicd/.superpowers/minimax/cicd2/reporte.md#L27-L30) y necesario para declarar la etiqueta `xeon-ci` ante `actionlint` (sin él fallaba el test 18 / `actionlint` en [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-cicd/.superpowers/minimax/cicd2/verificacion.txt#L42-L64)) y cumplir el criterio de `actionlint` limpio y suite `bats` en verde.

### Contraste de verificación y seguridad
- Las líneas de fallo en rojo (`ci_workflow.bats:56, 80, 112`) y del fallo previo de `actionlint` (`ci.yml:33, 74, 101, 122, 144`) en [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-cicd/.superpowers/minimax/cicd2/verificacion.txt) coinciden exactamente con los archivos actuales del repositorio; la corrida final reporta 35/35 tests de `bats`, `actionlint` y `shellcheck` en código 0, y `red-team-fuzzer` / `universal-pattern-detector` sin hallazgos.
- Seguridad: sin `pull_request_target`, `permissions: contents: read`, `persist-credentials: false`, acciones fijadas por SHA y bloqueo de PRs de forks antes de asignar el runner `self-hosted`. Sin secretos en código ni cambios funcionales fuera de alcance en los commits de `cicd2` ([log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-cicd-db3383ff31b7/cicd2/log.txt)).

VEREDICTO: APROBADO
