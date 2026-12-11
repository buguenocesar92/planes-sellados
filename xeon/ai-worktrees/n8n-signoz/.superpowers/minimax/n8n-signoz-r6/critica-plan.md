Contrasté el plan con la rama `feature/n8n-workflows`. El kit ya está construido: existen `n8n/kit.json`, `n8n/workflows/alerta.json`, `n8n/workflows/salud.json`, `n8n/README.md` y los pasos de CI. El test literal del plan detecta bien casi todo lo que hoy incumplen los archivos. Los problemas están en lo que el test no prueba y en instrucciones que, ejecutadas al pie de la letra, contradicen el estado real.

## Objeciones

1. **La Tarea 2 pide insertar en CI unos pasos que ya existen.** `.github/workflows/ci.yml:21-25` ya tiene `setup-node@v4` con `node-version: '22'` y `- run: node --test n8n/test/workflows.test.mjs` justo después del checkout (`ci.yml:16-19`). Si el implementador los "inserta", quedan duplicados, y el test sigue pasando porque cuenta archivos (`conTest.length === 1`), no pasos.
   **Corrección:** reemplazar el párrafo de CI de la Tarea 2 por: «`ci.yml:21-25` ya cumple; no tocar `.github/`. Solo se verifica con el test».

2. **El comentario del rojo de la Tarea 1 es falso.** Dice «aún no hay `n8n/workflows/`», pero la carpeta existe. El rojo real viene de que falta `clase` en `n8n/kit.json:10-19`, de que no está `saveDataErrorExecution` (`alerta.json:126-130`, `salud.json:300-304`), del orden de `Config` en `alerta`, de que el correo lee `labels`, y de que el README no tiene `EXECUTIONS_DATA_MAX_AGE=<n>`.
   **Corrección:** cambiar el texto a «rojo: `kit.json` sin `clase` y workflows sin `saveDataErrorExecution`». Además, decir explícitamente que `n8n/kit.json` se reemplaza por el literal, porque el actual no cumple.

3. **En `alerta.json`, mover `Config` rompe el flujo sin que el test lo note.** Hoy el orden es `Webhook SigNoz → Una por alerta → Config` (`alerta.json:90-123`). El test exige `Config` justo después del disparador (línea 384 del test). Si se mueve sin más, `Split Out` con `fieldToSplitOut: body.alerts` (`alerta.json:27`) recibe solo los campos de `Config` y falla en ejecución. El test, que es solo estructural, pasa igual.
   **Corrección:** fijar la cadena `Webhook SigNoz → Config (includeOtherFields: true) → Una por alerta (Split Out body.alerts) → …`. Así el Split Out descarta `headers`, que trae la `authorization` Basic.

