# Plan — workflows n8n del kit hefesto-monitor-uptime-kuma (`n8n-uptimekuma-r6`)

> 10-dic-2026. Arquitecto y crítico: Claude Opus. Constructor: subagente `implementador-tdd` (Sonnet). Revisor:
> `ARQUITECTO_CADENA=claude`. **Por qué no la cadena estándar:** decisión de César del 10-dic para los carriles de
> cierre de planes («solo Claude Opus + modelos baratos, máximos subagentes»), copiada textual en
> `.superpowers/minimax/n8n-uptimekuma-r6/decision-cesar-carril.md` (regla «Crítica y revisión SOLO con Claude»); además
> MiniMax está sin cuota (`claude-arquitecto.sh estado`: `minimax-cuenta-*: sin cuota`) y Copilot 2/3 sin cuota. Reemplaza a `n8n-uptimekuma-r5`, que
> nunca se selló (r5.1 quedó esperando una crítica de Codex/Copilot que no llegó: Copilot 3 cortó rc=1 el 9-dic). r5 y
> los slugs anteriores no se tocan. Tanda A de n8n (avisos; **sin cobros**). Rama `feature/n8n-workflows`.

## Diagnóstico

Medido hoy (10-dic) en `/home/cesar/ai-worktrees/n8n-uptimekuma`:

- `git status -sb` → `feature/n8n-workflows...origin/main [ahead 1]`; el único commit propio es `0343e1d docs(plan):
  workflows n8n del kit` (solo `.superpowers/minimax/n8n-uptimekuma/plan.md`). Base `ee932c8` = `origin/main`.
  **El repo no tiene rama `develop`** (`git branch -r`: `origin/main`, `origin/coolify`, `origin/plan/...`; rama por
  defecto `main` según `gh repo view`). Ninguna tarea construida: no existen `n8n/` ni `.github/` (`ls` → «No existe»).
- `compose.yaml:4` fija `louislam/uptime-kuma:2.5.6-slim@sha256:5db97d…` (r5 citaba `:8`, que hoy es `DATA_DIR`).
- `docs/MONITORES-Y-ALERTAS.md:14-17` (sección «Alertas»): las notificaciones se configuran en la interfaz nativa; el
  kit no envía nada solo. r5 citaba `:6-15`; el rango vigente de alertas es `:14-17`.
- **Webhook de Uptime Kuma 2.5.6, verificado en la fuente oficial de esa etiqueta**
  (`https://github.com/louislam/uptime-kuma/blob/2.5.6/server/notification-providers/webhook.js`, leído hoy con
  `gh api repos/louislam/uptime-kuma/contents/server/notification-providers/webhook.js?ref=2.5.6`):
  - método por defecto POST; con «Content Type» JSON el cuerpo es `{ heartbeat, monitor, msg }`;
  - `webhookAdditionalHeaders` (campo «Additional Headers», JSON) se mezcla en las cabeceras de la petición → **se
    puede mandar una cabecera propia**, así que el webhook de n8n usa `authentication: headerAuth` (regla 1 de
    «Webhooks entrantes»; no hace falta sondeo, y Uptime Kuma no tiene API REST general para sondear);
  - para UP/DOWN, `heartbeat` trae `status` (0 = DOWN, 1 = UP, 2 = PENDING, 3 = MAINTENANCE) y `time`; `monitor` trae
    `id` y `name` (`server/model/monitor.js`, `sendNotification`). Para la prueba del botón «Test» y los avisos de
    vencimiento de certificado/dominio, `heartbeat` y `monitor` llegan **`null`** y solo viene `msg` (texto libre que
    incluye el nombre y la URL del monitor).
  - `heartbeat.time` está en UTC; `server/model/monitor.js@2.5.6:1480-1484` agrega `heartbeat.timezone` y
    `heartbeat.localDateTime` (hora local del servidor, `compose.yaml:7` fija `TZ: America/Santiago`). El correo usa
    `localDateTime` y `timezone`.
