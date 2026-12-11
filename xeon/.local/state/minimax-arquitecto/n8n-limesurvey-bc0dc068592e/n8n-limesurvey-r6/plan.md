# Plan — workflows n8n del kit hefesto-encuestas-limesurvey-mariadb (`n8n-limesurvey-r6`)

> 6-dic-2026 (r6: 10-dic). Arquitecto: Claude Opus. Crítico: Claude Opus. Constructor: subagente Sonnet `implementador-tdd` (no MiniMax:
> la cuenta MiniMax está sin saldo desde el 4-dic y la orden de César del 10-dic es Claude Opus más modelos baratos).
> Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `12adf79`.

## Diagnóstico

- Kit: `hefesto-encuestas-limesurvey-mariadb`. App: LimeSurvey CE 7.5.1 (`Dockerfile:1`, imagen
  `martialblog/limesurvey:7.5.1-261007`) + MariaDB 11.4 (`compose.yaml:5,22`). API: JSON-RPC RemoteControl, desactivada
  por defecto (Configuración global → Interfaces → «RPC interface enabled» = JSON-RPC;
  https://www.limesurvey.org/manual/Global_settings#Interfaces).
- **URL de RemoteControl en este kit: `<base>/index.php?r=admin/remotecontrol`**, no `/index.php/admin/remotecontrol`:
  el kit fija `'urlManager'=>['urlFormat'=>'get', …, 'showScriptName'=>true]` (`ops/configure.php:13`) y con el formato
  `get` Yii1 lee la ruta de `?r=`. El test de README corta la URL en `?`, así que la fila del README queda como
  `/index.php`: es lo esperado, **no** cambies la URL del nodo para cuadrarla con la tabla.
- Código oficial de LimeSurvey tag `7.5.1+261007` (verificado 10-dic en `github.com/LimeSurvey/LimeSurvey`):
  - `application/libraries/LSjsonRPCServer.php:16-19`: exige POST y `Content-Type` que contenga `application/json`;
    `:37` hace `call_user_func_array([$handler, $request['method']], $request['params'])`; `:38` solo trata como error
    un resultado `=== false` (un conteo `0` es éxito); `:61` responde solo si `id` no está vacío (usar `"id": 1`).
    Respuesta: `{"id", "result", "error"}`; `error` no nulo solo en excepción o resultado `false`.
  - `application/helpers/remotecontrol/remotecontrol_handle.php:82` `get_session_key($username, $password, $plugin =
    'Authdb')`: éxito → `result` string; credenciales malas → `result: {status, error_code: ERR_INVALID_CREDENTIALS}`
    con `error: null`. `:112` `release_session_key($sSessionKey)` → `"OK"`, idempotente (borra por id).
  - `:787` `get_summary($sSessionKey, $iSurveyID, $sStatName)`: con `completed_responses` devuelve el conteo (número o
    string numérico); `:841` devuelve `{status: 'No available data', error_code: 'ERR_NO_DATA'}` cuando la tabla de
    respuestas no existe (encuesta nunca activada o desactivada) → se mapea a `completed_count: 0`, no es error. Otros
    `{status, error_code}` (`ERR_INVALID_SURVEY`, `ERR_NO_PERMISSION`, `ERR_INVALID_SESSION`) sí son error. `:816` exige
    `hasSurveyPermission($iSurveyID, 'survey', 'read')`: permiso mínimo del usuario dedicado.
- n8n Custom Auth (`httpCustomAuth`), `HttpRequestV3.node.ts` (`n8n@1.64.0`:509-511 y `master`): el `body` de la
  credencial se mezcla **superficialmente** sobre el cuerpo (`{...body, ...customAuth.body}`). Por eso la credencial
  `limesurvey-api` es `{"body": {"params": ["<usuario>", "<clave>"]}}` y **solo** la usa `RPC get_session_key`, cuyo
  cuerpo es `{"method":"get_session_key","params":[],"id":1}`; las demás llamadas no llevan credencial (si la llevaran,
  su `params` quedaría pisado por usuario y clave). n8n oculta en los errores las claves de cuerpo de la credencial
  (`authDataKeys.body`).
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

## Estado previo (r6)

- Corrige la plantilla: en n8n < 2.49 el modo «Value Is New» de `Remove Duplicates` (`removeItemsWithAlreadySeenKeyValues`,
  el default) **falla en todas las ejecuciones** una vez que el historial llega a `historySize` (10.000 por defecto):
  `RemoveDuplicatesV2.node.js` lanza «exceeds the maximum history size» si `historial + ítems > historySize`, y el
  historial rota pero se queda lleno (`deduplication-helper.ts`). Verificado en `n8n-nodes-base` 1.64.0 a 2.48.5;
  arreglado en 2.49.0 y 3.2.1. Se usan los modos de un solo valor, que existen desde 1.64.
- Corrige también el comando de la Tarea 2 (la variable del bucle se expandía vacía).
- r3: la revisión de los r2 mostró que una **fecha** como valor guardado pierde avisos de estado (un ítem que califica
  con fecha menor a la guardada se descarta) y que los títulos en el correo pueden traer datos personales. Regla nueva:
  ítem nuevo → id creciente; estado → resumen periódico sin deduplicar; correo sin títulos ni texto libre. Si el kit ya
  está construido, cambia solo lo que el test nuevo y esta regla exigen.
- r3 (kits con aviso de salud): el test prohibía `onError: continueErrorOutput`, así que un timeout o un 5xx
  terminaba el workflow sin reintento ni aviso, justo cuando el servicio está caído. Ahora se permite si la salida de
  error está conectada, y la regla «Falla dos veces seguidas» lo usa.
- `n8n/` no existe en `feature/n8n-workflows` (`e43a97a`, medido el 10-dic). Las Tareas 1-3 crean todo desde cero; el
  kit no usa `Remove Duplicates`. Si el rojo de la Tarea 1 no falla, detente y escribe `bloqueo.md`.
- **r5 (plantilla, 10-dic):** las críticas de Copilot cuenta 2 a los r4 repitieron cuatro fallas de la plantilla, que
  el test nuevo cierra: (1) dedupe permitida en avisos de estado → `kit.json` trae `clase` por aviso y `Remove
  Duplicates` entre ejecuciones solo vale en `clase: nuevo` (que la exige); (2) nodos sueltos → todo nodo se alcanza
  desde un único disparador, un aviso alcanza un `emailSend` y la salida de error llega a `Wait`, correo o respuesta;
  (3) minimización por lista negra → **lista blanca** de campos en el correo (id, estado, fechas, conteos, enlaces;
  Config no cuenta); (4) CI sin `setup-node` → el test comprueba checkout → `setup-node@v4` con Node 22 → `node
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `limesurvey-api` y sin auth en la query, y
  el README fija `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE` ≤ 168 h. Ronda 2 de la crítica (Copilot 3):
  Ronda 5: lista blanca de tipos de nodo (nada guarda estado fuera de `Remove Duplicates`), `Config` solo con
  literales y justo después del disparador, `fromEmail` fijo, sin `if:`/`continue-on-error` en los pasos de CI, y cada
  ruta de `HTTP Request` con su fila y su URL oficial en el README.
  Ronda 4: `saveDataErrorExecution: none` por defecto, `toEmail` exacto, el correo de `nuevo` solo se alcanza pasando
  por la deduplicación, y la Tarea 2 entrega todo lo que el test exige del README.
  clave de dedupe exactamente `{{ $json.id }}`, corchetes solo con literal simple, pasos de CI en la misma lista
  de steps y retención ≤ 7 días. Ronda 3: sin alias de `$json`, `run:` exacto y `node-version` dentro del `with`, todo
  aviso por cron consulta la API, otros modos de `Remove Duplicates` solo dentro de la ejecución, regla de sondeo para
  webhooks sin autenticación y README con contenido mínimo comprobado por el test.
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí (r6) y crítica Opus ronda 1 (10 objeciones,
  ver «Respuesta a la crítica»): RemoteControl por `?r=admin/remotecontrol`; credencial Custom Auth solo en el login;
  resumen **diario** con hora literal en el disparador; `Set` + `Aggregate` con `{survey_id, completed_count}`;
  `ERR_NO_DATA` = 0; liberación de sesión con `executeOnce` en ambos caminos; toda falla termina en `Enviar falla →
  Stop and Error` para que corra el `errorWorkflow` del cliente. Sin `staticData`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son workflows declarativos de n8n (JSON) más un test de contrato; no hay código de aplicación.

## Reglas del carril

- Todo vive en `n8n/`: `kit.json`, `README.md`, `workflows/*.json`, `test/workflows.test.mjs`.
- Workflows **deterministas**: solo los tipos de nodo de la lista blanca del test (disparadores, Set, HTTP Request,
  Split Out, Filter, IF, Switch, Remove Duplicates, Aggregate, Limit, Sort, Merge, Date & Time, Send Email, Wait,
  Respond to Webhook, No Op, Stop and Error). Nada de Code, shell, archivos, bases de datos, planillas ni IA. `Config` (Set) va justo
  después del disparador y solo tiene literales; `fromEmail` es `REEMPLAZAR@example.cl` o `Config.remitente`.
- `active: false`, `settings.saveDataSuccessExecution: "none"`, `settings.saveDataErrorExecution: "none"`
  (minimización por defecto: una ejecución fallida guardaría la respuesta de la API; el `errorWorkflow` del cliente
  igual recibe el mensaje y el nodo que falló, según docs.n8n.io «Error Trigger»), `settings.saveManualExecutions: false` y
  `settings.executionOrder: "v1"` en todos. Secretos del nodo `Config` (si hubiera): valor `REEMPLAZAR`.
- Credenciales **solo por nombre** (`{"name": "..."}`, sin `id`), de la lista de `kit.json`. `HTTP Request` siempre
  con `authentication` genérica o predefinida y su credencial; nunca un token en cabeceras o query a mano. **Excepción
  JSON-RPC:** las llamadas `RPC <método>` posteriores al login (`get_summary`, `release_session_key`) van **sin**
  credencial (`authentication: "none"`): llevan la session key en `params` (el test lo exige). Ningún
  nodo con `continueOnFail`, `onError` distinto de `stopWorkflow`/`continueErrorOutput` ni `neverError` (el test lo exige). Ningún secreto, token,
  correo real ni host literal: las URL base y destinatarios van en el nodo Set `Config` como `https://REEMPLAZAR…` y
  `REEMPLAZAR@example.cl`.
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `limesurvey-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `limesurvey-webhook` (el test lo exige);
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
     periódico** (p. ej. diario, a una hora literal fijada en el propio Schedule Trigger) que lista los ítems que cumplen la condición en ese
     momento; repetir un ítem en el resumen siguiente es correcto (sigue vencido). Si la consulta trae una fecha exacta
     (p. ej. citas del día siguiente), usar el filtro de la API cuando exista (`date`, `from`/`till`) y ventanas sin
     solape ni hueco.
  **Nunca** el modo «Value Is New» (`removeItemsWithAlreadySeenKeyValues`, el default): en n8n < 2.49 deja el workflow
  fallando para siempre al llenar su historial. **Nunca** el modo de fecha: pierde ítems que califican con una fecha
  menor a la guardada. **Nunca** `staticData` ni «estado estático» (el test lo prohíbe): si la descripción de un
  workflow lo pide, se reemplaza por un resumen periódico o por la deduplicación incremental. `salud` usa el reintento
  con `Wait` de abajo; `evento` (webhook) no deduplica. Entrega **como máximo una vez**: si el correo falla, la ejecución falla (errores no tragados) y
  lo informa el `errorWorkflow` del cliente; el README lo dice. Una falla manejada con `continueErrorOutput` o con la
  rama `false` de un `IF` de validación termina en `Enviar falla` (`executeOnce: true`) → `Stop and Error`
  (`n8n-nodes-base.stopAndError`): la ejecución queda fallida y corre el `errorWorkflow` (el test lo exige).
- Minimización del correo por **lista blanca** (el test lo exige): el asunto y el cuerpo solo leen de los ítems campos
  de id, código, estado, severidad, tipo, fechas (`*_at`, `*_date`, `fecha*`, `due*`, `expires*`), conteos (`count`,
  `total`, `*_count`) y enlaces (`enlace*`, `panel*`); los valores de `Config` no cuentan. **Nunca** títulos, nombres,
  asuntos, descripciones, notas, comentarios ni URLs del ítem, ni volcados (`JSON.stringify`, `.json` completo,
  `Object.values`), ni accesos dinámicos `.json[variable]`. Para listar varios ítems: `Aggregate` de los ids y
  `{{ $json.ids.join(', ') }}`. Si la API devuelve los ítems dentro de un objeto (p. ej.
  `data.payload`), `Split Out` antes de `Filter`; un arreglo JSON plano ya llega separado en ítems.
- Avisos solo leen: en workflows `aviso`, `HTTP Request` con `method: GET`; un login que la API exija, la publicación
  del aviso (ntfy) o una llamada JSON-RPC se nombran `Login …`, `Publicar …` o `RPC …` (el test lo exige).
- Paginación con tope: `limitPagesFetched: true` y `maxRequests` ≤ 50 (el test lo exige). Un aviso `nuevo` consulta
  ordenado por id descendente para que el tope no deje fuera lo más nuevo. Un conteo o resumen que pueda llegar al tope
  dice «al menos N» y enlaza al panel (comparar la cantidad de páginas leídas con `maxRequests`).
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
  de error **siempre conectada** y llegando a `Wait`, a `Enviar falla → Stop and Error` o a `Respond to Webhook` (el test lo exige;
  `continueRegularOutput` sigue prohibido). Un aviso tiene un único disparador y ningún nodo suelto (el test lo exige). Umbrales (horas, días)
  siempre en Config. Nunca un nodo Code.
- Si un endpoint o evento «verificar» no existe en la versión fijada y no hay alternativa, **se quita ese workflow**
  de `kit.json` y de `workflows/`, y el README lo lista en «Descartados» con el motivo y la URL de la doc consultada.
  Junto con eso se puede quitar de `credenciales` la que quede sin uso, y cambiar `clase` en el caso de id no numérico
  de arriba. Son los únicos cambios permitidos a `kit.json` (el literal de la Tarea 1 ya declara `limesurvey-api` y
  `limesurvey-smtp`). El `HTTP Request` usa solo la credencial `limesurvey-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Pasos: (1) crear los dos archivos literales de abajo; (2) correr la verificación en rojo (falla porque aún no existe
`n8n/workflows/`); (3) commit. Tests de aceptación: el propio `n8n/test/workflows.test.mjs` (literal, sin cambios).

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-encuestas-limesurvey-mariadb",
  "app": "LimeSurvey CE 7.5.1 + MariaDB 11.4",
  "credenciales": [
    "limesurvey-api",
    "limesurvey-smtp"
  ],
  "workflows": [
    {
      "archivo": "resumen-respuestas.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario -> get_session_key -> get_summary(completed_responses) por encuesta -> correo resumen -> release_session_key siempre (también en error)"
    }
  ]
}
```

Crear `n8n/test/workflows.test.mjs` (literal):

```js
// Contrato de los workflows n8n del kit (Hefesto). Corre con `node --test n8n/test/workflows.test.mjs`, sin dependencias.
// Los workflows se entregan para importar en el n8n del cliente: deben ser deterministas, inactivos al importar,
// sin secretos y sin guardar datos de ejecuciones exitosas (Ley 21.719: minimización).
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync, readdirSync } from 'node:fs';
import { join, dirname } from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = join(dirname(fileURLToPath(import.meta.url)), '..');
const kit = JSON.parse(readFileSync(join(raiz, 'kit.json'), 'utf8'));
const dirWf = join(raiz, 'workflows');
const archivos = readdirSync(dirWf).filter((f) => f.endsWith('.json')).sort();
const leer = (f) => JSON.parse(readFileSync(join(dirWf, f), 'utf8'));
const meta = (f) => kit.workflows.find((w) => w.archivo === f) ?? {};
const usadas = new Set(archivos.flatMap((f) => leer(f).nodes.flatMap((n) => Object.values(n.credentials ?? {}).map((c) => c.name))));

const CLASES = ['nuevo', 'estado', 'salud', 'evento'];
const DISPARADOR = /^n8n-nodes-base\.(scheduleTrigger|webhook|cron|executeWorkflowTrigger|errorTrigger)$/;
// Alcanzables desde un conjunto de nodos por cualquier salida de connections.main.
const alcanzables = (w, desde, bloqueados = new Set()) => {
  const vistos = new Set(desde);
  const cola = [...desde];
  while (cola.length) {
    for (const rama of w.connections?.[cola.shift()]?.main ?? []) {
      for (const c of rama ?? []) if (!vistos.has(c.node) && !bloqueados.has(c.node)) { vistos.add(c.node); cola.push(c.node); }
    }
  }
  return vistos;
};
// Lista BLANCA de campos que un correo puede leer de los ítems (Ley 21.719). Los campos de Config no cuentan.
const CAMPO_PERMITIDO =
  /^(id|ids|uuid|code|codigo|number|numero|status|state|estado|severity|severidad|tipo|evento|event|count|conteo|cantidad|total|[a-z_]*_(id|ids|count|at|date|fecha)|(fecha|date|hora|due|vence|expires)[a-z_]*|enlace[a-z_]*|panel[a-z_]*)$/i;
// Lista BLANCA de tipos de nodo: ninguno guarda estado fuera de Remove Duplicates (ni bases, ni planillas, ni archivos).
const TIPOS_PERMITIDOS = new Set(['scheduleTrigger', 'webhook', 'set', 'httpRequest', 'splitOut', 'filter', 'if', 'switch',
  'removeDuplicates', 'aggregate', 'limit', 'sort', 'merge', 'dateTime', 'emailSend', 'wait', 'respondToWebhook', 'noOp',
  'stopAndError', 'stickyNote'].map((x) => `n8n-nodes-base.${x}`));
// typeVersion fijadas en n8n-nodes-base@1.64.0 (versión mínima del README).
const VERSIONES = { scheduleTrigger: 1.2, set: 3.4, httpRequest: 4.2, if: 2.2, splitOut: 1, aggregate: 1, emailSend: 2.1, stopAndError: 1 };
// Condiciones literales de los IF (Tarea 2): una condición mal escrita (p. ej. ={{ true }}) no puede pasar.
const CONDICIONES = {
  'Config valida': "={{ $json.base_url.startsWith('https://') && !$json.base_url.includes('REEMPLAZAR') && !$json.aviso_para.includes('REEMPLAZAR') && !$json.remitente.includes('REEMPLAZAR') && !$json.panel_url.includes('REEMPLAZAR') && $json.encuestas.split(',').map((x) => x.trim()).every((x) => /^[1-9][0-9]*$/.test(x)) }}",
  'Sesion valida': "={{ $json.error === null && typeof $json.result === 'string' }}",
  'Resumen valido': "={{ $json.error === null && (typeof $json.result === 'object' ? $json.result?.error_code === 'ERR_NO_DATA' : !Number.isNaN(Number($json.result))) }}",
};
const TIPOS_PROHIBIDOS =
  /(^n8n-nodes-base\.(code|function|functionItem|executeCommand|ssh|readWriteFile|readBinaryFile|writeBinaryFile|localFileTrigger)$)|langchain|openAi|anthropic|mistral|gemini|ollama/i;
const SECRETOS = [
  /-----BEGIN [A-Z ]*PRIVATE KEY-----/,
  /\b(sk|pk|rk)_(live|test)_[A-Za-z0-9]{6,}/,
  /\bgh[pousr]_[A-Za-z0-9]{20,}/,
  /\bxox[abpr]-[A-Za-z0-9-]{10,}/,
  /\bBearer\s+[A-Za-z0-9._~+/-]{12,}/,
  /"(password|passwd|secret|token|api[_-]?key|apikey|access[_-]?token)"\s*:\s*"(?!=)[^"]{6,}"/i,
];

test('kit.json describe el kit y lista exactamente los workflows de la carpeta', () => {
  assert.equal(typeof kit.kit, 'string');
  assert.ok(kit.kit.length > 0);
  assert.ok(Array.isArray(kit.workflows) && kit.workflows.length > 0, 'kit.json sin workflows');
  assert.ok(Array.isArray(kit.credenciales), 'kit.json sin lista de credenciales');
  for (const w of kit.workflows) {
    assert.match(w.archivo, /^[a-z0-9][a-z0-9-]*\.json$/, `nombre de archivo inválido: ${w.archivo}`);
    assert.ok(['aviso', 'sincronizacion'].includes(w.tipo), `tipo inválido en ${w.archivo}: ${w.tipo}`);
    assert.ok(typeof w.descripcion === 'string' && w.descripcion.length > 10, `sin descripción: ${w.archivo}`);
    // clase de aviso: nuevo (ítem creado, id numérico creciente), estado (resumen periódico), salud (chequeo con
    // reintento) o evento (webhook entrante). Una sincronización no lleva clase.
    if (w.tipo === 'aviso') assert.ok(CLASES.includes(w.clase), `clase inválida en ${w.archivo}: ${w.clase}`);
    else assert.equal(w.clase, undefined, `${w.archivo}: una sincronización no lleva clase`);
  }
  assert.deepEqual(kit.workflows.map((w) => w.archivo).sort(), archivos);
  for (const c of kit.credenciales) assert.ok(usadas.has(c), `credencial declarada y no usada: ${c}`);
});

for (const archivo of archivos) {
  test(`${archivo}: forma importable, inactivo y sin guardar ejecuciones exitosas`, () => {
    const w = leer(archivo);
    assert.equal(typeof w.name, 'string');
    assert.ok(w.name.startsWith(archivo.replace(/\.json$/, '')), `name debe empezar por el nombre del archivo: ${w.name}`);
    assert.ok(Array.isArray(w.nodes) && w.nodes.length >= 2, 'nodes vacío');
    assert.equal(typeof w.connections, 'object');
    assert.equal(w.active, false);
    assert.equal(w.settings?.saveDataSuccessExecution, 'none');
    assert.equal(w.settings?.saveDataErrorExecution, 'none', 'saveDataErrorExecution: none (minimización por defecto; el errorWorkflow igual recibe el mensaje y el nodo)');
    assert.equal(w.settings?.executionOrder, 'v1');
    assert.equal(w.settings?.saveManualExecutions, false);
    assert.equal(w.settings?.timezone, 'America/Santiago', 'settings.timezone: America/Santiago (si no, el cron usa GENERIC_TIMEZONE, por defecto America/New_York)');
    assert.ok(!w.pinData || Object.keys(w.pinData).length === 0, 'pinData con datos');
    assert.ok(w.staticData == null, 'staticData exportado');
    assert.equal(w.meta?.instanceId, undefined, 'meta.instanceId de una instancia');
    const nombres = w.nodes.map((n) => n.name);
    assert.equal(new Set(nombres).size, nombres.length, 'nombres de nodo repetidos');
    for (const n of w.nodes) {
      assert.ok(Array.isArray(n.position) && n.position.length === 2 && n.position.every(Number.isFinite), `${n.name}: position [x, y]`);
      assert.match(String(n.id ?? ''), /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/, `${n.name}: id UUID v4`);
    }
    assert.equal(new Set(w.nodes.map((n) => n.id)).size, w.nodes.length, 'ids de nodo repetidos');
    for (const origen of Object.keys(w.connections)) assert.ok(nombres.includes(origen), `conexión desde nodo inexistente: ${origen}`);
    for (const salidas of Object.values(w.connections)) {
      for (const rama of salidas.main ?? []) for (const c of rama ?? []) assert.ok(nombres.includes(c.node), `conexión a nodo inexistente: ${c.node}`);
    }
  });

  test(`${archivo}: grafo conectado desde un disparador y el aviso llega a un correo`, () => {
    const w = leer(archivo);
    const nodos = w.nodes.filter((n) => n.type !== 'n8n-nodes-base.stickyNote');
    const disparadores = nodos.filter((n) => DISPARADOR.test(n.type)).map((n) => n.name);
    assert.equal(disparadores.length, 1, `debe haber exactamente un disparador (hay ${disparadores.length})`);
    const vistos = alcanzables(w, disparadores);
    for (const n of nodos) assert.ok(vistos.has(n.name), `${n.name}: nodo suelto, no se alcanza desde el disparador`);
    if (meta(archivo).tipo === 'aviso') {
      const correos = nodos.filter((n) => n.type === 'n8n-nodes-base.emailSend');
      assert.ok(correos.length > 0, 'un aviso necesita un nodo emailSend');
      if (meta(archivo).clase !== 'evento') assert.ok(nodos.some((n) => n.type === 'n8n-nodes-base.httpRequest'), 'un aviso por cron consulta la API con HTTP Request');
    }
    if (meta(archivo).clase === 'salud') {
      assert.ok(nodos.some((n) => n.type === 'n8n-nodes-base.wait'), 'salud: falta el Wait del reintento');
      assert.ok(nodos.filter((n) => n.onError === 'continueErrorOutput').length >= 2, 'salud: dos chequeos con continueErrorOutput');
    }
  });

  test(`${archivo}: sin nodos de código, de shell, de archivos locales ni de IA`, () => {
    for (const n of leer(archivo).nodes) {
      assert.doesNotMatch(n.type, TIPOS_PROHIBIDOS, `${n.name} (${n.type})`);
      assert.ok(TIPOS_PERMITIDOS.has(n.type), `${n.name}: tipo ${n.type} fuera de la lista blanca (nada guarda estado fuera de Remove Duplicates)`);
      const corto = n.type.replace(/^n8n-nodes-base\./, '');
      if (corto in VERSIONES) assert.equal(n.typeVersion, VERSIONES[corto], `${n.name}: typeVersion ${n.typeVersion}; la fijada en n8n-nodes-base@1.64.0 es ${VERSIONES[corto]}`);
    }
  });

  test(`${archivo}: credenciales solo por nombre declarado en kit.json`, () => {
    for (const n of leer(archivo).nodes) {
      for (const [tipo, ref] of Object.entries(n.credentials ?? {})) {
        assert.deepEqual(Object.keys(ref), ['name'], `${n.name}: la credencial ${tipo} va solo por nombre`);
        assert.ok(kit.credenciales.includes(ref.name), `${n.name}: credencial no declarada «${ref.name}»`);
      }
    }
  });

  test(`${archivo}: los errores no se tragan`, () => {
    const w = leer(archivo);
    for (const n of w.nodes) {
      assert.notEqual(n.continueOnFail, true, `${n.name}: continueOnFail`);
      // continueErrorOutput solo si la salida de error (main[1]) está conectada: el error se maneja, no se traga.
      const salidaError = w.connections?.[n.name]?.main?.[1] ?? [];
      assert.ok(
        n.onError === undefined || n.onError === 'stopWorkflow' || (n.onError === 'continueErrorOutput' && salidaError.length > 0),
        `${n.name}: onError ${n.onError}${n.onError === 'continueErrorOutput' ? ' sin la salida de error conectada' : ''}`,
      );
      if (n.onError === 'continueErrorOutput') {
        const destino = [...alcanzables(w, salidaError.map((c) => c.node))].map((x) => w.nodes.find((y) => y.name === x)?.type);
        // Sin Stop and Error la ejecución termina bien y el errorWorkflow del cliente no corre: el error se tragaría.
        assert.ok(destino.includes('n8n-nodes-base.wait') || destino.includes('n8n-nodes-base.respondToWebhook') ||
          (destino.includes('n8n-nodes-base.emailSend') && destino.includes('n8n-nodes-base.stopAndError')),
          `${n.name}: la salida de error tiene que llegar a un Wait (reintento), a una respuesta del webhook o a Enviar falla → Stop and Error`);
      }
      assert.notEqual(n.parameters?.options?.response?.response?.neverError, true, `${n.name}: neverError`);
    }
  });

  test(`${archivo}: HTTP con credencial, sin auth a mano en cabeceras ni query`, () => {
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      // JSON-RPC: solo el login lleva la credencial Custom Auth (su body pisaría el params de las demás llamadas).
      if (/^RPC (?!get_session_key$)/.test(n.name)) {
        assert.ok([undefined, 'none'].includes(n.parameters?.authentication), `${n.name}: una llamada RPC tras el login va sin credencial`);
        assert.equal(Object.keys(n.credentials ?? {}).length, 0, `${n.name}: una llamada RPC tras el login va sin credencial`);
      } else {
        assert.ok(['genericCredentialType', 'predefinedCredentialType'].includes(n.parameters?.authentication), `${n.name}: sin credencial`);
        assert.ok(Object.keys(n.credentials ?? {}).length > 0, `${n.name}: sin credencial`);
      }
      for (const c of Object.values(n.credentials ?? {})) assert.match(c.name, /-api$/, `${n.name}: el HTTP usa la credencial <kit>-api, no ${c.name}`);
      assert.doesNotMatch(String(n.parameters?.url ?? ''), /[?&](token|api_?key|apikey|key|auth|access_token|password|secret)=/i, `${n.name}: credencial en la query de la URL`);
      const params = [...(n.parameters?.headerParameters?.parameters ?? []), ...(n.parameters?.queryParameters?.parameters ?? [])];
      for (const p of params) assert.doesNotMatch(String(p.name ?? ''), /token|auth|key|secret|passw/i, `${n.name}: ${p.name} a mano`);
      const pag = n.parameters?.options?.pagination;
      if (pag) {
        const conf = pag.pagination ?? pag;
        assert.equal(conf.limitPagesFetched, true, `${n.name}: paginación sin tope`);
        assert.ok(Number(conf.maxRequests) > 0 && Number(conf.maxRequests) <= 50, `${n.name}: maxRequests entre 1 y 50`);
      }
      if (meta(archivo).tipo === 'aviso' && !/^(Login|Publicar|RPC)/.test(n.name)) {
        assert.ok([undefined, 'GET'].includes(n.parameters?.method), `${n.name}: un aviso solo lee (GET); login/publicación/RPC se nombran Login…/Publicar…/RPC…`);
      }
    }
  });

  test(`${archivo}: correos minimizados (Ley 21.719)`, () => {
    const texto = readFileSync(join(dirWf, archivo), 'utf8');
    for (const m of texto.matchAll(/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g)) assert.equal(m[0], 'REEMPLAZAR@example.cl', `correo literal: ${m[0]}`);
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
      assert.ok(Object.values(n.credentials ?? {}).some((c) => c.name.endsWith('-smtp')), `${n.name}: sin credencial -smtp`);
      if (meta(archivo).aviso_al_titular) assert.match(String(n.parameters?.toEmail ?? ''), /^=\{\{\s*\$json\.[A-Za-z_]*email\s*\}\}$/i, `${n.name}: toEmail del titular es exactamente {{ $json.<campo>email }}`);
      else assert.match(String(n.parameters?.toEmail ?? ''), /^=\{\{\s*\$\(['"]Config['"]\)\.(item|first\(\))\.json\.aviso_para\s*\}\}$/, `${n.name}: toEmail es exactamente {{ $('Config').first().json.aviso_para }}`);
      assert.equal(n.parameters?.options?.appendAttribution, false, `${n.name}: options.appendAttribution: false (en emailSend 2.1 el default agrega un enlace a n8n)`);
      assert.match(String(n.parameters?.fromEmail ?? ''), /^(REEMPLAZAR@example\.cl|=\{\{\s*\$\(['"]Config['"]\)\.(item|first\(\))\.json\.remitente\s*\}\})$/, `${n.name}: fromEmail es REEMPLAZAR@example.cl o Config.remitente`);
      const { toEmail, fromEmail, ...resto } = n.parameters ?? {};
      assert.doesNotMatch(
        JSON.stringify(resto),
        /\b(content|messages|sender|meta|phone(_number)?|additional_attributes|first_?name|last_?name|answers|data\.values|body|last_non_activity_message|custom_attributes|contact)\b|\.(email|title|name|subject|description|notes?|comment)\b|JSON\.stringify|toJsonString|\$input\.all|\$json\s*}}|\.json\s*}}/i,
        `${n.name}: el cuerpo del correo no puede llevar contenido ni datos personales`,
      );
      // Lista blanca: toda lectura de un ítem (.json.X, $json.X, .json['X']) usa un campo permitido; Config no cuenta.
      const expr = JSON.stringify(resto).replace(/\$\(\\?['"]Config\\?['"]\)\.(item|first\(\))\.json\.[A-Za-z_]\w*/g, '');
      assert.doesNotMatch(expr, /(\$json|\.json)(?!\s*[.[])/, `${n.name}: $json/.json sin campo (alias o volcado)`);
      for (const m of expr.matchAll(/(?:\$json|\.json)\s*\[/g)) {
        const resto = expr.slice(m.index + m[0].length);
        assert.match(resto, /^\s*\\?['"][A-Za-z_]\w*\\?['"]\s*\]/, `${n.name}: acceso calculado a .json[...]; solo un literal simple`);
      }
      assert.doesNotMatch(expr, /Object\.(keys|values|entries)|\.json\s*[),\]]/, `${n.name}: el correo no puede volcar objetos completos`);
      for (const m of expr.matchAll(/(?:\$json|\.json)\s*(?:\.\s*([A-Za-z_]\w*)|\[\s*\\?['"]([^'"\\]+)\\?['"]\s*\])/g)) {
        const campo = m[1] ?? m[2];
        assert.match(campo, CAMPO_PERMITIDO, `${n.name}: el correo lee «${campo}», fuera de la lista blanca (id, estado, fechas, conteos, enlaces)`);
      }
    }
  });

  test(`${archivo}: sin secretos ni hosts literales`, () => {
    const texto = readFileSync(join(dirWf, archivo), 'utf8');
    for (const re of SECRETOS) assert.doesNotMatch(texto, re);
    for (const m of texto.matchAll(/https?:\/\/[A-Za-z0-9.-]+/g)) {
      assert.match(m[0], /^https:\/\/REEMPLAZAR/, `host literal: ${m[0]} (la URL base va en el nodo Config como https://REEMPLAZAR…)`);
    }
    const w = leer(archivo);
    for (const n of w.nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      assert.match(String(n.parameters?.url ?? ''), /^=/, `${n.name}: la URL debe ser una expresión que parte del nodo Config`);
    }
    if (w.nodes.some((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      assert.ok(w.nodes.some((x) => x.name === 'Config' && x.type === 'n8n-nodes-base.set'), 'falta el nodo Set «Config» con la URL base');
    }
    const config = w.nodes.find((x) => x.name === 'Config');
    for (const a of config?.parameters?.assignments?.assignments ?? []) {
      assert.doesNotMatch(String(a.value ?? ''), /^=|\{\{/, `Config.${a.name}: solo valores literales (Config no lee datos)`);
    }
    assert.equal(Object.keys(w.connections).filter((o) => (w.connections[o].main ?? []).flat().some((c) => c?.node === 'Config')).length,
      config ? 1 : 0, 'Config recibe solo desde el disparador');
    if (config) assert.ok(DISPARADOR.test(w.nodes.find((x) => (w.connections[x.name]?.main ?? []).flat().some((c) => c?.node === 'Config'))?.type ?? ''), 'Config va justo después del disparador');
    for (const a of config?.parameters?.assignments?.assignments ?? []) {
      if (/secret|token|key|passw/i.test(String(a.name))) assert.equal(a.value, 'REEMPLAZAR', `Config.${a.name} debe ser REEMPLAZAR`);
    }
  });

  test(`${archivo}: Remove Duplicates entre ejecuciones solo con id creciente, nunca historial ni fecha`, () => {
    // En n8n < 2.49 el modo «Value Is New» (removeItemsWithAlreadySeenKeyValues, el default) falla en TODAS las
    // ejecuciones una vez que el historial llega a historySize. El modo de fecha pierde ítems que califican con una
    // fecha menor a la guardada. Solo el id creciente de un ítem nuevo es un valor guardado seguro.
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.removeDuplicates')) {
      assert.ok([undefined, 'removeDuplicateInputItems', 'removeItemsSeenInPreviousExecutions'].includes(n.parameters?.operation), `${n.name}: operación ${n.parameters?.operation} no permitida`);
      if (n.parameters?.operation !== 'removeItemsSeenInPreviousExecutions') continue;
      assert.equal(n.parameters?.logic, 'removeItemsUpToStoredIncrementalKey', `${n.name}: logic debe ser removeItemsUpToStoredIncrementalKey (es ${n.parameters?.logic ?? 'el default removeItemsWithAlreadySeenKeyValues'})`);
      assert.match(String(n.parameters?.incrementalDedupeValue ?? ''), /^=\{\{\s*(Number\(\s*)?\$json\.id(\s*\))?\s*\}\}$/, `${n.name}: incrementalDedupeValue debe ser exactamente {{ $json.id }} (o Number($json.id))`);
      assert.equal(meta(archivo).clase, 'nuevo', `${n.name}: deduplicar entre ejecuciones solo en avisos de clase «nuevo» (un aviso de estado es un resumen periódico)`);
    }
    if (meta(archivo).clase === 'nuevo') {
      const dedupe = leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.removeDuplicates' && x.parameters?.operation === 'removeItemsSeenInPreviousExecutions');
      assert.equal(dedupe.length, 1, 'clase «nuevo»: exactamente un Remove Duplicates incremental por id');
      const w = leer(archivo);
      const inicio = w.nodes.filter((x) => DISPARADOR.test(x.type)).map((x) => x.name);
      const sinDedupe = alcanzables(w, inicio, new Set([dedupe[0].name]));
      for (const c of w.nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
        assert.ok(!sinDedupe.has(c.name), `${c.name}: el correo se alcanza sin pasar por ${dedupe[0].name}`);
      }
    }
  });

  test(`${archivo}: todo webhook entrante está autenticado por n8n`, () => {
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.webhook')) {
      assert.ok(['headerAuth', 'basicAuth'].includes(n.parameters?.authentication), `${n.name}: autenticación ${n.parameters?.authentication ?? 'none'}`);
      assert.ok(Object.keys(n.credentials ?? {}).length > 0, `${n.name}: sin credencial`);
    }
  });

  test(`${archivo}: todo IF con sus dos salidas y toda falla termina en Stop and Error`, () => {
    const w = leer(archivo);
    const tipo = (x) => w.nodes.find((y) => y.name === x)?.type;
    for (const n of w.nodes.filter((x) => x.type === 'n8n-nodes-base.if')) {
      for (const k of [0, 1]) assert.ok((w.connections?.[n.name]?.main?.[k] ?? []).length > 0, `${n.name}: salida ${k === 0 ? 'true' : 'false'} sin conectar`);
      // Un IF de validación: su rama false (main[1]) es una falla y no se traga.
      const falso = [...alcanzables(w, (w.connections[n.name].main[1] ?? []).map((c) => c.node))].map(tipo);
      assert.ok(falso.includes('n8n-nodes-base.stopAndError'), `${n.name}: la rama false tiene que terminar en Stop and Error`);
    }
    for (const n of w.nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend' && /^Enviar falla/.test(x.name))) {
      assert.equal(n.executeOnce, true, `${n.name}: executeOnce (un solo correo de falla por ejecución)`);
      const sig = (w.connections?.[n.name]?.main?.[0] ?? []).map((c) => tipo(c.node));
      assert.ok(sig.includes('n8n-nodes-base.stopAndError'), `${n.name}: después del correo de falla va Stop and Error (corre el errorWorkflow)`);
    }
  });

  test(`${archivo}: RemoteControl por POST JSON a index.php?r=admin/remotecontrol y sesión siempre liberada`, () => {
    const w = leer(archivo);
    const rpc = w.nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest' && /^RPC /.test(x.name));
    if (rpc.length === 0) return;
    for (const n of rpc) {
      const metodo = n.name.split(' ')[1];
      assert.equal(n.parameters?.method, 'POST', `${n.name}: JSON-RPC va por POST`);
      // urlFormat 'get' del kit (ops/configure.php:13): Yii1 lee la ruta de ?r=, no del path.
      assert.match(String(n.parameters?.url ?? ''), /^=\{\{\s*\$\(['"]Config['"]\)\.first\(\)\.json\.base_url\s*\}\}\/index\.php\?r=admin\/remotecontrol$/, `${n.name}: URL de RemoteControl`);
      assert.equal(n.parameters?.sendBody, true, `${n.name}: sin cuerpo JSON-RPC`);
      assert.ok([undefined, 'json'].includes(n.parameters?.contentType), `${n.name}: Content-Type application/json`);
      assert.equal(n.parameters?.specifyBody, 'json', `${n.name}: el cuerpo va como JSON`);
      assert.match(String(n.parameters?.jsonBody ?? ''), new RegExp(`method["']?\\s*:\\s*["']${metodo}["']`), `${n.name}: el cuerpo llama a ${metodo}`);
      assert.match(String(n.parameters?.jsonBody ?? ''), /id["']?\s*:\s*1\b/, `${n.name}: "id": 1 (LSjsonRPCServer no responde si id está vacío)`);
      assert.equal(n.parameters?.options?.response?.response?.responseFormat, 'json', `${n.name}: responseFormat json (la respuesta se lee como objeto)`);
    }
    const ifs = w.nodes.filter((x) => x.type === 'n8n-nodes-base.if');
    assert.deepEqual(ifs.map((x) => x.name).sort(), Object.keys(CONDICIONES).sort(), 'los IF son exactamente Config valida, Sesion valida y Resumen valido');
    for (const x of ifs) {
      const conds = x.parameters?.conditions?.conditions ?? [];
      assert.equal(conds.length, 1, `${x.name}: una sola condición`);
      assert.equal(conds[0].leftValue, CONDICIONES[x.name], `${x.name}: condición distinta del literal de la Tarea 2`);
      assert.deepEqual(conds[0].operator, { type: 'boolean', operation: 'true', singleValue: true }, `${x.name}: operador booleano «is true»`);
    }
    const resumen = rpc.find((x) => x.name === 'RPC get_summary');
    assert.ok(resumen, 'falta RPC get_summary');
    for (const re of [/\$\('Sesion'\)\.first\(\)\.json\.session_key/, /\$json\.encuestas/, /'completed_responses'/]) {
      assert.match(String(resumen.parameters?.jsonBody ?? ''), re, `RPC get_summary: el cuerpo no cumple ${re}`);
    }
    const conteo = w.nodes.find((x) => x.name === 'Conteo' && x.type === 'n8n-nodes-base.set');
    const cc = (conteo?.parameters?.assignments?.assignments ?? []).find((a) => a.name === 'completed_count');
    assert.ok(String(cc?.value ?? '').includes("typeof $json.result === 'object' ? 0"), 'Conteo: ERR_NO_DATA cuenta 0');
    const juntar = w.nodes.filter((x) => x.type === 'n8n-nodes-base.aggregate');
    assert.ok(juntar.length === 1 && juntar[0].parameters?.options?.keepMissing === true, 'Juntar conteos: options.keepMissing true (los dos arreglos quedan alineados)');
    assert.equal(juntar[0].parameters?.aggregate ?? 'aggregateIndividualFields', 'aggregateIndividualFields', 'Juntar conteos: aggregateIndividualFields (default)');
    const campos = juntar[0].parameters?.fieldsToAggregate?.fieldToAggregate ?? [];
    assert.deepEqual(campos.map((f) => f.fieldToAggregate), ['survey_id', 'completed_count'], 'Juntar conteos: survey_id y completed_count, en ese orden');
    assert.ok(campos.every((f) => f.renameField !== true), 'Juntar conteos: sin renombrar campos');
    const textoResumen = String(w.nodes.find((x) => x.name === 'Enviar resumen')?.parameters?.text ?? '');
    assert.ok(textoResumen.startsWith('='), 'Enviar resumen: text es expresión');
    for (const m of textoResumen.matchAll(/\{\{[\s\S]*?\}\}/g)) assert.ok(!m[0].includes('\n'), 'Enviar resumen: salto de línea crudo dentro de {{ }} (rompe el literal JS)');
    assert.match(textoResumen, /\.join\('\\n'\)/, "Enviar resumen: join('\\n') escapado dentro de la expresión");
    const disp = w.nodes.find((x) => DISPARADOR.test(x.type));
    assert.equal(disp?.parameters?.rule?.interval?.[0]?.field, 'days', 'disparador diario');
    assert.equal(disp?.parameters?.rule?.interval?.[0]?.triggerAtHour, 8, 'disparador a las 08:00');
    const y = (nombre) => w.nodes.find((x) => x.name === nombre)?.position?.[1];
    assert.ok(y('Enviar falla') > y('Enviar resumen') && y('RPC release_session_key (falla)') > y('Conteo'), 'la rama de falla va debajo de la de éxito (orden v1)');
    for (const n of w.nodes.filter((x) => !['RPC release_session_key (falla)', 'Enviar falla', 'Detener con error'].includes(x.name))) {
      assert.equal(n.position?.[1], 0, `${n.name}: y=0 (solo los tres nodos de falla van en y=300)`);
    }
    for (const n of ['RPC release_session_key (falla)', 'Enviar falla', 'Detener con error']) assert.equal(y(n), 300, `${n}: y=300`);
    const login = rpc.filter((x) => x.name === 'RPC get_session_key');
    assert.equal(login.length, 1, 'exactamente un RPC get_session_key');
    assert.equal(login[0].parameters?.genericAuthType, 'httpCustomAuth', 'el login usa la credencial Custom Auth limesurvey-api');
    const liberar = rpc.filter((x) => /^RPC release_session_key/.test(x.name));
    assert.ok(liberar.length >= 1, 'falta RPC release_session_key');
    for (const n of liberar) assert.match(String(n.parameters?.jsonBody ?? ''), /\$\('Sesion'\)\.first\(\)\.json\.session_key/, `${n.name}: libera la session key de Sesion`);
    for (const n of liberar) assert.equal(n.executeOnce, true, `${n.name}: executeOnce (una sola liberación por ejecución)`);
    // Ronda 5 de crítica: aristas exactas, onError, tipos de credencial y parámetros literales de la Tarea 2.
    const ARISTAS = [
      ['Cada día 08:00', 0, 'Config'], ['Config', 0, 'Config valida'],
      ['Config valida', 0, 'RPC get_session_key'], ['Config valida', 1, 'Detener con error'],
      ['RPC get_session_key', 0, 'Sesion valida'], ['RPC get_session_key', 1, 'Enviar falla'],
      ['Sesion valida', 0, 'Sesion'], ['Sesion valida', 1, 'Enviar falla'],
      ['Sesion', 0, 'Separar encuestas'], ['Separar encuestas', 0, 'RPC get_summary'],
      ['RPC get_summary', 0, 'Resumen valido'], ['RPC get_summary', 1, 'RPC release_session_key (falla)'],
      ['Resumen valido', 0, 'Conteo'], ['Resumen valido', 1, 'RPC release_session_key (falla)'],
      ['Conteo', 0, 'Juntar conteos'], ['Juntar conteos', 0, 'RPC release_session_key'],
      ['RPC release_session_key', 0, 'Enviar resumen'],
      ['RPC release_session_key (falla)', 0, 'Enviar falla'], ['RPC release_session_key (falla)', 1, 'Enviar falla'],
      ['Enviar falla', 0, 'Detener con error'],
    ];
    const aristas = Object.entries(w.connections).flatMap(([o, sal]) => (sal.main ?? []).flatMap((r, k) =>
      (r ?? []).map((c) => `${o}|${k}|${c.node}|${c.type}|${c.index}`))).sort();
    assert.deepEqual(aristas, ARISTAS.map(([o, k, d]) => `${o}|${k}|${d}|main|0`).sort(), 'conexiones distintas de la cadena de la Tarea 2');
    const nodo = (x) => w.nodes.find((y) => y.name === x);
    for (const x of ['RPC get_session_key', 'RPC get_summary', 'RPC release_session_key (falla)']) assert.equal(nodo(x)?.onError, 'continueErrorOutput', `${x}: onError continueErrorOutput`);
    assert.equal(nodo('RPC release_session_key')?.onError, undefined, 'RPC release_session_key: onError por defecto');
    assert.deepEqual(Object.keys(login[0].credentials ?? {}), ['httpCustomAuth'], 'login: solo la credencial httpCustomAuth');
    for (const x of w.nodes.filter((y) => y.type === 'n8n-nodes-base.emailSend')) {
      assert.deepEqual(Object.keys(x.credentials ?? {}), ['smtp'], `${x.name}: solo la credencial smtp`);
      assert.equal(x.parameters?.fromEmail, "={{ $('Config').first().json.remitente }}", `${x.name}: fromEmail desde Config.remitente`);
    }
    const sinId = (a) => ({ name: a.name, type: a.type, value: a.value });
    assert.deepEqual((nodo('Sesion')?.parameters?.assignments?.assignments ?? []).map(sinId), [
      { name: 'session_key', type: 'string', value: '={{ $json.result }}' },
      { name: 'encuestas', type: 'array', value: "={{ $('Config').first().json.encuestas.split(',').map((x) => Number(x.trim())) }}" },
    ], 'Sesion: asignaciones literales (encuestas como array)');
    assert.equal(nodo('Separar encuestas')?.parameters?.fieldToSplitOut, 'encuestas', 'Separar encuestas: fieldToSplitOut encuestas');
    const sid = (nodo('Conteo')?.parameters?.assignments?.assignments ?? []).find((a) => a.name === 'survey_id');
    assert.equal(sid?.value, "={{ Number($('Separar encuestas').item.json.encuestas) }}", 'Conteo.survey_id literal');
    const TEXTO_RESUMEN = [
      '=Respuestas completas por encuesta:',
      "{{ $('Juntar conteos').first().json.survey_id.map((s, i) => s + ': ' + $('Juntar conteos').first().json.completed_count[i]).join('\\n') }}",
      "Panel: {{ $('Config').first().json.panel_url }}",
    ].join('\n');
    assert.equal(nodo('Enviar resumen')?.parameters?.text, TEXTO_RESUMEN, 'Enviar resumen: text literal de la Tarea 2');
    assert.equal(nodo('Enviar resumen')?.parameters?.subject, 'LimeSurvey: resumen diario de respuestas completas');
    assert.equal(nodo('Enviar falla')?.parameters?.subject, 'LimeSurvey: falló el resumen de respuestas');
    const det = nodo('Detener con error')?.parameters ?? {};
    assert.deepEqual(Object.keys(det).filter((k) => !['errorType', 'errorMessage'].includes(k)), [], 'Detener con error: solo errorType y errorMessage');
    assert.equal(det.errorType ?? 'errorMessage', 'errorMessage', 'Detener con error: errorType errorMessage (default)');
    assert.equal(det.errorMessage, 'Falló el resumen de respuestas de LimeSurvey');
    assert.deepEqual(nodo('Cada día 08:00')?.parameters?.rule, { interval: [{ field: 'days', triggerAtHour: 8 }] }, 'disparador: días a las 08 (minuto por defecto 0)');
    assert.ok(w.nodes.some((x) => x.name === 'Sesion' && x.type === 'n8n-nodes-base.set'), 'falta el Set «Sesion» tras el login exitoso');
    // Con la sesión abierta, ningún correo ni Stop and Error se alcanza sin pasar por RPC release_session_key.
    const abierta = alcanzables(w, ['Sesion'], new Set(liberar.map((x) => x.name)));
    for (const x of w.nodes.filter((y) => ['n8n-nodes-base.emailSend', 'n8n-nodes-base.stopAndError'].includes(y.type))) {
      assert.ok(!abierta.has(x.name), `${x.name}: se alcanza con la sesión abierta, sin pasar por RPC release_session_key`);
    }
    // Tras la liberación el ítem es la respuesta {id, result: "OK", error}: el correo lee los conteos con $('Juntar conteos').
    const trasLiberar = alcanzables(w, liberar.filter((x) => x.name === 'RPC release_session_key').map((x) => x.name));
    for (const x of w.nodes.filter((y) => y.type === 'n8n-nodes-base.emailSend' && trasLiberar.has(y.name))) {
      const { toEmail, fromEmail, ...resto } = x.parameters ?? {};
      assert.doesNotMatch(JSON.stringify(resto), /\$json\b/, `${x.name}: después de RPC release_session_key el ítem ya no tiene los conteos; leer de $('Juntar conteos')`);
    }
  });

  test(`${archivo}: cada tipo de nodo usado figura en la tabla de nodos del README`, () => {
    const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
    const filas = readme.split('\n').filter((l) => l.trim().startsWith('|'));
    for (const n of leer(archivo).nodes) {
      const fila = filas.find((l) => l.split('|')[1]?.trim().replace(/`/g, '') === n.type);
      assert.ok(fila, `README sin fila | ${n.type} | typeVersion | URL |`);
      if (n.typeVersion !== undefined) assert.ok(fila.split('|').some((c) => c.trim().replace(/`/g, '') === String(n.typeVersion)), `README: typeVersion de ${n.type} no coincide`);
    }
  });
}

test('README: retención obligatoria de ejecuciones con error', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /EXECUTIONS_DATA_PRUNE=true/, 'README sin EXECUTIONS_DATA_PRUNE=true');
  const m = readme.match(/EXECUTIONS_DATA_MAX_AGE=(\d+)/);
  assert.ok(m && Number(m[1]) > 0 && Number(m[1]) <= 168, 'README: EXECUTIONS_DATA_MAX_AGE=<horas>, como máximo 168 (7 días)');
});

test('README: endpoints con su doc oficial, credenciales, versión mínima y Descartados', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /^\|\s*endpoint/im, 'README sin la tabla «| endpoint/evento | URL de la doc oficial | versión |»');
  assert.ok([...readme.matchAll(/https:\/\/[^\s|)]+/g)].some((m) => !m[0].includes('docs.n8n.io')), 'README sin URL de la doc oficial de la app');
  assert.match(readme, /n8n >= \d+\.\d+/, 'README sin la versión mínima de n8n');
  assert.match(readme, /n8n-nodes-base@\d+\.\d+\.\d+/, 'README sin la evidencia del paquete n8n-nodes-base@X.Y.Z');
  assert.match(readme, /^#+\s*Descartados/m, 'README sin sección «Descartados»');
  assert.match(readme, /Sustainable Use/i, 'README sin el aviso de licencia');
  for (const c of kit.credenciales) assert.ok(readme.includes(c), `README no explica la credencial ${c}`);
  const filas = readme.split('\n').filter((l) => l.trim().startsWith('|'));
  for (const f of archivos) {
    for (const n of leer(f).nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      const ruta = String(n.parameters?.url ?? '').split('}}').pop().split('?')[0].split('{{')[0].replace(/\/$/, '');
      if (!ruta) continue;
      const fila = filas.find((l) => l.includes(ruta) && /https:\/\/(?!docs\.n8n\.io)/.test(l));
      assert.ok(fila, `README sin fila de endpoint con URL oficial para ${ruta} (${f}: ${n.name})`);
    }
  }
});

test('CI: setup-node@v4 con Node 22 después de checkout y antes del test', () => {
  const dir = join(raiz, '..', '.github', 'workflows');
  const ymls = readdirSync(dir).filter((f) => /\.ya?ml$/.test(f));
  const sinComentarios = (f) => readFileSync(join(dir, f), 'utf8').split('\n').filter((l) => !l.trim().startsWith('#'));
  const conTest = ymls.filter((f) => sinComentarios(f).some((l) => l.includes('node --test n8n/test/workflows.test.mjs')));
  assert.equal(conTest.length, 1, 'un solo workflow de CI corre node --test n8n/test/workflows.test.mjs');
  const l = sinComentarios(conTest[0]);
  const i = (re) => l.findIndex((x) => re.test(x));
  const sangria = (x) => x.match(/^\s*/)[0].length;
  const checkout = i(/uses:\s*actions\/checkout@/);
  const setup = i(/uses:\s*actions\/setup-node@v4\b/);
  const version = i(/^\s+node-version:\s*['"]?22['"]?\s*$/);
  const corre = i(/^\s*-\s*run:\s*node --test n8n\/test\/workflows\.test\.mjs\s*$/);
  assert.ok(corre >= 0, 'el paso es exactamente «- run: node --test n8n/test/workflows.test.mjs»');
  for (const k of [corre + 1, corre + 2]) assert.doesNotMatch(l[k] ?? '', /^\s+(if|continue-on-error):/, 'el paso del test sin if ni continue-on-error');
  assert.match(l[setup + 1] ?? '', /^\s+with:\s*$/, 'setup-node@v4 lleva su bloque with');
  assert.ok(checkout >= 0 && setup > checkout, 'actions/setup-node@v4 después de actions/checkout');
  assert.ok(version > setup + 1 && version <= setup + 3, "node-version: '22' dentro del with de setup-node");
  for (let k = setup + 2; k <= version; k++) assert.ok(sangria(l[k]) > sangria(l[setup + 1]), "node-version: '22' dentro del with de setup-node");
  assert.ok(corre > version, 'el test corre después de setup-node');
  // Mismo job: los tres pasos tienen la misma sangría de «- » y ninguna línea entre ellos sale de esa lista de steps.
  // El checkout puede ser «- name: …» con «uses:» en la línea siguiente (ci.yml:16-17): la sangría del paso es la de
  // la primera línea «- » hacia atrás desde el uses del checkout.
  let guion = checkout;
  while (guion >= 0 && !/^\s*-\s/.test(l[guion])) guion--;
  assert.ok(guion >= 0, 'el checkout no está dentro de una lista de steps');
  const paso = sangria(l[guion]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-limesurvey-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

Commit:

```bash
git -C /home/cesar/ai-worktrees/n8n-limesurvey add -- n8n/kit.json n8n/test/workflows.test.mjs
git -C /home/cesar/ai-worktrees/n8n-limesurvey -c core.fsmonitor=false commit --only -m "test(n8n): contrato del workflow de resumen de LimeSurvey (RemoteControl por ?r=, sesión siempre liberada, fallas con Stop and Error)" -- n8n/kit.json n8n/test/workflows.test.mjs
```

## Tarea 2 — Workflows y CI

Pasos: (1) crear `n8n/workflows/resumen-respuestas.json` con la cadena exacta de abajo (las `typeVersion` fijadas de
`n8n-nodes-base@1.64.0` que lista la cadena; no elijas otras); (2) crear `n8n/README.md` con lo que el test exige; (3) editar `ci.yml`; (4) correr
la verificación en verde; (5) commit. Tests de aceptación: todo `n8n/test/workflows.test.mjs` en verde (no se edita).

- `n8n/workflows/resumen-respuestas.json` (aviso, clase `estado`, `name` que empieza por `resumen-respuestas`): resumen
  **diario** del conteo acumulado de respuestas completas por encuesta. `settings` además con
  `"timezone": "America/Santiago"` (el Schedule Trigger usa la zona del workflow y si no, `GENERIC_TIMEZONE`, que por
  defecto es `America/New_York`; `ScheduleTrigger.node.ts:415` `this.getTimezone()`; el test lo exige).
  **Versión fijada: `n8n-nodes-base@1.64.0`** (README: `n8n >= 1.64` y `n8n-nodes-base@1.64.0`). `typeVersion` exactas,
  verificadas en ese paquete (`defaultVersion`/`version` de cada nodo) y exigidas por el test: `scheduleTrigger` 1.2,
  `set` 3.4, `httpRequest` 4.2, `if` 2.2, `splitOut` 1, `aggregate` 1, `emailSend` 2.1, `stopAndError` 1. La credencial
  `httpCustomAuth` existe en esa versión (`credentials/HttpCustomAuth.credentials.ts`).
  Cadena exacta (nombres de nodo literales):
  - `Cada día 08:00` (`n8n-nodes-base.scheduleTrigger`): `{"rule": {"interval": [{"field": "days", "triggerAtHour": 8}]}}`
    (hora literal en el disparador; Config no la puede fijar porque va después).
  - `Config` (Set, solo literales, todos `type: "string"`): `base_url` = `https://REEMPLAZAR`, `aviso_para` =
    `REEMPLAZAR@example.cl`, `remitente` = `REEMPLAZAR@example.cl`, `encuestas` = `REEMPLAZAR` (ids numéricos separados por coma), `panel_url` =
    `https://REEMPLAZAR/index.php?r=admin`.
  - `Config valida` (IF): `leftValue` literal
    `={{ $json.base_url.startsWith('https://') && !$json.base_url.includes('REEMPLAZAR') && !$json.aviso_para.includes('REEMPLAZAR') && !$json.remitente.includes('REEMPLAZAR') && !$json.panel_url.includes('REEMPLAZAR') && $json.encuestas.split(',').map((x) => x.trim()).every((x) => /^[1-9][0-9]*$/.test(x)) }}`.
    `false` (p. ej. `encuestas`, `base_url` o `aviso_para` quedaron en `REEMPLAZAR`, o `base_url` es `http://`: el login
    manda usuario y clave en el cuerpo; así ningún correo sale hacia ni desde `example.cl`) → **`Detener con error` directo, sin correo** (con la
    configuración incompleta no hay destinatario ni remitente válidos; el `errorWorkflow` del cliente avisa). `true` → `RPC get_session_key`.
  - Todo IF lleva **literal** (salvo el `leftValue`) `"parameters": {"conditions": {"options": {"caseSensitive": true,
    "leftValue": "", "typeValidation": "strict", "version": 2}, "conditions": [{"id": "<uuid>", "leftValue": "={{ … }}",
    "rightValue": "", "operator": {"type": "boolean", "operation": "true", "singleValue": true}}], "combinator": "and"},
    "options": {}}` (IF 2.2 usa la versión 2 del filtro: `IfV2.node.ts:42`). Los `leftValue` de los tres IF son los
    literales de esta cadena, carácter por carácter (el test los compara con `CONDICIONES`).
  - Cada nodo con `id` UUID v4 único y `position` `[x, y]`: x de 220 en 220 de izquierda a derecha según la cadena; **todos**
    los nodos en y=0 (disparador, `Config`, los tres IF, los RPC de éxito, `Sesion`, `Separar encuestas`, `Conteo`,
    `Juntar conteos`, `Enviar resumen`) salvo los tres de falla (`RPC release_session_key (falla)`, `Enviar falla`,
    `Detener con error`), que van en y=300 (el test lo exige nodo por nodo), para que `executionOrder: v1`
    corra primero la de arriba (el test exige que la falla quede debajo).
  - Todo nodo `RPC …` lleva `"options": {"response": {"response": {"responseFormat": "json"}}}` (el test lo exige;
    LimeSurvey responde `content-type: application/json`, `LSjsonRPCServer.php:63`, y así no depende del autodetect).
  - `RPC get_session_key` (HTTP Request, `onError: "continueErrorOutput"`): `method: POST`, `url` =
    `={{ $('Config').first().json.base_url }}/index.php?r=admin/remotecontrol`, `authentication: genericCredentialType`,
    `genericAuthType: httpCustomAuth`, credencial `{"httpCustomAuth": {"name": "limesurvey-api"}}`, `sendBody: true`,
    `contentType: json`, `specifyBody: json`, `jsonBody` literal `{"method":"get_session_key","params":[],"id":1}` (la
    credencial pone `params`). Salida de error → `Enviar falla`.
  - `Sesion valida` (IF): `leftValue` literal `={{ $json.error === null && typeof $json.result === 'string' }}`. `false` →
    `Enviar falla` (no hay sesión que liberar).
  - `Sesion` (Set), `assignments.assignments` literal: `{"name": "session_key", "type": "string", "value":
    "={{ $json.result }}"}` y `{"name": "encuestas", "type": "array", "value":
    "={{ $('Config').first().json.encuestas.split(',').map((x) => Number(x.trim())) }}"}` (tipo `array`: con `string`
    el Split Out no separa).
  - `Separar encuestas` (Split Out, `fieldToSplitOut: "encuestas"`): un ítem `{encuestas: <id>}` por encuesta.
  - `RPC get_summary` (HTTP Request, `onError: "continueErrorOutput"`, sin credencial, `authentication: none`): mismo
    POST/URL/cuerpo JSON; `jsonBody` = `={{ JSON.stringify({ method: 'get_summary', params: [$('Sesion').first().json.session_key,
    $json.encuestas, 'completed_responses'], id: 1 }) }}`. Salida de error → `RPC release_session_key (falla)`.
  - `Resumen valido` (IF): `leftValue` literal
    `={{ $json.error === null && (typeof $json.result === 'object' ? $json.result?.error_code === 'ERR_NO_DATA' : !Number.isNaN(Number($json.result))) }}`
    (`ERR_NO_DATA` = encuesta sin tabla de respuestas, cuenta 0, `remotecontrol_handle.php:841`; un `result` no numérico
    va a falla en vez de llegar como `NaN`). `false` → `RPC release_session_key (falla)`.
  - `Conteo` (Set, solo estos dos campos, `type: "number"`): `survey_id` =
    `={{ Number($('Separar encuestas').item.json.encuestas) }}`, `completed_count` =
    `={{ typeof $json.result === 'object' ? 0 : Number($json.result) }}`.
  - `Juntar conteos` (Aggregate, `aggregate: aggregateIndividualFields`, `fieldsToAggregate.fieldToAggregate` =
    `[{"fieldToAggregate": "survey_id"}, {"fieldToAggregate": "completed_count"}]`, `"options": {"keepMissing": true}`
    — `Aggregate.node.ts:226,261` en `n8n-nodes-base@1.64.0`; sin ella se descartan nulos y los arreglos se
    desalinean): un solo ítem con dos arreglos alineados.
  - `RPC release_session_key` (HTTP Request, `executeOnce: true`, sin credencial, `onError` por defecto): `jsonBody` =
    `={{ JSON.stringify({ method: 'release_session_key', params: [$('Sesion').first().json.session_key], id: 1 }) }}`.
    → `Enviar resumen`. Ojo: el HTTP Request reemplaza el ítem por `{"id":1,"result":"OK","error":null}`, así que el
    correo **no** lee `$json`.
  - `Enviar resumen` (emailSend, credencial `{"smtp": {"name": "limesurvey-smtp"}}`, `toEmail` exacto
    `={{ $('Config').first().json.aviso_para }}`, `fromEmail` exacto `={{ $('Config').first().json.remitente }}` (también en `Enviar falla`), `emailFormat: "text"`,
    `options: {"appendAttribution": false}` — en 2.1 el default es `true`, `EmailSend/v2/send.operation.ts:298-300`;
    nunca un parámetro llamado `body`), `subject` literal «LimeSurvey: resumen diario de respuestas completas», `text` =
    tal como va **en el archivo JSON** (fuera de `{{ }}` el salto es `\n` del JSON; dentro, `\\n`, para que el literal JS
    quede `'\n'` y no un salto crudo que rompe la expresión; el test lo exige):
    `"text": "=Respuestas completas por encuesta:\n{{ $('Juntar conteos').first().json.survey_id.map((s, i) => s + ': ' + $('Juntar conteos').first().json.completed_count[i]).join('\\n') }}\nPanel: {{ $('Config').first().json.panel_url }}"`.
    Sin títulos de encuesta ni respuestas (el test exige que tras `RPC release_session_key` el correo no lea `$json`).
  - `RPC release_session_key (falla)` (HTTP Request, `executeOnce: true`, `onError: "continueErrorOutput"`, sin
    credencial, mismo cuerpo que la liberación normal): **ambas** salidas → `Enviar falla` (si la liberación misma
    falla, el correo de falla sale igual).
  - `Enviar falla` (emailSend, `executeOnce: true`, misma credencial, destinatario, remitente, `emailFormat: "text"` y
    `options: {"appendAttribution": false}`): `subject` literal «LimeSurvey: falló el resumen de respuestas», `text`
    literal «Falló el resumen de respuestas; revisar la ejecución en n8n.», sin leer campos del ítem →
    `Detener con error`.
  - `Detener con error` (`n8n-nodes-base.stopAndError`, `errorType: errorMessage`, `errorMessage` literal «Falló el
    resumen de respuestas de LimeSurvey»): la ejecución queda fallida y corre el `errorWorkflow` del cliente.
  Si una encuesta falla y otras no, `executionOrder: v1` corre una rama completa antes que la otra: puede salir el
  resumen parcial y luego la falla (con las posiciones fijadas, la rama de éxito corre primero); en ambos casos la
  sesión se libera y la ejecución termina fallida. Liberar dos veces es seguro: `release_session_key`
  (`remotecontrol_handle.php:112-120`) hace `Session::model()->deleteAllByAttributes(['id' => $sSessionKey])`, borra
  las vencidas y devuelve `'OK'` sin validar que la clave exista (no lanza con una clave ya borrada). Si ninguna encuesta responde bien, `Conteo` y
  `Juntar conteos` no corren: no sale resumen, sale solo `Enviar falla`. El README lo dice.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `limesurvey-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real; la **primera columna** es el tipo completo entre comillas invertidas,
p. ej. `` `n8n-nodes-base.httpRequest` ``, y ninguna otra tabla empieza por un tipo de nodo) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo cortada en `?`, la URL oficial y si pagina: aquí la fila es `/index.php` con
`?r=admin/remotecontrol` y los métodos `get_session_key`, `get_summary`, `release_session_key` en la misma fila, y la
URL https://www.limesurvey.org/manual/RemoteControl_2_API; no cambies la URL del nodo), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI (`.github/workflows/ci.yml`): en el primer job (`validacion`), después del paso completo de checkout — es decir,
después de `ci.yml:19` (`fetch-depth: 0`), no justo después de la línea `uses:` —, insertar con la sangría de 6
espacios de los demás pasos `- uses: actions/setup-node@v4` con `with:` / `node-version: '22'` y luego
`- run: node --test n8n/test/workflows.test.mjs`. No toques otros pasos (el checkout `- name:` + `uses:` se queda
como está: el test toma la sangría de su línea `- `). El test lo
comprueba (orden, versión y que no esté comentado).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-limesurvey-r6 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-limesurvey-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

Commit:

```bash
git -C /home/cesar/ai-worktrees/n8n-limesurvey add -- n8n/workflows/resumen-respuestas.json n8n/README.md .github/workflows/ci.yml
git -C /home/cesar/ai-worktrees/n8n-limesurvey -c core.fsmonitor=false commit --only -m "feat(n8n): resumen diario de respuestas de LimeSurvey por RemoteControl y test del contrato en CI" -- n8n/workflows/resumen-respuestas.json n8n/README.md .github/workflows/ci.yml
```

## Tarea 3 — README

Pasos: (1) completar la prosa de `n8n/README.md` con la lista de abajo; (2) verificación; (3) commit. Tests de
aceptación: `n8n/test/workflows.test.mjs` sigue verde y el `grep` de la verificación encuentra cada requisito.

- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), el riesgo y permiso mínimo de cada credencial (usuario dedicado, solo lectura si existe,
  rotación), la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n** con que se escribieron (`n8n >= X.Y`, confirmada en docs.n8n.io para
  cada nodo usado: `Remove Duplicates` en modo incremental, `Filter`, opciones de paginación; evidencia
  aceptada: el paquete publicado `n8n-nodes-base@X.Y.0` declara la `typeVersion`), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).
- Específico de LimeSurvey (objeción 10): activar RemoteControl en **Configuración global → Interfaces → «RPC interface
  enabled» = JSON-RPC** (https://www.limesurvey.org/manual/Global_settings#Interfaces); frase literal ««Publish API on
  /admin/remotecontrol» apagado» (en una sola línea del README). Usuario dedicado: frase literal «sin superadministrador» ni
  permisos globales, con el permiso de encuesta, frase literal ««Survey» → Read», solo en las encuestas listadas en `Config.encuestas` (es lo que comprueba `get_summary`:
  `hasSurveyPermission($iSurveyID, 'survey', 'read')`, `remotecontrol_handle.php:816` en `7.5.1+261007`). La credencial
  `limesurvey-api` es Custom Auth con `{"body": {"params": ["<usuario>", "<clave>"]}}` y se usa solo en el login (por qué:
  la mezcla superficial del cuerpo pisaría `params`); `limesurvey-smtp` es la credencial SMTP del remitente. La URL es
  `index.php?r=admin/remotecontrol` por `urlFormat: get` (`ops/configure.php:13`). `ERR_NO_DATA` cuenta 0. Una falla
  envía `Enviar falla` y termina en `Stop and Error`, así corre el `errorWorkflow`. El conteo es acumulado (no «nuevas»).
  Además, frases literales: «`base_url` debe ser `https://`; no usar http» (el login manda usuario y clave en el
  cuerpo), «si ninguna encuesta responde bien, no sale resumen; sale solo `Enviar falla`» y «example.cl no es un dominio
  reservado: reemplazar `aviso_para` y `remitente` antes de activar» (con algún `REEMPLAZAR` en `Config` el workflow se
  detiene con error sin enviar correo). Versión: `n8n >= 1.64` y
  `n8n-nodes-base@1.64.0`, con la zona `America/Santiago` del workflow explicada (cambiarla si el cliente está en otra).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-limesurvey-r6 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-limesurvey-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q \"r=admin/remotecontrol\" n8n/README.md && grep -qi superadmin n8n/README.md && grep -q Global_settings n8n/README.md && grep -q base_url n8n/README.md && grep -q \"no usar http\" n8n/README.md && grep -q \"no sale resumen\" n8n/README.md && grep -q \"n8n >= 1.64\" n8n/README.md && grep -q America/Santiago n8n/README.md && grep -q ERR_NO_DATA n8n/README.md && grep -q \"Custom Auth\" n8n/README.md && grep -q \"Read\" n8n/README.md && grep -q errorWorkflow n8n/README.md && grep -q \"Publish API\" n8n/README.md && grep -q limesurvey-smtp n8n/README.md && grep -q aviso_para n8n/README.md && grep -qF \"sin superadministrador\" n8n/README.md && grep -qF \"«Publish API on /admin/remotecontrol» apagado\" n8n/README.md && grep -qF \"«Survey» → Read\" n8n/README.md && grep -qF \"example.cl no es un dominio reservado\" n8n/README.md"'
```

Commit:

```bash
git -C /home/cesar/ai-worktrees/n8n-limesurvey -c core.fsmonitor=false commit --only -m "docs(n8n): activación de RemoteControl, permiso mínimo del usuario dedicado y manejo de fallas" -- n8n/README.md
```

## Tarea 4 — Cierre local

Pasos: correr los tres comandos; no hay commit (todo quedó commiteado en las tareas 1-3). Tests de aceptación: suite
verde, sin atribución a IA en los commits y árbol limpio en `n8n/` y `.github/`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-limesurvey-r6 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-limesurvey-r6 final 'bash -c "! git log 12adf79..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-limesurvey-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Fuera de alcance

- Cobros, pagos, facturación (tanda aparte, zona sensible). Tocar la app del kit, su compose o su documentación fuera
  de `n8n/`. Desplegar n8n. Push, PR o merge.

## Crítica del plan

Plantilla común de la tanda A criticada por Opus en `n8n-chatwoot` (ronda 1: 15 objeciones incorporadas: firma sobre
cuerpo crudo con IF→401 conectado y secreto desde Config, árbol cerrado de webhooks, filtro de evento, minimización
probada en `emailSend`, auth de HTTP sin cabeceras a mano, credenciales solo nombre, `executionOrder`, errores no
tragados, correos literales, `Remove Duplicates`, `Filter` para antigüedad, versión mínima de n8n, URL de docs, paso
de CI fijo). Ronda 2 (13 objeciones): se elimina la verificación HMAC dentro de n8n (webhooks solo con
autenticación de n8n o sondeo), `Split Out` + clave de deduplicación con estado, minimización ampliada (`body`,
`meta`, volcados de `$json`), secretos de Config en `REEMPLAZAR`, `saveManualExecutions: false`, tablas de endpoints
y nodos en el README comprobadas por el test, `errorWorkflow` documentado, avisos solo GET. Ronda 3 (13 objeciones): README con la
tabla de nodos desde la Tarea 2, ventana de tiempo antes de deduplicar, salud con reintento por `Wait`, paginación con
tope, avisos solo GET, destinatario desde Config, `pinData`/`staticData`/`instanceId` prohibidos, credenciales
declaradas usadas, minimización ampliada; cadenas de nodos explícitas en los datos del kit. Tras tres rondas se sella
con `ARQ_CRITICA_PLAN=0`: las objeciones restantes son de detalle de la API de cada app y las cubre la revisión de
Copilot cuenta 2 sobre el JSON construido. Los demás kits heredan la plantilla y se sellan igual.

r6 (este plan) se sella con la crítica activa, nunca con `ARQ_CRITICA_PLAN=0`; lo de arriba es historia de la plantilla.

r5: la plantilla corregida (test nuevo, con 36 mutaciones que fallan y un ejemplo conforme que pasa:
`~/ai-worktrees/_carriles/n8n/probar-plantilla-r5.py`) se critica una vez con Copilot cuenta 3 sobre un kit
representativo; cada kit regenerado se critica a la medida antes de construir.

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `limesurvey-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Respuesta a la crítica (ronda 1)

Crítica Opus `critica-plan.md` (10 objeciones). Todas aceptadas; ninguna era falsa. Comprobación: el test literal se
extrajo del plan y corrió contra un workflow conforme a la cadena de la Tarea 2 (17/17 en verde, con el `ci.yml`
insertado tras `ci.yml:19`), contra el `ci.yml` actual (solo falla el test de CI, como se espera) y contra 10
mutaciones que fallan todas: credencial en `get_summary`, `Enviar falla` sin `Stop and Error`, error de `get_summary`
directo al correo sin liberar, URL `/index.php/admin/remotecontrol`, liberación sin `executeOnce`, correo con
`$json.result`, `Enviar falla` sin `executeOnce`, rama `false` de un IF sin conectar, `id: 0` y rama `false` sin
`Stop and Error`.

1. **URL** — aceptada. `ops/configure.php:13` (`urlFormat: get`). URL fija `…/index.php?r=admin/remotecontrol`
   (Diagnóstico y Tarea 2); el test nuevo de RemoteControl la exige literal; la fila del README es `/index.php` y el
   plan avisa que no se corrija la URL para cuadrarla.
2. **Credencial SMTP** — aceptada. `kit.json` declara `limesurvey-api` y `limesurvey-smtp`; la regla de cambios de
   `kit.json` lo menciona.
3. **CI** — aceptada. El test toma la sangría de la primera línea `- ` hacia atrás desde el `uses:` del checkout, y la
   Tarea 2 dice insertar después de `ci.yml:19`. Comprobado con el `ci.yml` real.
4. **Custom Auth** — opción (a). Evidencia: `HttpRequestV3.node.ts` (`n8n@1.64.0`:509-511) mezcla el `body` de la
   credencial de forma superficial, así que pisaría `params`. Solo `RPC get_session_key` lleva `limesurvey-api`
   (`genericAuthType: httpCustomAuth`, credencial `{"body":{"params":["<usuario>","<clave>"]}}`); el test exime de la
   credencial a `^RPC (?!get_session_key$)` y les **exige** ir sin credencial, conservando la prohibición de auth a
   mano. El cuerpo exacto de cada RPC está fijado (`method`, `params`, `id: 1`, `Content-Type: application/json`), y el
   test lo comprueba (`LSjsonRPCServer.php:16-19,61`).
5. **Frecuencia** — aceptada. Disparador diario a las 08:00 literal; `kit.json` con la descripción pedida; se quita
   `Config.hora_resumen` de la regla `estado`; archivo renombrado a `resumen-respuestas.json`.
6. **`result` fuera de la lista blanca** — aceptada. `Set Conteo` emite solo `{survey_id, completed_count}` y
   `Aggregate`; el correo usa `$json.survey_id` y `$json.completed_count`.
7. **Topología** — aceptada, con la cadena de la crítica (nombres literales en la Tarea 2). Test nuevo: desde `Sesion`
   ningún correo ni `Stop and Error` se alcanza sin pasar por un `RPC release_session_key*`, y toda liberación lleva
   `executeOnce: true`. Si falla `get_session_key` va directo a `Enviar falla`.
8. **Errores tragados** — aceptada. `stopAndError` entra en `TIPOS_PERMITIDOS`; una salida de error `continueErrorOutput`
   debe llegar a `Wait`, `Respond to Webhook` o a correo **y** `Stop and Error`; la rama `false` de todo IF debe
   llegar a `Stop and Error`; `Enviar falla` lleva `executeOnce` y conecta a `Stop and Error`. Verificado:
   `StopAndError.node.ts` existe en `n8n@1.64.0` (typeVersion 1, `errorType: errorMessage`).
9. **`No available data`** — confirmada en `remotecontrol_handle.php:841` (`7.5.1+261007`): con `completed_responses`
   solo ocurre si no existe la tabla de respuestas → `ERR_NO_DATA` se mapea a `completed_count: 0`. Además,
   `LSjsonRPCServer.php:38` compara `!== false`, así que un conteo `0` es éxito y no genera falso error.
10. **Permisos** — aceptada. README (Tarea 3): usuario sin superadministrador, permiso de encuesta «Survey» → Read solo
    en las encuestas listadas (`remotecontrol_handle.php:816`), activación en Configuración global → Interfaces
    (https://www.limesurvey.org/manual/Global_settings#Interfaces) y API en
    https://www.limesurvey.org/manual/RemoteControl_2_API. La verificación de la Tarea 3 lo comprueba con `grep`.

## Respuesta a la crítica (ronda 2)

Crítica Opus ronda 2 (8 objeciones), todas aceptadas. El crítico no pudo abrir las fuentes; se re-verificaron el
10-dic en `github.com/n8n-io/n8n` tag `n8n@1.64.0`. Simulación repetida: 17/17 en verde con el workflow conforme y 15
mutaciones que fallan (las 10 de la ronda 1 más: correo que lee `$json` tras la liberación, sin `appendAttribution:
false`, sin `timezone`, `typeVersion` distinta y rama `false` de `Encuestas validas` sin conectar).

1. **`Enviar resumen` leía `$json` tras el HTTP de liberación** — aceptada; era un bug real. El texto lee
   `$('Juntar conteos').first().json.survey_id` / `.completed_count`; el test nuevo prohíbe `$json` en todo correo
   alcanzable desde `RPC release_session_key`.
2. **Zona horaria** — aceptada. `settings.timezone: "America/Santiago"` exigido por el test (`ScheduleTrigger.node.ts:415`
   usa `this.getTimezone()`; `workflow/src/Interfaces.ts:2345` `timezone?: 'DEFAULT' | string`); README lo explica.
3. **typeVersion y versión mínima** — aceptada. Fijadas desde `n8n-nodes-base@1.64.0` (`defaultVersion`/`version`):
   `scheduleTrigger` 1.2, `set` 3.4, `httpRequest` 4.2, `if` 2.2, `splitOut` 1, `aggregate` 1, `emailSend` 2.1,
   `stopAndError` 1; el test las exige (`VERSIONES`). README `n8n >= 1.64` y `n8n-nodes-base@1.64.0`.
   `HttpCustomAuth.credentials.ts` existe en ese tag.
4. **IF sin especificar** — aceptada. JSON literal de `conditions` con filtro versión 2 (`IfV2.node.ts:42`),
   `typeValidation: strict`, operador booleano `true` con `singleValue: true`.
5. **Tipo de `encuestas` y validación de ids** — aceptada. `Sesion` con `encuestas` `type: array` y `session_key`
   `type: string`. Nuevo IF `Encuestas validas` **antes** del login (no abre sesión): si algún id no es entero positivo
   (`REEMPLAZAR` incluido) va a `Enviar falla → Detener con error`.
6. **Atribución de n8n** — aceptada. `EmailSend/v2/send.operation.ts:298-300`: en 2.1 el default es `true`. Ambos
   correos con `options.appendAttribution: false` (exigido por el test), `emailFormat: text` y `text`.
7. **HTTPS** — aceptada. README con «`base_url` debe ser `https://`; no usar http»; la verificación de la Tarea 3 lo
   busca.
8. **Resumen vacío** — aceptada. Frase literal en la Tarea 2 y en el README; la verificación busca «no sale resumen».

## Respuesta a la crítica (ronda 3)

Crítica Opus ronda 3 (7 objeciones). Se aplican todas en el plan y el test; quedan **sin sellar** porque se agotó el
máximo de sellados de esta sesión (1 previo + 2). Simulación repetida tras aplicarlas: test literal en verde contra el
workflow conforme (17/17) y las 22 mutaciones fallan, incluidas las nuevas: IF `={{ true }}`, sin `responseFormat`,
sin `keepMissing`, nodo sin `id`, falla encima del éxito, `triggerAtHour: 9` y `get_summary` con `'all'`.

1. **Formato de la respuesta** — premisa falsa, corrección aplicada igual. `LSjsonRPCServer.php:63` (tag
   `7.5.1+261007`) envía `header('content-type: application/json')`; el `text/javascript` es del `jsonRPCServer` base
   (`jsonRPCServer.php:81`), que `LSjsonRPCServer::handle` sobrescribe. Aun así, todos los `RPC …` fijan
   `options.response.response.responseFormat: "json"` (`HttpRequest/V3/Description.ts`, opción `responseFormat`) y el
   test lo exige.
2. **Lógica sin test** — aceptada. `CONDICIONES` con los tres `leftValue` literales y su operador, cuerpo de
   `get_summary` (session key, `$json.encuestas`, `'completed_responses'`), cuerpo de cada liberación, mapeo a 0 en
   `Conteo`, `keepMissing` y disparador `days`/08.
3. **`position` e `id`** — aceptada. UUID v4 únicos y `position` en cuadrícula; falla en y=300 debajo del éxito; el
   test lo comprueba.
4. **`http://`** — aceptada. El IF pasa a `Config valida` y exige `base_url` con `https://`.
5. **Desalineación** — aceptada. `keepMissing: true` (`Aggregate.node.ts:226,261`) y `Resumen valido` rechaza un
   `result` no numérico.
6. **Doble liberación** — afirmación verificada con cita (`remotecontrol_handle.php:112-120`: borra por id y devuelve
   `'OK'` sin comprobar existencia). Además `RPC release_session_key (falla)` lleva `continueErrorOutput` con ambas
   salidas a `Enviar falla`.
7. **Fila del README** — aceptada. El test busca la fila cuya primera celda es el tipo exacto; la Tarea 2 lo dicta.

## Respuesta a la crítica (ronda 4)

Crítica Opus ronda 4 (8 objeciones), aplicadas por el arquitecto de la tanda de sellado: `join('\\n')` dentro de `{{ }}`
dado tal como va en el JSON y test que prohíbe un salto crudo dentro de una expresión; `Juntar conteos` exacto
(`aggregateIndividualFields`, campos y orden, sin `renameField`); y=0 para todo nodo que no es de falla e y=300 para los
tres de falla, exigido nodo por nodo; «Estado previo» reducido a la situación real (sin `n8n/`); `grep` de la Tarea 3
ampliados (ERR_NO_DATA, Custom Auth, Read, errorWorkflow, Publish API, limesurvey-smtp, aviso_para); `Config valida`
rechaza `REEMPLAZAR` en `base_url` y `aviso_para` (el resumen no sale hacia `example.cl`); constructor justificado;
`ci.yml` en el `git add` de la Tarea 2.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus sobre `n8n-limesurvey-r6` (consultas.log: 14:43, 14:54, 14:58 y las dos de esta tanda).
Las 6 objeciones de la 5.ª quedaron **aplicadas** en el plan y en el test: aristas exactas (`ARISTAS`, con
`Config valida` → `Detener con error`); `onError` exigido en los tres RPC con salida de error y por defecto en la
liberación normal; con `REEMPLAZAR` en `aviso_para`, `remitente`, `panel_url` o `base_url` el workflow se detiene sin
correo y `fromEmail` sale de `Config.remitente`; tipos de credencial (`httpCustomAuth`, `smtp`) exigidos; `Sesion`,
`Separar encuestas`, `Conteo.survey_id`, `text` y `subject` de los correos, `Detener con error` y el disparador
comparados con sus literales; frases literales del README con `grep -F`. Simulación del arquitecto: el kit de la ronda 3
adaptado a estas reglas pasa el test entero; la mutación de ramas invertidas del IF y la de `onError` ausente lo ponen
en rojo. No queda objeción mayor ni de seguridad.

## Datos de cliente: no

PLAN_LISTO
