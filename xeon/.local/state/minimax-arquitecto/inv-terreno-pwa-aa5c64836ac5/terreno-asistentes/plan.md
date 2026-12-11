Reemplazado por terreno-direccion-cliente + terreno-asistentes-ui

# terreno-asistentes: el inventario de terreno como asistentes paso a paso

Texto único y autosuficiente, contrastado con `origin/develop` en `2ed5a9f` (merge de #39, backend
`terreno-direccion-trabajo`). Todo archivo:línea de este plan es de ese commit. El plan anterior, escrito antes del
backend, quedó en `plan-pre-backend.md` (solo referencia histórica).

## Diagnóstico
César aprobó el 6-dic (vía CEREBRO) el diseño del artifact `LPxKQQS6heV7q7ZGmHN5oE`, **tal cual**. La copia está en
`.superpowers/minimax/terreno-asistentes/diseno/*.dc.html`:
- `Main` (inicio), `Onboarding` (bienvenida de 4 pasos) y `Departamento` (paso previo de la cuenta general);
- `Escanear` (4 pasos) y `Ajeno` (código fuera de tu departamento);
- `Alta` (6 pasos) y `Sala` (4 pasos).
Cita de César: «si alguien recibe la aplicación así, no va a entender nada de lo que tiene que hacer».

Hay que leer los `.dc.html` antes de escribir JSX. Los textos, el orden de los pasos, los botones y los mensajes de
error salen **literales** de ahí. La lógica del `<script type="text/x-dc">` de cada uno es la del prototipo, no código
de producción: el comportamiento real lo define este plan. Los textos que este plan marca como «(texto del plan)» no
están en el diseño y se usan tal cual se escriben aquí.

### Estado actual en develop
- `/terreno` (`routes/terreno.php:223`, dentro del grupo `mfa` de `:222` y fuera de `can:usar-padron`, que empieza en
  `:232`) pinta el escáner del padrón (`terreno.escaner`). El inventario está en `/terreno/activos/escanear`
  (`:309-310`, `can:viewAny,Activo`), `/terreno/activos/nuevo` (`:311`), `/terreno/activos/{codigo}` (`:312-313`) y
  `/terreno/auditorias/{recinto}` (`:318-319`, `ChecklistDeSalaController`, invocable en
  `app/Http/Controllers/Terreno/ChecklistDeSalaController.php:28`).
- Pantallas actuales, con todo junto: `Inventario/Escanear.tsx` (lector, resultado, pendientes y encabezado de ronda
  `EncabezadoInventario` con `onCambiar={local.fijarRonda}`, `:97-103`), `Captura.tsx` (`FormularioDeCaptura`, `:54`),
  `Activo.tsx` (`AccionesDelActivo`) y `Checklist.tsx` (`type Props = { checklist: ChecklistDeSalaData }`, `:25`).
- `User::homePath()` (`app/Models/User.php:113-118`) manda a `terreno.escaner`.
- `CascaraTerreno.tsx`: el «?» tiene `data-tour="terreno-ayuda"` y `data-terreno-tour` (`:96-97`); `cerrarSesion`
  (`:55-69`) llama a `salir()` de `lib/colaOffline.ts:341`, que borra también la base IndexedDB del inventario de la
  persona (`colaOffline.ts:124`, `nombreDeLaBaseDeInventario`).
- `seccionActual` (`lib/seccionActual.ts:5-26`): `/terreno` → `'escanear'`.
- `resources/css/terreno.css` no importa DM Sans; `@fontsource-variable/dm-sans` está en `package.json:24`.
- `e2e/package.json`: `@axe-core/playwright` en `:16` y el script `typecheck` (`tsc --noEmit`) en `:7`.

### Backend ya fusionado (#39) que este plan consume
- `PUT /api/v1/direccion-de-trabajo {direccion_id}` → 204 (`routes/api.php:119-120`, con
  `throttle:api-inventario-escritura`); solo la cuenta general (`veTodo`); el encargado y las cuentas sin rol
  reciben 403; id inexistente → 422. `DELETE` (`:121-122`) la olvida. El valor vive en la SESIÓN del servidor.
- `GET /api/v1/bootstrap` trae `direccion_de_trabajo_id` (`app/Data/Inventario/BootstrapData.php:34`,
  `app/Http/Controllers/Api/V1/BootstrapController.php:100`): para la cuenta general, lo elegido (o null); para el encargado, su dirección fija.
  Con dirección elegida, `recintos` e `indice` vienen acotados a ella; `direcciones` trae todas.
- **La prop compartida `inventario.direccion` NO cambia con la elección**: en modo `ronda` sigue en null
  (`ContextoInventarioData::para`, `app/Data/Terreno/Inventario/ContextoInventarioData.php:40-55`; el modo ronda devuelve `direccion` null en `:43`; solo el encargado la lleva, en `:54`). La elección se
  conoce solo por `bootstrap.direccion_de_trabajo_id`. Por eso un `router.reload({only:['inventario']})` no vuelve a
  disparar la descarga del bootstrap en `useInventarioLocal` (su efecto depende de `inventario.direccion.id`,
  `hooks/useInventarioLocal.ts:55` y `:141`): este plan agrega `recargar()` al hook.
- Lo de otra dirección responde 404 igual que lo inexistente, en lecturas y en escrituras (verificar, OCR, detalles,
  cerrar); el alta y abrir auditoría con un recinto de otra dirección responden 422.

### El cliente todavía no sabe nada de esto
- El tipo `Bootstrap` escrito a mano (`resources/js/terreno/lib/inventario/apiInventario.ts:29-34`) no tiene
  `direccion_de_trabajo_id`, y `leerBootstrap` (`:80-122`) no lo lee. El bootstrap se guarda en IndexedDB con las
  claves en camelCase (`recintos[].direccionId`, `:101-102`) y se vuelve a leer con `bootstrapGuardado` (`:130-140`).
- `useInventarioLocal` devuelve `{bootstrap, ronda, cargando, fijarRonda}` (`:163`); no hay forma de volver a pedir
  el bootstrap.
- `ClaveDeEstado` (`lib/inventario/colaInventario.ts:298`) es `'ronda' | 'bootstrap' | checklist-N`.
- La cola (`hooks/useColaInventario.ts`) expone `pendientes`, `sinConexion` y `rechazadas` (`:52-57`, `:386`). Todo
  4xx es rechazo definitivo (`:101`) y la mutación se borra (`:316`): **una escritura encolada para una dirección y
  enviada con la sesión acotada a otra se pierde con 404**. De ahí las dos precondiciones.
- Además la cola se vacía SOLA: al montar cualquier pantalla que la use (`useColaInventario.ts:344-351`) y al volver
  la red (`:353-357`). Sin una compuerta, lo encolado saldría antes del `PUT` de resincronización. Este plan agrega a
  `useColaInventario` una opción `puedeSincronizar` (Tarea 1), la única excepción a «no se toca la cola».

### Las dos precondiciones del backend (obligatorias en este plan)
1. **No cambiar de dirección con escrituras pendientes.** Mientras la cola tenga mutaciones (contadas en IndexedDB
   con `contarMutaciones`, `colaInventario.ts:287`, en el momento de elegir: `cola.pendientes` puede ir un render
   atrasado), ningún
   `PUT /api/v1/direccion-de-trabajo` hacia una dirección DISTINTA de la dirección local vigente sale del teléfono.
   El `PUT` de resincronización hacia la MISMA dirección local (precondición 2) sí se permite con pendientes: no
   cambia la dirección de lo encolado, la vuelve a alinear con el servidor. El servidor no puede comprobar esto.
2. **Resincronizar al recibir el bootstrap.** La elección vive en la sesión y se pierde al vencer la sesión, al
   cerrar sesión o si el `PUT` falla sin conexión; lo elegido en el teléfono sobrevive. Al tener el bootstrap, si hay
   dirección local y `direccion_de_trabajo_id` es distinto, el cliente reenvía el `PUT` con la dirección local antes
   de habilitar escrituras (o vuelve al paso de departamento si esa dirección ya no existe), y **no habilita
   escrituras mientras no lo logre**.

«Dirección local» = el entero guardado en IndexedDB bajo la clave de estado nueva `direccion-de-trabajo` (se escribe
tras cada `PUT` con 204); si no existe, `ronda.direccionId` de `useInventarioLocal` (teléfonos con una ronda de la
pantalla vieja); si tampoco, no hay. Se borra con el resto de la base al cerrar sesión (`colaOffline.ts:124`).

## Datos de cliente: no
Son activos e inventario municipal. No hay datos nuevos de personas. El borrador del asistente guarda en
`localStorage` solo el paso y los campos técnicos del equipo (tipo, marca, modelo, serie, recinto); la foto no se
guarda ahí. IndexedDB suma solo un entero (la dirección de trabajo). Las claves de `localStorage` llevan el id de la
cuenta y se borran al salir.

