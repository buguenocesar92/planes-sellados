# Plan — workflows n8n del kit hefesto-respaldo-kopia (`n8n-kopia-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo). Revisor: Copilot cuenta 2 (otra casa).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `7401bd8`.

## Diagnóstico

- Kit: `hefesto-respaldo-kopia`. App: Kopia 0.23.1 (`compose.yaml:20`). API: la **API de control** del servidor
  (`--control-api`, `compose.yaml:32`) con la **cuenta de control**, **nunca** la cuenta de la UI (`compose.yaml:53-59`),
  que administra el repositorio (políticas, borrado de instantáneas).
- **Usuario de control efectivo (verificado en el tag `v0.23.1`):** `cli/command_server_start.go:109` declara
  `--server-control-username` con `Default("server-control")` (línea 31) y `Envar("KOPIA_SERVER_CONTROL_USER")`;
  la contraseña es `--server-control-password` con `Envar("KOPIA_SERVER_CONTROL_PASSWORD")` (línea 110).
  `internal/server/server_authz_checks.go:75-87` (`requireServerControlUser`, que usan todas las rutas `control/*` vía
  `handleServerControlAPIPossiblyNotConnected`, `server.go:340-341`) solo deja pasar el usuario Basic Auth igual a
  `ServerControlUser`. El kit exporta `KOPIA_SERVER_CONTROL_USERNAME` (`compose.yaml:62`), que Kopia **no lee**: el
  usuario efectivo es `server-control` y la contraseña la de `KOPIA_SERVER_CONTROL_PASSWORD` (`compose.yaml:63`). La
  credencial `kopia-api` usa **usuario `server-control`** y esa contraseña. Corregir el nombre de la variable en el
  compose y la contradicción del healthcheck (que dice usar la cuenta de la UI contra `control/sources`,
  `compose.yaml:99-106`, `docs/02-INSTALACION-COOLIFY.md:175`) queda **fuera de alcance** y se reporta a César. La API de control no se enruta por Traefik (`compose.yaml:71-76`): n8n la alcanza solo por
  la red interna del proyecto Kopia.
- **Endpoint confirmado en el código del tag `v0.23.1`** (arquitecto, 10-dic, `gh api repos/kopia/kopia/contents/...?ref=v0.23.1`):
  - `internal/server/server.go:180`: `m.HandleFunc("/api/v1/control/sources", s.handleServerControlAPI(handleSourcesList)).Methods(http.MethodGet)`
    → URL oficial: `https://github.com/kopia/kopia/blob/v0.23.1/internal/server/server.go#L180`. Es la misma ruta que usa el
    healthcheck del kit (`compose.yaml:99-100`, `docs/02-INSTALACION-COOLIFY.md:180-182`). La API de la UI
    (`/api/v1/sources`) **no** se usa: exige la cuenta de la UI y el token CSRF, que el kit deja activo (`compose.yaml:34-42`).
  - Forma de la respuesta (`internal/serverapi/serverapi.go:43-62`, URL `https://github.com/kopia/kopia/blob/v0.23.1/internal/serverapi/serverapi.go#L43`):
    `{ localUsername, localHost, multiUser, sources: [ { source: {host, userName, path}, status, schedule, lastSnapshot?, nextSnapshotTime?, upload?, currentTask? } ] }`.
    `lastSnapshot` es un `snapshot.Manifest` (`snapshot/manifest.go:19-39`): `startTime`, `endTime` (RFC 3339), `incomplete`
    (texto, se omite si la instantánea está completa), `stats`… Puede faltar (`omitempty`) si la fuente nunca tuvo instantánea.
  - **Alcance: lista también las fuentes de clientes remotos.** `server.go:673-722` (`syncSourcesLocked`) crea un
    administrador por cada fuente de `snapshot.ListSources(ctx, s.rep)` (todas las fuentes del repositorio, de cualquier
    usuario y host) y por cada política con destino completo; `isLocal` (`server.go:1009-1011`) solo decide si el servidor
    **programa** la instantánea, no si la lista. `source_manager.go:432-462` (`refreshStatus`) carga `lastSnapshot` = la
    instantánea más reciente de la fuente. Por eso `respaldo-viejo.json` sí ve las fuentes de los clientes; la lista se
    refresca con el ciclo de refresco del servidor (una fuente recién creada aparece tras ese refresco).
- TLS: el `compose.yaml` base **no** activa TLS (`compose.yaml:44-47`, healthcheck por `http://127.0.0.1:51515`,
  `compose.yaml:112`). TLS existe solo con el override `compose.tls.yaml:44-45` (`--tls-cert-file`/`--tls-key-file`,
  certificado de archivo en `config/tls/`). El workflow exige `https://` (sin TLS la contraseña de control viajaría en
  claro por la red interna), así que el README declara como **requisito** `compose.tls.yaml` con un
  `config/tls/kopia.crt` cuyo SAN incluya el nombre interno del servicio, y que el certificado de Coolify (Camino A,
  `docs/02-INSTALACION-COOLIFY.md:105`) no sirve porque es del dominio público. No se toca el compose. **Nunca**
  `allowUnauthorizedCerts` (el test lo prohíbe).
- `status` siempre viene: `internal/serverapi/serverapi.go:56` lo declara `json:"status"` sin `omitempty`, así que el
  `Aggregate` de `status` cuenta una vez por fuente atrasada (no hace falta `keepMissing`).
- Versiones de nodos: todas las `typeVersion` de la Tarea 2 existen en `n8n@1.64.0`
  (`packages/nodes-base/nodes/…` de ese tag: Set 3.4, HTTP Request 4.2, Filter 2.2, Send Email 2.1, Schedule Trigger
  1.2, Aggregate 1, Split Out 1) y `n8n-nodes-base@1.64.0` está publicado en npm. Versión mínima declarada: `n8n >= 1.64`.
