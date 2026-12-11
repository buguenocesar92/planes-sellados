# Plan — workflows n8n del kit hefesto-vigilancia-changedetection (`n8n-changedetection-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `30b1fe1`.

## Diagnóstico

- Kit: `hefesto-vigilancia-changedetection`. App: changedetection.io 0.60.9. API: REST /api/v1 con cabecera x-api-key; notificaciones Apprise (`json://`/`jsons://` admiten cabeceras con `?+Header=valor`: verificar; `posts://` no existe). Evidencia (relevamiento 6-dic): compose.yaml:4; README.md (Puesta en marcha paso 4).
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

> **Primera regla (R8):** en esta rama `n8n/` no existe. Todo lo de «Estado previo (r5)» sobre un kit ya construido,
> Remove Duplicates, clases `nuevo`/`salud`, sondeo, ntfy y «si nada falla en el rojo … continúa» **no aplica**. La
> única fuente de verdad del kit es «Ajustes del kit» + R1-R10 + S1-S7 + T1-T7 y los tests literales.

## Estado previo (r5)

**SUPERADO por R8 (rama nueva, `n8n/` no existe): nada de esta sección se ejecuta. Lo vigente es la sección «Especificación vigente (ronda 6)» al final.**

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
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `changedetection-api` y sin auth en la query, y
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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `changedetection-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `changedetection-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `changedetection-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-vigilancia-changedetection",
  "app": "changedetection.io 0.60.9",
  "credenciales": [
    "changedetection-api",
    "changedetection-smtp",
    "changedetection-webhook"
  ],
  "workflows": [
    {
      "archivo": "pagina-cambio.json",
      "tipo": "aviso",
      "clase": "evento",
      "descripcion": "webhook con headerAuth que recibe la notificación Apprise de changedetection -> correo con uuid del watch, fecha y enlace al panel; sin URL, título ni diff"
    },
    {
      "archivo": "vigilancia-con-error.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron cada 6 h -> GET /api/v1/watch -> watches con last_error -> resumen con uuid y enlace al panel; sin URL ni texto del error"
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
  ].map((x) => `n8n-nodes-base.${x}`));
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
    for (const n of w.nodes) {
      assert.match(String(n.id ?? ''), /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/, `${n.name}: id UUID (ronda 6)`);
      assert.ok(Array.isArray(n.position) && n.position.length === 2 && n.position.every(Number.isFinite), `${n.name}: position [x, y] (ronda 6)`);
      assert.ok(n.parameters !== null && typeof n.parameters === 'object', `${n.name}: parameters objeto (ronda 6)`);
    }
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
    const lineas = readme.split('\n');
    const ini = lineas.findIndex((l) => /^\|\s*nodo\s*\|\s*typeVersion\s*\|/.test(l.trim()));
    assert.ok(ini >= 0, 'README sin la tabla | nodo | typeVersion | … |');
    const filas = [];
    for (let i = ini + 1; i < lineas.length && lineas[i].trim().startsWith('|'); i++) filas.push(lineas[i]);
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
      const fila = filas.find((l) => l.includes(ruta) && /https:\/\/(changedetection\.io|github\.com\/dgtlmoon\/changedetection\.io)\//.test(l));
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
// --- Contrato propio del kit changedetection (crítica Opus, 10-dic) ---
const nodosDe = (w, tipo) => w.nodes.filter((n) => n.type === `n8n-nodes-base.${tipo}`);
const PROHIBIDO_EN_SET = /\b(title|message|url|diff|last_error)\b/;

test('pagina-cambio: webhook con la credencial changedetection-webhook y ningún Set lee contenido del watch', () => {
  const w = leer('pagina-cambio.json');
  const [wh] = nodosDe(w, 'webhook');
  assert.ok(wh, 'falta el webhook');
  assert.equal(wh.credentials?.httpHeaderAuth?.name, 'changedetection-webhook');
  assert.equal(wh.parameters?.httpMethod, 'POST', 'Apprise json:// envía POST');
  for (const n of nodosDe(w, 'set').filter((x) => x.name !== 'Config')) {
    for (const a of n.parameters?.assignments?.assignments ?? []) {
      assert.doesNotMatch(String(a.value ?? ''), PROHIBIDO_EN_SET, `${n.name}.${a.name}: lee contenido del watch`);
    }
  }
});

test('vigilancia-con-error: Filter por last_error/con_error entre el HTTP y el correo', () => {
  const w = leer('vigilancia-con-error.json');
  const filtros = nodosDe(w, 'filter').filter((n) => /last_error|con_error/.test(JSON.stringify(n.parameters ?? {})));
  assert.equal(filtros.length, 1, 'un Filter por last_error o con_error');
  const [disp] = w.nodes.filter((n) => DISPARADOR.test(n.type));
  const avisos = nodosDe(w, 'emailSend').filter((n) => JSON.stringify(n.parameters ?? {}).includes('ids'));
  assert.equal(avisos.length, 1, 'un correo de resumen con los uuid ($json.ids)');
  assert.ok(!alcanzables(w, [disp.name], new Set([filtros[0].name])).has(avisos[0].name), 'el resumen se alcanza sin pasar por el Filter');
  const agg = nodosDe(w, 'aggregate');
  assert.equal(agg.length, 1, 'un Aggregate');
  assert.deepEqual(agg[0].parameters?.fieldsToAggregate?.fieldToAggregate, [{ fieldToAggregate: 'uuid', renameField: true, outputFieldName: 'ids' }], 'Aggregate renombra uuid a ids (forma literal)');
  assert.match(JSON.stringify(avisos[0].parameters ?? {}), /\$json\.ids/, 'el correo lee $json.ids');
  assert.match(JSON.stringify(avisos[0].parameters ?? {}), /\$\('Config'\)\.first\(\)\.json\.panel_url/, 'el resumen lleva el enlace al panel (ronda 8, X2)');
  const [http] = nodosDe(w, 'httpRequest');
  assert.match(String(http?.parameters?.url ?? ''), /\}\}\/api\/v1\/watch$/, 'URL = {{ base_url }}/api/v1/watch (la ruta queda fuera de la expresión)');
  assert.ok(http && alcanzables(w, [http.name]).has(filtros[0].name), 'el Filter va después del HTTP');
  assert.equal(http.credentials?.httpHeaderAuth?.name, 'changedetection-api');
  // Ronda 5: la credencial se aplica de verdad y la lógica no está invertida.
  assert.equal(http.parameters?.authentication, 'genericCredentialType');
  assert.equal(http.parameters?.genericAuthType, 'httpHeaderAuth');
  const lista = nodosDe(w, 'set').find((n) => n.name === 'Lista');
  assert.equal(lista?.parameters?.assignments?.assignments?.length, 1, 'Lista con una sola asignación');
  assert.equal(lista.parameters.assignments.assignments[0].name, 'watches');
  assert.equal(lista.parameters.assignments.assignments[0].value, "={{ Object.keys($json).map(uuid => ({ uuid: uuid, con_error: Boolean($json[uuid].last_error) })) }}");
  const fc = filtros[0].parameters?.conditions?.conditions ?? [];
  assert.equal(fc.length, 1);
  assert.equal(fc[0].leftValue, '={{ $json.con_error }}');
  assert.equal(fc[0].operator?.type, 'boolean');
  assert.equal(fc[0].operator?.operation, 'true');
  // Ronda 6: cada 6 h.
  const [sch] = nodosDe(w, 'scheduleTrigger');
  assert.deepEqual(sch?.parameters?.rule?.interval, [{ field: 'hours', hoursInterval: 6 }], 'Schedule cada 6 h');
  // Ronda 7 (W1, W9): Split Out existe, su campo es watches, la cadena es exacta y Lista es de tipo array.
  assert.equal(lista.parameters.assignments.assignments[0].type, 'array', 'Lista es de tipo array');
  const so = nodosDe(w, 'splitOut');
  assert.equal(so.length, 1, 'un Split Out');
  assert.equal(so[0].parameters?.fieldToSplitOut, 'watches', 'Split Out sobre watches');
  const sig = (a) => (w.connections[a]?.main?.[0] ?? []).map((c) => c.node);
  assert.deepEqual(sig(http.name), ['Lista'], 'HTTP → Lista');
  assert.deepEqual(sig('Lista'), [so[0].name], 'Lista → Split Out');
  assert.deepEqual(sig(so[0].name), [filtros[0].name], 'Split Out → Filter');
  assert.deepEqual(sig(filtros[0].name), [agg[0].name], 'Filter → Aggregate');
  assert.deepEqual(sig(agg[0].name), [avisos[0].name], 'Aggregate → correo');
});

test('ronda 7 (W4, W5): cada correo con remitente, destino, formato y credencial fijos y sin atribución de n8n', () => {
  for (const f of ['pagina-cambio.json', 'vigilancia-con-error.json']) {
    for (const n of nodosDe(leer(f), 'emailSend')) {
      assert.equal(n.parameters?.fromEmail, 'REEMPLAZAR@example.cl', `${f}: ${n.name} fromEmail`);
      assert.equal(n.parameters?.toEmail, "={{ $('Config').first().json.aviso_para }}", `${f}: ${n.name} toEmail`);
      assert.equal(n.parameters?.emailFormat, 'text', `${f}: ${n.name} emailFormat`);
      assert.equal(typeof n.parameters?.text, 'string', `${f}: ${n.name} cuerpo en text`);
      assert.equal(typeof n.parameters?.subject, 'string', `${f}: ${n.name} subject`);
      assert.doesNotMatch(n.parameters.subject, /\$json|\$\(/, `${f}: ${n.name} subject fijo, sin leer ítems`);
      assert.deepEqual(n.parameters?.options, { appendAttribution: false }, `${f}: ${n.name} sin el pie de n8n`);
      assert.equal(n.credentials?.smtp?.name, 'changedetection-smtp', `${f}: ${n.name} credencial SMTP`);
    }
  }
  // Ronda 8 (X2): claves y valores de Config cerrados.
  for (const [f, claves] of [['pagina-cambio.json', ['aviso_para', 'panel_url']], ['vigilancia-con-error.json', ['aviso_para', 'base_url', 'panel_url']]]) {
    const cfg = leer(f).nodes.find((n) => n.name === 'Config');
    const a = Object.fromEntries((cfg?.parameters?.assignments?.assignments ?? []).map((x) => [x.name, x.value]));
    assert.deepEqual(Object.keys(a).sort(), claves, `${f}: claves de Config`);
    assert.equal(a.aviso_para, 'REEMPLAZAR@example.cl', `${f}: Config.aviso_para`);
    assert.equal(a.panel_url, 'https://REEMPLAZAR', `${f}: Config.panel_url`);
    if ('base_url' in a) assert.match(String(a.base_url), /^https:\/\/REEMPLAZAR/, `${f}: Config.base_url`);
  }
});

test('pagina-cambio (ronda 3): Mapear lee del Webhook y el correo con uuid pasa por el IF de formato UUID', () => {
  const w = leer('pagina-cambio.json');
  const [wh] = nodosDe(w, 'webhook');
  assert.equal(wh?.name, 'Webhook', 'el disparador se llama exactamente Webhook');
  assert.match(String(wh.parameters?.path ?? ''), /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/, 'path del Webhook = UUID v4');
  assert.equal(wh.webhookId, wh.parameters.path, 'webhookId igual al path');
  const mapear = nodosDe(w, 'set').find((n) => n.name === 'Mapear');
  if (!mapear) {
    // Opción (b): ningún nodo lee el payload.
    for (const n of w.nodes.filter((x) => x.name !== 'Config')) assert.doesNotMatch(JSON.stringify(n.parameters ?? {}).replace(/\$\('Config'\)\.(item|first\(\))\.json\.\w+/g, ''), /\$json|\.json\b|body/, `${n.name}: opción (b) no lee el payload`);
    const correosB = nodosDe(w, 'emailSend');
    assert.equal(correosB.length, 1, 'opción (b): un único correo');
    assert.equal(correosB[0].name, 'Aviso del watch', 'opción (b): el correo se llama Aviso del watch');
    assert.doesNotMatch(JSON.stringify(correosB[0].parameters ?? {}), /cambi/i, 'opción (b): texto neutral (también llegan avisos de error)');
    return;
  }
  const asig = Object.fromEntries((mapear.parameters?.assignments?.assignments ?? []).map((a) => [a.name, a.value]));
  assert.deepEqual(Object.keys(asig).sort(), ['fecha', 'uuid'], 'Mapear solo con uuid y fecha');
  assert.equal(asig.uuid, "={{ $('Webhook').item.json.body.uuid }}", 'Mapear.uuid lee $(\'Webhook\').item.json.body.uuid');
  assert.equal(asig.fecha, '={{ $now.toISO() }}');
  assert.notEqual(mapear.parameters?.includeOtherFields, true, 'Mapear no deja pasar el payload');
  const UUID_IF = "={{ /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i.test(String($json.uuid ?? '')) }}";
  const ifs = nodosDe(w, 'if');
  assert.equal(ifs.length, 1, 'un único IF «Es UUID»');
  const conds = ifs[0].parameters?.conditions?.conditions ?? [];
  assert.equal(conds.length, 1);
  assert.equal(conds[0].leftValue, UUID_IF, 'IF con la validación exacta de UUID');
  assert.equal(conds[0].operator?.type, 'boolean');
  assert.equal(conds[0].operator?.operation, 'true');
  assert.deepEqual((w.connections[mapear.name]?.main?.[0] ?? []).map((c) => c.node), [ifs[0].name], 'Mapear → IF');
  const conUuid = nodosDe(w, 'emailSend').filter((n) => /uuid/.test(JSON.stringify(n.parameters ?? {})));
  assert.equal(conUuid.length, 1, 'un correo con uuid');
  assert.deepEqual((w.connections[ifs[0].name]?.main?.[0] ?? []).map((c) => c.node), [conUuid[0].name], 'IF verdadero → correo con uuid');
  assert.ok(!alcanzables(w, [wh.name], new Set([ifs[0].name])).has(conUuid[0].name), 'correo con uuid sin pasar por el IF');
  // Ronda 8 (X1): la salida falsa no puede quedar vacía.
  const falso = (w.connections[ifs[0].name]?.main?.[1] ?? []).map((c) => c.node);
  assert.deepEqual(falso, ['Aviso genérico'], 'IF falso → Aviso genérico');
  for (const c of w.connections[ifs[0].name]?.main?.[1] ?? []) {
    const n = w.nodes.find((x) => x.name === c.node);
    assert.equal(n.type, 'n8n-nodes-base.emailSend', 'IF falso → solo un correo genérico');
    const { toEmail, fromEmail, ...resto } = n.parameters ?? {};
    assert.doesNotMatch(JSON.stringify(resto).replace(/\$\('Config'\)\.(item|first\(\))\.json\.\w+/g, ''), /\$json|\.json\b|body|uuid/, `${n.name}: el correo genérico no lee el payload`);
  }
  // Ronda 4: el aviso con uuid es neutral (un aviso de error del mismo watch también trae uuid).
  assert.doesNotMatch(JSON.stringify(conUuid[0].parameters ?? {}), /cambi/i, 'Aviso de cambio: texto neutral, no afirma que hubo un cambio');
  assert.equal(conUuid[0].name, 'Aviso del watch');
  for (const c of w.connections[ifs[0].name]?.main?.[1] ?? []) assert.match(JSON.stringify(w.nodes.find((x) => x.name === c.node)?.parameters ?? {}), /sin identificador de watch v[aá]lido/, 'Aviso genérico: texto fijo de la ronda 5');
});

test('kit: typeVersion fija de U2 en cada nodo (ronda 6)', () => {
  const TV = { set: 3.4, if: 2.2, webhook: 2, httpRequest: 4.2, scheduleTrigger: 1.2, emailSend: 2.1, splitOut: 1, filter: 2.2, aggregate: 1 };
  for (const f of archivos) for (const n of leer(f).nodes) {
    const corto = n.type.split('.')[1];
    assert.ok(corto in TV, `${f}: tipo sin versión fijada: ${n.type}`);
    assert.equal(n.typeVersion, TV[corto], `${f}/${n.name}: typeVersion ${n.typeVersion}, se exige ${TV[corto]}`);
  }
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /n8n >= 2\.41/, 'README: n8n >= 2.41 (ronda 6)');
  assert.match(readme, /n8n-nodes-base@2\.41\.4/, 'README: n8n-nodes-base@2.41.4 (ronda 6)');
});

test('kit: una sola typeVersion por tipo de nodo en todos los workflows (ronda 3)', () => {
  const v = new Map();
  for (const f of archivos) for (const n of leer(f).nodes) {
    if (v.has(n.type)) assert.equal(n.typeVersion, v.get(n.type).tv, `${n.type}: typeVersion ${n.typeVersion} en ${f} y ${v.get(n.type).tv} en ${v.get(n.type).f}`);
    else v.set(n.type, { tv: n.typeVersion, f });
  }
});

test('README del kit: jsons:// con TLS, el datastore guarda el secreto y la API key es única', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /jsons:\/\//);
  assert.match(readme, /x-api-key/i);
  assert.match(readme, /permiso total|sin modo de solo lectura/i);
  assert.match(readme, /rot(ar|ación)/i);
  assert.match(readme, /all_muted|silenciad/i, 'el README no avisa que la instancia arranca silenciada');
  assert.match(readme, /https:\/\/github\.com\/caronc\/apprise\//, 'el README no cita la doc de Apprise (Notify_json)');
  assert.match(readme, /secreto[^\n]*(visible|registro|log)|(visible|registro|log)[^\n]*secreto/i, 'el README no avisa que la URL con el secreto es visible en la interfaz');
  assert.doesNotMatch(readme, /ALLOW_IANA_RESTRICTED_ADDRESSES\s*[:=]\s*["']?true/i, 'el README nunca activa ALLOW_IANA_RESTRICTED_ADDRESSES');
});
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

## Tarea 2 — Workflows y CI

- `n8n/workflows/pagina-cambio.json` (aviso): webhook con headerAuth que recibe la notificación Apprise de changedetection -> correo con uuid del watch, fecha y enlace al panel; sin URL, título ni diff (cadena exacta en «Ajustes del kit»).
- `n8n/workflows/vigilancia-con-error.json` (aviso): cron cada 6 h -> GET /api/v1/watch -> watches con last_error -> resumen con uuid y enlace al panel; sin URL ni texto del error (cadena exacta en «Ajustes del kit»).

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `changedetection-api`
(Header Auth `httpHeaderAuth`, cabecera `x-api-key`); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI (`.github/workflows/ci.yml`, job `validacion`): **única excepción a «No toques otros pasos»**: el paso de checkout
(`ci.yml:16-19`, ver S1) se reescribe con las mismas claves y el mismo significado, empezando por `uses` para que la sangría
cuadre con el test, e inmediatamente después van los dos pasos nuevos, exactamente:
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
El resto de los pasos no se toca. El test lo comprueba (orden, versión y que no esté comentado).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 2 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'
```

