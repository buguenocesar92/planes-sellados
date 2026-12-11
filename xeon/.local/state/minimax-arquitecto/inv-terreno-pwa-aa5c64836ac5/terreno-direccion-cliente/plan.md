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
  - `resources/js/terreno/hooks/useInventarioLocal.ts` y su test: solo `recargar`, `confirmado` y el `cargando`
    que vuelve a true (el código literal de la Tarea 1.3);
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
     - PRIMERO, si la respuesta (o `error.response`) `llegaComoPagina` (`apiInventario.ts:199-203`) → `'error'`,
       aunque el status sea 204;
     - después: 204 → `'ok'`; 422 → `'no_existe'`; 403 → `'prohibido'`; un error sin `response` (red) → `'sin_senal'`;
     - cualquier otro status → `'error'`;
     - nunca lanza.
2. `colaInventario.ts:298`: `ClaveDeEstado` suma `'direccion-de-trabajo'`.
3. `useInventarioLocal.ts`. Se transcribe el código de abajo; lo que no aparece (el comentario de cabecera,
   `leerSinFallar` `:39-45` y `fijarRonda` `:143-161`) no cambia.
   - El tipo (`:27-33`) suma:
     - `confirmado: boolean`: true solo si la ÚLTIMA corrida del efecto obtuvo un bootstrap de
       `descargarBootstrap()` distinto de null. Sin red, con descarga fallida y mientras descarga, vale false. Lo
       que llega de IndexedDB nunca confirma nada;
     - `recargar: () => Promise<Bootstrap | null>`: vuelve a correr el efecto y resuelve con el bootstrap RECIÉN
       descargado, o con null. Nunca rechaza ni resuelve con el guardado.
   - `cargando` vuelve a true en cada corrida con señal (antes solo nacía en true, `:59`), así una recarga en curso
     nunca se lee como «terminó sin confirmar».
   - Código literal del cuerpo del hook, desde `:57` hasta el `return` (`:163`) exclusive de `fijarRonda`:

```ts
    const [bootstrap, setBootstrap] = useState<Bootstrap | null>(null);
    const [ronda, setRonda] = useState<Ronda | null>(null);
    const [cargando, setCargando] = useState(true);
    const [confirmado, setConfirmado] = useState(false);
    const [version, setVersion] = useState(0);

    // El bootstrap vigente, para `fijarRonda` sin esperar al próximo render.
    const vigente = useRef<Bootstrap | null>(null);
    // De quién es `vigente`: una recarga no relee el disco si ya hay bootstrap en memoria de la misma persona.
    const vigenteDe = useRef<number | null>(null);
    // La promesa de `recargar` que espera a la próxima corrida del efecto.
    const recargaPendiente = useRef<((nuevo: Bootstrap | null) => void) | null>(null);

    useEffect(() => {
        let vivo = true;
        // Esta corrida reclama la promesa pendiente: el cleanup de la anterior ya no puede tocarla.
        const resolverPendiente = recargaPendiente.current;
        recargaPendiente.current = null;
        let resuelto = false;
        const resolver = (nuevo: Bootstrap | null): void => {
            if (resuelto) {
                return;
            }

            resuelto = true;
            resolverPendiente?.(nuevo);
        };

        void (async () => {
            if (userId === null) {
                if (vivo) {
                    setConfirmado(false);
                    setCargando(false);
                }

                resolver(null);

                return;
            }

            // En una recarga, lo de memoria es al menos tan nuevo como lo del disco (y sin IndexedDB es lo único que hay):
            // releer el disco podría publicar null o un bootstrap más viejo mientras se descarga.
            const enMemoria = vigenteDe.current === userId ? vigente.current : null;
            let actual = enMemoria ?? bootstrapGuardado(await leerSinFallar(userId, 'bootstrap'));
            const rondaLeida = depurarRondaGuardada(await leerSinFallar(userId, 'ronda'));

            if (rondaLeida.cambio) {
                try {
                    await guardarEstado(userId, 'ronda', rondaLeida.valor);
                } catch {
                    // Sin poder reescribirla, se usa la depurada igual.
                }
            }

            const aplicar = (terminado: boolean): void => {
                if (!vivo) {
                    return;
                }

                vigente.current = actual;
                vigenteDe.current = userId;
                setBootstrap(actual);
                const valida = actual === null ? null : validarRonda(rondaLeida.valor, actual.recintos, direccionFija);
                setRonda(valida === null ? null : { ...valida, responsable: responsableRecordado(userId, valida.recintoId) });

                if (terminado) {
                    setCargando(false);
                }
            };

            if (!navigator.onLine) {
                if (vivo) {
                    setConfirmado(false);
                }

                aplicar(true);
                resolver(null);

                return;
            }

            if (vivo) {
                setCargando(true);
                setConfirmado(false);
            }

            aplicar(false);

            let descargado: Bootstrap | null = null;

            try {
                descargado = await descargarBootstrap();
            } catch {
                descargado = null;
            }

            if (descargado !== null) {
                actual = descargado;

                try {
                    await guardarEstado(userId, 'bootstrap', descargado);
                } catch {
                    // Sin poder guardarlo, vale igual para esta pantalla.
                }
            }

            if (vivo) {
                setConfirmado(descargado !== null);
            }

            aplicar(true);
            // Después de publicar el estado; si la corrida murió, el cleanup ya resolvió con null.
            resolver(descargado);
        })();

        return () => {
            vivo = false;
            resolver(null);
        };
    }, [userId, direccionFija, version]);

    // Al desmontar, la recarga pedida que ninguna corrida alcanzó a reclamar.
    useEffect(
        () => () => {
            recargaPendiente.current?.(null);
            recargaPendiente.current = null;
        },
        [],
    );

    const recargar = useCallback(
        (): Promise<Bootstrap | null> =>
            new Promise<Bootstrap | null>((resolve) => {
                recargaPendiente.current?.(null);
                recargaPendiente.current = resolve;
                setVersion((v) => v + 1);
            }),
        [],
    );
```

   - El `return` (`:163`) pasa a `return { bootstrap, ronda, cargando, confirmado, fijarRonda, recargar };`.
   - Los `setX` seguidos tras un `await` (p. ej. `setConfirmado` + `aplicar(true)`) caen en el mismo lote de React
     18+: no hay un render con `confirmado` nuevo y bootstrap viejo.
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
    - 500 → `'error'`;
    - `{status: 204, headers: {'content-type': 'text/html'}}` → `'error'` (prueba que `llegaComoPagina` se mira
      antes del 204) y `{status: 200, headers: {'content-type': 'text/html; charset=UTF-8'}}` → `'error'`.