- **Versiones de nodos verificadas en el paquete publicado `n8n-nodes-base@1.64.0`** (tgz en
  `~/ai-worktrees/_carriles/n8n/npm-1.64/n8n-nodes-base-1.64.0.tgz`, leído hoy con `tar -xzf … package/dist/nodes/<N>`):
  `Webhook` `version: [1, 1.1, 2]`, `Set` `defaultVersion: 3.4`, `If` `defaultVersion: 2.2`, `NoOp` `version: 1`,
  `EmailSend` `defaultVersion: 2.1` (`v2/send.operation.js:39-116`: `emailFormat` con `text`). Se fijan esas.
- **Contradicción de r5 que se corrige (pendientes-r6, «Comunes»: la descripción de `kit.json` no puede contradecir las
  reglas):** r5 describía el aviso como «correo con monitor, estado y hora» leyendo `monitor.name`. El test prohíbe
  `.name` en el correo y exige lista blanca de campos. r6: el correo lleva **id del monitor, estado y hora**; nunca
  `monitor.name`, `msg` ni la URL del monitor (pueden traer datos del cliente).
- **El test prohíbe leer `$json.body…` en el correo** (`body` está en la lista negra y no está en `CAMPO_PERMITIDO`).
  Por eso un nodo Set `Campos` aplana el cuerpo a `monitor_id`, `estado` y `fecha` antes del correo.
- Pendientes-r6 «Comunes (añadido)»: la Tarea 2 ya exige `HTTP Request`/credencial `-api` **solo cuando el workflow
  consulta la API** (r5.1). Este kit no consulta API: `kit.json` declara solo `uptimekuma-smtp` y `uptimekuma-webhook`.
- Formato de referencia (solo forma): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/` (existe; `00-flow-buzon.json`…).
- Herramientas presentes hoy: `node v22.23.4`, `/usr/local/bin/red-team-fuzzer`, `/usr/local/bin/universal-pattern-detector`.
- Rondas anteriores: r4 sellado sin construir y reemplazado por la regla final de deduplicación; r5 sin sellar. No hay
  `revision-*.md` con CAMBIOS que resolver: no hubo construcción.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son workflows declarativos de n8n (JSON) y un test de contrato; no hay código de aplicación donde aplicar un patrón.

## Reglas para el constructor

- Trabajas en `/home/cesar/ai-worktrees/n8n-uptimekuma`, rama `feature/n8n-workflows`. Antes de empezar:
  `git -C /home/cesar/ai-worktrees/n8n-uptimekuma status -sb` y `git … log --oneline -3`; si HEAD no es la rama o hay
  cambios ajenos, para y reporta.
- TDD: cada tarea con test empieza por su verificación `--rojo` (Tarea 1) y solo después el contenido; registra
  **todo** con `verificar.sh` (ruta completa); nunca `tee` ni ediciones a `verificacion.txt` (es de solo anexar).
- Un commit por tarea, con el mensaje literal que trae la tarea:
  `git -C /home/cesar/ai-worktrees/n8n-uptimekuma -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`
  (archivos nuevos: antes `git -C … add -- <rutas>`). Sin atribución a IA.
- Prohibido: Docker, `gh`, push, PR, merge, `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, subir `CARGA_MAX*`,
  `git reset --hard`, borrar ramas o worktrees, tocar archivos fuera de `n8n/` y `.github/workflows/n8n.yml`, editar
  el test literal de la Tarea 1 después de su commit.
