# Plan — workflows n8n del kit hefesto-archivo-paperless-supabase (`n8n-paperless-r7`)

> 10-dic-2026. Arquitecto y crítico: Claude Opus (`ARQ_CRITICOS=opus`). Constructor: subagente `implementador-tdd`
> (Claude Sonnet). Revisor: Claude (`ARQUITECTO_CADENA=claude`). Worktree `/home/cesar/ai-worktrees/n8n-paperless`,
> rama `feature/n8n-workflows` (desde `57cd181`; 8 commits propios, 2 detrás de `origin/develop`, `git merge-tree`
> sin conflictos). Base sellada: `ece72bce` (HEAD de hoy). Reemplaza al r6 (nunca sellado) y al r4 (sellado, nunca
> construido): ninguno se construye.

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10)

- Lo construido (r1/r2, commits `06af85b`..`ece72bc`, **nunca revisado**): `n8n/kit.json`, `n8n/README.md`,
  `n8n/test/workflows.test.mjs` (test viejo, 167 líneas), `n8n/workflows/documento-nuevo.json`,
  `n8n/workflows/sin-clasificar.json` y el paso de CI en `.github/workflows/ci.yml:21-25`.
- Medición: el test de la plantilla r6 (con la corrección del punto 6 de abajo), corrido contra lo construido con el
  `kit.json` literal de la Tarea 1, da **5 de 26 en rojo**:
  1. `documento-nuevo.json` y `sin-clasificar.json`: falta `settings.saveDataErrorExecution: "none"` (solo traen
     `saveDataSuccessExecution`, `documento-nuevo.json:285`, `sin-clasificar.json:205`).
  2. Los dos correos: `fromEmail` es `={{ $('Config').first().json.aviso_de }}` (`documento-nuevo.json:192`,
     `sin-clasificar.json:134`); la regla exige `REEMPLAZAR@example.cl` o `Config.remitente`. El campo de `Config`
     se llama `aviso_de` (`documento-nuevo.json:42`, `sin-clasificar.json:43`).
  3. `documento-nuevo`: el cuerpo del correo lleva `{{ $json.title }}` y `{{ $json.tags.join(', ') }}` (títulos y
     etiquetas pueden tener datos personales; Ley 21.719) y lee `added`, que no está en la lista blanca de fechas.
     Además consulta `ordering=-added` y `fields=id,title,tags,added` (nodo «Listar documentos nuevos», `:67-80`): con
     el tope de paginación, ordenar por fecha y no por id puede dejar fuera lo más nuevo (pendiente de la crítica r5).
  4. `n8n/README.md:76-77` dice «un `EXECUTIONS_DATA_MAX_AGE` corto (por ejemplo `168` horas…)» pero no la línea
     literal `EXECUTIONS_DATA_MAX_AGE=<horas>` que el test exige, y `:18`, `:89-90` describen el correo con título y
     etiquetas.
  5. `kit.json` no trae `clase` por aviso y su descripción de `documento-nuevo` dice «id, título y etiquetas».
  6. **Defecto del test r6** (no del kit): «CI: setup-node@v4…» toma la sangría de la línea `uses: actions/checkout@v4`
     (8 espacios, `ci.yml:17`), pero ese paso se abre con `- name:` en `ci.yml:16` (6 espacios), así que exige 8 = 6
     y falla con un CI correcto. El test de la Tarea 1 lo corrige: la sangría del paso es la de la línea `- ` que lo
     abre. Comprobado: con la corrección pasa con el `ci.yml` actual y falla si se comenta `setup-node`.
- Ensayo del arquitecto (copia en el scratchpad, no en el repo): aplicando exactamente los cambios de la Tarea 2, los
  26 tests pasan.
- Crítica Opus ronda 1 (7 objeciones) resuelta: Tarea 3 sin `--only` y verificada en HEAD; reporter TAP fijado;
  README `:64` y `:75-77` reemplazados y verificados; `\n` explícito; nodo `Preparar aviso` con ids y posición;
  semántica del modo incremental citada (abajo); `title`/`tags` prohibidos en todos los nodos (el campo `tags` de nivel
  superior del workflow es la etiqueta de n8n, no un dato del documento, y no cuenta).