- Arreglos previos de los mocks, dentro de los mismos archivos de test: `apiInventario.test.ts:5` pasa a
  `vi.mock('axios', () => ({ default: { get: vi.fn(), put: vi.fn() } }))`; en `useInventarioLocal.test.ts:10` el
  usuario sale de un `let usuario: { id: number; nombre: string } | null` que el `beforeEach` repone en
  `{ id: 7, nombre: 'x' }`, para poder probar `null`.
- `useInventarioLocal.test.ts`, casos nuevos (mismo arranque que el archivo, `descargarBootstrap` mockeado en
  `:12`):
  - **recarga en vuelo**: tras montar con descarga buena (`cargando` false, `confirmado` true), `recargar()` con
    `descargarBootstrap` diferido → mientras está en vuelo, `cargando` true y `confirmado` false, y `bootstrap`
    sigue siendo el anterior (no pasa a null) AUNQUE `leerEstado` devuelva null para `'bootstrap'` (sin copia en
    disco, como en modo privado); al resolver, `cargando` false, `confirmado` true y la promesa
    resuelve con el descargado;
  - la promesa de `recargar()` resuelve DESPUÉS de publicar: dentro del `.then`, `guardarEstado` ya se llamó con
    `'bootstrap'` y el descargado;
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
- Antes del `--rojo`, en `apiInventario.ts` el stub
  `export async function fijarDireccionDeTrabajo(_direccionId: number): Promise<'ok' | 'no_existe' | 'prohibido' | 'sin_senal' | 'error'> { throw new Error('sin implementar'); }`
  y en `useInventarioLocal.ts` el tipo ampliado con `recargar: () => Promise.resolve(null)` y `confirmado: false`
  en el retorno, para que el rojo sea por aserción y no por import.
