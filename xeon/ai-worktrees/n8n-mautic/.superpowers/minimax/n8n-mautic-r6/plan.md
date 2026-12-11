# Plan — workflows n8n del kit hefesto-marketing-mautic-mysql (`n8n-mautic-r6`)

> 10-dic-2026. Arquitecto: Claude Opus. Constructor: Sonnet headless. Revisor: Opus. Re-plan de `n8n-mautic-r5`
> (bloqueado en su Tarea 2). Rama `feature/n8n-workflows` (worktree `/home/cesar/ai-worktrees/n8n-mautic`), sobre
> `42f84f2` (Tarea 1 del r5, commiteada). Base de la revisión: `3ac367c` (commit del plan; `origin/main` = `43fbdc2`).
> Tanda A de n8n: avisos, **sin cobros**, JSON importable en el n8n del cliente, sin alojar n8n.

## Diagnóstico (verificado por el arquitecto en el código de Mautic 7.2.1, tag `7.2.1`, commit `8cbb7ef`)

Rutas relativas a `app/bundles/` del código de Mautic 7.2.1 (https://github.com/mautic/mautic/tree/7.2.1).

**Por qué falló el r5.** La Tarea 2 del r5 buscaba bajas con `GET /api/contacts?where[0][col]=date_modified`. Una baja
no mueve `leads.date_modified`: `LeadBundle/Entity/Lead.php:1928-1936` (`shouldSkipSettingModifiedProperties`)
descarta el cambio `dnc_channel_status`, y `CoreBundle/Model/FormModel.php:269-271` no toca `dateModified` cuando
esa función da verdadero. El workflow nunca habría avisado, sin error. Lo dejó en `bloqueo.md` del r5.

**Salida elegida: sondeo de la tabla DNC con la API de estadísticas** (`GET /api/stats/lead_donotcontact`), con la
ventana y el motivo filtrados **en el servidor**:

- Ruta: `CoreBundle/Config/config.php:103-109` (`mautic_core_api_stats`, `/stats/{table}` en el grupo `api`) →
  `CoreBundle/Controller/Api/StatsApiController.php:25-61`. Lee `where[]` y `order[]` de la query (`:28-29`),
  `start` y `limit` (`:31-32`, `limit` por defecto 100, sin tope), descarta `internal` (`:35`) y responde
  `{"total": N, "stats": [filas]}` (`:46-48`).
- La tabla está registrada: `LeadBundle/EventListener/StatsSubscriber.php:27-41` agrega `DoNotContact::class`.
- `CoreBundle/Entity/CommonRepository.php:638-679` (`getRows`): `SELECT e.*` de `lead_donotcontact`, con
  `setFirstResult(start)`/`setMaxResults(limit)` y `buildOrderByClauseFromArray` (`:1413-1420`, `order[N][col]`,
  `order[N][dir]`). Las filas son arreglos asociativos crudos (`fetchAllAssociative`): `id`, `lead_id`, `date_added`
  (`Y-m-d H:i:s`, UTC por `app/config/config.php:204`, `UTCDateTimeType`), `reason`, `comments`, `channel`,
  `channel_id`. Es un **arreglo JSON** (lista), no un objeto indexado.
- `CommonRepository.php:1610-1700` (`buildWhereClauseFromArray`): `gte` y `lt` pasan `val` como parámetro de
  Doctrine, sin conversión de zona; `in` parte `val` por comas (`CsvHelper::strGetCsv`) en un `IN (...)`.
- `date_added` se fija al crear **y al actualizar** la baja: `LeadBundle/Model/DoNotContact.php:183` y `:197`.
  Tiene índice propio: `LeadBundle/Entity/DoNotContact.php:74` (`dnc_date_added`). Motivos: `:22` `UNSUBSCRIBED = 1`,
  `:27` `BOUNCED = 2`, `:32` `MANUAL = 3`.
- Permisos: `CoreBundle/EventListener/CommonStatsSubscriber.php:56-92`. Con `lead:leads:view` concedido (sinónimo de
  `viewown`, `CoreBundle/Security/Permissions/AbstractPermissions.php:150-153`) no restringe. Marcar «View Others»
  (`lead:leads:viewother`) agrega `viewown` al guardar el rol (`AbstractPermissions.php:231-237`).
- Errores: si la consulta lanza (p. ej. `AccessDeniedException` en `CommonStatsSubscriber.php:92`), Mautic responde
  **HTTP 200** con `{"errors": [...]}` y sin `stats` (`StatsApiController.php:50-59`). En n8n un `TypeError` dentro
  de una expresión **no** falla: da `null` (`n8n-workflow@1.63.0`, la versión que fija `n8n-nodes-base@1.64.0`,
  `dist/Expression.js:225-248`), y `Split Out` sin el campo solo deja un aviso en la interfaz
  (`Transform/SplitOut/SplitOut.node.js:225-237`), sin error. Por eso: la parada corta también cuando falta `stats`
  (`!Array.isArray($response.body.stats) || …`) y un IF «Respuesta válida» manda ese ítem a un correo de error fijo.
  Sin eso, un permiso faltante dejaría el aviso callado para siempre.
- Basic Auth: `app/config/security.php:60-67` (firewall `^/api/` con `http_basic`), habilitado por
  `api_enable_basic_auth` (`ApiBundle/Config/config.php:64`, por defecto `false`; `ApiBundle/EventListener/ApiSubscriber.php:70-75`
  rechaza Basic Auth si está apagado). El permiso `api:access:full` solo se comprueba en la autorización OAuth
  (`ApiBundle/EventListener/PreAuthorizationEventListener.php:42`), no con Basic Auth.

**Descartadas, con motivo:**

1. **Webhook `mautic.lead_channel_subscription_changed`** (`LeadBundle/LeadEvents.php:143-150`,
   `LeadBundle/EventListener/WebhookSubscriber.php:35,87,206`): Mautic firma con HMAC en una cabecera y n8n no puede
   verificarla sin un nodo Code (prohibido por el carril); que Mautic 7.2.1 acepte una cabecera propia o Basic Auth en
   la URL no se puede confirmar en este clon (sin `WebhookBundle`). Además el cuerpo trae el contacto completo (más
   datos personales hacia n8n), depende de la cola y el cron de webhooks de Mautic, y exige una credencial
   `mautic-webhook` nueva.
2. **Sondeo con `search=dnc:email`** (`LeadBundle/Entity/LeadRepository.php:951-967`): es un `EXISTS` sin fecha;
   devuelve **todas** las bajas históricas, con el contacto completo en cada página, cada hora. Con el tope de 50
   páginas, pasado 50 × `limite` contactos dados de baja el aviso se pierde en silencio.

La API de estadísticas trae solo las filas de la ventana, sin datos del contacto, usando el índice de `date_added`.

**Estado del repo.** `42f84f2` trae `n8n/kit.json` y `n8n/test/workflows.test.mjs` (Tarea 1 del r5). El bloque
`test('baja-de-contacto: …')` de ese test (líneas 285-377) fija la consulta del r5 y se reemplaza; el resto del test
(genérico de la plantilla) no cambia. No existen `n8n/workflows/`, `n8n/README.md` ni `.github/`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son workflows declarativos de n8n (JSON) más un test de contrato; no hay código de aplicación.

## Reglas del carril

- Todo vive en `n8n/`: `kit.json`, `README.md`, `workflows/*.json`, `test/workflows.test.mjs`.
- Workflows **deterministas**: solo los tipos de nodo de la lista blanca del test (disparadores, Set, HTTP Request,
  Split Out, Filter, IF, Switch, Remove Duplicates, Aggregate, Limit, Sort, Merge, Date & Time, Send Email, Wait,
  Respond to Webhook, No Op). Nada de Code, shell, archivos, bases de datos, planillas ni IA. `Config` (Set) va justo
  después del disparador y solo tiene literales; `fromEmail` es `REEMPLAZAR@example.cl` o `Config.remitente`.
- `active: false`, `settings.saveDataSuccessExecution: "none"`, `settings.saveDataErrorExecution: "none"`
  (minimización por defecto: una ejecución fallida guardaría la respuesta de la API; el `errorWorkflow` del cliente
  igual recibe el mensaje y el nodo que falló, según docs.n8n.io «Error Trigger»), `settings.saveManualExecutions: false` y
  `settings.executionOrder: "v1"` en todos. Secretos del nodo `Config` (si hubiera): valor `REEMPLAZAR`.
- Credenciales **solo por nombre** (`{"name": "..."}`, sin `id`), de la lista de `kit.json`. `HTTP Request` siempre
  con `authentication` genérica o predefinida y su credencial; nunca un token en cabeceras o query a mano. Ningún
  nodo con `continueOnFail`, `onError` distinto de `stopWorkflow` ni `neverError` (el test lo exige). Ningún secreto, token,
  correo real ni host literal: las URL base y destinatarios van en el nodo Set `Config` como `https://REEMPLAZAR…` y
  `REEMPLAZAR@example.cl`.
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `mautic-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `mautic-webhook` (el test lo exige);
  2. si no → el workflow pasa a **sondeo**: Schedule Trigger + API, y su `clase` cambia de `evento` a `nuevo`
     (`Remove Duplicates` incremental por id numérico) o, si el id no es numérico creciente, a `estado` (resumen
     periódico sin deduplicar). En este caso se permite reescribir su `descripcion` y su `clase` en `kit.json`.
  **No** se verifica HMAC dentro de n8n en esta tanda (sin nodo Code no es confiable sobre el cuerpo crudo).
  Si el emisor manda varios tipos de evento al mismo webhook, un `IF` filtra el evento esperado antes de avisar.
- Cada aviso lleva `clase` en `kit.json` (el test lo exige):
  1. **`nuevo`** (conversación, reserva, documento creados): exactamente un `Remove Duplicates` con
     `operation: removeItemsSeenInPreviousExecutions`, `logic: removeItemsUpToStoredIncrementalKey` explícito e
     `incrementalDedupeValue` = exactamente `{{ $json.id }}` (o `{{ Number($json.id) }}`), el `id` **numérico** del
     ítem (los ids crecen con la creación). Si la doc oficial muestra
     que el id no es numérico creciente (p. ej. un código, un ObjectId o un cuid), el aviso pasa a `clase: estado`
     (resumen periódico) y el README lo dice: es el único cambio de `clase` permitido.
  2. **`estado`** (vencido, por vencer, sin respuesta, citas de mañana, conteos): **sin** `Remove Duplicates` entre
     ejecuciones. Es un **resumen
     periódico** (p. ej. diario a la hora de `Config.hora_resumen`) que lista los ítems que cumplen la condición en ese
     momento; repetir un ítem en el resumen siguiente es correcto (sigue vencido). Si la consulta trae una fecha exacta
     (p. ej. citas del día siguiente), usar el filtro de la API cuando exista (`date`, `from`/`till`) y ventanas sin
     solape ni hueco.
  **Nunca** el modo «Value Is New» (`removeItemsWithAlreadySeenKeyValues`, el default): en n8n < 2.49 deja el workflow
  fallando para siempre al llenar su historial. **Nunca** el modo de fecha: pierde ítems que califican con una fecha
  menor a la guardada. **Nunca** `staticData` ni «estado estático» (el test lo prohíbe): si la descripción de un
  workflow lo pide, se reemplaza por un resumen periódico o por la deduplicación incremental. `salud` usa el reintento
  con `Wait` de abajo; `evento` (webhook) no deduplica. Entrega **como máximo una vez**: si el correo falla, la ejecución falla (errores no tragados) y
  lo informa el `errorWorkflow` del cliente; el README lo dice (en la Tarea 3).
- Minimización del correo por **lista blanca** (el test lo exige): el asunto y el cuerpo solo leen de los ítems campos
  de id, código, estado, severidad, tipo, fechas (`*_at`, `*_date`, `fecha*`, `due*`, `expires*`), conteos (`count`,
  `total`, `*_count`) y enlaces (`enlace*`, `panel*`); los valores de `Config` no cuentan. **Nunca** títulos, nombres,
  asuntos, descripciones, notas, comentarios ni URLs del ítem, ni volcados (`JSON.stringify`, `.json` completo,
  `Object.values`), ni accesos dinámicos `.json[variable]`. Para listar varios ítems: `Aggregate` de los ids y
  `{{ $json.ids.join(', ') }}`. Si la API devuelve los ítems dentro de un objeto (p. ej.
  `data.payload`), `Split Out` antes de `Filter`; un arreglo JSON plano ya llega separado en ítems.
- Avisos solo leen: en workflows `aviso`, `HTTP Request` con `method: GET`; un login que la API exija, la publicación
  del aviso (ntfy) o una llamada JSON-RPC se nombran `Login …`, `Publicar …` o `RPC …` (el test lo exige).
- Paginación con tope: `limitPagesFetched: true` y `maxRequests` ≤ 50 (el test lo exige).
- Destinatario: `toEmail` sale de `$('Config').first().json.aviso_para`; solo un workflow con `"aviso_al_titular": true`
  en `kit.json` escribe al titular (el correo viene de la API).
- No exportar `pinData`, `staticData` ni `meta.instanceId` (el test lo exige).
- Filtros por fecha o antigüedad: nodo `Filter` con expresiones (`$now.minus(...)`), nunca Code. Paginación: la
  opción nativa de `HTTP Request` con la condición de parada que diga la doc de la API (escríbela en el README).
- «Lo nuevo desde la última vez»: `Filter` por una ventana de tiempo (`ventana_min` en Config, comparando fechas con
  `DateTime.fromSeconds(...)` o `DateTime.fromISO(...)` según la unidad que diga la doc) **y después** `Remove
  Duplicates` incremental por id (regla de arriba): la ventana evita inundar en la primera corrida.
  «Falla dos veces seguidas» (avisos de salud): `HTTP Request` con `onError: "continueErrorOutput"` → tanto la salida
  de error (timeout, 5xx, sin conexión) como una respuesta 2xx que no diga «ok» (vía `IF`) van a `Wait` 1 min → segundo
  `HTTP Request`, también con `continueErrorOutput` → aviso si vuelve a fallar por cualquiera de las dos vías. La salida
  de error **siempre conectada** y llegando a `Wait`, a un correo o a `Respond to Webhook` (el test lo exige;
  `continueRegularOutput` sigue prohibido). Un aviso tiene un único disparador y ningún nodo suelto (el test lo exige). Umbrales (horas, días)
  siempre en Config. Nunca un nodo Code.
- Si un endpoint o evento «verificar» no existe en la versión fijada y no hay alternativa, **se quita ese workflow**
  de `kit.json` y de `workflows/`, y el README lo lista en «Descartados» con el motivo y la URL de la doc consultada.
  Junto con eso se puede quitar de `credenciales` la que quede sin uso, y cambiar `clase` en el caso de id no numérico
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `mautic-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.


Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).
Regla única para todo el plan: **si un rojo sale verde, `bloqueo.md` con la salida y parar** (no se borra ni se
cambia nada para forzar el rojo).

