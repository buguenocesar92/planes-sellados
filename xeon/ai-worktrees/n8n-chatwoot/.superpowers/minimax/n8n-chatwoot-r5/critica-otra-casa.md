cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:14:38-03:00 contexto: git archive HEAD 31c9c1e + .superpowers/minimax/n8n-chatwoot-r5/plan.md
---
1. **Veracidad de la clase:** Sí. `conversacion-nueva` es `nuevo`: la respuesta documentada incluye un `id` numérico y el esquema de Chatwoot v4.18.0 lo define como `serial`. `sin-respuesta` es `estado`: genera un resumen periódico sin deduplicar. No hace falta cambiar ninguna clase.

2. **Ramas imposibles:** No veo una rama imposible en lo especificado. La API documenta `data.payload`; `status=all`/`open`, `assignee_type=all` y `page` son compatibles con la consulta y el filtrado descritos. `created_at` y `waiting_since` aparecen en la respuesta; el plan deja explícito verificar la unidad de `waiting_since`. Los errores no se tragan: detienen el workflow y el README debe instruir cómo asignar `errorWorkflow` en el n8n del cliente.

3. **Contenido detrás de nombres permitidos:** `id`, `inbox_id`, `status` y los timestamps son identificadores, estado y fechas; el correo no debe leer `messages` ni otros campos libres que también puede traer la respuesta. Aclárese que “inbox” significa **`inbox_id`**, no el nombre de la bandeja, que es configurable.

4. **URL oficial:** La documentación oficial confirma el endpoint y los campos de conversaciones: [Conversations List](https://developers.chatwoot.com/api-reference/conversations/conversations-list). La documentación de webhooks describe la configuración por URL: [Add a webhook](https://developers.chatwoot.com/api-reference/webhooks/add-a-webhook); no hay workflow webhook en este kit. El plan exige citar la URL oficial y la versión en el README (Tareas 2–3).

**Objeciones**

- [FORMA] Líneas 156 y 493: precisar “inbox” como `inbox_id` en la descripción, para que no se interprete como el nombre libre de la bandeja. La lista blanca de la línea 105 ya resuelve la precedencia; no es una objeción de fondo.

CRITICA: OK
--- rc=0
