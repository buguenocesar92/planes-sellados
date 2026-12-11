Eres el constructor de la Tarea 2 del plan sellado en
`/home/cesar/.local/state/minimax-arquitecto/inv-endurecer-predespliegue-030a834b573a/inv-endurecer-predespliegue-r3/plan.md`.
Léelo entero.

En esta corrida haz SOLO el paso 1 de la Tarea 2: crea `tests/Feature/CiCorreComposeDeProduccionTest.php` con el test de
aceptación completo que pide el plan. Sigue el estilo de `tests/Feature/WorkflowDeDespliegueTest.php`, incluida la
forma en que filtra líneas de shell sin comentarios (`:63-75`). Si necesitas esa función, cópiala con otro nombre en el
archivo nuevo para no chocar con la existente: Pest carga todos los archivos en el mismo proceso.

NO toques `.github/workflows/ci.yml` ni ningún otro archivo. No corras Pest, ni `verificar.sh`, ni git, ni Docker: el
arquitecto corre el rojo y hace los commits. Al final, imprime la ruta del archivo creado y un resumen de qué exige cada
`it()`.
