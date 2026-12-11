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
  el bootstrap. `cargando` se pone en false al terminar (`:105-107`) y nunca vuelve a true. Si la descarga falla o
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
**No.** Razón: la decisión es una función pura (`decidirDireccion`) que devuelve una unión discriminada de estados,
y un hook la ejecuta. El patrón State con clases y transiciones por objeto agregaría jerarquía sin ganar nada: hay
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
  - `resources/js/terreno/hooks/useInventarioLocal.ts` y su test: solo `recargar`;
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
   - `fijarDireccionDeTrabajo(direccionId: number): Promise<'ok' | 'no_existe' | 'prohibido' | 'sin_senal' | 'error'>`.
     - Llama a `axios.put('/api/v1/direccion-de-trabajo', { direccion_id }, { headers: { Accept: 'application/json' } })`;
       axios ya manda `X-XSRF-TOKEN`.
     - 204 → `'ok'`; 422 → `'no_existe'`; 403 → `'prohibido'`; un error sin `response` (red) → `'sin_senal'`.
     - Cualquier otro status, o una respuesta HTML (`llegaComoPagina`), → `'error'`.
     - Nunca lanza.
2. `colaInventario.ts:298`: `ClaveDeEstado` suma `'direccion-de-trabajo'`.
3. `useInventarioLocal.ts`:
   - Suma `recargar: () => Promise<Bootstrap | null>` al tipo (`:27-33`) y al retorno (`:163`).
   - `recargar` crea una promesa, guarda su `resolve` en un ref `recargaPendiente` e incrementa un contador `version`
     que entra en las dependencias del efecto (`:141`).
   - Cuando la corrida del efecto que disparó termina, resuelve la promesa con el bootstrap RECIÉN DESCARGADO
     (`descargado`, `:120-123`). Resuelve con `null` si no hay red (`:110-114`), si `descargarBootstrap` devolvió
     null o lanzó (`:122`, `:131`), o si la corrida se canceló (`vivo = false`: se desmontó o llegó otro `recargar`).
     Nunca resuelve con el bootstrap guardado ni rechaza.
   - Un `recargar` nuevo con otro pendiente resuelve el anterior con `null`. El resto del efecto no cambia.
4. `useColaInventario.ts`:
   - La firma pasa a `useColaInventario(opciones: { puedeSincronizar?: boolean } = {})`, con `true` por defecto: las
     llamadas sin argumento no cambian de comportamiento. El valor se guarda en un ref, que se mira DESPUÉS de cada
     `await refrescar()`, nunca antes.
   - Con `false`:
     - el efecto de montaje (`:344-351`) no llama a `sincronizar()`;
     - `alVolverLaRed` (`:353-357`) solo baja `sinConexion`;
     - `sincronizar()` y el reintento programado salen sin mandar nada;
     - `enviar` no cambia.
   - Al pasar de `false` a `true`: `if ((await refrescar()) > 0 && navigator.onLine) sincronizar()`, una vez. El
     estado `pendientes` no sirve para decidir esto, porque nace en 0 (`:166`).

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
  - `await recargar()` llama una vez más a `descargarBootstrap` y resuelve con el bootstrap descargado, con
    `direccionDeTrabajoId` incluido;
  - si esa descarga lanza o devuelve null → resuelve `null`, y `bootstrap` sigue siendo el anterior;
  - sin red (`navigator.onLine` false) → resuelve `null` sin llamar a `descargarBootstrap`;
  - dos `recargar()` seguidos → el primero resuelve `null`;
  - desmontar con una recarga en curso → resuelve `null`.
- `useColaInventario.test.ts`, casos nuevos (`listarMutaciones`/`contarMutaciones` y axios mockeados, una mutación
  guardada):
  - con `puedeSincronizar: false`, no sale ninguna petición ni al montar ni al disparar `online`;
  - al rerender con `true`, sale una vez;
  - con `true` antes de que `contarMutaciones` resuelva (promesa diferida), sale igual cuando resuelve;
  - sin argumento, se comporta como hoy: sale al montar.