- `ordering=-id` no pierde avisos: en `n8n@1.64.0` (paquete publicado, `dist/deduplication/deduplication-helper.js`),
  `handleLatestModes` (`:91-130`) ordena los ítems (`:92`), compara **cada** ítem contra el valor guardado de la
  ejecución anterior (`processedDataValue.data`, `:116-117`) y solo al final guarda el mayor (`:126-127`). El orden
  de llegada no cambia qué pasa; el descendente solo asegura que el tope de páginas no deje fuera los ids más altos.
  En la primera ejecución (sin valor guardado, `:93-105`) pasa todo: lo acota el `Filter` de `ventana_min`.
- `.superpowers/minimax/n8n-paperless/plan.md` quedó versionado en la rama (commit `7344774`): los planes no viajan
  en la PR (Tarea 3).
- Revisiones anteriores: ninguna de modelo sobre esta rama. Las objeciones de la crítica r5 (`../n8n-paperless-r5/critica-otra-casa.md`)
  y las de `~/ai-worktrees/_carriles/n8n/pendientes-r6.md` para paperless (`ordering=-id`; descripción sin título ni
  etiquetas) se resuelven en las Tareas 1 y 2.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son workflows declarativos de n8n (JSON) y un test de contrato; no
  hay código de aplicación.

## Reglas para el constructor

- TDD: en la Tarea 1 primero el `--rojo`, después el commit. Cada tarea registra su verificación con `verificar.sh`
  (ruta completa, como en los comandos de abajo) y se commitea sola:
  `git -C /home/cesar/ai-worktrees/n8n-paperless -c core.fsmonitor=false commit --only -m "<mensaje literal>" -- <rutas>`.
- Commits en español, sin atribución a IA. Prohibidos `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`,
  `CARGA_MAX*`, `git stash`, `git reset --hard`, push, `gh`, Docker.
- `verificacion.txt` lo escribe solo `verificar.sh`; si su último bloque es un `inicio` sin `fin`, `bloqueo.md` y PARAR.
- La compuerta agrupa por par (tarea, comando): no se corre en una tarea un comando normal que se sepa rojo.
- Si un test de aceptación es contradictorio con las reglas o consigo mismo, **parar y reportarlo** en
  `.superpowers/minimax/n8n-paperless-r7/bloqueo.md`; no se cambia el test para que pase.
- Excepción a `--only`: la Tarea 3 (ver allí). Solo se tocan `n8n/**` y (Tarea 3) el índice de `.superpowers/minimax/n8n-paperless/plan.md`. `ci.yml` no cambia.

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `paperless-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `paperless-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `paperless-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).


## Tarea 1 — Contrato: `kit.json` y test (reemplazo)

**Pasos**
1. Reemplazar `n8n/kit.json` por este literal (agrega `clase` y quita título/etiquetas de la descripción):

```json
{
  "kit": "hefesto-archivo-paperless-supabase",
  "app": "Paperless-ngx 3.3.1 + Postgres 17 + Valkey 9",
  "credenciales": [
    "paperless-api",
    "paperless-smtp"
  ],
  "workflows": [
    {
      "archivo": "documento-nuevo.json",
      "tipo": "aviso",
      "clase": "nuevo",
      "descripcion": "cron cada 15 min -> correo con ids, fecha y enlace (nunca título, etiquetas ni contenido OCR)"
    },
    {
      "archivo": "sin-clasificar.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario -> correo con el conteo y enlace al panel"
    }
  ]
}
```

2. Reemplazar `n8n/test/workflows.test.mjs` por este literal (plantilla r6 + corrección de la sangría del paso de
   checkout):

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
  // El paso de checkout puede abrirse con «- name:» una línea arriba: la sangría del paso es la del «- » que lo abre.
  let ini = checkout;
  while (ini > 0 && !/^\s*-\s/.test(l[ini])) ini--;
  const paso = sangria(l[ini]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
```

3. Rojo (abajo). Hoy fallan exactamente 5 tests: `documento-nuevo.json` y `sin-clasificar.json` en «forma importable…»
   y en «correos minimizados…», y «README: retención obligatoria…».
4. Commit: `test(n8n): contrato r7 de los workflows, con clase por aviso y la sangría del paso de checkout corregida`
   con rutas `n8n/kit.json n8n/test/workflows.test.mjs`.

