# Plan — workflows n8n del kit hefesto-crm-dolibarr-mariadb (`n8n-dolibarr-r6`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisión: Claude Opus (orden de César del 10-dic: solo Claude Opus + modelos
> baratos); como el diff toca `.github/workflows/`, la aprobación es la de Claude Opus, no una provisional de Copilot.
> Tanda A de n8n (avisos y sincronizaciones). Sin cobros (ver «Zona sensible» al final). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `cdacdee`.

## Diagnóstico

- Kit: `hefesto-crm-dolibarr-mariadb`. App: Dolibarr 24.0.2 + MariaDB 11.4. API: REST /api/index.php, cabecera DOLAPIKEY de un usuario de mínimo alcance; el módulo API hay que activarlo (README de n8n lo explica). Evidencia (relevamiento 6-dic): compose.yaml:2,20; Dockerfile:1.
- El kit no trae carpeta `n8n/`. CI actual: no hay CI: crea `.github/workflows/n8n.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.
- **Medido hoy (10-dic, arquitecto Opus, carril c10b):** `git -C ~/ai-worktrees/n8n-dolibarr rev-parse HEAD` →
  `215e8d8` (un solo commit sobre `cdacdee` = `hefesto/main`: `docs(plan): workflows n8n del kit`, que **versiona por
  error** `.superpowers/minimax/n8n-dolibarr/plan.md`; la Tarea 4 lo saca del árbol). `ls n8n` → no existe.
  `.github/` → no existe (sin CI en el repo). `node --version` → v22.23.4. El remoto `Hefesto-spa/hefesto-crm-dolibarr-mariadb`
  tiene solo `main` y `coolify` (sin `develop`: lo crea el coordinador al publicar, no el constructor).
- Endpoint **verificado hoy** en el código que construye la imagen (`Dockerfile:1` base `24.0.1`, `Dockerfile:3`
  `SOURCE_COMMIT=7e927764767343334aaa067ca5ec054cfea0a26b`), archivo
  `htdocs/societe/class/api_thirdparties.class.php` de ese commit:
  `:156` `index($sortfield = "t.rowid", $sortorder = 'ASC', $limit = 100, $page = 0, $mode = 0, $category = 0, $sqlfilters = '', $properties = '', ...)`;
  `:142` `mode` 2 = prospectos; `:145` `properties` restringe los campos devueltos (lista separada por comas);
  `:255-274` con cero resultados lanza `RestException(404, 'No prospects found')` (mode 2). URL oficial para el README:
  `https://github.com/Dolibarr/dolibarr/blob/7e927764767343334aaa067ca5ec054cfea0a26b/htdocs/societe/class/api_thirdparties.class.php`.
  Crítica r5 (`../n8n-dolibarr-r5/critica-otra-casa.md:6`) lo había anticipado.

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
- Si `n8n/` ya existe en la rama (kit ya construido), **no rehagas lo hecho**: la Tarea 1 reemplaza solo el test por el
  literal nuevo (conserva `kit.json` si ya cumple el test) y su rojo es el test nuevo fallando; la Tarea 2 corrige los
  workflows; la Tarea 3 actualiza el README (modo de deduplicación y versión mínima). Si nada falla en el rojo porque el
  kit no usa `Remove Duplicates` entre ejecuciones, anexa el comando igual y continúa.
