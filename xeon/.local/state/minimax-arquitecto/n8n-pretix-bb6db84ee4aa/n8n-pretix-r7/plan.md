# Plan — workflows n8n del kit hefesto-eventos-pretix-supabase (`n8n-pretix-r7`)

> 6-dic-2026 (r5: 10-dic; r7: 10-dic, carril c15). Arquitecto, crítico y revisor: Claude Opus (orden de César del 10-dic: solo Claude Opus + modelos baratos). Constructor: subagente `implementador-tdd` (Sonnet), que es el modelo barato de esa orden.
> Tanda A de n8n (avisos y sincronizaciones) — **ZONA SENSIBLE: cobros**. Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `hefesto/main` `e43ddef` (el remoto se llama `hefesto`).

## Diagnóstico

- Kit: `hefesto-eventos-pretix-supabase`. App: pretix 2026.8.0 + Postgres (Supabase) + Redis 7.4. API: REST /api/v1, Authorization: Token <token> de equipo; webhooks de organizador (solo identificadores). Evidencia: `compose.yaml:54` (imagen fijada `pretix/standalone:2026.8.0`); `docs/INTEGRACIONES.md:6` solo dice «token limitado» (r7: la cita anterior a `:3-9` no respaldaba el esquema de auth ni los webhooks). Auth `Authorization: Token <token>` y webhooks: doc oficial de pretix (https://docs.pretix.eu/dev/api/tokenauth.html y https://docs.pretix.eu/dev/api/resources/webhooks.html; «verificar» contra 2026.8 y escribir en el README la URL que de verdad se consultó). El payload del webhook de pretix trae el `code` del pedido: es otro motivo para usar **sondeo** y no webhook (el README lo dice).
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

### Medido hoy (10-dic-2026, r7)

- `git -C ~/ai-worktrees/n8n-pretix rev-list --left-right --count hefesto/develop...HEAD` → `6 2`: la rama está **6 commits
  detrás** de `hefesto/develop` (52da4b2, PR #8: receta de despliegue, prueba real del respaldo, catálogo, allowlist de
  gitleaks en `17360c8`) y lo único propio es el commit del plan (`15a57e5`, solo `.superpowers/`). El remoto se llama
  `hefesto`, no `origin`.
- `ls n8n` → no existe: nada construido.
- `hefesto/develop:.github/workflows/ci.yml:11-17`: el primer job es `validacion` (`runs-on: ubuntu-24.04`) y su
  `actions/checkout@v4` está en la línea 17; ahí va el `setup-node` de la Tarea 2 (sobre la versión ya fusionada).
- `hefesto/develop:compose.yaml:54`: `pretix/standalone:2026.8.0` (versión fijada que manda en la doc consultada).
- r6 nunca se selló (le faltaba la crítica de Codex); r7 es r6 más: Paso 1.0 (poner la rama al día con develop), el rango
  de la Tarea 4 corregido para no mirar commits de develop, y la crítica de Opus.
- Objeciones de la crítica r5 (`../n8n-pretix-r5/critica-otra-casa.md`) y cómo quedan resueltas (ya en r6, se conservan):
  1. [FONDO] `pedido-nuevo` como `nuevo` deduplicando por `code` → pasa a `clase: estado` (resumen periódico con conteo y
     total agregado; sin `code`). Ver `kit.json` de la Tarea 1.
  2. [FONDO] pretix admite Basic Auth en la URL del webhook → r7 lo evaluó y fija **sondeo**: el payload del webhook
     trae el `code` del pedido (dato que no debe entrar a n8n). El README lo explica. No hay workflow webhook.
  3. [FONDO] el `code` identifica una compra → no viaja en el correo (solo conteo y total agregado).
  4. [FORMA] `Split Out` de `results` → se exige explícito abajo, en la Tarea 2.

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
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `pretix-api` y sin auth en la query, y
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
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí: r6 — **ZONA SENSIBLE (cobros)**: `pedido-nuevo` pasa a `clase: estado`: el `code` no es id numérico y además identifica una compra. Resumen periódico con el conteo de pedidos y el total agregado del evento en la ventana, sin códigos ni datos del asistente. r7: sondeo fijo (el webhook trae `code`); el README lo explica.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son workflows declarativos de n8n (JSON) más un test de contrato; no hay código de aplicación.

## Reglas del carril

- **Constructor (r7):** TDD con `verificar.sh n8n-pretix-r7 <N> --rojo` primero donde el plan lo pide; un commit
  `--only` por tarea con el mensaje dado; sin Docker, sin push, sin `--no-verify`, sin `*_OMITIR`, sin subir `CARGA_MAX`,
  sin `git reset --hard`; `verificacion.txt` solo lo escribe `verificar.sh`. **Si un test es contradictorio o imposible
  con la API real, parar y reportar** (escribir `bloqueo.md`), no ajustar el test.
- Mensajes de commit: Tarea 1 `n8n: contrato del kit (kit.json y test) para los workflows de pretix`; Tarea 2
  `n8n: workflows de pedidos y check-in, README y paso de CI`; Tarea 3 `n8n: README completo de los workflows de pretix`.

- Todo vive en `n8n/`: `kit.json`, `README.md`, `workflows/*.json`, `test/workflows.test.mjs`.
- Workflows **deterministas**: solo los tipos de nodo de la lista blanca del test (disparadores, Set, HTTP Request,
  Split Out, Filter, IF, Switch, Remove Duplicates, Aggregate, Limit, Sort, Merge, Date & Time, Send Email, Wait,
  Respond to Webhook, No Op). Nada de Code, shell, archivos, bases de datos, planillas ni IA. `Config` (Set) va justo
  después del disparador y solo tiene literales; `fromEmail` es `REEMPLAZAR@example.cl` o `Config.remitente`.
- `active: false`, `settings.saveDataSuccessExecution: "none"`, `settings.saveDataErrorExecution: "none"`, `settings.saveExecutionProgress: false` (r7 ronda 5: con
  `EXECUTIONS_DATA_SAVE_ON_PROGRESS=true` en la instancia, la respuesta quedaría persistida a mitad de ejecución)
  (minimización por defecto: una ejecución fallida guardaría la respuesta de la API; el `errorWorkflow` del cliente
  igual recibe el mensaje y el nodo que falló, según docs.n8n.io «Error Trigger»), `settings.saveManualExecutions: false` y
  `settings.executionOrder: "v1"` y (r7) `settings.timezone: "America/Santiago"` en todos (el cron no depende de la zona de la instancia del cliente). Secretos del nodo `Config` (si hubiera): valor `REEMPLAZAR`.
- Credenciales **solo por nombre** (`{"name": "..."}`, sin `id`), de la lista de `kit.json`. `HTTP Request` siempre
  con `authentication` genérica o predefinida y su credencial; nunca un token en cabeceras o query a mano. Ningún
  nodo con `continueOnFail`, `onError` distinto de `stopWorkflow` ni `neverError` (el test lo exige). Ningún secreto, token,
  correo real ni host literal: las URL base y destinatarios van en el nodo Set `Config` como `https://REEMPLAZAR…` y
  `REEMPLAZAR@example.cl`.
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `pretix-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `pretix-webhook` (el test lo exige);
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
     periódico** (p. ej. diario; la hora va en el `Schedule Trigger`, que corre antes que `Config`, y el README la documenta; en `Config` solo van umbrales de filtro) que lista los ítems que cumplen la condición en ese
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `pretix-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

**Paso 1.0 (antes de todo, r7): rama al día con develop.** `git -C ~/ai-worktrees/n8n-pretix fetch hefesto` y
`git -C ~/ai-worktrees/n8n-pretix merge --no-ff --no-edit hefesto/develop` (único commit permitido sin `--only`; si hay
conflicto, **parar y reportar** sin resolver a ciegas: la rama solo agrega `.superpowers/`, no debería haberlo). Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 1 'git merge-base --is-ancestor hefesto/develop HEAD'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 1 'bash -c "sed -n 16,21p .github/workflows/ci.yml | grep -q fetch-depth"'
```
Si la segunda sale ≠ 0 (el `with:`/`fetch-depth: 0` del checkout no está donde el test de CI lo espera), **parar** y
escribir `bloqueo.md` con `sed -n 1,30p .github/workflows/ci.yml`.

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-eventos-pretix-supabase",
  "app": "pretix 2026.8.0 + Postgres (Supabase) + Redis 7.4",
  "credenciales": [
    "pretix-api",
    "pretix-smtp"
  ],
  "workflows": [
    {
      "archivo": "pedido-nuevo.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron cada 10 min -> resumen periódico con conteo de pedidos nuevos y total agregado del evento, sin códigos ni datos del asistente"
    },
    {
      "archivo": "resumen-checkin.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario 22:00 -> correo con checkin_count/position_count por lista"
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
    assert.equal(w.settings?.saveExecutionProgress, false, 'saveExecutionProgress: false (no persistir la respuesta a mitad de ejecución)');
    for (const n of w.nodes) {
      assert.ok(Array.isArray(n.position) && n.position.length === 2 && n.position.every(Number.isFinite), `${n.name}: position [x, y]`);
      if (n.type === 'n8n-nodes-base.set') assert.ok((n.parameters?.assignments?.assignments ?? []).every((a) => typeof a.id === 'string' && a.id), `${n.name}: cada assignment con id`);
    }
    assert.equal(w.settings?.timezone, 'America/Santiago', 'settings.timezone fijo: el cron no depende de la zona de la instancia');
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
      // pretix: Authorization: Token <token> → cabecera genérica con la credencial (no Bearer, que es OAuth).
      assert.equal(n.parameters?.authentication, 'genericCredentialType', `${n.name}: authentication genericCredentialType`);
      assert.equal(n.parameters?.genericAuthType, 'httpHeaderAuth', `${n.name}: genericAuthType httpHeaderAuth`);
      assert.equal(n.credentials?.httpHeaderAuth?.name, 'pretix-api', `${n.name}: credentials.httpHeaderAuth = pretix-api`);
      const pag = n.parameters?.options?.pagination;
      if (pag) {
        // La credencial nunca sigue una URL «next» que arma pretix (SITE_URL/proxy): se pagina por parámetro.
        assert.doesNotMatch(JSON.stringify(pag), /responseContainsNextURL|nextURL/, `${n.name}: paginar con «Update a parameter in each request», nunca por la URL next`);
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

  test(`${archivo}: un correo por ejecución (Aggregate o Limit justo antes de cada emailSend)`, () => {
    const w = leer(archivo);
    const tipo = (nombre) => w.nodes.find((x) => x.name === nombre)?.type;
    for (const n of w.nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
      const previos = Object.keys(w.connections).filter((o) => (w.connections[o].main ?? []).flat().some((c) => c?.node === n.name));
      assert.ok(previos.length > 0, `${n.name}: correo sin entrada`);
      for (const o of previos) assert.ok(['n8n-nodes-base.aggregate', 'n8n-nodes-base.limit'].includes(tipo(o)), `${n.name}: recibe de «${o}»; justo antes de un correo va Aggregate o Limit`);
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
  assert.match(readme, /https:\/\/docs\.pretix\.eu\//, 'README sin URL de la doc oficial de pretix (docs.pretix.eu)');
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
      const fila = filas.find((l) => l.includes(ruta) && /https:\/\/docs\.pretix\.eu\/[^\s|]*api[^\s|]*/.test(l));
      assert.ok(fila, `README sin fila de endpoint con URL oficial para ${ruta} (${f}: ${n.name})`);
    }
  }
});

test('pedido-nuevo: ningún nodo lee códigos ni datos del comprador (zona cobros)', () => {
  if (!archivos.includes('pedido-nuevo.json')) return; // descartado según «Descartados»
  // Cualquier acceso a esos campos del ítem, en cualquier nodo (un Set que copie code a id también cae).
  const ACCESO = /(\$json|\.json)\s*(\.\s*|\[\s*\\?['"])(code|codigo|email|invoice_address|positions|attendee_name|secret|name)\b/i;
  for (const n of leer('pedido-nuevo.json').nodes) {
    const { toEmail, fromEmail, ...resto } = n.parameters ?? {};
    assert.doesNotMatch(JSON.stringify(resto), ACCESO, `${n.name}: lee un código o un dato del comprador`);
    if (['n8n-nodes-base.emailSend', 'n8n-nodes-base.aggregate'].includes(n.type)) {
      assert.doesNotMatch(JSON.stringify(resto), /\b(code|codigo|email|invoice_address|positions|attendee_name|secret)\b/i, `${n.name}: lee un código o un dato del comprador`);
    }
  }
});

test('pedido-nuevo: la respuesta de Pedidos solo se usa para contar páginas y la consulta pide solo status, total y datetime', () => {
  if (!archivos.includes('pedido-nuevo.json')) return; // descartado según «Descartados»
  const w = leer('pedido-nuevo.json');
  for (const n of w.nodes) {
    const { toEmail, fromEmail, ...resto } = n.parameters ?? {};
    const txt = JSON.stringify(resto);
    // Ningún nodo copia la respuesta cruda: de $('Pedidos') solo se permite .all().length.
    assert.doesNotMatch(txt, /\$\(\\?['"]Pedidos\\?['"]\)\.(?!all\(\)\.length\b)/, `${n.name}: lee $('Pedidos') más allá de .all().length`);
    if (n.name === 'Resumen' || n.type === 'n8n-nodes-base.emailSend') assert.doesNotMatch(txt, /\bresults\b/, `${n.name}: no lee results`);
  }
  const pedidos = w.nodes.find((n) => n.name === 'Pedidos' && n.type === 'n8n-nodes-base.httpRequest');
  assert.ok(pedidos, 'falta el HTTP Request «Pedidos»');
  // include es lista blanca de campos de pretix (docs.pretix.eu, orders: «include … can be passed multiple times»).
  assert.match(String(pedidos.parameters?.url ?? ''), /\/orders\/\?include=status&include=total&include=datetime$/, 'Pedidos: la URL termina en /orders/?include=status&include=total&include=datetime');
  assert.doesNotMatch(JSON.stringify(pedidos.parameters?.queryParameters ?? {}), /"(include|exclude)"/, 'Pedidos: include va literal en la URL, no repetido en queryParameters');
});

test('pedido-nuevo: filtro de cobros (ventana, testmode, estados y total solo de pagados)', () => {
  if (!archivos.includes('pedido-nuevo.json')) return; // descartado según «Descartados»
  const w = leer('pedido-nuevo.json');
  const nodo = (nombre) => w.nodes.find((n) => n.name === nombre);
  const qp = nodo('Pedidos')?.parameters?.queryParameters?.parameters ?? [];
  assert.equal(qp.length, 4, 'filtro de cobros: Pedidos lleva exactamente cuatro parámetros de query');
  assert.deepEqual(Object.fromEntries(qp.map((x) => [x.name, String(x.value)])), {
    created_since: "={{ $('Ventana').first().json.desde }}",
    created_before: "={{ $('Ventana').first().json.hasta }}",
    testmode: 'false',
    ordering: '-datetime',
  }, 'filtro de cobros: query exacta de Pedidos (ventana y testmode=false)');
  const asig = (nombre) => (nodo(nombre)?.parameters?.assignments?.assignments ?? []).map((a) => [a.name, String(a.value), a.type]);
  assert.deepEqual(nodo('Cada 10 min')?.parameters?.rule, { interval: [{ field: 'cronExpression', expression: '0 */10 * * * *' }] }, 'filtro de cobros: disparador cada 10 min alineado');
  assert.deepEqual(asig('Ventana'), [
    ['desde', "={{ $now.startOf('hour').plus({ minutes: Math.floor($now.minute / 10) * 10 - 10 }).toISO() }}", 'string'],
    ['hasta', "={{ $now.startOf('hour').plus({ minutes: Math.floor($now.minute / 10) * 10 }).toISO() }}", 'string'],
  ], 'filtro de cobros: Ventana alineada exacta');
  assert.deepEqual((nodo('En ventana y vigentes')?.parameters?.conditions?.conditions ?? []).map((c) => c.leftValue), [
    "={{ DateTime.fromISO($json.datetime) < DateTime.fromISO($('Ventana').first().json.hasta) }}",
    "={{ ['n','p'].includes($json.status) }}",
  ], 'filtro de cobros: condiciones exactas del Filter (ventana y estados n, p)');
  assert.equal(nodo('Juntar')?.parameters?.options?.keepMissing, true, 'filtro de cobros: Juntar con keepMissing');
  assert.deepEqual(asig('Resumen'), [
    ['count', '={{ $json.status.length }}', 'number'],
    ['pagados_count', "={{ $json.status.filter(s => s === 'p').length }}", 'number'],
    ['total', "={{ $json.total.reduce((a, t, i) => $json.status[i] === 'p' ? a + Math.round(Number(t) * 100) : a, 0) }}", 'number'],
    ['paginas_count', "={{ $('Pedidos').all().length }}", 'number'],
  ], 'filtro de cobros: Resumen exacto (total en centavos solo de pagados)');
  assert.equal(nodo('Resumen')?.parameters?.includeOtherFields, false, 'filtro de cobros: Resumen sin otros campos');
});

test('resumen-checkin: Con conteos filtra antes de juntar (nunca null/null en el correo)', () => {
  if (!archivos.includes('resumen-checkin.json')) return; // descartado según «Descartados»
  const w = leer('resumen-checkin.json');
  const sig = (o) => (w.connections[o]?.main?.[0] ?? []).map((c) => c.node);
  assert.deepEqual(sig('Separar listas'), ['Con conteos'], 'Separar listas → Con conteos');
  assert.deepEqual(sig('Con conteos'), ['Juntar'], 'Con conteos → Juntar');
  const c = w.nodes.find((n) => n.name === 'Con conteos');
  assert.equal(c?.type, 'n8n-nodes-base.filter', 'Con conteos es un Filter');
  assert.deepEqual((c?.parameters?.conditions?.conditions ?? []).map((x) => x.leftValue),
    ["={{ typeof $json.checkin_count === 'number' && typeof $json.position_count === 'number' }}"], 'Con conteos: condición exacta');
});

test('cada HTTP Request pagina completo con tope fijo de 50 páginas', () => {
  for (const f of archivos) {
    for (const n of leer(f).nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      const pag = n.parameters?.options?.pagination?.pagination;
      assert.ok(pag, `${f}: ${n.name} sin paginación (leería solo la página 1)`);
      assert.equal(pag.paginationMode, 'updateAParameterInEachRequest', `${f}: ${n.name} paginationMode`);
      assert.deepEqual(pag.parameters?.parameters, [{ type: 'qs', name: 'page', value: '={{ $pageCount + 1 }}' }], `${f}: ${n.name} parámetro page`);
      assert.equal(pag.paginationCompleteWhen, 'other', `${f}: ${n.name} paginationCompleteWhen`);
      assert.equal(pag.completeExpression, '={{ $response.body.next === null }}', `${f}: ${n.name} completeExpression`);
      assert.equal(pag.limitPagesFetched, true, `${f}: ${n.name} limitPagesFetched`);
      assert.equal(Number(pag.maxRequests), 50, `${f}: ${n.name} maxRequests 50 (el «al menos» compara contra 50)`);
    }
  }
});

test('expresiones sin saltos de línea reales dentro de {{ }}', () => {
  for (const f of archivos) {
    for (const n of leer(f).nodes) {
      const visitar = (v) => {
        if (typeof v === 'string') assert.doesNotMatch(v, /\{\{[^}]*\n[^}]*\}\}/, `${f}: ${n.name}: salto de línea real dentro de {{ }}`);
        else if (v && typeof v === 'object') Object.values(v).forEach(visitar);
      };
      visitar(n.parameters);
    }
  }
});

// typeVersion fijadas en n8n-nodes-base@1.64.0 (versión mínima del README: n8n >= 1.64).
const VERSIONES = { scheduleTrigger: 1.2, set: 3.4, httpRequest: 4.2, splitOut: 1, filter: 2.2, aggregate: 1, if: 2.2, limit: 1, emailSend: 2.1 };
test('typeVersion fijadas y versión mínima de n8n en el README', () => {
  for (const f of archivos) {
    for (const n of leer(f).nodes.filter((x) => x.type !== 'n8n-nodes-base.stickyNote')) {
      const corto = n.type.replace(/^n8n-nodes-base\./, '');
      assert.ok(corto in VERSIONES, `${f}: ${n.name} usa ${n.type}, sin typeVersion fijada en el plan`);
      assert.equal(n.typeVersion, VERSIONES[corto], `${f}: ${n.name} typeVersion ${n.typeVersion}, se fijó ${VERSIONES[corto]}`);
    }
  }
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /n8n >= 1\.64\b/, 'README: n8n >= 1.64');
  assert.match(readme, /n8n-nodes-base@1\.64\.0\b/, 'README: n8n-nodes-base@1.64.0');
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
  // El with del checkout (ci.yml:18-19) queda intacto: setup-node no se inserta dentro de él.
  assert.match(l[checkout + 1] ?? '', /^\s+with:\s*$/, 'el checkout conserva su bloque with');
  assert.match(l[checkout + 2] ?? '', /^\s+fetch-depth:\s*0\s*$/, 'el checkout conserva fetch-depth: 0');
  assert.ok(version > setup + 1 && version <= setup + 3, "node-version: '22' dentro del with de setup-node");
  for (let k = setup + 2; k <= version; k++) assert.ok(sangria(l[k]) > sangria(l[setup + 1]), "node-version: '22' dentro del with de setup-node");
  assert.ok(corre > version, 'el test corre después de setup-node');
  // Mismo job: los tres pasos tienen la misma sangría de «- » y ninguna línea entre ellos sale de esa lista de steps.
  // La sangría del ítem «- » que contiene la línea (el checkout puede ir como «- name: …» + «uses: …», ci.yml:16-17).
  const item = (k) => { while (k >= 0 && !/^\s*-\s/.test(l[k])) k--; return k >= 0 ? sangria(l[k]) : -1; };
  const paso = item(checkout);
  assert.ok(paso >= 0, 'checkout dentro de una lista de steps');
  for (const k of [setup, corre]) assert.equal(item(k), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
```

Crear también `n8n/workflows/.gitkeep` (vacío): así el rojo cae en una aserción (`kit.json` lista dos workflows y la
carpeta no tiene ninguno), no en un ENOENT de `readdirSync`. Commit de la Tarea 1: `kit.json`, el test y el `.gitkeep`.

Verificación (rojo: el módulo carga, sin ENOENT de `readdirSync` ni de `kit.json`; falla `kit.json describe el kit…`
por la aserción, falla el test de CI porque `ci.yml` aún no corre `node --test` (`conTest.length` es 0) y fallan los de
README por ENOENT de `README.md`, lo que se espera):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

## Tarea 2 — Workflows y CI

- **Para este kit mandan solo la cadena exacta de abajo y el test.** Las reglas de la plantilla sobre webhook, `salud`,
  `Remove Duplicates`, `Wait` y tipos de autenticación a elegir **no aplican**: no se crean esos nodos (el test de
  `typeVersion` fallaría con cualquier tipo fuera de la cadena).
- Cada nodo lleva `id` (string único) y `position: [x, y]` (x creciente de 220 en 220, y = 0); cada assignment de un
  `set` lleva un `id` string único (el test lo exige).
- **Versión fijada: `n8n-nodes-base@1.64.0`** (README: `n8n >= 1.64` y `n8n-nodes-base@1.64.0`; comprobado por el arquitecto:
  `npm view n8n@1.64.0 dependencies` declara `"n8n-nodes-base": "1.64.0"`, y el README lo cita así). `typeVersion` exactas,
  comprobadas por el arquitecto en ese paquete (`defaultVersion`/`version` de cada nodo) y exigidas por el test:
  `scheduleTrigger` 1.2, `set` 3.4, `httpRequest` 4.2, `splitOut` 1, `filter` 2.2, `aggregate` 1, `if` 2.2, `limit` 1,
  `emailSend` 2.1. No elijas otras.
- **Parámetros de pretix confirmados** por el arquitecto en https://docs.pretix.eu/dev/api/resources/orders.html (lista de
  pedidos del evento): `created_since` (inclusive), `created_before` (exclusive), `testmode`, `ordering` (`datetime`),
  `page`, e `include` («Include only the given field in the output … Can be passed multiple times»). Se usa `include`
  (lista blanca: solo `status`, `total`, `datetime`), que es más estricto que `exclude`. Va **literal en la URL**
  (`?include=status&include=total&include=datetime`): en `httpRequest` 4.2 dos parámetros de query con el mismo nombre se
  pisan (`GenericFunctions.updadeQueryParameterConfig`, el arreglo solo existe desde 4.3), así que no se repiten en
  `queryParameters`. Check-in: https://docs.pretix.eu/dev/api/resources/checkinlists.html — la lista ya trae `checkin_count`
  y `position_count` por lista, sin parámetro extra (la doc actual no documenta `with_status`); **no** se usa `/status/`.
  El README cita esa URL. Si la doc de 2026.8 consultada por el constructor exigiera un parámetro para traerlos, **parar**
  con `bloqueo.md` (no inventarlo); si no existen, aplicar «Descartados» a `resumen-checkin`.