## Tarea 3 — README

- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), el riesgo y permiso mínimo de cada credencial (usuario dedicado, solo lectura si existe,
  rotación), la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n** con que se escribieron (`n8n >= X.Y`, confirmada en docs.n8n.io para
  cada nodo usado: `Remove Duplicates` en modo incremental, `Filter`, opciones de paginación; evidencia
  aceptada (W2, V8): `n8n >= 2.41` y `n8n-nodes-base@2.41.4`), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
```

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 final 'bash -c "! git log 30b1fe1..HEAD --format=%B -- n8n .github | grep -iE \"co-authored-by|generated with|noreply@anthropic|🤖\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 final 'bash -c "test -z \"$(git log 30b1fe1..HEAD --format=%ae -- n8n .github | sort -u | grep -vxF \"$(git config user.email)\")\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Ajustes del kit (crítica Opus, 10-dic) — mandan sobre el texto genérico de arriba

1. **`pagina-cambio`**: `Webhook` (`authentication: "headerAuth"`, credencial `changedetection-webhook`) → `Config` →
   antes de construir, confirmar en la doc de changedetection 0.60.9 y de Apprise (citar la URL en el README) si la URL de
   notificación admite el token `{{watch_uuid}}` o la sobrescritura de campos del payload (`:campo=valor`):
   (a) si se puede, un único Set `Mapear` (typeVersion 3.4) con solo `uuid` = `={{ $('Webhook').item.json.body.uuid }}` (S2) y
   `fecha = {{ $now.toISO() }}` → `emailSend` con uuid, fecha y `{{ $('Config').first().json.panel_url }}`;
   (b) si no se puede, un único `emailSend` `Aviso del watch` con el texto neutral «changedetection envió un aviso; revisar el
   panel: {{ $('Config').first().json.panel_url }}» (ronda 6, V4), sin leer nada del payload. Nunca se leen `title`, `message`, `url`, `diff` ni `last_error` (lo fija el test).
2. **`vigilancia-con-error`**: `Schedule (6 h)` → `Config` (`base_url`, `panel_url`, `aviso_para`) → `HTTP Request` GET
   `{{base_url}}/api/v1/watch` (credencial `changedetection-api`, Header Auth `x-api-key`; **sin paginación**: con
   `PAGE_WATCH_LIMIT=50`, `compose.yaml:14`, no aplica; la API devuelve un objeto con los uuid como claves: verificar en
   la doc 0.60.9) → Set `Lista` con
   `watches` = **la expresión de R10/U4** (SUPERADO el `Object.entries` original) → `Split Out watches`
   → `Filter con_error === true` → `Aggregate uuid→ids` → `emailSend` con `{{ $json.ids.join(', ') }}` y el enlace
   `{{ $('Config').first().json.panel_url }}` (la ruta `/edit/<uuid>` solo si la doc la confirma). Sin ítems el Filter
   corta y no hay correo (el README lo dice).
3. **Canal del webhook**: el README exige `jsons://<host-n8n>/webhook/<ruta>?+<Cabecera>=<secreto>` (TLS); `json://`
   solo si n8n y changedetection comparten red Docker interna, y se documenta. El secreto queda guardado en el datastore
   de changedetection: el volumen `data` (`compose.yaml:21,33-35`) se trata como secreto y el secreto se rota.
