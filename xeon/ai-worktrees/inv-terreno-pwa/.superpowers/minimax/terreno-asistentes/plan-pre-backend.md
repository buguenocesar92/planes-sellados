# terreno-asistentes: el inventario de terreno como asistentes paso a paso

## Diagnóstico
César aprobó el 6-dic (vía CEREBRO) el diseño del artifact `LPxKQQS6heV7q7ZGmHN5oE`, **tal cual**. La copia está en
`.superpowers/minimax/terreno-asistentes/diseno/*.dc.html`:
- `Main` (inicio), `Onboarding` (bienvenida de 4 pasos) y `Departamento` (paso previo de la cuenta general);
- `Escanear` (4 pasos) y `Ajeno` (código fuera de tu departamento);
- `Alta` (6 pasos) y `Sala` (4 pasos).
Cita de César: «si alguien recibe la aplicación así, no va a entender nada de lo que tiene que hacer».

Hay que leer los `.dc.html` antes de escribir JSX. Los textos, el orden de los pasos, los botones y los mensajes de
error salen **literales** de ahí. La lógica del `<script type="text/x-dc">` de cada uno es la del prototipo, no
código de producción: el comportamiento real lo define este plan.

Estado actual (base: rama `feature/terreno-asistentes`, que incluye la PWA aprobada y el plan backend
`terreno-direccion-trabajo`):
- `/terreno` (`routes/terreno.php:222`) pinta el escáner del padrón (`terreno.escaner`). El inventario está en
  `/terreno/activos/escanear`, `/terreno/activos/nuevo`, `/terreno/activos/{codigo}` y `/terreno/auditorias/{recinto}`,
  en pantallas con todo junto: `Inventario/Escanear.tsx` (lector, resultado, pendientes y encabezado de ronda en una
  sola página), `Captura.tsx` con `FormularioDeCaptura`, `Activo.tsx` con `AccionesDelActivo` (verificar con estado
  y trasladar, los dos por `rutaVerificar`) y `Checklist.tsx`.
- Piezas que se reutilizan **sin reescribir su lógica**:
  - `LectorDeCodigos` (`alLeer`, con entrada manual) y `resolverLectura`/`consultarLookup`;
  - `useColaInventario` (`enviar`, `pendientes`, `sinConexion` y `rechazadas`; cola offline idempotente por `client_uuid`);
  - `useInventarioLocal` (`bootstrap` y `ronda`, con `fijarRonda`);
  - `FormularioDeCaptura` y `lib/inventario/captura.ts` (foto y alta);
  - `lib/inventario/checklist.ts` (marcar, resumir, armar lotes y `leerEstadoGuardado`, que ya persiste);
  - `AccionesDelActivo` (estado, situación y traslado).
- Backend nuevo, del plan `terreno-direccion-trabajo`:
  - `PUT /api/v1/direccion-de-trabajo {direccion_id}` → 204, solo para la cuenta general; `DELETE` la olvida;
  - `bootstrap.direccion_de_trabajo_id`;
  - la prop compartida `inventario.direccion` en modo `ronda` = la dirección elegida;
  - lo de otra dirección responde 404 igual que lo inexistente.
- `resources/css/terreno.css` no importa DM Sans (`@fontsource-variable/dm-sans` está en `package.json:24`).

## Datos de cliente: no
No hay datos nuevos de personas. El borrador del asistente guarda en `localStorage` solo el paso y los campos
técnicos del equipo (tipo, marca, modelo, serie, recinto): nada de personas. La foto no se guarda ahí.

## Patrones de diseño (Refactoring Guru)
**Sí: State, liviano.** Cada asistente es una máquina de pasos con reglas de avance (validar → siguiente) y de
retroceso. Va como una función pura `reducirAsistente(estado, accion)` por flujo, probada con Vitest sin DOM.
No hay clases ni jerarquía.

## Docker permitido
No.

