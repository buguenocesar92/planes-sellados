# terreno-rediseno: inicio, bienvenida y marca municipal en la app de terreno

## Diagnóstico
CEREBRO, en nombre de César, pidió el 6-dic: «(a) no se entiende; (c) es fea y no usa muni-ui». César aprobó el
diseño del artifact `LPxKQQS6heV7q7ZGmHN5oE` y pidió integrarlo **tal cual**. La copia local está en
`.superpowers/minimax/terreno-rediseno/diseno/*.dc.html`: Onboarding, Main, Escanear, Ficha, Foto y Alta, en
artboards de 390×844. Hay que leerla antes de escribir JSX: textos, tamaños, radios y colores salen de ahí.

Base: rama `feature/terreno-pwa-instalable` con la PWA aprobada (`c733624`). Estado actual:
- `routes/terreno.php:222`: `GET /terreno` → `EscanerController` (`terreno.escaner`) pinta el escáner de **visitas
  del padrón**. Quien abre la app instalada (`start_url /terreno`) cae en una pantalla que no es la de inventario y
  sin ninguna explicación. Esa es la causa de (a).
- `app/Models/User.php:116`: `homePath()` manda a `terreno.escaner`.
- `resources/js/terreno/components/CascaraTerreno.tsx:84-163`: encabezado shadcn genérico con el nombre de la app y
  sin franja ni escudo. El «?» (`data-tour="terreno-ayuda"` + `data-terreno-tour`) arranca el recorrido driver.js
  (`resources/views/components/terreno/onboarding.blade.php:27`, delegación por `closest('[data-terreno-tour]')`).
  Los pasos del recorrido apuntan a elementos de `Terreno/Escaner.tsx` (`terreno-inicio`, `terreno-cola`…).
- `resources/js/terreno/lib/seccionActual.ts:10`: `/terreno` → `'escanear'`.
- `resources/css/terreno.css`: usa `--muni-font-sans`, pero no importa `@fontsource-variable/dm-sans`. Esa
  dependencia ya está en `package.json:24` y solo la importa `sitio.css:29`. Hoy la app de terreno cae a la fuente
  del sistema.
- `ContextoInventarioData` (prop compartida `inventario`): `modo` (`ronda` | `direccion_fija` | null),
  `puedeCrear` y `direccion`.
- Piezas reutilizables:
  - `useInventarioLocal()` → `{ ronda, … }` con el recinto elegido;
  - `useColaInventario()` → `{ pendientes, sinConexion, … }`;
  - `EnlaceChecklist` (componente de inventario).
- `public/icons/terreno-192.png`: escudo oficial sobre fondo transparente, aprobado en `terreno-pwa`. Es el escudo
  del encabezado; no hace falta un asset nuevo.

## Datos de cliente: no
No cambia ningún dato ni ninguna consulta. Las props nuevas solo usan `inventario`, que ya existe. La bienvenida
guarda en `localStorage` una sola clave booleana: `terreno.bienvenida.vista` = `"1"`, sin datos personales.

## Patrones de diseño (Refactoring Guru)
**No**: son componentes de presentación y un controlador que pinta una vista. No hay estructura que modelar.

## Docker permitido
No.

## Reglas del constructor
- Rutas permitidas:
  - `routes/terreno.php`;
  - `app/Http/Controllers/Terreno/InicioController.php` (nuevo);
  - `app/Models/User.php`, solo `homePath`;
  - `resources/css/terreno.css`;
  - `resources/js/terreno/components/marca/*` (nuevo);
  - `resources/js/terreno/components/CascaraTerreno.tsx` y su test;
  - `resources/js/terreno/components/Bienvenida.tsx` y su test (nuevos);
  - `resources/js/terreno/pages/Terreno/Inicio.tsx` y su test (nuevos);
  - `resources/js/terreno/pages/Terreno/Inventario/{Escanear,Activo,Captura}.tsx`;
  - `resources/js/terreno/lib/seccionActual.ts` y su test;
  - `tests/Feature/IngresoDelAuditorDeTerrenoTest.php`;
  - `tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php`;
  - `tests/Feature/Terreno/InicioDeTerrenoTest.php` (nuevo);
  - `e2e/tests/terreno-inicio.spec.ts` (nuevo).