## Patrones de diseño (Refactoring Guru)
**Sí: State, liviano.** Cada asistente es una máquina de pasos con reglas de avance (validar → siguiente) y de
retroceso, escrita como función pura `reducirX(estado, accion)` por flujo y probada con Vitest sin DOM. La
sincronización de la dirección de trabajo es otra máquina de estados pura (`decidirDireccion`, Tarea 1). No hay
clases ni jerarquía.

## Docker permitido
SOLO `tools/dev/test-aislado.sh asistentes <archivos de test> [flags de pest]`, para los tests de Feature con base de
datos (contenedor desechable sobre el stack local ya levantado; ver `tools/dev/test-aislado.sh:2-20`). El nombre es
`asistentes` (el script solo acepta `^[a-z0-9_]{1,32}$`, `:49`). Prohibido `docker` directo, `docker compose`, tocar
contenedores, `carga-segura` y `CARGA_MAX*`. Si el stack local no está arriba, no se levanta: `bloqueo.md` y se
detiene. Si `test-aislado.sh` sale con un código distinto de 0 o 1, o su salida no muestra el resumen `Tests:` de
Pest, es un FALLO DE ENTORNO (el script también sale 1 por entorno, `:77`, `:78`, `:93`, `:189`): no cuenta como rojo
ni como verde; el constructor se detiene y lo anota en `bloqueo.md`.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `routes/terreno.php`; `app/Http/Controllers/Terreno/InicioController.php` (nuevo);
    `app/Http/Controllers/Terreno/InventarioController.php` (solo `escanear()`, Tarea 2);
    `app/Http/Controllers/Terreno/ChecklistDeSalaController.php` (solo el método nuevo `asistente()`, Tarea 2);
    `app/Models/User.php` (solo `homePath`);
  - `resources/css/terreno.css`;
  - `resources/js/terreno/lib/inventario/apiInventario.ts` y su test (Tarea 1: el campo del bootstrap,
    `fijarDireccionDeTrabajo` y `consultarActivo`);
  - `resources/js/terreno/lib/inventario/colaInventario.ts` (solo sumar `'direccion-de-trabajo'` a `ClaveDeEstado`);
  - `resources/js/terreno/hooks/useColaInventario.ts` y su test (solo la opción `puedeSincronizar`, Tarea 1);
  - `resources/js/terreno/hooks/useInventarioLocal.ts` y su test (solo `recargar`);
  - `resources/js/terreno/hooks/useDireccionDeTrabajo.ts` (nuevo) y su test;
  - `resources/js/terreno/lib/asistentes/*` (nuevo) y `resources/js/terreno/lib/seccionActual.ts` con su test;
  - `resources/js/terreno/components/marca/*`, `components/asistente/*`, `components/Bienvenida.tsx` y
    `components/CascaraTerreno.tsx` (todos con sus tests);
  - `resources/js/terreno/pages/Terreno/Inicio.tsx` y `pages/Terreno/Inventario/{Escanear,Captura,Checklist}.tsx`
    (con sus tests);
  - `tests/Feature/IngresoDelAuditorDeTerrenoTest.php` (solo `:37`, `:49`, `:57`),
    `tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php` (solo la lista de `:65`) y
    `tests/Feature/Terreno/InicioDeTerrenoTest.php` (nuevo);
  - `e2e/tests/terreno-asistentes.spec.ts` y `e2e/tests/support/direccionDeTrabajo.ts` (nuevos), y `e2e/tests/terreno-inventario.spec.ts` y
    `e2e/tests/terreno-checklist.spec.ts` solo para adaptarlos a los flujos nuevos (lo que verificaban sigue
    verificándose).
- Ediciones permitidas en tests existentes por el campo nuevo del tipo `Bootstrap` (Tarea 1), y solo sumar
  `direccionDeTrabajoId: null` al literal: `hooks/useInventarioLocal.test.ts:14` y
  `components/inventario/EncabezadoInventario.sesion.test.tsx:16`, si `tsc` los marca.
- No cambia la lógica de la cola (salvo la compuerta `puedeSincronizar`), la API, el lector (`LectorDeCodigos`,
  `useLectorDeCamara`), el OCR, la foto ni el checklist: se componen. No se toca el backend fuera de lo listado.
  `Inventario/Activo.tsx` (la ficha) no cambia y usa la cola con `puedeSincronizar` por defecto (`true`): ver
  «Fuera de alcance».
- Tests existentes: si uno busca un texto o una estructura que el asistente reemplaza, se puede actualizar **solo ese
  test** y cada caso se anota en el reporte con el porqué. Ninguno se borra ni se debilita a `toBeTruthy` o
  equivalente. Si un test existente queda rojo por otra causa, no se edita: `bloqueo.md` y se detiene.
- Sin dependencias nuevas. Sin hex en TSX: colores por `--muni-*` o variables nuevas en `terreno.css`; la franja de
  7 colores va como variables CSS.
- Sin `style=` en JSX, salvo el ancho de la barra de progreso, y solo como `style={{ width: \`${n}%\` }}`. Si el E2E
  muestra un error de CSP por eso, se usa un `<progress>` nativo con estilo.
- Sin `dangerouslySetInnerHTML`. Áreas táctiles de 56 px o más en botones y opciones; el botón principal mide 60 px.
- `NuevaMutacion` es `{ruta, cuerpo, archivo?, descripcion}` (`colaInventario.ts:88-95`); la clave de idempotencia
  la pone `crearMutacion` (`:121`). Toda mutación a `rutaVerificar(...)` lleva `client_uuid: uuidV4()`
  (`colaInventario.ts:55`) **dentro de `cuerpo`**, como `Escanear.tsx:80-84` y `AccionesDelActivo.tsx:72` y `:87`
  (`VerificarActivoRequest.php:31`). El alta (`RUTA_ALTA`) no lleva `client_uuid` (`GuardarActivoRequest.php:63-98`
  no lo acepta). Toda mutación lleva una `descripcion` no vacía (`crearMutacion` lanza «Falta la descripción»,
  `colaInventario.ts:116`).
- Prohibido: Docker salvo lo de «Docker permitido», carga-segura, `CARGA_MAX*`, `composer install/update`,
  `npm ci/install`, la suite completa de Pest, Playwright local, push y `claude-arquitecto.sh`. No editar
  `verificacion.txt` ni el plan. No leer `.env`.
- Formato antes de cada commit con PHP: `vendor/bin/pint --dirty --format agent`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks y sin
  atribución a una IA. Un hook que bloquea va a `bloqueo.md` y se para ahí.