## Reglas del constructor
- Rutas permitidas:
  - `routes/terreno.php`, `app/Http/Controllers/Terreno/InicioController.php` (nuevo) y `app/Models/User.php` (solo
    `homePath`);
  - `resources/css/terreno.css`;
  - `resources/js/terreno/components/marca/*`, `components/asistente/*`, `components/Bienvenida.tsx` y
    `components/CascaraTerreno.tsx` (todos con sus tests);
  - `resources/js/terreno/pages/Terreno/Inicio.tsx` y `pages/Terreno/Inventario/{Escanear,Captura,Checklist,Activo}.tsx`
    (con sus tests);
  - `resources/js/terreno/lib/asistentes/*` (nuevo) y `resources/js/terreno/lib/seccionActual.ts` con su test;
  - `tests/Feature/IngresoDelAuditorDeTerrenoTest.php`, `tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php`
    y `tests/Feature/Terreno/InicioDeTerrenoTest.php` (nuevo);
  - `e2e/tests/terreno-asistentes.spec.ts` (nuevo).
- No cambia ninguna lógica de la cola, la API, el lector, el OCR, la foto ni el checklist: se componen.
- Los tests existentes siguen verdes. Si alguno busca un texto o una estructura que el asistente reemplaza, se puede
  **actualizar solo ese test**, y cada caso cambiado se anota en el reporte con el porqué. Ninguno se borra. Ninguno se
  debilita a `toBeTruthy` ni a algo equivalente.
- Sin dependencias nuevas.
- Sin hex en TSX: los colores van por `--muni-*` o por variables nuevas en `terreno.css`; la franja de 7 colores va
  como variables CSS.
- Sin `style=` en JSX, salvo el ancho de la barra de progreso, y solo como `style={{ width: \`${n}%\` }}`. Con la CSP
  de terreno, eso es un atributo del DOM y no un `<style>` inline; confirmarlo en el E2E sin errores de CSP en
  consola. Si da error, usar un `<progress>` nativo con estilo.
- Sin `dangerouslySetInnerHTML`.
- Áreas táctiles de 56 px o más en botones y opciones; el botón principal mide 60 px.
- Prohibido: Docker, carga-segura, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa de
  Pest, Playwright local, push y `claude-arquitecto.sh`. No editar `verificacion.txt` ni el plan. No leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks y sin
  atribución a una IA. Un hook que bloquea va a `bloqueo.md` y se para ahí.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: el inicio en `/terreno` y la marca
- Rutas:
  - `GET /terreno` → `InicioController` (`terreno.inicio`, invocable, `Inertia::render('Terreno/Inicio')`), en el
    grupo `mfa` y **fuera** de `can:usar-padron`;
  - el escáner del padrón se muda a `GET /terreno/visitas/escaner` y **conserva** el nombre `terreno.escaner`;
  - `User::homePath()` → `terreno.inicio`;
  - `seccionActual`: `/terreno` → `'inicio'` y `/terreno/visitas/escaner` → `'escanear'`.
- `terreno.css`:
  - `@import '@fontsource-variable/dm-sans';`;
  - las variables `--gob-petroleo: #00404c`, `--gob-on-petroleo: #e8f1f2` y `--gob-stripe-1..7`;
  - la clase `.gob-stripe` (5 px, siete tramos iguales con cortes duros).
- `components/marca/GobBar.tsx`: fondo petróleo, `<img src="/icons/terreno-192.png" alt="" width="32" height="32">`,
  «Municipalidad de Graneros» en pequeño, el título de la tarea en negrita y, a la derecha, la acción que le pase
  quien la usa («Salir» en los asistentes); termina con `.gob-stripe` `aria-hidden`.
- `CascaraTerreno`:
  - usa `GobBar`;
  - el «?» conserva `data-tour="terreno-ayuda"`, pierde `data-terreno-tour`, abre la `Bienvenida`, lleva
    `aria-haspopup="dialog"` y `aria-label="Cómo funciona la app"`;
  - la nav suma «Inicio» primero;
  - todo lo demás (enlaces, `data-tour`, tiempo real, salir) se mantiene.
- `Bienvenida.tsx`:
  - `<dialog>` nativo con `showModal()`, titulado «Bienvenida a terreno»;
  - los 4 pasos con los textos literales de `diseno/Onboarding.dc.html`, en su versión ACTUAL: «Todo va paso a paso»
    y «Solo tu departamento»;
  - «Paso N de 4» con `aria-live="polite"`, «Atrás», «Siguiente», «Empezar» y «Saltar»;
  - al cerrar (Empezar, Saltar o `Esc`) escribe `localStorage['terreno.bienvenida.vista']='1'` dentro de
    `try/catch` y devuelve el foco a quien la abrió;
  - en el paso 4, solo con la URL `/terreno/visitas/escaner`, un botón «Ver el recorrido de esta pantalla» con
    `data-terreno-tour`;
  - sin transiciones con `prefers-reduced-motion`.