- Si un test del plan es contradictorio con otro o con la fuente oficial, **para y reporta** (escribe `bloqueo.md`
  en `.superpowers/minimax/n8n-uptimekuma-r6/` con el motivo); no lo «arregles» cambiando el test.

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `uptimekuma-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `uptimekuma-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `uptimekuma-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.


## Tarea 1 — Contrato: `kit.json` y test

**Pasos**

1. Crear `n8n/kit.json` con este contenido literal (la descripción ya no menciona `monitor.name`: ver Diagnóstico):

```json
{
  "kit": "hefesto-monitor-uptime-kuma",
  "app": "Uptime Kuma 2.5.6",
  "credenciales": [
    "uptimekuma-smtp",
    "uptimekuma-webhook"
  ],
  "workflows": [
    {
      "archivo": "caida.json",
      "tipo": "aviso",
      "clase": "evento",
      "descripcion": "webhook con headerAuth que recibe la notificación de Uptime Kuma (heartbeat.status, heartbeat.time y monitor.id) -> correo con id del monitor, estado y hora"
    }
  ]
}
```

2. Crear `n8n/test/workflows.test.mjs` con el contenido literal de abajo (plantilla convergida de la tanda A; no se
   cambia ni una línea).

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

**Tests de aceptación** (todos en `n8n/test/workflows.test.mjs`; rojos hoy porque falta `n8n/workflows/`):

- «kit.json describe el kit y lista exactamente los workflows de la carpeta»: `kit.workflows` = `[caida.json]` y cada
  credencial declarada se usa.
- Por cada workflow: forma importable (`active: false`, `saveDataSuccessExecution`/`saveDataErrorExecution` =
  `none`, `saveManualExecutions: false`, `executionOrder: v1`, sin `pinData`/`staticData`/`meta.instanceId`);
  grafo conectado desde un único disparador y llega a `emailSend`; lista blanca de tipos; credenciales solo por
  nombre; errores no tragados; correos minimizados por lista blanca; sin secretos ni hosts literales; Remove
  Duplicates (no se usa: `clase: evento`); webhook con `headerAuth`/`basicAuth`; tabla de nodos en el README.
- README: `EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_MAX_AGE` ≤ 168, tabla `| endpoint…`, `n8n >= 1.64`,
  `n8n-nodes-base@1.64.0`, «Descartados», «Sustainable Use», cada credencial nombrada.
- CI: un solo workflow corre `node --test n8n/test/workflows.test.mjs` tras `actions/checkout` y
  `actions/setup-node@v4` con `node-version: '22'`.

**Verificación** (rojo esperado: `ENOENT` sobre `n8n/workflows`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

**Commit:** `test(n8n): contrato de los workflows del kit con la regla de minimización y deduplicación`
(rutas: `n8n/kit.json n8n/test/workflows.test.mjs`).

## Tarea 2 — Workflow `caida.json`, README mínimo y CI

**Pasos**

0. Rojo primero, antes de crear nada:
   ```bash
   bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 2 --rojo 'bash -c "echo 1b418dcaf260eb52df698bc5b79104892df0cc2a99484bc14e20a58587aed3ad  .superpowers/minimax/n8n-uptimekuma-r6/comprobar-caida.py | sha256sum -c --quiet && python3 .superpowers/minimax/n8n-uptimekuma-r6/comprobar-caida.py"'
   ```
1. Crear `n8n/workflows/caida.json` (export de n8n, `name` = `"caida — Uptime Kuma: monitor caído o recuperado"`,
   `active: false`, `settings` = `{"executionOrder":"v1","saveDataSuccessExecution":"none","saveDataErrorExecution":"none","saveManualExecutions":false}`,
   sin `pinData`, `staticData` ni `meta.instanceId`). Cadena exacta de nodos:
   1. `Webhook Uptime Kuma` — `n8n-nodes-base.webhook`, `httpMethod: POST`, `path: uptime-kuma-caida`,
      `authentication: headerAuth`, `credentials: {"httpHeaderAuth": {"name": "uptimekuma-webhook"}}`,
      `responseMode: onReceived`.
   2. `Config` — `n8n-nodes-base.set`, solo literales: `aviso_para = REEMPLAZAR@example.cl`,
      `remitente = REEMPLAZAR@example.cl`, `panel_url = https://REEMPLAZAR.example.cl`.
   3. `Es UP o DOWN` — `n8n-nodes-base.if`, `typeVersion: 2.2`, **una sola condición booleana** (no hace falta
      combinador). `parameters` exacto:
      ```json
      {"conditions": {"options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
        "conditions": [{"id": "es-up-o-down",
          "leftValue": "={{ [0, 1].includes($('Webhook Uptime Kuma').first().json.body?.heartbeat?.status) }}",
          "rightValue": "", "operator": {"type": "boolean", "operation": "true", "singleValue": true}}],
        "combinator": "and"}, "looseTypeValidation": false, "options": {}}
      ```
      El `?.` es obligatorio: «Test» y los vencimientos de certificado/dominio llegan con `heartbeat: null`, y sin `?.`
      la expresión lanza error y la ejecución falla. Salida *true* (`main[0]`) → `Campos`; salida *false*
      (`main[1]`) → `Ignorar` (`n8n-nodes-base.noOp`, `typeVersion: 1`).
   4. `Campos` — `n8n-nodes-base.set`, `typeVersion: 3.4` (**la misma que `Config`**: el test toma una sola fila
      `n8n-nodes-base.set` del README), `mode: manual`, `includeOtherFields: false`, exactamente tres asignaciones:
      - `monitor_id`, `type: number`, `={{ $('Webhook Uptime Kuma').first().json.body?.monitor?.id }}`;
      - `estado`, `type: string`, `={{ $('Webhook Uptime Kuma').first().json.body?.heartbeat?.status === 0 ? 'CAIDO' : 'RECUPERADO' }}`;
      - `fecha`, `type: string`, `={{ $('Webhook Uptime Kuma').first().json.body?.heartbeat?.localDateTime }} ({{ $('Webhook Uptime Kuma').first().json.body?.heartbeat?.timezone }})`.
      **Por qué:** el test prohíbe leer `body`, `.name` y `msg` en el correo; el correo solo lee estos tres campos.
   5. `Correo aviso` — `n8n-nodes-base.emailSend`, `typeVersion: 2.1`, `operation: send`, `emailFormat: text`, `options: {"appendAttribution": false}` (sin el pie publicitario de n8n),
      credencial `{"smtp": {"name": "uptimekuma-smtp"}}`,
      `toEmail` = `={{ $('Config').first().json.aviso_para }}` (exacto), `fromEmail` =
      `={{ $('Config').first().json.remitente }}` (exacto), `subject`
      `=Uptime Kuma: monitor {{ $json.monitor_id }} {{ $json.estado }}`, `text`
      `=Monitor {{ $json.monitor_id }}: {{ $json.estado }} a las {{ $json.fecha }}. Panel: {{ $('Config').first().json.panel_url }}`.
   `connections` literal (el test solo mira alcanzabilidad; esto fija el sentido de las salidas del IF):
   ```json
   {"Webhook Uptime Kuma":{"main":[[{"node":"Config","type":"main","index":0}]]},
    "Config":{"main":[[{"node":"Es UP o DOWN","type":"main","index":0}]]},
    "Es UP o DOWN":{"main":[[{"node":"Campos","type":"main","index":0}],[{"node":"Ignorar","type":"main","index":0}]]},
    "Campos":{"main":[[{"node":"Correo aviso","type":"main","index":0}]]}}
   ```
   Tipos y versiones: `Webhook Uptime Kuma` `typeVersion: 2`; `Config` `n8n-nodes-base.set` `typeVersion: 3.4` con
   asignaciones `type: string`. Ningún `HTTP Request` (este kit no consulta API). Ningún nodo con `continueOnFail` ni
   `onError`. README: `n8n >= 1.64` y `n8n-nodes-base@1.64.0`.