- `ARQ_REPLAN_AUTO=0`.
- Verificación: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`; todo registro va con
  `bash "$S/verificar.sh" terreno-asistentes <N|final> [--rojo] '<comando>'`. En cada tarea: primero el `--rojo` con
  los tests nuevos escritos y sin implementar (fallan por aserción, no por sintaxis ni por import de un archivo de
  test inexistente), después el verde.

## Precondición (antes de la Tarea 1; la hace el arquitecto al preparar el worktree)
- Partir de develop. En el worktree `/home/cesar/ai-worktrees/inv-terreno-pwa` (hoy en
  `feature/terreno-direccion-trabajo`, ya fusionada; la rama local `feature/terreno-asistentes` existe, es ancestro
  de develop y no tiene commits propios):
  `git -C /home/cesar/ai-worktrees/inv-terreno-pwa fetch origin develop && git -C /home/cesar/ai-worktrees/inv-terreno-pwa switch -C feature/terreno-asistentes origin/develop`
  (`.superpowers/` está en `.gitignore:63`: el plan sobrevive al cambio de rama).
- Comprobación (el constructor la corre y la registra; si falla, `bloqueo.md` y se detiene):
  `bash "$S/verificar.sh" terreno-asistentes 0 'set -e; git merge-base --is-ancestor 2ed5a9f HEAD; test "$(git branch --show-current)" = feature/terreno-asistentes; grep -q "direccion-de-trabajo.fijar" routes/api.php; grep -q "direccion_de_trabajo_id" app/Data/Inventario/BootstrapData.php'`

## Tarea 1: la dirección de trabajo en el cliente (contrato y precondiciones)
1. `apiInventario.ts`:
   - `Bootstrap` (`:29-34`) suma `direccionDeTrabajoId: number | null`;
   - `leerBootstrap` (`:80-122`) lo lee de `json.direccion_de_trabajo_id ?? json.direccionDeTrabajoId` (API y
     guardado, igual que `direccionId` en `:101-102`) con `esIdentificador` (`:40-42`); cualquier otra cosa → null.
     Además, si el id no está entre las `direcciones` leídas, → null;
   - `fijarDireccionDeTrabajo(direccionId: number): Promise<'ok' | 'no_existe' | 'prohibido' | 'sin_senal' | 'error'>`:
     `axios.put('/api/v1/direccion-de-trabajo', { direccion_id }, { headers: { Accept: 'application/json' } })`
     (axios ya manda `X-XSRF-TOKEN`). 204 → `'ok'`; 422 → `'no_existe'`; 403 → `'prohibido'`; error sin `response`
     (red) → `'sin_senal'`; cualquier otro status o una respuesta HTML (`llegaComoPagina`, `:199-203`, privada del mismo archivo) → `'error'`.
     Nunca lanza.
   - `consultarActivo(texto): Promise<{codigo, tipoEquipo, marca, modelo, recintoNombre} | null>`: primer elemento
     de `activos[]` de `GET /api/v1/activos/lookup` (mismas reglas que `consultarLookup`, `:212-232`: 404 → null,
     otro fallo se relanza), con `codigoValido` (`:54`) y `esNombre` (`:44`), funciones privadas del mismo archivo,
     para cada campo (un campo inválido queda en null). El JSON es `ListaDeActivosData` con elementos `ActivoData`
     (`BuscarActivoController.php:66-70`, `app/Data/Inventario/ActivoData.php:19-40`). Mapeo exacto:
     `codigo_municipal → codigo`, `tipo_equipo → tipoEquipo`, `marca → marca`, `modelo → modelo`,
     `recinto → recintoNombre` (la clave es `recinto`, `ActivoData.php:32`; `recinto_nombre` es de auditorías y aquí
     no existe). Si `codigo` queda null, el resultado es null.
2. `colaInventario.ts:298`: `ClaveDeEstado` suma `'direccion-de-trabajo'`.
2b. `useColaInventario.ts`: firma `useColaInventario(opciones: { puedeSincronizar?: boolean } = {})`, por defecto
   `true` (las llamadas existentes sin argumento no cambian de comportamiento). El valor se guarda en un ref. Con
   `false`: el efecto de montaje (`:344-351`) no llama a `sincronizar()` y `alVolverLaRed` (`:353-357`) solo baja
   `sinConexion`; `sincronizar()` y el reintento programado (`programarReintento`) salen sin mandar nada mientras sea
   `false`. `enviar` no cambia (los asistentes no lo llaman sin `puedeEscribir`). El ref se mira DESPUÉS de cada
   `await refrescar()`, nunca antes. Al pasar de `false` a `true`: `if ((await refrescar()) > 0 && navigator.onLine)
   sincronizar()`, una vez (el estado `pendientes` nace en 0, `:166`, y se llena de forma asíncrona, `:179-191`: no
   sirve para decidir).
3. `useInventarioLocal.ts`: suma `recargar: () => void` al tipo (`:27-33`) y al retorno (`:163`). Implementación: un
   contador `version` en estado que entra en las dependencias del efecto (`:141`); `recargar` lo incrementa. Nada más
   cambia.
4. `lib/asistentes/direccionDeTrabajo.ts` (puro, sin React):
   - `type EstadoDireccion = {tipo:'sin_inventario'} | {tipo:'cargando'} | {tipo:'sin_datos'} | {tipo:'sin_elegir'}
     | {tipo:'adoptar', direccionId} | {tipo:'resincronizar', direccionId} | {tipo:'sin_senal', direccionId}
     | {tipo:'lista', direccionId}`;
   - `decidirDireccion({modo, direccionFija, local, servidor, cargando, enLinea})`, donde `servidor` es
     `bootstrap?.direccionDeTrabajoId` (`undefined` si no hay bootstrap), en este orden:
     - `modo === null` → `sin_inventario`;
     - `modo === 'direccion_fija'` → `lista` con `direccionFija` si no es null (el encargado no elige ni
       sincroniza); con `direccionFija === null` → `sin_inventario`;
     - `servidor === undefined` → `cargando` si `cargando`, si no `sin_datos`;
     - `local === null && servidor === null` → `sin_elegir`;
     - `local === null` → `adoptar` con `servidor`;
     - `local === servidor` → `lista`;
     - si no: `resincronizar` con `local` si `enLinea`; si no, `sin_senal` con `local`;
   - `puedeCambiarDireccion({actual, nueva, pendientes}) = pendientes === 0 || nueva === actual` (precondición 1);
   - `puedeEscribir(estado) = estado.tipo === 'lista'`;
   - `puedeSincronizar(estado) = ['lista', 'sin_elegir', 'sin_inventario'].includes(estado.tipo)`: con `sin_elegir`
     el servidor no tiene dirección (`servidor === null`) y no acota, así que lo encolado no puede caer en un 404 por
     dirección; en los demás estados (cargando, resincronizar, sin_senal, fallo, sin_datos) la cola espera.
5. `hooks/useDireccionDeTrabajo.ts`: `useDireccionDeTrabajo(local: EstadoInventarioLocal)` (sin `pendientes`: así
   cada pantalla hace `const dir = useDireccionDeTrabajo(local)` y después
   `const cola = useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`, sin dependencia circular) devuelve
   `{estado, direccionId, nombre, puedeEscribir, puedeSincronizar, elegir, reintentar}`:
   - lee `inventario` de `usePage` (modo y dirección fija) y la dirección local (IndexedDB `direccion-de-trabajo` con
     `leerEstado`, si no `local.ronda?.direccionId`);
   - **mientras `leerEstado` no resuelva** (flag `leyendoLocal`, `true` al montar), el estado es `{tipo:'cargando'}`
     sin `adoptar` ni `resincronizar`: si no, un bootstrap que llega antes que la lectura de IndexedDB haría
     `adoptar(servidor)` y pisaría la dirección local guardada;
   - `enLinea` = `navigator.onLine` con los eventos `online`/`offline`;
   - `adoptar` → `guardarEstado(userId, 'direccion-de-trabajo', id)` y queda `lista`;
   - `resincronizar` → UN `fijarDireccionDeTrabajo(local)` por par (local, servidor) — se permite con pendientes,
     precondición 1 —: `'ok'` → guarda y `local.recargar()`; `'no_existe'` → borra la clave (`guardarEstado(…, null)`)
     y TAMBIÉN la ronda vieja (`guardarEstado(userId, 'ronda', null)`), guarda ese id en un ref `descartada` (el
     respaldo `local.ronda?.direccionId` se ignora si es igual a `descartada`, para no volver a resincronizar con el
     mismo id inexistente antes de recargar), llama a `local.recargar()` y queda `sin_elegir`; `'sin_senal'` → `sin_senal`; `'prohibido'` o `'error'` → estado `fallo` (se agrega
     `{tipo:'fallo', direccionId}` al tipo que devuelve el hook). Mientras tanto `puedeEscribir` es false;
   - `reintentar()` vuelve a intentar el `PUT` pendiente;
   - `elegir(id): Promise<'ok' | 'bloqueada' | 'sin_senal' | 'error'>`: lee `pendientes = await contarMutaciones(userId)`
     (`colaInventario.ts:287`; si falla, cuenta como 1, es decir, se bloquea) y si `!puedeCambiarDireccion({actual:
     local, nueva: id, pendientes})` → `'bloqueada'` SIN llamar a la API; si no, `fijarDireccionDeTrabajo(id)`: `'ok'` →
     guarda, registra el par `(id, servidor vigente)` en el MISMO ref con el que la resincronización evita repetir un
     par (así el render intermedio, con `local = id` y el bootstrap viejo, no manda un segundo `PUT`), llama a
     `local.recargar()` y devuelve `'ok'`; `'sin_senal'` → `'sin_senal'`; lo demás → `'error'`;
   - `nombre`: el de `local.bootstrap.direcciones` con ese id, o `inventario.direccion.nombre` para el encargado.
6. `components/asistente/EstadoDeDireccion.tsx`: lo que se pinta en lugar del cuerpo de un paso cuando
   `!puedeEscribir` y el estado no es `sin_elegir` (en ese caso se antepone el paso de departamento, Tarea 3). Textos
   (texto del plan):
   - `cargando` y `resincronizar`/`adoptar`: «Confirmando tu departamento…» en `role="status"`;
   - `sin_senal`: «Necesitas señal para confirmar tu departamento antes de registrar.» en `role="status"`;
   - `sin_datos`: «Necesitas señal para descargar el inventario la primera vez.» en `role="status"`;
   - `fallo`: «No pudimos confirmar tu departamento. Inténtalo de nuevo.» en `role="alert"`, con «Reintentar» →
     `reintentar()`.

Tests (Vitest):
- `apiInventario.test.ts`: `leerBootstrap` lee `direccion_de_trabajo_id: 1` → `direccionDeTrabajoId: 1`; lee
  `direccionDeTrabajoId: 1` (guardado) → 1; `'1'`, `0`, `-3`, ausente → null; un id que no está en `direcciones` →
  null. `fijarDireccionDeTrabajo` con axios mockeado: 204 → `'ok'` y se llamó con
  `('/api/v1/direccion-de-trabajo', { direccion_id: 5 }, …)`; 422 → `'no_existe'`; 403 → `'prohibido'`; error sin
  `response` → `'sin_senal'`; 500 → `'error'`; respuesta HTML → `'error'`. `consultarActivo`: 200 con un activo →
  los cinco campos, con un JSON de la forma exacta de `ActivoData` (`{activos:[{codigo_municipal, tipo_equipo, marca,
  modelo, recinto, …}]}`) y `recintoNombre` tomado de `recinto`; un campo mal formado → ese campo null; 404 → null;
  500 → lanza.
- `useInventarioLocal.test.ts` (caso nuevo): `recargar()` hace que `descargarBootstrap` se llame una vez más.
- `lib/asistentes/direccionDeTrabajo.test.ts`: cada rama de `decidirDireccion` (los ocho resultados, uno por caso);
  `puedeCambiarDireccion`: `{actual:5, nueva:7, pendientes:2}` → false; `{5,5,2}` → true; `{5,7,0}` → true;
  `{null,7,1}` → false; `puedeSincronizar` por cada tipo.
- `hooks/useDireccionDeTrabajo.test.ts` (`usePage`, `leerEstado`/`guardarEstado` y `fijarDireccionDeTrabajo`
  mockeados; `local` como objeto falso con `recargar: vi.fn()`):
  1. encargado → `lista`, `puedeEscribir` true y `fijarDireccionDeTrabajo` no se llama;
  2. general, sin local, servidor null → `sin_elegir`, `puedeEscribir` false, sin `PUT`;
  3. sin local, servidor 5 → `guardarEstado(7, 'direccion-de-trabajo', 5)` y `lista`;
  4. **precondición 2**: local 5 (IndexedDB), servidor null, en línea → `fijarDireccionDeTrabajo(5)` una sola vez,
     `puedeEscribir` false hasta que responde, y con `'ok'` se llama `recargar`; al rerender con servidor 5 → `lista`;
  5. local 5, servidor 7 → `fijarDireccionDeTrabajo(5)` (nunca 7);
  6. resincronización con `'error'` → `fallo` y `puedeEscribir` false; `reintentar()` → segundo `PUT`;
  7. resincronización con `'no_existe'` → la clave se borra y queda `sin_elegir`;
  8. sin red, local 5, servidor null → `sin_senal`, sin `PUT`;
  9. sin clave en IndexedDB y `ronda.direccionId` 5 → se usa 5 como local;
  10. **precondición 1** (`contarMutaciones` mockeado): local 5, 2 mutaciones: `elegir(7)` → `'bloqueada'` y
      `fijarDireccionDeTrabajo` NO se llamó; `elegir(5)` → sí se llama; con 0, `elegir(7)` → `PUT` con 7,
      `guardarEstado(…, 7)` y `recargar`, y tras rerender con `bootstrap.direccionDeTrabajoId` aún en 5,
      `expect(fijarDireccionDeTrabajo).toHaveBeenCalledTimes(1)` y `recargar` una sola vez; `contarMutaciones`
      rechaza → `'bloqueada'`;
  11. resincronización con 3 mutaciones (local 5, servidor null) → el `PUT` con 5 sí sale;
  12. **carrera**: `leerEstado` resuelve DESPUÉS de que el bootstrap trae servidor 7 (IndexedDB tiene 5): mientras no
      resuelve, el estado es `cargando` y `guardarEstado` no se llamó; al resolver, `PUT` con 5 (nunca
      `guardarEstado(…, 'direccion-de-trabajo', 7)`);
  13. local solo por `ronda.direccionId` 9 y `'no_existe'` → `guardarEstado(7, 'ronda', null)`, `recargar`, estado
      `sin_elegir`, y al rerender con la misma `ronda` en memoria NO hay un segundo `PUT`;
  14. `puedeSincronizar`: true en `lista` y `sin_elegir`; false en `cargando`, `resincronizar`, `sin_senal` y `fallo`.
- `hooks/useColaInventario.test.ts` (casos nuevos; `listarMutaciones`/`contarMutaciones` y axios mockeados, una
  mutación guardada): con `puedeSincronizar: false`, al montar y al disparar `online` no sale ninguna petición; al
  rerender con `true`, sale una vez; con `true` antes de que `contarMutaciones` resuelva (promesa diferida), sale
  igual cuando resuelve; sin argumento, se comporta como hoy (sale al montar).
- `components/asistente/EstadoDeDireccion.test.tsx`: los cuatro textos con su rol; «Reintentar» llama a
  `reintentar`.

Verificación de la Tarea 1:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes 1 --rojo 'npx vitest run resources/js/terreno/lib/inventario/apiInventario.test.ts resources/js/terreno/hooks/useColaInventario.test.ts resources/js/terreno/hooks/useInventarioLocal.test.ts resources/js/terreno/lib/asistentes resources/js/terreno/hooks/useDireccionDeTrabajo.test.ts resources/js/terreno/components/asistente'`
- verde: `bash "$S/verificar.sh" terreno-asistentes 1 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 2: el inicio en `/terreno`, la marca y las rutas
- Rutas (`routes/terreno.php`):
  - `GET /terreno` → `InicioController` (invocable, `Inertia::render('Terreno/Inicio')`, nombre `terreno.inicio`), en
    el grupo `mfa` (`:222`) y **fuera** de `can:usar-padron`;
  - el escáner del padrón se muda a `GET /terreno/visitas/escaner` y **conserva** el nombre `terreno.escaner`;
  - `GET /terreno/auditorias` → `ChecklistDeSalaController::asistente()` (método nuevo:
    `Inertia::render('Terreno/Inventario/Checklist', ['checklist' => null])`), `->can('viewAny', Activo::class)`,
    nombre `terreno.auditorias.asistente`. `Checklist.tsx` acepta `checklist: ChecklistDeSalaData | null` (con null
    muestra el paso 1 del asistente de sala; Tarea 6). La ruta `/terreno/auditorias/{recinto}` no cambia.
- `InventarioController::escanear()` (`:39-42`) pasa `'opciones' => OpcionesDeVerificacionData::estandar()` (los
  estados para «Reportar un problema»; hoy solo llegan a la ficha, `:72`).
- `User::homePath()` (`:113-118`) → `terreno.inicio`.
- `seccionActual`: `/terreno` → `'inicio'` (tipo nuevo) y `/terreno/visitas/escaner` → `'escanear'`.
- `terreno.css`: `@import '@fontsource-variable/dm-sans';`; las variables `--gob-petroleo: #00404c`,
  `--gob-on-petroleo: #e8f1f2` y `--gob-stripe-1..7`; la clase `.gob-stripe` (5 px, siete tramos iguales con cortes
  duros).