- El kit no trae carpeta `n8n/`. CI actual: no hay CI: crea `.github/workflows/n8n.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

## Estado previo (r5)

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
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `kopia-api` y sin auth en la query, y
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


## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son workflows declarativos de n8n (JSON) más un test de contrato; no hay código de aplicación.

## Alcance en este kit (léelo antes que las reglas genéricas)

`n8n/` no existe en la rama: **ignora la sección «Estado previo (r5)»**. En este kit **no aplican**: `Remove Duplicates`,
webhooks, la clase `salud` y su `Wait`, ventanas de tiempo, paginación, `Login…`/`Publicar…`/`RPC…`. El único workflow
es `respaldo-viejo.json` y su forma exacta está en la Tarea 2; las reglas genéricas de abajo solo sirven para entender
el test.

## Reglas del carril

- Los mensajes de commit no nombran modelos ni herramientas de IA (ni Copilot, Claude, MiniMax, Codex ni Gemini), ni
  siquiera para citar una crítica: el cierre los rechaza (crítica ronda 5, objeción 5).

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
  error conectada según la regla de salud de abajo (el test lo exige). Ningún nodo con `alwaysOutputData: true` (un
  resumen sin ítems no manda correo) ni `HTTP Request` con `options.allowUnauthorizedCerts: true` (el test lo exige). Ningún secreto, token,
  correo real ni host literal: las URL base y destinatarios van en el nodo Set `Config` como `https://REEMPLAZAR…` y
  `REEMPLAZAR@example.cl`.
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `kopia-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `kopia-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `kopia-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-respaldo-kopia",
  "app": "Kopia 0.23.1",
  "credenciales": [
    "kopia-api",
    "kopia-smtp"
  ],
  "workflows": [
    {
      "archivo": "respaldo-viejo.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron cada 6 h -> correo"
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
import { existsSync, readFileSync, readdirSync } from 'node:fs';
import { join, dirname } from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = join(dirname(fileURLToPath(import.meta.url)), '..');
const kit = JSON.parse(readFileSync(join(raiz, 'kit.json'), 'utf8'));
const dirWf = join(raiz, 'workflows');
const archivos = existsSync(dirWf) ? readdirSync(dirWf).filter((f) => f.endsWith('.json')).sort() : [];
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
      assert.notEqual(n.alwaysOutputData, true, `${n.name}: alwaysOutputData (un resumen vacío no manda correo)`);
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
      assert.notEqual(n.parameters?.options?.allowUnauthorizedCerts, true, `${n.name}: allowUnauthorizedCerts (el certificado se arregla, no se ignora)`);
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
      const ruta = String(n.parameters?.url ?? '').split('}}').pop().split('?')[0].split('{{')[0].replace(/\/$/, '');
      if (!ruta) continue;
      const fila = filas.find((l) => l.includes(ruta) && /https:\/\/(?!docs\.n8n\.io)/.test(l));
      assert.ok(fila, `README sin fila de endpoint con URL oficial para ${ruta} (${f}: ${n.name})`);
    }
  }
});

// Lógica propia del kit hefesto-respaldo-kopia.
test('respaldo-viejo.json: cadena fija, endpoint de control, Basic Auth, filtro OR y solo conteo', () => {
  const w = leer('respaldo-viejo.json');
  const por = (nombre) => w.nodes.find((n) => n.name === nombre);
  const cadena = [
    ['Cada 6 h', 'n8n-nodes-base.scheduleTrigger', 1.2],
    ['Config', 'n8n-nodes-base.set', 3.4],
    ['Fuentes', 'n8n-nodes-base.httpRequest', 4.2],
    ['Separar fuentes', 'n8n-nodes-base.splitOut', 1],
    ['Atrasadas', 'n8n-nodes-base.filter', 2.2],
    ['Contar', 'n8n-nodes-base.aggregate', 1],
    ['Correo', 'n8n-nodes-base.emailSend', 2.1],
  ];
  const reales = w.nodes.filter((n) => n.type !== 'n8n-nodes-base.stickyNote').map((n) => [n.name, n.type, n.typeVersion]);
  assert.deepEqual([...reales].sort(), [...cadena].sort(), 'nodos, tipos o typeVersion distintos de la cadena fija');
  for (let k = 0; k < cadena.length - 1; k++) {
    const salida = (w.connections[cadena[k][0]]?.main ?? []).flat().map((c) => c.node);
    assert.deepEqual(salida, [cadena[k + 1][0]], `${cadena[k][0]} debe conectar solo a ${cadena[k + 1][0]}`);
  }
  assert.deepEqual((w.connections['Correo']?.main ?? []).flat(), [], 'Correo es el último nodo');
  const intervalo = por('Cada 6 h').parameters?.rule?.interval ?? [];
  assert.equal(intervalo.length, 1, 'un solo intervalo');
  assert.equal(intervalo[0].field, 'hours');
  assert.equal(intervalo[0].hoursInterval, 6);
  const cfg = Object.fromEntries(por('Config').parameters.assignments.assignments.map((a) => [a.name, a]));
  assert.equal(cfg.umbral_horas?.type, 'number', 'umbral_horas es número');
  assert.equal(cfg.umbral_horas?.value, 26);
  for (const k of ['url_kopia', 'aviso_para', 'remitente', 'url_panel']) assert.ok(cfg[k], `Config sin ${k}`);
  assert.match(String(cfg.url_kopia.value), /^https:\/\/REEMPLAZAR/, 'url_kopia con https');
  const http = por('Fuentes');
  assert.match(String(http.parameters?.url), /^=\{\{\s*\$\('Config'\)\.first\(\)\.json\.url_kopia\s*\}\}\/api\/v1\/control\/sources$/, 'URL: Config.url_kopia + /api/v1/control/sources');
  assert.equal(http.parameters?.method, 'GET');
  assert.equal(http.parameters?.authentication, 'genericCredentialType');
  assert.equal(http.parameters?.genericAuthType, 'httpBasicAuth');
  assert.deepEqual(http.credentials, { httpBasicAuth: { name: 'kopia-api' } });
  assert.equal(http.onError, undefined, 'Fuentes: un error hace fallar la ejecución');
  assert.deepEqual(Object.keys(http.parameters).sort(), ['authentication', 'genericAuthType', 'method', 'options', 'url'], 'Fuentes: parámetros cerrados (ronda 6)');
  assert.deepEqual(http.parameters.options, {}, 'Fuentes: options vacío (ronda 6)');
  assert.equal(por('Separar fuentes').parameters?.fieldToSplitOut, 'sources');
  const f = por('Atrasadas').parameters?.conditions;
  assert.equal(f?.combinator, 'or', 'Atrasadas combina con OR');
  assert.equal(f?.conditions?.length, 3, 'Atrasadas: tres condiciones');
  assert.deepEqual(f.conditions.map((c) => `${c.operator?.type}:${c.operator?.operation}`),
    ['object:notExists', 'boolean:true', 'boolean:true'], 'Atrasadas: sin instantánea / incompleta y no subiendo / vieja');
  for (const c of f.conditions) {
    assert.doesNotMatch(`${c.leftValue ?? ''} ${c.rightValue ?? ''}`, /lastSnapshot\./, 'lastSnapshot se lee con ?. (una fuente sin instantánea no rompe el filtro)');
  }
  assert.match(String(f.conditions[0].leftValue), /^=\{\{\s*\$json\.lastSnapshot\s*\}\}$/);
  assert.equal(f.conditions[1].leftValue, "={{ !!$json.lastSnapshot?.incomplete && $json.status !== 'UPLOADING' && !(DateTime.fromISO($json.lastSnapshot?.endTime ?? '') >= $now.minus({ hours: 6 })) }}");
  assert.equal(f.conditions[2].leftValue, "={{ !!$json.lastSnapshot?.endTime && !(DateTime.fromISO($json.lastSnapshot?.endTime) >= $now.minus({ hours: $('Config').first().json.umbral_horas + 6 })) }}");
  assert.deepEqual(f.options, { caseSensitive: true, leftValue: '', typeValidation: 'loose', version: 2 });
  // Ronda 7 (X1): Contar y Separar fuentes con parámetros cerrados.
  assert.deepEqual(por('Contar').parameters, { fieldsToAggregate: { fieldToAggregate: [{ fieldToAggregate: 'status' }] }, options: {} }, 'Contar: parámetros cerrados');
  assert.deepEqual(por('Separar fuentes').parameters, { fieldToSplitOut: 'sources', options: {} }, 'Separar fuentes: parámetros cerrados');
  const correo = por('Correo');
  assert.deepEqual(correo.credentials, { smtp: { name: 'kopia-smtp' } });
  assert.equal(correo.parameters?.emailFormat, 'text');
  assert.equal(correo.parameters?.options?.appendAttribution, false, 'Correo sin atribución de n8n');
  assert.deepEqual(Object.keys(correo.parameters).sort(), ['emailFormat', 'fromEmail', 'options', 'subject', 'text', 'toEmail'], 'Correo: parámetros cerrados (ronda 6)');
  assert.deepEqual(correo.parameters.options, { appendAttribution: false }, 'Correo: sin cc/bcc ni otras opciones (ronda 6)');
  assert.equal(correo.parameters.toEmail, "={{ $('Config').first().json.aviso_para }}", 'Correo: toEmail literal (ronda 7, X6)');
  assert.equal(correo.parameters.fromEmail, "={{ $('Config').first().json.remitente }}", 'Correo: fromEmail literal (ronda 7, X6)');
  assert.equal(correo.parameters.subject, '=Kopia: {{ $json.status.length }} fuentes sin respaldo completo');
  assert.equal(correo.parameters.text, "=Hay {{ $json.status.length }} fuentes del repositorio con el respaldo atrasado (sin instantánea, punto de control detenido más de 6 h o última instantánea completa con más de {{ $('Config').first().json.umbral_horas + 6 }} h). Revisa el panel: {{ $('Config').first().json.url_panel }}");
  const textoCorreo = `${correo.parameters?.subject ?? ''} ${correo.parameters?.text ?? ''}`;
  assert.match(textoCorreo, /\$json\.status\.length/, 'el correo lleva el conteo');
  assert.match(textoCorreo, /url_panel/, 'el correo lleva el enlace al panel');
  assert.doesNotMatch(textoCorreo, /source|userName|host|path/i, 'el correo no identifica fuentes');
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  const fila = readme.split('\n').find((l) => l.trim().startsWith('|') && l.includes('/api/v1/control/sources'));
  assert.ok(fila && fila.includes('https://github.com/kopia/kopia/blob/v0.23.1/internal/server/server.go#L180'), 'README: fila del endpoint con server.go#L180 del tag v0.23.1');
  assert.match(readme, /server-control/, 'README: usuario de control efectivo');
  assert.match(readme, /compose\.tls\.yaml/, 'README: TLS por compose.tls.yaml');
  assert.match(readme, /NODE_EXTRA_CA_CERTS/, 'README: n8n confía en el certificado');
  assert.match(readme, /KOPIA_TLS_FINGERPRINT/, 'README: el certificado nuevo cambia la huella de los clientes');
});

// Ronda 8 (decisión de César, 10-dic): solo avisa si dos revisiones consecutivas (cada 6 h) ven la fuente atrasada.
// Prueba por comportamiento: evalúa las expresiones reales del Filter con un $now, un $ y un DateTime falsos.
test('respaldo-viejo.json: dos revisiones consecutivas; una subida remota larga no avisa', () => {
  const w = leer('respaldo-viejo.json');
  const conds = w.nodes.find((n) => n.name === 'Atrasadas').parameters.conditions.conditions;
  const AHORA = Date.parse('2026-12-10T12:00:00Z');
  const HORA = 3600 * 1000;
  const instante = (ms) => ({ valueOf: () => ms, minus: ({ hours }) => instante(ms - hours * HORA) });
  const DateTime = { fromISO: (s) => instante(typeof s === 'string' && s !== '' ? Date.parse(s) : NaN) };
  const $ = (n) => ({ first: () => ({ json: n === 'Config' ? { umbral_horas: 26 } : {} }) });
  const evalua = (c, fuente) => {
    const v = String(c.leftValue);
    assert.ok(v.startsWith('={{ ') && v.endsWith(' }}'), 'condición de Atrasadas como expresión {{ }}');
    return new Function('$json', '$now', '$', 'DateTime', 'return ' + v.slice(4, -3))(fuente, instante(AHORA), $, DateTime);
  };
  const atrasada = (fuente) => evalua(conds[0], fuente) == null || evalua(conds[1], fuente) === true || evalua(conds[2], fuente) === true;
  const hace = (h) => new Date(AHORA - h * HORA).toISOString();
  for (const [fuente, esperado, motivo] of [
    [{ status: 'REMOTE', lastSnapshot: { endTime: hace(0.5), incomplete: 'checkpoint' } }, false, 'subida remota en curso (punto de control reciente)'],
    [{ status: 'REMOTE', lastSnapshot: { endTime: hace(5), incomplete: 'checkpoint' } }, false, 'punto de control remoto que la revisión anterior no vio'],
    [{ status: 'REMOTE', lastSnapshot: { endTime: hace(7), incomplete: 'checkpoint' } }, true, 'punto de control remoto detenido en dos revisiones'],
    [{ status: 'UPLOADING', lastSnapshot: { endTime: hace(0.5), incomplete: 'checkpoint' } }, false, 'subida local en curso'],
    [{ status: 'IDLE', lastSnapshot: { endTime: hace(30) } }, false, 'vieja solo en esta revisión (26 h < 30 h < 32 h)'],
    [{ status: 'IDLE', lastSnapshot: { endTime: hace(33) } }, true, 'vieja en dos revisiones (más de 32 h)'],
    [{ status: 'REMOTE', lastSnapshot: { endTime: hace(2) } }, false, 'completa reciente'],
    [{ status: 'IDLE', lastSnapshot: { endTime: 'no-es-fecha' } }, true, 'fecha ilegible avisa'],
    [{ status: 'IDLE' }, true, 'sin instantánea'],
  ]) assert.equal(atrasada(fuente), esperado, motivo);
});

test('CI: setup-node@v4 con Node 22 después de checkout y antes del test', () => {
  const dir = join(raiz, '..', '.github', 'workflows');
  assert.ok(existsSync(dir), 'falta .github/workflows');
  const ymls = readdirSync(dir).filter((f) => /\.ya?ml$/.test(f));
  const sinComentarios = (f) => readFileSync(join(dir, f), 'utf8').split('\n').filter((l) => !l.trim().startsWith('#'));
  const conTest = ymls.filter((f) => sinComentarios(f).some((l) => l.includes('node --test n8n/test/workflows.test.mjs')));
  assert.equal(conTest.length, 1, 'un solo workflow de CI corre node --test n8n/test/workflows.test.mjs');
  const l = sinComentarios(conTest[0]);
  const i = (re) => l.findIndex((x) => re.test(x));
  const sangria = (x) => x.match(/^\s*/)[0].length;
  const checkout = i(/uses:\s*actions\/checkout@([0-9a-f]{40}|v\d+)\b/);
  const setup = i(/uses:\s*actions\/setup-node@([0-9a-f]{40}|v\d+)\b/);
  const version = i(/^\s+node-version:\s*['"]?22['"]?\s*$/);
  const corre = i(/^\s*-\s*run:\s*node --test n8n\/test\/workflows\.test\.mjs\s*$/);
  assert.ok(corre >= 0, 'el paso es exactamente «- run: node --test n8n/test/workflows.test.mjs»');
  assert.ok(l.some((x) => /^permissions:\s*$/.test(x)) && l.some((x) => /^\s+contents:\s*read\s*$/.test(x)), 'permissions: contents: read');
  assert.ok(l.some((x) => /^\s+persist-credentials:\s*false\s*$/.test(x)), 'checkout sin persistir credenciales');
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
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 1 'node --check n8n/test/workflows.test.mjs && python3 -c "import json; json.load(open(\"n8n/kit.json\"))"'
```

