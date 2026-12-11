# Plan — workflows n8n del kit hefesto-flujos-node-red (`n8n-nodered-r6`)

> 6-dic-2026 (r6: 10-dic). Arquitecto y crítico: Claude Opus. Constructor: subagente Sonnet `implementador-tdd`
> (una invocación por tarea). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `84e3510`; worktree
> `/home/cesar/ai-worktrees/n8n-nodered`. La rama ya trae el intento r5 construido (`879cebd`, `399e043`, `0404afe`):
> este plan **corrige** lo hecho, no lo rehace.

## Diagnóstico

Medido el 10-dic sobre la rama (`HEAD` `0404afe`):

- Kit: `hefesto-flujos-node-red`. App: Node-RED 5.0.8 (`compose.yaml:9`). El endpoint de salud **no es una API de
  Node-RED**: es el flujo de demo que trae el kit. La ruta sale de juntar:
  - `ops/settings.js:23` (`httpNodeRoot: "/api"`);
  - `examples/flows.json:3-5,11-14` (pestaña «Hefesto · demo local», nodo `http in` «GET estado protegido» con
    `url: "/hefesto/health"`), seguido de «Respuesta demo» (`examples/flows.json:30-31`, responde
    `{ok:true,service:"hefesto-flujos",mode:"demo"}`) y «HTTP 200» (`examples/flows.json:48-50`);
  - `ops/settings.js:29` (`httpNodeAuth`: Basic Auth con `NR_HTTP_USER`/`NR_HTTP_HASH`);
  - `docs/ACCEPTANCE.md:5` (`/api/hefesto/health` exige Basic Auth);
  - `ops/initialize.sh:3-8`: copia `examples/flows.json` **solo si el volumen está vacío**. En una instalación con
    volumen existente el flujo puede faltar y el chequeo da 404.
- El kit se despliega en Coolify o en un VPS (`README.md:3`, `README.md:31-37` de la raíz). El panel no es fijo.
- Ya existe `n8n/` (intento r5). Lo que falla o falta contra el test nuevo:
  - `n8n/kit.json:9-13`: el workflow no tiene `clase` (el test nuevo la exige). Se reemplaza por el literal.
  - `n8n/workflows/caido.json:314-318`: `settings` sin `saveDataErrorExecution`.
  - `n8n/workflows/caido.json:200`: el correo dice «Revise el servicio en el panel de Coolify» y no menciona el 404.
  - `n8n/workflows/caido.json:241-311`: la cadena de salud ya cumple (las salidas de error de `Salud 1`/`Salud 2` y
    las salidas «false» de `Salud 1 dice ok` (`:259-269`) y `Salud 2 dice ok` (`:300-310`) van a `Esperar 1 minuto`
    o a `Avisar caída`). No se tocan nodos ni conexiones.
  - `n8n/README.md:5`: recomienda `removeItemsUpToStoredDate` (modo de fecha, prohibido por las reglas).
  - `n8n/README.md:53`: «Las ejecuciones con error sí quedan» (falso con `saveDataErrorExecution: none`) y escribe
    `EXECUTIONS_DATA_MAX_AGE` sin `=<horas>` (la regex del test no lo encuentra).
  - `n8n/README.md:19`: la fila del endpoint no dice de dónde sale el flujo de salud ni qué hacer ante un 404.
  - `n8n/README.md`: no dice que mientras el servicio esté caído llega un aviso cada 5 min.
  - `n8n/test/workflows.test.mjs`: es la versión r5 (sin `clase`, sin grafo, sin lista blanca); se reemplaza por el
    literal de la Tarea 1.
- CI: `.github/workflows/n8n.yml:15-19` ya tiene checkout → `setup-node@v4` con `node-version: '22'` →
  `run: node --test n8n/test/workflows.test.mjs`. **Ya cumple: no se modifica.**
