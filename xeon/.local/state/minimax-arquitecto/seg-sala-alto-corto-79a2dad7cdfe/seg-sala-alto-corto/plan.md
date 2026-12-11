# Plan: la sala en pantallas de poco alto (bugfix/sala-alto-corto)

Repo: `seguridad-graneros` (Laravel 13 + Inertia 3 + React 19 + Tailwind 4). Worktree: `/home/cesar/ai-worktrees/seg-sala-alto-corto`,
rama `bugfix/sala-alto-corto` desde `origin/develop` (5b9a819a). Sólo frontend de `/consola/sala`; no se toca PHP.

## Diagnóstico

Producción, `/consola/sala` a 1366×650 (ThinkPad 1366×768 con la barra del navegador; captura
`/home/cesar/Dev/screencapture-seguridad-municipalidadgraneros-cl-consola-sala-2026-12-01-19_35_05.png`): la franja de
vencidos, la barra, los contadores, la nota de traspaso y los filtros terminan en y≈430 px; `<main>` se queda con los
~200 px que sobran (menos 32 de padding), cada columna muestra su propia barrita de scroll de ~150 px y la página no se
desplaza. No hay forma de agrandar el tablero.

Causa: el modo «escritorio de alto fijo» se activa sólo por ANCHO (`xl:` = 80rem = 1280 px):

- `resources/js/consola/pages/Sala.tsx:369` — raíz `h-dvh … overflow-y-auto … xl:overflow-visible xl:scroll-pt-0`: desde
  1280 px de ancho la raíz deja de desplazarse.
- `resources/js/consola/pages/Sala.tsx:484` — `<main>` `flex-none … xl:min-h-0 xl:flex-1 xl:overflow-y-auto`: desde 1280 px
  se queda con el alto que sobra y recorta.
- `resources/js/consola/pages/Sala.tsx:505` y `:508` — zonas cola/tablero `max-h-[70dvh] overflow-y-auto xl:max-h-none
  xl:overflow-visible`.
- `resources/js/consola/pages/Sala.tsx:518` — zona mapa `min-h-[320px] xl:min-h-0 xl:overflow-y-auto`.
- `resources/js/consola/components/sala/Tablero.tsx:44` (`xl:min-h-0` en cada columna), `:155` (`xl:h-full`), `:158`
  (`xl:min-h-0 xl:flex-1`): el tablero llena el alto de su zona sólo en el modo fijo.
- `resources/js/consola/components/sala/AvisosDeSla.tsx:361` — franja de pánico `sticky top-0 … xl:static`: pegada arriba
  mientras la raíz se desplaza; en flujo en el modo fijo.

Bajo 1280 px ya existe el modo correcto para pantallas chicas (la raíz entera se desplaza, zonas con techo `70dvh`,
`scroll-pt` que reserva la franja de pánico y las pestañas). Lo que falta es que el modo fijo exija también ALTO.

Lo que sí depende sólo del ancho y NO cambia: las tres columnas (`xl:grid-cols-[…]`, `xl:grid-rows-none`, `xl:block` en
las zonas), las pestañas de zona (`ZonasDeLaSala.tsx:34`, `xl:hidden`), `lg:flex-row` del tablero y el panel del mapa
(`MapaDeLaSala.tsx:687`, `xl:max-h-[18rem]`).

Pruebas que fijan hoy las clases `xl:` del modo fijo y hay que actualizar: `resources/js/consola/pages/Sala.test.tsx:87-91`,
`:101-124`, `:126-135`; `resources/js/consola/components/sala/AvisosDeSla.test.tsx:409-425`. E2E (contra el stack, no
corre aquí): `e2e/tests/consola-sala-sin-scroll-de-pagina.spec.ts:28` mide a 1366×768 que las LISTAS desborden por
dentro, premisa del modo fijo que a 768 px de alto deja de valer.

Precedentes en el repo: `resources/css/consola.css:242` declara `@custom-variant dark { … @slot; }` (forma de bloque) y
`resources/css/consola.css:542` ya usa una consulta `(min-width: 40rem) and (min-height: 30rem)`.

