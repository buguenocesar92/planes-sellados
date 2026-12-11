Revisé la tarea 1 (`ci.yml` deja fuera el grupo `bancos` al exigir `--fail-on-skipped`) contra el plan sellado. Todo coincide con lo pedido.

**Diff (commit `a5dd735`, único sobre `eaa5283`, solo los dos archivos permitidos):**
- `.github/workflows/ci.yml:59-61`: el comentario está en la línea justo antes de `- name: Pest`, con la misma sangría. El `run` es exactamente `./vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped` y el paso no tiene `if`.
- `tests/WorkflowsSegurosTest.php:105-107`: el dataset `ci.yml` usa el comando exacto del plan. También está la aserción que impide poner un `if` en el paso de Pest. El caso `bancos-navegador.yml` no cambió.
- No hay cambios fuera de alcance: no se tocó `bancos-navegador.yml` ni `vendor/`, `composer.*`, hooks o la skill. Tampoco entran secretos ni hay superficie nueva de inyección, IDOR o SSRF.

**`verificacion.txt`, contrastado con el diff:**
- **Rojo:** salió 1. Falló solo el caso `ci.yml`, en la comparación del comando en la línea 103, con `1 failed, 9 passed (68 assertions)`. Que el fallo sea en esa comparación cuadra con el diff.
- **Forma del rojo:** salió 0 con `Tests: 1 failed, 1 passed (7 assertions)`, y la salida contiene `--exclude-group=bancos`.
- **Verdes:** salieron 0. Los dos archivos de prueba dieron `25 passed (155 assertions)` y `pint --test` pasó.
- **Suite completa:** con `carga-segura`, `1116 passed (4529 assertions)`, sin saltadas, exit 0.
- **Comprobaciones de git:** un solo commit con los dos archivos esperados, sin nada sin commitear y sin archivos sin seguimiento. Las dos dieron exit 0.
- **Escáneres:** `red-team-fuzzer` y `universal-pattern-detector` dieron exit 0. Ojo: el segundo dice haber analizado 0 archivos. El plan solo pedía exit 0, así que no lo marco como defecto, pero no aporta evidencia.
- **Candado de `(0 assertions)`:** exit 0.
- **Verificación remota:** `FINAL-REMOTO OK pr=27 head=a5dd7354…`, que coincide con el commit del log.

Se cumplen los tres criterios de aceptación: el rojo falla solo en `ci.yml`, el workflow y el test tienen el comando exacto, y no hay ningún `(0 assertions)` con un único commit de dos archivos.

VEREDICTO: APROBADO
