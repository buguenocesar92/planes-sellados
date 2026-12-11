# Plan — workflows n8n del kit hefesto-biblioteca-linkding-supabase (`n8n-linkding-r6`)

> 6-dic-2026 (r5: 10-dic; r6 cerrado 10-dic por el carril c13).
> **Flujo vigente (decisión de César, 10-dic: «solo Claude Opus + modelos baratos»):** crítica `ARQ_CRITICOS=opus`;
> construye el subagente `implementador-tdd` (Sonnet), **no** `minimax-construye.sh`; revisa
> `ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar n8n-linkding-r6`. Zona sensible: la PR queda abierta sin
> merge hasta la confirmación de otra casa.
> Tanda A de n8n (avisos y sincronizaciones) — **ZONA SENSIBLE: SSRF: el webhook recibe URLs que linkding consulta**. Decisión de César: workflows por kit, JSON importable
> en el n8n del cliente, sin alojar n8n. Rama `feature/n8n-workflows`, base `88107ca` (= `origin/develop` hoy); la PR va contra `develop`.

## Diagnóstico

- Kit: `hefesto-biblioteca-linkding-supabase`. App: linkding 1.47.0 + Postgres 17. API: REST /api/bookmarks/, cabecera Authorization: Token <token> de un usuario dedicado. Evidencia (relevamiento 6-dic): compose.yaml:27; docs/INTEGRACIONES.md:4.
- El kit no trae carpeta `n8n/`. CI actual: `.github/workflows/ci.yml`.
- Formato de referencia (solo forma, no copiar lógica): `~/Dev/personal/mvp/hefesto-bundle/n8n/workflows/`
  (nodo `Config` tipo Set con las URL base, credenciales `{id, name}`, `active: false`).
- Lo marcado «verificar» no está confirmado: se confirma en la **documentación oficial de la versión fijada** de la app
  (context7 o el sitio oficial) antes de usarlo.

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
  --test`, y la CI pasa a la Tarea 2. Además: el HTTP usa solo la credencial `linkding-api` y sin auth en la query, y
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
- Hallazgos de la revisión de Copilot cuenta 2 que también se corrigen aquí: r6 — **ZONA SENSIBLE (SSRF, dev-8e 9-dic)**: linkding sale a consultar la URL que recibe el webhook. `guardar-enlace` acepta solo URLs que calcen con `Config.url_permitida_regex` (literal), un IF antes del check y del POST; si no calza, `Respond to Webhook` 422. La regex exige `https://`, el dominio va dentro de la propia `Config.url_permitida_regex` (literal `REEMPLAZAR\.example`; no existe `dominios_permitidos`), sin `user@`, sin puerto, sin IP literal (v4 ni v6) y sin `localhost`. Tarea 1 agrega `n8n/test/linkding-ssrf.test.mjs` (literal propio, sin dependencias): lee la regex del `Config` de `guardar-enlace.json`, reemplaza el dominio por `ejemplo.cl` y comprueba que rechaza `http://ejemplo.cl/x`, `https://169.254.169.254/`, `https://10.0.0.1/`, `https://[::1]/`, `https://localhost/`, `https://user@ejemplo.cl/`, `https://ejemplo.cl:8080/`, `https://ejemplo.cl.evil.com/`, `https://evil.com/?ejemplo.cl` y acepta `https://ejemplo.cl/x` y `https://www.ejemplo.cl/x`. Se verifica con `verificar.sh` como comando adicional `node --test n8n/test/linkding-ssrf.test.mjs` en la Tarea 1 (`--rojo`), la Tarea 2 y `final`, y la CI lo corre en un segundo `- run:` justo después del de `workflows.test.mjs`. El README advierte que linkding consulta la URL y que la lista de dominios la define el cliente. (Superado en r6 cerrado: `sin-etiquetar` ya no pagina, cuenta con `q=!untagged`; ver «Diagnóstico medido hoy».)

## Diagnóstico medido hoy (10-dic, carril c13)

- Rama `feature/n8n-workflows` @ `92907ab`, 5 commits sobre `origin/develop` (`git rev-list --left-right --count
  origin/develop...HEAD` → `0 5`). El kit **ya está construido** con la plantilla r2: `n8n/kit.json`,
  `n8n/README.md`, `n8n/test/workflows.test.mjs`, `n8n/workflows/guardar-enlace.json`,
  `n8n/workflows/sin-etiquetar.json` y el paso de CI en `.github/workflows/ci.yml:21-25`. Working tree limpio salvo
  `.superpowers/`.
- Corrido por el arquitecto en una copia (`git archive HEAD`) con el `kit.json` y el test literal de este plan:
  `node --test n8n/test/workflows.test.mjs` → `# pass 23 # fail 3`:
  1. `guardar-enlace.json` y `sin-etiquetar.json`: `settings.saveDataErrorExecution` no es `"none"`;
  2. `n8n/README.md:90-91`: dice «un `EXECUTIONS_DATA_MAX_AGE` corto (p. ej. `168` horas)»; el test exige la línea
     literal `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`.
  (El literal de r5 tenía un defecto propio: exigía que la línea `uses: actions/checkout@` abriera el paso con `- `,
  y en `ci.yml:17-18` el checkout va dentro de `- name: Descargar el repositorio`. r6 lo corrige: la sangría se toma
  del `- ` que abre el paso del checkout. Con eso la CI actual pasa ese test.)
- **SSRF (sin cubrir hoy):** `guardar-enlace.json` valida solo `b.url.startsWith('https://') && b.url.length <= 2048`
  (nodo «Datos válidos») y luego llama `GET {{base_url}}/api/bookmarks/check/?url=` y `POST /api/bookmarks/` con la URL
  del cliente. linkding sale a buscar título y descripción de esa URL (crítica r5 sobre la doc v1.47.0
  `docs/src/content/docs/api.md`), así que cualquiera con la credencial del webhook puede hacer que el servidor de
  linkding consulte `https://169.254.169.254/`, `https://10.0.0.1/`, `https://localhost/`, etc. El test nuevo
  `n8n/test/linkding-ssrf.test.mjs` (literal en la Tarea 1) da hoy `# pass 2 # fail 5` sobre el kit construido.
- Crítica r5 (Copilot cuenta 3, `../n8n-linkding-r5/critica-otra-casa.md`), cómo se resuelve cada objeción:
  1. [FONDO] tope de 50 páginas → `sin-etiquetar` deja de paginar: usa `q=!untagged&limit=1` y lee `count`, que es
     exacto (Tarea 2, paso 5).
  2. [FONDO] linkding obtiene metadatos de la URL recibida → filtro SSRF (Tarea 2) y sección del README que explica el
     tratamiento y advierte no enviar URLs con datos personales ni credenciales (Tarea 3).
  3. [FORMA] «header, básica o bearer» → la Tarea 2 fija una sola forma: `Header Auth` con `Authorization: Token <token>`.