- `Inicio.tsx`, según `diseno/Main.dc.html`:
  - «¿Qué vas a hacer hoy?»;
  - la línea «Departamento: **{nombre}** · cambiar». El nombre sale de `inventario.direccion`. Sin dirección (cuenta
    general que aún no elige): «Aún no eliges departamento · elegir». «cambiar»/«elegir» abre el paso de
    departamento (Tarea 2). El encargado no ve «cambiar», porque su dirección es fija;
  - tres acciones grandes: «Escanear un activo» (ámbar) → `terreno.activos.escanear`; «Registrar un activo nuevo» →
    `terreno.activos.nuevo`, solo si `inventario.puedeCrear`; «Revisar una sala» → el asistente de sala (Tarea 5).
    Las tres solo con `inventario.modo` no nulo;
  - con `modo` null (solo padrón): una acción «Registrar una visita» → `terreno.escaner`;
  - el aviso «**N registros esperando señal.** Se envían solos cuando vuelva internet.» solo si
    `useColaInventario().pendientes > 0`, con `role="status"` y el singular con 1;
  - «Lo que registré hoy» no se pinta (Fuera de alcance);
  - la bienvenida se abre sola si falta la clave.

Tests:
- `tests/Feature/Terreno/InicioDeTerrenoTest.php`:
  - auditor con segundo factor: `/terreno` → 200 y componente `Terreno/Inicio`;
  - `/terreno/visitas/escaner` → 200 y `Terreno/Escaner`;
  - `route('terreno.escaner', absolute:false) === '/terreno/visitas/escaner'`;
  - sin segundo factor, `/terreno` redirige igual que `/terreno/activos/escanear`;
  - invitado → login.
- `IngresoDelAuditorDeTerrenoTest`: `terreno.escaner` pasa a `terreno.inicio` en `:37`, `:49` y `:57`.
- `RutasDelPadronExigenRolTest:65`: `terreno.inicio` se suma a la lista sin `can:usar-padron`.
- Vitest:
  - `seccionActual`, con los casos nuevos;
  - `CascaraTerreno`: escudo `alt=""`, `.gob-stripe` `aria-hidden`, «Inicio» con `aria-current` en `/terreno`, el
    «?» sin `data-terreno-tour` y el diálogo al pulsarlo;
  - `Bienvenida`: navegación, cierre por los tres caminos con la clave escrita, foco devuelto, el botón del recorrido
    solo en `/terreno/visitas/escaner` y títulos literales. Stub de `showModal`/`close` si jsdom no los trae;
  - `Inicio`: ronda con `puedeCrear` muestra las tres acciones en orden; sin `puedeCrear`, sin «Registrar»; `modo`
    null, solo «Registrar una visita» con `href` `/terreno/visitas/escaner`; pendientes 0, 1 y 2; departamento con
    nombre y «cambiar»; general sin dirección, «elegir»; encargado, sin «cambiar»; bienvenida automática según la
    clave.

Verificación de la Tarea 1 (`--rojo`, después verde):
`bash -c 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit; ./vendor/bin/pint --test app routes tests/Feature/Terreno/InicioDeTerrenoTest.php'`
(Los tests de Feature con base corren en GitHub: se anotan en el reporte y no se levanta ninguna base.)

## Tarea 2: el marco del asistente y el paso de departamento
- `components/asistente/Asistente.tsx`, el marco común:
  - props: `tarea`, `pasos: string[]`, `paso`, `principal: {texto, onClick, ocupado?}`, `onAtras`, `error?: string | null`,
    `children` y `aviso?: ReactNode`;
  - pinta `GobBar` con la `tarea` y «Salir» (enlace a `terreno.inicio`);
  - «Paso X de N · {nombre del paso}» en un `<p aria-live="polite">`, con barra de progreso (`role="progressbar"`
    y `aria-valuenow/min/max`);
  - el cuerpo;
  - el error en `<p role="alert">`, con la clase de error del diseño, **dentro** del cuerpo y antes del pie;
  - el pie fijo con «Atrás» (siempre visible, también en el paso 1, donde vuelve al inicio) y el botón principal;
  - al cambiar de paso, el foco va al `<h1>` del paso (`tabIndex={-1}`).
