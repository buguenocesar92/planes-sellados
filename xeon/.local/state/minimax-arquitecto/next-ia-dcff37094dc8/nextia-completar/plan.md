# Plan · next-ia · landing Astro: lo heredado de MiniMax, arnés en verde, assets generados y piezas del kit Hefesto (v10)

Repo: `/home/cesar/Dev/personal/next-ia` · rama `feature/minimax-landing-visual` · **sin remoto: no hay push, PR ni merge**. Entidad: Hefesto.
Constructor: subagente Claude Sonnet (MiniMax sin cuota; decisión de César, 10-dic). Arquitecto, crítico y revisor: Claude Opus.
v6: el antiguo plan se dividió tras cinco rondas de crítica. El panel (`filament-admin/`) va en el slug `nextia-panel`; este plan solo toca `astro-front/`.
v7: incorpora las 13 objeciones de la sexta crítica (verificadas contra el código) y la lista real de `public/`.
v8: incorpora las 11 objeciones de la séptima crítica (todas verificadas, ver «Verificación de las críticas 6 y 7»).
v9: incorpora las 10 objeciones de la octava crítica (verificadas; ver la misma sección).
v10: incorpora las 9 objeciones de la novena crítica y se sella forzado (ver «Sellado forzado»).

**Orden de ejecución: 0 → 1 → 2 → 3 → final.**

## Diagnóstico (10-dic 14:30, medido; citas re-verificadas el 10-dic para v7 y v8)

- MiniMax dejó (proceso muerto, marcador huérfano) 12 archivos modificados sin commitear y 6 sin rastrear. En local verde:
  `npx vitest run` 66/66, `npx astro check` 0 errores, `node scripts/contrast.mjs` 36/36.
- `node scripts/verificar-visual.mjs`: 42 comprobaciones, **2 FAIL**: `[2c]` latencia de interacción mediana 1.416 ms (límite 200;
  `astro-front/scripts/verificar-visual.mjs:675-689`) y `[4] Red · build configurado` «(url no parseable) (2×)», 3 peticiones fallidas.
- **Causa de `[4]`, confirmada en el código:** `verificar-visual.mjs:1200` hace `externas.set(peticion.url, …)` **sin paréntesis**: la clave del mapa
  es el método `url` de Playwright (la misma función para toda petición), no la URL. Al pasar esa clave por `redactarUrl` (`:1264`) sale
  «(url no parseable)», y «2×» es el número de peticiones externas que cayeron en esa clave única. `clasificarUrl` está en `:1167-1181`.
- Las **peticiones fallidas** del build configurado son el diseño del arnés: apunta a `https://n8n-ejemplo.invalid` y `https://panel-ejemplo.invalid`
  (`verificar-visual.mjs:72-79`, RFC 2606), que fallan en DNS a propósito. Las fallidas no deciden PASS/FAIL: solo cuenta `inesperados` (`:1257`, `:1277`).
- `[2c]` se mide sobre el **servidor de desarrollo** de Astro (`verificar-visual.mjs:5` y `:700`): Vite sirve módulos sin empaquetar y transforma
  en la primera interacción, así que parte de los 1.416 ms puede ser artefacto de `astro dev` y no de un componente.
- El arnés termina con `await main()` en el nivel superior y sin guarda (`verificar-visual.mjs:2074`): **ningún test puede importarlo**. Las piezas
  testeables viven en módulos aparte (`scripts/politica-red.mjs`, `scripts/politica-secretos.mjs`, `scripts/politica-entorno.mjs`), importados en `:48-50`.
- Formato de cada línea del arnés: `registrar` (`verificar-visual.mjs:201-205`) imprime `${estado.padEnd(14)} [${id}] ${nombre} — …`. `[4]` se
  registra dos veces (`:1275`): «Red · build sin configurar» (`:1943`) y «Red · build configurado» (`:2025`). `[3b]` se registra por sección como
  «Contraste real · <id de la sección>» (`:1106`; el hero es `id="hero"`, `Hero.astro:13-14`). El proceso sale con 0 si no hay FAIL,
  **aunque haya «NO VERIFICABLE»** (`:2071`).
- Contraste `[3b]` hoy (`:1060-1140`): `razonMedia` = mínimo de las razones glifo renderizado / fondo renderizado por punto (`:1079-1085`);
  `razonToken` = color del texto calculado contra el píxel de fondo medido (`puntoFondo`, `:1153-1158`); `razonEfectiva = razonMedia ?? razonToken`.
  `muestra.fondo` es el color sólido de la cadena CSS (`fondoDeLaCadena`, `:897`); `punto.fondo` es el píxel real (`:1030`).
- **MiniMax eliminó `TOLERANCIA_FONDO = 4` del arnés** (`HEAD:astro-front/scripts/verificar-visual.mjs:84`; uso en `HEAD:…:978-990`). En HEAD la
  razón se calculaba con el color sólido y la tolerancia marcaba «NO VERIFICABLE» cuando el píxel real se apartaba de él. En el método nuevo la
  razón ya usa el píxel real, así que saltar la medición le quitaría cobertura; la tolerancia pasa a decidir **con qué razón** se mide (ver Tarea 0).
- Las capturas del arnés (`DIR_CAPTURAS`, `verificar-visual.mjs:61`; escritas en `:1839-1852`) van a `astro-front/docs/capturas/`, que está
  **ignorado** (`.gitignore:62`): son evidencia local, nunca entran en un commit y no ensucian `git status`.
- `git status --porcelain -- filament-admin` muestra trabajo de `nextia-panel` que este plan no toca: `D tests/Feature/DumpHtmlTest.php`,
  `?? app/Filament/AvatarProviders/`, `?? tests/Feature/ProbeTest.php`, `?? tests/Feature/SinPeticionesATercerosTest.php`.
- `astro-front/public/` (listado con `ls -la` y `find -maxdepth 1`, 10-dic): raíz **solo** `favicon.svg` y `og-image.png` (no hay `robots.txt`,
  `manifest` ni otro archivo); carpetas `brand/` (`next-ia-logo-navbar.{svg,png}`, `next-ia-logo-vertical.{svg,png}`), `fondos/` (`aurora.svg`,
  `malla.svg`), `texturas/` (`grano.webp`), `video/` (`cinta-loop.{mp4,webm}`, `cinta-poster.webp`, `hero-loop.{mp4,webm}`, `hero-poster.webp`).
  Ambos archivos de la raíz ya se referencian en `BaseLayout.astro`: `<link rel="icon" href="/favicon.svg">` (`:29`) y
  `<meta property="og:image">` con la URL absoluta construida desde `/og-image.png` (`:16`, `:37`).
  Sin referencia en `src/`: `brand/*`, `fondos/malla.svg`, `video/hero-*`. En uso: `fondos/aurora.svg` (`FondoAurora.astro:30`),
  `texturas/grano.webp` (`FondoAurora.astro:38`), `video/cinta-*` (`SeccionCine.astro`).
- `hero-loop.webm`: `ffprobe -select_streams v:0 -show_entries stream=width,height` → **1280,720**.
- Dependencias: `package.json:20-23` declara `@fontsource-variable/{geist,inter,jetbrains-mono,plus-jakarta-sans}`; `geist` ya estaba en HEAD y lo usa
  `scripts/og.html:18`; las otras tres son nuevas de MiniMax y las importa `global.css:4-6`.
- Vídeo: `src/scripts/video.ts:14-18` ya usa `querySelectorAll('video[data-loop-cine], video#loop-cine')` y reproduce al entrar en vista
  (`:30-48`). `SeccionCine.astro:13-33` es el patrón: contenedor `absolute inset-0 -z-10` (`:13`), `<video id="loop-cine" data-loop-cine …>` sin
  `autoplay`, `preload="none"`, póster, velo encima. La `<section id="proceso">` (`:12`) es `relative isolate overflow-hidden`.