- **Defensa propia de linkding 1.47.0** (`docs/src/content/docs/options.md:66-80`, `LD_ALLOWED_INTERNAL_HOSTS`): por
  defecto linkding se niega a cargar metadatos, imágenes de vista previa y snapshots PDF desde hosts internos; los
  snapshots HTML solo revisan la URL y sus redirecciones, y el navegador que los crea puede cargar recursos embebidos
  internos. Otros envíos a terceros: favicons por `LD_FAVICON_PROVIDER` (`options.md:354-358`, por defecto un servicio
  de Google, si el perfil activa favicons) y snapshots en Internet Archive como tarea de fondo
  (`LD_DISABLE_BACKGROUND_TASKS`, `options.md:43-47`). El filtro de n8n es una segunda capa, no la única.
- **Semántica del IF de n8n, confirmada en el código:** `packages/workflow/src/NodeParameters/FilterParameter.ts` de
  `n8n@1.64.0` (versión mínima): `parseRegexPattern` (`:189-199`) usa el `rightValue` como patrón crudo
  (`new RegExp(pattern)`) salvo que venga como `/.../flags`; con `caseSensitive: false` solo baja a minúsculas el
  `leftValue` y nunca el patrón de `regex`/`notRegex` (`:240-249`); `case 'regex'` → `parseRegexPattern(right).test(left)`
  (`:276-277`). Nuestro patrón empieza con `^`, así que se usa tal cual. Igual se exige `caseSensitive: true`.
- **Conteo sin bajar marcadores (crítica Opus r6, objeción 8):** linkding 1.47.0 acepta el comando de búsqueda
  `!untagged` en `q`: `bookmarks/queries.py:411-412` (`untagged = "!untagged" in keywords`) y `:166-168`
  (`query_set.filter(tags=None)`); el parser nuevo también, `bookmarks/services/search_query_parser.py:94`. La API
  documenta que `q` «filtra con la misma lógica que la UI» (`docs/src/content/docs/api.md:35`) y que la lista trae
  `count` (`:46`). `search.md` de esa versión no menciona `!untagged`: el README lo cita al código. Así
  `sin-etiquetar` lee un solo marcador (`limit=1`) y el `count`, en vez de bajar hasta 5.000 marcadores con títulos y
  URLs para contarlos (minimización, Ley 21.719); desaparece el tope y el «al menos N» de la crítica r5.
- Comprobado por el arquitecto: con un `guardar-enlace.json` conforme (IF «URL permitida» + `Responder 422` + regex en
  `Config`) y el paso de CI nuevo, `linkding-ssrf.test.mjs` pasa 7/7; cambiar el campo que se envía a linkding (`body.otra`) lo pone rojo.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son workflows declarativos de n8n (JSON) más un test de contrato; no hay código de aplicación.

## Reglas para el constructor

- TDD: primero el `--rojo` con el comando **literalmente idéntico** al verde, después el cambio mínimo, después el
  verde. Tarea 1: rojo de los dos tests. Tarea 2: su rojo es el de la Tarea 1 (mismo comando), no se repite; sí se
  registra el rojo de su comprobación propia de `sin-etiquetar`. Tarea 3: rojo del `grep` del README. Tarea 4: sin rojo. Todo comando se registra con `verificar.sh` (ruta completa, abajo). Nunca `tee` ni edición a mano
  de `verificacion.txt` (es de solo anexar; si una verificación se corta, se reporta y no se toca el archivo).
- El kit ya existe: **no se rehace** lo que ya cumple. Se cambia solo lo que los tests y esta lista exigen.
- Los dos tests (`n8n/test/workflows.test.mjs` y `n8n/test/linkding-ssrf.test.mjs`) se copian **literales** desde
  este plan. Prohibido editarlos después. **Si un test es contradictorio o imposible de cumplir, parar, escribir
  `.superpowers/minimax/n8n-linkding-r6/bloqueo.md` con la salida literal y reportar**; no se debilita el test.