## Tarea 2 — Workflows y CI

- `n8n/workflows/respaldo-viejo.json` (aviso, `clase: estado`, resumen periódico). Cadena **fija** de nodos, en este
  orden y sin otros nodos, tampoco `stickyNote` (crítica ronda 5, objeción 6):
  Esqueleto literal del archivo (sin `pinData`, `staticData`, `meta` ni `versionId`):
  `{"name": "respaldo-viejo — fuentes Kopia sin respaldo reciente", "active": false, "nodes": [...], "connections": {...}, "settings": {"executionOrder": "v1", "saveDataSuccessExecution": "none", "saveDataErrorExecution": "none", "saveManualExecutions": false}}`.
  Cada nodo lleva un `id` UUID v4 propio y `position: [x, y]` (x creciente de 200 en 200, y = 0). `connections` une cada
  nodo solo con el siguiente por `main[0]`.
  Las `typeVersion` y la forma de `parameters` son **exactas** (el test del kit las exige):
  1. `Cada 6 h` — `n8n-nodes-base.scheduleTrigger` `typeVersion: 1.2`,
     `parameters: {"rule": {"interval": [{"field": "hours", "hoursInterval": 6}]}}`.
  2. `Config` — `n8n-nodes-base.set` `typeVersion: 3.4`, `parameters.assignments.assignments` (cada uno con `id`,
     `name`, `value`, `type`) y `parameters.options: {}`: `url_kopia` = `https://REEMPLAZAR-kopia:51515` (string),
     `aviso_para` = `REEMPLAZAR@example.cl` (string), `remitente` = `REEMPLAZAR@example.cl` (string),
     `umbral_horas` = `26` (**`type: "number"`**, valor numérico), `url_panel` = `https://REEMPLAZAR-panel` (string).
  3. `Fuentes` — `n8n-nodes-base.httpRequest` `typeVersion: 4.2`, `method: GET`,
     `url` = `={{ $('Config').first().json.url_kopia }}/api/v1/control/sources`, `authentication: genericCredentialType`,
     `genericAuthType: httpBasicAuth`, `credentials: { "httpBasicAuth": { "name": "kopia-api" } }` (cuenta de **control**),
     `parameters` exactamente `{"method": "GET", "url": …, "authentication": "genericCredentialType", "genericAuthType": "httpBasicAuth", "options": {}}` (ronda 6),
     sin paginación (la ruta no pagina), sin `allowUnauthorizedCerts`, sin `onError` (un error de red o 401 hace fallar la
     ejecución y lo informa el `errorWorkflow` del cliente).
  4. `Separar fuentes` — (un repositorio sin fuentes responde `"sources": []`, no `null`: `handleSourcesList`
     inicializa `Sources: []*serverapi.SourceStatus{}`, `internal/server/api_sources.go:21-22` del tag `v0.23.1`, leído por
     el arquitecto el 10-dic; con `[]` `Split Out` no emite ítems y no hay correo; crítica ronda 5, objeción 3)
     `n8n-nodes-base.splitOut` `typeVersion: 1`, `parameters: {"fieldToSplitOut": "sources", "options": {}}`.
  5. `Atrasadas` — `n8n-nodes-base.filter` `typeVersion: 2.2`. El `Filter` evalúa **todas** las expresiones antes de
     combinarlas, así que toda lectura de `lastSnapshot` usa `?.` (si no, una fuente sin instantánea rompe la ejecución).
     `parameters.conditions`: `combinator: "or"`, `options: {"caseSensitive": true, "leftValue": "", "typeValidation": "loose", "version": 2}`,
     y exactamente estas tres condiciones, en este orden (cada una con su `id`, `rightValue: ""`):
     a) `leftValue: "={{ $json.lastSnapshot }}"`, `operator: {"type": "object", "operation": "notExists", "singleValue": true}`;
     b) `leftValue: "={{ !!$json.lastSnapshot?.incomplete && $json.status !== 'UPLOADING' && !(DateTime.fromISO($json.lastSnapshot?.endTime ?? '') >= $now.minus({ hours: 6 })) }}"`, `operator: {"type": "boolean", "operation": "true", "singleValue": true}` (ronda 6: `lastSnapshot` incluye los puntos de control incompletos de una subida en curso, `source_manager.go:455-457` del tag `v0.23.1`);
     c) `leftValue: "={{ !!$json.lastSnapshot?.endTime && !(DateTime.fromISO($json.lastSnapshot?.endTime) >= $now.minus({ hours: $('Config').first().json.umbral_horas + 6 })) }}"`,
        `operator: {"type": "boolean", "operation": "true", "singleValue": true}`. Con `!(… >= …)` un `endTime` que
        Luxon no interprete (fecha inválida: toda comparación da `false`) cuenta como atrasada y avisa, en vez de
        callar (crítica ronda 4, objeción 5).
     `parameters.options: {}`. Nunca `alwaysOutputData`.
  6. `Contar` — `n8n-nodes-base.aggregate` `typeVersion: 1`,
     `parameters: {"fieldsToAggregate": {"fieldToAggregate": [{"fieldToAggregate": "status"}]}, "options": {}}`
     («Individual Fields», salida `status`: arreglo con un elemento por fuente atrasada; `status` nunca falta, ver Diagnóstico). Con cero fuentes atrasadas no llegan ítems y **no** sale correo.
  7. `Correo` — `n8n-nodes-base.emailSend` `typeVersion: 2.1`, `credentials: {"smtp": {"name": "kopia-smtp"}}`,
     `emailFormat: "text"`, `options: {"appendAttribution": false}` (en 2.1 vale `true` por defecto y añade un enlace
     de n8n; crítica ronda 5, objeción 2), `toEmail` = `={{ $('Config').first().json.aviso_para }}`,
     `fromEmail` = `={{ $('Config').first().json.remitente }}`, asunto `=Kopia: {{ $json.status.length }} fuentes sin respaldo completo`,
     `text` = `=Hay {{ $json.status.length }} fuentes del repositorio con el respaldo atrasado (sin instantánea, punto de control detenido más de 6 h o última instantánea completa con más de {{ $('Config').first().json.umbral_horas + 6 }} h). Revisa el panel: {{ $('Config').first().json.url_panel }}`.
     **Solo el conteo y el enlace**: la fuente se identifica como `usuario@host:ruta`, dato personal o de infraestructura,
     y ningún campo de `source` va en el correo (tampoco `userName`, `host`, `path`, `description`).
  Endpoint candidato y forma ya confirmados por el arquitecto en el código de `v0.23.1` (ver Diagnóstico). Si al construir
  algo de eso no cuadra con el código del tag, **para y reporta** (no improvises otra ruta). Si `control/sources` no
  listara las fuentes de clientes remotos y no hubiera un endpoint de control equivalente, `respaldo-viejo.json` se
  descarta (README → Descartados con la URL del código); el Diagnóstico muestra que sí las lista.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `kopia-api`