- **No se cambia ninguna lógica** de escaneo, cola, API, policy ni middleware. En las pantallas de inventario solo
  cambian clases, estructura visual y textos que el diseño muestra. Todo test existente sigue verde **sin editarlo**,
  salvo los tres que nombra este plan.
- Sin dependencias npm ni composer nuevas. Sin hex en TSX: los colores salen de `--muni-*` vía las clases de
  Tailwind o de variables CSS nuevas en `terreno.css`. La franja de 7 colores es la única excepción y va como
  variables CSS en `terreno.css`.
- Sin `style=` inline (CSP sin `unsafe-inline` para estilos generados), sin `dangerouslySetInnerHTML` y sin
  `<script>`.
- Prohibido: Docker, carga-segura, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa de
  Pest, Playwright local, push y `claude-arquitecto.sh`. No editar `verificacion.txt` ni el plan. No leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks activos y
  sin atribución a una IA. Un hook que bloquea se anota en `bloqueo.md` y se para ahí.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: `/terreno` pasa a ser el inicio; el escáner de visitas se muda
- `routes/terreno.php`, dentro del grupo `mfa` y **fuera** de `can:usar-padron`:
  - `Route::get('/', InicioController::class)->name('inicio');`
  - `Route::get('/visitas/escaner', EscanerController::class)->name('escaner');`, en lugar de la ruta raíz. El nombre
    `terreno.escaner` se conserva porque es contrato. `POST /visitas` no choca: es otro verbo y otra URI.
  - Actualizar el comentario de `:61` si nombra la raíz.
- `InicioController` (invocable, `final`): `return Inertia::render('Terreno/Inicio');`. No recibe props propias; todo
  sale de las compartidas.
- `User::homePath()` → `route('terreno.inicio', absolute: false)`.
- `seccionActual.ts`:
  - `/terreno` → `'inicio'` (agregar `'inicio'` al tipo);
  - `/terreno/visitas/escaner` → `'escanear'`.

Tests:
- `tests/Feature/Terreno/InicioDeTerrenoTest.php` (nuevo; copia el arranque de `PantallasDeInventarioTest`:
  `LazilyRefreshDatabase`, `conSegundoFactorSuperado()` y `pwaInvUsuario`; si esas funciones son de archivo, declarar
  helpers con otro nombre, nunca redeclarar funciones globales):
  - auditor con segundo factor: `get('/terreno')` → 200 y componente `Terreno/Inicio`;
  - el mismo auditor: `get('/terreno/visitas/escaner')` → 200 y componente `Terreno/Escaner`;
  - `route('terreno.escaner', absolute: false)` === `'/terreno/visitas/escaner'`;
  - sin segundo factor: `get('/terreno')` redirige a `terreno.mfa.verificar` o a `terreno.mfa.configurar` (el mismo
    destino que hoy da `/terreno/activos/escanear`; leerlo del middleware `mfa` y fijarlo);
  - invitado: `get('/terreno')` redirige a login.
- `IngresoDelAuditorDeTerrenoTest.php`: los tres `terreno.escaner` (`:37`, `:49` y `:57`) pasan a `terreno.inicio`.
  Nada más.
- `RutasDelPadronExigenRolTest.php:65`: agregar `'terreno.inicio'` a la lista de rutas sin `can:usar-padron`.
- `seccionActual.test.ts`: los casos `['/terreno', 'inicio']`, `['/terreno/visitas/escaner', 'escanear']` y
  `['/terreno?x=1', 'inicio']`; los demás no se tocan.

Verificación de la Tarea 1 (primero `--rojo`, después en verde):
`bash -c 'set -e; ./vendor/bin/pest tests/Feature/Terreno/InicioDeTerrenoTest.php tests/Feature/IngresoDelAuditorDeTerrenoTest.php tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php tests/Feature/Terreno/Inventario/PantallasDeInventarioTest.php --fail-on-skipped --fail-on-incomplete; npx vitest run resources/js/terreno/lib/seccionActual.test.ts; ./vendor/bin/pint --test app/Http/Controllers/Terreno/InicioController.php app/Models/User.php routes/terreno.php tests/Feature/Terreno/InicioDeTerrenoTest.php'`

Si los tests de Feature necesitan una base que no está en local (los de base de datos corren en CI), registrar el
rojo y el verde con el subconjunto que sí corre en local (vitest, pint y los tests sin base de datos) y dejarlo
escrito en el reporte. **No** levantar ninguna base.