- `lib/asistentes/borrador.ts`:
  - `useBorrador<T>(clave, inicial)` guarda `{paso, datos}` en `localStorage['terreno.asistente.'+clave]` en cada
    cambio y lo recupera al montar, dentro de `try/catch` y validando la forma (si no calza, `inicial`);
  - `limpiar()` lo borra al terminar o al salir.
  - Con esto, si la app se cierra o se cae la señal, el asistente vuelve al mismo paso.
- `components/asistente/PasoDepartamento.tsx` (según `diseno/Departamento.dc.html`):
  - lista de opciones grandes con `bootstrap.direcciones`, una por botón con `aria-pressed`;
  - sin elección + «Seguir» → «Elige un departamento para seguir.»;
  - al seguir hace `PUT /api/v1/direccion-de-trabajo` con el `fetch` y el CSRF que ya usa `lib/inventario/apiInventario.ts`;
  - si responde 204: `router.reload({ only: ['inventario'] })`, vuelve a pedir el bootstrap (la función de
    `useInventarioLocal` que ya lo hace) y sigue;
  - sin red: «Necesitas señal para elegir el departamento. Acércate a una ventana o sal al pasillo.»;
  - si responde otra cosa: «No pudimos guardar el departamento. Inténtalo de nuevo.».
- Regla de los tres asistentes: si `inventario.modo === 'ronda'` y `inventario.direccion` es null, el asistente
  **antepone** el paso «Elegir el departamento», y N pasa a ser N+1 (Escanear «Paso 1 de 5»). El encargado nunca lo ve.
  «cambiar» en el inicio abre una pantalla con solo este paso (ruta de cliente o modal; elegir la más simple) y al
  terminar vuelve al inicio.
- Tests (Vitest):
  - `Asistente`: «Paso 2 de 4 · X» se muestra; «Atrás» existe en el paso 1; el error sale con `role="alert"`; el foco
    va al `h1` al cambiar de paso; `progressbar` con `aria-valuenow`;
  - `borrador`: guarda y recupera, ignora un JSON corrupto y `limpiar` borra;
  - `PasoDepartamento`: error sin elección; 204 recarga y avanza; sin red muestra el texto; 500 muestra el texto;
  - la regla del paso antepuesto: general sin dirección → 5 pasos en Escanear; encargado → 4.