2. Crear `n8n/README.md` con lo que el test exige ya en esta tarea: tabla `| nodo | typeVersion | URL docs.n8n.io |`
   con una fila por tipo usado (`n8n-nodes-base.webhook`, `.set`, `.if`, `.noOp`, `.emailSend`) y su
   `typeVersion` real; las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`; la tabla
   `| endpoint/evento | URL de la doc oficial | versión |` con la fila del evento webhook (POST JSON
   `{heartbeat, monitor, msg}`, URL `https://github.com/louislam/uptime-kuma/blob/2.5.6/server/notification-providers/webhook.js`,
   `2.5.6`); `n8n >= 1.64` con su evidencia `n8n-nodes-base@1.64.0`; los nombres `uptimekuma-smtp` y
   `uptimekuma-webhook`; `## Descartados` (vacía o con «ninguno»); y el aviso de licencia «Sustainable Use».
3. Crear `.github/workflows/n8n.yml` con este contenido literal. **El archivo empieza en la columna 0** (`name: n8n`
   sin espacios previos): la sangría de 3 espacios del bloque de abajo es solo de la lista markdown y se quita.
   ```yaml
   name: n8n
   on:
     push:
       branches: [main, 'feature/**']
     pull_request:
   permissions:
     contents: read
   jobs:
     test:
       runs-on: ubuntu-24.04
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: '22'
         - run: node --test n8n/test/workflows.test.mjs
   ```