- `n8n/workflows/pedido-nuevo.json` (aviso, `clase: estado`, **sondeo**; el webhook trae `code` y no se usa). Cadena exacta
  (nombres de nodo literales):
  1. `Cada 10 min` (`scheduleTrigger` 1.2): `{"rule": {"interval": [{"field": "cronExpression", "expression": "0 */10 * * * *"}]}}`
     (ejecuciones en :00, :10, …).
  2. `Config` (`set` 3.4, solo literales, `type: "string"`): `url_base` = `https://REEMPLAZAR`, `panel_url` =
     `https://REEMPLAZAR/control/`, `organizador` = `REEMPLAZAR`, `evento` = `REEMPLAZAR`, `aviso_para` = `REEMPLAZAR@example.cl`,
     `remitente` = `REEMPLAZAR@example.cl`.
  3. `Ventana` (`set` 3.4, `type: "string"`):
     `desde` = `={{ $now.startOf('hour').plus({ minutes: Math.floor($now.minute / 10) * 10 - 10 }).toISO() }}`,
     `hasta` = `={{ $now.startOf('hour').plus({ minutes: Math.floor($now.minute / 10) * 10 }).toISO() }}`
     (ventanas alineadas y sin solape; una ejecución perdida, p. ej. con n8n caído, pierde su ventana: entrega como máximo
     una vez, y el README lo dice).
  4. `Pedidos` (`httpRequest` 4.2, GET): `url` =
     `={{ $('Config').first().json.url_base }}/api/v1/organizers/{{ $('Config').first().json.organizador }}/events/{{ $('Config').first().json.evento }}/orders/?include=status&include=total&include=datetime`;
     `sendQuery: true`, `queryParameters.parameters` = `created_since` = `={{ $('Ventana').first().json.desde }}`,
     `created_before` = `={{ $('Ventana').first().json.hasta }}`, `testmode` = `false`, `ordering` = `-datetime`
     (nada más; ni `include` ni `exclude` aquí). Autenticación y paginación: ver abajo.
  5. `Separar pedidos` (`splitOut` 1): `fieldToSplitOut` = `results`.
  6. `En ventana y vigentes` (`filter` 2.2): `conditions.combinator` = `and`, `conditions.options` =
     `{"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2}` (el `version: 2` lo escribe n8n en
     `filter`/`if` 2.2: `FilterV2.node.js:36` en 1.64.0), y dos condiciones con `id` `"ventana"` y `"estados"`,
     `operator` = `{"type": "boolean", "operation": "true", "singleValue": true}` y `rightValue` = `""`:
     `leftValue` = `={{ DateTime.fromISO($json.datetime) < DateTime.fromISO($('Ventana').first().json.hasta) }}` y
     `leftValue` = `={{ ['n','p'].includes($json.status) }}` (pendientes y pagados; fuera cancelados `c` y vencidos `e`).
  7. `Juntar` (`aggregate` 1): `aggregate` = `aggregateIndividualFields`, `fieldsToAggregate.fieldToAggregate` =
     `[{"fieldToAggregate": "status"}, {"fieldToAggregate": "total"}]`, `options` = `{"keepMissing": true}` (sin ella se
     descartan nulos y los dos arreglos se desalinean). Sale un ítem con `status: [...]` y `total: [...]` alineados.
  8. `Resumen` (`set` 3.4, solo estos campos, `type: "number"`):
     `count` = `={{ $json.status.length }}`,
     `pagados_count` = `={{ $json.status.filter(s => s === 'p').length }}`,
     `total` = `={{ $json.total.reduce((a, t, i) => $json.status[i] === 'p' ? a + Math.round(Number(t) * 100) : a, 0) }}`
     (centavos enteros: nunca se suman decimales),
     `paginas_count` = `={{ $('Pedidos').all().length }}` (con `maxRequests: 50`). Opción «Include Other Input Fields»
     apagada (`includeOtherFields: false`): el ítem sale solo con esos cuatro campos.
  9. `Hay pedidos` (`if` 2.2): `conditions.options` igual que el Filter (con `"version": 2`), `combinator` `and`, una
     condición `id` `"hay"`, `operator` = `{"type": "number", "operation": "gt"}`, `leftValue` = `={{ $json.count }}`,
     `rightValue` = `0` (**número JSON**, no `"0"`)
     (sin pedidos no hay correo; la salida `false` no se conecta).
  10. `Uno` (`limit` 1): `maxItems` = 1.
  11. `Enviar resumen` (`emailSend` 2.1, credencial `{"smtp": {"name": "pretix-smtp"}}`, `emailFormat` = `text`):
      `fromEmail` = `={{ $('Config').first().json.remitente }}`, `toEmail` = `={{ $('Config').first().json.aviso_para }}`,
      `subject` = `=pretix: {{ $json.paginas_count >= 50 ? 'al menos ' : '' }}{{ $json.count }} pedidos nuevos`,
      `text` = `=Pedidos nuevos en la ventana (pendientes y pagados): {{ $json.paginas_count >= 50 ? 'al menos ' : '' }}{{ $json.count }}\nPagados: {{ $json.pagados_count }}\nTotal de pedidos creados en la ventana que ya están pagados: {{ ($json.total / 100).toFixed(2) }}\nPanel: {{ $('Config').first().json.panel_url }}`,
      `options` = `{"appendAttribution": false}` (existe en `emailSend` 2.1: `send.operation.js:128,254` en 1.64.0).
      Cada `\n` de los `text` es un salto de línea **fuera** de `{{ }}` (en el JSON, `\n`); dentro de `{{ }}` no va ninguno
      (el test lo exige).
  El correo nunca lleva `code`, `email`, `invoice_address`, `positions` ni nombres.