(tipo según la autenticación de la API: header, básica o bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

**Contenido obligatorio del README en esta tarea** (el test del kit corre desde aquí): la fila literal
`| /api/v1/control/sources | https://github.com/kopia/kopia/blob/v0.23.1/internal/server/server.go#L180 | 0.23.1 (no pagina) |`;
menciones de `server-control`, `compose.tls.yaml` y `NODE_EXTRA_CA_CERTS`; la frase «Cambiar el certificado obliga a
actualizar `KOPIA_TLS_FINGERPRINT`.» (la exige el test; crítica ronda 5, objeción 1; el texto literal largo con «se
cortan los respaldos remotos» es de la Tarea 3); y las 7 filas de nodos con el **tipo
completo** y su `typeVersion` exacta: `n8n-nodes-base.scheduleTrigger` 1.2, `n8n-nodes-base.set` 3.4,
`n8n-nodes-base.httpRequest` 4.2, `n8n-nodes-base.splitOut` 1, `n8n-nodes-base.filter` 2.2, `n8n-nodes-base.aggregate` 1,
`n8n-nodes-base.emailSend` 2.1; además `n8n >= 1.64` y `n8n-nodes-base@1.64.0`. La Tarea 3 completa la prosa.

En esta tarea se crea también `n8n/README.md` con la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI: el repo no tiene CI. Crear `.github/workflows/n8n.yml` con este literal (mínimo privilegio para `GITHUB_TOKEN`):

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
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          persist-credentials: false
      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0
        with:
          node-version: '22'
      - run: node --test n8n/test/workflows.test.mjs
```

El test comprueba orden, versión, la misma lista de steps y que no esté comentado. Las dos acciones van fijadas por
SHA (crítica ronda 4, objeción 7), medidos por el arquitecto el 10-dic con `git ls-remote`: `actions/checkout`
`refs/tags/v4.2.2` = `11bd71901bbe5b1630ceea73d27597364c9af683` y `actions/setup-node` `refs/tags/v4.4.0` =
`49933ea5288caeca8642d1e84afbd3f7d6820020` (etiquetas livianas). El constructor lo vuelve a comprobar antes de escribir
el YAML: `git ls-remote https://github.com/actions/checkout refs/tags/v4.2.2` y
`git ls-remote https://github.com/actions/setup-node refs/tags/v4.4.0` deben imprimir esos SHA; si no, `bloqueo.md` y
parar.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 2 --rojo 'node --test --test-name-pattern="respaldo-viejo|CI" n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 2 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

(La línea `--rojo` se registra al empezar la Tarea 2, antes de crear `n8n/workflows/`; crítica ronda 4, objeción 3.
Ese rojo es el de las pruebas `respaldo-viejo.json: …` y `CI: …` (`--test-name-pattern`, Node 22; crítica ronda 5,
objeción 8).
En la Tarea 2 el README lleva solo lo que el test exige; los bullets propios de la Tarea 3 se escriben después de su rojo.)

## Tarea 3 — README

- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), el riesgo y permiso mínimo de cada credencial (usuario dedicado, solo lectura si existe,
  rotación), la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n** con que se escribieron (`n8n >= X.Y`, confirmada en docs.n8n.io para
  los 7 tipos de nodo de la Tarea 2, sin `Remove Duplicates` ni paginación, que este kit no usa; evidencia
  aceptada: el paquete publicado `n8n-nodes-base@X.Y.0` declara la `typeVersion`), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).
