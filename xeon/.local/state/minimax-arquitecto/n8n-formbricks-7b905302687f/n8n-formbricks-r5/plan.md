# Plan — workflows n8n del kit hefesto-formularios-formbricks (`n8n-formbricks-r5`)

> 6-dic-2026 (r5: 10-dic). Arquitecto: Claude Opus. Constructor: implementador-tdd (Sonnet). Revisor: Claude Opus (`ARQUITECTO_CADENA=claude`, 10-dic).
> Tanda A de n8n (avisos y sincronizaciones; **sin cobros**). Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows` desde `origin/main` `24235ca`; **la PR va a
> `develop`**, así que la Tarea 0 trae `hefesto/develop` a la rama.
> **r5.2 (10-dic, carril c06, arquitecto Opus):** completa r5.1 con lo medido hoy: base `develop`, decisión cerrada
> del webhook de Formbricks (sondeo, ver Diagnóstico), `kit.json` final, CI exacta, commits literales y tarea final.
> La crítica la hace Opus vía `sellar` (César, 10-dic: solo Claude); ya no se espera a Codex.

## Diagnóstico

- Kit: `hefesto-formularios-formbricks`. App: Formbricks 6.0.2. API: Management API, cabecera x-api-key; webhooks por encuesta. Evidencia: imagen `ghcr.io/formbricks/formbricks:6.0.2` en `compose.yaml:134` (rama) / `:136` (develop).
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.

### Medido hoy (10-dic)

- `git rev-list --left-right --count hefesto/develop...HEAD` → `5 2`: `develop` tiene 5 commits que la rama no
  (PR #5 «Integración del kit», `a884b4d`, y `a30fed9`); la rama tiene 2 que `develop` no (`24235ca`, merge de
  release en `main`, y `ed6b609` «docs(plan)»). `git merge-tree --write-tree hefesto/develop HEAD` → sin conflictos.
- `ed6b609` versiona `.superpowers/minimax/n8n-formbricks/plan.md`: los planes internos no van al producto (regla
  vigente en los repos de Hefesto); la Tarea 0 lo saca del índice y agrega `.superpowers/` a `.gitignore`.
  `git show hefesto/develop:.gitignore | grep -n superpowers` → vacío (hoy no se ignora).
- CI de `develop` (`git show hefesto/develop:.github/workflows/ci.yml`): primer job `validar`, primer paso
  `- name: Repositorio` / `uses: actions/checkout@v4` / `with:` / `fetch-depth: 0` (líneas 30-33); el siguiente
  paso es `- name: Instalar herramientas`. No hay `setup-node` ni `node --test`.
- **Webhook de Formbricks (decisión cerrada):** la doc oficial
  (https://formbricks.com/docs/platform/features/integrations/webhooks, sección «Webhook Security with Standard
  Webhooks») dice que cada webhook lleva solo `webhook-id`, `webhook-timestamp` y `webhook-signature` (HMAC-SHA256
  sobre el cuerpo crudo con el secreto `whsec_…`). **No** permite cabecera propia ni Basic Auth. Sin nodo Code, n8n no
  verifica ese HMAC → regla «Webhooks entrantes» 2: el workflow pasa a **sondeo**.
- **API de sondeo:** `GET /api/v2/management/responses` (doc:
  https://formbricks.com/docs/api-v2-reference/management-api--responses/get-responses), cabecera `x-api-key`,
  query `limit` (1..250), `skip`, `sortBy` (`createdAt|updatedAt`), `order`, `startDate`, `endDate`,
  `filterDateField` (`createdAt|updatedAt`), `surveyId`. Respuesta `{ "data": [ { "id": "<string>", "finished":
  true, "surveyId", "updatedAt", "contactId", "data", "meta", "contactAttributes", … } ], "meta": { "total", "limit",
  "offset" } }`. El `id` es un **string** (cuid), no numérico creciente → `clase: estado` (resumen periódico, sin
  `Remove Duplicates` entre ejecuciones). La v1 (`/api/v1/management/responses`) no documenta filtro por fecha: no
  se usa. El constructor confirma que la v2 existe en 6.0.2 citando en el README la URL exacta del archivo de ruta en
  el tag (`https://github.com/formbricks/formbricks/blob/v6.0.2/apps/web/…/api/v2/management/responses/…`) y el tipo y
  alcance de la API key en 6.0.2 (solo lectura, un entorno). Si no la encuentra, el workflow **no** se construye:
  `bloqueo.md` con lo buscado.
