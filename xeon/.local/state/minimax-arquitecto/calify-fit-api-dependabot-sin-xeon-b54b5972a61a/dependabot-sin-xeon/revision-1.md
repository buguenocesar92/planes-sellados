1. `tools/security/check-workflow-runners.sh:37-42`: la validación solo se activa si el valor contiene `self-hosted` o `xeon`. Permite `runs-on: custom-runner`, expresiones indirectas o valores YAML plegados que podrían resolver a un runner propio. Corrección: aplicar una lista permitida incondicional: únicamente la expresión canónica, `ubuntu-24.04` o `[self-hosted, isla-*]`; rechazar cualquier otro valor y toda forma multilinea.

2. `tools/security/check-workflow-runners.test.sh:57-58`: el caso “multilinea” genera `runs-on:` vacío, no una construcción YAML multilinea real. No detecta el bypass `runs-on: >-` seguido de una expresión en otra línea. Corrección: crear un workflow realmente multilinea y añadir casos para runners arbitrarios/expresiones indirectas, verificando salida distinta de cero y el motivo correspondiente.

VEREDICTO: CAMBIOS
1. `tools/security/check-workflow-runners.sh:37-42`: la validación solo se activa si el valor contiene `self-hosted` o `xeon`. Permite `runs-on: custom-runner`, expresiones indirectas o valores YAML plegados que podrían resolver a un runner propio. Corrección: aplicar una lista permitida incondicional: únicamente la expresión canónica, `ubuntu-24.04` o `[self-hosted, isla-*]`; rechazar cualquier otro valor y toda forma multilinea.

2. `tools/security/check-workflow-runners.test.sh:57-58`: el caso “multilinea” genera `runs-on:` vacío, no una construcción YAML multilinea real. No detecta el bypass `runs-on: >-` seguido de una expresión en otra línea. Corrección: crear un workflow realmente multilinea y añadir casos para runners arbitrarios/expresiones indirectas, verificando salida distinta de cero y el motivo correspondiente.

VEREDICTO: CAMBIOS
