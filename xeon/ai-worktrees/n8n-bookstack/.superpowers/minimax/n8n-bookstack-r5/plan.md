# Plan — workflows n8n del kit hefesto-wiki-bookstack-mariadb (`n8n-bookstack-r5`)

> 6-dic-2026 (r5: 10-dic, r5.2 del arquitecto). Arquitecto: Claude Opus. Constructor: subagente `implementador-tdd`
> (Sonnet). Crítica y revisión: solo Claude (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`). Tanda A de n8n (avisos;
> **sin cobros**). Decisión de César: workflows por kit, JSON importable en el n8n del cliente, sin alojar n8n.
> Rama `feature/n8n-workflows` desde `hefesto/main` `2ab2d43`. Medido hoy: `git rev-list --left-right --count
> hefesto/develop...HEAD` → `0 4` (0 detrás de develop; 4 adelante: `29dbddd docs(plan)` más 3 commits de `main` que
> develop no tiene, entre ellos el merge `2ab2d43`; `git log 2ab2d43..HEAD` → solo `29dbddd`).
> **Excepción al flujo global (MiniMax construye, Copilot revisa):** César, 10-dic, para esta tanda de cierre: «solo
> Claude Opus + modelos baratos»; además las dos cuentas MiniMax están sin cuota hoy (`claude-arquitecto.sh estado`).
> Por eso construye Sonnet y critica/revisa Opus.

## Diagnóstico

Medido hoy (10-dic) en `/home/cesar/ai-worktrees/n8n-bookstack`:

- `grep -n image compose.yaml` → `compose.yaml:22: image: linuxserver/bookstack:version-v26.09.1@sha256:…` y
  `compose.yaml:4: image: mariadb:11.4@sha256:…`. App fijada: **BookStack v26.09.1 + MariaDB 11.4**.
- `docs/TRASPASO-Y-OFERTA.md:23`: «BookStack expone API… Conectar Keycloak, n8n o RAG requeriría credenciales, mapeos y
  pruebas adicionales». Este plan es esa integración, sin tokens ni conectores simulados.
- `ls n8n` → no existe: nada construido. La rama solo tiene commits de planes (`29dbddd docs(plan)…`).
- `.github/workflows/ci.yml:12-21`: job `validacion`; el checkout es el step
  `- name: Descargar el repositorio` (línea 16) con `uses: actions/checkout@v4` en la línea 17, sangría 8, y
  `with: fetch-depth: 0` (18-19). Después viene `- uses: actions/setup-python@v5` (21). El job `trivy` (línea 111) tiene
  su propio `- uses: actions/checkout@v4`.
- **Contradicción detectada entre el test de la plantilla y este `ci.yml`** (por eso r5.2): el test de CI toma la
  sangría de la línea `uses: actions/checkout@` como sangría del paso (`paso`). Con el step actual esa línea tiene
  sangría 8 (es una clave interna del step, no su `- `), mientras que `- uses: actions/setup-node@v4` tendría 6:
  `checkout, setup-node y el test en la misma lista de steps` fallaría siempre. Se resuelve **sin tocar el test**:
  la Tarea 2 reordena las claves del step de checkout para que su primera línea sea `- uses: actions/checkout@v4`
  (mismo `name`, mismo `with: fetch-depth: 0`; YAML equivalente, GitHub Actions no depende del orden de claves).
- **API de BookStack** (doc oficial de la API de la instancia: `https://demo.bookstackapp.com/api/docs`, la misma que
  sirve cada instancia en `/api/docs`): autenticación `Authorization: Token <token_id>:<token_secret>`; los listados
  (`GET /api/pages`) aceptan `count` (máx. 500), `offset`, `sort` (`-campo` descendente) y `filter[campo:op]`, y
  responden `{"data": [...], "total": N}`; desde v21.11 las fechas van en ISO-8601 (`…Z`), según
  `https://www.bookstackapp.com/docs/admin/updates/`. **El constructor confirma cada uno de estos puntos en la doc
  oficial antes de usarlos** y cita la URL en el README.
- **Decisión de diseño (r5.2, cambia la descripción heredada):** la descripción anterior usaba
  `GET /api/audit-log?filter[type]=page_update` y ponía el **nombre** de la página en el correo. Se descarta:
  (1) el endpoint de auditoría exige un token con permisos de administración (gestión de usuarios y ajustes), lo que
  viola el mínimo privilegio para un aviso; (2) el registro de auditoría trae nombre de usuario e IP (datos personales
  innecesarios, Ley 21.719); (3) el nombre de la página es texto libre y la regla del carril lo prohíbe en el correo.
  Se usa `GET /api/pages?sort=-updated_at&count=500` con un token de **solo lectura** (rol con «Access system API» y
  vista del contenido), y el aviso es un **resumen por hora** (`clase: estado`) de las páginas actualizadas en la hora
  cerrada anterior: lista ids, conteo y un enlace a `/pages/recently-updated` de la instancia. Una página con id
  existente actualizada no es «ítem nuevo» (el id no cambia), por eso no hay deduplicación entre ejecuciones.
