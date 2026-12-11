cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:29:15-03:00 contexto: git archive HEAD ece72bc + .superpowers/minimax/n8n-paperless-r5/plan.md
---
1. **Veracidad de la clase:** Sí. Paperless expone documentos con `id` numérico; `documento-nuevo` puede ser `nuevo`. `sin-clasificar` es un aviso periódico de conteo, así que `estado` corresponde. La deduplicación incremental por id está bien condicionada en las reglas.

2. **Ramas imposibles:** La API devuelve una respuesta paginada con `count`, `next`, `previous` y `results`, no un arreglo plano. La regla de hacer `Split Out` sobre `results` antes del filtro permite procesarla; `is_tagged` está marcado para verificar en la documentación. Los errores HTTP terminan la ejecución y se derivan al `errorWorkflow` del cliente, que el README debe instruir a configurar. **Hay un problema con el límite de paginación**, detallado abajo.

3. **Contenido tras nombres permitidos:** `id`, fechas como `added` y un conteo son metadatos, no contenido libre. En cambio, títulos y etiquetas pueden contener información personal o texto libre; las reglas los excluyen del correo, pero la descripción de `kit.json` aún los promete.

4. **URL oficial:** El plan exige citar URL oficial y versión para cada ruta en el README. Sin embargo, la prueba solo comprueba que haya una URL distinta de `docs.n8n.io` junto a la ruta; no verifica que sea oficial ni que corresponda a Paperless-ngx 3.3.1.

**Objeciones**

- [FONDO] **Paginación que puede perder avisos** — Tarea 2, líneas 493 y 500–503; reglas, líneas 113 y 117–121. El plan limita la consulta a 50 páginas y aplica la ventana temporal con un `Filter` después de la respuesta. Si `ordering=added` devuelve primero los documentos más antiguos, un archivo que supere ese límite puede dejar documentos nuevos fuera de lo consultado; el filtro posterior no los recupera. Aunque el Estado previo dice que se avisará si se alcanza el tope, no especifica cómo detectar y comunicar ese truncamiento. Hay que filtrar en la API antes de paginar o definir un orden/flujo que no omita lo reciente y señalizar el truncamiento.

- [FONDO] **Descripción de `kit.json` contradice la minimización** — Tarea 1, líneas 155–158. La descripción de `documento-nuevo.json` promete título y etiquetas, mientras que las reglas prohíben títulos y el Estado previo, línea 52, dice que el correo solo lleva id, fecha y enlace. La precedencia de líneas 496–498 se refiere a la lista de workflows de la Tarea 2; no resuelve explícitamente esta descripción literal de `kit.json`, y las modificaciones permitidas al manifiesto no autorizan corregirla. Puede inducir a enviar datos personales al correo.

- [FORMA] **Alternativa de autenticación imprecisa** — Tarea 2, líneas 500–502. La API admite Basic o `Authorization: Token <token>`; “bearer” no es el esquema documentado para ese token. La instrucción debería excluirlo, aunque el diagnóstico de la línea 9 sí indica el esquema correcto.

- [FORMA] **La prueba no asegura una cita oficial y versionada** — Tarea 1, líneas 438–450; Tarea 3, líneas 526–537. El README debe citar documentación oficial y versión, pero el test aceptaría cualquier URL no perteneciente a `docs.n8n.io` que aparezca en la fila de la ruta; no verifica que sea la documentación oficial de Paperless ni que corresponda a 3.3.1.

CRITICA: OBJECIONES
--- rc=0