- `n8n/workflows/resumen-checkin.json` (aviso, `clase: estado`). Cadena exacta:
  1. `Cada día 22:00` (`scheduleTrigger` 1.2): `{"rule": {"interval": [{"field": "cronExpression", "expression": "0 0 22 * * *"}]}}`.
  2. `Config` (`set` 3.4, solo literales, `type: "string"`): los mismos seis campos y valores que en `pedido-nuevo`
     (`url_base`, `panel_url`, `organizador`, `evento`, `aviso_para`, `remitente`).
  3. `Listas` (`httpRequest` 4.2, GET): `url` =
     `={{ $('Config').first().json.url_base }}/api/v1/organizers/{{ $('Config').first().json.organizador }}/events/{{ $('Config').first().json.evento }}/checkinlists/`;
     sin query propia. Autenticación y paginación: ver abajo.
  4. `Separar listas` (`splitOut` 1): `fieldToSplitOut` = `results`.
  4b. `Con conteos` (`filter` 2.2, mismas `conditions.options` con `"version": 2`, `combinator` `and`): una condición `id`
     `"conteos"`, `operator` boolean `true` (`singleValue: true`), `rightValue` `""`, `leftValue` =
     `={{ typeof $json.checkin_count === 'number' && typeof $json.position_count === 'number' }}` (si 2026.8 no trajera
     los conteos, no sale un `null/null`: no hay correo y el README lo explica).
  5. `Juntar` (`aggregate` 1, después de `Con conteos`): `aggregateIndividualFields` con
     `[{"fieldToAggregate": "id"}, {"fieldToAggregate": "checkin_count"}, {"fieldToAggregate": "position_count"}]` y
     `options` = `{"keepMissing": true}`.
  6. `Enviar resumen` (`emailSend` 2.1, `pretix-smtp`, `emailFormat` = `text`): `fromEmail`/`toEmail` como en `pedido-nuevo`,
     `subject` = `=pretix: check-in acumulado por lista`,
     `text` = `=Check-in acumulado por lista (id: ingresos/entradas): {{ $json.id.map((id, i) => id + ': ' + $json.checkin_count[i] + '/' + $json.position_count[i]).join('; ') }}\nPanel: {{ $('Config').first().json.panel_url }}`,
     `options` = `{"appendAttribution": false}`. (Sin el nombre de la lista; `join('; ')` evita saltos dentro de `{{ }}`.)
