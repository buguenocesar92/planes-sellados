cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T19:10:15-03:00 contexto: git archive HEAD 15a57e5 + .superpowers/minimax/n8n-pretix-r5/plan.md
---
## Checklist

1. **Veracidad de la clase:** `resumen-checkin` sí corresponde a `estado`: es un resumen periódico de conteos. `pedido-nuevo` no cumple `nuevo`: el plan deduplica por `code`, pero Pretix identifica la orden por un código string; la regla exige el `id` numérico creciente del ítem. Debe pasar a `estado` o cambiarse a una fuente que sí proporcione ese ID.

2. **Ramas posibles:** Los dos endpoints existen y `ordering=-datetime` está documentado. Pretix devuelve resultados paginados en un objeto con `results`, `next` y `count`; hay que separar `results` antes de operar sobre órdenes o listas. La regla general de `Split Out` lo permite, aunque la cadena concreta no lo nombra. Los errores HTTP no se tragan: detienen la ejecución; la notificación depende de que el cliente configure el `errorWorkflow`, como indica el plan. No hay reintento para estos avisos.

3. **Contenido tras nombres permitidos:** Los conteos de check-in son agregados. El `code` de una orden, aunque no revele directamente el nombre, es un identificador enlazable con la compra y su titular; no es correcto afirmar sin matices que el correo lleva «sin datos del asistente». El `event` de la respuesta es un slug, pero no debe sustituirse por el título o nombre del evento: las reglas ya prohíben esos contenidos.

4. **URL oficial:** La documentación oficial cubre órdenes, listas de check-in y webhooks (`docs.pretix.eu/dev/api/resources/orders.html`, `.../checkinlists.html`, `.../webhooks.html`). El plan sí exige una fila por endpoint/evento, con URL oficial y versión; debe enlazarse la documentación aplicable a pretix 2026.8.0, no asumir que `/dev` prueba esa versión.

## Objeciones

- **[FONDO]** Líneas 153–156 y 493; regla 85–91: `pedido-nuevo` se declara `nuevo` pero deduplica por `code`, que no es el ID numérico creciente exigido. La regla manda cambiarlo a `estado` si no existe ese ID en la API.
- **[FONDO]** Líneas 77–82 y 493: se elige sondeo porque Pretix no admite cabeceras propias, pero la regla acepta también Basic Auth. La documentación oficial de webhooks de Pretix documenta Basic Auth en la URL; por tanto, con la justificación actual correspondía evaluar el webhook autenticado antes de optar por sondeo.
- **[FONDO]** Líneas 74–76 y 156, 493: el `code` de pedido es un identificador de una compra y puede vincularse con una persona. La lista blanca permite `code`, pero la prohibición de datos personales de terceros no resuelve ese caso, y «sin datos del asistente» lo presenta como si no hubiera dato personal.
- **[FORMA]** Línea 494, junto a la regla 109–110: el workflow de check-in no especifica separar `results` del objeto paginado de Pretix. La regla general permite inferir el `Split Out`, pero nombrar `results` en la cadena evitaría que se implemente el correo directamente sobre el sobre de paginación.

CRITICA: OBJECIONES
--- rc=0