- Ventana sin solape; sin hueco mientras cada ejecución horaria corra (barrera local, además del filtro de la API): el `Filter` compara `updated_at` contra `[$now.startOf('hour').minus({hours: 1}),
  $now.startOf('hour'))`: la hora cerrada anterior, independiente del retraso con que arranque la ejecución.
- Filtro en la API (regla del carril «usar el filtro de la API cuando exista»): la consulta manda
  `filter[updated_at:gte]=<inicio de la hora cerrada anterior>` y `filter[updated_at:lt]=<inicio de la hora en curso>`
  (UTC, formato yyyy-MM-dd HH:mm:ss), así la API devuelve solo las páginas de esa ventana (y las editadas entre :00 y
  :05 de la hora en curso no ocupan lugares del tope de 500) (minimización: no se traen nombres ni autores de páginas fuera de la ventana). El
  formato sin `T`/`Z` es el que compara la columna `updated_at` de MariaDB; BookStack guarda en la zona de la app y el
  kit la fija en UTC (`compose.yaml:31`: `APP_TIMEZONE: UTC`). Es un **requisito** que va al README: si se cambia, la
  ventana de la API se desplaza y el resumen pierde páginas sin dar error (el `Filter` local solo descarta, no recupera). Si la doc oficial no muestra los operadores `gte` y `lt` en «Listing Endpoints», para y reporta.
- Límite conocido (va al README): más de 500 páginas actualizadas en una hora quedan fuera del resumen (no hay
  paginación en esta tanda).
- Caso sin cambios: tras `Juntar ids` va un `IF` `Hay cambios` (`($json.id ?? []).length > 0`, sin error si falta `id`), salida false sin conectar:
  nunca sale un correo «0 páginas», aunque la `typeVersion` de `Aggregate` emita un ítem vacío.
- Exfiltración del token (SSRF hacia otro host): la credencial `bookstack-api` es Header Auth genérica; el README
  exige `base_url` solo `https://` y restringir la credencial al dominio de la instancia con la opción de dominios
  permitidos de las credenciales de n8n (se confirma en docs.n8n.io para la versión mínima; si no existe, se dice).
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`.
- Rondas anteriores: r1–r4 sellados sin construir (plantilla en evolución); r5/r5.1 sin sellar porque la crítica de
  Copilot cortó (rc=1, 9-dic). Las 4 objeciones abiertas de la ronda 5 de la plantilla se resuelven así en este kit:
  (a) veracidad de la clase → `estado`, justificada arriba; (b) ramas imposibles → grafo lineal con un solo `IF`
  (`Hay cambios`) cuya rama false queda sin conectar a propósito; (c)
  contenido detrás de un nombre permitido → el correo solo lee `id` (número) y su conteo; (d) URL oficial → fila del
  README para `/api/pages` con `https://demo.bookstackapp.com/api/docs#pages-list`.

## Estado previo (heredado de la plantilla r5)

- En n8n < 2.49 el modo «Value Is New» de `Remove Duplicates` falla en todas las ejecuciones al llenar `historySize`;
  el modo de fecha pierde ítems. Este kit **no usa `Remove Duplicates`** (clase `estado`).
- La plantilla r5 cerró: clase por aviso en `kit.json`, grafo conectado desde un único disparador, lista blanca de
  campos en el correo, CI con `setup-node@v4`/Node 22, `saveDataErrorExecution: none`, `Config` solo con literales
  justo después del disparador, retención ≤ 168 h en el README.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son workflows declarativos de n8n (JSON) más un test de contrato;
  no hay código de aplicación ni tres casos concretos que lo justifiquen.

## Reglas para el constructor

- Trabajas en `/home/cesar/ai-worktrees/n8n-bookstack`, rama `feature/n8n-workflows`. Usa `git -C <ruta>`; no `cd`.
- TDD estricto por tarea: primero el comando `--rojo` de la tarea (debe fallar), luego lo mínimo, luego el comando
  verde. Todo comando de verificación pasa por `verificar.sh` (ruta completa escrita en cada tarea). Nunca edites ni
  borres `verificacion.txt`; si un bloque queda cortado (salida 65), para y reporta.
- Un commit por tarea, con el mensaje literal de la tarea:
  `git -C /home/cesar/ai-worktrees/n8n-bookstack -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`
  (archivos nuevos: antes `git -C … add -- <rutas>`). Sin atribución a IA en el mensaje.
