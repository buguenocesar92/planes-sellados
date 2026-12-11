**Crítica del plan `n8n-pretix-r7`: 7 objeciones**

Contrastado con el código real. `compose.yaml:54` fija `pretix/standalone:2026.8.0@sha256:…`. `docs/INTEGRACIONES.md:6` solo habla de un «token limitado». En `.github/workflows/ci.yml:16-21` el checkout está en las líneas 16-17, su `with:`/`fetch-depth: 0` en 18-19 y `setup-python@v5` en la 21, así que el punto de inserción de CI es correcto. Las mutaciones de `mutar.sh` sí detectan lo que dicen detectar. Estas son las objeciones:

1. **Zona de cobros: los tests pasan aunque la ventana y los montos estén mal.** El test «filtro de cobros» (plan:554-557) solo comprueba:
   - que `Ventana` tenga los nombres `desde` y `hasta`, no sus valores;
   - que `total` contenga la subcadena `=== 'p'`.

   Varios errores pasarían en verde:
   - `desde = $now.minus({minutes: 10})`, que no está alineada y produce solape o hueco, es decir, montos duplicados o perdidos;
   - `total` sumando todos los pedidos con un comentario `/* === 'p' */`;
   - `count` sin filtrar.

   Tampoco se comprueba la condición `ventana` del Filter (solo la de estados, plan:555) ni la regla del disparador: si se usa `*/5` las ventanas se repiten y el mismo pedido se informa dos veces.
   **Corrección:** en ese test, `deepEqual` exacto de:
   - `nodo('Ventana').parameters.assignments.assignments` (name, value, type) con las expresiones de plan:674-675;
   - `nodo('Resumen')…assignments` con las cuatro expresiones de plan:694-698 e `includeOtherFields === false`;
   - `nodo('En ventana y vigentes').parameters.conditions.conditions.map(c => c.leftValue)` con las dos expresiones de plan:688-689;
   - `nodo('Cada 10 min').parameters.rule`, igual a `{"interval":[{"field":"cronExpression","expression":"0 */10 * * * *"}]}`;
   - `nodo('Juntar').parameters.options.keepMissing === true`.

   Además, añadir a `mutar.sh` los casos `ventana-movil` (`desde` = `={{ $now.minus({minutes:10}).toISO() }}`) y `total-todos` (quitar `$json.status[i] === 'p' ?` del reduce), con sus dos verificaciones `--rojo` en la Tarea 2.

2. **El test «forma importable» no comprueba lo que n8n necesita para importar.** Ni el plan ni el test (plan:278-299) exigen `position` en cada nodo ni `id` en cada assignment de los Set 3.4, y la cadena de la Tarea 2 no los menciona. Un constructor literal puede omitirlos. Sin `position` el lienzo de n8n falla al importar, y sin `id` las assignments no se editan bien en la interfaz.
   **Corrección:** añadir al test:
   - `for (const n of w.nodes) assert.ok(Array.isArray(n.position) && n.position.length === 2 && n.position.every(Number.isFinite), \`${n.name}: position [x,y]\`)`;
   - para cada nodo `set`: `assignments.assignments.every(a => typeof a.id === 'string' && a.id)`.

   En la Tarea 2, decir explícitamente: «cada nodo con `position: [x, y]` (x creciente de 220 en 220) y cada assignment con un `id` único».

3. **Las `typeVersion` dependen de la palabra del arquitecto y nadie puede reproducirlas.** La versión 1.64.0 de `n8n-nodes-base` se da por «comprobada» (plan:651-655, 588), pero el plan no trae un comando que el constructor o el revisor puedan repetir. Si `filter` 2.2 o `if` 2.2 no existieran en 1.64.0, el test literal fijaría versiones que una instancia 1.64 no carga y aun así pasaría.
   **Corrección:** añadir en la Tarea 2 un comando de verificación que descargue el paquete en un directorio temporal vacío (`npm pack n8n-nodes-base@1.64.0` y luego `tar xzf`). Debe hacer grep de la versión en `dist/nodes/Filter/V2/FilterV2.node.js`, `dist/nodes/If/V2/IfV2.node.js`, `dist/nodes/Set/v2/SetV2.node.js` (o la ruta real), `HttpRequestV3.node.js`, `ScheduleTrigger.node.js` y `EmailSendV2.node.js`, y guardar el resultado con `verificar.sh`. Si alguna versión no aparece, el constructor para con `bloqueo.md`.