Verificación de la Tarea 2: `bash -c 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 3: asistente «Escanear un activo» (`/terreno/activos/escanear`, 4 pasos)
Reescribe `Inventario/Escanear.tsx` como asistente, según `diseno/Escanear.dc.html`:
1. **Apuntar al código:** `LectorDeCodigos`; la entrada manual dice «¿No se lee? Escribe el número de la etiqueta».
   Al leer: `resolverLectura` con el índice del bootstrap. Si hay un activo, pasa al 2. Si no, se queda con el
   error correspondiente:
   - el servidor responde 404 o el índice no tiene el código → **el texto de `diseno/Ajeno.dc.html`**: «Este código
     no está en {departamento}, tu departamento.» y «Solo puedes trabajar con equipos de tu departamento. Revisa que
     el número esté bien escrito. Si el equipo es de otro departamento, avísale a Inventario.». Es el MISMO texto
     para un código inexistente y para uno ajeno: no hay ninguna rama que los distinga. Si no hay nombre de
     departamento (general sin acotar), «Este código no está en el inventario.» y la segunda frase;
   - sin red y sin índice: «Sin señal no podemos buscar este código. Inténtalo cuando vuelva la señal.».
2. **Confirmar el equipo:** la tarjeta con el código en `font-mono`, el tipo, marca y modelo, y «Debería estar en:
   {recinto}», sacados de lo que ya devuelve el lookup o el índice (no se agregan campos a la API; si un dato no
   viene, la línea no se pinta). Botón principal «Sí, es este»: envía la verificación con
   `cola.enviar({ruta: rutaVerificar(codigo), cuerpo: {client_uuid}})`, que funciona sin señal. «Atrás» vuelve al 1.
3. **Qué hacer:** cuatro opciones con `aria-pressed`: «Nada más, está bien», «Ver la ficha completa», «Cambió de
   lugar» y «Reportar un problema». Sin elección + «Seguir» → «Elige una opción para seguir.».
   - «Ver la ficha» navega a `terreno.activos.ver` y el asistente se limpia.
   - «Cambió de lugar» muestra debajo la lista de recintos del bootstrap y envía con `recinto_id`, igual que
     `AccionesDelActivo.trasladar`. Si no se elige recinto: «Elige dónde está ahora.».
   - «Reportar un problema» muestra los estados del bootstrap como opciones grandes y un campo «¿Qué le pasa?»
     (observación, opcional), y envía igual que `AccionesDelActivo.verificar`. Si no se elige estado: «Elige cómo
     está el equipo.».
4. **Listo:** el ícono de éxito, «Listo, quedó registrado» y el resumen según la acción. Si el envío quedó en la
   cola: «Si no tienes señal, queda guardado en el teléfono y se envía solo cuando vuelva.». Si fue rechazado: el
   mensaje de la cola en `role="alert"`. Principal: «Escanear otro equipo» (vuelve al 1 y limpia); «Atrás» vuelve al 3.

Lógica de pasos en `lib/asistentes/escanear.ts` (`reducirEscanear`, pura) con su test: avances, retrocesos,
validaciones y limpieza.

Tests de la página (Vitest, con `consultarLookup`, `useColaInventario` y `usePage` mockeados):
- código válido → el paso 2 muestra el código;
- 404 → el texto de «Ajeno» con el nombre del departamento;
- código inexistente en el índice sin red → el MISMO texto: comparar los dos `textContent` del alert, que deben ser
  idénticos;
- «Sí, es este» llama a `enviar` con `rutaVerificar`;
- el paso 3 sin elección muestra el error;
- «Cambió de lugar» envía `recinto_id`;
- el borrador recupera el paso 3 al remontar.

Verificación de la Tarea 3: `bash -c 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 4: asistente «Registrar un activo nuevo» (`/terreno/activos/nuevo`, 6 pasos)
Reescribe `Inventario/Captura.tsx` como asistente, según `diseno/Alta.dc.html`, usando `lib/inventario/captura.ts` y
las partes de `FormularioDeCaptura` que se puedan componer (si no se pueden partir sin cambiar su lógica, se
reemplaza su uso en esta página y el componente queda sin cambios):
1. **Tipo:** grilla 2×N de botones con ícono, sacada de las categorías y tipos del `catalogo` del bootstrap (los seis
   íconos del diseño para los tipos que calcen por nombre; el resto, un ícono genérico). Sin elección: «Elige un tipo
   de equipo para seguir.».
2. **Marca y modelo:** dos campos con su label. Botón «No tiene marca visible», que marca los dos como vacíos y
   sigue. Sin las dos cosas: «Escribe la marca o toca “No tiene marca visible”.».
3. **Serie:** «Escanear la serie» (usa `LectorDeCodigos` u OCR, como ya hace la captura), el campo «O escríbela aquí»
   y «No tiene número de serie». Validación análoga.
4. **Ubicación:** los recintos del bootstrap, ya acotados a la dirección de trabajo, como opciones. Sin elección:
   «Elige dónde está el equipo para seguir.».
5. **Foto:** la cámara y la compresión de `captura.ts` y `fotoInventario.ts`; «Repetir la foto». Sin foto: «Falta la
   foto. Toca el botón redondo para sacarla.». La foto vive en memoria y en el mecanismo que ya use la captura, nunca
   en `localStorage`. Si el borrador se recupera en el paso 6 sin foto, vuelve al 5 con ese error.
6. **Revisar y confirmar:** filas Tipo, Marca y modelo, Número de serie, Ubicación y Foto, cada una con «Cambiar», que
   salta a su paso. Principal «Registrar el equipo»: el envío por la cola, como hoy. Al terminar, «Equipo
   registrado», «Su código es **{código}**. Pégale la etiqueta con ese número.» y «Registrar otro equipo». Si quedó
   en la cola: «Quedó guardado en el teléfono; el código llega cuando vuelva la señal.».