- **r5 (plantilla, 10-dic):** las críticas de Copilot cuenta 2 a los r4 repitieron cuatro fallas de la plantilla, que
  el test nuevo cierra: (1) dedupe permitida en avisos de estado → `kit.json` trae `clase` por aviso y `Remove
  Duplicates` entre ejecuciones solo vale en `clase: nuevo` (que la exige); (2) nodos sueltos → todo nodo se alcanza
  desde un único disparador, un aviso alcanza un `emailSend` y la salida de error llega a `Wait`, correo o respuesta;
  (3) minimización por lista negra → **lista blanca** de campos en el correo (id, estado, fechas, conteos, enlaces;
  Config no cuenta); (4) CI sin `setup-node` → el test comprueba checkout → `setup-node@v4` con Node 22 → `node
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `dolibarr-api` y sin auth en la query, y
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
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí: r6 — el correo lleva solo el **conteo** de prospectos nuevos y el enlace al panel (un tercero puede ser persona física). Dolibarr puede responder 404 cuando la consulta no encuentra resultados: el `HTTP Request` usa `onError: continueErrorOutput` y su salida de error va a un `IF` sobre el código 404 → rama verdadera termina sin aviso; rama falsa → reintento con `Wait` (detalle en la Tarea 2, paso 4). **Corrección del 10-dic:** la versión anterior mandaba la rama falsa a un correo de falla, lo que contradice el test de la clase `nuevo` (ningún `emailSend` alcanzable sin pasar por `Remove Duplicates`); se reemplaza por el reintento.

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
  nodo con `continueOnFail` ni `neverError`; `onError` solo `stopWorkflow`, o `continueErrorOutput` con la salida de
  error conectada según el test (el test lo exige). Ningún secreto, token,
  correo real ni host literal: las URL base y destinatarios van en el nodo Set `Config` como `https://REEMPLAZAR…` y
  `REEMPLAZAR@example.cl`.
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `dolibarr-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `dolibarr-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `dolibarr-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Reglas para el constructor

1. Trabaja solo en `~/ai-worktrees/n8n-dolibarr` (rama `feature/n8n-workflows`); usa `git -C <worktree>`, nunca `cd`.
   **Única excepción:** los comandos `verificar.sh` se lanzan con el directorio actual en `~/ai-worktrees/n8n-dolibarr`
   (`verificar.sh` calcula la raíz con `git rev-parse --show-toplevel`): lánzalos como
   `env -C ~/ai-worktrees/n8n-dolibarr bash …/verificar.sh …` (así figuran en cada tarea).
2. TDD: en la Tarea 1 corre primero el comando `--rojo` (debe fallar porque no existe `n8n/workflows/`), después crea
   lo mínimo. Registra **toda** verificación con `verificar.sh`; nunca escribas `verificacion.txt` a mano.
3. Un commit por tarea con el mensaje literal de la tarea, con `git -c core.fsmonitor=false -C <worktree> commit --only
   -m "<mensaje>" -- <rutas>` (archivos nuevos: antes `git -C <worktree> add -- <rutas>`). Sin atribución a IA.
4. Prohibido: `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, subir `CARGA_MAX`, Docker, `gh`, push, PR, merge,
   `git reset --hard`, force-push, borrar ramas o worktrees, editar el test de la Tarea 1 después de su commit.
