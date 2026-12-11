# Plan `linea-hefesto-studio` — hefesto-studio.cl con la hoja del kit: oscuro por omisión, crema solo por elección, solo `var(--hf-*)`

> Contrato confirmado por dev-2c (1-dic): kit-linea-original saldrá como hefesto-laravel-ui v0.3.0 (tag de César) y
> llenará `<SHA_KIT>` al llegar a develop. «sistema» → `data-hf-theme="system"` (nunca removeAttribute); la ruta POST
> es del anfitrión (con backend): lista blanca oscuro|claro|sistema y 422 ante otro valor. Selector en orden Oscuro,
> Claro, Sistema; sin cookie queda marcado «Oscuro».

BORRADOR (2026-12-01). **No sellar** hasta completar `<SHA_KIT>` (lo publica dev-2c cuando `kit-linea-original` esté
en `develop` de `hefesto-laravel-ui`). Este plan **se apila sobre la rama del kit**: la hoja se copia desde ese commit
y ningún paso se ejecuta antes de que exista en `origin/develop` del kit.

Repo `hefesto-studio-docker` (GitHub `buguenocesar92/hefesto-studio-docker`, checkout `~/Dev/personal/hefesto-studio-docker`).
Entidad: Hefesto/personal. Worktree propio `~/ai-worktrees/linea-hefesto-studio` (nunca `/tmp`), rama
`feature/claude-linea-hefesto` desde `origin/main` (`a4ef8b0` al leer). Antes de crear el worktree se comprueba que
`bugfix/claude-exposicion-interna` (worktree `~/ai-worktrees/studio-exposicion`, borra información interna de textos)
y `feature/claude-calidad-mundial` (worktree `~/ai-worktrees/calidad-hefesto-studio-docker`, con
`portable/server.mjs` modificado y `portable/estatico.mjs` sin seguimiento) estén fusionadas o descartadas: las tres
tocan `src/data/studio-fragments.json`, `dist/` o `portable/`. Si alguna sigue abierta, `bloqueo.md` y no se sigue.
El repo no tiene `origin/develop`: si `git ls-remote origin develop` sigue vacío, el PR va a `main`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Contrato fijo del kit** (dev-2c, borrador `~/Dev/reports/personal/hefesto-laravel-ui-planes-borrador/plan-kit-linea-original.md`,
decisiones 1, 2 y 5–9): hoja `resources/css/hefesto-ui.css` (CSS plano) copiada al sitio citando `<SHA_KIT>` · el
oscuro es `:root` y gana sin atributo con cualquier preferencia del sistema · crema = `data-hf-theme="light"` (también
anidado) · `data-hf-theme="system"` sigue `prefers-color-scheme: light` solo con ese valor · cookie **`hf-tema`**:
`oscuro → dark`, `claro → light`, `sistema → system`; sin cookie o valor desconocido → oscuro · meta `color-scheme`
`dark` por omisión · pila tipográfica del sistema · el consumidor usa **solo** `var(--hf-*)`. Atributo
`data-hf-theme` en `<html>` con valores `dark|light|system`. En el contrato del kit, donde hay backend la cookie la
escribe una ruta POST del servidor con CSRF y throttle (equivalente a `cookie()->forever()`: `Max-Age` 5 años,
`Path=/`, `SameSite=Lax`, `Secure`) y el mapeo lo hace el servidor al renderizar. El sitio es SSG
(`astro.config.mjs:7` `output: 'static'`) publicado en Cloudflare Pages **sin backend que escriba ni lea la cookie**
(`portable/` sirve `dist/` tal cual en el contenedor y no se toca aquí): aplica la **variante estática** de abajo.

### Variante estática del contrato

| Contrato del kit (con backend) | hefesto-studio.cl (estático) | Por qué |
|---|---|---|
| Ruta POST escribe `hf-tema` | El selector (`/tema-hefesto.js`) escribe `hf-tema` con `document.cookie` | No hay ruta del servidor que la reciba |
| CSRF en la ruta | **Sin CSRF** | No hay estado del servidor que mutar: la cookie solo cambia el navegador de quien elige, y un sitio ajeno no puede escribir cookies de este host |
| Throttle en la ruta | Sin throttle | No hay petición al servidor |
| `HttpOnly` | **No `HttpOnly`** | La lee el script en línea del `<head>`; solo contiene `oscuro|claro|sistema` |
| `Max-Age` 5 años, `Path=/`, `SameSite=Lax`, `Secure` | `Max-Age=157680000`, `Path=/`, `SameSite=Lax`, `Secure` (solo en `https:`) | Mismo efecto que `cookie()->forever()` |
| El servidor mapea al renderizar | El script en línea del `<head>` hace **el mismo mapeo con lista blanca** antes de pintar | No hay render en servidor |
| `oscuro|claro|sistema` → `dark|light|system`, basura → `dark` | Idéntico | Contrato |

`resolverTema()`, `TEMA_INICIAL_JS` y `TEMA_SELECTOR_JS` salen de **las mismas constantes** (`COOKIE_TEMA`,
`MAPA_TEMA`) de `src/lib/tema.ts`; las pruebas ejecutan los dos textos contra las funciones puras.

**Nota de origen:** la paleta del kit salió de este sitio (`plan-kit-linea-original.md:11`, «paleta, tema principal
oscuro y tipografía del sitio hefesto-studio.cl»). Los valores oscuros de hoy coinciden con los del kit (`--bg:#101110`,
`--panel:#191b19`, `--ink:#f0f0e8`, `--muted:#a5a79e`, `--line:#343630`, `--accent:#ff744b`): en oscuro el cambio
visible debe ser mínimo; el trabajo es de contrato (cookie, atributo, tokens) y de limpieza de literales.

## Diagnóstico

Leído en `~/ai-worktrees/studio-exposicion` = `origin/main` `a4ef8b0`. Versiones (`package.json`): astro ^7.4.4 (el
commit `f0e9596` subió el lock a 7.4.12), @astrojs/react ^7.1.2, react/react-dom ^19.3.1, typescript ^6.0.3, vitest
^5.0.5 (`vitest.config.ts:5` `include: ['tests/**/*.test.ts']`, entorno `node`), jsdom ^26.1.0. `npm test` = vitest +
cuatro pruebas DOM (`scripts/test-*.cjs`) que leen `dist/`. `portable/` es el servidor Node que sirve `dist/` en
producción (`Dockerfile:7-10`, `portable/server.mjs:20`), con pruebas `node:test` en `portable/tests/`. **`dist/` está
versionado** (1096 archivos; los commits tocan fuente y `dist/` juntos, p. ej. `6467d69`). No hay Playwright de npm.

**Dónde vive el HTML de la portada.** `src/pages/index.astro:14-15` lee `src/data/studio-fragments.json` (1,9 MB, 20
líneas, JSON con sangría de 2 espacios) y vuelca `head_inner` (`:41`), `header_html` (`:44`), `sections` (`:46-52`) y
`after_main` (`:54`) con `set:html`. Ningún script del repo genera ese JSON: se edita a mano. `:39`
`<html lang="es-CL" data-theme="dark">`.

**Tema hoy (localStorage `hefesto-theme`, atributo `data-theme`, el SO por omisión)** — cinco implementaciones:
1. `head_inner`, primer `<script>` (296 bytes): `localStorage.getItem('hefesto-theme')||'system'` y
   `matchMedia('(prefers-color-scheme: dark)')` → `document.documentElement.dataset.theme`.
2. `after_main`, `<script id="hefesto-enhancements">` (23 KB): botones `[data-theme-button]` de `header_html`
   (`role="group" aria-label="Tema de color"`, orden Claro/Oscuro/Sistema, «Sistema» pulsado por omisión), guarda en
   `localStorage`, pone `meta[name="theme-color"]` a `'#f4f2eb'`/`'#101110'` (los 2 hex del bloque) y emite el evento
   `hefesto-theme`.
3. `after_main`, `<script id="hefesto-three">` (35 KB): escucha `hefesto-theme` y lee `dataset.theme==='light'` (×2) para
   el color de la cara (`0x59402c`/`0xd5c8ad`) y el uniforme `uLight`.