4. **Credencial de la API**: Header Auth con nombre `x-api-key`; la API key de changedetection es única, con **permiso
   total y sin modo de solo lectura**: el README lo declara como riesgo y explica la rotación; el acceso por API debe
   estar activado en Settings → API. En la tabla de endpoints, `GET /api/v1/watch` va con «no» en la columna `pagina`.
5. Si la doc oficial contradice algo marcado «verificar» (forma de la respuesta, tokens de Apprise): `bloqueo.md` con la
   URL; el arquitecto corrige el plan.

## Ajustes del kit, ronda 2 (crítica Opus, 10-dic) — mandan sobre «Ajustes del kit»

- R1. `pagina-cambio`: el Webhook lleva `httpMethod: "POST"` (Apprise `json://`/`jsons://` envía POST).
- R2. `Aggregate`: `fieldsToAggregate` con `fieldToAggregate: "uuid"`, `renameField: true`, `outputFieldName: "ids"`; el
  correo usa `{{ $json.ids.join(', ') }}`.
- R3. La URL del `HTTP Request` es exactamente `={{ $('Config').first().json.base_url }}/api/v1/watch` (la ruta fuera de la
  expresión, para que la regla de endpoints del README la vea; lo fija el test).
- R4. El README avisa que la instancia arranca **silenciada** (`ops/start.py:15-16`: `all_paused=True`, `all_muted=True`;
  `README.md:17-18`) y explica cómo quitar el silencio global y configurar la URL de notificación; sin eso
  `pagina-cambio` no recibe nada.