**Tests de aceptación**: los 26 del literal. ROJO hoy: los 5 nombrados. Regresión (ya verdes): los otros 21.

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 1 --rojo 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 1 'bash -c "out=\$(node --test --test-reporter=tap n8n/test/workflows.test.mjs 2>&1); test \$(printf \"%s\n\" \"\$out\" | grep -c \"^not ok\") -eq 5 && test \$(printf \"%s\n\" \"\$out\" | grep -cE \"^not ok [0-9]+ - ((documento-nuevo|sin-clasificar)\.json: (forma importable|correos minimizados)|README: retención obligatoria)\") -eq 5"'
```
(El segundo comando confirma que el rojo es por los 5 motivos medidos y no por otro: exige 5 `not ok` y que los 5
sean los nombrados; medido por el arquitecto el 10-dic con `kit.json` y el test literales sobre `ece72bc`: sale 0, con
`not ok` 2, 8, 13, 19 y 24; si ese comando sale con código
≠ 0, `bloqueo.md` y PARAR.)

## Tarea 2 — Workflows y README

**Pasos**
1. `n8n/workflows/documento-nuevo.json` y `n8n/workflows/sin-clasificar.json`:
   - `settings.saveDataErrorExecution: "none"` (junto a `saveDataSuccessExecution`).
   - En `Config`, renombrar el campo `aviso_de` a `remitente` (mismo valor `REEMPLAZAR@example.cl`).
   - En el `emailSend`, `fromEmail` = `={{ $('Config').first().json.remitente }}`.
2. Solo `documento-nuevo.json`:
   - Nodo «Listar documentos nuevos»: query `ordering` = `-id` y `fields` = `id,added` (sin `title` ni `tags`).
   - Nuevo nodo `Set` (`n8n-nodes-base.set`, `typeVersion: 3.4`) llamado `Preparar aviso`, con
     `id: "268d4450-7e10-475c-9d83-222d0b175c2f"` y `position: [1320, 0]`, entre `Quitar ya avisados` y
     `Avisar documento nuevo`, sin `includeOtherFields`, con `options: {}` y exactamente dos asignaciones:
     `{"id": "eadb1d39-f475-4097-8cc1-80bc337eb0cb", "name": "id", "value": "={{ $json.id }}", "type": "number"}` y
     `{"id": "c64a985f-9f52-487a-805c-82051d0bc6ae", "name": "added_at", "value": "={{ $json.added }}", "type": "string"}`.
     `Avisar documento nuevo` pasa a `position: [1540, 0]`. Conexiones: `Quitar ya avisados` → `Preparar aviso` →
     `Avisar documento nuevo` (y ninguna otra hacia el correo).
   - Texto del correo, literal (en el JSON, `\n` es la secuencia de escape de salto de línea, igual que hoy en
     `documento-nuevo.json:196`; no se escribe `\\n`):
     `=Se agregó el documento #{{ $json.id }}.\nAgregado: {{ $json.added_at }}\nVer en el panel: {{ $('Config').first().json.paperless_url }}/documents/{{ $json.id }}/details`
     (asunto sin cambios: `=Documento nuevo en el archivo (#{{ $json.id }})`).
