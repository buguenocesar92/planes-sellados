# Plan — workflows n8n del kit hefesto-firmas-docuseal-supabase (`n8n-docuseal-r6`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `df88a15`.

## Diagnóstico

- Kit: `hefesto-firmas-docuseal-supabase`. App: DocuSeal 3.3.2 + Postgres (Supabase). API: REST /api, cabecera X-Auth-Token; webhooks de submission/form (DocuSeal permite cabecera secreta en el webhook: verificar). Evidencia (relevamiento 6-dic): compose.yaml:27; docs/PRODUCTO.md:4.
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Webhooks de DocuSeal (doc oficial, `docs/webhooks/form-webhook.md` y `docs/webhooks/submission-webhook.md` del repo
  `docusealco/docuseal`, consultada el 10-dic vía context7): `submission.completed|expired` traen en `data` el envío
  (`data.id` = id del envío); `form.declined` trae en `data` el **firmante** (`data.id` = firmante,
  `data.submission_id` = envío) junto con `email`, `name`, `decline_reason`, `ip`, `values` (datos personales: nunca
  se leen). DocuSeal reintenta las entregas con 4xx/5xx durante 48 h (cada 2^intento min).
- **No verificado** y por eso el diseño no depende de ello: si la edición abierta 3.3.2 admite **varias** URL de
  webhook, cada una con su secreto y su selección de eventos. Por eso el kit usa **un solo workflow con una sola URL**
  que recibe todos los eventos y filtra por `event_type` (funciona tanto con una URL como con varias).
- **Verificado por el arquitecto el 10-dic en el código de la etiqueta `3.3.2`:** el webhook admite una cabecera
  secreta clave/valor y la selección de eventos por URL.
  - https://github.com/docusealco/docuseal/blob/3.3.2/lib/send_webhook_request.rb: `req.headers.merge!(webhook_url.secret.to_h) if webhook_url.secret.present?`.
  - https://github.com/docusealco/docuseal/blob/3.3.2/app/models/webhook_url.rb: columnas `events` (text, por defecto
    `form.viewed form.started form.completed form.declined`) y `secret` (text, por defecto `{}`).
  El README cita esas dos URL (Tarea 3) y el test exige la fila `secret` con URL de DocuSeal.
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
- Si `n8n/` ya existe en la rama (kit ya construido), **no rehagas lo hecho**: la Tarea 1 reemplaza solo el test por el
  literal nuevo (conserva `kit.json` si ya cumple el test) y su rojo es el test nuevo fallando; la Tarea 2 corrige los
  workflows; la Tarea 3 actualiza el README (modo de deduplicación y versión mínima). Si nada falla en el rojo porque el
  kit no usa `Remove Duplicates` entre ejecuciones, anexa el comando igual y continúa.