- **Autenticación (los dos):** `authentication: genericCredentialType`, `genericAuthType: httpHeaderAuth`,
  `credentials: {"httpHeaderAuth": {"name": "pretix-api"}}` (la Tarea 3 documenta en el README cómo crearla: Name
  `Authorization`, Value `Token REEMPLAZAR`, token de equipo con solo lectura de pedidos y check-in).
- **Paginación (los dos), literal** en `options.pagination` del `httpRequest` 4.2:
  `{"pagination": {"paginationMode": "updateAParameterInEachRequest", "parameters": {"parameters": [{"type": "qs", "name": "page", "value": "={{ $pageCount + 1 }}"}]}, "paginationCompleteWhen": "other", "completeExpression": "={{ $response.body.next === null }}", "limitPagesFetched": true, "maxRequests": 50}}`
  (`maxRequests` es **50** exacto: el «al menos» compara contra 50; el test lo exige). Nunca «Response contains next URL»
  (la URL `next` la arma pretix con `SITE_URL`/proxy y el token viajaría a ese host).
- **Mutaciones obligatorias (rojo de la zona sensible):** con `n8n/test/mutar.sh` (abajo), las seis verificaciones `--rojo` de esta tarea.
- **`typeVersion` reproducibles:** la última verificación de la Tarea 2 descarga `n8n-nodes-base@1.64.0` a un temporal y
  comprueba cada versión fijada (patrones medidos por el arquitecto en ese paquete). Si sale ≠ 0 (o no hay red), `bloqueo.md`.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `pretix-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); cómo asignar el `errorWorkflow` del cliente lo documenta la Tarea 3 (no esta).

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` fijada arriba) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial `https://docs.pretix.eu/dev/api/resources/…` y si pagina; `/orders` y
`/checkinlists`), `n8n >= 1.64` con su evidencia `n8n-nodes-base@1.64.0`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README: en esta tarea el README **no** lleva todavía
`errorWorkflow`, `Token REEMPLAZAR` ni «Save failed production executions» (son el rojo de la Tarea 3).