**Umbral: 54rem (864 px) de alto.** Medido en la captura: cabecera ≈ 430 px (con «N vencidos» y la nota de traspaso) +
32 px de padding de `<main>` + 300 px mínimos de tablero = 762 px; más una franja de pánico (`py-3` + una línea ≈ 52 px) y
holgura para un aviso 409 o un pánico en dos líneas (~40 px) ≈ 854 → 54rem. Deja en modo de página los portátiles
1366×768 y 1440/1600×900 con barra del navegador (vista ≤ 800 px), y en modo fijo 1920×1080 (vista ≈ 950 px), 1680×1050 y
las E2E/la demo a 1280–1440×900 (900 ≥ 864).

**Diseño (mínimo y coherente):** una variante de Tailwind `sala-fija` = `@media (min-width: 80rem) and (min-height: 54rem)`
en `consola.css`, y cada utilidad del modo fijo que depende del ALTO pasa de `xl:` a `sala-fija:`. Con ancho ≥ 1280 y alto
< 864 la sala queda en tres columnas (ancho), la raíz se desplaza, cola y tablero con techo de 70dvh y su scroll propio (a
650 px de alto: 455 px de tablero), la franja de pánico sigue pegada arriba (sticky, igual que en el teléfono) y el
`scroll-pt` de la raíz la reserva (WCAG 2.4.11). Las pestañas siguen ocultas desde `xl` (los 3,5rem extra del `scroll-pt`
sólo reservan de más: inocuo). El documento sigue sin desplazarse: lo que se desplaza es la raíz (`h-dvh`), así que
`enfocarTarjeta` (D49) sigue moviendo sólo contenedores.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en clases CSS (una variante de Tailwind con
  ancho y alto en vez de sólo ancho); no hay jerarquía de objetos, variación de comportamiento ni acoplamiento que un
  patrón resuelva.

## Reglas para el constructor (obligatorias)

- Prohibido: cualquier comando `docker`/`docker compose` (hay una demo mañana: no reiniciar ni alterar `asterisk-*`,
  `seguridad-graneros-app-*`, `seg-r3-*` ni ningún contenedor existente); tocar `~/.claude/skills/minimax-con-arquitecto-claude`
  o cualquier arnés de revisión; exportar o cambiar `CARGA_MAX_*`; leer, listar o mencionar archivos `.env*`.
- No push, merge, PR ni despliegue. Commits locales con `git commit --only -- <rutas>`, mensaje en español, SIN
  `Co-Authored-By` ni atribución a IA.
- Los archivos de `.superpowers/minimax/seg-sala-alto-corto/aceptacion/` son los tests de aceptación del arquitecto: se
  copian **tal cual** (`cp`) a su destino y no se editan. No renombres ni borres un rojo registrado.
- Todo comando pesado (vitest, vite build, el medidor) va con `~/bin/carga-segura <nombre> -- …`, un trabajo a la vez.
- Registrar cada verificación con `bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sala-alto-corto <N|final> [--rojo] '<comando>'`,
  con el comando EXACTO que dice cada tarea.
- Dependencias ya instaladas (`node_modules` y `e2e/node_modules`, `npm ci`). No agregues dependencias npm.

## Tarea 1 — Medidor en navegador real (rojo contra el código actual)

Archivos (copiar tal cual desde `.superpowers/minimax/seg-sala-alto-corto/aceptacion/`):

- `aceptacion/Sala.maqueta.test.tsx` → `resources/js/consola/pages/Sala.maqueta.test.tsx`
- `aceptacion/sala-alto.mjs` → `e2e/maqueta/sala-alto.mjs`
- `aceptacion/medir-sala-alto.sh` → `e2e/maqueta/medir-sala-alto.sh` (`chmod +x`)

Qué hacen: Vitest monta la sala REAL con 8 incidentes por columna y escribe su `<body>`; `vite build` compila
`consola.css`; `sala-alto.mjs` abre la maqueta en Chromium (sin red, reduced-motion) a 1366×650, 1366×768 (modo
`corto`), 1920×1080 (`fijo`) y 390×844 (`movil`), en claro y oscuro, y exige:

- en todas: `document.documentElement.scrollHeight ≤ innerHeight` (sólo se desplaza la raíz);
- `corto`: raíz `overflow-y: auto` y con algo que desplazar, `<main>` `overflow-y: visible`, tablero ≥ 300 px visibles
  tras `scrollIntoView`, y cola/tablero/mapa en tres columnas (mismo `top` ± 2 px);
