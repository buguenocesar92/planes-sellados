# Plan — workflows n8n del kit hefesto-inventario-homebox-supabase (`n8n-homebox-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: subagente `implementador-tdd` (Sonnet). Revisor: Claude (`ARQUITECTO_CADENA=claude`). Crítico del plan: Opus vía `sellar` (`ARQ_CRITICOS=opus`, César 10-dic: «solo Claude Opus + modelos baratos»).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `6eadc14`.

## Diagnóstico

- Kit: `hefesto-inventario-homebox-supabase`. App: Homebox 0.26.2-rootless + Postgres (`compose.yaml:32`, imagen fijada por digest).
- **API de la versión fijada, confirmada hoy en el código fuente del tag `v0.26.2`** (commit `e01dd737`, `gh api repos/sysadminsmedia/homebox/contents/...?ref=v0.26.2`).
  El sitio de docs del repo (`docs/`) es Astro sin referencia de API, así que la fuente oficial es el código del tag:
  - **Autenticación:** claves de API estáticas por usuario (`POST /api/v1/users/self/api-keys`,
    https://github.com/sysadminsmedia/homebox/blob/v0.26.2/backend/app/api/routes.go#L118-L121). Se aceptan **solo** en la
    cabecera `Authorization`, con o sin prefijo `Bearer ` (`middleware.go#L227-L254`: «API keys are only accepted via the
    Authorization header — never via cookies or query params»). Una clave da **el mismo acceso que su usuario** (rol `user`
    sintetizado, `middleware.go#L79-L86`): **no hay clave de solo lectura**; puede escribir y borrar en el grupo.
    → credencial n8n `homebox-api` de tipo **Header Auth** (`httpHeaderAuth`): nombre `Authorization`, valor `Bearer <clave>`.
    No hace falta nodo `Login …`.
  - **Ya no existe `/api/v1/items`**: en 0.26 los ítems son «entidades». Listado: `GET /api/v1/entities`
    (`routes.go#L173`), parámetros `page` y `pageSize`; sin ellos devuelve **todo** (`queryIntOrNegativeOne`,
    `handlers/v1/query_params.go#L18-L24`). Por defecto solo ítems (no ubicaciones) y sin archivados
    (`v1_ctrl_entities.go#L51-L57`). Respuesta `EntityListResult {page, pageSize, total, items[], totalPrice}`
    (`repo/pagination.go`).
  - **El listado NO trae la garantía:** `EntitySummary` (`repo/repo_entities.go#L153-L180`, mapeo `#L228-L280`) no
    tiene `warrantyExpires` ni `lifetimeWarranty`; solo `EntityOut` (`#L182-L219`), que devuelve
    `GET /api/v1/entities/{id}` (`routes.go#L181`). Hay que pedir el detalle por ítem.
  - Fechas `types.Date`: `""` cuando es cero, si no `YYYY-MM-DD` (`backend/internal/data/types/date.go#L60-L69`).
  - Panel: la ficha de un ítem es `/item/<id>`
    (https://github.com/sysadminsmedia/homebox/tree/v0.26.2/frontend/pages/item/%5Bid%5D, `index.vue`).
  - `items` nunca es `null`: el listado se arma con `lo.Map`, que devuelve un slice creado aunque no haya filas
    (`repo/map_helpers.go#L29-L38`, `repo_entities.go#L725`); igual la parada usa `($response.body.items ?? []).length`.
  - Orden de la paginación: `orderBy` acepta `createdAt` (desc), `updatedAt` (desc), `assetId` (asc) y por defecto
    `name` (asc, **no único**) (`repo_entities.go#L695-L704`, parámetro `orderBy` en `v1_ctrl_entities.go#L87`). Se usa
    `orderBy=createdAt`: dos ítems creados en el mismo instante podrían repartirse distinto entre páginas; riesgo
    residual escrito en el README (no hay desempate por id en 0.26.2).
  - El correo cierra con «(revisadas N de TOTAL)» (`total` del listado): si el inventario supera `max_entidades`, el
    resumen parcial queda visible en el propio correo.
- El kit no trae carpeta `n8n/`. CI actual: no hay CI: crea `.github/workflows/n8n.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

- Medido hoy (10-dic, `git -C ~/ai-worktrees/n8n-homebox log --oneline -2`): HEAD `d663d16 docs(plan): workflows n8n del kit`
  sobre `6eadc14` (merge PR #1). `ls n8n .github` → ninguno existe: el kit **no está construido**, se parte de cero.
  Imagen fijada: `compose.yaml:32` `ghcr.io/sysadminsmedia/homebox:0.26.2-rootless@sha256:a41a…`. Node local v22.23.4.
  El remoto `hefesto` solo tiene `main` y `coolify` (sin `develop`).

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
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `homebox-api` y sin auth en la query, y
  el README fija `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE` ≤ 168 h. Rondas de la crítica de la plantilla (Copilot 3),
  todas ya incorporadas en el test literal de la Tarea 1 (manda el test). Ronda 5: lista blanca de tipos de nodo (nada guarda estado fuera de `Remove Duplicates`), `Config` solo con
  literales y justo después del disparador, `fromEmail` fijo, sin `if:`/`continue-on-error` en los pasos de CI, y cada
  ruta de `HTTP Request` con su fila y su URL oficial en el README.
  Ronda 4: `saveDataErrorExecution: none` por defecto, `toEmail` exacto, el correo de `nuevo` solo se alcanza pasando
  por la deduplicación, y la Tarea 2 entrega todo lo que el test exige del README. Ronda 2:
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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `homebox-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `homebox-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `homebox-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-inventario-homebox-supabase",
  "app": "Homebox 0.26.2-rootless + Postgres",
  "credenciales": [
    "homebox-api",
    "homebox-smtp"
  ],
  "workflows": [
    {
      "archivo": "garantia-por-vencer.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario -> resumen por correo con ids, enlaces y fecha de vencimiento de garantías"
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
    assert.equal(w.settings?.timezone, 'America/Santiago', 'settings.timezone fija la hora del resumen');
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
      assert.match(String(n.parameters?.url ?? ''), /^=\{\{\s*\$\(['"]Config['"]\)\.(first\(\)|item)\.json\.[a-z_]+\s*\}\}\//,
        `${n.name}: la URL parte de Config (host fijo, nunca un host que entregue la API)`);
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
  assert.match(readme, /homebox-api[^\n]*escritura/i, 'README: la clave homebox-api da escritura (no hay solo lectura)');
  const filas = readme.split('\n').filter((l) => l.trim().startsWith('|'));
  for (const f of archivos) {
    for (const n of leer(f).nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      const ruta = String(n.parameters?.url ?? '')
        .replace(/^=\{\{[^}]*\}\}/, '')
        .replace(/\{\{[^}]*\}\}/g, '{id}')
        .split('?')[0]
        .replace(/\/$/, '');
      assert.ok(ruta, `${n.name}: URL sin ruta`);
      const fila = filas.find((l) => l.split('|')[1]?.trim() === ruta && /https:\/\/(?!docs\.n8n\.io)/.test(l));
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
// Lógica propia del kit Homebox 0.26.2 (fijada por el arquitecto; ver Diagnóstico del plan).
test('garantia-por-vencer.json: cadena, filtro, tope, lotes, paginación y correo exactos', () => {
  const w = leer('garantia-por-vencer.json');
  const por = (nombre) => w.nodes.find((n) => n.name === nombre);
  const cadena = [['Cada día', 'scheduleTrigger', 1.2], ['Config', 'set', 3.4], ['Listar entidades', 'httpRequest', 4.2],
    ['Separar items', 'splitOut', 1], ['Tope', 'limit', 1], ['Detalle entidad', 'httpRequest', 4.2],
    ['Garantía por vencer', 'filter', 2], ['Minimizar', 'set', 3.4], ['Juntar', 'aggregate', 1], ['Correo', 'emailSend', 2.1]];
  assert.equal(w.nodes.filter((n) => n.type !== 'n8n-nodes-base.stickyNote').length, cadena.length, 'nodos de más o de menos');
  cadena.forEach(([nombre, tipo, version], i) => {
    const n = por(nombre);
    assert.ok(n, `falta el nodo ${nombre}`);
    assert.equal(n.type, `n8n-nodes-base.${tipo}`, `${nombre}: tipo`);
    assert.equal(n.typeVersion, version, `${nombre}: typeVersion`);
    if (i + 1 < cadena.length) assert.deepEqual(w.connections[nombre]?.main, [[{ node: cadena[i + 1][0], type: 'main', index: 0 }]], `${nombre} -> ${cadena[i + 1][0]}`);
    else assert.equal(w.connections[nombre], undefined, 'Correo es el final');
  });
  assert.equal(w.settings.timezone, 'America/Santiago');
  assert.deepEqual(por('Cada día').parameters.rule, { interval: [{ field: 'days', triggerAtHour: 8 }] });
  for (const s of ['Config', 'Minimizar']) {
    assert.equal(por(s).parameters.mode, 'manual', `${s}: mode manual`);
    assert.equal(por(s).parameters.includeOtherFields, false, `${s}: includeOtherFields false`);
  }
  const cfg = Object.fromEntries(por('Config').parameters.assignments.assignments.map((a) => [a.name, a.value]));
  assert.deepEqual(Object.keys(cfg).sort(), ['aviso_para', 'base_url', 'dias_aviso', 'max_entidades', 'page_size', 'panel_url', 'remitente']);
  assert.equal(cfg.dias_aviso, 30); assert.equal(cfg.max_entidades, 1000); assert.equal(cfg.page_size, 100);
  const C = "$('Config').first().json.";
  const listar = por('Listar entidades').parameters;
  assert.equal(listar.url, `={{ ${C}base_url }}/api/v1/entities`);
  assert.deepEqual(listar.queryParameters.parameters, [{ name: 'pageSize', value: `={{ ${C}page_size }}` }, { name: 'orderBy', value: 'createdAt' }]);
  assert.deepEqual(Object.keys(listar).sort(), ['authentication', 'genericAuthType', 'method', 'options', 'queryParameters', 'sendQuery', 'url']);
  assert.deepEqual(Object.keys(listar.options), ['pagination']);
  assert.deepEqual(listar.options.pagination.pagination, {
    paginationMode: 'updateAParameterInEachRequest',
    parameters: { parameters: [{ type: 'qs', name: 'page', value: '={{ $pageCount + 1 }}' }] },
    paginationCompleteWhen: 'other', completeExpression: '={{ ($response.body.items ?? []).length === 0 }}',
    limitPagesFetched: true, maxRequests: 11,
  });
  for (const h of ['Listar entidades', 'Detalle entidad']) {
    assert.equal(por(h).parameters.genericAuthType, 'httpHeaderAuth', `${h}: Header Auth`);
    assert.deepEqual(por(h).credentials, { httpHeaderAuth: { name: 'homebox-api' } }, `${h}: credencial`);
  }
  assert.equal(por('Separar items').parameters.fieldToSplitOut, 'items');
  assert.equal(por('Tope').parameters.maxItems, `={{ ${C}max_entidades }}`);
  const detalle = por('Detalle entidad').parameters;
  assert.equal(detalle.url, `={{ ${C}base_url }}/api/v1/entities/{{ encodeURIComponent($json.id) }}`);
  assert.deepEqual(detalle.options.batching, { batch: { batchSize: 10, batchInterval: 1000 } });
  assert.deepEqual(Object.keys(detalle).sort(), ['authentication', 'genericAuthType', 'method', 'options', 'url']);
  assert.deepEqual(Object.keys(detalle.options), ['batching']);
  assert.deepEqual(Object.keys(por('Tope').parameters), ['maxItems']);
  assert.deepEqual(Object.keys(por('Separar items').parameters), ['fieldToSplitOut']);
  assert.deepEqual(Object.keys(por('Garantía por vencer').parameters).sort(), ['conditions', 'options']);
  assert.deepEqual(Object.keys(por('Minimizar').parameters).sort(), ['assignments', 'includeOtherFields', 'mode']);
  assert.deepEqual(Object.keys(por('Juntar').parameters).sort(), ['aggregate', 'fieldsToAggregate']);
  for (const s of ['Config', 'Minimizar']) for (const a of por(s).parameters.assignments.assignments) assert.equal(typeof a.id, 'string', `${s}.${a.name}: sin id`);
  const cond = por('Garantía por vencer').parameters.conditions.conditions;
  assert.equal(cond.length, 1);
  assert.equal(cond[0].leftValue, "={{ $json.lifetimeWarranty !== true && /^\\d{4}-\\d{2}-\\d{2}$/.test($json.warrantyExpires ?? '') && $json.warrantyExpires >= $today.toISODate() && $json.warrantyExpires <= $today.plus({ days: $('Config').first().json.dias_aviso }).toISODate() }}");
  assert.deepEqual(cond[0].operator, { type: 'boolean', operation: 'true', singleValue: true });
  assert.deepEqual(por('Minimizar').parameters.assignments.assignments.map((a) => [a.name, a.value]),
    [['id', '={{ $json.id }}'], ['expires_at', '={{ $json.warrantyExpires }}']]);
  assert.equal(por('Juntar').parameters.aggregate, 'aggregateIndividualFields');
  assert.deepEqual(por('Juntar').parameters.fieldsToAggregate.fieldToAggregate.map((f) => [f.fieldToAggregate, f.renameField, f.outputFieldName]),
    [['id', true, 'ids'], ['expires_at', true, 'fechas']]);
  const correo = por('Correo');
  assert.deepEqual(correo.credentials, { smtp: { name: 'homebox-smtp' } });
  assert.equal(correo.parameters.emailFormat, 'text');
  assert.deepEqual(Object.keys(correo.parameters).sort(), ['emailFormat', 'fromEmail', 'options', 'subject', 'text', 'toEmail']);
  assert.deepEqual(correo.parameters.options, {});
  assert.equal(correo.parameters.subject, `=Homebox: {{ $json.ids.length }} garantías vencen en {{ ${C}dias_aviso }} días`);
  assert.equal(correo.parameters.text, `={{ $json.ids.map((id, i) => ${C}panel_url + '/item/' + id + ' (vence ' + $json.fechas[i] + ')').join('\\n') + '\\n(revisadas ' + Math.min($('Listar entidades').first().json.total, ${C}max_entidades) + ' de ' + $('Listar entidades').first().json.total + ')' }}`);
});
```

Verificación (rojo esperado: `ENOENT … n8n/workflows` al cargar el test, porque `readdirSync(dirWf)` está a nivel de
módulo. **No** crear el directorio ni tocar el test en esta tarea):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

Commit de la Tarea 1 (en rojo, es lo esperado):
`git -C ~/ai-worktrees/n8n-homebox add -- n8n/kit.json n8n/test/workflows.test.mjs` y
`git -C ~/ai-worktrees/n8n-homebox -c core.fsmonitor=false commit --only -m "Contrato de los workflows n8n del kit (test en rojo)" -- n8n/kit.json n8n/test/workflows.test.mjs`.

Commit de la Tarea 2 (verde): `git add` y `commit --only` de `n8n/workflows/garantia-por-vencer.json`, `n8n/README.md` y
`.github/workflows/n8n.yml` con el mensaje «Workflow de garantías por vencer de Homebox y su CI».
Commit de la Tarea 3: `commit --only -- n8n/README.md` con «README de los workflows n8n: credenciales, riesgos y retención».

## Tarea 2 — Workflows y CI

- `n8n/workflows/garantia-por-vencer.json` (aviso, `clase: estado`, resumen diario sin deduplicar). Crear **literal**
  (lo fija el arquitecto; el último test de la Tarea 1 lo compara campo a campo). `typeVersion` y forma de parámetros
  confirmadas en el paquete publicado `n8n-nodes-base@1.64.0` (https://www.npmjs.com/package/n8n-nodes-base/v/1.64.0,
  `dist/nodes/*`: Set `[3..3.4]`, Filter `[2, 2.1, 2.2]`, HTTP Request `[3, 4, 4.1, 4.2]` con
  `options.pagination.pagination` y `options.batching.batch`, Split Out 1, Limit 1, Aggregate 1
  (`aggregateIndividualFields`), Send Email `[2, 2.1]`, Schedule Trigger `[1, 1.1, 1.2]`). Ojo al escapar: en el JSON
  la regex del Filter va como `\\d` y el salto del correo como `\\n` (tal como está abajo).

```json
{
 "name": "garantia-por-vencer — Homebox",
 "nodes": [
  {
   "name": "Cada día",
   "type": "n8n-nodes-base.scheduleTrigger",
   "typeVersion": 1.2,
   "position": [
    220,
    300
   ],
   "parameters": {
    "rule": {
     "interval": [
      {
       "field": "days",
       "triggerAtHour": 8
      }
     ]
    }
   },
   "id": "hb-01"
  },
  {
   "name": "Config",
   "type": "n8n-nodes-base.set",
   "typeVersion": 3.4,
   "position": [
    440,
    300
   ],
   "parameters": {
    "mode": "manual",
    "includeOtherFields": false,
    "assignments": {
     "assignments": [
      {
       "name": "base_url",
       "value": "https://REEMPLAZAR.homebox.example",
       "type": "string",
       "id": "cfg-base_url"
      },
      {
       "name": "panel_url",
       "value": "https://REEMPLAZAR.homebox.example",
       "type": "string",
       "id": "cfg-panel_url"
      },
      {
       "name": "aviso_para",
       "value": "REEMPLAZAR@example.cl",
       "type": "string",
       "id": "cfg-aviso_para"
      },
      {
       "name": "remitente",
       "value": "REEMPLAZAR@example.cl",
       "type": "string",
       "id": "cfg-remitente"
      },
      {
       "name": "dias_aviso",
       "value": 30,
       "type": "number",
       "id": "cfg-dias_aviso"
      },
      {
       "name": "max_entidades",
       "value": 1000,
       "type": "number",
       "id": "cfg-max_entidades"
      },
      {
       "name": "page_size",
       "value": 100,
       "type": "number",
       "id": "cfg-page_size"
      }
     ]
    }
   },
   "id": "hb-02"
  },
  {
   "name": "Listar entidades",
   "type": "n8n-nodes-base.httpRequest",
   "typeVersion": 4.2,
   "position": [
    660,
    300
   ],
   "parameters": {
    "method": "GET",
    "url": "={{ $('Config').first().json.base_url }}/api/v1/entities",
    "authentication": "genericCredentialType",
    "genericAuthType": "httpHeaderAuth",
    "sendQuery": true,
    "queryParameters": {
     "parameters": [
      {
       "name": "pageSize",
       "value": "={{ $('Config').first().json.page_size }}"
      },
      {
       "name": "orderBy",
       "value": "createdAt"
      }
     ]
    },
    "options": {
     "pagination": {
      "pagination": {
       "parameters": {
        "parameters": [
         {
          "type": "qs",
          "name": "page",
          "value": "={{ $pageCount + 1 }}"
         }
        ]
       },
       "paginationMode": "updateAParameterInEachRequest",
       "paginationCompleteWhen": "other",
       "completeExpression": "={{ ($response.body.items ?? []).length === 0 }}",
       "limitPagesFetched": true,
       "maxRequests": 11
      }
     }
    }
   },
   "credentials": {
    "httpHeaderAuth": {
     "name": "homebox-api"
    }
   },
   "id": "hb-03"
  },
  {
   "name": "Separar items",
   "type": "n8n-nodes-base.splitOut",
   "typeVersion": 1,
   "position": [
    880,
    300
   ],
   "parameters": {
    "fieldToSplitOut": "items"
   },
   "id": "hb-04"
  },
  {
   "name": "Tope",
   "type": "n8n-nodes-base.limit",
   "typeVersion": 1,
   "position": [
    1100,
    300
   ],
   "parameters": {
    "maxItems": "={{ $('Config').first().json.max_entidades }}"
   },
   "id": "hb-05"
  },
  {
   "name": "Detalle entidad",
   "type": "n8n-nodes-base.httpRequest",
   "typeVersion": 4.2,
   "position": [
    1320,
    300
   ],
   "parameters": {
    "method": "GET",
    "url": "={{ $('Config').first().json.base_url }}/api/v1/entities/{{ encodeURIComponent($json.id) }}",
    "authentication": "genericCredentialType",
    "genericAuthType": "httpHeaderAuth",
    "options": {
     "batching": {
      "batch": {
       "batchSize": 10,
       "batchInterval": 1000
      }
     }
    }
   },
   "credentials": {
    "httpHeaderAuth": {
     "name": "homebox-api"
    }
   },
   "id": "hb-06"
  },
  {
   "name": "Garantía por vencer",
   "type": "n8n-nodes-base.filter",
   "typeVersion": 2,
   "position": [
    1540,
    300
   ],
   "parameters": {
    "conditions": {
     "options": {
      "caseSensitive": true,
      "leftValue": "",
      "typeValidation": "strict"
     },
     "combinator": "and",
     "conditions": [
      {
       "id": "garantia",
       "leftValue": "={{ $json.lifetimeWarranty !== true && /^\\d{4}-\\d{2}-\\d{2}$/.test($json.warrantyExpires ?? '') && $json.warrantyExpires >= $today.toISODate() && $json.warrantyExpires <= $today.plus({ days: $('Config').first().json.dias_aviso }).toISODate() }}",
       "rightValue": "",
       "operator": {
        "type": "boolean",
        "operation": "true",
        "singleValue": true
       }
      }
     ]
    },
    "options": {}
   },
   "id": "hb-07"
  },
  {
   "name": "Minimizar",
   "type": "n8n-nodes-base.set",
   "typeVersion": 3.4,
   "position": [
    1760,
    300
   ],
   "parameters": {
    "mode": "manual",
    "includeOtherFields": false,
    "assignments": {
     "assignments": [
      {
       "name": "id",
       "value": "={{ $json.id }}",
       "type": "string",
       "id": "min-id"
      },
      {
       "name": "expires_at",
       "value": "={{ $json.warrantyExpires }}",
       "type": "string",
       "id": "min-expires_at"
      }
     ]
    }
   },
   "id": "hb-08"
  },
  {
   "name": "Juntar",
   "type": "n8n-nodes-base.aggregate",
   "typeVersion": 1,
   "position": [
    1980,
    300
   ],
   "parameters": {
    "aggregate": "aggregateIndividualFields",
    "fieldsToAggregate": {
     "fieldToAggregate": [
      {
       "fieldToAggregate": "id",
       "renameField": true,
       "outputFieldName": "ids"
      },
      {
       "fieldToAggregate": "expires_at",
       "renameField": true,
       "outputFieldName": "fechas"
      }
     ]
    }
   },
   "id": "hb-09"
  },
  {
   "name": "Correo",
   "type": "n8n-nodes-base.emailSend",
   "typeVersion": 2.1,
   "position": [
    2200,
    300
   ],
   "parameters": {
    "fromEmail": "={{ $('Config').first().json.remitente }}",
    "toEmail": "={{ $('Config').first().json.aviso_para }}",
    "emailFormat": "text",
    "options": {},
    "subject": "=Homebox: {{ $json.ids.length }} garantías vencen en {{ $('Config').first().json.dias_aviso }} días",
    "text": "={{ $json.ids.map((id, i) => $('Config').first().json.panel_url + '/item/' + id + ' (vence ' + $json.fechas[i] + ')').join('\\n') + '\\n(revisadas ' + Math.min($('Listar entidades').first().json.total, $('Config').first().json.max_entidades) + ' de ' + $('Listar entidades').first().json.total + ')' }}"
   },
   "credentials": {
    "smtp": {
     "name": "homebox-smtp"
    }
   },
   "id": "hb-10"
  }
 ],
 "connections": {
  "Cada día": {
   "main": [
    [
     {
      "node": "Config",
      "type": "main",
      "index": 0
     }
    ]
   ]
  },
  "Config": {
   "main": [
    [
     {
      "node": "Listar entidades",
      "type": "main",
      "index": 0
     }
    ]
   ]
  },
  "Listar entidades": {
   "main": [
    [
     {
      "node": "Separar items",
      "type": "main",
      "index": 0
     }
    ]
   ]
  },
  "Separar items": {
   "main": [
    [
     {
      "node": "Tope",
      "type": "main",
      "index": 0
     }
    ]
   ]
  },
  "Tope": {
   "main": [
    [
     {
      "node": "Detalle entidad",
      "type": "main",
      "index": 0
     }
    ]
   ]
  },
  "Detalle entidad": {
   "main": [
    [
     {
      "node": "Garantía por vencer",
      "type": "main",
      "index": 0
     }
    ]
   ]
  },
  "Garantía por vencer": {
   "main": [
    [
     {
      "node": "Minimizar",
      "type": "main",
      "index": 0
     }
    ]
   ]
  },
  "Minimizar": {
   "main": [
    [
     {
      "node": "Juntar",
      "type": "main",
      "index": 0
     }
    ]
   ]
  },
  "Juntar": {
   "main": [
    [
     {
      "node": "Correo",
      "type": "main",
      "index": 0
     }
    ]
   ]
  }
 },
 "active": false,
 "settings": {
  "saveDataSuccessExecution": "none",
  "saveDataErrorExecution": "none",
  "saveManualExecutions": false,
  "executionOrder": "v1",
  "timezone": "America/Santiago"
 }
}
```

  Notas de la cadena: `Listar entidades` pagina con `page = $pageCount + 1` porque `page` empieza en 1
  (`calculateOffset`: `offset = (page - 1) * pageSize`, https://github.com/sysadminsmedia/homebox/blob/v0.26.2/backend/internal/data/repo/pagination.go)
  y para con la primera página vacía; `maxRequests: 11` = `ceil(max_entidades / page_size) + 1`. `Detalle entidad`
  pide `GET /api/v1/entities/{id}` (el listado no trae la garantía; `orderBy=createdAt` ver Diagnóstico) con `encodeURIComponent` sobre el id que entrega la
  API (evita que `/` o `?` del id cambien la ruta; un id `.`/`..` no se neutraliza, pero Homebox usa UUID, el host está fijo en `Config`, el método es GET y la API es del propio cliente) y en lotes de 10 por segundo. El `Filter` compara fechas como texto `YYYY-MM-DD` contra `$today.toISODate()` (días calendario de la zona del
  workflow, `America/Santiago`: `DateTime.fromISO` usaría la zona de la instancia, `GENERIC_TIMEZONE`, y con la instancia en
  UTC una garantía que vence hoy quedaría fuera). El `Filter` excluye garantía de por
  vida, fecha vacía (`""` = sin garantía) y garantías ya vencidas. `Minimizar` deja solo `id` y `expires_at`.
  Si el `Filter` no deja ítems, la ejecución termina sin correo (n8n no ejecuta nodos sin entrada): el README lo dice.
  Costo: hasta 11 + N llamadas (N ≤ `max_entidades`); si el inventario supera el tope, el resumen es **parcial y el
  correo lo deja visible con «(revisadas N de TOTAL)»**: el README lo dice y explica cómo subir `max_entidades` (y `maxRequests` a
  `ceil(max_entidades/page_size)+1`).

Tras importar, el cliente asigna `settings.errorWorkflow` a su workflow de errores: un error HTTP o de correo
termina la ejecución con error (no se traga) y ese workflow lo avisa. El README lo dice.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con cada `{{…}}` de la ruta reemplazado por `{id}`). Las dos
filas son **literales**:
`| /api/v1/entities | https://github.com/sysadminsmedia/homebox/blob/v0.26.2/backend/app/api/routes.go#L173 | 0.26.2, pagina (page desde 1, pageSize) |`
`| /api/v1/entities/{id} | https://github.com/sysadminsmedia/homebox/blob/v0.26.2/backend/app/api/routes.go#L181 | 0.26.2, sin paginación |`, `n8n >= 1.64` con su
evidencia `n8n-nodes-base@1.64.0` (valores fijados por el arquitecto: todos los `typeVersion` usados existen en ese
paquete; copiarlos tal cual), el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use), y esta línea literal (el test exige `homebox-api` y «escritura» en la misma línea):
`- `homebox-api`: Header Auth `Authorization: Bearer <clave>`; la clave da escritura (no existe solo lectura en 0.26.2), usar un usuario dedicado.`
La Tarea 3 completa la prosa del README.

CI: el repo no tiene `.github/`. Crear `.github/workflows/n8n.yml` **literal**:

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
  workflows:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: node --test n8n/test/workflows.test.mjs
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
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
  aceptada: el paquete publicado `n8n-nodes-base@X.Y.0` declara la `typeVersion`), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).
  Específico de Homebox 0.26.2 (comprobado por los greps de abajo): la clave se crea en el perfil del usuario
  (`/api/v1/users/self/api-keys`), da **escritura** con el mismo acceso que su usuario (no existe solo lectura): usar un
  usuario dedicado, guardarla solo en la credencial `homebox-api` (Header Auth `Authorization: Bearer …`), rotarla y
  revocarla si se filtra; el endpoint usado es `/api/v1/entities` y `/api/v1/entities/{id}` (no `/items`, que no existe
  en 0.26); el tope `max_entidades` y el costo de N llamadas; sin correo cuando no hay garantías por vencer; la zona
  horaria `America/Santiago` del workflow. Además, literal: «la ventana se calcula en días calendario de
  `America/Santiago`, sin importar `GENERIC_TIMEZONE`», «si `total` > `max_entidades`, quedan fuera los ítems
  **más antiguos** (orden `createdAt` descendente); subir `max_entidades` y `maxRequests` hasta que "revisadas" =
  TOTAL» y «un ítem borrado entre el listado y el detalle hace fallar la ejecución del día (la avisa el
  `errorWorkflow`); la siguiente corrida lo resuelve».

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q \"Save failed production executions\" n8n/README.md && grep -q errorWorkflow n8n/README.md && grep -q aviso_para n8n/README.md && grep -q REEMPLAZAR n8n/README.md && grep -q max_entidades n8n/README.md && grep -q \"api-keys\" n8n/README.md && grep -qi rotaci n8n/README.md && grep -qi antiguos n8n/README.md && grep -q \"entre el listado y el detalle\" n8n/README.md && grep -q \"sin importar .GENERIC_TIMEZONE.\" n8n/README.md"'
```

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 final 'bash -c "! git log 6eadc14..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 final 'bash -c "for d in n8n .github; do red-team-fuzzer \$d || exit 1; done"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-homebox-r5 final 'bash -c "for d in n8n .github; do o=\$(universal-pattern-detector --with-semgrep \$d 2>&1); printf \"%s\n\" \"\$o\"; printf \"%s\n\" \"\$o\" | grep -q \"Hallazgos: 0 ALTO\" || exit 1; done"'
```

Los dos escáneres son estáticos: salida 1 = hallazgo alto en lo que agregó este plan (`n8n/`, `.github/`) → corregirlo
en el archivo indicado, commit aparte y repetir el comando. Un hallazgo en archivos fuera de `n8n/` y `.github/`
(preexistente del kit) no se corrige ni detiene el cierre: los escáneres corren solo sobre `n8n` y `.github`; si
aparece algo de fuera, se anota en el informe. `universal-pattern-detector` sale 0 aunque encuentre algo: por eso se
exige «Hallazgos: 0 ALTO» en su salida (formato medido el 10-dic).
Si un test del plan resulta contradictorio con la doc oficial de la versión fijada, **parar y reportar** en `bloqueo.md`
(no cambiar el test literal).

## Crítica Opus ronda 4 (10-dic): resolución

Las 6 objeciones se aplicaron: (1) el correo sí advierte el resumen parcial; (2) README dice que quedan fuera los
ítems más antiguos, con grep; (3) línea literal de `homebox-api` con «escritura» en la Tarea 2; (4) rojo por
`ENOENT` aceptado y sin crear el directorio; (5) 404 en el detalle documentado, con grep; (6) escáneres acotados a
`n8n` y `.github`, con «Hallazgos: 0 ALTO» exigido al detector.

## Sellado forzado (César, 10-dic)

Ronda 5 de Opus (la última). Sus tres objeciones quedaron **aplicadas** (ninguna pendiente): (1) el `Filter` compara
fechas `YYYY-MM-DD` como texto contra `$today.toISODate()` (JSON y test, mismo literal), con frase y grep en el README;
(2) la nota de `encodeURIComponent` dice la verdad (no neutraliza `.`/`..`; riesgo bajo: UUID, host fijo, GET, API del
cliente); (3) el test de la tabla de endpoints compara la primera celda exacta, así la fila del listado no la satisface la
del detalle. Menores tras aplicarlas: no bloquean la construcción y ningún test queda imposible ni trivial.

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `homebox-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

r5.2 (10-dic, carril c11): se quita la marca «NO CONSTRUIR, falta crítica de Codex» del ESTADO: por decisión de César
(10-dic) la crítica la hace Opus vía `sellar` con `ARQ_CRITICOS=opus`, y la revisión del JSON construido la hace
Claude (`ARQUITECTO_CADENA=claude`), no Copilot. Si Opus objeta, se corrige este plan antes de sellar.
Crítica Opus ronda 1 (10-dic, 12 objeciones + 1 menor), resueltas: (1) auth confirmada en el código del tag v0.26.2:
claves de API en `Authorization` → Header Auth, sin Login; (2) Filter con 3 condiciones (sin de por vida, sin fecha
vacía, sin vencidas); (3) el listado no trae garantía → detalle por id con batching y `Limit`; (4) derivación de ruta
del test con `{id}`; (5) URL anclada a Config en el test (SSRF); (6) `Set` a `expires_at` y `Aggregate` a
`ids`/`fechas`; (7) descripción de `kit.json` sin nombre; (8) contrato de paginación escrito; (9) CI literal;
(10) `settings.timezone` en el test; (11) riesgo de escritura de la clave en test y README; (12) greps propios de la
Tarea 3; menor: rondas ordenadas. Además el endpoint pasa de `/items` (inexistente en 0.26) a `/entities`.
Crítica Opus ronda 2 (7 objeciones), resueltas: (1) `typeVersion` y forma de parámetros fijadas en el JSON literal de
la Tarea 2, confirmadas en `n8n-nodes-base@1.64.0`; `includeOtherFields: false` en vez de «Keep Only Set»;
(2) `n8n >= 1.64` y `n8n-nodes-base@1.64.0` fijados; (3) filas de endpoints literales con `{id}`; (4) test de lógica
del kit (cadena, Filter, tope, lotes, paginación, correo) al final del test literal, comprobado con 4 mutaciones que
fallan; (5) bloques `credentials` y cadenas escapadas dentro del JSON literal; (6) `encodeURIComponent($json.id)`;
(7) base de `page` citada y `maxRequests: 11`. El arquitecto comprobó que el JSON literal + un README mínimo pasan
los 16 tests (`node --test`, 16 pass / 0 fail) antes de sellar.
Crítica Opus ronda 3 (9 objeciones), resueltas en el plan: (1) `items` nunca `null` (citado) y parada con `?? []`;
(2) `orderBy=createdAt` con su cita y riesgo residual en el README; (3) línea «(revisadas N de TOTAL)» en el correo;
(4) y (5) claves exactas de los parámetros de los HTTP, `Correo`, `Minimizar`, `Juntar`, `Tope`, `Filter` y
`Separar items` en el test (mutaciones `allowUnauthorizedCerts` y `bccEmail` fallan); (6) ruta `/item/<id>` citada
con permalink; (7) párrafos genéricos de la plantilla quitados de la Tarea 2; (8) commits por tarea con rutas y
mensaje; (9) `id` en cada asignación de los Set. Comprobado de nuevo: JSON literal + README mínimo → 16 pass / 0 fail.

## Datos de cliente: no

PLAN_LISTO