CI (`.github/workflows/ci.yml`, ya fusionado con develop): en el job `validacion`, **después de `ci.yml:19`** (el
`fetch-depth: 0` que cierra el `with:` del checkout) y **antes de `- uses: actions/setup-python@v5` (`ci.yml:21`)**, con
la sangría de 6 espacios del `- name:` de la línea 16, insertar `- uses: actions/setup-node@v4` con su `with:` y
`node-version: '22'`, y luego `- run: node --test n8n/test/workflows.test.mjs`. No toques otros pasos. El test lo
comprueba (orden, versión y que no esté comentado).


Crear `n8n/test/mutar.sh` (literal; ejecutable; nunca toca el working tree):

```bash
#!/usr/bin/env bash
# Mutaciones de la zona sensible (cobros): copia n8n/ y .github/ a un temporal, aplica UNA mutación a
# pedido-nuevo.json, corre el test en la copia y sale con su código solo si falló por el motivo esperado del caso.
# Si la mutación no se pudo aplicar o el test no falló por esa razón, sale 0 (la mutación «sobrevivió»).
set -u
caso="${1:?uso: mutar.sh subject-code|set-id-code|sin-created-since|sin-estados|ventana-movil|total-todos}"
case "$caso" in
  subject-code|set-id-code) espera='lee un código o un dato del comprador' ;;
  sin-created-since|sin-estados|ventana-movil|total-todos) espera='filtro de cobros' ;;
  *) echo "mutar.sh: caso desconocido $caso" >&2; exit 0 ;;
esac
raiz="$(cd "$(dirname "$0")/../.." && pwd)"
t="$(mktemp -d)"; trap 'rm -rf "$t"' EXIT
cp -r "$raiz/n8n" "$raiz/.github" "$t/"
node - "$t/n8n/workflows/pedido-nuevo.json" "$caso" <<'JS' || { echo "mutar.sh: no se pudo aplicar la mutación" >&2; exit 0; }
const fs = require('fs');
const [f, caso] = process.argv.slice(2);
const w = JSON.parse(fs.readFileSync(f, 'utf8'));
if (caso === 'subject-code') {
  w.nodes.find((x) => x.type === 'n8n-nodes-base.emailSend').parameters.subject = '={{ $json.code }}';
} else if (caso === 'set-id-code') {
  const agg = w.nodes.find((x) => x.type === 'n8n-nodes-base.aggregate');
  const previo = Object.keys(w.connections).find((o) => (w.connections[o].main ?? []).flat().some((c) => c?.node === agg.name));
  w.nodes.push({ name: 'Mutante', type: 'n8n-nodes-base.set', typeVersion: 3.4, position: [0, 0],
    parameters: { assignments: { assignments: [{ id: 'm', name: 'id', value: '={{ $json.code }}', type: 'string' }] } } });
  for (const rama of w.connections[previo].main) for (const c of rama ?? []) if (c.node === agg.name) c.node = 'Mutante';
  w.connections.Mutante = { main: [[{ node: agg.name, type: 'main', index: 0 }]] };
} else if (caso === 'sin-created-since') {
  const q = w.nodes.find((x) => x.name === 'Pedidos').parameters.queryParameters.parameters;
  q.splice(q.findIndex((x) => x.name === 'created_since'), 1);
} else if (caso === 'sin-estados') {
  const c = w.nodes.find((x) => x.name === 'En ventana y vigentes').parameters.conditions.conditions;
  c.splice(c.findIndex((x) => String(x.leftValue).includes("['n','p']")), 1);
} else if (caso === 'ventana-movil') {
  w.nodes.find((x) => x.name === 'Ventana').parameters.assignments.assignments.find((a) => a.name === 'desde').value = '={{ $now.minus({minutes:10}).toISO() }}';
} else if (caso === 'total-todos') {
  const a = w.nodes.find((x) => x.name === 'Resumen').parameters.assignments.assignments.find((y) => y.name === 'total');
  a.value = a.value.replace("$json.status[i] === 'p' ? a + Math.round(Number(t) * 100) : a", 'a + Math.round(Number(t) * 100)');
} else { process.exit(2); }
fs.writeFileSync(f, JSON.stringify(w, null, 2));
JS
node --test "$t/n8n/test/workflows.test.mjs" > "$t/salida.txt" 2>&1; rc=$?
cat "$t/salida.txt"
grep -q "$espera" "$t/salida.txt" || { echo "mutar.sh: el test no falló por «$espera»" >&2; exit 0; }
exit "$rc"
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 --rojo 'bash n8n/test/mutar.sh subject-code'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 --rojo 'bash n8n/test/mutar.sh set-id-code'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 --rojo 'bash n8n/test/mutar.sh sin-created-since'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 --rojo 'bash n8n/test/mutar.sh sin-estados'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 --rojo 'bash n8n/test/mutar.sh ventana-movil'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 --rojo 'bash n8n/test/mutar.sh total-todos'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 'bash -c "d=\$(mktemp -d) && npm pack --silent --pack-destination \"\$d\" n8n-nodes-base@1.64.0 >/dev/null && tar xzf \"\$d/n8n-nodes-base-1.64.0.tgz\" -C \"\$d\" && n=\"\$d/package/dist/nodes\" && grep -q \"version: \\[2, 2.1, 2.2\\]\" \"\$n/Filter/V2/FilterV2.node.js\" && grep -q \"version: \\[2, 2.1, 2.2\\]\" \"\$n/If/V2/IfV2.node.js\" && grep -q \"defaultVersion: 3.4\" \"\$n/Set/Set.node.js\" && grep -q \"defaultVersion: 4.2\" \"\$n/HttpRequest/HttpRequest.node.js\" && grep -q \"version: \\[1, 1.1, 1.2\\]\" \"\$n/Schedule/ScheduleTrigger.node.js\" && grep -q \"defaultVersion: 2.1\" \"\$n/EmailSend/EmailSend.node.js\" && for x in SplitOut/SplitOut Aggregate/Aggregate Limit/Limit; do grep -q \"version: 1,\" \"\$n/Transform/\$x.node.js\" || exit 1; done; r=\$?; rm -rf \"\$d\"; exit \$r"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

Antes del commit: `chmod +x n8n/test/mutar.sh` (y después `git add` de los nuevos).
Commit de la Tarea 2: `git -C ~/ai-worktrees/n8n-pretix -c core.fsmonitor=false commit --only -m "n8n: workflows de pedidos y check-in, README y paso de CI" -- n8n/workflows/pedido-nuevo.json n8n/workflows/resumen-checkin.json n8n/README.md n8n/test/mutar.sh .github/workflows/ci.yml` (antes `git add` de los nuevos).

## Tarea 3 — README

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

Además, el README dice: que «Total … ya pagados» cuenta solo los pedidos creados en la ventana que estaban pagados al
sondear (un pago posterior no aparece en ninguna ventana) y que el check-in es acumulado por lista, no del día; por qué
sondeo y no webhook (el payload trae `code`), la zona `America/Santiago` del cron, la
ventana con `created_since` y que la entrega es como máximo una vez, cómo asignar `errorWorkflow`, y cómo crear la
credencial `pretix-api` (`Authorization` / `Token REEMPLAZAR`). Las URL `docs.pretix.eu` son las que se consultaron de verdad.

Verificación (primero el rojo, antes de editar el README):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 3 --rojo 'bash -c "grep -q errorWorkflow n8n/README.md && grep -q Authorization n8n/README.md && grep -q \"Token REEMPLAZAR\" n8n/README.md && grep -q America/Santiago n8n/README.md && grep -q created_since n8n/README.md && grep -qi sondeo n8n/README.md && grep -q \"Save failed production executions\" n8n/README.md && grep -q docs.pretix.eu n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 3 'bash -c "grep -q errorWorkflow n8n/README.md && grep -q Authorization n8n/README.md && grep -q \"Token REEMPLAZAR\" n8n/README.md && grep -q America/Santiago n8n/README.md && grep -q created_since n8n/README.md && grep -qi sondeo n8n/README.md && grep -q \"Save failed production executions\" n8n/README.md && grep -q docs.pretix.eu n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
```