4. **`resumen-checkin` puede enviar `null/null` en silencio.** Si en 2026.8 la lista no trae `checkin_count` o `position_count`, `keepMissing: true` (plan:723) produce `id: null/null` en el correo y el test sigue en verde. La salida «parar con `bloqueo.md`» (plan:664) depende de que el constructor lea la doc.
   **Corrección:**
   - añadir entre `Separar listas` y `Juntar` un `Filter` (`filter` 2.2), por ejemplo `Con conteos`, con la condición `={{ typeof $json.checkin_count === 'number' && typeof $json.position_count === 'number' }}`, y un test que exija ese nodo en ese orden;
   - mover el `Aggregate` (y en consecuencia `keepMissing`) para que quede después;
   - en el README, la URL exacta de la doc de la versión 2026.8 (no la de la doc «actual») que muestra esos dos campos.

5. **Retención de datos sin cerrar del todo (Ley 21.719, zona de cobros).** Se fijan `saveDataSuccessExecution` y `saveDataErrorExecution` en `none`, pero no `saveExecutionProgress`. Si el cliente tiene `EXECUTIONS_DATA_SAVE_ON_PROGRESS=true`, la respuesta de `Pedidos` (estado, total y fecha por pedido) queda persistida en mitad de la ejecución y sobrevive si el proceso se cae.
   **Corrección:** en «Reglas del carril» (plan:92-95), añadir `settings.saveExecutionProgress: false`, y en el test (plan:285-289), `assert.equal(w.settings?.saveExecutionProgress, false)`.

6. **Reglas de plantilla que no aplican y confunden a un constructor literal.** Varios pasajes de la plantilla común no aplican a este kit:
   - «Estado previo (r6)», plan:36-72: `Remove Duplicates`, «si `n8n/` ya existe», webhooks, `salud`, `Wait`;
   - plan:104-111 y 151-156: webhooks y la regla «falla dos veces seguidas»;
   - plan:741-745: un tipo de autenticación «header, básica o bearer» a elegir.

   Esto contradice la cadena exacta de la Tarea 2 (solo `httpHeaderAuth`, sin `Wait` ni webhook). Si un paso queda ambiguo, el constructor puede añadir nodos fuera de `VERSIONES`, y el test fallaría en «typeVersion fijadas».
   **Corrección:** añadir al principio de la Tarea 2: «Para este kit mandan solo la cadena exacta y el test. Las reglas sobre webhook, salud, `Remove Duplicates` y `Wait` de la plantilla no aplican y no se crean esos nodos.»

7. **Enrutamiento de la construcción y de la confirmación, contradictorio.**
   - plan:3 dice «Constructor: subagente `implementador-tdd` (Sonnet)». El flujo vigente (`~/.claude/CLAUDE.md`, «Flujo único») delega la construcción con `minimax-construye.sh`, y las reglas del propio plan (plan:80) hablan de `verificar.sh` y de MiniMax.
   - plan:921 dice «la confirma Gemini o Claude», mientras plan:3 cita la orden de César del 10-dic: «solo Claude Opus + modelos baratos».

   **Corrección:** fijar un solo constructor y una sola casa de confirmación, coherentes con la orden del 10-dic. Por ejemplo: «Construye `minimax-construye.sh n8n-pretix-r7`; confirma la zona sensible Claude Opus.» Quitar la mención a Gemini o justificarla.

CRITICA: OBJECIONES
