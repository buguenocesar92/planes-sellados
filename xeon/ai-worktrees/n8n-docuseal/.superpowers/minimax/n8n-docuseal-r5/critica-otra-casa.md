cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T19:12:34-03:00 contexto: git archive HEAD 8d27d73 + .superpowers/minimax/n8n-docuseal-r5/plan.md
---
1. **Clase e ID:** Ambos avisos son webhooks y `clase: evento` corresponde. No hay ningún `nuevo` en el kit actual; si se cambia a sondeo, la API documenta IDs de submission numéricos y el cursor `after` basado en ID, por lo que `nuevo` sería válido para esos ítems.
2. **Ramas y errores:** Los eventos `submission.completed`, `form.declined` y `submission.expired` están documentados oficialmente. La lista de submissions devuelve `data` y `pagination`; el flujo debe separar `data` y seguir `pagination.next`/`after` si pagina. Los errores HTTP no se tragan: la ejecución falla y el README pide configurar `errorWorkflow`. Hay, no obstante, una incompatibilidad de credenciales detallada abajo.
3. **Datos del correo:** IDs, estado y fechas son campos estructurados; nombres de plantilla, datos del firmante y contenido del webhook pueden ser texto libre o datos personales y no deben incluirse. “Plantilla” debe resolverse como `template_id`, no como nombre. El correo al emisor queda sujeto a `aviso_para` y a la precedencia indicada en Tarea 2; no se debe extraer su correo del payload.
4. **Documentación oficial:** El plan exige URL oficial por ruta/evento y versión en el README (Tareas 2–3), y exige verificar contra la versión fijada. La API y esos eventos constan en documentación oficial de DocuSeal; debe citarse la documentación correspondiente a 3.3.2, no solo una referencia sin versión.

**Objeciones**

- [FONDO] **Credencial API ausente en `kit.json`** (Reglas del carril, líneas 131–132; Tarea 1, líneas 147–150; Tarea 2, líneas 500–502). Los workflows deben hacer `HTTP Request` con `docuseal-api`, pero `kit.json` solo declara `docuseal-smtp` y `docuseal-webhook`. Además, el test exige que toda credencial referenciada esté declarada. Así no se puede cumplir el contrato; el plan debe permitir añadir `docuseal-api` a `credenciales`.

CRITICA: OBJECIONES
--- rc=0