Commit de la Tarea 3: `git -C ~/ai-worktrees/n8n-pretix -c core.fsmonitor=false commit --only -m "n8n: README completo de los workflows de pretix" -- n8n/README.md`

## Tarea 4 — Cierre local

Todo en verde (exit 0). Un hallazgo ALTO de los escáneres se corrige en esta tarea; si cae fuera de `n8n/` o `.github/`, parar y reportar.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 final 'bash -c "! git log --no-merges hefesto/develop..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-pretix-r7 final 'universal-pattern-detector --with-semgrep .'
```

## Fuera de alcance

- La integración de cobro, pasarela de pago o facturación (tanda aparte, zona sensible); este kit solo **lee** pedidos y
  montos para un resumen. Tocar la app del kit, su compose o su documentación fuera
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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `pretix-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

Comprobación del arquitecto (10-dic): un kit armado exactamente con la cadena de la Tarea 2 pasa el test literal
(r4: 34 ok, 0 fallos); `mutar.sh subject-code`, `set-id-code`, `sin-created-since` y `sin-estados` salen 1; un salto
real dentro de `{{ }}` o `maxRequests` ≠ 50 hacen fallar el test; leer `$('Pedidos').first()`, quitar el `include` de la URL
o cambiar una `typeVersion` hacen fallar el test.