## Tarea 2: marca municipal y cáscara
- `terreno.css`:
  - `@import '@fontsource-variable/dm-sans';` junto a los otros `@import`. La fuente es autoalojada; la CSP no
    cambia.
  - Variables nuevas en `:root`:
    - `--gob-petroleo: #00404c`;
    - `--gob-stripe-1` … `--gob-stripe-7` = `#adcd60 #355a63 #eab02c #c76421 #7ccbe1 #ca3048 #9c9b9b`.
  - Clase utilitaria `.gob-stripe`: `height: 5px`, con `linear-gradient(to right, …)` de los siete tramos iguales y
    cortes duros.
- `components/marca/GobBar.tsx`:
  - `<div>` con fondo `var(--gob-petroleo)` (clase arbitraria de Tailwind `bg-[var(--gob-petroleo)]`) y texto
    `#e8f1f2` como variable `--gob-on-petroleo`;
  - adentro, `<img src="/icons/terreno-192.png" alt="" width="40" height="40">`, decorativa, y el bloque de texto
    del diseño: «Municipalidad de Graneros» en pequeño y el título en grande;
  - termina con `<div className="gob-stripe" aria-hidden="true" />`.
- `CascaraTerreno.tsx`, rediseñada según el encabezado de `diseno/Main.dc.html`:
  - `GobBar` con el `titulo`; a la derecha, el «?» de 44×44 redondo con borde translúcido, y «Salir»;
  - el «?» conserva `data-tour="terreno-ayuda"`, **pierde** `data-terreno-tour` y ahora abre la `Bienvenida`
    (Tarea 3), con `aria-label="Cómo funciona la app"` y `aria-haspopup="dialog"`;
  - la nav conserva todos sus enlaces, `aria-current` y `data-tour`, y suma **«Inicio»** primero
    (`terreno.inicio`, `aria-current` cuando `seccionActual === 'inicio'`);
  - el `<main>` y el tiempo real no cambian.
- `CascaraTerreno.test.tsx`: los casos existentes siguen verdes. Casos nuevos:
  - existe `img[src="/icons/terreno-192.png"]` con `alt=""`;
  - existe `.gob-stripe` con `aria-hidden="true"`;
  - la nav tiene un enlace «Inicio» a `/terreno` y lleva `aria-current="page"` cuando la URL es `/terreno`;
  - el «?» tiene `data-tour="terreno-ayuda"` y no tiene `data-terreno-tour`;
  - al pulsar el «?» aparece `role="dialog"` con el nombre accesible «Bienvenida a terreno».

Verificación de la Tarea 2 (`--rojo`, después verde):
`bash -c 'set -e; npx vitest run resources/js/terreno/components; npx tsc --noEmit'`

## Tarea 3: inicio y bienvenida de 4 pasos
- `components/Bienvenida.tsx`, a partir de `diseno/Onboarding.dc.html`, con sus **textos exactos**:
  - los 4 pasos con su título y su párrafo; los nombres de botón «Escanear un activo» y «Registrar un activo nuevo»
    en negrita dentro del texto;
  - puntos de progreso (el activo es más ancho) y «Paso N de 4» como texto oculto para lectores
    (`sr-only` o `aria-live="polite"`);
  - botones «Atrás» (desde el paso 2), «Siguiente» (pasos 1-3) y «Empezar» (paso 4), más «Saltar» arriba.
  - Es un `<dialog>` nativo abierto con `showModal()` (atrapa el foco y cierra con `Esc` por sí mismo), con
    `aria-labelledby` apuntando a «Bienvenida a terreno». Al cerrarse por «Empezar», «Saltar» o `Esc`:
    - escribe `localStorage['terreno.bienvenida.vista'] = '1'`;
    - devuelve el foco al elemento que la abrió (o al `<h1>`/primer enlace del inicio si se abrió sola).
  - En el paso 4, **solo si la URL actual es `/terreno/visitas/escaner`** (`seccionActual === 'escanear'`), aparece un
    botón secundario «Ver el recorrido de esta pantalla» con `data-terreno-tour`. Al pulsarlo, primero cierra el
    diálogo y luego el guion del Blade arranca el recorrido, porque lo escucha por delegación.
  - `localStorage` en `try/catch`: si falla (modo privado), la bienvenida simplemente no se recuerda.
  - Con `prefers-reduced-motion: reduce`, sin transiciones.
