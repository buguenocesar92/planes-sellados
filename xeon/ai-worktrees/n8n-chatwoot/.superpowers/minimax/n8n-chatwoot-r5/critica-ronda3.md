cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:00:50-03:00 contexto: git archive HEAD 31c9c1e + .superpowers/minimax/n8n-chatwoot-r5/plan.md
---
- [FONDO] **Tarea 2 no puede pasar su propio test tal como está secuenciada**: en 474 se ejecuta la suite, pero el README todavía no tendrá hasta la Tarea 3 los endpoints, la versión mínima, «Descartados» ni el aviso de licencia que la suite exige (400–410). La verificación queda diferida, aunque el plan no lo dice.
- [FONDO] **La deduplicación puede no proteger el aviso**: el test exige que los nodos sean alcanzables desde el disparador (245–258) y que haya un deduplicador incremental en `nuevo` (369–378), pero no que ese nodo esté en la ruta que alimenta el correo. Una rama lateral con deduplicación y otra que envía avisos sin ella cumplirían el test.
- [FONDO] **La paginación no se exige**: el test solo valida el tope dentro de `if (pag)` (304–311). Si se omite por completo la configuración de paginación, pasa sin comprobar el requisito de Tarea 2 de consultar paginadamente con tope.
- [FONDO] **El test de minimización excluye `toEmail` de la lista blanca** (322–340). En avisos normales solo exige que la expresión empiece con `Config.aviso_para`; podría concatenarle un destinatario obtenido de datos del workflow y aun pasar. Para `aviso_al_titular`, acepta cualquier expresión.
- [FONDO] **La comprobación de Node 22 es textual, no estructural**: verifica que aparezca cerca de `setup-node` (428–435), pero no que `node-version` esté dentro de su `with`. Puede detectar una línea en otro campo del paso y aprobar aunque `setup-node` no configure Node 22.
- [FONDO] **La retención de errores queda obligatoria por defecto** (485–488), aunque se reconoce que una ejecución fallida puede guardar respuestas de API con datos personales. Limitarla a siete días y dejar el guardado desactivable “si el cliente lo prefiere” no establece minimización por defecto ni justifica la necesidad de conservar esos datos.
- [FORMA] La descripción de `sin-respuesta` aún prescribe deduplicar por `id-waiting_since` (451), en conflicto con la regla de resumen periódico; la precedencia explícita de las reglas (453–455) evita que bloquee, pero mantiene una instrucción obsoleta.

CRITICA: OBJECIONES
--- rc=0