r7 ronda 4 (10-dic, Opus, 10 objeciones, todas incorporadas): `errorWorkflow` solo en la Tarea 3; `join('; ')` y test contra
saltos dentro de `{{ }}`; paginación literal con `maxRequests` 50 exigida por test; test «filtro de cobros» (query exacta,
Ventana, estados, total de pagados) y dos mutaciones nuevas; conteos de check-in citados (sin `with_status` en la doc
actual; si 2026.8 lo pide, bloqueo); `n8n@1.64.0` depende de `n8n-nodes-base` 1.64.0 (npm); `version: 2` y `rightValue`
numérico en Filter/IF; textos de correo exactos y `appendAttribution: false`; rojo de CI bien descrito, `hefesto/main`,
commit de la Tarea 3 y alcance de cobros aclarado.

r7 ronda 3 (10-dic, Opus, 12 objeciones; incorporadas por el arquitecto de la tanda de sellado): `pagados_count`; Token
REEMPLAZAR solo en la Tarea 3; expresiones exactas de `Ventana`, `Filter`, `Aggregate` (`keepMissing`) y `Resumen` en
centavos; `include` literal en la URL (parámetros confirmados en docs.pretix.eu; en `httpRequest` 4.2 los nombres
repetidos se pisan); `typeVersion` fijadas de `n8n-nodes-base@1.64.0` y exigidas por el test; URL de `docs.pretix.eu`
exigida; `resumen-checkin` con cadena exacta (la lista ya trae los conteos, sin `/status/`); verificación del `fetch-depth`
tras el Paso 1.0; test negativo de `$('Pedidos')` y `results`; `chmod +x` de `mutar.sh`.