- `Hero.astro:17-20`: comentario «Todo CSS: cero imágenes y cero peticiones» (quedará falso con el vídeo). `Hero.astro:21`: el contenedor de fondo
  es `aria-hidden="true"` y `pointer-events-none absolute inset-0 -z-10`. Dentro, tres capas `data-parallax` (`:22-39`): retícula
  `rgb(148 163 184 / 0.07)` con `opacity-[0.55]`; halo cian `rgba(6,182,212,0.30)` con `opacity-45`; halo naranja `rgba(249,115,22,0.34)` con
  `opacity-40`; y un degradado inferior oscuro (`:40-43`). La sección es `relative isolate overflow-hidden`. La comprobación de área táctil del arnés («(e) área táctil
  mínima», `:1463`, registrada como `[5f]` en `:1493`) excluye todo lo que esté dentro de `[aria-hidden="true"]` (`verificar-visual.mjs:1469`).
  `[5d]` (`:1446`) cuenta «N elementos enfocados por teclado»; `[5e]` (`:1455`) comprueba que el foco no quede tapado por la cabecera
  `sticky top-0 z-50` (`Encabezado.astro:15`). Foco visible global: `global.css:289` (`:focus-visible`).
- `global.css` `:root` (`:30-38`): `--hf-bg: #0e1629` (`:33`), `--hf-muted: #94a3b8` (`:38`). **No** define `--hf-shadow` ni `--hf-hint` (sí
  `--hf-radius` `:108`, `--hf-font-sans` `:120`, `--hf-font-mono` `:123`, `--hf-border-3` `:44`). `contrast.mjs:133-141` solo mide los tokens que lista.
- `Encabezado.astro:17`: `<FranjaMarca class="hidden md:flex" />`; `PieDePagina.astro:9`: `<FranjaMarca />` sin clase. `FranjaMarca.astro:16-25`:
  `aria-hidden`, clase `flex …` fija, alto 4 px, tres `<i class="flex-1 border-t">` (1 px) con hex en `style` inline.
- `PieDePagina.astro`: bloque de marca = `<div class="flex items-center gap-2.5">` con `<Monograma lado={34} decorativo />` y
  `<span>Next-IA</span>` (`:15-18`, único `Monograma` y único `<svg>` del pie), párrafo descriptivo (`:19-23`) y píldora «Powered by Hefesto» (`:24-29`).
- Kit (solo lectura, `filament-admin/vendor/hefesto/laravel-ui/resources/views/components/`): `kpi.blade.php` (props `value`, `label`, `tone`, `hint`;
  valor en `--hf-text` (`:28`), rótulo en `--hf-muted` mayúsculas 12 px (`:31`), hint en `--hf-hint`); `stat.blade.php:49-50` genera ids desde el rótulo
  con `role="group"` + `aria-labelledby`; `brand-stripe.blade.php:36-37` declara `.hf-brand-stripe{display:flex}` y borde de alto completo.
- `Cifras.astro:10` es `<section class="border-b …">` **sin `id`**; dentro `<ul>` con un `<li data-reveal>` por cifra (`:15`): valor
  `<p class="hf-num … font-bold text-hf-accent"><span data-cifra data-valor>` (`:16-18`), etiqueta 14 px `text-hf-text` (`:19-21`), detalle
  13 px `text-hf-muted` (`:22-24`). `#metodo` existe (`CicloMigracion.astro:5`).
- Paleta Next-IA (`astro-front/scripts/paleta.json`): `--hf-bg #0e1629`, `--hf-surface #162038`, `--hf-accent #f97316`, `--hf-ia #06b6d4`,
  `--hf-text #f8fafc`, `--hf-muted #94a3b8`.
- `next-ia-logo-navbar.svg` (320×88) dibuja «Powered by Hefesto» a ~8 px de mayúscula en tamaño nativo: a 32 px de alto sería ilegible.
- `iniciarVideo` (`video.ts`) se carga por `import()` diferido (`BaseLayout.astro:82-93`, hasta 2,5 s); su `IntersectionObserver` (`video.ts:33-46`)
  llama a `play()` cada vez que el vídeo vuelve a la vista. El vídeo de `#proceso` está en bucle sin pausa (WCAG 2.2.2).
- `Hero.astro:193-200` tiene su propio `<script>`. El texto más débil del hero es `text-hf-muted` (`Hero.astro:80`, `:120`).

## Verificación de las críticas 6 y 7

Crítica 6 (13 objeciones): todas las citas son ciertas salvo una parte de la 13:
- 13 (segunda mitad) **es falsa**: `astro-front/docs/capturas/` está ignorado (`.gitignore:62`; `git ls-files astro-front/docs/capturas` vacío), así que
  regenerar capturas no ensucia `git status`. Consecuencia que la crítica no vio: el commit final de v6 `-- astro-front/docs/capturas` fallaría (ruta
  ignorada). Corregido: las capturas son evidencia local y **no** se commitean.
- 9: `stat.blade.php:49-50` es cierto; `--hf-shadow-md` no aparece en las líneas leídas (usa `--hf-shadow`). No cambia la corrección.
- Raíz de `public/`: solo `favicon.svg` y `og-image.png`, ambos referenciados. Lista blanca del test 3 de la Tarea 2 **vacía**.

Crítica 7 (11 objeciones): todas verificadas (`verificar-visual.mjs:72-79`, `:1257`, `:1277`, `PieDePagina.astro:15-29`, `package.json:20`,
`global.css:33,38`, `kpi.blade.php:28,31`, `Cifras.astro:15-24`, `Hero.astro:17-20`) y aplicadas. Decisión del arquitecto sobre la 1: si `[2c]` resulta
artefacto de `astro dev`, el plan **sigue** con el comando de arnés alternativo definido abajo (no se detiene).

Crítica 8 (10 objeciones): verificadas y aplicadas. Precisión sobre la 3: `fondoDeLaCadena` (`verificar-visual.mjs:799-816`) devuelve siempre
`{ r, g, b, a: 1 }` (compone sobre blanco), así que el caso `a < 1` no ocurre hoy; se cubre igual en `desvioFondo` por robustez. Sobre la 9: el solape se mide con un script
propio en `no-preference` para no depender del contexto de cada comprobación del arnés.

Crítica 9 (9 objeciones): verificadas y aplicadas. Corrige una premisa falsa de v9: `reducedMotion: "reduce"` (`:1613-1617`) es solo el contexto de
la comprobación 6 (`comprobarMovimientoReducido`), no del arnés entero; y la exclusión de `:1469` es de área táctil (`[5f]`), no de `[5e]`. Límite de
rondas alcanzado (5 autorizadas + 2 extra): ver «Sellado forzado».

## Patrones de diseño (Refactoring Guru)

**No.** Uso de assets, componentes de presentación y arreglos puntuales; no hay variación que justifique un patrón.

## Reglas para el constructor (obligatorias)