4. `src/components/studio/ProductPage.astro:45-51` y `KraftdoPage.astro:86-92`: el mismo script en línea; botones
   `[data-theme-choice]` (`ProductPage.astro:62-72`, `KraftdoPage.astro:99-109`) manejados por
   `public/proyectos/kraftdo/case.js` (una línea minificada).
5. `src/data/legal/*.html` (6 páginas completas, servidas tal cual por `src/pages/legal/[slug]/index.html.ts:12-18`):
   script en línea propio + botones `button[data-theme="light|dark|system"]`.
`src/pages/rubros/[id].astro:21`, `soluciones/[id].astro:22`, `casos/[slug].astro:20`: `data-theme="dark"` fijo, sin
script ni selector. **Ninguna página tiene `<meta name="color-scheme">`**; solo la portada trae
`<meta name="theme-color" content="#101110">`.

**CSP.** El sitio no declara CSP en `<meta>` ni en `public/_headers` (`:1-11`, solo `nosniff`, `SAMEORIGIN`,
`Referrer-Policy`, `Permissions-Policy`). La sirve el servidor de producción: `portable/security.mjs:30-42`,
`script-src 'self' 'unsafe-inline'` y `style-src 'self' 'unsafe-inline'`, justificado en `:9-14` (Three.js, GSAP y la
interfaz van en línea: `after_main` lleva 8 scripts en línea, `three-vendor` de 670 KB y `gsap-vendor` de 116 KB).
**Consecuencia para el script de tema:** con `'unsafe-inline'` corre sin hash; y **no se le puede agregar** su
`sha256` a `script-src`, porque en CSP nivel 2+ la presencia de un hash o nonce **anula** `'unsafe-inline'` y dejaría en
blanco los otros siete scripts. La tarea 3 lo fija con una prueba.

**Colores fijos y fuentes** (conteo con expresión regular sobre la fuente):

| Archivo | hex | `rgb(a)(` | `font-family` | otros |
|---|---|---|---|---|
| `head_inner` `<style id="tailwind-css">` (preflight compilado) | 14 | 2 | 3 | |
| `head_inner` `<style id="hefesto-theme">` (40 KB) | 258 | 0 | 4 (`Arial,Helvetica`, `'Courier New'`, `Georgia,serif`) | 86 reglas `[data-theme=light]` |
| `head_inner` 3.er `<style>` sin id (11,7 KB) · `#cv-stack-styles` | 18 · 1 | 0 | 1 · 0 | |
| `after_main` `hefesto-enhancements` | 2 | 0 | | 4 `hefesto-theme`, 6 `dataset.theme` |
| `after_main` `hefesto-three` | 0 (17 `0x……`) | | | luces y materiales WebGL |
| `public/proyectos/kraftdo/case.css` | 28 | 0 | 5 | `@font-face{font-family:Inter;src:local('Inter'),local('Arial')}`, 2 `[data-theme=light]` |
| `public/proyectos/products.css` · `public/kraftdo-feature.css` | 4 · 2 | 0 | 0 | |
| `public/unified.css`, `ecosystem.css`, `solutions.css` | 0 | 0 | 0 | ya leen variables |
| `src/components/react/SolutionConfigurator.tsx` (`style={{…}}` en `:98-259`) | 18 | 15 | 2 | |
| `src/components/react/RubroExplorer.tsx` (`:32-128`) | 11 | 10 | 3 | |
| `src/pages/rubros/[id].astro:55` | 0 | 1 (`rgba(255,255,255,0.16)`) | | más `style=` de caja en `:35`, `:38`, `:53` |
| `src/data/legal/*.html` (cada una) | 12 | 0 | 1 (`font:16px/1.7 …`) | `[data-theme=light]{--bg:#fff;…}` |

Variables propias en `hefesto-theme`: `--bg`, `--panel`, `--ink`, `--muted`, `--line`, `--accent`, `--paper`, `--ease`
(usos: `--line` 89, `--muted` 75, `--accent` 49, `--ink` 20, `--bg` 18, `--panel` 11, `--paper` 1 en
`.studio{background:var(--paper)}`, una banda crema dentro de la página oscura). La marca gigante del pie
`.footer-word{…color:#242820}` (`[data-theme=light]` `#d7dccb`/`#e9edf2`) ya lleva `aria-hidden="true"` en `after_main`:
es exactamente el `--hf-wordmark` del kit (decisión 8 del kit). No hay `@import` de fuentes ni `fonts.googleapis`.

**Movimiento y 3D.** `head_inner` tiene `@media(prefers-reduced-motion:reduce){…animation:none!important;transition:none!important…}`
y `HEFESTO.motion = !matchMedia('(prefers-reduced-motion: reduce)').matches` (`after_main`). La escena ya es mejora
progresiva: `.scene-fallback` visible hasta `.scene.is-ready`, y `hefesto-three` captura el fallo de `WebGLRenderer`
(«La escena 3D no está disponible. Se muestra el logo original.»).

**Pruebas que fijan el comportamiento viejo (o ya están rojas)**
- `scripts/test-unified.cjs:6`: **todo script de la raíz del repo** (`aa16c39`, `git rev-list --max-parents=0 HEAD`)
  debe seguir en `dist/index.html` con el mismo texto. Este plan reemplaza el script de tema de `head_inner` y cambia
  `hefesto-enhancements` y `hefesto-three`.
- `scripts/test-unified.cjs:7`: `dist/legal/<p>/index.html` idéntico al de la raíz. **Ya falla en `origin/main`**:
  `git diff --stat aa16c39 HEAD -- dist/legal` muestra `privacidad` y `proteccion-datos` cambiados por `6467d69`
  (Ley 21.855). La tarea 1 lo registra como línea base; este plan cambia las seis páginas legales.
- `scripts/test-kraftdo.cjs`: hace clic en `[data-theme-choice=dark]` y `[data-theme-choice=system]` y espera
  `dataset.theme` `dark`/`light` (con `matchMedia` falso).
- `src/data/legal/cookies.html` dice que el sitio «no crea cookies» de publicidad ni analítica y que **usa
  `localStorage`** para `hefesto-theme`; su control «borrar preferencias» promete que «el tema volverá a seguir el
  sistema». Con este plan el tema pasa a una **cookie** `hf-tema` y por omisión es oscuro: el texto legal queda falso si
  no se corrige (riesgo de transparencia, Ley 21.719 / política de cookies).

## Reglas de aislamiento (obligatorias)

- Prohibido `docker`, `podman`, `docker compose` (`compose.yaml`, `Dockerfile`, `portable/Caddyfile` no se ejecutan
  ni se editan) y prohibido inspeccionar contenedores, procesos o servicios ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ`, `systemctl show-environment`). Si algo lo exigiera: `bloqueo.md` y se detiene la tarea.
- Prohibido leer `.env`, `.env.example`, `portable/.env*`, llaves o credenciales de este u otros repos. El servidor de las
  capturas arranca con valores de relleno explícitos, como `portable/tests/integracion-admin.test.mjs:65-79`
  (`--import portable/tests/pg-falso.mjs`, `ADMIN_API_TOKEN` de 32+ caracteres inventado, `APP_URL=http://localhost:8080`).
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh` de la skill.
- Todo lo pesado (`npm ci`, `npm run build`, `npm test`, `npm --prefix portable ci`, el script de navegador) va por
  `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez; prohibido exportar `CARGA_MAX_*` o usar `nice`/`ionice`.
- La hoja copiada `src/styles/hefesto-ui.css` **no se edita nunca**: se reemplaza entera desde el kit. Un token que
  falte se pide al kit (`bloqueo.md`), no se declara en el sitio.
- `src/data/studio-fragments.json` se edita **solo** con `scripts/fragmentos.mjs` (tarea 1), nunca a mano ni con `sed`.
- No se tocan `three-vendor`, `gsap-vendor`, `modules/plantillas/`, `public/plantillas/` (plantillas de clientes por
  rubro, con paletas propias), `scaffolding-kit/`, `content/*.json` ni `portable/security.mjs` (la CSP no cambia).
