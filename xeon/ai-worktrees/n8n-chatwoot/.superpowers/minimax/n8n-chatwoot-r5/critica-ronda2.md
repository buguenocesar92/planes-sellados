cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:52:01-03:00 contexto: git archive HEAD 31c9c1e + .superpowers/minimax/n8n-chatwoot-r5/plan.md
---
- [FONDO] **Tarea 1, líneas 357–370:** el test solo inspecciona `Remove Duplicates` cuando `operation` es `removeItemsSeenInPreviousExecutions`; los demás modos se saltan. Un aviso `estado` puede deduplicar con otro modo y pasar, pese a la regla de no deduplicar entre ejecuciones.
- [FONDO] **Tarea 1, líneas 323–335:** la lista blanca detecta accesos directos como `$json.campo`, no lecturas indirectas. Una expresión que aliasa el ítem (`x = $json; x.address`) puede incluir un campo no permitido sin que el test lo detecte.
- [FONDO] **Tarea 1, líneas 291–309; Tarea 2:** la comprobación HTTP itera sobre los nodos que existan, pero no exige que haya ninguno. Un workflow sin consulta a la API pasa esa comprobación; los nodos GET tampoco prueban que se use el endpoint o los datos previstos.
- [FONDO] **Tarea 1, líneas 402–418:** CI puede pasar si un paso solo hace `echo "node --test n8n/test/workflows.test.mjs"`: el regex busca el texto, no que se ejecute. Además, `node-version` solo se busca cerca de `setup-node`, no se comprueba que pertenezca a su bloque `with`.
- [FONDO] **Reglas del carril, webhooks entrantes y deduplicación:** si no se puede autenticar el webhook, se exige sondeo con `Remove Duplicates` de un valor; la regla de deduplicación prohíbe el modo «Value Is New» y limita el incremental por id a `clase: nuevo`. No queda definido un modo válido para un workflow de sondeo que no sea `nuevo`.
- [FONDO] **Tarea 3, línea 480:** la verificación del README solo busca cuatro cadenas; contenido vacío o meros títulos pueden pasar sin documentar endpoints, permisos, retención y evidencia de versión mínima, todos requisitos explícitos de esa tarea.

CRITICA: OBJECIONES
--- rc=0
