# Plan — workflow n8n del kit hefesto-notas-memos-supabase (`n8n-memos-r6`)

> 10-dic-2026. Arquitecto: Claude Opus. Constructor: subagente `implementador-tdd` (Sonnet). Crítica y revisión: Opus
> (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`). **Excepción al flujo global (MiniMax construye, Copilot revisa)
> autorizada por César el 10-dic-2026 para este carril (c07): «solo Claude Opus + modelos baratos, máximos subagentes»;
> el brief del carril fija `implementador-tdd` como constructor y crítica/revisión solo con Claude.** Rama `feature/n8n-workflows` del worktree
> `/home/cesar/ai-worktrees/n8n-memos`, base `origin/main` `f12c8df`. Reemplaza a `n8n-memos-r5` (no sellado: la
> crítica de Opus del 10-dic dio 9 objeciones; todas se resuelven abajo).

## Diagnóstico

Medido el 10-dic en el worktree:

- `git log --oneline -3` → `3ad6c3f docs(plan): workflows n8n del kit`, `f12c8df Merge pull request #1 …`. No existen
  `n8n/` ni `.github/` (`ls .github` → «No existe el archivo o directorio»). Este kit no tiene CI: la Tarea 2 crea
  `.github/workflows/n8n.yml` completo.
- `compose.yaml:28` → `image: neosmemo/memos:0.31.0@sha256:24c2…`. La app es Memos 0.31.0.
- `docs/INTEGRACIONES.md:2` exige HTTPS, cuenta dedicada y token fuera del JSON exportado; `:4` define el caso: «registrar
  una bitácora después de un despliegue … Crear nota privada, probar lectura por usuario autorizado y rechazo con otro
  usuario. Gestionar duplicados y reintentos en el emisor».
- `docs/SOURCES.md` solo cita fuentes de despliegue; las de la API se fijan aquí.

**API de Memos 0.31.0, verificada por el arquitecto en el código fuente de la etiqueta `v0.31.0`
(commit `2b2192d4e153bd04f1d325b60fd880cf00d68b01`, leído con `gh api repos/usememos/memos/contents/…?ref=v0.31.0`):**

- `proto/api/v1/memo_service.proto:22-28`: `rpc CreateMemo` → `post: "/api/v1/memos"`, `body: "memo"`. El cuerpo HTTP es
  el objeto `Memo` directo: `{"content": "...", "visibility": "PRIVATE"}`.
- `memo_service.proto:234-241`: `content` (Markdown, requerido) y `visibility`.
- `memo_service.proto:153-163`: `enum Visibility { VISIBILITY_UNSPECIFIED = 0; PRIVATE = 1; PROTECTED = 2; PUBLIC = 3;
  SPACE = 4; }`. `PRIVATE`: solo el creador lee la nota. Solo se usa `PRIVATE`.
- `memo_service.proto:243-244`: `tags` es de solo salida, extraído del contenido: `#despliegue` en el texto crea la etiqueta.
- `memo_service.proto:305-313`: `CreateMemoRequest.memo_id` es opcional; no se usa (los duplicados los gestiona el emisor,
  `docs/INTEGRACIONES.md:4`).
- Autenticación: `server/auth/extract.go:8-11` (`ExtractBearerToken`: `Authorization: Bearer {token}`);
  `server/auth/authenticator.go:150-174` (`resolveBearer` acepta Access Token V2 o Personal Access Token);
  `server/auth/token.go:52` (`PersonalAccessTokenPrefix = "memos_pat_"`). En n8n: `authentication: genericCredentialType`,
  `genericAuthType: httpHeaderAuth`, credencial `memos-api` de tipo «Header Auth» (`httpHeaderAuth`) con nombre de
  cabecera `Authorization` y valor `Bearer memos_pat_…` (PAT de una cuenta dedicada). **No** se usa `httpBearerAuth`:
  el tarball de `n8n-nodes-base@1.64.0` (`npm pack`, 10-dic, arquitecto) no trae `dist/credentials/HttpBearerAuth.credentials.js`
  (solo `HttpHeaderAuth.credentials.js`); sí lo trae `n8n-nodes-base@2.50.9`. Con Bearer Auth el README no podría
  prometer `n8n >= 1.64` (crítica ronda 4, objeción 2, opción b).
- Fuente que cita el README para `/api/v1/memos`:
  `https://github.com/usememos/memos/blob/v0.31.0/proto/api/v1/memo_service.proto`.

**Nodos n8n (verificados por el arquitecto en `n8n-io/n8n`, rama principal):** Webhook `httpMethod`, `authentication:
headerAuth` (credencial `httpHeaderAuth`), `responseMode: responseNode` (`nodes/Webhook/description.ts:72,113,166,228,235`);
Respond to Webhook `respondWith: json`, `responseBody`, `options.responseCode` (`RespondToWebhook.node.ts:32,52,183,286`);
credencial `httpHeaderAuth` también para `memos-api` (ver arriba: `HttpBearerAuth` no existe en `n8n-nodes-base@1.64.0`); IF v2 con
`conditions.combinator`, `conditions.options.typeValidation: strict` y operador de texto `regex`
(`If/V2/IfV2.node.ts:48-58`, `workflow/src/node-parameters/filter-parameter.ts:537`). `typeVersion` fijadas (las mismas de los
kits n8n hermanos ya construidos, con README `n8n >= 1.64` y evidencia `n8n-nodes-base@1.64.0`): webhook `2`, set `3.4`,
if `2.2`, httpRequest `4.2`, respondToWebhook `1.1`.

**Prueba del test en seco (arquitecto, 10-dic, repetida tras la ronda 2):** el test literal de la Tarea 1 corre verde (17/17) contra un ejemplo
conforme armado fuera del repo, y falla con cada una de estas mutaciones: visibilidad `PUBLIC`, webhook `GET`,
`responseMode: onReceived`, regex del enlace cambiada, IF verdadero conectado a la respuesta 400, `includeOtherFields: false` en Config.

**Objeciones de la crítica de `n8n-memos-r5` (Opus, 10-dic) y cómo se resuelven:**

1. Test sin nada propio del kit → test `bitacora-despliegue.json: webhook POST autenticado…` al final del test literal
   (POST, `responseNode`, `PRIVATE` exacto, `#despliegue`, validación antes del POST, respuestas 201 y 400).
2. Respuestas del webhook sin definir → Tarea 2 fija `httpMethod: POST`, `headerAuth` + `memos-webhook`,
   `responseMode: responseNode`, IF verdadero → HTTP → 201 `{"ok":true}`, IF falso → 400 `{"ok":false}`, error HTTP sin
   `onError` (n8n responde 5xx y el emisor reintenta). El test lo comprueba.
3. «Validar campos» ambiguo → cuatro regex exactas en un IF AND estricto (constante `REGLAS` del test), documentadas en el README.
4. Cuerpo JSON por concatenación → `jsonBody` exacto con `JSON.stringify` (constante `CUERPO_MEMO` del test).
5. API sin confirmar → fijada arriba con archivo:línea de `v0.31.0` y auth Bearer; plan B en las reglas.
6. CI como edición de un archivo inexistente → contenido literal de `.github/workflows/n8n.yml` en la Tarea 2.
7. Reglas de plantilla que no aplican → quitadas (avisos, correo, `memos-smtp`, `aviso_para`, `Wait`, `Remove Duplicates`,
   «Estado previo»); la Tarea 2 lo dice explícito.
8. Grep de la Tarea 3 sin valor → el test de README exige esas cadenas y la verificación de la Tarea 2 corre el grep de la
   crítica.
9. Webhook sin fila en el README → el test exige la fila `webhook … bitacora-despliegue`.

**Objeciones de la crítica de la ronda 2 (r6, Opus, 10-dic) y cómo se resuelven:**

1. Push con upstream `main` (`.git/config`: la rama sigue a `refs/heads/main`) → la Tarea final fija
   `git push -u origin feature/n8n-workflows:feature/n8n-workflows` y comprueba el upstream antes de la PR.
2. Cuerpo `null` daba 5xx → los `leftValue` son `{{ String(($json.body || {}).<campo> || '') }}` (ES5, sin `?.`): un
   cuerpo nulo o sin objeto da cadena vacía, falla la regex y responde 400. `CUERPO_MEMO` sigue con `$json.body.<campo>`
   porque solo se evalúa en la rama verdadera del IF, donde los cuatro campos existen y calzan su regex.
3. El README ahora dice que una ejecución guardada contiene el payload **y las cabeceras** (incluido el token de
   `memos-webhook`) y que se rota tras depurar; el test exige la palabra `cabeceras`.
4. «Etiquetas falsas»: la regex del enlace excluye además `#` y `` ` `` (`^https://[^\s<>()\[\]"'#`]{1,500}$`); ningún
   campo admite `#`, así que la promesa del README es cierta.
5. Constructor y cadena de revisión: excepción de César del 10-dic citada en el encabezado.

**Objeción de la ronda 3 (r6, Opus, 10-dic) y cómo se resuelve:** el test no comprobaba que `Config` deje pasar el
`body` del webhook (en Set 3.3+ `includeOtherFields` vale `false` por defecto) → el test exige `type: set`,
`includeOtherFields: true` e `include` ausente o `all`; mutación agregada a la prueba en seco. Observación menor
incorporada: el README pide limitar peticiones al webhook en el proxy inverso.

Correcciones comunes de `~/ai-worktrees/_carriles/n8n/pendientes-r6.md`: la descripción de `kit.json` no contradice las
reglas (revisada); sin conteos con tope (no hay consulta paginada); el `HTTP Request` existe porque el workflow escribe en la API.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es un workflow declarativo de n8n (JSON), un YAML de CI y un test de contrato; no hay código
de aplicación ni tres casos concretos que lo justifiquen.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/n8n-memos` (rama `feature/n8n-workflows`). Nunca `cd`: usa rutas absolutas,
  `git -C /home/cesar/ai-worktrees/n8n-memos` y `env -C /home/cesar/ai-worktrees/n8n-memos <cmd>`. No toques el checkout
  principal `/home/cesar/Dev/personal/mvp/hefesto-notas-memos-supabase` (otra sesión lo usa).
- TDD: en la Tarea 1 el primer comando es la verificación `--rojo` (el test falla porque no existe `n8n/workflows/`). Toda
  evidencia con `env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 <N|final> [--rojo] '<cmd>'`
  (comandos literales abajo). `verificacion.txt` es de solo anexar: nunca lo edites.
- El test de la Tarea 1 es **literal**: cópialo carácter a carácter. Si un test parece contradictorio o imposible,
  **para y reporta**; no lo cambies.
- Commit por tarea, con el mensaje literal de cada tarea:
  `git -C /home/cesar/ai-worktrees/n8n-memos add -- <rutas>` (archivos nuevos) y luego
  `git -C /home/cesar/ai-worktrees/n8n-memos -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Sin atribución a IA (nada de `Co-Authored-By`).
- Prohibido: Docker, `gh`, push, PR, merge, `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`,
  `git reset --hard`, borrar ramas o worktrees, `ARQ_CRITICA_PLAN=0`, tocar archivos fuera de `n8n/` y `.github/workflows/n8n.yml`.

## Reglas del kit

- Todo vive en `n8n/` (`kit.json`, `README.md`, `workflows/bitacora-despliegue.json`, `test/workflows.test.mjs`) más
  `.github/workflows/n8n.yml`.
- Un solo workflow, `bitacora-despliegue.json` (tipo `sincronizacion`). Este kit **no** lleva `emailSend`, `Remove
  Duplicates`, `Wait`, `aviso_para`, `Schedule Trigger` ni credencial `-smtp`.
- `active: false`; `settings` = `{"saveDataSuccessExecution": "none", "saveDataErrorExecution": "none",
  "saveManualExecutions": false, "executionOrder": "v1"}`. Sin `pinData`, `staticData` ni `meta.instanceId`.
- Credenciales solo por nombre (`{"name": "..."}`, sin `id`): `memos-webhook` (tipo `httpHeaderAuth`) en el Webhook y
  `memos-api` (tipo `httpHeaderAuth`, cabecera `Authorization: Bearer …`) en el HTTP Request. Ningún token, correo real ni host literal en el JSON.
- Ningún nodo con `continueOnFail`, `onError` ni `neverError`.
- **Plan B (API):** si al construir aparece evidencia de que `POST /api/v1/memos` con `{content, visibility}` y Bearer no
  vale en 0.31.0, **no** improvises: para y reporta con la evidencia (el arquitecto decide: quitar el workflow y listarlo en
  «Descartados» deja cero workflows, así que el kit no se entrega).

## Tarea 1 — Contrato: `kit.json` y test (rojo)

**Pasos**

1. Crear `n8n/kit.json` con este contenido literal:

```json
{
  "kit": "hefesto-notas-memos-supabase",
  "app": "Memos 0.31.0 + Postgres",
  "credenciales": [
    "memos-api",
    "memos-webhook"
  ],
  "workflows": [
    {
      "archivo": "bitacora-despliegue.json",
      "tipo": "sincronizacion",
      "descripcion": "webhook entrante POST con headerAuth {proyecto, version, resultado, enlace} validado por regex -> POST /api/v1/memos con visibilidad PRIVATE y etiqueta #despliegue; responde 201 o 400"
    }
  ]
}
```

2. Crear `n8n/test/workflows.test.mjs` con este contenido literal (contrato común de la plantilla n8n r5 más el contrato
   propio del kit al final):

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

// ---- Contrato propio del kit memos (r6) ----
// Reglas de validación del payload del webhook (el README las documenta tal cual).
const REGLAS = {
  proyecto: String.raw`^[A-Za-z0-9._-]{1,64}$`,
  version: String.raw`^[A-Za-z0-9._+-]{1,64}$`,
  resultado: String.raw`^(exito|fallo)$`,
  enlace: '^https://[^\\s<>()\\[\\]"\'#`]{1,500}$',
};
const CUERPO_MEMO = String.raw`={{ JSON.stringify({ content: '#despliegue ' + $json.body.proyecto + ' ' + $json.body.version + ' ' + $json.body.resultado + '\n' + $json.body.enlace, visibility: 'PRIVATE' }) }}`;
const PROTO = 'https://github.com/usememos/memos/blob/v0.31.0/proto/api/v1/memo_service.proto';

test('bitacora-despliegue.json: webhook POST autenticado, validación estricta y nota PRIVATE en Memos', () => {
  const w = leer('bitacora-despliegue.json');
  const sal = (n, i) => (w.connections?.[n]?.main?.[i] ?? []).map((c) => c.node);

  // Webhook: POST, headerAuth con memos-webhook, responde un nodo Respond to Webhook (no al recibir).
  const hooks = w.nodes.filter((n) => n.type === 'n8n-nodes-base.webhook');
  assert.equal(hooks.length, 1, 'exactamente un Webhook');
  const hook = hooks[0];
  assert.equal(hook.parameters?.httpMethod, 'POST', 'el webhook escucha POST');
  assert.equal(hook.parameters?.authentication, 'headerAuth');
  assert.deepEqual(hook.credentials, { httpHeaderAuth: { name: 'memos-webhook' } });
  assert.equal(hook.parameters?.responseMode, 'responseNode', 'responde un Respond to Webhook después del POST a Memos');

  // Config: solo la URL base.
  const config = w.nodes.find((n) => n.name === 'Config');
  assert.deepEqual(
    (config?.parameters?.assignments?.assignments ?? []).map((a) => [a.name, a.value]),
    [['base_url', 'https://REEMPLAZAR.example.cl']],
    'Config solo lleva base_url = https://REEMPLAZAR.example.cl',
  );
  assert.equal(config?.type, 'n8n-nodes-base.set', 'Config es un Set');
  assert.equal(config?.parameters?.includeOtherFields, true, 'Config deja pasar body del webhook (includeOtherFields: true)');
  assert.ok([undefined, 'all'].includes(config?.parameters?.include), 'Config incluye todos los campos de entrada');
  assert.deepEqual(sal(hook.name, 0), ['Config'], 'Webhook → Config');

  // Validación: un único IF, AND, estricto, sensible a mayúsculas, una regex por campo.
  const ifs = w.nodes.filter((n) => n.type === 'n8n-nodes-base.if');
  assert.equal(ifs.length, 1, 'un único IF de validación');
  const v = ifs[0];
  assert.deepEqual(sal('Config', 0), [v.name], 'Config → IF de validación');
  const conds = v.parameters?.conditions ?? {};
  assert.equal(conds.combinator, 'and');
  assert.equal(conds.options?.typeValidation, 'strict');
  assert.equal(conds.options?.caseSensitive, true);
  assert.notEqual(v.parameters?.looseTypeValidation, true, 'sin looseTypeValidation');
  const lista = conds.conditions ?? [];
  assert.equal(lista.length, 4, 'cuatro condiciones: proyecto, version, resultado, enlace');
  const reglas = {};
  for (const c of lista) {
    assert.equal(c.operator?.type, 'string', `condición ${c.leftValue}: operador de texto`);
    assert.equal(c.operator?.operation, 'regex', `condición ${c.leftValue}: operación regex`);
    const m = String(c.leftValue).match(/^=\{\{\s*String\(\s*\(\$json\.body \|\| \{\}\)\.(\w+) \|\| ''\s*\)\s*\}\}$/);
    assert.ok(m, `leftValue ${c.leftValue}: debe ser exactamente {{ String(($json.body || {}).<campo> || '') }} (un cuerpo null da 400, no 5xx)`);
    reglas[m[1]] = c.rightValue;
  }
  assert.deepEqual(reglas, REGLAS, 'regex exactas por campo');

  // POST a Memos: un único HTTP Request, Header Auth (Authorization: Bearer) con memos-api, cuerpo con JSON.stringify y visibilidad PRIVATE.
  const http = w.nodes.filter((n) => n.type === 'n8n-nodes-base.httpRequest');
  assert.equal(http.length, 1, 'exactamente un HTTP Request');
  const p = http[0].parameters ?? {};
  assert.equal(p.method, 'POST');
  assert.match(String(p.url), /^=\{\{\s*\$\('Config'\)\.first\(\)\.json\.base_url\s*\}\}\/api\/v1\/memos$/, 'url = {{ $(\'Config\').first().json.base_url }}/api/v1/memos');
  assert.equal(p.authentication, 'genericCredentialType');
  assert.equal(p.genericAuthType, 'httpHeaderAuth', 'httpBearerAuth no existe en n8n-nodes-base@1.64.0');
  assert.deepEqual(http[0].credentials, { httpHeaderAuth: { name: 'memos-api' } });
  assert.equal(p.sendBody, true);
  assert.equal(p.contentType, 'json');
  assert.equal(p.specifyBody, 'json');
  assert.equal(p.jsonBody, CUERPO_MEMO, 'cuerpo exacto: JSON.stringify con #despliegue y visibility PRIVATE');
  assert.ok([undefined, 'stopWorkflow'].includes(http[0].onError), 'un error de Memos termina la ejecución (5xx al emisor)');
  assert.doesNotMatch(JSON.stringify(w), /\b(PUBLIC|PROTECTED|SPACE)\b/, 'ninguna visibilidad distinta de PRIVATE');

  // Respuestas: 201 {"ok":true} tras crear y 400 {"ok":false} si no valida; nunca la nota de Memos.
  const resp = w.nodes.filter((n) => n.type === 'n8n-nodes-base.respondToWebhook');
  assert.equal(resp.length, 2, 'dos Respond to Webhook: 201 y 400');
  const porCodigo = Object.fromEntries(resp.map((r) => [String(r.parameters?.options?.responseCode), r]));
  assert.deepEqual(Object.keys(porCodigo).sort(), ['201', '400']);
  for (const [cod, cuerpo] of [['201', '{"ok":true}'], ['400', '{"ok":false}']]) {
    assert.equal(porCodigo[cod].parameters?.respondWith, 'json', `respuesta ${cod}: respondWith json`);
    assert.equal(porCodigo[cod].parameters?.responseBody, cuerpo, `respuesta ${cod}: cuerpo literal ${cuerpo}`);
  }
  assert.deepEqual(sal(v.name, 0), [http[0].name], 'IF verdadero → HTTP Request');
  assert.deepEqual(sal(v.name, 1), [porCodigo['400'].name], 'IF falso → respuesta 400');
  assert.deepEqual(sal(http[0].name, 0), [porCodigo['201'].name], 'HTTP Request → respuesta 201');
  const sinValidar = alcanzables(w, [hook.name], new Set([v.name]));
  assert.ok(!sinValidar.has(http[0].name), 'el POST se alcanza sin validar');
});

test('README: webhook, contrato del payload, fuente de la API y operación', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  const filas = readme.split('\n').filter((l) => l.trim().startsWith('|'));
  assert.ok(filas.some((l) => /webhook/i.test(l) && l.includes('bitacora-despliegue')), 'README sin fila del webhook bitacora-despliegue');
  assert.ok(filas.some((l) => l.includes('/api/v1/memos') && l.includes(PROTO)), `README: la fila de /api/v1/memos cita ${PROTO}`);
  for (const r of Object.values(REGLAS)) assert.ok(readme.includes(r), `README sin la regla ${r}`);
  for (const t of ['errorWorkflow', 'memos-webhook', 'memos-api', 'PRIVATE', '#despliegue', 'openssl rand -hex 32', 'otro usuario', 'reintent', 'memos_pat_', '201', '400', 'cabeceras']) {
    assert.ok(readme.includes(t), `README sin «${t}»`);
  }
});
```

**Tests de aceptación** (todos en `n8n/test/workflows.test.mjs`): hoy son **rojos** todos, porque el archivo de test
falla al cargar (`readdirSync` de `n8n/workflows/`, que no existe). Tras la Tarea 2 quedan 17 tests en verde, entre ellos
`bitacora-despliegue.json: webhook POST autenticado, validación estricta y nota PRIVATE en Memos` y
`README: webhook, contrato del payload, fuente de la API y operación`.

**Verificación** (rojo esperado; salida distinta de 0):

```bash
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

