Contrasté el plan con `.github/workflows/ci.yml` y `compose.yaml`. Hay dos defectos que impiden construir el kit tal como está escrito, y varios más que dejan decisiones a criterio de un implementador que no las puede tomar.

1. **El test de CI no puede pasar sin modificar el paso de checkout, y el plan prohíbe modificarlo.**
   - En `ci.yml:16-17` el paso empieza con `- name: Descargar el repositorio` y `uses: actions/checkout@v4` va en la línea siguiente, con 8 espacios de sangría.
   - El test calcula `paso = sangria(l[checkout])` (plan:470), o sea 8. Después exige esa misma sangría para `- uses: actions/setup-node@v4` y `- run: node --test …`, que tienen 6. El test falla siempre.
   - Además, si el implementador inserta el paso literalmente «inmediatamente después de `actions/checkout`» (plan:507), lo mete entre `uses:` y su `with:` (`ci.yml:18-19`) y rompe el YAML.
   - **Corrección:** en la Tarea 2, escribir el bloque exacto y permitir de forma explícita reordenar solo las claves del paso de checkout. YAML equivalente:
     ```yaml
           - uses: actions/checkout@v4
             name: Descargar el repositorio
             with:
               fetch-depth: 0

           - uses: actions/setup-node@v4
             with:
               node-version: '22'

           - run: node --test n8n/test/workflows.test.mjs
     ```
     La alternativa es que el test tome la sangría de la línea `-` que abre el paso del checkout, no de la línea `uses:`.

2. **El paso «login» de la Tarea 2 (plan:487) choca con el propio contrato.**
   - El nodo `Login` tendría que mandar usuario y contraseña en el cuerpo. La única fuente posible sería `Config`, con la contraseña en el JSON del workflow, a la vista de cualquier editor y en cada exportación.
   - Luego habría que pasar el token a mano en una cabecera `Authorization`, y el test lo prohíbe (plan:314, regex `/auth/`).
   - **Corrección:** quitar el nodo de login.
     - La credencial `umami-api` es del tipo genérico Bearer: `authentication: genericCredentialType`, `genericAuthType: httpBearerAuth`, `credentials: {"httpBearerAuth": {"name": "umami-api"}}`.
     - El README explica cómo obtener el token una sola vez con `POST /api/auth/login` usando un usuario dedicado, y cómo rotarlo.
     - Antes de sellar, el arquitecto confirma en la documentación de Umami 3.4 que el token no expira. Si expira, el workflow va a «Descartados».
     - Reescribir la línea de la Tarea 2 como: `cron lunes 08:00 → Config → Split Out de sitios → GET /api/websites/{id}/stats → Set Métricas → Aggregate → correo`.

3. **2FA.** `compose.yaml:40` define `TWO_FACTOR_ENCRYPTION_KEY`, así que la instancia tiene segundo factor. El plan no dice qué pasa con el usuario dedicado.
   - **Corrección:** el README indica que el usuario dedicado tiene el rol de solo lectura de Umami (`view-only`, si existe en 3.4), acceso únicamente a los sitios del resumen, y cómo se obtiene su token cuando tiene 2FA. Si con 2FA no se puede obtener un token de API, se documenta la excepción y su riesgo.

4. **La lista blanca del correo rechaza justo los campos del resumen.** `pageviews`, `visitors`, `visits`, `bounces` y un porcentaje de rebote no calzan con `CAMPO_PERMITIDO` (plan:197).
   - Un implementador sin criterio va a fallar el test o va a inventar nombres.
   - **Corrección:** fijar un nodo Set `Métricas` después del HTTP que asigne exactamente:
     - `website_id`
     - `pageviews_count`
     - `visitors_count`
     - `visits_count`
     - `bounces_count`
   - A continuación, un `Aggregate` de campos individuales.
   - El correo usa `.join(', ')` y totales con `reduce`. El rebote se calcula en la expresión del correo como `bounces_count / visits_count` sobre los totales, sin crear un campo `*_rate`, que tampoco está permitido.