3. `n8n/README.md`:
   - **Reemplazar** `README.md:75-78` (la viñeta entera que empieza «Los workflows no guardan ejecuciones exitosas» y
     termina en «…(variables de entorno).»; dice «títulos de documentos» y un `EXECUTIONS_DATA_MAX_AGE` «corto, por
     ejemplo») por este texto literal (el bloque de código es parte del README, sin sangría):

     ````
     - Los workflows no guardan ejecuciones exitosas (`saveDataSuccessExecution: none`) ni con error
       (`saveDataErrorExecution: none`). Para depurar, el cliente puede encender temporalmente «Save failed production
       executions» en *Workflow settings* de un workflow, y la opción se vuelve a apagar al terminar; mientras esté
       encendido, su n8n debe tener (requisito):

     ```
     EXECUTIONS_DATA_PRUNE=true
     EXECUTIONS_DATA_MAX_AGE=168
     ```

     Doc: https://docs.n8n.io/hosting/scaling/execution-data/ (variables de entorno).
     ````
   - Al final de la sección «Errores y retención», agregar esta viñeta literal:

     ```
     - El orden descendente por id no pierde avisos: el modo incremental de `Remove Duplicates` compara cada ítem con el
       valor guardado de la ejecución anterior y guarda el máximo al final (`n8n@1.64.0`,
       `dist/deduplication/deduplication-helper.js:91-130`). Supone `PAPERLESS_TASK_WORKERS=1` (como en el `compose.yaml`
       del kit): con más workers, un documento con id menor que se confirme después puede no avisarse.
     ```
   - `README.md:18`, celda de la derecha, literal:
     `` Cada 15 min → `GET /api/documents/` (ventana `ventana_min`, orden `-id`, solo `id,added`) → separa los resultados → filtra por ventana → quita los ya avisados (modo incremental: solo pasan ids mayores al último avisado) → un correo por documento con id, fecha y enlace al panel. **Nunca el contenido OCR ni el título.** ``
   - `README.md:89-91` (desde «El correo lleva id, título…» hasta «…del equipo autorizado».) se reemplaza entero por:
     `` El correo lleva solo el id del documento, la fecha en que se agregó y el enlace al panel. La consulta pide solo `id,added` (`fields`): ni el contenido OCR, ni el título, ni las etiquetas llegan a n8n. ``
   - `README.md:64`, literal: `` - `aviso_para`: correo que recibe el aviso. `remitente`: remitente del correo. ``
   - `:29` no se toca. Justo después de `:29` se agrega esta fila literal de la tabla de endpoints:
     ``| `ordering=-id` (`ordering_fields` de `DocumentViewSet` incluye `id`) | https://github.com/paperless-ngx/paperless-ngx/blob/v3.3.1/src/documents/views.py | v3.3.1 |``
     (verificado por el arquitecto el 10-dic: en el tag `v3.3.1`, `DocumentViewSet.ordering_fields` empieza por `"id"`;
     sin `ordering` el `get_queryset()` ordena por `-created, -id`). La tabla de nodos no cambia (`n8n-nodes-base.set`
     3.4 ya está en `README.md:43`).
   - En `:31`, reemplazar la cita `` (`is_tagged = BooleanFilter(field_name="tags", lookup_expr="isnull", exclude=True)`) ``
     por `` (`is_tagged`: `BooleanFilter` sobre las etiquetas con `lookup_expr="isnull"` y `exclude=True`) ``: conserva
     la evidencia sin la palabra que prohíbe la verificación. Medido hoy: las únicas líneas del README que casan con
     `aviso_de|title|tags|títulos de documentos|-added` son `:18`, `:31`, `:64`, `:76` y `:89`, todas cubiertas aquí.
4. Commit: `fix(n8n): correos sin título ni etiquetas, orden por id y sin guardar ejecuciones con error, para minimizar datos (Ley 21.719)`
   con rutas `n8n/workflows/documento-nuevo.json n8n/workflows/sin-clasificar.json n8n/README.md`.

