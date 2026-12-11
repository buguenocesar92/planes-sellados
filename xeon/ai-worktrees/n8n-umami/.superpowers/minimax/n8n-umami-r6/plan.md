# Plan — workflows n8n del kit hefesto-metricas-umami-supabase (`n8n-umami-r6`)

> 10-dic-2026. Arquitecto: Claude Opus. Constructor: subagente `implementador-tdd`. Crítica y revisión: Claude.
> Tanda A de n8n (avisos; **sin cobros**). Decisión de César: workflows por kit, JSON importable en el n8n del
> cliente, sin alojar n8n. Rama `feature/n8n-workflows` (worktree `/home/cesar/ai-worktrees/n8n-umami`), base
> `origin/develop` (`a59d683`); la rama está al día con `origin/develop` (`git rev-list --left-right --count
> origin/develop...HEAD` → `0 3`, medido hoy). r6 reemplaza a `n8n-umami-r5` (no sellado) y aplica las 11 objeciones
> de su crítica (`.superpowers/minimax/n8n-umami-r5/critica-plan.md`).

## Diagnóstico

Medido hoy en el worktree y en las fuentes oficiales (cada hecho con su evidencia; nada queda «verificar»):

- **App:** `compose.yaml:24` fija `ghcr.io/umami-software/umami:3.4.0`. `compose.yaml:40` exige
  `TWO_FACTOR_ENCRYPTION_KEY` (la instancia admite 2FA). `compose.yaml:42` pone `TZ: UTC` en el contenedor de Umami.
- **El kit no trae `n8n/`** (`ls n8n` → no existe). CI: `.github/workflows/ci.yml`; el primer paso del job
  `validacion` ocupa `ci.yml:16-19`: `- name: Descargar el repositorio` (sangría 6), `uses: actions/checkout@v4`
  (sangría 8), `with:` / `fetch-depth: 0`; la línea 20 está en blanco y la 21 es `- uses: actions/setup-python@v5`.
- **Autenticación de la API de Umami 3.4.0** (fuente: etiqueta `v3.4.0` de `umami-software/umami`, clonada hoy):
  - `src/lib/api-key.ts`: claves de API con prefijo `umami_`, habilitadas cuando no es `CLOUD_MODE` (autoalojado sí);
    bloqueadas en `/api/me/password`, `/api/me/api-keys`, `/api/2fa`, `/api/auth`, `/api/users`, `/api/admin`
    (no en `/api/websites/...`).
  - `src/lib/auth.ts` `checkAuth`: lee `Authorization: Bearer <token>`; si el token empieza por `umami_` lo valida
    como clave de API del usuario dueño.
  - `prisma/schema.prisma:40-53` `model ApiKey`: sin campo de vencimiento (id, userId, name, keyHash, keyPrefix,
    lastUsedAt, createdAt). Se revoca con `DELETE /api/me/api-keys/{keyId}` o en Ajustes → API keys
    (`src/app/(main)/settings/api-keys/`).
  - Doc oficial `https://docs.umami.is/docs/api/authentication`: «API keys are the recommended method», «don't
    expire and can be revoked individually», cabecera `Authorization: Bearer <api-key>`. **El token no expira:
    confirmado**, así que el workflow se mantiene (no va a «Descartados»).
  - `src/app/api/auth/login/route.ts`: con 2FA activo, el login solo devuelve un `partialToken` de 5 min que
    `checkAuth` rechaza como sesión. Por eso **no hay nodo de login**: la clave se crea una vez en la interfaz (tras
    iniciar sesión con 2FA, si el usuario lo tiene) y vive en la credencial de n8n.
  - `src/lib/constants.ts:174-182` define los roles `view-only` (global, `ROLE_PERMISSIONS[view-only] = []`: no crea
    sitios) y `team-view-only` (de equipo).
  - **Quién puede crear una clave:** `src/app/api/me/api-keys/route.ts:22-45` (`POST`) solo exige sesión
    (`parseRequest` → `checkAuth`) y `isApiKeyEnabled()`; no comprueba rol. Un usuario `view-only` puede crear su
    propia clave.
  - **Quién puede leer un sitio:** la ruta de stats llama a `canViewWebsiteSection` (`src/permissions/share.ts:53-60`),
    que con usuario delega en `canViewWebsite` (`src/permissions/website.ts:8-38`): administrador, dueño directo del
    sitio (`entity.userId`) o **miembro de cualquier rol del equipo dueño** (`entity.teamId` + `getTeamUser`). Un
    `view-only` no es dueño de sitios, así que lee los sitios **a través de un equipo**: el dueño de los sitios crea
    un equipo, los transfiere (`src/app/api/websites/[websiteId]/transfer/`) y agrega al usuario dedicado con rol
    `team-view-only` (`POST /api/teams/{teamId}/users`, `role` ∈ `team-member|team-view-only|team-manager`, exige
    `canUpdateTeam`). Al transferir, el sitio pasa a ser del equipo; quien lo creó lo sigue viendo y administrando
    como `team-owner`.
