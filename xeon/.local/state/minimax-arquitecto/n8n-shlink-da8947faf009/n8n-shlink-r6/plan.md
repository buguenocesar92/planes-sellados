# Plan — workflows n8n del kit hefesto-enlaces-shlink-supabase (`n8n-shlink-r6`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `b2249db`.

## Diagnóstico

- Kit: `hefesto-enlaces-shlink-supabase`. App: Shlink 5.1.7 + Postgres (Supabase). API: REST /rest/v3, cabecera X-Api-Key de alcance mínimo. Evidencia (relevamiento 6-dic): compose.yaml:26,65 (imagen 5.1.7 y `/rest/health`); docs/oferta-y-odoo.md:23.
- El kit no trae carpeta `n8n/` ni `.github/workflows/n8n.yml` (medido el 10-dic en la rama `feature/n8n-workflows`):
  la Tarea 2 crea el workflow de CI con el YAML literal de la sección «Ajustes del kit».
- **En esta rama `n8n/` no existe: las Tareas 1 a 3 crean todo desde cero; ignorar el modo «ya construido» de «Estado previo».**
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
- **[NO APLICA a este kit: `n8n/` no existe en la rama, ver R5]** Si `n8n/` ya existe en la rama (kit ya construido), **no rehagas lo hecho**: la Tarea 1 reemplaza solo el test por el
  literal nuevo (conserva `kit.json` si ya cumple el test) y su rojo es el test nuevo fallando; la Tarea 2 corrige los
  workflows; la Tarea 3 actualiza el README (modo de deduplicación y versión mínima). Si nada falla en el rojo porque el
  kit no usa `Remove Duplicates` entre ejecuciones, anexa el comando igual y continúa.
