# Plan — workflows n8n del kit hefesto-observabilidad-signoz (`n8n-signoz-r7`)

> 6-dic-2026 (r7: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet. Crítica y revisión: Claude (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`). Excepción a la cadena global
> `copilot,codex,…`: la fija el brief del carril c03 del coordinador (10-dic, `scratchpad/brief-carril.md`), que asigna crítica y
> revisión solo a Claude en este carril.
> Tanda A de n8n (avisos y sincronizaciones). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `3ddbe77`.

## Diagnóstico

- Kit: `hefesto-observabilidad-signoz`. App: SigNoz v0.146.0. API: REST /api/v1 (health); canal de alertas Webhook (formato Alertmanager; **admite Basic Auth, verificado**: el formulario del canal manda `username`/`password` como Basic Auth, `https://github.com/SigNoz/signoz/blob/v0.146.0/frontend/src/container/CreateAlertChannels/index.tsx#L155-L188`; el cuerpo lo arma `https://github.com/SigNoz/signoz/blob/v0.146.0/pkg/alertmanager/alertmanagernotify/webhook/webhook.go`). Evidencia (relevamiento 6-dic): compose.yaml:217; docs/02-INSTALACION-COOLIFY.md:69,114.
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

## Estado previo (r7) — manda sobre todo lo de abajo

El kit **ya está construido** en la rama (`74b36b5`, `0363e45`, `9577c15`; HEAD `9577c15`): existen `n8n/kit.json`,
`n8n/workflows/alerta.json`, `n8n/workflows/salud.json`, `n8n/README.md`, `n8n/test/workflows.test.mjs` y los pasos de
CI. r7 incorpora las 7 objeciones de la crítica de r6 (`../n8n-signoz-r6/critica-plan.md`):

1. **CI ya cumple:** `.github/workflows/ci.yml:16-25` tiene checkout → `actions/setup-node@v4` con `node-version: '22'`
   → `- run: node --test n8n/test/workflows.test.mjs`. **No se toca `.github/`** (la Tarea 4 lo comprueba con
   `git diff --quiet 9577c15 HEAD -- .github`).
2. **Rojo real de la Tarea 1:** el `n8n/kit.json` actual (`:10-19`) no trae `clase`, y `alerta.json:126-130` y
   `salud.json:300-304` no traen `settings.saveDataErrorExecution`. `n8n/kit.json` **se reemplaza entero por el
   literal** de la Tarea 1 (el actual no cumple); el test se reemplaza entero por el literal.
3. **Cadena de `alerta.json`** (hoy `Webhook SigNoz → Una por alerta → Config`, `alerta.json:90-123`): pasa a
   `Webhook SigNoz → Config (Set, includeOtherFields: true) → Una por alerta (Split Out body.alerts, sin incluir otros
   campos) → Normalizar → Severidad (Switch) → Sev … → Avisar alerta`. Así `Split Out` recibe `body` y descarta
   `headers` (que traen la `authorization` Basic).
4. **Severidad normalizada y correo con campos de la lista blanca**, especificado en la Tarea 2 y probado por un test
   nuevo literal. Evidencia de `fingerprint`: SigNoz v0.146.0 arma el cuerpo del canal Webhook con
   `pkg/alertmanager/alertmanagernotify/webhook/webhook.go` (`Message{*template.Data, Version "4", GroupKey,
   TruncatedAlerts}`), sobre `github.com/prometheus/alertmanager v0.31.1` (go.mod del tag), cuyo
   `template/template.go:338-345` declara en `Alert` los campos `status`, `startsAt` y `fingerprint`.
5. **README** corrige lo que contradice el plan (lista exacta en la Tarea 3) y el test exige que la fila de cada
   endpoint enlace a la versión fijada (`/v0.146.0/`) o a `signoz.io/docs`.
6. **Switch y versión mínima:** `n8n-nodes-base@1.64.0` publica `Switch` con `version: [3, 3.1, 3.2]`
   (`dist/nodes/Switch/V3/SwitchV3.node.js:71`, `defaultVersion: 3.2`) y `options.fallbackOutput: 'extra'`
   (`SwitchV3.node.js:29`). Se usa `typeVersion: 3.2`; `n8n >= 1.64` se mantiene y su evidencia suma Switch [3, 3.1, 3.2].
7. **Transporte y mínimo privilegio** de credenciales en el README (Tarea 3).
8. (arquitecto, r7) El test de CI de r6 tomaba la sangría de la línea `uses: actions/checkout@v4`, que en `ci.yml:16-17`
   va bajo `- name:` (8 espacios, no 6): fallaba con la CI correcta. El literal r7 toma la sangría de la línea `- …` que abre
   el paso. Probado (10-dic) sobre una copia: con el literal r7 y el `ci.yml` actual el test de CI pasa; con el kit
   actual fallan 7 pruebas (las esperadas del punto 2-5); con un `alerta.json` armado según la Tarea 2 pasan todas las
   de `alerta.json` salvo la tabla de nodos del README (Tarea 2/3).
9. (crítica r7 ronda 1) El test fija también el `Normalizar` exacto, `Sev *` literales, el JSON de las reglas del Switch,
   la cadena hasta `Severidad` y que `Split Out` no incluya otros campos; las URL de endpoints son literales verificadas
   y se corrigen en la Tarea 2; Basic Auth del canal verificado; commits de las Tareas 2 y 3 con rutas.
10. (crítica r7 ronda 2) Switch cableado en orden exacto, cada `Sev` con `includeOtherFields: true` y conectado al correo,
   `Config` con `includeOtherFields: true`, commit literal de la Tarea 1, greps del README sin falsos rojos y mensajes de
   commit sin nombres de herramientas.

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
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `signoz-api` y sin auth en la query, y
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
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí: r6: en `alerta`, la severidad se normaliza con un `Switch` a `critical|error|warning|info` (otro valor → «otra») y el correo lleva fingerprint/id, estado (`firing`/`resolved`) y esa severidad; nunca nombre de alerta, anotaciones ni etiquetas libres.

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `signoz-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `signoz-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `signoz-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. Los mensajes de commit **no nombran herramientas
  ni modelos** (Claude, Copilot, Codex, Gemini, MiniMax, Anthropic): la Tarea 4 los rechaza. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Reemplazar `n8n/kit.json` entero por este literal (el actual no trae `clase` y no cumple):

```json
{
  "kit": "hefesto-observabilidad-signoz",
  "app": "SigNoz v0.146.0",
  "credenciales": [
    "signoz-api",
    "signoz-smtp",
    "signoz-webhook"
  ],
  "workflows": [
    {
      "archivo": "alerta.json",
      "tipo": "aviso",
      "clase": "evento",
      "descripcion": "webhook con basicAuth que recibe el canal Webhook de SigNoz -> correo"
    },
    {
      "archivo": "salud.json",
      "tipo": "aviso",
      "clase": "salud",
      "descripcion": "cron cada 15 min -> correo"
    }
  ]
}
```

Reemplazar `n8n/test/workflows.test.mjs` entero por este literal:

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
      // Config deja pasar otros campos (headers con la Basic Auth, body): de Config solo se leen sus literales declarados.
      const cfgNombres = (leer(archivo).nodes.find((x) => x.name === 'Config')?.parameters?.assignments?.assignments ?? []).map((a) => a.name);
      for (const m of JSON.stringify(resto).matchAll(/\$\(\\?['"]Config\\?['"]\)\.(?:item|first\(\))\.json\.([A-Za-z_]\w*)(\s*[.[])?/g)) {
        assert.ok(cfgNombres.includes(m[1]) && !m[2], `${n.name}: lee Config.${m[1]}${m[2] ?? ''}, fuera de sus literales`);
      }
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
      assert.match(fila, /\/v0\.146\.0\/|signoz\.io\/docs/, `README: la URL de ${ruta} debe ser de la versión fijada (/v0.146.0/) o de signoz.io/docs`);
    }
  }
});

test('alerta.json: severidad normalizada por Switch y correo solo con alerta_id, estado, severidad, inicio_at', () => {
  const w = leer('alerta.json');
  const sw = w.nodes.filter((n) => n.type === 'n8n-nodes-base.switch');
  assert.equal(sw.length, 1, 'un Switch de severidad');
  const p = JSON.stringify(sw[0].parameters);
  for (const v of ['critical', 'error', 'warning', 'info']) assert.match(p, new RegExp(`"rightValue":"${v}"`));
  assert.equal(sw[0].parameters?.options?.fallbackOutput, 'extra');
  const reglas = sw[0].parameters?.rules?.values ?? [];
  assert.equal(reglas.length, 4, 'Switch con 4 reglas en rules.values');
  reglas.forEach((r, k) => {
    const c = r.conditions?.conditions ?? [];
    assert.equal(c.length, 1, `regla ${k}: una condición`);
    assert.equal(c[0].leftValue, '={{ $json.sev_origen }}', `regla ${k}: leftValue`);
    assert.equal(c[0].rightValue, ['critical', 'error', 'warning', 'info'][k], `regla ${k}: rightValue`);
    assert.deepEqual(c[0].operator, { type: 'string', operation: 'equals' }, `regla ${k}: operator`);
    assert.equal(r.conditions?.options?.typeValidation, 'loose', `regla ${k}: typeValidation loose`);
  });
  // Cadena exacta: Config recibe el cuerpo completo y Split Out descarta headers (authorization Basic).
  const sig = (x) => w.connections[x]?.main?.[0]?.[0]?.node;
  const cadena = ['Webhook SigNoz', 'Config', 'Una por alerta', 'Normalizar', 'Severidad'];
  for (let k = 0; k < cadena.length - 1; k++) assert.equal(sig(cadena[k]), cadena[k + 1], `${cadena[k]} → ${cadena[k + 1]}`);
  assert.equal(w.nodes.find((n) => n.name === 'Config')?.parameters?.includeOtherFields, true, 'Config deja pasar body hacia Split Out');
  const so = w.nodes.find((n) => n.name === 'Una por alerta');
  assert.equal(so?.type, 'n8n-nodes-base.splitOut');
  assert.equal(so.parameters?.fieldToSplitOut, 'body.alerts');
  for (const inc of [so.parameters?.include, so.parameters?.options?.include]) assert.ok([undefined, 'noOtherFields'].includes(inc), 'Split Out no incluye otros campos (headers)');
  // Ningún campo prohibido entra con un nombre permitido.
  const norm = w.nodes.find((n) => n.name === 'Normalizar');
  assert.equal(norm?.type, 'n8n-nodes-base.set');
  assert.equal(norm.parameters?.includeOtherFields, false, 'Normalizar sin otros campos');
  assert.deepEqual((norm.parameters?.assignments?.assignments ?? []).map((a) => [a.name, a.value]), [
    ['alerta_id', '={{ $json.fingerprint }}'], ['estado', '={{ $json.status }}'],
    ['inicio_at', '={{ $json.startsAt }}'], ['sev_origen', '={{ $json.labels.severity }}'],
  ]);
  const salidas = w.connections[sw[0].name]?.main ?? [];
  assert.equal(salidas.length, 5); assert.ok(salidas.every((r) => (r ?? []).length === 1));
  const sev = salidas.map((r) => w.nodes.find((n) => n.name === r[0].node));
  const lits = sev.map((n) => (n.parameters?.assignments?.assignments ?? []).find((a) => a.name === 'severidad')?.value);
  assert.deepEqual(lits, ['critical', 'error', 'warning', 'info', 'otra'], 'salida k del Switch → Sev de su severidad');
  for (const n of sev) {
    const as = n.parameters?.assignments?.assignments ?? [];
    assert.equal(as.length, 1, `${n.name}: una sola asignación (severidad)`);
    assert.doesNotMatch(String(as[0].value), /^=|\{\{/, `${n.name}: severidad literal`);
    assert.equal(n.parameters?.includeOtherFields, true, `${n.name}: conserva alerta_id/estado/inicio_at`);
    assert.equal(w.connections[n.name]?.main?.[0]?.[0]?.node, 'Avisar alerta', `${n.name} → Avisar alerta`);
  }
  assert.equal(sw[0].typeVersion, 3.2, 'Switch 3.2 (n8n >= 1.64)');
  assert.equal(sw[0].parameters?.mode ?? 'rules', 'rules', 'Switch en modo reglas');
  for (const nombre of ['Config', 'Normalizar', ...sev.map((n) => n.name)]) {
    assert.equal(w.nodes.find((n) => n.name === nombre)?.typeVersion, 3.4, `${nombre}: Set 3.4 (includeOtherFields)`);
  }
  assert.equal(so.typeVersion, 1, 'Split Out 1');
  const mail = w.nodes.find((n) => n.type === 'n8n-nodes-base.emailSend');
  assert.doesNotMatch(JSON.stringify(mail.parameters), /headers|authorization|body/i, 'el correo no lee cabeceras ni el cuerpo del webhook');
  const campos = [...JSON.stringify([mail.parameters.subject, mail.parameters.text]).matchAll(/\$json\.(\w+)/g)].map((m) => m[1]);
  for (const c of campos) assert.ok(['alerta_id', 'estado', 'severidad', 'inicio_at'].includes(c), `correo lee ${c}`);
  for (const c of ['alerta_id', 'estado', 'severidad', 'inicio_at']) assert.ok(campos.includes(c), `correo sin ${c}`);
  assert.match(String(mail.parameters.text ?? ''), /\{\{\s*\$\(['"]Config['"]\)\.first\(\)\.json\.panel_url\s*\}\}/, 'correo sin el enlace al panel');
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
  // El paso empieza en la línea «- …» que contiene al checkout (puede ser «- name:» con «uses:» debajo).
  let ini = checkout; while (ini > 0 && !/^\s*-\s/.test(l[ini])) ini--;
  const paso = sangria(l[ini]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
```

Verificación (rojo: `kit.json` sin `clase` —si el constructor ya lo reemplazó, igual fallan— y workflows sin `saveDataErrorExecution`, `Config` después de `Split Out`, correo que lee `labels`, sin Switch y README sin `EXECUTIONS_DATA_MAX_AGE=<n>`). Commit de la Tarea 1 solo con `n8n/kit.json` y `n8n/test/workflows.test.mjs`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 1 --rojo 'node --test n8n/test/workflows.test.mjs'
```

Commit de la Tarea 1, **después** de anexar el rojo con `verificar.sh … 1 --rojo`: `git -C /home/cesar/ai-worktrees/n8n-signoz -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- n8n/kit.json n8n/test/workflows.test.mjs`.

## Tarea 2 — Workflows (sin tocar CI)

- `n8n/workflows/alerta.json` (aviso), cadena **exacta** (nombres de nodo literales):
  1. `Webhook SigNoz` (`n8n-nodes-base.webhook` 2, `authentication: basicAuth`, credencial `signoz-webhook`; se conserva).
  2. `Config` (`n8n-nodes-base.set` 3.4, `includeOtherFields: true`, solo literales: `aviso_para`, `panel_url`).
  3. `Una por alerta` (`n8n-nodes-base.splitOut` 1, `fieldToSplitOut: "body.alerts"`, sin opción `include`: el
     default no incluye otros campos y descarta `headers`).
  4. `Normalizar` (`n8n-nodes-base.set` 3.4, `includeOtherFields: false`), cuatro asignaciones de tipo string:
     `alerta_id` = `={{ $json.fingerprint }}`, `estado` = `={{ $json.status }}`, `inicio_at` = `={{ $json.startsAt }}`,
     `sev_origen` = `={{ $json.labels.severity }}`.
  5. `Severidad` (`n8n-nodes-base.switch`, `typeVersion: 3.2`), `parameters` **literal** (misma forma que el IF 2.2 de
     `salud.json:82-101`; `typeValidation: "loose"` para que una alerta sin `labels.severity` caiga en `otra` y no
     haga fallar el nodo):
     ```json
     {"mode":"rules","rules":{"values":[{"conditions":{"options":{"caseSensitive":true,"leftValue":"","typeValidation":"loose","version":2},"conditions":[{"id":"s1","leftValue":"={{ $json.sev_origen }}","rightValue":"critical","operator":{"type":"string","operation":"equals"}}],"combinator":"and"}},{"conditions":{"options":{"caseSensitive":true,"leftValue":"","typeValidation":"loose","version":2},"conditions":[{"id":"s2","leftValue":"={{ $json.sev_origen }}","rightValue":"error","operator":{"type":"string","operation":"equals"}}],"combinator":"and"}},{"conditions":{"options":{"caseSensitive":true,"leftValue":"","typeValidation":"loose","version":2},"conditions":[{"id":"s3","leftValue":"={{ $json.sev_origen }}","rightValue":"warning","operator":{"type":"string","operation":"equals"}}],"combinator":"and"}},{"conditions":{"options":{"caseSensitive":true,"leftValue":"","typeValidation":"loose","version":2},"conditions":[{"id":"s4","leftValue":"={{ $json.sev_origen }}","rightValue":"info","operator":{"type":"string","operation":"equals"}}],"combinator":"and"}}]},"options":{"fallbackOutput":"extra"}}
     ```
  6. Cinco `Set` 3.4 con `includeOtherFields: true` y una asignación literal `severidad`: `Sev critical`,
     `Sev error`, `Sev warning`, `Sev info` (salidas 0-3) y `Sev otra` (salida 4, `severidad: "otra"`); cada salida
     del Switch conectada a exactamente uno, y los cinco a `Avisar alerta`.
  Cada `Sev …` lleva **una sola** asignación, `severidad`, con valor literal (sin `=` ni `{{`).
  7. `Avisar alerta` (`emailSend` 2.1, credencial `signoz-smtp`, `toEmail` y `fromEmail` como hoy):
     `subject` = `=SigNoz {{ $json.estado }} {{ $json.severidad }} {{ $json.alerta_id }}`; `text` con
     `{{ $json.alerta_id }}`, `{{ $json.estado }}`, `{{ $json.severidad }}`, `{{ $json.inicio_at }}` y
     `{{ $('Config').first().json.panel_url }}`. Nunca `labels`, `alertname`, `annotations`, `generatorURL` ni otro campo.
     Conservar `"emailFormat": "text"`: el test lee `parameters.text` y exige ahí `inicio_at` y el enlace al panel.
  `settings` añade `saveDataErrorExecution: "none"`.
- `n8n/workflows/salud.json` (aviso): cron cada 15 min -> GET /api/v1/health -> si no es ok dos veces seguidas -> correo. Ya cumple el reintento (`salud.json:227-297`); **solo** se añade `settings.saveDataErrorExecution: "none"` y, si el test lo exige, la URL de la doc en el README.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `signoz-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se corrigen ya en `n8n/README.md` las filas de endpoints (el test entero corre aquí), con estas URL
literales, verificadas por el arquitecto en el tag `v0.146.0` (no buscar otras ni usar `gh`):
- `GET /api/v1/health` (acceso abierto, responde `{"status":"ok"}`): `https://github.com/SigNoz/signoz/blob/v0.146.0/pkg/query-service/app/http_handler.go#L413`
- Canal Webhook (cuerpo Alertmanager v4 con `alerts[].fingerprint`, `status`, `startsAt`, `labels.severity`; Basic Auth):
  `https://github.com/SigNoz/signoz/blob/v0.146.0/pkg/alertmanager/alertmanagernotify/webhook/webhook.go` y `https://github.com/SigNoz/signoz/blob/v0.146.0/frontend/src/container/CreateAlertChannels/index.tsx#L155-L188`
- Cabecera `SIGNOZ-API-KEY`: `https://github.com/SigNoz/signoz/blob/v0.146.0/pkg/identn/config.go#L50-L53`

Además, en esta tarea se actualiza `n8n/README.md` (ya existe) con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI: `.github/workflows/ci.yml:16-25` ya cumple (checkout → `setup-node@v4` Node 22 → `node --test n8n/test/workflows.test.mjs`). **No tocar `.github/`**; solo se comprueba con el test.

Commit de la Tarea 2: `git -C /home/cesar/ai-worktrees/n8n-signoz -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- n8n/workflows/alerta.json n8n/workflows/salud.json n8n/README.md`.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

## Tarea 3 — README

Correcciones obligatorias sobre el `n8n/README.md` actual (además de lo de abajo):
- `:11-12`: quitar la frase «incremental o de fecha» (el modo de fecha está prohibido; puede nombrarse como prohibido); decir que `Remove Duplicates` entre ejecuciones
  solo vale en modo incremental por id y que estos workflows no lo usan.
- `:18` (fila de `alerta.json`) y `:30` (fila del canal Webhook): reescribir con la cadena nueva: `fingerprint` →
  `alerta_id`, `status` → `estado`, `labels.severity` → Switch → `severidad` (`critical|error|warning|info|otra`),
  `startsAt` → `inicio_at`; el correo no lleva nombre de alerta, etiquetas ni anotaciones. **No escribir la palabra
  `alertname` en el README** (decir «nombre de alerta»): la verificación la rechaza.
- `:21` («No se envían anotaciones, descripciones ni valores de las alertas: solo identificadores, estado y fecha.»):
  pasa a «No se envían anotaciones, descripciones, etiquetas ni valores de las alertas: solo el identificador
  (`alerta_id`), el estado, la severidad normalizada, la fecha de inicio y el enlace al panel.»
- Sección de retención: las líneas literales `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`.
- Filas de endpoints: ya corregidas en la Tarea 2 con las URL literales de allí; nunca `blob/main` ni la guía de desarrollo.
- Versión mínima: la evidencia de `n8n-nodes-base@1.64.0` suma `Switch [3, 3.1, 3.2]`; la tabla de nodos suma
  `| `n8n-nodes-base.switch` | 3.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.switch/ |`.
- Seguridad de credenciales: `base_url` debe ser `https://` o una URL de la red interna de Docker (nunca `http://`
  por Internet); la URL del webhook que se escribe en SigNoz debe ser `https://`; `signoz-api` es una clave Viewer
  dedicada que solo usa este workflow (`/api/v1/health` es de acceso abierto, `http_handler.go#L413` `am.OpenAccess`: la clave
  se envía igual por la regla de credencial única, por eso basta Viewer).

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

Commit de la Tarea 3: `git -C /home/cesar/ai-worktrees/n8n-signoz -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- n8n/README.md`.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md && grep -q EXECUTIONS_DATA_MAX_AGE=168 n8n/README.md && ! grep -qi \"incremental o de fecha\" n8n/README.md && ! grep -q blob/main n8n/README.md && ! grep -q alertname n8n/README.md && grep -q n8n-nodes-base.switch n8n/README.md && grep -q \"severidad normalizada\" n8n/README.md"'
```

## Tarea 4 — Cierre local

Paso previo de solo lectura (medido por el arquitecto el 10-dic: sin coincidencias, rc=1; los cuerpos de `74b36b5`,
`0363e45` y `9577c15` están limpios): `git log 3ddbe77..9577c15 --format=%B%an%ae -- n8n .github | grep -iE
"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini"`. Si diera coincidencias, el constructor
se detiene y lo informa en `bloqueo.md`, **sin** `rebase` ni `amend`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 final 'bash -c "! git log 3ddbe77..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 final 'git diff --quiet 9577c15 HEAD -- .github'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-signoz-r7 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Crítica Opus ronda 3 (10-dic): resolución

Las 4 objeciones se aplicaron: (1) `Config` con `includeOtherFields: true` lleva `headers.authorization` y `body`: el
test de minimización solo acepta lecturas de Config con un nombre declarado en sus `assignments` y sin acceso más
profundo, y el test de `alerta.json` prohíbe `headers|authorization|body` en el correo; (2) `typeVersion` fijadas en el
test (Switch 3.2 en modo reglas, Set 3.4, Split Out 1); (3) cuerpos de los commits existentes medidos limpios y paso
previo de solo lectura en la Tarea 4; (4) `README.md:21` reescrito literal y comprobado por grep.

## Crítica Opus ronda 4 (10-dic): resolución

Objeción única aplicada: el test de `alerta.json` exige también `inicio_at` y el enlace
`{{ $('Config').first().json.panel_url }}` en el `text` del correo, y la Tarea 2 pide conservar `emailFormat: "text"`.

## Fuera de alcance

- `.github/` (la CI ya cumple). `salud.json` más allá de `saveDataErrorExecution`.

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `signoz-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Datos de cliente: no

PLAN_LISTO