- `components/marca/GobBar.tsx`: fondo petróleo, `<img src="/icons/terreno-192.png" alt="" width="32" height="32">`,
  «Municipalidad de Graneros» en pequeño, el título de la tarea en negrita y, a la derecha, la acción que le pase
  quien la usa («Salir» en los asistentes); termina con `.gob-stripe` `aria-hidden`.
- `CascaraTerreno`:
  - usa `GobBar`; recibe la prop `bienvenidaInicial?: boolean`;
  - el «?» conserva `data-tour="terreno-ayuda"`, pierde `data-terreno-tour`, abre la `Bienvenida` (la MISMA instancia
    que la apertura automática; nunca dos `<dialog>`), con `aria-haspopup="dialog"` y `aria-label="Cómo funciona la app"`;
  - la nav suma «Inicio» primero (`terreno.inicio`, `aria-current` con `'inicio'`);
  - `cerrarSesion` además borra todas las claves de `localStorage` que empiezan por `terreno.asistente.`;
  - todo lo demás (enlaces, `data-tour`, tiempo real, salir) se mantiene.
- `Bienvenida.tsx`:
  - `<dialog>` nativo con `showModal()`, titulado «Bienvenida a terreno»;
  - los 4 pasos con los textos literales de `diseno/Onboarding.dc.html` («Todo va paso a paso» y «Solo tu
    departamento» incluidos);
  - «Paso N de 4» con `aria-live="polite"`, «Atrás», «Siguiente», «Empezar» y «Saltar»;
  - al cerrar (Empezar, Saltar o `Esc`) escribe `localStorage['terreno.bienvenida.vista']='1'` dentro de `try/catch`
    y devuelve el foco a quien la abrió;
  - en el paso 4, solo si `seccionActual(url) === 'escanear'` (recorta `?` y `#`, `seccionActual.ts:8`), un botón «Ver el recorrido de esta pantalla» con
    `data-terreno-tour`; su `onClick` cierra el diálogo (escribe la clave y devuelve el foco) en el mismo evento, y el
    guion global (`resources/views/components/terreno/onboarding.blade.php:25-36`) dispara `terreno:arrancar-tour`;
  - sin transiciones con `prefers-reduced-motion`.
- `Inicio.tsx`, dentro de `CascaraTerreno` con `bienvenidaInicial` = falta la clave, según `diseno/Main.dc.html`:
  - «¿Qué vas a hacer hoy?»;
  - los hooks de inventario (`useInventarioLocal`, `useDireccionDeTrabajo(local)` y
    `useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`) viven en un subcomponente `InicioInventario`
    que se monta SOLO con `inventario.modo !== null` (así una cuenta de solo padrón no pide `/api/v1/bootstrap` ni
    recibe el 403 de `viewAny`). Ahí, la línea «Departamento: **{nombre}** · cambiar» (del diseño); con
    `sin_elegir`: «Aún no eliges departamento · elegir» (texto del plan). En la Tarea 2 «cambiar»/«elegir» todavía
    no hace nada visible (botón sin acción); la Tarea 3 lo conecta (`cambiando` + `<PasoDepartamento>`). El
    encargado no ve «cambiar»;
  - tres acciones grandes, solo con `inventario.modo` no nulo: «Escanear un activo» (ámbar) →
    `terreno.activos.escanear`; «Registrar un activo nuevo» → `terreno.activos.nuevo`, solo si
    `inventario.puedeCrear`; «Revisar una sala» → `terreno.auditorias.asistente`;
  - con `modo` null (solo padrón): una acción «Registrar una visita» → `terreno.escaner`;
  - el aviso «**N registros esperando señal.** Se envían solos cuando vuelva internet.» solo si `pendientes > 0`, con
    `role="status"` y el singular con 1;
  - «Lo que registré hoy» no se pinta (Fuera de alcance).