**Tests de aceptación:** los mismos de la Tarea 1, ahora **verdes** (todos). Además: todos los JSON parsean, y el
script del arquitecto `.superpowers/minimax/n8n-uptimekuma-r6/comprobar-caida.py` (escrito por el arquitecto antes de
sellar, no versionado porque `.superpowers/` está ignorado; la verificación comprueba su sha256, así que **el
constructor no lo edita**) comprueba con igualdad exacta: `typeVersion` de cada nodo, `connections`
literal, `leftValue` del IF, los tres `value`/`type` de `Campos`, `includeOtherFields` falso y `mode: manual`, exactamente tres asignaciones en `Config` y en `Campos` (con sus
valores), los parámetros del webhook (POST, `path`, `headerAuth`, `onReceived`, credencial), el correo completo
(`operation`, `emailFormat`, credencial, `toEmail`, `fromEmail`, `subject`, `text`, `appendAttribution: false`), y
`n8n >= 1.64` y `n8n-nodes-base@1.64.0` en el README. Hoy es rojo (no existe `caida.json`).

**Verificación:**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 2 'bash -c "echo 1b418dcaf260eb52df698bc5b79104892df0cc2a99484bc14e20a58587aed3ad  .superpowers/minimax/n8n-uptimekuma-r6/comprobar-caida.py | sha256sum -c --quiet && python3 .superpowers/minimax/n8n-uptimekuma-r6/comprobar-caida.py"'
```

**Commit:** `feat(n8n): aviso de caída y recuperación desde el webhook de Uptime Kuma, sin nombre ni mensaje del monitor`
(rutas: `n8n/workflows/caida.json n8n/README.md .github/workflows/n8n.yml`).

## Tarea 3 — README completo

**Pasos**

1. Completar `n8n/README.md` (sin romper lo de la Tarea 2): qué hace `caida.json` (disparador → filtro UP/DOWN →
   campos → correo); cómo crear la credencial `uptimekuma-webhook` (Header Auth: nombre de cabecera p. ej.
   `X-Hefesto-Token` y valor aleatorio de 32+ bytes generado por el cliente) y cómo poner **la misma** cabecera en
   Uptime Kuma (Notificación → Webhook → Content Type «application/json», «Additional Headers»
   `{"X-Hefesto-Token": "<valor>"}`); cómo crear `uptimekuma-smtp` (remitente dedicado, permiso mínimo, rotación);
   qué reemplazar en `Config`; asignar `settings.errorWorkflow` del cliente tras importar (entrega como máximo una
   vez: si el correo falla, la ejecución falla y avisa el errorWorkflow); por qué el correo **no** lleva nombre del
   monitor, URL ni `msg` (Ley 21.719: minimización; el nombre se ve en el panel); que «Test» y los vencimientos de
   certificado/dominio se ignoran a propósito (llegan con `heartbeat: null`); la retención como requisito
   (`EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_MAX_AGE` ≤ 168, y apagar de nuevo «Save failed production
   executions» si se activó para depurar); que los JSON se importan en el n8n **del cliente** y Hefesto no lo aloja.
   Y estas dos frases literales, sin formato: «El valor de la cabecera X-Hefesto-Token queda guardado en texto claro
   en la base de Uptime Kuma y lo ven sus administradores.» y «La URL del webhook de n8n no se publica en la página de
   estado.». Y **cómo probar** (alineado con `docs/MONITORES-Y-ALERTAS.md:17`): crear un monitor de prueba contra un endpoint
   propio, apagarlo y levantarlo, y mirar la ejecución en n8n; incluir literal, sin negrita ni otro formato, la frase
   «El botón Test de Uptime Kuma no envía correo: llega con heartbeat: null y se ignora a propósito.».

**Tests de aceptación:** suite completa verde (regresión) y grep de las secciones obligatorias.

**Verificación:**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 3 'bash -c "for t in Descartados \"Sustainable Use\" \"n8n >= 1.64\" docs.n8n.io \"Additional Headers\" uptimekuma-webhook uptimekuma-smtp X-Hefesto-Token errorWorkflow application/json \"heartbeat: null\" \"Ley 21.719\" EXECUTIONS_DATA_MAX_AGE \"no envía correo\" \"texto claro\" \"página de estado\"; do grep -qF \"\$t\" n8n/README.md || { echo \"falta: \$t\"; exit 1; }; done"'
```