- Además, propio de este kit (el test del kit exige la fila literal, `server-control`, `compose.tls.yaml` y `NODE_EXTRA_CA_CERTS`):
  - Fila literal de la tabla de endpoints:
    `| /api/v1/control/sources | https://github.com/kopia/kopia/blob/v0.23.1/internal/server/server.go#L180 | 0.23.1 (no pagina) |`.
  - Versión mínima: `n8n >= 1.64`, evidencia `n8n-nodes-base@1.64.0` (declara todas las `typeVersion` usadas).
  - `kopia-api` es una credencial **Basic Auth** (`httpBasicAuth`) con la **cuenta de control**: usuario
    **`server-control`** (el valor por defecto de Kopia: el kit exporta `KOPIA_SERVER_CONTROL_USERNAME`, pero Kopia
    0.23.1 lee `KOPIA_SERVER_CONTROL_USER`, `cli/command_server_start.go:109`) y la contraseña de
    `KOPIA_SERVER_CONTROL_PASSWORD`; nunca la cuenta de la UI. Si el kit corrige esa variable, usar el usuario que fije. Riesgo residual: la API de
    control también puede disparar o cancelar instantáneas, pausar fuentes y apagar el servidor
    (`internal/server/server.go:181-190` del tag `v0.23.1`); la contraseña se guarda solo en la credencial de n8n y se rota
    si n8n se ve comprometido.
  - Red: n8n tiene que estar en la red Docker del proyecto Kopia (una red externa compartida entre los dos servicios; que Coolify los ponga en la misma red al estar en el mismo proyecto
    está «verificar» en la doc oficial de Coolify) y `url_kopia` apunta al nombre interno del servicio, puerto 51515. **Traefik no debe enrutar
    `/api/v1/control` ni `/metrics`** (`compose.yaml:71-76`).
  - TLS (requisito): desplegar con `compose.tls.yaml` y un `config/tls/kopia.crt` cuyo SAN incluya el nombre interno del
    servicio; el certificado de Coolify (Camino A) no sirve porque es del dominio público. Sin ese override, `url_kopia`
    con `https://` no conecta. n8n confía en el certificado con `NODE_EXTRA_CA_CERTS` montado en su contenedor
    (apuntando al certificado o a su CA). Nunca «Ignore SSL Issues».
  - CA privada (crítica ronda 5, objeción 7): el `kopia.crt` se emite con una **CA privada** propia y
    `NODE_EXTRA_CA_CERTS` apunta a esa CA, no a una hoja autofirmada (como la que genera Kopia en el Camino B): Node no
    la acepta como ancla y falla con `UNABLE_TO_VERIFY_LEAF_SIGNATURE` o `self-signed certificate`. El remedio es emitir
    el certificado con la CA privada, nunca «Ignore SSL Issues».
  - Texto literal (crítica ronda 4, objeción 1): «El certificado nuevo debe incluir en su SAN el dominio público que ya
    usan los clientes **y** el nombre interno del servicio. Al reemplazarlo cambia su huella: actualizar
    `KOPIA_TLS_FINGERPRINT` y volver a conectar cada cliente con la huella nueva antes de cambiarlo; si no, se cortan
    los respaldos remotos.» (`docs/02-INSTALACION-COOLIFY.md:143-150`, `compose.tls.yaml:68`.)
  - Riesgo residual de la red compartida: n8n en la red de Kopia alcanza también la UI y `/metrics`, que upstream sirve
    **sin autenticación** (`compose.yaml:71-76`).
  - Prueba obligatoria tras importar: ejecutar el workflow a mano una vez. Un 401/403 en `Fuentes` significa que el
    usuario de control efectivo no es `server-control`: revisar qué usuario fija el despliegue (la variable del compose
    está mal nombrada, ver Diagnóstico).
  - Avisos permanentes: una fuente que existe solo por una política con destino completo (sin instantáneas) o una fuente
    pausada (`status` `PAUSED`) califica en cada resumen. Se resuelve borrando esa política o reanudando la fuente.
    Una subida en curso con punto de control (`status` `UPLOADING`) no avisa por b); un cliente remoto que deja un punto
    de control sin terminar avisa cuando dos revisiones seguidas lo ven detenido (ronda 8).
    Frase literal obligatoria (ronda 8, decisión de César): «Solo se avisa si dos revisiones consecutivas ven la fuente
    atrasada: una subida en curso de un cliente remoto (`status` `REMOTE`) que sigue escribiendo puntos de control no avisa.»
    Y además: una instantánea completa avisa cuando tiene más de `umbral_horas` + 6 h; un punto de control sin terminar,
    cuando tiene más de 6 h; una fuente sin ninguna instantánea avisa desde la primera revisión (ver ronda 8).
  - `umbral_horas` debe ser mayor que el intervalo de respaldo de la política (`kopia policy show`) más el tiempo de
    subida; 26 h supone un respaldo diario (el kit no fija la programación: `scripts/crear-repositorio.sh:183-189` solo
    fija retención) (ronda 6).
  - Frecuencia: el resumen corre cada 6 h; una fuente atrasada aparece en cada resumen hasta que tenga una instantánea
    completa. Es el comportamiento esperado de un aviso de estado (hasta 4 correos al día). El correo lleva solo el
    conteo y el enlace al panel, no qué fuentes (usuario, host y ruta son datos personales o de infraestructura).

