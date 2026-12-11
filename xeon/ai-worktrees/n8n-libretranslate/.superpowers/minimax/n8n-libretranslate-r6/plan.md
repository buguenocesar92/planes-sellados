# Plan — workflows n8n del kit hefesto-traducciones-libretranslate (`n8n-libretranslate-r6`)

> 6-dic-2026 (r6: 10-dic, carril c15). Arquitecto y crítico: Claude Opus (`ARQ_CRITICOS=opus`). Fuente de la orden: brief del carril del 10-dic, copiado en
> `.superpowers/minimax/n8n-libretranslate-r6/orden-cesar-10dic.md` («solo Claude Opus + modelos baratos»), que manda sobre la cadena
> Copilot del CLAUDE.md global para esta tanda. Constructor: subagente `implementador-tdd` (Sonnet). Revisor: Claude (`ARQUITECTO_CADENA=claude`).
> r6 = r5.1 regenerado con los comunes de `pendientes-r6.md` (paginación por id descendente y «al menos N» en conteos con tope); el r5 nunca se selló.
> Tanda A de n8n (avisos y sincronizaciones). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `561b2b0`.

## Diagnóstico

- Kit: `hefesto-traducciones-libretranslate`. App: LibreTranslate v1.9.6 + Caddy (Basic Auth). API: REST POST /translate con Basic Auth del gateway y api_key opcional; límite 3000 caracteres. Evidencia (medida 10-dic): imagen `compose.yaml:15`; `LT_LOAD_ONLY: en,es` `compose.yaml:19`;
  `LT_API_KEYS: 'true'` `compose.yaml:21`; `LT_REQ_LIMIT: '30'` `compose.yaml:23`; `LT_CHAR_LIMIT: '3000'` `compose.yaml:24`;
  `docs/API.md:26` (api_key dentro del JSON, Basic Auth y clave en credenciales protegidas).
- TLS: `ops/Caddyfile:2` (`auto_https off`) y `:6` (`:8080`) dejan el TLS al proxy de Coolify; `ops/Caddyfile:7-9` Basic Auth.
  Por eso `Config.base_url` es la URL HTTPS publicada por Coolify, nunca `http://gateway:8080` (el Basic Auth viajaría en claro).
- Crítica Opus r6 (11 objeciones, `critica-plan.md`): 1 api_key → `httpCustomAuth`; 2 inyección → `keypair`, sin `jsonBody`;
  3 límite e idiomas → IF con `typeof`, `Config.max_caracteres`, `Config.idiomas`; 4 `responseMode: responseNode`;
  5 test propio `n8n/test/traducir.test.mjs`; 6 HTTP con `continueErrorOutput` → 502 fijo; 7 README «## Riesgos»;
  8 YAML de CI literal; 9 Tarea 3 con rojo propio (`n8n/test/readme.test.mjs`); 10 esta evidencia; 11 fuente de la orden en la cabecera.
- El kit no trae carpeta `n8n/`. CI actual: no hay CI: crea `.github/workflows/n8n.yml`.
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
- (No aplica a este kit: `n8n/` no existe en la rama; se construye desde cero.) Si `n8n/` ya existe en la rama (kit ya construido), **no rehagas lo hecho**: la Tarea 1 reemplaza solo el test por el
  literal nuevo (conserva `kit.json` si ya cumple el test) y su rojo es el test nuevo fallando; la Tarea 2 corrige los
  workflows; la Tarea 3 actualiza el README (modo de deduplicación y versión mínima). Si nada falla en el rojo porque el
  kit no usa `Remove Duplicates` entre ejecuciones, anexa el comando igual y continúa.