- R5. Minimización en el origen: el README indica dejar el **cuerpo y el título de la notificación** de changedetection
  solo con `{{watch_uuid}}` (verificar el nombre del token en la doc 0.60.9 y citar la URL); si la doc no lo permite, el
  README declara que el payload trae URL y diff, que n8n no los lee (lo fija el test) y que la ejecución no se guarda.
- R6. «Sin paginación» se decide por la doc de la API 0.60.9 (no por `PAGE_WATCH_LIMIT`): si la doc dice que
  `GET /api/v1/watch` pagina, `bloqueo.md` con la URL.
- R7. La Tarea 2 entrega en el README, además de lo genérico, todo lo del test propio del kit: `jsons://`, `x-api-key`,
  «permiso total»/«sin modo de solo lectura», «rotación» y el aviso de instancia silenciada.
- R8. En esta rama `n8n/` no existe: lo de «Estado previo (r5)» sobre un kit ya construido, Remove Duplicates, clases
  `nuevo`/`salud`, ntfy y «si nada falla en el rojo … continúa» **no aplica**. No se agregan nodos para cumplir reglas de
  clases que este kit no usa.
- R9. Rojo de la Tarea 1: antes del `--rojo`, crear `n8n/workflows/.gitkeep` (vacío) para que `readdirSync` no lance
  ENOENT al cargar el módulo; el rojo es entonces el test de `kit.json` y los tests del kit fallando por aserción o por
  archivo de workflow inexistente dentro de cada test. El `.gitkeep` se commitea con la Tarea 1.