Tests:
- `tests/Feature/Terreno/InicioDeTerrenoTest.php` (nuevo; `uses(LazilyRefreshDatabase::class)` y el arranque de
  `tests/Feature/Terreno/Inventario/ChecklistDeSalaTest.php:16-34`, copiado con un prefijo propio, p. ej. `pwaIniUsuario`: los helpers de Pest son globales y redeclarar `pwaChkUsuario` (`:19`) es un error fatal):
  - auditor con segundo factor: `/terreno` → 200 y componente `Terreno/Inicio`;
  - `/terreno/visitas/escaner` → 200 y `Terreno/Escaner`;
  - `route('terreno.escaner', absolute: false) === '/terreno/visitas/escaner'`;
  - sin segundo factor, `/terreno` redirige igual que `/terreno/activos/escanear`;
  - invitado → login;
  - `/terreno/activos/escanear` → `has('opciones.estados')`;
  - `/terreno/auditorias`: `Roles::USUARIO` → 403; auditor → 200, componente `Terreno/Inventario/Checklist` y
    `where('checklist', null)`.
- `IngresoDelAuditorDeTerrenoTest`: `terreno.escaner` pasa a `terreno.inicio` en `:37`, `:49` y `:57`.
- `RutasDelPadronExigenRolTest:65`: `terreno.inicio` y `terreno.auditorias.asistente` se suman a la lista sin
  `can:usar-padron`.
- `PantallasDeInventarioTest.php:208-226` (dataset incluido) (`get('/terreno')` con la prop `inventario`) sigue verde sin editarlo.
- Vitest:
  - `seccionActual`: `/terreno` → `'inicio'`, `/terreno/visitas/escaner` → `'escanear'` (el caso viejo de
    `seccionActual.test.ts:6-7` se actualiza, con la regla de tests existentes);
  - `CascaraTerreno`: escudo `alt=""`, `.gob-stripe` `aria-hidden`, «Inicio» con `aria-current="page"` en `/terreno`,
    el «?» sin `data-terreno-tour`, el diálogo al pulsarlo, y `cerrarSesion` borra `terreno.asistente.7.escanear` y
    deja `otra.clave`;
  - `Bienvenida`: navegación, cierre por los tres caminos con la clave escrita, foco devuelto, el botón del recorrido
    solo en `/terreno/visitas/escaner` (también con `?x=1`), al pulsarlo `dialog.open === false` y se despacha `terreno:arrancar-tour`
    (simulando el guion con un listener de prueba sobre `[data-terreno-tour]`), y títulos literales. Stub de
    `showModal`/`close` si jsdom no los trae;
  - `Inicio` (`useDireccionDeTrabajo` mockeado): ronda con `puedeCrear` muestra las tres acciones en orden; sin
    `puedeCrear`, sin «Registrar»; `modo` null, solo «Registrar una visita» con `href` `/terreno/visitas/escaner`;
    pendientes 0, 1 y 2 (sin aviso, singular, plural); departamento con nombre y «cambiar»; `sin_elegir`, «elegir»;
    encargado, sin «cambiar»; con `modo` null, `useInventarioLocal` (mockeado) NO se llamó; bienvenida automática
    según la clave.

Verificación de la Tarea 2:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes 2 --rojo 'tools/dev/test-aislado.sh asistentes tests/Feature/Terreno/InicioDeTerrenoTest.php'` y
  `bash "$S/verificar.sh" terreno-asistentes 2 --rojo 'npx vitest run resources/js/terreno/lib/seccionActual.test.ts resources/js/terreno/components resources/js/terreno/pages/Terreno/Inicio.test.tsx'`
- verde:
  - `bash "$S/verificar.sh" terreno-asistentes 2 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit; ./vendor/bin/pint --test routes/terreno.php app/Http/Controllers/Terreno app/Models/User.php tests/Feature/Terreno/InicioDeTerrenoTest.php tests/Feature/IngresoDelAuditorDeTerrenoTest.php tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php; ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Http/Controllers/Terreno app/Models/User.php'`
    (PHPStan nivel 8 como el CI, `.github/workflows/ci.yml:183`, acotado a lo tocado)
  - `bash "$S/verificar.sh" terreno-asistentes 2 'tools/dev/test-aislado.sh asistentes tests/Feature/Terreno tests/Feature/IngresoDelAuditorDeTerrenoTest.php tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php'`

## Tarea 3: el marco del asistente y el paso de departamento
- `components/asistente/Asistente.tsx`, el marco común:
  - props: `tarea`, `pasos: string[]`, `paso`, `principal: {texto, onClick, ocupado?, deshabilitado?}`, `onAtras`,
    `error?: string | null`, `children` y `aviso?: ReactNode`;
  - pinta `GobBar` con la `tarea` y «Salir» (enlace a `terreno.inicio`);
  - «Paso X de N · {nombre del paso}» en un `<p aria-live="polite">`, con barra de progreso (`role="progressbar"` y
    `aria-valuenow/min/max`);
  - el error en `<p role="alert">`, dentro del cuerpo y antes del pie;
  - el pie fijo con «Atrás» (siempre visible; en el paso 1 vuelve al inicio) y el botón principal;
  - al cambiar de paso, el foco va al `<h1>` del paso (`tabIndex={-1}`).
- `lib/asistentes/borrador.ts`:
  - `useBorrador<T>(userId, clave, inicial, bootstrap: Bootstrap | null, validar)` guarda `{paso, datos}` en
    `localStorage['terreno.asistente.' + userId + '.' + clave]` en cada cambio y lo recupera al montar, dentro de
    `try/catch` y validando la forma; `validar(datos, bootstrap)` corre SOLO con `bootstrap !== null` (el bootstrap
    nace en null, `useInventarioLocal.ts:57`) y descarta el borrador si su recinto o su código ya no están (vuelve a
    `inicial`);
  - `limpiar()` lo borra al terminar o al salir.
- `components/asistente/PasoDepartamento.tsx` (según `diseno/Departamento.dc.html`), recibe el resultado de
  `useDireccionDeTrabajo` y `pendientes` (= `cola.pendientes`, solo para pintar y deshabilitar; la decisión real la
  toma `elegir` con `contarMutaciones`):
  - lista de opciones grandes con `bootstrap.direcciones`, una por botón con `aria-pressed`; la vigente marcada;
  - sin elección + «Seguir» → «Elige un departamento para seguir.» (del diseño);
  - **precondición 1**: con `pendientes > 0` y una elección distinta de la vigente, el principal queda deshabilitado y
    se muestra en `role="status"`: «Tienes **N** registros esperando señal. Cuando se envíen podrás cambiar de
    departamento.» (texto del plan; singular con 1). No se llama a `elegir`;
  - al seguir: `elegir(id)`. `'ok'` → avanza (o cierra, si se abrió desde «cambiar»); `'sin_senal'` → «Necesitas
    señal para elegir el departamento. Acércate a una ventana o sal al pasillo.» (texto del plan); `'error'` → «No
    pudimos guardar el departamento. Inténtalo de nuevo.» (texto del plan); `'bloqueada'` → el texto de la
    precondición 1.
- `Inicio.tsx` (conexión que la Tarea 2 dejó pendiente): «cambiar»/«elegir» pone el estado local `cambiando = true`,
  que monta `<Asistente>` con solo `<PasoDepartamento>` y al terminar vuelve a `false`; sin ruta nueva. Test en
  `Inicio.test.tsx`: «cambiar» monta el paso de departamento.
- Regla de los tres asistentes (Tareas 4, 5 y 6), con `const dir = useDireccionDeTrabajo(local)` y
  `const cola = useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`:
  - `dir.estado.tipo === 'sin_elegir'` → el asistente **antepone** el paso «Elegir el departamento» y N pasa a N+1
    (Escanear «Paso 1 de 5»). El encargado nunca lo ve;
  - cualquier otro estado con `!dir.puedeEscribir` → el cuerpo del paso es `<EstadoDeDireccion>` y el principal
    queda deshabilitado (**precondición 2**: no hay escrituras ni lecturas del asistente hasta `lista`);
  - con `dir.puedeEscribir` → el asistente normal.

Tests (Vitest):
- `Asistente`: «Paso 2 de 4 · X» se muestra; «Atrás» existe en el paso 1; el error sale con `role="alert"`; el foco va
  al `h1` al cambiar de paso; `progressbar` con `aria-valuenow`; `deshabilitado` deshabilita el principal.
