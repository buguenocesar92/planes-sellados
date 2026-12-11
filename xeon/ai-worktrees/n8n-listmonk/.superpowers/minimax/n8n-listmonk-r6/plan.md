# Plan — workflows n8n del kit hefesto-boletines-listmonk-supabase (`n8n-listmonk-r6`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `b749f14`.

## Diagnóstico

- Kit: `hefesto-boletines-listmonk-supabase`. App: listmonk v6.2.0 + Postgres (Supabase). API: REST /api, cabecera Authorization: token usuario:token de un usuario API. Evidencia (relevamiento 6-dic): compose.yaml:42; docs/fuentes.md:6.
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
- Si `n8n/` ya existe en la rama (kit ya construido), **no rehagas lo hecho**: la Tarea 1 reemplaza el test por el
  literal nuevo y **sobrescribe `n8n/kit.json` con el literal de abajo** (el actual no lo cumple: le falta `clase` en
  `campana-terminada` y su descripción habla del 409), y su rojo es el test nuevo fallando; la Tarea 2 corrige los
  workflows y el README (deduplicación, versión mínima y retención: todo en la Tarea 2); la Tarea 3 es solo
  verificación del README, sin cambios salvo que el test o sus greps fallen. Si nada falla en el rojo porque el
  kit no usa `Remove Duplicates` entre ejecuciones, anexa el comando igual y continúa.