- R10. Set `Lista`: asignación de tipo `array` con
  `={{ Object.keys($json).map(uuid => ({ uuid: uuid, con_error: Boolean($json[uuid].last_error) })) }}` (sin
  desestructuración); si n8n la rechaza al importar o ejecutar, `bloqueo.md` con el error literal.

## Ajustes del kit, ronda 3 (crítica Opus, 10-dic) — mandan sobre todo lo anterior

Verificadas contra el código de la rama (`30b1fe1` + `a3da9c3`).
- S1. **CI** (corrige la cita): el paso de checkout que se reescribe es `ci.yml:16-19` (desde
  `- name: Descargar el repositorio` hasta `fetch-depth: 0`). `steps:` (`ci.yml:15`) y la línea en blanco `:20` no se
  tocan; el bloque YAML de la Tarea 2 reemplaza exactamente esas cuatro líneas y va con 6 espacios antes de `- uses`.
- S2. **`pagina-cambio`, cadena exacta (opción a):** `Webhook` (POST, `headerAuth`, `changedetection-webhook`) →
  `Config` → Set `Mapear` (typeVersion 3.4, `includeOtherFields: false`) con exactamente dos asignaciones string:
  `uuid` = `={{ $('Webhook').item.json.body.uuid }}` (nunca `$json.body`: el Set `Config` no deja pasar el cuerpo) y
  `fecha` = `={{ $now.toISO() }}` → `IF` `Es UUID` (typeVersion 2.2, una condición booleana «is true»,
  `operator: {type: "boolean", operation: "true", singleValue: true}`, `rightValue: ""`, `leftValue` =
  `={{ /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i.test(String($json.uuid ?? '')) }}`) →
  salida verdadera: `Aviso del watch` (`emailSend` con `{{ $json.uuid }}`, `{{ $json.fecha }}` y
  `{{ $('Config').first().json.panel_url }}`); salida falsa: `Aviso genérico` (`emailSend` con el texto fijo de U6 (SUPERADO el de esta línea en la ronda 5)). El test de la ronda 3 lo fija.
- S3. **Cómo llega `body.uuid` (resuelve la contradicción R5/opción a):** no se renombra `message` (es texto libre y
  `PROHIBIDO_EN_SET` lo veta). La URL de notificación **agrega** una clave al JSON con el prefijo `:` de Apprise:
  `jsons://<host-n8n>/webhook/<ruta>?+<Cabecera>=<secreto>&:uuid={{watch_uuid}}`. La opción (a) procede solo si las dos
  docs lo confirman: Apprise «Notify_json» (payload con `:clave=valor`) y changedetection 0.60.9 (los tokens Jinja se
  renderizan en la URL de notificación, y el nombre del token es `watch_uuid`). El README cita las dos URL. Si
  cualquiera de las dos no lo confirma → opción (b) (sin `Mapear`, sin `IF`; el test cubre ambas ramas) y el README
  dice por qué.