- Node local: v22.23.4 (`node --test --test-name-pattern` disponible).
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
- `n8n/` ya existe en esta rama: **no rehagas lo hecho**. La Tarea 1 reemplaza el test y `kit.json` por los literales
  (el `kit.json` actual no tiene `clase`, `n8n/kit.json:9-13`); su rojo es el test nuevo fallando. La Tarea 2 corrige
  solo `settings` y el texto del correo de `caido.json`. La Tarea 3 corrige el README. La CI no se toca.
- **r5 (plantilla, 10-dic):** las críticas de Copilot cuenta 2 a los r4 repitieron cuatro fallas de la plantilla, que
  el test nuevo cierra: (1) dedupe permitida en avisos de estado → `kit.json` trae `clase` por aviso y `Remove
  Duplicates` entre ejecuciones solo vale en `clase: nuevo` (que la exige); (2) nodos sueltos → todo nodo se alcanza
  desde un único disparador, un aviso alcanza un `emailSend` y la salida de error llega a `Wait`, correo o respuesta;
  (3) minimización por lista negra → **lista blanca** de campos en el correo (id, estado, fechas, conteos, enlaces;
  Config no cuenta); (4) CI sin `setup-node` → el test comprueba checkout → `setup-node@v4` con Node 22 → `node
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `nodered-api` y sin auth en la query, y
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
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí: r6: `/api/hefesto/health` no es una
  API oficial de Node-RED: es el flujo de demo del kit (`ops/settings.js:23,29`, `examples/flows.json:3-5,11-14`,
  `docs/ACCEPTANCE.md:5`, `ops/initialize.sh:3-8`; ver Diagnóstico). La Tarea 3 lo lleva al README (fila de
  endpoint, importación en volumen existente, 404 como primera causa) y el test lo comprueba.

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `nodered-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `nodered-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `nodered-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Pasos: (1) reemplazar el contenido completo de `n8n/kit.json` por este literal (añade `clase: salud`; el actual no la
tiene, `n8n/kit.json:9-13`); (2) reemplazar el contenido completo de `n8n/test/workflows.test.mjs` por el literal de
abajo; (3) correr el rojo; (4) commit. No tocar `workflows/`, el README ni la CI en esta tarea.

`n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-flujos-node-red",
  "app": "Node-RED 5.0.8",
  "credenciales": [
    "nodered-api",
    "nodered-smtp"
  ],
  "workflows": [
    {
      "archivo": "caido.json",
      "tipo": "aviso",
      "clase": "salud",
      "descripcion": "cron cada 5 min -> correo"
    }
  ]
}
```

`n8n/test/workflows.test.mjs` (literal):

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
      // Una respuesta 2xx sin ok: true también es una caída: la salida false de cada IF va al reintento o al aviso.
      for (const n of nodos.filter((x) => x.type === 'n8n-nodes-base.if')) {
        const falso = w.connections?.[n.name]?.main?.[1] ?? [];
        assert.ok(falso.length > 0, `${n.name}: la salida false (respuesta sin ok) debe ir al reintento o al aviso`);
        const dest = [...alcanzables(w, falso.map((c) => c.node))].map((x) => w.nodes.find((y) => y.name === x)?.type);
        assert.ok(dest.some((t) => ['n8n-nodes-base.wait', 'n8n-nodes-base.emailSend'].includes(t)), `${n.name}: la salida false no llega a Wait ni a correo`);
      }
      // Sin ciclos: el reintento es uno solo y la segunda falla termina en el correo.
      for (const n of nodos) {
        const sig = (w.connections?.[n.name]?.main ?? []).flat().map((c) => c.node);
        assert.ok(!alcanzables(w, sig).has(n.name), `${n.name}: ciclo en el grafo (el reintento debe ser único)`);
      }
      const esperas = nodos.filter((n) => n.type === 'n8n-nodes-base.wait').map((n) => n.name);
      const tras = [...alcanzables(w, esperas)].map((x) => w.nodes.find((y) => y.name === x)?.type);
      assert.ok(tras.includes('n8n-nodes-base.emailSend'), 'salud: después del Wait se llega al correo');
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