- Pendientes comunes de `~/ai-worktrees/_carriles/n8n/pendientes-r6.md` que aplican a este kit: (a) la descripción
  de `kit.json` no contradice las reglas (queda escrita abajo, ya conforme); (b) conteo con tope de paginación → el
  correo dice «al menos N» si se llegó al tope; (c) la Tarea 2 exige HTTP/credencial `-api` solo si el workflow
  consulta la API (ya en r5.1). Formbricks no tiene pendientes propios en ese archivo.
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
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `formbricks-api` y sin auth en la query, y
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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `formbricks-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `formbricks-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `formbricks-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Entorno de revisión (decisión de César, 10-dic: «solo Claude Opus + modelos baratos»)

```bash
export ARQ_CRITICOS=opus            # crítica del plan en sellar
export ARQUITECTO_CADENA=claude     # revisar / confirmar
```

Constructor: subagente Sonnet de Claude Code con estas reglas (no MiniMax, no Codex). El constructor no corre
`revisar` ni `sellar`: lo hace el arquitecto.

## Reglas para el constructor

- Trabaja en `/home/cesar/ai-worktrees/n8n-formbricks` con `git -C` (sin `cd`). Tareas en orden 0 → 1 → 2 → 3 → final.
- TDD: en la Tarea 1 el **rojo primero** con `verificar.sh n8n-formbricks-r5 1 --rojo '…'`; después el verde.
  Toda verificación se registra con `verificar.sh` (nunca `tee` ni edición de `verificacion.txt`, que es de solo anexar).
- Un commit por tarea con `git -C /home/cesar/ai-worktrees/n8n-formbricks -c core.fsmonitor=false commit --only -m
  "<mensaje literal de la tarea>" -- <rutas>` (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA.
- Prohibido: `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`, Docker/podman, `gh`, push,
  `git reset --hard`, rebase, borrar ramas o worktrees, editar el test literal de la Tarea 1.
- Si un test del plan es contradictorio o imposible de cumplir con la doc oficial, **parar**, escribir `bloqueo.md`
  en `.superpowers/minimax/n8n-formbricks-r5/` con el motivo exacto y reportar; no reinterpretar el test.

## Tarea 0 — Base `develop` y planes fuera del producto

**Pasos**
1. `git -C /home/cesar/ai-worktrees/n8n-formbricks fetch hefesto develop`. Si falla (sin agente SSH), usar
   `git -C … fetch origin develop` (mismo repo por HTTPS) y comprobar `git -C … rev-parse origin/develop` =
   `git -C … rev-parse hefesto/develop`; si difieren o ambos fallan, parar con `bloqueo.md`. En el resto del plan,
   `hefesto/develop` se lee como la ref que haya funcionado.
2. `git -C /home/cesar/ai-worktrees/n8n-formbricks merge --no-ff --no-edit hefesto/develop` (sin conflictos según
   `merge-tree`; si aparece uno, parar con `bloqueo.md`). Motivo: la PR va a `develop` y la CI del test vive en el
   `ci.yml` de `develop`.
3. Listar lo versionado bajo `.superpowers/` (`git -C … ls-files -- .superpowers`; hoy solo
   `.superpowers/minimax/n8n-formbricks/plan.md`, y `develop` no trae ninguno: `git ls-tree -r --name-only
   hefesto/develop | grep -c superpowers` → 0) y sacarlo todo del índice sin borrarlo del disco:
   `git -C /home/cesar/ai-worktrees/n8n-formbricks rm -r --cached -- .superpowers`.
4. Agregar al final de `.gitignore` la línea literal `.superpowers/` (los planes internos no se versionan).
5. `git -C … add -- .gitignore`; luego `git -C … diff --cached --name-only` debe listar solo `.gitignore` y lo que
   listó el paso 3 (si lista otra cosa, parar con `bloqueo.md`); luego
   `git -C … -c core.fsmonitor=false commit -m "chore: los planes internos no se versionan en el kit"` **sin
   `--only` y sin rutas**. Es la **única excepción** a la regla de `--only`: `commit --only -- <ruta>` vuelve a tomar
   el archivo del disco y deshace el `rm --cached` (regla ya registrada: «`--only` no sirve para un borrado del índice
   si el archivo sigue en disco»).
6. El plan queda en la historia de `ed6b609`: es el remedio vigente acordado para Hefesto (`git rm --cached` + commit
   y merge normal, nunca squash, decisión de César). El constructor no reescribe historia.
7. Medido hoy: `git log -1 --format=%B ed6b609 | grep -iE "co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini"` →
   sin coincidencias (el mensaje es «docs(plan): workflows n8n del kit / Tanda A: …»), así que el filtro de autoría
   de la tarea final no tropieza con ese commit. Si al correrlo hay coincidencia, parar con `bloqueo.md`.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 0 'bash -c "git merge-base --is-ancestor hefesto/develop HEAD && ! git ls-files --error-unmatch .superpowers >/dev/null 2>&1 && grep -qx \".superpowers/\" .gitignore"'
```