- S4. **Avisos de fallo de changedetection (Ley 21.719):** changedetection también envía a las mismas URL avisos de
  «filtro no encontrado»/error con su propia plantilla (incluye la URL del watch) que no respetan el cuerpo reducido de
  R5. En esos avisos `uuid` no es un UUID o falta → el IF los manda al `Aviso genérico`, que no lee el payload. El README
  explica este IF. R5 sigue vigente (cuerpo y título de la notificación solo con `{{watch_uuid}}`), pero ya no es la
  única barrera.
- S5. **Una sola `typeVersion` por tipo de nodo en todo el kit** (test de la ronda 3): Set 3.4, IF 2.2, Webhook 2,
  HTTP Request 4.2, Schedule Trigger 1.2 (las de `hefesto-bundle`), y para Send Email, Split Out, Filter y Aggregate la
  vigente en docs.n8n.io para el `n8n >= X.Y` del README; la tabla de nodos del README lleva esa única versión.
- S6. R4 cita `README.md:17-18` (no `:18-19`): «globalmente pausada y silenciada» está en `:17` y «notificaciones
  vacías» en `:18`. `ops/start.py:15-16` es correcto.
- S7. **Ya incorporado en el bloque de la Tarea 4; no agregar líneas** (texto original abajo, solo como registro). Tarea 4: el chequeo de atribución busca solo `co-authored-by|generated with|noreply@anthropic|🤖` en `%B`
  (un mensaje puede citar «hallazgos de Copilot»), y aparte: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 final 'bash -c "test -z \"$(git log 30b1fe1..HEAD --format=%ae -- n8n .github | sort -u | grep -vxF \"$(git config user.email)\")\""'`.
  Reemplaza la segunda línea del bloque de la Tarea 4 por
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 final 'bash -c "! git log 30b1fe1..HEAD --format=%B -- n8n .github | grep -iE \"co-authored-by|generated with|noreply@anthropic|🤖\""'`.

## Ajustes del kit, ronda 4 (crítica Opus, 10-dic) — mandan sobre todo lo anterior

- T1. La opción (b) es ejecutable: el test de la ronda 3 quita las lecturas de `Config` antes de buscar `$json|.json|body`
  (antes la exigencia de `toEmail` desde Config la hacía imposible).
- T2. **S4 corregido:** el `:uuid={{watch_uuid}}` va en la URL, así que un aviso de error del mismo watch también trae un
  UUID válido. El IF `Es UUID` **solo descarta cuerpos sin UUID válido**; no distingue el tipo de aviso. Por eso el
  correo de la rama verdadera se llama `Aviso del watch` (no `Aviso de cambio`) y su texto es neutral:
  «changedetection envió un aviso sobre el watch {{ $json.uuid }} ({{ $json.fecha }}); revisar el panel:
  {{ $('Config').first().json.panel_url }}» (sin la palabra «cambio»; lo fija el test). Si la doc 0.60.9 permite URLs de
  notificación distintas por tipo de aviso, el README lo menciona como mejora; si no, lo declara como limitación.
- T3. El disparador se llama exactamente `Webhook` (S2 lo usa en `$('Webhook')`; el test lo fija). El punto (a) de
  «Ajustes del kit» ya usa la expresión de S2.
- T4. **Doc no consultable → `bloqueo.md`.** Si el constructor no puede consultar la doc de Apprise (Notify_json) o la
  de changedetection 0.60.9, escribe `bloqueo.md` con el motivo: no elige (a) ni (b) por defecto. Igual para
  `n8n >= X.Y` y `n8n-nodes-base@X.Y.Z`: sin evidencia consultada, `bloqueo.md`; nunca números inventados. La fila de
  `/api/v1/watch` del README cita `https://changedetection.io/…` o `https://github.com/dgtlmoon/changedetection.io/…`
  (el test lo exige), y el README cita `https://github.com/caronc/apprise/…` (Notify_json).
- T5. **`ALLOW_IANA_RESTRICTED_ADDRESSES`:** el README nunca indica activarlo (`compose.yaml:16` lo fija en `false`;
  `README.md:29` prohíbe activarlo globalmente; el test lo verifica). Si la doc 0.60.9 bloquea notificaciones a IP
  privadas, la opción `json://` por red Docker interna pasa a «Descartados» con la URL de la doc.
- T6. **Secreto visible:** el README dice «la URL con el secreto es visible para quien accede a la interfaz de
  changedetection y puede quedar en su log; usar un secreto exclusivo de este webhook (`openssl rand -hex 32`) y
  rotarlo» (`README.md:31`: instancia compartida; el test lo exige).
- T7. **Tarea 3 con rojo propio.** Antes de escribir la prosa, la Tarea 3 agrega al final de `n8n/test/workflows.test.mjs`
  (literal):
  ```js
  test('README: prosa operativa de la Tarea 3', () => {
    const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
    const sec = readme.split(/^## Operación$/m)[1]?.split(/^## /m)[0] ?? '';
    assert.ok(sec, 'falta la sección ## Operación');
    assert.match(sec, /errorWorkflow/);
    assert.match(sec, /Save failed production executions/i);
    assert.match(sec, /sin ítems|no se envía (ningún )?correo/i);
    assert.match(sec, /reasignar/i, 'cómo reasignar las credenciales tras importar');
    assert.match(sec, /regenerar[^\n]*path|path[^\n]*regenerar/i, 'el path del webhook se regenera por cliente (ronda 6)');
    assert.match(sec, /importaci[oó]n[^\n]*(pendiente|no (est[aá] )?probada)/i, 'la importación en un n8n real queda pendiente (ronda 6)');
    assert.match(sec, /Es UUID/, 'por qué existe el IF Es UUID (o, en la opción b, por qué no hay Mapear)');
  });
  ```
  (En la opción (b), el README igual nombra `Es UUID` al explicar por qué no se usa.) La Tarea 2 **no** crea la sección
  `## Operación`; la crea la Tarea 3. Rojo:
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-changedetection-r5 3 --rojo 'node --test --test-name-pattern="prosa operativa" n8n/test/workflows.test.mjs'`
  (el `node --test …` sale ≠ 0 porque no existe `## Operación`; `verificar.sh --rojo` lo registra como rojo válido y
  sale 0). Luego la prosa, y la verificación de la Tarea 3 corre el test completo. Commit de la
  Tarea 3 sobre `n8n/README.md n8n/test/workflows.test.mjs`.