`lib/asistentes/alta.ts` (`reducirAlta`, pura) con su test. Tests de la página: validación de cada paso, «Cambiar»
salta al paso, el envío llama a la cola con los campos y el borrador no guarda la foto (inspeccionar
`localStorage`).

Verificación de la Tarea 4: `bash -c 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit'`

## Tarea 5: asistente «Revisar una sala» (4 pasos)
Ruta nueva: `GET /terreno/auditorias` (`terreno.auditorias.asistente`), que pinta `Inventario/Checklist` sin recinto.
La ruta existente `/terreno/auditorias/{recinto}` sigue abriendo el asistente directo en el paso 2 con ese recinto.
La autorización y el 404 de esa ruta no cambian. En `routes/terreno.php`, la nueva va con el mismo middleware que
`auditorias.checklist`, y `InicioDeTerrenoTest` suma: auditor → 200 en `/terreno/auditorias`.
Se permite tocar `ChecklistDeSalaController`, solo para aceptar el recinto como opcional, y su test existente,
solo para sumar el caso sin recinto.
1. **Elegir la sala:** los recintos del bootstrap, con «N equipos en la lista» si el dato está disponible sin una
   API nueva (si no, sin bajada). Sin elección: «Elige la sala para seguir.». Al seguir, abre o retoma la auditoría
   con el POST que ya usa `Checklist.tsx`.
2. **Escanear cada equipo:** `LectorDeCodigos` en modo continuo, más dos contadores grandes, «Vistos» y «Faltan»,
   calculados con `resumir()` de `checklist.ts`. El último leído se muestra debajo. Un código que no está en la lista
   cuenta como **sobrante**, con la lógica que ya tenga el checklist; si no la tiene, se lista solo en el resumen
   local y no se envía. Si `cola.sinConexion`: la nota «**Sin señal.** Tu avance queda guardado en el teléfono.
   Puedes seguir escaneando.» con `role="status"`. Principal: «Terminé de recorrer la sala».
3. **Resumen:** «Faltan N», con la lista de código y nombre; «Sobra N (no estaba en la lista)»; «Seguir escaneando»
   vuelve al 2. Principal: «Seguir».
4. **Enviar:** sala, vistos de total, faltan y sobran. Principal «Enviar la revisión»: los lotes y el cierre con las
   funciones que ya existen (`armarLote`, `mutacionDeLote` y el cierre de `apiInventario`), respetando
   `motivoParaNoCerrar`, cuyo texto se muestra en `role="alert"` si impide cerrar. Al terminar: «Revisión lista» y
   «Quedó guardada en el teléfono y se envía sola apenas vuelva la señal.» si quedó en la cola, o «Revisión enviada.»
   si salió.
El progreso del checklist ya persiste (`leerEstadoGuardado`); el borrador del asistente guarda además el paso y el
recinto.
Los tests existentes de `Checklist.test.tsx` y de `lib/inventario/checklist*` siguen verdes (los de la página pueden
actualizarse según la regla de arriba).
Tests nuevos: sin sala muestra el error; los contadores cambian al leer; un sobrante aparece en el resumen;
`motivoParaNoCerrar` sale como alerta; el paso se recupera al remontar.

Verificación de la Tarea 5: `bash -c 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit; npm run build; ./vendor/bin/pint --test app routes tests'`

## Tarea 6: E2E
`e2e/tests/terreno-asistentes.spec.ts`, con el login y el segundo factor de `terreno-inventario.spec.ts`, en
`Pixel 7`. Correr cada caso con `colorScheme: 'dark'` y también con `'light'` (la app es siempre oscura: el caso
claro comprueba que no cambia nada y deja su captura):
- `/terreno`: la bienvenida se abre; `Escape` la cierra; al recargar ya no se abre.
- axe (`@axe-core/playwright`, si ya está en `e2e/package.json`; si no, se anota y se omite) con
  `wcag2a/wcag2aa/wcag21aa/wcag22aa` y cero violaciones en: el inicio, el paso 1 de cada asistente y el error de
  validación visible.
- Teclado: en el asistente de alta, `Tab` llega a una opción de tipo, `Enter` la elige, `Tab` llega a «Siguiente» y
  `Enter` avanza a «Paso 2 de 6». El foco queda en el `h1` del paso nuevo.
