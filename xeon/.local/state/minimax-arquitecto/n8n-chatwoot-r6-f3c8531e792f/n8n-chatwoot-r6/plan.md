# Plan — workflows n8n del kit hefesto-atencion-chatwoot-supabase (`n8n-chatwoot-r6`)

> **r6 (10-dic, carril c14):** mismo contenido que `n8n-chatwoot-r5` (sellado el 9-dic con la crítica omitida y nunca
> construido) más tres cambios: (1) worktree NUEVO `/home/cesar/ai-worktrees/n8n-chatwoot-r6`, rama
> `feature/n8n-workflows-r6` desde `origin/develop` = `e4db5e43`, y una **Tarea 0** que trae por cherry-pick los 7
> commits de código de `feature/n8n-workflows` (PR #4), para que `revisar` vea TODO el trabajo n8n (ninguna ronda
> anterior fue revisada); (2) los escáneres `red-team-fuzzer` y `universal-pattern-detector` en la Tarea 4 (r5 no los
> tenía y la compuerta de entrega lo rechazaría); (3) la verificación de autoría solo por trailers. Constructor:
> `implementador-tdd` (Claude Sonnet). Crítica: Opus. Revisión: Claude (`ARQUITECTO_CADENA=claude`). La PR #4 queda
> sustituida por la PR de esta rama (la cierra César).

> 6-dic-2026 (r5: 9-dic; r6: 10-dic). Arquitecto: Claude Opus. Constructor: `implementador-tdd` (Sonnet). Revisión: la del
> encabezado r6 (`ARQUITECTO_CADENA=claude`). Excepción a la cadena global (`copilot,codex,claude,claude-api,minimax`,
> MiniMax construye): decisión de César del 2026-12-10, «cerrar todos los planes de muni y Hefesto solo con Claude
> Opus 5.5 y modelos más baratos» (MiniMax sin cuota ese día). Opus critica y revisa; `implementador-tdd` (Sonnet)
> construye. Fuera de zona sensible (solo `n8n/`), la aprobación de `revisar` es final.
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows-r6` desde `origin/develop` `e4db5e43` (r6).

## Diagnóstico

- Kit: `hefesto-atencion-chatwoot-supabase`. App: Chatwoot v4.18.0-ce + Redis 7.4 + Supabase Postgres. API: REST /api/v1/accounts/{id}, cabecera api_access_token de un usuario con rol agente miembro solo de las bandejas a vigilar (el token de un agente bot no lista conversaciones; verificar); webhooks salientes de cuenta (solo URL, sin cabeceras propias). Evidencia (relevamiento 6-dic): compose.yaml:36; docs/FLUJO-COMERCIAL.md:10.
- `n8n/` no existe en develop: llega con la Tarea 0 (estado de la PR #4 + 3 commits locales). Medido el 10-dic
  corriendo el test literal de la Tarea 1 sobre eso: fallan 6 pruebas (`forma importable` en los dos workflows por
  falta de `saveDataErrorExecution`; `fromEmail` = `Config.aviso_de` en los dos; `sin-respuesta.json` con `Remove
  Duplicates` entre ejecuciones en un aviso de clase `estado`; README sin `EXECUTIONS_DATA_MAX_AGE=<horas>`).
  CI: `ci.yml` ya trae `setup-node@v4`, Node 22 y `node --test` tras la Tarea 0. Re-medido el 10-dic (ronda 3)
  con el test literal corregido (la prueba de CI busca `node --test n8n/test/workflows.test.mjs`, SIN
  `--test-reporter=tap`, que es la forma exacta de `ci.yml:18`; el `tap` va solo en los comandos de `verificar.sh`):
  `# tests 26`, `# fail 6`, las 6 de arriba (`not ok` 2, 8, 13, 19, 21, 24); la de CI pasa.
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
  --test` (en r6 la CI ya viene con la Tarea 0 y no se toca). Además: el HTTP usa solo la credencial `chatwoot-api` y sin auth en la query, y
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
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí: `sin-respuesta.json` pasa a resumen periódico (sin `Remove Duplicates`): lista las conversaciones abiertas que llevan más de `umbral_horas` esperando. `conversacion-nueva.json` sigue con id creciente.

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `chatwoot-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `chatwoot-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `chatwoot-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Crítica r6 ronda 3 (Opus, 10-dic)