## Ajustes del kit, ronda 5 (crítica Opus, 10-dic) — mandan sobre todo lo anterior

- U1. El rojo de T7 es real: su test mira solo la sección `## Operación`, que crea la Tarea 3 (la Tarea 2 no la crea).
- U2. `typeVersion` fijas (sustituye la parte abierta de S5): Set 3.4, IF 2.2, Webhook 2, HTTP Request 4.2, Schedule
  Trigger 1.2, Send Email 2.1, Split Out 1, Filter 2.2, Aggregate 1. Evidencia en el README: el arreglo `version` de cada
  nodo en el paquete publicado `n8n-nodes-base@X.Y.Z` (`dist/nodes/<Nodo>/*.node.js`); `n8n >= X.Y` es la versión del
  paquete consultado que declara todas esas versiones. Si en el paquete consultado alguna no existe: `bloqueo.md` (T4).
- U3. `HTTP Request`: `authentication: "genericCredentialType"`, `genericAuthType: "httpHeaderAuth"`, credencial
  `changedetection-api` (cabecera `x-api-key`). Lo fija el test.
- U4. `vigilancia-con-error`: Set `Lista` con una sola asignación `watches` (tipo array) = la expresión de R10, y `Filter`
  con una sola condición booleana «is true» con `leftValue` = `={{ $json.con_error }}`. Lo fija el test.
- U5. `Mapear` con `includeOtherFields: false` explícito (el test rechaza `true`).
- U6. Texto fijo del `Aviso genérico` (sustituye el de S2): «n8n recibió un aviso sin identificador de watch válido;
  revisar el panel: {{ $('Config').first().json.panel_url }}». El README (sección `## Operación`) dice que este correo
  indica una llamada inesperada al webhook (posible secreto filtrado) y que hay que rotar el secreto.
- U7. **Webhook no adivinable:** `path` = un UUID v4 generado al construir (`node -e "console.log(crypto.randomUUID())"`)
  y `webhookId` = el mismo valor, para que importar no cambie la URL. **Corregido en la ronda 6 (V3):** el JSON es público,
  así que el path no protege nada; la única barrera es `headerAuth`, y el README pide regenerar el path por cliente.
- U8. S7 ya está aplicado en el bloque de la Tarea 4: no se agregan líneas.

## Ajustes del kit, ronda 6 (crítica Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

- V1. El test fija la `typeVersion` de U2 en cada nodo (mapa `TV`); un nodo sin `typeVersion` o con otra falla.
- V2. «Forma importable» exige `id` UUID, `position` `[x, y]` y `parameters` objeto en cada nodo. El README (sección
  `## Operación`) dice que la importación en un n8n real queda pendiente y no está probada (no hay Docker en este carril).
- V3. **El path no es una barrera:** el JSON se versiona y todos los clientes tendrían el mismo `path`. Se mantiene el
  UUID v4 (U7) pero el README pide regenerarlo por cliente al importar (`node -e "console.log(crypto.randomUUID())"`,
  mismo valor en `webhookId`) y dice que la única barrera real es `headerAuth`. Lo fija T7.
- V4. Opción (b): un único `emailSend` `Aviso del watch` con texto neutral «changedetection envió un aviso; revisar el
  panel: {{ $('Config').first().json.panel_url }}». El test lo fija.
- V5. Solo en la opción (b), se permite reescribir la `descripcion` de `pagina-cambio` en `kit.json` como «webhook con
  headerAuth → correo genérico con enlace al panel; no lee el payload» (el test solo exige una descripción no vacía).
- V6. Las lecturas de `Config` con `.item` o `.first()` se tratan igual en todos los tests; se recomienda `.first()`.
- V7. Schedule Trigger 1.2: `rule.interval = [{ field: "hours", hoursInterval: 6 }]`. El test lo fija.
- V8. Versión mínima comprobada por el arquitecto el 10-dic: el `package.json` publicado de `n8n@2.41.5` (imagen de
  Hefesto) declara `n8n-nodes-base: 2.41.4`, y en ese paquete el arreglo `version` de cada nodo incluye las de U2
  (Set 3.4, IF 2.2, Webhook 2, HTTP 4.2, Schedule 1.2, Send Email 2.1, Split Out 1, Filter 2.2, Aggregate 1). El README
  dice `n8n >= 2.41` y cita `n8n-nodes-base@2.41.4`; el test lo exige. Sustituye la parte abierta de U2 y T4 sobre esto.
- V9. Texto superado marcado: «Estado previo (r5)», `Object.entries` de «Ajustes del kit» 2, `Aviso de cambio` y el
  texto genérico de S2. La «Especificación vigente (ronda 6)» de abajo es la única referencia para construir.
- V10. El test de la tabla de nodos busca solo en las filas que siguen al encabezado `| nodo | typeVersion |`.

## Ajustes del kit, ronda 7 (crítica Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

- W1. **Mayor (test que no probaba la cadena):** el test de `vigilancia-con-error` exige `Split Out` sobre `watches` y la
  cadena exacta `HTTP → Lista → Split Out → Filter → Aggregate → correo` (aplicado en el test literal y en la
  Especificación vigente).