- Navegador: siempre cerrado en `finally`, sin WebGL (`--disable-webgl --disable-3d-apis --disable-gpu`),
  `reduced_motion="reduce"`.
- Sin push, sin PR, sin merge, sin despliegue: los hace el cierre tras la parada de capturas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Una función pura de tres valores con lista blanca, dos textos de
  script generados desde las mismas constantes y sustitución de literales CSS por tokens. No hay jerarquía de objetos.
  Las cinco implementaciones de tema se reducen a una (es eliminar duplicación, no introducir un patrón).

## Decisiones de diseño

1. **Una sola fuente del contrato:** `src/lib/tema.ts` exporta `COOKIE_TEMA = 'hf-tema'`, `MAPA_TEMA`, las funciones
   puras y dos textos generados desde esas constantes: `TEMA_INICIAL_JS` (anfitrión, en línea en `<head>`) y
   `TEMA_SELECTOR_JS` (comportamiento de los botones). Las pruebas ejecutan ambos textos y los comparan con las
   funciones puras. Las cinco implementaciones de hoy desaparecen.
2. **Cabeza común** `src/components/hefesto/CabezaHefesto.astro`, que imprime `cabezaHefestoHtml()` de
   `src/lib/cabeza-hefesto.ts`: `<meta name="color-scheme" content="dark">`, `<script>` + `TEMA_INICIAL_JS` +
   `</script>`, `<style>` + la hoja del kit (importada con `?raw`) + `</style>` y
   `<script src="/tema-hefesto.js" defer></script>`. La hoja va **en línea** como el resto del CSS de la portada: no
   agrega una petición que bloquee el render (≈ 25 KB sin comprimir por página; con gzip del servidor, unos 5 KB).
   Todas las páginas Astro la ponen justo después de `<meta charset>` y `<meta name="viewport">`, antes de cualquier
   `<link rel="stylesheet">`. Las legales la reciben por el endpoint (`index.html.ts`), que la inserta tras
   `<meta charset="utf-8">` de `doc.html`.
3. **El script en línea** lee `document.cookie`, valida con `Object.prototype.hasOwnProperty.call(MAPA, v)`, pone
   `data-hf-theme` siempre (`dark` sin cookie válida) y ajusta el meta `color-scheme` (`dark` · `light` · `dark light`).
   Sin `localStorage`, sin `eval`, sin `try/catch` amplio. Compatible con la CSP actual por `'unsafe-inline'`
   (diagnóstico); la prueba de la tarea 3 impide que alguien le agregue un hash sin cubrir los demás scripts.
4. **`/tema-hefesto.js`** sale de `src/pages/tema-hefesto.js.ts` (endpoint estático que devuelve `TEMA_SELECTOR_JS`
   con `Content-Type: text/javascript; charset=utf-8`), así queda en `dist/tema-hefesto.js` y se carga con `src`. Hace:
   marca `aria-pressed` en todo `[data-hf-tema-opcion]` según el atributo; al pulsar, escribe la cookie, el atributo,
   el meta `color-scheme` y el `theme-color` (leyendo `--hf-bg` computado, sin literal), actualiza
   `[data-hf-tema-estado]` (`role="status"`, «Tema: Claro» / «Theme: Light» según `document.documentElement.lang`),
   emite `new Event('hefesto-theme')` y expone `window.hefestoTema = { esClaro() }` (`light`, o `system` con
   `prefers-color-scheme: light`); con `system`, el cambio del SO también emite `hefesto-theme`.
5. **Cookie** `hf-tema` (variante estática): la escribe solo JS con `document.cookie` (no puede ser `HttpOnly`: el
   script en línea la lee; sin CSRF porque no hay servidor que mutar), valores `oscuro|claro|sistema` validados con la
   lista blanca antes de escribir, `Path=/`, `Max-Age=157680000` (5 años, como `cookie()->forever()` del kit),
   `SameSite=Lax`, `Secure` solo con `location.protocol === 'https:'`. Sin `Domain`. No es dato
   personal; `cookies.html` la declara (tarea 4). La preferencia vieja de `localStorage` no se migra: el control de
   borrado de `cookies.html` la sigue limpiando.
6. **Botones unificados:** los tres grupos (portada `header_html`, `ProductPage`/`KraftdoPage`, legales) pasan a
   `<button type="button" data-hf-tema-opcion="oscuro|claro|sistema" aria-pressed>` con los rótulos del kit en orden Oscuro, Claro,
   Sistema (Oscuro primero por ser la omisión), dentro de un contenedor con `role="group"` y `aria-label="Tema de color"`, más un
   `<span data-hf-tema-estado role="status" class="visually-hidden|sr-only">` (la clase oculta que ya use cada hoja; si
   no hay, se agrega con tokens). Se conservan los atributos de traducción que ya tenga cada botón (`data-es`/`data-en`
   o `<span data-copy>`). Área ≥ 24×24 (≥ 44×44 a ≤ 680 px), estado pulsado con borde `--hf-accent` **y** peso 700
   (no solo color), foco `outline:3px solid var(--hf-focus)` (el que ya usa el sitio).
7. **Mapa de variables → tokens** (`hefesto-theme`, `case.css`, legales): `--bg`→`--hf-bg`, `--panel`→`--hf-panel`,
   `--ink`→`--hf-text`, `--muted`→`--hf-muted`, `--line`→`--hf-border`, `--accent`→`--hf-accent`, `--ease`→`--hf-ease`;
   `.btn-primary{…color:#161611}`→`--hf-on-accent`, hover `#ff916f`→`--hf-accent-strong`; `.nav-link{color:#c2c4ba}`→
   `--hf-muted`; textos de escena `#95998c`→`--hf-hint`; `.scene-number{color:#ffffff06}` y la rejilla
   `#25282266`→`color-mix(in oklch,var(--hf-text) 3%,transparent)` / `color-mix(in oklch,var(--hf-border) 40%,transparent)`;
   cabecera `#101110ed`→`color-mix(in oklch,var(--hf-bg) 93%,transparent)`; `.footer-word`→`var(--hf-wordmark)`;
   `.studio{background:var(--paper)}` → la sección `#estudio` lleva `data-hf-theme="light"` en su etiqueta (banda crema
   en los dos temas; los tokens se invierten dentro, decisión 7 del kit) y la regla pasa a `background:var(--hf-bg)`;
   estados ok/aviso/error → `--hf-{ok,warn,danger}-{fg,bg,border}`; campos → `--hf-surface`, `--hf-field-border`;
   sombras → `--hf-shadow*`. `font-family` → `var(--hf-font-sans)` (incluido `Georgia,serif` y el preflight de
   Tailwind) y `'Courier New',monospace`/`monospace` → `var(--hf-font-mono)`. Las 86 reglas `[data-theme=light] …`
   **se borran**: cada regla base usa un token que cambia solo con el tema. Si una regla clara no tiene equivalente con
   tokens, se resuelve con `color-mix()` de tokens; nunca con un selector de tema propio.
8. **Lo permitido además de `var(--hf-*)`:** `transparent`, `currentColor`, `inherit`, `none` y
   `color-mix(in oklch, var(--hf-*) N%, transparent|var(--hf-*))`. Variables propias que quedan: solo las de Tailwind
   (`--tw-*`, internas del preflight) y las que no son color (se listan en la prueba). Excepciones explícitas y
   acotadas: los colores de luces y materiales de `hefesto-three` (WebGL, no CSS: 15 constantes `0x……` que no dependen
   del tema) y `<meta name="theme-color" content="#101110">` de la portada (atado al `--hf-bg` de la hoja por prueba).
9. **3D:** `hefesto-three` deja de leer `dataset.theme` y usa `window.hefestoTema?.esClaro()`; nada más cambia en la
   escena. Sigue siendo mejora progresiva (la tarea 8 la mide sin WebGL).