4 objeciones aplicadas: prueba de CI del test literal sin `--test-reporter=tap` (la ronda 2 lo había metido por
error en el literal) y cifras re-medidas (1); retención en columna 0 (2); ediciones del README de la Tarea 3 por
contenido, de abajo hacia arriba (3); verde de la Tarea 0 no vacío: 7 commits y nada fuera de `n8n/` y `.github/` (4).

## Tarea 0 — Traer el trabajo n8n existente (cherry-pick, sin cambios)

`<wt>` = `/home/cesar/ai-worktrees/n8n-chatwoot-r6`. Todos los comandos con `git -C <wt>` o `env -C <wt>` (un hook
bloquea `cd`); `verificar.sh` siempre con cwd = `<wt>`: `env -C <wt> bash ~/.claude/…/verificar.sh …`.

Commits de código de `feature/n8n-workflows` (medido con `git show --name-only`; se omiten los 4 de planes
`d6c7a67 4b0c459 3ea1c74 7117291` y `812e489`, que solo tocan `.superpowers/`, ignorado en develop):
`c34d459` (`n8n/kit.json`, `n8n/test/workflows.test.mjs`), `2b040ba` (`n8n/README.md`, `n8n/workflows/conversacion-nueva.json`,
`n8n/workflows/sin-respuesta.json`), `7a7d108` (`.github/workflows/ci.yml`, `n8n/README.md`), `fdb9711` (`n8n/README.md`),
`61723d0` (`n8n/test/workflows.test.mjs`), `a824bbc` (los dos workflows), `31c9c1e` (`n8n/README.md`).

**Pasos**
1. `git -C <wt> cherry-pick -x c34d459 2b040ba 7a7d108 fdb9711 61723d0 a824bbc 31c9c1e`. Si hay conflicto:
   `git -C <wt> cherry-pick --abort`, `bloqueo.md` y PARAR.
2. Verde: el test de contrato que trae `61723d0` pasa sobre lo traído (es el estado de la PR #4 más sus 3 commits
   locales).

**Verificación**
```bash
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 0 'node --test --test-reporter=tap n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 0 'bash -c "test -z \"$(git ls-files .superpowers)\""'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 0 'bash -c "! git log e4db5e43..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|🤖|noreply@anthropic\""'
```
Y, para que el verde no pase en vacío (entraron exactamente los 7 commits y nada fuera de `n8n/` y `.github/`):
```bash
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 0 'bash -c "test \"\$(git rev-list --count e4db5e43..HEAD)\" = 7 && git diff --quiet e4db5e43 HEAD -- . \":!n8n\" \":!.github\""'
```
Si el chequeo de `.superpowers`, el de autoría o este fallan: `bloqueo.md` con la salida y PARAR (no se reescriben
commits).
Si el primer verde sale ≠ 0, NO sigas con la Tarea 1: `bloqueo.md` con la salida y PARAR (lo traído no cumple su
propio test).

**Commit**: los 7 del cherry-pick.

A partir de aquí rige «Si `n8n/` ya existe en la rama (kit ya construido), no rehagas lo hecho» de «Estado previo»,
con una excepción explícita: **la Tarea 1 sobrescribe `n8n/kit.json` con su literal** (agrega `clase` y cambia la
descripción de `sin-respuesta`); la regla de «únicos cambios permitidos a `kit.json`» rige desde la Tarea 2.

## Tarea 1 — Contrato: `kit.json` y test

Sobrescribir `n8n/kit.json` (existe tras la Tarea 0) con este literal:

```json
{
  "kit": "hefesto-atencion-chatwoot-supabase",
  "app": "Chatwoot v4.18.0-ce + Redis 7.4 + Supabase Postgres",
  "credenciales": [
    "chatwoot-api",
    "chatwoot-smtp"
  ],
  "workflows": [
    {
      "archivo": "conversacion-nueva.json",
      "tipo": "aviso",
      "clase": "nuevo",
      "descripcion": "cron cada 5 min -> correo al equipo con id de conversación, inbox y enlace; nunca el texto. Sin nodo Webhook: Chatwoot solo admite URL sin cabecera (citar la doc)"
    },
    {
      "archivo": "sin-respuesta.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron cada 2 horas -> un solo correo resumen con el conteo, los ids y el enlace a las conversaciones abiertas; ninguno si no hay"
    }
  ]
}
```

Sobrescribir `n8n/test/workflows.test.mjs` (existe tras la Tarea 0) con este literal, completo (no fusionarlo con el anterior):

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
    if (meta(archivo).clase === 'estado') {
      const w = leer(archivo);
      const agregados = w.nodes.filter((x) => x.type === 'n8n-nodes-base.aggregate').map((x) => x.name);
      assert.ok(agregados.length > 0, 'clase «estado»: el resumen pasa por un Aggregate (un correo por corrida, no uno por ítem)');
      const inicio = w.nodes.filter((x) => DISPARADOR.test(x.type)).map((x) => x.name);
      const sinAgregar = alcanzables(w, inicio, new Set(agregados));
      for (const c of w.nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
        assert.ok(!sinAgregar.has(c.name), `${c.name}: el correo se alcanza sin pasar por un Aggregate`);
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

Verificación: el rojo y, después, un comando normal que confirma que falla por las causas medidas (no por un error
de copia):

```bash
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 1 --rojo 'node --test --test-reporter=tap n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 1 'bash -c "out=\$(node --test --test-reporter=tap n8n/test/workflows.test.mjs 2>&1); grep -qE \"not ok.*sin-respuesta.json: Remove Duplicates\" <<<\"\$out\" && grep -qE \"not ok.*forma importable\" <<<\"\$out\""'
```
Commit de la Tarea 1: `test(n8n): el contrato exige clase por aviso, resumen agregado y retención de errores` con
`n8n/kit.json n8n/test/workflows.test.mjs`.

## Tarea 2 — Workflows y CI

- `n8n/workflows/conversacion-nueva.json` (aviso): cron cada 5 min -> Config -> GET /api/v1/accounts/{account_id}/conversations?status=all&assignee_type=all paginado por page con tope (verificar status=all y forma data.payload en la doc v4.18) -> Split Out data.payload -> Filter created_at (epoch s) dentro de ventana_min -> Remove Duplicates por id -> correo al equipo con id de conversación, inbox y enlace; nunca el texto. Sin nodo Webhook: Chatwoot solo admite URL sin cabecera (citar la doc).
- `n8n/workflows/sin-respuesta.json` (aviso): cron cada 2 horas -> Config -> GET conversations status=open&assignee_type=all paginado con tope -> Split Out data.payload -> Filter waiting_since > 0 y DateTime.fromSeconds(waiting_since) anterior a ahora menos umbral_horas de Config (verificar unidad) -> `Juntar ids` (Aggregate) -> un solo correo de resumen (ver «Cambios exactos»).

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador, sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios) y usa `HTTP Request` con la credencial `chatwoot-api` (tipo según la autenticación de la API: header,
básica o bearer). Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

En esta tarea se **edita** (no se crea: llega con la Tarea 0) `n8n/README.md`; el README debe tener la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI: `ci.yml` ya cumple tras la Tarea 0 (líneas 15-18: `setup-node@v4`, Node 22, `node --test`). **No lo toques.** Si
la prueba de CI del test falla, `bloqueo.md` y PARAR.

**Cambios exactos sobre lo traído por la Tarea 0 (r6):**
- Los dos workflows: `settings.saveDataErrorExecution: "none"`; en `Config` renombrar el campo `aviso_de` a
  `remitente` (mismo valor) y en el correo `fromEmail: "={{ $('Config').first().json.remitente }}"`.
- `sin-respuesta.json` (clase `estado`):
  - el disparador se renombra de `Cada 30 minutos` a `Cada 2 horas` y su `parameters.rule.interval` pasa a ser
    exactamente `[{"field": "hours", "hoursInterval": 2}]` (mismo `typeVersion` 1.2);
  - se **quita** el nodo `Quitar avisos ya enviados` (Remove Duplicates) y su clave en `connections`;
  - tras `Solo las que esperan más que el umbral` va `Juntar ids` (`n8n-nodes-base.aggregate`, `typeVersion: 1`,
    `parameters: {"fieldsToAggregate": {"fieldToAggregate": [{"fieldToAggregate": "id", "renameField": true,
    "outputFieldName": "ids"}]}, "options": {}}`, sin `alwaysOutputData`: con cero conversaciones no se ejecuta y no
    hay correo) → `Avisar por correo`;
  - `connections` queda: `Cada 2 horas` → `Config` → `Listar conversaciones` → `Separar conversaciones` →
    `Conservar solo ids y fechas` → `Solo las que esperan más que el umbral` → `Juntar ids` → `Avisar por correo`
    (la clave `Cada 30 minutos` desaparece; ninguna clave de `connections` nombra un nodo inexistente);
  - correo: asunto `=Conversaciones sin respuesta: {{ $json.ids.length }}`; texto
    `={{ $json.ids.length }} conversaciones llevan más de {{ $('Config').first().json.umbral_horas }} horas sin respuesta: {{ $json.ids.join(', ') }}.\nÁbrelas en el panel: {{ $('Config').first().json.chatwoot_url }}/app/accounts/{{ $('Config').first().json.account_id }}/conversations`.
    Nada de `inbox_id` ni de otro campo por conversación en el correo.
- `conversacion-nueva.json`: solo los dos cambios del primer punto.
- `n8n/README.md` (lo que el test exige en esta tarea; números de línea del README traído por la Tarea 0):
  - en la tabla de nodos (`:58-66`), después de la fila de `n8n-nodes-base.removeDuplicates`, la fila literal
    ``| `n8n-nodes-base.aggregate` | 1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.aggregate/ |``
    (la fila de `removeDuplicates` se queda: `conversacion-nueva` lo sigue usando);
  - en `:12-13`, `Remove Duplicates `2`, Set `3.4`` pasa a ``Remove Duplicates `2`, Aggregate `1`, Set `3.4``
    (evidencia: `n8n-nodes-base@1.64.0`, `dist/nodes/Transform/Aggregate/Aggregate.node.js:21` declara `version: 1`,
    medido por el arquitecto el 10-dic en el paquete publicado);
  - la sección `## Retención de ejecuciones` (`:94-98`, el párrafo entero bajo el título) se reemplaza por este literal
    (el bloque de código es parte del README). Pégalo SIN la sangría de 4 espacios de este plan: en el README todas
    sus líneas empiezan en la columna 0 (el `grep -qE "^EXECUTIONS_DATA_MAX_AGE=[0-9]+"` de la Tarea 3 lo exige):

    ````
    Los workflows no guardan ejecuciones exitosas (`saveDataSuccessExecution: none`) ni con error
    (`saveDataErrorExecution: none`). Si el cliente activa temporalmente «Save failed production executions» para
    depurar, esas ejecuciones sí pueden contener datos de conversaciones: mientras esté activa, el n8n del cliente
    debe tener

    ```
    EXECUTIONS_DATA_PRUNE=true
    EXECUTIONS_DATA_MAX_AGE=168
    ```

    (168 horas = 7 días como máximo) y la opción se vuelve a apagar al terminar de depurar.
    Fuente: https://docs.n8n.io/hosting/configuration/environment-variables/executions/
    ````

Comprobado el 10-dic: aplicando exactamente estos cambios de workflows y las dos ediciones del README que el test
mira (fila `aggregate` y `EXECUTIONS_DATA_MAX_AGE=168`) sobre lo traído por la Tarea 0, el test literal de la Tarea 1
pasa entero (26/26). La corrección de la ronda 3 solo cambia la prueba de CI, que ya pasa sobre lo traído y que
ninguna tarea toca (`ci.yml` no cambia), así que la cifra se mantiene.

Verificación:

```bash
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 2 'node --test --test-reporter=tap n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 2 'python3 -c "import json; w = json.load(open(\"n8n/workflows/sin-respuesta.json\")); t = [n for n in w[\"nodes\"] if n[\"name\"] == \"Cada 2 horas\"][0]; assert t[\"parameters\"][\"rule\"][\"interval\"] == [{\"field\": \"hours\", \"hoursInterval\": 2}]; e = [n for n in w[\"nodes\"] if n[\"type\"] == \"n8n-nodes-base.emailSend\"][0]; assert \"inbox_id\" not in json.dumps(e[\"parameters\"]); assert not any(n[\"type\"] == \"n8n-nodes-base.removeDuplicates\" for n in w[\"nodes\"]); assert set(w[\"connections\"]) <= {n[\"name\"] for n in w[\"nodes\"]}; assert \"Cada 30 minutos\" not in w[\"connections\"]"'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 2 'bash -c "! grep -q aviso_de n8n/workflows/*.json && grep -q \"\\\"name\\\": \\\"remitente\\\"\" n8n/workflows/conversacion-nueva.json && grep -q \"\\\"name\\\": \\\"remitente\\\"\" n8n/workflows/sin-respuesta.json"'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 2 'python3 -c "import json; w = json.load(open(\"n8n/workflows/sin-respuesta.json\")); n = {x[\"name\"]: x for x in w[\"nodes\"]}; a = n[\"Juntar ids\"]; assert a[\"type\"] == \"n8n-nodes-base.aggregate\" and a[\"typeVersion\"] == 1 and not a.get(\"alwaysOutputData\"); assert a[\"parameters\"][\"fieldsToAggregate\"][\"fieldToAggregate\"] == [{\"fieldToAggregate\": \"id\", \"renameField\": True, \"outputFieldName\": \"ids\"}]; cad = [\"Cada 2 horas\", \"Config\", \"Listar conversaciones\", \"Separar conversaciones\", \"Conservar solo ids y fechas\", \"Solo las que esperan más que el umbral\", \"Juntar ids\", \"Avisar por correo\"]; assert set(n) == set(cad); assert all([c[\"node\"] for c in w[\"connections\"][o][\"main\"][0]] == [d] for o, d in zip(cad, cad[1:])); e = n[\"Avisar por correo\"][\"parameters\"]; assert e[\"subject\"] == \"=Conversaciones sin respuesta: {{ \$json.ids.length }}\"; assert \"{{ \$json.ids.join(\" in e[\"text\"]"'
```

(El último comando fija `Juntar ids` —tipo, `typeVersion` 1, sin `alwaysOutputData`, `renameField` y `outputFieldName: ids`—,
la cadena completa de nodos en orden y el asunto/texto con `$json.ids`. Probado por el arquitecto el 10-dic sobre lo
traído por la Tarea 0 con estos cambios aplicados: sale 0; con `renameField: false`, 1. El `\$json` del comando
es a propósito: `verificar.sh` lo pasa por `bash -c` y sin la barra bash lo vaciaría.)

Si el `grep` de `remitente` falla solo por el espaciado del JSON (p. ej. `"name":"remitente"` sin espacio), no cambies
el JSON a mano para que case: formatea el archivo con `python3 -m json.tool --indent 2` (el mismo formato que trae la
Tarea 0) y vuelve a correrlo sin registrar; si aún falla, `bloqueo.md` y PARAR.

Commit de la Tarea 2: `fix(n8n): sin-respuesta pasa a resumen agregado y no se guardan ejecuciones con error` con
`n8n/workflows/conversacion-nueva.json n8n/workflows/sin-respuesta.json n8n/README.md`
(`git -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 commit --only -m '<mensaje>' -- <rutas>`).

## Tarea 3 — README

**Cambios exactos sobre `n8n/README.md`** (los números de línea son los del README traído por la Tarea 0 y solo
orientan: la Tarea 2 ya añadió una fila y los reemplazos corren las líneas. Ubica cada edición por su CONTENIDO —
la fila que empieza con ``| `sin-respuesta.json` |``; la línea que contiene «Con más de unas 500 conversaciones»; el
párrafo desde «`Remove Duplicates` usa siempre» hasta «en orden de antigüedad).»; el párrafo bajo
``## Qué reemplazar en `Config` de cada workflow`` — y aplícalas de abajo hacia arriba. La fila `aggregate`,
`Aggregate 1` y la retención ya se hicieron en la Tarea 2 y no se repiten):
- `:21`, la fila de `sin-respuesta.json` completa, literal:
  ``| `sin-respuesta.json` | cada 2 horas → lista conversaciones `open` → deja las con `waiting_since > 0` y más antiguas que `umbral_horas` → junta sus ids (`Aggregate`) → un solo correo de resumen con el conteo, los ids y el enlace al panel (sin deduplicar: repite las que sigan esperando) |``