- Prohibido: `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, subir `CARGA_MAX*`, Docker, `gh`, push, PR,
  `git reset --hard`, borrar ramas o worktrees, tocar archivos fuera de `n8n/` y `.github/workflows/ci.yml`.
- El test `n8n/test/workflows.test.mjs` es literal: **no lo cambies**. Si un test resulta contradictorio con el
  plan o con la doc oficial de BookStack o n8n, **para y reporta** con el comando y la salida; no lo rodees.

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `bookstack-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `bookstack-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `bookstack-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-wiki-bookstack-mariadb",
  "app": "BookStack v26.09.1 + MariaDB 11.4",
  "credenciales": [
    "bookstack-api",
    "bookstack-smtp"
  ],
  "workflows": [
    {
      "archivo": "paginas-actualizadas.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron cada hora -> GET /api/pages (solo lectura) -> resumen de las páginas actualizadas en la hora cerrada anterior: conteo, ids y enlace; sin nombres ni contenido"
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

**Pasos (Tarea 1):**
1. Crear `n8n/kit.json` con el literal de arriba (sin cambiar nada).
2. Crear `n8n/test/workflows.test.mjs` con el literal de arriba (sin cambiar nada).
3. No crear todavía `n8n/workflows/` ni `n8n/README.md`.

**Tests de aceptación (Tarea 1):** todo el archivo de test es el contrato. Hoy es **rojo** en bloque: `readdirSync`
de `n8n/workflows` lanza `ENOENT` al cargar el módulo, así que `node --test` sale ≠ 0. Pasa a verde en la Tarea 2.

**Verificación (Tarea 1):**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 1 'bash -c "node --test n8n/test/workflows.test.mjs 2>&1 | grep -q \"ENOENT.*n8n/workflows\""'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 1 'python3 -c "import json; k = json.load(open(\"n8n/kit.json\")); assert k[\"workflows\"][0][\"clase\"] == \"estado\" and k[\"credenciales\"] == [\"bookstack-api\", \"bookstack-smtp\"]"'
```

Orden (Tarea 1): el `--rojo` corre **después** de los pasos 1 y 2 (con `kit.json` y el test ya creados; antes
fallaría por el archivo de test ausente, que no es el motivo). Justo después, el segundo comando fija el motivo del
rojo: `ENOENT` al leer `n8n/workflows`. Esta tarea es la excepción a «primero el `--rojo`» de las reglas: el test es
el artefacto de la tarea.

**Commit (Tarea 1):** `n8n: contrato del kit BookStack (kit.json y test de los workflows) antes de construirlos`
con rutas `n8n/kit.json n8n/test/workflows.test.mjs`.

## Tarea 2 — Workflow, README mínimo y CI

**Pasos:**
1. **Evidencia de la API (sin código).** Anotar la versión de BookStack que muestra la demo (pie de `/api/docs` o
   página «About»); si difiere de v26.09.1, la fila del README dice «verificado en la demo vX.Y»; si no se puede
   determinar, para y reporta. Confirmar en la doc oficial (`https://demo.bookstackapp.com/api/docs`,
   secciones «Authentication», «Listing Endpoints» y «pages-list») la cabecera `Authorization: Token <id>:<secret>`,
   `count` máx. 500, `sort=-updated_at`, los operadores `gte` y `lt` en `filter[campo:op]`, la forma `{"data": [...], "total": N}`
   y `updated_at` en ISO-8601. Si algo no coincide, para y reporta.
2. **Evidencia de n8n (sin código).** n8n y `n8n-nodes-base` se versionan por separado: la versión de nodos sale de
   la dependencia declarada por la versión de n8n, nunca a mano.
   - `V=$(npm view n8n@latest version)` y `NB=$(npm view n8n@$V dependencies.n8n-nodes-base)`; registrar ambos con
     los dos primeros comandos de la Verificación (con los valores literales).
   - En un directorio temporal nuevo **fuera del repo** (`TMP=$(mktemp -d)`), un subdirectorio vacío por paquete:
     `mkdir <TMP>/nodes <TMP>/n8n <TMP>/core <TMP>/workflow`. En cada uno, `npm pack <paquete>@<versión>
     --pack-destination <subdir>` seguido de `tar -xzf <subdir>/*.tgz -C <subdir>`, con esta lista única:
     `n8n-nodes-base@$NB` → `<TMP>/nodes`; `n8n@$V` → `<TMP>/n8n`;
     `n8n-core@$(npm view n8n@$V dependencies.n8n-core)` → `<TMP>/core`;
     `n8n-workflow@$(npm view n8n@$V dependencies.n8n-workflow)` → `<TMP>/workflow`. (Sin `tar -xzf`, un `grep`
     sobre el `.tgz` no encuentra nada.)
   - Leer en `<TMP>/nodes/package/dist/nodes/<Nodo>/` (del paquete de nodos) la `version` máxima de cada nodo usado y usar esa
     `typeVersion`. De `dist/nodes/Filter/V2/*.js` y `dist/nodes/If/V2/*.js` copiar la estructura completa de
     `conditions` (`options` con `caseSensitive`, `typeValidation`, `version`; `id` por condición, un UUID v4 nuevo
     por condición), con `typeValidation: "strict"`. De `dist/nodes/Aggregate/` y `dist/nodes/Transform/SplitOut/`
     (o donde estén en ese paquete) confirmar `fieldsToAggregate.fieldToAggregate[].fieldToAggregate` y `fieldToSplitOut`. Confirmar ahí que existen las operaciones `dateTime`
     `afterOrEquals` y `before`, y en `dist/nodes/EmailSend/` que existe `emailFormat`.
   - Confirmar la opción de dominios permitidos de las credenciales en los tres paquetes ya extraídos con
     `grep -rl --include='*.js' allowedHttpRequestDomains <TMP>/n8n/package <TMP>/core/package <TMP>/workflow/package | head -1`
     (tercer comando de la Verificación). Buscar además en docs.n8n.io la página que describe «Allowed HTTP Request
     Domains» para credenciales (genéricas incluidas) y anotar su URL para el README.
     El README cita en qué paquete y versión apareció. Si no aparece en ninguno, **para y reporta**.
   - El README declara `n8n >= <V sin el parche, X.Y>` y `n8n-nodes-base@$NB`. Si no hay red, para y reporta.
2b. Crear `n8n/test/parametros.py` con el literal de más abajo (antes del workflow) y registrar su rojo y el motivo:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 --rojo 'python3 n8n/test/parametros.py'` y
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'bash -c "python3 n8n/test/parametros.py 2>&1 | grep -q FileNotFoundError"'`
   (falla porque `n8n/workflows/paginas-actualizadas.json` todavía no existe).
3. Crear `n8n/workflows/paginas-actualizadas.json` con `name` que empiece por `paginas-actualizadas`, `active: false`,
   `settings` = `{"executionOrder": "v1", "saveDataSuccessExecution": "none", "saveDataErrorExecution": "none",
   "saveManualExecutions": false}`, sin `pinData`, `staticData` ni `meta.instanceId`. Nodos (conexiones por
   `main[0]` salvo lo dicho), todos alcanzables:
   1. `Cada hora` — `n8n-nodes-base.scheduleTrigger`, `rule.interval = [{"field": "hours", "hoursInterval": 1,
      "triggerAtMinute": 5}]` (estructura confirmada en `dist/nodes/Schedule/` del paquete).
   2. `Config` — `n8n-nodes-base.set` con assignments **literales** (tipo string): `base_url` =
      `https://REEMPLAZAR.example.cl`, `aviso_para` = `REEMPLAZAR@example.cl`. Nada más.
   3. `Listar páginas` — `n8n-nodes-base.httpRequest`, `method: GET`,
      `url` = `={{ $('Config').first().json.base_url }}/api/pages` (sin query en la URL),
      `authentication: genericCredentialType`, `genericAuthType: httpHeaderAuth`, credencial
      `{"httpHeaderAuth": {"name": "bookstack-api"}}`, `sendQuery: true`, `specifyQuery: keypair`,
      `queryParameters.parameters` =
      `[{"name": "filter[updated_at:gte]", "value": "={{ $now.startOf('hour').minus({ hours: 1 }).toUTC().toFormat('yyyy-MM-dd HH:mm:ss') }}"}, {"name": "filter[updated_at:lt]", "value": "={{ $now.startOf('hour').toUTC().toFormat('yyyy-MM-dd HH:mm:ss') }}"}, {"name": "sort", "value": "-updated_at"}, {"name": "count", "value": "500"}]`.
      Sin `headerParameters`, sin paginación, sin `onError`.
   4. `Separar páginas` — `n8n-nodes-base.splitOut`, `fieldToSplitOut: data`.
   5. `Hora cerrada anterior` — `n8n-nodes-base.filter` (estructura de `conditions` copiada del paquete, paso 2) con
      `conditions.options.typeValidation: "strict"`, `conditions.combinator: "and"` y exactamente dos condiciones:
      - `leftValue: "={{ $json.updated_at }}"`, `rightValue: "={{ $now.startOf('hour').minus({ hours: 1 }) }}"`,
        `operator: {"type": "dateTime", "operation": "afterOrEquals"}`;
      - `leftValue: "={{ $json.updated_at }}"`, `rightValue: "={{ $now.startOf('hour') }}"`,
        `operator: {"type": "dateTime", "operation": "before"}`.
   6. `Juntar ids` — `n8n-nodes-base.aggregate`, campo `id` (salida: `id` como arreglo).
   7. `Hay cambios` — `n8n-nodes-base.if` (estructura de `conditions` copiada del paquete, `typeValidation:
      "strict"`), condición número `leftValue: "={{ ($json.id ?? []).length }}"`, operación `gt`, `rightValue: 0`; **solo** la salida
      true (`main[0]`) va a `Enviar resumen`; la salida false (`main[1]`) queda sin conectar.
   8. `Enviar resumen` — `n8n-nodes-base.emailSend`, `operation: "send"` (si la typeVersion lo tiene),
      `emailFormat: "text"`, credencial `{"smtp": {"name": "bookstack-smtp"}}`, `fromEmail: "REEMPLAZAR@example.cl"`,
      `toEmail: "={{ $('Config').first().json.aviso_para }}"`,
      `subject: "=BookStack: {{ $json.id.length }} páginas actualizadas entre {{ $now.startOf('hour').minus({ hours: 1 }).toFormat('HH:mm') }} y {{ $now.startOf('hour').toFormat('HH:mm') }} ({{ $now.zoneName }})"`,
      `text: "=Ids de página: {{ $json.id.join(', ') }}. Revisar: {{ $('Config').first().json.base_url }}/pages/recently-updated"`,
      `options: {"appendAttribution": false}`. Ningún otro campo del ítem.
4. Crear `n8n/README.md` **mínimo** (la prosa va en la Tarea 3; **no** escribas todavía las secciones
   `## Credenciales: permisos mínimos y rotación` ni `## Qué hace cada workflow`):
   - tabla `| nodo | typeVersion | URL docs.n8n.io |`, una fila por tipo usado (tipo completo y `typeVersion` exacto);
   - tabla `| endpoint/evento | URL de la doc oficial de la app | versión |` con la fila
     `| /api/pages (GET, filter[updated_at:gte] y filter[updated_at:lt], sort=-updated_at, count=500, sin paginar) | https://demo.bookstackapp.com/api/docs#pages-list | BookStack v26.09.1 (verificado en la demo vX.Y si difiere) |`;
   - las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`;
   - `n8n >= X.Y` y `n8n-nodes-base@X.Y.Z` (los del paso 2) y cómo se obtuvieron las typeVersion y la evidencia de
     `allowedHttpRequestDomains` en `n8n@V`;
   - los nombres `bookstack-api` y `bookstack-smtp`;
   - `## Descartados` con `/api/audit-log` y el motivo (permisos de administración; expone usuario e IP) y la URL;
   - el aviso de licencia (n8n **del cliente**; Hefesto no aloja n8n; Sustainable Use License);
   - «Cambio respecto de la descripción original: sin nombre de página ni auditoría; resumen por hora con ids»;
   - el límite de 500 páginas por hora y el **requisito** `APP_TIMEZONE=UTC` (si se cambia, se pierden páginas sin error).
5. **Rojo A del CI** (workflow y README ya creados, `ci.yml` sin tocar): primer `--rojo` del CI de abajo. Falla porque
   ningún workflow corre el test (`un solo workflow de CI corre node --test …`).
6. Editar `.github/workflows/ci.yml`, job `validacion`, **sin reordenar todavía el checkout**: después del step de
   checkout (tras `fetch-depth: 0`) insertar `      - uses: actions/setup-node@v4` / `        with:` /
   `          node-version: '22'` y `      - run: node --test n8n/test/workflows.test.mjs` (sin `name`, `if` ni
   `continue-on-error`), antes de `- uses: actions/setup-python@v5`.
7. **Rojo B del CI:** segundo `--rojo` del CI. Falla con «checkout, setup-node y el test en la misma lista de steps»
   (la sangría de la línea `uses: actions/checkout@v4` es 8). Esto demuestra que el reorden es necesario.
8. Reordenar el step de checkout para que su primera línea sea `      - uses: actions/checkout@v4`, seguido de
   `        name: Descargar el repositorio` y `        with:` / `          fetch-depth: 0` (mismo contenido). No tocar
   ningún otro paso ni el job `trivy`.

**Tests de aceptación:**
- El test completo de la Tarea 1 (rojo desde la Tarea 1, verde al cerrar esta tarea); el test `CI: setup-node@v4 con
  Node 22 después de checkout y antes del test` es rojo en el paso 5 (ningún workflow corre el test), rojo en el paso 7
  (sangría del checkout) y verde tras el paso 8.
- Verificador de parámetros (abajo, `python3`): nodo `Hora cerrada anterior` con `combinator == "and"`, dos
  condiciones, `options.typeValidation == "strict"`, operaciones `["afterOrEquals", "before"]` de tipo `dateTime`, `leftValue` `={{ $json.updated_at }}` en
  ambas y los dos `rightValue` exactos; `Listar páginas` con la URL sin `?`, los cuatro parámetros de query exactos;
  `Enviar resumen` con `emailFormat == "text"` y `$json.id.join` en `text`; `Hay cambios` con `main[1]` vacío o
  ausente; la cadena exacta de nodos por `main[0]` (`Cada hora → Config → Listar páginas → Separar páginas → Hora
  cerrada anterior → Juntar ids → Hay cambios → Enviar resumen`), sin conexiones ni nodos de más; el CI con checkout, setup-node 22, el test y setup-python en ese orden.

**Verificación:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'npm view n8n@latest version'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'npm view n8n@V dependencies.n8n-nodes-base'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'bash -c "grep -rl --include=\"*.js\" allowedHttpRequestDomains <TMP>/n8n/package <TMP>/core/package <TMP>/workflow/package | head -1 | grep ."'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 --rojo 'node --test --test-name-pattern="CI:" n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'bash -c "node --test --test-name-pattern=\"CI:\" n8n/test/workflows.test.mjs 2>&1 | grep -q \"un solo workflow de CI\""'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 --rojo 'node --test --test-name-pattern="CI:" n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'bash -c "node --test --test-name-pattern=\"CI:\" n8n/test/workflows.test.mjs 2>&1 | grep -q \"misma lista de steps\""'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'python3 n8n/test/parametros.py'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 2 'ruff check n8n/test/parametros.py'
```

Orden: los tres primeros en el paso 2 (`V` es la versión literal que dio el primero; `<TMP>` el directorio temporal
de los `npm pack`, literal); el primer `--rojo` y su comando de motivo (`un solo workflow de CI`) en el paso 5; el
segundo `--rojo` y su comando de motivo (`misma lista de steps`) en el paso 7; los tres últimos tras el paso 8. Si un
comando de motivo sale ≠ 0, el rojo falló por otra razón: para y reporta.

El verificador `n8n/test/parametros.py` se crea en esta tarea (paso 2b, antes del workflow), con este contenido literal. Usa `yaml` (PyYAML 6.0.3,
ya instalado en el sistema: medido hoy con `python3 -c "import yaml"`); **no instalar nada con pip**: si falta, para y
reporta.

```python
"""Parámetros que el contrato node:test no fija: ventana horaria, query, correo, IF y orden del CI."""
import json
import pathlib

import yaml

raiz = pathlib.Path(__file__).resolve().parents[2]
w = json.loads((raiz / "n8n/workflows/paginas-actualizadas.json").read_text())
nodo = {n["name"]: n for n in w["nodes"]}
f = nodo["Hora cerrada anterior"]["parameters"]["conditions"]
assert f["combinator"] == "and", f
assert f["options"]["typeValidation"] == "strict", f
c = f["conditions"]
assert len(c) == 2, c
assert [x["operator"]["type"] for x in c] == ["dateTime", "dateTime"], c
assert [x["operator"]["operation"] for x in c] == ["afterOrEquals", "before"], c
assert all(x["leftValue"].replace(" ", "") == "={{$json.updated_at}}" for x in c), c
assert c[0]["rightValue"].replace(" ", "") == "={{$now.startOf('hour').minus({hours:1})}}", c
assert c[1]["rightValue"].replace(" ", "") == "={{$now.startOf('hour')}}", c
h = nodo["Listar páginas"]["parameters"]
assert "?" not in h["url"] and h["url"].endswith("/api/pages"), h["url"]
q = {p["name"]: p["value"].replace(" ", "") for p in h["queryParameters"]["parameters"]}
assert q == {"filter[updated_at:gte]": "={{$now.startOf('hour').minus({hours:1}).toUTC().toFormat('yyyy-MM-ddHH:mm:ss')}}",
             "filter[updated_at:lt]": "={{$now.startOf('hour').toUTC().toFormat('yyyy-MM-ddHH:mm:ss')}}",
             "sort": "-updated_at", "count": "500"}, q
e = nodo["Enviar resumen"]["parameters"]
assert e["emailFormat"] == "text" and "$json.id.join" in e["text"], e
assert "$json.id.length" in e["subject"].replace(" ", ""), e
i = nodo["Hay cambios"]["parameters"]["conditions"]
assert i["options"]["typeValidation"] == "strict", i
assert i["conditions"][0]["leftValue"].replace(" ", "") == "={{($json.id??[]).length}}", i
ic = i["conditions"][0]
assert ic["operator"]["type"] == "number" and ic["operator"]["operation"] == "gt" and ic["rightValue"] == 0, ic
assert nodo["Separar páginas"]["parameters"]["fieldToSplitOut"] == "data", nodo["Separar páginas"]
agg = nodo["Juntar ids"]["parameters"]["fieldsToAggregate"]["fieldToAggregate"]
assert [x["fieldToAggregate"] for x in agg] == ["id"], nodo["Juntar ids"]
r = nodo["Cada hora"]["parameters"]["rule"]["interval"][0]
assert r["field"] == "hours" and r.get("hoursInterval", 1) == 1 and r["triggerAtMinute"] == 5, r
assert h["genericAuthType"] == "httpHeaderAuth", h
assert nodo["Listar páginas"]["credentials"] == {"httpHeaderAuth": {"name": "bookstack-api"}}, nodo["Listar páginas"]
m = w["connections"].get("Hay cambios", {}).get("main", [])
assert len(m) < 2 or not m[1], "Hay cambios: la salida false debe quedar sin conectar"
assert [x["node"] for x in m[0]] == ["Enviar resumen"], m
cadena = ["Cada hora", "Config", "Listar páginas", "Separar páginas", "Hora cerrada anterior", "Juntar ids",
          "Hay cambios", "Enviar resumen"]
for a, b in zip(cadena, cadena[1:]):
    assert [x["node"] for x in w["connections"][a]["main"][0]] == [b], (a, w["connections"][a])
assert sorted(w["connections"]) == sorted(cadena[:-1]), w["connections"]
assert sorted(n["name"] for n in w["nodes"]) == sorted(cadena), w["nodes"]
s = yaml.safe_load((raiz / ".github/workflows/ci.yml").read_text())["jobs"]["validacion"]["steps"]
assert s[0]["uses"] == "actions/checkout@v4" and s[0]["with"]["fetch-depth"] == 0, s[0]
assert s[1]["uses"] == "actions/setup-node@v4" and str(s[1]["with"]["node-version"]) == "22", s[1]
assert s[2]["run"] == "node --test n8n/test/workflows.test.mjs", s[2]
assert s[3]["uses"] == "actions/setup-python@v5", s[3]
print("parametros: OK")
```

**Commit:** `n8n: resumen horario de páginas actualizadas de BookStack con token de solo lectura, README y CI del contrato`
con rutas `n8n/workflows/paginas-actualizadas.json n8n/README.md n8n/test/parametros.py .github/workflows/ci.yml`.

## Tarea 3 — README completo

**Pasos:** completar `n8n/README.md` (sin romper lo de la Tarea 2) con:
1. `## Qué hace cada workflow`: `paginas-actualizadas` — cron horario (minuto 5) → lista páginas por `updated_at`
   → filtra la hora cerrada anterior → correo con conteo, ids y enlace a `/pages/recently-updated`; si no hubo
   cambios, no envía nada. Límite de 500 páginas por hora.
2. `## Credenciales: permisos mínimos y rotación`: `bookstack-api` (tipo «Header Auth» de n8n, nombre de cabecera
   `Authorization`, valor `Token <token_id>:<token_secret>`), creado sobre un **usuario dedicado** con un rol que solo
   tenga «Access system API» y vista del contenido a vigilar (sin edición ni administración) y **sin contraseña de
   inicio de sesión web** (solo token); rotar el token cada 90 días y al cambiar de proveedor. `bookstack-smtp`
   (tipo SMTP), buzón dedicado de envío. **Exfiltración:** `base_url` solo con `https://`; restringir `bookstack-api`
   al dominio de la instancia con la opción «Allowed HTTP Request Domains» (dominios permitidos) de la credencial,
   citando la versión `n8n@V` donde se encontró `allowedHttpRequestDomains` (Tarea 2, paso 2) y la URL de la página
   de docs.n8n.io que describe la opción para credenciales (anotada en la Tarea 2, paso 2). Si esa página no se
   encontró, escribir literal «sin página oficial de docs.n8n.io para Allowed HTTP Request Domains» y dejar como
   mitigación la `base_url` fija en `Config` con `https://`.
3. Cómo importar: importar el JSON, reasignar las credenciales por nombre, reemplazar `base_url` y `aviso_para` en
   `Config`, asignar `settings.errorWorkflow` del cliente, activar. Antes de activar, una **prueba manual**: editar una
   página, esperar al cambio de hora, ejecutar el workflow a mano y comprobar que el correo trae su id y no el de otra
   página sin cambios en esa hora (cubre la validación `strict` de `dateTime` con `updated_at` en microsegundos, la
   codificación de `filter[updated_at:gte]` en la query y el corte de `Hay cambios` con 0 ítems).
4. Retención como **requisito**: `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`; si el cliente activa
   temporalmente «Save failed production executions» para depurar, explicar cómo y por qué volver a apagarlo (la
   respuesta de la API quedaría guardada).
5. Entrega como máximo una vez: si el correo falla, la ejecución falla y la informa el `errorWorkflow`; esa hora no
   se reenvía. Si no hubo cambios en la hora, `Hay cambios` corta y no sale correo. Si n8n no ejecuta una hora
   (caída o reinicio), esa hora no se recupera: revisar `/pages/recently-updated` a mano.

**Tests de aceptación:** el test completo sigue verde (regresión) y el README tiene las dos secciones nuevas (rojo hoy).

**Verificación:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 3 --rojo 'bash -c "grep -q \"^## Credenciales: permisos mínimos y rotación\" n8n/README.md && grep -q \"^## Qué hace cada workflow\" n8n/README.md"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 3 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 3 'bash -c "grep -q \"^## Credenciales: permisos mínimos y rotación\" n8n/README.md && grep -q \"^## Qué hace cada workflow\" n8n/README.md && grep -q errorWorkflow n8n/README.md && grep -q recently-updated n8n/README.md && grep -q \"https://\" n8n/README.md && grep -qi \"Allowed HTTP Request Domains\" n8n/README.md && grep -qi \"contraseña\" n8n/README.md && grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q \"APP_TIMEZONE=UTC\" n8n/README.md && grep -q \"500\" n8n/README.md && grep -q \"Cambio respecto de la descripción original\" n8n/README.md && grep -qi \"90 días\" n8n/README.md && grep -q \"audit-log\" n8n/README.md && grep -qi \"no se recupera\" n8n/README.md && grep -qi \"prueba manual\" n8n/README.md && grep -qE \"docs\\.n8n\\.io/[^ )]*credential|sin página oficial de docs.n8n.io para Allowed HTTP Request Domains\" n8n/README.md"'
```

**Commit:** `n8n: README del kit BookStack con permisos mínimos, rotación, importación y retención`
con ruta `n8n/README.md`.

## Tarea final — Cierre local

**Pasos:** correr en orden; si alguno sale ≠ 0, corregir en la tarea que corresponda (nuevo commit) y repetir. **Si
el hallazgo de `red-team-fuzzer` o `universal-pattern-detector` está fuera de `n8n/` o de `.github/workflows/ci.yml`,
no corregir:** anotar archivo:línea y la salida en el informe final y parar esa línea (no tocar fuera del alcance).

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 final 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 final 'python3 n8n/test/parametros.py'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 final 'ruff check n8n/test/parametros.py'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 final 'bash -c "! git log 2ab2d43..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-bookstack-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

El informe final dice literal: «no ejecutado contra n8n ni BookStack reales; validación solo estructural».

No hay PHP ni TypeScript: no aplican PHPStan ni `tsc`. El único Python (`n8n/test/parametros.py`) pasa `ruff`. La CI de GitHub (bats, gitleaks,
trivy y el test nuevo) la comprueba el coordinador tras el push.

## Fuera de alcance

- Cobros, pagos, facturación. Tocar la app del kit, su compose, sus scripts, `tests/` (bats) o su documentación fuera
  de `n8n/` y del job `validacion` de `ci.yml`. Desplegar n8n. Push, PR o merge (los hace el coordinador).
- Paginación de `/api/pages` (más de 500 páginas por hora) y webhooks de BookStack.
- Modificar `n8n/test/workflows.test.mjs` (literal de la plantilla).
- **Deuda explícita:** `n8n/test/parametros.py` solo corre en local; el CI corre solo `node --test`. Una edición
  futura del workflow (ventana con hueco, quitar `filter[updated_at:lt]`, conectar la rama false de `Hay cambios`)
  pasaría el CI. Llevarlo al CI (step `pip install pyyaml==6.0.3 && python3 n8n/test/parametros.py`) queda para otro
  plan.

## Crítica del plan

Plantilla común criticada en rondas 1–5 (Opus y Copilot; ver r5 original). r5.2 (10-dic): el arquitecto Opus corrige
la contradicción del test de CI con este `ci.yml`, cambia el endpoint a uno de solo lectura y deja la crítica a Opus
vía `sellar` (`ARQ_CRITICOS=opus`). Ronda 1 de Opus (8 objeciones) incorporada: parámetros exactos del `Filter` y
del correo con verificador `n8n/test/parametros.py`; filtro `filter[updated_at:gte]` en la API; evidencia
`npm view`/`npm pack` de `n8n-nodes-base`; restricción de dominio y https de la credencial; rojo del CI con
`--test-name-pattern`; `IF Hay cambios`; diagnóstico remedido y excepción del flujo anotada. Ronda 2 (9 objeciones)
incorporada: `ruff` sobre `parametros.py` e imports separados; sin `pip install` (PyYAML del sistema); límite
`filter[updated_at:lt]`; versión de `n8n-nodes-base` derivada de `n8n@latest`; rojos A (sin test) y B (sangría) del CI;
`($json.id ?? [])` en el IF; estructura de `conditions` del paquete con `typeValidation: strict`; evidencia de
`allowedHttpRequestDomains` en `n8n@V`; línea 111 del checkout de `trivy`. Ronda 3 (6 objeciones) incorporada:
asserts del IF, SplitOut, Aggregate, disparador, auth y asunto; `APP_TIMEZONE=UTC` como requisito (`compose.yaml:31`);
evidencia de dominios en `n8n`, `n8n-core` y `n8n-workflow`; escáneres sin salir del alcance; cuatro parámetros de
query; versión de la demo anotada. Ronda 4 (6 objeciones, 10-dic) incorporada: `npm pack` en subdirectorios con
`tar -xzf` y una sola lista de paquetes; comandos que fijan el motivo de cada rojo y rojo de la Tarea 1 tras crear el
test; cadena exacta del grafo en `parametros.py`; greps del README para `APP_TIMEZONE=UTC`, 500, cambio de
descripción, 90 días y `audit-log`; URL de docs.n8n.io de «Allowed HTTP Request Domains» o la frase de mitigación.

Ronda 5 (6 objeciones, 10-dic) incorporada: ventana «sin hueco mientras cada ejecución corra» y hora perdida
declarada en el README; `parametros.py` en el CI declarado como deuda en «Fuera de alcance»; evidencia de
`allowedHttpRequestDomains` impresa (`grep .`); rojo de `parametros.py` antes del workflow; prueba manual de
importación en el README y aviso de validación solo estructural en el informe; asunto con la franja y la zona.

## Sellado forzado (César, 10-dic)

Quinta ronda de crítica Opus cumplida (tope que fijó César). Las 6 objeciones de la ronda 5 están incorporadas; la
única que se resolvió declarándola en vez de implementarla es la 2 (`parametros.py` en el CI), que el propio crítico
admitía como deuda explícita en «Fuera de alcance»: es una mejora de cobertura futura, no un defecto de este plan. No
queda ninguna objeción pendiente conocida. Se sella con `ARQ_CRITICA_PLAN=0`.

## Datos de cliente: no

PLAN_LISTO