- `--rojo`: `bash "$S/verificar.sh" terreno-direccion-cliente 1 --rojo 'npx vitest run resources/js/terreno/lib/inventario/apiInventario.test.ts resources/js/terreno/hooks/useInventarioLocal.test.ts resources/js/terreno/hooks/useColaInventario.test.ts'`
- verde: `bash "$S/verificar.sh" terreno-direccion-cliente 1 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 2: la máquina de estados de la dirección de trabajo
La máquina es cerrada: la decisión pura (2.1) y la tabla de eventos (2.2) son TODO el comportamiento. Lo que no está
en las tablas no ocurre, y los tests recorren cada fila.

### 2.1 `lib/inventario/direccionDeTrabajo.ts` (puro, sin React)
- `export type TipoDireccion = 'sin_inventario' | 'cargando' | 'sin_datos' | 'sin_elegir' | 'adoptar' | 'resincronizar'
  | 'sin_senal' | 'fallo' | 'lista'` y `export type EstadoDireccion = { tipo: TipoDireccion; direccionId: number | null }`.
- `export type Entradas = { modo: string | null; direccionFija: number | null; leyendoLocal: boolean; local: number | null;
  servidor: number | null | undefined; cargando: boolean; confirmado: boolean; enLinea: boolean;
  bloqueo: null | 'fallo' | 'sin_senal' }`. `servidor` es `bootstrap?.direccionDeTrabajoId`, o `undefined` si no hay
  bootstrap. `cargando` es `local.cargando || esperando` (2.2). `bloqueo` es el resultado de un intento fallido, que el hook guarda (2.2).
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
- Código literal de las funciones (se transcribe; los tipos de arriba van antes):

```ts
export function entero(v: unknown): number | null {
    return typeof v === 'number' && Number.isInteger(v) && v > 0 ? v : null;
}

export function decidirDireccion(e: Entradas): EstadoDireccion {
    if (e.modo !== 'ronda' && e.modo !== 'direccion_fija') return { tipo: 'sin_inventario', direccionId: null }; // D1
    if (e.modo === 'direccion_fija' && e.direccionFija === null) return { tipo: 'sin_inventario', direccionId: null }; // D2
    if (e.modo === 'direccion_fija') return { tipo: 'lista', direccionId: e.direccionFija }; // D3
    if (e.leyendoLocal) return { tipo: 'cargando', direccionId: null }; // D4
    if (e.bloqueo !== null) return { tipo: e.bloqueo, direccionId: e.local }; // D5
    if (e.cargando && (e.enLinea || e.servidor === undefined)) return { tipo: 'cargando', direccionId: null }; // D6
    if (e.servidor === undefined) return { tipo: 'sin_datos', direccionId: null }; // D7
    if (e.enLinea && !e.confirmado) return { tipo: 'fallo', direccionId: e.local }; // D8
    if (e.local === null && e.servidor === null) return { tipo: 'sin_elegir', direccionId: null }; // D9
    if (e.local === null) return { tipo: 'adoptar', direccionId: e.servidor }; // D10
    if (e.local === e.servidor) return { tipo: 'lista', direccionId: e.local }; // D11
    if (e.enLinea) return { tipo: 'resincronizar', direccionId: e.local }; // D12
    return { tipo: 'sin_senal', direccionId: e.local }; // D13
}

export function puedeEscribir(estado: EstadoDireccion): boolean {
    return estado.tipo === 'lista';
}

export function puedeSincronizar(estado: EstadoDireccion, modo: string | null, confirmado: boolean): boolean {
    return estado.tipo === 'sin_inventario' || modo === 'direccion_fija' || (confirmado && (estado.tipo === 'lista' || estado.tipo === 'sin_elegir'));
}