10. **Islas React:** los `style={{…}}` con color o fuente de `SolutionConfigurator.tsx` y `RubroExplorer.tsx` pasan a
    clases en `src/styles/islas.css` (importado por cada isla) que leen tokens; los `style=` solo de caja se quedan.
    `rubros/[id].astro:55` pasa a una clase con `border-color:var(--hf-border)`.

## Tarea 1 — Línea base, ayudante de fragmentos y la hoja del kit copiada desde `<SHA_KIT>`

**Archivos:** `scripts/fragmentos.mjs` (nuevo), `src/styles/hefesto-ui.css` (nuevo, copia), `tests/support/hojaKit.ts`
(nuevo; ayudantes `leer`, `sinComentarios`, `HOJA`, `SEL_OSCURO`, `SEL_CREMA`, `bloque`, `hexDe`, `lum`, `contrast`:
mismo contenido que en el plan hermano `linea-hefesto-calify`, tarea 1), `tests/linea-hefesto.test.ts` (nuevo),
`.superpowers/minimax/linea-hefesto-studio/notas.md` (línea base).

**Paso 0 (antes de tocar nada, sobre el `dist/` versionado de la base):** `~/bin/carga-segura studio-test-base -- npm
test` y anotar en `notas.md` qué pasa y qué falla (se espera `test-unified.cjs:7` rojo, ver diagnóstico). Esa es la
línea base: al final no puede haber **ningún fallo nuevo**.

**`scripts/fragmentos.mjs`:** `leerFragmentos()` → objeto; `escribirFragmentos(obj)` →
`JSON.stringify(obj, null, 2) + '\n'`; CLI `node scripts/fragmentos.mjs comprobar` sale 0 si leer+escribir reproduce
el archivo byte a byte. Ninguna otra función.

**Copia de la hoja (literal):**

```bash
KIT=~/Dev/personal/hefesto-laravel-ui; SHA=<SHA_KIT>
git -C "$KIT" fetch origin develop
git -C "$KIT" merge-base --is-ancestor "$SHA" origin/develop || { echo "SHA_KIT fuera de develop del kit" > bloqueo.md; exit 1; }
{ printf '/* hefesto-laravel-ui@%s resources/css/hefesto-ui.css — copia sin editar; se reemplaza, no se edita */\n' "$SHA"
  git -C "$KIT" show "$SHA:resources/css/hefesto-ui.css"; } > src/styles/hefesto-ui.css
```

**Test (escribirlo primero) — inicio de `tests/linea-hefesto.test.ts`:**

```ts
import { describe, it, expect } from 'vitest';
import { readFileSync } from 'node:fs';
import { execFileSync } from 'node:child_process';
import { leer, sinComentarios, HOJA, SEL_OSCURO, SEL_CREMA, bloque, hexDe } from './support/hojaKit';

describe('T1: base', () => {
  it('el ayudante de fragmentos reproduce el JSON byte a byte', () => {
    expect(() => execFileSync('node', ['scripts/fragmentos.mjs', 'comprobar'])).not.toThrow();
  });
  it('la hoja del kit está copiada con su commit y es la línea original', () => {
    const cruda = leer(HOJA);
    expect(cruda.split('\n')[0]).toMatch(/^\/\* hefesto-laravel-ui@[0-9a-f]{40} resources\/css\/hefesto-ui\.css — copia sin editar; se reemplaza, no se edita \*\/$/);
    const h = sinComentarios(cruda);
    expect(h).not.toMatch(/prefers-color-scheme:\s*dark/);
    expect(h).toContain(SEL_CREMA);
    expect(h).toMatch(/prefers-color-scheme:\s*light\)\s*\{\s*\[data-hf-theme="system"\]/);
    expect(h).toMatch(/prefers-reduced-motion:\s*reduce\)\s*\{[^}]*--hf-dur:\s*0ms/);
    expect(h).not.toMatch(/@import|@font-face|fonts\.googleapis|fonts\.bunny/);
    expect(hexDe(h, bloque(h, SEL_OSCURO), '--hf-bg')).toBe('#101110');
    expect(hexDe(h, bloque(h, SEL_OSCURO), '--hf-wordmark')).toBe('#242820');
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/linea-hefesto.test.ts` → ≠ 0.
- Verde: `npx vitest run tests/linea-hefesto.test.ts` → `Tests  2 passed (2)`.
- `git -C ~/Dev/personal/hefesto-laravel-ui show <SHA_KIT>:resources/css/hefesto-ui.css | diff - <(tail -n +2 src/styles/hefesto-ui.css) && echo IDENTICA` → `IDENTICA`.
- `git diff --stat -- src/data/studio-fragments.json` → vacío (el ayudante no cambió nada).

## Tarea 2 — `src/lib/tema.ts`: resolución pura con lista blanca y los dos scripts generados

**Archivos:** `src/lib/tema.ts` (nuevo), `tests/tema.test.ts` (nuevo).

**Contrato exacto:**

```ts
export const COOKIE_TEMA = 'hf-tema';
export const VALORES_TEMA = ['oscuro', 'claro', 'sistema'] as const;
export type ValorTema = (typeof VALORES_TEMA)[number];
export type AtributoTema = 'dark' | 'light' | 'system';
export const MAPA_TEMA: Readonly<Record<ValorTema, AtributoTema>>; // congelado
export function resolverTema(valor: unknown): AtributoTema;           // lista blanca exacta; lo demás → 'dark'
export function leerCookieTema(cookies: string): string | undefined;  // nombre exacto, nunca lanza
export function colorSchemeDe(a: AtributoTema): 'dark' | 'light' | 'dark light';
export function valorDeAtributo(a: string | null): ValorTema;         // 'light'→'claro', 'system'→'sistema', resto→'oscuro'
export function cadenaCookieTema(v: ValorTema, https: boolean): string;
export const TEMA_INICIAL_JS: string;   // misma forma que el plan hermano de Calify (tarea 2), una línea, < 600 bytes
export const TEMA_SELECTOR_JS: string;  // decisión 4; IIFE sin dependencias, sin localStorage ni innerHTML
```

**Test (escribirlo primero) — `tests/tema.test.ts`:** los ocho casos del plan hermano `linea-hefesto-calify` (tarea 2:
lista blanca, hostiles `__proto__`/`constructor`/`'claro"><script>…'`/`'claro; Path=/'`/`'CLARO'`/`'light'`…, lectura
por nombre exacto, meta, atributo→valor, cadena de la cookie con y sin `Secure`, el script en línea ejecutado con
`new Function('document', TEMA_INICIAL_JS)` sobre un documento falso coincide con `resolverTema(leerCookieTema(c))`
para cada valor, y es mínimo), copiados con el mismo texto (incluida la cadena de la variante estática:
`hf-tema=claro; Path=/; Max-Age=157680000; SameSite=Lax; Secure`, sin `HttpOnly` ni `Domain`), más:

```ts
// @vitest-environment jsdom  (en un archivo aparte: tests/tema-selector.test.ts)
import { describe, it, expect, beforeEach } from 'vitest';
import { TEMA_SELECTOR_JS } from '../src/lib/tema';

beforeEach(() => {
  document.cookie = 'hf-tema=; Path=/; Max-Age=0';
  document.documentElement.setAttribute('data-hf-theme', 'dark');
  document.documentElement.lang = 'es-CL';
  document.head.innerHTML = '<meta name="color-scheme" content="dark"><meta name="theme-color" content="#101110">';
  document.body.innerHTML = `<div role="group" aria-label="Tema de color">
    <button type="button" data-hf-tema-opcion="oscuro" aria-pressed="false">Oscuro</button>
    <button type="button" data-hf-tema-opcion="claro" aria-pressed="false">Claro</button>
    <button type="button" data-hf-tema-opcion="sistema" aria-pressed="false">Sistema</button>
    <button type="button" data-hf-tema-opcion="hostil" aria-pressed="false">x</button>
    <span data-hf-tema-estado role="status"></span></div>`;
  window.matchMedia = ((q: string) => ({ matches: q.includes('light'), media: q, addEventListener() {}, removeEventListener() {} })) as never;
  new Function(TEMA_SELECTOR_JS)();
  document.dispatchEvent(new Event('DOMContentLoaded'));
});

describe('T2: comportamiento del selector', () => {
  const boton = (v: string) => document.querySelector<HTMLButtonElement>(`[data-hf-tema-opcion="${v}"]`)!;
  it('marca el botón del atributo actual', () => {
    expect(boton('oscuro').getAttribute('aria-pressed')).toBe('true');
    expect(boton('claro').getAttribute('aria-pressed')).toBe('false');
  });
  it('Claro: cookie, atributo, meta, estado anunciado y evento', () => {
    let eventos = 0; window.addEventListener('hefesto-theme', () => eventos++);
    boton('claro').click();
    expect(document.cookie).toContain('hf-tema=claro');
    expect(document.documentElement.getAttribute('data-hf-theme')).toBe('light');
    expect(document.querySelector('meta[name="color-scheme"]')!.getAttribute('content')).toBe('light');
    expect(document.querySelector('[data-hf-tema-estado]')!.textContent).toBe('Tema: Claro');
    expect(boton('claro').getAttribute('aria-pressed')).toBe('true');
    expect(eventos).toBe(1);
    expect((window as never as { hefestoTema: { esClaro(): boolean } }).hefestoTema.esClaro()).toBe(true);
  });
  it('Sistema: meta dark light y esClaro según el SO', () => {
    boton('sistema').click();
    expect(document.documentElement.getAttribute('data-hf-theme')).toBe('system');
    expect(document.querySelector('meta[name="color-scheme"]')!.getAttribute('content')).toBe('dark light');
    expect((window as never as { hefestoTema: { esClaro(): boolean } }).hefestoTema.esClaro()).toBe(true);
  });
  it('un valor fuera de la lista blanca no escribe nada', () => {
    boton('hostil').click();
    expect(document.cookie).not.toContain('hf-tema=hostil');
    expect(document.documentElement.getAttribute('data-hf-theme')).toBe('dark');
  });
  it('el texto del selector no usa localStorage, innerHTML ni eval', () => {
    expect(TEMA_SELECTOR_JS).not.toMatch(/localStorage|innerHTML|eval\(|document\.write/);
  });
});
```

`vitest.config.ts:5` incluye `tests/**/*.test.ts`: `tema-selector.test.ts` entra sin tocar la configuración.

**Verificación:**
- Rojo: `npx vitest run tests/tema.test.ts tests/tema-selector.test.ts` → ≠ 0.
- Verde: mismo comando → `Tests  13 passed (13)`.

## Tarea 3 — El anfitrión en todas las páginas, compatible con la CSP

**Archivos:** `src/lib/cabeza-hefesto.ts` (nuevo: `cabezaHefestoHtml(): string` e `insertarCabeza(html: string): string`,
que inserta tras la primera `<meta charset="utf-8">` y lanza si no la encuentra), `src/components/hefesto/CabezaHefesto.astro`
(nuevo: `<Fragment set:html={cabezaHefestoHtml()} />`), `src/pages/tema-hefesto.js.ts` (nuevo), `src/pages/index.astro`,
`src/components/studio/ProductPage.astro`, `src/components/studio/KraftdoPage.astro`, `src/pages/rubros/[id].astro`,
`src/pages/soluciones/[id].astro`, `src/pages/casos/[slug].astro`, `src/pages/legal/[slug]/index.html.ts`,
`src/data/studio-fragments.json` (con `scripts/fragmentos.mjs`: de `head_inner` se quitan `<meta charset="utf-8">` y el
primer `<script>` de tema; `index.astro` escribe `<meta charset="utf-8" /><CabezaHefesto />` antes de `head_inner`),
`src/data/legal/*.html` (se quita su script de tema inicial), `tests/linea-hefesto.test.ts` (bloque T3).

**Contrato:** decisiones 2–4. En todas las páginas: `<html>` sin `data-theme` ni `data-hf-theme` en el HTML (lo pone el
script), `CabezaHefesto` antes del primer `<link rel="stylesheet">` y del resto del CSS en línea, sin otro script de tema
en `<head>`. `ProductPage.astro:45-51` y `KraftdoPage.astro:86-92` se borran. La portada conserva
`<meta name="theme-color" content="#101110">` dentro de `head_inner`.

**Test (escribirlo primero) — bloque T3:**

```ts
import { createHash } from 'node:crypto';
import { cabecerasDeSeguridad } from '../portable/security.mjs';
import { TEMA_INICIAL_JS } from '../src/lib/tema';
import { cabezaHefestoHtml, insertarCabeza } from '../src/lib/cabeza-hefesto';
import { leerFragmentos } from '../scripts/fragmentos.mjs';

const PAGINAS = ['src/pages/index.astro', 'src/components/studio/ProductPage.astro', 'src/components/studio/KraftdoPage.astro',
  'src/pages/rubros/[id].astro', 'src/pages/soluciones/[id].astro', 'src/pages/casos/[slug].astro'];
const directiva = (csp: string, n: string) => csp.split(';').map(d => d.trim()).find(d => d.startsWith(n + ' ')) ?? '';
/** ¿La política deja correr este script en línea? Con hash o nonce, 'unsafe-inline' deja de valer (CSP 2+). */
function cspAdmite(csp: string, cuerpo: string): boolean {
  const s = directiva(csp, 'script-src').split(/\s+/);
  const conHashONonce = s.some(t => /^'(sha(256|384|512)-|nonce-)/.test(t));
  if (conHashONonce) return s.includes(`'sha256-${createHash('sha256').update(cuerpo, 'utf8').digest('base64')}'`);
  return s.includes("'unsafe-inline'");
}

describe('T3: anfitrión estático', () => {
  it('la cabeza: meta color-scheme dark, luego el script exacto, luego la hoja', () => {
    const c = cabezaHefestoHtml();
    expect(c.startsWith('<meta name="color-scheme" content="dark"><script>' + TEMA_INICIAL_JS + '</script><style>')).toBe(true);
    expect(c).toContain('<script src="/tema-hefesto.js" defer></script>');
    expect(c.includes('<style>' + leer(HOJA) + '</style>'), 'la hoja va entera y sin tocar').toBe(true);
  });
  it('cada página Astro usa la cabeza, antes de toda hoja, y no trae tema propio', () => {
    for (const p of PAGINAS) {
      const s = leer(p);
      const i = s.indexOf('<CabezaHefesto />');
      expect(i, p).toBeGreaterThan(-1);
      const link = s.indexOf('<link rel="stylesheet"');
      if (link > -1) expect(link, p).toBeGreaterThan(i);
      expect(s, p).not.toMatch(/data-theme=|localStorage|hefesto-theme|prefers-color-scheme/);
    }
    const f = leerFragmentos();
    expect(f.head_inner).not.toMatch(/<meta charset|hefesto-theme|dataset\.theme/);
  });
  it('las legales reciben la cabeza por el endpoint', () => {
    expect(leer('src/pages/legal/[slug]/index.html.ts')).toContain('insertarCabeza(');
    expect(insertarCabeza('<html><head><meta charset="utf-8"><title>x</title>')).toBe(`<html><head><meta charset="utf-8">${cabezaHefestoHtml()}<title>x</title>`);
    expect(() => insertarCabeza('<html><head><title>x</title>')).toThrow();
  });
  it('la CSP de producción deja correr el script de tema; un hash suelto la rompería', () => {
    const csp = cabecerasDeSeguridad()['Content-Security-Policy'];
    expect(cspAdmite(csp, TEMA_INICIAL_JS)).toBe(true);
    expect(directiva(csp, 'script-src'), 'agregar un hash anula unsafe-inline y deja en blanco los otros 7 scripts').not.toMatch(/'sha(256|384|512)-|'nonce-/);
    expect(cspAdmite("script-src 'self' 'unsafe-inline' 'sha256-AAAA'", TEMA_INICIAL_JS)).toBe(false);
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/linea-hefesto.test.ts` → ≠ 0 (bloque T3).
- Verde: `npx vitest run tests/linea-hefesto.test.ts` → `Tests  6 passed (6)`.
- `~/bin/carga-segura studio-build -- npm run build` → 0; `test -f dist/tema-hefesto.js && grep -c '<meta name="color-scheme" content="dark"><script>(function(){var m={"oscuro":"dark"' dist/index.html dist/legal/privacidad/index.html` → `1` en cada uno.
- `node --test portable/tests/security.test.mjs` → verde sin tocarlo (la CSP no cambió).

