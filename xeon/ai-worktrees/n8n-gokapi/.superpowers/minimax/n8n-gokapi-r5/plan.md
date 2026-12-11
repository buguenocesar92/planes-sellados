# Plan — workflows n8n del kit hefesto-transferencias-gokapi-sqlite (`n8n-gokapi-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `f45fc2e`.

## Diagnóstico

- Kit: `hefesto-transferencias-gokapi-sqlite`. App: Gokapi v2.2.4 + SQLite. API: REST /api, cabecera `apikey`, clave con permiso `VIEW` (confirmado en openapi.json v2.2.4). Evidencia (relevamiento 6-dic): compose.yaml:4; docs/cifrado-y-limites.md:14.
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

## Estado previo

- `n8n/` no existe en la rama; se construye desde cero (la rama solo trae el commit 11b089e con el plan anterior).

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `gokapi-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `gokapi-webhook` (el test lo exige);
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
     periódico** (p. ej. diario a una hora literal en los parámetros del `Schedule Trigger`; el README dice cómo
     cambiarla; `Config` no lleva la hora) que lista los ítems que cumplen la condición en ese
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `gokapi-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-transferencias-gokapi-sqlite",
  "app": "Gokapi v2.2.4 + SQLite",
  "credenciales": [
    "gokapi-api",
    "gokapi-smtp"
  ],
  "workflows": [
    {
      "archivo": "archivo-por-caducar.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario -> correo con referencia corta (4 caracteres del id), caducidad y descargas restantes de archivos por caducar"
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
  // La sangría del paso se mide en la línea «- » que ABRE el paso del checkout (puede ser «- name:» con «uses:» debajo).
  let abre = checkout;
  while (abre > 0 && !/^\s*-\s/.test(l[abre])) abre--;
  const paso = sangria(l[abre]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
```

Verificación (rojo: aún no hay `n8n/workflows/`; el archivo de test aborta al cargar con `ENOENT` en
`readdirSync(dirWf)`. **Ese rojo por `ENOENT` es el esperado y se acepta**: la Tarea 1 no crea `n8n/workflows/` ni un
`.gitkeep`. Las aserciones se prueban en verde en la Tarea 2 contra los literales, y el arquitecto comprobó que el test
pasa 15/15 sobre un ejemplo conforme y falla sobre formas no conformes):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

Commit de la Tarea 1: rutas exactamente `n8n/kit.json n8n/test/workflows.test.mjs`.

## Tarea 2 — Workflows y CI

- `n8n/workflows/archivo-por-caducar.json` (aviso, `clase: estado`): resumen diario de archivos por caducar. API de
  Gokapi v2.2.4 confirmada el 10-dic en la especificación oficial
  `https://github.com/Forceu/Gokapi/blob/v2.2.4/internal/webserver/web/static/apidocumentation/openapi.json`:
  `GET /api/files/list`, cabecera `apikey` (permiso de clave `VIEW`; para ver archivos de otros usuarios, el usuario
  dueño de la clave necesita el permiso de usuario `LIST`), responde un arreglo de `File` (o `null` si no hay archivos)
  con, entre otros, `Id` (string, no numérico: por eso `clase: estado`), `ExpireAt` (entero, timestamp UTC en
  segundos), `DownloadsRemaining` (entero), `UnlimitedTime` y `UnlimitedDownloads` (booleanos). Lista solo archivos no
  vencidos y no pagina.
  Cadena exacta de nodos, cada uno con **una sola salida** hacia el siguiente (nombres literales):
  `Cada día 08:00 → Config → Listar archivos → Por caducar → Campos aviso → Juntar → Avisar por correo`.
  **Cada nodo** lleva `id` (UUID v4 distinto, minúsculas, p. ej. generado con `python3 -c 'import uuid; print(uuid.uuid4())'`)
  y `position` exactamente `[220*k, 0]` según su lugar `k` en la cadena (`[0, 0]`, `[220, 0]`, … `[1320, 0]`).
  **Escape en el archivo JSON:** donde abajo una expresión muestra `'\n'`, en el archivo `.json` se escribe barra
  invertida escapada (`join('\\n')`, `'\\nPanel: '`): un `\n` sin escapar sería un salto de línea real dentro del
  literal de JS y la expresión no compilaría. El chequeo `KIT_OK` compara contra esa forma escapada.
  `typeVersion` fijas (todas declaradas en el paquete publicado `n8n-nodes-base@1.64.0`, medido el 10-dic sobre el
  tarball: `ScheduleTrigger.node.js:18` `[1, 1.1, 1.2]`, `Set.node.js:15` default 3.4, `Filter.node.js:16` default
  2.2, `Aggregate.node.js:21` 1, HTTP Request 4.2, Send Email 2.1): scheduleTrigger **1.2**, set **3.4**, httpRequest
  **4.2**, filter **2.2**, aggregate **1**, emailSend **2.1**. Versión mínima en el README: `n8n >= 1.64`, evidencia
  `n8n-nodes-base@1.64.0`.
  1. `Cada día 08:00` (`n8n-nodes-base.scheduleTrigger` 1.2): `parameters` exactamente
     `{"rule": {"interval": [{"field": "days", "triggerAtHour": 8}]}}`. El workflow lleva
     `settings.timezone: "America/Santiago"` (la zona del kit, `compose.yaml:20`); el README dice cómo cambiar hora y
     zona. `name` del workflow: `archivo-por-caducar — resumen diario`.
  2. `Config` (Set 3.4, solo literales): `url_base` = `https://REEMPLAZAR` y `aviso_para` = `REEMPLAZAR@example.cl`,
     ambos con `type: "string"`; `dias_aviso` = `2` y `descargas_aviso` = `1` (números JSON, no texto), ambos con
     `type: "number"`. Cada asignación: `{"id": "<uuid>", "name": …, "value": …, "type": …}`.
  3. `Listar archivos` (HTTP Request 4.2): `parameters` **exactamente**
     `{"method": "GET", "url": "={{ $('Config').first().json.url_base }}/api/files/list", "authentication": "genericCredentialType", "genericAuthType": "httpHeaderAuth", "options": {}}`
     (ninguna otra clave: sin `sendHeaders` ni `sendQuery`) y `credentials: {"httpHeaderAuth": {"name": "gokapi-api"}}`. El arreglo plano de la
     respuesta ya llega separado en ítems (no hay `Split Out`).
  4. `Por caducar` (Filter 2.2) con `parameters` **exactamente** (solo el `id` de la condición es libre, un UUID v4):
     `{"conditions": {"options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
     "conditions": [{"id": "<uuid>", "leftValue": <abajo>, "rightValue": "", "operator": {"type": "boolean",
     "operation": "true", "singleValue": true}}], "combinator": "and"}, "looseTypeValidation": false, "options": {}}`
     (`looseTypeValidation` va al nivel de `parameters`, no dentro de `conditions`), con `leftValue` exactamente:
     `={{ $json?.Id != null && (($json?.UnlimitedTime === false && $json?.ExpireAt > 0 && DateTime.fromSeconds($json.ExpireAt) <= $now.plus({ days: $('Config').first().json.dias_aviso })) || ($json?.UnlimitedDownloads === false && $json?.DownloadsRemaining <= $('Config').first().json.descargas_aviso)) }}`.
     **Respuesta `null` (sin archivos), verificado en el fuente de `n8n-nodes-base@1.64.0`:** `HttpRequestV3.node.js:673-688`
     empuja `{json: response}` cuando la respuesta no es arreglo, y `:693` aplica `replaceNullValues`
     (`HttpRequest/GenericFunctions.js:16-21`: `json === null` → `{}`). Sale un ítem vacío, `$json?.Id != null` es falso
     y el Filter no deja pasar nada: no hay correo ni error. Los archivos sin caducidad y sin límite nunca entran.
  5. `Campos aviso` (Set 3.4) con SOLO tres asignaciones, exactamente:
     `ref` = `={{ $json.Id.slice(0, 4) + '…' }}`,
     `expires_at` = `={{ $json.UnlimitedTime ? 'sin caducidad' : DateTime.fromSeconds($json.ExpireAt).toISO() }}` y
     `remaining_count` = `={{ $json.UnlimitedDownloads ? 'sin límite' : String($json.DownloadsRemaining) }}`;
     las tres con `"type": "string"` (`remaining_count` mezcla texto y número: con `type: "number"` el Set 3.4 fallaría
     al convertir `'sin límite'`); `includeOtherFields` ausente o `false`. **Seguridad:** en Gokapi el `Id` es el token del enlace público de descarga
     (`/d?id=<Id>`): con el host, quien lea el correo (o el buzón, o el relay SMTP) descargaría un archivo sin
     contraseña y gastaría su contador. Por eso el correo lleva solo una referencia de 4 caracteres y el enlace al panel;
     `Id` completo, `Name`, `UrlDownload`, `UrlHotlink` y demás campos nunca llegan al correo.
  6. `Juntar` (Aggregate 1): `parameters` exactamente
     `{"aggregate": "aggregateAllItemData", "destinationFieldName": "ids", "options": {}}`.
  7. `Avisar por correo` (emailSend 2.1): `fromEmail: "REEMPLAZAR@example.cl"`,
     `toEmail: "={{ $('Config').first().json.aviso_para }}"`, `subject: "Gokapi: archivos por caducar"`,
     `emailFormat: "text"`, `options: {"appendAttribution": false}` (en 2.1 la atribución de n8n, con enlace de
     seguimiento, va por defecto: `EmailSend/v2/send.operation.js:254-260`), credencial `{"smtp": {"name": "gokapi-smtp"}}`
     y `text` exactamente:
     `={{ $json.ids.map(i => i.ref + ' vence ' + i.expires_at + ' (descargas restantes: ' + i.remaining_count + ')').join('\n') + '\nPanel: ' + $('Config').first().json.url_base + '/admin' }}`.
     De `Config`, el correo solo lee `aviso_para` (en `toEmail`) y `url_base` (enlace al panel `/admin`); el asunto no
     lee nada.
  Si el test de minimización de la Tarea 1 rechaza esta forma exacta, no improvisar otra: escribir `bloqueo.md` con
  la aserción que falla y PARAR.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `gokapi-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI (`.github/workflows/ci.yml`, único job `validacion`): el paso del checkout ocupa `:16-19` (`- name: Descargar el
repositorio`, `uses: actions/checkout@v4`, `with:`, `fetch-depth: 0`). **Después de ese bloque `with:` (tras `:19`) y
antes de `- uses: actions/setup-python@v5` (`:21`)**, insertar, con la sangría de 6 espacios de los demás pasos:
`- uses: actions/setup-node@v4` con su `with:` y `node-version: '22'`, y luego `- run: node --test n8n/test/workflows.test.mjs`.
No toques otros pasos (el checkout queda como está). El test lo
comprueba (orden, versión y que no esté comentado).

Verificación (el arquitecto construyó el 10-dic un ejemplo conforme con estos literales en
`/tmp/claude-1000/s/077576683779/scratchpad/gk/`: el test literal pasa 15/15 y el chequeo del kit imprime `KIT_OK`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 2 "$(cat <<'EOF'
python3 - <<'PYK'
import json, re
w = json.load(open('n8n/workflows/archivo-por-caducar.json'))
n = {x['name']: x for x in w['nodes']}
orden = ['Cada día 08:00', 'Config', 'Listar archivos', 'Por caducar', 'Campos aviso', 'Juntar', 'Avisar por correo']
assert set(n) == set(orden), f'nodos exactos: {sorted(n)}'
tipos = {'Cada día 08:00': ('scheduleTrigger', 1.2), 'Config': ('set', 3.4), 'Listar archivos': ('httpRequest', 4.2),
         'Por caducar': ('filter', 2.2), 'Campos aviso': ('set', 3.4), 'Juntar': ('aggregate', 1), 'Avisar por correo': ('emailSend', 2.1)}
for k, (ty, v) in tipos.items():
    assert n[k]['type'] == 'n8n-nodes-base.' + ty and n[k]['typeVersion'] == v, f'{k}: {ty} v{v}'
c = w['connections']
for a, b in zip(orden, orden[1:]):
    assert c[a]['main'] == [[{'node': b, 'type': 'main', 'index': 0}]], f'{a} -> {b} (única salida)'
assert 'Avisar por correo' not in c, 'el correo no tiene salidas'
assert n['Cada día 08:00']['parameters'] == {'rule': {'interval': [{'field': 'days', 'triggerAtHour': 8}]}}, 'disparo 08:00'
assert w.get('settings', {}).get('timezone') == 'America/Santiago', 'settings.timezone'
cond = n['Por caducar']['parameters']['conditions']
assert len(cond['conditions']) == 1 and cond['combinator'] == 'and', 'Filter de una condición'
assert cond['conditions'][0]['operator'] == {'type': 'boolean', 'operation': 'true', 'singleValue': True}, 'operador booleano'
assert cond['conditions'][0]['leftValue'] == "={{ $json?.Id != null && (($json?.UnlimitedTime === false && $json?.ExpireAt > 0 && DateTime.fromSeconds($json.ExpireAt) <= $now.plus({ days: $('Config').first().json.dias_aviso })) || ($json?.UnlimitedDownloads === false && $json?.DownloadsRemaining <= $('Config').first().json.descargas_aviso)) }}", 'leftValue literal del Filter'
s = n['Campos aviso']['parameters']
asig = {a['name']: a['value'] for a in s['assignments']['assignments']}
assert asig == {
    'ref': "={{ $json.Id.slice(0, 4) + '…' }}",
    'expires_at': "={{ $json.UnlimitedTime ? 'sin caducidad' : DateTime.fromSeconds($json.ExpireAt).toISO() }}",
    'remaining_count': "={{ $json.UnlimitedDownloads ? 'sin límite' : String($json.DownloadsRemaining) }}",
}, 'Campos aviso: ref (4 caracteres del Id), expires_at y remaining_count literales'
assert not s.get('includeOtherFields'), 'Campos aviso: includeOtherFields apagado'
assert n['Juntar']['parameters'] == {'aggregate': 'aggregateAllItemData', 'destinationFieldName': 'ids', 'options': {}}, 'Aggregate literal'
e = n['Avisar por correo']['parameters']
assert e['subject'] == 'Gokapi: archivos por caducar', 'asunto literal'
assert e['options'] == {'appendAttribution': False}, 'sin atribución de n8n'
assert e['text'] == "={{ $json.ids.map(i => i.ref + ' vence ' + i.expires_at + ' (descargas restantes: ' + i.remaining_count + ')').join('\\n') + '\\nPanel: ' + $('Config').first().json.url_base + '/admin' }}", 'cuerpo literal'
t = json.dumps([x['parameters'] for x in w['nodes'] if x['type'] == 'n8n-nodes-base.emailSend'])
assert not re.search(r'\b(Name|Id|UrlDownload|UrlHotlink|HotlinkId|UploaderId)\b', t), 'el correo no lee el Id completo, campos personales ni enlaces'
assert set(re.findall(r'\bi\.(\w+)', t)) <= {'ref', 'expires_at', 'remaining_count'}, 'el cuerpo solo lee los tres campos'
assert "Config" not in e['subject'], 'el asunto no lee Config'
assert re.findall(r"\$\('Config'\)\.first\(\)\.json\.(\w+)", e['text']) == ['url_base'], 'el cuerpo solo lee Config.url_base (enlace al panel)'
assert all('$json.Id' not in v or v == asig['ref'] for v in asig.values()), '$json.Id solo truncado'
cfg = {a['name']: (a['type'], a['value']) for a in n['Config']['parameters']['assignments']['assignments']}
assert cfg == {'url_base': ('string', 'https://REEMPLAZAR'), 'aviso_para': ('string', 'REEMPLAZAR@example.cl'),
               'dias_aviso': ('number', 2), 'descargas_aviso': ('number', 1)}, 'Config literal con sus tipos'
assert {a['name']: a['type'] for a in s['assignments']['assignments']} == {'ref': 'string', 'expires_at': 'string', 'remaining_count': 'string'}, 'Campos aviso: tres string'
pf = n['Por caducar']['parameters']
assert set(pf) == {'conditions', 'looseTypeValidation', 'options'} and pf['looseTypeValidation'] is False and pf['options'] == {}, 'Filter: parámetros de nivel superior'
assert set(cond) == {'options', 'conditions', 'combinator'} and cond['options'] == {'caseSensitive': True, 'leftValue': '', 'typeValidation': 'strict', 'version': 2}, 'Filter: options de conditions'
assert set(cond['conditions'][0]) == {'id', 'leftValue', 'rightValue', 'operator'} and cond['conditions'][0]['rightValue'] == '', 'Filter: forma de la condición'
uuid4 = re.compile(r'[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}')
ids = [x.get('id') or '' for x in w['nodes']]
assert all(uuid4.fullmatch(i) for i in ids) and len(set(ids)) == len(ids), 'id UUID v4 único por nodo'
assert all(n[k]['position'] == [220 * i, 0] for i, k in enumerate(orden)), 'position [220*k, 0] según la cadena'
h = n['Listar archivos']['parameters']
assert h == {'method': 'GET', 'url': "={{ $('Config').first().json.url_base }}/api/files/list", 'authentication': 'genericCredentialType', 'genericAuthType': 'httpHeaderAuth', 'options': {}}, 'HTTP literal (sin sendHeaders ni sendQuery)'
assert n['Listar archivos']['credentials'] == {'httpHeaderAuth': {'name': 'gokapi-api'}}, 'credencial HTTP'
assert set(e) == {'fromEmail', 'toEmail', 'subject', 'emailFormat', 'text', 'options'}, 'correo: solo estos parámetros'
assert e['emailFormat'] == 'text' and e['fromEmail'] == 'REEMPLAZAR@example.cl' and e['toEmail'] == "={{ $('Config').first().json.aviso_para }}", 'correo: formato y direcciones'
assert n['Avisar por correo']['credentials'] == {'smtp': {'name': 'gokapi-smtp'}}, 'credencial SMTP'
assert w['name'] == 'archivo-por-caducar — resumen diario', 'nombre del workflow'
print('KIT_OK')
PYK
EOF
)"
```

Commit de la Tarea 2: rutas exactamente `n8n/workflows/archivo-por-caducar.json n8n/README.md .github/workflows/ci.yml`.

## Tarea 3 — README

- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), bajo un encabezado exacto `## Credenciales`: la credencial `gokapi-api` es una clave de API
  de Gokapi **solo con el permiso de clave `VIEW`** y ningún otro (sin subir, borrar, reemplazar ni administrar). Como
  el kit despliega con `GOKAPI_DISABLE_API_MENU: "true"` (`compose.yaml:31`; la API está oculta a los no
  administradores, `docs/cifrado-y-limites.md:14`), **la crea el administrador** desde su menú de claves de API y le
  deja solo `VIEW`. Advertir: esa clave ve **todos** los archivos y sus `Id`, que son los enlaces de descarga; guardarla
  solo en la credencial de n8n y rotarla si se sospecha filtración. Explicar por qué el correo lleva solo 4 caracteres
  del `Id` y el enlace al panel (el `Id` completo es el enlace público); citar la URL de la especificación oficial; la credencial Header Auth se crea con `Name` =
  `apikey` y `Value` = la clave (sin mostrar ningún valor); qué pasa con una respuesta `null` (un ítem vacío que el
  Filter descarta: sin correo ni error, con la evidencia del fuente citada en la Tarea 2)
  y cómo cambiar la hora y la zona del disparador; la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n** con que se escribieron (`n8n >= X.Y`, confirmada en docs.n8n.io para
  cada nodo usado: `Filter`, `Aggregate`, `Schedule Trigger` con `triggerAtHour`; evidencia
  aceptada: el paquete publicado `n8n-nodes-base@X.Y.0` declara la `typeVersion`), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).
  Además: si el `Filter` no deja ítems no se envía correo, así que el cliente no distingue «nada por caducar» de «no
  corrió»; la única señal de fallo es el `errorWorkflow` que asigna tras importar (`settings.errorWorkflow`). Y qué
  cambió respecto de la descripción original (el correo lleva id, caducidad y descargas restantes; nunca el nombre).
  Frases **literales** obligatorias (las comprueba la verificación): «Header Auth con `Name` = `apikey`», «permiso de
  usuario `LIST`», «si la API responde `null`, no se envía correo ni hay error», «la zona por defecto es
  `America/Santiago` y la hora se cambia en `triggerAtHour`», «el cliente no distingue nada por caducar de no corrió» y
  «el correo nunca lleva el nombre del archivo».
  Además, bajo `## Credenciales` o una sección de seguridad: (a) explicar que `Avisar por correo` lleva
  `options.appendAttribution: false` para no añadir la firma de n8n con su enlace de seguimiento (cita
  `EmailSend/v2/send.operation.js:254-260` de `n8n-nodes-base@1.64.0`); (b) la frase literal «la referencia muestra 4
  caracteres del `Id`; no reduzca la longitud de los ids de Gokapi por debajo del valor por defecto ni reenvíe estos
  correos fuera del equipo administrador» (mostrar 4 caracteres del token del enlace público reduce su espacio de
  búsqueda: fuga parcial controlada).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q errorWorkflow n8n/README.md && grep -qi \"Save failed production executions\" n8n/README.md && grep -qx \"## Credenciales\" n8n/README.md && grep -q gokapi-api n8n/README.md && grep -q VIEW n8n/README.md && grep -q Forceu/Gokapi n8n/README.md && grep -q GOKAPI_DISABLE_API_MENU n8n/README.md && grep -q appendAttribution n8n/README.md && grep -qF \"no reduzca la longitud de los ids de Gokapi\" n8n/README.md && grep -qF \"fuera del equipo administrador\" n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 3 'bash -c "grep -qF \"Header Auth con\" n8n/README.md && grep -qF \"apikey\" n8n/README.md && grep -qF \"permiso de usuario\" n8n/README.md && grep -qF \"LIST\" n8n/README.md && grep -qF \"no se envía correo ni hay error\" n8n/README.md && grep -qF \"America/Santiago\" n8n/README.md && grep -qF \"triggerAtHour\" n8n/README.md && grep -qF \"no distingue nada por caducar de no corrió\" n8n/README.md && grep -qF \"nunca lleva el nombre del archivo\" n8n/README.md"'
```

Commit de la Tarea 3: ruta exactamente `n8n/README.md`.

## Tarea 4 — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 final 'bash -c "! git log f45fc2e..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 final 'gitleaks detect --source . --no-banner --redact'
```
Alcance de los escáneres: un hallazgo de `red-team-fuzzer` o `universal-pattern-detector` **fuera de `n8n/` y
`.github/workflows/ci.yml` no se corrige**: se anota en `bloqueo.md` con archivo:línea y se sigue. Solo se corrigen los
hallazgos dentro de esas rutas.
Rutas commiteadas en la rama (lo único fuera de `n8n/` y `ci.yml` admitido es el plan viejo
`.superpowers/minimax/n8n-gokapi/plan.md`, ya commiteado antes de este plan):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-gokapi-r5 final 'bash -c "test -z \"\$(git diff --name-only f45fc2e..HEAD | grep -vxE \"n8n/.*|\.github/workflows/ci\.yml|\.superpowers/minimax/n8n-gokapi/plan\.md\")\""'`
Si `gitleaks` no está instalado, no se instala: se anota en `bloqueo.md` y en el informe (la CI lo corre en
`ci.yml:101`).

## Crítica Opus ronda 4 (10-dic): resolución

Las 8 objeciones se aplicaron: tipos `string`/`number` en `Config` y `Campos aviso` (con `String(...)` en
`remaining_count`), `parameters` literales del Filter, `id` UUID v4 y `position` por nodo, escape de `\\n` explicado,
chequeo `KIT_OK` ampliado (HTTP, credenciales, correo, nombre del workflow), `appendAttribution` y la frase de los 4
caracteres pedidos en la Tarea 3 con su grep, y el rojo por `ENOENT` aceptado de forma explícita.

## Sellado forzado (César, 10-dic)

Ronda 5 de 5 de crítica Opus agotada (rondas en `consultas.log`). Las cinco objeciones de la ronda 5 se aplicaron
arriba; ninguna queda pendiente sin aplicar, y todas eran menores (ninguna bloquea la construcción, ninguna es de
seguridad, ningún test resulta imposible ni trivial):
- (1) `options: {}` de `Listar archivos` dado literal: coherencia texto/chequeo. Menor.
- (2) grep de la frase de seguridad de los 4 caracteres, ahora con `grep -qF` de sus dos trozos: forma de verificación. Menor.
- (3) requisitos del README sin grep: frases literales y greps añadidos. Menor.
- (4) alcance de los escáneres: hallazgos fuera de `n8n/` y `ci.yml` se anotan, no se corrigen. Menor (proceso).
- (5) rutas de cada commit fijadas y comprobación final de rutas. Menor.
El ejemplo conforme del arquitecto (`scratchpad/gk`) pasa el test 15/15 y `KIT_OK`. Se sella con `ARQ_CRITICA_PLAN=0`.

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `gokapi-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Crítica de Opus (10-dic, ronda 1 del sellado r5)

Ronda 2 (8 objeciones), aplicadas: sin `Split Out` y `Filter` con guardas `?.` (1); chequeo propio del kit que fija
los campos del correo y del `Set` (2); `Config` con `https://REEMPLAZAR`, `REEMPLAZAR@example.cl` y números tipados (3);
`emailSend` completo (4); credencial Header Auth explícita (5); textos «sin caducidad»/«sin límite» (6);
`settings.timezone` (7); `Filter` de una condición booleana (8).

Ronda 1: las 9 objeciones de `critica-plan.md` quedaron aplicadas: sangría del paso de checkout medida en su línea «- » y
punto de inserción exacto en el CI (1); hora literal en el Schedule Trigger (2); cadena de nodos y campos de Gokapi
confirmados en la especificación oficial v2.2.4 (3); el Filter excluye archivos sin caducidad ni límite (4);
descripción de `kit.json` coherente con la minimización (5); permisos `VIEW`/`LIST` y advertencia de clave de
administrador (6); comando de la Tarea 3 que comprueba lo que exige (7); «Estado previo» reducido a una línea (8);
resumen vacío y `errorWorkflow` documentados (9).

## Crítica de Opus, ronda 3 (10-dic): resolución

Las 11 objeciones se verificaron y se aplicaron: (1) el `Id` es el enlace público de descarga → `ref` de 4 caracteres
y enlace al panel; (2) respuesta `null` verificada en el fuente de `n8n-nodes-base@1.64.0` (archivo:línea en la Tarea 2);
(3) `typeVersion` fijas con evidencia del tarball 1.64.0; (4) cadena con una sola salida por nodo, `leftValue` y
operador literales en el chequeo; (5) JSON literal del disparador, del Aggregate y `name`; (6) la clave `VIEW` la crea
el administrador (API oculta por `GOKAPI_DISABLE_API_MENU`) y el README lo exige; (7) `appendAttribution: false`;
(8) «descargas restantes: sin límite» y asunto literal; (9) Diagnóstico corregido; (10) escáneres y gitleaks en el
cierre; (11) Config solo en `toEmail` y en el enlace al panel, asertado.

## Datos de cliente: no

PLAN_LISTO