- Escanear con un código de otra dirección (los datos que ya siembra el E2E; si no hay otra dirección, se anota y se
  salta): aparece el texto de «Ajeno» y no se avanza.
- Ningún error de CSP en la consola (`page.on('console')`, filtrando `Content Security Policy`).
- Capturas `testInfo.outputPath(...)` de: el inicio, el paso 1 de cada asistente, un error y la pantalla «Listo».
Verificación de la Tarea 6: el typecheck de `e2e` que se usó en `terreno-pwa` (mirar su `verificacion.txt`).

## Correcciones r1 (crítica de Opus; MANDAN sobre el texto anterior)
0. **Precondición** (antes de la Tarea 1): `git log --oneline | grep -i "direcci"` muestra los commits del plan
   `terreno-direccion-trabajo` y `php artisan route:list --name=direccion-de-trabajo` lista `fijar` y `olvidar`. Si
   falta algo, se escribe `bloqueo.md` y se para ahí.
1. Escanear, paso 1:
   - si `resolverLectura` da `tipo==='activo' && !enIndice`:
     - con señal, llamar a `consultarActivo(codigo)` (punto 5): `null` → texto «Ajeno»; si lanza → «Sin señal…»;
     - sin señal y con bootstrap → «Ajeno»;
     - sin señal y sin bootstrap → «Sin señal…»;
   - si `enIndice` y hay señal: `consultarActivo` para llenar la tarjeta (si falla, la tarjeta muestra solo el
     código).
   - Test: un `MUNG-` que no está en el índice, sin red y con bootstrap → el texto Ajeno; un 404 con red → el MISMO
     `textContent`.
2. Todo `cola.enviar` de los asistentes lleva un `client_uuid: uuidV4()` nuevo y una `descripcion` («Verificación de
   X», «Traslado de X», «Reporte de X», «Alta de 1 × T»). El test afirma `toHaveBeenCalledWith(expect.objectContaining({ruta: '/api/v1/activos/MUNG-000001/verificar', descripcion: expect.stringContaining('MUNG-000001')}))`.
3. Estados para «Reportar»: se permite editar `InventarioController::escanear` para que pase
   `'opciones' => OpcionesDeVerificacionData::estandar()`. Test en `InicioDeTerrenoTest`:
   `get('/terreno/activos/escanear')` → `has('opciones.estados')`. Se suma `InventarioController.php` a las rutas
   permitidas (el plan backend ya lo tocó: solo se agrega esta prop).
4. Se suman a las rutas permitidas `resources/js/terreno/lib/inventario/apiInventario.ts` y su test, solo para
   agregar `consultarActivo`.
5. `consultarActivo(texto): Promise<{codigo, tipoEquipo, marca, modelo, recintoNombre} | null>`: toma el primer
   elemento de `activos[]` de `/api/v1/activos/lookup`, validado con los parsers tolerantes que ya hay. Un 404 da
   null y cualquier otro error, una excepción. Lleva su test. La tarjeta del paso 2 se pinta con esos campos.
6. Alta:
   - `lib/asistentes/alta.ts` arma su propia `NuevaMutacion`: `{ruta: RUTA_ALTA, cuerpo: {categoria: captura.categoria, tipo_equipo, marca|null, modelo|null, serial_fabricante|null, recinto_id, cantidad: 1}, archivo: foto, descripcion: 'Alta de 1 × ' + tipo, client_uuid}`. El test afirma esas claves exactas.
   - El paso 1 usa `usePage().props.captura.tipos` (no el «catálogo del bootstrap»).
   - Ícono por nombre, sin distinguir mayúsculas: escritorio, silla, computador/notebook/pc, impresora,
     estante/repisa; cualquier otro, el genérico «Otro».
   - No se usa `nuevaAlta` ni la `Ronda`.
7. Paso de departamento:
   - `axios.put('/api/v1/direccion-de-trabajo', {direccion_id})`, porque axios ya manda el `X-XSRF-TOKEN`;
   - con 204, `router.reload({only: ['inventario']})`. El cambio de `inventario.direccion.id` vuelve a disparar la
     descarga en `useInventarioLocal`, y el hook no se toca;
   - test: con `descargarBootstrap` mockeado, se llama dos veces.