**Commit:** rutas `n8n/kit.json n8n/test/workflows.test.mjs`, mensaje
`test(n8n): contrato del workflow de bitácora de despliegue en Memos (rojo: aún sin workflows)`.

## Tarea 2 — Workflow, CI y README (verde)

**Pasos**

1. Crear `n8n/workflows/bitacora-despliegue.json` con este contenido literal. Flujo: Webhook (POST, `headerAuth` con
   `memos-webhook`, `responseMode: responseNode`) → `Config` (solo `base_url`) → IF `Validar` (AND estricto, sensible a
   mayúsculas; cuatro regex sobre `String(($json.body || {}).<campo> || '')`, así un cuerpo nulo da 400) → verdadero: `Crear memo` (POST con Header Auth `memos-api`, `Authorization: Bearer …`, cuerpo con `JSON.stringify`, visibilidad
   `PRIVATE`) → `Responder 201` `{"ok":true}`; falso: `Responder 400` `{"ok":false}`. Sin `onError`: si Memos falla, la
   ejecución falla y n8n responde 5xx, así el emisor reintenta. La respuesta 201 no devuelve la nota de Memos (trae
   `content` y `creator`). En el archivo JSON, el `\\n` del `jsonBody` es una barra invertida escapada: al leerlo queda la
   secuencia `\n` de JavaScript dentro de la expresión (el test compara la cadena exacta).