- `:47-53` (desde «`Remove Duplicates` usa siempre…» hasta «…en orden de antigüedad).») se reemplaza por, literal:
  ```
  `Remove Duplicates` (solo en `conversacion-nueva`) usa el modo de **un solo valor guardado**
  `removeItemsUpToStoredIncrementalKey`, nunca «Value Is New» (`removeItemsWithAlreadySeenKeyValues`, el default): en
  n8n < 2.49 ese modo guarda un historial acotado por `historySize` (10.000) y, una vez lleno, **todas** las
  ejecuciones fallan con «exceeds the maximum history size» (revisado en `RemoveDuplicatesV2.node.js` de
  `n8n-nodes-base` 1.64.0 a 2.48.5; corregido en 2.49.0 y 3.2.1). El modo incremental existe desde 1.64.
  `sin-respuesta` no deduplica: es un resumen periódico, cada 2 horas, de lo que sigue esperando.
  ```
  (`:54`, «Para reiniciar el estado…», se queda.)
- `:40`, al final de la línea «Con más de unas 500 conversaciones…» (va sangrada con 2 espacios; la sangría se
  conserva), agregar, tras un espacio, la frase literal:
  `Si la consulta llena las 20 páginas (`maxRequests`), el resumen de `sin-respuesta` puede estar incompleto: filtrar por `inbox_id` o subir `maxRequests` (hasta 50).`
