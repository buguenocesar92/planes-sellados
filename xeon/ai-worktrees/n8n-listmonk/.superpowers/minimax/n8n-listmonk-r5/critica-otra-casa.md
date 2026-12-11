cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:59:17-03:00 contexto: git archive HEAD a4dc6e3 + .superpowers/minimax/n8n-listmonk-r5/plan.md
---
1. **Veracidad de clase:** `alta-suscriptor` es sincronización y no lleva clase. `campana-terminada` no encaja en `nuevo`: el aviso trata de campañas que **pasan a `finished`**, aunque fueran creadas antes. Su `id` sí es numérico y `SERIAL` en v6.2.0, pero identifica la creación, no cuándo cambia el estado. Según las reglas del plan, debe ser `estado` o definir una señal fiable del cambio. Fuentes: [esquema v6.2.0](https://github.com/knadh/listmonk/blob/v6.2.0/schema.sql), [API de campañas](https://github.com/knadh/listmonk/blob/v6.2.0/docs/docs/content/apis/campaigns.md).

2. **Ramas posibles:** `GET /api/campaigns?status=finished` es una ruta válida; la respuesta contiene `data.results` y paginación (`page`, `per_page`, `total`), así que hay que dividir `data.results` antes de filtrar. Los errores normales de HTTP sí terminan la ejecución. Pero la rama “409 si existe → éxito” de `POST /api/subscribers` no puede ejecutarse con las reglas actuales: se prohíbe tanto ignorar errores como conectar salidas de error fuera del patrón de salud. Además, la documentación v6.2.0 no confirma ese 409.

3. **Datos detrás de nombres permitidos:** `id`, `status`, fechas y `sent` son valores estructurados; la respuesta también incluye `name`, `subject`, `body` y nombres de listas, que son contenido libre. La precedencia de la Tarea 2 prohíbe enviar el nombre de campaña, pero la descripción de `kit.json` aún lo promete. Para el alta, `correo` y `nombre` son datos personales necesarios para la operación; `consentimiento: true` solo es una afirmación del emisor y el plan no prevé conservar su origen ni evidencia.

4. **URL oficial:** las rutas y formas de respuesta están documentadas en las fuentes oficiales de la etiqueta v6.2.0: [campañas](https://github.com/knadh/listmonk/blob/v6.2.0/docs/docs/content/apis/campaigns.md), [suscriptores](https://github.com/knadh/listmonk/blob/v6.2.0/docs/docs/content/apis/subscribers.md) y [autenticación/respuestas](https://github.com/knadh/listmonk/blob/v6.2.0/docs/docs/content/apis/apis.md). La autenticación descrita es válida. El README debe citar esas URLs versionadas: el test solo comprueba que haya una URL HTTPS y una fila con la ruta, no que la URL sea la documentación oficial correcta.

**Objeciones**

- [FONDO] **Tarea 1, líneas 152–167; Tarea 2, líneas 493–496:** `campana-terminada` se etiqueta `nuevo`, pero avisa de un cambio de estado en campañas ya creadas. Un dedupe incremental por `id` puede descartar una campaña antigua que acaba de terminar; corresponde `estado` o una señal de cambio apropiada.
- [FONDO] **Tarea 2, líneas 493 y 501–503; reglas, líneas 68–70:** se exige tratar el 409 como éxito, pero se prohíben las salidas de error y los modos que permitirían inspeccionarlo. La API v6.2.0 tampoco documenta ese caso de duplicado ni el 409; el flujo no tiene una alternativa definida.
- [FONDO] **Tarea 1, `kit.json`, línea 161; Tarea 2, línea 496:** la precedencia resuelve el nombre en la descripción de la Tarea 2, pero no autoriza explícitamente corregir la descripción literal de `kit.json`, que sigue prometiendo el nombre de campaña aunque la lista blanca lo prohíbe.
- [FONDO] **Tarea 2, líneas 493 y 496; reglas, líneas 114–115:** el flujo exige un booleano `consentimiento: true`, pero no especifica origen ni evidencia del consentimiento para el alta de suscriptores. Un booleano afirmado por el emisor no permite auditarlo por sí solo.
- [FORMA] **Tarea 1, `kit.json`, línea 163; reglas, líneas 106–110:** aunque se corrija el flujo y el README, también debe actualizarse la descripción de `kit.json` para que describa el correo real permitido.
- [FORMA] **Tarea 1, test, líneas 435–454:** el test no comprueba que la URL citada sea de listmonk ni que apunte a la versión fijada; aceptaría una URL HTTPS ajena con la ruta adecuada.

CRITICA: OBJECIONES
--- rc=0
