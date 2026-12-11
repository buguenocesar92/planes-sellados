# Plan — workflows n8n del kit hefesto-publicaciones-ghost-mysql (`n8n-ghost-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `730e23a`.

## Diagnóstico

- Kit: `hefesto-publicaciones-ghost-mysql`. App: Ghost 6.70.0 + MySQL 8.4. Evidencia en el repo: `compose.yaml:38`
  (versión de Ghost) y `compose.yaml:72` (existe `/ghost/api/admin/site/`). El esquema de autenticación de las APIs
  (Content API: clave en `?key=`, solo lectura, solo contenido publicado; Admin API: JWT de integración, control total),
  el formato del id (ObjectId hexadecimal de 24 caracteres, asignado al **crear** el borrador, no al publicar) y la
  firma HMAC de los webhooks (`X-Ghost-Signature`) **no** salen del repo: se confirman en la doc oficial de Ghost 6.x
  (https://ghost.org/docs/content-api/ , https://ghost.org/docs/admin-api/ , https://ghost.org/docs/webhooks/), que el
  README cita.
- Credencial de n8n verificada en la fuente publicada (`n8n-nodes-base@1.64.0`,
  `dist/credentials/GhostContentApi.credentials.js`): `ghostContentApi` define `authenticate` y agrega la clave como
  `qs.key` en tiempo de ejecución, sin tocar `queryParameters` del nodo; por eso pasa el test de «sin auth a mano».
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

## Estado previo (r5)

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
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `ghost-api` y sin auth en la query, y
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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `ghost-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `ghost-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `ghost-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-publicaciones-ghost-mysql",
  "app": "Ghost 6.70.0 + MySQL 8.4",
  "credenciales": [
    "ghost-api",
    "ghost-smtp"
  ],
  "workflows": [
    {
      "archivo": "post-publicado.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron cada 30 min -> resumen al equipo con la ventana UTC (published_at) en el asunto y el id con enlace al editor de cada post publicado en ella"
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
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 1 'node --check n8n/test/workflows.test.mjs && python3 -c "import json; json.load(open(\"n8n/kit.json\"))"'
```

## Tarea 2 — Workflows y CI

- `n8n/workflows/post-publicado.json` (aviso, `clase: estado`). **Cadena exacta** (reemplaza a la descripción vieja del
  relevamiento, que pedía Admin API, `Remove Duplicates` y título/URL en el correo: las tres cosas quedan prohibidas):

  `Schedule Trigger` (ronda 3, objeción 4a, literal: `"parameters": {"rule": {"interval": [{"field": "cronExpression", "expression": "0 */30 * * * *"}]}}`,
  alineado a :00 y :30, premisa del paso 0; el README dice que el cron debe coincidir con `ventana_min`) → `Config` (Set, solo literales: `base_url: https://REEMPLAZAR`,
  `panel_url: https://REEMPLAZAR/ghost/`, `aviso_para: REEMPLAZAR@example.cl`, `remitente: REEMPLAZAR@example.cl` (crítica ronda 4, objeción 7), `ventana_min: 30` y `retraso_min: 5`, ambos con
  `"type": "number"`; `ventana_min` debe dividir a 60 e igualar el intervalo del cron) → `Set` «Ventana» →
  `HTTP Request` «Posts publicados» → `Split Out` (campo `posts`) → `Filter` (ventana) → `Aggregate` → `IF` «Hay
  posts» (`{{ $json.ids.length }} > 0`; la salida falsa queda vacía) → `emailSend`.

  **`typeVersion` fijos** (comprobados en `n8n-nodes-base@1.64.0`, la única fuente verificada): `scheduleTrigger`
  1.2, `set` 3.4, `httpRequest` 4.2, `splitOut` 1, `filter` 2.2, `aggregate` 1, `if` 2.2, `emailSend` 2.1. El README
  declara `n8n >= 1.64` y cada fila de la tabla de nodos cita `n8n-nodes-base@1.64.0`.

  0. **`Set` «Ventana»** (justo después de `Config`; calcula la ventana **una sola vez** por ejecución). Campos
     (los nombres `fecha_*` están en la lista blanca del test; `inicio`/`fin` no):
     - `fecha_fin` = `={{ $now.toUTC().startOf('hour').plus({minutes: Math.floor($now.toUTC().minute / $('Config').first().json.ventana_min) * $('Config').first().json.ventana_min}).minus({minutes: $('Config').first().json.retraso_min}).toFormat('yyyy-MM-dd HH:mm:ss') }}`
     - `fecha_inicio` = `={{ $now.toUTC().startOf('hour').plus({minutes: Math.floor($now.toUTC().minute / $('Config').first().json.ventana_min) * $('Config').first().json.ventana_min}).minus({minutes: $('Config').first().json.retraso_min}).minus({minutes: $('Config').first().json.ventana_min}).toFormat('yyyy-MM-dd HH:mm:ss') }}` (literal; crítica ronda 4, objeción 3).
     Los dos campos son `"type": "string"` y `Ventana` no tiene otros.
     (Ronda 3, objeción 3: la ventana termina `retraso_min` minutos antes del inicio del tramo actual, para que un
     post programado que Ghost publica unos segundos tarde con su `published_at` original caiga en la ventana
     siguiente y no se pierda; las ventanas siguen contiguas, sin solape ni hueco, porque todas se corren igual.)
     El HTTP, el `Filter` y el correo leen `$('Ventana').first().json.fecha_inicio` / `fecha_fin`; nadie más usa `$now`.

  1. **API de solo lectura (mínimo privilegio):** `"url": "={{ $('Config').first().json.base_url }}/ghost/api/content/posts/"` (literal, con `=`; crítica ronda 4, objeción 4)
     con `authentication: predefinedCredentialType`, `nodeCredentialType: ghostContentApi` y credencial
     `{"ghostContentApi": {"name": "ghost-api"}}`. Nunca la Admin API (sus integraciones no tienen scopes: control
     total del sitio). La Content API solo expone contenido publicado.
  2. **Todo en `queryParameters` (exactamente estos cuatro), nada en la URL:** `fields=id,published_at`,
     `limit=50`, `order=published_at desc` y
     `filter` = `=published_at:>='{{ $('Ventana').first().json.fecha_inicio }}'+published_at:<'{{ $('Ventana').first().json.fecha_fin }}'`
     (NQL de Ghost; el valor EMPIEZA con `=` para que n8n evalúe la expresión). Además `"sendQuery": true` y
     `"specifyQuery": "keypair"` (ronda 3, objeción 2: sin ellos `httpRequest` 4.2 no envía `queryParameters`;
     nombres medidos en `n8n-nodes-base@1.64.0`, `dist/nodes/HttpRequest/V3/Description.js:150-179`). `status` no se pide (la Content API solo expone lo publicado). Prohibido `include` (nada de
     `authors` ni `tags`: minimización en origen).
  3. **Paginación nativa con tope** (literal; crítica ronda 4, objeción 1; nombres medidos en `n8n-nodes-base@1.64.0`,
     `dist/nodes/HttpRequest/V3/Description.js:907-1100`):
     `"options": {"pagination": {"pagination": {"paginationMode": "updateAParameterInEachRequest", "parameters": {"parameters": [{"type": "qs", "name": "page", "value": "={{ $response.body.meta.pagination.next }}"}]}, "paginationCompleteWhen": "other", "completeExpression": "={{ $response.body.meta.pagination.next === null }}", "limitPagesFetched": true, "maxRequests": 10}}}`. La
     respuesta es un objeto: por eso `Split Out` sobre `posts`.
  4. **Ventana alineada, sin solape ni hueco** (única defensa tras quitar la deduplicación): intervalo
     `[fecha_inicio, fecha_fin)` del nodo «Ventana» (UTC). El `Filter` repite la comparación por si el filtro NQL
     cambiara. `leftValue` literales de las dos condiciones, en este orden:
     `={{ DateTime.fromISO($json.published_at).toUTC() >= DateTime.fromFormat($('Ventana').first().json.fecha_inicio, 'yyyy-MM-dd HH:mm:ss', {zone: 'utc'}) }}` y
     `={{ DateTime.fromISO($json.published_at).toUTC() < DateTime.fromFormat($('Ventana').first().json.fecha_fin, 'yyyy-MM-dd HH:mm:ss', {zone: 'utc'}) }}`.
     Estructura literal del `Filter` 2.2 (ronda 3, objeción 4b: dos condiciones booleanas, sin comparar objetos
     `DateTime` con el operador `dateTime`):
     `"parameters": {"conditions": {"options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2}, "conditions": [{"id": "<uuid v4 nuevo>", "leftValue": "={{ <comparación >= de arriba> }}", "rightValue": "", "operator": {"type": "boolean", "operation": "true", "singleValue": true}}, {"id": "<otro uuid v4 nuevo>", "leftValue": "={{ <comparación < de arriba> }}", "rightValue": "", "operator": {"type": "boolean", "operation": "true", "singleValue": true}}], "combinator": "and"}, "options": {}}`.
  5. **Sin `Remove Duplicates`** en este workflow (el test lo prohíbe para `clase: estado`). Motivo, que va al README:
     el id de Ghost es un ObjectId (no numérico) y se asigna al crear el borrador; un borrador viejo publicado hoy
     tendría un id «menor» y la deduplicación incremental lo perdería en silencio.
  6. **`Aggregate`** (ronda 3, objeción 4d, literal): `"parameters": {"aggregate": "aggregateIndividualFields", "fieldsToAggregate": {"fieldToAggregate": [{"fieldToAggregate": "id", "renameField": true, "outputFieldName": "ids"}]}, "options": {}}`.
     `IF` «Hay posts» (ronda 3, objeción 4c, literal):
     `"parameters": {"conditions": {"options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2}, "conditions": [{"id": "<uuid v4 nuevo>", "leftValue": "={{ $json.ids.length }}", "rightValue": 0, "operator": {"type": "number", "operation": "gt"}}], "combinator": "and"}, "options": {}}`;
     salida verdadera (`main[0]`) → correo; la falsa (`main[1]`) vacía. Todo `id` de nodo y de condición es un UUID v4
     nuevo y distinto, y cada nodo tiene su propio `position`.
  7. **Correo:** `subject` = `=Ghost: {{ $json.ids.length }} post(s) publicados entre {{ $('Ventana').first().json.fecha_inicio }} y {{ $('Ventana').first().json.fecha_fin }} (UTC)`;
     `"emailFormat": "text"` (ronda 3, objeción 1: en `emailSend` 2.1 el default es `html`,
     `dist/nodes/EmailSend/v2/send.operation.js` de `n8n-nodes-base@1.64.0`, y el cuerpo en `text` se ignoraría),
     `"options": {"appendAttribution": false}` (desde 2.1 n8n agrega su pie por defecto) y
     `text` **exactamente** `={{ $json.ids.map(i => $('Config').first().json.panel_url + '#/editor/post/' + i).join('\n') }}`,
     que en el archivo JSON se escribe con la barra doble (crítica ronda 4, objeción 5):
     `"text": "={{ $json.ids.map(i => $('Config').first().json.panel_url + '#/editor/post/' + i).join('\\n') }}"`;
     un salto de línea real dentro de la expresión la rompe.
     Prohibidos `title`, `url`, `excerpt`, autores y cualquier otro campo del post.
     `"toEmail": "={{ $('Config').first().json.aviso_para }}"`, `"fromEmail": "={{ $('Config').first().json.remitente }}"`
     (crítica ronda 4, objeciones 4 y 7), credencial `{"smtp": {"name": "ghost-smtp"}}`.
  Nodo `Split Out`: `"parameters": {"fieldToSplitOut": "posts", "options": {}}`. La cadena por `main[0]` es exactamente
  `Schedule Trigger → Config → Ventana → HTTP → Split Out → Filter → Aggregate → IF → emailSend`, 9 nodos en total.

**Comprobación literal del workflow (crítica ronda 4, objeciones 1, 2, 3, 4, 5, 7 y 8).** El constructor crea
`/home/cesar/ai-worktrees/n8n-ghost/.superpowers/minimax/n8n-ghost-r5/comprobar-post-publicado.py` (ignorado: `git
status --ignored` marca `.superpowers/minimax/n8n-ghost-r5/` con `!!`; no se commitea) con este contenido literal.
El arquitecto lo probó contra un `post-publicado.json` armado con los literales de este plan: sale 0.

```python
import json
import sys

w = json.load(open('n8n/workflows/post-publicado.json', encoding='utf-8'))
nodos = {n['name']: n for n in w['nodes']}
conx = w.get('connections', {})
CFG = "$('Config').first().json"
FIN = ("={{ $now.toUTC().startOf('hour').plus({minutes: Math.floor($now.toUTC().minute / " + CFG + ".ventana_min) * "
       + CFG + ".ventana_min}).minus({minutes: " + CFG + ".retraso_min}).toFormat('yyyy-MM-dd HH:mm:ss') }}")
INICIO = FIN.replace(".toFormat(", ".minus({minutes: " + CFG + ".ventana_min}).toFormat(")
TEXTO = "={{ $json.ids.map(i => " + CFG + ".panel_url + '#/editor/post/' + i).join('\\n') }}"
PAGINACION = {"pagination": {"paginationMode": "updateAParameterInEachRequest",
                             "parameters": {"parameters": [{"type": "qs", "name": "page", "value": "={{ $response.body.meta.pagination.next }}"}]},
                             "paginationCompleteWhen": "other",
                             "completeExpression": "={{ $response.body.meta.pagination.next === null }}",
                             "limitPagesFetched": True, "maxRequests": 10}}

ids = [n['id'] for n in w['nodes']]
assert len(ids) == len(set(ids)), 'id de nodo repetido'

# Cadena exacta por main[0] desde el disparador
ini = [n for n in w['nodes'] if n['type'] == 'n8n-nodes-base.scheduleTrigger']
assert len(ini) == 1, 'exactamente un Schedule Trigger'
cadena, actual = [], ini[0]['name']
while actual:
    assert actual not in [c[0] for c in cadena], f'ciclo en {actual}'
    cadena.append((actual, nodos[actual]['type'].split('.')[-1]))
    sal = conx.get(actual, {}).get('main', [])
    sig = sal[0] if sal else []
    assert len(sig) <= 1, f'{actual}: main[0] con más de un destino'
    actual = sig[0]['node'] if sig else None
tipos = [t for _, t in cadena]
assert tipos == ['scheduleTrigger', 'set', 'set', 'httpRequest', 'splitOut', 'filter', 'aggregate', 'if', 'emailSend'], tipos
assert cadena[1][0] == 'Config' and cadena[2][0] == 'Ventana', cadena
assert len(w['nodes']) == 9, 'nodos fuera de la cadena'
t_ini, cfg, ven, http, split, filt, agg, si, mail = [nodos[n] for n, _ in cadena]

# Cron alineado
assert t_ini['parameters']['rule']['interval'] == [{"field": "cronExpression", "expression": "0 */30 * * * *"}], t_ini['parameters']

# Config
a = {x['name']: x for x in cfg['parameters']['assignments']['assignments']}
assert set(a) == {'base_url', 'panel_url', 'aviso_para', 'remitente', 'ventana_min', 'retraso_min'}, set(a)
assert a['ventana_min']['type'] == 'number' and a['ventana_min']['value'] == 30
assert a['retraso_min']['type'] == 'number' and a['retraso_min']['value'] == 5

# Ventana: dos campos string, literales; $now solo aquí
v = {x['name']: x for x in ven['parameters']['assignments']['assignments']}
assert set(v) == {'fecha_inicio', 'fecha_fin'}, set(v)
assert all(x['type'] == 'string' for x in v.values())
assert v['fecha_fin']['value'] == FIN, v['fecha_fin']['value']
assert v['fecha_inicio']['value'] == INICIO, v['fecha_inicio']['value']
assert [n['name'] for n in w['nodes'] if '$now' in json.dumps(n)] == ['Ventana'], 'solo Ventana usa $now'

# HTTP
p = http['parameters']
assert p['url'] == "={{ " + CFG + ".base_url }}/ghost/api/content/posts/", p['url']
assert p['authentication'] == 'predefinedCredentialType' and p['nodeCredentialType'] == 'ghostContentApi'
assert http['credentials'] == {"ghostContentApi": {"name": "ghost-api"}}
assert p.get('sendQuery') is True and p.get('specifyQuery') == 'keypair'
q = {x['name']: x['value'] for x in p['queryParameters']['parameters']}
assert set(q) == {'fields', 'limit', 'order', 'filter'} and q['fields'] == 'id,published_at' and str(q['limit']) == '50'
assert q['filter'] == "=published_at:>='{{ $('Ventana').first().json.fecha_inicio }}'+published_at:<'{{ $('Ventana').first().json.fecha_fin }}'", q['filter']
assert p['options']['pagination'] == PAGINACION, p['options'].get('pagination')
assert 'include' not in json.dumps(p)

# Split Out, Filter, Aggregate, IF
assert split['parameters']['fieldToSplitOut'] == 'posts'
fc = filt['parameters']['conditions']['conditions']
assert len(fc) == 2 and all(c['operator'] == {"type": "boolean", "operation": "true", "singleValue": True} for c in fc)
F1 = "={{ DateTime.fromISO($json.published_at).toUTC() >= DateTime.fromFormat($('Ventana').first().json.fecha_inicio, 'yyyy-MM-dd HH:mm:ss', {zone: 'utc'}) }}"
F2 = "={{ DateTime.fromISO($json.published_at).toUTC() < DateTime.fromFormat($('Ventana').first().json.fecha_fin, 'yyyy-MM-dd HH:mm:ss', {zone: 'utc'}) }}"
assert [c['leftValue'] for c in fc] == [F1, F2], [c['leftValue'] for c in fc]
assert filt['parameters']['conditions']['combinator'] == 'and'
assert agg['parameters']['aggregate'] == 'aggregateIndividualFields'
assert agg['parameters']['fieldsToAggregate']['fieldToAggregate'] == [{"fieldToAggregate": "id", "renameField": True, "outputFieldName": "ids"}]
ic = si['parameters']['conditions']['conditions']
assert len(ic) == 1 and ic[0]['operator'] == {"type": "number", "operation": "gt"} and type(ic[0]['rightValue']) is int and ic[0]['rightValue'] == 0
sal_if = conx.get(si['name'], {}).get('main', [])
assert len(sal_if) < 2 or sal_if[1] == [], 'la salida falsa del IF queda vacía'

# Correo
m = mail['parameters']
assert m['emailFormat'] == 'text' and m.get('options', {}).get('appendAttribution') is False
assert m['text'] == TEXTO and '\n' not in m['text'], repr(m['text'])
assert m['toEmail'] == "={{ " + CFG + ".aviso_para }}" and m['fromEmail'] == "={{ " + CFG + ".remitente }}"
assert m['subject'].startswith('=') and '{{' in m['subject']
assert mail['credentials'] == {"smtp": {"name": "ghost-smtp"}}
print('post-publicado conforme:', ' -> '.join(n for n, _ in cadena))
```


**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `ghost-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina; para este kit la fila es exactamente
`| /ghost/api/content/posts/ | https://ghost.org/docs/content-api/#posts | Ghost 6.70.0 (pagina con meta.pagination.next, tope maxRequests: 10) |`, crítica ronda 5, objeción 1), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI (`.github/workflows/ci.yml`), dos cambios y ninguno más:
1. **Reordenar el paso de checkout** (`ci.yml:16-19`, semánticamente idéntico) para que la línea con `uses:` lleve el
   guion, porque el test mide la sangría del paso en esa línea:
   ```yaml
         - uses: actions/checkout@v4
           name: Descargar el repositorio
           with:
             fetch-depth: 0
   ```
2. **Insertar**, después del bloque `with:` del checkout (después de `fetch-depth: 0`) y **antes** de
   `- uses: actions/setup-python@v5` (`ci.yml:21`), estos dos pasos con la misma sangría (6 espacios antes del guion):
   ```yaml
         - uses: actions/setup-node@v4
           with:
             node-version: '22'

         - run: node --test n8n/test/workflows.test.mjs
   ```
No toques otros pasos. El test lo comprueba (orden, versión, misma lista de steps y que no esté comentado).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 2 'grep -qE "^\|[^|]*/ghost/api/content/posts/[^|]*\|[^|]*https://ghost\.org/docs/content-api" n8n/README.md'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 2 'python3 -I /home/cesar/ai-worktrees/n8n-ghost/.superpowers/minimax/n8n-ghost-r5/comprobar-post-publicado.py'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 2 'python3 -I -c "import json; w=json.load(open(\"n8n/workflows/post-publicado.json\")); h=[n for n in w[\"nodes\"] if n[\"type\"]==\"n8n-nodes-base.httpRequest\"]; assert len(h)==1; p=h[0][\"parameters\"]; assert p[\"nodeCredentialType\"]==\"ghostContentApi\"; q={x[\"name\"]:x[\"value\"] for x in p[\"queryParameters\"][\"parameters\"]}; assert set(q)=={\"fields\",\"limit\",\"order\",\"filter\"}, q; assert q[\"fields\"]==\"id,published_at\"; assert \"published_at:>=\" in q[\"filter\"] and \"+published_at:<\" in q[\"filter\"]; assert \"include\" not in json.dumps(p); m=[n for n in w[\"nodes\"] if n[\"type\"]==\"n8n-nodes-base.emailSend\"][0][\"parameters\"]; t=m.get(\"text\") or m.get(\"message\") or \"\"; assert \".map(\" in t and \"#/editor/post/\" in t; assert any(n[\"name\"]==\"Ventana\" for n in w[\"nodes\"]); assert m.get(\"emailFormat\")==\"text\"; assert m.get(\"options\",{}).get(\"appendAttribution\") is False; assert p.get(\"sendQuery\") is True and p.get(\"specifyQuery\")==\"keypair\"; assert q[\"filter\"].startswith(\"=\") and \"\$(\x27Ventana\x27)\" in q[\"filter\"]; c=[n for n in w[\"nodes\"] if n[\"name\"]==\"Config\"][0]; assert \"retraso_min\" in json.dumps(c); v=[n for n in w[\"nodes\"] if n[\"name\"]==\"Ventana\"][0]; assert json.dumps(v).count(\"retraso_min\")>=2; ids=[n[\"id\"] for n in w[\"nodes\"]]; assert len(ids)==len(set(ids))"'
```

## Tarea 3 — README

Específico de este kit (además de lo general de abajo):
- `## Descartados` (crítica ronda 4, objeción 6): «webhook `post.published`: la doc oficial solo documenta la firma
  HMAC (`X-Ghost-Signature`) y no documenta cabeceras propias ni Basic Auth; sin una autenticación documentada se usa
  sondeo» con https://ghost.org/docs/webhooks/ .
- Por qué no hay deduplicación (id ObjectId asignado al crear el borrador, orden de creación ≠ orden de publicación),
  con la URL de la doc de la Content API.
- Entrega como máximo una vez: una caída de n8n más larga que la ventana (30 min) pierde ese resumen.
- Frase literal (crítica ronda 5, objeción 2): «El correo no lista el `published_at` de cada post: todos caen en la
  ventana indicada en el asunto.»
- Casos no cubiertos (ronda 3, objeción 3): un post con `published_at` retroactivo (anterior a la ventana ya
  consultada) no se avisa nunca; y la ventana termina `retraso_min` minutos antes del tramo actual, así que el aviso
  llega con ese retraso. El cron (`0 */30 * * * *`) debe coincidir con `ventana_min`.
- Tope de paginación (ronda 3, objeción 5): `maxRequests: 10` × `limit=50` = como máximo 500 posts por ventana; si una
  ventana tuviera más, el resto se descarta sin error. Se declara en la sección de entrega «como máximo una vez» con
  esta frase literal: «Con `maxRequests: 10` y `limit=50`, cada ventana trae como máximo 500 posts.»
- Credencial `ghost-api`: **Content API key** (solo lectura, solo publicado) de una integración propia; nunca la Admin
  API key. La consulta pide solo `id,published_at` y no usa `include`.
- Versión mínima `n8n >= 1.64`, con los `typeVersion` de la Tarea 2 y la evidencia `n8n-nodes-base@1.64.0` en cada fila.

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

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 3 'bash -c "grep -q post.published n8n/README.md && grep -q ghost.org/docs/webhooks n8n/README.md && grep -qi ObjectId n8n/README.md && ! grep -q api/admin n8n/workflows/post-publicado.json && grep -qF \"maxRequests: 10\" n8n/README.md && grep -qF \"como máximo 500 posts\" n8n/README.md && grep -qi \"no documenta\" n8n/README.md && grep -q remitente n8n/README.md && grep -q retraso_min n8n/README.md && grep -qi retroactivo n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 3 'grep -qE "^\|[^|]*/ghost/api/content/posts/[^|]*\|[^|]*https://ghost\.org/docs/content-api" n8n/README.md'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 3 'grep -qF "todos caen en la ventana indicada en el asunto" n8n/README.md'
```

## Cierre local (verificación final; sin número de tarea: la regla 4 de `comprobar-entrega.sh` exigiría un verde con `tarea=4` y aquí todo se registra como `final`)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 final 'bash -c "! git log 730e23a..HEAD --format=%B -- n8n .github | grep -iE \"^(co-authored-by|generated with)|noreply@anthropic\" && ! git log 730e23a..HEAD --format=%an%n%ae -- n8n .github | grep -iE \"claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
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

r5: la plantilla corregida (test nuevo, con 36 mutaciones que fallan y un ejemplo conforme que pasa:
`~/ai-worktrees/_carriles/n8n/probar-plantilla-r5.py`) se critica una vez con Copilot cuenta 3 sobre un kit
representativo; cada kit regenerado se critica a la medida antes de construir.

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `ghost-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

Ronda r5.1 a la medida (10-dic, Opus vía `sellar`, carril c17): 9 objeciones, todas incorporadas: paso de checkout
reordenado y punto exacto de inserción en `ci.yml`; `clase: estado` sin deduplicación (ObjectId); cadena exacta del
workflow; ventana alineada `[inicio, fin)` con filtro NQL en `queryParameters`; Content API (`ghostContentApi`, fuente
verificada en `n8n-nodes-base@1.64.0`) en vez de Admin API; `fields` sin `include`; paginación por
`meta.pagination.next` con tope 10; webhook HMAC en «Descartados»; evidencia del diagnóstico precisada.
Ronda 2 (10-dic, Opus): 5 objeciones, todas incorporadas: verificación de `queryParameters`, credencial
`ghostContentApi` y ausencia de `include`; `Aggregate` y `text` del correo literales; nodo «Ventana» que calcula la
ventana una vez con formato fijo; sin `status` en `fields`; `typeVersion` fijados contra `n8n-nodes-base@1.64.0`.

Ronda 3 (10-dic, Opus): 5 objeciones, todas incorporadas en la ronda 4: `emailFormat: text` y `appendAttribution:
false` verificados; `sendQuery`/`specifyQuery` y prefijo `=` del `filter` verificados; `retraso_min` en la ventana y
casos no cubiertos en el README; estructuras literales de `Schedule Trigger`, `Filter`, `IF` y `Aggregate`; tope de
500 posts declarado y comprobado. Además, el chequeo de atribución del cierre se acota a líneas de atribución.

Ronda 4 (10-dic, Opus): 9 objeciones, incorporadas para la ronda 5: paginación literal; comprobación literal de toda
la cadena, cron, `Config`, `Ventana`, HTTP, `Split Out`, `Filter`, `Aggregate`, `IF` y correo
(`comprobar-post-publicado.py`, probada contra un ejemplo conforme); `fecha_inicio` literal y `$now` solo en
`Ventana`; `url`/`toEmail`/`fromEmail` con `=`; `\\n` en el JSON; «Descartados» sin afirmar lo que la doc no dice;
`remitente` en `Config`; greps del README con frases literales.

## Datos de cliente: no

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1-3 en el carril c17, 4 y 5 en esta tanda). La ronda 5 dejó dos objeciones menores, las
dos corregidas aquí sin otra ronda (`ARQ_CRITICA_PLAN=0`, decisión de César del 10-dic):

1. La tabla de endpoints podía pasar sin la doc oficial de Ghost: fila literal con
   `https://ghost.org/docs/content-api/#posts` (responde 200, medido por el arquitecto) y un grep en las Tareas 2 y 3.
   Menor: documentación.
2. La descripción de `kit.json` prometía el `published_at` de cada post: el literal ahora dice que va la ventana en el
   asunto, y el README lo declara con una frase comprobada por grep. Menor: texto.

Además, el arquitecto agregó lo que la compuerta exige y el plan no traía: un verde en la Tarea 1 (regla 4 de
`comprobar-entrega.sh`) y los dos escáneres en el cierre (regla 5). Salida 1 de un escáner = hallazgo alto: si está en
un archivo de este plan, corregirlo y volver a correr; si no, `bloqueo.md` y parar.

Ninguna objeción queda abierta ni es de seguridad.

PLAN_LISTO
