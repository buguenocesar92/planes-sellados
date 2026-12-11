# Plan — workflows n8n del kit hefesto-marketing-mautic-mysql (`n8n-mautic-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `43fbdc2`.

## Diagnóstico

- Kit: `hefesto-marketing-mautic-mysql`. App: Mautic 7.2.1 + MySQL 8.4. API: REST /api con autenticación básica de un usuario API; webhooks nativos. **El kit no documenta la API** (`README.md:1-45` no menciona `/api` ni Basic Auth; `docs/PRODUCTO-Y-STACK.md:14` dice que no se implementó ninguna integración): la activación se documenta en `n8n/README.md` (Tarea 2), sin tocar documentación fuera de `n8n/`. Evidencia: compose.yaml:3,23; `config/nginx.conf:10` fuerza `X-Forwarded-Proto https`. La zona del contenedor es `America/Santiago` (`compose.yaml:41`); Mautic guarda las fechas en UTC.
- El kit no trae carpeta `n8n/`. CI actual: no hay CI: crea `.github/workflows/n8n.yml`.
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
  workflows; la Tarea 3 actualiza el README (modo de deduplicación y versión mínima). (En este kit `n8n/` no existe:
  no aplica. Regla única: si un rojo sale verde, `bloqueo.md` y parar.)
