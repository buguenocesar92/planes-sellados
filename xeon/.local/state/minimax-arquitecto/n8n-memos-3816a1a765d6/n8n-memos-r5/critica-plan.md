La revisión del plan está terminada. Leí el plan entero y lo comparé con `compose.yaml`, `docs/INTEGRACIONES.md` y `docs/SOURCES.md`. Confirmé que no existen `n8n/` ni `.github/workflows/`. No edité nada.

## Objeciones

1. **El test no comprueba nada propio de este kit, así que un workflow mal hecho pasa en verde.** `plan.md:161-476` solo trae el test común, que no revisa nada específico de los workflows de `sincronizacion`. Pasarían todos estos casos, que contradicen `plan.md:155` y `docs/INTEGRACIONES.md:4`:
   - un `bitacora-despliegue.json` que crea la nota con `visibility: PUBLIC`;
   - uno que no pone `#despliegue`;
   - uno que no valida los campos;
   - uno cuyo webhook escucha en `GET`.

   El caso de `PUBLIC` filtra datos de despliegue a todos los usuarios de Memos.
   **Corrección:** añadir al literal de la Tarea 1, al final de `workflows.test.mjs`, este test. Va en el mismo archivo porque el test de CI exige un único `node --test n8n/test/workflows.test.mjs`:
   ```js
   test('bitacora-despliegue.json: POST privado con etiqueta, webhook POST validado y con respuesta', () => {
     const w = leer('bitacora-despliegue.json');
     const hook = w.nodes.find((n) => n.type === 'n8n-nodes-base.webhook');
     assert.equal(hook.parameters?.httpMethod, 'POST');
     assert.equal(hook.parameters?.responseMode, 'responseNode');
     const http = w.nodes.filter((n) => n.type === 'n8n-nodes-base.httpRequest');
     assert.equal(http.length, 1);
     assert.equal(http[0].parameters?.method, 'POST');
     assert.match(String(http[0].parameters?.url), /\/api\/v1\/memos$/);
     const cuerpo = JSON.stringify(http[0].parameters);
     assert.match(cuerpo, /PRIVATE/);
     assert.doesNotMatch(cuerpo, /PUBLIC|PROTECTED/);
     assert.match(cuerpo, /#despliegue/);
     const validacion = w.nodes.filter((n) => ['n8n-nodes-base.if', 'n8n-nodes-base.filter'].includes(n.type)).map((n) => n.name);
     assert.ok(validacion.length > 0, 'falta el nodo de validación');
     const sinValidar = alcanzables(w, [hook.name], new Set(validacion));
     assert.ok(!sinValidar.has(http[0].name), 'el POST se alcanza sin validar');
     assert.ok(w.nodes.filter((n) => n.type === 'n8n-nodes-base.respondToWebhook').length >= 2, 'respuesta 400 (inválido) y 201 (creado)');
   });
   ```

2. **Las respuestas del webhook no están definidas.** `plan.md:486` no dice `httpMethod`, y el Webhook de n8n escucha en `GET` por defecto. Tampoco dice `responseMode`; el modo por defecto (`onReceived`) responde 200 antes del POST a Memos. Así el emisor nunca se entera de un fallo y no puede reintentar, contra `docs/INTEGRACIONES.md:4` («Gestionar duplicados y reintentos en el emisor»).
   **Corrección:** escribir en la Tarea 2:
   - **Webhook:** `httpMethod: "POST"`, `authentication: "headerAuth"` con la credencial `memos-webhook` y `responseMode: "responseNode"`.
   - **`IF` válido:**
     - salida `true` → `HTTP Request` → `Respond to Webhook` con código 201 y `respondWith: "json"`, cuerpo literal `{"ok":true}`. No debe devolver la nota de Memos, porque trae `content` y `creator`.
     - salida `false` → `Respond to Webhook` con código 400 y cuerpo literal `{"ok":false}`.
   - **Error HTTP:** sin `onError`. La ejecución falla, n8n devuelve 5xx y el emisor reintenta.

3. **«Validar campos» es ambiguo y deja abierta la inyección en la nota.** `plan.md:486` no define reglas. `proyecto`, `version`, `resultado` y `enlace` vienen del cliente y terminan en el Markdown de Memos. Sin reglas se cuelan saltos de línea, etiquetas falsas, enlaces `javascript:` o textos enormes.
   **Corrección:** en el `IF`, con todas las condiciones en AND y `typeValidation: strict`:
   - `{{ $json.body.proyecto }}` cumple `^[A-Za-z0-9._-]{1,64}$`;
   - `{{ $json.body.version }}` cumple `^[A-Za-z0-9._+-]{1,64}$`;
   - `{{ $json.body.resultado }}` está en `exito|fallo`;
   - `{{ $json.body.enlace }}` cumple `^https://[^\s<>()\[\]"']{1,500}$`.

   El README debe documentar este contrato del payload.

