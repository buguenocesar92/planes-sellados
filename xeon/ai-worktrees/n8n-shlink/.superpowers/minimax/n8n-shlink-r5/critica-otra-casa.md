cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T19:08:00-03:00 contexto: git archive HEAD 5e7498c + .superpowers/minimax/n8n-shlink-r5/plan.md
---
1. **Veracidad de la clase:** `enlaces-por-vencer` como `estado` es correcto: resume enlaces que cumplen una condición actual y no depende de un `id` creciente. No hay aviso `nuevo` que deba justificar ese tipo de ID.

2. **Ramas:** `GET /rest/v3/short-urls` es compatible con el flujo si se pagina según la respuesta, se separa la lista `shortUrls` antes del filtro y se evalúa la fecha real del ítem, previsiblemente `meta.validUntil`. El plan contempla Split Out para respuestas anidadas y documentar la paginación, pero no especifica ese campo ni excluye fechas nulas o ya vencidas. La creación también requiere mapear `url_larga`/`slug` del webhook a los campos que espera la API. Los errores HTTP sí quedan expuestos: detienen el workflow y se derivan al `errorWorkflow` del cliente, que el README debe instruir a configurar.

3. **Contenido tras nombre permitido:** sí. `shortCode` puede ser un `customSlug` proporcionado por quien crea el enlace; no necesariamente es un código opaco y puede contener datos personales o texto libre. Incluirlo en el correo no queda protegido por llamarlo “código” ni por la lista blanca.

4. **URL oficial:** los endpoints REST v3 indicados son los pertinentes para crear y listar short URLs. El plan sí obliga a documentar cada ruta con la URL oficial y la versión en el README; la referencia oficial es [Shlink API docs](https://shlink.io/documentation/api-docs/) / [API spec v3](https://api-spec.shlink.io/?version=3). No se pide un evento de Shlink: el webhook es entrante a n8n.

**Objeciones**

- [FONDO] **Tarea 2, `enlaces-por-vencer` (línea 493); Tarea 1, descripción del aviso (líneas 160–164).** El correo necesita `shortCode`, pero Shlink permite slugs personalizados y el workflow de creación acepta `slug?`. Ese valor puede ser dato personal o contenido libre; la regla de minimización no lo resuelve por el nombre del campo. No enviar el slug sin una salvaguarda que descarte o trate los valores personalizados.
- [FORMA] **Tarea 2 (líneas 493–494).** Precisar que el listado se separa desde `shortUrls`, que el filtro lee la ruta real de `validUntil` y que limita el aviso al intervalo desde ahora hasta siete días (excluyendo nulos y vencidos). También explicitar el mapeo de `url_larga`/`slug` a los campos de creación de Shlink.

CRITICA: OBJECIONES
--- rc=0
