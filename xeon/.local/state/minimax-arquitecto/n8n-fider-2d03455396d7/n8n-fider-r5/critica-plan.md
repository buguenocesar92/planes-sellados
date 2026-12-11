Revisé el plan contra la compuerta de entrega (`comprobar-entrega.sh`), `verificar.sh` y el repo. El diseño del workflow se sostiene. Encontré dos problemas que garantizan el rechazo de la entrega, aunque el constructor siga el plan al pie de la letra, y tres tests que pasarían con un workflow roto.

## Objeciones

1. **La Tarea 1 nunca registra una verificación en verde, así que la compuerta la rechaza.** La regla 4 de `comprobar-entrega.sh` exige una verificación en verde para cada `## Tarea N` (`comprobar-entrega.sh:160-166`). Para eso solo cuentan los registros con `rojo=0` (`comprobar-entrega.sh:126-130`). La Tarea 1 solo tiene el comando con `--rojo` (`plan.md:462-464`), así que la entrega saldrá con «Tarea 1 sin verificación en verde.»
   **Corrección:** añadir a la Tarea 1, después del rojo:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 1 'node --check n8n/test/workflows.test.mjs && python3 -c "import json; json.load(open(\"n8n/kit.json\"))"'`
   Debe salir con 0.

2. **Faltan los escáneres, y la regla 5 los exige.** El diff toca archivos `.json`, `.mjs` y `.yml`, que no son documentación. Por eso la compuerta pide `red-team-fuzzer` y `universal-pattern-detector` con salida 0 (`comprobar-entrega.sh:169-184`), y el CLAUDE.md global también los pide. El plan no los corre en ninguna parte.
   **Corrección:** en «Cierre local», añadir:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 final 'red-team-fuzzer .'`
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 final 'universal-pattern-detector --with-semgrep .'`
   Añadir también la regla: «salida 1 = hallazgo alto: corregir y volver a correr; no se cierra con un escáner en rojo».

3. **El test pasa aunque el HTTP no mande la query.** El test propio del kit revisa `queryParameters.parameters` (`plan.md:539-541`, `plan.md:552`), pero no comprueba `sendQuery`. En `httpRequest` 4.2, si falta `sendQuery: true`, n8n no envía esos parámetros. Entonces Fider aplicaría su filtro por defecto (`open`/`started`/`planned`, según el propio diagnóstico del plan) y su límite por defecto, y el test seguiría en verde. Tampoco revisa la ruta ni que se fuerce `https`: el test del README solo pide que la ruta aparezca en una fila, de modo que `/api/v1/post` pasaría si el README dice lo mismo.
   **Corrección:** añadir al test propio:
   `assert.equal(http.parameters?.sendQuery, true, 'sin sendQuery: true n8n no envía view/limit/statuses');`
   `assert.match(String(http.parameters?.url ?? ''), /^=\{\{.*\.replace\(\/\^http:\/, 'https:'\).*\}\}\/api\/v1\/posts$/, 'URL debe forzar https y terminar en /api/v1/posts');`
   `assert.equal(http.parameters?.method, 'GET');`

4. **El test pasa aunque la ventana esté invertida.** Para el Filter solo se comprueba que el texto contenga `createdAt` y `ventana_min` (`plan.md:535-537`). Con `operation: "before"` se avisarían solo las ideas antiguas y el test no lo detectaría.
   **Corrección:** añadir
   `const cond = filtro.parameters?.conditions?.conditions ?? []; assert.equal(cond.length, 1); assert.deepEqual(cond[0].operator, { type: 'dateTime', operation: 'after' }, 'la ventana es createdAt > ahora - ventana_min');`

5. **El test no comprueba que el correo lleve los enlaces sin slug.** La especificación pide `<base_url>/posts/<number>` con `https` forzado y sin barra final (`plan.md:492`), pero nada lo verifica. Un cuerpo que solo liste los números, o que use el `url`/`slug` de la API, pasaría: `slug` no está vetado en la regex de minimización de `plan.md:305`, y la lista blanca solo revisa los campos que se leen con `$json`.
   **Corrección:** añadir
   `assert.match(String(correo.parameters?.text ?? ''), /\$json\.number\.map\(.*'\/posts\/' \+ n\)/s, 'el enlace es base_url/posts/<number>');`
   `assert.doesNotMatch(JSON.stringify(correo.parameters), /slug|\.url\b|html_?url/i, 'nunca copiar slug ni URL de la API');`

6. **El tipo de los literales numéricos de `Config` es ambiguo.** El plan dice que `ventana_min` = `1440` y `limite` = `100` son «número literal» (`plan.md:469`), pero no fija el `type` de cada assignment del Set 3.4. Un constructor sin criterio puede escribir `"type": "string", "value": "1440"`. Luxon tolera ese caso, pero el JSON queda inconsistente con lo especificado y el test no lo detecta.
   **Corrección:** escribirlo literal en el plan: `{"id": "<uuid>", "name": "ventana_min", "value": 1440, "type": "number"}` y lo mismo para `limite`; los demás campos con `"type": "string"`. Añadir al test propio:
   `const cfg = w.nodes.find((n) => n.name === 'Config').parameters.assignments.assignments; for (const k of ['ventana_min', 'limite']) assert.equal(typeof cfg.find((a) => a.name === k)?.value, 'number', k);`

Lo que contrasté y está bien: `compose.yaml:24` fija `getfider/fider:v0.38.2`; los literales del YAML de CI cumplen el test de CI; los comandos de `verificar.sh` se ejecutan con `bash -c` desde la raíz y el escapado es válido; `urls-fider.py` no choca con la regla 8 (`verificacion*`). Las citas del código fuente de Fider v0.38.2 y de `n8n-nodes-base@2.50.9` no están en este repo y no pude contrastarlas; el plan ya las somete a sus propias verificaciones (`npm pack`, `ls-remote`, `urls-fider.py`).

CRITICA: OBJECIONES