- **r5 (plantilla, 10-dic):** las críticas de Copilot cuenta 2 a los r4 repitieron cuatro fallas de la plantilla, que
  el test nuevo cierra: (1) dedupe permitida en avisos de estado → `kit.json` trae `clase` por aviso y `Remove
  Duplicates` entre ejecuciones solo vale en `clase: nuevo` (que la exige); (2) nodos sueltos → todo nodo se alcanza
  desde un único disparador, un aviso alcanza un `emailSend` y la salida de error llega a `Wait`, correo o respuesta;
  (3) minimización por lista negra → **lista blanca** de campos en el correo (id, estado, fechas, conteos, enlaces;
  Config no cuenta); (4) CI sin `setup-node` → el test comprueba checkout → `setup-node@v4` con Node 22 → `node
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `shlink-api` y sin auth en la query, y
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
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí: r6: el correo de `enlaces-por-vencer` lleva solo el conteo y el enlace al panel: el `shortCode` puede ser un slug personalizado (texto libre). `crear-enlace`: el README indica mantener `AUTO_RESOLVE_TITLES` desactivado (Shlink saldría a consultar la URL larga).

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `shlink-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `shlink-webhook` (el test lo exige);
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
     periódico** (p. ej. diario a la hora de `Config.hora_resumen`; **NO APLICA a este kit: 08:00 fijo, R3**) que lista los ítems que cumplen la condición en ese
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
  dice «al menos N» (**NO APLICA a este kit, A6**) y enlaza al panel (comparar la cantidad de páginas leídas con `maxRequests`).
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `shlink-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-enlaces-shlink-supabase",
  "app": "Shlink 5.1.7 + Postgres (Supabase)",
  "credenciales": [
    "shlink-api",
    "shlink-crear-api",
    "shlink-smtp",
    "shlink-webhook"
  ],
  "workflows": [
    {
      "archivo": "crear-enlace.json",
      "tipo": "sincronizacion",
      "descripcion": "webhook entrante con headerAuth {url_larga, slug?} -> responder con shortUrl"
    },
    {
      "archivo": "enlaces-por-vencer.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario -> correo con el conteo y enlace al panel"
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
    if (config) assert.ok(Number(config.typeVersion) >= 3.3, 'Config es un Set >= 3.3 (assignments)');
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
    const versiones = new Map();
    for (const n of leer(archivo).nodes) {
      if (versiones.has(n.type)) assert.equal(n.typeVersion, versiones.get(n.type), `${n.type}: todos los nodos del mismo tipo con la misma typeVersion`);
      versiones.set(n.type, n.typeVersion);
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

// --- Contrato propio del kit Shlink (crítica Opus, 10-dic) ---
const nodosDe = (w, tipo) => w.nodes.filter((n) => n.type === `n8n-nodes-base.${tipo}`);
const credHttp = (n) => {
  assert.equal(n.parameters?.authentication, 'genericCredentialType', `${n.name}: authentication`);
  assert.equal(n.parameters?.genericAuthType, 'httpHeaderAuth', `${n.name}: genericAuthType`);
  assert.match(n.credentials?.httpHeaderAuth?.name ?? '', /^shlink-.*api$/, `${n.name}: credencial shlink-*api (cabecera X-Api-Key)`);
};

test('crear-enlace: webhook POST, respuesta por nodo, credencial -webhook y toda rama de rechazo responde', () => {
  const w = leer('crear-enlace.json');
  const [wh] = nodosDe(w, 'webhook');
  assert.ok(wh, 'falta el webhook');
  assert.equal(wh.name, 'Webhook', 'el nodo se llama exactamente Webhook (lo referencian IF Validar, Switch Slug y los POST)');
  assert.equal(wh.parameters?.httpMethod, 'POST');
  assert.equal(wh.parameters?.responseMode, 'responseNode');
  assert.equal(wh.parameters?.authentication, 'headerAuth');
  assert.match(wh.credentials?.httpHeaderAuth?.name ?? '', /-webhook$/);
  const responden = new Set(nodosDe(w, 'respondToWebhook').map((n) => n.name));
  const ifs = nodosDe(w, 'if');
  assert.ok(ifs.length >= 1, 'falta el IF de validación');
  for (const n of ifs) {
    const falsa = w.connections?.[n.name]?.main?.[1] ?? [];
    assert.ok(falsa.length > 0 && falsa.every((c) => responden.has(c.node)), `${n.name}: la rama false va a un Respond to Webhook`);
    for (const c of falsa) {
      const r = w.nodes.find((x) => x.name === c.node);
      assert.doesNotMatch(JSON.stringify(r.parameters ?? {}), /\$json\.body|url_larga|slug/, `${r.name}: el rechazo no repite la entrada`);
      assert.equal(r.parameters?.options?.responseCode, 400, `${r.name}: el rechazo responde 400`);
      assert.equal(r.parameters?.respondWith, 'json');
      assert.equal(r.parameters?.responseBody, '{"error":"Solicitud no permitida"}', `${r.name}: cuerpo fijo del 400`);
    }
  }
});

test('crear-enlace: una validación sin excepciones antes de dos POST armados por pares (con y sin slug)', () => {
  const w = leer('crear-enlace.json');
  const config = w.nodes.find((n) => n.name === 'Config');
  assert.match(JSON.stringify(config?.parameters ?? {}), /dominios_permitidos/, 'Config sin dominios_permitidos');
  const ifs = nodosDe(w, 'if');
  assert.equal(ifs.length, 1, 'un único IF Validar');
  const reglas = JSON.stringify(ifs[0].parameters);
  for (const t of ['^https:', 'dominios_permitidos', '[A-Za-z0-9_-]{1,64}', 'trim', "$('Webhook')", '@', 'typeof']) assert.ok(reglas.includes(t), `el IF no comprueba ${t}`);
  assert.equal((ifs[0].parameters?.conditions?.conditions ?? []).length, 1, 'IF Validar: una sola condición booleana (sin errores a mitad de camino)');
  assert.doesNotMatch(reglas, /new URL\(/, 'sin new URL(): lanza con entradas inválidas');
  // Ronda 6: la validación se fija literal y se prueba por comportamiento (las subcadenas no prueban nada).
  const R1 = String.raw`={{ (() => { const b = $('Webhook').first().json.body ?? {}; const u = b.url_larga; if (typeof u !== 'string' || !/^https:\/\//.test(u)) return false; const auth = u.slice(8).split(/[\/?#]/)[0]; if (!auth || /[@\s]/.test(auth)) return false; const host = auth.split(':')[0].toLowerCase(); const permitidos = String($('Config').first().json.dominios_permitidos).split(',').map(s => s.trim().toLowerCase()).filter(Boolean); const slug = b.slug ?? ''; return permitidos.includes(host) && (slug === '' || (typeof slug === 'string' && /^[A-Za-z0-9_-]{1,64}$/.test(slug))); })() }}`;
  const cond = ifs[0].parameters.conditions.conditions[0];
  assert.equal(cond.leftValue, R1, 'IF Validar: expresión literal de R1');
  assert.deepEqual(cond.operator, { type: 'boolean', operation: 'true', singleValue: true }, 'IF Validar: booleano «is true»');
  assert.equal(ifs[0].parameters.conditions.combinator ?? 'and', 'and');
  const cuerpoR1 = R1.slice(4, -3);
  const evalua = (body, dominios) => new Function('$', 'return ' + cuerpoR1)((n) => ({ first: () => ({ json: n === 'Webhook' ? { body } : { dominios_permitidos: dominios } }) }));
  for (const b of [{ url_larga: 'https://permitido.cl/x' }, { url_larga: 'https://PERMITIDO.cl:443/x' }, { url_larga: 'https://permitido.cl/x', slug: '' }, { url_larga: 'https://permitido.cl/x', slug: 'abc_1-2' }])
    assert.equal(evalua(b, 'permitido.cl'), true, `acepta ${JSON.stringify(b)}`);
  for (const b of [{ url_larga: 'http://permitido.cl' }, { url_larga: 'https://permitido.cl:443@malo.com/' }, { url_larga: 'https://malo.com/?permitido.cl' }, { url_larga: 'https://permitido.cl.malo.com' }, { url_larga: 'https://permitido.cl/x', slug: 'a b' }, { url_larga: 'https://permitido.cl/x', slug: 'a'.repeat(65) }, { url_larga: 'https://permitido.cl/x', slug: 5 }, { url_larga: 42 }, null])
    assert.equal(evalua(b, 'permitido.cl'), false, `rechaza ${JSON.stringify(b)}`);
  for (const b of [{ url_larga: 'https://permitido.cl/x' }, { url_larga: 'https://permitido.cl/x', slug: 'abc' }])
    assert.equal(evalua(b, ''), false, `con dominios_permitidos vacío rechaza ${JSON.stringify(b)}`);
  const posts = nodosDe(w, 'httpRequest').filter((n) => n.parameters?.method === 'POST' && /\/rest\/v3\/short-urls$/.test(String(n.parameters?.url ?? '')));
  assert.equal(posts.length, 2, 'dos POST a /rest/v3/short-urls: con slug y sin slug');
  const conjuntos = posts.map((p) => (p.parameters?.bodyParameters?.parameters ?? []).map((x) => x.name).sort().join(','));
  assert.deepEqual(conjuntos.sort(), ['customSlug,findIfExists,longUrl', 'findIfExists,longUrl'], `cuerpos: ${conjuntos}`);
  // Valores exactos del cuerpo (ronda 4): longUrl sale SOLO del valor que validó IF Validar (cierra el redireccionador abierto).
  const cuerpo = (p) => Object.fromEntries((p.parameters?.bodyParameters?.parameters ?? []).map((x) => [x.name, x.value]));
  const conSlug = posts.find((p) => 'customSlug' in cuerpo(p));
  const sinSlug = posts.find((p) => !('customSlug' in cuerpo(p)));
  for (const p of posts) {
    assert.equal(cuerpo(p).longUrl, "={{ $('Webhook').first().json.body.url_larga }}", `${p.name}: longUrl exacto`);
    assert.equal(cuerpo(p).findIfExists, '={{ true }}', `${p.name}: findIfExists exacto`);
  }
  assert.equal(cuerpo(conSlug).customSlug, "={{ $('Webhook').first().json.body.slug }}", 'customSlug exacto');
  // Switch Slug literal (ronda 4): una sola salida true de IF Validar → Switch; salida 0 → POST con slug, 1 → POST sin slug.
  const sws = nodosDe(w, 'switch');
  assert.equal(sws.length, 1, 'exactamente un Switch');
  const sw = sws[0];
  assert.equal(sw.name, 'Switch Slug');
  assert.equal(sw.parameters?.mode, 'expression');
  assert.equal(Number(sw.parameters?.numberOutputs), 2);
  assert.equal(sw.parameters?.output, "={{ ($('Webhook').first().json.body.slug ?? '') === '' ? 1 : 0 }}", 'Switch Slug: output exacto');
  const haciaSw = Object.entries(w.connections).flatMap(([o, s]) => (s.main ?? []).flatMap((r, i) => (r ?? []).filter((c) => c.node === sw.name).map(() => `${o}#${i}`)));
  assert.deepEqual(haciaSw, [`${ifs[0].name}#0`], 'al Switch llega solo la salida true (main[0]) de IF Validar');
  assert.deepEqual((w.connections[ifs[0].name]?.main?.[0] ?? []).map((c) => c.node), [sw.name], 'la salida true de IF Validar va solo al Switch');
  const salidaSw = w.connections[sw.name]?.main ?? [];
  assert.equal(salidaSw.length, 2, 'Switch Slug con sus dos salidas conectadas');
  assert.deepEqual((salidaSw[0] ?? []).map((c) => c.node), [conSlug.name], 'Switch salida 0 → POST con slug');
  assert.deepEqual((salidaSw[1] ?? []).map((c) => c.node), [sinSlug.name], 'Switch salida 1 → POST sin slug');
  assert.equal(conSlug.name, 'POST con slug');
  assert.equal(sinSlug.name, 'POST sin slug');
  // Config falla cerrado (ronda 4): sin dominios hasta que el cliente los llene.
  const dom = (config?.parameters?.assignments?.assignments ?? []).find((a) => a.name === 'dominios_permitidos');
  assert.ok(dom && (dom.value === '' || String(dom.value).startsWith('REEMPLAZAR')), 'Config.dominios_permitidos vacío o REEMPLAZAR… (falla cerrado)');
  const [wh] = nodosDe(w, 'webhook');
  // Path fijo y webhookId UUID v4 (ronda 4).
  assert.equal(wh.parameters?.path, 'shlink-crear-enlace', 'path del Webhook');
  assert.match(String(wh.webhookId ?? ''), /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/, 'webhookId UUID v4');
  const tras = (n) => (w.connections?.[n.name]?.main?.[0] ?? []).map((c) => c.node);
  for (const post of posts) {
    credHttp(post);
    assert.equal(post.parameters?.sendBody, true);
    assert.equal(post.parameters?.specifyBody, 'keypair', 'el cuerpo va por pares, nunca JSON en bruto');
    assert.equal(post.onError, 'continueErrorOutput', `${post.name}: onError continueErrorOutput`);
    assert.ok(!alcanzables(w, [wh.name], new Set([ifs[0].name])).has(post.name), `${post.name}: se alcanza sin pasar por la validación`);
    assert.doesNotMatch(JSON.stringify(post.parameters), /\$json\.body/, 'la entrada se lee de $(\'Webhook\'), no de $json.body');
    assert.match(JSON.stringify(post.parameters), /\$\('Webhook'\)/, 'el POST lee la entrada de $(\'Webhook\')');
    const errorPost = (w.connections?.[post.name]?.main?.[1] ?? []).map((c) => w.nodes.find((x) => x.name === c.node));
    assert.ok(errorPost.length > 0 && errorPost.every((n) => n?.type === 'n8n-nodes-base.respondToWebhook'), 'la salida de error del POST va a un Respond to Webhook');
    for (const n of errorPost) {
      assert.equal(n.parameters?.options?.responseCode, 502, `${n.name}: responde 502`);
      assert.equal(n.parameters?.respondWith, 'json');
      assert.equal(n.parameters?.responseBody, '{"error":"Servicio no disponible"}', `${n.name}: cuerpo fijo del 502`);
    }
    const exito = tras(post);
    const ok = nodosDe(w, 'respondToWebhook').filter((n) => exito.includes(n.name) || alcanzables(w, exito).has(n.name));
    assert.ok(ok.length >= 1, 'el POST no termina en un Respond to Webhook');
    for (const n of ok) {
      assert.equal(n.parameters?.respondWith, 'json', `${n.name}: respondWith json`);
      assert.equal(n.parameters?.responseBody, '={{ { "shortUrl": $json.shortUrl } }}', `${n.name}: responde solo shortUrl`);
      assert.ok([undefined, 200].includes(n.parameters?.options?.responseCode), `${n.name}: éxito con 200`);
    }
    // 4 (ronda 5): los POST usan la clave restringida shlink-crear-api; el GET del aviso usa shlink-api.
    assert.equal(post.credentials?.httpHeaderAuth?.name, 'shlink-crear-api', `${post.name}: credencial shlink-crear-api`);
  }
});

test('enlaces-por-vencer: GET paginado, Filter por validUntil y dias_aviso, y el aviso solo pasa por el Filter', () => {
  const w = leer('enlaces-por-vencer.json');
  const config = w.nodes.find((n) => n.name === 'Config');
  assert.match(JSON.stringify(config?.parameters ?? {}), /dias_aviso/, 'Config sin dias_aviso');
  const gets = nodosDe(w, 'httpRequest').filter((n) => (n.parameters?.method ?? 'GET') === 'GET' && /\/rest\/v3\/short-urls/.test(String(n.parameters?.url ?? '')));
  assert.equal(gets.length, 1, 'un único GET a /rest/v3/short-urls');
  credHttp(gets[0]);
  assert.ok(gets[0].parameters?.options?.pagination, 'GET sin paginación nativa');
  const pag = JSON.stringify(gets[0].parameters.options.pagination);
  for (const t of ['$pageCount', 'page', 'pagesCount', 'updateAParameterInEachRequest', 'currentPage']) assert.ok(pag.includes(t), `paginación sin ${t}`);
  const filtros = nodosDe(w, 'filter').filter((n) => { const t = JSON.stringify(n.parameters ?? {}); return t.includes('validUntil') && t.includes('dias_aviso'); });
  assert.equal(filtros.length, 1, 'un Filter con validUntil y dias_aviso');
  const conds = filtros[0].parameters?.conditions;
  assert.equal(conds?.combinator ?? 'and', 'and', 'Filter con AND');
  // Condiciones exactas (ronda 4): booleanas «is true» sobre expresiones que no lanzan con validUntil null.
  const IZQ = [
    "={{ typeof $json.meta?.validUntil === 'string' && DateTime.fromISO($json.meta.validUntil) > $now }}",
    "={{ typeof $json.meta?.validUntil === 'string' && DateTime.fromISO($json.meta.validUntil) <= $now.plus({ days: Number($('Config').first().json.dias_aviso) }) }}",
  ];
  assert.deepEqual((conds?.conditions ?? []).map((c) => c.leftValue), IZQ, 'Filter: las dos condiciones exactas');
  for (const c of conds.conditions) {
    assert.equal(c.operator?.type, 'boolean', 'Filter: operador booleano');
    assert.equal(c.operator?.operation, 'true', 'Filter: «is true»');
  }
  // Query fija (ronda 4): itemsPerPage desde Config y excludePastValidUntil=true (Shlink >= 3.x, existe en 5.1.7).
  const qs = Object.fromEntries((gets[0].parameters?.queryParameters?.parameters ?? []).map((p) => [p.name, p.value]));
  assert.equal(gets[0].parameters?.sendQuery, true, 'GET con sendQuery');
  assert.equal(qs.itemsPerPage, "={{ $('Config').first().json.items_por_pagina }}", 'itemsPerPage desde Config');
  assert.equal(qs.excludePastValidUntil, 'true', 'excludePastValidUntil=true');
  const cfg = Object.fromEntries((config?.parameters?.assignments?.assignments ?? []).map((a) => [a.name, a.value]));
  assert.equal(Number(cfg.items_por_pagina), 100, 'Config.items_por_pagina = 100');
  assert.equal(Number(cfg.dias_aviso), 7, 'Config.dias_aviso = 7');
  // R3 verificable (ronda 4): diario 08:00 hora de Chile.
  assert.equal(w.settings?.timezone, 'America/Santiago', 'settings.timezone');
  const [cron] = nodosDe(w, 'scheduleTrigger');
  assert.ok(cron, 'falta el Schedule Trigger');
  assert.equal(cron.parameters?.rule?.interval?.[0]?.field, 'days');
  assert.equal(cron.parameters?.rule?.interval?.[0]?.triggerAtHour, 8, 'Schedule a las 08:00');
  const [disp] = w.nodes.filter((n) => DISPARADOR.test(n.type));
  const avisos = nodosDe(w, 'emailSend').filter((n) => JSON.stringify(n.parameters ?? {}).includes('ids.length'));
  // Ronda 5: paginación, Split Out, Aggregate y la cadena exacta.
  assert.equal(gets[0].credentials?.httpHeaderAuth?.name, 'shlink-api', 'el GET del aviso usa shlink-api');
  const pp = gets[0].parameters.options.pagination.pagination;
  assert.ok(pp, 'paginación dentro de options.pagination.pagination');
  assert.equal(pp.paginationMode, 'updateAParameterInEachRequest');
  assert.deepEqual(pp.parameters?.parameters, [{ type: 'qs', name: 'page', value: '={{ $pageCount + 1 }}' }], 'parámetro page');
  assert.equal(pp.paginationCompleteWhen, 'other');
  assert.equal(pp.completeExpression, '={{ $response.body.shortUrls.pagination.currentPage >= $response.body.shortUrls.pagination.pagesCount }}');
  assert.equal(pp.limitPagesFetched, true);
  assert.equal(Number(pp.maxRequests), 50);
  const splits = nodosDe(w, 'splitOut');
  assert.equal(splits.length, 1, 'un Split Out');
  assert.equal(splits[0].parameters?.fieldToSplitOut, 'shortUrls.data');
  const aggs = nodosDe(w, 'aggregate');
  assert.equal(aggs.length, 1, 'un Aggregate');
  assert.deepEqual(aggs[0].parameters?.fieldsToAggregate?.fieldToAggregate?.[0], { fieldToAggregate: 'shortCode', renameField: true, outputFieldName: 'ids' });
  const sig = (n) => (w.connections?.[n.name]?.main?.[0] ?? []).map((c) => c.node);
  assert.deepEqual(sig(disp), [config.name], 'Schedule → Config');
  assert.deepEqual(sig(config), [gets[0].name], 'Config → GET');
  assert.deepEqual(sig(gets[0]), [splits[0].name], 'GET → Split Out');
  assert.deepEqual(sig(splits[0]), [filtros[0].name], 'Split Out → Filter');
  assert.deepEqual(sig(filtros[0]), [aggs[0].name], 'Filter → Aggregate');
  assert.deepEqual(sig(aggs[0]), [avisos[0].name], 'Aggregate → correo');
  assert.equal(avisos.length, 1, 'un correo de aviso con el conteo ($json.ids.length)');
  // Ronda 7 (D4): enlace al panel, asunto fijo y sin pie de n8n.
  assert.match(JSON.stringify(avisos[0].parameters), /\$\('Config'\)\.first\(\)\.json\.panel_url/, 'el correo lleva el enlace al panel');
  assert.equal(avisos[0].parameters?.subject, 'Enlaces cortos por vencer', 'asunto fijo del aviso');
  assert.equal(avisos[0].parameters?.options?.appendAttribution, false, 'sin el pie «sent automatically with n8n»');
  assert.doesNotMatch(JSON.stringify(avisos[0].parameters), /ids\s*\.\s*(join|map|slice|at)|ids\s*\}\}|ids\s*\[|shortCode/, 'el correo no lista los códigos (texto libre)');
  assert.ok(!alcanzables(w, [disp.name], new Set([filtros[0].name])).has(avisos[0].name), 'el aviso se alcanza sin pasar por el Filter');
});

test('README del kit: AUTO_RESOLVE_TITLES, lista de dominios y riesgo de la clave', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /AUTO_RESOLVE_TITLES[^\n]*(false|apagad|desactivad)/i, 'el README exige AUTO_RESOLVE_TITLES=false');
  assert.match(readme, /slug[^\n]*(ocupado|existe)[^\n]*502|502[^\n]*slug[^\n]*(ocupado|existe)/i, 'el README no explica que un slug ocupado responde 502');
  assert.match(readme, /errorWorkflow/, 'el README no explica cómo asignar settings.errorWorkflow');
  assert.match(readme, /punycode/i, 'el README no explica los dominios en punycode');
  assert.match(readme, /n8n >= 2\.41/, 'el README declara n8n >= 2.41 (ronda 6)');
  assert.match(readme, /n8n-nodes-base@2\.41\.4/, 'el README cita n8n-nodes-base@2.41.4 (ronda 6)');
  assert.match(readme, /dominios_permitidos/);
  assert.match(readme, /AUTHORED_SHORT_URLS|author-only/);
  assert.match(readme, /solo (ve|lista) los enlaces que (ella|esa clave) cre/i, 'el README no explica que una clave author-only deja ciego el aviso');
  assert.match(readme, /puede escribir/i, 'el README no dice que la clave del aviso puede escribir');
  assert.match(readme, /dominios_permitidos[^\n]*vac[ií]o[^\n]*400|400[^\n]*dominios_permitidos[^\n]*vac[ií]o/i, 'el README no dice que con dominios_permitidos vacío todo responde 400');
  assert.match(readme, /shlink-crear-enlace/, 'el README no explica la ruta del webhook');
  assert.match(readme, /shlink-crear-api[^\n]*(AUTHORED_SHORT_URLS|author-only)/, 'el README no dice que shlink-crear-api es author-only');
  assert.match(readme, /32 bytes/, 'el README no pide un secreto de cabecera de al menos 32 bytes');
  assert.match(readme, /limit[ae]r? (la )?tasa|rate limit|throttl/i, 'el README no recomienda limitar la tasa del webhook en el proxy');
  // Ronda 7 (D7): una fila de endpoint por método para /rest/v3/short-urls.
  assert.match(readme, /^\|\s*`?\/rest\/v3\/short-urls`?\s*\|\s*GET\s*\|/m, 'falta la fila GET de /rest/v3/short-urls');
  assert.match(readme, /^\|\s*`?\/rest\/v3\/short-urls`?\s*\|\s*POST\s*\|/m, 'falta la fila POST de /rest/v3/short-urls');
  // Ronda 7 (D6): el README declara que no se probó en un n8n vivo y da la prueba de humo.
  assert.match(readme, /no probado en n8n vivo/i, 'el README no declara la falta de prueba en n8n vivo');
  assert.match(readme, /prueba de humo/i, 'el README no da los pasos de la prueba de humo');
});