4. **El hallazgo r6 (severidad normalizada con Switch) no tiene especificación ejecutable ni test.** Tres campos que el plan manda poner en el correo no pasan la lista blanca `CAMPO_PERMITIDO`:
   - `fingerprint` no está en la lista.
   - `startsAt` no calza con `_at` porque le falta el guion bajo.
   - `$json.labels.severity` se lee como el campo `labels`.

   El plan no dice cómo renombrarlos, y nada comprueba el Switch, el «otra» ni que `alertname` desaparezca del asunto (`alerta.json:71,73`).
   **Corrección para la Tarea 2:**
   - **Cadena:** `… → Una por alerta → Normalizar (Set, includeOtherFields: false: alerta_id={{ $json.fingerprint }}, estado={{ $json.status }}, inicio_at={{ $json.startsAt }}, sev_origen={{ $json.labels.severity }}) → Severidad (Switch, 4 reglas equals sobre sev_origen: critical|error|warning|info, options.fallbackOutput: "extra") → 5 Set «Sev <valor>» (includeOtherFields: true, severidad literal, «otra» en el fallback) → Avisar alerta`.
   - **Correo:** asunto `=SigNoz {{ $json.estado }} {{ $json.severidad }} {{ $json.alerta_id }}` y cuerpo con `alerta_id`, `estado`, `severidad`, `inicio_at` y `panel_url` de `Config`.

   **Agregar al test (literal):**
   ```js
   test('alerta.json: severidad normalizada por Switch y correo solo con alerta_id, estado, severidad, inicio_at', () => {
     const w = leer('alerta.json');
     const sw = w.nodes.filter((n) => n.type === 'n8n-nodes-base.switch');
     assert.equal(sw.length, 1, 'un Switch de severidad');
     const p = JSON.stringify(sw[0].parameters);
     for (const v of ['critical', 'error', 'warning', 'info']) assert.match(p, new RegExp(`"rightValue":"${v}"`));
     assert.equal(sw[0].parameters?.options?.fallbackOutput, 'extra');
     const salidas = w.connections[sw[0].name]?.main ?? [];
     assert.equal(salidas.length, 5); assert.ok(salidas.every((r) => (r ?? []).length === 1));
     const sev = salidas.map((r) => w.nodes.find((n) => n.name === r[0].node));
     const lits = sev.map((n) => (n.parameters?.assignments?.assignments ?? []).find((a) => a.name === 'severidad')?.value);
     assert.deepEqual([...lits].sort(), ['critical', 'error', 'info', 'otra', 'warning']);
     const mail = w.nodes.find((n) => n.type === 'n8n-nodes-base.emailSend');
     const campos = [...JSON.stringify([mail.parameters.subject, mail.parameters.text]).matchAll(/\$json\.(\w+)/g)].map((m) => m[1]);
     for (const c of campos) assert.ok(['alerta_id', 'estado', 'severidad', 'inicio_at'].includes(c), `correo lee ${c}`);
     for (const c of ['alerta_id', 'estado', 'severidad']) assert.ok(campos.includes(c), `correo sin ${c}`);
   });
   ```
   Además, verificar en la doc de SigNoz v0.146.0 que cada alerta del payload trae `fingerprint`. Si no lo trae, aplicar la regla de «Descartados» o usar el id que indique la doc.

5. **El README actual contradice el plan, y la Tarea 3 no enumera qué corregir.**
   - `n8n/README.md:11-12` permite el modo «de fecha», que el plan prohíbe (líneas 98-99 del plan).
   - `README.md:18` y `:30` anuncian «nombre» y `labels.alertname` en el correo.
   - `README.md:70` no tiene `EXECUTIONS_DATA_MAX_AGE=<n>`, así que el test de retención falla.
   - Las URL de las filas `:29` y `:31` apuntan a `blob/main`, no a la versión fijada, y la de `:29` es una guía de desarrollo, no doc del endpoint.

   **Corrección:** listar en la Tarea 3 que se debe:
   - quitar «o de fecha»;
   - reescribir las filas `:18` y `:30` con `fingerprint`, `status`, `labels.severity` → Switch y `startsAt`;
   - escribir `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168` literal;
   - fijar las URL de GitHub a `blob/v0.146.0/…`.

   Hoy el test de endpoints acepta cualquier URL que no sea de docs.n8n.io (línea 452 del test), así que conviene exigir `/v0\.146\.0/|signoz\.io\/docs/` en esa fila.

6. **Falta verificar la versión mínima para el nodo nuevo.** El README fija `n8n >= 1.64` con evidencia de `n8n-nodes-base@1.64.0` (`README.md:9-11`), y esa evidencia no incluye Switch.
   **Corrección:** en la Tarea 3, exigir que se confirme que la `typeVersion` del Switch elegido está en `n8n-nodes-base@1.64.0`. Si no está, subir `n8n >= X.Y` y su evidencia, y añadir la fila `| \`n8n-nodes-base.switch\` | <ver> | URL |`.

7. **Seguridad de credenciales en tránsito.** `signoz-api` se envía a `/api/v1/health`, que no la necesita (`README.md:50`, `salud.json:59-77`). La Basic Auth del webhook viaja de SigNoz a n8n. El plan no exige transporte cifrado en ninguno de los dos casos.
   **Corrección:** en la Tarea 3, exigir en el README que:
   - `base_url` sea `https://` o la red interna de Docker;
   - la URL del webhook configurada en SigNoz sea `https://`;
   - `signoz-api` sea una clave Viewer dedicada que solo usa este workflow.

## Lo que el plan resuelve bien
- **`salud.json`:** el reintento con `Wait` y la salida de error conectada (`salud.json:227-297`) ya cumplen el test. Solo le falta `saveDataErrorExecution: "none"`.
- **Comandos de verificación:** los de las Tareas 2 a 4 están bien citados.

CRITICA: OBJECIONES