**Commit:** `docs(n8n): instrucciones de importación, credenciales y retención del aviso de Uptime Kuma`
(rutas: `n8n/README.md`).

## Tarea final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 final 'bash -c "! git log ee932c8..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

Los escáneres, sin `--todo`, revisan solo el diff contra la base. Un hallazgo fuera de `n8n/` y `.github/` se anota en
`bloqueo.md` con archivo:línea y **no** se corrige (fuera de alcance).

Nota: el stack es JSON + un test Node; no hay PHP ni TypeScript ni Python propios, así que no aplican PHPStan, tsc ni
ruff. `universal-pattern-detector` no analiza JSON/YAML: su cobertura real aquí la da el test de contrato. La suite
remota la corre el coordinador con `ci-github.sh` tras el push.

## Fuera de alcance

- Cobros, pagos, facturación. Tocar la app del kit, su compose, `scripts/` o `docs/` fuera de `n8n/`. Desplegar n8n.
- Push, PR y merge (los hace el coordinador). El repo no tiene `develop`: la PR iría a `main`; decidirlo es de César.
- Otros avisos (certificados, dominios): solo llegan como `msg` de texto libre y no se pueden minimizar sin leerlo.

## Respuesta a la crítica (Opus, ronda 1)

1. IF con `null`: una sola condición booleana con `?.` y JSON exacto (Tarea 2, paso 1.3) + comprobación de `body?.`.
2. Hora: `localDateTime (timezone)`, verificado en `monitor.js@2.5.6:1480-1484`.
3. Versiones: fijadas desde `n8n-nodes-base@1.64.0` (Diagnóstico) y comprobadas en la verificación de la Tarea 2.
4. `Config` y `Campos` con `set` 3.4, una sola fila en el README.
5. Tipos de `Campos`: number/string/string, con `?.`.
6. CI: YAML literal.
7. Tarea 3: el grep exige credenciales, cabecera, errorWorkflow, content type, `heartbeat: null`, Ley 21.719, retención y la advertencia del botón «Test».
8. Prueba operativa: monitor de prueba propio (Tarea 3) y aviso de que «Test» no envía correo.
9. Cadena: decisión de César del 10-dic citada en la cabecera.

## Respuesta a la crítica (Opus, ronda 2)

1. `connections` literal y comprobado. 2. Igualdad exacta de IF y `Campos` en `comprobar-caida.py`. 3. Frases literales
sin formato. 4. YAML en columna 0. 5. Escáneres sobre el diff; hallazgos ajenos a `bloqueo.md`. 6. Frases de
«texto claro» y «página de estado» en el README y en el grep.

## Respuesta a la crítica (Opus, ronda 3)

1. Webhook: método, ruta, autenticación, modo de respuesta y credencial en `comprobar-caida.py`. 2. Correo y `Config`
por igualdad exacta. 3. `len == 3` en `Config` y `Campos`. 4. Paso 0 de la Tarea 2: rojo registrado. 5.
`appendAttribution: false` fijado y comprobado. 6. Decisión copiada a `decision-cesar-carril.md` dentro del slug.

## Datos de cliente: no

PLAN_LISTO
