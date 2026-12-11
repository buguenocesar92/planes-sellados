Revisé el plan contra `Dockerfile`, `compose.yaml`, `nginx.conf` y `container/initialize.php`. El test literal de la Tarea 1 lo leí completo. No ejecuté nada: no comprobé las líneas de `n8n-nodes-base@1.64.0` ni de `api_thirdparties.class.php`, así que esas citas siguen bajo responsabilidad del paso `npm pack` de la Tarea 2. Lo que sí se sostiene en el repo: la base `24.0.1` y `SOURCE_COMMIT` (`Dockerfile:1,3`), que `DOLI_ENABLE_MODULES` no trae la API (`compose.yaml:20`), y que el proxy no bloquea `/api/` (`nginx.conf:8-14`).

## Objeciones

1. **El test acepta un IF del 404 que se traga cualquier error.** En `plan.md:561` solo se comprueban `operator.operation` y `rightValue`, y nunca el `leftValue`. Un IF con `leftValue: "={{ '404 No prospects found' }}"` en las dos condiciones pasa el test y manda toda falla real (5xx, DNS, credencial mala) a «Sin prospectos». El aviso quedaría mudo para siempre, justo el caso que el paso 4 quiere evitar.
   **Corrección:** añadir al test de la Tarea 1:
   ```js
   assert.deepEqual(cond.conditions.map((c) => [c.id, c.operator?.type, c.leftValue]), [
     ['codigo', 'string', "={{ String($json.error?.statusCode ?? $json.error?.httpCode ?? '') }}"],
     ['texto', 'string', "={{ JSON.stringify($json.error?.error ?? '') + ' ' + String($json.error?.message ?? '') + ' ' + String($json.error?.description ?? '') }}"],
   ]);
   ```

2. **No se comprueba el orden disparador → Config → consulta.** El grafo solo exige que todo sea alcanzable (`plan.md:292-293`), y en Config solo mira quién le llega (`:406-408`). Si el trigger conecta a la vez con `Config` y con «Consultar prospectos», el test pasa, pero el HTTP lee `$('Config').first()` sin que Config se haya ejecutado y falla.
   **Corrección:** en el test del kit, `assert.deepEqual(sig(disparador.name), ['Config'])` y `assert.deepEqual(sig('Config'), ['Consultar prospectos'])`.

3. **El Aggregate solo se valida por una subcadena.** En `plan.md:572` basta con que aparezca `"outputFieldName":"ids"`. Un `renameField: false` o un `fieldToAggregate` distinto de `id` pasa el test, pero entonces `$json.ids` no existe y el IF «¿Hay nuevos?» falla en ejecución.
   **Corrección:** `assert.deepEqual(nodo('Juntar ids').parameters, { aggregate: 'aggregateIndividualFields', fieldsToAggregate: { fieldToAggregate: [{ fieldToAggregate: 'id', renameField: true, outputFieldName: 'ids' }] } })`. Si n8n 1.64 exporta más claves por defecto, comparar solo `fieldsToAggregate` con `deepEqual` y además `aggregate`.

4. **El cuerpo del correo no exige el «al menos N».** La regla de `plan.md:128-130` y el paso 6 lo piden, pero `plan.md:592` solo comprueba `$json.ids.length` y `enlace_panel`.
   **Corrección:** `assert.equal(pc.text, "={{ $json.ids.length >= $('Config').first().json.limite ? 'al menos ' : '' }}{{ $json.ids.length }} prospectos nuevos: {{ $('Config').first().json.enlace_panel }}")`.

5. **El IF «¿Sin prospectos (404)?» no tiene sus opciones fijadas.** El paso 4 (`plan.md:634`) exige `conditions.options` con `caseSensitive: true` y `typeValidation: "loose"`, pero el test no las mira. Con `caseSensitive: false` o con validación estricta, el comportamiento cambia sin que el test lo note.
   **Corrección:** `assert.deepEqual(cond.options, { caseSensitive: true, leftValue: '', typeValidation: 'loose', version: 2 })`.