test('kit: una sola typeVersion por tipo de nodo en todos los workflows (ronda 4)', () => {
  const v = new Map();
  for (const f of archivos) for (const n of leer(f).nodes) {
    if (v.has(n.type)) assert.equal(n.typeVersion, v.get(n.type).tv, `${n.type}: typeVersion ${n.typeVersion} en ${f} y ${v.get(n.type).tv} en ${v.get(n.type).f}`);
    else v.set(n.type, { tv: n.typeVersion, f });
  }
});

test('CI: n8n.yml sin la sangría del markdown (ronda 4)', () => {
  const y = readFileSync(join(raiz, '..', '.github', 'workflows', 'n8n.yml'), 'utf8').split('\n');
  assert.match(y[0], /^name: n8n$/, 'la primera línea de n8n.yml es «name: n8n» en la columna 0');
  assert.ok(y.some((l) => /^jobs:$/.test(l)), '«jobs:» en la columna 0');
});
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

## Tarea 2 — Workflows y CI

- `n8n/workflows/crear-enlace.json` (sincronizacion): `Webhook` (path `shlink-crear-enlace`) → `Config` → `IF Validar`
  (R1) → `Switch Slug` → `POST con slug` / `POST sin slug` → `Respond to Webhook` con `shortUrl`. Cadena exacta en
  «Ajustes del kit» 1 + R1, R2 y «Ajustes ronda 4».
