1. [REPETIDO] `tools/security/check-workflow-runners.sh:25,47-48` y `tools/security/check-workflow-runners.test.sh:39-40`: se acepta cualquier `ubuntu-*` (`ubuntu-22.04`, `ubuntu-24.04-arm`, etc.), pero el plan exige únicamente `ubuntu-24.04`, la expresión canónica o `[self-hosted, isla-*]`. Corrección: validar `"$valor" == 'ubuntu-24.04'` y añadir casos que rechacen otras etiquetas Ubuntu.

VEREDICTO: CAMBIOS
1. [REPETIDO] `tools/security/check-workflow-runners.sh:25,47-48` y `tools/security/check-workflow-runners.test.sh:39-40`: se acepta cualquier `ubuntu-*` (`ubuntu-22.04`, `ubuntu-24.04-arm`, etc.), pero el plan exige únicamente `ubuntu-24.04`, la expresión canónica o `[self-hosted, isla-*]`. Corrección: validar `"$valor" == 'ubuntu-24.04'` y añadir casos que rechacen otras etiquetas Ubuntu.

VEREDICTO: CAMBIOS
