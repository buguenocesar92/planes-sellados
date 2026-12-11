1. `.superpowers/minimax/cobro-flow-r7/plan.md:7` cita `critica-codex-20261204.md`, pero ese archivo no existe en el worktree; además `:9-11` deja la respuesta pendiente. Corrección: incluir la crítica real o retirar la afirmación de que ya existe un veredicto.

2. Las referencias del contrato Flow no coinciden: `tests/n8n/95_contrato_flow.bats:2,108-146` y `tests/n8n/contrato_flow.bash:2` llaman “Aplicar pago” a `01-flow-procesar.json:209`; el nodo está en `:310` y su SQL empieza en `:304`. “Clave canónica” está en `:241`, no `:140`; “¿Respuesta de Flow válida?” está en `:141`, no `:91`. Corrección: actualizar las referencias, preferiblemente usando búsquedas por nombre de nodo en tests estáticos.

3. `.github/workflows/ci.yml:16-18` usa `actions/checkout` sin `persist-credentials: false` en el job que ejecuta código de PR. `tests/estaticos/ci-n8n.bats:36-52` comprueba secretos y repositorios externos, pero no este token persistido. Corrección: desactivar credenciales persistentes y añadir una aserción para todos los checkouts de workflows con `pull_request`.

4. `Makefile:22-24` documenta tests “sin docker” y excluye sólo `tests/n8n`, por lo que incluye `tests/n8n-pendientes`, que el plan reconoce como suite Docker en `.github/workflows/n8n-pendientes.yml:30-36`. Corrección: excluir ambos directorios o ajustar explícitamente el alcance/documentación y añadir un test estático.

5. La verificación final de `.superpowers/minimax/cobro-flow-r7/plan.md:137` sólo rechaza `not ok`, no skips. Hay skips reales en `tests/estaticos/secretos.bats:50,62,113` y `tests/estaticos/x-seguridad.bats:49`. Corrección: exigir cero skips instalando las dependencias necesarias, o declarar y validar una lista explícita de skips permitidos.

6. `.superpowers/minimax/cobro-flow-r7/plan.md:122` no contiene un comando ejecutable: `-F <archivo temporal fuera del repo>` es un marcador. Falta crear, escribir y limpiar ese archivo. Corrección: proporcionar el comando exacto con `mktemp`, `printf`, `git commit -F "$tmp"` y limpieza garantizada.

7. Las verificaciones post-commit de `.superpowers/minimax/cobro-flow-r7/plan.md:96` y `:127-143` validan árbol, padres y archivos, pero no el asunto ni el cuerpo de los commits exigidos en `:98` y `:122-125`. Corrección: comprobar literalmente ambos asuntos y una frase del motivo del merge.

CRITICA: OBJECIONES