Verificación (la primera línea, `--rojo`, se registra antes de escribir los bullets propios de esta tarea; crítica
ronda 4, objeción 2):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 3 --rojo 'bash -c "grep -q REMOTE n8n/README.md && grep -q errorWorkflow n8n/README.md && grep -q /metrics n8n/README.md && grep -q Traefik n8n/README.md && grep -q 401 n8n/README.md && grep -q PAUSED n8n/README.md && grep -q \"6 h\" n8n/README.md && grep -q NODE_EXTRA_CA_CERTS n8n/README.md && grep -qw KOPIA_SERVER_CONTROL_USER n8n/README.md && grep -q \"se cortan los respaldos remotos\" n8n/README.md && grep -q \"CA privada\" n8n/README.md && grep -q umbral_horas n8n/README.md && grep -q UPLOADING n8n/README.md && grep -q \"dos revisiones consecutivas\" n8n/README.md && grep -q \"nunca termina\" n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 3 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 3 'bash -c "grep -q REMOTE n8n/README.md && grep -q errorWorkflow n8n/README.md && grep -q /metrics n8n/README.md && grep -q Traefik n8n/README.md && grep -q 401 n8n/README.md && grep -q PAUSED n8n/README.md && grep -q \"6 h\" n8n/README.md && grep -q NODE_EXTRA_CA_CERTS n8n/README.md && grep -qw KOPIA_SERVER_CONTROL_USER n8n/README.md && grep -q \"se cortan los respaldos remotos\" n8n/README.md && grep -q \"CA privada\" n8n/README.md && grep -q umbral_horas n8n/README.md && grep -q UPLOADING n8n/README.md && grep -q \"dos revisiones consecutivas\" n8n/README.md && grep -q \"nunca termina\" n8n/README.md"'
```

## Cierre local (verificación final; sin número de tarea: la regla 4 de `comprobar-entrega.sh` exigiría un verde con `tarea=4` y aquí todo se registra como `final`)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 final 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 final 'bash -c "! git log 7401bd8..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

Reporte obligatorio al cerrar (crítica ronda 4, objeción 6): escribir `.superpowers/minimax/n8n-kopia-r5/pendiente-cesar.md`
(no es `bloqueo.md`: no bloquea la entrega). No se commitea: `.superpowers/` está excluido por `.git/info/exclude:7` del
repo principal; lo lee el arquitecto al revisar (crítica ronda 5, objeción 4). Comprobar con
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-kopia-r5 final 'test -s .superpowers/minimax/n8n-kopia-r5/pendiente-cesar.md && grep -qw KOPIA_SERVER_CONTROL_USER .superpowers/minimax/n8n-kopia-r5/pendiente-cesar.md && grep -q unhealthy .superpowers/minimax/n8n-kopia-r5/pendiente-cesar.md && grep -q "primera revisión" .superpowers/minimax/n8n-kopia-r5/pendiente-cesar.md && grep -q "nunca termina" .superpowers/minimax/n8n-kopia-r5/pendiente-cesar.md && grep -q "CA privada" .superpowers/minimax/n8n-kopia-r5/pendiente-cesar.md'`. El archivo contiene **como mínimo** las líneas de la lista única de la ronda 8 (Y1); estas dos son las primeras: «healthcheck con la cuenta de la UI contra
`control/sources` (`compose.yaml:99-112`): el contenedor puede quedar `unhealthy`» y «`KOPIA_SERVER_CONTROL_USERNAME`
(`compose.yaml:62`) no la lee Kopia 0.23.1, que lee `KOPIA_SERVER_CONTROL_USER`». No se corrige en este plan.