- `fijo`: raíz `overflow-y: visible`, `<main>` `overflow-y: auto`, tablero ≥ 300 px visibles sin desplazar, tres columnas;
- `movil`: raíz `overflow-y: auto`, sin desborde horizontal (WCAG 1.4.10) y pestañas de zona visibles.

Imprime una línea JSON por vista (incluye `cabecera`, el alto medido de la cabecera) y `SALA_ALTO_OK` al final; sale 1
con la lista de fallas si alguna medida no cumple.

Verificación (rojo, ANTES de tocar el código):

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sala-alto-corto 1 --rojo '~/bin/carga-segura medir-sala -- bash e2e/maqueta/medir-sala-alto.sh'
```

Salida esperada del rojo: sale 1 con `FALLAS` que incluyen `1366x650-claro: la raíz debe desplazarse (overflow-y=visible)`
y `1366x768-claro: … (overflow-y=visible)` (el modo fijo se activa por ancho); las vistas `1920x1080-*` y `390x844-*` no
aparecen en las fallas.

Commit: `Medidor de la sala en navegador real para pantallas de poco alto` (sólo los tres archivos).

Criterios: los tres archivos son idénticos a los de `aceptacion/` (`cmp` sale 0); el rojo quedó registrado por el motivo
de arriba.

## Tarea 2 — El modo de alto fijo exige ancho Y alto (`sala-fija`)

Archivos:

- `aceptacion/Sala.salaFija.test.tsx` → `resources/js/consola/pages/Sala.salaFija.test.tsx` (copiar tal cual, PRIMERO,
  y registrar el rojo).
- `resources/css/consola.css`: justo después del bloque `@custom-variant dark { … }` (línea 242-252), agregar con un
  comentario que explique el umbral (54rem medido: cabecera ≈ 430 px + 32 + 300 de tablero + franja de pánico y holgura):

  ```css
  @custom-variant sala-fija {
      @media (min-width: 80rem) and (min-height: 54rem) {
          @slot;
      }
  }
  ```

- `resources/js/consola/pages/Sala.tsx`:
  - `:369` raíz: `xl:overflow-visible` → `sala-fija:overflow-visible`; `xl:scroll-pt-0` → `sala-fija:scroll-pt-0`.
  - `:484` `<main>`: `xl:min-h-0 xl:flex-1` → `sala-fija:min-h-0 sala-fija:flex-1`; `xl:overflow-y-auto` →
    `sala-fija:overflow-y-auto`. Se quedan `xl:grid-rows-none` y los `xl:grid-cols-[…]`.
  - `:505` y `:508`: `xl:max-h-none xl:overflow-visible` → `sala-fija:max-h-none sala-fija:overflow-visible`. Se queda `xl:block`.
  - `:518`: `xl:min-h-0 xl:overflow-y-auto` → `sala-fija:min-h-0 sala-fija:overflow-y-auto`.
  - Actualizar los comentarios que dicen «desde 1280 px» / «en escritorio» sobre el modo fijo (`:350-368`, `:376-386`,
    `:485-499`) para que digan que el modo fijo es `sala-fija` (≥ 1280 px de ancho y ≥ 864 px de alto) y que con menos
    alto la raíz se desplaza aunque haya tres columnas.
- `resources/js/consola/components/sala/Tablero.tsx`: `:44` `xl:min-h-0` → `sala-fija:min-h-0`; `:155` `xl:h-full` →
  `sala-fija:h-full`; `:158` `xl:min-h-0 xl:flex-1` → `sala-fija:min-h-0 sala-fija:flex-1` (se queda `lg:flex-row`);
  comentario de `:152-154` al día.
- `resources/js/consola/components/sala/AvisosDeSla.tsx:361`: `xl:static` → `sala-fija:static`; comentario `:353-360` al
  día (con poco alto la raíz se desplaza y la franja sigue pegada).
- Pruebas existentes al día (mismo sentido, nueva variante):
  - `Sala.test.tsx:90` → `toContain('sala-fija:overflow-y-auto')` y título «en `sala-fija` la zona del mapa se desplaza…».
  - `Sala.test.tsx:111,116,117,119,120,123` → las mismas aserciones con `sala-fija:` en lugar de `xl:`.
  - `Sala.test.tsx:134` → `toContain('sala-fija:scroll-pt-0')`; comentario de `:130` al día.
  - `AvisosDeSla.test.tsx:409-425` → `toContain('sala-fija:static')` y título «… con alto de escritorio (`sala-fija`), en flujo».
- `e2e/tests/consola-sala-sin-scroll-de-pagina.spec.ts:28` → `setViewportSize({ width: 1920, height: 1080 })` con un
  comentario: a 1366×768 la sala ya no está en modo fijo (las listas no desbordan por dentro: se desplaza la raíz) y esta
  prueba mide el modo fijo. No se puede correr aquí (necesita el stack); sólo `tsc` de e2e.

Verificaciones, en este orden:

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sala-alto-corto 2 --rojo '~/bin/carga-segura vitest-sala -- npx vitest run resources/js/consola/pages/Sala.salaFija.test.tsx'
```
Rojo esperado: falla (6 pruebas en rojo: la variante no existe y las clases siguen en `xl:`).

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sala-alto-corto 2 '~/bin/carga-segura vitest-sala -- npx vitest run resources/js/consola/pages/Sala.salaFija.test.tsx resources/js/consola/pages/Sala.test.tsx resources/js/consola/pages/Sala.maqueta.test.tsx resources/js/consola/components/sala'
```
Esperado: sale 0, todas en verde.

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sala-alto-corto 2 '~/bin/carga-segura medir-sala -- bash e2e/maqueta/medir-sala-alto.sh'
```
Esperado: sale 0 e imprime `SALA_ALTO_OK`; las líneas `1366x650-*` y `1366x768-*` con `"raizOverflowY":"auto"` y
`tableroVisibleTrasDesplazar` ≥ 300; `1920x1080-*` con `"raizOverflowY":"visible"`.