- Commit `--only` por tarea con el mensaje literal de cada tarea:
  `git -C /home/cesar/ai-worktrees/n8n-linkding -c core.fsmonitor=false add -- <archivos nuevos>` y
  `git -C /home/cesar/ai-worktrees/n8n-linkding -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Sin atribución a IA, sin `Co-Authored-By`, sin `--no-verify`, sin `SKIP_PREPUSH*`, sin `*_OMITIR`, sin `HUSKY=0`.
- Prohibido: Docker/podman, `gh`, push, `git reset --hard`, `git stash`, borrar ramas o worktrees, exportar o tocar
  `CARGA_MAX*`, editar `~/bin/**`, `~/.claude/**` o `.superpowers/**` (salvo `bloqueo.md`).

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
- Avisos por correo con el nodo `n8n-nodes-base.emailSend` y la credencial `linkding-smtp`. **Minimización (Ley
  21.719):** el aviso lleva identificadores, estado, fecha y enlace al panel; nunca contenido de mensajes, documentos,
  respuestas ni datos personales de terceros (salvo el correo del destinatario cuando el aviso es para esa persona).
- Webhooks entrantes (decide con la doc oficial de la versión fijada):
  1. el emisor permite una cabecera propia o Basic Auth en la URL del webhook → Webhook de n8n con
     `authentication: headerAuth` o `basicAuth` y la credencial `linkding-webhook` (el test lo exige);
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
  de arriba. Son los únicos cambios permitidos a `kit.json`. El `HTTP Request` usa solo la credencial `linkding-api`
  (el test lo exige) y nunca lleva credenciales en la query de la URL.
- Sin Docker, sin `gh`, sin push. Sin `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, `CARGA_MAX*`.
- Commits: `git -C <worktree> -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>`
  (archivo nuevo: antes `git add -- <rutas>`). Sin atribución a IA. `verificacion.txt` es de solo anexar.

Cada comando de verificación lleva la ruta completa de `verificar.sh` (no depende de una variable de otro bloque).

## Tarea 1 — Contrato: `kit.json` y test

Crear `n8n/kit.json` (literal):

```json
{
  "kit": "hefesto-biblioteca-linkding-supabase",
  "app": "linkding 1.47.0 + Postgres 17",
  "credenciales": [
    "linkding-api",
    "linkding-smtp",
    "linkding-webhook"
  ],
  "workflows": [
    {
      "archivo": "guardar-enlace.json",
      "tipo": "sincronizacion",
      "descripcion": "webhook entrante con headerAuth {url, etiquetas[]} -> 422 si la URL no calza Config.url_permitida_regex, 400 si es inválida -> responder 201 o 200 si ya existía"
    },
    {
      "archivo": "sin-etiquetar.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron semanal -> GET /api/bookmarks/?q=!untagged&limit=1 -> si count > 0, correo con el conteo y enlace"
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
  // checkout puede ir como «- uses:» o dentro de un paso «- name:»: la sangría de la lista es la del «- » que lo abre.
  let inicio = checkout;
  while (inicio > 0 && !/^\s*-\s/.test(l[inicio])) inicio--;
  const paso = sangria(l[inicio]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});
```

Crear `n8n/test/linkding-ssrf.test.mjs` (literal):

```js
// SSRF en guardar-enlace (Hefesto). Corre con `node --test n8n/test/linkding-ssrf.test.mjs`, sin dependencias.
// linkding sale a consultar la URL que recibe el webhook (título y descripción): solo se aceptan URLs https de los
// dominios que el cliente autoriza en Config.url_permitida_regex, y la validación va ANTES de toda llamada a la API.
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { join, dirname } from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = join(dirname(fileURLToPath(import.meta.url)), '..');
const w = JSON.parse(readFileSync(join(raiz, 'workflows', 'guardar-enlace.json'), 'utf8'));
const nodo = (nombre) => w.nodes.find((n) => n.name === nombre);
const salidas = (nombre) => w.connections?.[nombre]?.main ?? [];
const alcanzables = (desde, bloqueados = new Set()) => {
  const vistos = new Set(desde);
  const cola = [...desde];
  while (cola.length) {
    for (const rama of salidas(cola.shift())) {
      for (const c of rama ?? []) if (!vistos.has(c.node) && !bloqueados.has(c.node)) { vistos.add(c.node); cola.push(c.node); }
    }
  }
  return vistos;
};
const LITERAL = String.raw`^(?=.{1,2048}$)https://([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)*REEMPLAZAR\.example(/[A-Za-z0-9._~!$&'()*+,;=:@%/?#-]*)?$`;
const config = nodo('Config');
const regexConfig = () => (config?.parameters?.assignments?.assignments ?? []).find((a) => a.name === 'url_permitida_regex')?.value;
const http = w.nodes.filter((n) => n.type === 'n8n-nodes-base.httpRequest');
const filtro = w.nodes.find((n) => n.type === 'n8n-nodes-base.if' && (n.parameters?.conditions?.conditions ?? []).some((c) =>
  c?.operator?.type === 'string' && c?.operator?.operation === 'regex'
  && /^=\{\{\s*\$\(['"]Config['"]\)\.first\(\)\.json\.url_permitida_regex\s*\}\}$/.test(String(c.rightValue ?? ''))
  && /^=\{\{\s*(\$json|\$\(['"](Webhook|Config)['"]\)\.first\(\)\.json)\.body\.url\s*\}\}$/.test(String(c.leftValue ?? ''))));

test('Config.url_permitida_regex es el literal exacto (dominio REEMPLAZAR\\.example)', () => {
  assert.equal(regexConfig(), LITERAL);
});

test('la regex acepta solo https de los dominios autorizados', () => {
  const re = new RegExp(String(regexConfig() ?? '').replace(String.raw`REEMPLAZAR\.example`, String.raw`ejemplo\.cl`));
  for (const ok of ['https://ejemplo.cl', 'https://ejemplo.cl/x', 'https://www.ejemplo.cl/x', 'https://a-b.ejemplo.cl/p?q=1#f']) {
    assert.ok(re.test(ok), `debe aceptar ${ok}`);
  }
  for (const malo of ['http://ejemplo.cl/x', 'https://169.254.169.254/', 'https://10.0.0.1/', 'https://[::1]/',
    'https://localhost/', 'https://user@ejemplo.cl/', 'https://ejemplo.cl:8080/', 'https://ejemplo.cl.evil.com/',
    'https://evil.com/?ejemplo.cl', 'https://evil-ejemplo.cl/', 'https://ejemplo.cl./', 'https://ejemplo.cl\\@evil.com/',
    'HTTPS://ejemplo.cl/', 'https://ejemplo.cl/x y', 'https://ejemplo.cl/x\nhttps://10.0.0.1/', ' https://ejemplo.cl/',
    `https://ejemplo.cl/${'a'.repeat(2100)}`]) {
    assert.ok(!re.test(malo), `debe rechazar ${JSON.stringify(malo).slice(0, 80)}`);
  }
});

test('un IF compara body.url con Config.url_permitida_regex (sensible a mayúsculas)', () => {
  assert.ok(filtro, 'falta el IF con operador string/regex: leftValue {{ $json.body.url }}, rightValue {{ $(\'Config\').first().json.url_permitida_regex }}');
  assert.equal(filtro.parameters?.conditions?.options?.caseSensitive, true, `${filtro.name}: caseSensitive true`);
  assert.equal((filtro.parameters?.conditions?.conditions ?? []).length, 1, `${filtro.name}: una sola condición`);
});

test('ninguna llamada a la API se alcanza sin pasar por el filtro', () => {
  assert.ok(filtro, 'falta el IF de la regex');
  assert.ok(http.length >= 2, 'guardar-enlace consulta /check/ y crea con POST');
  const webhook = w.nodes.find((n) => n.type === 'n8n-nodes-base.webhook');
  const sinFiltro = alcanzables([webhook.name], new Set([filtro.name]));
  for (const n of http) assert.ok(!sinFiltro.has(n.name), `${n.name} se alcanza sin pasar por ${filtro.name}`);
  const [verdadero = [], falso = []] = salidas(filtro.name);
  const porVerdadero = alcanzables(verdadero.map((c) => c.node));
  for (const n of http) assert.ok(porVerdadero.has(n.name), `${n.name} cuelga de la salida verdadera de ${filtro.name}`);
  const check = http.find((n) => /\/check\/$/.test(String(n.parameters?.url ?? '')));
  assert.ok(check, 'falta el GET {{ base_url }}/api/bookmarks/check/');
  assert.deepEqual(verdadero.map((c) => c.node), [check.name], `la salida verdadera de ${filtro.name} va directo a ${check?.name}, sin nodos intermedios que reescriban body.url`);
  const porFalso = alcanzables(falso.map((c) => c.node));
  for (const n of http) assert.ok(!porFalso.has(n.name), `${n.name} no debe alcanzarse por la salida falsa`);
  assert.ok([...porFalso].some((x) => nodo(x)?.type === 'n8n-nodes-base.respondToWebhook' && nodo(x)?.parameters?.options?.responseCode === 422),
    'la salida falsa responde 422 con Respond to Webhook');
});

test('a linkding llega la misma body.url que validó el filtro, y ningún otro campo del cuerpo', () => {
  const check = http.find((n) => /\/check\/$/.test(String(n.parameters?.url ?? '')));
  const crear = http.find((n) => n.parameters?.method === 'POST');
  assert.ok(check && crear, 'faltan el GET /check/ y el POST /api/bookmarks/');
  const q = (check.parameters?.queryParameters?.parameters ?? []);
  assert.equal(q.length, 1, `${check.name}: un solo parámetro de query`);
  assert.equal(q[0]?.name, 'url', `${check.name}: el parámetro se llama url`);
  assert.match(String(q[0]?.value ?? ''), /^=\{\{\s*\$json\.body\.url\s*\}\}$/, `${check.name}: url = {{ $json.body.url }}`);
  assert.match(String(crear.parameters?.jsonBody ?? ''), /\burl:\s*\$\(['"](Config|Webhook)['"]\)\.first\(\)\.json\.body\.url\b/,
    `${crear.name}: el cuerpo lleva url: $('Config').first().json.body.url`);
  for (const n of http) {
    for (const m of JSON.stringify(n.parameters ?? {}).matchAll(/\bbody\.([A-Za-z_$][\w$]*)/g)) {
      assert.ok(['url', 'etiquetas'].includes(m[1]), `${n.name}: lee body.${m[1]}; solo se permiten body.url y body.etiquetas`);
    }
  }
});

test('el host de cada llamada sale solo de Config.base_url', () => {
  for (const n of http) {
    assert.match(String(n.parameters?.url ?? ''), /^=\{\{\s*\$\(['"]Config['"]\)\.first\(\)\.json\.base_url\s*\}\}\/api\/bookmarks\/(check\/)?$/,
      `${n.name}: url = {{ $('Config').first().json.base_url }}/api/bookmarks/ o .../check/`);
  }
});

test('la CI corre este test justo después del contrato de workflows', () => {
  const ci = readFileSync(join(raiz, '..', '.github', 'workflows', 'ci.yml'), 'utf8').split('\n').filter((x) => !x.trim().startsWith('#'));
  const k = ci.findIndex((x) => /^\s*-\s*run:\s*node --test n8n\/test\/workflows\.test\.mjs\s*$/.test(x));
  assert.ok(k >= 0, 'falta «- run: node --test n8n/test/workflows.test.mjs» en ci.yml');
  assert.match(ci[k + 1] ?? '', /^\s*$/, 'una línea en blanco entre los dos pasos');
  assert.equal(ci[k + 2] ?? '', ci[k].replace('workflows.test.mjs', 'linkding-ssrf.test.mjs'), 'el paso siguiente es «- run: node --test n8n/test/linkding-ssrf.test.mjs», con la misma sangría');
  assert.doesNotMatch(ci[k + 3] ?? '', /^\s+(if|continue-on-error):/, 'el paso del test SSRF sin if ni continue-on-error');
});
```

Crear `n8n/test/linkding-sin-etiquetar.test.mjs` (literal; crítica ronda 4, objeción 2: protege en cada corrida y en
la CI que `sin-etiquetar` cuente sin bajar marcadores, Ley 21.719):

```js
// sin-etiquetar cuenta con q=!untagged&limit=1 y no baja marcadores (Ley 21.719: minimización).
// Corre con `node --test n8n/test/linkding-sin-etiquetar.test.mjs`, sin dependencias.
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { dirname, join } from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = join(dirname(fileURLToPath(import.meta.url)), '..');
const w = JSON.parse(readFileSync(join(raiz, 'workflows', 'sin-etiquetar.json'), 'utf8'));
const por = (t) => w.nodes.filter((n) => n.type === `n8n-nodes-base.${t}`);

test('sin-etiquetar: una sola consulta, q=!untagged y limit=1, sin paginar', () => {
  const h = por('httpRequest');
  assert.equal(h.length, 1, 'exactamente un HTTP Request');
  const p = h[0].parameters ?? {};
  const q = (p.queryParameters?.parameters ?? []).map((x) => `${x.name}=${x.value}`).sort();
  assert.deepEqual(q, ['limit=1', 'q=!untagged']);
  assert.equal(p.options?.pagination, undefined, 'sin paginación');
});

test('sin-etiquetar: no separa, filtra ni recorta marcadores', () => {
  assert.deepEqual([...por('splitOut'), ...por('filter'), ...por('limit')].map((n) => n.name), []);
});

test('sin-etiquetar: IF «Hay sin etiquetar» con count > 0 (número) y sus dos salidas', () => {
  const nodo = w.nodes.find((n) => n.name === 'Hay sin etiquetar');
  assert.ok(nodo, 'falta el IF «Hay sin etiquetar»');
  const c = nodo.parameters?.conditions?.conditions ?? [];
  assert.equal(c.length, 1);
  assert.deepEqual(c[0].operator, { type: 'number', operation: 'gt' });
  assert.strictEqual(c[0].rightValue, 0, 'rightValue es el número 0 (no "0" ni false)');
  assert.equal(c[0].leftValue, '={{ $json.count }}');
  const m = w.connections?.['Hay sin etiquetar']?.main ?? [];
  assert.deepEqual((m[0] ?? []).map((x) => x.node), ['Enviar aviso']);
  assert.deepEqual((m[1] ?? []).map((x) => x.node), ['Sin pendientes']);
});

test('sin-etiquetar: el correo solo lleva el conteo y el enlace', () => {
  const t = String(w.nodes.find((n) => n.name === 'Enviar aviso')?.parameters?.text ?? '');
  assert.ok(t.startsWith('=Hay {{ $json.count }} marcadores sin etiquetas. Revísalos en '), t);
  assert.ok(t.endsWith('/bookmarks?q=!untagged'), t);
  assert.equal(t.split('{{').length - 1, 2, 'solo dos expresiones: el conteo y base_url');
});

test('la CI corre este test justo después del test SSRF', () => {
  const ci = readFileSync(join(raiz, '..', '.github', 'workflows', 'ci.yml'), 'utf8').split('\n').filter((x) => !x.trim().startsWith('#'));
  const k = ci.findIndex((x) => /^\s*-\s*run:\s*node --test n8n\/test\/linkding-ssrf\.test\.mjs\s*$/.test(x));
  assert.ok(k >= 0, 'falta el paso del test SSRF en ci.yml');
  assert.match(ci[k + 1] ?? '', /^\s*$/, 'una línea en blanco entre los dos pasos');
  assert.equal(ci[k + 2] ?? '', ci[k].replace('linkding-ssrf.test.mjs', 'linkding-sin-etiquetar.test.mjs'), 'el paso siguiente es «- run: node --test n8n/test/linkding-sin-etiquetar.test.mjs», con la misma sangría');
  assert.doesNotMatch(ci[k + 3] ?? '', /^\s+(if|continue-on-error):/, 'sin if ni continue-on-error');
});
```

Hoy (kit paginado, sin el paso de CI) fallan los cinco tests de este archivo.

**Pasos**

1. `n8n/kit.json`: reemplazar por el literal de arriba (hoy le falta `"clase": "estado"` en `sin-etiquetar`).
2. `n8n/test/workflows.test.mjs`: reemplazar por el literal de arriba.
3. Crear `n8n/test/linkding-ssrf.test.mjs` con el literal de arriba.
3b. Crear `n8n/test/linkding-sin-etiquetar.test.mjs` con el literal de arriba.
4. No tocar workflows, README ni CI en esta tarea.

**Tests de aceptación** (rojos hoy, medidos por el arquitecto):
- `workflows.test.mjs`: «guardar-enlace.json: forma importable…» y «sin-etiquetar.json: forma importable…» fallan por
  `saveDataErrorExecution`; «README: retención obligatoria de ejecuciones con error» falla por la línea literal. El
  resto (23) es regresión y debe seguir verde.
- `linkding-ssrf.test.mjs`: fallan «Config.url_permitida_regex es el literal exacto», «la regex acepta solo https…»,
  «un IF compara body.url…», «ninguna llamada a la API se alcanza sin pasar por el filtro» y «la CI corre este test…»
  (5 rojos). Pasan hoy y son regresión: «a linkding llega la misma body.url que validó el filtro…» y «el host de cada
  llamada sale solo de Config.base_url». Resultado esperado del rojo: `# pass 2 # fail 5` en este archivo.
- `linkding-sin-etiquetar.test.mjs`: los 5 tests fallan hoy (consulta paginada con `Split Out`/`Filter`/`Limit`, sin el
  IF ni el paso de CI).

**Verificación** (rojo):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 1 --rojo 'node --test n8n/test/workflows.test.mjs n8n/test/linkding-ssrf.test.mjs n8n/test/linkding-sin-etiquetar.test.mjs'
```

**Commit:** `test(n8n): contrato r6 y prueba SSRF de guardar-enlace, para que linkding no consulte URLs internas ni de dominios no autorizados`
(rutas: `n8n/kit.json n8n/test/workflows.test.mjs n8n/test/linkding-ssrf.test.mjs n8n/test/linkding-sin-etiquetar.test.mjs`).

## Tarea 2 — Workflows y CI

- `n8n/workflows/guardar-enlace.json` (sincronizacion): webhook headerAuth {url, etiquetas[]} → `Config` → `Datos válidos` (si no, 400) → `URL permitida` (si no calza `Config.url_permitida_regex`, 422) → GET /api/bookmarks/check/ → POST /api/bookmarks/ → 201, o 200 si ya existía (crítica ronda 4, objeción 6; el detalle manda en los pasos de abajo).
- `n8n/workflows/sin-etiquetar.json` (aviso): cron semanal -> GET /api/bookmarks/?q=!untagged&limit=1 (sin paginar) -> si `count` > 0, correo con el conteo y enlace.

**Si la descripción de un workflow de esta lista contradice las «Reglas del carril»** (deduplicar por fecha o por
`id-estado`, poner títulos o nombres en el correo), **mandan las reglas**: un aviso de estado pasa a resumen periódico
y el correo lleva solo ids, estados, fechas y enlaces. El README dice qué cambió respecto de la descripción.

Cada workflow empieza con su disparador y sigue con el nodo `Config` (URL base de la app, `aviso_para`, ids
necesarios). **Solo si el workflow consulta la API de la app** usa `HTTP Request` con la credencial `linkding-api`
(una sola forma: `authentication: genericCredentialType`, `genericAuthType: httpHeaderAuth`, credencial `linkding-api` de tipo «Header Auth» con nombre `Authorization` y valor `Token <token>`; nada de básica ni bearer); un workflow que solo recibe un webhook y avisa no
lleva `HTTP Request` ni credencial `-api`, y `kit.json` declara solo las credenciales que algún workflow usa. Paginación con la opción nativa de `HTTP Request` cuando la API pagina. Errores HTTP: el workflow
termina con error (no los traga); el README indica asignar `settings.errorWorkflow` del cliente tras importar.

**`n8n/README.md` y el paso de CI de `setup-node` ya existen** (`n8n/README.md`, `.github/workflows/ci.yml:21-25`):
no se recrean ni se reinsertan; solo se aplican los pasos 1-7 de abajo. El README que ya existe debe seguir teniendo
la tabla `| nodo | typeVersion | URL docs.n8n.io |` (una fila por
tipo de nodo usado, con su `typeVersion` real) y **todo lo que el test exige del README** (el test corre entero en esta
tarea): las líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=<horas ≤ 168>`, la tabla `| endpoint/evento |
URL de la doc oficial de la app | versión |` (una fila por cada ruta que use un `HTTP Request`, con esa ruta tal cual
aparece en la URL del nodo, la URL oficial y si pagina), `n8n >= X.Y` con su
evidencia `n8n-nodes-base@X.Y.Z`, el nombre de cada credencial de `kit.json`, la sección `## Descartados` y el aviso
de licencia (Sustainable Use). La Tarea 3 completa la prosa del README.

CI: `setup-node@v4` con Node 22 y `- run: node --test n8n/test/workflows.test.mjs` **ya están** en `ci.yml:21-25`; no
se duplican. Solo se agrega el paso SSRF (paso 6).

**Pasos concretos sobre el kit construido** (manda sobre la prosa de arriba cuando haya duda):

1. Ambos workflows: `settings.saveDataErrorExecution: "none"` (hoy no lo está). El resto de `settings` como dicen las
   reglas del carril.
2. `guardar-enlace.json`, nodo `Config`: agregar la asignación `url_permitida_regex` (tipo `string`) con el valor
   **exacto** del literal `LITERAL` de `linkding-ssrf.test.mjs` (en JSON, cada `\` se escribe `\\`). No agregar
   `dominios_permitidos`: el cliente edita solo el dominio dentro de la regex.
3. `guardar-enlace.json`: nuevo nodo IF `URL permitida` (`n8n-nodes-base.if`, `typeVersion` 2.2) entre `Datos válidos`
   (salida verdadera) y `Verificar enlace`, con `parameters` **exactamente** de esta forma (copia la estructura de
   `Datos válidos`; el `id` de la condición es un UUID nuevo). **Todo nodo nuevo** (`URL permitida`, `Responder 422`,
   `Hay sin etiquetar`, `Sin pendientes`) lleva un `id` de nodo UUID v4 nuevo, distinto de todo otro `id` de nodo o de
   condición del archivo (no copiar el de `Datos válidos`, que reutiliza el de su condición), y un `position` propio:
   ```json
   {
     "conditions": {
       "options": { "caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2 },
       "conditions": [
         {
           "id": "<uuid nuevo>",
           "leftValue": "={{ $json.body.url }}",
           "rightValue": "={{ $('Config').first().json.url_permitida_regex }}",
           "operator": { "type": "string", "operation": "regex" }
         }
       ],
       "combinator": "and"
     },
     "options": {}
   }
   ```
   Salida verdadera (`main[0]`) → `Verificar enlace`; salida falsa (`main[1]`) → nuevo `Responder 422`
   (`n8n-nodes-base.respondToWebhook` 1.1, `respondWith: "json"`, `responseBody`
   `={{ JSON.stringify({ error: 'url_no_permitida' }) }}`, `options: {"responseCode": 422}`). La salida verdadera de
   `Datos válidos` pasa a ir a `URL permitida` y deja de ir directo a `Verificar enlace`. `Verificar enlace` conserva
   su query única `url` = `={{ $json.body.url }}` y `Crear marcador` su `url: $('Config').first().json.body.url`.
4. `guardar-enlace.json`: los dos `HTTP Request` con `url` exactamente
   `={{ $('Config').first().json.base_url }}/api/bookmarks/check/` y `…/api/bookmarks/`; la URL del cliente viaja solo
   en la query `url` del check y en el cuerpo del POST, nunca en `url` del nodo.
5. `sin-etiquetar.json` (minimización; reemplaza la paginación):
   - `Listar marcadores` → renombrar a `Contar sin etiquetas`: `method: GET`, misma `url`
     (`={{ $('Config').first().json.base_url }}/api/bookmarks/`), misma autenticación, `sendQuery: true` con
     `queryParameters.parameters` exactamente `[{"name": "q", "value": "!untagged"}, {"name": "limit", "value": "1"}]`
     (los dos valores son **texto**), y `options: {}` (**sin** `pagination`).
   - Borrar los nodos `Separar resultados` (Split Out), `Sin etiquetas` (Filter) y `Un solo aviso` (Limit).
   - Nuevo IF `Hay sin etiquetar` (`typeVersion` 2.2, misma estructura de `conditions` que el paso 3) con una condición
     `"leftValue": "={{ $json.count }}"`, `"rightValue": 0` (**número** JSON, no texto: con `typeValidation: "strict"` un
     `"0"` haría fallar el nodo), `"operator": {"type": "number", "operation": "gt"}`. Salida
     verdadera → `Enviar aviso`; salida falsa → nuevo `Sin pendientes` (`n8n-nodes-base.noOp`, 1).
   - `Enviar aviso.text` exactamente:
     `=Hay {{ $json.count }} marcadores sin etiquetas. Revísalos en {{ $('Config').first().json.base_url }}/bookmarks?q=!untagged`
     (asunto igual que hoy). Nada de títulos ni URLs de marcadores.
   - Conexiones: `Cada semana` → `Config` → `Contar sin etiquetas` → `Hay sin etiquetar` → (`Enviar aviso` | `Sin pendientes`).
6. `.github/workflows/ci.yml`: justo después de `      - run: node --test n8n/test/workflows.test.mjs` una línea en
   blanco y `      - run: node --test n8n/test/linkding-ssrf.test.mjs` (misma sangría); justo después, otra línea en blanco y
   `      - run: node --test n8n/test/linkding-sin-etiquetar.test.mjs` (misma sangría; crítica ronda 4, objeción 2).
   No tocar otros pasos.
7. `n8n/README.md`: reemplazar el párrafo de `n8n/README.md:90-92` («Las ejecuciones con error sí se guardan…») por:
   «Las ejecuciones con error **no** se guardan (`saveDataErrorExecution: "none"`); el `errorWorkflow` del cliente
   igual recibe el mensaje y el nodo que falló. Si se activa temporalmente "Save failed production executions" para
   depurar, rigen:» seguido de dos líneas de código `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`, y
   «después de depurar, volver a apagarlo», y cerrar con «confirmados en
   <https://docs.n8n.io/hosting/configuration/environment-variables/executions/>» (crítica ronda 4, objeción 4: el
   párrafo reemplazado era el único enlace a esa página). En la tabla de nodos: agregar `n8n-nodes-base.noOp` y quitar
   `splitOut`, `filter` y `limit` si ya no los usa ningún workflow. La fila de `GET /api/bookmarks/` de la tabla de
   endpoints NO se toca en esta tarea: la reemplaza la Tarea 3 (crítica ronda 5, objeción 1).

**Tests de aceptación:** los dos archivos de test enteros en verde (todos los rojos de la Tarea 1 pasan; el resto es
regresión). Los JSON parsean. La comprobación de `sin-etiquetar` (rojo hoy) pasa.

**Verificación** (primero el rojo de la comprobación de `sin-etiquetar`, que hoy falla porque pagina):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 2 --rojo 'python3 -c "import json; w = json.load(open(\"n8n/workflows/sin-etiquetar.json\")); h = [n for n in w[\"nodes\"] if n[\"type\"] == \"n8n-nodes-base.httpRequest\"]; assert len(h) == 1; p = h[0][\"parameters\"]; assert {(x[\"name\"], x[\"value\"]) for x in p[\"queryParameters\"][\"parameters\"]} == {(\"q\", \"!untagged\"), (\"limit\", \"1\")}; assert \"pagination\" not in p.get(\"options\", {}); assert not [n for n in w[\"nodes\"] if n[\"type\"] in (\"n8n-nodes-base.splitOut\", \"n8n-nodes-base.filter\", \"n8n-nodes-base.limit\")]; c = [n for n in w[\"nodes\"] if n[\"name\"] == \"Hay sin etiquetar\"][0][\"parameters\"][\"conditions\"][\"conditions\"]; assert len(c) == 1 and c[0][\"operator\"] == {\"type\": \"number\", \"operation\": \"gt\"} and type(c[0][\"rightValue\"]) is int and c[0][\"rightValue\"] == 0 and c[0][\"leftValue\"] == \"={{ \$json.count }}\"; m = w[\"connections\"][\"Hay sin etiquetar\"][\"main\"]; assert [x[\"node\"] for x in m[0]] == [\"Enviar aviso\"] and [x[\"node\"] for x in m[1]] == [\"Sin pendientes\"]; t = [n for n in w[\"nodes\"] if n[\"name\"] == \"Enviar aviso\"][0][\"parameters\"][\"text\"]; assert t.startswith(\"=Hay {{ \$json.count }} marcadores sin etiquetas. Revísalos en \") and t.endswith(\"/bookmarks?q=!untagged\") and t.count(\"{{\") == 2, t"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 2 'python3 -c "import json; w = json.load(open(\"n8n/workflows/sin-etiquetar.json\")); h = [n for n in w[\"nodes\"] if n[\"type\"] == \"n8n-nodes-base.httpRequest\"]; assert len(h) == 1; p = h[0][\"parameters\"]; assert {(x[\"name\"], x[\"value\"]) for x in p[\"queryParameters\"][\"parameters\"]} == {(\"q\", \"!untagged\"), (\"limit\", \"1\")}; assert \"pagination\" not in p.get(\"options\", {}); assert not [n for n in w[\"nodes\"] if n[\"type\"] in (\"n8n-nodes-base.splitOut\", \"n8n-nodes-base.filter\", \"n8n-nodes-base.limit\")]; c = [n for n in w[\"nodes\"] if n[\"name\"] == \"Hay sin etiquetar\"][0][\"parameters\"][\"conditions\"][\"conditions\"]; assert len(c) == 1 and c[0][\"operator\"] == {\"type\": \"number\", \"operation\": \"gt\"} and type(c[0][\"rightValue\"]) is int and c[0][\"rightValue\"] == 0 and c[0][\"leftValue\"] == \"={{ \$json.count }}\"; m = w[\"connections\"][\"Hay sin etiquetar\"][\"main\"]; assert [x[\"node\"] for x in m[0]] == [\"Enviar aviso\"] and [x[\"node\"] for x in m[1]] == [\"Sin pendientes\"]; t = [n for n in w[\"nodes\"] if n[\"name\"] == \"Enviar aviso\"][0][\"parameters\"][\"text\"]; assert t.startswith(\"=Hay {{ \$json.count }} marcadores sin etiquetas. Revísalos en \") and t.endswith(\"/bookmarks?q=!untagged\") and t.count(\"{{\") == 2, t"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 2 'node --test n8n/test/workflows.test.mjs n8n/test/linkding-ssrf.test.mjs n8n/test/linkding-sin-etiquetar.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 2 'python3 -c "import glob, json; [print(f) or (lambda ids: None if len(ids) == len(set(ids)) else exit(f + \": id de nodo repetido\"))([n[\"id\"] for n in json.load(open(f))[\"nodes\"]]) for f in sorted(glob.glob(\"n8n/workflows/*.json\"))]"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 2 'python3 -c "import glob, json; fs = sorted(glob.glob(\"n8n/workflows/*.json\")); assert fs; [json.load(open(f)) for f in fs]"'
```

**Commit:** `fix(n8n): guardar-enlace solo acepta URLs https de dominios autorizados antes de llamar a linkding (SSRF); sin-etiquetar cuenta sin bajar marcadores`
(rutas: `n8n/workflows/guardar-enlace.json n8n/workflows/sin-etiquetar.json n8n/README.md .github/workflows/ci.yml`).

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

- **Sección `## Seguridad: URLs que linkding consulta (SSRF)`** (r6): linkding sale a buscar título y descripción de
  cada URL guardada; por eso `guardar-enlace` solo acepta `https://` de los dominios de `Config.url_permitida_regex`
  (sin usuario, sin puerto, sin IP, sin `localhost`) y responde `422` a lo demás. Cómo reemplazar `REEMPLAZAR\.example`
  por el dominio del cliente y cómo autorizar varios (`(dominio1\.cl|dominio2\.cl)`), con el aviso de que un dominio
  autorizado que redirija o resuelva a una IP interna sigue siendo un riesgo (autorizar solo dominios propios o de
  confianza). Advertir que la regex de fábrica autoriza **todos los subdominios** del dominio (`([a-z0-9]…\.)*`): si el
  dominio tiene nombres internos (DNS de horizonte dividido: `intranet.cliente.cl`, `gitlab.cliente.cl`), restringirla
  a hosts exactos quitando ese grupo, p. ej. `^(?=.{1,2048}$)https://(www\.)?cliente\.cl(/[A-Za-z0-9._~!$&'()*+,;=:@%/?#-]*)?$`.
  Incluir la prueba manual tras importar: enviar `{"url": "https://10.0.0.1/"}` al webhook y comprobar que responde
  `422` sin crear el marcador. Advertir que no se envíen URLs con datos personales, tokens ni credenciales en la ruta o la query
  (linkding las guarda y las consulta).
- En la misma sección: «el host debe venir en minúsculas; un host con mayúsculas responde 422». Y que, según la
  configuración de linkding, la URL también puede llegar a terceros: al proveedor de favicons (`LD_FAVICON_PROVIDER`,
  por defecto Google, si el perfil del usuario dedicado activa favicons) y a Internet Archive (snapshots en tareas de
  fondo; `LD_DISABLE_BACKGROUND_TASKS=True` las apaga), citando `options.md` de v1.47.0; recomendar revisar esas
  opciones del perfil del usuario dedicado y no definir `LD_ALLOWED_INTERNAL_HOSTS`.
- Reescribir lo que en el README contradice los JSON, **identificado por su texto** (los números de línea se mueven
  tras la Tarea 2):
  - Sección «## Versión mínima de n8n», párrafo «Evidencia: …»: quitar Split Out, Limit, Filter y la frase de las
    opciones de paginación (`updateAParameterInEachRequest`, `completeExpression`, `limitPagesFetched`, `maxRequests`);
    agregar «No Op `1`».
  - Fila de la tabla de endpoints que empieza con `` | `GET /api/bookmarks/` (`limit`, `offset` ``: reemplazarla
    entera por esta fila literal (crítica ronda 5, objeción 2):
    `` | `GET /api/bookmarks/` (`q=!untagged`, `limit=1`; respuesta `count`; sin paginar) | https://linkding.link/api/#bookmarks | linkding 1.47.0 | ``
  - Sección «## Versión mínima de n8n» (crítica ronda 5, objeción 3): en la frase final, dejar solo
    `removeItemsUpToStoredIncrementalKey` (por id numérico) y explicar que el modo por fecha
    (`removeItemsUpToStoredDate`) no se usa porque pierde ítems con la misma marca de tiempo o con reloj desfasado;
    el nombre `removeItemsUpToStoredDate` no debe quedar escrito en el README.
  - Sección «## Qué reemplazar en `Config`» (crítica ronda 5, objeción 4): agregar el punto
    «`url_permitida_regex` (solo `guardar-enlace`): reemplazar `REEMPLAZAR\.example` por el dominio propio con cada
    punto escrito `\.` (p. ej. `cliente\.cl`); mientras no se cambie, el webhook responde 422 a toda URL.»
  - Primera línea que dice que los workflows «no guardan ejecuciones exitosas» (crítica ronda 5, objeción 6):
    cambiarla a «no guardan ejecuciones exitosas ni fallidas (`saveDataSuccessExecution` y `saveDataErrorExecution:
    "none"`)».
  - Fila que empieza con `` | `sin-etiquetar.json` ``: «Cada lunes 08:00 → `Config` → `GET /api/bookmarks/?q=!untagged&limit=1`
    → si `count > 0`, un correo con el conteo y el enlace al panel; si es 0, no hay correo».
  - Párrafo que empieza con «Paginación de `sin-etiquetar`»: borrarlo entero.
  - Fila que empieza con `` | `guardar-enlace.json` `` y el punto «Límites validados» de la sección de activar el
    webhook: agregar «host en `Config.url_permitida_regex`; si no calza, **422**».
  - Sección «Seguridad: URLs que linkding consulta (SSRF)» (crítica ronda 4, objeción 5): decir explícitamente
    «cada punto del dominio se escribe `\.`; sin la barra el filtro deja pasar otros dominios», con el ejemplo
    `cliente\.cl` (sin barra, `cliente.cl` también acepta `cliente-cl` o `clienteXcl`).
  - Sección «## Pruebas»: citar `node --test n8n/test/workflows.test.mjs n8n/test/linkding-ssrf.test.mjs n8n/test/linkding-sin-etiquetar.test.mjs`.
- En `sin-etiquetar`: que cuenta los marcadores **no archivados del usuario dedicado** (los que crea `guardar-enlace`)
  y que el enlace del correo muestra los del usuario que inicia sesión. Que cuenta con `q=!untagged&limit=1` y lee `count` (exacto, sin bajar marcadores), citando
  `bookmarks/queries.py:411-412` de linkding v1.47.0 porque `search.md` no documenta `!untagged`.

**Verificación** (primero el rojo: hoy el README no menciona `url_permitida_regex`, subdominios ni `!untagged`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 3 --rojo 'bash -c "grep -q url_permitida_regex n8n/README.md && grep -q 422 n8n/README.md && grep -qi subdominio n8n/README.md && grep -qi minúsculas n8n/README.md && grep -q LD_FAVICON_PROVIDER n8n/README.md && grep -q \"!untagged\" n8n/README.md && grep -q linkding-ssrf.test.mjs n8n/README.md && grep -qi \"datos personales\" n8n/README.md && ! grep -qi \"con error sí se guardan\" n8n/README.md && ! grep -q \"Split Out\" n8n/README.md && ! grep -qi offset n8n/README.md && grep -qi \"no archivados\" n8n/README.md && grep -q LD_DISABLE_BACKGROUND_TASKS n8n/README.md && grep -q LD_ALLOWED_INTERNAL_HOSTS n8n/README.md && grep -q 10.0.0.1 n8n/README.md && grep -qi \"Internet Archive\" n8n/README.md && grep -q \"environment-variables/executions\" n8n/README.md && grep -qF \"cliente\\.cl\" n8n/README.md && ! grep -qF \"| … |\" n8n/README.md && ! grep -q removeItemsUpToStoredDate n8n/README.md && grep -A8 \"Qué reemplazar en\" n8n/README.md | grep -q url_permitida_regex && grep -q \"ni fallidas\" n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 3 'node --test n8n/test/workflows.test.mjs n8n/test/linkding-ssrf.test.mjs n8n/test/linkding-sin-etiquetar.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 3 'bash -c "grep -q url_permitida_regex n8n/README.md && grep -q 422 n8n/README.md && grep -qi subdominio n8n/README.md && grep -qi minúsculas n8n/README.md && grep -q LD_FAVICON_PROVIDER n8n/README.md && grep -q \"!untagged\" n8n/README.md && grep -q linkding-ssrf.test.mjs n8n/README.md && grep -qi \"datos personales\" n8n/README.md && ! grep -qi \"con error sí se guardan\" n8n/README.md && ! grep -q \"Split Out\" n8n/README.md && ! grep -qi offset n8n/README.md && grep -qi \"no archivados\" n8n/README.md && grep -q LD_DISABLE_BACKGROUND_TASKS n8n/README.md && grep -q LD_ALLOWED_INTERNAL_HOSTS n8n/README.md && grep -q 10.0.0.1 n8n/README.md && grep -qi \"Internet Archive\" n8n/README.md && grep -q \"environment-variables/executions\" n8n/README.md && grep -qF \"cliente\\.cl\" n8n/README.md && ! grep -qF \"| … |\" n8n/README.md && ! grep -q removeItemsUpToStoredDate n8n/README.md && grep -A8 \"Qué reemplazar en\" n8n/README.md | grep -q url_permitida_regex && grep -q \"ni fallidas\" n8n/README.md"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 3 'bash -c "grep -q Descartados n8n/README.md && grep -qi \"Sustainable Use\" n8n/README.md && grep -qE \"n8n >= [0-9]\" n8n/README.md && grep -q docs.n8n.io n8n/README.md"'
```

**Commit:** `docs(n8n): README explica el filtro SSRF de guardar-enlace, el conteo con !untagged y la retención de ejecuciones con error`
(ruta: `n8n/README.md`).

Criterio de revisión (no automatizable): el README dice la verdad sobre lo que hacen los JSON (retención, filtro,
conteo); cualquier frase que contradiga el código es CAMBIOS.

## Cierre local (verificación final; sin número de tarea a propósito: crítica ronda 4, objeción 1, regla 4 de `comprobar-entrega.sh`)

Sin commit (no cambia archivos). Salida 1 de `red-team-fuzzer` o `universal-pattern-detector` = hallazgo alto: parar y
reportar en `bloqueo.md`, no tocar el escáner. La CI en GitHub la corre el coordinador tras el push.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 final 'node --test n8n/test/workflows.test.mjs n8n/test/linkding-ssrf.test.mjs n8n/test/linkding-sin-etiquetar.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 final 'bash -c "! git log 88107ca..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-linkding-r6 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

## Fuera de alcance

- Cobros, pagos, facturación (tanda aparte, zona sensible). Tocar la app del kit, su compose o su documentación fuera
  de `n8n/`. Desplegar n8n. Push, PR o merge **por el constructor** (los hace el coordinador tras APROBADO; zona
  sensible: PR abierta sin merge hasta la confirmación de otra casa).
- Resolución DNS y redirecciones dentro de linkding (un dominio autorizado que apunte o redirija a una IP interna):
  no se controla desde n8n; queda documentado en el README como riesgo residual del cliente.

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

r5.1 (9-dic, dev-8e): solo cambia la redacción de la Tarea 2: la credencial `linkding-api` y el `HTTP Request` se
exigen solo cuando el workflow consulta la API (lo mostró la crítica de docuseal). Sin otra crítica de la plantilla.

Convergida por decisión del coordinador dev-8e (9-dic). Las 4 objeciones de la ronda 5 (veracidad de la clase, ramas
imposibles, contenido detrás de un nombre permitido, URL oficial) se cubren en la crítica a la medida de cada kit y en
la revisión del JSON construido.

r6 (10-dic, carril c13): por decisión de César del 10-dic («solo Claude Opus + modelos baratos») la crítica a la
medida la hace Opus vía `ARQ_CRITICOS=opus sellar`, no Codex.

## Zona sensible: sí (SSRF: el webhook recibe URLs que linkding consulta). Revisa Claude Opus; el merge espera la confirmación de otra casa.

## Datos de cliente: no

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1-3 en el carril c13, 4 y 5 en esta tanda). La ronda 5 dejó seis objeciones; las seis
se corrigieron en este plan sin otra ronda (`ARQ_CRITICA_PLAN=0`, decisión de César del 10-dic):

1. Tareas 2 y 3 sobre la misma fila del README: la Tarea 2 ya no toca la fila; solo la Tarea 3. Menor (orden de
   edición del README, sin efecto en los JSON).
2. Fila con `| … |` literal: la fila completa va escrita y el grep exige que no quede `| … |`. Menor (documentación).
3. README recomendaba el modo por fecha de `Remove Duplicates`: la Tarea 3 lo quita y el grep lo comprueba. Menor
   (ningún workflow del kit usa `Remove Duplicates`).
4. `url_permitida_regex` faltaba en «Qué reemplazar en `Config`»: se agrega y el grep lo comprueba. Menor (el filtro
   falla cerrado: 422 a todo).
5. (Seguridad, resuelta) Un nodo intermedio entre el IF y `Verificar enlace` podía reescribir `body.url`: el test SSRF
   literal ahora exige que la salida verdadera del IF vaya directo al GET `/check/`, y el `POST` lee de `Config`. Ya
   no queda abierta: el test falla con cualquier nodo intermedio.
6. Primera línea del README incompleta: se corrige y el grep lo comprueba. Menor.

El revisor Opus comprueba en el código que el test SSRF trae la aserción de la objeción 5 y que el README cumple los
greps de la Tarea 3.

PLAN_LISTO
