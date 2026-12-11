# terreno-asistentes-ui: el inventario de terreno como asistentes paso a paso

Segunda mitad de lo que era `terreno-asistentes` (el plan se partió en la ronda 10). Este plan hace las pantallas:
Inicio, Bienvenida, el marco del asistente y los asistentes de Escanear, Alta y Sala, con sus E2E y axe.
**Depende de `terreno-direccion-cliente`**, que ya dejó en la rama el contrato de la dirección de trabajo (el tipo
`Bootstrap` con `direccionDeTrabajoId`, `fijarDireccionDeTrabajo`, `useInventarioLocal().recargar`,
`useColaInventario({puedeSincronizar})`, `lib/inventario/direccionDeTrabajo.ts` y `useDireccionDeTrabajo`). Mismo
worktree (`/home/cesar/ai-worktrees/inv-terreno-pwa`) y misma rama (`feature/terreno-asistentes`). Todo
archivo:línea es de `origin/develop` en `2ed5a9f`, salvo lo que agregó `terreno-direccion-cliente`, que se cita por
su nombre.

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

### Lo que este plan consume de `terreno-direccion-cliente`
- `const dir = useDireccionDeTrabajo(local)` devuelve `{estado, direccionId, nombre, puedeEscribir,
  puedeSincronizar, elegir, reintentar}`. Los tipos de `estado.tipo` son `sin_inventario`, `cargando`,
  `sin_datos`, `sin_elegir`, `adoptar`, `resincronizar`, `sin_senal`, `fallo` y `lista`.
  - `elegir(id)` devuelve `'ok' | 'bloqueada' | 'sin_senal' | 'error'` y ya aplica la precondición 1: con la cola no
    vacía, no cambia de dirección.
  - La precondición 2 (resincronizar al recibir el bootstrap) la hace el hook solo: `puedeEscribir` es true
    únicamente en `lista`.
- `const cola = useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`: la cola no se vacía mientras la
  dirección no esté confirmada. Todas las pantallas de este plan que usan la cola la llaman así, después de
  `useDireccionDeTrabajo`.
- Con la dirección elegida, el bootstrap trae `recintos` e `indice` acotados a ella. Lo de otra dirección responde
  404 igual que lo inexistente; el alta y abrir auditoría con un recinto ajeno responden 422.

## Patrones de diseño (Refactoring Guru)
**No.** Razón: cada asistente es una secuencia corta de pasos que una función pura `reducirX(estado, accion)` por
flujo resuelve, probada con Vitest sin DOM. Ni State (no hay objetos con comportamiento propio por paso) ni Command
(los envíos ya los encapsula la cola existente) agregan algo que justifique clases.

## Datos de cliente: no
Son activos e inventario municipal, y no hay datos nuevos de personas. El borrador del asistente guarda en
`localStorage` solo el paso y los campos técnicos del equipo (tipo, marca, modelo, serie, recinto); la foto no se
guarda ahí. Las claves llevan el id de la cuenta y se borran al salir.

## Docker permitido
SOLO `tools/dev/test-aislado.sh asistentes_ui <archivos de test> [flags de pest]`, para los tests de Feature con base
de datos. Es un contenedor desechable sobre el stack local ya levantado (`tools/dev/test-aislado.sh:2-20`). El
nombre es `asistentes_ui`, porque el script solo acepta `^[a-z0-9_]{1,32}$` (`:49`).
- Prohibido: `docker` directo, `docker compose`, tocar contenedores, `carga-segura` y `CARGA_MAX*`.
- Si el stack local no está arriba, no se levanta: `bloqueo.md` y se detiene.
- **Fallo de entorno:** si `test-aislado.sh` sale con un código distinto de 0 o 1, o su salida no muestra el resumen
  `Tests:` de Pest (el script también sale 1 por entorno: `:77`, `:78`, `:93`, `:189`). No cuenta como rojo ni como
  verde: el constructor se detiene y lo anota en `bloqueo.md`.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `routes/terreno.php`; `app/Http/Controllers/Terreno/InicioController.php` (nuevo);
    `app/Http/Controllers/Terreno/InventarioController.php` (solo `escanear()`, Tarea 2);
    `app/Http/Controllers/Terreno/ChecklistDeSalaController.php` (solo el método nuevo `asistente()`, Tarea 2);
    `app/Models/User.php` (solo `homePath`);
  - `resources/css/terreno.css`;
  - `resources/js/terreno/lib/inventario/apiInventario.ts` y su test (solo `consultarActivo`, Tarea 1);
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
- No se tocan los archivos de `terreno-direccion-cliente` (`useDireccionDeTrabajo`, `direccionDeTrabajo.ts`,
  `useColaInventario`, `useInventarioLocal`, `colaInventario.ts`): se usan tal cual. Si algo falta, `bloqueo.md`.