- `pages/Terreno/Inicio.tsx`, a partir de `diseno/Main.dc.html`, dentro de `CascaraTerreno titulo="Inventario ·
  Terreno"`:
  - `<h2>` «¿Qué vas a hacer hoy?».
  - Si `inventario.modo` no es null, la línea «Estás en **{recinto}** · cambiar». El recinto sale de
    `useInventarioLocal().ronda`. Si no hay recinto elegido: «Aún no eliges recinto · elegir». «cambiar»/«elegir» es
    un `Link` a `terreno.activos.escanear`, donde ya está `EncabezadoInventario`.
  - Las tres acciones grandes, como `Link` de alto mínimo 92 px (104 la primera), con icono, título y bajada exactos
    del diseño:
    1. «Escanear un activo» (fondo ámbar, `bg-primary text-primary-foreground`) → `terreno.activos.escanear`;
    2. «Registrar un activo nuevo» → `terreno.activos.nuevo`; **solo si** `inventario.puedeCrear`;
    3. «Revisar una sala» → `terreno.auditorias.checklist` con el id del recinto de la ronda; sin recinto, →
       `terreno.activos.escanear`.
    Las acciones 1 y 3 se pintan solo si `inventario.modo` no es null.
  - Si `inventario.modo` es null (persona solo del padrón), una sola acción grande «Registrar una visita», bajada
    «Escanea el código del elemento que visitas», → `terreno.escaner`.
  - El aviso «**N registros esperando señal.** Se envían solos cuando vuelva internet.» aparece solo si
    `useColaInventario().pendientes > 0`, con `role="status"`. Con 1 dice «1 registro esperando señal.».
  - «Lo que registré hoy» **no se pinta**: no existe una pantalla de inventario para eso (ver Fuera de alcance).
  - Primera visita: si `localStorage['terreno.bienvenida.vista']` no es `'1'`, la `Bienvenida` se abre sola al
    montar.
  - Iconos en SVG en línea, con `aria-hidden="true"`, copiados del diseño. Sin librería nueva.
- `Inicio.test.tsx` (Vitest + Testing Library, con los mocks de `usePage`/hooks que ya usan los tests de
  `Checklist.test.tsx`/`CascaraTerreno.test.tsx`):
  - modo `ronda`, `puedeCrear` true, sin pendientes: tres enlaces con nombre accesible que **contiene** «Escanear un
    activo», «Registrar un activo nuevo» y «Revisar una sala», en ese orden; no hay `role="status"`;
  - `puedeCrear` false: no está «Registrar un activo nuevo»;
  - modo null: solo «Registrar una visita», con `href` a `/terreno/visitas/escaner`, y ningún enlace de inventario;
  - 2 pendientes: `role="status"` con el texto «2 registros esperando señal.»; con 1, «1 registro esperando señal.»;
  - con la ronda en el recinto 7 («Sala Sintética»): se ve «Estás en Sala Sintética» y «Revisar una sala» apunta a
    `/terreno/auditorias/7`;
  - sin la clave en `localStorage`, el diálogo «Bienvenida a terreno» se abre al montar; con la clave `'1'`, no.
- `Bienvenida.test.tsx`:
  - arranca en el paso 1, sin «Atrás»;
  - Siguiente ×3 llega al paso 4 y muestra «Empezar» sin «Siguiente»;
  - Atrás vuelve al paso 3;
  - «Empezar» cierra y escribe la clave; «Saltar» también;
  - el evento `cancel` (Esc) cierra y escribe la clave;
  - el foco vuelve al botón que la abrió;
  - el botón con `data-terreno-tour` existe en el paso 4 solo con la URL `/terreno/visitas/escaner`;
  - los cuatro títulos son exactamente los del diseño.
  - jsdom no implementa `showModal`: usar el mismo polyfill o stub que ya exista en el repo (buscar
    `showModal` en `resources/js`). Si no hay, stubear `HTMLDialogElement.prototype.showModal/close` en el propio
    test.

Verificación de la Tarea 3 (`--rojo`, después verde):
`bash -c 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit; npm run build'`

