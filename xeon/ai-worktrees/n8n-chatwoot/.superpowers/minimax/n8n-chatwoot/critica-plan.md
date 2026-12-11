**Crítica del plan `n8n-chatwoot`**

Revisé el plan contra el repo: `compose.yaml:36` (Chatwoot v4.18.0-ce), `docs/FLUJO-COMERCIAL.md:10`, `.github/workflows/ci.yml:11-41`, el script `verificar.sh` y el formato de referencia en `hefesto-bundle/n8n/workflows/`. El plan también contradice ese formato: la referencia usa credenciales `{id, name}`, el plan solo `{name}`. La contradicción es deliberada y está bien.

Objeciones:

1. **La verificación de la Tarea 2 falla siempre.** El test de `plan.md:221-224` lee `n8n/README.md` con `readFileSync`, pero el README se crea recién en la Tarea 3. `bash $S/verificar.sh n8n-chatwoot 2 'node --test …'` sale ≠0 aunque los workflows estén bien. El constructor quedará bloqueado o tocará el test.
   **Corrección:** pasar la creación de `n8n/README.md`, con la tabla `nodo | typeVersion | URL` completa, a la Tarea 2. La Tarea 3 queda solo para completar el resto del README y la CI.

2. **`conversacion-nueva.json` no tiene especificada su cadena de nodos.** `plan.md:236` repite el texto de `kit.json` ("webhook conversation_created (…) pasa a sondeo…"). Un constructor literal puede crear un nodo Webhook o un sondeo sin paginación ni `Split Out`.
   **Corrección:** escribir la cadena exacta:
   - Schedule Trigger cada 5 min
   - `Config`
   - `HTTP Request` GET `{{$('Config')…url_base}}/api/v1/accounts/{{account_id}}/conversations?status=all&assignee_type=all` (verificar que `status=all` exista en la doc v4.18), con paginación por `page`
   - `Split Out data.payload`
   - `Filter` por creación reciente (ver objeción 3)
   - `Remove Duplicates` (previous executions) con clave `{{$json.id}}`
   - `emailSend`

   Además, prohibir explícitamente el nodo Webhook en este archivo.

3. **La primera corrida inunda de correos y el sondeo pierde conversaciones.** `Remove Duplicates` por id no tiene historial en la primera ejecución: avisa de todas las conversaciones de la primera página o de todas las páginas. Con el `status` por defecto (`open`) se pierden las nuevas en `pending` (bandejas con bot).
   **Corrección:**
   - Antes de deduplicar, un `Filter` con `created_at` posterior a `$now.minus({minutes: <ventana_min en Config>})`. `created_at` viene en epoch segundos (verificar en la doc): comparar con `DateTime.fromSeconds($json.created_at)`.
   - Pedir `status=all`, o documentar qué estados se vigilan.

4. **Las unidades de `waiting_since` no están definidas.** En Chatwoot ese campo es un timestamp unix y queda en `null` o 0 cuando la conversación no espera respuesta (verificar). `plan.md:237` y `:47` solo dicen `$now.minus(...)`. Comparar un entero con un DateTime falla en silencio o deja pasar todo.
   **Corrección:**
   - Filtro con dos condiciones: `{{$json.waiting_since}}` existe y > 0, y `{{DateTime.fromSeconds($json.waiting_since)}}` es anterior a `{{$now.minus({hours: $('Config').item.json.umbral_horas})}}`.
   - El umbral va en `Config`, no fijo en 2 h.

5. **No hay tope a la paginación.** Si la condición de parada está mal (por ejemplo, la forma de `data.payload` no es la esperada), el sondeo cada 5 min hace bucles de peticiones contra Chatwoot.
   **Corrección:** exigir `limitPagesFetched: true` y `maxRequests` (p. ej. 20) en la opción de paginación, más un test: todo `httpRequest` con `options.pagination` tiene `limitPagesFetched === true`.

6. **Los tests pasan con workflows semánticamente incorrectos.** Las reglas «avisos solo GET», «Remove Duplicates antes del correo» y «Filter para antigüedad» (`plan.md:41-47`) no tienen test. Un workflow Schedule → Email con dos nodos pasa toda la suite.
   **Corrección:** añadir tests:
   - Para cada workflow con `tipo: 'aviso'` en `kit.json`, todo `httpRequest` tiene `parameters.method` `undefined` o `'GET'` (n8n omite el valor por defecto).
   - Existe un `n8n-nodes-base.removeDuplicates` con `operation: 'removeItemRepeatedInPreviousExecutions'`, y está conectado aguas arriba del `emailSend` (recorrer `connections`).
   - Una aserción de estructura por archivo:
     - `conversacion-nueva`: scheduleTrigger + httpRequest + splitOut + filter + removeDuplicates + emailSend, y ningún `webhook`.
     - `sin-respuesta`: los mismos más `filter`.

7. **Destinatario sin restricción.** `plan.md:185-186` solo exige que `toEmail` sea una expresión y lo excluye del chequeo de minimización. `={{ $json.meta.sender.email }}` pasa el test y envía el aviso al contacto, lo que expone datos a un tercero y contradice el diseño.
   **Corrección:** `assert.match(String(n.parameters?.toEmail), /\$\('Config'\)\.(item|first\(\))\.json\.aviso_para/)`.

8. **La lista negra de minimización tiene huecos.** El payload de conversación de Chatwoot trae `last_non_activity_message` (texto del último mensaje), `custom_attributes` y datos de contacto. Además, `{{ $json.toJsonString() }}` vuelca todo y no lo captura la regex de `plan.md:189`.
   **Corrección:** agregar a la regex `last_non_activity_message|custom_attributes|contact|toJsonString|\$input\.all`.

9. **`pinData` y `staticData` exportados pueden filtrar datos reales.** Si el constructor exporta desde un n8n con ejecuciones de prueba, `pinData` lleva conversaciones reales con PII (Ley 21.719) y ningún test lo impide.
   **Corrección:** test por archivo:
   - `assert.ok(!w.pinData || Object.keys(w.pinData).length === 0)`
   - `assert.ok(w.staticData == null)`
   - `w.meta?.instanceId` ausente, para no dejar huella de la instancia.

10. **Credencial declarada que no se usa.** Con el sondeo ya decidido, `chatwoot-webhook` en `kit.json` (`plan.md:72`) queda sin uso y el README pedirá crearla. Eso es superficie inútil y no se puede corregir después, porque `plan.md:54` solo permite quitar workflows de `kit.json`.
    **Corrección:** quitar `chatwoot-webhook` del `kit.json` literal, o añadir un test: toda credencial declarada la usa algún workflow.

11. **Una regla imposible confunde al constructor.** `$getWorkflowStaticData('global')` en expresiones (`plan.md:50-51`) no está disponible fuera del nodo Code. Ningún workflow de esta tanda lo necesita.
    **Corrección:** borrar esa frase.

12. **La afirmación sobre los webhooks de Chatwoot no tiene evidencia.** "Chatwoot solo admite URL, sin cabecera" (`plan.md:78`) se da por hecho sin URL de la doc v4.18, y la regla `plan.md:52-53` exige citar la doc.
    **Corrección:** que el README cite la URL oficial que respalda pasar a sondeo, en la tabla de endpoints/eventos.

13. **El test del README es débil (menor).** `readme.includes(t)` (`plan.md:223`) pasa si el tipo aparece en cualquier parte del texto, no en la tabla.
    **Corrección:** exigir una fila con `| ${t} |` seguida de un `typeVersion` numérico, y comprobar que ese número coincide con `n.typeVersion` del nodo.

CRITICA: OBJECIONES