- **r5 (plantilla, 10-dic):** las críticas de Copilot cuenta 2 a los r4 repitieron cuatro fallas de la plantilla, que
  el test nuevo cierra: (1) dedupe permitida en avisos de estado → `kit.json` trae `clase` por aviso y `Remove
  Duplicates` entre ejecuciones solo vale en `clase: nuevo` (que la exige); (2) nodos sueltos → todo nodo se alcanza
  desde un único disparador, un aviso alcanza un `emailSend` y la salida de error llega a `Wait`, correo o respuesta;
  (3) minimización por lista negra → **lista blanca** de campos en el correo (id, estado, fechas, conteos, enlaces;
  Config no cuenta); (4) CI sin `setup-node` → el test comprueba checkout → `setup-node@v4` con Node 22 → `node
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `libretranslate-api` y sin auth en la query, y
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
  nodo con `continueOnFail` ni `neverError`; `onError` es `stopWorkflow` o `continueErrorOutput` solo con la salida de error
  conectada a un Wait, correo o respuesta del webhook (el test lo exige). Ningún secreto, token,
  correo real ni host literal: las URL base y destinatarios van en el nodo Set `Config` como `https://REEMPLAZAR…` y
  `REEMPLAZAR@example.cl`.
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `libretranslate-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `libretranslate-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `libretranslate-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-traducciones-libretranslate",
  "app": "LibreTranslate v1.9.6 + Caddy (Basic Auth)",
  "credenciales": [
    "libretranslate-api",
    "libretranslate-webhook"
  ],
  "workflows": [
    {
      "archivo": "traducir.json",
      "tipo": "sincronizacion",
      "descripcion": "webhook entrante con headerAuth {texto, origen, destino} -> responder {traduccion}"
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

Crear también `n8n/test/traducir.test.mjs` (literal; objeciones 1-6 de la crítica Opus r6):

```js
// Contrato propio de traducir.json (hefesto-traducciones-libretranslate). Corre con
// `node --test n8n/test/traducir.test.mjs`, sin dependencias. Cierra las objeciones de la crítica Opus del r6.
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { join, dirname } from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = join(dirname(fileURLToPath(import.meta.url)), '..');
const w = JSON.parse(readFileSync(join(raiz, 'workflows', 'traducir.json'), 'utf8'));
const deTipo = (t) => w.nodes.filter((n) => n.type === `n8n-nodes-base.${t}`);
const porNombre = (x) => w.nodes.find((n) => n.name === x);
const alcanzables = (desde, bloqueados = new Set()) => {
  const vistos = new Set(desde);
  const cola = [...desde];
  while (cola.length) {
    for (const rama of w.connections?.[cola.shift()]?.main ?? []) {
      for (const c of rama ?? []) if (!vistos.has(c.node) && !bloqueados.has(c.node)) { vistos.add(c.node); cola.push(c.node); }
    }
  }
  return vistos;
};
const asignaciones = () => porNombre('Config')?.parameters?.assignments?.assignments ?? [];
const valorConfig = (k) => asignaciones().find((a) => a.name === k)?.value;
const codigo = (n) => Number(n.parameters?.options?.responseCode ?? n.parameters?.responseCode ?? 200);

test('traducir.json: un solo Webhook POST que responde desde un nodo', () => {
  const wh = deTipo('webhook');
  assert.equal(wh.length, 1, 'exactamente un Webhook');
  assert.equal(wh[0].parameters?.httpMethod, 'POST');
  assert.equal(wh[0].parameters?.responseMode, 'responseNode', 'sin responseMode: responseNode los Respond to Webhook no actúan');
  assert.equal(wh[0].parameters?.authentication, 'headerAuth');
  assert.deepEqual(Object.keys(wh[0].credentials ?? {}), ['httpHeaderAuth']);
  assert.equal(wh[0].credentials.httpHeaderAuth.name, 'libretranslate-webhook');
  assert.match(String(wh[0].parameters?.path ?? ''), /^REEMPLAZAR/);
});

test('traducir.json: Config con base_url https, max_caracteres 3000, idiomas en,es y sin api_key', () => {
  assert.match(String(valorConfig('base_url') ?? ''), /^https:\/\/REEMPLAZAR/, 'base_url es la URL HTTPS publicada (nunca http://gateway:8080)');
  assert.equal(Number(valorConfig('max_caracteres')), 3000);
  assert.equal(valorConfig('idiomas'), 'en,es');
  for (const a of asignaciones()) assert.doesNotMatch(String(a.name), /api_?key|^key$|token/i, `Config.${a.name}: la api_key va en la credencial httpCustomAuth`);
  const tipoDe = (k) => asignaciones().find((a) => a.name === k)?.type;
  assert.equal(tipoDe('max_caracteres'), 'number');
  assert.equal(tipoDe('base_url'), 'string');
  assert.equal(tipoDe('idiomas'), 'string');
  assert.doesNotMatch(String(valorConfig('base_url')), /\/$/, 'base_url sin / final');
});