Salida esperada: exit 0.

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal; ya resuelto el webhook → sondeo y `clase: estado`, sin credencial de webhook):

```json
{
  "kit": "hefesto-formularios-formbricks",
  "app": "Formbricks 6.0.2",
  "credenciales": [
    "formbricks-api",
    "formbricks-smtp"
  ],
  "workflows": [
    {
      "archivo": "resumen-respuestas.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "resumen diario por sondeo de GET /api/v2/management/responses (ventana de 24 h por updatedAt, solo finished): correo con el conteo, los ids de respuesta y el enlace al panel; nunca el contenido ni el contacto"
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
  // La sangría se mide en el guion del paso que contiene la línea (el checkout puede escribirse «- name:» + «uses:»).
  const inicioPaso = (k) => { while (k >= 0 && !/^\s*-\s/.test(l[k])) k--; return k; };
  const paso = sangria(l[inicioPaso(checkout)]);
  for (const k of [setup, corre]) assert.equal(sangria(l[inicioPaso(k)]), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
```

Crear también `n8n/test/formbricks.test.mjs` (literal; contrato propio de este kit, que la plantilla no cubre):

```js
// Contrato propio del kit Formbricks: la lógica del resumen diario (ventana, filtro, topes, cadena de nodos).
// Corre con `node --test n8n/test/formbricks.test.mjs`, sin dependencias.
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { join, dirname } from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = join(dirname(fileURLToPath(import.meta.url)), '..');
const w = JSON.parse(readFileSync(join(raiz, 'workflows', 'resumen-respuestas.json'), 'utf8'));
const nodo = (nombre) => {
  const n = w.nodes.find((x) => x.name === nombre);
  assert.ok(n, `falta el nodo «${nombre}»`);
  return n;
};
const config = () => Object.fromEntries(nodo('Config').parameters.assignments.assignments.map((a) => [a.name, a.value]));

test('cadena exacta de nodos y tipos', () => {
  const cadena = [
    ['Cada día', 'scheduleTrigger', 1.2],
    ['Config', 'set', 3.4],
    ['Respuestas de la ventana', 'httpRequest', 4.2],
    ['Separar respuestas', 'splitOut', 1],
    ['Solo terminadas', 'filter', 2.2],
    ['Primeros ids', 'limit', 1],
    ['Juntar ids', 'aggregate', 1],
    ['Correo resumen', 'emailSend', 2.1],
  ];
  assert.deepEqual(w.nodes.filter((n) => n.type !== 'n8n-nodes-base.stickyNote').map((n) => n.name).sort(), cadena.map((c) => c[0]).sort());
  for (const [nombre, tipo, version] of cadena) {
    const n = nodo(nombre);
    assert.equal(n.type, `n8n-nodes-base.${tipo}`, `${nombre}: tipo`);
    assert.equal(n.typeVersion, version, `${nombre}: typeVersion`);
  }
  for (let i = 0; i < cadena.length - 1; i++) {
    const salida = w.connections?.[cadena[i][0]]?.main ?? [];
    assert.equal(salida.length, 1, `${cadena[i][0]}: una sola salida`);
    assert.deepEqual(salida[0].map((c) => c.node), [cadena[i + 1][0]], `${cadena[i][0]} → ${cadena[i + 1][0]}`);
  }
  assert.equal(w.connections?.['Correo resumen'], undefined, 'el correo es el último nodo');
});

test('Config con los topes y la ventana', () => {
  const c = config();
  assert.equal(Number(c.ventana_horas), 24);
  assert.equal(Number(c.por_pagina), 250);
  assert.equal(Number(c.max_paginas), 50);
  assert.equal(Number(c.max_ids), 200);
});

test('consulta de la ventana: v2, por updatedAt, ventana alineada a la hora, skip solo en la paginación', () => {
  const h = nodo('Respuestas de la ventana');
  assert.equal(h.parameters.method ?? 'GET', 'GET');
  assert.match(h.parameters.url, /^=\{\{\s*\$\('Config'\)\.first\(\)\.json\.base_url\s*\}\}\/api\/v2\/management\/responses$/);
  const q = Object.fromEntries((h.parameters.queryParameters?.parameters ?? []).map((p) => [p.name, String(p.value)]));
  assert.equal(q.filterDateField, 'updatedAt');
  assert.equal(q.sortBy, 'updatedAt');
  assert.equal(q.order, 'asc');
  assert.match(q.limit, /json\.por_pagina/);
  assert.match(q.startDate, /\$now\.startOf\('hour'\)\.minus\(\{\s*hours:\s*\$\('Config'\)\.first\(\)\.json\.ventana_horas\s*\}\)\.toISO\(\)/);
  assert.match(q.endDate, /^=\{\{\s*\$now\.startOf\('hour'\)\.toISO\(\)\s*\}\}$/);
  assert.equal(q.skip, undefined, 'skip nunca en queryParameters');
  const pag = h.parameters.options.pagination.pagination;
  assert.deepEqual(pag.parameters.parameters.map((p) => [p.type, p.name]), [['qs', 'skip']]);
  assert.match(pag.parameters.parameters[0].value, /\$pageCount \* \$\('Config'\)\.first\(\)\.json\.por_pagina/);
  assert.equal(pag.paginationCompleteWhen, 'other');
  assert.match(pag.completeExpression, /\$response\.body\.data\.length < \$\('Config'\)\.first\(\)\.json\.por_pagina/);
  assert.equal(pag.limitPagesFetched, true);
  assert.equal(Number(pag.maxRequests), Number(config().max_paginas), 'maxRequests igual a Config.max_paginas');
  const cred = h.credentials?.httpHeaderAuth;
  assert.deepEqual(cred, { name: 'formbricks-api' });
  assert.equal(h.parameters.authentication, 'genericCredentialType');
  assert.equal(h.parameters.genericAuthType, 'httpHeaderAuth');
  assert.equal(h.parameters.sendQuery, true, 'sin sendQuery los queryParameters se ignoran');
});

test('solo terminadas, separadas desde data, y el Limit igual a Config.max_ids', () => {
  assert.equal(nodo('Separar respuestas').parameters.fieldToSplitOut, 'data');
  const cond = nodo('Solo terminadas').parameters.conditions.conditions;
  assert.equal(cond.length, 1);
  assert.match(cond[0].leftValue, /^=\{\{\s*\$json\.finished\s*\}\}$/);
  assert.equal(cond[0].operator.type, 'boolean');
  assert.equal(cond[0].operator.operation, 'true');
  assert.equal(Number(nodo('Primeros ids').parameters.maxItems), Number(config().max_ids));
});

test('Juntar ids deja el arreglo en ids', () => {
  const f = nodo('Juntar ids').parameters.fieldsToAggregate.fieldToAggregate;
  assert.equal(f.length, 1);
  assert.equal(f[0].fieldToAggregate, 'id');
  assert.equal(f[0].renameField, true);
  assert.equal(f[0].outputFieldName, 'ids');
});

test('disparador diario a las 08:00 en la zona horaria de Chile', () => {
  const r = nodo('Cada día').parameters.rule.interval;
  assert.equal(r.length, 1);
  assert.equal(r[0].field, 'days');
  assert.equal(Number(r[0].triggerAtHour), 8);
  assert.equal(w.settings?.timezone, 'America/Santiago');
});

test('correo: texto plano, conteo del total filtrado, ventana de Config y aviso de tope', () => {
  const c = nodo('Correo resumen').parameters;
  assert.equal(c.emailFormat, 'text');
  assert.match(c.subject, /\$\('Solo terminadas'\)\.all\(\)\.length/);
  assert.match(c.subject, /\$\('Config'\)\.first\(\)\.json\.ventana_horas/);
  assert.doesNotMatch(c.subject, /24 h/);
  assert.match(c.text, /\$\('Solo terminadas'\)\.all\(\)\.length/);
  assert.match(c.text, /\$\('Respuestas de la ventana'\)\.all\(\)\.length >= \$\('Config'\)\.first\(\)\.json\.max_paginas/);
  assert.match(c.text, /al menos/);
  assert.match(c.text, /\$json\.ids\.join\(/);
  assert.match(c.text, /json\.panel_url/);
});
```

