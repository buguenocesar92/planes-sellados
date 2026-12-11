Revisé el plan contra `ops/configure.php:13` (`urlFormat: get`, así que la URL por `?r=` está bien) y contra `.github/workflows/ci.yml:15-23` (la inserción después de `:19` cumple el test de CI). También recorrí a mano cada aserción del test literal. El código fuente de LimeSurvey y de n8n no lo pude abrir: tomo como dadas las citas que trae el plan sobre `remotecontrol_handle.php` y `HttpRequestV3.node.ts`.

## Objeciones

1. **El test acepta los IF con las ramas invertidas (pasa con código mal).** Si `Config valida` o `Sesion valida` llevan la salida `true` a `Enviar falla` y la `false` a la cadena de éxito, las 17 pruebas siguen en verde:
   - La rama `false` igual llega a `Detener con error`, a través de `release (falla)`, `Enviar falla` y `Stop and Error` (`plan.md:482-483`).
   - El grafo sigue conectado.
   - Desde `Sesion` ningún correo se alcanza sin liberar la sesión.

   En la práctica, cada login correcto mandaría el correo de falla y cada fallo seguiría por el camino del resumen. **Corrección:** agregar al test de RemoteControl (`plan.md:492`) una comparación exacta de las aristas.
   ```js
   const ARISTAS = [
     ['Cada día 08:00',0,'Config'], ['Config',0,'Config valida'],
     ['Config valida',0,'RPC get_session_key'], ['Config valida',1,'Detener con error'],
     ['RPC get_session_key',0,'Sesion valida'], ['RPC get_session_key',1,'Enviar falla'],
     ['Sesion valida',0,'Sesion'], ['Sesion valida',1,'Enviar falla'],
     ['Sesion',0,'Separar encuestas'], ['Separar encuestas',0,'RPC get_summary'],
     ['RPC get_summary',0,'Resumen valido'], ['RPC get_summary',1,'RPC release_session_key (falla)'],
     ['Resumen valido',0,'Conteo'], ['Resumen valido',1,'RPC release_session_key (falla)'],
     ['Conteo',0,'Juntar conteos'], ['Juntar conteos',0,'RPC release_session_key'],
     ['RPC release_session_key',0,'Enviar resumen'],
     ['RPC release_session_key (falla)',0,'Enviar falla'], ['RPC release_session_key (falla)',1,'Enviar falla'],
     ['Enviar falla',0,'Detener con error'],
   ];
   const aristas = Object.entries(w.connections).flatMap(([o, s]) => (s.main ?? []).flatMap((r, k) =>
     (r ?? []).map((c) => `${o}|${k}|${c.node}|${c.type}|${c.index}`))).sort();
   assert.deepEqual(aristas, ARISTAS.map(([o, k, d]) => `${o}|${k}|${d}|main|0`).sort(), 'conexiones distintas de la cadena de la Tarea 2');
   ```
   La arista `Config valida` → `Detener con error` corresponde a la objeción 3. La Tarea 2 tiene que decir lo mismo.

2. **Falta comprobar `onError` en los tres nodos que tienen salida de error.** El test de `plan.md:344-363` solo revisa `onError` cuando el campo existe. Si el constructor conecta `main[1]` pero omite `onError: "continueErrorOutput"` en `RPC get_summary`, n8n ignora esa conexión. Un timeout corta la ejecución con la sesión abierta, sin `Enviar falla`, y el test pasa igual. **Corrección:** agregar
   ```js
   for (const x of ['RPC get_session_key', 'RPC get_summary', 'RPC release_session_key (falla)'])
     assert.equal(w.nodes.find((y) => y.name === x)?.onError, 'continueErrorOutput', `${x}: onError continueErrorOutput`);
   assert.equal(w.nodes.find((y) => y.name === 'RPC release_session_key')?.onError, undefined);
   ```

3. **Con la configuración incompleta se envía un correo real hacia `example.cl`.** `Config valida` en `false` lleva a `Enviar falla` (`plan.md:672-673`), y cuando la causa es `aviso_para` igual a `REEMPLAZAR@example.cl`, el correo sale justo a esa dirección. A diferencia de `example.com`, `example.cl` no es un dominio reservado por IANA y puede tener un dueño real. Además, `fromEmail` es el literal `REEMPLAZAR@example.cl` en los dos correos y ningún IF lo valida: si el cliente no edita el nodo, se suplanta a ese dominio. `panel_url` tampoco se valida y el resumen podría salir con `https://REEMPLAZAR/...`. **Corrección:**
   - (a) `Config valida` en `false` va directo a `Detener con error`, sin correo (el `errorWorkflow` avisa). Ajustar `plan.md:672-673`.
   - (b) Agregar `remitente` = `REEMPLAZAR@example.cl` a `Config` y usar en ambos correos `fromEmail` = `={{ $('Config').first().json.remitente }}` (el test ya lo acepta, `plan.md:399`).
   - (c) Agregar a `CONDICIONES['Config valida']` y a la Tarea 2 `&& !$json.remitente.includes('REEMPLAZAR') && !$json.panel_url.includes('REEMPLAZAR')`.
   - (d) Que el README avise que `example.cl` no es un dominio reservado.

4. **El tipo de credencial no se comprueba.** `plan.md:375` y `:395` solo miran que el nombre termine en `-api` o `-smtp`. Un `{"httpHeaderAuth": {"name": "limesurvey-api"}}` o un `{"imap": {"name": "limesurvey-smtp"}}` pasan el test, y al importar n8n no resuelve la credencial. **Corrección:**
   - `assert.deepEqual(Object.keys(login[0].credentials ?? {}), ['httpCustomAuth'])` en el test de RemoteControl.
   - `assert.deepEqual(Object.keys(n.credentials ?? {}), ['smtp'])` en el test de correos.

5. **Parámetros clave de la cadena que el test no fija.** Todos estos pueden quedar mal y el test sigue en verde:
   - `Sesion` (que `encuestas` sea `type: "array"`; si es `string`, Split Out falla con la sesión abierta).
   - `fieldToSplitOut` de `Separar encuestas`.
   - `Conteo.survey_id`.
   - El `text` completo de `Enviar resumen`: hoy solo se exige que contenga `.join('\n')`, así que un texto sin conteos pasa.
   - Los `subject`.
   - El `errorMessage` de `Detener con error`.
   - `rule.interval[0].triggerAtMinute` (falta, o 0).

   **Corrección:** comparar con `assert.deepEqual` contra los literales que ya dicta la Tarea 2:
   - `Sesion.parameters.assignments.assignments`, normalizado sin `id`.
   - `Separar encuestas.parameters.fieldToSplitOut === 'encuestas'`.
   - El valor de `Conteo.survey_id`.
   - `textoResumen ===` el literal de `plan.md:722`, ya decodificado.
   - Los dos `subject`.
   - `Detener con error.parameters` igual a `{errorType: 'errorMessage', errorMessage: 'Falló el resumen de respuestas de LimeSurvey'}`.

6. **El `grep` de la Tarea 3 es demasiado débil.** `plan.md:816` busca `"Read"`, `"Publish API"` y `superadmin` sueltos. Un README que diga «usar superadmin» o «activar Publish API» pasa igual, aunque recomiende lo contrario. **Corrección:** buscar frases literales que la Tarea 3 fije palabra por palabra, por ejemplo:
   - `grep -q "sin superadministrador"`
   - `grep -q "«Publish API on /admin/remotecontrol» apagado"`
   - `grep -q "«Survey» → Read"`

   Y escribir esas frases exactas en `plan.md:799-803`.

CRITICA: OBJECIONES