Arquitecto (10-dic, antes de la ronda 4): la Tarea 1 lleva además un verde (`node --check` y `kit.json` parseable),
porque la regla 4 de `comprobar-entrega.sh` no cuenta un `--rojo` como verde; y el cierre corre `red-team-fuzzer` y
`universal-pattern-detector`, que exige su regla 5 al cambiar `.json`/`.mjs`/`.yml`. Salida 1 de un escáner = hallazgo
alto: si está en un archivo de este plan, corregirlo y volver a correr; si no, `bloqueo.md` y parar.

## Correcciones de la crítica, ronda 6 (Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

Anula el «Sellado forzado (César, 10-dic)» de abajo: el sello de las 16:23 queda obsoleto; este plan necesita otra crítica.

1. (SUPERADO por la ronda 8: la expresión vigente de b) es la de la Tarea 2 y el test literal.) **Falso aviso con subidas en curso (diseño).** Leído por el arquitecto en `v0.23.1`
   (`internal/server/source_manager.go:455-465`): `lastSnapshot` = la instantánea más reciente **incluidas las
   incompletas** (puntos de control); `lastCompleteSnapshot` no se expone en `SourceStatus`
   (`internal/serverapi/serverapi.go:54-62`). La condición b) pasa a
   `={{ !!$json.lastSnapshot?.incomplete && $json.status !== 'UPLOADING' }}` con operador booleano «is true»; el test
   la fija literal. El README lo explica en «Avisos permanentes».
2. El README dice que `umbral_horas` debe superar el intervalo de la política más el tiempo de subida (26 h = diario);
   grep en el rojo y el verde de la Tarea 3.
3. SUPERADO por la ronda 8 (Y1): `pendiente-cesar.md` lleva la lista única de la ronda 8.
4. `Fuentes`: `parameters` cerrados; el test fija sus claves y `options: {}`.
5. `Correo`: `parameters` cerrados, `options` exactamente `{appendAttribution: false}` y `subject`/`text` literales en
   el test.

## Correcciones de la crítica, ronda 7 (Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

1. X1 (test). `Contar` y `Separar fuentes` con `parameters` cerrados (`deepEqual`): un `renameField` u otra opción ya no
   pasa con el correo diciendo «undefined fuentes».
2. X2 (escáneres). Un hallazgo de `red-team-fuzzer` o `universal-pattern-detector` en `n8n/test/workflows.test.mjs` que
   solo apunte a las expresiones regulares de `SECRETOS` es un falso positivo: no se edita el literal; se anota archivo,
   línea y regla en `pendiente-cesar.md` y se continúa. Un hallazgo en cualquier otro archivo de `n8n/` o `.github/` se
   corrige.
3. X3 (**diseño**). Confirmado por el arquitecto en `v0.23.1`: una fuente no local corre `runReadOnly()` y su `status` es
   siempre `REMOTE` (`internal/server/source_manager.go:171-175` y `:230-235`), nunca `UPLOADING`. La excepción de la
   condición b) solo cubre fuentes locales del servidor; en un Repository Server casi todas son remotas, así que una
   subida remota larga con puntos de control avisa mientras dure. Se documenta con la frase literal de «Avisos
   permanentes» y `grep -q REMOTE` en el rojo y el verde de la Tarea 3. Queda abierto si se quiere otro diseño (por ejemplo
   exigir dos resúmenes seguidos): decide César.
4. X4. `grep -qw KOPIA_SERVER_CONTROL_USER` en los tres comandos: `KOPIA_SERVER_CONTROL_USERNAME` ya no lo satisface.
5. X5. El «Sellado forzado» de las 16:23 pasa a «Historial (no normativo)». El resumen de rondas de las líneas 66-91 es
   historial: manda el test literal y las secciones de corrección por ronda.
6. X6. `toEmail` y `fromEmail` de `Correo` fijados literales en el test.

## Decisión de César y correcciones, ronda 8 (Opus, 10-dic) — mandan sobre todo lo anterior

César decidió (10-dic) que **solo se avisa si dos revisiones consecutivas ven la fuente atrasada**, y que una subida
remota larga (status `REMOTE`, nunca `UPLOADING`, ver ronda 7 X3) no debe disparar el aviso. Reemplaza la frase de X3.

1. **Diseño sin estado entre ejecuciones.** La lista blanca de nodos no admite guardar estado fuera de `Remove
   Duplicates`, y en `clase: estado` está prohibido. Se usa que `lastSnapshot` solo avanza: si la misma instantánea ya
   estaba atrasada cuando corrió la revisión anterior (6 h antes, el intervalo de `Cada 6 h`), esa revisión también la vio.
   - b) punto de control sin terminar: avisa solo si su `endTime` tiene más de 6 h. Kopia escribe un punto de control
     cada 45 min durante una subida (`snapshot/upload/upload.go:40` del tag `v0.23.1`, `DefaultCheckpointInterval`,
     leído por el arquitecto el 10-dic), así que una subida remota que avanza nunca deja uno de más de 6 h.
   - c) instantánea vieja: avisa con `umbral_horas` + 6 h (con 26 h, a partir de 32 h).
   - Las expresiones exactas están en la Tarea 2 y en el test literal; el 6 es el intervalo del disparador y el test
     fija ambos.
2. **Excepción declarada: a) sin instantánea avisa desde la primera revisión.** Sin estado no se puede saber si la
   revisión anterior ya la vio. Solo ocurre con una fuente que existe por una política con destino completo y sin
   instantáneas (`syncSourcesLocked`, ver Diagnóstico). Un cliente nuevo que crea su política antes de su primer punto de
   control puede generar un aviso en esos primeros 45 min. El README lo dice y `pendiente-cesar.md` lo anota como
   decisión de César (aceptarlo o pedir estado entre ejecuciones).
3. **Test (rojo antes que verde).** Test nuevo por comportamiento en el literal de la Tarea 1: «respaldo-viejo.json: dos
   revisiones consecutivas; una subida remota larga no avisa». Evalúa las expresiones reales de `Atrasadas` con
   `$now`, `$` y `DateTime` falsos, sin Luxon. Ensayado en seco por el arquitecto: pasa con las expresiones nuevas y falla
   con las de la ronda 7 (subida remota con punto de control de 0,5 h y de 5 h, y completa de 30 h). Su rojo es el de la
   Tarea 2, que ya lo cubre: `--test-name-pattern="respaldo-viejo|CI"` antes de crear `n8n/workflows/`.
4. `pendiente-cesar.md` agrega una tercera línea: «a) sin instantánea avisa desde la primera revisión (sin estado entre
   ejecuciones); decidir si se acepta». El cierre lo comprueba con `grep -q "primera revisión"`.
5. Publicación: la hace el arquitecto, no el constructor (para el constructor sigue «Fuera de alcance»).

## Correcciones de la crítica, ronda 8 (Opus, 10-dic) — mandan sobre todo lo anterior; ante un conflicto, manda el test literal