- `borrador`: guarda y recupera con la clave con `userId`; ignora un JSON corrupto; con `bootstrap` null conserva el
  borrador y lo descarta recién al rerender con un bootstrap donde su recinto no está; `limpiar` borra.
- `PasoDepartamento`: error sin elección; `'ok'` avanza; `'sin_senal'` y `'error'` muestran su texto; con
  `pendientes: 2` y una dirección distinta, el principal está deshabilitado, sale el texto de la precondición 1 y
  `elegir` NO se llamó; con `pendientes: 2` y la misma dirección vigente, sí se puede seguir.
- La regla del paso antepuesto y del bloqueo, con un componente de prueba: `sin_elegir` → 5 pasos en Escanear;
  encargado (`lista`) → 4; `resincronizar` → `EstadoDeDireccion` con «Confirmando tu departamento…» y principal
  deshabilitado; `fallo` → la alerta y «Reintentar».

Verificación de la Tarea 3:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes 3 --rojo 'npx vitest run resources/js/terreno/components/asistente resources/js/terreno/lib/asistentes/borrador.test.ts resources/js/terreno/pages/Terreno/Inicio.test.tsx'`
- verde: `bash "$S/verificar.sh" terreno-asistentes 3 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 4: asistente «Escanear un activo» (`/terreno/activos/escanear`, 4 pasos)
Reescribe `Inventario/Escanear.tsx` como asistente, según `diseno/Escanear.dc.html` y la regla de la Tarea 3. Recibe
`opciones` (Tarea 2).
1. **Apuntar al código:** `LectorDeCodigos` con su etiqueta por defecto «Código o serial» (`LectorDeCodigos.tsx:29`;
   los E2E la usan); encima, el texto del diseño «¿No se lee? Escribe el número de la etiqueta» como párrafo.
   Al leer, `resolverLectura` (`lib/inventario/resolverLectura.ts:53`) con el índice del bootstrap:
   - `tipo==='activo' && enIndice` → con señal, `consultarActivo(codigo)` llena la tarjeta (si falla, la tarjeta
     muestra solo el código) y pasa al 2;
   - `tipo==='activo' && !enIndice` (un `MUNG-` que no está en el índice, `:61-66`): con señal, `consultarActivo`:
     `null` → texto «Ajeno»; si lanza → texto «Sin señal…»; un activo → pasa al 2. Sin señal y con bootstrap →
     texto «Ajeno». Sin señal y sin bootstrap → «Sin señal…»;
   - `tipo==='no_encontrado'` (`:58`, `:84`) → texto «Ajeno»; `tipo==='sin_conexion'` (`:76`, `:86`) → «Sin señal…»;
   - texto «Ajeno», literal de `diseno/Ajeno.dc.html`: «Este código no está en {departamento}, tu departamento.» y
     «Solo puedes trabajar con equipos de tu departamento. Revisa que el número esté bien escrito. Si el equipo es de
     otro departamento, avísale a Inventario.», con `{departamento}` = `dir.nombre`. Es el MISMO texto para un código
     inexistente y para uno ajeno: ninguna rama los distingue. Sin nombre: «Este código no está en el inventario.» y
     la segunda frase;
   - texto «Sin señal…» (texto del plan): «Sin señal no podemos buscar este código. Inténtalo cuando vuelva la señal.».
2. **Confirmar el equipo:** la tarjeta con el código en `font-mono`, el tipo, marca y modelo, y «Debería estar en:
   {recinto}», con los campos de `consultarActivo` (un campo null no se pinta). Principal «Sí, es este»:
   `cola.enviar({ruta: rutaVerificar(codigo), cuerpo: {client_uuid: uuidV4()}, descripcion: 'Verificación de ' + codigo})`
   (forma de `NuevaMutacion`, `colaInventario.ts:88-95`), que funciona sin señal. «Atrás» vuelve al 1. Regla para
   todo envío de los asistentes (Escanear pasos 2 y 3, Alta paso 6): `enviada` o `encolada` → avanza; `rechazada` →
   se queda en el paso, con `resultado.mensaje` en el `error` de `<Asistente>` (`role="alert"`), sin «Listo» ni
   «Equipo registrado».
3. **Qué hacer:** cuatro opciones con `aria-pressed`: «Nada más, está bien», «Ver la ficha completa», «Cambió de
   lugar» y «Reportar un problema». Sin elección + «Seguir» → «Elige una opción para seguir.».
   - «Ver la ficha» navega a `terreno.activos.ver` y el asistente se limpia.
   - «Cambió de lugar» muestra la lista de recintos del bootstrap y envía a `rutaVerificar(codigo)` con
     `cuerpo: {client_uuid: uuidV4(), recinto_id}` y `descripcion: 'Traslado de ' + codigo`, igual que
     `AccionesDelActivo.tsx:85-89`. Sin recinto: «Elige dónde está ahora.».
   - «Reportar un problema» muestra `opciones.estados` como opciones grandes y un campo «¿Qué le pasa?» (observación,
     opcional), y envía a `rutaVerificar(codigo)` con `cuerpo: {client_uuid: uuidV4(), estado, observacion: texto
     recortado o null}` y `descripcion: 'Reporte de ' + codigo` (`VerificarActivoRequest.php:31-35`). Sin estado: «Elige cómo está el
     equipo.».
4. **Listo:** el ícono de éxito, «Listo, quedó registrado» y el resumen según la acción. Si quedó en la cola: «Si no
   tienes señal, queda guardado en el teléfono y se envía solo cuando vuelva.». (Un rechazo nunca llega aquí: se
   queda en su paso.) Principal: «Escanear otro equipo» (vuelve al 1 y limpia); «Atrás» vuelve al 3.

`lib/asistentes/escanear.ts` (`reducirEscanear`, pura) con su test: avances, retrocesos, validaciones y limpieza.

Tests de la página (Vitest, con `consultarActivo`, `resolverLectura`, `useColaInventario`, `useInventarioLocal`,
`useDireccionDeTrabajo` y `usePage` mockeados; `dir` en `lista` salvo que se diga):
- código válido en el índice → el paso 2 muestra el código y los campos de `consultarActivo`;
- `MUNG-` fuera del índice con red y `consultarActivo` → null → el texto «Ajeno» con el nombre del departamento;
- `MUNG-` fuera del índice sin red y con bootstrap → el MISMO texto: los dos `textContent` del alert son idénticos;
- «Sí, es este» → `expect(enviar).toHaveBeenCalledWith(expect.objectContaining({ruta: '/api/v1/activos/MUNG-000001/verificar', descripcion: expect.stringContaining('MUNG-000001'), cuerpo: expect.objectContaining({client_uuid: expect.stringMatching(PATRON_UUID_V4)})}))`
  y la mutación NO tiene `client_uuid` en la raíz;
- el paso 3 sin elección muestra el error;
- «Cambió de lugar» envía `cuerpo` con `recinto_id` y `client_uuid`;
- `enviar` → `{estado:'rechazada', mensaje:'X'}` en «Sí, es este» → sigue en el paso 2 con la alerta «X»; igual en el
  paso 3 (sigue en el 3);
- el borrador recupera el paso 3 al remontar;
- con `dir` en `resincronizar`: no se pinta el lector y `enviar` no se llama.

Verificación de la Tarea 4:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes 4 --rojo 'npx vitest run resources/js/terreno/lib/asistentes/escanear.test.ts resources/js/terreno/pages/Terreno/Inventario/Escanear.test.tsx'`
- verde: `bash "$S/verificar.sh" terreno-asistentes 4 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 5: asistente «Registrar un activo nuevo» (`/terreno/activos/nuevo`, 6 pasos)
Reescribe `Inventario/Captura.tsx` como asistente, según `diseno/Alta.dc.html` y la regla de la Tarea 3, con
`lib/inventario/captura.ts` y `fotoInventario.ts`. No usa `nuevaAlta` ni la `Ronda`. `FormularioDeCaptura` no
cambia (deja de usarse en esta página).
1. **Tipo:** grilla 2×N de botones con ícono, con `captura.tipos` (prop de la página, `Captura.tsx:22-24`, tipo
   `CapturaData`; no es prop compartida). Ícono por nombre,
   sin distinguir mayúsculas: escritorio, silla, computador/notebook/pc, impresora, estante/repisa; cualquier otro,
   el genérico «Otro». Sin elección: «Elige un tipo de equipo para seguir.».
2. **Marca y modelo:** dos campos con su label. «No tiene marca visible» los deja vacíos y sigue. Sin las dos cosas:
   «Escribe la marca o toca “No tiene marca visible”.».
3. **Serie:** el campo «Número de serie», el botón «Escanear la serie» y «No tiene número de serie». «Escanear la
   serie» muestra `LectorDeCodigos` (sin cambios; lee códigos de barras, `etiquetaManual="Número de serie"`); su
   `alLeer` copia el texto al campo y oculta el lector. No se usa OCR: `POST /api/v1/activos/{codigo}/ocr`
   (`routes/api.php:135`) exige un activo que ya existe y la captura actual tampoco lo usa. Sin las dos cosas: «Escribe la serie o toca “No tiene número de serie”.».