1. Leer cada archivo citado antes de tocarlo. Versiones: `astro-front/package.json`.
2. TDD por tarea. La fase roja usa **solo el comando focal** de la tarea (sus archivos de test nuevos), nunca la suite completa ni el arnés:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh nextia-completar <N> --rojo '<comando focal>'` (debe salir ≠ 0 **por el test
   nuevo**) → mínimo → `verificar.sh nextia-completar <N> '<comando de verificación>'` verde → commit. Cada tarea da su comando focal.
3. Commit con el mensaje y las rutas **exactas** de cada tarea. Antes: `git status --porcelain -- astro-front docs` (no el repo entero: `filament-admin/`
   tiene trabajo ajeno de `nextia-panel` que no se toca ni se commitea). Los archivos nuevos se añaden con `git add -- <solo las rutas nuevas de la tarea>`
   (nunca `git add .`); luego `git commit --only -m "<mensaje>" -- <rutas>`. Sin atribución a IA.
4. Prohibido: `--no-verify`, `*_OMITIR`, Docker, editar `verificacion.txt` a mano, cambiar umbrales/ventanas/repeticiones o la forma de medir del arnés
   (salvo los dos arreglos que este plan pide: tolerancia de fondo y clave de `[4]`), tocar `filament-admin/`, el repo del kit, push/PR/merge,
   `plan.md` o `critica-plan.md`, commitear `astro-front/docs/capturas/` (ignorado: evidencia local).
5. Si un test del plan resulta imposible o contradictorio: **parar y reportar**, no reinterpretar.
6. Dependencias nuevas o heredadas: versión fijada (`--save-exact`) y `npm audit --omit=dev` en el reporte.
7. **Comando del arnés (`ARNES`)** que usan las verificaciones de las Tareas 2, 3 y final:
   - Por defecto: `env -C astro-front node scripts/verificar-visual.mjs` (sale con 0 solo si hay 0 FAIL).
   - **Solo si la Tarea 1 concluyó en el paso 1 bis que `[2c]` es artefacto de `astro dev`** (y su reporte lo dice con las medianas de dev y de
     preview): `o=$(env -C astro-front node scripts/verificar-visual.mjs); echo "$o" | grep -q '^Resumen:' && ! echo "$o" | grep -E '^FAIL ' | grep -qvE '^FAIL +\[2c\] '` (exige que el arnés
     haya llegado al resumen y tolera únicamente el FAIL de `[2c]`; cualquier otro FAIL sale ≠ 0). Cada reporte que lo use cita la conclusión de la Tarea 1.

## Tarea 0 · Auditar y commitear lo que dejó MiniMax

**Pasos**
0. Correr el arnés **antes** de tocar nada y guardar en el reporte el número de líneas `^PASS +\[3b\]` (línea base de cobertura de contraste) y la línea
   `[2a] LCP` y `[5d]` (líneas base para la Tarea 2).
1. Constantes que no pueden cambiar. Para cada una, comparar `git show HEAD:astro-front/scripts/verificar-visual.mjs | grep -nE '^const <NOMBRE> ='`
   contra `grep -nE '^const <NOMBRE> =' astro-front/scripts/verificar-visual.mjs` y citar ambas salidas en el reporte:
   `UMBRAL_LCP` (2500), `UMBRAL_LATENCIA` (200), `UMBRAL_CLS` (0.1), `REPETICIONES` (3). También el literal del umbral de interacción 40 ms
   (`grep -n "umbral de 40 ms"` en ambos) y, en `contrast.mjs`, los mínimos 4,5 y 3 de los pares (`git show HEAD:… | grep -nE 'min(imo)?:'` contra el actual).
   Si alguno cambió: **parar y reportar**.
2. `TOLERANCIA_FONDO`, en un módulo nuevo (el arnés no se puede importar desde un test, `:2074`), siguiendo el patrón de `politica-red.mjs`.
   `astro-front/scripts/tolerancia-fondo.mjs` exporta:
   - `export const TOLERANCIA_FONDO = 4;`
   - `export function desvioFondo(puntos, fondoSolido)`: `puntos` es un arreglo de `{ fondo: [r, g, b] }`, `fondoSolido` es `{ r, g, b }` o `null`;
     devuelve el máximo, sobre todos los puntos, de la mayor diferencia absoluta por canal entre `punto.fondo` y `fondoSolido`; `null` si no hay
     puntos o `fondoSolido` es `null`. Función pura.
   - `export function decidirMedicion({ desvio })` → `"MEDIR_RENDER"` si `desvio !== null && desvio > TOLERANCIA_FONDO`; si no, `"MEDIR"`.
     **Nunca salta la medición.**
   - `export function razonEfectiva({ decision, razonMedia, razonToken })`: con `"MEDIR_RENDER"` devuelve `razonMedia` (puede ser `null`: se descarta
     `razonToken`, porque con fondo no uniforme el color de token contra un solo píxel no representa lo que se ve); con `"MEDIR"` devuelve
     `razonMedia ?? razonToken` (como hoy, `:1093`; la variable local `razonEfectiva` de `:1093` se renombra, p. ej. `razonMuestra`, para no ocultar la función importada).
   Forma de `muestra.fondo`: sale de `fondoDeLaCadena` (`verificar-visual.mjs:799-816`, evaluada en el navegador), que devuelve **siempre**
   `{ r, g, b, a: 1 }` con canales 0-255 posiblemente fraccionarios (compone la cadena sobre blanco). `desvioFondo` acepta además `a` y devuelve `null`
   si `fondoSolido.a !== undefined && fondoSolido.a < 1` (un fondo translúcido no es referencia sólida).
   En `verificar-visual.mjs` (`import { desvioFondo, decidirMedicion, razonEfectiva } from "./tolerancia-fondo.mjs";`), dentro del bucle de muestras de
   `[3b]` (`:1065-1103`), por cada muestra: `desvio = desvioFondo(muestra.muestras ?? [], muestra.fondo)`; `decision = decidirMedicion({ desvio })`;
   la razón de la muestra es `razonEfectiva({ decision, razonMedia, razonToken })`. Si es `null` (muestra con texto no medible), la muestra se cuenta
   como «no medible» y **no** se asigna a `peor` (cambiar `:1101` para que un `null` nunca quede como `peor`); si al final la sección tiene alguna
   muestra «no medible», la sección da **FAIL** con el texto de la muestra (se mide o falla, como `:1107-1119`). El `peor` guarda su `desvio` y
   `decision`, y el detalle de la línea `[3b]` añade `; desvío del fondo sólido N` cuando no es `null`. Nada más cambia en `[3b]`.
1b. Auditoría del diff heredado del arnés: el reporte incluye la salida de `git diff HEAD -- astro-front/scripts/verificar-visual.mjs astro-front/scripts/contrast.mjs`
   y una tabla con **cada** hunk que toca una condición de `registrar(` (PASS/FAIL/NO VERIFICABLE) o un filtro o exclusión de muestras/elementos (p. ej.
   `p.distancia > 40` `:1067`, `sinTextos ? "NO VERIFICABLE"` `:1114`, la exclusión `[aria-hidden="true"]` del área táctil `[5f]`, `:1469`), con su línea y la marca
   «más estricto», «igual» o «más laxo» respecto de HEAD, y una frase de por qué. Si hay uno «más laxo» que no sea la retirada de la tolerancia (que
   este plan repone): **parar y reportar**.
3. Dependencias: `git diff astro-front/package.json` en el reporte. Para **cada** `@fontsource-variable/*` presente en `package.json` (hoy `geist`, `inter`,
   `jetbrains-mono`, `plus-jakarta-sans`) y para `fontkit`: `grep -rn "<pkg>" astro-front/src astro-front/scripts`; con uso → `npm i --save-exact <pkg>@<versión
   instalada>` (`-D` para `fontkit`); sin uso → `npm uninstall <pkg>`. `npm audit --omit=dev` en el reporte.
4. Commits, **en este orden: C → B → A** (cada uno deja el árbol coherente: C trae las fuentes que importa `global.css`; B trae `global.css`, que
   miden y documentan `contrast.mjs`, `paleta.json` y `CONTRASTE.md` de A). Solo se verifica el estado tras el último commit:
   - C — `chore(front): fuentes locales fijadas y logos generados de la marca`
     `-- astro-front/package.json astro-front/package-lock.json astro-front/public/brand`
   - B — `fix(front): el chat devuelve el foco al disparador y los tokens de texto vuelven a 4,5:1`
     `-- astro-front/src/components/Chatbot.tsx astro-front/src/styles/global.css`
   - A — `fix(front): el arnés visual y el contraste miden el render real, con la tolerancia de fondo restaurada`
     `-- astro-front/scripts/verificar-visual.mjs astro-front/scripts/tolerancia-fondo.mjs astro-front/scripts/contrast.mjs astro-front/scripts/generar-assets.py astro-front/scripts/paleta.json astro-front/scripts/marca-texto.mjs astro-front/scripts/generar-marca.py astro-front/public/fondos/aurora.svg astro-front/public/fondos/malla.svg astro-front/docs/CONTRASTE.md astro-front/tests/toleranciaFondo.test.ts`

**Tests de aceptación** (`tests/toleranciaFondo.test.ts`; rojos hoy porque el módulo no existe)
1. `TOLERANCIA_FONDO === 4`.
2. `decidirMedicion({ desvio: 10 })` → `"MEDIR_RENDER"`; `{ desvio: 2 }` → `"MEDIR"`; `{ desvio: 4 }` → `"MEDIR"` (límite estricto, `>`);
   `{ desvio: null }` → `"MEDIR"`. Para ningún valor devuelve `"NO VERIFICABLE"`.
3. `desvioFondo([{ fondo: [0, 0, 0] }], { r: 0, g: 0, b: 0 })` → 0; `desvioFondo([{ fondo: [10, 4, 4] }], { r: 4, g: 4, b: 4 })` → 6;
   `desvioFondo([{ fondo: [1, 1, 1] }, { fondo: [4, 20, 4] }], { r: 4, g: 4, b: 4 })` → 16; `desvioFondo([], { r: 0, g: 0, b: 0 })` → `null`;
   `desvioFondo([{ fondo: [0, 0, 0] }], null)` → `null`; `desvioFondo([{ fondo: [0, 0, 0] }], { r: 0, g: 0, b: 0, a: 0.5 })` → `null`;
   `desvioFondo([{ fondo: [10, 4, 4] }], { r: 4, g: 4, b: 4, a: 1 })` → 6.
4. `razonEfectiva`: `{ decision: "MEDIR", razonMedia: 5, razonToken: 3 }` → 5; `{ decision: "MEDIR", razonMedia: null, razonToken: 3 }` → 3;
   `{ decision: "MEDIR_RENDER", razonMedia: 5, razonToken: 3 }` → 5; `{ decision: "MEDIR_RENDER", razonMedia: null, razonToken: 3 }` → `null`.
5. Con `readFileSync`, `scripts/verificar-visual.mjs` contiene `from "./tolerancia-fondo.mjs"` y, fuera de la línea del `import`, llamadas `desvioFondo(`,
   `decidirMedicion(` y `razonEfectiva(`; y ya no contiene la expresión `razonMedia ?? razonToken` (la decisión vive solo en el módulo testeado).
6. Criterio de cobertura (comando de verificación): el número de líneas `^PASS +\[3b\]` del arnés tras la Tarea 0 es ≥ la línea base del paso 0.

**Rojo focal:** `env -C astro-front npx vitest run tests/toleranciaFondo.test.ts` (única parte de la Tarea 0 con fase roja; el resto es regresión de un
estado heredado).
**Verificación:** `env -C astro-front npx vitest run && env -C astro-front npx astro check && env -C astro-front node scripts/contrast.mjs && o=$(env -C astro-front node scripts/verificar-visual.mjs); n=$(echo "$o" | grep -cE '^PASS +\[3b\]'); echo "PASS [3b]: $n (base: <N del paso 0>)"; [ "$n" -ge <N del paso 0> ]`
(el arnés aún tiene los 2 FAIL heredados de `[2c]` y `[4]`, por eso aquí no se exige su código de salida; el constructor sustituye `<N del paso 0>` por el
número literal medido en el paso 0 y lo cita en el reporte).

## Tarea 1 · Arnés visual: `[2c]` latencia y `[4]` URL no parseable

Diagnosticar con `superpowers:systematic-debugging` antes de cambiar nada. No se tocan umbrales, ventanas, repeticiones ni la forma de medir de `[2c]`.

**Pasos**
1. Correr el arnés y copiar al reporte el detalle `por interacción` de `[2c]`.
1 bis. **Diagnóstico dev vs build (sin tocar el arnés).** `env -C astro-front npm run build` y `env -C astro-front npx astro preview --port <libre>`; con un
   script de diagnóstico **fuera del repo y reproducible**, `/home/cesar/.local/state/minimax-arquitecto/next-ia-dcff37094dc8/nextia-completar/diagnostico-inp.mjs`
   (no se commitea; el revisor lo lee ahí), que con **el mismo código de medición** levanta él mismo `astro dev` y luego `astro preview` (sobre el `dist`
   recién construido), cada uno en un puerto libre, usa Playwright (el de `astro-front/node_modules`) y la misma API Event Timing que `[2c]`, mide en
   ambos las mismas interacciones que lista `por interacción`, 3 veces, imprime las medianas por interacción de los dos servidores, los apaga y
   **sale con 0 solo si** (a) en dev reproduce el fallo: alguna mediana ≥ 200 ms en la misma interacción que el `por interacción` de `[2c]` señala
   como la peor, y (b) en preview todas las medianas son < 200 ms. Si (a) no se cumple, el instrumento no reproduce el arnés: **parar y reportar**. Se ejecuta con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh nextia-completar 1 'env -C astro-front npm run build && node /home/cesar/.local/state/minimax-arquitecto/next-ia-dcff37094dc8/nextia-completar/diagnostico-inp.mjs'`
   y su salida y las medianas de dev van al reporte.
   - **Si ese comando sale con 0:** `[2c]` es artefacto de `astro dev`. Se escribe esa conclusión en el reporte, **no** se cambia
     ningún componente, **no** se crea `tests/causaLatencia.test.ts`, se saltan los pasos 2 y 3, se hace el paso 4 (`[4]`) y se commitea. Desde aquí, las
     verificaciones usan el `ARNES` alternativo de la regla 7. El plan **no se detiene**.
   - Si en el build también superan 200 ms: seguir a los pasos 2 y 3.
2. Localizar la tarea larga en el componente (sospechosos: Three.js, GSAP o la hidratación de una isla en la primera interacción) y corregirla ahí
   (diferir con `requestIdleCallback` o tras el primer pintado, partir la tarea, no forzar layout en el manejador).
3. Antes del arreglo, el reporte nombra el archivo:línea de la tarea larga con su evidencia (traza de Performance de Playwright o el detalle
   `por interacción`). Luego `astro-front/tests/causaLatencia.test.ts` importa ese módulo (con `vi.stubGlobal` para los globales del navegador que use y
   `vi.useFakeTimers()`), despacha el evento de la interacción afectada sobre un elemento falso y comprueba que la inicialización identificada **no** se
   ejecuta de forma síncrona (su espía tiene 0 llamadas tras el despacho) y sí tras `vi.runAllTimers()` (o el `requestIdleCallback` simulado). Se corre con
   `verificar.sh … 1 --rojo` antes del arreglo. Si la causa no puede expresarse así: **parar y reportar**.
4. `[4]`: arreglar la clave del mapa (causa confirmada, `:1200`):
   - Mover `clasificarUrl` (`verificar-visual.mjs:1167-1181`, sin cambiar su lógica) a `scripts/politica-red.mjs` como `export function clasificarUrl(url, base)`,
     y añadir `export function anotarExterna(mapa, peticion, base)`: llama **una sola vez** a `peticion.url()`, la clasifica con `clasificarUrl` y, si es
     `externo`, hace `mapa.set(url, (mapa.get(url) ?? 0) + 1)` con `url` la cadena.
   - `verificar-visual.mjs` importa ambas desde `./politica-red.mjs` y el manejador de `request` (`:1197-1202`) pasa a ser `anotarExterna(externas, peticion, url)`.
   - Las peticiones fallidas a `*.invalid` del build configurado son el diseño del arnés (`:72-79`) y **no se tocan**. Tras el arreglo, volver a correr el
     arnés: solo se corrige una fallida con origen propio (`127.0.0.1`), o un destino externo no permitido que aparezca ahora con su URL real, quitándolo en
     el componente y con un test.

**Tests de aceptación**
1. `tests/causaLatencia.test.ts` (solo si el paso 1 bis no concluyó artefacto): rojo antes, verde después.
2. En `tests/politicaRed.test.ts` (nuevo `describe("anotarExterna")`), rojos hoy porque las funciones no se exportan:
   - con `peticion = { url: vi.fn(() => "https://externo.test/a.js") }` y base `http://127.0.0.1:4321/`, el mapa queda con **una clave de tipo `string`**
     igual a `"https://externo.test/a.js"` y valor 1; ninguna clave es de tipo `function`; `expect(peticion.url).toHaveBeenCalledTimes(1)`;
   - dos llamadas con la misma URL → valor 2 y `peticion.url` llamado exactamente 2 veces (una por llamada); una URL `http://127.0.0.1:4321/x.css`
     (mismo host y puerto) o `data:…` no se anota;
   - `clasificarUrl("no es url", base).tipo === "externo"` (fail closed, como hoy).
3. Tres corridas seguidas del arnés: cada una contiene **dos** líneas `PASS` para `[4] Red` (build sin configurar y build configurado); y, si no se concluyó
   artefacto, sale con 0 y contiene una línea `PASS` para `[2c]` (no «NO VERIFICABLE»); si se concluyó artefacto, el único FAIL permitido es `[2c]`.

**Rojo focal:** `env -C astro-front npx vitest run tests/causaLatencia.test.ts tests/politicaRed.test.ts` (si se concluyó artefacto: solo
`tests/politicaRed.test.ts`).
**Verificación** (sin artefacto): `env -C astro-front npx vitest run && for i in 1 2 3; do o=$(env -C astro-front node scripts/verificar-visual.mjs) || exit 1; echo "$o" | grep -qE '^PASS +\[2c\]' || exit 1; [ "$(echo "$o" | grep -cE '^PASS +\[4\] Red')" -eq 2 ] || exit 1; done`
**Verificación** (con artefacto): `env -C astro-front npx vitest run && for i in 1 2 3; do o=$(env -C astro-front node scripts/verificar-visual.mjs); echo "$o" | grep -q '^Resumen:' || exit 1; echo "$o" | grep -E '^FAIL ' | grep -qvE '^FAIL +\[2c\] ' && exit 1; [ "$(echo "$o" | grep -cE '^PASS +\[4\] Red')" -eq 2 ] || exit 1; done`
**Commit:** `fix(front): <causa concreta> — la red del build configurado queda limpia<y la interacción vuelve bajo 200 ms, si aplica>`
`-- astro-front/scripts/verificar-visual.mjs astro-front/scripts/politica-red.mjs astro-front/tests/politicaRed.test.ts <astro-front/tests/causaLatencia.test.ts y componentes tocados, si aplica, listados explícitamente>`

## Tarea 2 · Usar los assets generados (logos, vídeo con pausa, malla)

**Pasos previos**
1. `npm i -D --save-exact node-html-parser sharp` y `npm audit --omit=dev`. Comprobar `ffmpeg -version` y `ffprobe -version` (si falta, parar y reportar).
2. Añadir `id="cifras"` a la `<section>` de `Cifras.astro:10` (único cambio en ese archivo en esta tarea).
3. `astro-front/tests/helpers/fixture-texto.mjs` exporta `extraerTexto(html)` → `{ cifras: string, metodo: string, numCifras: number }`: parsea con
   `node-html-parser`, toma el `textContent` de `#cifras` y `#metodo` normalizado (espacios en blanco colapsados a uno y `trim`) y cuenta
   `[data-cifra][data-valor]` dentro de `#cifras`; lanza un error claro si un selector da `null` o texto vacío. El mismo archivo, ejecutado como script
   (`node tests/helpers/fixture-texto.mjs`), y **solo** entonces (guarda `if (process.argv[1] && import.meta.url === pathToFileURL(process.argv[1]).href) { … }`;
   importarlo nunca escribe nada), lee `dist/index.html` y escribe `astro-front/tests/fixtures/texto-antes.json`. Se ejecuta con el build
   **antes** de cualquier otro cambio de la landing (`npm run build` con solo el `id="cifras"` añadido).

**Pasos**
1. Encabezado: **no cambia** (el texto HTML «Next-IA»/«Powered by Hefesto» a 10,5 px se lee; el SVG a 32 px no).
2. Pie (`PieDePagina.astro`): se **reemplazan** las líneas `:15-18` (el `<div>` con `<Monograma>` y `<span>Next-IA</span>`) por
   `<img src="/brand/next-ia-logo-navbar.svg" alt="Next-IA, Powered by Hefesto" width="320" height="88" class="h-auto max-w-full">`
   (tamaño nativo, se encoge en móvil sin desbordar), se **elimina** la píldora «Powered by Hefesto» (`:24-29`, ya dicha por el logo y su `alt`) y se
   quita el `import Monograma` (`:2`). El párrafo descriptivo (`:19-23`) se conserva intacto.
3. `git mv` de `astro-front/public/brand/next-ia-logo-vertical.svg`, `next-ia-logo-navbar.png` y `next-ia-logo-vertical.png` a `astro-front/docs/marca/`,
   con `astro-front/docs/marca/README.md` de una línea (entregables de marca para redes y documentos).
4. Hero (`Hero.astro`): dentro del contenedor `-z-10` existente (`Hero.astro:21`), primero
   `<video id="video-hero" data-loop-cine class="absolute inset-0 h-full w-full object-cover" muted loop playsinline preload="none" poster="/video/hero-poster.webp" aria-hidden="true" tabindex="-1" width="1280" height="720">`
   con `<source>` webm y luego mp4 (**sin `autoplay`**; `width`/`height` = dimensiones reales de `hero-loop.webm` por `ffprobe`), después
   `<div data-velo-hero aria-hidden="true">`, y después las capas `data-parallax` existentes. Actualizar el comentario de `Hero.astro:17-20` para que
   describa el vídeo local con póster y el velo (deja de ser «cero imágenes y cero peticiones»).
   En `global.css`: `[data-velo-hero]{position:absolute;inset:0;background-color:color-mix(in srgb,var(--hf-bg) NN%,transparent)}` con `NN` elegido para
   cumplir el test 8.
5. Pausa (WCAG 2.2.2) para **todos** los `video[data-loop-cine]` (hero y `#proceso`):
   - Ubicación: cada botón es el **último hijo** de su `<section>` (`<section id="hero">` en `Hero.astro`, `<section id="proceso">` en `SeccionCine.astro`;
     así es el último elemento enfocable de la sección en el orden de tabulación), **fuera** del contenedor `-z-10` (que en el hero es `aria-hidden` y
     `pointer-events-none`), con las clases de posición exactas `absolute bottom-4 right-4 z-10`; solo si el script de solape (abajo) falla con ellas,
     `absolute top-4 right-4 z-10`. Ninguna otra posición.
   - Solape: script fuera del repo `/home/cesar/.local/state/minimax-arquitecto/next-ia-dcff37094dc8/nextia-completar/solape-pausa.mjs` que levanta
     `astro preview` sobre `dist`, abre la página con Playwright con `reducedMotion: "no-preference"` a 1440×900 y a 390×844, espera a que los botones
     pierdan `hidden`, y para cada botón compara su `getBoundingClientRect()` con el de cada elemento visible de su sección que tenga texto propio no vacío
     (excluido el botón) y con el del `header`: sale ≠ 0 si alguno se cruza. Además tabula hasta cada botón y sale ≠ 0 si el botón enfocado no tiene
     `outline-width` ≥ 2 px o si su rectángulo se cruza con el del `header`. Guarda una captura por sección y viewport junto al script. Se ejecuta con
     `verificar.sh nextia-completar 2 'env -C astro-front npm run build && node /home/cesar/.local/state/minimax-arquitecto/next-ia-dcff37094dc8/nextia-completar/solape-pausa.mjs'`.
   - Marcado: `<button type="button" hidden aria-controls="<id del vídeo>" aria-pressed="false" data-pausa-video class="absolute bottom-4 right-4 z-10 inline-flex min-h-[44px] min-w-[44px] items-center justify-center rounded-[var(--hf-radius)] border border-hf-border-3 bg-hf-surface px-4 text-[13px] font-semibold text-hf-text">`
     (cadena exacta; la única variante permitida cambia `bottom-4` por `top-4`)
     (fondo opaco de superficie: el texto no queda sobre el vídeo en movimiento; `--hf-text` sobre `--hf-surface` ya lo mide `contrast.mjs`; foco con el
     `:focus-visible` global de `global.css:289`). **Texto fijo** y distinto por vídeo: «Pausar vídeo de fondo del inicio» (`aria-controls="video-hero"`)
     y «Pausar vídeo de fondo del proceso» (`aria-controls="loop-cine"`: el vídeo de `SeccionCine` ya tiene `id="loop-cine"`, no se renombra). El estado lo
     comunica solo `aria-pressed` (patrón de botón conmutador de la WAI-ARIA APG: el texto no cambia).
   - `src/scripts/pausa-video.ts` exporta `iniciarPausaVideo(doc = document, mm = (q) => window.matchMedia(q))` (nunca `window.matchMedia` suelto: fuera de `window` lanza `TypeError: Illegal invocation`): por cada `button[data-pausa-video]`, busca
     `doc.getElementById(aria-controls)`; si no existe o su `tagName` no es `VIDEO`, el botón **queda `hidden`** y no se le asocia nada. Si existe y
     `mm('(prefers-reduced-motion: reduce)').matches` es falso, le quita `hidden`; al clic, si `aria-pressed="false"` llama a `video.pause()`, pone
     `data-pausado="true"` en el vídeo y `aria-pressed="true"`; si es `"true"`, llama a `play()`, quita `data-pausado` y pone `aria-pressed="false"`.
   - Se importa y llama desde el `<script>` de `Hero.astro:193-200` (no desde `iniciarVideo`, que llega diferido).
   - `video.ts`: único cambio, no llamar a `play()` si `video.dataset.pausado === "true"`.
   - API común de `data-pausado`: las dos piezas usan **solo** `video.dataset.pausado = "true"` y `delete video.dataset.pausado` (nunca
     `setAttribute`/`removeAttribute`/`getAttribute` para este atributo). Los objetos falsos de los tests tienen `dataset: {}` y los tests 9 y 12 leen y
     escriben `dataset`.
6. `fondos/malla.svg` en `#arquitectura` (`Arquitectura.astro:12`, hoy `relative border-b border-hf-border bg-hf-bg`, sin `isolate`): añadir
   `isolate overflow-hidden` a la `<section>` (sin `isolate`, una capa `-z-10` quedaría bajo su propio `bg-hf-bg`) e insertar como **primer hijo**
   exactamente `<div aria-hidden="true" class="pointer-events-none absolute inset-0 -z-10 bg-[url('/fondos/malla.svg')] bg-repeat opacity-[0.15]"></div>`.
   Prohibido poner `opacity` en la sección.
7. Foco: el reporte cita `[5d]` antes (línea base de la Tarea 0, paso 0) y después; el número de «elementos enfocados por teclado» debe subir en 2. Si no
   sube (p. ej. porque ese contexto del arnés no muestra los botones), lo cubre la comprobación de foco y cabecera del script de solape, y se dice.
8. LCP: correr el arnés y citar en el reporte `[2a] LCP` antes (línea base de la Tarea 0, paso 0) y después. Si sube más de 300 ms respecto de la línea
   base, o pasa de 2.000 ms: **parar y reportar** (no se cambia la forma de medir ni se quita el póster sin decisión del arquitecto).

**Tests de aceptación** (todos rojos hoy)
`tests/assetsLanding.test.ts`:
1. `dist/index.html` existe; si no, falla con «correr npm run build».
2. En `dist/**/*.{html,css,js}` (nunca binarios) aparecen `/brand/next-ia-logo-navbar.svg`, `/fondos/malla.svg`, `/video/hero-loop.webm`,
   `/video/hero-loop.mp4`, `/video/hero-poster.webp`.
3. Cada archivo de `public/` (recorrido recursivo de la raíz, `brand/`, `fondos/`, `texturas/`, `video/`) aparece como `/<ruta relativa>` en
   `dist/**/*.{html,css,js}`. **Lista blanca vacía**: la raíz solo tiene `favicon.svg` (en `<link rel="icon">`) y `og-image.png` (en
   `<meta property="og:image">`, URL absoluta que termina en `/og-image.png`); ambos ya aparecen. Si mañana aparece un archivo nuevo sin uso, el test falla.
4. El `<video id="video-hero">` tiene `data-loop-cine`, `poster`, `muted`, `playsinline`, `preload="none"`, `aria-hidden="true"`, la clase
   `absolute inset-0 h-full w-full object-cover`, `width` y `height` iguales a los que da `ffprobe` sobre `public/video/hero-loop.webm` (mismo patrón que
   `contratoVisual.test.ts:176-193`) y **no** `autoplay`.
5. Por cada `video[data-loop-cine]` de `dist/index.html` (al menos `#video-hero` y `#loop-cine`) existe exactamente un
   `button[data-pausa-video][hidden][aria-controls="<id>"][aria-pressed="false"]`, que es `section.lastElementChild` de la `<section>` que contiene el vídeo,
   **no** tiene ancestro `[aria-hidden="true"]`, y su conjunto de clases es **exactamente** el de la cadena del paso 5 (o su variante con `top-4`); los textos son exactamente «Pausar vídeo de fondo del inicio»
   y «Pausar vídeo de fondo del proceso» (distintos).
6. El `<img>` del pie tiene `width="320"`, `height="88"`, `alt="Next-IA, Powered by Hefesto"` y las clases `h-auto` y `max-w-full`; el `footer` no contiene
   ningún `<svg>` (el `Monograma` era el único) ni ningún elemento cuyo texto propio recortado sea exactamente «Next-IA» o «Powered by Hefesto»;
   `PieDePagina.astro` no contiene `Monograma`; `header a[href="#contenido"]` conserva el texto «Next-IA» y «Powered by Hefesto» (encabezado intacto).
7. `public/brand/next-ia-logo-navbar.svg` existe; `public/brand/` no contiene `.png` ni `next-ia-logo-vertical.svg`; `docs/marca/` sí los contiene.
8. Contraste del hero: el píxel más claro (luminancia relativa WCAG) entre `hero-poster.webp` (con `sharp`) y los fotogramas de `hero-loop.webm`
   (`ffmpeg -i public/video/hero-loop.webm -vf fps=1 -f rawvideo -pix_fmt rgb24 -`) se compone, en este orden, con: el velo (`NN` leído de la regla
   `[data-velo-hero]`); la retícula a alfa `0.07 × 0.55`; el halo cian `rgb(6,182,212)` a alfa `0.30 × 0.45`; el halo naranja `rgb(249,115,22)` a alfa
   `0.34 × 0.40` (centro del degradado × opacidad de la capa: el peor caso, ignorando el `blur` que solo lo atenúa; colores y alfas leídos de
   `Hero.astro` con regex, no copiados). `--hf-bg`, `--hf-muted`, `--hf-ia` y `--hf-text` se leen con regex del bloque `:root` de `src/styles/global.css` (no de `paleta.json` ni
   copiados). Se componen **todos** los píxeles (del póster y de cada fotograma; la composición en sRGB con gamma no conserva el orden de luminancia,
   así que no se preselecciona el píxel) y se toma la luminancia relativa máxima del resultado: con ese color, ≥ 4,5:1 contra `--hf-muted`, contra `--hf-ia`
   (el «Powered by Hefesto» de 13 px, `Hero.astro:71`) y contra `--hf-text`. Lectura de
   fotogramas con `execFileSync("ffmpeg", [...], { maxBuffer: 512 * 1024 * 1024 })` a resolución completa (sin `scale`), y el caso declarado con
   `it(…, 60_000)`. Si `ffmpeg` falta, el test falla (no se salta).
14. En `dist/index.html`, `#arquitectura` tiene la clase `isolate`, ninguna clase `opacity-*`, y su `firstElementChild` tiene `aria-hidden="true"` y las
    clases `-z-10` y `bg-[url('/fondos/malla.svg')]`.
`tests/pausaVideo.test.ts` (sin jsdom; mocks de elemento, documento y `matchMedia`):
9. Con `reduce=false`: el botón pierde `hidden`; el clic llama a `pause()`, pone `data-pausado="true"` y `aria-pressed="true"`; otro clic llama a `play()`,
   quita `data-pausado` y pone `aria-pressed="false"`. En los dos clics el texto del botón **no cambia**.
10. Con `matchMedia('(prefers-reduced-motion: reduce)').matches === true`: el botón sigue con `hidden`.
11. Con `aria-controls` que no resuelve (o resuelve a un elemento que no es `VIDEO`): el botón sigue con `hidden` y un clic no lanza ni llama a nada.
13. Sin pasar `mm`: con `vi.stubGlobal("window", { matchMedia: function (q) { if (this !== window) throw new TypeError("Illegal invocation"); return { matches: false }; } })`,
   `iniciarPausaVideo(doc)` no lanza y el botón pierde `hidden`.
`tests/videoPausado.test.ts` (`vitest.config.ts:5` usa `environment: "node"`): `vi.stubGlobal` de `document` (`querySelectorAll` devuelve el vídeo falso),
`window` (`matchMedia` → `{ matches: false }`) e `IntersectionObserver` (clase que guarda el callback para invocarlo a mano con `[{ isIntersecting: true, target: video }]`);
`vi.unstubAllGlobals()` en `afterEach`:
12. Con `data-pausado="true"`, un `isIntersecting:true` simulado en el observador de `video.ts` no llama a `play()`; sin el atributo, sí.

**Rojo focal:** `env -C astro-front npx vitest run tests/assetsLanding.test.ts tests/pausaVideo.test.ts tests/videoPausado.test.ts`
**Verificación** (sin artefacto): `env -C astro-front npm run build && env -C astro-front npx vitest run && o=$(env -C astro-front node scripts/verificar-visual.mjs) && echo "$o" | grep -qE '^PASS +\[3b\] Contraste real · hero' && echo "$o" | grep -qE '^PASS +\[3b\] Contraste real · arquitectura'`
**Verificación** (con artefacto, regla 7): `env -C astro-front npm run build && env -C astro-front npx vitest run && o=$(env -C astro-front node scripts/verificar-visual.mjs); echo "$o" | grep -q '^Resumen:' && ! echo "$o" | grep -E '^FAIL ' | grep -qvE '^FAIL +\[2c\] ' && echo "$o" | grep -qE '^PASS +\[3b\] Contraste real · hero' && echo "$o" | grep -qE '^PASS +\[3b\] Contraste real · arquitectura'`
**Commit:** `feat(front): la landing usa el logo, el vídeo del hero con pausa y la malla generados; todo vídeo en bucle se puede pausar`
`-- astro-front/src/components/Cifras.astro astro-front/src/components/PieDePagina.astro astro-front/src/components/Hero.astro astro-front/src/components/SeccionCine.astro astro-front/src/components/Arquitectura.astro astro-front/src/scripts/pausa-video.ts astro-front/src/scripts/video.ts astro-front/src/styles/global.css astro-front/public/brand astro-front/docs/marca astro-front/tests/assetsLanding.test.ts astro-front/tests/pausaVideo.test.ts astro-front/tests/videoPausado.test.ts astro-front/tests/helpers astro-front/tests/fixtures/texto-antes.json astro-front/package.json astro-front/package-lock.json`

## Tarea 3 · Piezas del kit Hefesto UI portadas a Astro con la paleta Next-IA

Se porta marcado y accesibilidad de `filament-admin/vendor/hefesto/laravel-ui/resources/views/components/{kpi,brand-stripe}.blade.php` (solo lectura).
`Stat`, `Stepper`, `Badge` y `Card` quedan **fuera de alcance** (ver abajo). **El aspecto actual de las cifras manda**: del kit se toma la estructura
(valor, rótulo, hint) y `data-hf`; **sin** la franja de acento izquierda, bordes, sombra ni padding nuevos; colores, tamaños y márgenes siguen siendo
los de `Cifras.astro:16-24` (`mt-3` en la etiqueta, `mt-1.5` en el detalle).

**Pasos**
1. `global.css`, en el bloque `:root` de `:30` (**no** en `@theme inline` de `:134`, que Tailwind 4 poda si ninguna utilidad lo usa): definir `--hf-brand-slate: #475569`, `--hf-hint: var(--hf-muted)` (alias: así `contrast.mjs` ya lo mide vía `--hf-muted`; ningún hex
   nuevo para el hint) y `--hf-shadow: 0 1px 2px 0 rgb(2 6 23 / 0.4);` (literal; para futuros consumidores, `Kpi` no lo usa), más **cualquier** otro token que use `Kpi` portado y no exista.
   `paleta.json` no se toca.
2. `astro-front/src/components/hefesto/Kpi.astro`: raíz `<div data-hf="kpi">`, `interface Props { etiqueta: string; detalle?: string; class?: string }`,
   estilos con clases que leen `var(--hf-*)`. Mapeo explícito: el **slot por defecto** es el valor (Cifras pasa `<span data-cifra data-valor={…}>{…}</span>`)
   y va con `color: var(--hf-accent)` y la tipografía actual (`hf-num`, `clamp(2.25rem,6vw,3rem)`, negrita); `etiqueta` → el `label` del kit, con
   `color: var(--hf-text)` a 14 px seminegrita (como hoy, **sin** mayúsculas); `detalle` → el `hint` del kit, con `color: var(--hf-hint)` a 13 px.
   Sin prop `tone` (la landing no la usa).
3. `astro-front/src/components/hefesto/BrandStripe.astro`: raíz `<div role="presentation" aria-hidden="true" data-hf="brand-stripe">` con
   `class` del consumidor + `w-full shrink-0 overflow-hidden` y `style="height:<alto>px"` (prop `alto`, por defecto 4). **No declara `display`** (ni
   utilidad `flex`/`block` ni CSS): lo pone el consumidor. **Sin bloque `<style>`.** Tres `<i class="flex-1 border-t">` (grosor actual: 1 px de borde
   dentro de 4 px de alto, como `FranjaMarca.astro:20-24`; no se adopta el borde de alto completo del kit, para no cambiar el encabezado), en este orden,
   con `style="border-top-color:var(--hf-accent)"`, `var(--hf-ia)` y `var(--hf-brand-slate)`.
4. Reescribir `Cifras.astro` con `Kpi`: se conservan la `<section id="cifras">`, el `<ul>` y un `<li data-reveal>` por cifra, con **un** `<Kpi>` dentro de cada
   `li` (nunca un `<div>` hijo directo del `<ul>`), y el párrafo final intacto. Reescribir `FranjaMarca.astro` con `BrandStripe`: `FranjaMarca` tiene `class`
   por defecto `"flex"` (el pie, `PieDePagina.astro:9`, la usa sin `class` y la sigue viendo) y pasa a `BrandStripe` **solo** el `class` recibido;
   `Encabezado.astro:17` sigue pasando `hidden md:flex` y no se toca. Ambos importan desde `./hefesto/`. `CicloMigracion.astro` no se toca.

**Tests de aceptación** (`tests/kitHefesto.test.ts`; todos rojos hoy)
1. `Cifras.astro` contiene `from "./hefesto/` y `<Kpi`; `FranjaMarca.astro` contiene `from "./hefesto/` y `<BrandStripe`; no existe
   `src/components/hefesto/Stat.astro`.
2. En `dist/index.html`: `#cifras ul > li[data-reveal] > [data-hf="kpi"]` existe y su número es igual a `numCifras` de `tests/fixtures/texto-antes.json`;
   `#cifras ul` no tiene hijos directos que no sean `li`; `header [data-hf="brand-stripe"]` tiene **exactamente tres** `<i>` y sus `style` contienen,
   **en este orden**, `border-top-color:var(--hf-accent)`, `border-top-color:var(--hf-ia)` y `border-top-color:var(--hf-brand-slate)`;
   y en `dist/_astro/*.css` aparecen definidos con un hex `--hf-accent`, `--hf-ia` y `--hf-brand-slate` (regex sin distinguir mayúsculas y con hex
   abreviado, p. ej. `/--hf-brand-slate:\s*#[0-9a-f]{3,8}\b/i`), y `--hf-hint` y `--hf-shadow` aparecen declarados.
3. En `src/components/hefesto/*.astro`, sin comentarios, no hay coincidencias de `/#[0-9a-f]{3,8}\b|rgba?\(|hsla?\(|oklch\(/i` ni de
   `/\b(?:text|bg|border|fill|stroke)-(?:white|black|(?:red|orange|cyan|blue|slate|gray|zinc|neutral)-\d{2,3})\b/`.
4. `extraerTexto` importado de `tests/helpers/fixture-texto.mjs` (la **misma** función que generó la fixture) aplicado a `dist/index.html` devuelve
   exactamente el objeto de `tests/fixtures/texto-antes.json`. El test lee `mtime` y contenido de `texto-antes.json` **antes** del `import` dinámico del
   helper y comprueba que no cambiaron después.
5. Cada `var(--hf-xxx)` sin valor de respaldo usado en `src/components/hefesto/*.astro` aparece declarado en `src/styles/global.css`; `--hf-hint` está
   declarado como `var(--hf-muted)`. `Kpi.astro` usa `var(--hf-accent)` para el valor y `var(--hf-text)` para la etiqueta (o las utilidades
   `text-hf-accent`/`text-hf-text`), y no contiene `uppercase`, `text-transform`, `border-l`, `shadow` ni `var(--hf-shadow)`.
6. La franja no rompe el `hidden md:flex`: el elemento `header [data-hf="brand-stripe"]` de `dist/index.html` tiene las clases `hidden` y `md:flex` y
   ninguna clase `flex` ni `block` sin prefijo; el `[data-hf="brand-stripe"]` de `footer` tiene la clase `flex`; y **ningún** CSS de
   `dist/_astro/*.css` tiene una regla cuyo selector contenga `brand-stripe` y declare `display` (regex `/[^{}]*brand-stripe[^{}]*\{[^}]*\bdisplay\s*:/`).
7. `node scripts/contrast.mjs` ≥ 36/36 y el arnés según la regla 7 (cubiertos por el comando de verificación).

**Rojo focal:** `env -C astro-front npx vitest run tests/kitHefesto.test.ts`
**Verificación** (sin artefacto): `env -C astro-front npm run build && env -C astro-front npx vitest run && env -C astro-front node scripts/contrast.mjs && env -C astro-front node scripts/verificar-visual.mjs`
**Verificación** (con artefacto, regla 7): `env -C astro-front npm run build && env -C astro-front npx vitest run && env -C astro-front node scripts/contrast.mjs && { o=$(env -C astro-front node scripts/verificar-visual.mjs); echo "$o" | grep -q '^Resumen:' && ! echo "$o" | grep -E '^FAIL ' | grep -qvE '^FAIL +\[2c\] '; }`
**Commit:** `feat(front): cifras y franja con piezas del kit Hefesto portadas a Astro y a la paleta Next-IA`
`-- astro-front/src/components/hefesto astro-front/src/components/Cifras.astro astro-front/src/components/FranjaMarca.astro astro-front/src/styles/global.css astro-front/tests/kitHefesto.test.ts`

## Tarea final

`verificar.sh nextia-completar final '<cmd>'`, una vez por comando: `env -C astro-front npm run build` · `env -C astro-front npx vitest run` ·
`env -C astro-front npx astro check` · `env -C astro-front node scripts/contrast.mjs` · el arnés (sin artefacto:
`env -C astro-front node scripts/verificar-visual.mjs`; con artefacto: `o=$(env -C astro-front node scripts/verificar-visual.mjs); echo "$o" | grep -q '^Resumen:' && ! echo "$o" | grep -E '^FAIL ' | grep -qvE '^FAIL +\[2c\] '`) ·
`red-team-fuzzer astro-front` · `universal-pattern-detector --with-semgrep astro-front`.
Capturas del arnés (escritorio y móvil) en `astro-front/docs/capturas/`: quedan como evidencia local (ruta ignorada, `.gitignore:62`) y se citan
en el reporte por ruta; **no** se commitean. Actualizar `docs/ESTADO.md` con lo real (incluida, si aplica, la conclusión de que `[2c]` es artefacto de
`astro dev`, con las medianas de dev y de preview). Antes del commit, `git status --porcelain -- astro-front docs` solo debe mostrar `docs/ESTADO.md`
(lo de `filament-admin/` es de `nextia-panel` y no se mira ni se toca); commit `docs(estado): landing completa con assets, kit Hefesto y arnés en verde` `-- docs/ESTADO.md`; en la rama «artefacto» el mensaje es
`docs(estado): landing completa con assets y kit Hefesto; arnés en verde salvo [2c] en astro dev (INP del build: N ms)` y `docs/ESTADO.md` registra
`[2c]` en dev como **deuda abierta** con las medianas de dev y de preview y la ruta del script de diagnóstico. Después `git status --porcelain -- astro-front docs` vacío.

## Sellado forzado (César, 10-dic)

César autorizó 5 rondas de crítica y luego forzar; el arquitecto recibió 2 rondas extra si quedaba una objeción mayor. Rondas: 1-5 (plan previo), 6, 7,
8 y 9. Las 9 objeciones de la ronda 9 se verificaron contra el código y **se aplicaron todas** (malla con `isolate` y test 14; diagnóstico de INP que
mide dev y preview con el mismo código y exige reproducir el fallo; premisa de `reducedMotion` corregida y foco/cabecera en el script de solape y `[5d]`;
cita `:1469` reetiquetada a `[5f]`; cadena de clases exacta del botón; API única `dataset.pausado`; guarda de script en `fixture-texto.mjs` y
comprobación de `mtime`; `Kpi` sin franja ni sombra y `--hf-shadow` literal; contraste del hero contra `--hf-muted`, `--hf-ia` y `--hf-text`). Se sella
con `ARQ_CRITICA_PLAN=0` sin una ronda 10. Pendientes, todos menores (ninguno es bloqueo, seguridad ni un test que no verifique):
- **v10 sin crítica propia.** Las correcciones de la ronda 9 no pasaron por otra crítica. Es menor porque cada una endurece una prueba o fija un literal,
  sin abrir caminos nuevos; el revisor de cada tarea las contrasta igual.
- **Scripts de diagnóstico escritos por el constructor** (`diagnostico-inp.mjs`, `solape-pausa.mjs`, fuera del repo). Su código de salida queda en
  `verificacion.txt` por `verificar.sh`, pero su corrección depende de que el revisor los lea. Es menor: la rama que relajan (`[2c]` en dev) exige
  reproducir el fallo de dev con el mismo código, y queda escrita como deuda abierta en `docs/ESTADO.md`.
- **Numeración de tests no secuencial** en la Tarea 2 (13 y 14 aparecen antes de 12). Cosmético.

## Fuera de alcance

`filament-admin/` (va en `nextia-panel`, incluidos `DumpHtmlTest.php`, `ProbeTest.php`, `SinPeticionesATercerosTest.php` y `AvatarProviders/`), el repo
`hefesto-laravel-ui`, push/PR/merge/despliegue, n8n, backend del chatbot, `paleta.json`, `CicloMigracion.astro`, el encabezado (`Encabezado.astro`),
`Stat` (genera ids desde el rótulo con `role="group"`/`aria-labelledby` y CSS propio, `stat.blade.php:49-50`: no se porta), `Stepper` (anuncia
«paso actual» con `aria-current="step"`, semántica falsa en una sección que solo describe un método, y corta el texto con `white-space:nowrap`),
`Badge` y `Card`, la prop `tone` de `Kpi`, los textos de la landing (salvo el bloque de marca del pie, que pasa al logo y su `alt`), usos nuevos de
`aurora.svg`, `grano.webp` o `cinta-*`, en `video.ts` todo salvo la comprobación de `data-pausado`, umbrales y forma de medir de `[2c]` (incluido
cambiar el arnés para medir contra el build), las peticiones fallidas a `*.invalid` del build configurado, y commitear `astro-front/docs/capturas/`.

PLAN_LISTO