- Y1. `pendiente-cesar.md`, lista única (como mínimo estas líneas; solo X2 de la ronda 7 puede agregar otras):
  1. «healthcheck con la cuenta de la UI contra `control/sources` (`compose.yaml:99-112`): el contenedor puede quedar `unhealthy`»;
  2. «`KOPIA_SERVER_CONTROL_USERNAME` (`compose.yaml:62`) no la lee Kopia 0.23.1, que lee `KOPIA_SERVER_CONTROL_USER`»;
  3. «a) sin instantánea avisa desde la primera revisión (sin estado entre ejecuciones); decidir si se acepta»;
  4. «una fuente que escribe puntos de control y nunca termina una instantánea no avisa nunca; decidir si se acepta»;
  5. «activar el aviso exige cambiar el certificado de Kopia a una CA privada y reconectar todos los clientes; decidir si se acepta».
  El cierre comprueba las cinco con `grep`.
- Y2. La ronda 6, punto 1, queda SUPERADA: manda la expresión de la Tarea 2 y el test.
- Y3 (**diseño, margen de 6 h**). Medido por el arquitecto en `v0.23.1`: una fuente remota (`runReadOnly`,
  `internal/server/source_manager.go:231-239`) no se refresca sola; su `lastSnapshot` se actualiza solo cuando el
  servidor refresca (`refreshLocked` → `syncSourcesLocked` → `sm.refreshStatus`, `internal/server/server.go:447-472` y
  `:717`), cada `--refresh-interval`, `Default("4h")` (`cli/command_server_start.go:96`). El kit no lo cambia (`compose.yaml`
  sin `refresh-interval`). Retraso máximo visto = 4 h + 45 min = 4 h 45 min < 6 h: el margen de b) se mantiene, con solo
  1 h 15 min de holgura. El README lo dice: si se sube `--refresh-interval` por encima de 5 h, el aviso da falsos positivos.
- Y4. El texto del correo dice lo que filtra (Tarea 2 y test cambiados): sin instantánea, punto de control detenido más de
  6 h o última completa con más de `umbral_horas` + 6 h.
- Y5 (**diseño, ruta sin aviso**). Una fuente que escribe puntos de control cada 45 min y nunca termina (subida inicial de
  varios días, cliente que se reinicia en bucle) no avisa nunca. El README lo dice en «Avisos permanentes» con la frase
  literal «Una fuente que escribe puntos de control y nunca termina una instantánea no avisa.», `grep -q "nunca termina"`
  en el rojo y el verde de la Tarea 3, y línea 4 de Y1 para César.
- Y6. Red: «mismo proyecto de Coolify» pasa a «verificar» con la doc oficial. El SAN del certificado incluye **exactamente
  el host de `url_kopia`**, y ese host tiene que resolver desde el contenedor de n8n (`getent hosts <host>` dentro de él).
  Lo dice el README.
- Y7. Decisión operativa del TLS a César: línea 5 de Y1, comprobada en el cierre.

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `kopia-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

r5.2 (10-dic, carril de cierre): crítica a la medida por Opus (`critica-plan.md`, 11 objeciones), todas incorporadas:
(1) cuenta de control y Basic Auth; (2) endpoint `GET /api/v1/control/sources` confirmado en `server.go:180` de `v0.23.1`;
(3) alcance a clientes remotos confirmado en `syncSourcesLocked` (si no, se descarta); (4) `Filter` OR con
sin-instantánea / incompleta / vieja; (5) correo solo con conteo y enlace; (6) cadena fija y test contra
`alwaysOutputData`; (7) test contra `allowUnauthorizedCerts` y README de red interna y TLS; (8) literal de
`.github/workflows/n8n.yml` con `permissions: contents: read`; (9) regla de `onError` sin contradicción; (10)
`existsSync` para que el rojo de la Tarea 1 sea de aserciones; (11) `umbral_horas` y `url_panel` en Config y la
frecuencia declarada en el README.

r5.4 (10-dic, ronda 3 de Opus, 5 objeciones, incorporadas sin re-sellar: el brief limita a 3 rondas): esqueleto
literal del workflow; contenido del README que exige el test del kit movido a la Tarea 2; condición c) y opciones del
`Filter` por igualdad exacta; prueba manual tras importar (401/403 → usuario de control); CI con `permissions` y
`persist-credentials` comprobados. La contradicción del healthcheck (`compose.yaml:99-112` usa la cuenta de la UI contra
`control/sources`) va al reporte del carril como pendiente de César.

r5.3 (10-dic, ronda 2 de Opus, 9 objeciones, todas incorporadas): `?.` en el `Filter` y condición c) booleana;
usuario de control efectivo `server-control` verificado en `cli/command_server_start.go:109` y
`server_authz_checks.go:75-87` (la variable mal nombrada del kit se reporta a César); TLS por `compose.tls.yaml` en vez
de `--tls-generate-cert-name`; `typeVersion` y parámetros exactos de cada nodo y chequeo de `Config` con assignments;
test propio del kit (cadena, endpoint, Basic Auth, OR, intervalo, umbral numérico, `sources`, conteo); fila literal del
endpoint con `server.go#L180`; `status` sin `omitempty` (`serverapi.go:56`, no hace falta `keepMissing`); efectos
operativos y riesgo de `/metrics` en el README; sección «Alcance en este kit».

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Datos de cliente: no

## Historial (no normativo): sellado forzado de las 16:23, OBSOLETO

Nada de esta sección es instrucción: la anuló la ronda 6 y la reemplaza la ronda 7.

Cinco rondas de crítica Opus (1-3 previas, 4 y 5 en esta tanda). La ronda 5 dejó ocho objeciones, todas corregidas aquí
sin otra ronda (`ARQ_CRITICA_PLAN=0`):

1. `KOPIA_TLS_FINGERPRINT` exigido por el test y no pedido en la Tarea 2: frase propia en la Tarea 2. Menor.
2. Atribución de n8n en el correo: `appendAttribution: false` y su aserción. Resuelta (privacidad).
3. Repositorio sin fuentes: falso positivo; el arquitecto citó `api_sources.go:21-22` del tag (`[]`, no `null`).
4. `pendiente-cesar.md`: no se commitea (`.superpowers/` excluido) y se comprueba en el cierre. Menor.
5. Nombres de IA en commits: regla explícita. Menor.
6. `stickyNote`: prohibida. Menor.
7. Hoja autofirmada con `NODE_EXTRA_CA_CERTS`: CA privada obligatoria, error y remedio en el README, grep en la Tarea 3.
   Resuelta (evita «Ignore SSL Issues»).
8. Rojo de la Tarea 2 igual al de la Tarea 1: acotado con `--test-name-pattern`. Menor.

Ninguna queda abierta. Lo de seguridad (2 y 7) quedó corregido y lo comprueba el test o un grep.

PLAN_LISTO