r7 (10-dic, carril c15): por orden de César del 10-dic la crítica la hace Claude Opus vía `sellar`
(`ARQ_CRITICOS=opus`), sin `ARQ_CRITICA_PLAN=0`. Ronda 1 de Opus (12 objeciones, `critica-plan.md`): todas incorporadas — sangría del ítem de CI, Aggregate/Limit antes de cada correo, test que prohíbe `code` y datos del comprador en `pedido-nuevo`, ventana alineada con `created_since`/`testmode=false`/estados `n`,`p`/total en centavos/sin correo con 0, paginación por parámetro (nunca `next`), `httpHeaderAuth`, `checkin_count` «verificar» con alternativa, `settings.timezone`, hora en el disparador, cita corregida, `.gitkeep` para un rojo por aserción y `exclude=` de datos del comprador. Ronda 2 (12 objeciones): todas incorporadas — punto exacto de inserción en CI y aserción del `with` del checkout, test de acceso a `code`/datos en todos los nodos, `mutar.sh` literal que no toca el árbol (dos mutaciones), sondeo fijo, `Config` completo, `Filter` contra `$('Ventana')`, `paginas_count`, cron `0 */10 * * * *` y entrega como máximo una vez, rojo verificable de la Tarea 3, rutas del commit de la Tarea 2, rojo de la Tarea 1 bien descrito y fila `/status`.

## Zona sensible: sí (cobros). La construcción la confirma Claude Opus (orden del 10-dic); no basta la revisión de Copilot.

## Datos de cliente: no

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus de r7 (consultas.log 14:47, 14:51, 14:54; sellar-pretix4.log; sellar-pretix5.log). Las siete
objeciones de la 5.ª quedaron **aplicadas** arriba; ninguna queda abierta:
1. Test de cobros débil: ahora `deepEqual` exacto de disparador, `Ventana`, condiciones del Filter, `keepMissing` y
   `Resumen` (+ `includeOtherFields: false`), y dos mutaciones nuevas (`ventana-movil`, `total-todos`).
2. `position` e `id` de assignments: exigidos por el test y descritos en la Tarea 2.
3. `typeVersion` reproducibles: verificación con `npm pack n8n-nodes-base@1.64.0` y patrones medidos.
4. `null/null` en check-in: Filter `Con conteos` antes de `Juntar`, con test de orden y condición.
5. `saveExecutionProgress: false` en reglas y test.
6. Plantilla que no aplica: aclarado al inicio de la Tarea 2.
7. Constructor y confirmación: `implementador-tdd` (Sonnet) y confirmación de Claude Opus, según la orden del 10-dic.
Comprobación del arquitecto tras aplicarlas: el kit simulado con la cadena exacta pasa el test literal y las seis
mutaciones salen 1.

PLAN_LISTO