```json
{
  "name": "bitacora-despliegue — Memos",
  "active": false,
  "settings": {
    "saveDataSuccessExecution": "none",
    "saveDataErrorExecution": "none",
    "saveManualExecutions": false,
    "executionOrder": "v1"
  },
  "nodes": [
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b01",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [
        0,
        0
      ],
      "webhookId": "5c1d9e2a-7b3f-4e8a-b6c4-2f0a1d3e5b77",
      "parameters": {
        "httpMethod": "POST",
        "path": "bitacora-despliegue",
        "authentication": "headerAuth",
        "responseMode": "responseNode",
        "options": {}
      },
      "credentials": {
        "httpHeaderAuth": {
          "name": "memos-webhook"
        }
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b02",
      "name": "Config",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        200,
        0
      ],
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "1",
              "name": "base_url",
              "value": "https://REEMPLAZAR.example.cl",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b03",
      "name": "Validar",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [
        400,
        0
      ],
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "proyecto",
              "leftValue": "={{ String(($json.body || {}).proyecto || '') }}",
              "rightValue": "^[A-Za-z0-9._-]{1,64}$",
              "operator": {
                "type": "string",
                "operation": "regex"
              }
            },
            {
              "id": "version",
              "leftValue": "={{ String(($json.body || {}).version || '') }}",
              "rightValue": "^[A-Za-z0-9._+-]{1,64}$",
              "operator": {
                "type": "string",
                "operation": "regex"
              }
            },
            {
              "id": "resultado",
              "leftValue": "={{ String(($json.body || {}).resultado || '') }}",
              "rightValue": "^(exito|fallo)$",
              "operator": {
                "type": "string",
                "operation": "regex"
              }
            },
            {
              "id": "enlace",
              "leftValue": "={{ String(($json.body || {}).enlace || '') }}",
              "rightValue": "^https://[^\\s<>()\\[\\]\"'#`]{1,500}$",
              "operator": {
                "type": "string",
                "operation": "regex"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b04",
      "name": "Crear memo",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        600,
        0
      ],
      "parameters": {
        "method": "POST",
        "url": "={{ $('Config').first().json.base_url }}/api/v1/memos",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "sendBody": true,
        "contentType": "json",
        "specifyBody": "json",
        "jsonBody": "={{ JSON.stringify({ content: '#despliegue ' + $json.body.proyecto + ' ' + $json.body.version + ' ' + $json.body.resultado + '\\n' + $json.body.enlace, visibility: 'PRIVATE' }) }}",
        "options": {}
      },
      "credentials": {
        "httpHeaderAuth": {
          "name": "memos-api"
        }
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b05",
      "name": "Responder 201",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.1,
      "position": [
        800,
        0
      ],
      "parameters": {
        "respondWith": "json",
        "responseBody": "{\"ok\":true}",
        "options": {
          "responseCode": 201
        }
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b06",
      "name": "Responder 400",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.1,
      "position": [
        600,
        200
      ],
      "parameters": {
        "respondWith": "json",
        "responseBody": "{\"ok\":false}",
        "options": {
          "responseCode": 400
        }
      }
    }
  ],
  "connections": {
    "Webhook": {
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
            "node": "Validar",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Validar": {
      "main": [
        [
          {
            "node": "Crear memo",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Responder 400",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Crear memo": {
      "main": [
        [
          {
            "node": "Responder 201",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

2. Crear `.github/workflows/n8n.yml` con este contenido literal (el repo no tiene CI; este es el único workflow):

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

3. Crear `n8n/README.md` con este contenido literal (va entre `~~~~`; las líneas `~~~~` no son parte del archivo):

~~~~markdown
# Workflow n8n del kit hefesto-notas-memos-supabase

Un workflow para importar en el n8n **del cliente**: registra en Memos 0.31.0 una nota privada por cada despliegue que
informe un sistema externo (caso inicial de `docs/INTEGRACIONES.md`). Hefesto no aloja n8n para el cliente.

## Qué hace

| workflow | disparador → acción |
|---|---|
| `bitacora-despliegue.json` | Webhook POST autenticado → valida el payload → `POST /api/v1/memos` con visibilidad `PRIVATE` y etiqueta `#despliegue` → responde 201 `{"ok":true}`; si el payload no valida, 400 `{"ok":false}` |

## Endpoints y eventos

| endpoint/evento | URL de la doc oficial de la app | versión |
|---|---|---|
| `POST /api/v1/memos` (CreateMemo, cuerpo `{content, visibility}`, auth `Authorization: Bearer`; no pagina) | https://github.com/usememos/memos/blob/v0.31.0/proto/api/v1/memo_service.proto | Memos 0.31.0 |
| webhook bitacora-despliegue (POST, cabecera de memos-webhook) | — (lo expone n8n) | payload `{proyecto, version, resultado, enlace}` |

Autenticación de Memos verificada en `server/auth/extract.go` y `server/auth/authenticator.go` de la etiqueta
`v0.31.0`: acepta un Personal Access Token (prefijo `memos_pat_`) en `Authorization: Bearer`.

## Contrato del payload (lo valida el nodo IF «Validar», todas las reglas a la vez)

- `proyecto`: `^[A-Za-z0-9._-]{1,64}$`
- `version`: `^[A-Za-z0-9._+-]{1,64}$`
- `resultado`: `^(exito|fallo)$`
- `enlace`: `` ^https://[^\s<>()\[\]"'#`]{1,500}$ ``

Ejemplo: `{"proyecto": "portal", "version": "1.4.2", "resultado": "exito", "enlace": "https://ci.example.cl/runs/42"}`.
La nota queda como `#despliegue portal 1.4.2 exito` y, en la línea siguiente, el enlace. Las reglas impiden saltos de
línea, etiquetas falsas (ningún campo admite `#`), enlaces que no sean `https://` y textos enormes en la nota. No envíes credenciales ni datos
personales en el payload.

## Respuestas y reintentos

- 201 `{"ok":true}`: nota creada. No devuelve la nota.
- 400 `{"ok":false}`: payload inválido. No reintentar sin corregirlo.
- 403: cabecera de `memos-webhook` ausente o incorrecta (la responde n8n).
- 5xx: falló Memos o n8n. El emisor debe reintentar con espera creciente (por ejemplo 1, 5 y 15 minutos). Un reintento
  puede duplicar la nota si Memos la creó y la respuesta se perdió: los duplicados y reintentos los gestiona el emisor
  (`docs/INTEGRACIONES.md`).

## Credenciales (se reasignan tras importar: el JSON las trae solo por nombre)

- `memos-api` — tipo **Header Auth** (`httpHeaderAuth`; n8n 1.64 no trae «Bearer Auth»). Nombre de cabecera
  `Authorization`; valor `Bearer memos_pat_…`, con un Personal Access Token de una
  **cuenta dedicada** de Memos que no sea administradora, creado en la configuración de esa cuenta (tokens de acceso personales). Si la
  versión instalada permite fijar vencimiento, fíjalo y rota el token antes de que venza; rótalo también al cambiar de
  responsable. Riesgo: quien tenga el token puede crear y leer las notas de esa cuenta.
- `memos-webhook` — tipo **Header Auth** (`httpHeaderAuth`). Nombre de cabecera, por ejemplo `X-Hefesto-Token`; valor
  generado con `openssl rand -hex 32` y guardado solo en n8n y en el gestor de secretos del emisor. Rótalo si se filtra.

## Qué reemplazar tras importar

- Nodo `Config`: `base_url` = la URL HTTPS de tu Memos (sin barra final), en lugar de `https://REEMPLAZAR.example.cl`.
- Asigna las dos credenciales a sus nodos y copia la URL de producción del Webhook al emisor.
- Asigna `settings.errorWorkflow` (Settings del workflow → Error workflow) a tu workflow de errores: así te enteras de
  los 5xx. Doc: https://docs.n8n.io/flow-logic/error-handling/
- Limita las peticiones a la URL del webhook en el proxy inverso de tu n8n (por ejemplo, unas pocas por minuto por
  IP): el webhook es público y solo lo protege la cabecera de `memos-webhook`.
- Activa el workflow.

## Prueba de aceptación (manual, tras activar)

1. Envía un payload válido: respuesta 201 y una nota `#despliegue` privada en la cuenta dedicada.
2. Inicia sesión con **otro usuario** de Memos: la nota no se ve (visibilidad `PRIVATE`).
3. Envía `resultado: "ok"` o un enlace `http://`: respuesta 400 y ninguna nota nueva.
4. Envía sin la cabecera: respuesta 403.

## Retención de ejecuciones (requisito)

Los workflows no guardan ejecuciones (`saveDataSuccessExecution` y `saveDataErrorExecution` en `none`). Si para depurar
activas temporalmente «Save failed production executions», la instancia de n8n debe tener:

```
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168
```

(168 horas = 7 días; doc: https://docs.n8n.io/hosting/scaling/execution-data/). Vuelve a apagarla al terminar: una
ejecución guardada contiene el payload y las cabeceras, incluido el token de `memos-webhook`: rótalo después de
depurar.

## Nodos y versión mínima

Escritos para **n8n >= 1.64** (evidencia: el paquete `n8n-nodes-base@1.64.0` declara estas `typeVersion`).

| nodo | typeVersion | URL docs.n8n.io |
|---|---|---|
| `n8n-nodes-base.webhook` | 2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/ |
| `n8n-nodes-base.set` | 3.4 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.set/ |
| `n8n-nodes-base.if` | 2.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.if/ |
| `n8n-nodes-base.httpRequest` | 4.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/ |
| `n8n-nodes-base.respondToWebhook` | 1.1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/ |

## Descartados

Ninguno.

## Licencia

Los JSON se importan en el n8n del cliente. n8n se distribuye con la Sustainable Use License: Hefesto no aloja n8n
para el cliente.
~~~~

**Tests de aceptación:** los 17 tests de `n8n/test/workflows.test.mjs` en verde (`# pass 17`, `# fail 0`). Regresión:
los 15 del contrato común (forma importable, grafo, lista blanca de nodos, credenciales, errores, HTTP, secretos y Config,
webhook autenticado, tabla de nodos, retención, endpoints, CI). Nuevos (rojos hasta esta tarea): el test propio del
workflow y el del README.

**Rojo por mutación** (crítica ronda 4, objeción 3; después de crear los tres archivos y antes del verde). El rojo de la
Tarea 1 es un `ENOENT` de carga, no una aserción; este registra que el contrato propio detecta un workflow mal hecho.
Copia `n8n/` y `.github/` (el test lee `../.github/workflows`) a un directorio temporal, cambia `PRIVATE` por `PUBLIC` en
el `jsonBody` y exige que `node --test` falle **por la aserción del cuerpo** (`cuerpo exacto`); si falla por otra cosa,
el comando sale 0 y `--rojo` no queda registrado:

```bash
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 2 --rojo 'd=$(mktemp -d) && cp -r n8n .github "$d"/ && sed -i "s/visibility: .PRIVATE./visibility: \x27PUBLIC\x27/" "$d"/n8n/workflows/bitacora-despliegue.json && grep -q PUBLIC "$d"/n8n/workflows/bitacora-despliegue.json && { node --test "$d"/n8n/test/workflows.test.mjs > "$d"/salida.txt 2>&1; r=$?; grep -q "cuerpo exacto" "$d"/salida.txt && exit $r; exit 0; }'
```

No toca el repo. Si `--rojo` sale 1 (la mutación no da rojo por `cuerpo exacto`), para y escribe `bloqueo.md`.

**Verificación:**

```bash
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 2 'node --test n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 2 'bash -c "for p in errorWorkflow memos-webhook memos-api PRIVATE \"#despliegue\" \"openssl rand\" \"otro usuario\" reintent; do grep -qF -- \"\$p\" n8n/README.md || exit 1; done"'
```

**Commit:** rutas `n8n/workflows/bitacora-despliegue.json .github/workflows/n8n.yml n8n/README.md`, mensaje
`feat(n8n): bitácora de despliegues en Memos por webhook validado, con CI del contrato`.

## Tarea final — Cierre local (constructor) y CI en GitHub (arquitecto)

Constructor, en este orden:

```bash
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 final 'node --test n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 final 'universal-pattern-detector --with-semgrep .'
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 final 'bash -c "! git log f12c8df..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

Si `red-team-fuzzer` o `universal-pattern-detector` salen 1 por un hallazgo alto en `n8n/` o `.github/`, corrígelo
dentro de las reglas y vuelve a correr; si el hallazgo es de archivos fuera de `n8n/` y `.github/` (código previo del
kit), no lo toques: anótalo en tu reporte. No aplica PHPStan, tsc ni ruff (no hay PHP, TypeScript ni Python en el cambio).

Arquitecto, después de la construcción y antes de `revisar`:

1. `git -C /home/cesar/ai-worktrees/n8n-memos push -u origin feature/n8n-workflows:feature/n8n-workflows` (nunca
   `git push` sin argumentos: el upstream heredado apunta a `main`, que es producción).
2. `git -C /home/cesar/ai-worktrees/n8n-memos rev-parse --abbrev-ref @{u}` debe imprimir `origin/feature/n8n-workflows`.
3. PR a `main` (el repo no tiene `develop`): `gh pr create -R Hefesto-spa/hefesto-notas-memos-supabase --base main --head feature/n8n-workflows --title "feat(n8n): bitácora de despliegues en Memos por webhook validado" --body "Workflow n8n del kit (n8n/), contrato node --test y CI .github/workflows/n8n.yml. Sin merge: decide César."` (sin TTY, `gh pr create` exige `--title` y `--body`).
4. Verificación de CI:
`env -C /home/cesar/ai-worktrees/n8n-memos bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-memos-r6 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-notas-memos-supabase'`.
La PR queda abierta sin merge (`main` es producción; decide César).

## Fuera de alcance

- Tocar la app del kit, su `compose.yaml`, `docs/` u otros archivos fuera de `n8n/` y `.github/workflows/n8n.yml`.
- Idempotencia con `memo_id` (los duplicados los gestiona el emisor), otros workflows, avisos por correo, cobros.
- Desplegar n8n, crear la rama `develop`, merge a `main`, release o tag.

## Crítica del plan

- r5 (10-dic, Opus): 9 objeciones, todas resueltas en r6 (ver «Diagnóstico»).
- r6 ronda 4 (10-dic, Opus, ronda extra autorizada por César): 3 objeciones aplicadas: (1) `gh pr create` con
  `--title`/`--body`; (2) `httpBearerAuth` no existe en `n8n-nodes-base@1.64.0` → `memos-api` pasa a Header Auth
  (`Authorization: Bearer …`) en el JSON, el test y el README; (3) rojo por mutación `PRIVATE`→`PUBLIC` registrado en la
  Tarea 2. La 2 cambia el diseño de la credencial: el plan **no** se sella a la fuerza y espera otra ronda de crítica.
- La plantilla común de la tanda A (test común) viene de `n8n-chatwoot` y de la convergencia r5 de dev-8e (9-dic); se
  copia sin cambios y se le agrega al final el contrato propio de este kit.

## Datos de cliente: no

PLAN_LISTO