4. **El cuerpo JSON se puede romper con concatenación.** El plan no dice cómo armar el cuerpo del POST. Si el constructor usa `jsonBody` con interpolación de texto (`"content": "{{ ... }}"`), una comilla o un salto de línea rompen el JSON.
   **Corrección:** `sendBody: true`, `contentType: "json"`, `specifyBody: "json"` y esta expresión única:
   ```
   ={{ JSON.stringify({ content: '#despliegue ' + $json.body.proyecto + ' ' + $json.body.version + ' ' + $json.body.resultado + '\n' + $json.body.enlace, visibility: 'PRIVATE' }) }}
   ```
   `JSON.stringify` solo está prohibido en `emailSend`, así que aquí se puede usar.

5. **La API de Memos 0.31.0 queda sin confirmar, y quien construye no tiene criterio.** `plan.md:9` marca «verificar», y el repo solo cita fuentes de despliegue (`docs/SOURCES.md:2-11`), ninguna de la API.
   **Corrección:** fijar en el plan:
   - **Fuente:** `https://github.com/usememos/memos/blob/v0.31.0/proto/api/v1/memo_service.proto` para `CreateMemo` → `POST /api/v1/memos`, campos `content` y `visibility`, enum `PRIVATE`.
   - **Autenticación:** token de acceso con `Authorization: Bearer`, es decir `authentication: genericCredentialType` y `genericAuthType: httpBearerAuth`.
   - **Plan B:** si no se confirma, se aplica `plan.md:128`. Se quita el workflow y se lista en «Descartados»; quedan cero workflows, así que el kit no se entrega y se reporta.

   La fila del README para `/api/v1/memos` debe llevar esa URL de la etiqueta `v0.31.0`.

6. **La CI está descrita como edición de un archivo que no existe.** `plan.md:506-507` dice «en el primer job, inmediatamente después de `actions/checkout`, insertar… No toques otros pasos», pero `.github/workflows/` no existe. Quien construye tiene que inventar `on`, `permissions`, `runs-on` y el job.
   **Corrección:** dar el contenido literal de `.github/workflows/n8n.yml`:
   ```yaml
   name: n8n
   on:
     push:
       paths: ['n8n/**', '.github/workflows/n8n.yml']
     pull_request:
       paths: ['n8n/**', '.github/workflows/n8n.yml']
   permissions:
     contents: read
   jobs:
     contrato:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: '22'
         - run: node --test n8n/test/workflows.test.mjs
   ```

7. **La plantilla arrastra reglas que no aplican y meten ruido.** `plan.md:16-51`, `:74`, `:85-127` y `:492` hablan de avisos, clases, `memos-smtp`, `aviso_para`, `Wait` y deduplicación. El kit tiene un solo workflow `sincronizacion`, y `memos-smtp` no está en `kit.json`: si se añade un `emailSend`, el test falla por credencial no declarada.
   **Corrección:** añadir en la Tarea 2 esta línea explícita: «Este kit no lleva `emailSend`, `Remove Duplicates`, `Wait` ni `aviso_para`. `Config` solo tiene `base_url: https://REEMPLAZAR.example.cl`. La sección "Estado previo" no aplica: `n8n/` no existe.»

8. **Lo que pide la Tarea 3 no se puede verificar.** Su comando (`plan.md:536`) solo busca 4 cadenas con grep, y la Tarea 2 ya las garantiza. La prosa exigida en `plan.md:519-530` puede quedar sin escribir: rotación y permiso mínimo del token, generación del secreto del header, reintentos en el emisor, cómo probar el rechazo con otro usuario (`docs/INTEGRACIONES.md:4`) y `errorWorkflow`.
   **Corrección:** cambiar el grep de la Tarea 3 a:
   ```
   bash -c "for p in errorWorkflow memos-webhook memos-api PRIVATE '#despliegue' 'openssl rand' 'otro usuario' reintent; do grep -qF -- \"\$p\" n8n/README.md || exit 1; done"
   ```
   Y exigir en el texto que el README diga cómo generar el secreto del header con `openssl rand -hex 32` y cómo debe reintentar el emisor ante un 5xx.

9. **El README no documenta el webhook.** El test de `plan.md:428-446` solo exige filas para rutas de `HTTP Request`. El evento entrante (ruta del webhook, cabecera, payload) puede quedar sin documentar, y eso es justamente lo que configura el emisor.
   **Corrección:** en la Tarea 2, exigir una fila `| webhook bitacora-despliegue (POST, cabecera de memos-webhook) | — | payload {proyecto, version, resultado, enlace} |`. Comprobarla añadiendo `assert.match(readme, /webhook.*bitacora-despliegue/i)` al test de README.

CRITICA: OBJECIONES