## Tarea 4 — Un solo selector accesible; fuera las implementaciones viejas; la política de cookies dice la verdad

**Archivos:** `src/data/studio-fragments.json` (`header_html`: botones; `after_main`: en `hefesto-enhancements` se borra
el manejo de tema y de `theme-color`; en `hefesto-three` `dataset.theme==='light'` → `window.hefestoTema?.esClaro()`, y
la lectura de `localStorage` de tema se borra), `src/components/studio/ProductPage.astro` y `KraftdoPage.astro`
(`themes` reordenado y `data-hf-tema-opcion`), `public/proyectos/kraftdo/case.js` (se borra solo su manejo de tema),
`src/data/legal/*.html` (botones, script de tema; en `cookies.html` además el texto y el borrado),
`scripts/test-kraftdo.cjs`, `scripts/test-unified.cjs` (`:6-7`), `tests/linea-hefesto.test.ts` (bloque T4),
`tests/legales.test.ts` (nuevo).

**Contrato:**
- Decisión 6 en los tres grupos. Ningún archivo del sitio conserva `hefesto-theme`, `dataset.theme`,
  `data-theme-button`, `data-theme-choice` ni `button[data-theme=…]`.
- `cookies.html` (es y en): declara la cookie `hf-tema` (propia, preferencia visual, valores `oscuro|claro|sistema`,
  5 años, sin datos personales, no se envía a terceros, la escribe el propio navegador al elegir tema); `hefesto-language` sigue en `localStorage`; el control de
  borrado expira la cookie (`hf-tema=; Path=/; Max-Age=0`) además de limpiar `localStorage`, y su texto dice que el
  tema «volverá a oscuro». **El texto final lo valida César en la parada** (es texto legal).
- `test-kraftdo.cjs`: además de `case.js`, evalúa `dist/tema-hefesto.js`; los clics pasan a
  `[data-hf-tema-opcion=oscuro]` → `data-hf-theme` `dark` y `[data-hf-tema-opcion=sistema]` → `system` (antes `light`:
  ahora «Sistema» lo resuelve la hoja, no JS). Ninguna otra aserción cambia.
- `test-unified.cjs:6`: cada script de la raíz sigue igual **salvo** tres, nombrados en una lista fija dentro del
  test: (a) el script de tema sin id de `<head>` (el que contiene `localStorage.getItem('hefesto-theme')`): debe **no**
  estar, y el primer `<script>` del `<head>` debe empezar por `(function(){var m={"oscuro":"dark"`; (b)
  `hefesto-enhancements` y (c) `hefesto-three`: deben existir con el mismo `id` y sin `hefesto-theme` ni `dataset.theme`. `:7` (legales idénticas a la raíz, ya rojo en la base) se reemplaza por
  `tests/legales.test.ts`: cada `dist/legal/<p>/index.html` es `insertarCabeza(src/data/legal/<p>.html)` byte a byte, y
  todo `h1`/`h2` de la versión de la raíz (`git show aa16c39:dist/legal/<p>/index.html`) sigue presente con el mismo
  texto. **Este cambio de aserción lo revisa el arquitecto** (ninguna otra aserción de esos archivos se toca).

**Test (escribirlo primero) — bloque T4:**

```ts
import { readdirSync } from 'node:fs';
describe('T4: un solo selector', () => {
  const f = leerFragmentos();
  const fuentes = [f.head_inner, f.header_html, f.after_main, ...Object.values(f.sections),
    ...PAGINAS.map(leer), leer('public/proyectos/kraftdo/case.js'),
    ...readdirSync('src/data/legal').map(n => leer(`src/data/legal/${n}`))].join('\n')
    .replace(/localStorage\.removeItem\('hefesto-theme'\)/g, ''); // el borrado de cookies.html limpia la clave vieja
  it('no queda ninguna implementación vieja', () => {
    expect(fuentes).not.toMatch(/hefesto-theme['"]|dataset\.theme|data-theme-button|data-theme-choice|data-theme="(light|dark|system)"/);
  });
  it('los tres grupos: Oscuro, Claro, Sistema con nombre de grupo y estado anunciado', () => {
    for (const html of [f.header_html, ...readdirSync('src/data/legal').map(n => leer(`src/data/legal/${n}`))]) {
      const orden = [...html.matchAll(/data-hf-tema-opcion="(oscuro|claro|sistema)"/g)].map(m => m[1]);
      expect(orden).toEqual(['oscuro', 'claro', 'sistema']);
      expect(html).toMatch(/role="group" aria-label="Tema de color"/);
      expect(html).toMatch(/data-hf-tema-estado[^>]*role="status"|role="status"[^>]*data-hf-tema-estado/);
    }
    for (const p of ['src/components/studio/ProductPage.astro', 'src/components/studio/KraftdoPage.astro'])
      expect(leer(p)).toMatch(/value: 'oscuro'[\s\S]*value: 'claro'[\s\S]*value: 'sistema'/);
  });
  it('la política de cookies declara hf-tema y la borra', () => {
    const c = leer('src/data/legal/cookies.html');
    expect(c).toContain('hf-tema');
    expect(c).toMatch(/hf-tema=;\s*Path=\/;\s*Max-Age=0/);
    expect(c).toMatch(/5 años/); expect(c).toMatch(/oscuro/);
    expect(c).not.toMatch(/volverá a seguir el sistema|no crea cookies(?! de publicidad)/);
  });
  it('la escena 3D lee el tema por la interfaz común', () => {
    const tres = /<script id="hefesto-three">([\s\S]*?)<\/script>/.exec(f.after_main)![1]!;
    expect(tres).toContain('hefestoTema');
    expect(tres).not.toMatch(/dataset\.theme|localStorage/);
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/linea-hefesto.test.ts tests/legales.test.ts` → ≠ 0.
- Verde: mismo comando → 0 fallos (`linea-hefesto` `Tests  10 passed`).
- `~/bin/carga-segura studio-build -- npm run build` → 0 · `~/bin/carga-segura studio-dom -- npm run test:dom` → los
  cuatro scripts verdes (`test-unified.cjs` incluido: su `:7` ya no existe y `tests/legales.test.ts` cubre lo mismo).

## Tarea 5 — La portada consume solo `var(--hf-*)`

**Archivos:** `src/data/studio-fragments.json` (`head_inner`: `<style id="tailwind-css">`, `<style id="hefesto-theme">`,
3.er `<style>` sin id, `#cv-stack-styles`; `sections.estudio`: atributo `data-hf-theme="light"` en la sección),
`tests/linea-hefesto.test.ts` (bloque T5).

**Contrato:** decisiones 7 y 8. Se borran las 86 reglas `[data-theme=light] …` y `color-scheme:dark` del `:root` propio
(lo pone el meta). El `:root` propio queda sin variables de color (solo las que no son color, si alguna se usa). Se
conserva el bloque `@media(prefers-reduced-motion:reduce)`. El preflight de Tailwind cambia solo sus 14 hex y 2
`rgb(`: `#e5e7eb` → `var(--hf-border)`, `#9ca3af` → `var(--hf-hint)`, `--tw-ring-offset-color:#fff` →
`var(--hf-bg)`, `--tw-ring-color:rgb(…/.5)` → `color-mix(in oklch,var(--hf-focus) 50%,transparent)`, `#0000` →
`transparent`; sus `font-family` → tokens. Nada más del preflight se toca.

**Test (escribirlo primero) — bloque T5 (ningún color literal fuera de la hoja):**