8. «cambiar» en el inicio: `Inicio.tsx` monta `<Asistente>` con `<PasoDepartamento>` usando un estado local
   `cambiando`; al terminar vuelve a `false`. Sin ruta nueva. Lleva su test.
9. La ruta `GET /terreno/auditorias` se crea en la **Tarea 1** (con la página que exista; la Tarea 5 la convierte en
   asistente). «Revisar una sala» la enlaza desde la Tarea 1.
10. `GET /terreno/auditorias`:
    - `->can('viewAny', Activo::class)` y el nombre `terreno.auditorias.asistente`;
    - método nuevo `ChecklistDeSalaController::asistente()` →
      `Inertia::render('Terreno/Inventario/Checklist', ['checklist' => null])`; los tipos TS aceptan `checklist: null`;
    - se suman a las rutas permitidas `ChecklistDeSalaController.php` y `tests/Feature/Terreno/InicioDeTerrenoTest.php`;
    - tests: `Roles::USUARIO` → 403 y auditor → 200.
11. Sala, paso 2 en adelante: un hijo con `key={recintoId}` usa `useChecklist(recinto, cola.enviar)`:
    - un código de la lista → `marcar(id, 'presente')`;
    - Vistos = `resumen.revisados` y Faltan = `resumen.sin_revisar`;
    - Enviar = `enviarAhora()` y luego `cerrar(cola.pendientes)`;
    - `enviada` → «Revisión enviada.»; `encolada` → «Quedó guardada en el teléfono y se envía sola apenas vuelva la
      señal.»; `rechazada` o el motivo de `motivoParaNoCerrar` → alerta, con su texto.
    - Un código que no está en la lista se muestra como sobrante, solo en el resumen local, y no se envía.
12. Se suman a las rutas permitidas `e2e/tests/terreno-inventario.spec.ts` y `terreno-checklist.spec.ts`, para
    adaptarlos a los flujos nuevos (escribir el código → «Paso 2 de 4»; el checklist entra por el asistente). Lo que
    verificaban sigue verificándose.
13. El botón del recorrido en la bienvenida: en el mismo `onClick`, cierra el diálogo (escribe la clave y devuelve
    el foco); el guion global arranca el tour. Test: `dialog.open === false` y se dispara `terreno:arrancar-tour`.
14. Borrador:
    - clave `terreno.asistente.${userId}.${clave}`;
    - al recuperarlo, validar recinto y código contra el bootstrap vigente; si no calzan, se descarta;
    - `cerrarSesion` de `CascaraTerreno` borra todas las claves `terreno.asistente.*`, y lleva su test.
15. Verificación de la Tarea 6:
    - `--rojo`: `bash -c 'test -f e2e/tests/terreno-asistentes.spec.ts'`;
    - verde: `bash -c 'set -e; test -f e2e/tests/terreno-asistentes.spec.ts; npm --prefix e2e run typecheck'`;
    - `@axe-core/playwright` ya está en `e2e/package.json`: axe es obligatorio.
    - `Inicio` va dentro de `CascaraTerreno`, que recibe la prop `bienvenidaInicial: boolean`. La apertura
      automática usa el mismo `<dialog>` del «?», nunca dos.

## Verificación final
- `verificar.sh terreno-asistentes final 'bash -c "set -e; npx vitest run; npx tsc --noEmit; npm run build"'`
- `verificar.sh terreno-asistentes final 'red-team-fuzzer .'`
- `verificar.sh terreno-asistentes final 'universal-pattern-detector .'`
- El arquitecto empuja, abre el PR, corre `ci-github.sh`, lee el E2E en el paso `resto` y hace la verificación en
  vivo en el VPS.

## Fuera de alcance
- «Lo que registré hoy»: no hay pantalla de inventario para eso. Pendiente para César.
- Rediseñar el padrón (`Terreno/Escaner`, Listado, Historial, Registro): heredan la cáscara nueva y nada más.
- Los iconos «FC FERIA» del sitio público.
- Cambiar la API o la autorización: es del plan `terreno-direccion-trabajo`.

## Crítica
Con `ARQ_CRITICOS=copilot,deepseek,opus` y `ARQ_DEEPSEEK_MUNI=1`.

PLAN_LISTO