Verificación de la Tarea 1:
- `--rojo`: `bash "$S/verificar.sh" terreno-direccion-cliente 1 --rojo 'npx vitest run resources/js/terreno/lib/inventario/apiInventario.test.ts resources/js/terreno/hooks/useInventarioLocal.test.ts resources/js/terreno/hooks/useColaInventario.test.ts'`
- verde: `bash "$S/verificar.sh" terreno-direccion-cliente 1 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 2: la decisión y el hook de la dirección de trabajo
1. `lib/inventario/direccionDeTrabajo.ts` (puro, sin React):
   - `type EstadoDireccion = {tipo:'sin_inventario'} | {tipo:'cargando'} | {tipo:'sin_datos'} | {tipo:'sin_elegir'}
     | {tipo:'adoptar', direccionId: number} | {tipo:'resincronizar', direccionId: number}
     | {tipo:'sin_senal', direccionId: number} | {tipo:'fallo', direccionId: number} | {tipo:'lista', direccionId: number}`.
   - `decidirDireccion({modo, direccionFija, local, servidor, cargando, enLinea})`, donde `servidor` es
     `bootstrap?.direccionDeTrabajoId` (`undefined` si no hay bootstrap). Las reglas, en este orden:
     - `modo === null` → `sin_inventario`;
     - `modo === 'direccion_fija'` → `lista` con `direccionFija` (el encargado no elige ni sincroniza); si
       `direccionFija === null` → `sin_inventario`;
     - `servidor === undefined` → `cargando` si `cargando`; si no, `sin_datos`;
     - `local === null && servidor === null` → `sin_elegir`;
     - `local === null` → `adoptar` con `servidor`;
     - `local === servidor` → `lista`;
     - si no: `resincronizar` con `local` si `enLinea`; si no, `sin_senal` con `local`.
     - `fallo` no lo produce `decidirDireccion`: lo impone el hook.
   - `puedeCambiarDireccion({actual, nueva, pendientes}) = pendientes === 0 || nueva === actual` (precondición 1).
   - `puedeEscribir(estado) = estado.tipo === 'lista'`.
   - `puedeSincronizar(estado) = ['lista', 'sin_elegir', 'sin_inventario'].includes(estado.tipo)`. Con `sin_elegir`
     el servidor no tiene dirección y no acota, así que lo encolado no puede caer en un 404 por dirección. En los
     demás estados la cola espera.
2. `hooks/useDireccionDeTrabajo.ts`: `useDireccionDeTrabajo(local: EstadoInventarioLocal)` devuelve
   `{estado, direccionId, nombre, puedeEscribir, puedeSincronizar, elegir, reintentar}`. Quien lo use hará
   `const dir = useDireccionDeTrabajo(local)` y después
   `const cola = useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`, sin dependencia circular.
   - **Entradas.**
     - `inventario` (modo y dirección fija) sale de `usePage`.
     - La dirección local se lee de IndexedDB (`leerEstado(userId, 'direccion-de-trabajo')`). Si no está, se usa
       `local.ronda?.direccionId`, salvo que ese id esté en el ref `descartada`.
     - `enLinea` es `navigator.onLine`, actualizado con los eventos `online`/`offline`.
   - **Carrera de la lectura.** Mientras `leerEstado` no resuelva (flag `leyendoLocal`, true al montar), el estado es
     `cargando`: no se adopta ni se resincroniza. Si no, un bootstrap que llegue antes que la lectura haría
     `adoptar(servidor)` y pisaría la dirección local.
   - **`adoptar`**: `guardarEstado(userId, 'direccion-de-trabajo', id)`, y el estado queda en `lista`.
   - **`resincronizar`**: UN `fijarDireccionDeTrabajo(local)` por par `(local, servidor)`, registrado en el ref
     `intentados`. Se permite con pendientes (precondición 1). Mientras tanto, `puedeEscribir` es false. Según la
     respuesta:
     - `'ok'` → guarda la dirección local y hace `const nuevo = await local.recargar()`. Si `nuevo` es null, o
       `nuevo.direccionDeTrabajoId !== local`, el estado pasa a `fallo` (o a `sin_senal` si no hay red). Si coincide,
       la decisión vuelve a `decidirDireccion`, que con el bootstrap nuevo da `lista`;
     - `'no_existe'` → borra `direccion-de-trabajo` y también `ronda` (`guardarEstado(userId, …, null)`), registra el
       id en `descartada` y llama a `local.recargar()`. El estado siguiente lo calcula `decidirDireccion`:
       `sin_elegir` si el servidor no tiene dirección, `adoptar` si ya trae una válida. No se fuerza ningún estado;
     - `'sin_senal'` → `sin_senal`;
     - `'prohibido'` o `'error'` → `fallo`.
   - **La recarga que no confirma** se decide con el valor que devuelve `await local.recargar()`, nunca mirando
     cómo cambia `local.cargando` (el batching de React puede juntar esos renders). Así el estado nunca queda en
     `resincronizar` con el par ya intentado.
   - **`reintentar()`**: borra de `intentados` el par vigente, quita el `fallo` y vuelve a hacer el `PUT` con la
     dirección local.
   - **`elegir(id): Promise<'ok' | 'bloqueada' | 'sin_senal' | 'error'>`**:
     - lee `pendientes = await contarMutaciones(userId)`; si la lectura falla, cuenta como 1;
     - si `!puedeCambiarDireccion({actual: local, nueva: id, pendientes})` → `'bloqueada'`, SIN llamar a la API;
     - si no, `fijarDireccionDeTrabajo(id)`. Con `'ok'`: guarda, registra `(id, servidor vigente)` en `intentados`
       (para que el render intermedio, con `local = id` y el bootstrap viejo, no mande un segundo `PUT`) y hace
       `const nuevo = await local.recargar()`. Si `nuevo` es null o trae otra dirección, el estado pasa a `fallo` (o
       `sin_senal`) igual que en `resincronizar`. En los dos casos `elegir` devuelve `'ok'`, porque el `PUT` sí
       entró;
     - `'sin_senal'` → `'sin_senal'`; cualquier otra respuesta → `'error'`.
   - **`nombre`**: el de `local.bootstrap.direcciones` con ese id, o `inventario.direccion.nombre` para el
     encargado.

Tests (Vitest):
- `lib/inventario/direccionDeTrabajo.test.ts`:
  - un caso por cada resultado de `decidirDireccion`, incluido el encargado con `direccionFija` null;
  - `puedeCambiarDireccion`: `{actual:5, nueva:7, pendientes:2}` → false; `{5,5,2}` → true; `{5,7,0}` → true;
    `{null,7,1}` → false;
  - `puedeEscribir` y `puedeSincronizar` para cada tipo.
- `hooks/useDireccionDeTrabajo.test.ts`. Mockeados: `usePage`, `leerEstado`, `guardarEstado`, `contarMutaciones` y
  `fijarDireccionDeTrabajo`. `local` es un objeto falso con `recargar: vi.fn()`, que por defecto resuelve con un
  bootstrap cuyo `direccionDeTrabajoId` es la dirección recién fijada. Casos:
  1. encargado → `lista`, `puedeEscribir` true, y `fijarDireccionDeTrabajo` no se llama;
  2. cuenta general, sin dirección local, servidor null → `sin_elegir`, `puedeEscribir` false, sin `PUT`;
  3. sin local, servidor 5 → `guardarEstado(7, 'direccion-de-trabajo', 5)` y `lista`;
  4. **precondición 2**: local 5 (IndexedDB), servidor null, en línea →
     - `fijarDireccionDeTrabajo(5)` una sola vez;
     - `puedeEscribir` y `puedeSincronizar` false hasta que responde;
     - con `'ok'` se llama a `recargar` y, cuando resuelve con servidor 5 (y el rerender trae ese bootstrap) → `lista`;
  5. local 5, servidor 7 → `fijarDireccionDeTrabajo(5)` (nunca 7);
  6. resincronización con `'error'` → `fallo` y `puedeEscribir` false; `reintentar()` → un segundo `PUT`;
  7. `'no_existe'` con servidor null → se borra la clave y queda `sin_elegir`; con servidor 8 → queda `adoptar` y
     luego `lista` con 8;
  8. sin red, local 5, servidor null → `sin_senal`, sin `PUT`;
  9. sin clave en IndexedDB y `ronda.direccionId` 5 → se usa 5 como local;
  10. **precondición 1** (`contarMutaciones` mockeado), local 5:
      - con 2 mutaciones: `elegir(7)` → `'bloqueada'`, y `fijarDireccionDeTrabajo` NO se llamó;
      - con 2 mutaciones: `elegir(5)` → sí se llama;
      - con 0: `elegir(7)` → `PUT` con 7, `guardarEstado(…, 7)` y `recargar`. Al rerender con
        `bootstrap.direccionDeTrabajoId` todavía en 5, `expect(fijarDireccionDeTrabajo).toHaveBeenCalledTimes(1)` y
        `recargar` una sola vez;
      - si `contarMutaciones` rechaza → `'bloqueada'`;
  11. resincronización con 3 mutaciones (local 5, servidor null) → el `PUT` con 5 sí sale;
  12. **carrera**: `leerEstado` resuelve DESPUÉS de que el bootstrap trae servidor 7, e IndexedDB tiene 5.
      - Mientras no resuelve, el estado es `cargando` y `guardarEstado` no se llamó.
      - Al resolver, sale el `PUT` con 5, y nunca `guardarEstado(…, 'direccion-de-trabajo', 7)`;
  13. dirección local solo por `ronda.direccionId` 9, y `'no_existe'` →
      - `guardarEstado(7, 'ronda', null)` y `recargar`; con servidor null, el estado es `sin_elegir`;
      - al rerender con la misma `ronda` en memoria NO hay un segundo `PUT`;
  14. **la recarga que no confirma**: local 5, servidor null, `'ok'`:
      - `recargar` resuelve `null` → `fallo`, `puedeEscribir` y `puedeSincronizar` false;
      - `recargar` resuelve un bootstrap con `direccionDeTrabajoId: 8` → `fallo`;
      - igual que el primero pero sin red al resolver → `sin_senal`;
      - `reintentar()` → segundo `PUT` con 5; si esta vez `recargar` resuelve con 5 → `lista`;
      - `elegir(7)` con 0 mutaciones y `recargar` resolviendo `null` → devuelve `'ok'` y el estado queda en `fallo`;
  15. `puedeSincronizar`: true en `lista` y `sin_elegir`; false en `cargando`, `resincronizar`, `sin_senal` y `fallo`.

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