- **r5 (plantilla, 10-dic):** las críticas de Copilot cuenta 2 a los r4 repitieron cuatro fallas de la plantilla, que
  el test nuevo cierra: (1) dedupe permitida en avisos de estado → `kit.json` trae `clase` por aviso y `Remove
  Duplicates` entre ejecuciones solo vale en `clase: nuevo` (que la exige); (2) nodos sueltos → todo nodo se alcanza
  desde un único disparador, un aviso alcanza un `emailSend` y la salida de error llega a `Wait`, correo o respuesta;
  (3) minimización por lista negra → **lista blanca** de campos en el correo (id, estado, fechas, conteos, enlaces;
  Config no cuenta); (4) CI sin `setup-node` → el test comprueba checkout → `setup-node@v4` con Node 22 → `node
  --test`; en este kit el CI ya cumple (`ci.yml:14-18`) y no se toca. Además: el HTTP usa solo la credencial `listmonk-api` y sin auth en la query, y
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
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí: r6: `campana-terminada` pasa a `clase: estado` (resumen diario de campañas terminadas en las últimas 24 h, sin deduplicar; ids y conteo, nunca el nombre). `alta-suscriptor`: sin `consentimiento: true`, `consentimiento_version` y `consentimiento_fecha` → 422; con ellos, el POST guarda versión y fecha en `attribs` del suscriptor como evidencia del consentimiento (el README lo explica). El duplicado: antes del POST, `GET /api/subscribers?query=` por correo (confirmar la sintaxis en la doc de v6.2.0); si existe, responde 200 sin crear. No se depende de un 409 no documentado.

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `listmonk-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `listmonk-webhook` (el test lo exige);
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
     periódico** (p. ej. diario, con la hora fija en el `scheduleTrigger`: `triggerAtHour`; `Config` va después del
     disparador y no puede programarlo) que lista los ítems que cumplen la condición en ese
     momento; repetir un ítem en el resumen siguiente es correcto (sigue vencido). Si la consulta trae una fecha exacta
     (p. ej. citas del día siguiente), usar el filtro de la API cuando exista (`date`, `from`/`till`) y ventanas sin
     solape ni hueco.
  **Nunca** el modo «Value Is New» (`removeItemsWithAlreadySeenKeyValues`, el default): en n8n < 2.49 deja el workflow
  fallando para siempre al llenar su historial. **Nunca** el modo de fecha: pierde ítems que califican con una fecha
  menor a la guardada. **Nunca** `staticData` ni «estado estático» (el test lo prohíbe): si la descripción de un
  workflow lo pide, se reemplaza por un resumen periódico o por la deduplicación incremental. `salud` usa el reintento
  con `Wait` de abajo; `evento` (webhook) no deduplica. Entrega **como máximo una vez**: si el correo falla, la ejecución falla (errores no tragados) y
  lo informa el `errorWorkflow` del cliente; el README lo dice.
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
  de error **siempre conectada** y llegando a `Wait`, a un correo o a `Respond to Webhook` (el test lo exige;
  `continueRegularOutput` sigue prohibido). Un aviso tiene un único disparador y ningún nodo suelto (el test lo exige). Umbrales (horas, días)
  siempre en Config. Nunca un nodo Code.
- Si un endpoint o evento «verificar» no existe en la versión fijada y no hay alternativa, **se quita ese workflow**
  de `kit.json` y de `workflows/`, y el README lo lista en «Descartados» con el motivo y la URL de la doc consultada.
  Junto con eso se puede quitar de `credenciales` la que quede sin uso, y cambiar `clase` en el caso de id no numérico
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `listmonk-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- **Guarda contra inyección SQL en `alta-suscriptor`:** `GET /api/subscribers?query=` evalúa una expresión SQL
  (permiso `subscribers:sql_query`) y el valor se arma concatenando el correo. El correo que entra en `query` se valida
  antes, en el IF que sale de `Config`, con la regex literal `/^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/`
  (sin `'`, `"`, `\` ni espacios), y el GET solo se alcanza por la rama verdadera de ese IF. Prohibido «simplificar»
  esa validación. El test `alta-suscriptor.json: consentimiento verificable…` lo exige.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-boletines-listmonk-supabase",
  "app": "listmonk v6.2.0 + Postgres (Supabase)",
  "credenciales": [
    "listmonk-api",
    "listmonk-smtp",
    "listmonk-webhook"
  ],
  "workflows": [
    {
      "archivo": "alta-suscriptor.json",
      "tipo": "sincronizacion",
      "descripcion": "webhook entrante con headerAuth {correo, nombre, lista_id, consentimiento:true, consentimiento_version, consentimiento_fecha} -> si ya existe (GET previo por correo) responde 200 sin crear"
    },
    {
      "archivo": "campana-terminada.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario -> correo con ids de campañas terminadas en las últimas 24 h, su conteo y envíos"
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
  'stickyNote'].map((x) => `n8n-nodes-base.${x}`));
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
    assert.ok(!w.pinData || Object.keys(w.pinData).length === 0, 'pinData con datos');
    assert.ok(w.staticData == null, 'staticData exportado');
    assert.equal(w.meta?.instanceId, undefined, 'meta.instanceId de una instancia');
    const nombres = w.nodes.map((n) => n.name);
    assert.equal(new Set(nombres).size, nombres.length, 'nombres de nodo repetidos');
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
        assert.ok(destino.some((ty) => ['n8n-nodes-base.wait', 'n8n-nodes-base.emailSend', 'n8n-nodes-base.respondToWebhook'].includes(ty)),
          `${n.name}: la salida de error tiene que llegar a un Wait (reintento), a un correo o a una respuesta del webhook`);
      }
      assert.notEqual(n.parameters?.options?.response?.response?.neverError, true, `${n.name}: neverError`);
    }
  });

  test(`${archivo}: HTTP con credencial, sin auth a mano en cabeceras ni query`, () => {
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      assert.ok(['genericCredentialType', 'predefinedCredentialType'].includes(n.parameters?.authentication), `${n.name}: sin credencial`);
      assert.ok(Object.keys(n.credentials ?? {}).length > 0, `${n.name}: sin credencial`);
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

  test(`${archivo}: cada tipo de nodo usado figura en la tabla de nodos del README`, () => {
    const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
    const filas = readme.split('\n').filter((l) => l.trim().startsWith('|'));
    for (const n of leer(archivo).nodes) {
      const fila = filas.find((l) => l.includes(n.type));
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
  const paso = sangria(l[checkout]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
test('alta-suscriptor.json: consentimiento verificable, guarda contra inyección en query y sin oráculo de correos', () => {
  const w = leer('alta-suscriptor.json');
  const porNombre = (x) => w.nodes.find((n) => n.name === x);
  const sig = (x, i = 0) => (w.connections?.[x]?.main?.[i] ?? []).map((c) => c.node);
  const disparador = w.nodes.find((n) => DISPARADOR.test(n.type))?.name;
  const [validacion] = sig('Config');
  const iff = porNombre(validacion);
  assert.equal(iff?.type, 'n8n-nodes-base.if', 'Config va directo al IF de validación');
  const cond = (iff.parameters?.conditions?.conditions ?? []).map((c) => String(c.leftValue ?? '')).join(' ');
  for (const k of ['consentimiento === true', "typeof $('Webhook').first().json.body.consentimiento_version === 'string'",
    'consentimiento_version.length > 0', 'consentimiento_version.length <= 50', 'consentimiento_fecha)).isValid',
    ')) <= $now']) {
    assert.ok(cond.includes(k), `IF de validación sin «${k}»`);
  }
  assert.ok(cond.includes('/^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$/.test('), 'IF sin la regex literal del correo (guarda de la query SQL)');
  const [buscar] = sig(validacion, 0);
  assert.equal(porNombre(buscar)?.type, 'n8n-nodes-base.httpRequest', 'la rama verdadera del IF va directo a la búsqueda');
  assert.equal(porNombre(buscar).parameters?.method, 'GET');
  assert.ok(String(porNombre(buscar).parameters?.queryParameters?.parameters?.find((p) => p.name === 'query')?.value ?? '').includes('LOWER(subscribers.email)'), 'búsqueda de duplicados sin distinguir mayúsculas');
  const sinIf = alcanzables(w, [disparador], new Set([validacion]));
  for (const n of w.nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
    assert.ok(!sinIf.has(n.name), `${n.name} se alcanza sin pasar por el IF de validación`);
    assert.ok(!alcanzables(w, sig(validacion, 1)).has(n.name), `${n.name} se alcanza por la rama falsa del IF`);
  }
  const post = w.nodes.find((x) => x.type === 'n8n-nodes-base.httpRequest' && x.parameters?.method === 'POST');
  assert.ok(post, 'falta el POST de alta');
  const cuerpo = String(post.parameters?.jsonBody ?? '');
  for (const k of ['attribs', 'consentimiento_version', 'consentimiento_fecha']) assert.ok(cuerpo.includes(k), `POST sin «${k}»`);
  assert.ok(!/\bB\./.test(cond + cuerpo), 'abreviatura B sin expandir (daría ReferenceError en n8n)');
  const ok = w.nodes.filter((x) => x.type === 'n8n-nodes-base.respondToWebhook' && Number(x.parameters?.options?.responseCode ?? 200) === 200);
  assert.equal(ok.length, 1, 'una sola respuesta 200: «ya existe» y «creado» responden igual (sin oráculo de correos)');
  const [yaExiste] = sig(buscar);
  assert.equal(porNombre(yaExiste)?.type, 'n8n-nodes-base.if', 'la búsqueda va a un IF «Ya existe»');
  assert.equal(String(porNombre(yaExiste).parameters?.conditions?.conditions?.[0]?.leftValue ?? '').replace(/\s+/g, ''), '={{$json.data.total>0}}', '«Ya existe» compara data.total > 0');
  assert.deepEqual(sig(yaExiste, 1), [post.name], 'la rama falsa de «Ya existe» va directo al POST');
  assert.ok(!alcanzables(w, sig(yaExiste, 0)).has(post.name), 'la rama «ya existe» no llega al POST');
  assert.ok(sig(yaExiste, 0).includes(ok[0].name), '«ya existe» responde con la misma 200');
  assert.ok(alcanzables(w, sig(yaExiste, 1)).has(ok[0].name), '«creado» responde con la misma 200');
});

test('campana-terminada.json: resumen diario sin deduplicar, ventana igual a la periodicidad', () => {
  const w = leer('campana-terminada.json');
  const disparo = w.nodes.find((n) => n.type === 'n8n-nodes-base.scheduleTrigger');
  assert.deepEqual((disparo?.parameters?.rule?.interval ?? []).map((x) => x.field), ['days'], 'el disparo es diario');
  assert.equal(disparo.parameters.rule.interval[0].triggerAtHour, 8, 'el resumen sale a las 08:00');
  const f = w.nodes.find((n) => n.type === 'n8n-nodes-base.filter');
  const lv = String(f?.parameters?.conditions?.conditions?.[0]?.leftValue ?? '');
  assert.ok(lv.includes('hours:') && lv.includes('ventana_horas') && !lv.includes('ventana_min'), 'Filter usa ventana_horas en horas');
  const ag = w.nodes.find((n) => n.type === 'n8n-nodes-base.aggregate');
  const agg = ag?.name;
  assert.equal(ag?.parameters?.aggregate, 'aggregateIndividualFields', 'Aggregate por campos');
  assert.deepEqual(ag?.parameters?.fieldsToAggregate?.fieldToAggregate?.map((x) => [x.fieldToAggregate, x.renameField, x.outputFieldName]),
    [['id', true, 'ids'], ['sent', true, 'sent_count']], 'Aggregate: id -> ids, sent -> sent_count');
  assert.equal(ag?.parameters?.options?.keepMissing, true, 'keepMissing: ids y sent_count alineados aunque falte sent');
  const trasAgg = (w.connections?.[agg]?.main?.[0] ?? []).map((c) => c.node);
  assert.ok(w.nodes.some((n) => n.type === 'n8n-nodes-base.emailSend' && trasAgg.includes(n.name)), 'el correo va directo después del Aggregate');
  const sinAgg = alcanzables(w, [disparo.name], new Set([agg]));
  for (const c of w.nodes.filter((n) => n.type === 'n8n-nodes-base.emailSend')) assert.ok(!sinAgg.has(c.name), 'el correo solo se alcanza pasando por el Aggregate');
  assert.ok(!w.nodes.some((n) => n.type === 'n8n-nodes-base.removeDuplicates'), 'un resumen de estado no deduplica');
  const cfg = w.nodes.find((n) => n.name === 'Config')?.parameters?.assignments?.assignments ?? [];
  assert.equal(cfg.find((a) => a.name === 'ventana_horas')?.value, '24', 'Config.ventana_horas = "24"');
  assert.ok(!cfg.some((a) => a.name === 'ventana_min'), 'sin ventana_min');
  assert.ok(agg, 'Aggregate de ids y envíos');
  const correo = w.nodes.find((n) => n.type === 'n8n-nodes-base.emailSend');
  assert.ok(String(correo?.parameters?.subject ?? '').includes("$json.ids.length >= 500 ? 'al menos ' : ''"), 'el asunto dice «al menos N» al llegar al tope de 500');
  const qs = Object.fromEntries((w.nodes.find((n) => n.type === 'n8n-nodes-base.httpRequest')?.parameters?.queryParameters?.parameters ?? []).map((p) => [p.name, p.value]));
  assert.deepEqual([qs.status, qs.order_by, qs.order], ['finished', 'updated_at', 'DESC'], 'consulta ordenada por updated_at DESC para que el tope no deje fuera lo más nuevo');
});
```

Commit de la Tarea 1: `n8n/kit.json n8n/test/workflows.test.mjs`.

Verificación (rojo: el test nuevo falla sobre los workflows actuales: falta `clase` en `campana-terminada`, falta
`saveDataErrorExecution`, hay un `Remove Duplicates` en modo fecha, falta `EXECUTIONS_DATA_MAX_AGE=168` literal y fallan
los dos tests a la medida. El test sale distinto de 0 y falla al menos en: «forma importable» de cada workflow
(`saveDataErrorExecution`), «correos minimizados» de `campana-terminada` (lee `$json.name`), el `Remove Duplicates` en
modo fecha, la retención del README y los dos tests a la medida (no se exige un número total). El arquitecto armó el
10-dic un ejemplo conforme con los literales de la Tarea 2 y el test pasa entero, así que el verde es alcanzable):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

## Tarea 2 — Workflows y README

Los dos workflows ya existen: se **editan**, no se rehacen. Cambios exactos:

**`n8n/workflows/alta-suscriptor.json`** (sincronizacion):
1. `settings.saveDataErrorExecution: "none"`.
2. Al final del `leftValue` del IF `Entrada válida y con consentimiento` (antes de ` }}`), sumar exactamente este
   texto (sin abreviaturas):
   ` && typeof $('Webhook').first().json.body.consentimiento_version === 'string' && $('Webhook').first().json.body.consentimiento_version.length > 0 && $('Webhook').first().json.body.consentimiento_version.length <= 50 && DateTime.fromISO(String($('Webhook').first().json.body.consentimiento_fecha)).isValid && DateTime.fromISO(String($('Webhook').first().json.body.consentimiento_fecha)) <= $now`
   La regex del correo y el resto de la condición quedan igual.
3. En el `jsonBody` de `Crear suscriptor`, después de `preconfirm_subscriptions: false`, sumar exactamente:
   `, attribs: { consentimiento_version: $('Webhook').first().json.body.consentimiento_version, consentimiento_fecha: DateTime.fromISO(String($('Webhook').first().json.body.consentimiento_fecha)).toISO() }`.
3b. `responseBody` de `Responder 422` pasa a ser exactamente
   `={{ { ok: false, error: 'consentimiento, consentimiento_version (1-50), consentimiento_fecha (ISO, no futura), correo, nombre y lista_id son obligatorios' } }}`.
3c. En `Buscar suscriptor`, el `value` del parámetro de query `query` pasa a ser exactamente
   `={{ "LOWER(subscribers.email) = '" + $('Webhook').first().json.body.correo.toLowerCase() + "'" }}` (en el `.json`,
   con las comillas dobles escapadas como `\"`, igual que hoy en `alta-suscriptor.json:96`). Motivo: el índice único de
   listmonk v6.2.0 es sobre `LOWER(email)` (`schema.sql:31`, `CREATE UNIQUE INDEX idx_subs_email ON
   subscribers(LOWER(email))`, medido el 10-dic con `gh api repos/knadh/listmonk/contents/schema.sql?ref=v6.2.0`): un
   suscriptor creado desde el panel con mayúsculas no aparecería con `subscribers.email = '<minúsculas>'`, el POST
   recibiría 409 y el workflow fallaría. La regex del IF (sin comillas) sigue siendo la guarda de la query.
4. Grafo sin cambios: `Webhook → Config → IF validación (verdadero → Buscar suscriptor → Ya existe (verdadero →
   Responder 200; falso → Crear suscriptor → Responder 200); falso → Responder 422)`. Un único nodo `Responder 200`
   con el mismo `responseBody` para «ya existe» y «creado» (sin oráculo de correos).

**`n8n/workflows/campana-terminada.json`** (aviso, `clase: estado`): resumen diario sin deduplicar.
1. `settings.saveDataErrorExecution: "none"`.
2. Disparador: `parameters.rule.interval: [{"field": "days", "triggerAtHour": 8}]`; renombrar el nodo de `Cada hora`
   a `Cada día 08:00` (y su clave en `connections`).
3. `Config`: quitar `ventana_min`; renombrar `from_aviso` a `remitente`; agregar `ventana_horas` = `"24"` (string).
4. Filter `Terminadas en la ventana`: `leftValue` =
   `={{ DateTime.fromISO($json.updated_at) >= $now.minus({ hours: Number($('Config').first().json.ventana_horas) }) }}`.
5. Quitar el nodo `Quitar ya avisadas` (Remove Duplicates) y su entrada en `connections`.
6. Agregar el nodo `Juntar ids` (`n8n-nodes-base.aggregate`, `typeVersion: 1`) con
   `parameters: {"aggregate": "aggregateIndividualFields", "fieldsToAggregate": {"fieldToAggregate": [{"fieldToAggregate": "id", "renameField": true, "outputFieldName": "ids"}, {"fieldToAggregate": "sent", "renameField": true, "outputFieldName": "sent_count"}]}, "options": {"keepMissing": true}}`
   (`keepMissing` = «Keep Missing And Null Values», `Aggregate.node.js:215,239` en `n8n-nodes-base@1.64.0`: una campaña
   sin `sent` deja `null` en `sent_count` y las dos listas quedan alineadas con los ids).
   Conexiones: `Terminadas en la ventana → Juntar ids → Avisar por correo`.
7. `Avisar por correo`: `fromEmail` = `={{ $('Config').first().json.remitente }}`; `subject` =
   `=Campañas terminadas ({{ $('Config').first().json.ventana_horas }} h): {{ $json.ids.length >= 500 ? 'al menos ' : '' }}{{ $json.ids.length }}`
   (regla «al menos N»: 500 = 5 páginas de 100, el tope de `maxRequests`); `text` =
   `=Ids: {{ $json.ids.join(', ') }}. Envíos por campaña: {{ $json.sent_count.join(', ') }}. Panel: {{ $('Config').first().json.listmonk_url }}/admin/campaigns (máx. 500 por resumen)`.
   La consulta de `Listar campañas terminadas` **no cambia**: `status=finished`, `order_by=updated_at`, `order=DESC`
   (`campana-terminada.json:76-89`) y el tope de 5 páginas de 100; el test lo comprueba. Nada de `name`, `to_send` ni títulos. Si el Filter no deja ítems, n8n no ejecuta los nodos siguientes: no hay correo.
8. `name` del workflow: `campana-terminada (listmonk: diario, campañas terminadas en 24 h -> correo con ids y envíos)`.

**`n8n/README.md`** (cambios exactos en esta tarea):
- Quitar el párrafo «**Deduplicación:** … `removeItemsUpToStoredDate` …» y reemplazarlo por: `campana-terminada` es un
  resumen diario a las 08:00 en la zona horaria del workflow (`settings.timezone`; si no hay, `GENERIC_TIMEZONE`) de
  las campañas con `updated_at` en las últimas 24 h, sin deduplicar; la ventana de 24 h coincide con la periodicidad
  salvo un desfase de segundos; si n8n no corre a esa hora, ese día no se avisa y la corrida no se recupera; una
  campaña puede repetirse si su `updated_at` cambia después. No se usa ningún modo de `Remove Duplicates`.
- Fila de `campana-terminada` en la tabla de workflows: `Cada día 08:00 → GET /api/campaigns?status=finished (paginado,
  máx. 5 páginas de 100) → Filter últimas 24 h → Aggregate de ids y envíos → correo con ids, conteo y envíos`, y a
  continuación, literal: «Lee como máximo 500 campañas terminadas, ordenadas por `updated_at` descendente; si en 24 h
  terminan más, el conteo del correo es un mínimo ("al menos N") y el detalle está en el panel».
- Fila de `alta-suscriptor`: valida también `consentimiento_version` (texto, 1-50) y `consentimiento_fecha` (ISO, no
  futura) y guarda ambos en `attribs` del suscriptor como evidencia del consentimiento (Ley 21.719). Agregar a esa
  fila: «si el correo ya existe, no se agrega a la lista pedida ni se actualiza `attribs`; el alta en otra lista se hace
  desde el panel».
- Ejemplo de cuerpo (hoy `README.md:97`):
  `{"correo": "...", "nombre": "...", "lista_id": 1, "consentimiento": true, "consentimiento_version": "v1", "consentimiento_fecha": "2026-12-10T12:00:00Z"}`.
- Tabla de nodos: quitar la fila de `n8n-nodes-base.removeDuplicates`; agregar `| `n8n-nodes-base.aggregate` | 1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.aggregate/ |`.
- Versión mínima: reemplazar `README.md:12-13` («**n8n >= 1.64.** `Remove Duplicates` v2 (modos de un solo valor…)
  llegó en la 1.64.0 …») por «**n8n >= 1.64** (cota conservadora: es la versión con que se verificaron las
  `typeVersion` de abajo).»; en la evidencia de `n8n-nodes-base@1.64.0` quitar Remove Duplicates y sumar `Aggregate 1`.
- «Qué reemplazar en Config»: `remitente` en vez de `from_aviso`; `ventana_horas` (24) en vez de `ventana_min`, con la
  advertencia: «`ventana_horas` tiene que seguir igual a la periodicidad del disparador (24 h para el disparo diario);
  si cambias una, cambia la otra».
- Fila del endpoint `GET /api/campaigns` (hoy `README.md:47`): la respuesta queda «`data.results[]` con `id`,
  `status`, `sent`, `updated_at`». Notas de verificación (hoy `README.md:52`): «Los campos `sent` y `updated_at` salen
  del esquema `Campaign`…» (sin `to_send`).
- Reemplazar el bullet de retención (hoy `README.md:104-106`, «Los workflows no guardan ejecuciones exitosas … Las
  ejecuciones con error sí se guardan …») por: «Los workflows no guardan ejecuciones exitosas ni fallidas
  (`saveDataSuccessExecution` y `saveDataErrorExecution: none`); el `errorWorkflow` recibe el mensaje y el nodo que
  falló. Si se activa temporalmente «Save failed production executions» para depurar, rige `EXECUTIONS_DATA_PRUNE=true`
  / `EXECUTIONS_DATA_MAX_AGE=168`, y se vuelve a apagar al terminar.» (este texto ya trae
  `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168` literales, que hoy faltan con `=`; no se escriben en
  otro sitio).

Commit de la Tarea 2: `n8n/workflows/alta-suscriptor.json n8n/workflows/campana-terminada.json n8n/README.md`.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `listmonk-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

(Solo si `n8n/` no existiera — **aquí NO aplica**: el README ya existe y se edita con la lista de arriba, sin
recrearlo.) En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI: **ya cumple** (`.github/workflows/ci.yml:14-18`: checkout → `setup-node@v4` con `node-version: '22'` → `- run: node
--test n8n/test/workflows.test.mjs`). **No tocar `.github/`** en ninguna tarea.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

## Tarea 3 — README (solo verificación)

El README ya quedó corregido en la Tarea 2. Esta tarea **no cambia nada** salvo que el test o los greps de abajo
fallen; la lista siguiente es de comprobación, no de secciones a añadir.

- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), el riesgo y permiso mínimo de cada credencial (usuario dedicado, solo lectura si existe,
  rotación), la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n** con que se escribieron (`n8n >= X.Y`, confirmada en docs.n8n.io para
  cada nodo usado: `Aggregate`, `Filter`, opciones de paginación; evidencia
  aceptada: el paquete publicado `n8n-nodes-base@X.Y.0` declara la `typeVersion`), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
```

Commit de la Tarea 3 (solo si hubo que corregir algo): `n8n/README.md`.

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 final 'bash -c "! git log b749f14..HEAD --format=%B -- n8n .github | grep -iE \"co-authored-by|generated with|noreply@anthropic\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 final 'bash -c "! git log b749f14..HEAD --format=%an%ae -- n8n .github | grep -iE \"claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-listmonk-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Crítica Opus ronda 1 (10-dic): resolución

Las 10 objeciones se verificaron contra el código y se aplicaron: (1) rojo real; (2) `kit.json` se sobrescribe;
(3) CI ya cumple, no se toca `.github/`; (4) resumen diario con `triggerAtHour` y `ventana_horas: "24"`, sin
`Remove Duplicates`; (5) Aggregate `ids`/`sent_count` con asunto y cuerpo literales; (6) consentimiento validado y en
`attribs`; (7) dos tests a la medida (alta-suscriptor y campana-terminada) añadidos al literal; (8) guarda SQL en las
Reglas y en el test; (9) cambios del README listados; (10) chequeo de autoría acotado.
Ronda 2 (10-dic, Opus): 9 objeciones aplicadas: sin abreviatura `B` (y el test la prohíbe); el test de
`campana-terminada` exige Filter con `ventana_horas` en horas, el paso por el Aggregate y `triggerAtHour: 8`; el README
se edita en la Tarea 2 y la Tarea 3 es solo verificación; bullet de retención, filas 47/52, zona horaria y límite de
«ya existe» redactados literal; commit de la Tarea 3 en su lugar.
Ronda 3 (10-dic, Opus): 8 objeciones aplicadas: el test fija la configuración del Aggregate, `keepMissing` y que el
correo vaya directo tras él; justificación de la versión mínima reescrita; mensaje del 422 con los campos nuevos; el
test fija los límites de la validación (`<= 50`, `)) <= $now`); rojo descrito por causas, sin número total; la Tarea 2
pasa a «Workflows y README» y el CI no se toca; asunto con `ventana_horas` y advertencia en el README.

## Crítica Opus ronda 4 (10-dic): resolución

Las 3 objeciones se aplicaron: (1) búsqueda de duplicados con `LOWER(subscribers.email)` (índice `LOWER(email)` en
`schema.sql:31` de listmonk v6.2.0, comprobado) y aserción en el test; (2) tope de 500 dicho en el README (frase
literal) y en el correo (`(máx. 500 por resumen)`); (3) el test fija `status=finished`, `order_by=updated_at`,
`order=DESC`.

## Sellado forzado (César, 10-dic)

Ronda 5 de 5 de crítica Opus agotada. Las tres objeciones de la ronda 5 se aplicaron arriba; ninguna queda sin
aplicar y todas eran menores (ninguna bloquea, ninguna es de seguridad, ningún test imposible ni trivial):
- (1) instrucción duplicada de las líneas de retención: se quitó el punto aparte. Menor (redacción).
- (2) el test de `alta-suscriptor` fija `={{$json.data.total>0}}` y el cableado de «Ya existe» hacia el POST. Menor (refuerzo de test).
- (3) regla «al menos N»: opción (b), asunto con `al menos` al llegar a 500 y aserción en el test. Menor.
El ejemplo conforme del arquitecto (`scratchpad/lm2`) pasa el test literal entero. Se sella con `ARQ_CRITICA_PLAN=0`.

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

r5: la plantilla corregida (test nuevo, con 36 mutaciones que fallan y un ejemplo conforme que pasa:
`~/ai-worktrees/_carriles/n8n/probar-plantilla-r5.py`) se critica una vez con Copilot cuenta 3 sobre un kit
representativo; cada kit regenerado se critica a la medida antes de construir.

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `listmonk-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Datos de cliente: no

PLAN_LISTO