4. **Ubicación:** los recintos del bootstrap (ya acotados a la dirección de trabajo). Sin elección: «Elige dónde está
   el equipo para seguir.».
5. **Foto:** la cámara y la compresión de `captura.ts`/`fotoInventario.ts`; «Repetir la foto». Sin foto: «Falta la
   foto. Toca el botón redondo para sacarla.». La foto vive en memoria, nunca en `localStorage`. Si el borrador se
   recupera en el paso 6 sin foto, vuelve al 5 con ese error.
6. **Revisar y confirmar:** filas Tipo, Marca y modelo, Número de serie, Ubicación y Foto, cada una con «Cambiar», que
   salta a su paso. Principal «Registrar el equipo»: `lib/asistentes/alta.ts` arma
   `{ruta: RUTA_ALTA, cuerpo: {categoria: captura.categoria, tipo_equipo, marca|null, modelo|null, serial_fabricante|null, recinto_id, cantidad: 1}, archivo: {campo: 'foto', blob: foto.blob, nombre: foto.nombre}, descripcion: 'Alta de 1 × ' + tipo}`
   (`FotoLista` es `{blob, nombre, bytes, vistaPrevia}`, `fotoInventario.ts:16`; el adaptador es el de `captura.ts:67`;
   sin `client_uuid`, que el alta no acepta)
   y lo manda con `cola.enviar`. Al terminar: «Equipo registrado», «Su código es **{código}**. Pégale la etiqueta con
   ese número.» y «Registrar otro equipo». Si quedó en la cola: «Quedó guardado en el teléfono; el código llega
   cuando vuelva la señal.».

`lib/asistentes/alta.ts` (`reducirAlta`, pura, y `mutacionDeAlta`) con su test, que afirma las claves exactas del
`cuerpo` (`toEqual`), `archivo` igual a `{campo: 'foto', blob, nombre}` y que la mutación no tiene `client_uuid`. Tests de la página: validación de cada paso, «Cambiar» salta al paso, el envío llama a la cola con los
campos, un `rechazada` deja el paso 6 con la alerta del mensaje y sin «Equipo registrado», el borrador no guarda la foto (inspeccionar `localStorage`), y con `dir` en `sin_senal` el principal del
paso 6 está deshabilitado y `enviar` no se llama.

Verificación de la Tarea 5:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes 5 --rojo 'npx vitest run resources/js/terreno/lib/asistentes/alta.test.ts resources/js/terreno/pages/Terreno/Inventario/Captura.test.tsx'`
- verde: `bash "$S/verificar.sh" terreno-asistentes 5 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 6: asistente «Revisar una sala» (4 pasos)
`Checklist.tsx` con `checklist === null` (ruta `terreno.auditorias.asistente`, Tarea 2) empieza en el paso 1; con
`checklist` (ruta `/terreno/auditorias/{recinto}`) empieza en el paso 2 con ese recinto. Con `checklist === null` el
paso es SIEMPRE 1 (un borrador en paso 2 o 3 se ignora: sin checklist no hay qué montar). Regla de la Tarea 3.
1. **Elegir la sala:** los recintos del bootstrap. Sin elección: «Elige la sala para seguir.». Al seguir,
   `router.visit(ruta('terreno.auditorias.checklist', { recinto: id }))`, que abre el paso 2 con el checklist del
   servidor (la autorización y el 404 de esa ruta no cambian).
2. **Escanear cada equipo:** un hijo con `key={recinto.id}` que usa `useChecklist(recinto, cola.enviar)`
   (`hooks/useChecklist.ts:63-67`) y se monta SOLO con `dir.puedeEscribir`. `useChecklist` solo RETOMA al montar
   (`:227-254`): sin estado guardado deja `estado === null` (`:241-243`) y `marcar` no hace nada (`:320`). Por eso el
   hijo llama a `ck.empezar()` (`:284-313`, que abre la auditoría con `abrirAuditoria`) UNA vez, cuando
   `!ck.cargando && ck.estado === null && ck.error === null`; mientras abre, «Abriendo la revisión de la sala…»
   (texto del plan) en `role="status"`; si `ck.error`, la alerta con ese texto y «Reintentar» → `ck.empezar()`.
   Lecturas de a una (el lector no tiene modo continuo: `useLectorDeCamara.ts:197-200` apaga la cámara tras cada
   lectura, y no se modifica): `LectorDeCodigos` con `key` que cambia tras cada lectura (limpia la entrada manual);
   la persona vuelve a tocar el botón de la cámara para el siguiente equipo. Cada lectura se busca en
   `ck.estado.auditoria.activos` (`ActivoEsperado`, `apiInventario.ts:276-287`): primero
   `extraerCodigoMunicipal(texto)` (`lib/inventario/codigos.ts:51`, normaliza y acepta la URL legada) contra
   `activo.codigo`; si no, el texto recortado y en mayúsculas contra `activo.serial` igual normalizado. Hallado →
   `marcar(activo.id, 'presente')`; si no, sobrante (se guarda el texto normalizado). Debajo del lector sigue la lista
   actual de `TarjetaActivoEsperado` (sin cambios, como hoy en `Checklist.tsx:121-133`), que permite marcar a mano
   cualquier resultado (presente, dañado…) sin cámara: es la alternativa a escanear y mantiene lo que verifica
   `e2e/tests/terreno-checklist.spec.ts`. La función de búsqueda va en `lib/asistentes/sala.ts`
   (`buscarEnSala(activos, texto)`), con su test (código, URL legada, minúsculas, serial, no hallado).
   Contadores grandes «Vistos» = `resumen.revisados` y «Faltan» = `resumen.sin_revisar`. El último leído debajo. Un
   código que no está en la lista cuenta como sobrante, solo en el resumen local, y no se envía. Si
   `cola.sinConexion`: «**Sin señal.** Tu avance queda guardado en el teléfono. Puedes seguir escaneando.» con
   `role="status"`. Principal: «Terminé de recorrer la sala».
3. **Resumen:** «Faltan N», con la lista de código y nombre; «Sobra N (no estaba en la lista)»; «Seguir escaneando»
   vuelve al 2. Principal: «Seguir».
4. **Enviar:** sala, vistos de total, faltan y sobran. Principal «Enviar la revisión»: `await ck.enviarAhora()`;
   después `const enCola = await contarMutaciones(userId)` (el `cola.pendientes` del closure va un render atrasado
   si `enviarAhora` acaba de encolar un lote; si `contarMutaciones` falla, no se cierra y sale la alerta de
   `motivoParaNoCerrar` con 1); luego `ck.cerrar(enCola)` (`useChecklist.ts:334-352`): `enviada` → «Revisión enviada.»; `encolada` → «Quedó guardada en el teléfono y se envía
   sola apenas vuelva la señal.»; `rechazada` o el motivo de `motivoParaNoCerrar` (`lib/inventario/checklist.ts`) →
   alerta con su texto. Al terminar: «Revisión lista».
El progreso del checklist ya persiste (`leerEstadoGuardado`); el borrador guarda además el paso y el recinto.

`lib/asistentes/sala.ts` (puro): `type EstadoSala = {paso: 1|2|3|4, recintoId: number | null, ultimo: string | null,
sobrantes: string[]}`; `reducirSala(estado, accion)` con las acciones `elegirSala(id)`, `seguir`, `atras`,
`leido({codigo, enLista})`, `seguirEscaneando` y `reiniciar`. Reglas: `seguir` en el paso 1 sin `recintoId` deja el
paso y devuelve `error: 'Elige la sala para seguir.'`; `leido` con `enLista: false` suma el código a `sobrantes` sin
duplicarlo y siempre fija `ultimo`; `atras` en el paso 2 con checklist del servidor vuelve al 1 (el reductor solo cambia el paso; la PÁGINA, cuando
`checklist !== null` y se pulsa «Atrás» en el paso 2, navega con
`router.visit(ruta('terreno.auditorias.asistente'))`, el patrón de `Escanear.tsx:55`, y limpia el borrador); `seguirEscaneando`
del 3 vuelve al 2; `reiniciar` vuelve al estado inicial. `sala.test.ts`: cada acción y regla, incluido el sobrante
repetido que cuenta una vez.

Tests: los existentes de `Checklist.test.tsx` y `lib/inventario/checklist*` siguen verdes (los de la página pueden
actualizarse con la regla de tests existentes). Nuevos: con `checklist: null`, sin sala muestra el error y con sala
llama a `router.visit` con `/terreno/auditorias/{id}`; los contadores cambian al leer; un sobrante aparece en el
resumen; `motivoParaNoCerrar` sale como alerta; el paso se recupera al remontar; con `dir` en `lista` y sin estado
guardado, `abrirAuditoria` mockeada se llama UNA vez (control positivo); con `dir` en `fallo`, no se llama;
con `checklist` del servidor, «Atrás» en el paso 2 → `router.visit` (mockeado) se llama con `'/terreno/auditorias'`
y el borrador se borra; con `checklist: null` y un borrador guardado en paso 2, se muestra el paso 1 y
`useChecklist` (mockeado) no se llamó;
«Enviar la revisión» cuando `enviarAhora` encola un lote (`contarMutaciones` → 1, `cola.pendientes` aún 0) → `cerrar`
recibe 1 y sale el motivo de no cerrar, sin mandar el cierre.