- **r5 (plantilla, 10-dic):** las críticas de Copilot cuenta 2 a los r4 repitieron cuatro fallas de la plantilla, que
  el test nuevo cierra: (1) dedupe permitida en avisos de estado → `kit.json` trae `clase` por aviso y `Remove
  Duplicates` entre ejecuciones solo vale en `clase: nuevo` (que la exige); (2) nodos sueltos → todo nodo se alcanza
  desde un único disparador, un aviso alcanza un `emailSend` y la salida de error llega a `Wait`, correo o respuesta;
  (3) minimización por lista negra → **lista blanca** de campos en el correo (id, estado, fechas, conteos, enlaces;
  Config no cuenta); (4) CI sin `setup-node` → el test comprueba checkout → `setup-node@v4` con Node 22 → `node
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `mautic-api` y sin auth en la query, y
  el README fija `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE` ≤ 168 h. El historial de rondas está en
  «Crítica del plan» (al final); no es instrucción para el constructor.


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

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-marketing-mautic-mysql",
  "app": "Mautic 7.2.1 + MySQL 8.4",
  "credenciales": [
    "mautic-api",
    "mautic-smtp"
  ],
  "workflows": [
    {
      "archivo": "baja-de-contacto.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron cada hora -> correo con id de contacto y canal, sin correo del contacto"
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
      assert.ok(ruta.startsWith('/'), `${n.name}: la URL debe ser {{ Config.url_base }}/ruta, con la query en queryParameters`);
      const fila = filas.find((l) => l.includes(ruta) && /https:\/\/(?!docs\.n8n\.io)/.test(l));
      assert.ok(fila, `README sin fila de endpoint con URL oficial para ${ruta} (${f}: ${n.name})`);
    }
  }
});

test('baja-de-contacto: Config, minimización en origen y filtro de la baja (específico del kit)', () => {
  const w = leer('baja-de-contacto.json');
  const nodo = (nombre) => w.nodes.find((x) => x.name === nombre);
  const asignaciones = (n) => n?.parameters?.assignments?.assignments ?? [];
  const config = nodo('Config');
  assert.ok(config && config.type === 'n8n-nodes-base.set' && Number(config.typeVersion) >= 3.3, 'Config es Set con typeVersion >= 3.3');
  assert.ok(asignaciones(config).length > 0, 'Config usa assignments.assignments (no values de Set v2)');
  const contacto = nodo('Contacto');
  assert.ok(contacto && contacto.type === 'n8n-nodes-base.set', 'falta el Set «Contacto»');
  assert.ok(!contacto.parameters?.includeOtherFields, 'Contacto: includeOtherFields apagado');
  assert.deepEqual(asignaciones(contacto).map((a) => a.name).sort(), ['id', 'tipo'], 'Contacto: exactamente id y tipo');
  assert.equal(asignaciones(contacto).find((a) => a.name === 'id').value, '={{ $json.id }}', 'Contacto.id = {{ $json.id }}');
  const tipo = String(asignaciones(contacto).find((a) => a.name === 'tipo').value);
  assert.match(tipo, /\$json\.doNotContact\b/, 'Contacto.tipo lee doNotContact');
  assert.match(tipo, /\.channel\b/, 'Contacto.tipo lee .channel');
  for (const m of tipo.matchAll(/\$json\.([A-Za-z_]+)/g)) assert.equal(m[1], 'doNotContact', `Contacto.tipo solo lee doNotContact, no ${m[1]}`);
  // Cadena exacta de la Tarea 2: exactamente estos nodos, cada uno sale solo hacia el siguiente, sin ramas.
  const cadena = ['Schedule Trigger', 'Config', 'Contactos modificados', 'Lista', 'Split Out', 'Baja en la ventana', 'Contacto', 'Aggregate', 'Hay bajas', 'Aviso de bajas'];
  assert.deepEqual(w.nodes.map((x) => x.name).sort(), [...cadena].sort(), 'los nodos son exactamente los de la cadena de la Tarea 2');
  assert.deepEqual(Object.keys(w.connections).sort(), cadena.slice(0, -1).sort(), 'solo los nodos de la cadena (menos el correo) tienen conexiones');
  for (let k = 0; k < cadena.length - 1; k++) {
    assert.deepEqual((w.connections[cadena[k]]?.main?.[0] ?? []).map((c) => c.node), [cadena[k + 1]], `${cadena[k]} → ${cadena[k + 1]} (salida principal, sin ramas)`);
    assert.deepEqual((w.connections[cadena[k]]?.main ?? []).slice(1).flat().filter(Boolean), [], `${cadena[k]}: ninguna otra salida conectada (la falsa de «Hay bajas» queda vacía)`);
  }
  // typeVersion fijadas, comprobadas en n8n-nodes-base@1.64.0 (dist/nodes/*: defaultVersion o version[]).
  const TIPO = { 'Schedule Trigger': ['scheduleTrigger', 1.2], Config: ['set', 3.4], 'Contactos modificados': ['httpRequest', 4.2], Lista: ['set', 3.4], 'Split Out': ['splitOut', 1], 'Baja en la ventana': ['filter', 2.2], Contacto: ['set', 3.4], Aggregate: ['aggregate', 1], 'Hay bajas': ['if', 2.2], 'Aviso de bajas': ['emailSend', 2.1] };
  for (const [nombre, [t, v]] of Object.entries(TIPO)) {
    assert.equal(nodo(nombre)?.type, `n8n-nodes-base.${t}`, `${nombre}: tipo n8n-nodes-base.${t}`);
    assert.equal(Number(nodo(nombre)?.typeVersion), v, `${nombre}: typeVersion ${v}`);
  }
  assert.equal(nodo('Split Out').parameters?.fieldToSplitOut, 'lista', 'Split Out separa el campo lista');
  // Disparador cada 1 hora en el minuto 0, igual a ventana_horas (si no, se pierden horas o se repiten avisos).
  assert.deepEqual(nodo('Schedule Trigger').parameters?.rule?.interval, [{ field: 'hours', hoursInterval: 1, triggerAtMinute: 0 }], 'Schedule Trigger: rule.interval = [{ field: hours, hoursInterval: 1, triggerAtMinute: 0 }]');
  const cfg = Object.fromEntries(asignaciones(config).map((a) => [a.name, a.value]));
  assert.deepEqual(Object.keys(cfg).sort(), ['aviso_para', 'limite', 'url_base', 'ventana_horas'], 'Config: exactamente url_base, aviso_para, ventana_horas y limite');
  assert.equal(cfg.url_base, 'https://REEMPLAZAR', 'Config.url_base');
  assert.equal(cfg.aviso_para, 'REEMPLAZAR@example.cl', 'Config.aviso_para');
  assert.equal(cfg.ventana_horas, 1, 'Config.ventana_horas es el número 1 (igual al intervalo del disparador)');
  assert.ok(Number.isInteger(cfg.limite) && cfg.limite >= 1 && cfg.limite <= 100, 'Config.limite es un entero entre 1 y 100 (máximo confirmado en 1a; si la doc da un máximo menor, ese)');
  // Filter: una sola condición booleana «es verdadero» con la expresión en leftValue.
  const fc = nodo('Baja en la ventana').parameters?.conditions ?? {};
  assert.equal((fc.conditions ?? []).length, 1, 'Filter: exactamente una condición');
  assert.equal(fc.combinator, 'and', 'Filter: combinator and');
  assert.equal(fc.conditions?.[0]?.operator?.type, 'boolean', 'Filter: operador booleano');
  assert.equal(fc.conditions?.[0]?.operator?.operation, 'true', 'Filter: operación «is true»');
  assert.match(String(fc.conditions?.[0]?.leftValue ?? ''), /^=\{\{[\s\S]*doNotContact[\s\S]*\}\}$/, 'Filter: la expresión va en leftValue');
  // IF «Hay bajas»: ids.length > 0.
  const ic = nodo('Hay bajas').parameters?.conditions ?? {};
  assert.equal((ic.conditions ?? []).length, 1, 'Hay bajas: exactamente una condición');
  assert.match(String(ic.conditions?.[0]?.leftValue ?? ''), /^=\{\{\s*\$json\.ids\.length\s*\}\}$/, 'Hay bajas: leftValue = {{ $json.ids.length }}');
  assert.deepEqual([ic.conditions?.[0]?.operator?.type, ic.conditions?.[0]?.operator?.operation, Number(ic.conditions?.[0]?.rightValue)], ['number', 'gt', 0], 'Hay bajas: número > 0');
  // Correo sin la atribución de n8n (emailSend 2.1 la agrega por defecto: send.operation.js, nodeVersion >= 2.1).
  assert.equal(nodo('Aviso de bajas').parameters?.options?.appendAttribution, false, 'Aviso de bajas: options.appendAttribution = false');
  const agregados = nodo('Aggregate').parameters?.fieldsToAggregate?.fieldToAggregate ?? [];
  assert.deepEqual(agregados.map((c) => [c.fieldToAggregate, c.renameField ? c.outputFieldName : c.fieldToAggregate]), [['id', 'ids'], ['tipo', 'tipo']], 'Aggregate: id → ids y tipo → tipo');
  assert.match(JSON.stringify(nodo('Aviso de bajas').parameters ?? {}), /\$json\.ids\.join\(/, 'el correo lista los ids con $json.ids.join(...)');
  const lista = nodo('Lista');
  assert.ok(lista && lista.type === 'n8n-nodes-base.set' && !lista.parameters?.includeOtherFields, 'falta el Set «Lista» sin includeOtherFields');
  assert.deepEqual(asignaciones(lista).map((a) => a.name), ['lista'], 'Lista: exactamente el campo lista');
  assert.match(String(asignaciones(lista)[0]?.value ?? ''), /^=\{\{\s*Object\.values\(\s*\$json\.contacts\s*\?\?\s*\{\s*\}\s*\)\s*\}\}$/, 'Lista = {{ Object.values($json.contacts ?? {}) }}');
  for (const a of asignaciones(lista)) for (const m of String(a.value).matchAll(/\$json\.([A-Za-z_]+)/g)) assert.equal(m[1], 'contacts', `Lista solo lee $json.contacts, no ${m[1]}`);
  const filtro = JSON.stringify(nodo('Baja en la ventana')?.parameters ?? {});
  assert.match(filtro, /doNotContact/, 'el Filter mira doNotContact');
  assert.match(filtro, /\.(date_added|dateAdded)\b/, 'el Filter compara la fecha del DNC (nombre confirmado en la doc)');
  assert.match(filtro, /\.reason\b/, 'el Filter exige el motivo de la baja');
  assert.doesNotMatch(filtro, /(^|[^A-Za-z_.$])(inicio|fin)\b(?!\s*:)/, 'el Filter no usa variables sueltas inicio/fin');
  const http = w.nodes.find((x) => x.type === 'n8n-nodes-base.httpRequest');
  const q = Object.fromEntries((http?.parameters?.queryParameters?.parameters ?? []).map((x) => [x.name, String(x.value)]));
  assert.equal(q.orderBy, 'id', 'paginación estable: orderBy=id');
  assert.equal(q.orderByDir, 'asc', 'paginación estable: orderByDir=asc');
  assert.equal(http?.parameters?.sendQuery, true, 'sendQuery: true (sin eso n8n no manda queryParameters)');
  assert.equal(http?.parameters?.genericAuthType, 'httpBasicAuth', 'HTTP: genericAuthType httpBasicAuth');
  assert.deepEqual(Object.keys(http?.credentials ?? {}), ['httpBasicAuth'], 'HTTP: solo la credencial httpBasicAuth');
  assert.notEqual(http?.parameters?.options?.response?.response?.fullResponse, true, 'HTTP: sin fullResponse (el cuerpo quedaría en body y Lista no vería contacts)');
  assert.match(q.limit ?? '', /^=\{\{\s*\$\('Config'\)\.first\(\)\.json\.limite\s*\}\}$/, 'limit = {{ Config.limite }} (sin él Mautic usa 30 y la parada corta en la primera página)');
  assert.equal(q.minimal, undefined, 'sin minimal: la respuesta debe conservar doNotContact');
  assert.equal(q.start, undefined, 'start va en la paginación, no en queryParameters');
  assert.match(q['where[0][col]'] ?? '', /^date_?modified$/i, 'where[0][col] es la fecha de modificación (nombre confirmado en 1a)');
  assert.equal(q['where[0][expr]'], 'gte', 'where[0][expr] = gte (sin límite superior)');
  assert.match(q['where[0][val]'] ?? '', /startOf\(\s*'hour'\s*\)\.minus\(\s*\{\s*hours:\s*\$\('Config'\)\.first\(\)\.json\.ventana_horas\s*\}\s*\)\.toFormat\(\s*'yyyy-MM-dd HH:mm:ss'\s*\)/, 'where[0][val] = inicio de la ventana en UTC, formato yyyy-MM-dd HH:mm:ss');
  const pag = http?.parameters?.options?.pagination?.pagination ?? {};
  assert.equal(pag.paginationMode, 'updateAParameterInEachRequest', 'paginación: Update a Parameter in Each Request');
  assert.equal(pag.paginationCompleteWhen, 'other', 'paginación: parada por expresión');
  assert.match(String(pag.completeExpression ?? ''), /Object\.keys\(\s*\$response\.body\.contacts[\s\S]*\.json\.limite/, 'parada: menos contactos que Config.limite');
  assert.ok((pag.parameters?.parameters ?? []).some((p) => p.name === 'start' && p.type === 'qs' && /\$pageCount\s*\*\s*\$\('Config'\)\.first\(\)\.json\.limite/.test(String(p.value))), 'paginación: start = $pageCount * Config.limite');
  for (const [nombre, x] of [['Baja en la ventana', filtro], ['Contacto.tipo', tipo]]) {
    assert.match(x, /\[\s*1\s*,\s*3\s*\]\.includes\(\s*Number\(\s*d\.reason\s*\)\s*\)/, `${nombre}: motivo de baja [1, 3].includes(Number(d.reason))`);
    assert.doesNotMatch(x, /reason\)?\s*[!=]==?\s*['"]?2\b/, `${nombre}: el rebote (2) no es baja`);
    assert.match(x, /startOf\(\s*'hour'\s*\)\.minus\(\s*\{\s*hours:\s*\$\('Config'\)\.first\(\)\.json\.ventana_horas/, `${nombre}: límite inferior de la ventana`);
    assert.match(x, /<\s*\$now\.toUTC\(\)\.startOf\(\s*'hour'\s*\)/, `${nombre}: límite superior de la ventana (exclusivo)`);
    assert.match(x, /DateTime\.(fromISO\(\s*d\.(date_added|dateAdded)\s*\)|fromSQL\(\s*d\.(date_added|dateAdded)\s*,\s*\{\s*zone:\s*'utc'\s*\}\s*\))/, `${nombre}: la fecha del DNC se lee con fromISO (ISO con offset) o fromSQL(..., { zone: 'utc' })`);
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

Verificación (rojo esperado: el test revienta al cargarse con `ENOENT ... n8n/workflows`, porque la carpeta aún no existe; el rojo de aserción real lo da la mutación de control de la Tarea 2):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

## Tarea 2 — Workflows y CI

- `n8n/workflows/baja-de-contacto.json` (aviso, `clase: estado`). **Cadena exacta:**

  `Schedule Trigger` (`"rule": {"interval": [{"field": "hours", "hoursInterval": 1, "triggerAtMinute": 0}]}`) → `Config` (Set, solo literales: `url_base: https://REEMPLAZAR`,
  `aviso_para: REEMPLAZAR@example.cl`, `ventana_horas: 1`, `limite: <valor confirmado ≤ máximo documentado, p. ej. 100>`)
  → `HTTP Request` «Contactos modificados» → `Set` «Lista» → `Split Out` (`lista`) → `Filter` «Baja en la ventana»
  → `Set` «Contacto» → `Aggregate` → `IF` «Hay bajas» (`{{ $json.ids.length }} > 0`; salida falsa vacía) → `emailSend`
  «Aviso de bajas». Los nombres de nodo son **exactamente** estos (`Schedule Trigger`, `Config`, `Contactos
  modificados`, `Lista`, `Split Out`, `Baja en la ventana`, `Contacto`, `Aggregate`, `Hay bajas`, `Aviso de bajas`),
  sin otros nodos, y con estas `typeVersion` (medidas en `n8n-nodes-base@1.64.0`, `dist/nodes/*`): scheduleTrigger
  1.2, set 3.4, httpRequest 4.2, splitOut 1, filter 2.2, aggregate 1, if 2.2, emailSend 2.1. La tabla de nodos del
  README usa esas mismas versiones y `n8n >= 1.64` con evidencia `n8n-nodes-base@1.64.0`. El test del kit lo exige.

  1. **Antes de construir, confirmar** en la doc oficial de la API de Mautic (https://developer.mautic.org/#contacts o
     la de Mautic 7) o en el código de Mautic 7.2.1: (a) la sintaxis `where` de `GET /api/contacts`; (b) que la
     respuesta es `{"total": N, "contacts": {"<id>": {...}}}` (objeto indexado por id; `[]` si no hay resultados);
     (c) si registrar un DNC actualiza `date_modified` del contacto, si la respuesta **del listado** `GET /api/contacts`
     (no solo la de `/api/contacts/{id}`) incluye `doNotContact[]` con `reason`, `channel` y la fecha (evidencia:
     `archivo:línea` de los grupos de serialización que usa el listado en `LeadApiController` de Mautic 7.2.1), si la
     API serializa la fecha del DNC
     (`doNotContact[].date_added` o `dateAdded`) **y en qué formato**: si trae `T` y offset (ISO 8601), el `Filter` y
     `Contacto.tipo` usan `DateTime.fromISO(d.<F>)`; si es `Y-m-d H:i:s` sin zona, usan
     `DateTime.fromSQL(d.<F>, { zone: 'utc' })` (con `fromISO` una fecha sin `T` sería inválida y nunca habría aviso,
     sin error); (d) que `where[0][val]` se compara **tal cual** contra la columna en UTC (sin convertir desde la zona
     del usuario API ni la de PHP, `America/Santiago`, `compose.yaml:41`). La evidencia de (a)-(d) (URL o
     `archivo:línea` del código de Mautic 7.2.1) va al README. **Si (c) o (d) no se puede confirmar**, el
     kit quedaría sin workflows y el test exige al menos uno (`kit.workflows.length > 0`): el constructor **se
     detiene**, registra `BLOQUEADO: 1c/1d sin confirmar` con la URL consultada en `bloqueo.md` y **no** commitea la
     Tarea 2 (nada de entregar un kit vacío). **Si se registra `BLOQUEADO`, las Tareas 3 y 4 tampoco se ejecutan**:
     se reporta el bloqueo con `bloqueo.md` y el commit de la Tarea 1 queda solo en la rama local (sin push).
  2. **HTTP:** `"method": "GET"`, `"url": "={{ $('Config').first().json.url_base }}/api/contacts"` (con el `=`), `authentication: genericCredentialType`,
     `genericAuthType: httpBasicAuth`, credencial `{"httpBasicAuth": {"name": "mautic-api"}}`. La query va **solo**
     en `sendQuery: true` + `queryParameters` (nunca concatenada en la URL), con los nombres que confirme 1a
     (forma esperada: `where[0][col]=date_modified`, `where[0][expr]=gte`, `where[0][val]=`
     `{{ $now.toUTC().startOf('hour').minus({ hours: $('Config').first().json.ventana_horas }).toFormat('yyyy-MM-dd HH:mm:ss') }}`),
     `limit = {{ $('Config').first().json.limite }}`, `orderBy=id`, `orderByDir=asc` (paginación estable). **Sin
     límite superior** en la consulta (para no perder contactos modificados entre el fin de la ventana y la hora real
     de la ejecución). **Prohibido `minimal`** (el test lo exige: la respuesta tiene que conservar `doNotContact`).
  3. **Ventana fija, sin hueco ni solape, en UTC:** `fin = $now.toUTC().startOf('hour')`,
     `inicio = fin.minus({ hours: $('Config').first().json.ventana_horas })`, intervalo `[inicio, fin)`.
  4. **Paginación nativa con tope:** «Update a Parameter in Each Request», parámetro `{"type": "qs", "name": "start", "value": ...}`, `start =
     {{ $pageCount * $('Config').first().json.limite }}`; parada
     `{{ Object.keys($response.body.contacts ?? {}).length < $('Config').first().json.limite }}`;
     `limitPagesFetched: true`, `maxRequests: 50`.
  5. **`Set` «Lista»** (Include Other Fields desactivado): campo `lista` (array) =
     `"value": "={{ Object.values($json.contacts ?? {}) }}"` (con el `=`); luego `Split Out` de `lista` (la respuesta es un objeto, no un
     arreglo).
  6. **`Filter` «Baja en la ventana»** (con el parser de fecha que fijó 1c: abajo se escribe `fromISO`; si 1c dio
     `Y-m-d H:i:s`, va `DateTime.fromSQL(d.<F>, { zone: 'utc' })` en los dos lugares, aquí y en `Contacto.tipo`) (los límites se escriben completos dentro de la expresión; **prohibidos** los
     nombres sueltos `inicio`/`fin` en cualquier expresión: no existen en n8n y lanzarían `ReferenceError`). Con
     `<F>` = el nombre exacto del campo de fecha del DNC confirmado en 1c (`date_added` o `dateAdded`) y los motivos
     de baja confirmados en la doc (esperado: `1` = se dio de baja, `3` = baja manual; **no** `2` = rebote):
     `{{ ($json.doNotContact ?? []).some(d => [1, 3].includes(Number(d.reason)) && DateTime.fromISO(d.<F>).toUTC() >= $now.toUTC().startOf('hour').minus({ hours: $('Config').first().json.ventana_horas }) && DateTime.fromISO(d.<F>).toUTC() < $now.toUTC().startOf('hour')) }}`
     (un contacto con DNC antiguo modificado por otra razón no cuenta como baja nueva).
  7. **`Set` «Contacto»** (`includeOtherFields` apagado): exactamente `id` = `={{ $json.id }}` y `tipo` =
     `={{ $json.doNotContact.filter(d => <la misma condición de motivo y ventana del punto 6>).map(d => d.channel).join(',') }}`.
     Prohibido copiar `comments`, `reason`, `fields`, correo o nombre del contacto. `Set` «Lista» solo lee
     `$json.contacts`. Todos los `Set` (incluido `Config`) con `typeVersion` 3.4 (`n8n-nodes-base@1.64.0`); el test
     específico del kit lo comprueba.
  8. **`Aggregate`** (Individual Fields): `id` → renombrado `ids`; `tipo` → `tipo` (sin renombrar: `tipos` no está en
     la lista blanca del test).
  9. **Correo:** asunto y cuerpo solo con `{{ $json.ids.join(', ') }}`, `{{ $json.tipo.join(', ') }}` y la ventana (sin
     «al menos N»: tras el `Aggregate` no se sabe si la paginación llegó al tope; esa advertencia va solo en el README);
     `"toEmail": "={{ $('Config').first().json.aviso_para }}"` (con el `=`), `"fromEmail": "REEMPLAZAR@example.cl"`, credencial
     `{"smtp": {"name": "mautic-smtp"}}`, `"options": {"appendAttribution": false}` (emailSend 2.1 agrega por defecto
     «This email was sent automatically with n8n» y un enlace externo; el test lo exige).

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `mautic-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); la Tarea 3 (no esta) escribe en el README cómo asignar el `errorWorkflow` del
cliente tras importar.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI: el repo no tiene CI. Crear `.github/workflows/n8n.yml` **literal**:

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

En `n8n/README.md` (esta tarea) va también la sección **«Activar la API de Mautic»**: en Mautic, Configuración → API
Settings → «API enabled» y «Enable HTTP basic auth» (nombres de la interfaz confirmados en la doc de Mautic 7, con su
URL); un usuario API **dedicado** con un rol que tenga **solo** «Contacts → View Others» (`lead:leads:viewother`)
**más el permiso de acceso a la API que exija Mautic 7** (confirmar su nombre exacto en la doc o en el código de
Mautic 7.2.1, p. ej. una sección «API» del rol; escribir en el README la frase literal `permiso de acceso a la API`
con ese nombre y su URL o `archivo:línea`; si Mautic 7 no exige ninguno, escribir `permiso de acceso a la API: no
existe en Mautic 7` con la evidencia), sin editar, borrar ni otros módulos (con `viewown` el workflow solo vería los contactos propios del usuario API y no
encontraría bajas, sin error); que la respuesta de la API trae todos los campos personales del contacto, pero
`saveData*: none` evita guardarlos en n8n; y que solo se usa por HTTPS (Basic Auth por HTTP expone la credencial). Además, literal: `Basic Auth se habilita para
todos los usuarios` de la instancia (no solo para el usuario API): `/api/*` queda expuesto a fuerza bruta sobre
cualquier cuenta, incluida la de administración, y `config/nginx.conf` no limita intentos. Recomendación escrita en
el README: limitar `/api` a la IP de origen del n8n del cliente o con `limit_req` en el proxy (Coolify/Traefik);
es configuración de la app, **fuera de esta rama** (no se toca `config/` ni el compose).

**Mutación de control (rojo de aserción real), después del commit de esta tarea:** copiar `n8n/` y
`.github/workflows/n8n.yml` a un directorio temporal fuera del repo, poner `"active": true` en la copia del workflow y
comprobar que el test de la copia falla. Tres mutaciones, cada una con su propio `--rojo`: `"active": true`, el
`emailSend` con ` {{ $json.city }}` **agregado** a su texto (campo fuera de las dos listas; el rojo solo vale si la
salida trae «fuera de la lista blanca») y el `Filter` cambiado a `n8n-nodes-base.code` (lista de tipos).
No se commitea nada de la copia.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 2 'for s in "Activar la API de Mautic" "lead:leads:viewother" "permiso de acceso a la API" "HTTPS" "Basic Auth se habilita para todos los usuarios"; do grep -qF -- "$s" n8n/README.md || { echo "README sin: $s"; exit 1; }; done'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 2 'T=$(mktemp -d "$HOME/.cache/n8n-nb.XXXXXX"); npm pack --silent --pack-destination "$T" n8n-nodes-base@1.64.0 >/dev/null && tar xzf "$T/n8n-nodes-base-1.64.0.tgz" -C "$T" || { rm -rf "$T"; echo "sin paquete"; exit 1; }; N="$T/package/dist/nodes"; ok=1; chk(){ grep -qE "$2" "$N/$1" || { echo "falta $2 en $1"; ok=0; }; }; chk Schedule/ScheduleTrigger.node.js "version: \[1, 1\.1, 1\.2\]"; chk Set/v2/SetV2.node.js "version: \[3, 3\.1, 3\.2, 3\.3, 3\.4\]"; chk HttpRequest/V3/HttpRequestV3.node.js "version: \[3, 4, 4\.1, 4\.2\]"; chk Transform/SplitOut/SplitOut.node.js "version: 1,"; chk Filter/V2/FilterV2.node.js "version: \[2, 2\.1, 2\.2\]"; chk Transform/Aggregate/Aggregate.node.js "version: 1,"; chk If/V2/IfV2.node.js "version: \[2, 2\.1, 2\.2\]"; chk EmailSend/v2/EmailSendV2.node.js "version: \[2, 2\.1\]"; chk EmailSend/v2/send.operation.js "appendAttribution"; rm -rf "$T"; test "$ok" = 1'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; sed -i -E "s/\"active\": *false/\"active\": true/" "$T"/n8n/workflows/*.json; if grep -q "\"active\": true" "$T"/n8n/workflows/*.json; then node --test "$T/n8n/test/workflows.test.mjs"; r=$?; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)if(n.type==="n8n-nodes-base.emailSend")n.parameters.text=(n.parameters.text??"")+" {{ $json.city }}";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; if grep -q json.city "$f"; then node --test "$T/n8n/test/workflows.test.mjs" > "$T/o" 2>&1; r=$?; cat "$T/o"; grep -q "fuera de la lista blanca" "$T/o" || { echo "el rojo no vino de la lista blanca"; r=0; }; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 2 --rojo 'T=$(mktemp -d "$HOME/.cache/n8n-mutacion.XXXXXX"); mkdir -p "$T/.github/workflows"; cp -r n8n "$T/"; cp .github/workflows/n8n.yml "$T/.github/workflows/"; f="$T/n8n/workflows/baja-de-contacto.json"; node -e '\''const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f,"utf8"));for(const n of w.nodes)if(n.name==="Baja en la ventana")n.type="n8n-nodes-base.code";fs.writeFileSync(f,JSON.stringify(w))'\'' "$f"; if grep -q nodes-base.code "$f"; then node --test "$T/n8n/test/workflows.test.mjs"; r=$?; else echo "mutacion no aplicada"; r=0; fi; rm -rf "$T"; exit $r'
```

## Tarea 3 — README

La Tarea 2 escribe en el README solo lo que el test y su verificación exigen (tablas, retención, versión, credenciales,
Descartados, licencia y «Activar la API de Mautic»); las frases específicas de abajo se escriben **en esta tarea**,
después del rojo. Regla única para todo el plan: **si un rojo sale verde, `bloqueo.md` con la salida y parar** (no
se borra texto para forzar el rojo).

Específico de este kit (además de lo general de abajo):
- `mautic-smtp` es una credencial SMTP **de n8n del cliente** para avisos internos: una cuenta o clave **distinta** del
  `MAILER_DSN` de Mautic (`compose.yaml:33`), para no compartir la credencial de envío masivo con n8n; con permisos
  solo de envío si el proveedor lo permite.
- Las fechas se comparan en UTC (Mautic guarda en UTC; el contenedor corre en `America/Santiago`, `compose.yaml:41`).
- Más de 50 × `limite` contactos modificados en una hora se truncan (tope de paginación): **solo** el README lo
  advierte (el correo no puede saberlo).
- La consulta no tiene límite superior y compara `date_modified` con `yyyy-MM-dd HH:mm:ss` en UTC.
- Entrega como máximo una vez: una caída de n8n más larga que la ventana pierde ese resumen.
- En «qué reemplazar en Config», literal: `ventana_horas debe ser igual al intervalo del Schedule Trigger en horas`
  (si se cambia a 24 para un resumen diario, también el disparador pasa a cada 24 h; si no, cada baja se avisa varias
  veces o quedan huecos).
- Límite conocido, literal: `Con paginación por offset, un contacto modificado mientras se recorren las páginas puede
  desplazar a otro y omitir un aviso`; la alternativa (límite superior fijo en la hora del disparador) pierde los
  contactos que se vuelven a modificar después, por eso no se usa.
- Las frases que comprueba la verificación (cada una tal cual, en una sola línea del README): `MAILER_DSN`, `UTC`,
  `errorWorkflow`, `como máximo una vez`, `50 × limite`, `ventana_horas debe ser igual al intervalo del Schedule
  Trigger`, `paginación por offset`.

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
# Rojo, ANTES de escribir la prosa de esta tarea (sale 1 solo si NINGUNA frase específica está todavía; `UTC` no
# entra en el rojo porque la Tarea 2 puede nombrarla en la evidencia de 1d):
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 3 --rojo 'n=0; for s in "MAILER_DSN" "errorWorkflow" "como máximo una vez" "50 × limite" "ventana_horas debe ser igual al intervalo del Schedule Trigger" "paginación por offset"; do grep -qF -- "$s" n8n/README.md && { echo "ya estaba: $s"; n=$((n+1)); }; done; test "$n" -eq 0 && exit 1 || exit 0'
# Verde, después (mismo comando sin --rojo):
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 3 'for s in "MAILER_DSN" "UTC" "errorWorkflow" "como máximo una vez" "50 × limite" "ventana_horas debe ser igual al intervalo del Schedule Trigger" "paginación por offset"; do grep -qF -- "$s" n8n/README.md || { echo "README sin: $s"; exit 1; }; done'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
```

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 final 'bash -c "! git log 43fbdc2..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Fuera de alcance

- Fijar `actions/checkout` y `actions/setup-node` por SHA: **decisión aceptada** dejarlos en `@v4` (el test del
  contrato busca `setup-node@v4`; el workflow solo tiene `contents: read` y no maneja secretos). Riesgo menor de
  cadena de suministro, anotado.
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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `mautic-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

Ronda r5.1 a la medida (10-dic, Opus vía `sellar`, carril c17): 10 objeciones, todas incorporadas: diagnóstico sin
la afirmación falsa sobre el README y sección «Activar la API de Mautic»; cadena exacta con `Set` «Contacto»
(`id`, `tipo`) y `Aggregate` dentro de la lista blanca; `Set` «Lista» con `Object.values` antes de `Split Out`;
confirmación de `date_modified`/`date_added` o «Descartados», más `Filter` por `date_added` en la ventana; ventana fija
en UTC y query solo en `queryParameters`; el test exige ruta que empiece con `/` (ya no se salta); CI literal;
paginación por `start` con parada y tope; `mautic-smtp` distinta del `MAILER_DSN`; rojo de la Tarea 1 descrito y
mutación de control con `--rojo` en la Tarea 2.
Ronda 2 (10-dic, Opus): 12 objeciones, todas incorporadas: límites completos en el `Filter` (sin `inicio`/`fin`
sueltos); `where` con formato `yyyy-MM-dd HH:mm:ss` UTC y sin límite superior; nombre del campo de fecha confirmado y
comprobado por el test; sin `minimal` y `orderBy=id asc`; baja = motivo 1 o 3 en la ventana (también en `tipo`); si
1c no se confirma, el constructor se detiene; sin «al menos N» en el correo; test específico del kit para
`Contacto`, `Lista`, `Config` (Set ≥ 3.3 con assignments) y el `Filter`; permiso `lead:leads:viewother`; dos
mutaciones más; acciones de CI sin SHA como decisión escrita.

Ronda 3 (10-dic, Opus): 8 objeciones, todas incorporadas y comprobadas por el arquitecto (regex probadas con
`node` contra la expresión literal del punto 6, contra `[1, 2, 3]`, contra `some(d => d.reason && d.dateAdded)` y
contra `<=`/`>`): mutación de la lista blanca con `$json.city` (fuera de ambas listas); el test específico fija motivo
`[1, 3]`, rebote excluido y los dos límites de la ventana en `Filter` y `Contacto.tipo`; el test fija `where` (col
`date_modified`, `gte`, valor con formato UTC), sin `minimal`, sin `start` en la query y `start = $pageCount × limite`
en la paginación; la Tarea 3 tiene rojo y verde con frases literales (y la Tarea 2 verifica «Activar la API»);
`ventana_horas` acoplada al disparador y el límite de la paginación por offset escritos; `=` en `url` y `toEmail`;
`BLOQUEADO` detiene también las Tareas 3 y 4.
Ronda 4 (10-dic, Opus): 9 objeciones, todas incorporadas: el test del kit fija la cadena exacta por `connections`
(nodos y nombres exactos, sin ramas), `fieldToSplitOut`, el `Aggregate` y `$json.ids.join(` en el correo; `sendQuery`,
`limit`, modo y parada de la paginación; `Lista` con su única asignación; 1c confirma el formato de la fecha del DNC y
el test exige `fromISO` o `fromSQL(..., { zone: 'utc' })`; 1d confirma la zona del `where` (si no, `BLOQUEADO`);
permiso de acceso a la API confirmado y comprobado; `errorWorkflow` solo en la Tarea 3 y rojo de la Tarea 3 que falla
solo si ninguna frase está; regla única «rojo verde → `bloqueo.md`» y sin historial mezclado en «Estado previo»;
`typeVersion` fijadas y medidas en `n8n-nodes-base@1.64.0`. El arquitecto corrió el test del kit contra un
`baja-de-contacto.json` conforme de muestra (fuera del repo): `# pass 1`, `# fail 0`.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica de Opus a la medida de este kit (r5.1, 2, 3, 4 y 5, todas el 10-dic). Las 9 objeciones de la
ronda 5 quedaron **resueltas en el plan** antes de sellar; ninguna queda abierta, y se sella con `ARQ_CRITICA_PLAN=0`
por el tope de rondas. El revisor comprueba en el JSON construido:
1. Disparador `{field: hours, hoursInterval: 1, triggerAtMinute: 0}` y `Config` exacto (`ventana_horas` = 1 número,
   `limite` entero 1-100): en el test del kit.
2. `Filter` con una sola condición booleana «is true», `combinator: and`, expresión en `leftValue`: en el test.
3. `IF «Hay bajas»` = `{{ $json.ids.length }}` número `gt` 0: en el test.
4. HTTP sin `fullResponse`, `genericAuthType: httpBasicAuth`, solo credencial `httpBasicAuth`, `start` con
   `type: qs`: en el test y en el punto 4 de la Tarea 2.
5. **Seguridad (Basic Auth para todos los usuarios):** el README lo advierte con frase literal comprobada por grep y
   recomienda limitar `/api` por IP o `limit_req` en el proxy. Cambiar el proxy o la app queda fuera de esta rama
   (regla del carril: no se toca nada fuera de `n8n/`); es decisión pendiente de César para el kit.
6. 1c exige la evidencia del **listado** (`LeadApiController`, grupos de serialización); si no, `BLOQUEADO`.
7. `typeVersion` medidas por el arquitecto en `n8n-nodes-base@1.64.0` (`dist/nodes/*`) y verificadas por el
   constructor con `npm pack` a un temporal (Tarea 2), sin ejecutar nada del paquete.
8. Mutaciones con `node -e` en vez de `jq` (comprobadas por el arquitecto sobre una copia).
9. `appendAttribution: false` en el correo (la opción existe en 1.64.0, `EmailSend/v2/send.operation.js:254-256`, y
   por defecto vale `true` desde 2.1): en el test y en el punto 9 de la Tarea 2.

## Datos de cliente: no

PLAN_LISTO
