# Plan — workflows n8n del kit hefesto-tareas-vikunja-supabase (`n8n-vikunja-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `c3dc157`.

## Diagnóstico

- Kit: `hefesto-tareas-vikunja-supabase`. App: Vikunja 2.7.0 + Postgres (evidencia: `compose.yaml:30`, imagen
  `vikunja/vikunja:2.7.0`; zona horaria `America/Santiago` en `compose.yaml:54`). API: REST `/api/v1` con token de API
  (Bearer) — evidencia fijada al tag: `https://github.com/go-vikunja/vikunja/blob/v2.7.0/...` (rutas, paginación, permisos de token; el test exige
  esa forma de URL en la fila del endpoint; `vikunja.io/docs` solo como complemento, nunca como evidencia única). `try.vikunja.io` sirve la versión de
  desarrollo y **no cuenta como evidencia**. El README cita la URL consultada. Webhooks por
  proyecto solo con firma HMAC: no se usan en esta tanda.
- **Medido por el arquitecto en el tag `v2.7.0`** (`gh api repos/go-vikunja/vikunja/contents/...?ref=v2.7.0`, 10-dic):
  `pkg/routes/routes.go:712` → `a.GET("/tasks", taskCollectionHandler.ReadAllWeb)` (no hay `/tasks/all`);
  `pkg/web/handler/read_all.go:56,71` lee `page` y `per_page`; `:113` fija la cabecera `x-pagination-total-pages`
  (0 si no hay resultados); `:117-122` devuelve `[]` y nunca `null` sin resultados; `pkg/models/task_collection.go:43`
  parámetro `filter`; `pkg/models/api_routes.go` agrupa `GET /tasks` como permiso de token `tasks` → `read_all`;
  `frontend/src/router/index.ts:219` ruta `/tasks/:id`; `pkg/cmd/user.go:264` subcomando `vikunja user create`
  (`--username`, `--email`, `--password`). En `n8n-nodes-base@1.64.0` el `HTTP Request` no emite ítems ante `[]`
  (`HttpRequestV3.node.js:673-679`), así que sin vencidas `Ids` no corre.
- `docs/traspaso-y-negocio.md:22` dice «No se incluyen automatizaciones Odoo/n8n»: la Tarea 3 ajusta esa frase.
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

## Estado previo (r5)

- `n8n/` no existe en la rama (verificado): se construye desde cero, las Tareas 1-3 tal cual. El historial de rondas
  está en «Crítica del plan»; no es instrucción para el constructor. Regla única: si un rojo sale verde, `bloqueo.md`
  con la salida y parar.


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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `vikunja-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `vikunja-webhook` (el test lo exige);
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
     periódico** (p. ej. diario a la hora fija del Schedule Trigger, `triggerAtHour`) que lista los ítems que cumplen la condición en ese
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
  siempre en Config, **salvo la hora del disparador**, que va fija en `rule.interval` del Schedule Trigger (el
  disparador no puede leer Config) y el README explica cómo cambiarla. Nunca un nodo Code.
- Si un endpoint o evento «verificar» no existe en la versión fijada y no hay alternativa, **se quita ese workflow**
  de `kit.json` y de `workflows/`, y el README lo lista en «Descartados» con el motivo y la URL de la doc consultada.
  Junto con eso se puede quitar de `credenciales` la que quede sin uso, y cambiar `clase` en el caso de id no numérico
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `vikunja-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-tareas-vikunja-supabase",
  "app": "Vikunja 2.7.0 + Postgres",
  "credenciales": [
    "vikunja-api",
    "vikunja-smtp"
  ],
  "workflows": [
    {
      "archivo": "tareas-vencidas.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario 08:00 -> correo con conteo y enlaces"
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
const DISPARADOR = /^n8n-nodes-base\.(scheduleTrigger|webhook)$/;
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
    assert.equal(w.settings?.timezone, 'America/Santiago', 'settings.timezone fijo (el kit usa America/Santiago, compose.yaml:54)');
    for (const n of w.nodes) assert.notEqual(n.alwaysOutputData, true, `${n.name}: alwaysOutputData prohibido (sin ítems no se envía correo)`);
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
      const fila = filas.find((l) => l.includes(ruta) && /https:\/\/(?!docs\.n8n\.io)/.test(l) && !/try\.vikunja\.io/.test(l) && /https:\/\/github\.com\/go-vikunja\/vikunja\/(blob|tree)\/v2\.7\.0\//.test(l));
      assert.ok(fila, `README sin fila de endpoint con URL oficial para ${ruta} (${f}: ${n.name})`);
    }
  }
});