- **`GET /api/websites/{websiteId}/stats` en 3.4.0** (`src/app/api/websites/[websiteId]/stats/route.ts` y
  `src/lib/schema.ts:16-43`): exige `startAt`+`endAt` (milisegundos Unix) o `startDate`+`endDate`; responde
  `{ pageviews, visitors, visits, bounces, totaltime, comparison: {…} }` con **números planos**
  (`src/queries/sql/getWebsiteStats.ts:9-15`; los `bigint` se serializan como número, `src/lib/db.ts:7-8`). No
  pagina. La consulta usa `created_at between startDate and endDate` (ambos extremos incluidos). Doc oficial:
  `https://docs.umami.is/docs/api-reference/get-website-stats` (mismos campos; `startAt`/`endAt` en ms).
- **n8n:** `n8n@1.64.0` depende de `n8n-nodes-base@1.64.0` (`npm view n8n@1.64.0 dependencies.n8n-nodes-base` →
  `1.64.0`). En ese paquete (`~/ai-worktrees/_carriles/n8n/npm-1.64/n8n-nodes-base-1.64.0.tgz`, extraído hoy):
  `Set` admite `typeVersion` 3.4 con `parameters.assignments.assignments` (`dist/nodes/Set/v2/SetV2.node.js:35`,
  `manual.mode.js:186`); `HttpRequest` 4.2 (`HttpRequest.node.js:17`) acepta `genericAuthType: httpHeaderAuth`
  (`V3/HttpRequestV3.node.js:83`); `scheduleTrigger` 1.2 con `field: cronExpression`; `splitOut` 1; `aggregate` 1
  (`fieldsToAggregate.fieldToAggregate[]`); `emailSend` 2.1 (`fromEmail`, `toEmail`, `subject`, `emailFormat`,
  `text`, credencial `smtp`). **La credencial `httpBearerAuth` no existe en 1.64.0** (`ls dist/credentials` solo
  trae `HttpHeaderAuth`): por eso `umami-api` es de tipo **Header Auth** con `Authorization` = `Bearer umami_…`,
  que es exactamente lo que pide la doc. Versión mínima: **`n8n >= 1.64`**, evidencia `n8n-nodes-base@1.64.0`.
- **Prototipo comprobado:** el test, el workflow, `kit.json`, un README mínimo y el `ci.yml` de este plan se
  armaron hoy en el scratchpad y `node --test` dio `# pass 16 # fail 0`; cinco mutaciones (sin `timezone`, `Config`
  con `typeVersion` 3.2, una arista `Métricas → Correo` que salta el `Aggregate`, la fila del README con
  `/api/website/{websiteId}/stats`, `Métricas` con `Number($json.pageviews)`) fallan como se espera. Ronda extra (10-dic, arquitecto): las aserciones nuevas del
  test propio se corrieron con `node` contra el JSON literal de la Tarea 2 (verde) y contra cuatro mutaciones (cron `0 8 * * *`,
  `timezone` `Europe/Madrid`, `Juntar` sin `bounces_count`, rebote dividido por `visitors_count`): las cuatro en rojo. La línea
  de `numstat` de la Tarea 2 se probó con `bash -c` en un repo de prueba: 6 líneas agregadas → 0; 5 → 1.

## Estado previo

- `n8n-umami-r5` (plantilla común r5.1) **no se selló**: la crítica de Opus (10-dic) dio 11 objeciones. r6 las
  resuelve así:
  1. CI: el test toma la sangría de la línea `- ` que **abre** el paso de checkout (no la de `uses:`) y la Tarea 2
     da el bloque YAML exacto y **dónde** va (después de `fetch-depth: 0` y su línea en blanco, antes de
     `setup-python`), sin tocar el paso de checkout.
  2. Sin nodo de login: credencial `umami-api` (Header Auth) con una clave de API de Umami (ver Diagnóstico: el
     Bearer genérico no existe en `n8n-nodes-base@1.64.0`, así que se usa Header Auth con el mismo encabezado).
  3. 2FA: la clave de API se crea en la interfaz tras el login con 2FA; las claves no pasan por 2FA y no pueden
     tocar `/api/auth`, `/api/2fa`, `/api/users` ni `/api/admin`. Usuario dedicado con rol `view-only` y acceso solo
     a los sitios del resumen. El README lo dice.
  4. Nodo Set `Métricas` con `website_id`, `pageviews_count`, `visitors_count`, `visits_count`, `bounces_count`;
     `Aggregate`; el correo suma con `reduce` y calcula el rebote en la expresión.
  5. Forma de la respuesta y parámetros confirmados en el código de `v3.4.0` y en la doc oficial (Diagnóstico).
  6. `settings.timezone: "America/Santiago"`; ventana de la semana anterior sin hueco ni solape (forma final en la
     ronda 1 de r6, punto 6); el test exige `settings.timezone` en todo workflow con `scheduleTrigger`.
  7. `Config` es Set 3.4 con `assignments` (`base_url`, `aviso_para`, `remitente`, `sitios` de tipo array) →
     `Split Out` de `sitios`; el test exige `typeVersion >= 3.3` y `assignments` no vacío.
  8. Fila literal del README: `/api/websites/{websiteId}/stats`, con la URL oficial y «no pagina» (verificación con
     `grep` en la Tarea 2).
  9. Un solo `Aggregate` antes del correo; el test exige que, si hay `Split Out`, el correo no se alcance sin pasar
     por un `Aggregate`.
  10. Versión mínima fijada por el arquitecto: `n8n >= 1.64`, evidencia `n8n-nodes-base@1.64.0`.
  11. El historial de rondas de la plantilla pasa, ordenado, a «Crítica del plan»; aquí solo quedan reglas activas.
