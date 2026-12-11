Revisé el cambio completo desde `2936e27`, incluido lo que está sin commitear, contra el plan sellado de `cicd2`.

**Lo que cumple:**
- **`ci.yml`:**
  - El `push` solo se dispara en `[main, develop]`; `pull_request` y `workflow_dispatch` siguen igual (`:3-7`).
  - Los 5 jobs tienen la línea exacta `runs-on: [self-hosted, xeon-ci]`, con el `if` contra PR de forks justo antes (`:32-33`, `:73-74`, `:100-101`, `:121-122`). En `gate` ese `if` va combinado con `!cancelled()` en una sola línea (`:143`).
  - La cabecera quedó con el texto del plan y en el archivo no queda ningún `ubuntu-latest` ni `RUNNER_CI`.
  - Los jobs, las acciones fijadas por SHA, los permisos y `persist-credentials: false` no cambiaron.
- **Lo que MiniMax agregó fuera del texto del plan, ambos justificados:**
  - `.github/actionlint.yaml`: sin él, `actionlint` no reconoce la etiqueta `xeon-ci` y el criterio de `actionlint` limpio no se cumple. El fallo aparece en `verificacion.txt:42-64`.
  - El cambio de la aserción de `gate` (`ci_workflow.bats:112`): es consecuencia directa de combinar el `if`.
  - Ninguno de los dos sale del alcance funcional.
- **`verificacion.txt`:** coincide con el diff.
  - El rojo se corrió antes de tocar `ci.yml`, con 3 fallos en las líneas 56, 80 y 112, que son las del archivo actual.
  - El verde y el final salen con 0: 35 tests, `actionlint` y `shellcheck`.
  - Los dos escáneres están presentes y sin hallazgos. `universal-pattern-detector` analizó 0 archivos porque no cubre `.yml` ni `.bats`; es una limitación conocida, no un fallo.
- **Seguridad:** no hay secretos ni `pull_request_target`, el token es de mínimo privilegio y el código de un fork no llega al runner propio.

**CAMBIOS:**

1. `scripts/tests/ci_workflow.bats:57` y `scripts/tests/ci_workflow.bats:82`: las aserciones `! grep -qF "feature/**" "$WF"` y `! grep -q 'ubuntu-latest' "$WF"` no comprueban nada. Bash no aplica `set -e` a un comando negado con `!`, y bats tampoco, salvo cuando es la última línea del test. Por eso solo funciona la de `:83` (`RUNNER_CI`). Así, el criterio «cero `ubuntu-latest` en el workflow» no lo verifica ningún test: un `ubuntu-latest` en un comentario, o en cualquier lugar fuera de un `runs-on`, pasaría en verde. El mismo archivo ya usa la forma correcta (`run !`, con `bats_require_minimum_version 1.5.0` en `:5`), y el plan traía este defecto en sus tests literales.
   - **Corrección exacta:**
     - `:57` → `  run ! grep -qF "feature/**" "$WF"`
     - `:82` → `  run ! grep -q 'ubuntu-latest' "$WF"`
     - `:83` → `  run ! grep -q 'RUNNER_CI' "$WF"`, por consistencia: hoy funciona solo porque es la última línea.
   - **Comprobación:** poner a mano `# ubuntu-latest` en `ci.yml`, ver que el test 9 queda en rojo y revertir. Registrar las dos corridas con `verificar.sh cicd2 1` (la de rojo con `--rojo`) y la suite final con `verificar.sh cicd2 final`.

**Riesgo que no bloquea porque lo pide el plan, para que lo decida el arquitecto:** en una PR desde un fork, todos los jobs se saltan, `gate` incluido. GitHub cuenta un job saltado como «Success» en los checks obligatorios. Por eso una PR de fork se vería en verde ante el tren de merge sin haber corrido el CI. Si el tren de merge exige `gate` en verde, conviene que además confirme que la PR viene del propio repositorio. Si no, hay que aceptar el riesgo de forma explícita.

VEREDICTO: CAMBIOS