- No cambia la lógica de la cola, la API, el lector (`LectorDeCodigos`,
  `useLectorDeCamara`), el OCR, la foto ni el checklist: se componen. No se toca el backend fuera de lo listado.
  `Inventario/Activo.tsx` (la ficha) no cambia y usa `useColaInventario()` sin argumento, como hoy: ver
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
  (`app/Http/Requests/Api/V1/VerificarActivoRequest.php:31`). El alta (`RUTA_ALTA`) no lleva `client_uuid` (`app/Http/Requests/Api/V1/GuardarActivoRequest.php:63-98`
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
  `bash "$S/verificar.sh" terreno-asistentes-ui <N|final> [--rojo] '<comando>'`. En cada tarea: primero el `--rojo` con
  los tests nuevos escritos y sin implementar (fallan por aserción, no por sintaxis ni por import de un archivo de
  test inexistente), después el verde.

## Precondición
- `terreno-direccion-cliente` aprobado y sus commits en la rama `feature/terreno-asistentes` del mismo worktree.
- Comprobación (la corre y la registra el constructor; si falla, `bloqueo.md` y se detiene):
  `bash "$S/verificar.sh" terreno-asistentes-ui 0 'set -e; test "$(git branch --show-current)" = feature/terreno-asistentes; git merge-base --is-ancestor 2ed5a9f HEAD; test -f resources/js/terreno/hooks/useDireccionDeTrabajo.ts; test -f resources/js/terreno/lib/inventario/direccionDeTrabajo.ts; grep -q "direccionDeTrabajoId" resources/js/terreno/lib/inventario/apiInventario.ts; grep -q "puedeSincronizar" resources/js/terreno/hooks/useColaInventario.ts; grep -q "recargar" resources/js/terreno/hooks/useInventarioLocal.ts'`

## Tarea 1: `consultarActivo` y el aviso de estado de la dirección
1. `apiInventario.ts`:
   - `consultarActivo(texto): Promise<{codigo, tipoEquipo, marca, modelo, recintoNombre} | null>`: primer elemento
     de `activos[]` de `GET /api/v1/activos/lookup` (mismas reglas que `consultarLookup`, `:212-232`: 404 → null,
     otro fallo se relanza), con `codigoValido` (`:54`) y `esNombre` (`:44`), funciones privadas del mismo archivo,
     para cada campo (un campo inválido queda en null). El JSON es `ListaDeActivosData` con elementos `ActivoData`
     (`BuscarActivoController.php:66-70`, `app/Data/Inventario/ActivoData.php:19-40`). Mapeo exacto:
     `codigo_municipal → codigo`, `tipo_equipo → tipoEquipo`, `marca → marca`, `modelo → modelo`,
     `recinto → recintoNombre` (la clave es `recinto`, `ActivoData.php:32`; `recinto_nombre` es de auditorías y aquí
     no existe). Si `codigo` queda null, el resultado es null.
2. `components/asistente/EstadoDeDireccion.tsx`: lo que se pinta en lugar del cuerpo de un paso cuando
   `!puedeEscribir` y el estado no es `sin_elegir` (en ese caso se antepone el paso de departamento, Tarea 3). Textos
   (texto del plan):
   - `cargando` y `resincronizar`/`adoptar`: «Confirmando tu departamento…» en `role="status"`;
   - `sin_senal`: «Necesitas señal para confirmar tu departamento antes de registrar.» en `role="status"`;
   - `sin_datos`: «Necesitas señal para descargar el inventario la primera vez.» en `role="status"`;
   - `fallo`: «No pudimos confirmar tu departamento. Inténtalo de nuevo.» en `role="alert"`, con «Reintentar» →
     `reintentar()`.

Tests (Vitest):
- `apiInventario.test.ts`, `consultarActivo`:
  - 200 con un activo → los cinco campos, con un JSON de la forma exacta de `ActivoData`
    (`{activos:[{codigo_municipal, tipo_equipo, marca, modelo, recinto, …}]}`) y `recintoNombre` tomado de
    `recinto`;
  - un campo mal formado → ese campo null;
  - 404 → null; 500 → lanza.
- `components/asistente/EstadoDeDireccion.test.tsx`: los cuatro textos con su rol, y «Reintentar» llama a
  `reintentar`.

Verificación de la Tarea 1:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes-ui 1 --rojo 'npx vitest run resources/js/terreno/lib/inventario/apiInventario.test.ts resources/js/terreno/components/asistente/EstadoDeDireccion.test.tsx'`
- verde: `bash "$S/verificar.sh" terreno-asistentes-ui 1 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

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
  `--gob-on-petroleo: #e8f1f2` y `--gob-stripe-1..7` con los siete colores literales de `diseno/Main.dc.html:32`, en
  orden: `#adcd60`, `#355a63`, `#eab02c`, `#c76421`, `#7ccbe1`, `#ca3048`, `#9c9b9b`; la clase `.gob-stripe` (5 px,
  siete tramos iguales con cortes duros). `muni-ui.css` (importado en `terreno.css:39`) no define `.gob-stripe` ni
  esas variables, así que no se sobreescribe nada: la clase nace en `terreno.css`.
- `components/marca/GobBar.tsx`: la barra que pinta `CascaraTerreno` en lugar de su encabezado actual (y nadie más
  la usa).
  - Fondo petróleo, `<img src="/icons/terreno-192.png" alt="" width="32" height="32">` y «Municipalidad de
    Graneros» en pequeño.
  - El `titulo` va en el MISMO `<h1>` que hoy (`CascaraTerreno.tsx:89`): sigue siendo el único `<h1>` de cada
    página, `Activo.tsx:64` y el padrón no cambian, y `terreno-inventario.spec.ts:22` sigue encontrando el código
    en el `<h1>`.
  - Termina con `.gob-stripe` `aria-hidden`.
- `CascaraTerreno`:
  - usa `GobBar` con su `titulo`; recibe la prop `bienvenidaInicial?: boolean`; su `<main>` (`:164`) no cambia;
  - el «?» conserva `data-tour="terreno-ayuda"`, pierde `data-terreno-tour`, abre la `Bienvenida` (la MISMA instancia
    que la apertura automática; nunca dos `<dialog>`), con `aria-haspopup="dialog"` y `aria-label="Cómo funciona la app"`;
  - la nav suma «Inicio» primero (`terreno.inicio`, `aria-current` con `'inicio'`);
  - `cerrarSesion` además borra todas las claves de `localStorage` que empiezan por `terreno.asistente.`, en su
    propio `try/catch` y ANTES del `try` de `borrarLaCola` (`CascaraTerreno.tsx:55-69`), para que un fallo de
    `localStorage` no salte el borrado de IndexedDB. Se recorre una copia de las claves:
    `try { for (const clave of Object.keys(localStorage)) { if (clave.startsWith('terreno.asistente.')) localStorage.removeItem(clave); } } catch { /* sin localStorage no hay borradores */ }`;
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
- `Inicio.tsx`, dentro de `CascaraTerreno` con `titulo="¿Qué vas a hacer hoy?"` (es el `<h1>`) y `bienvenidaInicial` =
  falta la clave, leída con `try { return localStorage.getItem('terreno.bienvenida.vista') === null; } catch { return false; }`
  (sin `localStorage`, modo privado estricto, no se abre sola: no podría recordar el cierre), según `diseno/Main.dc.html`:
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
  - dentro de `InicioInventario`, `<AvisoDeRechazadas>` (Tarea 3; en la Tarea 2 todavía no existe, se agrega en la
    Tarea 3 con su test) y el aviso «**N registros esperando señal.** Se envían solos cuando vuelva
    internet.» solo si `cola.pendientes > 0`, con `role="status"` y el singular con 1;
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
  - `Inicio` con `vi.spyOn(Storage.prototype, 'getItem')` que lanza: renderiza y la bienvenida no se abre;
  - `seccionActual`: `/terreno` → `'inicio'`, `/terreno/visitas/escaner` → `'escanear'` (el caso viejo de
    `seccionActual.test.ts:6-7` se actualiza, con la regla de tests existentes);
  - `CascaraTerreno`: `getByRole('heading', { level: 1, name: titulo })` (uno solo), `getByRole('main')`, escudo `alt=""`, `.gob-stripe` `aria-hidden`, «Inicio» con `aria-current="page"` en `/terreno`,
    el «?» sin `data-terreno-tour`, el diálogo al pulsarlo, y `cerrarSesion` borra `terreno.asistente.7.escanear` y
    deja `otra.clave`;
  - `Bienvenida`: navegación, cierre por los tres caminos con la clave escrita, foco devuelto, el botón del recorrido
    solo en `/terreno/visitas/escaner` (también con `?x=1`), al pulsarlo `dialog.open === false` y se despacha `terreno:arrancar-tour`
    (con un listener de prueba en `document` que replica `onboarding.blade.php:25-36`:
    `evento.target instanceof Element && evento.target.closest('[data-terreno-tour]')`, quitado en `afterEach`), y
    títulos literales. Stub de
    `showModal`/`close` si jsdom no los trae;
  - `Inicio` (`useDireccionDeTrabajo` mockeado): ronda con `puedeCrear` muestra las tres acciones en orden; sin
    `puedeCrear`, sin «Registrar»; `modo` null, solo «Registrar una visita» con `href` `/terreno/visitas/escaner`;
    pendientes 0, 1 y 2 (sin aviso, singular, plural); departamento con nombre y «cambiar»; `sin_elegir`, «elegir»;
    encargado, sin «cambiar»; con `modo` null, `useInventarioLocal` (mockeado) NO se llamó; bienvenida automática
    según la clave.

Verificación de la Tarea 2:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes-ui 2 --rojo 'tools/dev/test-aislado.sh asistentes_ui tests/Feature/Terreno/InicioDeTerrenoTest.php'` y
  `bash "$S/verificar.sh" terreno-asistentes-ui 2 --rojo 'npx vitest run resources/js/terreno/lib/seccionActual.test.ts resources/js/terreno/components resources/js/terreno/pages/Terreno/Inicio.test.tsx'`
- verde:
  - `bash "$S/verificar.sh" terreno-asistentes-ui 2 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit; ./vendor/bin/pint --test routes/terreno.php app/Http/Controllers/Terreno app/Models/User.php tests/Feature/Terreno/InicioDeTerrenoTest.php tests/Feature/IngresoDelAuditorDeTerrenoTest.php tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php; ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Http/Controllers/Terreno app/Models/User.php'`
    (PHPStan nivel 8 como el CI, `.github/workflows/ci.yml:183`, acotado a lo tocado)
  - `bash "$S/verificar.sh" terreno-asistentes-ui 2 'tools/dev/test-aislado.sh asistentes_ui tests/Feature/Terreno tests/Feature/IngresoDelAuditorDeTerrenoTest.php tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php'`

## Tarea 3: el marco del asistente y el paso de departamento
- `components/asistente/Asistente.tsx`, el marco común. Se pinta DENTRO de `<CascaraTerreno titulo={tarea}>`: de ahí
  salen el `<h1>` (la tarea, en la `GobBar`), la navegación y el `<main>`. No crea otro encabezado ni otro `<main>`.
  - Props:
    - `tarea`, `pasos: string[]`, `paso`, `onAtras`, `children`;
    - `principal?: {texto, onClick, ocupado?, deshabilitado?}`, opcional: un paso que avanza por otro medio no lo
      pasa;
    - `error?: string | null`, `aviso?: ReactNode`, `onSalir?: () => void` y `onAntesDeSalir?: () => void` (los
      tres asistentes pasan ahí el `limpiar` de su borrador).
  - Dentro del `<main>`, en orden:
    - «Salir»: un `<Link>` a `terreno.inicio` con `onClick={() => onAntesDeSalir?.()}`, o un `<button>` que llama
      a `onSalir` si viene. «Atrás» en el paso 1 hace lo mismo (llama a `onAntesDeSalir` y vuelve al inicio, o
      llama a `onSalir`);
    - «Paso X de N · {nombre del paso}» en un `<p aria-live="polite">`, con barra de progreso (`role="progressbar"`
      y `aria-valuenow/min/max`);
    - el `<h2 tabIndex={-1}>` del paso; al cambiar de paso, el foco va ahí;
    - `aviso`, el contenido y el error en `<p role="alert">`;
    - al final, el pie pegado abajo (`sticky bottom-0`, sigue DENTRO de `<main>`, así los E2E de 44×44, que miden
      `main button`, lo miden) con «Atrás» (siempre visible; en el paso 1 vuelve al inicio) y el principal si
      viene.
- `lib/asistentes/borrador.ts`:
  - `useBorrador<T>(userId, clave, inicial, bootstrap: Bootstrap | null, validar)` guarda `{paso, datos}` en
    `localStorage['terreno.asistente.' + userId + '.' + clave]` en cada cambio y lo recupera al montar, dentro de
    `try/catch` y validando la forma; `validar(datos, bootstrap)` corre SOLO con `bootstrap !== null` (el bootstrap
    nace en null, `useInventarioLocal.ts:57`) y descarta el borrador si su recinto o su código ya no están (vuelve a
    `inicial`);
  - con `userId === null` no lee ni escribe `localStorage` (devuelve siempre `inicial`);
  - `limpiar()` borra la clave y devuelve el estado a `inicial`. Se llama: al salir (`onAntesDeSalir` de
    `<Asistente>`, en los tres asistentes), al terminar (Escanear «Escanear otro equipo» y «Ver la ficha»; Alta al
    recibir `enviada` o `encolada` en el paso 6; Sala en `onCerrada`) y al cambiar de departamento (abajo).
  - `borrarBorradores(userId: number)`, exportada del mismo archivo, borra todas las claves que empiezan por
    `'terreno.asistente.' + userId + '.'` (el punto final evita que 7 borre las de 70), recorriendo una copia de
    `Object.keys(localStorage)` dentro de `try/catch`; nunca lanza.
  - El `validar` de cada asistente revisa lo que el asistente guarda. En Escanear: `codigo` con
    `extraerCodigoMunicipal` (no se exige que esté en `bootstrap.indice`, porque el activo pudo venir de
    `consultarActivo` estando fuera del índice) y, si hay `recintoId`, que esté en `bootstrap.recintos`. En Alta:
    `recintoId` en `bootstrap.recintos`. En Sala: `recintoId` en `bootstrap.recintos` y, cuando `checklist !== null`,
    además `datos.recintoId === checklist.recinto.id`; si no coincide, el borrador se descarta y se parte de
    `{paso: 2, recintoId: checklist.recinto.id, ultimo: null, sobrantes: []}` (un borrador de la sala A no se
    aplica a la sala B del mismo departamento).
- `components/asistente/PasoDepartamento.tsx` (según `diseno/Departamento.dc.html`). Props exactas:
  `{direcciones: Opcion[]; direccion: DireccionDeTrabajo; pendientes: number; userId: number | null; onListo: (cambio: boolean) => void}`.
  `direcciones` es `local.bootstrap?.direcciones ?? []` (`Opcion`, `apiInventario.ts:27`); `direccion` es el retorno
  de `useDireccionDeTrabajo` (tipo exportado por `terreno-direccion-cliente`); `pendientes` es `cola.pendientes`,
  solo para pintar y deshabilitar (la decisión real la toma `elegir` con `contarMutaciones`). `PasoDepartamento`
  pinta su PROPIO botón principal «Seguir», dentro de su contenido; el `<Asistente>` que lo muestra va sin
  `principal` en ese paso:
  - lista de opciones grandes con `bootstrap.direcciones`, una por botón con `aria-pressed`; la vigente marcada;
  - sin elección + «Seguir» → «Elige un departamento para seguir.» (del diseño);
  - **precondición 1**: con `pendientes > 0` y una elección distinta de la vigente, el principal queda deshabilitado y
    se muestra en `role="status"`: «Tienes **N** registros esperando señal. Cuando se envíen podrás cambiar de
    departamento.» (texto del plan; singular con 1). No se llama a `elegir`;
  - al seguir: `elegir(id)`. `'ok'` → `const cambio = id !== direccion.direccionId` (la vigente ANTES de elegir);
    si `cambio` y `userId !== null`, `borrarBorradores(userId)` (un borrador de otro departamento ya no vale);
    después `onListo(cambio)`. El asistente que lo antepone pasa `onListo={(cambio) => { if (cambio) limpiar(); }}`
    (el paso antepuesto desaparece solo, al quedar la dirección en `lista`); Inicio pasa
    `onListo={() => setCambiando(false)}`; `'sin_senal'` → «Necesitas
    señal para elegir el departamento. Acércate a una ventana o sal al pasillo.» (texto del plan); `'error'` → «No
    pudimos guardar el departamento. Inténtalo de nuevo.» (texto del plan); `'bloqueada'` → el texto de la
    precondición 1 si `pendientes > 0`; con `pendientes <= 0` (el conteo de `cola.pendientes` va atrasado respecto
    de `contarMutaciones`), sin número: «Tienes registros esperando señal. Cuando se envíen podrás cambiar de
    departamento.» (texto del plan). Test: `elegir` → `'bloqueada'` con `pendientes: 0` muestra ese texto y nunca
    «0 registros».
- `Inicio.tsx` (conexión que la Tarea 2 dejó pendiente): «cambiar»/«elegir» pone el estado local `cambiando = true`,
  que monta `<Asistente>` con solo `<PasoDepartamento>`, `onAtras={() => setCambiando(false)}` y
  `onSalir={() => setCambiando(false)}` (ya se está en `/terreno`: no se navega) y `onListo={() => setCambiando(false)}`;
  sin ruta nueva. También se agrega ahí `<AvisoDeRechazadas>`. Tests en `Inicio.test.tsx`: «cambiar» monta el paso de
  departamento; «Atrás» y «Salir» lo cierran sin `router.visit`; con `rechazadas: ['X']` sale «No se pudo guardar: X».
- `components/asistente/AvisoDeRechazadas.tsx`: el bloque que hoy repiten `Escanear.tsx:154-166`, `Captura.tsx:75-87`
  y `Checklist.tsx:68-79`, movido tal cual. Es un `role="alert"` con «No se pudo guardar: {descripcion}» por cada una
  de `cola.rechazadas` y «Entendido» → `cola.olvidarRechazadas`; no pinta nada si la lista está vacía. Lo usan
  `InicioInventario` y los tres asistentes (en la prop `aviso` de `<Asistente>`), para que un rechazo al
  sincronizar más tarde no se pierda en silencio. Test: pinta las descripciones y «Entendido» llama a
  `olvidarRechazadas`. Los tests de página de las Tareas 4, 5 y 6 afirman además que con `rechazadas: ['X']` sale
  «No se pudo guardar: X».
- Regla de los tres asistentes (Tareas 4, 5 y 6), con `const dir = useDireccionDeTrabajo(local)` y
  `const cola = useColaInventario({ puedeSincronizar: dir.puedeSincronizar })`:
  - `dir.estado.tipo === 'sin_elegir'` → el asistente **antepone** el paso «Elegir el departamento» y N pasa a N+1
    (Escanear «Paso 1 de 5»). El encargado nunca lo ve;
  - cualquier otro estado con `!dir.puedeEscribir` → el cuerpo del paso es `<EstadoDeDireccion>` y el principal
    queda deshabilitado (**precondición 2**: no hay escrituras ni lecturas del asistente hasta `lista`);
  - con `dir.puedeEscribir` → el asistente normal;
  - el asistente pasa `onAntesDeSalir={limpiar}` a `<Asistente>`. Los tests de página de las Tareas 4, 5 y 6
    afirman que, con un borrador guardado, pulsar «Salir» deja sin la clave `terreno.asistente.7.<clave>`
    (`escanear`, `alta`, `sala`).

Tests (Vitest):
- `Asistente`:
  - «Paso 2 de 4 · X» se muestra y «Atrás» existe en el paso 1;
  - el error sale con `role="alert"`;
  - al cambiar de paso, el foco va al `h2`;
  - `progressbar` con `aria-valuenow`; `deshabilitado` deshabilita el principal; sin `principal`, no hay botón
    principal;
  - `getAllByRole('heading', { level: 1 })` tiene largo 1 (el de la cáscara) y «Atrás» está dentro de
    `getByRole('main')`;
  - con `onSalir`, «Salir» es un botón que la llama;
  - sin `onSalir`, pulsar el enlace «Salir» llama a `onAntesDeSalir`; «Atrás» en el paso 1, también.
- `borrador`: con `userId` null no toca `localStorage`; guarda y recupera con la clave con `userId`; ignora un JSON corrupto; con `bootstrap` null conserva el
  borrador y lo descarta recién al rerender con un bootstrap donde su recinto no está; `limpiar` borra la clave y
  devuelve `inicial`; `borrarBorradores(7)` con las claves `terreno.asistente.7.escanear`,
  `terreno.asistente.7.alta`, `terreno.asistente.70.alta` y `otra` deja solo las dos últimas.
- `PasoDepartamento`: error sin elección; `'ok'` con una dirección distinta de la vigente → `onListo(true)` y
  `terreno.asistente.7.escanear` ya no está; `'ok'` con la misma → `onListo(false)` y la clave sigue; `'sin_senal'` y `'error'` muestran su texto; con
  `pendientes: 2` y una dirección distinta, el principal está deshabilitado, sale el texto de la precondición 1 y
  `elegir` NO se llamó; con `pendientes: 2` y la misma dirección vigente, sí se puede seguir.
- La regla del paso antepuesto y del bloqueo, con un componente de prueba: `sin_elegir` → 5 pasos en Escanear;
  encargado (`lista`) → 4; `resincronizar` → `EstadoDeDireccion` con «Confirmando tu departamento…» y principal
  deshabilitado; `fallo` → la alerta y «Reintentar».

Verificación de la Tarea 3:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes-ui 3 --rojo 'npx vitest run resources/js/terreno/components/asistente resources/js/terreno/lib/asistentes/borrador.test.ts resources/js/terreno/pages/Terreno/Inicio.test.tsx'`
- verde: `bash "$S/verificar.sh" terreno-asistentes-ui 3 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 4: asistente «Escanear un activo» (`/terreno/activos/escanear`, 4 pasos)
Reescribe `Inventario/Escanear.tsx` como asistente, según `diseno/Escanear.dc.html` y la regla de la Tarea 3. Recibe
`opciones` (Tarea 2).
1. **Apuntar al código:** `LectorDeCodigos` con su etiqueta por defecto «Código o serial» (`LectorDeCodigos.tsx:29`;
   los E2E la usan); encima, el texto del diseño «¿No se lee? Escribe el número de la etiqueta» como párrafo. Este
   paso no pasa `principal`: avanza con los botones propios del lector («Buscar» o la cámara,
   `LectorDeCodigos.tsx:68-108`).
   Al leer, `resolverLectura` (`lib/inventario/resolverLectura.ts:53`) con el índice del bootstrap:
   - `tipo==='activo' && enIndice`: con señal, `consultarActivo(codigo)`: un activo llena la tarjeta y pasa al 2;
     `null` (404: el índice local quedó viejo, el activo se dio de baja o es de otra dirección) → texto «Ajeno» y NO
     avanza; si lanza (red o 5xx), pasa al 2 con la tarjeta mostrando solo el código. Sin señal (`!navigator.onLine`), NO se llama a `consultarActivo`: se pasa
     directo al 2 y la tarjeta muestra solo el código;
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
   lugar» y «Reportar un problema». Sin elección + «Seguir» → «Elige una opción para seguir.». «Atrás» en este paso
   vuelve al 1 y limpia la lectura (la verificación del paso 2 ya salió: volver al 2 permitiría mandarla otra vez
   con otro `client_uuid`). `reducirEscanear` lo cubre: `atras` en el 3 → paso 1 con la lectura vacía.
   - «Ver la ficha» navega a `terreno.activos.ver` y el asistente se limpia.
   - «Cambió de lugar» muestra la lista de recintos del bootstrap y envía a `rutaVerificar(codigo)` con
     `cuerpo: {client_uuid: uuidV4(), recinto_id}` y `descripcion: 'Traslado de ' + codigo`, igual que
     `AccionesDelActivo.tsx:85-89`. Sin recinto: «Elige dónde está ahora.».
   - «Reportar un problema» muestra `opciones.estados` como opciones grandes y un campo «¿Qué le pasa?» (observación,
     opcional, `maxLength={1000}` como `VerificarActivoRequest.php:35`), y envía a `rutaVerificar(codigo)` con `cuerpo: {client_uuid: uuidV4(), estado, observacion: texto
     recortado o null}` y `descripcion: 'Reporte de ' + codigo` (`app/Http/Requests/Api/V1/VerificarActivoRequest.php:31-35`). Sin estado: «Elige cómo está el
     equipo.».
4. **Listo:** el ícono de éxito, «Listo, quedó registrado» y el resumen según la acción. Si quedó en la cola: «Si no
   tienes señal, queda guardado en el teléfono y se envía solo cuando vuelva.». (Un rechazo nunca llega aquí: se
   queda en su paso.) Principal: «Escanear otro equipo» (vuelve al 1 y limpia); «Atrás» vuelve al 3.

`lib/asistentes/escanear.ts` (`reducirEscanear`, pura) con su test: avances, retrocesos, validaciones y limpieza.

Tests de la página (Vitest, con `consultarActivo`, `resolverLectura`, `useColaInventario`, `useInventarioLocal`,
`useDireccionDeTrabajo` y `usePage` mockeados; `dir` en `lista` salvo que se diga):
- código válido en el índice → el paso 2 muestra el código y los campos de `consultarActivo`;
- código válido en el índice sin red → paso 2 con solo el código, y `consultarActivo` no se llamó;
- código en el índice con red y `consultarActivo` → null → texto «Ajeno» y sigue en el paso 1; si lanza → paso 2
  con solo el código;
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
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes-ui 4 --rojo 'npx vitest run resources/js/terreno/lib/asistentes/escanear.test.ts resources/js/terreno/pages/Terreno/Inventario/Escanear.test.tsx'`
- verde: `bash "$S/verificar.sh" terreno-asistentes-ui 4 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 5: asistente «Registrar un activo nuevo» (`/terreno/activos/nuevo`, 6 pasos)
Reescribe `Inventario/Captura.tsx` como asistente, según `diseno/Alta.dc.html` y la regla de la Tarea 3, con
`fotoInventario.ts` (`prepararFoto`, `:59`) y el adaptador del archivo de `captura.ts:67`. No usa `nuevaAlta`
ni la `Ronda`. `FormularioDeCaptura` no
cambia (deja de usarse en esta página).
1. **Tipo:** grilla 2×N de botones con ícono, con `captura.tipos` (prop de la página, `Captura.tsx:22-24`, tipo
   `CapturaData`; no es prop compartida). Ícono por nombre,
   sin distinguir mayúsculas: escritorio, silla, computador/notebook/pc, impresora, estante/repisa; cualquier otro,
   el genérico «Otro». Sin elección: «Elige un tipo de equipo para seguir.».
2. **Marca y modelo:** dos campos con su label (`maxLength={80}` y `maxLength={120}`, como
   `GuardarActivoRequest.php:67-68`); el modelo es opcional. «No tiene marca visible» los deja vacíos y
   sigue. Avanza si `marca.trim() !== '' || sinMarca`; si no: «Escribe la marca o toca “No tiene marca visible”.».
3. **Serie:** el campo «Número de serie», el botón «Escanear la serie» y «No tiene número de serie». «Escanear la
   serie» muestra `LectorDeCodigos` (sin cambios; lee códigos de barras, `etiquetaManual="Número de serie"`); su
   `alLeer` copia el texto, recortado a 120 caracteres, al campo y oculta el lector. El campo tiene
   `maxLength={120}` (`GuardarActivoRequest.php:69`; `LectorDeCodigos` admite 200, `LectorDeCodigos.tsx:92`). Mientras el lector está a la vista, el campo propio se oculta,
   para no tener dos entradas con la misma etiqueta (`LectorDeCodigos.tsx:82-85`). No se usa OCR: `POST /api/v1/activos/{codigo}/ocr`
   (`routes/api.php:135`) exige un activo que ya existe y la captura actual tampoco lo usa. Sin las dos cosas: «Escribe la serie o toca “No tiene número de serie”.».
4. **Ubicación:** los recintos del bootstrap (ya acotados a la dirección de trabajo). Sin elección: «Elige dónde está
   el equipo para seguir.».
5. **Foto:** un `<input type="file" accept="image/*" capture="environment">` y la compresión con `prepararFoto`
   (`fotoInventario.ts:59`), con la vista previa y su `URL.revokeObjectURL` como en `FormularioDeCaptura.tsx:51-86`
   (`:57`); «Repetir la foto». Sin foto: «Falta la
   foto. Toca el botón redondo para sacarla.». La foto vive en memoria, nunca en `localStorage`. Si el borrador se
   recupera en el paso 6 sin foto, vuelve al 5 con ese error.
6. **Revisar y confirmar:** filas Tipo, Marca y modelo, Número de serie, Ubicación y Foto, cada una con «Cambiar», que
   salta a su paso. Principal «Registrar el equipo»: `lib/asistentes/alta.ts` arma
   `{ruta: RUTA_ALTA, cuerpo: {categoria: captura.categoria, tipo_equipo, marca|null, modelo|null, serial_fabricante|null, recinto_id, cantidad: 1}, archivo: {campo: 'foto', blob: foto.blob, nombre: foto.nombre}, descripcion: 'Alta de 1 × ' + tipo}`
   (`FotoLista` es `{blob, nombre, bytes, vistaPrevia}`, `fotoInventario.ts:16`; el adaptador es el de `captura.ts:67`;
   sin `client_uuid`, que el alta no acepta)
   y lo manda con `cola.enviar`. Con `enviada`, `{código}` es `codigosDeAlta(resultado.datos)[0]` (`apiInventario.ts:177`,
   como `FormularioDeCaptura.tsx:111`); si el arreglo viene vacío, se muestra «Equipo registrado» sin la frase del
   código. Al terminar: «Equipo registrado», «Su código es **{código}**. Pégale la etiqueta con
   ese número.» y «Registrar otro equipo». Si quedó en la cola: «Quedó guardado en el teléfono; el código llega
   cuando vuelva la señal.». Con `enviada` o `encolada` se llama a `limpiar()` antes de pintar el final (recargar
   ahí no debe volver al paso 5 sin foto).

`lib/asistentes/alta.ts` (`reducirAlta`, pura, y `mutacionDeAlta`) con su test, que afirma las claves exactas del
`cuerpo` (`toEqual`), `archivo` igual a `{campo: 'foto', blob, nombre}` y que la mutación no tiene `client_uuid`. Tests de la página: validación de cada paso, «Cambiar» salta al paso, el envío llama a la cola con los
campos, un `rechazada` deja el paso 6 con la alerta del mensaje y sin «Equipo registrado», el borrador no guarda la foto (inspeccionar `localStorage`), y con `dir` en `sin_senal` el principal del
paso 6 está deshabilitado y `enviar` no se llama.

Verificación de la Tarea 5:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes-ui 5 --rojo 'npx vitest run resources/js/terreno/lib/asistentes/alta.test.ts resources/js/terreno/pages/Terreno/Inventario/Captura.test.tsx'`
- verde: `bash "$S/verificar.sh" terreno-asistentes-ui 5 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 6: asistente «Revisar una sala» (4 pasos)
`Checklist.tsx` con `checklist === null` (ruta `terreno.auditorias.asistente`, Tarea 2) empieza en el paso 1; con
`checklist` (ruta `/terreno/auditorias/{recinto}`) empieza en el paso 2 con ese recinto. Con `checklist === null` el
paso es SIEMPRE 1 (un borrador en paso 2 o 3 se ignora: sin checklist no hay qué montar). Regla de la Tarea 3.
Con `checklist !== null`, si `dir.puedeEscribir` y `dir.direccionId !== checklist.direccion.id` (la cuenta general
abrió la sala sin dirección, `ChecklistDeSalaController.php:38-41` lo permite, y eligió OTRO departamento en el paso
antepuesto), el hijo con `useChecklist` NO se monta (evita el 422 de abrir una auditoría ajena): un efecto llama a
`limpiar()` y a `router.visit(ruta('terreno.auditorias.asistente'))`, que abre el paso 1 con las salas de la
dirección nueva. `checklist.direccion` es `OpcionData` (`app/Data/Terreno/Inventario/ChecklistDeSalaData.php:23`).
1. **Elegir la sala:** los recintos del bootstrap. Sin elección: «Elige la sala para seguir.». Al seguir,
   `router.visit(ruta('terreno.auditorias.checklist', { recinto: id }))`, que abre el paso 2 con el checklist del
   servidor (la autorización y el 404 de esa ruta no cambian).
2. **Escanear cada equipo:** un hijo con `key={recinto.id}` que usa `useChecklist(recinto, cola.enviar)`
   (`hooks/useChecklist.ts:63-67`) y se monta SOLO con `dir.puedeEscribir`. `useChecklist` solo RETOMA al montar
   (`:227-254`): sin estado guardado deja `estado === null` (`:241-243`) y `marcar` no hace nada (`:320`). Por eso el
   hijo llama a `ck.empezar()` (`:284-313`, que abre la auditoría con `abrirAuditoria`) UNA vez, cuando
   `!ck.cargando && ck.estado === null && ck.error === null`, guardado con un `useRef(false)` para que StrictMode no
   lo dispare dos veces («Reintentar» llama directo a `ck.empezar()`). `useChecklist` recibe
   `{ maximoPorLote: checklist.maximoPorLote }` como hoy (`Checklist.tsx:51-53`); mientras abre, «Abriendo la revisión de la sala…»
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
   `role="status"`. Si `cola.pendientes > 0`: «1 envío esperando señal en el teléfono» o «N envíos esperando señal
   en el teléfono», con `role="status"`. Es el mismo texto de `components/inventario/ResumenChecklist.tsx:79-80`, que
   el E2E del checklist ya usa. Principal: «Terminé de recorrer la sala».
3. **Resumen:** «Faltan N», con la lista de código y nombre; «Sobra N (no estaba en la lista)»; «Seguir escaneando»
   vuelve al 2. Principal: «Seguir».
4. **Enviar:** sala, vistos de total, faltan y sobran. Principal «Enviar la revisión», en dos tiempos: el clic
   empuja las marcas que falten y, en el render siguiente (con `ck` fresco), decide si cerrar. Código literal, dentro
   del hijo que tiene `ck` (el que se monta con `key={recinto.id}`); `userId` es `auth.usuario?.id ?? null` y
   `onCerrada` es la prop con la que la página limpia el borrador y pasa a «Revisión lista»:

```tsx
    const [quiereCerrar, setQuiereCerrar] = useState(false);
    const [errorPaso, setErrorPaso] = useState<string | null>(null);
    // `enviando` pinta el botón ocupado durante TODO el envío; el ref es solo el candado síncrono contra el doble clic.
    const [enviando, setEnviando] = useState(false);
    const cerrandoAhora = useRef(false);

    const alEnviarLaRevision = async (): Promise<void> => {
        if (cerrandoAhora.current) {
            return;
        }

        cerrandoAhora.current = true;
        setEnviando(true);
        setErrorPaso(null);

        try {
            await ck.enviarAhora();
        } catch {
            cerrandoAhora.current = false;
            setEnviando(false);

            return;
        }

        setQuiereCerrar(true);
    };

    useEffect(() => {
        if (!quiereCerrar) {
            return;
        }

        setQuiereCerrar(false);

        const soltar = (): void => {
            cerrandoAhora.current = false;
            setEnviando(false);
        };

        // Quedan marcas sin enviar (un lote rechazado no se confirma, useChecklist.ts:161-166): no se cierra y
        // sigue a la vista «No se pudieron guardar las marcas: …». Un error ANTERIOR de cerrar() con porEnviar 0
        // no bloquea: cerrar() lo limpia o lo reemplaza (useChecklist.ts:348-355).
        if (ck.porEnviar > 0) {
            soltar();

            return;
        }

        if (userId === null) {
            setErrorPaso('No hay sesión abierta.');
            soltar();

            return;
        }

        void (async () => {
            try {
                let enCola: number;

                try {
                    // cola.pendientes va un render atrasado: se cuenta la cola de verdad.
                    enCola = await contarMutaciones(userId);
                } catch {
                    enCola = 1;
                }

                const resultado = await ck.cerrar(enCola);

                // null: motivoParaNoCerrar ya quedó en ck.error. 'rechazada': su mensaje también.
                if (resultado !== null && resultado.estado !== 'rechazada') {
                    onCerrada(resultado.estado);
                }
            } catch {
                setErrorPaso('No se pudo enviar la revisión. Inténtalo de nuevo.');
            } finally {
                soltar();
            }
        })();
    }, [quiereCerrar, ck, userId, onCerrada]);
```

   - El principal de `<Asistente>` en este paso es
     `{texto: 'Enviar la revisión', onClick: () => void alEnviarLaRevision(), ocupado: enviando}` (`ocupado` deshabilita el botón),
     y su `error` es `errorPaso ?? ck.error`.
   - `onCerrada(estado)` en la página: `limpiar()` del borrador y pantalla final «Revisión lista» con
     `enviada` → «Revisión enviada.» o `encolada` → «Quedó guardada en el teléfono y se envía sola apenas vuelva la
     señal.».
   - `rechazada` o el motivo de `motivoParaNoCerrar` (`lib/inventario/checklist.ts`) llegan por `ck.error` y salen
     como alerta con su texto.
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
resumen; con `cola.pendientes` 2 sale «2 envíos esperando señal en el teléfono» y con 0 no sale; `motivoParaNoCerrar` sale como alerta; el paso se recupera al remontar; con `dir` en `lista` y sin estado
guardado, `abrirAuditoria` mockeada se llama UNA vez (control positivo); con `dir` en `fallo`, no se llama;
con `checklist` del servidor, «Atrás» en el paso 2 → `router.visit` (mockeado) se llama con `'/terreno/auditorias'`
y el borrador se borra; con `checklist` de la sala 10 (dirección 1) y `dir` en `lista` con
`direccionId` 2 → `router.visit('/terreno/auditorias')`, el borrador se borra y `abrirAuditoria` no se llamó; con
`checklist` de la sala 20 y un borrador guardado de la sala 10 en paso 3 → se muestra el paso 2 sin sobrantes;
con `checklist: null` y un borrador guardado en paso 2, se muestra el paso 1 y
`useChecklist` (mockeado) no se llamó;
«Enviar la revisión» cuando `enviarAhora` encola un lote (`contarMutaciones` → 1, `cola.pendientes` aún 0) → `cerrar`
recibe 1 y sale el motivo de no cerrar, sin mandar el cierre; un lote rechazado en `enviarAhora` (`ck.error` =
«No se pudieron guardar las marcas: X» y `ck.porEnviar` 1) → `cerrar` no se llama y la alerta muestra ese texto;
**doble clic**: con `enviarAhora` diferido, el botón queda deshabilitado y un segundo clic no llama otra vez a
`enviarAhora`; si `cerrar` lanza, sale «No se pudo enviar la revisión. Inténtalo de nuevo.» y el botón vuelve a
estar habilitado; **reintento tras un motivo**: un primer clic con `porEnviar` 0 y `cerrar` que deja `ck.error` = «Para cerrar
necesitas señal.» y devuelve null; un segundo clic, con `ck.error` todavía puesto y `porEnviar` 0 → `cerrar` se
llama otra vez (2 llamadas en total); `cerrar` → `enviada` → «Revisión enviada.» y la clave
`terreno.asistente.7.sala` ya no está en `localStorage`; bajo `<StrictMode>`,
`abrirAuditoria` se llama una sola vez.

Verificación de la Tarea 6:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes-ui 6 --rojo 'npx vitest run resources/js/terreno/pages/Terreno/Inventario/Checklist.test.tsx resources/js/terreno/lib/asistentes/sala.test.ts'`
- verde: `bash "$S/verificar.sh" terreno-asistentes-ui 6 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit; npm run build'`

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
pruebas no es válida')`; (3) `request.delete('/api/v1/direccion-de-trabajo', …)` / `request.put('/api/v1/direccion-de-trabajo', { data: { direccion_id: id }, … })` con `Accept:
application/json` y `X-XSRF-TOKEN: decodeURIComponent(valor)`; (4) `expect(respuesta.status()).toBe(204)`.
**Tope de escrituras:** `PUT` y `DELETE` de la dirección comparten `throttle:api-inventario-escritura`
(`routes/api.php:119-122`) con el alta y la verificación: 30 por minuto por cuenta
(`config/inventario.php:152`, `limite_escritura_por_minuto`; `routes/api.php:82-90`), y todos los specs corren con la
misma sesión. Por eso el helper NUNCA escribe si no hace falta: `direccionActual(request)` lee
`GET /api/v1/bootstrap` (tope de lectura, 120 por minuto, `config/inventario.php:151`) y devuelve
`direccion_de_trabajo_id` (número o null); `fijarDireccion(request, id)` sale sin escribir si ya es `id`, y
`olvidarDireccion(request)` sale sin escribir si ya es null. Los pasos (1)–(4) de arriba (cookie XSRF y escritura)
corren solo cuando hay que escribir. `direccionParaPruebas` se memoriza por archivo: un `Map` de módulo con clave
`codigo ?? recintoId ?? ''` guarda el id ya resuelto, así que la resolución (que sí puede escribir) ocurre una vez
por archivo y no en cada test. Al resolver, primero llama a `olvidarDireccion` (el bootstrap acotado escondería
otras direcciones) y después: con `codigo`, `GET /api/v1/activos/lookup?q=<codigo>` → `activos[0].direccion_id` (`ActivoData.php:33`);
con `recintoId`, `GET /api/v1/bootstrap` → el `direccion_id` de ese recinto; sin nada, `direcciones[0].id`; si no
encuentra, lanza. Así no hace falta ninguna variable de entorno nueva y los tests que hoy corren sin variables en el
CI siguen corriendo. Cada test elige su estado en su `beforeEach` (`fijarDireccion(request, await
direccionParaPruebas(request, …))` u `olvidarDireccion(request)`), que con lo anterior solo escribe cuando el
estado cambia (en la práctica: una vez por archivo y una por cada test de departamento); no hay `afterAll`. El
helper exporta `escriturasHechas()` (un contador de módulo que suma 1 por cada `PUT`/`DELETE` enviado), y el spec
de asistentes afirma que dos `fijarDireccion` seguidos con el mismo id suben ese contador como mucho en 1. Un contexto nuevo no trae IndexedDB del
setup, así que la dirección local parte vacía: con `fijarDireccion` el hook la adopta (`adoptar`). Cada caso con `colorScheme: 'dark'` y con `'light'` (la app es siempre oscura: el caso claro comprueba
que no cambia nada y deja su captura). **La bienvenida no tapa lo que se mide:** el `storageState` del setup no
trae `terreno.bienvenida.vista`, porque el setup nunca pasa por `/terreno` (`auth.setup.ts:14-63`). Por eso todo test
de este archivo, salvo los dos de la bienvenida, hace en su `beforeEach`
`await page.addInitScript(() => localStorage.setItem('terreno.bienvenida.vista', '1'))`.
- Bienvenida (sin el `addInitScript`): en `/terreno` se abre; axe sobre el `<dialog>` abierto, con cero violaciones;
  `Escape` la cierra; al recargar ya no se abre.
- axe (`@axe-core/playwright`, `e2e/package.json:16`, obligatorio) con `wcag2a/wcag2aa/wcag21aa/wcag22aa` y cero
  violaciones en: el inicio, el paso 1 de cada asistente (con `fijarDireccion`), el paso de departamento (tras
  `olvidarDireccion`) y el error de validación visible.
- Teclado (con `fijarDireccion` en el `beforeEach`, para que el alta abra en «Paso 1 de 6» y no en el paso
  antepuesto): en el asistente de alta, `Tab` llega a una opción de tipo, `Enter` la elige, `Tab` llega a «Siguiente» y
  `Enter` avanza a «Paso 2 de 6». El foco queda en el `h2` del paso nuevo.
- Cuenta general, tras `olvidarDireccion`: aparece el paso antepuesto, elige un departamento (`PUT` 204) y el
  asistente sigue en el paso 1 normal.
- Escanear con un código de otra dirección (de los datos que ya siembra el E2E; si no hay otra dirección, se anota y
  se salta): aparece el texto de «Ajeno» y no se avanza.
- Ningún error de CSP en la consola (`page.on('console')`, filtrando `Content Security Policy`).
- Capturas con `testInfo.outputPath(...)`: el inicio, el paso 1 de cada asistente, un error y la pantalla «Listo».
- `terreno-inventario.spec.ts` y `terreno-checklist.spec.ts` se adaptan. El test de
  `terreno-inventario.spec.ts:13-23` sigue este flujo exacto: escribir `codigo` en «Código o serial» y «Buscar» →
  «Paso 2 de 4» con el código en la tarjeta → «Sí, es este» → en el paso 3, «Ver la ficha completa» y «Seguir» →
  conserva sus aserciones de URL `/terreno/activos/${codigo}` y `heading` de nivel 1 con `codigo`. Un comentario del
  spec deja dicho que ahora registra una verificación real en la base del stack, como ya hace
  `terreno-checklist.spec.ts:7`. El checklist sigue entrando por `/terreno/auditorias/${recinto}`, que ahora abre
  el paso 2 del asistente. En `terreno-inventario.spec.ts`, cada test fija en su `beforeEach` la
  dirección de `E2E_CODIGO_ACTIVO` si existe, o `direccionParaPruebas(request)` si no: los tres tests sin variables
  (axe, 44×44, teclado; `terreno-inventario.spec.ts:33-66`) siguen corriendo en el CI con la etiqueta «Código o
  serial». En `terreno-checklist.spec.ts`, el `beforeEach` fija la dirección de `E2E_RECINTO_ID` (con
  `{recintoId}`); la lista de `TarjetaActivoEsperado` sigue en el paso 2, así que sus grupos «Resultado de MUNG-…»
  y sus pruebas de marcado y teclado no cambian. Cambian solo tres cosas:
  - se quita el clic en «Empezar el checklist» (ahora abre solo) y se espera al primer grupo;
  - en los dos specs, el test de 44×44 (`terreno-inventario.spec.ts:41-51`, `terreno-checklist.spec.ts:62-70`)
    afirma además que midió más de cero controles, antes de `expect(chicos).toEqual([])`; el selector `main …` no
    cambia, porque el pie del asistente está dentro de `<main>`;
  - `:39` (`/^Revisados \d+ de \d+$/`, texto de `ResumenChecklist`, que ya no se pinta) cambia, y `:33` elige el
    primer grupo SIN ningún botón con `aria-pressed="true"` (la auditoría puede venir retomada y `retries: 1`,
    `e2e/playwright.config.ts:13`): se lee «Vistos» antes del clic y se afirma que sube en 1. Si todos los grupos
    ya estaban marcados, se usa el primero y se afirma «Vistos» `>= 1` y `aria-pressed="true"` en «Presente»;
  - `:50` y `:53` (`/envíos? esperando señal en el teléfono$/`) no cambian, porque el paso 2 pinta ese mismo texto
    con `cola.pendientes`.

Verificación de la Tarea 7:
- `--rojo`: `bash "$S/verificar.sh" terreno-asistentes-ui 7 --rojo 'test -f e2e/tests/terreno-asistentes.spec.ts && test -f e2e/tests/support/direccionDeTrabajo.ts'`
- verde: `bash "$S/verificar.sh" terreno-asistentes-ui 7 'set -e; test -f e2e/tests/terreno-asistentes.spec.ts; test -f e2e/tests/support/direccionDeTrabajo.ts; npm --prefix e2e run typecheck'`

## Verificación final
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- `bash "$S/verificar.sh" terreno-asistentes-ui final 'set -e; npx vitest run; npx tsc --noEmit; npm run build'`
- `bash "$S/verificar.sh" terreno-asistentes-ui final 'red-team-fuzzer .'`
- `bash "$S/verificar.sh" terreno-asistentes-ui final 'universal-pattern-detector --with-semgrep .'`
- El arquitecto corre los tests de base afectados con
  `bash "$S/verificar.sh" terreno-asistentes-ui final 'tools/dev/test-aislado.sh asistentes_ui tests/Feature/Terreno tests/Feature/IngresoDelAuditorDeTerrenoTest.php tests/Feature/Seguridad/Predespliegue tests/Feature/Inventario/Api'`
  (misma regla de fallo de entorno), empuja, abre el PR a `develop`, corre `ci-github.sh`, lee el E2E en el paso
  `resto` y hace la verificación en vivo (chrome-devtools: escritorio y móvil, teclado completo).
- Si un test existente queda rojo, se hace un replan; el constructor no lo edita fuera de la regla de tests
  existentes.

## Fuera de alcance
- El contrato de la dirección de trabajo (tipo, `PUT`, IndexedDB, precondiciones, compuerta de la cola): es
  `terreno-direccion-cliente`.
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

## Riesgos conocidos de la ronda 13
Las siete objeciones [FONDO] de `critica-otra-casa.md` (ronda 13) y cómo quedan. El constructor (Codex, desde el
10-dic) escribe PRIMERO, en el `--rojo` de su tarea, el test indicado en cada una.
1. **Los `beforeEach` de los E2E agotan el tope de 30 escrituras/min (429).** Resuelta: el helper lee
   `GET /api/v1/bootstrap` (tope de lectura 120/min) y solo escribe si el estado difiere; la resolución del id se
   memoriza por archivo. Abierto: el tope real solo se ve con el stack del E2E, que no corre en local. Test primero
   (Tarea 7): dos `fijarDireccion` seguidos con el mismo id suben `escriturasHechas()` como mucho en 1.
2. **Botón de cierre de la sala sin `ocupado` durante `enviarAhora` o trabado en `ocupado`.** Resuelta: estado
   `enviando` con el ref solo como candado, liberado en todos los caminos (`soltar`). Test primero (Tarea 6):
   «doble clic» (segundo clic sin efecto; tras un `cerrar` que lanza, el botón vuelve a estar habilitado).
3. **El borrador de una sala se aplica a otra del mismo departamento.** Resuelta: con `checklist !== null`, el
   `validar` de Sala exige `datos.recintoId === checklist.recinto.id`. Test primero (Tarea 6): borrador de la sala 10
   en paso 3 y `checklist` de la sala 20 → paso 2 sin sobrantes.
4. **Sala abierta sin dirección y se elige otro departamento → 422 permanente.** Resuelta: si
   `dir.direccionId !== checklist.direccion.id`, no se monta `useChecklist`, se limpia el borrador y se navega al
   paso 1. Test primero (Tarea 6): sala 10 de la dirección 1 con `dir` en `lista` 2 → `router.visit('/terreno/auditorias')`
   y `abrirAuditoria` no se llamó.
5. **Escanear: código en el índice con `consultarActivo` → null avanza igual.** Resuelta: null muestra «Ajeno» y no
   avanza; solo una excepción avanza con el código solo. Test primero (Tarea 4): «código en el índice con red y
   `consultarActivo` → null».
6. **«Tienes 0 registros esperando señal».** Resuelta: con `'bloqueada'` y `pendientes <= 0` el texto va sin
   número. Test primero (Tarea 3): `'bloqueada'` con `pendientes: 0` nunca muestra «0 registros».
7. **`Inicio.tsx` lee `localStorage` sin `try/catch`.** Resuelta: lectura en `try/catch`, que con error da
   `bienvenidaInicial = false`. Test primero (Tarea 2): con `localStorage.getItem` que lanza (`vi.spyOn`), `Inicio`
   renderiza y el diálogo no se abre.

PLAN_LISTO
