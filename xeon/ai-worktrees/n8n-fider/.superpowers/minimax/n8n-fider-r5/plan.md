# Plan — workflows n8n del kit hefesto-ideas-fider-supabase (`n8n-fider-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `4681574`.

## Diagnóstico

- Kit: `hefesto-ideas-fider-supabase`. App: Fider v0.38.2 + Postgres. API: REST /api/v1 con token de API de administrador (verificar). Evidencia (relevamiento 6-dic): compose.yaml:24; docs/oferta-y-traspaso.md:17.
- El kit no trae carpeta `n8n/`. CI actual: no hay CI: crea `.github/workflows/n8n.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

## Estado previo (r5)

- `n8n/` no existe en la rama (verificado el 10-dic: `git -C /home/cesar/ai-worktrees/n8n-fider ls-tree -r HEAD --name-only | grep -c ^n8n/` → 0); construir desde cero. Tampoco existe `.github/` en la rama (`git ls-tree HEAD .github` vacío).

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `fider-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `fider-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `fider-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-ideas-fider-supabase",
  "app": "Fider v0.38.2 + Postgres",
  "credenciales": [
    "fider-api",
    "fider-smtp"
  ],
  "workflows": [
    {
      "archivo": "idea-nueva.json",
      "tipo": "aviso",
      "clase": "nuevo",
      "descripcion": "cron cada 30 min -> GET /api/v1/posts -> un correo al moderador con los números y enlaces de las ideas nuevas (sin títulos)"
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
      if (n.parameters?.authentication === 'genericCredentialType') assert.ok(n.credentials?.[n.parameters?.genericAuthType], `${n.name}: la credencial no coincide con genericAuthType ${n.parameters?.genericAuthType}`);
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
    if (config) {
      assert.ok(Number(config.typeVersion) >= 3.3, 'Config: Set typeVersion >= 3.3 (assignments)');
      assert.ok((config.parameters?.assignments?.assignments ?? []).length > 0, 'Config sin assignments');
      assert.equal(config.parameters?.values, undefined, 'Config: formato antiguo de Set (values) no permitido');
    }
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
      assert.ok(Number(n.typeVersion) >= 2, `${n.name}: typeVersion >= 2 para deduplicar entre ejecuciones`);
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
      const filtros = new Set(w.nodes.filter((x) => x.type === 'n8n-nodes-base.filter').map((x) => x.name));
      assert.ok(filtros.size > 0, 'clase «nuevo»: falta el Filter de ventana');
      assert.ok(!alcanzables(w, inicio, filtros).has(dedupe[0].name), 'el Remove Duplicates se alcanza sin pasar por el Filter de ventana');
      const agregados = new Set(w.nodes.filter((x) => x.type === 'n8n-nodes-base.aggregate').map((x) => x.name));
      const sinAgregar = alcanzables(w, inicio, agregados);
      for (const c of w.nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
        assert.ok(!sinAgregar.has(c.name), `${c.name}: clase «nuevo» manda un solo correo: el correo solo se alcanza a través de un Aggregate`);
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
  assert.ok(/https:\/\/(docs\.fider\.io|github\.com\/getfider\/fider)\//.test(readme), 'README sin URL de la doc oficial de Fider (docs.fider.io o github.com/getfider/fider)');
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
      const fila = filas.find((l) => l.includes(ruta) && /https:\/\/(docs\.fider\.io|github\.com\/getfider\/fider)\//.test(l));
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
  const setup = i(/uses:\s*actions\/setup-node@(v4\b|[0-9a-f]{40}\s+#\s*v4)/);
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
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 1 'node --check n8n/test/workflows.test.mjs && python3 -c "import json; json.load(open(\"n8n/kit.json\"))"'
```

El segundo comando (verde, debe salir 0) es el que la regla 4 de `comprobar-entrega.sh` exige para la Tarea 1
(crítica ronda 5, objeción 1: un `--rojo` no cuenta como verde).

## Tarea 2 — Workflows y CI

- `n8n/workflows/idea-nueva.json` (aviso, clase `nuevo`): cron cada 30 min -> GET /api/v1/posts -> ideas nuevas desde la última ejecución -> **un** correo al moderador con los números y enlaces de las ideas nuevas (sin títulos). Cadena exacta de nodos (r5, crítica Opus 10-dic):
  1. `Cada 30 min` (`scheduleTrigger`, intervalo 30 min) → 2. `Config` (Set, solo literales: `base_url` = `https://REEMPLAZAR.example.cl`, `aviso_para` = `REEMPLAZAR@example.cl`, `remitente` = `REEMPLAZAR@example.cl`, `ventana_min` = `1440` (assignment literal `{"id": "<uuid v4 nuevo>", "name": "ventana_min", "value": 1440, "type": "number"}`; los campos de texto con `"type": "string"`; crítica ronda 5, objeción 6), `limite` = `100` (assignment `{"id": "<uuid v4 nuevo>", "name": "limite", "value": 100, "type": "number"}`; ronda 3, objeción 6: medido por el arquitecto en Fider v0.38.2,
  `app/models/query/post.go:65` `MaxSearchPostsLimit = 1000` y `:71-88` `SetLimitFromString`: sin API key el tope es
  1000 y con API key no hay tope; un `limit` no numérico cae a 30 en `app/services/sqlstore/postgres/post.go:429-431`.
  100 cabe holgado bajo el tope; el README declara con esta frase literal: «Si en un intervalo de 30 minutos se crean más de 100 ideas, las más
  antiguas de ese intervalo no se avisan nunca.» (la clave incremental avanza); y explica que se piden todos los
  estados salvo `deleted` con `statuses`) →
  3. `Ideas recientes` (`httpRequest`, `method: GET`, URL `={{ $('Config').first().json.base_url.replace(/^http:/, 'https:').replace(/\/+$/, '') }}/api/v1/posts` (la API key nunca viaja en claro aunque el cliente escriba `http://`), `sendQuery: true` con `queryParameters` `view=recent`, `limit={{ $('Config').first().json.limite }}` y
  `statuses=open,started,planned,completed,declined,duplicate` (crítica ronda 4, objeción 6, medido en Fider v0.38.2:
  sin `statuses`, `app/services/sqlstore/postgres/post.go:44-52` filtra solo `open`, `started` y `planned`, y una idea
  cerrada como `completed`/`declined`/`duplicate` antes del ciclo siguiente no se avisaría; el handler lee
  `statuses` separado por comas, `app/handlers/apiv1/post.go:74` y `app/pkg/web/context.go:431-436`; valores del enum
  en `app/models/enum/post_status.go:23-28`; `deleted` se excluye a propósito); `authentication: genericCredentialType`, `genericAuthType: httpBearerAuth`, `credentials: {"httpBearerAuth": {"name": "fider-api"}}` — confirmar en la doc oficial que Fider usa `Authorization: Bearer <api key>`; sin `onError` distinto de `stopWorkflow`). Si la API no pagina, la columna «pagina» del README dice «no» y el README declara `limite` como tope de ideas por intervalo; si pagina, paginación nativa con `limitPagesFetched: true` y `maxRequests` ≤ 50 →
  4. `Ventana` (`filter` 2.2; ronda 3, objeción 4, estructura literal):
     `"parameters": {"conditions": {"options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2}, "conditions": [{"id": "<uuid v4 nuevo>", "leftValue": "={{ DateTime.fromISO($json.createdAt) }}", "rightValue": "={{ $now.minus({ minutes: $('Config').first().json.ventana_min }) }}", "operator": {"type": "dateTime", "operation": "after"}}], "combinator": "and"}, "options": {}}`
     (confirmar en la doc que el campo es `createdAt` ISO 8601; `createdAt` no va en el correo) →
  5. `Ideas no avisadas` (`removeDuplicates` **typeVersion ≥ 2**, `operation: removeItemsSeenInPreviousExecutions`, `logic: removeItemsUpToStoredIncrementalKey`, `incrementalDedupeValue: ={{ $json.id }}`): `id` es la clave de deduplicación; `number` es lo que ve el moderador →
  6. `Juntar números` (`aggregate` 1; literal: `"parameters": {"aggregate": "aggregateIndividualFields", "fieldsToAggregate": {"fieldToAggregate": [{"fieldToAggregate": "number"}]}, "options": {}}`; nombres medidos en `n8n-nodes-base@2.50.9`, `dist/nodes/Transform/Aggregate/Aggregate.node.js:45-98`; salida `number`) →
  7. `Avisar al moderador` (`emailSend` 2.1, `credentials: {"smtp": {"name": "fider-smtp"}}`, `fromEmail` = `={{ $('Config').first().json.remitente }}`, `toEmail` = `={{ $('Config').first().json.aviso_para }}`; `"emailFormat": "text"`, `"options": {"appendAttribution": false}` (ronda 3, objeción 3: en `emailSend` 2.1 el
  default es `html`, `dist/nodes/EmailSend/v2/send.operation.js:45-49` de `n8n-nodes-base@2.50.9`, y un cuerpo en
  `text` se ignoraría; para ≥ 2.1 n8n agrega por defecto su pie publicitario: `appendAttribution = nodeVersion >= 2.1`
  en el mismo archivo). Asunto y cuerpo literales (crítica ronda 4, objeción 1: sin `=` inicial n8n no evalúa la
  expresión y manda las llaves tal cual):
  `"subject": "=Fider: {{ $json.number.length }} idea(s) nueva(s)"` y
  `"text": "=Ideas nuevas: {{ $json.number.join(', ') }}\n\n{{ $json.number.map(n => $('Config').first().json.base_url.replace(/^http:/, 'https:').replace(/\/+$/, '') + '/posts/' + n).join('\n') }}"` (ronda 3, objeción 9: el enlace también fuerza `https` y quita la barra final). El enlace es `<base_url>/posts/<number>` **sin slug** (el slug sale del título); confirmar en la doc o el código de Fider v0.38.2 que `/posts/<number>` resuelve, y si no, el README lo marca. Nunca copiar una URL devuelta por la API.
  6b. `Hay ideas` (`if` 2.2, siempre presente entre 6 y 7; ronda 3, objeción 4, literal):
     `"parameters": {"conditions": {"options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2}, "conditions": [{"id": "<uuid v4 nuevo>", "leftValue": "={{ $json.number.length }}", "rightValue": 0, "operator": {"type": "number", "operation": "gt"}}], "combinator": "and"}, "options": {}}`;
     salida verdadera (`main[0]`) → 7; la rama falsa (`main[1]`) queda sin conectar. Un solo correo por ejecución y ninguno con 0 ideas. La tabla de nodos del README incluye `n8n-nodes-base.if`.
  El README declara: si n8n deja de correr más de `ventana_min` minutos, las ideas creadas en ese hueco no se avisan (la clave incremental avanza con la siguiente); subir `ventana_min` si se espera una caída más larga. Y explica la primera activación: la primera ejecución avisa todas las ideas de las últimas `ventana_min` minutos (hasta `limite`); para evitarlo, bajar `ventana_min` (p. ej. a 30) antes de activar y subirlo después. Además el README exige `https://` en `base_url`, escrito sin barra final, y explica por qué (la API key tiene el poder completo de su usuario).
  Todo `id` de nodo y de condición es un UUID v4 nuevo, distinto de los demás del archivo, y cada nodo tiene su propio `position`.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `fider-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

**Versiones de nodo (fijadas por el arquitecto, medidas el 10-dic en `n8n-nodes-base@2.50.9`, `npm pack`, `dist/nodes/*`):** usar exactamente estas `typeVersion`: `scheduleTrigger` 1.2, `set` 3.4, `httpRequest` 4.2, `filter` 2.2, `removeDuplicates` 2, `aggregate` 1, `if` 2.2, `emailSend` 2.1. El README declara `n8n >= 2.50` con la evidencia `n8n-nodes-base@2.50.9` (crítica ronda 4, objeción 8: solo ese
paquete está medido; 2.50 también deja atrás el fallo del historial de Remove Duplicates corregido en 2.49). Verificación adicional de la tarea (comprueba que cada versión existe en el paquete):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 2 'bash -c "d=\$(mktemp -d) && trap \"rm -rf \$d\" EXIT && npm pack n8n-nodes-base@2.50.9 --pack-destination \$d >/dev/null && tar xzf \$d/n8n-nodes-base-2.50.9.tgz -C \$d && n=\$d/package/dist/nodes && grep -qE \"version: \\[[^]]*1\\.2[],]\" \$n/Schedule/ScheduleTrigger.node.js && grep -q \"3.4: new\" \$n/Set/Set.node.js && grep -q \"4.2: new\" \$n/HttpRequest/HttpRequest.node.js && grep -q \"2.2: new\" \$n/Filter/Filter.node.js && grep -qE \"^ +2: new\" \$n/Transform/RemoveDuplicates/RemoveDuplicates.node.js && grep -qE \"^ +version: 1,\$\" \$n/Transform/Aggregate/Aggregate.node.js && grep -q \"2.2: new\" \$n/If/If.node.js && grep -q \"2.1: new\" \$n/EmailSend/EmailSend.node.js && echo versiones OK"'
```

**Rojo del contrato contra este kit (ronda 3, objeción 1: el rojo debe fallar SOLO por la mutación).** Orden:
  (a) añadir el test propio del kit (abajo) al final de `n8n/test/workflows.test.mjs`; crear
  `n8n/workflows/idea-nueva.json` definitivo (`"active": false`), el `n8n/README.md` de esta tarea y
  `.github/workflows/n8n.yml`; (b) correr el verde
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 2 'node --test n8n/test/workflows.test.mjs'` → 0;
  (c) cambiar SOLO `"active": false` por `"active": true` en `idea-nueva.json` y registrar
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 2 --rojo 'node --test --test-name-pattern="idea-nueva.json: forma importable, inactivo" n8n/test/workflows.test.mjs'`
  (literal; el título sale de `test(\`${archivo}: forma importable, inactivo y sin guardar ejecuciones exitosas\`` del
  test de la Tarea 1); debe fallar por `active`;
  (d) volver a `"active": false` y correr otra vez el verde de (b) → 0. No commitear la versión mutada.

**Test propio del kit (ronda 3, objeción 5).** Añadir AL FINAL de `n8n/test/workflows.test.mjs` (literal):

```js
test('idea-nueva: ventana, consulta, agregado por number, IF antes del correo y correo en texto', () => {
  const w = leer('idea-nueva.json');
  const por = (t) => w.nodes.filter((n) => n.type === `n8n-nodes-base.${t}`);
  const [filtro] = por('filter');
  assert.ok(filtro, 'falta el Filter de ventana');
  const cond = filtro.parameters?.conditions?.conditions ?? [];
  assert.equal(cond.length, 1, 'el Filter tiene una sola condición');
  assert.deepEqual(cond[0].operator, { type: 'dateTime', operation: 'after' }, 'la ventana es createdAt > ahora - ventana_min');
  const cfg = w.nodes.find((n) => n.name === 'Config')?.parameters?.assignments?.assignments ?? [];
  for (const k of ['ventana_min', 'limite']) assert.equal(typeof cfg.find((a) => a.name === k)?.value, 'number', `${k} es número`);
  const fp = JSON.stringify(filtro.parameters);
  assert.match(fp, /createdAt/, 'el Filter no mira createdAt');
  assert.match(fp, /ventana_min/, 'el Filter no usa Config.ventana_min');
  const [http] = por('httpRequest');
  assert.equal(http?.parameters?.sendQuery, true, 'sin sendQuery: true n8n no envía view/limit/statuses');
  assert.match(String(http?.parameters?.url ?? ''), /^=\{\{.*\.replace\(\/\^http:\/, 'https:'\).*\}\}\/api\/v1\/posts$/, 'la URL fuerza https y termina en /api/v1/posts');
  assert.equal(http?.parameters?.method ?? 'GET', 'GET', 'solo GET');
  const qp = http?.parameters?.queryParameters?.parameters ?? [];
  assert.ok(qp.some((p) => p.name === 'view' && p.value === 'recent'), 'falta view=recent');
  assert.ok(qp.some((p) => p.name === 'limit' && /\$\('Config'\)\.first\(\)\.json\.limite/.test(String(p.value))), 'limit no sale de Config.limite');
  const [agg] = por('aggregate');
  assert.equal(agg?.parameters?.fieldsToAggregate?.fieldToAggregate?.[0]?.fieldToAggregate, 'number', 'el Aggregate debe juntar number');
  const ifs = por('if');
  assert.equal(ifs.length, 1, 'debe haber exactamente un IF');
  const inicio = w.nodes.filter((n) => DISPARADOR.test(n.type)).map((n) => n.name);
  const [correo] = por('emailSend');
  assert.ok(!alcanzables(w, inicio, new Set(ifs.map((n) => n.name))).has(correo.name), 'el correo se alcanza sin pasar por el IF');
  assert.equal(correo.parameters?.emailFormat, 'text', 'emailSend 2.1 debe fijar emailFormat: text');
  assert.match(String(correo.parameters?.text ?? ''), /\$json\.number\.map\(.*'\/posts\/' \+ n\)/s, 'el enlace es base_url/posts/<number>');
  assert.doesNotMatch(JSON.stringify(correo.parameters ?? {}), /slug|\.url\b|html_?url/i, 'nunca copiar slug ni URL de la API');
  assert.match(String(correo.parameters?.subject ?? ''), /^=.*\{\{/, 'el asunto es una expresión (empieza con =)');
  assert.match(String(correo.parameters?.text ?? ''), /^=.*\{\{/s, 'el cuerpo es una expresión (empieza con =)');
  assert.ok(qp.some((p) => p.name === 'statuses' && p.value === 'open,started,planned,completed,declined,duplicate'), 'falta statuses con todos los estados salvo deleted');
  assert.equal(correo.parameters?.options?.appendAttribution, false, 'emailSend sin el pie publicitario de n8n');
  const ids = w.nodes.map((n) => n.id);
  assert.equal(new Set(ids).size, ids.length, 'id de nodo repetido');
});
```

`leer`, `alcanzables` y `DISPARADOR` ya están definidos en el test de la Tarea 1.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI: antes de crear, confirmar con `git -C /home/cesar/ai-worktrees/n8n-fider ls-tree -r HEAD --name-only -- .github` que no hay otro workflow. Crear `.github/workflows/n8n.yml` (literal):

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
  n8n:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
        with:
          persist-credentials: false
      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4
        with:
          node-version: '22'
      - run: node --test n8n/test/workflows.test.mjs
```

Los dos SHA son reales (ronda 3, objeción 2, medido por el arquitecto el 10-dic con `git ls-remote`):
`11d5960a…` = `actions/checkout` `refs/tags/v4.4.0` y `49933ea5…` = `actions/setup-node` `refs/tags/v4.4.0`. La
verificación de la tarea lo vuelve a comprobar (abajo; crítica ronda 4, objeción 2: pide también `refs/tags/v4.4.0^{}`
y compara la última línea, que es el commit si el tag fuera anotado; hoy ambos tags son ligeros y `ls-remote` solo
devuelve la línea del tag, que ya es el commit). **Si esa verificación falla, PARAR y escribir `bloqueo.md`: no
buscar otro SHA ni cambiar el YAML.**

El test comprueba el orden checkout → setup-node (Node 22) → `node --test` (el `with:` de checkout entre ambos está admitido); si el test lo rechaza, PARAR y reportar, no cambiar el test.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 2 'bash -c "c=\$(git ls-remote https://github.com/actions/checkout refs/tags/v4.4.0 \"refs/tags/v4.4.0^{}\") && s=\$(git ls-remote https://github.com/actions/setup-node refs/tags/v4.4.0 \"refs/tags/v4.4.0^{}\") && echo \"\$c\" && echo \"\$s\" && test \"\$(echo \"\$c\" | tail -1 | cut -f1)\" = 11d5960a326750d5838078e36cf38b85af677262 && test \"\$(echo \"\$s\" | tail -1 | cut -f1)\" = 49933ea5288caeca8642d1e84afbd3f7d6820020"'
```

## Tarea 3 — README

- `n8n/README.md`: la fila de `/api/v1/posts` cita la página de la API de Fider en `https://docs.fider.io/…` o el handler en `https://github.com/getfider/fider/blob/v0.38.2/…` (el test solo acepta esos dos orígenes).
- `n8n/README.md`, credencial `fider-api` (crítica Opus 10-dic): decir expresamente que la API key de Fider no tiene alcances y tiene el poder completo de su usuario; que se crea para un usuario dedicado con el rol más bajo que la permita (confirmar en la doc oficial qué roles pueden tener API key), se guarda solo en la credencial de n8n y se rota en el traspaso; y que aunque en un portal público `GET /api/v1/posts` no exija autenticación (verificar), el kit la usa para que funcione también en portales privados.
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
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q ventana_min n8n/README.md && grep -qi errorWorkflow n8n/README.md && grep -qi \"usuario dedicado\" n8n/README.md && grep -qiE \"rota(r|ción)\" n8n/README.md && grep -q \"https://\" n8n/README.md && grep -qi \"barra final\" n8n/README.md && grep -qi \"primera activación\" n8n/README.md && grep -qi \"más de 100 ideas\" n8n/README.md && grep -q statuses n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 3 'python3 /home/cesar/ai-worktrees/n8n-fider/.superpowers/minimax/n8n-fider-r5/urls-fider.py'
```

Ronda 3, objeciones 7 y 8: el primer comando de arriba exige en el README la ventana y el hueco tras una caída,
`errorWorkflow`, el usuario dedicado, la rotación, `https://` y la barra final, la primera activación y el tope de
100. El segundo corre `urls-fider.py`, que el constructor crea en
`/home/cesar/ai-worktrees/n8n-fider/.superpowers/minimax/n8n-fider-r5/urls-fider.py` (no se commitea; crítica ronda 4, objeción 4, falso positivo: `.superpowers/minimax/n8n-fider-r5/` está
ignorado por `.git/info/exclude:7` del repo común, `git status --ignored` lo marca `!!`; además el commit va con
`git commit --only -- <rutas>` y el cierre comprueba `git status -- n8n .github`) con este contenido literal:

```python
import re, sys, urllib.request
t = open('n8n/README.md', encoding='utf-8').read()
us = sorted(set(u.rstrip('.') for u in re.findall(r'https://(?:docs\.fider\.io|github\.com/getfider/fider)/[^\s)|>`\]*,]+', t)))
if not us:
    sys.exit('README sin URL de Fider')
for u in us:
    if u.startswith('https://github.com/getfider/fider/') and '/v0.38.2/' not in u:
        sys.exit(f'no apunta a v0.38.2: {u}')
    try:
        r = urllib.request.urlopen(urllib.request.Request(u, method='GET'), timeout=15)
        print(r.status, u)
    except Exception as e:
        sys.exit(f'no responde: {u}: {e}')
```

## Cierre local (verificación final; sin número de tarea: la regla 4 de `comprobar-entrega.sh` exigiría un verde con `tarea=4` y aquí todo se registra como `final`)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 final 'bash -c "! git log 4681574..HEAD --format=%B -- n8n .github | grep -iE \"^(co-authored-by|generated with)|noreply@anthropic\" && ! git log 4681574..HEAD --format=%an%n%ae -- n8n .github | grep -iE \"claude|anthropic|minimax|codex|copilot|gemini\""'
```
(ronda 3, objeción 11: el cuerpo solo se revisa en líneas de atribución; el autor, entero. Crítica ronda 5,
objeción 2: los dos escáneres los exige la regla 5 de `comprobar-entrega.sh`; salida 1 = hallazgo alto: si está en
un archivo de este plan, corregirlo y volver a correr; si está en un archivo que este plan no toca, `bloqueo.md` y
parar. No se cierra con un escáner en rojo.)
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-fider-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `fider-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

r5 crítica a la medida (Opus, 10-dic, `critica-plan.md`): 13 objeciones incorporadas — descripción de `kit.json` sin títulos; enlace `/posts/<number>` sin slug; `Aggregate` del campo `number`; `ventana_min` = 1440 y la pérdida tras una caída documentada; `limit` desde Config con el tope de la doc; README del privilegio de la API key; credencial `httpBearerAuth` fijada y el test que exige que coincida con `genericAuthType`; test de `typeVersion >= 2` en Remove Duplicates; test de un solo correo vía `Aggregate` en clase `nuevo`; CI literal; `createdAt` ISO; «Estado previo» reducido a lo verificado.
Ronda 2 (Opus, 10-dic, 9 objeciones incorporadas): URL oficial solo de docs.fider.io/github getfider en el test; Config Set ≥ 3.3 con assignments; Filter de ventana antes de deduplicar en el test; tabla de `typeVersion` medida en `n8n-nodes-base@2.50.9` y su verificación con `npm pack`; `IF` `Hay ideas` fijo; `base_url` forzado a https; acciones fijadas por SHA (y el test lo admite); primera activación documentada; rojo con mutación `active: true` sobre este kit.

Ronda 3 (Opus, 10-dic, 11 objeciones incorporadas en la ronda 4): rojo solo por la mutación `active`; SHA de acciones
comprobados con `git ls-remote` (v4.4.0) y verificados; `emailSend` con `emailFormat: text`, `appendAttribution:
false` y credencial `smtp`; estructuras literales de `Filter`, `IF` y `Aggregate`; test propio del kit; `limite` = 100
con el tope medido en el código de Fider v0.38.2; greps del README ampliados; URLs de Fider comprobadas con red;
`base_url` normalizado en API y enlaces; greps de versiones de nodo precisos; chequeo de atribución acotado.

Ronda 4 (Opus, 10-dic, 9 objeciones; incorporadas para la ronda 5): asunto y cuerpo literales con `=`, y el test lo
exige; SHA comprobado también con `^{}` y PARAR si falla; nombre del test del rojo literal; `urls-fider.py` ya
ignorado (falso positivo, evidencia arriba); regex de URLs sin puntuación final; `statuses` con todos los estados
salvo `deleted` (medido en el código de Fider v0.38.2); greps de versión anclados y `trap`; `n8n >= 2.50`; grep del
tope con frase literal.

## Datos de cliente: no

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1-3 en el carril c09, 4 y 5 en esta tanda). La ronda 5 dejó seis objeciones; todas se
corrigieron en este plan sin otra ronda (`ARQ_CRITICA_PLAN=0`, decisión de César del 10-dic):

1. Tarea 1 sin verde (la compuerta la rechazaba): se agrega el verde `node --check` + `kit.json` parseable. Era
   bloqueante y queda resuelta.
2. Faltaban los escáneres de la regla 5: se agregan al cierre con la regla de qué hacer si salen 1. Era bloqueante y
   queda resuelta.
3. El test no exigía `sendQuery`, ruta, `https` ni `GET`: el test propio los exige. Menor (refuerza el test).
4. Ventana invertida no detectada: el test exige `dateTime`/`after`. Menor.
5. Enlace sin slug no verificado: el test exige `'/posts/' + n` y prohíbe `slug`/`url` de la API. Menor.
6. Tipo de `ventana_min`/`limite`: literal `number` en el plan y en el test. Menor.

Ninguna queda abierta ni es de seguridad; el revisor Opus comprueba en el código el test propio del kit y los
registros de la Tarea 1 y de los escáneres.

PLAN_LISTO