```ts
export const LITERAL = /#[0-9a-f]{3,8}\b|\b(?:rgba?|hsla?|hwb|lab|lch|oklab|oklch)\(|(?<![\w-])(?:white|black|red|green|blue|gray|grey|silver|orange|yellow|purple|pink|navy|teal|maroon|olive|lime|aqua|fuchsia)(?![\w-])/i;
export function declaracionesMalas(css: string): string[] {
  return [...sinComentarios(css).matchAll(/([a-z-]+)\s*:\s*([^;{}]+)/gi)]
    .filter(([, p, v]) => !/^(content|grid-template-areas|src)$/.test(p!) && LITERAL.test(v!.replace(/url\([^)]*\)/g, '')))
    .map(([d]) => d!);
}
const estilos = (html: string) => [...html.matchAll(/<style[^>]*>([\s\S]*?)<\/style>/g)].map(m => m[1]!);
describe('T5: portada solo con tokens', () => {
  const f = leerFragmentos();
  it('ningún <style> de head_inner ni after_main trae color literal', () => {
    expect(estilos(f.head_inner + f.after_main).flatMap(declaracionesMalas)).toEqual([]);
  });
  it('no hay selectores de tema propios ni variables propias de color', () => {
    const css = estilos(f.head_inner).join('\n');
    expect(css).not.toMatch(/\[data-theme|prefers-color-scheme|--(bg|panel|ink|muted|line|accent|paper)\s*:/);
    const usadas = [...css.matchAll(/var\((--[a-z0-9-]+)/gi)].map(m => m[1]!);
    expect(usadas.filter(v => !v.startsWith('--hf-') && !v.startsWith('--tw-'))).toEqual([]);
  });
  it('fuentes: solo las pilas del kit', () => {
    const familias = [...estilos(f.head_inner).join('\n').matchAll(/font-family:\s*([^;}]+)/g)].map(m => m[1]!.trim());
    for (const fam of familias) expect(fam).toMatch(/^(var\(--hf-font-(sans|mono)\)|inherit)$/);
  });
  it('banda crema de #estudio y marca gigante del pie con el token decorativo', () => {
    expect(f.sections.estudio).toMatch(/<section[^>]*id="estudio"[^>]*data-hf-theme="light"|<section[^>]*data-hf-theme="light"[^>]*id="estudio"/);
    expect(estilos(f.head_inner).join('\n')).toMatch(/\.footer-word\{[^}]*color:var\(--hf-wordmark\)/);
    expect(f.after_main).toMatch(/class="footer-word" aria-hidden="true"/);
  });
  it('theme-color de la portada = --hf-bg oscuro de la hoja', () => {
    const h = sinComentarios(leer(HOJA));
    expect(f.head_inner).toContain(`<meta name="theme-color" content="${hexDe(h, bloque(h, SEL_OSCURO), '--hf-bg')}">`);
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/linea-hefesto.test.ts` → ≠ 0. Verde → `Tests  15 passed (15)`.
- `node scripts/fragmentos.mjs comprobar` → 0.

## Tarea 6 — Subpáginas, legales e islas React con tokens

**Archivos:** `public/proyectos/kraftdo/case.css` (también quita el `@font-face` de Inter), `public/proyectos/products.css`,
`public/kraftdo-feature.css`, `src/data/legal/*.html` (sus `<style>`), `src/components/react/SolutionConfigurator.tsx`,
`src/components/react/RubroExplorer.tsx`, `src/styles/islas.css` (nuevo), `src/pages/rubros/[id].astro` (`:55`),
`tests/linea-hefesto.test.ts` (bloque T6).

**Contrato:** decisiones 7, 8 y 10. Las reglas `[data-theme=light]` de `case.css` y de las legales se borran (su
crema es el del kit). `public/unified.css`, `ecosystem.css` y `solutions.css` ya no traen literales: solo se cambian
si leen variables propias que desaparecen (`--bg`, `--ink`…), que pasan a `--hf-*`.

**Test (escribirlo primero) — bloque T6:**

```ts
describe('T6: subpáginas, legales e islas', () => {
  const css = ['public/proyectos/kraftdo/case.css', 'public/proyectos/products.css', 'public/kraftdo-feature.css',
    'public/unified.css', 'public/ecosystem.css', 'public/solutions.css', 'src/styles/islas.css'];
  it('ninguna hoja propia trae color literal, @font-face ni variables propias', () => {
    for (const p of css) {
      const s = leer(p);
      expect(declaracionesMalas(s), p).toEqual([]);
      expect(s, p).not.toMatch(/@font-face|@import|\[data-theme/);
      expect([...s.matchAll(/var\((--[a-z0-9-]+)/gi)].map(m => m[1]).filter(v => !v!.startsWith('--hf-')), p).toEqual([]);
    }
  });
  it('legales: estilos solo con tokens', () => {
    for (const n of readdirSync('src/data/legal')) expect(estilos(leer(`src/data/legal/${n}`)).flatMap(declaracionesMalas), n).toEqual([]);
  });
  it('islas React y páginas sin colores ni fuentes en línea', () => {
    for (const p of ['src/components/react/SolutionConfigurator.tsx', 'src/components/react/RubroExplorer.tsx', ...PAGINAS]) {
      expect(leer(p), p).not.toMatch(/['"`]#[0-9a-fA-F]{3,8}['"`]|\brgba?\(|fontFamily|font-family/);
    }
  });
});
```

**Verificación:**
- Rojo/verde: `npx vitest run tests/linea-hefesto.test.ts` → verde `Tests  18 passed (18)`.
- `~/bin/carga-segura studio-check -- npm run check` → 0 · `~/bin/carga-segura studio-build -- npm run build` → 0 ·
  `~/bin/carga-segura studio-test -- npm test` → sin fallos nuevos respecto de `notas.md`.

## Tarea 7 — Medido en el navegador: tema, contraste, foco, CSP real, 3D sin WebGL y rendimiento

**Archivos:** `tests/navegador/linea-hefesto.py` (nuevo; Python Playwright ya instalado en `~/.local/bin`, como el kit;
**no** se agrega Playwright a `package.json`; el uso va en el docstring), `.gitignore` (agrega `capturas-linea-hefesto/`
si no está).

**Servidor:** el de producción con su CSP real: `node --import portable/tests/pg-falso.mjs portable/server.mjs` con
`PORT=4519`, `ADMIN_API_TOKEN` inventado de 40 caracteres y `APP_URL=http://localhost:8080`, arrancado y detenido por el
script (`finally`). Requiere `~/bin/carga-segura studio-portable-ci -- npm --prefix portable ci` (sin tocar el lock).
Rutas: `/`, la primera de `dist/proyectos/*/` que no sea `kraftdo`, `/proyectos/kraftdo/`, la primera de
`dist/rubros/*/`, de `dist/soluciones/*/`, de `dist/casos/*/` y `/legal/cookies/`.

**`linea-hefesto.py <url> [--medir-base] [--capturas <dir>]` imprime `OK …` por medición o falla:**
1. Chromium `args=["--disable-gpu","--disable-webgl","--disable-3d-apis"]`, `reduced_motion="reduce"`; por ruta × ancho
   (1440×900, 390×844) × cookie (`ninguna`, `oscuro`, `claro`, `sistema`, `__proto__`, `claro"><b>`) × `color_scheme`
   del contexto (`no-preference`, `light`, `dark`):
   - `data-hf-theme` = `dark` (ninguna, oscuro, hostiles), `light` (claro), `system` (sistema), ya fijado en
     `DOMContentLoaded` (`add_init_script` lo registra); meta `color-scheme` coherente; fondo del `<body>` = `--hf-bg`
     oscuro **también con `color_scheme="light"`**, crema con `claro` y con `sistema`+`light`.
   - Cero eventos `securitypolicyviolation` (escucha registrada con `add_init_script`); cero errores de consola salvo
     el aviso de la escena 3D sin WebGL y el rechazo de la base de datos falsa (filtrados por texto exacto).
   - Contraste computado de todo nodo de texto visible ≥ 4,5:1 (≥ 3:1 si ≥ 24 px o ≥ 18,66 px en negrita) contra el
     primer fondo opaco hacia arriba (excepto `.footer-word`, que debe tener `aria-hidden="true"`); se imprime el peor
     par por página. Bordes de campo y anillo de foco ≥ 3:1. Incluye la banda crema `#estudio` en los dos temas.
   - Foco por teclado en un botón del selector y en el botón primario: `outline` visible, ≥ 3:1, no tapado por la
     cabecera fija (`elementFromPoint` en el centro devuelve el elemento o un descendiente, tras `scrollIntoView`).
   - Selector: botones ≥ 24×24 (≥ 44×44 a 390 px), uno solo con `aria-pressed="true"`; al pulsar «Claro» el atributo
     cambia con la red retenida, la interacción mide < 200 ms (`PerformanceObserver` de `event`), el `role="status"`
     dice «Tema: Claro» y tras recargar sigue crema.
   - 3D: `.scene` sin `is-ready` y `.scene-fallback` visible (mejora progresiva sin WebGL); ningún `<canvas>` con
     contexto `webgl`.
   - CLS < 0,1 tras la carga y 0 al cambiar el tema; LCP (`largest-contentful-paint`) de `/` y de una subpágina.
   - Ningún recurso `.woff`, `.woff2`, `.ttf`, `.otf`; `font-family` computado del `<body>` empieza por `ui-sans-serif`
     o `system-ui`. A 390 px `scrollWidth <= innerWidth`.