- `n8n/workflows/enlaces-por-vencer.json` (aviso): Schedule 08:00 → `Config` → GET `/rest/v3/short-urls` paginado
  (`itemsPerPage`, `excludePastValidUntil=true`) → `Split Out` → `Filter` (dos condiciones exactas del test) →
  `Aggregate` → correo con el conteo y el enlace al panel.
- **Una sola `typeVersion` por tipo de nodo en todo el kit** (el test lo exige). Usar las de la referencia
  `hefesto-bundle` y confirmarlas en docs.n8n.io / `n8n-nodes-base` publicado: Set 3.4, HTTP Request 4.2, Webhook 2,
  IF 2.2, Switch 3.2, Respond to Webhook 1.1, Schedule Trigger 1.2, Split Out 1, Filter 2.2, Aggregate 1, Send Email 2.1;
  todas declaradas en `n8n-nodes-base@2.41.4` (el de `n8n@2.41.5`, imagen que usa Hefesto): el README dice `n8n >= 2.41` (ronda 6). Si Switch 3.2 no admite
  `mode: "expression"` + `numberOutputs` + `output`, `bloqueo.md` con la URL (no improvisar otra forma).

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `shlink-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento | método |
URL de la doc oficial | versión | pagina |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI: crear `.github/workflows/n8n.yml` con el YAML literal de «Ajustes del kit» (no existe hoy). El test lo comprueba
(orden, versión y que no esté comentado).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

## Tarea 3 — README

- `n8n/README.md`: una tabla `| endpoint/evento | método | URL de la doc oficial | versión | pagina |` (cada endpoint o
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
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
```

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 final 'bash -c "! git log b2249db..HEAD --format=%B -- n8n .github | grep -iE \"co-authored-by|generated with|noreply@anthropic|🤖\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 final 'bash -c "test -z \"$(git log b2249db..HEAD --format=%ae -- n8n .github | sort -u | grep -vxF \"$(git config user.email)\")\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 final 'universal-pattern-detector --with-semgrep .'
```

## Ajustes del kit (crítica Opus, 10-dic) — mandan sobre el texto genérico de arriba

1. **`crear-enlace`** (cadena exacta): `Webhook` (`httpMethod: "POST"`, `responseMode: "responseNode"`,
   `authentication: "headerAuth"`, `credentials: {"httpHeaderAuth": {"name": "shlink-webhook"}}`) → `Config` (Set con
   literales: `base_url`, `panel_url`, `aviso_para`, `dominios_permitidos` = `""`, ver ronda 4) → `IF Validar`
   (la entrada se lee SIEMPRE como `$('Webhook').first().json.body.url_larga` / `.slug`, nunca
   `$json.body`, porque el Set `Config` (typeVersion ≥ 3.3, `includeOtherFields: false`) no la deja pasar; su única
   condición es la de **R1**) → rama true: `Switch Slug` → `POST con slug` / `POST sin slug` (**R2** y ronda 4), cada
   uno `HTTP Request` POST `{{base_url}}/rest/v3/short-urls` con
   `authentication: "genericCredentialType"`, `genericAuthType: "httpHeaderAuth"`, credencial `shlink-crear-api` (B4; cabecera
   `X-Api-Key`), `sendBody: true`, `specifyBody: "keypair"` y los valores exactos de la ronda 4 → `Respond to Webhook` que
   devuelve solo `{ "shortUrl": … }`. Rama false del IF → `Respond to Webhook` con código 400 y el mensaje fijo
   «Solicitud no permitida», sin repetir la entrada. El README dice que los dominios con tildes van en punycode y que
   no hay subdominios implícitos.
   La salida de error del HTTP → `Respond to Webhook` 502 con mensaje fijo.
2. **`enlaces-por-vencer`** (cadena exacta): `Schedule` (diario) → `Config` (`base_url`, `panel_url`, `aviso_para`,
   `dias_aviso: 7`, `items_por_pagina: 100`) → `HTTP Request` GET `{{base_url}}/rest/v3/short-urls` con la misma
   autenticación, query `itemsPerPage` = Config, paginación nativa (`paginationMode: "updateAParameterInEachRequest"`
   con el parámetro de query `page` = `={{ $pageCount + 1 }}`, `limitPagesFetched: true`, `maxRequests: 50`,
   `paginationCompleteWhen: "other"` con
   `$response.body.shortUrls.pagination.currentPage >= $response.body.shortUrls.pagination.pagesCount`: verificar los nombres en la doc de la
   API de Shlink 5.1.7, `https://api-spec.shlink.io/`, y escribir la URL en el README; query también
   `excludePastValidUntil` = `true` (obligatorio, ronda 4)) → `Split Out` (`shortUrls.data`, verificar la ruta) →
   `Filter` (`combinator: "and"` con las **dos** condiciones exactas de la ronda 4)
   → `Aggregate` (campo `shortCode` como `ids`) → `emailSend` con `{{ $json.ids.length }}` y el enlace
   `{{ $('Config').first().json.panel_url }}` (nunca los códigos: un slug personalizado es texto libre). Con 0 ítems el Filter corta y no hay correo (el README lo dice).
   **Este kit no aplica la regla «al menos N»** de las Reglas del carril: después del Split Out ya no se sabe cuántas
   páginas se leyeron; el README declara el tope (50 páginas × 100 = 5000 enlaces) y que más allá el conteo queda corto.