- **r5 (plantilla, 10-dic):** las críticas de Copilot cuenta 2 a los r4 repitieron cuatro fallas de la plantilla, que
  el test nuevo cierra: (1) dedupe permitida en avisos de estado → `kit.json` trae `clase` por aviso y `Remove
  Duplicates` entre ejecuciones solo vale en `clase: nuevo` (que la exige); (2) nodos sueltos → todo nodo se alcanza
  desde un único disparador, un aviso alcanza un `emailSend` y la salida de error llega a `Wait`, correo o respuesta;
  (3) minimización por lista negra → **lista blanca** de campos en el correo (id, estado, fechas, conteos, enlaces;
  Config no cuenta); (4) CI sin `setup-node` → el test comprueba checkout → `setup-node@v4` con Node 22 → `node
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `docuseal-api` y sin auth en la query, y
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
- **r6 (10-dic):** el kit es solo webhook: no lleva `HTTP Request` ni credencial `docuseal-api`. Un único workflow
  `docuseal-eventos.json` (una URL) atiende `submission.completed`, `form.declined` y `submission.expired`. El correo
  lleva id de envío, estado y enlace; nunca nombre de plantilla, firmante, correo ni motivo de rechazo. Críticas de
  Opus (rondas 1 y 2) incorporadas: CI con bloque literal, plan sacado del índice sin pathspec, cadena de nodos fija
  con `assignments` literales, `httpMethod: POST`, filtro de evento y minimización del Set comprobados por el test.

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
- Credenciales **solo por nombre** (`{"name": "..."}`, sin `id`), de la lista de `kit.json`. (En este kit (r6) no
  hay `HTTP Request`; la regla siguiente no aplica.) `HTTP Request` siempre
  con `authentication` genérica o predefinida y su credencial; nunca un token en cabeceras o query a mano. Ningún
  nodo con `continueOnFail`, `onError` distinto de `stopWorkflow` ni `neverError` (el test lo exige). Ningún secreto, token,
  correo real ni host literal: las URL base y destinatarios van en el nodo Set `Config` como `https://REEMPLAZAR…` y
  `REEMPLAZAR@example.cl`.
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `docuseal-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `docuseal-webhook` (el test lo exige);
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
  lo informa el `errorWorkflow` del cliente; el README lo dice.
- Minimización del correo por **lista blanca** (el test lo exige): el asunto y el cuerpo solo leen de los ítems campos
  de id, código, estado, severidad, tipo, fechas (`*_at`, `*_date`, `fecha*`, `due*`, `expires*`), conteos (`count`,
  `total`, `*_count`) y enlaces (`enlace*`, `panel*`); los valores de `Config` no cuentan. **Nunca** títulos, nombres,
  asuntos, descripciones, notas, comentarios ni URLs del ítem, ni volcados (`JSON.stringify`, `.json` completo,
  `Object.values`), ni accesos dinámicos `.json[variable]`. Para listar varios ítems: `Aggregate` de los ids y
  `{{ $json.ids.join(', ') }}`. Si la API devuelve los ítems dentro de un objeto (p. ej.
  `data.payload`), `Split Out` antes de `Filter`; un arreglo JSON plano ya llega separado en ítems.
- **En este kit (r6) no aplica** (no hay `HTTP Request`): avisos solo leen: en workflows `aviso`, `HTTP Request` con `method: GET`; un login que la API exija, la publicación
  del aviso (ntfy) o una llamada JSON-RPC se nombran `Login …`, `Publicar …` o `RPC …` (el test lo exige).
- **En este kit (r6) no aplica** (no hay paginación): paginación con tope: `limitPagesFetched: true` y `maxRequests` ≤ 50 (el test lo exige). Un aviso `nuevo` consulta
  ordenado por id descendente para que el tope no deje fuera lo más nuevo. Un conteo o resumen que pueda llegar al tope
  dice «al menos N» y enlaza al panel (comparar la cantidad de páginas leídas con `maxRequests`).
- Destinatario: `toEmail` sale de `$('Config').first().json.aviso_para`; solo un workflow con `"aviso_al_titular": true`
  en `kit.json` escribe al titular (el correo viene de la API).
- No exportar `pinData`, `staticData` ni `meta.instanceId` (el test lo exige).
- Filtros por fecha o antigüedad: nodo `Filter` con expresiones (`$now.minus(...)`), nunca Code. Paginación: la
  opción nativa de `HTTP Request` con la condición de parada que diga la doc de la API (escríbela en el README).
- **En este kit (r6) no aplica** (no hay `Remove Duplicates`, `Wait` ni salud): «lo nuevo desde la última vez»: `Filter` por una ventana de tiempo (`ventana_min` en Config, comparando fechas con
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. **En este kit (r6) no aplica:** el `HTTP Request` usa solo
  la credencial `docuseal-api` y nunca lleva credenciales en la query de la URL; aquí no hay `HTTP Request` y
  `kit.json` **no** declara `docuseal-api` (el test fallaría por credencial declarada y no usada).
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-firmas-docuseal-supabase",
  "app": "DocuSeal 3.3.2 + Postgres (Supabase)",
  "credenciales": [
    "docuseal-smtp",
    "docuseal-webhook"
  ],
  "workflows": [
    {
      "archivo": "docuseal-eventos.json",
      "tipo": "aviso",
      "clase": "evento",
      "eventos": ["submission.completed", "form.declined", "submission.expired"],
      "descripcion": "un solo webhook POST con headerAuth recibe los eventos de DocuSeal; Switch por event_type -> correo a la casilla fija con id de envío, estado (firmado, rechazado, expirado) y enlace al panel"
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
    for (const n of w.nodes) {
      assert.match(String(n.id ?? ''), /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/, `${n.name}: id UUID v4`);
      assert.ok(Array.isArray(n.position) && n.position.length === 2 && n.position.every(Number.isFinite), `${n.name}: position [x, y]`);
    }
    for (const salidas of Object.values(w.connections)) {
      for (const rama of salidas.main ?? []) for (const c of rama ?? []) { assert.equal(c.type, 'main', `conexión a ${c.node}: type`); assert.equal(c.index, 0, `conexión a ${c.node}: index`); }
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
      assert.deepEqual(Object.keys(n.credentials ?? {}), ['smtp'], `${n.name}: la credencial del correo va bajo la clave smtp`);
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
      assert.deepEqual(Object.keys(n.credentials ?? {}), [n.parameters?.authentication === 'basicAuth' ? 'httpBasicAuth' : 'httpHeaderAuth'], `${n.name}: clave de credencial según la autenticación`);
      assert.equal(n.parameters?.httpMethod, 'POST', `${n.name}: httpMethod debe ser POST (el default GET nunca recibe el evento)`);
      assert.equal(n.parameters?.responseMode, 'onReceived', `${n.name}: responseMode debe ser onReceived`);
      assert.match(String(n.parameters?.path ?? ''), /^[a-z0-9][a-z0-9-]*$/, `${n.name}: path literal en minúsculas`);
    }
  });

  test(`${archivo}: aviso de evento filtra por event_type antes del correo`, () => {
    if (meta(archivo).clase !== 'evento') return;
    const w = leer(archivo);
    const eventos = meta(archivo).eventos ?? [];
    assert.ok(eventos.length > 0, 'kit.json: un aviso de clase «evento» declara sus eventos');
    const desdeConfig = alcanzables(w, ['Config']);
    const filtros = w.nodes.filter((x) => ['n8n-nodes-base.if', 'n8n-nodes-base.switch'].includes(x.type) && desdeConfig.has(x.name));
    assert.ok(filtros.length > 0, 'falta un IF/Switch alcanzable desde Config');
    const texto = JSON.stringify(filtros.map((x) => x.parameters));
    assert.match(texto, /event_type/, 'el filtro no mira event_type');
    for (const e of eventos) assert.ok(texto.includes(e), `el filtro no menciona ${e}`);
    const inicio = w.nodes.filter((x) => DISPARADOR.test(x.type)).map((x) => x.name);
    const sinFiltro = alcanzables(w, inicio, new Set(filtros.map((x) => x.name)));
    for (const c of w.nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
      assert.ok(!sinFiltro.has(c.name), `${c.name}: el correo se alcanza sin pasar por el filtro de evento`);
    }
  });

  test(`${archivo}: los Set (salvo Config) solo extraen id de envío, estado y enlace`, () => {
    const sets = leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.set');
    assert.equal(new Set(sets.map((x) => x.typeVersion)).size <= 1, true, 'todos los Set usan la misma typeVersion');
    assert.ok(sets.every((x) => x.typeVersion === 3.4), 'los Set usan typeVersion 3.4 (n8n-nodes-base@1.64.0, Set.node.js:15)');
    const ID = String.raw`\$\(['"]Webhook['"]\)\.item\.json\.body\.data\.(id|submission_id)`;
    const VALOR = {
      submission_id: new RegExp(`^=\\{\\{\\s*${ID}\\s*\\}\\}$`),
      estado: /^(firmado|rechazado|expirado)$/,
      enlace_panel: new RegExp(`^=\\{\\{\\s*\\$\\(['"]Config['"]\\)\\.first\\(\\)\\.json\\.url_base\\s*\\}\\}/submissions/\\{\\{\\s*${ID}\\s*\\}\\}$`),
    };
    for (const n of sets.filter((x) => x.name !== 'Config')) {
      assert.notEqual(n.parameters?.includeOtherFields, true, `${n.name}: includeOtherFields arrastra el payload`);
      const asig = n.parameters?.assignments?.assignments ?? [];
      assert.deepEqual(asig.map((a) => a.name).sort(), ['enlace_panel', 'estado', 'submission_id'], `${n.name}: campos exactos`);
      for (const a of asig) {
        assert.match(String(a.value), VALOR[a.name], `${n.name}.${a.name}: valor fuera de lo permitido`);
        assert.doesNotMatch(String(a.value), /email|name\b|decline_reason|values|documents|metadata|phone|\bip\b/, `${n.name}.${a.name}: dato personal`);
      }
    }
  });

  test(`${archivo}: Webhook v2 sin opciones, Switch v3.2 por reglas sin respaldo y correo de texto con los tres campos`, () => {
    if (meta(archivo).clase !== 'evento') return;
    const w = leer(archivo);
    for (const n of w.nodes.filter((x) => x.type === 'n8n-nodes-base.webhook')) {
      assert.equal(n.typeVersion, 2, `${n.name}: typeVersion 2`);
      assert.match(String(n.webhookId ?? ''), /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/, `${n.name}: webhookId UUID`);
      assert.equal(Object.keys(n.parameters?.options ?? {}).length, 0, `${n.name}: sin options (ni rawBody, ni ipWhitelist, ni responseData)`);
    }
    const sw = w.nodes.find((x) => x.name === 'Switch por evento');
    assert.ok(sw, 'falta el nodo «Switch por evento»');
    assert.equal(sw.type, 'n8n-nodes-base.switch');
    assert.equal(sw.typeVersion, 3.2, 'Switch typeVersion 3.2');
    assert.equal(sw.parameters?.mode ?? 'rules', 'rules', 'Switch en modo reglas');
    assert.equal(sw.parameters?.rules?.values?.length, 3, 'Switch con exactamente tres reglas');
    assert.equal(sw.parameters?.options?.fallbackOutput, undefined, 'Switch sin salida de respaldo');
    assert.notEqual(sw.parameters?.options?.allMatchingOutputs, true, 'Switch sin allMatchingOutputs');
    for (const r of sw.parameters.rules.values) {
      const conds = r.conditions?.conditions ?? [];
      assert.equal(conds.length, 1, 'cada regla tiene una sola condición');
      assert.match(String(conds[0].leftValue), /^=\{\{\s*\$\(['"]Webhook['"]\)\.item\.json\.body\.event_type\s*\}\}$/, 'leftValue es el event_type del Webhook');
      assert.deepEqual([conds[0].operator?.type, conds[0].operator?.operation], ['string', 'equals'], 'operador string equals');
    }
    for (const n of w.nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
      assert.equal(n.typeVersion, 2.1, `${n.name}: typeVersion 2.1`);
      assert.equal(n.parameters?.emailFormat, 'text', `${n.name}: emailFormat text`);
      const { toEmail, fromEmail, ...resto } = n.parameters ?? {};
      const txt = JSON.stringify(resto);
      for (const c of ['submission_id', 'estado', 'enlace_panel']) assert.match(txt, new RegExp(`\\$json\\.${c}\\b`), `${n.name}: el correo no lee $json.${c}`);
      for (const [k, v] of Object.entries(resto)) {
        if (!['subject', 'text'].includes(k)) assert.doesNotMatch(JSON.stringify(v), /\{\{/, `${n.name}.${k}: solo subject y text llevan expresiones`);
      }
    }
  });

  test(`${archivo}: cada evento del Switch llega a su Set con su estado y su id de envío`, () => {
    if (meta(archivo).clase !== 'evento') return;
    const MAPA = {
      'submission.completed': ['firmado', 'id'],
      'form.declined': ['rechazado', 'submission_id'],
      'submission.expired': ['expirado', 'id'],
    };
    const w = leer(archivo);
    const sw = w.nodes.find((x) => x.name === 'Switch por evento');
    assert.ok(sw, 'falta el nodo «Switch por evento»');
    const reglas = sw.parameters?.rules?.values ?? [];
    const salidas = w.connections?.['Switch por evento']?.main ?? [];
    const vistos = new Set();
    reglas.forEach((r, i) => {
      const e = String(r.conditions?.conditions?.[0]?.rightValue);
      assert.ok(MAPA[e], `regla ${i}: evento «${e}» fuera del mapa`);
      vistos.add(e);
      const destinos = (salidas[i] ?? []).map((c) => c.node);
      assert.equal(destinos.length, 1, `salida ${i} (${e}): exactamente un destino`);
      const set = w.nodes.find((x) => x.name === destinos[0]);
      assert.equal(set?.type, 'n8n-nodes-base.set', `salida ${i} (${e}) no llega a un Set`);
      const val = Object.fromEntries((set.parameters?.assignments?.assignments ?? []).map((a) => [a.name, String(a.value)]));
      const [estado, campo] = MAPA[e];
      assert.equal(val.estado, estado, `${set.name}: estado de ${e}`);
      const fin = new RegExp(`\\.body\\.data\\.${campo}\\s*\\}\\}$`);
      assert.match(val.submission_id ?? '', fin, `${set.name}: submission_id de ${e} sale de data.${campo}`);
      assert.match(val.enlace_panel ?? '', fin, `${set.name}: enlace_panel de ${e} sale de data.${campo}`);
    });
    assert.equal(vistos.size, Object.keys(MAPA).length, 'cada evento del mapa tiene su regla');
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

test('los path de webhook no se repiten entre workflows', () => {
  const paths = archivos.flatMap((f) => leer(f).nodes.filter((x) => x.type === 'n8n-nodes-base.webhook').map((x) => x.parameters?.path));
  assert.equal(new Set(paths).size, paths.length, `path repetido: ${paths.join(', ')}`);
});

test('README: retención obligatoria de ejecuciones con error', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /EXECUTIONS_DATA_PRUNE=true/, 'README sin EXECUTIONS_DATA_PRUNE=true');
  const m = readme.match(/EXECUTIONS_DATA_MAX_AGE=(\d+)/);
  assert.ok(m && Number(m[1]) > 0 && Number(m[1]) <= 168, 'README: EXECUTIONS_DATA_MAX_AGE=<horas>, como máximo 168 (7 días)');
});

test('README: endpoints con su doc oficial, credenciales, versión mínima y Descartados', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /^\|\s*endpoint/im, 'README sin la tabla «| endpoint/evento | URL de la doc oficial | versión |»');
  assert.ok([...readme.matchAll(/https:\/\/[^\s|)]+/g)].some((m) => !m[0].includes('docs.n8n.io') && !m[0].includes('REEMPLAZAR')), 'README sin URL de la doc oficial de la app');
  assert.match(readme, /n8n >= \d+\.\d+/, 'README sin la versión mínima de n8n');
  assert.match(readme, /n8n-nodes-base@\d+\.\d+\.\d+/, 'README sin la evidencia del paquete n8n-nodes-base@X.Y.Z');
  assert.match(readme, /^#+\s*Descartados/m, 'README sin sección «Descartados»');
  assert.match(readme, /Sustainable Use/i, 'README sin el aviso de licencia');
  for (const c of kit.credenciales) assert.ok(readme.includes(c), `README no explica la credencial ${c}`);
  const filas = readme.split('\n').filter((l) => l.trim().startsWith('|'));
  // Kit DocuSeal: cada evento, la ruta del panel y la cabecera secreta, con URL oficial de DocuSeal (no REEMPLAZAR).
  const OFICIAL = /https:\/\/((www\.)?docuseal\.com\/|github\.com\/docusealco\/docuseal\/)/;
  for (const w of kit.workflows) {
    if (!w.eventos) continue;
    for (const e of [...w.eventos, '/submissions/', 'secret']) {
      assert.ok(filas.some((l) => l.includes(e) && OFICIAL.test(l) && !l.includes('REEMPLAZAR')), `README sin fila «${e}» con URL oficial de DocuSeal`);
    }
  }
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
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

## Tarea 2 — Workflows y CI

**En este kit no hay `HTTP Request`, `Remove Duplicates`, `Wait` ni paginación**: las reglas del carril sobre ellos
no aplican y no se agregan nodos para cumplirlas.

**Paso 0 (obligatorio, antes de escribir el workflow):** anexar a `verificacion.txt` la evidencia, leída de la
etiqueta 3.3.2 y que FALLA si algo no cuadra: la cabecera secreta, los tres eventos en `WebhookUrl::EVENTS`, las
columnas `events`/`secret`, la ruta de panel `resources :submissions, only: %i[show destroy]` (`/submissions/<id>`)
y la existencia de las dos páginas de documentación que cita el README. El arquitecto lo corrió el 10-dic: salida 0
con `DOCUSEAL-3.3.2 OK` (`webhook_url.rb:31,33,34` los eventos, `:44-45` los atributos, `routes.rb:71` la ruta, las
dos `docs/webhooks/*.md` en 200), y con un evento inexistente sale 1. Si sale ≠ 0: `bloqueo.md` con la salida y
PARAR (si falta un evento, cambia el test literal: decide el arquitecto).

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 2 'bash -c "set -euo pipefail; R=https://raw.githubusercontent.com/docusealco/docuseal/3.3.2; curl -sfL \$R/lib/send_webhook_request.rb | grep -F \"webhook_url.secret\"; w=\$(curl -sfL \$R/app/models/webhook_url.rb); for e in submission.completed submission.expired form.declined; do grep -xF \"    \$e\" <<<\"\$w\"; done; grep -E \"attribute :(events|secret)\" <<<\"\$w\"; curl -sfL \$R/config/routes.rb | grep -E \"resources :submissions, only: %i\[show destroy\]\"; curl -sfI \$R/docs/webhooks/submission-webhook.md >/dev/null; curl -sfI \$R/docs/webhooks/form-webhook.md >/dev/null; curl -sfL \$R/lib/submitters/serialize_for_webhook.rb | grep -E \"only: %i\[id submission_id \"; curl -sfL \$R/app/jobs/send_form_declined_webhook_request_job.rb | grep -F \"data: Submitters::SerializeForWebhook.call(submitter)\"; for j in send_submission_completed send_submission_expired; do curl -sfL \$R/app/jobs/\${j}_webhook_request_job.rb | grep -F \"data: Submissions::SerializeForApi.call(submission)\"; done; curl -sfL \$R/lib/submissions/serialize_for_api.rb | grep -E \"only: %i\[id name \"; curl -sfL \$R/app/controllers/submit_form_decline_controller.rb | grep -E \"enqueue_events\(@submitter, .form\.declined.\)\"; curl -sfL \$R/app/jobs/process_submission_expired_job.rb | grep -E \"enqueue_events\(submission, .submission\.expired.\)\"; curl -sfL \$R/app/jobs/process_submitter_completion_job.rb | grep -F \"SendSubmissionCompletedWebhookRequestJob.perform_async\"; echo DOCUSEAL-3.3.2 OK"'
```

- `n8n/workflows/docuseal-eventos.json` (aviso, clase `evento`): un solo webhook recibe los tres eventos y un Switch
  los separa (ver «Cadena de nodos» y «Set Extraer» abajo).

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `docuseal-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). Además, en la tabla `endpoint/evento`, una fila por cada uno de `submission.completed`,
`form.declined`, `submission.expired`, la ruta del panel `/submissions/<id>` (fila literal
`| panel /submissions/<id> | https://github.com/docusealco/docuseal/blob/3.3.2/config/routes.rb | 3.3.2 |`) y la cabecera secreta (fila literal
`| webhook secret (cabecera clave/valor) | https://github.com/docusealco/docuseal/blob/3.3.2/lib/send_webhook_request.rb | 3.3.2 |`),
cada una con una URL de `docuseal.com` o de `github.com/docusealco/docuseal/` (las de los eventos:
`https://github.com/docusealco/docuseal/blob/3.3.2/docs/webhooks/submission-webhook.md` y
`…/form-webhook.md`); nunca `REEMPLAZAR` en esas filas. La Tarea 3 completa la prosa del README.

CI (`.github/workflows/ci.yml`): hoy el paso de checkout es (`ci.yml:16-19`) `- name: Descargar el repositorio` /
`uses: actions/checkout@v4` / `with:` / `fetch-depth: 0`, con el `uses:` en sangría 8; el test toma la sangría de la
línea del `uses: actions/checkout@` como la de los pasos, así que el checkout se **reordena** (mismo contenido, el
`uses` en la línea del guion). Reemplazar EXACTAMENTE las líneas 16-19 por este bloque literal (sangría de 6 espacios
en los guiones), dejando intacto todo lo demás, incluido el `- uses: actions/setup-python@v5` que sigue:

```yaml
      - uses: actions/checkout@v4
        name: Descargar el repositorio
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: '22'

      - run: node --test n8n/test/workflows.test.mjs
```

**Cadena de nodos (fija):** cada nodo lleva `id` UUID v4 en minúsculas y `position: [x, y]` numérica; cada conexión es
`{"node": "<nombre>", "type": "main", "index": 0}`; la credencial del correo va como
`"credentials": {"smtp": {"name": "docuseal-smtp"}}` (`EmailSendV2.node.js:44` `name: 'smtp'`) y la del webhook como
`"credentials": {"httpHeaderAuth": {"name": "docuseal-webhook"}}` (`Webhook/description.js:29`). El test lo exige.
1. `Webhook` — `n8n-nodes-base.webhook`, `typeVersion: 2`, `webhookId` = un UUID v4 cualquiera (minúsculas),
   `parameters`: `httpMethod: "POST"`, `path: "docuseal-eventos"`, `responseMode: "onReceived"`,
   `authentication: "headerAuth"` y `options: {}` (sin `rawBody`, `ipWhitelist` ni `responseData`); credencial
   `httpHeaderAuth: {"name": "docuseal-webhook"}`.
2. `Config` — `n8n-nodes-base.set` `typeVersion: 3.4` (fijo: `n8n-nodes-base@1.64.0`, `dist/nodes/Set/Set.node.js:15`
   `defaultVersion: 3.4`; **todos** los Set del workflow usan la
   misma `typeVersion` y el README tiene una sola fila para `n8n-nodes-base.set`), solo literales: `url_base`
   (`https://REEMPLAZAR`), `aviso_para` (`REEMPLAZAR@example.cl`), `remitente` (`REEMPLAZAR@example.cl`).
3. `Switch por evento` — `n8n-nodes-base.switch`, `typeVersion: 3.2` (`n8n-nodes-base@1.64.0`,
   `dist/nodes/Switch/V3/SwitchV3.node.js:71` declara `[3, 3.1, 3.2]`), `parameters`:
   `{"mode": "rules", "rules": {"values": [R1, R2, R3]}, "options": {}}`, donde cada `Ri` es
   `{"conditions": {"options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
   "conditions": [{"id": "<uuid>", "leftValue": "={{ $('Webhook').item.json.body.event_type }}", "rightValue": "<evento>",
   "operator": {"type": "string", "operation": "equals"}}], "combinator": "and"}}`, en este orden: R1
   `submission.completed` (salida 0 → `Extraer firmado`), R2 `form.declined` (salida 1 → `Extraer rechazo`), R3
   `submission.expired` (salida 2 → `Extraer expiración`). `options` sin `fallbackOutput` ni `allMatchingOutputs`:
   cualquier otro evento no tiene salida y no hay correo.
4. Tres Set «Extraer» (`n8n-nodes-base.set`, misma `typeVersion` que `Config`, `includeOtherFields` ausente o `false`),
   con `parameters.assignments.assignments` EXACTAMENTE así (los `id` de cada asignación, UUID cualesquiera):
   - `Extraer firmado`: `submission_id` (string) `={{ $('Webhook').item.json.body.data.id }}`; `estado` (string)
     `firmado`; `enlace_panel` (string) `={{ $('Config').first().json.url_base }}/submissions/{{ $('Webhook').item.json.body.data.id }}`.
   - `Extraer expiración`: igual que el anterior con `estado` = `expirado`.
   - `Extraer rechazo`: `submission_id` `={{ $('Webhook').item.json.body.data.submission_id }}`; `estado` `rechazado`;
     `enlace_panel` `={{ $('Config').first().json.url_base }}/submissions/{{ $('Webhook').item.json.body.data.submission_id }}`
     (en `form.*` el `data` es el firmante: su `id` no es el envío).
5. Los tres Set → un solo `Correo` (`n8n-nodes-base.emailSend`, `typeVersion: 2.1`, credencial `docuseal-smtp`),
   `parameters`: `fromEmail` `={{ $('Config').first().json.remitente }}`, `toEmail`
   `={{ $('Config').first().json.aviso_para }}`, `emailFormat: "text"`, `subject`
   `=DocuSeal: envío {{ $json.submission_id }} {{ $json.estado }}`, `text`
   `=El envío {{ $json.submission_id }} quedó {{ $json.estado }}.\nÁbrelo en el panel: {{ $json.enlace_panel }}` y
   `options: {}`; solo `subject` y `text` llevan expresiones además de los correos. Nunca
   `$json.body…` ni `$('Webhook')…` dentro del correo (el test prohíbe `body`).
La ruta `/submissions/<id>` del panel queda probada por el `grep` de `config/routes.rb` del Paso 0 (anexado en
`verificacion.txt`) y se cita en la tabla `endpoint/evento` del README con la fila literal de `routes.rb`; si el
Paso 0 falla: `bloqueo.md` y PARAR. **Prohibido** leer o reenviar `email`, `name`, `decline_reason`, `ip`,
`values`, `documents`, `metadata` o cualquier otro campo del payload.

El test literal de la Tarea 1 se corrió el 10-dic contra un `docuseal-eventos.json` armado con esta cadena: pasan
las pruebas de webhook, filtro de evento y Set; y fallan, como deben, con `GET`, sin Switch, con `includeOtherFields`
o con `decline_reason`. El `name` del workflow empieza por el nombre del archivo (`docuseal-eventos …`; el test lo exige).

**Destinatario:** «responsable» y «emisor» = la casilla fija `Config.aviso_para` (`toEmail` exactamente
`{{ $('Config').first().json.aviso_para }}`); nunca un correo del payload. `kit.json` no lleva `aviso_al_titular`.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

## Tarea 3 — README

- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), el riesgo y permiso mínimo de cada credencial (usuario dedicado, solo lectura si existe,
  rotación), la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n**: `n8n >= 1.64`, con la evidencia `n8n-nodes-base@1.64.0`, que publica `webhook` v2,
  `set` v3.4, `switch` v3.2 y `emailSend` v2.1 (los `typeVersion` reales del JSON; medido por el arquitecto el 10-dic
  en el paquete publicado: `EmailSendV2.node.js:33` `[2, 2.1]`, `Set.node.js:15` `defaultVersion: 3.4`,
  `SwitchV3.node.js:71` `[3, 3.1, 3.2]`, `Webhook.node.js:26` `[1, 1.1, 2]`; la Tarea 3 lo registra con el paquete), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, la **entrega**: el webhook responde 200 al recibir (`onReceived`), así
  que un fallo del correo no lo reintenta DocuSeal y lo reporta el `errorWorkflow`; DocuSeal reintenta 4xx/5xx hasta
  48 h y puede repetir una entrega, de modo que pueden llegar correos repetidos (al menos una vez desde DocuSeal, como
  máximo una vez desde n8n); que en DocuSeal se configura **una** URL de webhook (`…/webhook/docuseal-eventos`) con la
  cabecera secreta y los eventos `submission.completed`, `form.declined` y `submission.expired`; sección
  «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 3 'bash -c "set -euo pipefail; d=\$(mktemp -d); cd \$d; npm pack -s n8n-nodes-base@1.64.0 >/dev/null; tar xzf n8n-nodes-base-1.64.0.tgz; grep -F \"version: [2, 2.1],\" package/dist/nodes/EmailSend/v2/EmailSendV2.node.js; grep -F \"defaultVersion: 3.4,\" package/dist/nodes/Set/Set.node.js; grep -F \"version: [3, 3.1, 3.2],\" package/dist/nodes/Switch/V3/SwitchV3.node.js; grep -F \"version: [1, 1.1, 2],\" package/dist/nodes/Webhook/Webhook.node.js"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q onReceived n8n/README.md && grep -q docuseal-eventos n8n/README.md && grep -q docuseal-webhook n8n/README.md && grep -q docuseal-smtp n8n/README.md && grep -qi \"al menos una vez\" n8n/README.md && grep -q \"Save failed production executions\" n8n/README.md && grep -q submission.expired n8n/README.md && grep -qi \"permiso\" n8n/README.md"'
```

## Tarea 4 — Cierre local

Primero, sacar del índice el plan que entró por error en `8d27d73` (`.superpowers/` está en `.git/info/exclude`, los
planes no viajan en la PR; mismo paso que hizo `n8n-chatwoot` en `812e489`):

```bash
git -C /home/cesar/ai-worktrees/n8n-docuseal ls-files .superpowers
git -C /home/cesar/ai-worktrees/n8n-docuseal rm --cached -q -- <cada ruta que imprimió el comando anterior>
git -C /home/cesar/ai-worktrees/n8n-docuseal diff --cached --name-only
git -C /home/cesar/ai-worktrees/n8n-docuseal -c core.fsmonitor=false commit -m "chore: saca el plan del arquitecto del repo; los planes no se versionan"
```
El primer comando hoy imprime solo `.superpowers/minimax/n8n-docuseal/plan.md`. El tercero debe imprimir EXACTAMENTE
la lista del primero; si imprime alguna ruta fuera de `.superpowers/`, `bloqueo.md` y PARAR. El commit va **sin** pathspec (con pathspec, git volvería a tomar el archivo del disco y no habría cambio).

Luego, desde la raíz del worktree:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 final 'bash -c "test -z \"$(git ls-files .superpowers)\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 final 'red-team-fuzzer --base origin/develop .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 final 'universal-pattern-detector --with-semgrep --base origin/develop .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 final 'bash -c "! git log df88a15..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|🤖|noreply@anthropic\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-docuseal-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Crítica r6, ronda 3 (Opus, 10-dic): 9 objeciones aplicadas

(1) mapa evento→estado→campo verificado por salida del Switch; (2) Switch 3.2 con parámetros literales y test;
(3) correo 2.1 de texto que exige `submission_id`, `estado` y `enlace_panel`; (4) filas de eventos, `/submissions/`
y `secret` con URL oficial, sin `REEMPLAZAR`; (5) cabecera secreta y eventos por webhook verificados en el código
de 3.3.2 y anexados en el paso 0; (6) versión mínima con los nodos reales; (7) `IF`→`Switch` y ruta de panel sin
contradicción; (8) Webhook v2, `webhookId` UUID y sin `options`; (9) reglas de HTTP/dedupe/paginación/salud
marcadas «no aplica».

Ensayo del arquitecto (10-dic, copia en el scratchpad, sin Docker): el test literal de esta versión, el `kit.json`
literal, un `docuseal-eventos.json` armado exactamente con la «Cadena de nodos», un README con las filas pedidas y el
`ci.yml` con el bloque literal dan 20/20 `ok` con `node --test --test-reporter=tap` (Node 22.23.4); y cada mutación
falla exactamente 1 test: `data.id` en `Extraer rechazo`, salidas del Switch cruzadas, correo sin los tres campos,
`fallbackOutput`, fila de evento con `REEMPLAZAR`, sin fila `secret`, Webhook con `options`.

## Crítica ronda 4 (Opus, 10-dic)

1-3 aplicadas: el Paso 0 de la Tarea 2 ya no es un `printf`: lee la etiqueta 3.3.2 y falla si falta la cabecera, un
evento, la ruta del panel o una página de documentación (medido por el arquitecto: sale 0; con un evento inventado,
1); fila literal de `routes.rb` en el README. 4 es falso positivo: `/usr/local/bin/red-team-fuzzer --help` muestra
`usage: red-team-fuzzer [-h] [--base BASE] [--todo] [--json] [--informe] [ruta]` y
`/usr/local/bin/universal-pattern-detector --help` muestra `[--base BASE]` (ambos «ref git contra la que se calcula
el diff»), medido el 10-dic.

## Crítica ronda 5 (Opus, 10-dic) y Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. De la ronda 5 se aplicaron: (1) forma importable: `id` UUID v4, `position`, conexiones
`type: main`/`index: 0`, clave `smtp` del correo y `httpHeaderAuth`/`httpBasicAuth` del webhook, en la cadena y en el
test; (2) el Paso 0 comprueba en el código de 3.3.2 que `form.declined` lleva `submission_id` en `data`
(`lib/submitters/serialize_for_webhook.rb` `only: %i[id submission_id …]`, que usa el job de `form.declined`) y que
`submission.*` lleva el envío (`Submissions::SerializeForApi`, `only: %i[id name …]`); la doc `form-webhook.md` es un
esquema y no lista `submission_id`, por eso se prueba en el código; (3) los tres eventos tienen emisor real
(`submit_form_decline_controller.rb:34`, `process_submission_expired_job.rb:17`,
`process_submitter_completion_job.rb:114`); (4) versiones de nodos registradas con el paquete 1.64.0 (el arquitecto
las midió: `emailSend` 2.1 existe); (5) Set fijo en 3.4, también en el test; (7) greps de la Tarea 3 para
credenciales, permisos, «al menos una vez», «Save failed production executions» y `submission.expired`.

Objeción pendiente, menor:
- (6) Validar que el id del payload sea numérico antes del correo. Menor porque solo puede inyectar texto quien tiene
  la cabecera secreta del webhook (que ya controla qué evento se avisa), el correo va a una casilla interna fija
  (`Config.aviso_para`) y el texto solo lleva id, estado y enlace. Si César quiere el filtro, va en una ronda `-r7`
  (cambia las expresiones regulares del test de los Set y del mapa).

## Fuera de alcance

- Críticas de Opus al sellar r6 (10-dic, ronda 1) incorporadas: checkout reordenado con bloque literal de CI, plan
  sacado del índice sin pathspec, cadena Webhook→Config→Switch→Set «Extraer»→correo, mapeo de `submission_id` por evento,
  destinatario fijo `Config.aviso_para`, verificación de autoría solo por trailers.
- Si un test de aceptación resulta contradictorio con las reglas o con otro test, **parar y escribir `bloqueo.md`**;
  no se cambia el test para que pase. Prohibido `docker`, `git reset --hard`, `git stash`, `--no-verify`, `*_OMITIR`.
- La PR va a `develop` (la rama nace de `main` `df88a15`, que ya contiene `origin/develop`: `git rev-list --left-right --count origin/develop...HEAD` → `0 3`). La abre el arquitecto.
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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `docuseal-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Datos de cliente: no

## Sellado forzado (César, 10-dic) — re-sello tras pérdida del estado

El estado del arnés se borró a las ~16:53 con el kit ya construido (`38fd13d..690efa5`, 20/20). Se re-sella con una
ronda de crítica Opus (autorizada por César). Sus 8 objeciones no son defectos nuevos de lo entregado:
1-4 y 6 describen el plan ejecutado otra vez sobre un árbol ya construido (no se reconstruye: brief de estado perdido);
2 medido por el arquitecto: `ci.yml` tiene 1 `actions/setup-node` y 1 `node --test n8n/test/workflows.test.mjs`;
5 medido por el arquitecto sin pathspec: `git log df88a15..HEAD` no tiene trailers de IA (grep sale 1);
7 es robustez del comando de verificación (el locale del host es UTF-8 y la verificación salió 0);
8 es la objeción menor (6) ya registrada arriba como decisión pendiente de César (`-r7`).
Se sella con `ARQ_CRITICA_PLAN=0`; `base.txt` se fija en `8d27d73` (commit previo al primer commit del constructor).

PLAN_LISTO