test('traducir.json: un solo HTTP POST a /translate con httpCustomAuth y cuerpo por pares (sin jsonBody)', () => {
  const http = deTipo('httpRequest');
  assert.equal(http.length, 1, 'exactamente un HTTP Request');
  const p = http[0].parameters ?? {};
  assert.equal(p.method, 'POST');
  assert.match(String(p.url ?? ''), /^=\{\{\s*\$\(['"]Config['"]\)\.first\(\)\.json\.base_url\s*\}\}\/translate$/);
  assert.equal(p.authentication, 'genericCredentialType');
  assert.equal(p.genericAuthType, 'httpCustomAuth');
  assert.deepEqual(Object.keys(http[0].credentials ?? {}), ['httpCustomAuth']);
  assert.equal(http[0].credentials.httpCustomAuth.name, 'libretranslate-api');
  assert.equal(p.sendBody, true);
  assert.equal(p.contentType ?? 'json', 'json');
  assert.equal(p.specifyBody ?? 'keypair', 'keypair', 'cuerpo por pares: un jsonBody armado con texto del usuario admite inyección');
  assert.equal(p.jsonBody, undefined, 'jsonBody prohibido');
  const pares = (p.bodyParameters?.parameters ?? []).map((x) => x.name).sort();
  assert.deepEqual(pares, ['format', 'q', 'source', 'target']);
  assert.equal((p.bodyParameters.parameters.find((x) => x.name === 'format') ?? {}).value, 'text');
  for (const x of p.bodyParameters.parameters) assert.doesNotMatch(String(x.name), /api_?key|token|^key$/i);
  const val = (k) => p.bodyParameters.parameters.find((x) => x.name === k)?.value;
  assert.equal(val('q'), "={{ $('Webhook').first().json.body.texto }}");
  assert.equal(val('source'), "={{ $('Webhook').first().json.body.origen }}");
  assert.equal(val('target'), "={{ $('Webhook').first().json.body.destino }}");
  assert.equal(Number(p.options?.timeout), 30000, 'timeout del HTTP 30000 ms');
  assert.equal(p.options?.redirect?.redirect?.followRedirects, false, 'sin seguir redirecciones: la credencial no se reenvía a otro host');
});

test('traducir.json: typeVersion fijas por nodo', () => {
  const versiones = { webhook: 2, set: 3.4, if: 2.2, httpRequest: 4.2, respondToWebhook: 1.1 };
  for (const n of w.nodes) {
    const corto = n.type.replace('n8n-nodes-base.', '');
    if (corto === 'stickyNote') continue;
    assert.equal(n.typeVersion, versiones[corto], `${n.name}: typeVersion ${n.typeVersion}, se espera ${versiones[corto]}`);
  }
});

test('traducir.json: ramas exactas de los IF y del HTTP', () => {
  const sale = (nodo, i) => (w.connections?.[nodo]?.main?.[i] ?? []).map((c) => c.node);
  for (const n of ['IF tipo', 'IF largo', 'Traducir', 'Respond 200', 'Respond 400', 'Respond 413', 'Respond 502']) assert.ok(porNombre(n), `falta el nodo ${n}`);
  assert.deepEqual(sale('IF tipo', 0), ['IF largo'], 'IF tipo: verdadero → solo IF largo');
  assert.deepEqual(sale('IF tipo', 1), ['Respond 400'], 'IF tipo: falso → solo Respond 400');
  assert.deepEqual(sale('IF largo', 0), ['Traducir'], 'IF largo: verdadero → solo Traducir');
  assert.deepEqual(sale('IF largo', 1), ['Respond 413'], 'IF largo: falso → solo Respond 413');
  assert.deepEqual(sale('Traducir', 0), ['Respond 200'], 'Traducir: normal → solo Respond 200');
  assert.deepEqual(sale('Traducir', 1), ['Respond 502'], 'Traducir: error → solo Respond 502');
  for (const n of ['IF tipo', 'IF largo', 'Traducir']) assert.equal((w.connections[n]?.main ?? []).length, 2, `${n}: exactamente dos salidas`);
  for (const r of ['Respond 200', 'Respond 400', 'Respond 413', 'Respond 502']) assert.equal(w.connections[r], undefined, `${r}: es terminal`);
  assert.deepEqual(sale('Webhook', 0), ['Config'], 'Webhook → solo Config');
  assert.equal((w.connections.Webhook?.main ?? []).length, 1, 'Webhook: una sola salida');
  assert.deepEqual(sale('Config', 0), ['IF tipo'], 'Config → solo IF tipo');
  assert.equal((w.connections.Config?.main ?? []).length, 1, 'Config: una sola salida');
  for (const n of ['IF tipo', 'IF largo']) {
    const cs = porNombre(n).parameters?.conditions?.conditions ?? [];
    assert.ok(cs.length >= 1, `${n}: sin condiciones`);
    for (const c of cs) assert.match(String(c.leftValue), /^=\{\{/, `${n}: leftValue es una expresión`);
  }
  for (const [n, literal] of [['IF tipo', "={{ typeof $('Webhook').first().json.body?.texto === 'string' && $('Webhook').first().json.body.texto.trim().length > 0 && $('Config').first().json.idiomas.split(',').includes($('Webhook').first().json.body?.origen) && $('Config').first().json.idiomas.split(',').includes($('Webhook').first().json.body?.destino) && $('Webhook').first().json.body.origen !== $('Webhook').first().json.body.destino }}"], ['IF largo', "={{ $('Webhook').first().json.body.texto.length <= $('Config').first().json.max_caracteres }}"]]) {
    const cond = porNombre(n).parameters.conditions;
    assert.equal(cond.conditions.length, 1, `${n}: una sola condición`);
    assert.equal(cond.conditions[0].leftValue, literal, `${n}: leftValue literal del plan`);
    assert.deepEqual(cond.conditions[0].operator, { type: 'boolean', operation: 'true', singleValue: true });
    assert.equal(cond.combinator, 'and', `${n}: combinator and`);
    assert.deepEqual(cond.options, { caseSensitive: true, leftValue: '', typeValidation: 'strict', version: 2 }, `${n}: conditions.options del IF 2.2`);
  }
  const tipo = JSON.stringify(porNombre('IF tipo').parameters);
  assert.match(tipo, /trim\(\)/, 'IF tipo rechaza texto vacío (trim)');
  assert.match(tipo, /!==/, 'IF tipo rechaza origen igual a destino');
  assert.doesNotMatch(tipo, /body\[/, 'IF tipo sin acceso dinámico body[k]');
  assert.match(String(porNombre('Respond 200').parameters?.responseBody ?? ''), /^=\{\{/, 'Respond 200: responseBody es una expresión');
});

test('traducir.json: la fila /translate del README cita la doc oficial de v1.9.6 y la versión mínima es la fijada', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /n8n >= 1\.64\b/);
  assert.match(readme, /n8n-nodes-base@1\.64\.0\b/);
  assert.match(readme, /^\|\s*`?\/translate`?\s*\|\s*https:\/\/github\.com\/LibreTranslate\/LibreTranslate\/blob\/v1\.9\.6\/README\.md/m);
});

test('traducir.json: el HTTP solo se alcanza pasando por el IF de validación', () => {
  const [wh] = deTipo('webhook');
  const [http] = deTipo('httpRequest');
  const ifs = deTipo('if');
  assert.ok(ifs.length >= 1, 'falta el IF de validación');
  const bloqueados = new Set(ifs.map((n) => n.name));
  assert.ok(!alcanzables([wh.name], bloqueados).has(http.name), 'el HTTP se alcanza sin pasar por un IF');
  const validacion = JSON.stringify(ifs.map((n) => n.parameters));
  assert.match(validacion, /typeof[^"]*texto[^"]*string/, 'el IF comprueba que texto sea string');
  assert.match(validacion, /max_caracteres/, 'el IF compara el largo con Config.max_caracteres');
  assert.match(validacion, /idiomas/, 'el IF valida origen y destino contra Config.idiomas');
  assert.match(validacion, /\$\(['\\"]+Webhook['\\"]+\)/, 'el IF lee el cuerpo desde el nodo Webhook (Config no lo arrastra)');
});

test('traducir.json: respuestas 400, 413, 502 y la traducción', () => {
  const resp = deTipo('respondToWebhook');
  const codigos = resp.map(codigo);
  for (const c of [400, 413, 502, 200]) assert.ok(codigos.includes(c), `falta un Respond to Webhook ${c}`);
  const ok = resp.find((n) => codigo(n) === 200);
  assert.match(JSON.stringify(ok.parameters), /traduccion[^}]*translatedText/, 'la respuesta 200 expone translatedText como traduccion');
  const r502 = resp.find((n) => codigo(n) === 502);
  for (const n of resp) assert.equal(n.parameters?.respondWith, 'json', `${n.name}: respondWith json (nunca firstIncomingItem)`);
  assert.equal(porNombre('Respond 400').parameters.responseBody, '{"error":"entrada inválida"}');
  assert.equal(porNombre('Respond 413').parameters.responseBody, '{"error":"texto demasiado largo"}');
  assert.equal(porNombre('Respond 502').parameters.responseBody, '{"error":"traductor no disponible"}');
  const [http] = deTipo('httpRequest');
  assert.equal(http.onError, 'continueErrorOutput', 'un 429/400/5xx de LibreTranslate se responde con 502, no con un 500 genérico');
  const error = (w.connections?.[http.name]?.main?.[1] ?? []).map((c) => c.node);
  assert.ok(alcanzables(error).has(r502.name), 'la salida de error del HTTP llega al 502');
});
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 1 --rojo 'node --test n8n/test/traducir.test.mjs'
# Rojo esperado: ENOENT al cargar n8n/workflows/traducir.json (aún no existe), no una aserción.
```

## Tarea 2 — Workflows y CI

- `n8n/workflows/traducir.json` (sincronizacion), cadena exacta (la exige `n8n/test/traducir.test.mjs`):
  1. `Webhook`: `httpMethod: POST`, `authentication: headerAuth` con la credencial `libretranslate-webhook`,
     `responseMode: responseNode`, `path` = `REEMPLAZAR-ruta-larga-aleatoria`.
  2. `Config` (Set, solo literales, `includeOtherFields: false`): `base_url = https://REEMPLAZAR.example.cl` (`type: string`,
     sin `/` final), `max_caracteres = 3000` (`type: number`), `idiomas = "en,es"` (`type: string`). Nunca `api_key`, `key` ni `token` en Config.
  3. `IF tipo` → si `={{ typeof $('Webhook').first().json.body?.texto === 'string' && $('Webhook').first().json.body.texto.trim().length > 0 && $('Config').first().json.idiomas.split(',').includes($('Webhook').first().json.body?.origen) && $('Config').first().json.idiomas.split(',').includes($('Webhook').first().json.body?.destino) && $('Webhook').first().json.body.origen !== $('Webhook').first().json.body.destino }}`
     es falso → `Respond 400` (`respondToWebhook`, `respondWith: json`, `options.responseCode: 400`, `responseBody` literal
     `{"error":"entrada inválida"}`).
     Sin `body[k]`: las dos comparaciones de idioma van explícitas con `?.` para que un `body` que no es objeto dé 400 y no 500.
  4. `IF largo` → si `={{ $('Webhook').first().json.body.texto.length <= $('Config').first().json.max_caracteres }}` es falso
     → `Respond 413` (`respondWith: json`, `options.responseCode: 413`, `responseBody` literal `{"error":"texto demasiado largo"}`).
  5. `Traducir` (`httpRequest` v4): `method: POST`, `url: ={{ $('Config').first().json.base_url }}/translate`,
     `authentication: genericCredentialType`, `genericAuthType: httpCustomAuth`, credencial `httpCustomAuth: {name: libretranslate-api}`
     (lleva la cabecera Basic del gateway y el `api_key` del cuerpo, ver README), `sendBody: true`, `contentType: json`,
     `specifyBody: keypair`, `bodyParameters` exactamente `q` = `={{ $('Webhook').first().json.body.texto }}`,
     `source` = `={{ $('Webhook').first().json.body.origen }}`, `target` = `={{ $('Webhook').first().json.body.destino }}`,
     `format` = `text`. Prohibido `jsonBody`. `options.timeout: 30000` (`LT_THREADS: '1'`, `compose.yaml:26`, encola) y
     `options.redirect.redirect.followRedirects: false` (la credencial no se reenvía a otro host; como `docs/API.md:17`).
     `onError: continueErrorOutput`: la salida de error va a `Respond 502` (`respondWith: json`, `options.responseCode: 502`,
     `responseBody` literal `{"error":"traductor no disponible"}`; nunca `firstIncomingItem`, que devolvería el ítem de error, sin detalle de la API: cubre 429 de `LT_REQ_LIMIT`, 400 y 5xx).
  6. `Respond 200`: `respondWith: json`, `responseBody: ={{ { "traduccion": $json.translatedText } }}`.
  Versiones y formas fijas (las afirma el test): Webhook `typeVersion: 2` con `credentials: { httpHeaderAuth: { name: "libretranslate-webhook" } }`;
  Set 3.4; IF 2.2 con `parameters` exactamente `{ conditions: { options: { caseSensitive: true, leftValue: "",
  typeValidation: "strict", version: 2 }, conditions: [{ id: "<uuid v4 propio de cada IF>", leftValue: "={{ … }}",
  rightValue: "", operator: { type: "boolean", operation: "true", singleValue: true } }], combinator: "and" },
  options: {} }` (`version: 2` es la del filtro del IF 2.2: `IfV2.node.js` de `n8n-nodes-base@1.64.0` declara
  `version: '={{ $nodeVersion >= 2.2 ? 2 : 1 }}'`, comprobado por el arquitecto el 10-dic); HTTP Request 4.2; Respond to Webhook 1.1. El README declara literalmente `n8n >= 1.64` y
  `n8n-nodes-base@1.64.0`. Verificado por el arquitecto el 10-dic en el paquete publicado `n8n-nodes-base-1.64.0.tgz`
  (`~/ai-worktrees/_carriles/n8n/npm-1.64/`): Webhook `[1, 1.1, 2]`, If `2.2`, Set `3.4`, HTTP Request `[3, 4, 4.1, 4.2]`,
  Respond to Webhook `[1, 1.1]`, credencial `httpCustomAuth` («Custom Auth») y `httpHeaderAuth`; n8n 1.64.0 publica
  `n8n-nodes-base` 1.64.0 (mismo monorepo y versión, precedente de los kits baserow y chatwoot). Nada queda a juicio del constructor.
  Nombres de nodo exactos: `Webhook`, `Config`, `IF tipo`, `IF largo`, `Traducir`, `Respond 200`, `Respond 400`,
  `Respond 413`, `Respond 502`. Conexiones exactas, **sin ninguna otra**: `Webhook` → `Config` → `IF tipo`;
  `IF tipo` verdadero → `IF largo`, falso → `Respond 400`; `IF largo` verdadero → `Traducir`, falso → `Respond 413`;
  `Traducir` normal → `Respond 200`, error → `Respond 502`; los cuatro `Respond` no tienen salidas en `connections`. La fila del README para `/translate` cita `https://github.com/LibreTranslate/LibreTranslate/blob/v1.9.6/README.md`.

**Para `traducir.json` mandan los pasos 1-6 y `traducir.test.mjs`:** `Config` solo lleva `base_url`, `max_caracteres` e
`idiomas` (sin `aviso_para`); las reglas de avisos, correo y deduplicación no aplican; el error del HTTP se responde con el
502 (no termina el workflow con error). **No escribir aún** en el README las secciones `## Credenciales`, `## Riesgos` ni
`## Config`, ni las cadenas `responseNode` ni `Save failed production executions`: son el rojo de la Tarea 3.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.
Los nombres de las dos credenciales van en esta tarea en **una línea de la sección `## Workflows`** (no en
`## Credenciales`, que es el rojo de la Tarea 3), literal: «`traducir.json` usa `libretranslate-webhook` (Header Auth)
y `libretranslate-api` (Custom Auth).». La Tarea 3 los amplía después en `## Credenciales`.

CI: no hay CI en el repo; crear `.github/workflows/n8n.yml` con este contenido literal (el test genérico comprueba el orden
checkout → setup-node → test; la Tarea 3 agrega el paso de `readme.test.mjs` al final):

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
      - run: node --test n8n/test/traducir.test.mjs
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 2 'node --test n8n/test/traducir.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

## Tarea 3 — README

Primero crear `n8n/test/readme.test.mjs` (literal; objeciones 7 y 9) y registrar su rojo:

```js
// Prosa mínima del README de n8n (hefesto-traducciones-libretranslate). Corre con `node --test n8n/test/readme.test.mjs`.
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { join, dirname } from 'node:path';
import { fileURLToPath } from 'node:url';

const readme = readFileSync(join(dirname(fileURLToPath(import.meta.url)), '..', 'README.md'), 'utf8');
const seccion = (titulo) => {
  const i = readme.search(new RegExp(`^##\\s+${titulo}\\s*$`, 'm'));
  if (i < 0) return '';
  const resto = readme.slice(i + 3);
  const fin = resto.search(/^##\s/m);
  return fin < 0 ? resto : resto.slice(0, fin);
};

test('README: sección Credenciales con httpCustomAuth, su forma JSON sin valores y rotación', () => {
  const s = seccion('Credenciales');
  assert.ok(s, 'falta «## Credenciales»');
  assert.match(s, /httpCustomAuth|Custom Auth/);
  assert.match(s, /"headers"/);
  assert.match(s, /"body"/);
  assert.match(s, /api_key/);
  assert.match(s, /rotaci[oó]n/i);
  assert.doesNotMatch(s, /Basic (?!REEMPLAZAR\b|Auth)[A-Za-z0-9+/=]{8,}/, 'sin valores reales de Basic Auth');
});

test('README: sección Riesgos (cabecera larga y rotada, path no adivinable, rate limit delante de n8n, texto no se guarda, 429)', () => {
  const s = seccion('Riesgos');
  assert.ok(s, 'falta «## Riesgos»');
  assert.match(s, /aleatori/i);
  assert.match(s, /rotaci[oó]n|rotar/i);
  assert.match(s, /path|ruta/i);
  assert.match(s, /rate limit|l[ií]mite de (tasa|peticiones)/i);
  assert.match(s, /saveData|no se guarda/i);
  assert.match(s, /429/);
  assert.match(s, /payload|tama[nñ]o/i, 'Riesgos: tamaño del cuerpo (N8N_PAYLOAD_SIZE_MAX) antes de IF largo');
});

test('README: sección Config (base_url HTTPS de Coolify, nunca http://gateway:8080, max_caracteres, idiomas, responseNode)', () => {
  const s = seccion('Config');
  assert.ok(s, 'falta «## Config»');
  assert.match(s, /base_url/);
  assert.match(s, /https:\/\//);
  assert.match(s, /gateway:8080/);
  assert.match(s, /max_caracteres/);
  assert.match(s, /idiomas/);
  assert.match(readme, /responseNode/);
});

test('README: cómo apagar «Save failed production executions» tras depurar', () => {
  assert.match(readme, /Save failed production executions/);
});
```

Después agregar al final de los steps de `.github/workflows/n8n.yml` la línea `      - run: node --test n8n/test/readme.test.mjs`
y escribir en el README las secciones `## Credenciales` (`libretranslate-api` es «Custom Auth» / `httpCustomAuth` con la forma
`{"headers":{"Authorization":"Basic REEMPLAZAR"},"body":{"api_key":"REEMPLAZAR"}}`, sin valores reales, y su rotación),
`## Riesgos` (cabecera de `libretranslate-webhook` larga, aleatoria y con rotación; path del webhook no adivinable; rate limit
delante del webhook de n8n porque el límite de 30/min (`LT_REQ_LIMIT`, `compose.yaml:23`) lo comparten todos los clientes que
pasan por el proxy (`ops/Caddyfile` reescribe `X-Forwarded-For`; marcar «verificar» contra cómo LibreTranslate v1.9.6 toma la IP); el texto es dato de usuario y no se guarda,
`saveData*: none`; qué significa el 502 ante un 429; el tamaño del cuerpo: Caddy limita a 128 KB (`ops/Caddyfile:10-12`)
pero n8n acepta hasta `N8N_PAYLOAD_SIZE_MAX` (16 MB por defecto) antes de `IF largo`, así que se limita el cuerpo en el proxy
delante de n8n) y `## Config` (base_url HTTPS de Coolify sin `/` final, nunca `http://gateway:8080`,
`max_caracteres`, `idiomas`, y que el Webhook usa `responseNode`).


- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), el riesgo y permiso mínimo de cada credencial (usuario dedicado, solo lectura si existe,
  rotación), la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n**: `n8n >= 1.64` con evidencia `n8n-nodes-base@1.64.0` (ya verificada por
  el arquitecto; no reconfirmar), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 3 --rojo 'node --test n8n/test/readme.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 3 'node --test n8n/test/traducir.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 3 'node --test n8n/test/readme.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
```

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 final 'node --test n8n/test/traducir.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 final 'node --test n8n/test/readme.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 final 'bash -c "! git log 561b2b0..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-libretranslate-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

Si un escáner sale 1 con un hallazgo ALTO en `n8n/` o `.github/`, se corrige en una tarea y se vuelve a verificar;
un hallazgo en código ajeno a `n8n/` y `.github/` (preexistente) se anota en `bloqueo.md` sin tocarlo y se para.

## Reglas para el constructor (r6)

- TDD: primero `verificar.sh n8n-libretranslate-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'`, después el código.
- Commit local por tarea con `git commit --only -- <rutas>`, en español, sin atribución a IA, sin `--no-verify`.
- Mensajes literales: Tarea 1 `test(n8n): contrato del kit y de traducir.json antes de construir`
  (rutas: `n8n/kit.json n8n/test/workflows.test.mjs n8n/test/traducir.test.mjs`);
  Tarea 2 `feat(n8n): workflow traducir con validación, cuerpo por pares y 502 ante errores del traductor`
  (rutas: `n8n/workflows/traducir.json n8n/README.md .github/workflows/n8n.yml`);
  Tarea 3 `docs(n8n): README con credenciales, riesgos y Config comprobados por test`
  (rutas: `n8n/test/readme.test.mjs n8n/README.md .github/workflows/n8n.yml`).
- Prohibido: Docker, `git reset --hard`, force-push, editar `verificacion.txt` a mano, variables `*_OMITIR`, push/PR/merge.
- Si un test de aceptación resulta contradictorio con la doc oficial de LibreTranslate v1.9.6, parar y escribir `bloqueo.md`.

## Fuera de alcance

- Fijar `actions/checkout` y `actions/setup-node` por SHA: el test genérico de la tanda exige `@v4` y todos los kits n8n
  lo comparten; el pin por digest de las acciones se hará para toda la tanda en un cambio aparte (excepción explícita).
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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `libretranslate-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Sellado forzado (César, 10-dic)

El plan r6 lleva cinco rondas de crítica Opus (ESTADO.md: rondas 1, 2, 3/4 y 5; la decisión de César del 10-dic
permite hasta 5). Las cinco objeciones de la ronda 5 (`critica-plan.md`) **se aplicaron todas** en esta pasada, así
que no queda ninguna objeción pendiente; se sella con `ARQ_CRITICA_PLAN=0` porque no quedan rondas, no porque se
acepte una objeción abierta. El revisor Opus debe comprobarlas en el código construido:
1. Ramas con `deepEqual` exacto (Tarea 1, test «ramas exactas»): `IF tipo`→[`IF largo`]/[`Respond 400`],
   `IF largo`→[`Traducir`]/[`Respond 413`], `Traducir`→[`Respond 200`]/[`Respond 502`], dos salidas cada uno y los
   `Respond` terminales. Cierra el atajo `IF tipo → Traducir` que se saltaba el tope de 3000 caracteres.
2. Cadena `Webhook → Config → IF tipo` con una sola salida cada uno (mismo test y paso de conexiones de la Tarea 2):
   evita que `IF tipo` corra dos veces y duplique la llamada a LibreTranslate.
3. Forma completa del IF 2.2 (`conditions.options`, `combinator: "and"`, `options: {}`), afirmada por el test;
   `version: 2` comprobado en `IfV2.node.js` de `n8n-nodes-base@1.64.0`.
4. Restos de plantilla: la versión mínima queda fija (`n8n >= 1.64`, `n8n-nodes-base@1.64.0`, sin reconfirmar), sin
   «cómo activar el webhook en la app» y el párrafo «Si `n8n/` ya existe…» marcado como no aplicable.
5. Credenciales nombradas en una línea literal de `## Workflows` en la Tarea 2; `## Credenciales` sigue siendo el
   rojo de la Tarea 3.
Riesgo residual (menor): el ejemplo conforme del scratchpad que pasaba 27/27 no se rehízo con los asertos nuevos; el
rojo de la Tarea 1 es ENOENT y el verde lo da el JSON construido según los pasos 1-6, así que no bloquea la construcción.

## Datos de cliente: no

PLAN_LISTO