- Ronda 1 de la crítica de r6 (Opus, 10-dic, `critica-plan.md`): 9 objeciones.
  1. Acceso del `view-only`: verificado en `v3.4.0` (Diagnóstico, «Quién puede leer un sitio»); el README da el
     procedimiento literal con equipo + `team-view-only` y avisa el cambio de dueño.
  2. Creación de la clave por un `view-only`: verificado (`api-keys/route.ts:22-45`, sin comprobación de rol).
  3. Prueba propia del kit con la llamada exacta (ruta, credencial, `startAt`/`endAt`): 16 pruebas.
  4. El cruce URL ↔ README normaliza las expresiones del workflow y los `{param}` del README a `{x}`: una ruta mal
     escrita ya no pasa por contener `/stats`.
  5. `encodeURIComponent($json.sitios)` en la ruta; el README dice que `sitios` solo lleva UUID.
  6. Ventana anclada a la semana ISO: `startOf('week')` (lunes en Luxon) − 1 semana → `startOf('week')` − 1 ms; una
     ejecución manual o reintentada otro día mide igual la semana anterior completa.
  7. La verificación de la Tarea 3 comprueba cada sección obligatoria.
  8. **No se adopta:** pide constructor MiniMax y revisión Copilot. La instrucción vigente de César para este carril
     (10-dic: «solo Claude Opus + modelos baratos») fija constructor `implementador-tdd` y crítica/revisión solo con
     Claude (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`); prevalece sobre la cadena general del CLAUDE.md.
  9. Las comprobaciones de diff y de log usan una base fija, no `origin/develop` (que se mueve): `67211b9`, el HEAD
     previo a este carril (`git log --oneline a59d683..HEAD` → solo `67211b9`, que agrega únicamente el plan original
     en `.superpowers/`; ronda 2, punto 1).
- Ronda 2 de la crítica de r6 (Opus, 10-dic): 3 objeciones, adoptadas.
  1. Base fija `67211b9` en vez de `a59d683` (medido: entre ambas no hay cambios en `n8n/` ni `.github/`; se adopta
     igual porque es el HEAD exacto previo al carril).
  2. `Métricas` sin `Number()` (daba `NaN` en silencio si `/stats` cambiara de forma). Cada conteo es
     `={{ typeof $json.<campo> === 'number' ? $json.<campo> : 'forma inesperada de /stats' }}` con `type: number` y
     sin `ignoreConversionErrors`: en Set 3.4 un objeto o un texto no numérico hace fallar la ejecución
     (`dist/nodes/Set/v2/helpers/utils.js:150-160` de `n8n-nodes-base@1.64.0`, `validateFieldType` → `NodeOperationError`).
     El `typeof` cubre además el campo ausente, que Set ≥ 3.2 convertiría en `null` sin error (`utils.js:131-133`).
     El test propio fija las cinco asignaciones; la mutación «vuelve `Number($json.pageviews)`» falla. La falla en
     ejecución está razonada sobre el código del paquete, no ejecutada (no hay n8n en este entorno).
  3. Sin alternativa de clave de administrador: si el cliente no acepta transferir los sitios a un equipo, el workflow
     no se instala; el README lo dice y lo lista en «Descartados».
- Lo heredado de la plantilla que sigue vigente está en «Reglas del carril».

## Patrones de diseño (Refactoring Guru)

No: son workflows declarativos de n8n (JSON) más un test de contrato; no hay código de aplicación donde un patrón aporte.

## Reglas del carril

- Todo vive en `n8n/`: `kit.json`, `README.md`, `workflows/*.json`, `test/workflows.test.mjs`. Fuera de `n8n/` solo
  se toca `.github/workflows/ci.yml`, y solo para insertar el bloque de la Tarea 2.
- Workflows **deterministas**: solo los tipos de nodo de la lista blanca del test. Nada de Code, shell, archivos,
  bases de datos, planillas ni IA. `Config` (Set 3.4) va justo después del disparador y solo tiene literales.
- `active: false`, `settings.saveDataSuccessExecution: "none"`, `settings.saveDataErrorExecution: "none"`,
  `settings.saveManualExecutions: false`, `settings.executionOrder: "v1"`, `settings.timezone: "America/Santiago"`.
- Credenciales **solo por nombre** (`{"name": "..."}`, sin `id`). Ningún token en cabeceras o query a mano.
  Ningún nodo con `continueOnFail`, `onError` distinto de `stopWorkflow` ni `neverError`. Ningún secreto, correo
  real ni host literal: `https://REEMPLAZAR` y `REEMPLAZAR@example.cl`.
- **Minimización (Ley 21.719):** el correo lleva solo ids de sitio, conteos agregados, el rebote calculado y el
  enlace al panel. Nada de rutas, títulos, referentes, países ni ningún dato de visitantes.
- `estado` = resumen periódico sin `Remove Duplicates` entre ejecuciones (el test lo exige). Entrega **como máximo
  una vez**: si el HTTP o el correo fallan, la ejecución falla y lo informa el `errorWorkflow` del cliente.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
  Nunca `git reset --hard`, force-push, borrar ramas/worktrees ni editar `verificacion.txt` a mano.
- Commits: archivo nuevo → `git -C /home/cesar/ai-worktrees/n8n-umami add -- <rutas>`; luego
  `git -C /home/cesar/ai-worktrees/n8n-umami -c core.fsmonitor=false commit --only -m "<mensaje literal de la tarea>" -- <rutas>`.
  Sin atribución a IA (nada de `Co-Authored-By`).
- TDD: el comando `--rojo` de cada tarea se anexa **antes** de escribir lo que lo pone verde. Todo comando de
  verificación se corre con `verificar.sh` desde el worktree (`env -C /home/cesar/ai-worktrees/n8n-umami bash …`).
- **Los literales de este plan se copian tal cual** (test, `kit.json`, workflow, bloque YAML). Si un test resulta
  contradictorio con otro literal, **parar y reportar**; no editar el test para que pase.

## Tarea 1 — Contrato: `kit.json` y test (rojo)

**Pasos**
1. Crear `n8n/kit.json` con este contenido literal:

```json
{
  "kit": "hefesto-metricas-umami-supabase",
  "app": "Umami 3.4.0 + Postgres",
  "credenciales": [
    "umami-api",
    "umami-smtp"
  ],
  "workflows": [
    {
      "archivo": "resumen-semanal.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron lunes 08:00 (America/Santiago) -> Config -> Split Out de sitios -> GET /api/websites/{websiteId}/stats de la semana anterior -> Set Métricas -> Aggregate -> un correo con pageviews, visitantes, visitas y rebote agregados"
    }
  ]
}
```

2. Crear `n8n/test/workflows.test.mjs` con este contenido literal:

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
    if (w.nodes.some((n) => n.type === 'n8n-nodes-base.scheduleTrigger')) {
      // El contenedor de n8n puede correr en UTC: el horario del disparador se fija en el workflow.
      assert.match(String(w.settings?.timezone ?? ''), /^[A-Z][A-Za-z_]+\/[A-Za-z_]+$/, 'un workflow por horario fija settings.timezone (zona IANA)');
    }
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
    // Un aviso que reparte en ítems (Split Out) los junta en un Aggregate antes del correo: un solo correo por ejecución.
    if (meta(archivo).tipo === 'aviso' && nodos.some((n) => n.type === 'n8n-nodes-base.splitOut')) {
      const agregados = new Set(nodos.filter((n) => n.type === 'n8n-nodes-base.aggregate').map((n) => n.name));
      assert.ok(agregados.size > 0, 'aviso con Split Out y sin Aggregate antes del correo');
      const sinAgregar = alcanzables(w, disparadores, agregados);
      for (const c of nodos.filter((n) => n.type === 'n8n-nodes-base.emailSend')) {
        assert.ok(!sinAgregar.has(c.name), `${c.name}: el correo se alcanza sin pasar por un Aggregate (saldría un correo por ítem)`);
      }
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
    if (config) {
      // Set >= 3.3 guarda los campos en parameters.assignments.assignments; con otro formato la comprobación de abajo quedaría vacía.
      assert.ok(Number(config.typeVersion) >= 3.3, `Config: Set con typeVersion >= 3.3 (es ${config.typeVersion})`);
      assert.ok((config.parameters?.assignments?.assignments ?? []).length > 0, 'Config: parameters.assignments.assignments vacío');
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
      // Se quita la URL base (primera expresión) y cada expresión restante se normaliza a {x}, igual que {param} en el README.
      const ruta = String(n.parameters?.url ?? '').replace(/^=?\s*\{\{.*?\}\}/, '').replace(/\{\{.*?\}\}/g, '{x}').split('?')[0].replace(/\/$/, '');
      if (!ruta) continue;
      const fila = filas.find((l) => l.replace(/\{\w+\}/g, '{x}').includes(ruta) && /https:\/\/(?!docs\.n8n\.io)/.test(l));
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
  // La sangría del paso es la de la línea «- » que lo abre (el checkout puede empezar con «- name:»).
  let inicioCheckout = checkout;
  while (inicioCheckout > 0 && !/^\s*-\s/.test(l[inicioCheckout])) inicioCheckout--;
  const paso = sangria(l[inicioCheckout]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});

// Propio del kit: la llamada a Umami 3.4 es exactamente la verificada (ruta, credencial, ventana de la semana anterior).
test('resumen-semanal: llamada exacta a stats de Umami 3.4', () => {
  const n = leer('resumen-semanal.json').nodes.find((x) => x.name === 'Estadísticas');
  assert.ok(n, 'falta el nodo Estadísticas');
  assert.equal(n.parameters.url, "={{ $('Config').first().json.base_url }}/api/websites/{{ encodeURIComponent($json.sitios) }}/stats");
  assert.equal(n.parameters.authentication, 'genericCredentialType');
  assert.equal(n.parameters.genericAuthType, 'httpHeaderAuth');
  assert.deepEqual(n.credentials, { httpHeaderAuth: { name: 'umami-api' } });
  assert.deepEqual(n.parameters.queryParameters.parameters.map((p) => p.name), ['startAt', 'endAt']);
  assert.equal(n.parameters.queryParameters.parameters[0].value, "={{ $now.startOf('week').minus({ weeks: 1 }).toMillis() }}");
  assert.equal(n.parameters.queryParameters.parameters[1].value, "={{ $now.startOf('week').toMillis() - 1 }}");
  // Métricas falla la ejecución si /stats cambia de forma: un valor que no es número llega al Set 3.4 como texto y
  // la validación del tipo number lo rechaza (sin «Ignore Type Conversion Errors»). Nunca Number(), que daría NaN.
  const m = leer('resumen-semanal.json').nodes.find((x) => x.name === 'Métricas');
  assert.ok(m, 'falta el nodo Métricas');
  assert.equal(m.parameters.options?.ignoreConversionErrors, undefined, 'Métricas sin ignoreConversionErrors');
  assert.deepEqual(m.parameters.assignments.assignments.map((a) => [a.name, a.type, a.value]), [
    ['website_id', 'string', "={{ $('Sitios').item.json.sitios }}"],
    ...['pageviews', 'visitors', 'visits', 'bounces'].map((c) => [`${c}_count`, 'number', `={{ typeof $json.${c} === 'number' ? $json.${c} : 'forma inesperada de /stats' }}`]),
  ]);
  // Disparador, zona, Aggregate y correo exactos (crítica ronda 4, objeción 2): sin esto, un cron diario, otra zona,
  // un Aggregate sin bounces_count o un rebote dividido por visitantes pasarían las 16 pruebas.
  const wf = leer('resumen-semanal.json');
  assert.equal(wf.settings.timezone, 'America/Santiago');
  const disp = wf.nodes.find((x) => x.name === 'Lunes 08:00');
  assert.deepEqual(disp.parameters.rule.interval, [{ field: 'cronExpression', expression: '0 8 * * 1' }]);
  const cfgSitios = wf.nodes.find((x) => x.name === 'Config').parameters.assignments.assignments.find((a) => a.name === 'sitios');
  assert.equal(cfgSitios.type, 'array');
  const j = wf.nodes.find((x) => x.name === 'Juntar');
  assert.deepEqual(j.parameters.fieldsToAggregate.fieldToAggregate.map((f) => f.fieldToAggregate),
    ['website_id', 'pageviews_count', 'visitors_count', 'visits_count', 'bounces_count']);
  const c = wf.nodes.find((x) => x.name === 'Correo');
  assert.equal(c.parameters.emailFormat, 'text');
  assert.equal(c.parameters.text, "=Resumen de Umami de lunes a domingo de la semana anterior (zona America/Santiago).\nSitios (id): {{ $json.website_id.join(', ') }}\nPáginas vistas: {{ $json.pageviews_count.reduce((a, b) => a + b, 0) }}\nVisitantes (suma de los sitios): {{ $json.visitors_count.reduce((a, b) => a + b, 0) }}\nVisitas: {{ $json.visits_count.reduce((a, b) => a + b, 0) }}\nRebote: {{ $json.visits_count.reduce((a, b) => a + b, 0) > 0 ? Math.round(100 * $json.bounces_count.reduce((a, b) => a + b, 0) / $json.visits_count.reduce((a, b) => a + b, 0)) : 0 }} %\nPanel: {{ $('Config').first().json.base_url }}");
});
```

**Tests de aceptación:** todo el archivo de arriba. Hoy es **rojo**: `n8n/workflows/` no existe y `readdirSync`
lanza `ENOENT` al cargar el módulo (el runner reporta el archivo como fallido).

**Verificación (rojo esperado, salida ≠ 0):**

```bash
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

**Commit:** `test(n8n): contrato de los workflows del kit umami (kit.json y test de forma, minimización y CI)`
con rutas `n8n/kit.json n8n/test/workflows.test.mjs`.

## Tarea 2 — Workflow, README mínimo y CI (verde)

**Pasos**
1. Crear `n8n/workflows/resumen-semanal.json` con este contenido literal (cadena: `Lunes 08:00` → `Config` →
   `Sitios` (Split Out) → `Estadísticas` (GET stats) → `Métricas` (Set) → `Juntar` (un solo Aggregate) → `Correo`):

```json
{
  "name": "resumen-semanal — Umami: métricas de la semana anterior",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "cronExpression",
              "expression": "0 8 * * 1"
            }
          ]
        }
      },
      "id": "0b1d6c1e-0001-4000-8000-000000000001",
      "name": "Lunes 08:00",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [0, 0]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            { "id": "c0000001-0000-4000-8000-000000000001", "name": "base_url", "value": "https://REEMPLAZAR", "type": "string" },
            { "id": "c0000001-0000-4000-8000-000000000002", "name": "aviso_para", "value": "REEMPLAZAR@example.cl", "type": "string" },
            { "id": "c0000001-0000-4000-8000-000000000003", "name": "remitente", "value": "REEMPLAZAR@example.cl", "type": "string" },
            { "id": "c0000001-0000-4000-8000-000000000004", "name": "sitios", "value": "[\"REEMPLAZAR\"]", "type": "array" }
          ]
        },
        "options": {}
      },
      "id": "0b1d6c1e-0001-4000-8000-000000000002",
      "name": "Config",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [220, 0]
    },
    {
      "parameters": {
        "fieldToSplitOut": "sitios",
        "options": {}
      },
      "id": "0b1d6c1e-0001-4000-8000-000000000003",
      "name": "Sitios",
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [440, 0]
    },
    {
      "parameters": {
        "url": "={{ $('Config').first().json.base_url }}/api/websites/{{ encodeURIComponent($json.sitios) }}/stats",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            { "name": "startAt", "value": "={{ $now.startOf('week').minus({ weeks: 1 }).toMillis() }}" },
            { "name": "endAt", "value": "={{ $now.startOf('week').toMillis() - 1 }}" }
          ]
        },
        "options": {}
      },
      "id": "0b1d6c1e-0001-4000-8000-000000000004",
      "name": "Estadísticas",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [660, 0],
      "credentials": {
        "httpHeaderAuth": { "name": "umami-api" }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            { "id": "c0000002-0000-4000-8000-000000000001", "name": "website_id", "value": "={{ $('Sitios').item.json.sitios }}", "type": "string" },
            { "id": "c0000002-0000-4000-8000-000000000002", "name": "pageviews_count", "value": "={{ typeof $json.pageviews === 'number' ? $json.pageviews : 'forma inesperada de /stats' }}", "type": "number" },
            { "id": "c0000002-0000-4000-8000-000000000003", "name": "visitors_count", "value": "={{ typeof $json.visitors === 'number' ? $json.visitors : 'forma inesperada de /stats' }}", "type": "number" },
            { "id": "c0000002-0000-4000-8000-000000000004", "name": "visits_count", "value": "={{ typeof $json.visits === 'number' ? $json.visits : 'forma inesperada de /stats' }}", "type": "number" },
            { "id": "c0000002-0000-4000-8000-000000000005", "name": "bounces_count", "value": "={{ typeof $json.bounces === 'number' ? $json.bounces : 'forma inesperada de /stats' }}", "type": "number" }
          ]
        },
        "options": {}
      },
      "id": "0b1d6c1e-0001-4000-8000-000000000005",
      "name": "Métricas",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [880, 0]
    },
    {
      "parameters": {
        "fieldsToAggregate": {
          "fieldToAggregate": [
            { "fieldToAggregate": "website_id" },
            { "fieldToAggregate": "pageviews_count" },
            { "fieldToAggregate": "visitors_count" },
            { "fieldToAggregate": "visits_count" },
            { "fieldToAggregate": "bounces_count" }
          ]
        },
        "options": {}
      },
      "id": "0b1d6c1e-0001-4000-8000-000000000006",
      "name": "Juntar",
      "type": "n8n-nodes-base.aggregate",
      "typeVersion": 1,
      "position": [1100, 0]
    },
    {
      "parameters": {
        "fromEmail": "={{ $('Config').first().json.remitente }}",
        "toEmail": "={{ $('Config').first().json.aviso_para }}",
        "subject": "=Umami: resumen semanal ({{ $json.website_id.length }} sitios)",
        "emailFormat": "text",
        "text": "=Resumen de Umami de lunes a domingo de la semana anterior (zona America/Santiago).\nSitios (id): {{ $json.website_id.join(', ') }}\nPáginas vistas: {{ $json.pageviews_count.reduce((a, b) => a + b, 0) }}\nVisitantes (suma de los sitios): {{ $json.visitors_count.reduce((a, b) => a + b, 0) }}\nVisitas: {{ $json.visits_count.reduce((a, b) => a + b, 0) }}\nRebote: {{ $json.visits_count.reduce((a, b) => a + b, 0) > 0 ? Math.round(100 * $json.bounces_count.reduce((a, b) => a + b, 0) / $json.visits_count.reduce((a, b) => a + b, 0)) : 0 }} %\nPanel: {{ $('Config').first().json.base_url }}",
        "options": {
          "appendAttribution": false
        }
      },
      "id": "0b1d6c1e-0001-4000-8000-000000000007",
      "name": "Correo",
      "type": "n8n-nodes-base.emailSend",
      "typeVersion": 2.1,
      "position": [1320, 0],
      "credentials": {
        "smtp": { "name": "umami-smtp" }
      }
    }
  ],
  "connections": {
    "Lunes 08:00": { "main": [[{ "node": "Config", "type": "main", "index": 0 }]] },
    "Config": { "main": [[{ "node": "Sitios", "type": "main", "index": 0 }]] },
    "Sitios": { "main": [[{ "node": "Estadísticas", "type": "main", "index": 0 }]] },
    "Estadísticas": { "main": [[{ "node": "Métricas", "type": "main", "index": 0 }]] },
    "Métricas": { "main": [[{ "node": "Juntar", "type": "main", "index": 0 }]] },
    "Juntar": { "main": [[{ "node": "Correo", "type": "main", "index": 0 }]] }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "saveDataSuccessExecution": "none",
    "saveDataErrorExecution": "none",
    "saveManualExecutions": false,
    "timezone": "America/Santiago"
  },
  "pinData": {}
}
```

2. Crear `n8n/README.md` con, como mínimo, todo lo que el test exige (la Tarea 3 completa la prosa):
   - la tabla de nodos, con estas filas exactas (la URL de cada fila es la página de ese nodo en docs.n8n.io):

```
| nodo | typeVersion | URL docs.n8n.io |
|---|---|---|
| `n8n-nodes-base.scheduleTrigger` | 1.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/ |
| `n8n-nodes-base.set` | 3.4 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.set/ |
| `n8n-nodes-base.splitOut` | 1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitout/ |
| `n8n-nodes-base.httpRequest` | 4.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/ |
| `n8n-nodes-base.aggregate` | 1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.aggregate/ |
| `n8n-nodes-base.emailSend` | 2.1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.sendemail/ |
```

   - la tabla de endpoints, con esta fila exacta:

```
| endpoint/evento | URL de la doc oficial de la app | versión |
|---|---|---|
| `GET /api/websites/{websiteId}/stats` | https://docs.umami.is/docs/api-reference/get-website-stats | Umami 3.4.0; no pagina |
```

   - las líneas literales `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`;
   - la línea `Versión mínima: n8n >= 1.64 (evidencia: n8n-nodes-base@1.64.0 declara Set 3.4, HTTP Request 4.2, Schedule Trigger 1.2, Split Out 1, Aggregate 1, Send Email 2.1 y la credencial Header Auth).`;
   - los nombres `umami-api` y `umami-smtp`, la sección `## Descartados` con la línea literal «Clave de API de
     administrador: no expira y puede modificar o borrar sitios.», y el aviso de licencia
     con las palabras «Sustainable Use License».
3. En `.github/workflows/ci.yml`, **insertar** (sin tocar ninguna otra línea) entre la línea en blanco que sigue a
   `          fetch-depth: 0` (`ci.yml:19-20`) y `      - uses: actions/setup-python@v5` (`ci.yml:21`) este bloque
   exacto (sangría de 6 espacios en las líneas `- `), seguido de una línea en blanco:

```yaml
      - uses: actions/setup-node@v4
        with:
          node-version: '22'

      - run: node --test n8n/test/workflows.test.mjs
```

**Tests de aceptación:** el test de la Tarea 1 entero pasa a **verde** (16 pruebas, 0 fallos). Además: el JSON
parsea; la fila literal del endpoint está en el README; el diff de `ci.yml` son solo 6 líneas agregadas.

**Verificación:**

```bash
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 2 'node --test n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 2 'python3 -c "import json; json.load(open(\"n8n/workflows/resumen-semanal.json\")); json.load(open(\"n8n/kit.json\"))"'
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 2 'bash -c "grep -F \"/api/websites/{websiteId}/stats\" n8n/README.md | grep -F https://docs.umami.is/docs/api-reference/get-website-stats | grep -q \"no pagina\""'
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 2 'bash -c "set -- \$(git diff --numstat 67211b9 -- .github/workflows/ci.yml); test \$# -eq 3 && test \"\$1\" = 6 && test \"\$2\" = 0 && test \"\$3\" = .github/workflows/ci.yml"'
```

**Commit:** `feat(n8n): resumen semanal de Umami con clave de API, un correo agregado y test en la CI`
con rutas `n8n/workflows/resumen-semanal.json n8n/README.md .github/workflows/ci.yml`.

## Tarea 3 — README completo

**Pasos:** completar `n8n/README.md` (sin borrar nada de la Tarea 2) con estas secciones:
1. **Qué hace:** `resumen-semanal`: lunes 08:00 (America/Santiago) → por cada sitio de `Config.sitios` pide
   `/api/websites/{websiteId}/stats` de lunes 00:00 a domingo 23:59:59.999 de la semana ISO anterior (también si se
   ejecuta a mano u otro día) → un solo correo
   con ids de sitio, páginas vistas, visitantes (suma por sitio: un visitante de dos sitios cuenta dos veces), visitas
   y rebote (`bounces / visits` sobre los totales). Es un resumen periódico (`clase: estado`): no deduplica.
2. **Cambios respecto de la descripción original:** sin nodo de login (clave de API); `Métricas` + `Aggregate`
   (un solo correo por semana).
3. **Credenciales a crear en n8n** (nombre exacto; tras importar se reasignan porque viajan solo por nombre):
   - `umami-api`, tipo **Header Auth**: Name `Authorization`, Value `Bearer <clave>`. La clave (`umami_…`) se crea en
     Umami → Ajustes → API keys con un **usuario dedicado** de rol `view-only`. Acceso solo a los sitios del resumen,
     por **equipo** (Umami 3.4 solo deja leer un sitio a su dueño, a un administrador o a un miembro del equipo
     dueño): (a) el administrador crea el usuario con rol `view-only`; (b) el dueño actual de los sitios crea un equipo
     (Ajustes → Equipos), queda como `team-owner`; (c) transfiere cada sitio del resumen al equipo (Ajustes del sitio →
     Transferir); **aviso:** el sitio pasa a ser del equipo, y su creador lo sigue viendo y administrando como
     `team-owner`; (d) agrega al usuario dedicado al equipo con rol `team-view-only`; (e) el usuario dedicado inicia
     sesión y crea su clave. Frase literal: «Si el cliente no acepta transferir los sitios a un equipo, este workflow
     no se instala: nunca se usa una clave de administrador.» Si ese usuario tiene 2FA, se inicia sesión con el segundo factor y luego se crea la clave: las claves
     no pasan por 2FA y Umami 3.4 les bloquea `/api/auth`, `/api/2fa`, `/api/users`, `/api/admin`,
     `/api/me/password` y `/api/me/api-keys`. La clave **no expira** (doc
     `https://docs.umami.is/docs/api/authentication`): **rotarla** cada 90 días o al salir alguien del equipo
     (crear la nueva, cambiarla en n8n, borrar la vieja en Ajustes → API keys). Riesgo: quien la tenga lee las
     métricas de esos sitios.
   - `umami-smtp`, tipo SMTP: cuenta de envío dedicada.
4. **Qué reemplazar en `Config`:** `base_url` (URL pública de Umami, sin `/` final), `aviso_para`, `remitente`,
   `sitios` (arreglo JSON de ids de sitio, p. ej. `["<uuid-1>", "<uuid-2>"]`, que se ven en Ajustes → Sitios; **solo
   UUID**: la ruta igual los codifica con `encodeURIComponent`).
5. **Zona horaria:** `settings.timezone` del workflow (America/Santiago); se cambia en Workflow → Settings →
   Timezone. El horario y la ventana de fechas la usan.
6. **Errores y retención:** asignar `settings.errorWorkflow` del cliente tras importar; las ejecuciones con error no
   se guardan (`saveDataErrorExecution: none`); si se activa temporalmente «Save failed production executions» para
   depurar, rige `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168` (horas,
   https://docs.n8n.io/hosting/configuration/environment-variables/executions/) y se vuelve a apagar después.
7. **Licencia:** los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable
   Use License).

**Tests de aceptación:** el test sigue verde; las palabras clave de abajo están.

**Verificación:**

```bash
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 3 'node --test n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qF \"n8n >= 1.64\" n8n/README.md && grep -q view-only n8n/README.md && grep -q America/Santiago n8n/README.md && grep -qi rotar n8n/README.md && grep -q docs.umami.is/docs/api/authentication n8n/README.md && grep -q errorWorkflow n8n/README.md && grep -q \"Header Auth\" n8n/README.md && grep -q Authorization n8n/README.md && grep -q base_url n8n/README.md && grep -qi \"cuenta dos veces\" n8n/README.md && grep -qi \"descripción original\" n8n/README.md && grep -qi equipo n8n/README.md && grep -q team-view-only n8n/README.md && grep -q UUID n8n/README.md && grep -qF \"nunca se usa una clave de administrador\" n8n/README.md && grep -qF \"Clave de API de administrador: no expira\" n8n/README.md && ! grep -qi \"clave de un administrador\" n8n/README.md"'
```

**Commit:** `docs(n8n): credenciales, 2FA, rotación de la clave y retención del resumen de Umami` con ruta `n8n/README.md`.

## Tarea final — Cierre local

```bash
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 final 'node --test n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 final 'universal-pattern-detector --with-semgrep .'
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 final 'bash -c "! git log 67211b9..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

Tras el push (lo hace el arquitecto, no el constructor):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-metricas-umami-supabase'`.

## Sellado forzado (César, 10-dic, ronda extra)

Ronda 4 de crítica Opus: dos objeciones menores (mecánica de una verificación y comprobaciones adicionales en el test;
ninguna cambia el diseño ni la seguridad). Aplicadas y comprobadas por el arquitecto:

1. La verificación `numstat` de la Tarea 2 fallaba siempre (las `$(...)` se expandían en el `bash -c` de fuera y `\t`
   llegaba como `t`): reemplazada por la línea exacta de la crítica, comparación campo a campo con `set --`. Probada:
   salida 0 con 6 líneas agregadas, 1 con 5.
2. El test propio no fijaba disparador, zona, `Aggregate` ni correo: agregadas las aserciones de la crítica al final de
   `resumen-semanal: llamada exacta a stats de Umami 3.4`. Verde contra el JSON literal y rojo con las cuatro
   mutaciones. El conteo sigue en 16. «Prototipo comprobado» corregido: eran cinco mutaciones, no cuatro.

## Fuera de alcance

- Cobros, pagos, facturación. Tocar la app del kit, su compose o su documentación fuera de `n8n/`; cualquier otra
  línea de `ci.yml`. Desplegar n8n. Push, PR o merge (los hace el arquitecto tras APROBADO).
- Otros workflows de Umami (eventos, tiempo real): no están en `kit.json`.

## Crítica del plan

Historia de la plantilla común (tanda A), en orden:
- Rondas 1-3 (Opus, sobre `n8n-chatwoot`): webhooks solo con autenticación de n8n o sondeo, minimización probada en
  `emailSend`, credenciales solo por nombre, errores no tragados, paginación con tope, avisos solo GET, destinatario
  desde Config, `pinData`/`staticData`/`instanceId` prohibidos, tablas del README comprobadas por el test.
- r3: ítem nuevo → id creciente; estado → resumen periódico sin deduplicar; salud con `continueErrorOutput` conectado.
- r4/r5 (Copilot): `clase` por aviso, grafo conectado desde un único disparador, lista blanca de campos del correo y de
  tipos de nodo, `Config` solo literales tras el disparador, `fromEmail` fijo, `saveDataErrorExecution: none`, CI con
  `setup-node@v4` y Node 22 sin `if:`/`continue-on-error`, `EXECUTIONS_DATA_MAX_AGE` ≤ 168 h, fila del README por
  ruta de `HTTP Request`. `Remove Duplicates` nunca en modo «Value Is New» (falla al llenar el historial en n8n < 2.49)
  ni de fecha.
- r5 a la medida de umami (Opus, 10-dic): 11 objeciones, resueltas en r6 como dice «Estado previo».
- r6 ronda 1 (Opus, 10-dic): 9 objeciones; 8 adoptadas y 1 rechazada con su motivo («Estado previo»).
- r6 ronda 2 (Opus, 10-dic): 3 objeciones, adoptadas («Estado previo»).

## Datos de cliente: no

PLAN_LISTO