export function puedeCambiarDireccion(p: { actual: number | null; nueva: number; pendientes: number }): boolean {
    return p.pendientes === 0 || p.nueva === p.actual;
}
```

  (Pint/Prettier pueden partir las líneas largas; el orden y las condiciones no cambian.)

### 2.2 `hooks/useDireccionDeTrabajo.ts`
- **Firma:** `useDireccionDeTrabajo(local: EstadoInventarioLocal): DireccionDeTrabajo`, con
  `type DireccionDeTrabajo = { estado: EstadoDireccion; direccionId: number | null; nombre: string | null;
  puedeEscribir: boolean; puedeSincronizar: boolean; elegir: (id: number) => Promise<ResultadoDeElegir>;
  reintentar: () => void }` y `type ResultadoDeElegir = 'ok' | 'bloqueada' | 'sin_senal' | 'error'`, los dos
  exportados.
  - Quien lo use hará `const dir = useDireccionDeTrabajo(local)` y después
    `const cola = useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`.
- La dirección local efectiva es `localId` (lo leído o fijado en la clave `'direccion-de-trabajo'`) y, si es null, la
  de la ronda guardada (`local.ronda?.direccionId`) salvo que el servidor la haya descartado (`descartada`). Se
  deriva en CADA render: la ronda llega de `useInventarioLocal` después de dos lecturas de IndexedDB
  (`useInventarioLocal.ts:76-77`), así que leerla una sola vez al montar la perdería. Mientras esa ronda no llega,
  `local.cargando` es true (D6, o D7 sin bootstrap), así que nunca se decide sobre una ronda a medio leer.
- `esperando` es true mientras el hook espera un `local.recargar()` propio: entra como `cargando` en D6 y tapa el
  hueco entre pedir la recarga y que `useInventarioLocal` publique `cargando = true` (que ocurre después de leer
  IndexedDB). Por eso `reintentar` no puede disparar un `PUT` con el bootstrap viejo.
- Código literal (se transcribe entero):

```ts
import { usePage } from '@inertiajs/react';
import { useCallback, useEffect, useRef, useState } from 'react';
import { fijarDireccionDeTrabajo } from '../lib/inventario/apiInventario';
import { contarMutaciones, guardarEstado, leerEstado } from '../lib/inventario/colaInventario';
import {
    decidirDireccion,
    entero,
    puedeCambiarDireccion,
    puedeEscribir,
    puedeSincronizar,
    type EstadoDireccion,
} from '../lib/inventario/direccionDeTrabajo';
import type { PropsCompartidas } from '../types/inertia';
import type { EstadoInventarioLocal } from './useInventarioLocal';

export type ResultadoDeElegir = 'ok' | 'bloqueada' | 'sin_senal' | 'error';

export type DireccionDeTrabajo = {
    estado: EstadoDireccion;
    direccionId: number | null;
    nombre: string | null;
    puedeEscribir: boolean;
    puedeSincronizar: boolean;
    elegir: (id: number) => Promise<ResultadoDeElegir>;
    reintentar: () => void;
};

/** Sin IndexedDB, la memoria manda hasta cerrar la pantalla. Nunca rechaza. */
async function guardarSinFallar(userId: number, clave: 'direccion-de-trabajo' | 'ronda', valor: unknown): Promise<void> {
    try {
        await guardarEstado(userId, clave, valor);
    } catch {
        // Nada: lo de memoria vale igual.
    }
}