**Tests de aceptación**: los 26 del test en verde; JSON válidos; el correo de `documento-nuevo` no menciona `title`
ni `tags`.

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 2 'python3 -c "import json; w=json.load(open(\"n8n/workflows/documento-nuevo.json\")); h=[n for n in w[\"nodes\"] if n[\"name\"]==\"Listar documentos nuevos\"][0]; q={x[\"name\"]: x[\"value\"] for x in h[\"parameters\"][\"queryParameters\"][\"parameters\"]}; e=[n for n in w[\"nodes\"] if n[\"type\"].endswith(\"emailSend\")][0]; s=json.dumps(e[\"parameters\"]); assert q[\"ordering\"]==\"-id\" and q[\"fields\"]==\"id,added\" and \"title\" not in s and \"tags\" not in s, (q, s); assert not any(x in json.dumps(w[\"nodes\"]) for x in (\"title\", \"tags\")); assert chr(92) not in e[\"parameters\"][\"text\"]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 2 'bash -c "! grep -nE \"aviso_de|title|tags|títulos|id, título|ids de etiquetas|-added\" n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 2 'python3 -c "import json; w=json.load(open(\"n8n/workflows/documento-nuevo.json\")); p=[n for n in w[\"nodes\"] if n[\"name\"]==\"Preparar aviso\"][0]; assert p[\"type\"]==\"n8n-nodes-base.set\"; assert {a[\"name\"]: a[\"value\"] for a in p[\"parameters\"][\"assignments\"][\"assignments\"]}=={\"id\": \"={{ \$json.id }}\", \"added_at\": \"={{ \$json.added }}\"}; assert \"includeOtherFields\" not in p[\"parameters\"]; assert w[\"connections\"][\"Quitar ya avisados\"][\"main\"]==[[{\"node\": \"Preparar aviso\", \"type\": \"main\", \"index\": 0}]]; assert w[\"connections\"][\"Preparar aviso\"][\"main\"]==[[{\"node\": \"Avisar documento nuevo\", \"type\": \"main\", \"index\": 0}]]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 2 'bash -c "grep -q \"Save failed production executions\" n8n/README.md && grep -q saveDataErrorExecution n8n/README.md && grep -q deduplication-helper.js n8n/README.md && grep -q \"^EXECUTIONS_DATA_MAX_AGE=168\" n8n/README.md && grep -q \"PAPERLESS_TASK_WORKERS=1\" n8n/README.md && grep -q ordering_fields n8n/README.md && ! grep -q \"títulos de documentos\" n8n/README.md"'
```

Crítica Opus ronda 5 (10-dic), 4 objeciones aplicadas: `\$json` en la comprobación de `Preparar aviso` (bash ya no
lo vacía; probado por el arquitecto: con `$json` sin escapar la aserción falla, con `\$json` sale 0) (1); motivo del
rojo de la Tarea 1 por nombre (2); bloque de retención sin cortar la viñeta (3); tabla de nodos sin condicional (4).

Crítica Opus ronda 4 (10-dic), 4 objeciones aplicadas: cableado de `Preparar aviso` verificado (1); textos literales
de retención y del orden descendente, con su `grep` (2); `ordering_fields` de `v3.3.1` comprobado y citado (3);
supuesto `PAPERLESS_TASK_WORKERS=1` escrito en el README (4).

## Tarea 3 — Sacar el plan versionado del índice

**Pasos**
1. `git -C /home/cesar/ai-worktrees/n8n-paperless rm --cached -- .superpowers/minimax/n8n-paperless/plan.md` (el
   archivo queda en disco; `.superpowers/` está en `.git/info/exclude`).
2. `git -C /home/cesar/ai-worktrees/n8n-paperless diff --cached --name-only` debe listar SOLO
   `.superpowers/minimax/n8n-paperless/plan.md`; si lista otra cosa, `bloqueo.md` y PARAR.
3. Commit SIN `--only` y sin rutas (con `--only <ruta>` git volvería a tomar el archivo del disco):
   `git -C /home/cesar/ai-worktrees/n8n-paperless -c core.fsmonitor=false commit -m "chore(n8n): saca el plan del carril del control de versiones; es un artefacto local"`.

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 3 'bash -c "test -z \"$(git ls-tree -r --name-only HEAD -- .superpowers)\" && test -z \"$(git ls-files .superpowers)\" && test -f .superpowers/minimax/n8n-paperless/plan.md"'
```

## Tarea final

(Medido por el arquitecto el 2026-12-10: `red-team-fuzzer --help` y `universal-pattern-detector --help` listan
`--base BASE`; ambos están en `/usr/local/bin`. El grep de atribución sobre `57cd181..HEAD -- n8n .github` hoy no
encuentra nada.)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 final 'bash -c "! git log 57cd181..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 final 'red-team-fuzzer --base 57cd181 .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 final 'universal-pattern-detector --with-semgrep --base 57cd181 .'
```
Después, el ARQUITECTO pone la rama al día con `origin/develop` (merge, sin conflictos medidos), empuja, abre la PR a
`develop` y registra:
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-archivo-paperless-supabase'
```
Si `ci-github.sh` sale ≠ 0: `bloqueo.md` con el job que falla y re-plan `-r8`.

## Fuera de alcance

- Cobros, pagos, facturación. Tocar la app del kit, su compose o su documentación fuera de `n8n/`. Desplegar n8n.
- Cambiar `.github/workflows/ci.yml` (ya cumple). Push, PR o merge (los hace el arquitecto).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1-5). Las 4 objeciones de la ronda 5 se aplicaron arriba y el arquitecto las comprobó
contra el código (la 1 y la 2 ejecutando los comandos exactos sobre `ece72bc` y un JSON de prueba). No queda ninguna
objeción pendiente; se sella sin una sexta ronda por la regla de César (máximo 5 rondas).

PLAN_LISTO
