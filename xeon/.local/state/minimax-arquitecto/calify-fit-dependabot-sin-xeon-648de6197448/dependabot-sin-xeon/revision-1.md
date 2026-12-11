1. `scripts/check-workflow-runners.sh:33-69` — El detector analiza texto crudo y puede interpretar `runs-on:` dentro de comandos, cadenas o comentarios inline como una clave YAML real, provocando falsos positivos. El test solo cubre comentarios en líneas independientes (`scripts/check-workflow-runners.test.sh:126-136`). Corrección: ignorar correctamente strings, escalares multilínea y comentarios, y añadir casos de texto dentro de un paso y comentario inline esperando salida 0.

VEREDICTO: CAMBIOS
1. `scripts/check-workflow-runners.sh:33-69` — El detector analiza texto crudo y puede interpretar `runs-on:` dentro de comandos, cadenas o comentarios inline como una clave YAML real, provocando falsos positivos. El test solo cubre comentarios en líneas independientes (`scripts/check-workflow-runners.test.sh:126-136`). Corrección: ignorar correctamente strings, escalares multilínea y comentarios, y añadir casos de texto dentro de un paso y comentario inline esperando salida 0.

VEREDICTO: CAMBIOS