Commit: `La sala sólo fija el alto con pantalla alta: con poco alto se desplaza entera` (cuerpo: el porqué y el umbral).

Criterios: `Sala.salaFija.test.tsx` idéntico al de `aceptacion/`; ninguna utilidad de la lista `SOLO_CON_ALTO` queda con
`xl:` en la sala; los tests de `ZonasDeLaSala*` (que fijan `xl:hidden`) siguen intactos y en verde.

## Verificación final

```bash
S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh seg-sala-alto-corto final '~/bin/carga-segura tsc-sala -- npx tsc --noEmit'
bash $S/verificar.sh seg-sala-alto-corto final '~/bin/carga-segura tsc-e2e -- bash -c "cd e2e && npx tsc --noEmit"'
bash $S/verificar.sh seg-sala-alto-corto final '~/bin/carga-segura vitest-consola -- npx vitest run resources/js/consola'
bash $S/verificar.sh seg-sala-alto-corto final 'SALA_CAPTURAS=.superpowers/minimax/seg-sala-alto-corto/capturas ~/bin/carga-segura medir-sala -- bash e2e/maqueta/medir-sala-alto.sh'
bash $S/verificar.sh seg-sala-alto-corto final 'red-team-fuzzer .'
bash $S/verificar.sh seg-sala-alto-corto final 'universal-pattern-detector --with-semgrep .'
```

Esperado: todos salen 0; el medidor deja 8 capturas `sala-{1366x650,1366x768,1920x1080,390x844}-{claro,oscuro}.png` en
`.superpowers/minimax/seg-sala-alto-corto/capturas/`. No se toca PHP: PHPStan no aplica. `git status` limpio al terminar
(salvo `.superpowers/`).

## Fuera de alcance

- Correr las E2E de Playwright contra el stack (`e2e/tests/*.spec.ts`): necesitan la app con BD y contenedores; prohibido
  tocarlos. Sólo se ajusta `consola-sala-sin-scroll-de-pagina.spec.ts` y se compila con `tsc`.
- `Demostracion.tsx:33` (`useTresColumnas`, `(min-width: 1280px)`): decide las pestañas de la vista de demostración por
  ancho; no es el modo de alto fijo.
- `ZonasDeLaSala.tsx` (`xl:hidden`), `MapaDeLaSala.tsx:687` (`xl:max-h-[18rem]`), `Muro.tsx`, `Escritorio.tsx`,
  `MiTurno.tsx`: dependen del ancho o son otras pantallas.
- Reducir la cabecera (nota de traspaso plegable, contadores compactos): mejora aparte; este arreglo hace la sala usable
  con cualquier alto de cabecera.
- Push, PR, merge y despliegue.

PLAN_LISTO