- `:82-84` (el párrafo de «Qué reemplazar en `Config`») se reemplaza por, literal:
  ```
  `chatwoot_url` (URL base de Chatwoot, `https://REEMPLAZAR-chatwoot.example.cl`), `account_id`, `aviso_para`
  (destinatario) y `remitente`, ambos `REEMPLAZAR@example.cl`. `aviso_para` debe ser un buzón interno del equipo (no
  externo): el resumen de `sin-respuesta` repite cada 2 horas los mismos ids y los enlaces solo sirven a quien tenga
  sesión en el panel. Además: `ventana_min` en `conversacion-nueva` (debe ser mayor que el intervalo del cron, 5 min) y
  `umbral_horas` en `sin-respuesta`.
  ```
- La línea que empieza con `3. Ejecutar a mano una vez` (sección «Después de importar», `:91-92` del README traído;
  dice que la primera corrida «guarda el último valor de `Remove Duplicates`», falso para `sin-respuesta` tras la
  Tarea 2) se reemplaza, con su segunda línea, por este literal (la segunda línea con 3 espacios de sangría):
  ```
  3. Ejecutar a mano una vez: en `conversacion-nueva` la primera corrida solo avisa lo que cae en la ventana y guarda el último valor de
     `Remove Duplicates`; `sin-respuesta` manda el resumen si ya hay conversaciones esperando. Activar.
  ```
  (en el README empieza en la columna 0, sin la sangría de 2 espacios de este plan).
- Nada más cambia en el README.

Verificación:

```bash
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 3 'node --test --test-reporter=tap n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 3 'bash -c "! grep -q removeItemsUpToStoredDate n8n/README.md && ! grep -q aviso_de n8n/README.md && grep -q n8n-nodes-base.aggregate n8n/README.md && grep -qE \"^EXECUTIONS_DATA_MAX_AGE=[0-9]+\" n8n/README.md && grep -qi incompleto n8n/README.md && grep -q \"cada 2 horas\" n8n/README.md && grep -q \"(solo en .conversacion-nueva.)\" n8n/README.md && ! grep -q \"Los modos incremental y de fecha\" n8n/README.md && grep -q \"buzón interno\" n8n/README.md && grep -q \"manda el resumen si ya hay\" n8n/README.md && ! grep -q \"cada 30 min\" n8n/README.md"'
```

Commit de la Tarea 3: `docs(n8n): README alineado con el resumen periódico y la retención` con `n8n/README.md`
(`git -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 commit --only -m '<mensaje>' -- n8n/README.md`).

## Tarea 4 — Cierre local

```bash
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 final 'node --test --test-reporter=tap n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 final 'bash -c "! git log e4db5e43..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|🤖|noreply@anthropic\""'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 final 'red-team-fuzzer --base e4db5e43 .'
# --base existe: comprobado el 10-dic en `--help` de /usr/local/bin/red-team-fuzzer y universal-pattern-detector.
env -C /home/cesar/ai-worktrees/n8n-chatwoot-r6 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-chatwoot-r6 final 'universal-pattern-detector --with-semgrep --base e4db5e43 .'
```
Si el chequeo de autoría o el de árbol limpio sale ≠ 0, o un escáner sale con cualquier código distinto de 0 (1 =
hallazgo alto, 2 = error de ejecución, por ejemplo semgrep ausente): `bloqueo.md` con la salida y PARAR. No
se reescriben commits ni se tocan archivos fuera de `n8n/`.

## Crítica r6 (Opus, 10-dic)

- Ronda 1: objeciones incorporadas antes de la ronda 2.
- Ronda 2 (9 objeciones), todas aplicadas: (1) README de la Tarea 2 con la fila `aggregate` y
  `EXECUTIONS_DATA_MAX_AGE=168` literales, «se edita» y no «se crea»; (2) `--test-reporter=tap` en todo `node --test`
  (Node local 22.23.4); (3) intervalo exacto, `inbox_id`, `connections` y `remitente` verificados con `python3`/`grep`;
  (4) greps de la Tarea 3 que solo pasan con el cambio (`incompleto`, `cada 2 horas`, `saveDataErrorExecution`,
  `buzón interno`, sin `cada 30 min`); (5) retención y `Aggregate 1` con texto literal y evidencia del paquete;
  (6) commits con mensaje y rutas en las Tareas 2 y 3; (7) «Sobrescribir `kit.json`» y la CI ya no pasa a la Tarea 2;
  (8) excepción de cadena con la decisión de César fechada; (9) `aviso_para` como buzón interno, verificado.

- Ronda 3 (4 objeciones), aplicadas: prueba de CI sin `tap` y cifras re-medidas; retención en columna 0; README por
  contenido; Tarea 0 no vacía.
- Ronda 4 (5 objeciones), aplicadas: `Juntar ids`, cadena y correo verificados con `python3` (con `\$json`, probado)
  (1); descripción de `sin-respuesta` alineada con los cambios exactos (2); «Sobrescribir» el test (3); greps de la
  Tarea 3 que solo pasan con su cambio (4); qué hacer si falla un chequeo de la Tarea 4 (5).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las 2 objeciones de la ronda 5 se aplicaron: (1) qué hacer ante cualquier salida ≠ 0
de los escáneres (incluido el 2 de error) y del chequeo de `.superpowers` de la Tarea 0; (2) el ítem 3 de «Después
de importar» del README alineado con `sin-respuesta` sin deduplicación, con su `grep`. No queda ninguna objeción
pendiente; se sella sin una sexta ronda por la regla de César (máximo 5).

## Fuera de alcance

- Si un test de aceptación resulta contradictorio con las reglas o con otro test, **parar y escribir `bloqueo.md`**;
  no se cambia el test para que pase. Prohibido `docker`, `git reset --hard`, `git stash`, `--no-verify`, `*_OMITIR`.
- La compuerta de entrega agrupa por par (tarea, comando) e ignora los `--rojo`: no registres como normal un comando
  que esperes que falle.
- La PR #4 (`feature/n8n-workflows`) y su rama no se tocan; push y PR de esta rama los hace el arquitecto.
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

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Datos de cliente: no

PLAN_LISTO