3. **Credenciales** (la ronda 5, B4, manda sobre este punto): `shlink-api`, sin rol, solo para el GET del aviso. El README dice explícitamente que **la
   clave del aviso puede escribir** y borrar (Shlink no tiene claves de solo lectura: verificar en la doc 5.1.7) y
   explica que con rol `AUTHORED_SHORT_URLS` (`--author-only`) la clave **solo ve los enlaces que esa clave creó**: el
   aviso quedaría ciego a los creados desde el panel (`compose.yaml:73-76`). Opciones: (a) author-only si todos los
   enlaces se crean por n8n; (b) sin rol, con su riesgo explícito (la opción por defecto). Explica la rotación. `shlink-webhook` es Header Auth de n8n.
4. **README**: además de lo genérico, `AUTO_RESOLVE_TITLES` debe seguir apagado (`compose.yaml:56`), cómo llenar
   `dominios_permitidos` (control pedido por `docs/oferta-y-odoo.md:23`) y la tabla
   `| endpoint/evento | método | URL de la doc oficial | versión | pagina |`.
5. **CI**: `.github/workflows/n8n.yml` exactamente:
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
       runs-on: ubuntu-24.04
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: '22'
         - run: node --test n8n/test/workflows.test.mjs
   ```
6. Los tests propios del kit (al final de `workflows.test.mjs`, Tarea 1) fijan 1 a 4; si la doc oficial contradice un
   nombre de campo verificado arriba (`pagination.*`, `shortUrls.data`), parar y escribir `bloqueo.md` con la URL: el
   arquitecto corrige el plan.

## Ajustes del kit, ronda 3 (crítica Opus, 10-dic) — mandan sobre «Ajustes del kit»

- R1. **`IF Validar` es una sola condición booleana** («is true») sobre esta expresión, que no lanza con ninguna entrada:
  `={{ (() => { const b = $('Webhook').first().json.body ?? {}; const u = b.url_larga; if (typeof u !== 'string' || !/^https:\/\//.test(u)) return false; const auth = u.slice(8).split(/[\/?#]/)[0]; if (!auth || /[@\s]/.test(auth)) return false; const host = auth.split(':')[0].toLowerCase(); const permitidos = String($('Config').first().json.dominios_permitidos).split(',').map(s => s.trim().toLowerCase()).filter(Boolean); const slug = b.slug ?? ''; return permitidos.includes(host) && (slug === '' || (typeof slug === 'string' && /^[A-Za-z0-9_-]{1,64}$/.test(slug))); })() }}`.
  Rechaza `https://permitido.cl:443@malo.com/` (hay `@` en la autoridad). Sin `new URL(...)`. Reemplaza la lista de
  condiciones de «Ajustes del kit» punto 1.
- R2. **Slug con o sin**: tras la rama true de `IF Validar`, un `Switch Slug` (dos salidas: slug no vacío / vacío) lleva a
  `POST con slug` (`longUrl`, `customSlug`, `findIfExists`) o a `POST sin slug` (`longUrl`, `findIfExists`). Ya no se
  depende de cómo trate Shlink un `customSlug` vacío. Los dos POST llevan `"onError": "continueErrorOutput"` con la
  salida de error a un `Respond to Webhook` 502 con mensaje fijo.
- R3. **`enlaces-por-vencer`**: `Schedule` diario a las 08:00 (`rule.interval: [{ field: "days", triggerAtHour: 8 }]`) y
  `settings.timezone: "America/Santiago"` en el workflow. `Config.hora_resumen` no se usa en este kit.
- R4. **Paginación** dentro de `options.pagination.pagination`: `paginationMode: "updateAParameterInEachRequest"`,
  parámetro `qs` `page` = `={{ $pageCount + 1 }}`, `paginationCompleteWhen: "other"`, `completeExpression` con
  `currentPage >= pagesCount`, `limitPagesFetched: true`, `maxRequests: 50`.
- R5. **Rama nueva**: en esta rama `n8n/` no existe. Todo lo de «Estado previo (r6)» sobre un kit «ya construido» («no
  rehagas lo hecho», «la Tarea 2 corrige», «si nada falla en el rojo … continúa») **no aplica**: las Tareas 1 a 3 crean
  todo desde cero, y el rojo de la Tarea 1 es el test fallando porque no existen los workflows.

## Ajustes del kit, ronda 4 (crítica Opus, 10-dic) — mandan sobre todo lo anterior

Los tests de la Tarea 1 ya fijan cada punto; esto es la guía de construcción.

- A1. **Redireccionador abierto cerrado.** El destino del enlace es exactamente el valor validado: en los dos POST,
  `longUrl` = `={{ $('Webhook').first().json.body.url_larga }}` y `findIfExists` = `={{ true }}`; en `POST con slug`,
  `customSlug` = `={{ $('Webhook').first().json.body.slug }}`. Ningún POST lee `$json`, un literal ni otro nodo.
  `Config.dominios_permitidos` = `""` (falla cerrado): mientras el cliente no lo llene, toda solicitud responde 400.
  El README lo dice con la frase «Con `dominios_permitidos` vacío, toda solicitud responde 400».
- A2. **`Switch Slug` literal:** nombre `Switch Slug`, `mode: "expression"`, `numberOutputs: 2`,
  `output: "={{ ($('Webhook').first().json.body.slug ?? '') === '' ? 1 : 0 }}"`. Conexiones: `IF Validar` main[0] →
  solo `Switch Slug`; `Switch Slug` main[0] → `POST con slug`, main[1] → `POST sin slug`. `IF Validar` main[1] →
  `Respond to Webhook` 400. Ambos POST main[0] → `Respond to Webhook` con `shortUrl`; main[1] → `Respond to Webhook`
  502 fijo. Toda ruta del webhook (`responseMode: responseNode`) termina en un `Respond to Webhook`.
- A3. **Webhook:** `path: "shlink-crear-enlace"`, `webhookId` = un UUID v4 nuevo (`node -e
  "console.log(crypto.randomUUID())"`). La seguridad la da `headerAuth` (`shlink-webhook`), no el path. El README explica
  que la URL de producción se lee en el nodo Webhook tras activar el workflow
  (`<n8n>/webhook/shlink-crear-enlace`).
- A4. **`enlaces-por-vencer`**: `sendQuery: true`, `queryParameters.parameters` = `itemsPerPage` =
  `={{ $('Config').first().json.items_por_pagina }}` y `excludePastValidUntil` = `true` (string; el parámetro existe
  en la API v3, ver `https://api-spec.shlink.io/` y `@shlinkio/shlink-js-sdk` `ShlinkShortUrlsListParams`; si la doc
  5.1.7 no lo trae, `bloqueo.md`). `Config.items_por_pagina` = `100`, `Config.dias_aviso` = `7`. Filter con exactamente
  dos condiciones booleanas («is true»: `operator: {type: "boolean", operation: "true", singleValue: true}`,
  `rightValue: ""`), `leftValue` exactos:
  1. `={{ typeof $json.meta?.validUntil === 'string' && DateTime.fromISO($json.meta.validUntil) > $now }}`
  2. `={{ typeof $json.meta?.validUntil === 'string' && DateTime.fromISO($json.meta.validUntil) <= $now.plus({ days: Number($('Config').first().json.dias_aviso) }) }}`
  `settings.timezone: "America/Santiago"`; Schedule `rule.interval[0]` = `{ field: "days", triggerAtHour: 8 }`.
- A5. **YAML de CI**: el bloque de «Ajustes del kit» 5 va **sin la sangría de 3 espacios del markdown**: `name: n8n` en
  la columna 0 (el test lo comprueba).
- A6. **Reglas genéricas que NO aplican a este kit** (lista única): `Config.hora_resumen` (horario fijo 08:00, R3);
  «al menos N» (el README declara el tope 50 × 100 = 5000); todo el modo «ya construido» de «Estado previo» (R5);
  la verificación de `customSlug` vacío y su `bloqueo.md` (reemplazada por R2/A2).
- A7. Tarea 4: el chequeo de atribución busca solo `co-authored-by|generated with|noreply@anthropic|🤖` en los
  mensajes, y aparte que todos los autores sean `git config user.email` (un mensaje puede citar «hallazgos de Copilot»).

## Ajustes del kit, ronda 5 (crítica Opus, 10-dic) — mandan sobre todo lo anterior

- B1. El nodo webhook se llama exactamente `Webhook` (todas las expresiones usan `$('Webhook')`; el test lo fija).
- B2. `enlaces-por-vencer`, cadena exacta por `main[0]`: `Schedule` → `Config` → GET → `Split Out`
  (`fieldToSplitOut: "shortUrls.data"`) → `Filter` → `Aggregate` (`fieldsToAggregate.fieldToAggregate[0]` =
  `{fieldToAggregate: "shortCode", renameField: true, outputFieldName: "ids"}`) → correo. Paginación en
  `options.pagination.pagination`: `paginationMode: "updateAParameterInEachRequest"`,
  `parameters.parameters: [{type: "qs", name: "page", value: "={{ $pageCount + 1 }}"}]`,
  `paginationCompleteWhen: "other"`,
  `completeExpression: "={{ $response.body.shortUrls.pagination.currentPage >= $response.body.shortUrls.pagination.pagesCount }}"`,
  `limitPagesFetched: true`, `maxRequests: 50`.
- B3. Respuestas del webhook (Respond to Webhook 1.1, `respondWith: "json"`): éxito
  `responseBody: "={{ { \"shortUrl\": $json.shortUrl } }}"` (código 200 por defecto); rechazo `options.responseCode: 400`
  y `responseBody: '{"error":"Solicitud no permitida"}'`; error del POST `options.responseCode: 502` y
  `responseBody: '{"error":"Servicio no disponible"}'`.
- B4. **Mínimo privilegio (seguridad):** dos claves. `shlink-crear-api` (Header Auth `X-Api-Key`) solo en `POST con slug`
  y `POST sin slug`, generada con rol `AUTHORED_SHORT_URLS` (`shlink api-key:generate --author-only`; si el cliente usa
  un solo dominio, además `--domain-only=<dominio>`; verificar los flags en la doc de Shlink 5.1.7 y citar la URL):
  si se filtra el secreto del webhook o falla `IF Validar`, la clave expuesta solo crea y ve sus propios enlaces.
  `shlink-api` (sin rol, puede escribir y borrar: riesgo declarado) solo en el GET del aviso, que no está expuesto.
  `kit.json` lista `shlink-api`, `shlink-crear-api`, `shlink-smtp`, `shlink-webhook` (literal de la Tarea 1). El README
  documenta los roles de cada clave, pide para `shlink-webhook` un secreto de cabecera de **al menos 32 bytes**
  aleatorios (`openssl rand -hex 32`) y recomienda limitar la tasa de `/webhook/shlink-crear-enlace` en el proxy
  inverso. El punto 3 de «Ajustes del kit» queda para `shlink-api`.
- B5. **Única fuente de verdad** para este kit: «Ajustes del kit» 1-6 + R1-R5 + A1-A7 + B1-B5 y los tests literales
  de la Tarea 1. Los párrafos genéricos marcados «NO APLICA a este kit» (en «Estado previo (r6)» y «Reglas del carril»)
  no se ejecutan.

## Ajustes del kit, ronda 6 (crítica Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

- C1. **`IF Validar` fijado y probado por comportamiento (seguridad).** El test literal de la Tarea 1 compara
  `leftValue` con el literal de R1 (`String.raw`), fija el operador booleano «is true» y evalúa el cuerpo de R1 con un
  `$` falso: acepta `https://permitido.cl/x`, `https://PERMITIDO.cl:443/x`, slug `''` y `'abc_1-2'`; rechaza
  `http://…`, `https://permitido.cl:443@malo.com/`, `https://malo.com/?permitido.cl`, `https://permitido.cl.malo.com`,
  slug `'a b'`, slug de 65 caracteres, slug `5`, `url_larga` no string y body `null`; con `dominios_permitidos` vacío
  rechaza todo. **Tarea 2:** los JSON se generan con un script `node` que usa `JSON.stringify` (nunca escapados a mano),
  para que `\/` y `\s` de R1 lleguen intactos.
- C2. «Ajustes del kit» 1 ya dice `shlink-crear-api` (B4) en los dos POST; `shlink-api` solo en el GET del aviso.
- C3. `typeVersion` fijas: Set 3.4, HTTP Request 4.2, Webhook 2, IF 2.2, Switch 3.2, Respond to Webhook 1.1, Schedule
  Trigger 1.2, Split Out 1, Filter 2.2, Aggregate 1, Send Email 2.1. Comprobado por el arquitecto el 10-dic en el
  paquete publicado `n8n-nodes-base@2.41.4` (dependencia de `n8n@2.41.5`, la imagen de Hefesto): el arreglo `version` de
  cada nodo incluye esas versiones. El README declara `n8n >= 2.41` y cita `n8n-nodes-base@2.41.4`; el test lo exige.
- C4. El README dice que un slug ocupado (o un `longUrl` que Shlink rechace) responde 502 «Servicio no disponible», con
  cuerpo fijo a propósito para no filtrar información, y que el operador lo ve en la ejecución fallida. Lo exige el test.
- C5. El README exige `AUTO_RESOLVE_TITLES=false` (activarlo abre SSRF: Shlink saldría a buscar el `longUrl`). El test
  rechaza un README que solo nombre la variable.
- C6. El test del README exige `errorWorkflow` y `punycode`.

## Ajustes del kit, ronda 7 (crítica Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

- D1. La Tarea 4 corre además `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` con `verificar.sh`
  (ya agregados a su bloque). Salida 1 = hallazgo alto: se corrige, no se rodea.
- D2. El script generador de C1 vive en `.superpowers/minimax/n8n-shlink-r6/generar.mjs` (ignorado por git, fuera de
  `n8n/`, sin commit). Copia R1 con el mismo `String.raw` del test, nunca lo reescribe.
- D3. Lo que el test del README exige ya en la Tarea 2 (frases sugeridas, una por regex del test «README del kit»):
  `AUTO_RESOLVE_TITLES=false`; «un slug ocupado … responde 502»; `settings.errorWorkflow`; dominios en `punycode`;
  `n8n >= 2.41` y `n8n-nodes-base@2.41.4`; «la clave del aviso solo ve los enlaces que esa clave creó» si es
  author-only y «puede escribir» si no; «Con `dominios_permitidos` vacío, toda solicitud responde 400»; la ruta
  `shlink-crear-enlace`; «`shlink-crear-api` … `AUTHORED_SHORT_URLS`» en la misma línea; «32 bytes»; «limitar la tasa»;
  las dos filas de D7 y las frases de D6.
- D4. El correo de `enlaces-por-vencer` lleva `{{ $('Config').first().json.panel_url }}`, `subject` exactamente
  `Enlaces cortos por vencer` y `options.appendAttribution: false`. El test lo exige.
- D5. `name` de cada workflow: `crear-enlace (Shlink)` y `enlaces-por-vencer (Shlink)`.
- D6. La prueba de R1 es de semántica JS en Node, no de ejecución en n8n 2.41. Importar y ejecutar los workflows en un
  n8n vivo queda **fuera de alcance** (sin Docker en esta tanda). El README lo declara con la frase «no probado en n8n
  vivo» y una sección «Prueba de humo» con los pasos: importar los dos JSON, asignar credenciales, y llamar al webhook
  con tres cuerpos (válido → 200 con `shortUrl`; `https://permitido.cl:443@malo.com/` → 400; sin cabecera → 403).
  El test lo exige.
- D7. La tabla de endpoints del README lleva dos filas para `/rest/v3/short-urls`: una `GET` (aviso) y una `POST`
  (`crear-enlace`). El test lo exige.
- D8. Cita corregida: la versión de Shlink está fijada en `Dockerfile:1` (`FROM shlinkio/shlink:5.1.7@sha256:…`);
  `compose.yaml:26` es solo el tag local. `/rest/health` en `compose.yaml:65` y `AUTO_RESOLVE_TITLES: 'false'` en
  `compose.yaml:56`.

## Fuera de alcance

- Cobros, pagos, facturación (tanda aparte, zona sensible). Tocar la app del kit, su compose o su documentación fuera
  de `n8n/`. Desplegar n8n. Push, PR o merge. Importar o ejecutar los workflows en un n8n vivo (D6).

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `shlink-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Datos de cliente: no

## Sellado forzado (César, 10-dic, ronda extra)

La 7.ª ronda de crítica Opus (autorizada por César el 10-dic) trajo 8 objeciones menores: ninguna abre un fallo de
seguridad ni cambia el diseño. Todas quedan aplicadas en «Ajustes del kit, ronda 7» (D1-D8) y en el test literal:
1. Escáneres `red-team-fuzzer` y `universal-pattern-detector` ausentes en la Tarea 4 → agregados (D1).
2. Ruta del script generador sin fijar → `.superpowers/minimax/n8n-shlink-r6/generar.mjs`, ignorado y sin commit (D2).
3. Lista incompleta de lo que exige el README en la Tarea 2 → enumerada (D3).
4. Enlace al panel sin test → aserciones de `panel_url`, `subject` fijo y `appendAttribution: false` (D4).
5. `name` de los workflows sin fijar → fijados (D5).
6. R1 probado en Node y no en n8n vivo → fuera de alcance declarado; el README lo dice y da la prueba de humo; el
   test lo exige (D6). La seguridad de R1 sigue probada por comportamiento (C1); esto solo es la falta de un ensayo vivo.
7. Una fila de endpoint por método → GET y POST exigidos en el test (D7).
8. Cita imprecisa de `compose.yaml:26` → `Dockerfile:1` (D8).

PLAN_LISTO