## Tarea 4: pantallas de inventario con el diseño
Ajustar `Inventario/Escanear.tsx`, `Inventario/Activo.tsx` y `Inventario/Captura.tsx` a `diseno/Escanear.dc.html`,
`Ficha.dc.html`, `Alta.dc.html` y `Foto.dc.html`, **solo en lo visual**:
- jerarquía, tamaños (botón principal de 56 px o más, áreas táctiles de 44 px o más);
- tarjetas `bg-card` con borde `border-border` y radio de 14 px;
- código de activo en `font-mono`;
- estado en texto, nunca solo por color;
- acción principal en ámbar y textos de ayuda del diseño.
Si un texto del diseño reemplaza a uno que un test existente busca, **gana el test**: se conserva el texto
existente y se anota en el reporte. No se mueve ni se renombra ningún `data-tour`, `name`, `id` ni `aria-*` que
usen los tests o el E2E (`e2e/tests/terreno-inventario.spec.ts` y `terreno-checklist.spec.ts`).

Verificación de la Tarea 4 (sin `--rojo`: es visual y los tests existentes son el candado; registrar directamente
en verde y explicarlo en el reporte):
`bash -c 'set -e; npx vitest run resources/js/terreno; npx tsc --noEmit; npm run build; grep -rnE "style=\\{|dangerouslySetInnerHTML" resources/js/terreno/pages/Terreno/Inventario resources/js/terreno/pages/Terreno/Inicio.tsx resources/js/terreno/components/Bienvenida.tsx resources/js/terreno/components/marca resources/js/terreno/components/CascaraTerreno.tsx && exit 1 || true'`

## Tarea 5: E2E del inicio
`e2e/tests/terreno-inicio.spec.ts`, con el mismo login y segundo factor que `terreno-inventario.spec.ts`, en
`Pixel 7` y `colorScheme: 'dark'`:
- `goto('/terreno')`: el diálogo «Bienvenida a terreno» está visible. `Escape` lo cierra y el foco queda en la
  página. Al recargar, el diálogo ya no se abre.
- Se ven los enlaces «Escanear un activo» y «Revisar una sala».
- axe (`@axe-core/playwright`, si ya está en `e2e/package.json`; si no, omitir este punto y anotarlo) con las tags
  `wcag2a`, `wcag2aa`, `wcag21aa` y `wcag22aa`: cero violaciones en `/terreno` con el diálogo cerrado y cero con el
  diálogo abierto (pulsando el «?»).
- Teclado: desde el principio, `Tab` llega al «?» y `Enter` abre el diálogo. Ahí `Tab` no sale del diálogo (tres
  `Tab` siguen dentro) y `Escape` cierra y devuelve el foco al «?».
- `page.screenshot({ path: testInfo.outputPath('inicio.png') })` y otra con el diálogo abierto, para el reporte de
  Playwright.
Verificación de la Tarea 5: `bash -c 'set -e; npx --prefix e2e tsc --noEmit -p e2e'` (o el comando de typecheck de
e2e que usó `terreno-pwa`; mirar `verificacion.txt` de ese slug). El E2E corre en GitHub.

## Verificación final
- `verificar.sh terreno-rediseno final 'bash -c "set -e; npx vitest run; npx tsc --noEmit; npm run build"'`
- `verificar.sh terreno-rediseno final 'red-team-fuzzer .'`
- `verificar.sh terreno-rediseno final 'universal-pattern-detector .'`
- El arquitecto empuja, abre el PR a develop, corre `ci-github.sh` y lee el resultado del E2E en el paso `resto`.

## Fuera de alcance
- «Lo que registré hoy» del diseño: no hay pantalla de inventario que lo muestre (`terreno.historial` es del
  padrón). Queda reportado como pendiente para César.
- Rediseñar `Terreno/Escaner.tsx` (padrón), Listado, Historial, Registro y Checklist: heredan la cáscara nueva y
  nada más.
- Los iconos «FC FERIA» de `public/icons/icon-*.png` y `public/manifest.webmanifest` del sitio.
- Cambiar los pasos del recorrido driver.js o su seeder.
- Modo claro: la app de terreno es siempre oscura (`class="dark"`). Las capturas en claro se toman igual para el
  reporte, pero no cambian el diseño.

## Crítica
Con `ARQ_CRITICOS=copilot,deepseek,opus` y `ARQ_DEEPSEEK_MUNI=1`, según la orden de dev-9e del 6-dic.

PLAN_LISTO