6. **La sección «Sellado forzado» queda incompleta.** `plan.md:838` dice «Las de la 5.ª se listan abajo con su tratamiento», pero debajo solo viene `PLAN_LISTO`. Un implementador sin criterio no sabe si hay objeciones pendientes que debe aplicar.
   **Corrección:** listar las objeciones de la 5.ª ronda con su tratamiento, o borrar esa frase.

7. **La Tarea 4, paso 1, no dice qué hacer si el índice no está limpio.** `plan.md:766` pide comprobar que en el índice solo está esa ruta, pero no indica la acción si aparece otra.
   **Corrección:** «Si `git diff --cached --name-only` muestra otra ruta además de `.superpowers/minimax/n8n-dolibarr/plan.md`, no hagas commit: escribe `bloqueo.md` con la salida». Además, el commit debería quedar acotado: `git commit -m … -- .superpowers/minimax/n8n-dolibarr/plan.md`. `git commit -- <ruta>` también registra borrados ya preparados en el índice, así que la afirmación «aquí no vale `--only`» es dudosa.

8. **La verificación final usa un escape inconsistente.** En `plan.md:777` va `$(git status …)` sin `\`, mientras los demás comandos escapan `\$`. Hoy funciona porque lo expande el bash de afuera. Pero si `verificar.sh` ejecuta el comando con otro nivel de comillas o con `eval`, se expande en otro momento y la comprobación puede salir vacía siempre: el mismo error que el r6 dice haber corregido en la Tarea 2.
   **Corrección:** usar `\$(git status --porcelain --untracked-files=all -- n8n .github)`, igual que la línea 774.

9. **La CI usa acciones sin fijar por SHA y con un runtime en retiro.** `actions/checkout@v4` y `actions/setup-node@v4` (`plan.md:701,704`) se referencian por etiqueta mutable. Es un riesgo de cadena de suministro en un archivo que el propio plan marca como zona sensible. Además, las v4 corren sobre Node 20, que GitHub está retirando en 2026. El test (`plan.md:499`) amarra `@v4`, así que corregirlo después exige editar el test.
   **Corrección:** fijar ambas por SHA de commit con la versión como comentario, por ejemplo `uses: actions/checkout@<sha> # v5`. Relajar la regex del test a `actions\/setup-node@([0-9a-f]{40}|v[4-9])\b`. Si se mantiene v4, dejar escrito en «Fuera de alcance» que queda pendiente.

10. **El README de la Tarea 2 es demasiado laxo.** La Tarea 2 crea un README mínimo, pero el test `plan.md:472` acepta cualquier URL que no sea de `docs.n8n.io`, y `:483` cualquier fila que contenga la ruta y una URL https. Una URL inventada pasa.
    **Corrección:** exigir en el test la URL oficial que ya figura en `plan.md:27`: `assert.ok(readme.includes('https://github.com/Dolibarr/dolibarr/blob/7e927764767343334aaa067ca5ec054cfea0a26b/htdocs/societe/class/api_thirdparties.class.php'))`.

11. **El método de los HTTP está doblemente amarrado y deja un hueco.** `plan.md:540` usa `n.parameters?.method ?? 'GET'`, lo que acepta que `method` no exista. Eso está bien en `httpRequest` 4.2, donde el valor por defecto es GET. Pero el paso 3 dice «`GET …`» sin decir si se escribe `method`, y el test general (`:355`) también acepta `undefined`.
    **Corrección:** fijar en el paso 3 «no escribas `method` (default GET en 4.2)» o «`"method": "GET"`», y exigir lo mismo en el test con `assert.equal`.

12. **Sobran tipos de disparador.** `DISPARADOR` (`plan.md:216`) incluye `cron`, `executeWorkflowTrigger` y `errorTrigger`, pero ninguno está en `TIPOS_PERMITIDOS` (`:232`). No rompe nada, pero confunde a quien herede la plantilla.
    **Corrección:** alinear `DISPARADOR` a `scheduleTrigger|webhook`.

CRITICA: OBJECIONES
