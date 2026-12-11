# terreno-direccion-cliente: el cliente de terreno aprende la dirección de trabajo

Primera mitad de lo que era `terreno-asistentes` (el plan se partió en la ronda 10). Este plan cubre SOLO el contrato
entre cliente y servidor de la dirección de trabajo: el tipo `Bootstrap`, la llamada `PUT`, la dirección local en
IndexedDB, las dos precondiciones del backend y la compuerta de la cola. No agrega pantallas ni componentes
visibles; eso es `terreno-asistentes-ui`, que depende de este plan. Mismo worktree
(`/home/cesar/ai-worktrees/inv-terreno-pwa`) y misma rama (`feature/terreno-asistentes`). Todo archivo:línea es de
`origin/develop` en `2ed5a9f` (merge de #39, backend `terreno-direccion-trabajo`).

## Diagnóstico

### Backend ya fusionado (#39) que este plan consume
- `PUT /api/v1/direccion-de-trabajo {direccion_id}` → 204 (`routes/api.php:119-120`, nombre
  `direccion-de-trabajo.fijar`, con `throttle:api-inventario-escritura`). Solo la cuenta general (`veTodo`) puede
  usarla: el encargado y las cuentas sin rol reciben 403, y un id inexistente da 422. `DELETE` (`:121-122`) la
  olvida. El valor vive en la SESIÓN del servidor.
- `GET /api/v1/bootstrap` trae `direccion_de_trabajo_id` (`app/Data/Inventario/BootstrapData.php:34`,
  `app/Http/Controllers/Api/V1/BootstrapController.php:100`). Para la cuenta general es lo elegido (o null); para el
  encargado, su dirección fija. Con dirección elegida, `recintos` e `indice` vienen acotados a ella; `direcciones`
  trae todas.
- **La prop compartida `inventario.direccion` NO cambia con la elección.** En modo `ronda` sigue en null
  (`app/Data/Terreno/Inventario/ContextoInventarioData.php:40-55`: null en `:43`; solo el encargado la lleva, en
  `:54`). La elección se conoce solo por `bootstrap.direccion_de_trabajo_id`. Un `router.reload` no vuelve a
  descargar el bootstrap, porque el efecto de `useInventarioLocal` depende de `[userId, direccionFija]`
  (`hooks/useInventarioLocal.ts:55` y `:141`).
- Lo de otra dirección responde 404 igual que lo inexistente, en lecturas y en escrituras (verificar, OCR, detalles,
  cerrar). El alta y abrir auditoría con un recinto de otra dirección responden 422.

### El cliente todavía no sabe nada de esto
- El tipo `Bootstrap` escrito a mano (`resources/js/terreno/lib/inventario/apiInventario.ts:29-34`) no tiene el
  campo, y `leerBootstrap` (`:80-122`) no lo lee. El bootstrap se guarda en IndexedDB con las claves en camelCase
  (`recintos[].direccionId`, `:101-102`) y se vuelve a leer con `bootstrapGuardado` (`:130-140`). Para validar ids
  ya existe `esIdentificador` (`:40-42`), y `llegaComoPagina` (`:199-203`) detecta una respuesta HTML de sesión
  vencida; las dos son privadas del mismo archivo.
- `useInventarioLocal` devuelve `{bootstrap, ronda, cargando, fijarRonda}` (`:163`). No hay forma de volver a pedir
  el bootstrap, ni de saber si lo que publica vino del servidor o de IndexedDB: en línea publica primero lo guardado
  con `cargando` en true (`aplicar(false)`, `:116-117`), y si la descarga falla se queda con eso (`:131-135`). `cargando` se pone en false al terminar (`:105-107`) y nunca vuelve a true. Si la descarga falla o
  devuelve null (`:119-133`), se queda con el bootstrap guardado sin avisar.
- `ClaveDeEstado` (`lib/inventario/colaInventario.ts:298`) es `'ronda' | 'bootstrap' | checklist-N`, y se lee y
  escribe con `leerEstado` (`:315`) y `guardarEstado` (`:330`). `contarMutaciones(userId)` (`:287`) cuenta la cola en
  IndexedDB.
- La cola (`hooks/useColaInventario.ts`) expone `pendientes`, `sinConexion` y `rechazadas` (`:52-57`, `:386`).
  - Todo 4xx que habla de la acción es rechazo definitivo (`:101`) y la mutación se borra (`:316`): **una escritura
    encolada para una dirección y enviada con la sesión acotada a otra se pierde con 404**.
  - Además la cola se vacía SOLA: al montar (`:344-351`) y al volver la red (`:353-357`).
  - `pendientes` nace en 0 (`:166`) y se llena de forma asíncrona con `refrescar()` (`:179-191`, que devuelve el
    número contado).

### Las dos precondiciones del backend (obligatorias)
1. **No cambiar de dirección con escrituras pendientes.**
   - Mientras la cola tenga mutaciones, no sale del teléfono ningún `PUT` hacia una dirección DISTINTA de la
     dirección local. La cuenta se hace con `contarMutaciones` en el momento de elegir, porque `cola.pendientes`
     puede ir un render atrasado.
   - El `PUT` de resincronización hacia la MISMA dirección local sí se permite con pendientes: no cambia la
     dirección de lo encolado, la vuelve a alinear con el servidor.
2. **Resincronizar al recibir el bootstrap.**
   - La elección se pierde al vencer la sesión, al cerrar sesión o si el `PUT` falla sin conexión; lo elegido en el
     teléfono sobrevive.
   - Con el bootstrap en mano, si hay dirección local y `direccion_de_trabajo_id` es distinto, se reenvía el `PUT`
     con la dirección local antes de habilitar escrituras (o se pide elegir de nuevo si esa dirección ya no existe).
   - **No se habilitan escrituras, ni se vacía la cola, mientras no se logre.**

«Dirección local» es el entero guardado en IndexedDB bajo la clave nueva `direccion-de-trabajo`, que se escribe
tras cada `PUT` con 204. Si no existe, vale `ronda.direccionId` de `useInventarioLocal` (teléfonos con una ronda de
la pantalla vieja). Si tampoco hay ronda, no hay dirección local. Se borra con el resto de la base al cerrar sesión
(`lib/colaOffline.ts:124` y `:341`).

## Patrones de diseño (Refactoring Guru)
**No.** Razón: la decisión es una función pura (`decidirDireccion`), escrita como tabla de reglas, y un hook ejecuta
una tabla de eventos (Tarea 2). El patrón State con clases y transiciones por objeto agregaría jerarquía sin ganar nada: hay
un solo contexto, y los estados no tienen comportamiento propio que encapsular. Se prueba completa sin DOM.

## Datos de cliente: no
Son activos e inventario municipal. IndexedDB suma solo un entero (el id de la dirección de trabajo) en la base de
la persona, que ya se borra al cerrar sesión. No hay datos de personas nuevos.

## Docker permitido
No. Este plan no tiene tests de base de datos: todo es Vitest y `tsc`. Prohibido `docker`, `docker compose`,
`tools/dev/test-aislado.sh`, `carga-segura` y `CARGA_MAX*`.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `resources/js/terreno/lib/inventario/apiInventario.ts` y su test: solo el campo del bootstrap y
    `fijarDireccionDeTrabajo`;
  - `resources/js/terreno/lib/inventario/colaInventario.ts`: solo sumar `'direccion-de-trabajo'` a `ClaveDeEstado`;
  - `resources/js/terreno/hooks/useColaInventario.ts` y su test: solo la opción `puedeSincronizar`;
  - `resources/js/terreno/hooks/useInventarioLocal.ts` y su test: solo `recargar` y `confirmado`;
  - `resources/js/terreno/lib/inventario/direccionDeTrabajo.ts` (nuevo) y su test;
  - `resources/js/terreno/hooks/useDireccionDeTrabajo.ts` (nuevo) y su test.
- Ediciones permitidas en tests existentes por el campo nuevo del tipo `Bootstrap`, y solo para sumar
  `direccionDeTrabajoId: null` al literal: `hooks/useInventarioLocal.test.ts:14` y
  `components/inventario/EncabezadoInventario.sesion.test.tsx:16`, si `tsc` los marca.
- Ninguna pantalla cambia. Nadie llama todavía a `useDireccionDeTrabajo`, y las llamadas existentes a
  `useColaInventario()` (sin argumento) se comportan igual que hoy.
- Si un test existente queda rojo, no se edita: `bloqueo.md` y se detiene.
- Sin dependencias nuevas. Prohibido: `composer`/`npm install`, Playwright, push y `claude-arquitecto.sh`. No editar
  `verificacion.txt` ni el plan. No leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks y sin
  atribución a una IA. Si un hook bloquea, se anota en `bloqueo.md` y se para.
- `ARQ_REPLAN_AUTO=0`.
- Verificación: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo registro va con
  `bash "$S/verificar.sh" terreno-direccion-cliente <N|final> [--rojo] '<comando>'`. En cada tarea, primero el
  `--rojo`, con los tests nuevos escritos y sin implementar: deben fallar por aserción, no por sintaxis ni por el
  import de un archivo inexistente. Después, el verde.

## Precondición (la hace el arquitecto al preparar el worktree)
- Partir de develop. La rama local `feature/terreno-asistentes` ya está contenida en develop y no tiene commits
  propios:
  `git -C /home/cesar/ai-worktrees/inv-terreno-pwa fetch origin develop && git -C /home/cesar/ai-worktrees/inv-terreno-pwa switch -C feature/terreno-asistentes origin/develop`
  `.superpowers/` está en `.gitignore:63`, así que los planes sobreviven al cambio de rama.
- Comprobación (la corre y la registra el constructor; si falla, `bloqueo.md` y se detiene):
  `bash "$S/verificar.sh" terreno-direccion-cliente 0 'set -e; git merge-base --is-ancestor 2ed5a9f HEAD; test "$(git branch --show-current)" = feature/terreno-asistentes; grep -q "direccion-de-trabajo.fijar" routes/api.php; grep -q "direccion_de_trabajo_id" app/Data/Inventario/BootstrapData.php'`

## Tarea 1: el contrato y la infraestructura
1. `apiInventario.ts`:
   - `Bootstrap` (`:29-34`) suma `direccionDeTrabajoId: number | null`.
   - `leerBootstrap` (`:80-122`) lo lee de `json.direccion_de_trabajo_id ?? json.direccionDeTrabajoId` (la API y lo
     guardado, igual que `direccionId` en `:101-102`) con `esIdentificador`. Cualquier otra cosa, o un id que no
     esté entre las `direcciones` leídas, da null.
   - `fijarDireccionDeTrabajo(direccionId: number): Promise<'ok' | 'no_existe' | 'prohibido' | 'sin_senal' | 'error'>`:
     - llama a `axios.put('/api/v1/direccion-de-trabajo', { direccion_id: direccionId }, { headers: { Accept: 'application/json' } })`;
       axios ya manda `X-XSRF-TOKEN`;
     - 204 → `'ok'`; 422 → `'no_existe'`; 403 → `'prohibido'`; un error sin `response` (red) → `'sin_senal'`;
     - cualquier otro status, o una respuesta HTML (`llegaComoPagina`), → `'error'`;
     - nunca lanza.
2. `colaInventario.ts:298`: `ClaveDeEstado` suma `'direccion-de-trabajo'`.
3. `useInventarioLocal.ts`:
   - Suma al tipo (`:27-33`) y al retorno (`:163`):
     - `recargar: () => Promise<Bootstrap | null>`;
     - `confirmado: boolean`: true solo si la ÚLTIMA corrida del efecto obtuvo un bootstrap de
       `descargarBootstrap()` (no null). Sin red, con descarga fallida o mientras descarga, vale false. Lo que
       llega de IndexedDB nunca confirma nada.
   - `recargar` crea una promesa, guarda su `resolve` en el ref `recargaPendiente` (si ya había uno, lo resuelve con
     `null` antes) e incrementa un contador `version` que entra en las dependencias del efecto (`:141`).
   - Al comenzar cada corrida, el efecto reclama el resolutor: `const resolver = recargaPendiente.current;
     recargaPendiente.current = null;`. Así el cleanup de la corrida anterior no puede resolver la promesa nueva.
   - `resolver` se llama UNA vez en todos los caminos de salida:
     - con el bootstrap RECIÉN DESCARGADO (`descargado`, `:120-123`);
     - con `null` si `userId === null` (`:68-74`), sin red (`:110-114`), si la descarga devolvió null o lanzó
       (`:122`, `:131`), o en el cleanup de esa corrida si todavía no se resolvió.
   - Un `useEffect(() => () => recargaPendiente.current?.(null), [])` resuelve con `null` lo que quede al
     desmontar. La promesa nunca rechaza ni resuelve con el bootstrap guardado. El resto del efecto no cambia.
4. `useColaInventario.ts`:
   - La firma pasa a `useColaInventario(opciones: { puedeSincronizar?: boolean } = {})`, con `true` por defecto: las
     llamadas sin argumento no cambian. El valor vive en el ref `puedeSincronizarRef`, actualizado en cada render.
   - El ref se mira:
     - al entrar en `sincronizar()` (`:280`): si es false, sale sin mandar nada;
     - al inicio de CADA iteración del `for` (`:295`), antes de `mandar(mutacion)`: si es false, corta con `break`
       sin sacar nada (igual que la pausa, `:306-314`);
     - después de `await refrescar()` en el efecto de montaje (`:344-351`), nunca antes;
     - en `alVolverLaRed` (`:353-357`), que con false solo baja `sinConexion`.
   - El reintento programado (`programarReintento`) termina en `sincronizar()`, así que la guarda de entrada lo
     cubre.
   - `enviar` no cambia.
   - Al pasar de false a true: `if ((await refrescar()) > 0 && navigator.onLine) sincronizar()`, una vez. El estado
     `pendientes` no sirve para decidir esto, porque nace en 0 (`:166`).

Tests (Vitest):
- `apiInventario.test.ts`:
  - `leerBootstrap`:
    - `direccion_de_trabajo_id: 1` → `direccionDeTrabajoId: 1`;
    - `direccionDeTrabajoId: 1` (lo guardado) → 1;
    - `'1'`, `0`, `-3` o ausente → null;
    - un id que no está en `direcciones` → null.
  - `fijarDireccionDeTrabajo`, con axios mockeado:
    - 204 → `'ok'`, y se llamó con `('/api/v1/direccion-de-trabajo', { direccion_id: 5 }, …)`;
    - 422 → `'no_existe'`; 403 → `'prohibido'`;
    - error sin `response` → `'sin_senal'`;
    - 500 → `'error'`; una respuesta con `content-type: text/html` → `'error'`.
- `useInventarioLocal.test.ts`, casos nuevos (mismo arranque que el archivo, `descargarBootstrap` mockeado en
  `:12`):
  - al montar en línea con descarga buena, `confirmado` termina en true; con descarga que lanza, termina en false y
    `bootstrap` queda con lo guardado; sin red, false;
  - `await recargar()` llama una vez más a `descargarBootstrap` y resuelve con el bootstrap descargado, con
    `direccionDeTrabajoId` incluido;
  - si esa descarga lanza o devuelve null → resuelve `null`, y `confirmado` queda false;
  - sin red → resuelve `null` sin llamar a `descargarBootstrap`;
  - con `auth.usuario` null → resuelve `null`;
  - dos `recargar()` seguidos → el primero resuelve `null` y el segundo, con el bootstrap;
  - desmontar con una recarga en curso → resuelve `null`;
  - el primer `recargar()` tras montar NO resuelve `null` por el cleanup de la corrida inicial: resuelve con el
    bootstrap.
- `useColaInventario.test.ts`, casos nuevos (`listarMutaciones`/`contarMutaciones` y axios mockeados, dos mutaciones
  guardadas; fake timers donde se diga):
  - con `puedeSincronizar: false`, no sale ninguna petición ni al montar ni al disparar `online`;
  - con `puedeSincronizar: false`, llamar a `result.current.sincronizar()` no hace ninguna petición;
  - al rerender con true, sale; con true antes de que `contarMutaciones` resuelva (promesa diferida), sale igual
    cuando resuelve;
  - **corte a mitad de recorrido**: la primera petición queda pendiente; mientras tanto, rerender con false; al
    resolverla, la segunda mutación NO sale y sigue en la cola;
  - **reintento**: un 429 programa el reintento; rerender con false; avanzar el reloj más allá del reintento no hace
    ninguna petición;
  - sin argumento, se comporta como hoy: sale al montar.

Verificación de la Tarea 1:
- `--rojo`: `bash "$S/verificar.sh" terreno-direccion-cliente 1 --rojo 'npx vitest run resources/js/terreno/lib/inventario/apiInventario.test.ts resources/js/terreno/hooks/useInventarioLocal.test.ts resources/js/terreno/hooks/useColaInventario.test.ts'`
- verde: `bash "$S/verificar.sh" terreno-direccion-cliente 1 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 2: la máquina de estados de la dirección de trabajo
La máquina es cerrada: la decisión pura (2.1) y la tabla de eventos (2.2) son TODO el comportamiento. Lo que no está
en las tablas no ocurre, y los tests recorren cada fila.

### 2.1 `lib/inventario/direccionDeTrabajo.ts` (puro, sin React)
- `type TipoDireccion = 'sin_inventario' | 'cargando' | 'sin_datos' | 'sin_elegir' | 'adoptar' | 'resincronizar'
  | 'sin_senal' | 'fallo' | 'lista'` y `type EstadoDireccion = { tipo: TipoDireccion; direccionId: number | null }`.
- `type Entradas = { modo: string | null; direccionFija: number | null; leyendoLocal: boolean; local: number | null;
  servidor: number | null | undefined; cargando: boolean; confirmado: boolean; enLinea: boolean;
  bloqueo: null | 'fallo' | 'sin_senal' }`. `servidor` es `bootstrap?.direccionDeTrabajoId`, o `undefined` si no hay
  bootstrap. `bloqueo` es el resultado de un intento fallido, que el hook guarda (2.2).
- `decidirDireccion(e: Entradas): EstadoDireccion`. Tabla de decisión: se toma la PRIMERA fila que se cumple, y la
  última siempre se cumple.

| # | Condición | Resultado (`tipo`, `direccionId`) |
|---|---|---|
| D1 | `modo !== 'ronda' && modo !== 'direccion_fija'` | `sin_inventario`, null |
| D2 | `modo === 'direccion_fija' && direccionFija === null` | `sin_inventario`, null |
| D3 | `modo === 'direccion_fija'` | `lista`, `direccionFija` |
| D4 | `leyendoLocal` | `cargando`, null |
| D5 | `bloqueo !== null` | `bloqueo`, `local` |
| D6 | `cargando && (enLinea \|\| servidor === undefined)` | `cargando`, null |
| D7 | `servidor === undefined` | `sin_datos`, null |
| D8 | `enLinea && !confirmado` (en línea, y la descarga no confirmó: lo de IndexedDB no vale como servidor) | `fallo`, `local` |
| D9 | `local === null && servidor === null` | `sin_elegir`, null |
| D10 | `local === null` | `adoptar`, `servidor` |
| D11 | `local === servidor` | `lista`, `local` |
| D12 | `enLinea` | `resincronizar`, `local` |
| D13 | (si no) | `sin_senal`, `local` |

- Sin red, con un bootstrap guardado, D11 deja trabajar en `lista` (las escrituras quedan en la cola). La cola no se
  vacía hasta confirmar, por la regla de `puedeSincronizar`.
- `puedeEscribir(estado) = estado.tipo === 'lista'`.
- `puedeSincronizar(estado, modo, confirmado) = estado.tipo === 'sin_inventario' || modo === 'direccion_fija' ||
  (confirmado && (estado.tipo === 'lista' || estado.tipo === 'sin_elegir'))`.
  - Con `sin_elegir` confirmado, el servidor no tiene dirección y no acota: lo encolado no cae en 404 por dirección.
  - El encargado tiene la dirección fija en el servidor y no puede derivar.
  - Exigir `confirmado` cierra la ventana del evento `online`: sin red se pudo estar en `lista` con lo guardado, y
    al volver la red la cola no sale hasta que una descarga confirme.
- `puedeCambiarDireccion({actual, nueva, pendientes}) = pendientes === 0 || nueva === actual` (precondición 1).

### 2.2 `hooks/useDireccionDeTrabajo.ts`
- **Firma:** `useDireccionDeTrabajo(local: EstadoInventarioLocal): { estado: EstadoDireccion; direccionId: number | null;
  nombre: string | null; puedeEscribir: boolean; puedeSincronizar: boolean; elegir: (id: number) =>
  Promise<'ok' | 'bloqueada' | 'sin_senal' | 'error'>; reintentar: () => void }`.
  - Quien lo use hará `const dir = useDireccionDeTrabajo(local)` y después
    `const cola = useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`.
  - `nombre` es el de `local.bootstrap.direcciones` con `direccionId`, o `inventario.direccion?.nombre` para el
    encargado, o null.
- **Estado interno** (lo demás se deriva con `decidirDireccion` en cada render):
  - `localId: number | null` (la dirección local en memoria);
  - `leyendoLocal: boolean`;
  - `bloqueo: null | 'fallo' | 'sin_senal'`;
  - `enLinea` (de `navigator.onLine`);
  - refs `intentados: Set<string>` (pares `"local|servidor"`), `descartada: number | null` y `enCurso: boolean`.
- **`userId`** sale de `usePage().props.auth.usuario?.id ?? null`, y **`modo`/`direccionFija`** de
  `inventario?.modo ?? null` / `inventario?.direccion?.id ?? null`.
- `entero(v) = typeof v === 'number' && Number.isInteger(v) && v > 0 ? v : null` valida todo lo leído de IndexedDB o
  de la ronda (`colaInventario.ts:310-315` devuelve el valor crudo).

Tabla de eventos (estado × evento → acciones → estado siguiente, que siempre recalcula `decidirDireccion`):

| # | Evento | Cuándo aplica | Acciones |
|---|---|---|---|
| E1 | montar | `modo === 'ronda' && userId !== null` | `leyendoLocal = true`; `try { v = entero(await leerEstado(userId, 'direccion-de-trabajo')) } catch { v = null } finally { localId = v ?? (entero(local.ronda?.direccionId) !== descartada ? entero(local.ronda?.direccionId) : null); leyendoLocal = false }` |
| E2 | montar | `modo !== 'ronda' \|\| userId === null` | nada: `leyendoLocal` nace en false (D1-D3 deciden; con `userId` null y ronda, D9 o D10) |
| E3 | estado `adoptar` (efecto) | siempre | `localId = servidor`; `try { await guardarEstado(userId, 'direccion-de-trabajo', servidor) } catch {}` (la memoria manda aunque falle el disco) → D11 `lista` |
| E4 | estado `resincronizar` (efecto) | par `"localId\|servidor"` no está en `intentados` y `!enCurso` | agrega el par; `enCurso = true`; `r = await fijarDireccionDeTrabajo(localId)`; `enCurso = false`; sigue E5–E8 según `r` |
| E5 | E4 con `r === 'ok'` | — | `try { guardarEstado(…, localId) } catch {}`; `nuevo = await local.recargar()`; si `nuevo === null` o `nuevo.direccionDeTrabajoId !== localId` → `bloqueo = navigator.onLine ? 'fallo' : 'sin_senal'`; si coincide, nada (el render con el bootstrap nuevo da D11) |
| E6 | E4 con `'no_existe'` | — | `descartada = localId`; `try { guardarEstado(…, 'direccion-de-trabajo', null); guardarEstado(…, 'ronda', null) } catch {}`; `localId = null`; `void local.recargar()` → D9 `sin_elegir` o D10 `adoptar`, según el servidor |
| E7 | E4 con `'sin_senal'` | — | `bloqueo = 'sin_senal'` |
| E8 | E4 con `'prohibido'` o `'error'` | — | `bloqueo = 'fallo'` |
| E9 | `reintentar()` | cualquier estado | `bloqueo = null`; `intentados.clear()`; `void local.recargar()` → con el bootstrap nuevo, D11, D12 (vuelve a E4) o D9/D10 |
| E10 | evento `online` | — | `enLinea = true`; si `bloqueo !== null` o `!local.confirmado` → `reintentar()` |
| E11 | evento `offline` | — | `enLinea = false` (D13 o D11 con lo guardado) |
| E12 | `elegir(id)` | `userId === null` | devuelve `'error'` |
| E13 | `elegir(id)` | `userId !== null` | `pendientes = await contarMutaciones(userId)` (si lanza, 1); si `!puedeCambiarDireccion({actual: localId, nueva: id, pendientes})` → devuelve `'bloqueada'` SIN llamar a la API; si no, `r = await fijarDireccionDeTrabajo(id)` y sigue E14–E15 |
| E14 | E13 con `r === 'ok'` | — | `localId = id`; `try { guardarEstado(…, id) } catch {}`; agrega `"id\|servidor vigente"` a `intentados` (el render intermedio, con el bootstrap viejo, no manda otro `PUT`); `bloqueo = null`; `nuevo = await local.recargar()`; si `nuevo === null` o `nuevo.direccionDeTrabajoId !== id` → `bloqueo = navigator.onLine ? 'fallo' : 'sin_senal'`; devuelve `'ok'` (el `PUT` sí entró) |
| E15 | E13 con otra `r` | — | `'sin_senal'` → devuelve `'sin_senal'`; lo demás → devuelve `'error'`. El estado no cambia |

Tests (Vitest):
- `lib/inventario/direccionDeTrabajo.test.ts`:
  - `it.each` con UNA fila por cada regla D1–D13. Cada fila arma las entradas mínimas que hacen ganar esa regla
    y no una anterior, y afirma `tipo` y `direccionId`. Casos obligatorios dentro de esas filas:
    - D1 con `modo: 'otra'` y con null;
    - D6 con `{enLinea: true, cargando: true, local: 5, servidor: 5}` → `cargando`, nunca `lista`;
    - D8 con `{enLinea: true, cargando: false, confirmado: false, local: 5, servidor: 5}` → `fallo`;
    - D11 sin red con `confirmado: false` → `lista`;
  - `puedeSincronizar` para cada tipo × `confirmado` true/false, más el encargado;
  - `puedeEscribir` por tipo;
  - `puedeCambiarDireccion`: `{actual:5, nueva:7, pendientes:2}` → false; `{5,5,2}` → true; `{5,7,0}` → true;
    `{null,7,1}` → false.
- `hooks/useDireccionDeTrabajo.test.ts`:
  - **Mockeados:** `usePage`, `leerEstado`, `guardarEstado`, `contarMutaciones` y `fijarDireccionDeTrabajo`.
  - **`local`:** un objeto falso con `bootstrap`, `ronda`, `cargando`, `confirmado` y `recargar: vi.fn()`. Por
    defecto `recargar` resuelve con un bootstrap cuyo `direccionDeTrabajoId` es la última dirección fijada. Después
    de cada `recargar` resuelto, el test hace `rerender` con ese bootstrap en `local` (`local` no se actualiza
    solo).
  - **Casos, UNO por fila de eventos:**
    - E1:
      - IndexedDB con 5 → `localId` 5;
      - IndexedDB con `'5'`, `-1` o `{}` → se ignora y se usa la ronda;
      - `leerEstado` rechaza → `localId` null y deja de estar en `cargando`;
      - `leerEstado` diferido mientras el bootstrap ya trae 7 → `cargando` y sin `guardarEstado` hasta resolver;
        luego `PUT` con 5;
    - E2:
      - encargado → `lista` sin leer IndexedDB;
      - `modo` null → `sin_inventario`;
      - `userId` null con ronda → no queda en `cargando`;
    - E3: `guardarEstado` rechaza → igual `lista`;
    - E4: un solo `PUT` por par, aunque se re-renderice dos veces;
    - E5:
      - `recargar` → null → `fallo`;
      - `recargar` → 8 → `fallo`;
      - `recargar` → null sin red → `sin_senal`;
      - `recargar` → 5 → `lista`;
    - E6:
      - con servidor null → `sin_elegir`, `guardarEstado(7, 'ronda', null)` y sin un segundo `PUT` al
        re-renderizar con la misma ronda en memoria;
      - con servidor 8 → `adoptar` y luego `lista` con 8;
    - E7 → `sin_senal`;
    - E8 → `fallo`;
    - E9:
      - desde `fallo` → `recargar` y un segundo `PUT`, que con `'ok'` lleva a `lista`;
      - desde `sin_senal`, igual;
    - E10:
      - en `sin_senal`, disparar `online` → `reintentar` (segundo `PUT`);
      - con `confirmado` false → `recargar`;
    - E11: en `lista`, disparar `offline` → sigue en `lista` y `puedeSincronizar` false si no estaba confirmado;
    - E12 → `'error'`;
    - E13:
      - 2 mutaciones y `elegir(7)` con local 5 → `'bloqueada'` y `fijarDireccionDeTrabajo` NO se llamó;
      - 2 mutaciones y `elegir(5)` → sí se llama;
      - `contarMutaciones` rechaza → `'bloqueada'`;
    - E14:
      - con 0 mutaciones, `elegir(7)` → `PUT` con 7, `guardarEstado(…, 7)`, un solo `recargar`, y al rerender con el
        bootstrap todavía en 5, `expect(fijarDireccionDeTrabajo).toHaveBeenCalledTimes(1)`;
      - desde `fallo`, `elegir(7)` confirmado → `lista` (se limpia el bloqueo);
      - `recargar` → null → devuelve `'ok'` y queda en `fallo`;
    - E15: `'sin_senal'` → `'sin_senal'`; `'error'` → `'error'`; el estado no cambia.
  - **Precondición 2, de punta a punta:** local 5, servidor null, en línea y confirmado →
    - `puedeEscribir` y `puedeSincronizar` false hasta que el `PUT` responde y `recargar` confirma 5;
    - con 3 mutaciones en la cola, el `PUT` con 5 sale igual.

Verificación de la Tarea 2:
- `--rojo`: `bash "$S/verificar.sh" terreno-direccion-cliente 2 --rojo 'npx vitest run resources/js/terreno/lib/inventario/direccionDeTrabajo.test.ts resources/js/terreno/hooks/useDireccionDeTrabajo.test.ts'`
- verde: `bash "$S/verificar.sh" terreno-direccion-cliente 2 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Verificación final
- `bash "$S/verificar.sh" terreno-direccion-cliente final 'set -e; npx vitest run; npx tsc --noEmit; npm run build'`
- `bash "$S/verificar.sh" terreno-direccion-cliente final 'red-team-fuzzer .'`
- `bash "$S/verificar.sh" terreno-direccion-cliente final 'universal-pattern-detector --with-semgrep .'`
- No hay PR propio: los commits quedan en `feature/terreno-asistentes` y salen con `terreno-asistentes-ui`.

## Fuera de alcance
- Toda pantalla y todo componente visible: el paso de departamento, el aviso de estado de la dirección, el Inicio y
  los asistentes son de `terreno-asistentes-ui`.
- `consultarActivo` y el resto de la API que usan los asistentes: también de `terreno-asistentes-ui`.
- Cambiar la API o la autorización: es del plan `terreno-direccion-trabajo`, ya fusionado. La prop
  `inventario.direccion` en modo `ronda` sigue en null.
- Usar `DELETE /api/v1/direccion-de-trabajo` desde la app.
- Poner la compuerta en la ficha `Inventario/Activo.tsx` y en las pantallas viejas. Siguen con `useColaInventario()`
  sin argumento, como hoy.

## Crítica
Con `ARQ_CRITICOS=copilot,deepseek,opus` y `ARQ_DEEPSEEK_MUNI=1`.

PLAN_LISTO