5. **Si un test es contradictorio** con las reglas o con la doc oficial (no se puede cumplir sin violar otra regla),
   **para y reporta**: escribe `.superpowers/minimax/n8n-dolibarr-r6/bloqueo.md` con el test, la regla y la evidencia.
   No debilites el test.

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-crm-dolibarr-mariadb",
  "app": "Dolibarr 24.0.2 + MariaDB 11.4",
  "credenciales": [
    "dolibarr-api",
    "dolibarr-smtp"
  ],
  "workflows": [
    {
      "archivo": "prospecto-nuevo.json",
      "tipo": "aviso",
      "clase": "nuevo",
      "descripcion": "cron cada 30 min -> correo al vendedor con el conteo de prospectos nuevos y enlace al panel"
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
      // Un IF que recibe la salida de error de un HTTP Request distingue el 404 de «sin resultados» de una falla real.
      for (const h of w.nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest' && x.onError === 'continueErrorOutput')) {
        for (const c of w.connections?.[h.name]?.main?.[1] ?? []) {
          const destino = w.nodes.find((y) => y.name === c.node);
          if (destino?.type === 'n8n-nodes-base.if') assert.match(JSON.stringify(destino.parameters ?? {}), /404/, `${destino.name}: el IF de la salida de error de ${h.name} tiene que mirar el 404`);
        }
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
  assert.ok(readme.includes('https://github.com/Dolibarr/dolibarr/blob/7e927764767343334aaa067ca5ec054cfea0a26b/htdocs/societe/class/api_thirdparties.class.php'), 'README sin la URL oficial fijada de api_thirdparties.class.php');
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
  const setup = i(/uses:\s*actions\/setup-node@([0-9a-f]{40}|v[4-9])\b/);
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

// Cableado específico del kit (crítica Opus r6, rondas 2 y 3): versiones, Config, consulta, 404 de Dolibarr,
// reintento, agregación y correo. typeVersion fijadas en n8n-nodes-base@1.64.0 (versión mínima del README).
const VERSIONES = { scheduleTrigger: 1.2, set: 3.4, httpRequest: 4.2, if: 2.2, wait: 1.1, removeDuplicates: 2, aggregate: 1, noOp: 1, emailSend: 2.1 };
test('prospecto-nuevo.json: versiones, Config, consulta, 404, reintento y tramo final según el plan', () => {
  const w = leer('prospecto-nuevo.json');
  const nodo = (x) => w.nodes.find((n) => n.name === x);
  const tipo = (x) => nodo(x)?.type;
  const sig = (o, k = 0) => (w.connections[o]?.main?.[k] ?? []).map((c) => c.node);
  for (const n of w.nodes.filter((x) => x.type !== 'n8n-nodes-base.stickyNote')) {
    const corto = n.type.replace(/^n8n-nodes-base\./, '');
    assert.ok(corto in VERSIONES, `${n.name}: tipo ${n.type} sin typeVersion fijada en el plan`);
    assert.equal(n.typeVersion, VERSIONES[corto], `${n.name}: typeVersion ${n.typeVersion}, se fijó ${VERSIONES[corto]}`);
  }
  const disparador = w.nodes.find((n) => n.type === 'n8n-nodes-base.scheduleTrigger');
  assert.deepEqual(disparador?.parameters?.rule, { interval: [{ field: 'minutes', minutesInterval: 30 }] }, 'Schedule Trigger cada 30 min');
  assert.deepEqual(sig(disparador.name), ['Config'], 'disparador → solo Config');
  assert.deepEqual(sig('Config'), ['Consultar prospectos'], 'Config → Consultar prospectos');
  const asig = Object.fromEntries((nodo('Config')?.parameters?.assignments?.assignments ?? []).map((a) => [a.name, a]));
  assert.deepEqual(Object.keys(asig).sort(), ['aviso_para', 'enlace_panel', 'limite', 'remitente', 'url_base'], 'Config: exactamente url_base, aviso_para, remitente, enlace_panel y limite');
  assert.equal(asig.limite.type, 'number', 'Config.limite es number');
  assert.equal(Number(asig.limite.value), 100, 'Config.limite = 100');
  const http = w.nodes.filter((n) => n.type === 'n8n-nodes-base.httpRequest');
  assert.deepEqual(http.map((n) => n.name).sort(), ['Consultar prospectos', 'Reintento prospectos']);
  for (const n of http) {
    assert.equal(n.parameters?.method, 'GET', `${n.name}: "method": "GET" explícito`);
    assert.equal(n.parameters?.authentication, 'genericCredentialType', `${n.name}: genericCredentialType`);
    assert.equal(n.parameters?.genericAuthType, 'httpHeaderAuth', `${n.name}: httpHeaderAuth (Name DOLAPIKEY)`);
    assert.deepEqual(Object.keys(n.credentials ?? {}), ['httpHeaderAuth'], `${n.name}: solo la credencial httpHeaderAuth`);
    assert.equal(n.credentials.httpHeaderAuth.name, 'dolibarr-api');
    assert.equal(n.parameters?.sendQuery, true, `${n.name}: sin sendQuery el query se ignora`);
    assert.equal(n.parameters?.specifyQuery ?? 'keypair', 'keypair', `${n.name}: query por pares`);
    const q = Object.fromEntries((n.parameters?.queryParameters?.parameters ?? []).map((p) => [p.name, String(p.value)]));
    assert.equal(q.mode, '2'); assert.equal(q.properties, 'id');
    assert.equal(q.sortfield, 't.rowid'); assert.equal(q.sortorder, 'DESC');
    assert.match(q.limit ?? '', /^=\{\{\s*\$\('Config'\)\.first\(\)\.json\.limite\s*\}\}$/);
    assert.match(String(n.parameters?.url), /\/api\/index\.php\/thirdparties$/);
    assert.equal(n.parameters?.options?.pagination, undefined, `${n.name}: sin paginación`);
  }
  assert.equal(nodo('Consultar prospectos').onError, 'continueErrorOutput');
  assert.equal(nodo('Reintento prospectos').onError, undefined);
  const err = sig('Consultar prospectos', 1);
  assert.equal(err.length, 1); assert.equal(tipo(err[0]), 'n8n-nodes-base.if');
  const cond = nodo(err[0]).parameters?.conditions ?? {};
  assert.equal(cond.combinator, 'and', 'IF del 404: las dos condiciones en AND');
  assert.equal((cond.conditions ?? []).length, 2, 'IF del 404: exactamente dos condiciones');
  assert.deepEqual(cond.conditions.map((c) => [c.operator?.operation, String(c.rightValue)]), [['contains', '404'], ['contains', 'No prospects found']], 'IF del 404: contains 404 y contains «No prospects found»');
  assert.deepEqual(cond.conditions.map((c) => [c.id, c.operator?.type, c.leftValue]), [
    ['codigo', 'string', "={{ String($json.error?.statusCode ?? $json.error?.httpCode ?? '') }}"],
    ['texto', 'string', "={{ JSON.stringify($json.error?.error ?? '') + ' ' + String($json.error?.message ?? '') + ' ' + String($json.error?.description ?? '') }}"],
  ], 'IF del 404: leftValue exactos (sin ellos cualquier falla podría tomarse por «sin prospectos»)');
  assert.deepEqual(cond.options, { caseSensitive: true, leftValue: '', typeValidation: 'loose', version: 2 }, 'IF del 404: options fijadas');
  const si = sig(err[0], 0); const no = sig(err[0], 1);
  assert.deepEqual(si.map(tipo), ['n8n-nodes-base.noOp'], 'rama 404 → No Op');
  assert.deepEqual(no.map(tipo), ['n8n-nodes-base.wait'], 'rama falla real → Wait');
  const espera = nodo(no[0]).parameters ?? {};
  assert.deepEqual({ resume: espera.resume, amount: espera.amount, unit: espera.unit }, { resume: 'timeInterval', amount: 1, unit: 'minutes' }, 'Wait de 1 minuto');
  assert.deepEqual(sig(no[0]), ['Reintento prospectos']);
  assert.deepEqual(sig('Reintento prospectos'), ['Solo nuevos']);
  assert.deepEqual(sig('Consultar prospectos'), ['Solo nuevos']);
  assert.equal(nodo('Solo nuevos')?.parameters?.incrementalDedupeValue, '={{ Number($json.id) }}', 'Solo nuevos: {{ Number($json.id) }} exacto');
  assert.deepEqual(sig('Solo nuevos'), ['Juntar ids'], 'Solo nuevos → Juntar ids');
  const juntar = nodo('Juntar ids')?.parameters ?? {};
  assert.equal(juntar.aggregate, 'aggregateIndividualFields', 'Juntar ids: aggregateIndividualFields');
  assert.deepEqual(juntar.fieldsToAggregate, { fieldToAggregate: [{ fieldToAggregate: 'id', renameField: true, outputFieldName: 'ids' }] }, 'Juntar ids: id → ids');
  const hay = sig('Juntar ids');
  assert.equal(hay.length, 1); assert.equal(tipo(hay[0]), 'n8n-nodes-base.if', 'Juntar ids → IF');
  const condHay = nodo(hay[0]).parameters?.conditions?.conditions ?? [];
  assert.equal(condHay.length, 1, '¿Hay nuevos?: una sola condición');
  assert.deepEqual(condHay[0].operator, { type: 'number', operation: 'gt' }, '¿Hay nuevos?: number gt');
  assert.equal(condHay[0].leftValue, '={{ $json.ids.length }}', '¿Hay nuevos?: leftValue exacto');
  assert.equal(condHay[0].rightValue, 0, '¿Hay nuevos?: rightValue número 0');
  const correos = w.nodes.filter((n) => n.type === 'n8n-nodes-base.emailSend');
  assert.equal(correos.length, 1, 'un solo emailSend');
  assert.deepEqual(sig(hay[0], 0), [correos[0].name], 'IF verdadero → correo');
  assert.deepEqual(sig(hay[0], 1).map(tipo), ['n8n-nodes-base.noOp'], 'IF falso → No Op');
  assert.deepEqual(Object.keys(correos[0].credentials ?? {}), ['smtp']);
  assert.equal(correos[0].credentials.smtp.name, 'dolibarr-smtp');
  const cuerpo = JSON.stringify(correos[0].parameters ?? {});
  assert.match(cuerpo, /\$json\.ids\.length/, 'el correo cuenta $json.ids.length');
  assert.match(cuerpo, /json\.enlace_panel/, 'el correo enlaza Config.enlace_panel');
  const pc = correos[0].parameters ?? {};
  assert.equal(pc.emailFormat, 'text', 'emailFormat text');
  assert.equal(pc.subject, 'Prospectos nuevos en Dolibarr', 'asunto exacto');
  assert.match(String(pc.text), /^=.*\$json\.ids\.length.*json\.enlace_panel/s, 'el cuerpo va en text, como expresión (=)');
  assert.equal(pc.html, undefined, 'sin cuerpo html');
  assert.equal(pc.text, "={{ $json.ids.length >= $('Config').first().json.limite ? 'al menos ' : '' }}{{ $json.ids.length }} prospectos nuevos: {{ $('Config').first().json.enlace_panel }}", 'cuerpo exacto (con «al menos» al tocar el límite)');
  assert.equal(pc.options?.appendAttribution, false, 'sin pie de atribución de n8n (llevaría el instanceId)');
});
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

Salida esperada: el comando falla (ENOENT sobre `n8n/workflows`) y `verificar.sh` sale 0 por ser `--rojo`.

Commit: `test(n8n): contrato de los workflows del kit antes de escribirlos` — rutas `n8n/kit.json n8n/test/workflows.test.mjs`.

## Tarea 2 — Workflows y CI

Para `prospecto-nuevo.json` **no** aplican las reglas generales de paginación de «Reglas del carril» ni la frase
«Paginación con la opción nativa de `HTTP Request` cuando la API pagina» de abajo: manda el paso 3 (una sola
petición). En la tabla de endpoints del README la columna de paginación dice «no (una sola petición, `limit` =
`Config.limite`)».

- `n8n/workflows/prospecto-nuevo.json` (aviso, `clase: nuevo`), cadena exacta de nodos:
  0. **`typeVersion` fijadas** (comprobadas por el arquitecto en `n8n-nodes-base@1.64.0`, exigidas por el test):
     `scheduleTrigger` 1.2, `set` 3.4, `httpRequest` 4.2, `if` 2.2, `wait` 1.1, `removeDuplicates` 2, `aggregate` 1,
     `noOp` 1, `emailSend` 2.1. README: `n8n >= 1.64` y `n8n-nodes-base@1.64.0` (`npm view n8n@1.64.0 dependencies`
     declara `n8n-nodes-base` 1.64.0 y `n8n-core` 1.64.0). No elijas otras.
  1. `Schedule Trigger` cada 30 min: `{"rule": {"interval": [{"field": "minutes", "minutesInterval": 30}]}}`.
  2. `Config` (Set 3.4, solo literales, todos `type: "string"` salvo `limite`): `url_base: https://REEMPLAZAR.example.cl`, `aviso_para: REEMPLAZAR@example.cl`,
     `remitente: REEMPLAZAR@example.cl`, `enlace_panel: https://REEMPLAZAR.example.cl/societe/list.php?type=p`.
  3. `HTTP Request` «Consultar prospectos» (con `"method": "GET"` escrito explícitamente): `GET {{ $('Config').first().json.url_base }}/api/index.php/thirdparties`
     con `sendQuery: true`, `specifyQuery: "keypair"` y `queryParameters.parameters` = `mode=2`, `sortfield=t.rowid`,
     `sortorder=DESC`, `limit` = `={{ $('Config').first().json.limite }}`,
     `properties=id` (minimización: la API devuelve solo el id, no nombre, correo, teléfono ni dirección).
     **Sin paginación** (una sola petición: el orden descendente más la deduplicación incremental garantizan que entra
     lo más nuevo, y una página siguiente vacía respondería 404 y tumbaría todo). Credencial `dolibarr-api`
     con `"authentication": "genericCredentialType"`, `"genericAuthType": "httpHeaderAuth"` y
     `"credentials": {"httpHeaderAuth": {"name": "dolibarr-api"}}` (en n8n, credencial Header Auth con Name `DOLAPIKEY`;
     el README lo dice). **Sin** filtro por fecha de creación (manda la deduplicación incremental por id).
     `Config` lleva además `limite` = `100` con `type: "number"` (literal numérico).
  4. `onError: continueErrorOutput` **siempre**. La salida de error (`main[1]`) va a un `IF` «¿Sin prospectos (404)?»
     (`if` 2.2, `conditions.options` = `{"caseSensitive": true, "leftValue": "", "typeValidation": "loose", "version": 2}`,
     `combinator: "and"`) con dos condiciones `string` / `contains`, ids `"codigo"` y `"texto"`:
     (a) `leftValue` = `={{ String($json.error?.statusCode ?? $json.error?.httpCode ?? '') }}`, `rightValue` = `404`;
     (b) `leftValue` = `={{ JSON.stringify($json.error?.error ?? '') + ' ' + String($json.error?.message ?? '') + ' ' + String($json.error?.description ?? '') }}`,
     `rightValue` = `No prospects found` (texto propio de Dolibarr, `api_thirdparties.class.php:255-274`): así un 404 de
     `url_base` mal puesto o de un proxy **no** se toma por «sin prospectos».
     **Forma de `$json.error` confirmada por el arquitecto** en los paquetes de 1.64.0 (JavaScript compilado, no `.ts`):
     `package/dist/nodes/HttpRequest/V3/HttpRequestV3.node.js:507-512` de `n8n-nodes-base@1.64.0` (con
     `continueOnFail()` devuelve `{ json: { error: responseData.reason } }`) y
     `package/dist/NodeExecuteFunctions.js:656-662` de `n8n-core@1.64.0` (`proxyRequestToAxios`: `message` =
     `"404 - {…cuerpo…}"`, `statusCode`/`status` = 404, `error` = cuerpo de la respuesta; **no** hay `httpCode`). Por eso
     (a) lee `statusCode` y (b) busca el texto en el cuerpo (`error.error`) y en `message`. El README cita esas dos piezas
     con archivo:línea; la verificación de la Tarea 2 las comprueba con `npm pack`. Rama verdadera → `No Op` «Sin prospectos». Rama falsa →
     `Wait` «Esperar reintento» 1 min → `HTTP Request` «Reintento prospectos» (mismos parámetros y credencial,
     **sin** `onError`: si falla, el workflow se detiene con error y lo informa el `errorWorkflow` del cliente) → su
     salida normal va al `Remove Duplicates` del paso 5. Caso conocido que el README documenta: un 5xx seguido de un 404
     en el reintento (CRM sin ningún prospecto) produce un aviso de error falso del `errorWorkflow`.
     **No** se pone un correo en la rama de error: el test de la clase `nuevo` exige que todo `emailSend` se alcance
     solo pasando por la deduplicación.
  5. `Remove Duplicates` «Solo nuevos»: `removeItemsSeenInPreviousExecutions` + `removeItemsUpToStoredIncrementalKey`
     con `incrementalDedupeValue` = `{{ Number($json.id) }}` (el `id` de la API de Dolibarr es el `rowid` numérico).
     **Excepción declarada a la ventana de tiempo** de las reglas del carril: con `properties=id` no hay fecha que
     filtrar; la primera ejecución cuenta los existentes. El README lo dice: «la primera ejecución cuenta los
     prospectos existentes: actívalo y descarta el primer aviso» (no se confía en una ejecución manual, porque con
     `saveManualExecutions: false` no está documentado que la clave incremental se guarde).
  6. `Aggregate` «Juntar ids» (después de «Solo nuevos») con `aggregate: "aggregateIndividualFields"` y
     `fieldsToAggregate.fieldToAggregate: [{ "fieldToAggregate": "id", "renameField": true, "outputFieldName": "ids" }]`; `IF` `{{ $json.ids.length }} > 0`; rama verdadera → `Send Email` con
     `fromEmail` `{{ $('Config').first().json.remitente }}`, `toEmail` `{{ $('Config').first().json.aviso_para }}`,
     `"emailFormat": "text"`, `"subject": "Prospectos nuevos en Dolibarr"` (literal, sin `=`), `"options": {"appendAttribution": false}`
     (la opción existe en `emailSend` 2.1 de 1.64.0, `send.operation.js:128,254`; sin ella n8n agrega un pie con enlace que
     lleva el `instanceId` del cliente) y `"text"` = `=` seguido del cuerpo (los `fromEmail`/`toEmail` también con `=`:
     `={{ $('Config').first().json.remitente }}` y `={{ $('Config').first().json.aviso_para }}`); cuerpo
     `{{ $json.ids.length >= $('Config').first().json.limite ? 'al menos ' : '' }}{{ $json.ids.length }} prospectos nuevos: {{ $('Config').first().json.enlace_panel }}`
     (ningún nombre, correo, teléfono ni dirección del tercero: puede ser persona física), credencial
     `"credentials": {"smtp": {"name": "dolibarr-smtp"}}`; rama falsa → `No Op` «Sin nuevos». El IF «¿Hay nuevos?» es
     `if` 2.2 con una condición `number` / `gt`, `leftValue` = `={{ $json.ids.length }}`, `rightValue` = `0` (número JSON).
     El `Wait` «Esperar reintento» del paso 4 es `{"resume": "timeInterval", "amount": 1, "unit": "minutes"}`.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `dolibarr-api`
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

CI: crea `.github/workflows/n8n.yml` con este contenido literal (no existe `.github/` en el repo). Las acciones van fijadas
por SHA de commit (cadena de suministro; SHAs de los tags ligeros `v4.4.0` leídos por el arquitecto con `git ls-remote`
el 10-dic). Pasar a v5 (runtime Node 24) queda fuera de alcance, anotado abajo:

```yaml
name: n8n
on: [push, pull_request]
permissions:
  contents: read
jobs:
  contrato:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
        with:
          persist-credentials: false
      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0
        with:
          node-version: '22'
      - run: node --test n8n/test/workflows.test.mjs
```

Verificación:

```bash
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 2 'node --test n8n/test/workflows.test.mjs'
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 2 'bash -c "d=\$(mktemp -d) && npm pack --silent --pack-destination \"\$d\" n8n-nodes-base@1.64.0 n8n-core@1.64.0 >/dev/null && mkdir \"\$d/b\" \"\$d/c\" && tar xzf \"\$d/n8n-nodes-base-1.64.0.tgz\" -C \"\$d/b\" && tar xzf \"\$d/n8n-core-1.64.0.tgz\" -C \"\$d/c\" && sed -n 507,512p \"\$d/b/package/dist/nodes/HttpRequest/V3/HttpRequestV3.node.js\" | grep -q \"error: responseData.reason\" && sed -n 656,662p \"\$d/c/package/dist/NodeExecuteFunctions.js\" | grep -q \"statusCode: response.status\" && grep -q \"version: \\[1, 1.1\\]\" \"\$d/b/package/dist/nodes/Wait/Wait.node.js\" && grep -q \"defaultVersion: 2\" \"\$d/b/package/dist/nodes/Transform/RemoveDuplicates/RemoveDuplicates.node.js\" && n=\"\$d/b/package/dist/nodes\" && grep -q \"version: \\[2, 2.1, 2.2\\]\" \"\$n/If/V2/IfV2.node.js\" && grep -q \"defaultVersion: 2.1\" \"\$n/EmailSend/EmailSend.node.js\" && grep -q \"defaultVersion: 3.4\" \"\$n/Set/Set.node.js\" && grep -q \"defaultVersion: 4.2\" \"\$n/HttpRequest/HttpRequest.node.js\" && grep -q \"version: \\[1, 1.1, 1.2\\]\" \"\$n/Schedule/ScheduleTrigger.node.js\" && grep -q \"version: 1,\" \"\$n/Transform/Aggregate/Aggregate.node.js\" && grep -q \"version: 1,\" \"\$n/NoOp/NoOp.node.js\" && grep -rq appendAttribution \"\$n/EmailSend\"; r=\$?; rm -rf \"\$d\"; exit \$r"'
```
(La última descarga los dos paquetes de 1.64.0 a un temporal y comprueba la forma de `$json.error`, las nueve `typeVersion`
fijadas y que `appendAttribution` existe; patrones medidos por el arquitecto en esos paquetes; si
sale ≠ 0 o no hay red, `bloqueo.md`.)

Salida esperada: los tres comandos salen 0 (todas las pruebas de `node --test` en `pass`, ninguna `skip`).

Commit: `feat(n8n): aviso de prospectos nuevos de Dolibarr y CI del contrato` — rutas `n8n/workflows/prospecto-nuevo.json n8n/README.md .github/workflows/n8n.yml` (y `n8n/kit.json` solo si la regla de «Descartados» obligó a cambiarlo).

## Tarea 3 — README

- Forma de `$json.error` en la salida de error, con las dos citas archivo:línea del paso 4 de la Tarea 2.
- Credencial `dolibarr-api` (sección propia del README, crítica ronda 2; en n8n es una credencial **Header Auth** con
  Name `DOLAPIKEY` y Value = la clave del usuario): activar el módulo «API REST» de Dolibarr
  (no viene en `compose.yaml:20`, `DOLI_ENABLE_MODULES`); crear un usuario dedicado con «Terceros: leer» **y** «leer
  todos los terceros (no solo los asignados)»; generar su clave para `DOLAPIKEY`; advertir que sin el segundo permiso
  `index()` solo ve los terceros asignados, responde 404 y el aviso nunca avisa.
- Prueba manual tras importar (detecta la falta del permiso «leer todos los terceros», que de otro modo deja el aviso
  mudo con un 404 «No prospects found»): crear un prospecto de prueba **sin comercial asignado**, ejecutar y confirmar que
  llega el aviso con 1; luego borrarlo. Además, con `url_base` correcto, activar y comprobar que llega el primer aviso (cuenta los
  existentes); un `url_base` errado debe terminar en error del `errorWorkflow`, no en silencio.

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
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 3 'node --test n8n/test/workflows.test.mjs'
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -qi \"API REST\" n8n/README.md && grep -q \"No prospects found\" n8n/README.md && grep -qi \"sin comercial asignado\" n8n/README.md"'
```

Commit: `docs(n8n): como importar, acreditar y operar el aviso de prospectos` — ruta `n8n/README.md`.

## Tarea 4 — Cierre local

Pasos:
1. Sacar del árbol versionado el plan que el commit `215e8d8` subió por error (los planes no viajan en la PR; el
   archivo local se conserva): `git -C ~/ai-worktrees/n8n-dolibarr rm --cached -- .superpowers/minimax/n8n-dolibarr/plan.md`
   y commit `chore: saca el plan del carril del arbol versionado` con `git -c core.fsmonitor=false -C ~/ai-worktrees/n8n-dolibarr commit -m "chore: saca el plan del carril del arbol versionado"`
   (aquí no vale `--only` porque es un borrado del índice; antes comprueba con `git diff --cached --name-only` que
   **solo** esa ruta está en el índice; si muestra otra ruta además de `.superpowers/minimax/n8n-dolibarr/plan.md`, no
   hagas commit: escribe `bloqueo.md` con la salida). `.superpowers/` ya está en `$(git rev-parse --git-common-dir)/info/exclude:7`
   (medido hoy con `git check-ignore -v`), así que no vuelve a entrar con un `git add -A`.
2. Correr las verificaciones finales:

```bash
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 final 'red-team-fuzzer .'
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 final 'universal-pattern-detector --with-semgrep .'
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 final 'bash -c "test -z \"\$(git ls-files .superpowers)\" && git check-ignore -q .superpowers/minimax/n8n-dolibarr-r6/plan.md"'
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 final 'node --test n8n/test/workflows.test.mjs'
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 final 'bash -c "! git log cdacdee..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
env -C ~/ai-worktrees/n8n-dolibarr bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-dolibarr-r6 final 'bash -c "test -z \"\$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Fuera de alcance

- Subir `actions/checkout` y `actions/setup-node` a v5 (las v4 usan el runtime Node 20 que GitHub retira); va en una tarea
  de mantenimiento del CI aparte.
- Cobros, pagos, facturación (tanda aparte, zona sensible). Tocar la app del kit, su compose o su documentación fuera
  de `n8n/`. Desplegar n8n. Push, PR o merge.

## Crítica del plan

Ronda 3 de Opus (10-dic, 6 objeciones) incorporada por el arquitecto de la tanda de sellado: forma de `$json.error`
medida en los `.js` de `n8n-nodes-base@1.64.0` y `n8n-core@1.64.0` (sin `httpCode`: el IF lee `statusCode` y el cuerpo);
credenciales `httpHeaderAuth`/`smtp` literales y exigidas por el test; `typeVersion` fijadas y Config exacto en el test;
IF del 404 con `and`, dos condiciones `contains` y sus valores; tramo Solo nuevos → Juntar ids → IF → correo / No Op y
`Number($json.id)` exactos; parámetros del `Wait` y del `Schedule Trigger` exigidos.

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `dolibarr-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

r6 (10-dic, carril c10b): crítica a la medida de Opus vía `sellar`, ronda 1 con 11 objeciones, todas incorporadas:
sin paginación (1), 404 confirmado en el código del commit fijado y paso 4 sin condición (2, 3), condición exacta del
`IF` 404 y test que la exige (4), caso del reintento documentado (5), `properties=id` (6), regla de `onError` alineada
con el test (7), «al menos N» con `Config.limite` (8), excepción de ventana declarada (9), YAML de CI literal (10),
`.superpowers/` ya excluido por `info/exclude` y `ESTADO.md` alineado (11).
Ronda 2 (Opus, 7 objeciones), todas incorporadas: permisos del usuario API y módulo API REST (1), IF 404 con AND y
texto propio de Dolibarr, forma de `$json.error` confirmada o bloqueo (2), `sendQuery`/`specifyQuery` (3), test de
cableado del kit en la Tarea 1 (4), parámetros exactos de `Aggregate` (5), paginación: manda el paso 3 (6), raíz de
`verificar.sh` con `env -C` (7).

## Zona sensible: no por dominio (el aviso solo cuenta prospectos; nada de cobros, pagos ni datos personales en el correo). El diff toca `.github/workflows/` (CI), que el arnés marca como sensible: la revisión la hace Claude (Opus), cuya aprobación es definitiva.

## Datos de cliente: no

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (ESTADO.md: rondas 1-3 de c10b; sellar-doli4.log; sellar-doli5.log). Las objeciones de la 4.ª
(7) quedaron aplicadas: cuerpo en `text` con `emailFormat: text` y `=` exigidos por test; verificación `npm pack` de las
nueve `typeVersion` y de `appendAttribution`; `appendAttribution: false` exigido; condición exacta de «¿Hay nuevos?»;
prueba manual con un prospecto **sin comercial asignado**; `check-ignore` en lugar del `status` que siempre salía vacío;
una sola línea de quién revisa. Las 12 de la 5.ª también quedaron aplicadas en el plan: `leftValue`, `id`, tipo y
`options` exactos en el IF del 404; disparador → Config → Consultar prospectos; `Juntar ids` exacto; cuerpo exacto con
«al menos»; acciones fijadas por SHA (subir a v5, fuera de alcance) y regex del test relajada a SHA o v4-v9; URL oficial
fijada de `api_thirdparties.class.php` exigida en el README; `"method": "GET"` explícito y exigido; `DISPARADOR` alineado
a `scheduleTrigger|webhook`; escape `\$(` en la verificación final; bloqueo si el índice trae otra ruta en la Tarea 4.
Sobre la objeción 7 (usar `git commit -- <ruta>`): se mantiene el commit sin rutas protegido por la comprobación del
índice, porque tras `git rm --cached` la ruta queda sin seguimiento y la forma con ruta no está probada aquí; menor.
No queda ninguna objeción mayor ni de seguridad pendiente. La simulación del arquitecto (kit conforme en el scratchpad)
pasa el test entero y una mutación del IF (`combinator: or`) lo pone en rojo.

PLAN_LISTO