export function useDireccionDeTrabajo(local: EstadoInventarioLocal): DireccionDeTrabajo {
    const { auth, inventario } = usePage<PropsCompartidas>().props;
    const userId = auth.usuario?.id ?? null;
    const modo = inventario?.modo ?? null;
    const direccionFija = inventario?.direccion?.id ?? null;
    const leeLocal = modo === 'ronda' && userId !== null;
    const recargar = local.recargar;

    const [localId, setLocalId] = useState<number | null>(null);
    // Nace leyendo si va a leer: así el primer render no decide `adoptar` antes de conocer lo guardado (E1/E2).
    const [leyendoLocal, setLeyendoLocal] = useState<boolean>(leeLocal);
    const [descartada, setDescartada] = useState<number | null>(null);
    const [bloqueo, setBloqueo] = useState<null | 'fallo' | 'sin_senal'>(null);
    const [esperando, setEsperando] = useState(false);
    const [enLinea, setEnLinea] = useState<boolean>(() => navigator.onLine);
    // Tras perder la señal, lo confirmado antes ya no vale: la cola espera a una recarga buena (E10/E11).
    const [requiereReconfirmar, setRequiereReconfirmar] = useState(false);
    const confirmado = local.confirmado && !requiereReconfirmar;
    const intentados = useRef(new Set<string>());
    const enCurso = useRef(false);
    const montado = useRef(true);

    useEffect(() => {
        montado.current = true;

        return () => {
            montado.current = false;
        };
    }, []);

    // E1 / E2: leer la dirección guardada en el teléfono.
    useEffect(() => {
        if (!leeLocal || userId === null) {
            setLeyendoLocal(false);

            return;
        }

        let activo = true;
        setLeyendoLocal(true);

        void (async () => {
            let leido: number | null;

            try {
                leido = entero(await leerEstado<unknown>(userId, 'direccion-de-trabajo'));
            } catch {
                leido = null;
            }

            if (activo) {
                setLocalId(leido);
                setLeyendoLocal(false);
            }
        })();

        return () => {
            activo = false;
        };
    }, [leeLocal, userId]);

    const rondaId = entero(local.ronda?.direccionId);
    const localEfectivo = localId ?? (rondaId !== null && rondaId !== descartada ? rondaId : null);
    const servidor = local.bootstrap === null ? undefined : local.bootstrap.direccionDeTrabajoId;
    const estado = decidirDireccion({
        modo,
        direccionFija,
        leyendoLocal,
        local: localEfectivo,
        servidor,
        cargando: local.cargando || esperando,
        confirmado,
        enLinea,
        bloqueo,
    });

    // Recarga el bootstrap y, si se espera una dirección, comprueba que el servidor la tenga.
    const recargarYComprobar = useCallback(
        async (esperada: number | null): Promise<void> => {
            setEsperando(true);
            const nuevo = await recargar();

            if (!montado.current) {
                return;
            }

            setEsperando(false);

            if (nuevo !== null) {
                setRequiereReconfirmar(false);
            }

            if (esperada !== null && (nuevo === null || nuevo.direccionDeTrabajoId !== esperada)) {
                setBloqueo(navigator.onLine ? 'fallo' : 'sin_senal');
            } else if (nuevo !== null) {
                // Recarga buena: un par ya intentado puede volver a necesitar un PUT más adelante.
                intentados.current.clear();
            }
        },
        [recargar],
    );

    // E3: el servidor tiene una dirección y el teléfono ninguna: se adopta.
    useEffect(() => {
        if (estado.tipo !== 'adoptar' || estado.direccionId === null) {
            return;
        }

        const id = estado.direccionId;
        setLocalId(id);

        if (userId !== null) {
            void guardarSinFallar(userId, 'direccion-de-trabajo', id);
        }
    }, [estado.tipo, estado.direccionId, userId]);

    // E4 a E8: el teléfono tiene una dirección distinta de la del servidor: se le manda.
    useEffect(() => {
        if (estado.tipo !== 'resincronizar' || localEfectivo === null || userId === null) {
            return;
        }

        const par = `${localEfectivo}|${String(servidor)}`;

        if (intentados.current.has(par) || enCurso.current) {
            return;
        }

        intentados.current.add(par);
        enCurso.current = true;
        const id = localEfectivo;

        void (async () => {
            try {
                const r = await fijarDireccionDeTrabajo(id);

                if (!montado.current) {
                    return;
                }

                if (r === 'ok') {
                    // E5. `esperando` antes de cualquier await: D6 da `cargando` y no pasa por `resincronizar`.
                    setEsperando(true);
                    setLocalId(id);
                    await guardarSinFallar(userId, 'direccion-de-trabajo', id);
                    await recargarYComprobar(id);
                } else if (r === 'no_existe') {
                    // E6: los dos borrados van por separado; si falla uno, el otro se intenta igual.
                    setEsperando(true);
                    setDescartada(id);
                    setLocalId(null);
                    await guardarSinFallar(userId, 'direccion-de-trabajo', null);
                    await guardarSinFallar(userId, 'ronda', null);
                    await recargarYComprobar(null);
                } else if (r === 'sin_senal') {
                    setBloqueo('sin_senal'); // E7
                } else {
                    setBloqueo('fallo'); // E8
                }
            } finally {
                // Se libera al terminar TODO, recarga incluida.
                enCurso.current = false;
            }
        })();
    }, [estado.tipo, localEfectivo, servidor, userId, recargarYComprobar]);

    // E9
    const reintentar = useCallback((): void => {
        setBloqueo(null);
        intentados.current.clear();
        void recargarYComprobar(null);
    }, [recargarYComprobar]);

    // E10 / E11
    useEffect(() => {
        // E10: toda vuelta de la señal invalida lo confirmado y exige una recarga antes de soltar la cola.
        const alVolver = (): void => {
            setEnLinea(true);

            if (modo === 'ronda') {
                setRequiereReconfirmar(true);
                reintentar();
            }
        };
        // E11: al perder la señal se invalida YA, para que la cola tenga la compuerta cerrada cuando vuelva
        // (`useColaInventario` escucha `online` por su cuenta y lee la compuerta del último render).
        const alIrse = (): void => {
            setEnLinea(false);

            if (modo === 'ronda') {
                setRequiereReconfirmar(true);
            }
        };

        window.addEventListener('online', alVolver);
        window.addEventListener('offline', alIrse);

        return () => {
            window.removeEventListener('online', alVolver);
            window.removeEventListener('offline', alIrse);
        };
    }, [modo, reintentar]);

    // E12 a E15
    const elegir = useCallback(
        async (id: number): Promise<ResultadoDeElegir> => {
            if (userId === null) {
                return 'error'; // E12
            }

            let pendientes: number;

            try {
                pendientes = await contarMutaciones(userId);
            } catch {
                pendientes = 1;
            }

            if (!puedeCambiarDireccion({ actual: localEfectivo, nueva: id, pendientes })) {
                return 'bloqueada';
            }

            // Un PUT a la vez (E4 u otro elegir): dos en paralelo harían que una recarga anule a la otra.
            if (enCurso.current) {
                return 'error';
            }

            enCurso.current = true;

            try {
                const r = await fijarDireccionDeTrabajo(id);

                if (r !== 'ok') {
                    return r === 'sin_senal' ? 'sin_senal' : 'error'; // E15
                }

                if (!montado.current) {
                    return 'ok';
                }

                // E14. `esperando` antes de cualquier await: no hay render en `resincronizar` con el bootstrap viejo.
                setEsperando(true);
                setLocalId(id);
                setBloqueo(null);
                await guardarSinFallar(userId, 'direccion-de-trabajo', id);
                await recargarYComprobar(id);

                return 'ok';
            } finally {
                enCurso.current = false;
            }
        },
        [userId, localEfectivo, recargarYComprobar],
    );

    const nombre =
        modo === 'direccion_fija'
            ? (inventario?.direccion?.nombre ?? null)
            : (local.bootstrap?.direcciones.find((d) => d.id === estado.direccionId)?.nombre ?? null);

    return {
        estado,
        direccionId: estado.direccionId,
        nombre,
        puedeEscribir: puedeEscribir(estado),
        puedeSincronizar: puedeSincronizar(estado, modo, confirmado),
        elegir,
        reintentar,
    };
}
```

- Si `tsc` o ESLint exigen un ajuste de forma (un tipo explícito, un import ordenado), se ajusta sin cambiar el
  orden de las operaciones ni las condiciones. Un cambio de lógica es un error del plan: `bloqueo.md`.

Tabla de eventos: es la referencia de los tests; el código de arriba la implementa fila a fila (los comentarios
`// E…` marcan dónde).