Verificación de la Tarea 6:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes 6 --rojo 'npx vitest run resources/js/terreno/pages/Terreno/Inventario/Checklist.test.tsx resources/js/terreno/lib/asistentes/sala.test.ts'`
- verde: `bash "$S/verificar.sh" terreno-asistentes 6 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit; npm run build'`

## Tarea 7: E2E
`e2e/tests/terreno-asistentes.spec.ts`, con la sesión del setup (`e2e/tests/auth.setup.ts`, guardada en
`.auth/user.json` y usada por el proyecto `chromium`, `e2e/playwright.config.ts:28-33`; cuenta general en modo
ronda), en `Pixel 7`. **Estado de la sesión:** todos los tests comparten esa sesión del servidor (corren en serie:
`workers: 1`, `fullyParallel: false`, `:11-12`), y la dirección de trabajo vive en ella. Un helper
`e2e/tests/support/direccionDeTrabajo.ts` (nuevo, ruta permitida) expone `olvidarDireccion(request)`,
`fijarDireccion(request, id)` y `direccionParaPruebas(request, {codigo?, recintoId?})`, todas con
`request: APIRequestContext` (el fixture `request` o `page.request`; nunca `page` en `afterAll`), con el patrón de `fijarRecorrido` (`e2e/tests/helpers.ts:32-55`). El `storageState` del
setup (`auth.setup.ts:63`) no garantiza una cookie `XSRF-TOKEN` vigente, así que cada llamada la obtiene de forma
determinista: (1) `await request.get('/terreno', { headers: { Accept: 'text/html' } })`, afirmando que la
respuesta es `ok()` (Laravel renueva la cookie `XSRF-TOKEN` en cada respuesta web); (2) busca `XSRF-TOKEN` en
`(await request.storageState()).cookies` y, si no está, lanza `Error('Sin cookie XSRF-TOKEN: la sesión de
pruebas no es válida')`; (3) `request.delete`/`put('/api/v1/direccion-de-trabajo', …)` con `Accept:
application/json` y `X-XSRF-TOKEN: decodeURIComponent(valor)`; (4) `expect(respuesta.status()).toBe(204)`.
`direccionParaPruebas` primero llama a `olvidarDireccion` (el bootstrap acotado escondería otras direcciones) y
después: con `codigo`, `GET /api/v1/activos/lookup?q=<codigo>` → `activos[0].direccion_id` (`ActivoData.php:33`);
con `recintoId`, `GET /api/v1/bootstrap` → el `direccion_id` de ese recinto; sin nada, `direcciones[0].id`; si no
encuentra, lanza. Así no hace falta ninguna variable de entorno nueva y los tests que hoy corren sin variables en el
CI siguen corriendo. Cada test elige su estado en su `beforeEach` (`fijarDireccion(request, await
direccionParaPruebas(request, …))` u `olvidarDireccion(request)`); no hay `afterAll`. Un contexto nuevo no trae IndexedDB del
setup, así que la dirección local parte vacía: con `fijarDireccion` el hook la adopta (`adoptar`). Cada caso con `colorScheme: 'dark'` y con `'light'` (la app es siempre oscura: el caso claro comprueba
que no cambia nada y deja su captura):
- `/terreno`: la bienvenida se abre; `Escape` la cierra; al recargar ya no se abre.
- axe (`@axe-core/playwright`, `e2e/package.json:16`, obligatorio) con `wcag2a/wcag2aa/wcag21aa/wcag22aa` y cero
  violaciones en: el inicio, el paso 1 de cada asistente, el paso de departamento y el error de validación visible.
- Teclado (con `fijarDireccion` en el `beforeEach`, para que el alta abra en «Paso 1 de 6» y no en el paso
  antepuesto): en el asistente de alta, `Tab` llega a una opción de tipo, `Enter` la elige, `Tab` llega a «Siguiente» y
  `Enter` avanza a «Paso 2 de 6». El foco queda en el `h1` del paso nuevo.
- Cuenta general, tras `olvidarDireccion`: aparece el paso antepuesto, elige un departamento (`PUT` 204) y el
  asistente sigue en el paso 1 normal.
- Escanear con un código de otra dirección (de los datos que ya siembra el E2E; si no hay otra dirección, se anota y
  se salta): aparece el texto de «Ajeno» y no se avanza.
- Ningún error de CSP en la consola (`page.on('console')`, filtrando `Content Security Policy`).
- Capturas con `testInfo.outputPath(...)`: el inicio, el paso 1 de cada asistente, un error y la pantalla «Listo».
- `terreno-inventario.spec.ts` y `terreno-checklist.spec.ts` se adaptan (escribir el código → «Paso 2 de 4»; el
  checklist entra por el asistente). En `terreno-inventario.spec.ts`, cada test fija en su `beforeEach` la
  dirección de `E2E_CODIGO_ACTIVO` si existe, o `direccionParaPruebas(request)` si no: los tres tests sin variables
  (axe, 44×44, teclado; `terreno-inventario.spec.ts:33-66`) siguen corriendo en el CI con la etiqueta «Código o
  serial». En `terreno-checklist.spec.ts`, el `beforeEach` fija la dirección de `E2E_RECINTO_ID` (con
  `{recintoId}`); la lista de `TarjetaActivoEsperado` sigue en el paso 2, así que sus grupos «Resultado de MUNG-…»
  y sus pruebas de marcado, cola sin señal y teclado no cambian; solo se quita el clic en «Empezar el checklist»
  (ahora abre solo) y se espera al primer grupo.

Verificación de la Tarea 7:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes 7 --rojo 'test -f e2e/tests/terreno-asistentes.spec.ts && test -f e2e/tests/support/direccionDeTrabajo.ts'`
- verde: `bash "$S/verificar.sh" terreno-asistentes 7 'set -e; test -f e2e/tests/terreno-asistentes.spec.ts; test -f e2e/tests/support/direccionDeTrabajo.ts; npm --prefix e2e run typecheck'`

## Verificación final
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- `bash "$S/verificar.sh" terreno-asistentes final 'set -e; npx vitest run; npx tsc --noEmit; npm run build'`
- `bash "$S/verificar.sh" terreno-asistentes final 'red-team-fuzzer .'`
- `bash "$S/verificar.sh" terreno-asistentes final 'universal-pattern-detector --with-semgrep .'`
- El arquitecto corre los tests de base afectados con
  `bash "$S/verificar.sh" terreno-asistentes final 'tools/dev/test-aislado.sh asistentes tests/Feature/Terreno tests/Feature/IngresoDelAuditorDeTerrenoTest.php tests/Feature/Seguridad/Predespliegue tests/Feature/Inventario/Api'`
  (misma regla de fallo de entorno), empuja, abre el PR a `develop`, corre `ci-github.sh`, lee el E2E en el paso
  `resto` y hace la verificación en vivo (chrome-devtools: escritorio y móvil, teclado completo).
- Si un test existente queda rojo, se hace un replan; el constructor no lo edita fuera de la regla de tests
  existentes.

## Fuera de alcance
- «Lo que registré hoy»: no hay pantalla de inventario para eso. Pendiente para César.
- Rediseñar el padrón (`Terreno/Escaner`, Listado, Historial, Registro): heredan la cáscara nueva y nada más.
- Los iconos «FC FERIA» del sitio público.
- Cambiar la API o la autorización: es del plan `terreno-direccion-trabajo`, ya fusionado. En particular, la prop
  `inventario.direccion` en modo `ronda` sigue en null.
- Borrar `EncabezadoInventario`, `FormularioDeCaptura` u otras piezas que dejen de usarse: quedan sin cambios.
- Usar `DELETE /api/v1/direccion-de-trabajo` desde la app: no hay flujo de «olvidar departamento» (solo el helper
  del E2E lo usa).
- Sacar la lista de `TarjetaActivoEsperado` del paso 2 de la sala: se conserva como alternativa sin cámara.
- La ficha `Inventario/Activo.tsx` sigue con `useColaInventario()` sin compuerta. Riesgo acotado: solo se entra desde
  el asistente de Escanear en estado `lista`; tras vencer la sesión el servidor queda sin dirección y no acota (lo
  encolado no cae en 404 por dirección); y la deriva servidor ≠ local con cosas en la cola no puede nacer, porque la
  precondición 1 impide cambiar de dirección con la cola no vacía. Ponerle la compuerta exigiría
  `useInventarioLocal` y `useDireccionDeTrabajo` en la ficha: queda para otro plan.
- Modo continuo del lector y OCR de la serie en el alta: el lector se usa tal cual, de a una lectura.

## Crítica
Con `ARQ_CRITICOS=copilot,deepseek,opus` y `ARQ_DEEPSEEK_MUNI=1`.

PLAN_LISTO