## Tarea 1 — Contrato r6: `kit.json` y bloque específico del test

1. En `n8n/kit.json` cambiar **solo** el valor de `descripcion` por (literal):
   `cron cada hora (minuto 5) -> API de estadisticas lead_donotcontact de la hora anterior -> correo con ids de contacto y canal, sin correo del contacto`.
   Nada más del archivo cambia (`clase` sigue `estado`: resumen de una ventana cerrada, sin deduplicar).
2. En `n8n/test/workflows.test.mjs` reemplazar el bloque completo
   `test('baja-de-contacto: Config, minimización en origen y filtro de la baja (específico del kit)', () => { … });`
   (líneas 285-377 en `42f84f2`) por el literal de abajo. El resto del archivo queda byte a byte igual. Comando exacto
   (desde la raíz del worktree; el `awk` saca el literal de este plan, entre la cerca ```` ```js ```` y la siguiente):
   `{ git show 42f84f2:n8n/test/workflows.test.mjs | sed -n 1,284p; awk '/^```js$/{f=1;next} f&&/^```$/{exit} f' .superpowers/minimax/n8n-mautic-r6/plan.md; git show 42f84f2:n8n/test/workflows.test.mjs | sed -n 378,406p; } > n8n/test/workflows.test.mjs`
   El literal se inserta **sin** las líneas de la cerca (```` ```js ```` y ```` ``` ````), tal cual, terminado en salto de
   línea. El archivo resultante tiene 416 líneas y su `sha256sum` es exactamente
   `055ba9dc2acf3b4be143334ec5e93546badd01af881f331a4c827ace83e28b0e` (si no coincide, el literal se copió mal:
   corregir la copia, nunca el literal).

```js
test('baja-de-contacto: Config, consulta de la DNC por ventana cerrada y minimización (específico del kit)', () => {
  const w = leer('baja-de-contacto.json');
  const nodo = (nombre) => w.nodes.find((x) => x.name === nombre);
  const asignaciones = (n) => n?.parameters?.assignments?.assignments ?? [];
  // Zona del workflow en UTC: el disparador horario no repite ni salta horas con el cambio de horario.
  assert.equal(w.settings?.timezone, 'UTC', 'settings.timezone = UTC (la ventana se calcula en UTC)');
  // Grafo exacto: la cadena principal y una sola rama, la falsa de «Respuesta válida», hacia el correo de error.
  const cadena = ['Schedule Trigger', 'Config', 'Bajas en la ventana', 'Respuesta válida', 'Split Out', 'Aggregate', 'Hay bajas', 'Aviso de bajas'];
  const ERROR = 'Aviso de error de Mautic';
  assert.deepEqual(w.nodes.map((x) => x.name).sort(), [...cadena, ERROR].sort(), 'los nodos son exactamente los de la Tarea 2');
  assert.deepEqual(Object.keys(w.connections).sort(), cadena.slice(0, -1).sort(), 'solo los nodos de la cadena (menos los correos) tienen conexiones');
  for (let k = 0; k < cadena.length - 1; k++) {
    assert.deepEqual((w.connections[cadena[k]]?.main?.[0] ?? []).map((c) => c.node), [cadena[k + 1]], `${cadena[k]} → ${cadena[k + 1]} (salida principal)`);
    const otras = (w.connections[cadena[k]]?.main ?? []).slice(1);
    if (cadena[k] === 'Respuesta válida') {
      assert.deepEqual(otras.map((r) => (r ?? []).map((c) => c.node)), [[ERROR]], 'Respuesta válida: la salida falsa va solo al correo de error');
    } else {
      assert.deepEqual(otras.flat().filter(Boolean), [], `${cadena[k]}: ninguna otra salida conectada (la falsa de «Hay bajas» queda vacía)`);
    }
  }
  // typeVersion fijadas, comprobadas en n8n-nodes-base@1.64.0 (dist/nodes/*).
  const TIPO = { 'Schedule Trigger': ['scheduleTrigger', 1.2], Config: ['set', 3.4], 'Bajas en la ventana': ['httpRequest', 4.2], 'Split Out': ['splitOut', 1], Aggregate: ['aggregate', 1], 'Respuesta válida': ['if', 2.2], 'Hay bajas': ['if', 2.2], 'Aviso de bajas': ['emailSend', 2.1], [ERROR]: ['emailSend', 2.1] };
  for (const [nombre, [t, v]] of Object.entries(TIPO)) {
    assert.equal(nodo(nombre)?.type, `n8n-nodes-base.${t}`, `${nombre}: tipo n8n-nodes-base.${t}`);
    assert.equal(Number(nodo(nombre)?.typeVersion), v, `${nombre}: typeVersion ${v}`);
  }
  // Disparador cada hora en el minuto 5: la ventana es la hora en punto anterior, y los 5 minutos dan margen a una
  // baja registrada en el último segundo de la hora y guardada después.
  assert.deepEqual(nodo('Schedule Trigger').parameters?.rule?.interval, [{ field: 'hours', hoursInterval: 1, triggerAtMinute: 5 }], 'Schedule Trigger: rule.interval = [{ field: hours, hoursInterval: 1, triggerAtMinute: 5 }]');
  const config = nodo('Config');
  assert.ok(asignaciones(config).length > 0, 'Config usa assignments.assignments (no values de Set v2)');
  assert.deepEqual(Object.fromEntries(asignaciones(config).map((a) => [a.name, a.type])), { url_base: 'string', aviso_para: 'string', ventana_horas: 'number', limite: 'number' }, 'Config: tipos de las asignaciones (Set 3.4 convierte por type)');
  const cfg = Object.fromEntries(asignaciones(config).map((a) => [a.name, a.value]));
  assert.deepEqual(Object.keys(cfg).sort(), ['aviso_para', 'limite', 'url_base', 'ventana_horas'], 'Config: exactamente url_base, aviso_para, ventana_horas y limite');
  assert.equal(cfg.url_base, 'https://REEMPLAZAR', 'Config.url_base');
  assert.equal(cfg.aviso_para, 'REEMPLAZAR@example.cl', 'Config.aviso_para');
  assert.equal(cfg.ventana_horas, 1, 'Config.ventana_horas es el número 1 (igual al intervalo del disparador)');
  assert.ok(Number.isInteger(cfg.limite) && cfg.limite >= 1 && cfg.limite <= 100, 'Config.limite es un entero entre 1 y 100');
  // HTTP: la API de estadísticas de Mautic sobre la tabla lead_donotcontact (StatsApiController + CommonRepository::getRows).
  const http = nodo('Bajas en la ventana');
  assert.equal(http?.parameters?.url, "={{ $('Config').first().json.url_base }}/api/stats/lead_donotcontact", 'URL = {{ Config.url_base }}/api/stats/lead_donotcontact');
  assert.ok([undefined, 'GET'].includes(http?.parameters?.method), 'HTTP: GET');
  assert.equal(http?.parameters?.authentication, 'genericCredentialType', 'HTTP: authentication genericCredentialType');
  assert.equal(http?.parameters?.genericAuthType, 'httpBasicAuth', 'HTTP: genericAuthType httpBasicAuth');
  assert.deepEqual(http?.credentials, { httpBasicAuth: { name: 'mautic-api' } }, 'HTTP: solo la credencial httpBasicAuth mautic-api');
  assert.notEqual(http?.parameters?.options?.response?.response?.fullResponse, true, 'HTTP: sin fullResponse (el cuerpo quedaría en body)');
  assert.equal(http?.parameters?.sendQuery, true, 'sendQuery: true (sin eso n8n no manda queryParameters)');
  const q = Object.fromEntries((http?.parameters?.queryParameters?.parameters ?? []).map((x) => [x.name, String(x.value)]));
  assert.deepEqual(Object.keys(q).sort(), ['limit', 'order[0][col]', 'order[0][dir]', 'where[0][col]', 'where[0][expr]', 'where[0][val]', 'where[1][col]', 'where[1][expr]', 'where[1][val]', 'where[2][col]', 'where[2][expr]', 'where[2][val]'].sort(), 'query: exactamente where[0..2], order[0] y limit (start va en la paginación)');
  const INICIO = /^=\{\{\s*\$now\.toUTC\(\)\.startOf\(\s*'hour'\s*\)\.minus\(\s*\{\s*hours:\s*\$\('Config'\)\.first\(\)\.json\.ventana_horas\s*\}\s*\)\.toFormat\(\s*'yyyy-MM-dd HH:mm:ss'\s*\)\s*\}\}$/;
  const FIN = /^=\{\{\s*\$now\.toUTC\(\)\.startOf\(\s*'hour'\s*\)\.toFormat\(\s*'yyyy-MM-dd HH:mm:ss'\s*\)\s*\}\}$/;
  assert.deepEqual([q['where[0][col]'], q['where[0][expr]']], ['date_added', 'gte'], 'where[0]: date_added gte');
  assert.match(q['where[0][val]'], INICIO, 'where[0][val] = inicio de la ventana en UTC, yyyy-MM-dd HH:mm:ss');
  assert.deepEqual([q['where[1][col]'], q['where[1][expr]']], ['date_added', 'lt'], 'where[1]: date_added lt (fin exclusivo)');
  assert.match(q['where[1][val]'], FIN, 'where[1][val] = fin de la ventana (hora en punto, UTC), yyyy-MM-dd HH:mm:ss');
  assert.deepEqual([q['where[2][col]'], q['where[2][expr]'], q['where[2][val]']], ['reason', 'in', '1,3'], 'where[2]: reason in 1,3 (1 = se dio de baja, 3 = manual; el rebote 2 no es baja)');
  assert.deepEqual([q['order[0][col]'], q['order[0][dir]']], ['id', 'asc'], 'paginación estable: order[0] = id asc');
  assert.match(q.limit, /^=\{\{\s*\$\('Config'\)\.first\(\)\.json\.limite\s*\}\}$/, 'limit = {{ Config.limite }}');
  const pag = http?.parameters?.options?.pagination?.pagination ?? {};
  assert.equal(pag.paginationMode, 'updateAParameterInEachRequest', 'paginación: Update a Parameter in Each Request');
  assert.ok((pag.parameters?.parameters ?? []).some((p) => p.name === 'start' && p.type === 'qs' && /^=\{\{\s*\$pageCount\s*\*\s*\$\('Config'\)\.first\(\)\.json\.limite\s*\}\}$/.test(String(p.value))), 'paginación: start (qs) = {{ $pageCount * Config.limite }}');
  assert.equal(pag.paginationCompleteWhen, 'other', 'paginación: parada por expresión');
  // Si Mautic responde 200 con «errors» y sin «stats» (StatsApiController.php:50-57), la parada corta en esa página
  // (un TypeError en una expresión da null en n8n, n8n-workflow 1.63.0 dist/Expression.js:225-248, y no detendría
  // la paginación) y «Respuesta válida» manda el ítem al correo de error.
  assert.match(String(pag.completeExpression ?? ''), /^=\{\{\s*!Array\.isArray\(\$response\.body\.stats\)\s*\|\|\s*\$response\.body\.stats\.length\s*<\s*\$\('Config'\)\.first\(\)\.json\.limite\s*\}\}$/, 'parada = {{ !Array.isArray($response.body.stats) || $response.body.stats.length < Config.limite }}');
  assert.equal(pag.limitPagesFetched, true, 'paginación con tope');
  assert.equal(Number(pag.maxRequests), 50, 'maxRequests = 50');
  // «Respuesta válida»: la respuesta trae el arreglo stats; si no, la salida falsa va al correo de error.
  const rv = nodo('Respuesta válida').parameters?.conditions ?? {};
  assert.equal((rv.conditions ?? []).length, 1, 'Respuesta válida: exactamente una condición');
  assert.equal(rv.combinator, 'and', 'Respuesta válida: combinator and');
  assert.equal(rv.options?.typeValidation, 'strict', 'Respuesta válida: typeValidation strict');
  assert.match(String(rv.conditions?.[0]?.leftValue ?? ''), /^=\{\{\s*Array\.isArray\(\s*\$json\.stats\s*\)\s*\}\}$/, 'Respuesta válida: leftValue = {{ Array.isArray($json.stats) }}');
  assert.deepEqual([rv.conditions?.[0]?.operator?.type, rv.conditions?.[0]?.operator?.operation], ['boolean', 'true'], 'Respuesta válida: booleano «is true»');
  // Correo de error: texto fijo, sin leer nada del ítem (la respuesta de error puede traer datos de Mautic).
  const ce = nodo(ERROR).parameters ?? {};
  assert.equal(ce.emailFormat, 'text', `${ERROR}: emailFormat text`);
  assert.equal(ce.options?.appendAttribution, false, `${ERROR}: options.appendAttribution = false`);
  assert.doesNotMatch(JSON.stringify({ s: ce.subject, t: ce.text }), /\$json|\.json|\$\(|\{\{/, `${ERROR}: asunto y cuerpo fijos, sin expresiones`);
  assert.match(String(ce.text ?? ''), /stats/, `${ERROR}: el cuerpo explica que faltó stats`);
  // Split Out del arreglo stats, sin copiar otros campos.
  assert.equal(nodo('Split Out').parameters?.fieldToSplitOut, 'stats', 'Split Out separa el campo stats');
  assert.ok([undefined, 'noOtherFields'].includes(nodo('Split Out').parameters?.include), 'Split Out: sin copiar otros campos');
  // Aggregate: solo lead_id → ids y channel → tipo. Nada lee comments (texto libre) ni el resto de la fila.
  const agregados = nodo('Aggregate').parameters?.fieldsToAggregate?.fieldToAggregate ?? [];
  assert.deepEqual(agregados.map((c) => [c.fieldToAggregate, c.renameField ? c.outputFieldName : c.fieldToAggregate]), [['lead_id', 'ids'], ['channel', 'tipo']], 'Aggregate: lead_id → ids y channel → tipo');
  assert.ok([undefined, 'aggregateIndividualFields'].includes(nodo('Aggregate').parameters?.aggregate), 'Aggregate: campos individuales');
  assert.doesNotMatch(JSON.stringify(w.nodes), /comments/, 'ningún nodo lee comments (texto libre de la DNC)');
  // IF «Hay bajas»: ids.length > 0.
  const ic = nodo('Hay bajas').parameters?.conditions ?? {};
  assert.equal((ic.conditions ?? []).length, 1, 'Hay bajas: exactamente una condición');
  assert.equal(ic.combinator, 'and', 'Hay bajas: combinator and');
  assert.equal(ic.options?.typeValidation, 'strict', 'Hay bajas: typeValidation strict');
  assert.equal(typeof ic.conditions?.[0]?.rightValue, 'number', 'Hay bajas: rightValue numérico (IF 2.2 valida tipos estricto)');
  assert.match(String(ic.conditions?.[0]?.leftValue ?? ''), /^=\{\{\s*\$json\.ids\.length\s*\}\}$/, 'Hay bajas: leftValue = {{ $json.ids.length }}');
  assert.deepEqual([ic.conditions?.[0]?.operator?.type, ic.conditions?.[0]?.operator?.operation, Number(ic.conditions?.[0]?.rightValue)], ['number', 'gt', 0], 'Hay bajas: número > 0');
  // Correo sin la atribución de n8n (emailSend 2.1 la agrega por defecto).
  assert.equal(nodo('Aviso de bajas').parameters?.options?.appendAttribution, false, 'Aviso de bajas: options.appendAttribution = false');
  // El cuerpo va en text con emailFormat text (emailSend 2.1 usa html por defecto e ignoraría text).
  assert.equal(nodo('Aviso de bajas').parameters?.emailFormat, 'text', 'Aviso de bajas: emailFormat text');
  assert.match(String(nodo('Aviso de bajas').parameters?.text ?? ''), /\$json\.ids\.join\(/, 'el cuerpo (text) lista los ids con $json.ids.join(...)');
});
```

Commit de la tarea (solo esos dos archivos): `git -C /home/cesar/ai-worktrees/n8n-mautic -c core.fsmonitor=false commit --only -m "n8n: el contrato pasa a la API de estadísticas de la DNC porque una baja no mueve date_modified" -- n8n/kit.json n8n/test/workflows.test.mjs`. Verificación (rojo esperado: el test revienta al cargarse con
`ENOENT … n8n/workflows`; el rojo de aserción real lo dan las mutaciones de la Tarea 2):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 1 'test "$(sha256sum n8n/test/workflows.test.mjs | cut -d" " -f1)" = 055ba9dc2acf3b4be143334ec5e93546badd01af881f331a4c827ace83e28b0e'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 1 'node -e "const k=require(\"./n8n/kit.json\"),w=k.workflows[0];process.exit(k.workflows.length===1&&w.archivo===\"baja-de-contacto.json\"&&w.clase===\"estado\"&&w.descripcion.includes(\"lead_donotcontact\")&&k.credenciales.join()===\"mautic-api,mautic-smtp\"?0:1)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

## Tarea 2 — Workflow, README mínimo y CI

- `n8n/workflows/baja-de-contacto.json` (aviso, `clase: estado`). **Cadena exacta**, nombres exactos y sin otros
  nodos: `Schedule Trigger` → `Config` → `Bajas en la ventana` → `Respuesta válida` → (verdadera) `Split Out` →
  `Aggregate` → `Hay bajas` → `Aviso de bajas`; la salida falsa de `Respuesta válida` → `Aviso de error de Mautic`.
  `typeVersion`: scheduleTrigger 1.2, set 3.4, httpRequest 4.2, splitOut 1, aggregate 1, if 2.2,
  emailSend 2.1. `active: false`; `settings`: `executionOrder: "v1"`, `saveDataSuccessExecution: "none"`,
  `saveDataErrorExecution: "none"`, `saveManualExecutions: false`, `timezone: "UTC"` (el disparador horario no
  repite ni salta horas con el cambio de horario; la ventana se calcula en UTC). Sin `pinData`, `staticData` ni `meta.instanceId`.
  `name` empieza por `baja-de-contacto`.

  1. `Schedule Trigger`: `"rule": {"interval": [{"field": "hours", "hoursInterval": 1, "triggerAtMinute": 5}]}`.
  2. `Config` (Set 3.4, `assignments.assignments`, solo literales), cada asignación
     `{"id": "<uuid>", "name": …, "value": …, "type": …}`: `url_base` = `"https://REEMPLAZAR"` (`"type": "string"`),
     `aviso_para` = `"REEMPLAZAR@example.cl"` (`"string"`), `ventana_horas` = `1` (número JSON, `"number"`),
     `limite` = `100` (número JSON, `"number"`).
  3. `Bajas en la ventana` (HTTP Request 4.2): `"method": "GET"`,
     `"url": "={{ $('Config').first().json.url_base }}/api/stats/lead_donotcontact"`,
     `"authentication": "genericCredentialType"`, `"genericAuthType": "httpBasicAuth"`,
     `"credentials": {"httpBasicAuth": {"name": "mautic-api"}}`, `"sendQuery": true` y `queryParameters.parameters`
     exactamente:
     - `where[0][col]` = `date_added`; `where[0][expr]` = `gte`;
       `where[0][val]` = `={{ $now.toUTC().startOf('hour').minus({ hours: $('Config').first().json.ventana_horas }).toFormat('yyyy-MM-dd HH:mm:ss') }}`
     - `where[1][col]` = `date_added`; `where[1][expr]` = `lt`;
       `where[1][val]` = `={{ $now.toUTC().startOf('hour').toFormat('yyyy-MM-dd HH:mm:ss') }}`
     - `where[2][col]` = `reason`; `where[2][expr]` = `in`; `where[2][val]` = `1,3`
     - `order[0][col]` = `id`; `order[0][dir]` = `asc`; `limit` = `={{ $('Config').first().json.limite }}`

     Paginación (`options.pagination.pagination`): `paginationMode: "updateAParameterInEachRequest"`,
     `parameters.parameters: [{"type": "qs", "name": "start", "value": "={{ $pageCount * $('Config').first().json.limite }}"}]`,
     `paginationCompleteWhen: "other"`,
     `completeExpression: "={{ !Array.isArray($response.body.stats) || $response.body.stats.length < $('Config').first().json.limite }}"`,
     `limitPagesFetched: true`, `maxRequests: 50`. Sin `fullResponse`.
  3b. `Respuesta válida` (IF 2.2): `conditions.options` con `"typeValidation": "strict"`, una condición, `leftValue`
     `={{ Array.isArray($json.stats) }}`, operador `{"type": "boolean", "operation": "true", "singleValue": true}`,
     `"combinator": "and"`. Verdadera → `Split Out`; falsa → `Aviso de error de Mautic`.
  3c. `Aviso de error de Mautic` (emailSend 2.1), literales: `"fromEmail": "REEMPLAZAR@example.cl"`,
     `"toEmail": "={{ $('Config').first().json.aviso_para }}"`, `"emailFormat": "text"`,
     `"subject": "Error al consultar las bajas de Mautic"`,
     `"text": "Mautic respondió sin la lista stats (falta el permiso Contacts → View del usuario API, o la tabla no existe en esta versión). Revise la sección «Activar la API de Mautic» del README del kit."`
     (sin `=` ni expresiones: no lee nada de la respuesta), `"options": {"appendAttribution": false}`, credencial
     `{"smtp": {"name": "mautic-smtp"}}`.
  4. `Split Out` (1): `fieldToSplitOut: "stats"` (sin `include` o `noOtherFields`).
  5. `Aggregate` (1, campos individuales): `fieldsToAggregate.fieldToAggregate` =
     `[{"fieldToAggregate": "lead_id", "renameField": true, "outputFieldName": "ids"}, {"fieldToAggregate": "channel", "renameField": true, "outputFieldName": "tipo"}]`.
     Ningún nodo menciona `comments`.
  6. `Hay bajas` (IF 2.2): `conditions.options` con `"typeValidation": "strict"`, una condición, `leftValue`
     `={{ $json.ids.length }}`, operador `{"type": "number", "operation": "gt"}`, `"rightValue": 0` (número JSON, no
     texto: con validación estricta un `"0"` hace fallar el nodo), `"combinator": "and"`. Salida verdadera → `Aviso de bajas`; la falsa vacía.
  7. `Aviso de bajas` (emailSend 2.1), parámetros literales: `"fromEmail": "REEMPLAZAR@example.cl"`,
     `"toEmail": "={{ $('Config').first().json.aviso_para }}"`, `"emailFormat": "text"`,
     `"subject": "Bajas de Mautic en la hora anterior (UTC)"`,
     `"text": "=Contactos dados de baja (ids): {{ $json.ids.join(', ') }}\nCanales (sin correspondencia de orden con los ids): {{ $json.tipo.join(', ') }}\nVentana: la hora en punto anterior, UTC."`,
     `"options": {"appendAttribution": false}` y credencial `{"smtp": {"name": "mautic-smtp"}}`. (`emailFormat` vale
     `html` por defecto en 2.1, `EmailSend/v2/send.operation.js:58`, y sin `text` el cuerpo saldría vacío.)

  Forma de importación (el test sellado no la cubre; la comprueba el comando de estructura de abajo): cada nodo
  lleva `"id"` (uuid v4), `"position": [x, y]` (dos enteros) y `"parameters"`; cada conexión es
  `{"node": "<destino>", "type": "main", "index": 0}`; en los dos IF, `conditions.options` =
  `{"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2}` y un `"id"` (uuid) en cada
  condición.

  Cómo se comporta sin bajas o con `errors` de Mautic se documenta **en la Tarea 3, no ahora** (las frases de la
  Tarea 3 no pueden aparecer en el README antes de su rojo; la verificación de abajo lo comprueba).

- `.github/workflows/n8n.yml` **literal**:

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

- `n8n/README.md` con **todo lo que el test exige** (el test corre entero en esta tarea): tabla
  `| nodo | typeVersion | URL docs.n8n.io |` con una fila por tipo usado (tipo completo, p. ej.
  `n8n-nodes-base.httpRequest`, y su `typeVersion`); tabla `| endpoint/evento | URL de la doc oficial de la app | versión |`
  con la fila de `/api/stats/lead_donotcontact` (URL `https://developer.mautic.org/#stats` y el enlace al código
  `https://github.com/mautic/mautic/blob/7.2.1/app/bundles/CoreBundle/Controller/Api/StatsApiController.php`, versión
  `7.2.1`, pagina con `start`/`limit`); `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`;
  `n8n >= 1.64` con evidencia `n8n-nodes-base@1.64.0`; los nombres `mautic-api` y `mautic-smtp`; sección
  `## Descartados` (con las dos alternativas descartadas del Diagnóstico y su motivo); el aviso de licencia (los JSON
  se importan en el n8n **del cliente**; Hefesto no aloja n8n; Sustainable Use License). Texto exacto de los motivos en
  Descartados (sin ninguna de las siete frases de la Tarea 3):
  webhook `mautic.lead_channel_subscription_changed`: «Mautic firma con HMAC y n8n no puede verificarlo sin un nodo Code;
  el cuerpo trae el contacto completo y depende de la cola de webhooks»; búsqueda `dnc:email`: «`EXISTS` sin fecha:
  devuelve todas las bajas históricas con el contacto completo en cada página; con el tope de paginación el aviso se
  perdería en silencio».
  Sección **«Activar la API de Mautic»**: Configuración → API Settings → «API enabled» y «Enable HTTP basic auth»
  (`api_enable_basic_auth`, `ApiBundle/Config/config.php:64`); un usuario API **dedicado** con un rol que tenga solo
  «Contacts → View Others» (`lead:leads:viewother`; Mautic agrega `viewown` al guardar,
  `AbstractPermissions.php:231-237`), sin editar ni borrar ni otros módulos; la frase literal `permiso de acceso a la API`
  con lo verificado: Mautic 7.2.1 solo exige `api:access:full` en la autorización OAuth
  (`PreAuthorizationEventListener.php:42`), no con Basic Auth (`app/config/security.php:60-67`); se recomienda
  concederlo igual. Literal: `esta credencial puede leer todos los contactos por la API` y `también puede leer otras tablas de estadísticas de contactos (/api/stats)` (con `lead:leads:view`, o
  `viewown` por sinónimo, `CommonStatsSubscriber.php:63-65` no restringe; `StatsSubscriber.php:27-41` registra
  `lead_event_log`, `lead_utmtags`, `lead_devices` y otras) (correo, nombre, teléfono:
  guardarla solo en el n8n del cliente y rotarla). Que la respuesta trae la columna `comments` (texto libre; no se usa) y `saveData*: none` evita
  guardarla; solo por `HTTPS`. Literal: `Basic Auth se habilita para todos los usuarios` de la instancia: `/api/*`
  queda expuesto a fuerza bruta sobre cualquier cuenta; recomendación: limitar `/api` a la IP del n8n del cliente o
  `limit_req` en el proxy (Coolify/Traefik), **fuera de esta rama**. Evidencia del Diagnóstico (archivo:línea de
  Mautic 7.2.1) en una sección «Evidencia», cada cita como enlace
  `https://github.com/mautic/mautic/blob/7.2.1/app/bundles/<ruta>#L<n>` (o `app/config/<ruta>#L<n>`), para que el
  revisor la compruebe sin el clon.

Commit de la tarea, **antes** de las mutaciones: `git add -- n8n/workflows/baja-de-contacto.json n8n/README.md .github/workflows/n8n.yml`
y `git -C /home/cesar/ai-worktrees/n8n-mautic -c core.fsmonitor=false commit --only -m "n8n: workflow de bajas de Mautic por la API de estadísticas, README mínimo y CI del contrato" -- n8n/workflows/baja-de-contacto.json n8n/README.md .github/workflows/n8n.yml`.

**Mutaciones de control (rojo de aserción real), después del commit de esta tarea**, sobre una copia fuera del repo
(no se commitea nada de la copia): `"active": true`; el correo con ` {{ $json.city }}` agregado (el rojo solo vale si
la salida trae «fuera de la lista blanca»); `Split Out` cambiado a `n8n-nodes-base.code`; `where[1][expr]` = `lte`;
`where[2][val]` = `1,2,3`; `rightValue` del IF como texto `"0"` (el rojo solo vale con «rightValue numérico»);
`type` de `limite` en `Config` como `"string"`; la parada sin la guarda `!Array.isArray(...)` (el rojo solo vale
con «parada =»); `where[0][val]` sin `.minus(...)` (solo vale con «inicio de la ventana»).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 'node -e "const w=require(\"./n8n/workflows/baja-de-contacto.json\"),U=/^[0-9a-f-]{36}$/;let ok=w.nodes.every(n=>U.test(n.id)&&Array.isArray(n.position)&&n.position.length===2&&n.position.every(Number.isInteger)&&typeof n.parameters===\"object\");for(const s of Object.values(w.connections))for(const r of s.main)for(const c of r)ok=ok&&c.type===\"main\"&&c.index===0;for(const n of w.nodes.filter(n=>n.type===\"n8n-nodes-base.if\"))ok=ok&&n.parameters.conditions.options.version===2&&n.parameters.conditions.conditions.every(c=>U.test(c.id));process.exit(ok?0:1)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 'for s in "MAILER_DSN" "errorWorkflow" "como máximo una vez" "50 × limite" "ventana_horas debe ser igual al intervalo del Schedule Trigger" "una baja que se actualiza mientras se recorren las páginas" "minuto 5"; do grep -qF -- "$s" n8n/README.md && { echo "adelantada a la Tarea 3: $s"; exit 1; }; done; exit 0'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 'grep -qF "github.com/mautic/mautic/blob/7.2.1/app/bundles/CoreBundle/Model/FormModel.php" n8n/README.md && grep -qF "github.com/mautic/mautic/blob/7.2.1/app/bundles/CoreBundle/Controller/Api/StatsApiController.php" n8n/README.md'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 'for s in "Activar la API de Mautic" "lead:leads:viewother" "permiso de acceso a la API" "api:access:full" "HTTPS" "Basic Auth se habilita para todos los usuarios" "comments" "/api/stats/lead_donotcontact" "dnc:email" "lead_channel_subscription_changed" "esta credencial puede leer todos los contactos por la API" "también puede leer otras tablas de estadísticas de contactos (/api/stats)" "n8n no puede verificarlo sin un nodo Code" "devuelve todas las bajas históricas"; do grep -qF -- "$s" n8n/README.md || { echo "README sin: $s"; exit 1; }; done'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 'T=$(mktemp -d "$HOME/.cache/n8n-nb.XXXXXX"); npm pack --silent --pack-destination "$T" n8n-nodes-base@1.64.0 >/dev/null && tar xzf "$T/n8n-nodes-base-1.64.0.tgz" -C "$T" || { rm -rf "$T"; echo "sin paquete"; exit 1; }; N="$T/package/dist/nodes"; ok=1; chk(){ grep -qE "$2" "$N/$1" || { echo "falta $2 en $1"; ok=0; }; }; chk Schedule/ScheduleTrigger.node.js "version: \[1, 1\.1, 1\.2\]"; chk Set/v2/SetV2.node.js "version: \[3, 3\.1, 3\.2, 3\.3, 3\.4\]"; chk HttpRequest/V3/HttpRequestV3.node.js "version: \[3, 4, 4\.1, 4\.2\]"; chk Transform/SplitOut/SplitOut.node.js "version: 1,"; chk Transform/SplitOut/SplitOut.node.js "wasn.t found in any input item"; chk Transform/Aggregate/Aggregate.node.js "version: 1,"; chk If/V2/IfV2.node.js "version: \[2, 2\.1, 2\.2\]"; chk EmailSend/v2/EmailSendV2.node.js "version: \[2, 2\.1\]"; chk EmailSend/v2/send.operation.js "appendAttribution"; chk EmailSend/v2/send.operation.js "name: .emailFormat."; rm -rf "$T"; test "$ok" = 1'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; sed -i -E "s/\"active\": *false/\"active\": true/" "$T"/n8n/workflows/*.json; if grep -q "\"active\": true" "$T"/n8n/workflows/*.json; then node --test "$T/n8n/test/workflows.test.mjs"; r=$?; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)if(n.type==="n8n-nodes-base.emailSend")n.parameters.text=(n.parameters.text??"")+" {{ $json.city }}";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; if grep -q json.city "$f"; then node --test "$T/n8n/test/workflows.test.mjs" > "$T/o" 2>&1; r=$?; cat "$T/o"; grep -q "fuera de la lista blanca" "$T/o" || { echo "el rojo no vino de la lista blanca"; r=0; }; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)if(n.name==="Split Out")n.type="n8n-nodes-base.code";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; if grep -q nodes-base.code "$f"; then node --test "$T/n8n/test/workflows.test.mjs"; r=$?; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)for(const p of n.parameters?.queryParameters?.parameters??[])if(p.name==="where[1][expr]")p.value="lte";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; if grep -q "\"lte\"" "$f"; then node --test "$T/n8n/test/workflows.test.mjs"; r=$?; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)for(const p of n.parameters?.queryParameters?.parameters??[])if(p.name==="where[2][val]")p.value="1,2,3";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; if grep -q "1,2,3" "$f"; then node --test "$T/n8n/test/workflows.test.mjs"; r=$?; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)if(n.name==="Hay bajas")n.parameters.conditions.conditions[0].rightValue="0";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; if grep -q "\"rightValue\":\"0\"" "$f"; then node --test "$T/n8n/test/workflows.test.mjs" > "$T/o" 2>&1; r=$?; cat "$T/o"; grep -q "rightValue numérico" "$T/o" || { echo "el rojo no vino del tipo de rightValue"; r=0; }; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)if(n.name==="Config")for(const a of n.parameters.assignments.assignments)if(a.name==="limite")a.type="string";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; node --test "$T/n8n/test/workflows.test.mjs" > "$T/o" 2>&1; r=$?; cat "$T/o"; grep -q "tipos de las asignaciones" "$T/o" || { echo "el rojo no vino de los tipos de Config"; r=0; }; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)if(n.name==="Bajas en la ventana")n.parameters.options.pagination.pagination.completeExpression="={{ $response.body.stats.length < $(\"Config\").first().json.limite }}";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; node --test "$T/n8n/test/workflows.test.mjs" > "$T/o" 2>&1; r=$?; cat "$T/o"; grep -q "parada =" "$T/o" || { echo "el rojo no vino de la parada"; r=0; }; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)for(const p of n.parameters?.queryParameters?.parameters??[])if(p.name==="where[0][val]")p.value=p.value.split(".minus(")[0]+".toFormat(\"yyyy-MM-dd HH:mm:ss\") }}";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; node --test "$T/n8n/test/workflows.test.mjs" > "$T/o" 2>&1; r=$?; cat "$T/o"; grep -q "inicio de la ventana" "$T/o" || { echo "el rojo no vino del inicio de la ventana"; r=0; }; rm -rf "$T"; exit $r'
```

## Tarea 3 — README: operación y límites

Las frases de abajo se escriben **en esta tarea**, después del rojo (la Tarea 2 no las escribe).

- `mautic-smtp` es una credencial SMTP **de n8n del cliente** para avisos internos, **distinta** del `MAILER_DSN` de
  Mautic (`compose.yaml:33`), para no compartir la credencial de envío masivo con n8n.
- Literal: `Las fechas se comparan en UTC` (Mautic guarda en UTC; el contenedor corre en `America/Santiago`, `compose.yaml:41`).
- Cómo asignar el `errorWorkflow` del cliente tras importar. Los errores HTTP (401, 403, 5xx, timeout) hacen fallar
  la ejecución y los informa el `errorWorkflow`; una respuesta 200 sin `stats` no falla: envía el correo
  «Error al consultar las bajas de Mautic». Entrega `como máximo una vez`: si n8n está caído cuando toca una hora, ese resumen se pierde (la
  ventana es la hora en punto anterior, no «desde la última ejecución»).
- Literal: `este workflow no compara total` (Mautic lo devuelve): más de `50 × limite` bajas en una hora se truncan sin
  aviso (tope de paginación).
- Literal: `Sin bajas no hay correo` (`Split Out` no emite ítems). Si Mautic responde sin `stats` (permiso faltante o
  tabla inexistente), llega el correo `Error al consultar las bajas de Mautic`: en n8n un error dentro de una
  expresión no hace fallar la ejecución.
- Literal: `cambio de horario`: el workflow usa `timezone: "UTC"` para que el disparador horario no repita ni salte
  horas.
- En «qué reemplazar en Config», literal: `ventana_horas debe ser igual al intervalo del Schedule Trigger` (si se pasa a
  24, el disparador pasa a cada 24 h en el minuto 5; si no, se repiten avisos o quedan huecos).
- Límite conocido, literal: `una baja que se actualiza mientras se recorren las páginas` (Mautic reescribe
  `date_added` al cambiar el motivo, `Model/DoNotContact.php:197`) puede salir de la ventana y desplazar el offset;
  el `minuto 5` del disparador da margen a una baja guardada justo al cerrar la hora.
- Qué hace el workflow (disparador → acción) y qué credenciales crear (nombre exacto, tipo y permisos mínimos).
- Literales obligatorios: `Workflow settings` (dónde se elige el `errorWorkflow`), `rotar` (cómo rotar la
  contraseña del usuario API y la credencial SMTP), `Save failed production executions` (activarlo solo para depurar
  y volver a apagarlo; `EXECUTIONS_DATA_MAX_AGE` ≤ 168 rige en ese caso) y
  `el correo de error se repite cada hora hasta corregir el permiso`.

Verificación:

```bash
# Rojo, ANTES de escribir la prosa (sale 1 solo si NINGUNA frase específica está todavía):
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 3 --rojo 'n=0; for s in "MAILER_DSN" "errorWorkflow" "como máximo una vez" "50 × limite" "ventana_horas debe ser igual al intervalo del Schedule Trigger" "una baja que se actualiza mientras se recorren las páginas" "minuto 5"; do grep -qF -- "$s" n8n/README.md && { echo "ya estaba: $s"; n=$((n+1)); }; done; test "$n" -eq 0 && exit 1 || exit 0'
# Verde, después:
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 3 'for s in "Las fechas se comparan en UTC" "Workflow settings" "rotar" "Save failed production executions" "el correo de error se repite cada hora hasta corregir el permiso" "este workflow no compara total" "Sin bajas no hay correo" "Error al consultar las bajas de Mautic" "cambio de horario" "MAILER_DSN" "errorWorkflow" "como máximo una vez" "50 × limite" "ventana_horas debe ser igual al intervalo del Schedule Trigger" "una baja que se actualiza mientras se recorren las páginas" "minuto 5"; do grep -qF -- "$s" n8n/README.md || { echo "README sin: $s"; exit 1; }; done'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 3 'node --test n8n/test/workflows.test.mjs'
```

Commit de la tarea: `git -C /home/cesar/ai-worktrees/n8n-mautic -c core.fsmonitor=false commit --only -m "n8n: README con la operación y los límites del aviso de bajas" -- n8n/README.md`.

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 final 'bash -c "! git log 43fbdc2..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Fuera de alcance

- Fijar `actions/checkout` y `actions/setup-node` por SHA: decisión aceptada dejarlos en `@v4` (solo
  `contents: read`, sin secretos).
- Webhook de Mautic, búsqueda `dnc:email`, cambios a la app, su compose, `config/` o documentación fuera de `n8n/`.
  Limitar `/api` en el proxy (decisión pendiente de César para el kit). Desplegar n8n. Cobros.
- Push, PR o merge (los decide el coordinador tras la revisión).

## Crítica del plan

r6 (10-dic): re-plan del r5 por el bloqueo de su Tarea 2. El arquitecto probó el bloque nuevo del test contra un
`baja-de-contacto.json` conforme de muestra fuera del repo (`# pass 16`, `# fail 0`) y nueve mutaciones (`lte`,
`1,2,3`, sin fin de ventana, parada con `??`, `comments` en el `Aggregate`, minuto 0, `start` en la query, ruta
`/api/contacts`, `Split Out` con otros campos): las nueve fallan.

Ronda 1 (Opus, 10-dic): 7 objeciones. Incorporadas 1, 2, 3, 5, 6 y 7: `emailFormat: "text"` y cuerpo literal en
`text`, comprobados por el test (mutación sin `emailFormat` y con `combinator: or`: fallan; muestra conforme: `# pass 16`);
la prosa de la Tarea 3 no se adelanta (verificación nueva en la Tarea 2); commits con rutas en las Tareas 2 y 3;
`combinator: and` en el test; hash y conteo recalculados (390 líneas, `c1b0604…`) con la regla de inserción sin
cerca; evidencia como enlaces a `github.com/mautic/mautic/blob/7.2.1/…` comprobados por grep. **Rechazada la 4**
(cabecera «Constructor Sonnet / Revisor Opus»): es la asignación vigente de César del 10-dic para esta tanda
(MiniMax sin saldo; revisión con `ARQUITECTO_CADENA=claude` y Opus); no es un error del plan.

Ronda 2 (Opus, 10-dic): 6 objeciones, todas incorporadas: `rightValue` numérico y `typeValidation: strict` en el IF y
tipos de las asignaciones de `Config`, en el plan y en el test (hash y conteo recalculados: 393 líneas, `ebcf1ff…`;
muestra conforme `# pass 16`; mutaciones `"0"` y `limite` string fallan con su mensaje); texto exacto de Descartados
sin las frases de la Tarea 3; comando exacto de inserción con `awk` sobre este plan; dos mutaciones nuevas en la
Tarea 2; frase literal `esta credencial puede leer todos los contactos por la API` comprobada por grep.

Ronda 3 (Opus, 10-dic): 5 objeciones, todas incorporadas. La 1 era cierta y cambió el diseño: en
`n8n-workflow@1.63.0` (`dist/Expression.js:225-248`, comprobado por el arquitecto con `npm pack`) un `TypeError` en
una expresión da `null`, no error, y `Split Out` sin el campo solo deja un aviso. Se agregan la guarda en la parada,
el IF «Respuesta válida» y el correo fijo «Aviso de error de Mautic», fijados por el test (muestra conforme `# pass
16`; mutaciones: sin la rama falsa, correo de error con `$json`, parada sin guarda, `where[0]` sin `.minus`,
`authentication` predefinida y el IF en `false`: las seis fallan). 2: el README dice que `total` no se compara.
3: el test fija `authentication`. 4: el correo dice que los canales no siguen el orden de los ids. 5: dos mutaciones
nuevas en la Tarea 2. Hash y conteo nuevos: 414 líneas, `9efd224…`.

Ronda 4 (Opus, 10-dic): 6 objeciones, todas incorporadas: la Tarea 3 separa errores HTTP (fallan, `errorWorkflow`)
de la respuesta 200 sin `stats` (correo de error); el correo de error nombra solo los casos que llegan a él (permiso o
tabla; la API apagada da 403, `ApiSubscriber.php:50-67`); `settings.timezone: "UTC"` en el plan y en el test (mutación
sin zona: falla; hash y conteo nuevos: 416 líneas, `055ba9d…`); frases literales de comportamiento comprobadas por grep
en la Tarea 3; motivos de Descartados y la exposición de otras tablas de `/api/stats` comprobados por grep en la Tarea 2.

## Datos de cliente: no

Ronda 5 (Opus, 10-dic): 3 objeciones menores, todas incorporadas: forma de importación (ids, posiciones, conexiones,
opciones de los IF) con un comando de estructura en la Tarea 2 (probado: muestra sin ids → 1; con uuids → 0);
literales obligatorios y comprobados por grep en la Tarea 3 («Las fechas se comparan en UTC», «Workflow settings»,
«rotar», «Save failed production executions»); el correo de error repetido cada hora queda documentado.

## Sellado forzado (César, 10-dic)

Quinta ronda cumplida con objeciones solo menores, todas aplicadas arriba; se sella con `ARQ_CRITICA_PLAN=0` según
la regla de César del 10-dic.

PLAN_LISTO