Verificación (rojo: aún no hay `n8n/workflows/`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 1 --rojo 'node --test n8n/test/workflows.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 1 --rojo 'node --test n8n/test/formbricks.test.mjs'
```

Salida esperada (para los dos): el comando falla (hoy no existe `n8n/workflows/`: `readdirSync` lanza `ENOENT`), `verificar.sh` sale 0
por el `--rojo`. Todos los tests del archivo son **rojos hoy**; ninguno es de regresión.

**Commit:** `git -C … add -- n8n/kit.json n8n/test/workflows.test.mjs n8n/test/formbricks.test.mjs` y
`git -C … -c core.fsmonitor=false commit --only -m "test(n8n): contrato de los workflows del kit (rojo: aún no hay workflows)" -- n8n/kit.json n8n/test/workflows.test.mjs n8n/test/formbricks.test.mjs`.

## Tarea 2 — Workflows y CI

- `n8n/workflows/resumen-respuestas.json` (aviso, `clase: estado`), nombre del workflow
  `resumen-respuestas — Formbricks: respuestas terminadas del día`. Cadena de nodos exacta (nombres literales):
  1. `Cada día` — `n8n-nodes-base.scheduleTrigger`, una regla diaria a las 08:00 (`rule.interval: [{ field: "days",
     triggerAtHour: 8 }]`), typeVersion 1.2. El workflow lleva además `settings.timezone: "America/Santiago"`
     (sin zona, «08:00» y `$now.startOf('hour')` dependen de la instancia del cliente; el README dice cómo cambiarla).
  2. `Config` — `n8n-nodes-base.set` (typeVersion 3.4, `assignments`), solo literales: `base_url` =
     `https://REEMPLAZAR.formbricks`, `panel_url` = `https://REEMPLAZAR.formbricks/`, `aviso_para` =
     `REEMPLAZAR@example.cl`, `remitente` = `REEMPLAZAR@example.cl`, `ventana_horas` = `24` (número),
     `por_pagina` = `250` (número), `max_paginas` = `50` (número), `max_ids` = `200` (número).
  3. `Respuestas de la ventana` — `n8n-nodes-base.httpRequest`, `method: GET`, `url` =
     `={{ $('Config').first().json.base_url }}/api/v2/management/responses`, `authentication:
     genericCredentialType`, `genericAuthType: httpHeaderAuth`, credencial `{ "httpHeaderAuth": { "name":
     "formbricks-api" } }` (cabecera `x-api-key`, se crea en n8n, nunca en el JSON). `sendQuery: true` con
     `queryParameters.parameters`: `limit` = `={{ $('Config').first().json.por_pagina }}`, `sortBy` = `updatedAt`,
     `order` = `asc`, `filterDateField` = `updatedAt`, `startDate` =
     `={{ $now.startOf('hour').minus({ hours: $('Config').first().json.ventana_horas }).toISO() }}`, `endDate` =
     `={{ $now.startOf('hour').toISO() }}` (ventanas alineadas a la hora: corridas que empiezan con segundos o minutos
     de diferencia no dejan hueco ni solape). typeVersion 4.2.
     Paginación nativa, **literal** (y `skip` **solo** aquí, nunca en `queryParameters`):
     ```json
     "options": { "pagination": { "pagination": {
       "paginationMode": "updateAParameterInEachRequest",
       "parameters": { "parameters": [ { "type": "qs", "name": "skip", "value": "={{ $pageCount * $('Config').first().json.por_pagina }}" } ] },
       "paginationCompleteWhen": "other",
       "completeExpression": "={{ $response.body.data.length < $('Config').first().json.por_pagina }}",
       "limitPagesFetched": true,
       "maxRequests": 50 } } }
     ```
     **Verificar** (y citar en el README la URL de docs.n8n.io «Pagination» o el archivo de `n8n-nodes-base@1.64.0`
     `dist/nodes/HttpRequest/V3/HttpRequestV3.node.js` que lo muestre) que con paginación y cuerpo JSON objeto el nodo
     emite **un ítem por página**: el «al menos» depende de eso. Si no se confirma, parar con `bloqueo.md`.
     `$pageCount` vale 0 en la primera petición (docs.n8n.io, HTTP Request → «Pagination»; la URL va al README).
     `maxRequests` queda como **número literal 50** (el test hace `Number(...)`; una expresión daría NaN) y debe ser
     igual a `Config.max_paginas`. Sin `onError` (un error HTTP termina la ejecución).
  4. `Separar respuestas` — `n8n-nodes-base.splitOut` (typeVersion 1), `fieldToSplitOut: data`.
  5. `Solo terminadas` — `n8n-nodes-base.filter` (typeVersion 2.2), `parameters` literal:
     `{ "conditions": { "options": { "caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2 },
     "conditions": [ { "id": "terminada", "leftValue": "={{ $json.finished }}", "rightValue": "", "operator": { "type":
     "boolean", "operation": "true", "singleValue": true } } ], "combinator": "and" }, "options": {} }`.
  6. `Primeros ids` — `n8n-nodes-base.limit` (typeVersion 1), `maxItems: 200` (literal; igual a `Config.max_ids`,
     que se agrega a `Config` con valor `200`): el correo lista como máximo 200 ids para no pasar de unos 6 KB (con 12 500
     cuid serían ~300 KB y algunos SMTP lo rechazan, perdiendo el resumen del día).
  6b. `Juntar ids` — `n8n-nodes-base.aggregate` (typeVersion 1), `parameters` literal
     `{"fieldsToAggregate":{"fieldToAggregate":[{"fieldToAggregate":"id","renameField":true,"outputFieldName":"ids"}]},"options":{}}`
     (nombres confirmados hoy en `n8n-nodes-base@1.64.0`, `Aggregate.node.js:47-83`).
  7. `Correo resumen` — `n8n-nodes-base.emailSend` (typeVersion 2.1, `emailFormat: "text"`, cuerpo en el
     parámetro `text`; en 2.1 el formato por defecto es html y un `text` sin `emailFormat` no se envía), credencial `{ "smtp": { "name": "formbricks-smtp" } }`,
     `toEmail` = `={{ $('Config').first().json.aviso_para }}`, `fromEmail` =
     `={{ $('Config').first().json.remitente }}`, asunto
     `=Formbricks: {{ $('Solo terminadas').all().length }} respuestas terminadas con actividad en las últimas {{ $('Config').first().json.ventana_horas }} h`, `text`:
     `=Respuestas terminadas con actividad en la ventana: {{ $('Solo terminadas').all().length }}{{ $('Respuestas de la ventana').all().length >= $('Config').first().json.max_paginas ? ' (al menos: se llegó al tope de páginas, revisar el panel)' : '' }}.\nIds de respuesta (hasta {{ $('Config').first().json.max_ids }}): {{ $json.ids.join(', ') }}\nPanel: {{ $('Config').first().json.panel_url }}`.
     El conteo sale del total filtrado (`$('Solo terminadas').all().length`), no de `ids.length` (que el `Limit` corta),
     y el «al menos» de las páginas traídas por el HTTP (una por página), no de las terminadas. Ninguna de esas
     expresiones usa `$input.all` ni `meta`, que la regex del test prohíbe.
     Nada de `contactId`, `surveyId` con nombre, `data`, `meta`, `contactAttributes` ni textos de la respuesta. Las
     palabras del cuerpo no pueden chocar con la regex del test (no escribir «contacto», «contenido», «meta», «body»).
  - Conexiones: 1→2→3→4→5→6→6b→7, una sola rama `main[0]` cada una; sin nodos sueltos.
  - Si no hay respuestas terminadas, `Aggregate` no emite ítems y no sale correo: es lo esperado (el README lo dice).
  - `settings` según las reglas del carril; `active: false`; sin `pinData`, `staticData` ni `meta.instanceId`.
  - Versión mínima: **`n8n >= 1.64`**, evidencia **`n8n-nodes-base@1.64.0`** (medido hoy con `npm pack
    n8n-nodes-base@1.64.0`: `Filter` defaultVersion 2.2, `SplitOut` 1, `Limit` 1, `Aggregate` 1, `ScheduleTrigger`
    [1, 1.1, 1.2], `HttpRequest` defaultVersion 4.2, `EmailSend` 2.1, `Set` 3.4). Esas mismas `typeVersion` van en la
    tabla de nodos del README.
  - Webhook `responseFinished`: **descartado** (va a «Descartados» del README con la URL de la doc de webhooks y el
    motivo: Formbricks solo firma con HMAC Standard Webhooks; sin cabecera propia ni Basic Auth, n8n sin Code no lo
    verifica).

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `formbricks-api`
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

CI (`.github/workflows/ci.yml`, el de `develop` tras la Tarea 0): en el job `validar`, inmediatamente después del
bloque del paso `- name: Repositorio` (`uses: actions/checkout@v4` + `with:` + `fetch-depth: 0`) y antes de
`- name: Instalar herramientas`, insertar exactamente (sangría de 6 espacios para el `-`, igual que los demás pasos):

```yaml
      - uses: actions/setup-node@v4
        with:
          node-version: '22'

      - run: node --test n8n/test/workflows.test.mjs

      - run: node --test n8n/test/formbricks.test.mjs
```

Si tras la Tarea 0 `ci.yml` no tiene `- name: Repositorio` seguido (tras su `with:`) de `- name: Instalar
herramientas`, parar con `bloqueo.md`. No toques otros pasos ni otros jobs. El test lo comprueba (orden, versión y que no esté comentado).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 2 'node --test n8n/test/workflows.test.mjs n8n/test/formbricks.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
taskset -c 0-3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 2 'actionlint .github/workflows/ci.yml'
```

Salida esperada: los tres con exit 0 (`node --test`: `# fail 0`). `taskset -c 0-3` va fuera del comando literal
porque actionlint se cuelga en el Xeon de 72 núcleos al lanzar shellcheck.

**Commit:** `git -C … add -- n8n/workflows/resumen-respuestas.json n8n/README.md` y
`git -C … -c core.fsmonitor=false commit --only -m "feat(n8n): resumen diario de respuestas terminadas por sondeo (Formbricks firma sus webhooks con HMAC y n8n sin Code no lo verifica)" -- n8n/workflows/resumen-respuestas.json n8n/README.md .github/workflows/ci.yml`.

## Tarea 3 — README

- `n8n/README.md`: una tabla `endpoint/evento | URL de la doc oficial de la app | versión` (cada endpoint o
  evento usado), una tabla `nodo | typeVersion | URL de docs.n8n.io` con **cada** tipo de nodo usado (el test lo
  exige: el tipo completo, p. ej. `n8n-nodes-base.httpRequest`), cómo reasignar las credenciales tras importar
  (van solo por nombre), el riesgo y permiso mínimo de cada credencial (usuario dedicado, solo lectura si existe,
  rotación), la retención de ejecuciones con error como **requisito** (`EXECUTIONS_DATA_PRUNE=true` y
  `EXECUTIONS_DATA_MAX_AGE` en horas, ≤ 168, confirmados en docs.n8n.io: rige si el cliente activa temporalmente
  «Save failed production executions» para depurar, que el README explica cómo y por qué volver a apagar), la **versión mínima de n8n** con que se escribieron (`n8n >= X.Y`, confirmada en docs.n8n.io para
  cada nodo usado: `Filter`, `Limit`, `Aggregate`, opciones de paginación (este kit no usa `Remove Duplicates`); evidencia
  aceptada: el paquete publicado `n8n-nodes-base@X.Y.0` declara la `typeVersion`), qué hace cada workflow (disparador → acción), qué credenciales crear en n8n (nombre exacto, tipo y
  permisos mínimos en la app), qué reemplazar en `Config`, cómo activar el webhook en la app (si aplica), la URL de la
  doc oficial que confirma cada endpoint/evento, sección «Descartados» (aunque esté vacía), y el aviso de licencia:
  los JSON se importan en el n8n **del cliente**; Hefesto no aloja n8n para el cliente (Sustainable Use License).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 3 'node --test n8n/test/workflows.test.mjs n8n/test/formbricks.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 3 'bash -c "grep -q \"api/v2/management/responses\" n8n/README.md && grep -q \"integrations/webhooks\" n8n/README.md && grep -qi \"al menos\" n8n/README.md && grep -q x-api-key n8n/README.md && grep -qi rotaci n8n/README.md && grep -qi \"Save failed production executions\" n8n/README.md && grep -q 08:00 n8n/README.md && grep -q responseFinished n8n/README.md && grep -q \"github.com/formbricks/formbricks/blob/v6.0.2/\" n8n/README.md && grep -q America/Santiago n8n/README.md"'
```

Contenido propio de este kit que el README tiene que decir (además de lo de arriba): la ventana de 24 h por
`updatedAt` con `startDate`/`endDate` alineadas a la hora (semántica: «terminadas con actividad en la ventana»: una
respuesta terminada antes y modificada dentro de la ventana también cuenta, porque la v2 no expone un campo de fecha
de término; y paginar con `skip` ordenado por `updatedAt` puede saltarse una respuesta que se actualice durante la
corrida) (disparador diario a las 08:00), y que una corrida fallida
pierde esa ventana (entrega como máximo una vez, informada por el `errorWorkflow`); que el correo lista hasta 200 ids
y el conteo total; que sin respuestas
terminadas no sale correo; el tope de 50 páginas × 250 (12 500 respuestas) y que el correo dice «al menos» al
llegar a él (aviso conservador: si la página 50 fue justo la última, el conteo es exacto igual; se acepta para no leer
`data` en el correo); la credencial `formbricks-api` como «Header Auth» con nombre de cabecera `x-api-key` y una API key de
solo lectura del entorno; la credencial `formbricks-smtp`; y en «Descartados» el webhook `responseFinished` con la URL
https://formbricks.com/docs/platform/features/integrations/webhooks y el motivo (firma HMAC Standard Webhooks, sin
cabecera propia ni Basic Auth; n8n sin Code no la verifica).

**Commit:** `git -C … -c core.fsmonitor=false commit --only -m "docs(n8n): README del kit con credenciales, ventana, retención y descartados" -- n8n/README.md`
(si la Tarea 2 ya dejó el README completo y no hay cambios, no se commitea y se anota en el reporte).

## Tarea final — Cierre local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 final 'node --test n8n/test/workflows.test.mjs n8n/test/formbricks.test.mjs'
taskset -c 0-3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 final 'actionlint .github/workflows/ci.yml'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 final 'bash -c "! git log hefesto/develop..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github .gitignore)\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 final 'gitleaks detect --source . --no-banner --redact --log-opts=hefesto/develop..HEAD'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-formbricks-r5 final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: exit 0 en todos. Un hallazgo ALTO de los escáneres en archivos de este diff se corrige; en archivos
que el diff no toca se anota en el reporte y no se corrige. No hay PHPStan/tsc/ruff: el kit no trae PHP, TS ni Python
en `n8n/`. Las suites completas (bats del compose) las corre la CI de GitHub sobre la PR (`ci-github.sh`, lo hace el
arquitecto tras publicar).

## Fuera de alcance

- Cobros, pagos, facturación (tanda aparte, zona sensible). Tocar la app del kit, su compose o su documentación fuera
  de `n8n/` (salvo el paso de CI de la Tarea 2 y la línea de `.gitignore` de la Tarea 0). Desplegar n8n.
- El constructor no hace push, PR ni merge: los hace el arquitecto tras `revisar` con APROBADO.
- Verificar el HMAC de los webhooks de Formbricks dentro de n8n (requeriría nodo Code; tanda aparte si César la pide).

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `formbricks-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

r5.2 (10-dic, carril c06): por decisión de César (10-dic: solo Claude Opus) la crítica la hace Opus vía `sellar`
(`ARQ_CRITICOS=opus`); se completa el plan con la base `develop`, el webhook resuelto a sondeo y la tarea final.
Nunca se sella con `ARQ_CRITICA_PLAN=0` en esta ronda.

Rondas Opus del 10-dic: ronda 1 (12 objeciones: Tarea 0 sin `--only`, «al menos», ventana alineada, `emailFormat`,
paginación literal, `Limit`, entorno de revisión…), ronda 2 (5: sangría del checkout en el test de CI, test propio del
kit, versiones, asunto, «al menos» conservador), ronda 3 (11: test en CI, Aggregate, auth/sendQuery, disparador y zona
horaria, semántica de `updatedAt`, ítem por página, fetch por HTTPS, ruta v2 del tag, citas, paginación duplicada,
`responseFinished`): todas incorporadas.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

## Datos de cliente: no

PLAN_LISTO