| # | Evento | Cuándo aplica | Acciones |
|---|---|---|---|
| E1 | montar o cambiar `userId`/`modo` | `modo === 'ronda' && userId !== null` | `leyendoLocal` ya nace en true; lee `'direccion-de-trabajo'` (rechazo → null), valida con `entero`, `localId = leído`, `leyendoLocal = false` |
| E2 | montar | `modo !== 'ronda' \|\| userId === null` | `leyendoLocal` nace en false y no se lee nada |
| E3 | estado `adoptar` | siempre | `localId = servidor`; `guardarSinFallar('direccion-de-trabajo', servidor)` → D11 `lista` |
| E4 | estado `resincronizar` | par `"local\|servidor"` no está en `intentados` y `!enCurso` | agrega el par; `enCurso = true` hasta terminar todo (recarga incluida, `finally`); `PUT` con la local efectiva; sigue E5–E8 |
| E5 | E4 con `'ok'` | — | `esperando = true`; `localId = id`; `await guardarSinFallar`; `recargarYComprobar(id)`: si el bootstrap nuevo es null o trae otra dirección → `bloqueo = navigator.onLine ? 'fallo' : 'sin_senal'` |
| E6 | E4 con `'no_existe'` | — | `esperando = true`; `descartada = id`; `localId = null`; dos `await guardarSinFallar` separados (`'direccion-de-trabajo'` y `'ronda'` a null); `recargarYComprobar(null)` → D9 o D10 |
| E7 | E4 con `'sin_senal'` | — | `bloqueo = 'sin_senal'` |
| E8 | E4 con `'prohibido'` o `'error'` | — | `bloqueo = 'fallo'` |
| E9 | `reintentar()` | cualquier estado | `bloqueo = null`; `intentados.clear()`; `recargarYComprobar(null)` (con `esperando`, D6 da `cargando` hasta que llega el bootstrap nuevo) |
| E10 | evento `online` | — | `enLinea = true`; en ronda, SIEMPRE: `requiereReconfirmar = true` y `reintentar()`. `confirmado` (= `local.confirmado && !requiereReconfirmar`) vale false hasta que una recarga devuelve un bootstrap no null |
| E11 | evento `offline` | — | `enLinea = false`; en ronda, `requiereReconfirmar = true` (la compuerta de la cola queda cerrada antes de que vuelva la señal) |
| E16 | recarga buena (`recargarYComprobar` con `nuevo !== null`) | — | `requiereReconfirmar = false`; si además coincide con la esperada (o no se esperaba ninguna), `intentados.clear()` |
| E12 | `elegir(id)` | `userId === null` | devuelve `'error'` |
| E13 | `elegir(id)` | `userId !== null` | `contarMutaciones` (rechazo → 1); si `!puedeCambiarDireccion` → `'bloqueada'` sin llamar a la API; si `enCurso` → `'error'` sin llamar a la API; si no, `enCurso = true` (se libera en `finally`) y `PUT` con `id` |
| E14 | E13 con `'ok'` | — | `esperando = true`; `localId = id`; `bloqueo = null`; `await guardarSinFallar`; `recargarYComprobar(id)`; devuelve `'ok'` |
| E15 | E13 con otra respuesta | — | `'sin_senal'` → `'sin_senal'`; lo demás → `'error'`; el estado no cambia |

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
    defecto `recargar` resuelve con un bootstrap cuyo `direccionDeTrabajoId` es la última dirección fijada. Como
    `local` no se actualiza solo, el `recargar` falso hace primero `rerender` con ese bootstrap (y `confirmado`
    true, o false si resuelve null) y DESPUÉS resuelve, en el mismo orden que `useInventarioLocal` (publica y
    luego resuelve, Tarea 1.3). Con `recargar` diferido, el test hace ese `rerender` justo antes de resolver.
  - **Casos, UNO por fila de eventos:**
    - E1:
      - IndexedDB con 5 → `estado.direccionId` 5;
      - **primer render**: `result.current.estado.tipo` es `cargando` justo después de `renderHook`, antes de
        cualquier `await`, con IndexedDB diferido, servidor 7 y confirmado; `guardarEstado` no se llamó (no hay
        `adoptar` antes de leer);
      - **la ronda llega después**: `leerEstado` resuelve null con `local` en `{cargando: true, ronda: null,
        bootstrap: null}`; luego `rerender` con `{cargando: false, confirmado: true, ronda: {direccionId: 5, …},
        bootstrap con 5}` → `lista` con 5 (toma la de la ronda) y `guardarEstado` no se llamó con 7 ni con null;
      - IndexedDB con `'5'`, `-1` o `{}` → se ignora y se usa la ronda;
      - `leerEstado` rechaza, sin ronda y servidor null → `sin_elegir` (deja de estar en `cargando`);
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
      - `guardarEstado` rechaza en la primera llamada → igual se llama con `(7, 'ronda', null)`;
    - E7 → `sin_senal`;
    - E8 → `fallo`;
    - E9:
      - desde `fallo` → `recargar` y un segundo `PUT`, que con `'ok'` lleva a `lista`;
      - desde `sin_senal`, igual;
      - **sin `PUT` adelantado**: desde `fallo` con `local` 5 y bootstrap viejo 8 confirmado, `reintentar()` con
        `recargar` diferido → mientras no resuelve, `estado.tipo` es `cargando` y `fijarDireccionDeTrabajo` sigue
        en 1 llamada; al hacer `rerender` con 5 y resolver, `lista` sin segundo `PUT`;
    - E10:
      - en `sin_senal`, disparar `online` → `reintentar` (segundo `PUT`);
      - con `confirmado` false → `recargar`;
    - E11 + E10, **ciclo online → offline → online**: en `lista` con `local.confirmado` true y `puedeSincronizar`
      true; disparar `offline` → sigue en `lista` (`puedeEscribir` true) y `puedeSincronizar` pasa a false aunque
      `local.confirmado` siga en true; disparar `online` con `recargar` diferido → `recargar` se llamó,
      `estado.tipo` es `cargando` y `puedeSincronizar` sigue false; `rerender` con el bootstrap (5) y resolver →
      `lista` y `puedeSincronizar` true;
    - E16: con `recargar` que resuelve null tras `online` → `puedeSincronizar` sigue false (`fallo` en línea);
      **par repetido**: local 5, servidor null → `PUT` ok y recarga con 5 (`lista`); después `rerender` con
      servidor null otra vez (el servidor perdió la dirección) → sale un segundo `PUT` con 5 (no queda trabado en
      `resincronizar`);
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
      - **un PUT a la vez**: `fijarDireccionDeTrabajo` diferido en un `elegir(7)`; un segundo `elegir(8)` mientras
        tanto devuelve `'error'` sin llamar a la API (1 llamada); también con un `PUT` de E4 en vuelo; al terminar
        el primero, `lista` con 7 y sin `fallo`;
      - entre el `PUT` ok y el fin de la recarga (`recargar` diferido), `estado.tipo` es `cargando`, nunca
        `resincronizar`, y no hay un segundo `PUT`;
    - E15: `'sin_senal'` → `'sin_senal'`; `'error'` → `'error'`; el estado no cambia.
  - **`nombre`:**
    - encargado con `inventario.direccion = {id: 3, nombre: 'Obras'}` → `'Obras'`;
    - ronda en `lista` con 1 y `bootstrap.direcciones` `[{id: 1, nombre: 'A'}]` → `'A'`;
    - `sin_elegir` → null; `sin_inventario` → null; `lista` con un id que no está en `direcciones` → null.
  - **Compuerta con los dos hooks reales** (un `renderHook` que monta `useDireccionDeTrabajo(local)` y
    `useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`, con `local` falso, `listarMutaciones` con una
    mutación y axios mockeado): en `lista` confirmado, `offline`, luego `online` con `recargar` diferido → ninguna
    petición de la cola hasta que el `recargar` resuelve con el bootstrap; después, sale.
  - **Precondición 2, de punta a punta:** local 5, servidor null, en línea y confirmado →
    - `puedeEscribir` y `puedeSincronizar` false hasta que el `PUT` responde y `recargar` confirma 5;
    - con 3 mutaciones en la cola, el `PUT` con 5 sale igual.