- W2. Evidencia de versión única: `n8n >= 2.41` y `n8n-nodes-base@2.41.4` (V8); se quitó el `X.Y.0` de la Tarea 3.
- W3. Lo que el test exige del README ya en la Tarea 2, además de R7: la URL `https://github.com/caronc/apprise/…` (T4),
  la frase de que el secreto queda visible o en el log (T6) y no indicar nunca `ALLOW_IANA_RESTRICTED_ADDRESSES=true` (T5).
- W4. `Config` y `emailSend` de los dos workflows fijados (Especificación vigente) y probados en el test nuevo de la ronda 7.
- W5. `options: { appendAttribution: false }` en cada `emailSend` (la opción existe en `emailSend` 2.1; el plan
  hermano `n8n-kopia-r5` la usa); el test lo exige.
- W6. Rutas de commit. Tarea 1: `git add -- n8n/kit.json n8n/test/workflows.test.mjs n8n/workflows/.gitkeep` y
  `commit --only -- n8n/kit.json n8n/test/workflows.test.mjs n8n/workflows/.gitkeep`. Tarea 2:
  `git add -- n8n/workflows/pagina-cambio.json n8n/workflows/vigilancia-con-error.json n8n/README.md` y
  `commit --only -- n8n/workflows/pagina-cambio.json n8n/workflows/vigilancia-con-error.json n8n/README.md .github/workflows/ci.yml`.
- W7. **Texto superado:** todo lo anterior a «Especificación vigente (ronda 6)» y a esta sección que la contradiga es
  SUPERADO — no ejecutar. Ante duda manda, en orden: esta sección, la Especificación vigente, el test literal.
- W8. La Tarea 2 valida además `ci.yml` con PyYAML (agregado a su verificación); si PyYAML falta, `bloqueo.md`. La CI
  real queda pendiente hasta el push (fuera de alcance).
- W9. El test fija `type: 'array'` en la asignación de `Lista`.

## Especificación vigente (ronda 6) — única referencia para construir

- **Versiones** (todas las de V8): Set 3.4, IF 2.2, Webhook 2, HTTP Request 4.2, Schedule Trigger 1.2, Send Email 2.1,
  Split Out 1, Filter 2.2, Aggregate 1. Cada nodo con `id` UUID y `position`.
- **`pagina-cambio` (opción a):** `Webhook` (POST, `authentication: "headerAuth"`, credencial `changedetection-webhook`,
  `path` = `webhookId` = UUID v4) → `Config` (Set con literales) → `Mapear` (Set, `includeOtherFields: false`, solo
  `uuid` = `={{ $('Webhook').item.json.body.uuid }}` y `fecha` = `={{ $now.toISO() }}`) → `IF` `Es UUID` (condición de S2) →
  verdadero: `Aviso del watch` (`emailSend`, texto neutral sin «cambi», con `{{ $json.uuid }}`, `{{ $json.fecha }}` y el
  `panel_url`); falso: `Aviso genérico` (texto de U6). **Opción (b)** si la doc no lo permite: `Webhook` → `Config` →
  `Aviso del watch` (texto de V4).
- **`vigilancia-con-error`:** `Schedule` (V7) → `Config` (`base_url`, `panel_url`, `aviso_para`) → `HTTP Request` GET
  `={{ $('Config').first().json.base_url }}/api/v1/watch` (`genericCredentialType` + `httpHeaderAuth`,
  `changedetection-api`) → `Lista` (U4/R10, asignación de tipo `array`) → `Split Out` (`fieldToSplitOut: "watches"`) →
  `Filter` (U4) → `Aggregate` (R2) → correo con `$json.ids` y el `panel_url`.
- **Correos y `Config` (ronda 7, W4-W5), en los dos workflows:** `Config` con `panel_url = "https://REEMPLAZAR"` y
  `aviso_para = "REEMPLAZAR@example.cl"` (más `base_url` en `vigilancia`). Cada `emailSend`: `fromEmail:
  "REEMPLAZAR@example.cl"`, `toEmail: "={{ $('Config').first().json.aviso_para }}"`, `subject` fijo sin leer ítems,
  `emailFormat: "text"` con el cuerpo en `text`, `options: { appendAttribution: false }` y credencial
  `{"smtp": {"name": "changedetection-smtp"}}`.
- Textos, README y tests: los literales de la Tarea 1 (con los cambios de la ronda 6) y T7.

## Ajustes del kit, ronda 8 (crítica Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

- X1 (**test que no probaba**). La salida falsa del IF `Es UUID` podía quedar sin conectar y el test pasaba (el bucle no
  corría): se perdía la alarma de U6/S4. El test de la ronda 3 exige `IF falso → ['Aviso genérico']`.
- X2 (**test que no probaba**). Ningún test fijaba las claves de `Config`: sin `aviso_para`, `panel_url` o `base_url` todo
  seguía en verde. El test de la ronda 7 cierra claves y valores (`aviso_para = REEMPLAZAR@example.cl`,
  `panel_url = https://REEMPLAZAR`, `base_url` con `https://REEMPLAZAR`), y el de `vigilancia-con-error` exige el enlace al
  panel en el resumen.
- X3. Sin nodos `stickyNote`: se quitó de `TIPOS_PERMITIDOS` (chocaba con la typeVersion fija y con la tabla del README).

## Fuera de alcance

- Cobros, pagos, facturación (tanda aparte, zona sensible). Tocar la app del kit, su compose o su documentación fuera
  de `n8n/`. Desplegar n8n. Push, PR o merge. La CI real de `ci.yml` (queda pendiente hasta el push, W8).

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `changedetection-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Datos de cliente: no

PLAN_LISTO