5. **La forma de la respuesta de `/stats` en Umami 3.4 no está verificada** (plan:9 dice «verificar»). Hay versiones que devuelven `{pageviews:{value,prev}}` y otras `{pageviews:<n>, …, comparison:{…}}`.
   - **Corrección:** el arquitecto la confirma en la documentación oficial de la API de estadísticas de sitios de Umami (`https://umami.is/docs/api/…`) y escribe en el plan la expresión exacta de cada campo de `Métricas`. Por ejemplo: `={{ $json.pageviews.value ?? $json.pageviews }}`, que no queda prohibida porque `Métricas` no es un `emailSend`.
   - También confirma que los parámetros obligatorios son `startAt` y `endAt` en milisegundos.

6. **La ventana de «últimos 7 días» es ambigua y puede dejar huecos o solapes.**
   - El cron depende de la zona horaria de la instancia; el contenedor usa `TZ: UTC` (`compose.yaml:42`).
   - **Corrección:**
     - `settings.timezone: "America/Santiago"`, y el README dice cómo cambiarlo.
     - `startAt = {{ $now.startOf('day').minus({days: 7}).toMillis() }}`.
     - `endAt = {{ $now.startOf('day').toMillis() - 1 }}`.
     - Ambos como `queryParameters`; sus nombres no chocan con el filtro de plan:314.

7. **La lista de sitios en `Config` no está especificada.** Si el implementador usa Set en un formato antiguo (`parameters.values`) o un `typeVersion` menor que 3.3, la comprobación de «solo literales» del test (plan:370 y 376) se recorre vacía y pasa sin comprobar nada.
   - **Corrección:**
     - `Config` es `n8n-nodes-base.set` con `typeVersion` 3.4 y `parameters.assignments.assignments` con estos campos:
       - `base_url` = `https://REEMPLAZAR`
       - `aviso_para` = `REEMPLAZAR@example.cl`
       - `sitios`, de tipo array, = `["REEMPLAZAR"]`
     - Después, `Split Out` sobre `sitios`.
     - La URL es `={{ $('Config').first().json.base_url }}/api/websites/{{ $json.sitios }}/stats`.
     - Agregar al test un assert de que `Config` usa `assignments`, para que esa comprobación no pueda quedar vacía.

8. **La fila del README para el endpoint es demasiado débil.** El extractor de ruta (plan:441) toma lo que sigue al último `}}`, así que la fila solo tiene que contener `/stats`.
   - **Corrección:** exigir en la Tarea 2 que la fila diga literalmente `/api/websites/{websiteId}/stats` y además contenga `/stats`, con la URL oficial de Umami y «no pagina».

9. **El destino del correo no está fijado.** El plan no dice si el correo sale una vez por sitio o una vez en total.
   - Sin `Aggregate`, `emailSend` manda un correo por cada ítem.
   - **Corrección:** exigir un solo `Aggregate` antes de `emailSend`, para que salga un correo por semana. Si se puede, agregar un assert de que todo camino al correo pasa por un `Aggregate`.

10. **Versión mínima de n8n.** Tanto la credencial genérica `httpBearerAuth` como Set 3.4 con `assignments` dependen de la versión.
    - **Corrección:** el README declara `n8n >= X.Y` cubriendo los dos, con la evidencia de `n8n-nodes-base@X.Y.Z` comprobada en npm o en el repositorio de n8n. El plan no da el valor; tiene que fijarlo el arquitecto, no el implementador.

11. **El texto de «Estado previo (r5)» (plan:42-51) está desordenado.** La «Ronda 2» queda cortada y sus fragmentos aparecen después de las rondas 5 y 4.
    - **Corrección:** reordenar esas líneas, o moverlas a «Crítica del plan», para que el implementador no las lea como reglas activas.

CRITICA: OBJECIONES