2. `--medir-base`: solo LCP, CLS y peso transferido de `/` (tres corridas, mediana), para comparar.
3. `--capturas <dir>`: `<ruta>-<ancho>-<oscuro|claro>.png` (cookie), página completa: 7 rutas × 2 × 2 = 28.
4. Cada contexto, el navegador y el servidor se cierran en `finally`; un `TimeoutError` cuenta como fallo; la salida
   termina con `TOTAL OK <n>`.

**Verificación:**
- Línea base: worktree desacoplado de solo lectura `~/ai-worktrees/linea-hefesto-studio-base` en `origin/main` (su
  `dist/` versionado es el publicado), con `npm --prefix portable ci` ahí y su `portable/server.mjs` en el puerto 4520;
  `~/bin/carga-segura studio-nav-base -- python3 tests/navegador/linea-hefesto.py http://127.0.0.1:4520 --medir-base`
  → cifras a `notas.md`. Nada se commitea en ese worktree; se borra al terminar la tarea
  (`git worktree remove`, tras comprobar con `git -C … status --short` que está limpio).
- `~/bin/carga-segura studio-nav -- python3 tests/navegador/linea-hefesto.py http://127.0.0.1:4519` → `TOTAL OK <n>` con
  n ≥ 500, sale 0; LCP mediano de `/` ≤ 1,10 × la base y CLS ≤ máx(base, 0,1). Si la base ya superaba 2,5 s de LCP se
  anota y no se exige bajar aquí (ver Fuera de alcance), solo no empeorar.
- `pgrep -u "$USER" -f 'chrom|headless_shell|portable/server.mjs' | wc -l` tras el script → igual que antes.

## Tarea 8 — Capturas para César (PARADA OBLIGATORIA antes de main)

**Archivos:** ninguno nuevo (usa `--capturas` de la tarea 7).

**Verificación:**
- `~/bin/carga-segura studio-capturas -- python3 tests/navegador/linea-hefesto.py http://127.0.0.1:4519 --capturas capturas-linea-hefesto` → `TOTAL OK`, sale 0.
- `ls capturas-linea-hefesto/*.png | wc -l` → `28`. Navegador y servidor cerrados (mismo `pgrep`).

**PARADA OBLIGATORIA (César).** El constructor **se detiene** y escribe
`.superpowers/minimax/linea-hefesto-studio/parada-capturas.md` con las 28 capturas, el peor contraste por página, LCP y
CLS antes/después y el texto nuevo de `cookies.html` (es y en) para que César lo apruebe. El arquitecto se las muestra
a César con **las decisiones visibles, una por una, para que las apruebe explícitamente**:
1. **Oscuro por omisión:** hoy el sitio sigue al sistema («Sistema» pulsado por omisión); con el contrato, quien tiene
   el sistema en claro verá el sitio en oscuro hasta elegir «Claro» o «Sistema».
2. **Orden y rótulos del selector** Oscuro / Claro / Sistema (hoy Claro / Oscuro / Sistema) en portada, productos y legales.
3. **La preferencia vieja de `localStorage` no se migra:** quien eligió claro antes vuelve a ver oscuro una vez.
4. **Cookie `hf-tema` en el navegador** (variante estática, sin `HttpOnly`) y el texto legal de `cookies.html` que la declara.
5. **Banda crema de `#estudio`** fija en los dos temas.
**Sin su visto bueno explícito no hay PR a main** (y el `dist/` regenerado no se publica). Las capturas no se
commitean.

## Verificación final

Todo por `bash $S/verificar.sh linea-hefesto-studio <N|final> '<comando>'`:
- `npx vitest run` → 0 fallos · `node --test portable/tests/*.test.mjs` → 0 fallos.
- `~/bin/carga-segura studio-check -- npm run check` → 0 · `~/bin/carga-segura studio-build -- npm run build` → 0 ·
  `~/bin/carga-segura studio-test -- npm test` → 0 fallos (la línea base roja de `test-unified.cjs:7` quedó resuelta por
  la tarea 4) · `git status --short dist/` limpio tras el build (el `dist/` commiteado es el del último build).
- `node scripts/fragmentos.mjs comprobar` → 0.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.
- `git diff origin/main --name-only` no incluye `.env*`, `compose.yaml`, `Dockerfile`, `portable/security.mjs`,
  `portable/server.mjs`, `modules/`, `public/plantillas/` ni `package-lock.json`; `src/styles/hefesto-ui.css` solo se agrega.
- Commits locales por tarea con `git commit --only -- <rutas>` (fuente y `dist/` regenerado juntos, como `6467d69`).

## Fuera de alcance

- Endurecer la CSP (quitar `'unsafe-inline'` de `script-src`/`style-src` en `portable/security.mjs`). Exige sacar
  `three-vendor`, `gsap-vendor` y los demás scripts en línea a archivos o hashearlos todos; con eso hecho, el hash de
  `TEMA_INICIAL_JS` se agrega en el mismo cambio (la prueba de la tarea 3 ya lo exige). Plan aparte; recomendado.
- **DEUDA (CSP con `'unsafe-inline'`):** hoy `script-src` y `style-src` de `portable/security.mjs:30-42` llevan
  `'unsafe-inline'`, y el script de tema del `<head>` corre gracias a eso. Cuando el sitio migre (scripts en línea a
  archivos o todos con hash), `TEMA_INICIAL_JS` irá **con nonce o con su hash** `sha256` en la misma entrega. **No antes:**
  hoy agregar su hash a `script-src` anularía `'unsafe-inline'` (CSP nivel 2+) y dejaría en blanco los otros siete
  scripts en línea de `after_main` (Three.js, GSAP, la interfaz). La prueba de la tarea 3 impide ese hash suelto.
- Declarar CSP en `public/_headers` para un alojamiento tipo Pages (hoy no tiene ninguna).
- Mover los 785 KB de Three.js/GSAP fuera del HTML o diferirlos (mejora clara de LCP/INP; plan aparte).
- Colores de luces y materiales de la escena 3D (constantes WebGL que no dependen del tema).
- Editar la hoja copiada o pedir tokens nuevos dentro de este plan (si falta uno: `bloqueo.md`).
- `modules/plantillas/`, `public/plantillas/` y los SVG/PNG de `public/proyectos/assets/` (plantillas de clientes e
  imágenes).
- El nombre «KraftDo» en `KraftdoPage.astro`, `case.css`, `case.js` y rutas `proyectos/kraftdo/` (contenido del caso;
  renombrar es otra decisión).
- Migrar la preferencia vieja de `localStorage` a la cookie (sin cookie el sitio queda oscuro, que es la marca).
- `hefesto-language`, textos, secciones, el asistente, el cotizador y `portable/` (salvo leer `security.mjs` en la prueba).
- Docker, push, PR, merge y despliegue (cierre, tras la parada).

PLAN_LISTO