Verificación de la Tarea 2:
- Antes del `--rojo`, stubs mínimos para que el rojo sea por aserción y no por import: `direccionDeTrabajo.ts`
  exporta los tipos y las cinco funciones con cuerpo `throw new Error('sin implementar')`, y
  `useDireccionDeTrabajo.ts` exporta los tipos y el hook con el mismo cuerpo. El `--rojo` se registra con esos
  stubs; después se transcribe el código literal.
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

## Riesgos conocidos de la ronda 13
Las cuatro objeciones [FONDO] de `critica-otra-casa.md` (ronda 13) y cómo quedan. El constructor (Codex, desde el
10-dic) escribe PRIMERO, en el `--rojo` de su tarea, el test indicado en cada una.
1. **Ciclo online → offline → online vacía la cola sin reconfirmar.** Resuelta: E11 pone `requiereReconfirmar` al
   perder la señal (la compuerta queda cerrada ANTES de que vuelva) y E10, en cada vuelta, la vuelve a poner y
   llama a `reintentar`; E16 la baja solo con una recarga no null. Resto abierto: si el navegador no emite
   `offline` (pestaña dormida), la compuerta depende de que `online` llegue a este hook antes que a
   `useColaInventario`. Test primero (Tarea 2): «ciclo online → offline → online» de la lista de tests de E11 + E10,
   y «Compuerta con los dos hooks reales» (Tarea 2).
2. **`intentados` nunca se limpia y deja el hook trabado en `resincronizar`.** Resuelta: E16 hace
   `intentados.clear()` tras cada recarga buena que coincide con lo esperado. Test primero: «par repetido» (E16).
3. **Carreras en `elegir` / E4 y `resincronizar` transitorio.** Resuelta: un solo `PUT` a la vez (`enCurso` con
   `finally`, también en `elegir`), y `esperando = true` antes de cualquier `await` en E5, E6 y E14; se quitó el
   `intentados.add` de E14. Test primero: «un PUT a la vez» y «entre el PUT ok y el fin de la recarga» (E14).
4. **`recargar` publica null si IndexedDB no tiene copia.** Resuelta: una recarga usa el bootstrap en memoria de la
   misma persona (`vigenteDe`) y solo lee el disco si no hay. Test primero: «recarga en vuelo» con `leerEstado`
   devolviendo null para `'bootstrap'` (Tarea 1).

PLAN_LISTO