test('tareas-vencidas.json: filtro por query, paginado, solo ids, sin correo vacío y en texto plano', () => {
  const w = leer('tareas-vencidas.json');
  const de = (t) => w.nodes.filter((n) => n.type === `n8n-nodes-base.${t}`);
  const http = de('httpRequest');
  assert.equal(http.length, 1, 'un solo HTTP Request');
  const p = http[0].parameters ?? {};
  const url = String(p.url ?? '');
  assert.doesNotMatch(url, /\?/, 'la URL va sin query: el filtro va en queryParameters');
  assert.match(url, /\/api\/v1\/tasks$/, 'la ruta es /api/v1/tasks (v2.7.0: pkg/routes/routes.go:712; /tasks/all ya no existe)');
  assert.equal(p.sendQuery, true, 'sendQuery: true');
  assert.deepEqual((p.queryParameters?.parameters ?? []).map((q) => [q.name, String(q.value).trim()]), [['filter', 'done = false && due_date < now']], 'queryParameters: exactamente filter «done = false && due_date < now» (sin filter_include_nulls)');
  const pag = p.options?.pagination?.pagination ?? p.options?.pagination;
  assert.ok(pag && pag.paginationMode === 'updateAParameterInEachRequest', 'paginación nativa por parámetro');
  assert.ok(JSON.stringify(pag.parameters ?? {}).includes('$pageCount'), 'el parámetro page usa $pageCount');
  assert.equal(pag.limitPagesFetched, true);
  assert.equal(pag.paginationCompleteWhen, 'other', 'paginación: parada por expresión');
  assert.match(String(pag.completeExpression ?? ''), /^=\{\{\s*\$pageCount\s*>=\s*Number\(\s*\$response\.headers\[\s*'x-pagination-total-pages'\s*\]\s*\)\s*\}\}$/, "parada: {{ $pageCount >= Number($response.headers['x-pagination-total-pages']) }} ($pageCount ya sumó la página recibida)");
  const ps = pag.parameters?.parameters ?? [];
  assert.deepEqual(ps.map((q) => [q.type, q.name, String(q.value)]).sort(), [['qs', 'page', '={{ $pageCount + 1 }}'], ['qs', 'per_page', '50']].sort(), 'paginación: page = {{ $pageCount + 1 }} y per_page = 50, ambos en la query');
  assert.equal(p.authentication, 'genericCredentialType', 'HTTP: autenticación genérica');
  assert.equal(p.genericAuthType, 'httpHeaderAuth', 'HTTP: credencial de cabecera (Authorization: Bearer <token>)');
  assert.deepEqual(Object.keys(http[0].credentials ?? {}), ['httpHeaderAuth'], 'HTTP: solo la credencial httpHeaderAuth');
  const config = w.nodes.find((n) => n.name === 'Config');
  assert.ok(config && Number(config.typeVersion) >= 3.3, 'Config es Set >= 3.3 (assignments, no fields.values)');
  const cfg = Object.fromEntries((config.parameters?.assignments?.assignments ?? []).map((a) => [a.name, a.value]));
  assert.deepEqual(cfg, { base_url: 'https://REEMPLAZAR.example.cl', aviso_para: 'REEMPLAZAR@example.cl' }, 'Config: exactamente base_url y aviso_para literales');
  // typeVersion fijadas, medidas en n8n-nodes-base@1.64.0 (dist/nodes/*: version[] o defaultVersion).
  assert.deepEqual(Object.fromEntries(w.nodes.map((n) => [n.type.replace('n8n-nodes-base.', ''), Number(n.typeVersion)])),
    { scheduleTrigger: 1.2, set: 3.4, httpRequest: 4.2, aggregate: 1, filter: 2.2, emailSend: 2.1 }, 'tipos y typeVersion de la Tarea 2');
  const hv = w.nodes.find((n) => n.name === 'Hay vencidas');
  const cond = hv?.parameters?.conditions?.conditions ?? [];
  assert.equal(hv?.type, 'n8n-nodes-base.filter', 'Hay vencidas es un Filter');
  assert.equal(cond.length, 1, 'Hay vencidas: una sola condición');
  assert.match(String(cond[0]?.leftValue ?? ''), /^=\{\{\s*\$json\.ids\.length\s*\}\}$/, 'Hay vencidas: leftValue = {{ $json.ids.length }}');
  assert.deepEqual([cond[0]?.operator?.type, cond[0]?.operator?.operation, Number(cond[0]?.rightValue)], ['number', 'gt', 0], 'Hay vencidas: número > 0');
  assert.equal(Number(pag.maxRequests), 50);
  const arcos = Object.entries(w.connections).flatMap(([o, sal]) => (sal.main ?? []).flatMap((r, k) => (r ?? []).map((c) => `${o}#${k}->${c.node}`))).sort();
  assert.deepEqual(arcos, ['Config#0->Tareas vencidas', 'Hay vencidas#0->Aviso', 'Ids#0->Hay vencidas', 'Schedule Trigger#0->Config', 'Tareas vencidas#0->Ids'].sort(), 'cadena exacta Schedule Trigger → Config → Tareas vencidas → Ids → Hay vencidas → Aviso');
  const ag = de('aggregate');
  assert.equal(ag.length, 1, 'un solo Aggregate');
  const campos = ag[0].parameters?.fieldsToAggregate?.fieldToAggregate ?? [];
  assert.equal(campos.length, 1);
  assert.equal(campos[0].fieldToAggregate, 'id', 'el Aggregate solo agrega id');
  assert.equal(campos[0].outputFieldName, 'ids');
  assert.deepEqual(de('set').map((n) => n.name), ['Config'], 'no hay más nodos Set que Config');
  const correos = de('emailSend');
  assert.equal(correos.length, 1, 'un solo correo');
  const filtros = new Set(de('filter').map((n) => n.name));
  assert.ok(filtros.size > 0, 'un Filter entre el Aggregate y el correo');
  assert.ok(!alcanzables(w, [ag[0].name], filtros).has(correos[0].name), 'el correo solo se alcanza pasando por un Filter');
  assert.equal(correos[0].parameters?.emailFormat, 'text', 'emailFormat: text (sin HTML con datos de la API)');
  const texto = String(correos[0].parameters?.text ?? '');
  assert.match(texto, /ids\.length/, 'el correo lleva el conteo');
  assert.match(texto, /\/tasks\//, 'el correo lleva los enlaces a /tasks/<id>');
  assert.match(texto, /\$\('Config'\)\.first\(\)\.json\.base_url\s*\+\s*'\/tasks\/'\s*\+\s*i\b/, "enlaces = $('Config').first().json.base_url + '/tasks/' + i");
  assert.doesNotMatch(String(correos[0].parameters?.subject ?? ''), /\{\{/, 'asunto fijo, sin expresiones');
  assert.ok(texto.startsWith('='), 'text es expresión (empieza con =)');
  assert.match(texto, /\.join\('\\n'\)/, "join('\\n') con la barra escapada en el JSON (un salto real rompe la expresión)");
  assert.doesNotMatch(texto, /\.join\('\n'\)/, 'sin salto de línea real dentro del join');
  assert.equal(correos[0].parameters?.options?.appendAttribution, false, 'sin la atribución de n8n (emailSend 2.1 la agrega por defecto)');
  const t = de('scheduleTrigger')[0];
  assert.equal(t?.parameters?.rule?.interval?.[0]?.triggerAtHour, 8, 'disparo diario a las 8, fijo en el disparador');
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
  // El ítem del paso checkout empieza en la línea «- » más cercana en o antes de «uses: actions/checkout@».
  const inicioCheckout = l.slice(0, checkout + 1).map((x, k) => [x, k]).filter(([x]) => /^\s*-\s/.test(x)).pop()[1];
  const paso = sangria(l[inicioCheckout]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = inicioCheckout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

## Tarea 2 — Workflows y CI

- `n8n/workflows/tareas-vencidas.json` (aviso), `"name": "tareas-vencidas — Vikunja"`, cadena exacta de nodos, con
  estas `typeVersion` (medidas por el arquitecto en `n8n-nodes-base@1.64.0`, `dist/nodes/*`; el test las exige):
  scheduleTrigger 1.2, set 3.4, httpRequest 4.2, aggregate 1, filter 2.2, emailSend 2.1. El README declara
  `n8n >= 1.64` con la evidencia `n8n-nodes-base@1.64.0` y la tabla de nodos usa esas versiones:
  1. Nodo `Schedule Trigger` (ese nombre literal) diario: `rule.interval: [{ "field": "days", "triggerAtHour": 8 }]`; el workflow lleva
     `settings.timezone: "America/Santiago"`.
  2. Nodo `Config` (Set, solo literales): `base_url` = `https://REEMPLAZAR.example.cl`, `aviso_para` = `REEMPLAZAR@example.cl`.
     No se crea `hora_resumen`.
  3. `HTTP Request` `Tareas vencidas`: `method: GET`, `url` = `={{ $('Config').first().json.base_url }}/api/v1/tasks` (en v2.7.0 la lista de todas las tareas es `GET /tasks`,
     `https://github.com/go-vikunja/vikunja/blob/v2.7.0/pkg/routes/routes.go#L712`; `/tasks/all` era de 0.24 y en 2.7.0 caería en `/tasks/:projecttask`)
     **sin query**; `sendQuery: true` y `queryParameters.parameters: [{ "name": "filter", "value": "done = false && due_date < now" }]`
     (n8n codifica el valor; la sintaxis del filtro se verifica en la fuente `v2.7.0`). Autenticación con la credencial
     `vikunja-api` así: `"authentication": "genericCredentialType"`, `"genericAuthType": "httpHeaderAuth"`,
     `"credentials": {"httpHeaderAuth": {"name": "vikunja-api"}}` (en n8n: credencial «Header Auth», nombre
     `Authorization`, valor `Bearer <token>`). Paginación nativa: `options.pagination.pagination` con
     `paginationMode: "updateAParameterInEachRequest"`, parámetros `page` = `={{ $pageCount + 1 }}` (query) y
     `per_page` = literal `50` (máximo por defecto de 2.7.0), ambos `"type": "qs"`; parada
     `"paginationCompleteWhen": "other"` y `"completeExpression": "={{ $pageCount >= Number($response.headers['x-pagination-total-pages']) }}"`
     (cabecera medida en `read_all.go:113`; vale 0 sin resultados, y entonces para en la primera). **Sin `+ 1`**:
     en `n8n-core@1.64.0` (`dist/NodeExecuteFunctions.js:2055-2060`) `$pageCount` sube en 1 **después** de cada
     respuesta y **antes** de evaluar la condición; tras la página 1 vale 1, tras la 2 vale 2. El `page` de la
     petición sí es `={{ $pageCount + 1 }}` (se evalúa antes de pedir: 0 → página 1). `limitPagesFetched: true` y
     `maxRequests: 50`. El README dice que si se alcanza el tope el conteo es «al menos N».
  4. `Aggregate` `Ids`: `fieldsToAggregate.fieldToAggregate: [{ "fieldToAggregate": "id", "renameField": true, "outputFieldName": "ids" }]`.
     Es el único `aggregate` del workflow y solo agrega `id`.
  5. `Filter` `Hay vencidas`: condición numérica `={{ $json.ids.length }}` mayor que `0` (cubre una respuesta `null`
     u objeto de la API, que emitiría un ítem y daría `ids: []`).
  6. `Send Email` `Aviso`: `emailFormat: "text"` (nunca `html` ni `both`: los valores vienen de la API),
     `toEmail` = `={{ $('Config').first().json.aviso_para }}`, `fromEmail` = `REEMPLAZAR@example.cl`, asunto fijo
     literal `Tareas vencidas en Vikunja` (sin `{{`), `"options": {"appendAttribution": false}` (emailSend 2.1 agrega por
     defecto «This email was sent automatically with n8n» con un enlace externo: `EmailSend/v2/send.operation.js:254-256`
     de `n8n-nodes-base@1.64.0`), y `text` con el conteo `{{ $json.ids.length }}` y los enlaces
     `{{ $json.ids.map(i => $('Config').first().json.base_url + '/tasks/' + i).join('\n') }}`; el `text` completo
     empieza con `=` y **en el archivo JSON** el separador se escribe `.join('\\n')` (barra escapada: al parsear
     queda `\n` como dos caracteres dentro del string JS; un salto real rompería la expresión). El test lo exige. La ruta `/tasks/<id>`
     del frontend de 2.7.0 se verifica en la fuente `v2.7.0` y se cita en el README.
- **Sin tareas vencidas no se envía correo**: con `[]` n8n no emite ítems y el workflow termina, y el `Filter` cubre el
  caso `ids: []`; ningún nodo lleva `alwaysOutputData: true` (el test lo exige). El README lo dice.
- Prohibido leer en el correo `title`, `description`, `assignees`, `created_by`, `project`, `labels` u otro campo con
  contenido, aunque su nombre parezca permitido. No hay más nodos `Set` que `Config`.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `vikunja-api`
(en este kit: `httpHeaderAuth`, punto 3); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI (`.github/workflows/ci.yml`, job `validacion`): insertar los dos pasos **después del bloque completo** del paso
checkout (es decir, después de la línea `fetch-depth: 0`, `ci.yml:19`, y antes de `- uses: actions/setup-python@v5`,
`ci.yml:21`), con sangría 6 para el guion, igual que los demás pasos:

```yaml
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: node --test n8n/test/workflows.test.mjs
```

No toques otros pasos (el `with: fetch-depth: 0` del checkout queda donde está). El test lo
comprueba (orden, versión y que no esté comentado).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

## Tarea 3 — README

- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), el riesgo y permiso mínimo de cada credencial (usuario dedicado, solo lectura si existe,
  rotación; para Vikunja en concreto: usuario dedicado con acceso de **solo lectura** a los proyectos vigilados —`/api/v1/tasks`
  solo devuelve lo visible para el dueño del token—, token de API con solo el permiso de lectura de tareas y **con fecha
  de expiración**, y su rotación, citando la URL de la doc de Vikunja que lo confirma). Como el registro está apagado
  (`compose.yaml:40`, `VIKUNJA_SERVICE_ENABLEREGISTRATION: "false"`), el README explica crear el usuario con la CLI
  dentro del contenedor `app` con el binario por su ruta (la imagen es `FROM scratch`, sin shell ni PATH; `ENTRYPOINT
  [ "/app/vikunja/vikunja" ]`, `Dockerfile:40,49-50` del tag): `docker compose exec app /app/vikunja/vikunja user create
  --username <usuario> --email <correo>` (o la terminal del contenedor en Coolify), **sin `--password`**: el comando
  la pide por terminal sin eco (`pkg/cmd/user.go:151-160`), así no queda en el historial ni en `ps` (`https://github.com/go-vikunja/vikunja/blob/v2.7.0/pkg/cmd/user.go#L264`), compartirle cada proyecto vigilado con permiso de solo lectura, y crear
  el token con el grupo `tasks` y el permiso `read_all` (`https://github.com/go-vikunja/vikunja/blob/v2.7.0/pkg/models/api_routes.go`), la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n** con que se escribieron (`n8n >= X.Y`, confirmada en docs.n8n.io para
  cada nodo realmente usado en este kit: `Schedule Trigger`, `Set`, `HTTP Request` con paginación, `Aggregate`,
  `Filter` y `Send Email` (este kit no usa `Remove Duplicates`); evidencia
  aceptada: el paquete publicado `n8n-nodes-base@X.Y.0` declara la `typeVersion`), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).
  Debe decir también que `fromEmail` **no** está en `Config`: se reemplaza en el nodo `Aviso` por una dirección
  autorizada en la credencial `vikunja-smtp` (si no, el SMTP lo rechaza o sale con un remitente ajeno y falla
  SPF/DMARC); asignar `settings.errorWorkflow` del cliente tras importar, cómo activar y volver a apagar «Save
  failed production executions», la zona horaria `America/Santiago` y que sin tareas vencidas no hay correo.
- `docs/traspaso-y-negocio.md:22`: cambiar «No se incluyen automatizaciones Odoo/n8n ni importadores CSV ficticios.» por
  «No se incluyen automatizaciones Odoo ni importadores CSV ficticios. Los workflows n8n opcionales están en
  `n8n/README.md`.» Es el único cambio permitido fuera de `n8n/` y `.github/`; va en el commit de esta tarea.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q errorWorkflow n8n/README.md && grep -q \"Save failed production executions\" n8n/README.md && grep -q America/Santiago n8n/README.md && grep -qi expira n8n/README.md && grep -q n8n/README.md docs/traspaso-y-negocio.md && grep -q \"/app/vikunja/vikunja user create\" n8n/README.md && ! grep -q -- \"--password\" n8n/README.md && grep -q fromEmail n8n/README.md && grep -q read_all n8n/README.md"'
```

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 final '! git log c3dc157..HEAD --format=%B -- n8n .github docs | grep -iE "^(co-authored-by|generated[- ]with)|noreply@anthropic|🤖" && test -z "$(git log c3dc157..HEAD --format=%ae -- n8n .github docs | grep -vxF "$(git config user.email)")"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github docs)\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-vikunja-r5 final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: los cinco con exit=0. Un hallazgo alto (exit=1) de los escáneres se corrige dentro de `n8n/` antes de
cerrar; si el hallazgo está fuera de `n8n/` y `.github/`, parar y reportar (fuera de alcance).

## Fuera de alcance

- Fijar `actions/checkout` y `actions/setup-node` por SHA o subir a `setup-node@v7`: **decisión aceptada** dejar
  `setup-node@v4` (el test de la plantilla común busca `setup-node@v4`; el repo ya usa `checkout@v4` y
  `setup-python@v5` sin SHA; el job solo lee). `setup-node@v4` corre con `node20` (`action.yml`); si GitHub retira
  ese runtime, se sube en todos los kits a la vez. Riesgo menor anotado.
- Cobros, pagos, facturación (tanda aparte, zona sensible). Tocar la app del kit, su compose o su documentación fuera
  de `n8n/` (única excepción: la frase de `docs/traspaso-y-negocio.md:22`, Tarea 3). Desplegar n8n. Push, PR o merge.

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `vikunja-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Crítica de Opus (10-dic, carril c08)

Ronda 1 de Opus (`critica-plan.md`, 10 objeciones), todas incorporadas: (1-2) sangría del paso CI medida desde la línea
`- ` del ítem checkout e inserción tras `fetch-depth: 0` con el YAML literal; (3) evidencia de la API marcada «verificar»
con la URL oficial; (4) ajuste de `docs/traspaso-y-negocio.md:22`; (5) `settings.timezone` exigido por el test;
(6) sin ítems no hay correo y `alwaysOutputData` prohibido; (7) permisos mínimos del token de Vikunja; (8) forma exacta
del enlace y campos prohibidos; (9) `DISPARADOR` reducido a `scheduleTrigger|webhook`; (10) greps nuevos en la Tarea 3.
Comprobado por el arquitecto: el test «CI: setup-node@v4…» extraído de este plan pasa (`# pass 1`) contra el `ci.yml`
real con los dos pasos insertados tras `fetch-depth: 0`.

## Crítica de Opus, ronda 2 (10-dic, carril c08)

10 objeciones, todas incorporadas: (1) filtro en `queryParameters`, URL sin query; (2) paginación nativa con
`$pageCount`, tope 50 y «al menos N»; (3) Aggregate `id`→`ids` exacto y enlaces con `ids.map`; (4) un solo Aggregate de
`id` y ningún Set salvo Config; (5) `Filter` `ids.length > 0` antes del correo; (6) hora fija en el disparador, sin
`hora_resumen`; (7) evidencia fijada a `v2.7.0` o `vikunja.io/docs`, nunca `try.vikunja.io`, y el test lo exige;
(8) `emailFormat: text`; (9) el texto lleva `ids.length` y `/tasks/`; (10) versión mínima con los nodos usados.
Todo lo nuevo está en el test `tareas-vencidas.json: …` de la Tarea 1.
Comprobado por el arquitecto: el test completo extraído de este plan pasa (`# pass 16`, `# fail 0`) contra un
`tareas-vencidas.json` conforme a la Tarea 2, el `kit.json` literal, un README mínimo y el `ci.yml` con los dos pasos:
el plan no es contradictorio.

## Crítica de Opus, ronda 3 (10-dic)

11 objeciones. Además el arquitecto midió el tag `v2.7.0` y encontró un error que ninguna ronda vio: la ruta es
`GET /api/v1/tasks` (`pkg/routes/routes.go:712`), no `/tasks/all` (eso era 0.24; en 2.7.0 caería en
`/tasks/:projecttask`). Corregido en el diagnóstico, la Tarea 2 y el test.
1. Parada de la paginación fijada (`other` + `x-pagination-total-pages`, medida en `read_all.go:113`) y en el test.
2. Falso positivo con evidencia: sin resultados la API devuelve `[]`, nunca `null` (`read_all.go:117-122`), y el
   `HTTP Request` de `n8n-nodes-base@1.64.0` no emite ítems ante `[]` (`HttpRequestV3.node.js:673-679`): `Ids` no
   corre y no hay error. No se agrega el `Filter` «Con id»; el README dice que sin vencidas no hay correo.
3. Condición de «Hay vencidas» (`ids.length` número `gt` 0) en el test.
4. `Config` Set >= 3.3 con exactamente `base_url` y `aviso_para` literales, en el test.
5. Fila del endpoint con URL `https://github.com/go-vikunja/vikunja/(blob|tree)/v2.7.0/`, en el test.
6. `httpHeaderAuth` fijado (Tarea 2 y test), README con `Authorization: Bearer <token>`.
7. Asunto literal sin `{{`, enlace `Config.base_url + '/tasks/' + i` y `appendAttribution: false`, en el test.
8. Usuario dedicado con `vikunja user create` (`pkg/cmd/user.go:264`) y token `tasks` → `read_all`; greps en la Tarea 3.
9. «Estado previo» reducido a una línea; regla única «rojo verde → `bloqueo.md`».
10. Autoría: solo trailers/firmas y autores distintos de `git config user.email`.
11. `setup-node@v4` se mantiene como decisión escrita (Fuera de alcance), igual que el resto de kits.
Comprobado: el test del kit extraído de este plan pasa (`# pass 1`) contra un `tareas-vencidas.json` conforme de
muestra fuera del repo.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica de Opus (`consultas.log`: 14:43, 14:47, 14:54, 15:41 y la quinta de este lote). Las
objeciones de las rondas 4 y 5 quedaron **resueltas en el plan** antes de sellar; ninguna queda abierta. Se sella con
`ARQ_CRITICA_PLAN=0` por el tope de rondas. Lo que el revisor comprueba en el JSON y el README construidos:
- Ronda 4: parada `{{ $pageCount >= Number($response.headers['x-pagination-total-pages']) }}` (confirmado en
  `n8n-core@1.64.0`, `dist/NodeExecuteFunctions.js:2055-2060`: `$pageCount` sube antes de evaluar); `.join('\\n')`
  escapado; `text` con `=`; `page`/`per_page` exactos en `qs`; `typeVersion` fijadas (scheduleTrigger 1.2, set 3.4,
  httpRequest 4.2, aggregate 1, filter 2.2, emailSend 2.1) y `n8n >= 1.64`; `name` = `tareas-vencidas — Vikunja`.
- Ronda 5: `queryParameters` exactamente `[['filter', 'done = false && due_date < now']]` (sin
  `filter_include_nulls`); arcos exactos de la cadena en el test; README explica cambiar `fromEmail` en `Aviso`
  (grep); usuario dedicado con `/app/vikunja/vikunja user create` sin `--password` (medido en el tag v2.7.0:
  `Dockerfile:40,49-50`, `pkg/cmd/user.go:151-160`; greps).
Ninguna era de seguridad abierta: la de la clave en `ps` se cerró quitando `--password`.

## Datos de cliente: no

PLAN_LISTO