// Propios de este kit: el chequeo de salud depende del flujo de demo de Node-RED (examples/flows.json), que
// ops/initialize.sh solo copia a un volumen vacío. Sin él, /api/hefesto/health da 404 y el aviso se repite cada 5 min.
test('caido.json: el correo de salud orienta al 404 y no supone un panel concreto', () => {
  const correo = leer('caido.json').nodes.find((n) => n.type === 'n8n-nodes-base.emailSend');
  const texto = String(correo?.parameters?.text ?? '');
  assert.match(texto, /404/, 'el correo dice que un 404 indica que falta el flujo de salud');
  assert.match(texto, /contenedor `?app`?/, 'el correo manda a revisar el contenedor app');
  assert.doesNotMatch(texto, /Coolify/i, 'el correo no supone un panel (el kit corre en Coolify o en un VPS)');
});

test('README: el chequeo de salud explica el 404, los avisos repetidos y no recomienda el modo de fecha', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /404/, 'README sin el 404 como primera causa a revisar');
  assert.match(readme, /examples\/flows\.json/, 'README sin el origen del flujo de salud (examples/flows.json)');
  assert.match(readme, /GET estado protegido/, 'README sin los nodos a importar en un volumen existente');
  assert.match(readme, /mientras el servicio esté caído/i, 'README sin el aviso repetido cada 5 min');
  assert.doesNotMatch(readme, /removeItemsUpToStoredDate/, 'README recomienda el modo de fecha, prohibido por las reglas');
  assert.doesNotMatch(readme, /ejecuciones con error sí quedan/i, 'README contradice saveDataErrorExecution: none');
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

Acceptance tests de la tarea: el archivo de test es exactamente el literal; `kit.json` es exactamente el literal.

Rojo esperado (medido contra `HEAD` `0404afe` con los dos literales puestos): fallan
`caido.json: forma importable…` (`saveDataErrorExecution` ausente, `caido.json:314-318`),
`caido.json: el correo de salud orienta al 404…` (`caido.json:200`), `README: retención obligatoria…`
(`EXECUTIONS_DATA_MAX_AGE` sin `=`, `README.md:53`) y `README: el chequeo de salud explica el 404…`
(`README.md:5`, `README.md:53`, sin 404 ni `examples/flows.json`). El resto pasa (incluido el control de las salidas
«false» de los IF, que hoy están conectadas): es protección contra regresiones, no rojo de esta tanda.

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

Commit:

```bash
git -C /home/cesar/ai-worktrees/n8n-nodered -c core.fsmonitor=false commit --only -m "test(n8n): contrato r6 con clase por aviso, grafo conectado, lista blanca del correo y chequeo de salud completo, para que el kit no pierda avisos ni datos" -- n8n/kit.json n8n/test/workflows.test.mjs
```

## Tarea 2 — `caido.json`: no guardar ejecuciones fallidas y correo sin panel fijo

`n8n/workflows/caido.json` (aviso, `clase: salud`): cron cada 5 min → GET `/api/hefesto/health` → si falla dos veces
seguidas → correo. **Ya está construido y su grafo cumple** (`caido.json:241-311`). Cambiar solo esto:

1. En `settings` (`caido.json:314-318`) añadir `"saveDataErrorExecution": "none"`. No tocar nodos, ids, posiciones
   ni conexiones.
2. En el nodo `Avisar caída`, parámetro `text` (`caido.json:200`), reemplazar la última línea
   `Revise el servicio en el panel de Coolify.` por esta línea (literal, incluidas las comillas invertidas):

   ```text
   Revise el contenedor `app` del kit (estado y registros) y que el flujo de salud esté importado en Node-RED: un 404 indica que falta (ver README).
   ```

   En el JSON el salto de línea previo sigue siendo `\n`. El resto del texto, el asunto, `toEmail` y `fromEmail` no
   cambian. No se lee ningún dato del ítem, así que el test de minimización sigue en verde (comprobado en una copia).
