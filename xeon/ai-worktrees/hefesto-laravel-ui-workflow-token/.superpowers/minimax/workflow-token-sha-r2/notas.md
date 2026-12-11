4-dic: la compuerta pidió un verde de la Tarea 1 (el plan solo le daba rojo y el verde iba en la T2). Se registró con el mismo comando del verde de la T2, sobre la cabeza a5dd735, que incluye además el delta r3 (ci.yml excluye el grupo bancos), aprobado aparte por Opus en workflow-token-sha-r3.

## Respuesta a la revisión 2 (4-dic)
- Objeciones 1 y 2: el cambio de `ci.yml` (`--exclude-group=bancos`) y la aserción sobre `if` en
  `tests/WorkflowsSegurosTest.php` no son una desviación del constructor. Son el plan sellado
  `workflow-token-sha-r3` (`.superpowers/minimax/workflow-token-sha-r3/plan.md`, base eaa5283), que los pide con el comando
  exacto y exige un commit delta único (`eaa5283..HEAD = 1`). Su revisión 1 la aprobó Opus. Los dos commits
  (eaa5283 = r2, a5dd735 = r3) son deliberados: el arquitecto no junta commits ni reescribe la historia (sin rebase
  ni force push, regla del coordinador).
- Objeción 3: abajo, los finales locales repetidos sobre a5dd735 con este slug.
