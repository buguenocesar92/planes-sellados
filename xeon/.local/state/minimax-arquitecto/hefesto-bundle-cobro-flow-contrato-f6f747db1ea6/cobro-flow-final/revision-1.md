## Revisión de `cobro-flow-final`: PR #16 completo, `060a4dd..0572aba`

No encontré problemas que exijan cambios. Revisé el diff entero (47 archivos, 20 commits), el plan sellado y `verificacion.txt`, contrastado contra el código.

### Evidencia (`verificacion.txt`)
- **Tarea 1:** salió con 0 (cabeza local y remota en `0572aba`, merge-base `060a4dd`, árbol limpio).
- **Verificación final:** los 8 comandos salieron con 0 y coinciden literalmente con los del plan.
  - bats sin docker: 747 tests, ningún `not ok`, 3 skips. Uno es previo al PR; los otros dos (330 y 347) dependen de checkouts vecinos que no están.
  - El resto también pasó: `make lint ESTRICTO=1`, red-team-fuzzer, universal-pattern-detector, actionlint con las aserciones mecánicas (SHA de 40, `persist-credentials`, sin `pull_request_target`), 20 commits, 47 archivos, gitleaks limpio y sin atribución a IA en los commits.
- **Remoto:** los dos jobs de `ci.yml` están en `pass` sobre el mismo `headRefOid`, y el check de la fixture no aparece.
- Lo que muestran las verificaciones cuadra con el diff: el job `n8n contrato Flow (contenedores)` existe con ese nombre en `ci.yml:68` y la fixture corre solo en `push: main` o `workflow_dispatch` (`fixture-registro.yml:4-7`).

### Seguridad
- **Workflows:** ningún workflow alcanzable por `pull_request` usa `secrets.` ni clona otro repo. Los permisos son `contents: read`, todos los `uses:` están fijados por SHA y todo checkout lleva `persist-credentials: false`.
- **`REGISTRO_READ_TOKEN`:** solo se usa en `fixture-registro.yml`, bajo `environment: e2e-n8n` y fuera de PR.
- **gitleaks:** ahora se verifica su checksum antes del `tar`, en `ci.yml:40-42`.
- **Log del arnés:** `harness.sh:esperar` tapa los `S_*` antes de escribir en el log y filtra los contenedores por prefijo exacto.
- **PKI:** la llave de la CA no se copia al despachador (`harness.sh:228-240`).
- **Credenciales de prueba:** entran a n8n por stdin con `umask 077` y se borran después.
- **`01-flow-procesar.json`:**
  - La guarda «¿Respuesta de Flow válida?» rechaza `flowOrder` no entero o fuera de safe integer, `status` ausente, nulo o vacío, y `commerceOrder` vacío, antes de cualquier cast.
  - El monto se compara como texto exacto, y `cuadra` y `permitida` quedan con `coalesce(..., false)`.
  - Un estado fuera de `'1'..'4'` rechaza el evento y avisa.
  - La auditoría no lleva datos personales.

### Tests
- **Contrato en contenedores:** los tests de `95_contrato_flow.bats` y `contrato_flow.bash` hacen aserciones exactas sobre el evento, las auditorías, el pago, el cobro, la alerta y `workflow.error`.
- **Workflow 01:** la guarda se prueba ejecutando su expresión real con 20 casos (`contrato-flow-pago.bats:648-690`).
- **`verificar_tap.sh`:** tiene controles negativos para plan, nombres, índices, `not ok` y skip.
- **Fixture:** `fixture_registro.sh` se prueba contra un repo git real, por contenido y por modo de archivo.
- **Negaciones:** las 18 negaciones nuevas usan `if …; then false; fi`, y en el diff no queda ningún `! cmd` mudo.

### Observaciones (no bloquean)
- `tests/estaticos/sin-negacion-muda.bats:7` solo vigila 4 de los bats nuevos del PR, aunque el nombre del test dice «los bats del PR #16». Hoy los demás no tienen negaciones mudas. Si se quiere blindar contra regresiones, conviene ampliar la lista a `contrato-flow-pago.bats`, `contrato-flow-clave-token.bats`, `fixture-registro.bats`, `verificar-tap.bats`, `tests/n8n/95_contrato_flow.bats`, `tests/n8n/contrato_flow.bash` y `tests/n8n-pendientes/*.bats`, en un slug aparte.
- universal-pattern-detector informó «0 archivos analizados» sobre un diff que incluye `stub.py`. Salió con 0, como pide el plan, pero ese escáner no aportó evidencia en este PR.
- La indentación de `01-flow-procesar.json` en la conexión `"node": "¿Respuesta de Flow válida?"` (línea 329 del diff) y en los bloques de conexiones nuevos no sigue el formato del archivo. El JSON es válido y `jq` lo acepta, así que es solo cosmético.

VEREDICTO: APROBADO