3. `.github/workflows/n8n.yml` **ya cumple** (líneas 15-19: checkout → `setup-node@v4` con `node-version: '22'` →
   `run: node --test n8n/test/workflows.test.mjs`): **no modificarlo**.

Si la descripción de un workflow contradijera las «Reglas del carril», mandan las reglas (no es el caso de
`caido.json`, que no deduplica ni lleva datos del ítem en el correo).

Acceptance tests de la tarea: pasan todos los tests cuyo nombre empieza por `kit.json`, `caido.json` o `CI`
(los `README: …` siguen rojos hasta la Tarea 3).

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 2 'node --test --test-name-pattern="^(kit\.json|caido\.json|CI)" n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 2 'bash -c "git diff --quiet 0404afe -- .github/workflows/n8n.yml"'
```

Commit:

```bash
git -C /home/cesar/ai-worktrees/n8n-nodered -c core.fsmonitor=false commit --only -m "fix(n8n): caido no guarda ejecuciones fallidas y el correo orienta al contenedor y al 404 sin suponer Coolify" -- n8n/workflows/caido.json
```

## Tarea 3 — README

Editar `n8n/README.md` (existe). Pasos, cada uno obligatorio:

1. **`README.md:5`**: borrar la mención de `removeItemsUpToStoredDate`. La frase queda: «Si se agregan workflows con
   deduplicación entre ejecuciones, deben usar solo `removeItemsUpToStoredIncrementalKey` con un id numérico
   creciente (Remove Duplicates v2 llegó en 1.64.0); nunca el modo de fecha ni «Value Is New».» El resto del
   párrafo (versión mínima `n8n >= 1.64` y evidencia `n8n-nodes-base@1.64.0`) se conserva.
2. **`README.md:53`** (sección «Retención de ejecuciones y errores»): reescribir así, con las variables literales:
   «Los workflows no guardan ejecuciones exitosas ni fallidas (`saveDataSuccessExecution: none`,
   `saveDataErrorExecution: none`): una ejecución guardada contendría la respuesta de la API. El `errorWorkflow` del
   cliente igual recibe el mensaje y el nodo que falló. Si para depurar activa temporalmente «Save failed production
   executions» en los ajustes del workflow, la retención es **requisito** en el n8n del cliente:
   `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168` (horas, 7 días como máximo;
   https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/manage-execution-data). Apague el ajuste al terminar.»
   Conservar la frase sobre asignar `settings.errorWorkflow` tras importar. No debe quedar la frase «Las ejecuciones
   con error sí quedan».
3. **Fila del endpoint (`README.md:19`)**: reemplazar la fila completa por este literal (las rutas son relativas a
   `n8n/README.md`; `README.md` y `docs/ACCEPTANCE.md` de la raíz ya no se citan como vecinos):

   ```text
   | `GET /api/hefesto/health` (Basic Auth; responde `{"ok": true, ...}`) | flujo de demo del kit: `../examples/flows.json` (nodo `http in` «GET estado protegido», https://nodered.org/docs/user-guide/nodes#http-in), con `httpNodeRoot: "/api"` y `httpNodeAuth` de `../ops/settings.js` | Node-RED 5.0.8 |
   ```

   Debajo de la tabla de endpoints, este párrafo literal:

   ```text
   El endpoint de salud es el flujo de demo `examples/flows.json` (pestaña "Hefesto · demo local"). `ops/initialize.sh` solo lo copia a un volumen vacío. En una instalación con volumen existente hay que importar en el editor los nodos `GET estado protegido` → `Respuesta demo` → `HTTP 200`. Si falta, el chequeo da 404 y avisa cada 5 min: es la primera causa a revisar. Si el volumen tiene datos pero no `flows.json`, `ops/initialize.sh` se detiene («revisar manualmente») y el contenedor `app` no arranca: el aviso llega por timeout y no por 404.
   ```
4. **Avisos repetidos** (en la sección «Workflows», debajo de la tabla), literal:

   ```text
   Mientras el servicio esté caído llega un aviso cada 5 min (unos 12 por hora): es lo esperado, no un fallo del workflow. Para silenciarlo, desactive el workflow o alargue el intervalo en el nodo `Cada 5 minutos` (Schedule Trigger).
   ```
5. **Riesgo de `nodered-api` (`README.md:40`)**: en la fila `nodered-api` de la tabla de credenciales, reemplazar la
   celda «riesgo y buenas prácticas» (hoy «solo permite consultar los endpoints HTTP de negocio; …», que es falso:
   `ops/settings.js:29` define un único `httpNodeAuth` para todos los `http in` bajo `/api`, con cualquier método) por
   este literal:

   ```text
   da acceso a **todos** los endpoints `http in` bajo `/api`, con cualquier método (Node-RED tiene un solo `httpNodeAuth`, `ops/settings.js`; no existe un usuario de solo lectura); no reutilizar la contraseña del editor, usar una contraseña larga y rotarla
   ```
6. Lo demás del README se conserva (tablas de nodos y credenciales salvo la celda del paso 5, `Config`, licencia
   Sustainable Use, «Descartados»).

Acceptance tests de la tarea: el test completo en verde (incluye `README: retención…`, `README: endpoints…` y
`README: el chequeo de salud explica el 404…`).

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 3 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q \"EXECUTIONS_DATA_MAX_AGE=168\" n8n/README.md && grep -q \"ops/initialize.sh\" n8n/README.md && ! grep -q \"solo permite consultar\" n8n/README.md && grep -q \"no arranca\" n8n/README.md"'
```

Commit:

```bash
git -C /home/cesar/ai-worktrees/n8n-nodered -c core.fsmonitor=false commit --only -m "docs(n8n): README sin modo de fecha, retención coherente con no guardar fallidas, 404 del flujo de salud y avisos repetidos" -- n8n/README.md
```

## Tarea 4 — Cierre local

Sin cambios de código. Verificaciones:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 final 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 final 'bash -c "! git log 84e3510..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-nodered-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

Commit: ninguno (la tarea no cambia archivos).

## Fuera de alcance

- Cobros, pagos, facturación (tanda aparte, zona sensible). Tocar la app del kit, su compose o su documentación fuera
  de `n8n/`. Desplegar n8n. Push, PR o merge.
- Modificar `.github/workflows/n8n.yml` (ya cumple), los nodos o conexiones de `caido.json`, o agregar workflows.
- Agregar memoria entre ejecuciones para espaciar los avisos de caída (`staticData` está prohibido; se documenta el
  aviso cada 5 min y cómo silenciarlo).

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `nodered-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

r6 (este kit): se sella con el crítico activo (`ARQ_CRITICOS=opus`), nunca con `ARQ_CRITICA_PLAN=0`.

## Respuesta a la crítica (ronda 1)

Crítica de Opus del 10-dic (`critica-plan.md`, 9 objeciones). Todas se aplicaron. El test literal nuevo se comprobó en
una copia de `n8n/` y `.github/`: contra `HEAD` `0404afe` fallan exactamente 4 tests (los listados en el rojo de la
Tarea 1); con las correcciones de las Tareas 2 y 3 pasan los 17; con la salida «false» de `Salud 1 dice ok`
desconectada falla el test de grafo.

1. Evidencia mal citada: reemplazada en el Diagnóstico y en «Estado previo» por `ops/settings.js:23,29`,
   `examples/flows.json:3-5,11-14` (más `:30-31` y `:48-50`), `docs/ACCEPTANCE.md:5` y `ops/initialize.sh:3-8`.
   `docs/INTEGRACIONES.md` ya no se cita.
2. 404 y volumen existente: Tarea 3, paso 3, con el texto literal. El test nuevo exige `404`, `examples/flows.json` y
   `GET estado protegido` en el README.
3. README contradictorio: Tarea 3, pasos 1 (sin `removeItemsUpToStoredDate`) y 2 (sin «sí quedan», retención
   condicionada a activar «Save failed production executions»). El test exige que ninguna de las dos frases siga ahí.
4. Tarea 2 explícita: solo `"saveDataErrorExecution": "none"` en `settings` y el cambio del texto del correo. El README
   escribe `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168` literales (Tarea 3, paso 2; también en el grep
   de su verificación). Los valores salen de docs.n8n.io «Manage execution data» (consultado vía context7 el 10-dic:
   `EXECUTIONS_DATA_MAX_AGE` en horas, ejemplo 168). Como el test completo exige el README, la Tarea 2 se verifica con
   `--test-name-pattern="^(kit\.json|caido\.json|CI)"` y el test completo queda para la Tarea 3.
5. CI: «ya cumple, no modificarlo» en la Tarea 2, en «Fuera de alcance» y comprobado con
   `git diff --quiet 0404afe -- .github/workflows/n8n.yml`.
6. Rojo de la Tarea 1: el comentario falso se reemplazó por los 4 tests que fallan, medidos. `kit.json` se reemplaza
   por el literal (añade `clase: salud`).
7. Test que pasaba con el código mal: se añadió al bloque `salud` el control de la salida «false» de cada IF
   (literal de la crítica).
8. Coolify: la premisa «nada en el repo establece que el cliente use Coolify» es **falsa**: el README de la raíz lo
   documenta (`README.md:3` «Kit para Coolify/VPS», `README.md:21,28,31-37` «Despliegue en Coolify (MVP Hefesto)»).
   Igual se aplica la corrección, porque `README.md:3` admite también un VPS: el correo manda a revisar el contenedor
   `app` y el 404, sin nombrar un panel. El test nuevo lo comprueba (`404`, contenedor `app`, sin `Coolify`).
9. Aviso cada 5 min: Tarea 3, paso 4, con el texto literal; el test exige «mientras el servicio esté caído». Espaciar
   los avisos con memoria queda fuera de alcance (exigiría `staticData`, prohibido).

## Respuesta a la crítica (ronda 2)

Crítica de Opus (segundo sellado, 4 objeciones). Todas son correctas y se aplicaron:

1. Afirmación de seguridad falsa en `n8n/README.md:40`: confirmado, `ops/settings.js:29` es un único `httpNodeAuth`
   para todo `/api`. Tarea 3, paso 5, reemplaza la celda por el literal; la verificación de la Tarea 3 añade
   `! grep -q "solo permite consultar"`.
2. Ciclos en el grafo de `salud`: añadido al bloque `salud` del test literal el control sin ciclos y «después del Wait
   se llega al correo». Comprobado en una copia: con las correcciones pasan los 17 tests; conectar `Salud 2`
   (`main[1]`) a `Esperar 1 minuto` hace fallar el test de grafo («Esperar 1 minuto: ciclo en el grafo»); el rojo de
   la Tarea 1 contra `0404afe` sigue siendo de 4 tests (el grafo actual no tiene ciclos).
3. Fila del endpoint: Tarea 3, paso 3, la da como literal exacto con rutas relativas (`../examples/flows.json`,
   `../ops/settings.js`) y la URL de nodered.org que el test `README: endpoints…` necesita (comprobado en verde).
4. `initialize.sh:4-5` (`exit 1`): el párrafo literal del paso 3 añade el caso del contenedor que no arranca (aviso
   por timeout, no 404); la verificación de la Tarea 3 añade `grep -q "no arranca"`.

## Datos de cliente: no

PLAN_LISTO
