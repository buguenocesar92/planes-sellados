# Plan `linea-hefesto-calify` — Calify & Fit con la línea original Hefesto: oscuro por omisión, crema solo por elección, solo `var(--hf-*)`

> Contrato confirmado por dev-2c (1-dic): kit-linea-original saldrá como hefesto-laravel-ui v0.3.0 (tag de César) y
> llenará `<SHA_KIT>` al llegar a develop. «sistema» → `data-hf-theme="system"` (nunca removeAttribute); la ruta POST
> es del anfitrión (con backend): lista blanca oscuro|claro|sistema y 422 ante otro valor. Selector en orden Oscuro,
> Claro, Sistema; sin cookie queda marcado «Oscuro».

BORRADOR (2026-12-01). **No sellar** hasta completar `<SHA_KIT>` (lo publica dev-2c cuando `kit-linea-original` esté
en `develop` de `hefesto-laravel-ui`). Este plan **se apila sobre la rama del kit**: la hoja se copia desde ese commit
y ningún paso se ejecuta antes de que exista en `origin/develop` del kit.

Repo `calify-fit` (GitHub `buguenocesar92/calify-fit`, checkout `~/Dev/personal/calify-fit`). Entidad: Hefesto/personal.
Worktree propio `~/ai-worktrees/linea-hefesto-calify` (nunca `/tmp`), rama `feature/claude-linea-hefesto` desde
`origin/main` **con `feature/claude-calidad-mundial` ya fusionada** (worktree `~/ai-worktrees/calidad-calify-fit`,
HEAD `6e78b6f`; trae `tests/lighthouse-lcp.test.ts`, `tests/vistas-diferidas.test.tsx` y
`tests/album-contrasena-descrita.test.tsx` aún sin seguimiento: es trabajo de otra sesión que toca LCP y vistas).
Si `git merge-base --is-ancestor <punta de calidad> origin/main` falla, el constructor escribe `bloqueo.md` y no
sigue: los dos planes tocan `src/styles/global.css`, `AppLayout.astro` y la compuerta de Lighthouse. El repo local no
tiene `origin/develop` (`git for-each-ref refs/remotes/origin/develop` vacío): si `git ls-remote origin develop` sigue
vacío al construir, el PR va a `main` (crear `develop` lo decide César, no el constructor).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Contrato fijo del kit** (dev-2c, borrador `~/Dev/reports/personal/hefesto-laravel-ui-planes-borrador/plan-kit-linea-original.md`,
decisiones 1, 2 y 5–9): hoja `resources/css/hefesto-ui.css` (CSS plano) copiada al sitio citando `<SHA_KIT>` · el
oscuro es `:root` y gana sin atributo con cualquier preferencia del sistema · crema = `data-hf-theme="light"` ·
`data-hf-theme="system"` sigue `prefers-color-scheme: light` solo con ese valor · **cookie `hf-tema`** con valores
`oscuro|claro|sistema` · **atributo `data-hf-theme`** en `<html>` con valores `dark|light|system`, mapeo
`oscuro → dark`, `claro → light`, `sistema → system`; sin cookie o valor basura → `dark` · meta `color-scheme`
`dark` por omisión · pila tipográfica del sistema (`--hf-font-sans`/`--hf-font-mono`) · el consumidor usa **solo**
`var(--hf-*)`. En el contrato del kit, donde hay backend la cookie la escribe una ruta POST del servidor con CSRF y
throttle (equivalente a `cookie()->forever()`: `Max-Age` 5 años, `Path=/`, `SameSite=Lax`, `Secure`) y el mapeo lo hace
el servidor al renderizar. Calify es un sitio estático en Cloudflare Pages **sin backend propio**
(`astro.config.mjs:7` `output: 'static'`, `src/pages/index.astro:5` `<App client:only="react" />`; la API de
`services/api.ts` es otro origen): aplica la **variante estática** documentada abajo.

### Variante estática del contrato (Calify no tiene servidor que escriba ni lea la cookie)

| Contrato del kit (con backend) | Calify (estático) | Por qué |
|---|---|---|
| Ruta POST escribe `hf-tema` | El selector escribe `hf-tema` con `document.cookie` | No hay servidor que reciba el POST |
| CSRF en la ruta | **Sin CSRF** | No hay estado del servidor que mutar: la cookie solo cambia el navegador de quien la elige, y un sitio ajeno no puede escribir cookies de este host |
| Throttle en la ruta | Sin throttle | No hay petición al servidor |
| `HttpOnly` (Laravel lo pone por omisión) | **No `HttpOnly`** | La lee el script en línea del `<head>`; contiene solo `oscuro|claro|sistema` |
| `Max-Age` 5 años, `Path=/`, `SameSite=Lax`, `Secure` | `Max-Age=157680000`, `Path=/`, `SameSite=Lax`, `Secure` (solo en `https:`; en `http://127.0.0.1` de las pruebas el navegador la descartaría) | Mismo efecto que `cookie()->forever()` |
| El servidor mapea al renderizar | El script en línea del `<head>` hace **el mismo mapeo con lista blanca** antes de pintar | No hay render en servidor |
| Valores `oscuro|claro|sistema` → `dark|light|system`, basura → `dark` | Idéntico | Contrato |

La función pura (`resolverTema`) y el texto del script (`TEMA_INICIAL_JS`) salen de **las mismas constantes**
(`COOKIE_TEMA`, `MAPA_TEMA`) de `src/lib/tema.ts`, y las pruebas ejecutan el script contra la función para cada valor
válido y basura: no pueden divergir. Si algún día Calify gana un backend propio en el mismo host, se pasa a la variante
con servidor (plan aparte; ver Fuera de alcance).

## Diagnóstico

Leído en el worktree `~/ai-worktrees/calidad-calify-fit` (`6e78b6f`). Versiones (`package.json`): astro ^7.4.4,
@astrojs/react ^7.1.2, react/react-dom ^19.3.1, tailwindcss + @tailwindcss/vite ^4.3.3, typescript ^6.0.3, vitest ^5.0.5,
@playwright/test ^1.65.0, @axe-core/playwright ^4.14.0, lighthouse ^13.6.0, jsdom ^31.0.1, @testing-library/react ^16.3.3.

**Documento y tema (`src/layouts/AppLayout.astro`)**
- `:3-4` importa `@fontsource-variable/inter` y `@fontsource-variable/jetbrains-mono` (fuentes web autoalojadas).
- `:13-14` dos `theme-color` por `media` (`#090A0F` oscuro, `#F5F7F8` claro); `:15` `color-scheme` `"dark light"`.
- `:9` `<html lang="es">` sin atributo de tema; no hay script de tema ni selector en ninguna pantalla.
- `public/manifest.webmanifest`: `"background_color":"#090A0F"`, `"theme_color":"#090A0F"`. `public/favicon.svg`:
  `#10B981`/`#07160F` (verde esmeralda de la identidad actual).

**CSP (estática, por build)**
- `public/_headers:7`: `script-src 'self' __CALIFY_INLINE_SCRIPT_HASHES__ 'wasm-unsafe-eval'`, `style-src 'self'
  __CALIFY_INLINE_STYLE_HASHES__`, `font-src 'self'`. Sin `'unsafe-inline'`.
- `scripts/csp-headers.mjs:102-115` (`collectInlineScriptHashes`) hashea **todo** `<script>` sin `src` del `dist`;
  `:325-334` (`assertInlineScriptsCovered`) recalcula con otro recorrido y falla si falta un hash; `:337-350` quita
  `'unsafe-inline'` y pone los tokens. `scripts/write-headers.mjs` lo corre en el build y renderiza nginx con la misma
  política (`:442-461`). Conclusión: un `<script is:inline>` nuevo **queda cubierto solo** por su `sha256`; la tarea 3
  lo prueba con el texto exacto del script.
- `e2e/support/csp.ts:16-21` (`withCsp`) aplica la CSP del `dist/_headers` en Playwright (`astro preview` no aplica
  `_headers`) y `:31-42` (`watchPolicyViolations`) recoge `securitypolicyviolation`. Se reutilizan.

**Colores fijos — `src/styles/global.css` (418 líneas, minificada): 648 hex, 64 `rgb(a)(`, 4 `white`**
- `:4` 21 hex: `:root{color-scheme:dark;font-family:'Inter Variable',system-ui,sans-serif;…background:#090a0f;--base:#090a0f;
  --panel:#11131c;--panel2:#171b25;--line:#28303d;--sub:#8b98ac;--text:#e9f2f4;--emerald:#10b981;--amber:#f59e0b;
  --red:#ef4444;--series-*…;--chart-*…;--mono:'JetBrains Mono Variable',monospace}`.
- `:5` 245 hex + 41 `rgba(` + 4 `white`: todo el cuerpo (foco `outline:2px solid #10b981`, `.btn-primary{…color:#061810}`,
  `.tag{color:#9cedc9;…rgba(16,185,129,.23)}`, `.panel` con `linear-gradient(160deg,rgba(23,26,37,.95),…)`, barra lateral
  `#0e1017`, `.app-top{background:rgba(9,10,15,.92)}`, `.btn-panic{background:#c8323b;color:white}`, `.compare-line
  {background:white}`, `.audio-player{…box-shadow:0 15px 45px #0009}`, campos `background:#131923;border:1px solid #75839a`…).
- Resto oscuro: `:8` (4), `:12`, `:18-33`, `:42-44`, `:123`, `:128`, `:134-182`, `:191-263`, `:362-375`: 367 hex y 60 `rgba(`
  fuera de los bloques claros.
- **Siete bloques `@media (prefers-color-scheme:light)`**: `:48-121`, `:277-296`, `:298-304`, `:306-318`, `:323-360`,
  `:376`, `:380-416` (281 hex, 4 `rgba(`). Con el contrato nuevo el SO ya no decide: todos desaparecen y el crema lo
  pone la hoja del kit con los tokens.
- TSX/Astro: 0 literales de color salvo `AppLayout.astro:13-14`. Las gráficas leen variables propias:
  `src/components/MindCharts.tsx:10-13` (`--series-stress/sleep/energy/cravings`), `:29` y `:45-46` (`--chart-grid`,
  `--chart-label`, `--series-*`), `src/components/views/Goals.tsx:65` (`--series-weight`, `--series-average`,
  `--chart-grid`). Ninguna utilidad de color de Tailwind en `src/` (buscado `text-|bg-|border-…-<color>`).

**Tipografía**
- `global.css:4` `font-family:'Inter Variable',system-ui,sans-serif` y `--mono:'JetBrains Mono Variable',monospace`;
  `var(--mono)` en `:5` (`.mono`, `.brand small`, `.mode-indicator`, `.hero-number small`, `.estimate strong`…) y `:266`.
- `astro.config.mjs:17-19` `assetsInlineLimit` solo existe por los `.woff2`; `scripts/write-precache.mjs:8` precachea
  `woff2?`. Sin `@font-face`/`@import` de fuentes en `src/` (las trae el paquete).

**Pruebas que fijan el comportamiento viejo**
- `tests/tema-claro.test.ts:29-66` exige el bloque `@media (prefers-color-scheme: light)` con `:root` (`:32-47`), el meta
  `"dark light"` (`:36-37`), los dos `theme-color` por `media` (`:38-39`) y `--base:#090a0f` (`:63`).
- `e2e/tema-claro.e2e.ts:113-158` itera `colorScheme` `light|dark` esperando que el SO cambie el tema (`:119`);
  también emulan el esquema `e2e/tema-claro-controles.e2e.ts`, `e2e/accesibilidad.e2e.ts`,
  `e2e/movil-cabecera-layout.e2e.ts`, `e2e/movil-cabecera-anillo.e2e.ts` y `e2e/beta-cerrada.e2e.ts`.
- Pruebas que leen `global.css` y se deben mantener verdes **sin tocarlas**: `tests/wcag-aa.test.ts:88-92`
  (`scroll-padding-bottom:var(--fixed-bottom`), `tests/boveda-cableado.test.ts:89-95` (`.lock-card h1:focus-visible{…
  outline:2px solid`, `min-height:44px`), `tests/account-ui-cableado.test.ts:44-58` (`prefers-reduced-motion:reduce`,
  `.account-dialog input[type=password]…min-height:44px`). La hoja se mantiene minificada (sin espacios tras `:`) para
  no romper esas expresiones.
- `tests/no-plaintext-health.test.ts:12-13`: `localStorage` solo en `services/store.ts` y bóveda. La preferencia de
  tema **no** puede ir a `localStorage` (va a la cookie).

**Rendimiento (compuerta)**: `scripts/lighthouse-gate.mjs:4` `THRESHOLDS = { performance: 90, accessibility: 100 }` y
`tests/lighthouse-gate.test.ts:19` lo fija. Línea base `docs/lighthouse/lighthouse-movil.json` (12-nov): perf 95,
a11y 100, `lcpMs` 2741, `cls` 0; escritorio perf 100, `lcpMs` 606. El LCP móvil de laboratorio ya pasa de 2,5 s:
este plan no puede empeorarlo (quitar dos fuentes web debería bajarlo). No hay 3D ni WebGL en Calify.

**Identidad.** Calify hoy es esmeralda (`--emerald:#10b981`, logo `.logo-mark{background:#10b981}`, favicon). La línea
Hefesto lo pasa a coral (`--hf-accent` `#ff744b` oscuro / `#aa3717` crema): **cambio de marca visible**, que César
ve en la parada de la tarea 8 antes de fusionar. El favicon y los íconos PNG quedan fuera (ver Fuera de alcance).

**Comportamiento que cambia para el usuario.** Hoy quien tiene el SO en claro ve Calify en claro sin elegir nada; con
la línea Hefesto ve oscuro hasta elegir «Claro» o «Sistema». Es la decisión de marca del kit (César, 2026-12-01).

## Reglas de aislamiento (obligatorias)

- Prohibido `docker`, `podman`, `docker compose` (`compose.yaml`, `Dockerfile`, `nginx.conf` no se ejecutan ni se
  editan) y prohibido inspeccionar contenedores, procesos o servicios ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ`, `systemctl show-environment`). Si algo lo exigiera: `bloqueo.md` y se detiene la tarea.
- Prohibido leer `.env`, `.env.*` (incluido `.env.example` solo se lee si una prueba existente ya lo hace),
  `backend-kit/.env.backend.example`, llaves o credenciales de este u otros repos. El build corre con el entorno de
  demo por omisión (`PUBLIC_API_MODE` sin definir = `mock`).
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh` de la skill (no confundir con
  `./verificar.sh` del repo, que es de otra tarea y no se toca).
- Todo lo pesado (`npm ci`, `npm uninstall`, `npm run build`, `npm run check`, la suite completa de vitest, Playwright,
  Lighthouse) va por `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez; prohibido exportar
  `CARGA_MAX_*` o usar `nice`/`ionice` propios.
- La hoja copiada `src/styles/hefesto-ui.css` **no se edita nunca**: se reemplaza entera desde el kit. Un token que
  falte se pide al kit (`bloqueo.md`), no se declara en Calify.
- Navegador: siempre cerrado (`browser.close()`/fixture de Playwright), sin WebGL (`--disable-webgl --disable-3d-apis
  --disable-gpu`), `reducedMotion: 'reduce'`.
- No se tocan `scripts/lighthouse-gate.mjs` (umbrales), `scripts/csp-headers.mjs`, `public/_headers` ni `nginx.conf`.
- Sin push, sin PR, sin merge, sin despliegue: los hace el cierre tras la parada de capturas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una función pura de tres valores con lista blanca, un script
  en línea generado desde las mismas constantes, un componente de tres botones y sustitución de literales CSS por
  tokens. No hay jerarquía de objetos ni colaboración que ordenar; un mapa de tres entradas no justifica State ni
  Strategy.

## Decisiones de diseño

1. **Una sola fuente del contrato:** `src/lib/tema.ts` exporta las constantes (`COOKIE_TEMA = 'hf-tema'`,
   `MAPA_TEMA`), las funciones puras y `TEMA_INICIAL_JS`, el texto del script en línea **generado** desde esas
   constantes. El layout lo inyecta con `<script is:inline set:html={TEMA_INICIAL_JS} />`; las pruebas ejecutan ese mismo
   texto en un entorno falso y lo comparan con `resolverTema()`. No hay dos implementaciones que puedan divergir.
2. **Script en línea, mínimo y bloqueante**, justo después de `<meta charset>`, `<meta name="viewport">` y
   `<meta name="color-scheme" content="dark">`, antes de toda hoja: lee `document.cookie`, valida con
   `Object.prototype.hasOwnProperty.call(MAPA, v)` (así `__proto__`, `constructor` o `toString` no pasan), pone
   `data-hf-theme` siempre (`dark` si no hay cookie válida) y ajusta el `content` del meta `color-scheme`. Sin
   `try/catch` amplio ni `eval`, sin acceso a `localStorage`. La CSP lo cubre sola por su `sha256` (diagnóstico).
3. **Meta:** `color-scheme` `dark` en el HTML; el script lo pasa a `light` (crema) o `dark light` (sistema). Un solo
   `<meta name="theme-color" content="#101110">` (valor = `--hf-bg` oscuro resuelto de la hoja copiada; la prueba lo
   compara), que el selector actualiza leyendo `getComputedStyle(documentElement).getPropertyValue('--hf-bg')`. El
   manifiesto pasa a `#101110` (mismo control). Son los únicos literales de color fuera de la hoja y están atados a ella.
4. **Cookie** `hf-tema` (variante estática, tabla de arriba): escrita solo por JS con `document.cookie` (no puede ser
   `HttpOnly`: el script en línea la lee; sin CSRF porque no hay servidor que mutar), valores `oscuro|claro|sistema`
   validados con la lista blanca antes de escribir, `Path=/`, `Max-Age=157680000` (5 años, como `cookie()->forever()`
   del kit), `SameSite=Lax`, `Secure` solo si `location.protocol === 'https:'` (en `http://127.0.0.1` de las
   pruebas, sin `Secure`). Sin `Domain`: queda en el host de Calify y no viaja a la API (`services/api.ts:214`
   `credentials: 'include'` va a otro origen). No es dato personal; se documenta en `README.md:53`.
5. **Selector de tema** `src/components/ThemeSelector.tsx`: `<fieldset className="theme-selector">` con
   `<legend className="visually-hidden">Tema de color</legend>`, tres `<button type="button" aria-pressed>` con texto
   visible «Oscuro», «Claro», «Sistema» (rótulos del kit; Oscuro primero por ser la omisión) y `<span role="status" className="visually-hidden">` («Tema:
   Claro»). Al pulsar: `aplicarTema(valor)` (escribe la cookie, el atributo, el meta `color-scheme` y el `theme-color`)
   de forma síncrona y barata (un `setAttribute`; sin red, sin re-render global de la app). Estado inicial leído del
   atributo que dejó el script. Lugar: `.header-right` (`App.tsx:56`, visible en los tres anchos), y al pie de
   `.auth-card` (`AuthGate.tsx:27`) y de la primera `.lock-card` (`LockScreen.tsx:53`) para elegir antes de entrar.
   Botones ≥ 44×44 px en móvil/puntero grueso (regla existente `global.css:269-274`), ≥ 24×24 en escritorio.
6. **Mapa de roles → tokens** (por rol del elemento, no por parecido del hex):

   | Rol hoy | Token |
   |---|---|
   | `--base`, `body`, pantallas completas (`.onboarding-screen`, `.auth-screen`, `.lock-screen`, `:12`, `:139`) | `--hf-bg` |
   | `--panel`, `.panel`, tarjetas, diálogo | `--hf-panel` (borde `--hf-border`) |
   | `--panel2`, barra lateral `#0e1017`, chips, `.icon-button`, `.habit-button` | `--hf-surface` / `--hf-surface-2` / `--hf-surface-3` |
   | `--text`, títulos | `--hf-text` |
   | `--sub`, `.muted`, notas | `--hf-muted` |
   | contadores, `::placeholder`, pies, `.micro` | `--hf-hint` |
   | `.eyebrow`, `.side-section-label`, rótulos de campo | `--hf-label-color` |
   | `--emerald` como acento (`.btn-primary`, `.logo-mark`, enlace, selección, anillo de pasos, barras) | `--hf-accent` + `--hf-on-accent`; hover `--hf-accent-strong`; seleccionado `--hf-accent-soft` |
   | foco (`#10b981` en `outline`) | `--hf-focus` (se conserva `outline:2px solid`, lo exige `boveda-cableado.test.ts:94`) |
   | `--emerald` como estado bueno (`.tag`, `.ok-line`, `.mode-indicator`) | `--hf-ok-{fg,bg,border}` |
   | `--amber` (`.tag-amber`, `.beta-notice`, `.status-line`, avisos, `.lock-warning`) | `--hf-warn-{fg,bg,border}` |
   | `--red` (`.tag-red`, `.error-line`, `.field-error`, `.btn-danger`, `.remove-photo`) | `--hf-danger-{fg,bg,border}` |
   | `.btn-panic` (`#c8323b` + `white`) | fondo `--hf-danger-fg`, texto `--hf-on-danger` (el texto del botón ya dice «pausa»: no depende del color) |
   | `.mini-stat-icon.blue` | `--hf-info-fg` sobre `--hf-info-bg` |
   | campos (`#131923`, borde `#75839a`, `[aria-invalid]`) | `--hf-surface`, `--hf-field-border`, `--hf-field-border-error` |
   | separadores `#232834`, `#2b313d`… | `--hf-border` / `--hf-border-2` |
   | velos y sombras (`#0009`, `rgba(9,10,15,.92)`, `box-shadow`) | `--hf-shadow{,-md,-lg}`; velo `color-mix(in oklch,var(--hf-scrim) 55%,transparent)`; barra superior/inferior translúcida `color-mix(in oklch,var(--hf-bg) 92%,transparent)` |
   | tintes de degradado (`rgba(16,185,129,.14)`, `#14231f`…) | `color-mix(in oklch,var(--hf-accent) ≤20%,transparent)` sobre `var(--hf-panel)` |
   | `.compare-line`/`.compare-line span` sobre la foto | `--hf-brand-on-dark` / `--hf-brand-dark` (invariantes: van sobre imagen) |
   | gráficas: `--series-weight` · `average` · `stress` · `sleep` · `energy` · `cravings` · `--chart-axis/label` · `--chart-grid` · tooltip | `--hf-accent` · `--hf-warn-fg` · `--hf-warn-fg` · `--hf-info-fg` · `--hf-ok-fg` · `--hf-danger-fg` · `--hf-muted` · `--hf-border` · `--hf-panel` + `--hf-overlay-border` |
   | `font-family` y `var(--mono)` | `var(--hf-font-sans)` / `var(--hf-font-mono)` |

   Solo se permiten, además de `var(--hf-*)`, las palabras `transparent`, `currentColor`, `inherit`, `none` y
   `color-mix(in oklch, var(--hf-*) N%, transparent|var(--hf-*))`. Las variables propias que quedan son de caja, no de
   color: `--fixed-bottom` (`hooks/useFixedBottomInset.ts`). Desaparecen `--base`, `--panel`, `--panel2`, `--line`,
   `--sub`, `--text`, `--emerald`, `--amber`, `--red`, `--series-*`, `--chart-*` y `--mono`.
7. **Carga de la hoja:** `import '../styles/hefesto-ui.css';` en `AppLayout.astro` **antes** de `import
   '../styles/global.css';`. Vite las concatena en el mismo CSS del build: ninguna petición nueva que bloquee el render.
8. **Movimiento:** las transiciones existentes conservan su `@media(prefers-reduced-motion:reduce)` (`global.css:10`,
   `:247`); las nuevas usan `var(--hf-dur)`/`var(--hf-ease)` (la hoja las baja a 0 ms con `reduce`).
9. **`--hf-wordmark` no aplica**: Calify no tiene la marca gigante del pie.

## Tarea 1 — La hoja del kit, copiada sin editar desde `<SHA_KIT>`

**Archivos:** `src/styles/hefesto-ui.css` (nuevo, copia), `src/layouts/AppLayout.astro` (solo el import),
`tests/support/hojaKit.ts` (nuevo: los ayudantes `leer`, `sinComentarios`, `HOJA`, `SEL_OSCURO`, `SEL_CREMA`,
`bloque`, `hexDe`, `lum`, `contrast`; un archivo de apoyo y no de pruebas, para que `tema-claro.test.ts` los importe
sin volver a registrar las pruebas de otro archivo), `tests/linea-hefesto.test.ts` (nuevo; esta tarea agrega el
primer bloque).

**Paso de copia (literal; `<SHA_KIT>` lo completa el arquitecto antes de sellar):**

```bash
KIT=~/Dev/personal/hefesto-laravel-ui; SHA=<SHA_KIT>
git -C "$KIT" fetch origin develop
git -C "$KIT" merge-base --is-ancestor "$SHA" origin/develop || { echo "SHA_KIT fuera de develop del kit" > bloqueo.md; exit 1; }
{ printf '/* hefesto-laravel-ui@%s resources/css/hefesto-ui.css — copia sin editar; se reemplaza, no se edita */\n' "$SHA"
  git -C "$KIT" show "$SHA:resources/css/hefesto-ui.css"; } > src/styles/hefesto-ui.css
```

`AppLayout.astro`: `import '../styles/hefesto-ui.css';` en la línea anterior a `import '../styles/global.css';` (los
imports de `@fontsource` se quitan en la tarea 5, no aquí).

**Ayudantes — `tests/support/hojaKit.ts`** (`lum`/`contrast` se mueven tal cual desde `tests/tema-claro.test.ts:23-27`):

```ts
import { readFileSync } from 'node:fs';

export const leer = (p: string) => readFileSync(p, 'utf8');
export const sinComentarios = (s: string) => s.replace(/\/\*[\s\S]*?\*\//g, '');
export const HOJA = 'src/styles/hefesto-ui.css';
/** Selectores del contrato del kit (plan kit-linea-original, decisión 1). Si el kit publica otros: bloqueo.md. */
export const SEL_OSCURO = ':root, [data-hf-theme="dark"], [data-theme="dark"], .dark';
export const SEL_CREMA = '[data-hf-theme="light"], [data-theme="light"], .light';
/** Cuerpo del bloque cuyo selector es exactamente `sel` (llaves balanceadas). */
export function bloque(css: string, sel: string): string {
  const i = css.indexOf(sel + ' {') >= 0 ? css.indexOf(sel + ' {') : css.indexOf(sel + '{');
  if (i < 0) throw new Error(`no está el bloque «${sel}»`);
  let d = 0; const a = css.indexOf('{', i);
  for (let k = a; k < css.length; k++) { if (css[k] === '{') d++; else if (css[k] === '}' && --d === 0) return css.slice(a + 1, k); }
  throw new Error(`bloque sin cerrar «${sel}»`);
}
/** Valor de un token en un bloque, siguiendo var(--hf-p-*) hasta un hex en los :root de la hoja. */
export function hexDe(css: string, cuerpo: string, nombre: string, saltos = 0): string {
  const m = new RegExp(`${nombre}\\s*:\\s*([^;]+);`).exec(cuerpo);
  if (!m) throw new Error(`falta ${nombre}`);
  const v = m[1]!.trim();
  if (/^#[0-9a-f]{6}$/i.test(v)) return v.toLowerCase();
  const ref = /^var\((--hf-[a-z0-9-]+)\)$/.exec(v);
  if (!ref || saltos > 4) throw new Error(`${nombre}: valor no resoluble ${v}`);
  const raiz = [...css.matchAll(/(^|\})\s*:root\s*\{([^}]*)\}/g)].map(x => x[2]).join(';');
  return hexDe(css, raiz + ';' + cuerpo, ref[1]!, saltos + 1);
}
export const lum = (hex: string): number => { /* tal cual tests/tema-claro.test.ts:23-26 */ };
export const contrast = (a: string, b: string): number => { /* tal cual tests/tema-claro.test.ts:27 */ };
```

**Test (escribirlo primero) — inicio de `tests/linea-hefesto.test.ts`:**

```ts
import { describe, it, expect } from 'vitest';
import { readdirSync } from 'node:fs';
import { leer, sinComentarios, HOJA, SEL_OSCURO, SEL_CREMA, bloque, hexDe } from './support/hojaKit';

describe('T1: la hoja del kit', () => {
  it('está copiada con su commit de origen en la primera línea', () => {
    expect(leer(HOJA).split('\n')[0]).toMatch(/^\/\* hefesto-laravel-ui@[0-9a-f]{40} resources\/css\/hefesto-ui\.css — copia sin editar; se reemplaza, no se edita \*\/$/);
  });
  it('es la línea original: oscuro por omisión, crema solo por elección, sin fuentes web', () => {
    const h = sinComentarios(leer(HOJA));
    expect(h, 'hoja anterior a kit-linea-original').not.toMatch(/prefers-color-scheme:\s*dark/);
    expect(h).toContain(SEL_CREMA);
    expect(h).toMatch(/prefers-color-scheme:\s*light\)\s*\{\s*\[data-hf-theme="system"\]/);
    expect(h).toMatch(/prefers-reduced-motion:\s*reduce\)\s*\{[^}]*--hf-dur:\s*0ms/);
    expect(h).not.toMatch(/@import|@font-face|fonts\.googleapis|fonts\.bunny/);
    expect(h).not.toMatch(/--hf-accent-fg\s*:|--hf-accent-display\s*:/);
    expect(hexDe(h, bloque(h, SEL_OSCURO), '--hf-bg')).toBe('#101110');
  });
  it('el layout carga la hoja del kit antes que la propia', () => {
    const s = leer('src/layouts/AppLayout.astro');
    const k = s.indexOf("import '../styles/hefesto-ui.css';"), g = s.indexOf("import '../styles/global.css';");
    expect(k).toBeGreaterThan(-1); expect(g).toBeGreaterThan(k);
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/linea-hefesto.test.ts` → ≠ 0 (`ENOENT … src/styles/hefesto-ui.css`).
- Verde: `npx vitest run tests/linea-hefesto.test.ts` → `Tests  3 passed (3)`.
- Copia fiel: `git -C ~/Dev/personal/hefesto-laravel-ui show <SHA_KIT>:resources/css/hefesto-ui.css | diff - <(tail -n +2 src/styles/hefesto-ui.css) && echo IDENTICA` → `IDENTICA`.

## Tarea 2 — `src/lib/tema.ts`: resolución del tema como función pura con lista blanca

**Archivos:** `src/lib/tema.ts` (nuevo; sin imports de React ni del DOM en el nivel superior), `tests/tema.test.ts` (nuevo).

**Contrato exacto:**

```ts
export const COOKIE_TEMA = 'hf-tema';
export const VALORES_TEMA = ['oscuro', 'claro', 'sistema'] as const;
export type ValorTema = (typeof VALORES_TEMA)[number];
export type AtributoTema = 'dark' | 'light' | 'system';
export const MAPA_TEMA: Readonly<Record<ValorTema, AtributoTema>>; // { oscuro: 'dark', claro: 'light', sistema: 'system' }, congelado
/** Valor crudo de la cookie → atributo. Coincidencia exacta con la lista blanca; cualquier otra cosa → 'dark'. */
export function resolverTema(valor: unknown): AtributoTema;
/** Valor de `hf-tema` dentro de `document.cookie` (primera coincidencia exacta del nombre), o undefined. Nunca lanza. */
export function leerCookieTema(cookies: string): string | undefined;
export function colorSchemeDe(atributo: AtributoTema): 'dark' | 'light' | 'dark light';
/** Valor de la cookie que corresponde a un atributo (para marcar el botón activo). */
export function valorDeAtributo(atributo: string | null): ValorTema; // 'light'→'claro', 'system'→'sistema', lo demás→'oscuro'
/** Cadena para document.cookie. */
export function cadenaCookieTema(valor: ValorTema, https: boolean): string;
/** Texto del script en línea del <head>, generado desde COOKIE_TEMA y MAPA_TEMA. Una línea, sin comentarios. */
export const TEMA_INICIAL_JS: string;
/** Efecto en el DOM (lo usa el selector). Valida `valor` con la lista blanca; si no es válido, no hace nada. */
export function aplicarTema(valor: ValorTema, doc?: Document): void;
```

`TEMA_INICIAL_JS` se arma con plantilla desde las constantes (`JSON.stringify(MAPA_TEMA)` y el nombre de la cookie
escapado para la expresión regular), con esta forma:
`(function(){var m=<MAPA>,d=document,r=d.documentElement,x=d.cookie.match(/(?:^|;\s*)hf-tema=([^;]*)/),v=x?x[1]:"",t=Object.prototype.hasOwnProperty.call(m,v)?m[v]:"dark",c=d.querySelector('meta[name="color-scheme"]');r.setAttribute("data-hf-theme",t);if(c)c.setAttribute("content",t==="light"?"light":t==="system"?"dark light":"dark")})();`

**Test (escribirlo primero) — `tests/tema.test.ts`:**

```ts
import { describe, it, expect } from 'vitest';
import { createHash } from 'node:crypto';
import { COOKIE_TEMA, VALORES_TEMA, MAPA_TEMA, resolverTema, leerCookieTema, colorSchemeDe, valorDeAtributo,
  cadenaCookieTema, TEMA_INICIAL_JS } from '../src/lib/tema';

const HOSTILES = [undefined, null, '', ' claro', 'claro ', 'CLARO', 'Oscuro', 'light', 'dark', 'system', 'auto',
  '__proto__', 'constructor', 'toString', 'hasOwnProperty', 'claro"><script>alert(1)</script>', 'claro; Path=/',
  'oscuro%00', 123, {}, ['claro']];

/** Ejecuta el script en línea con un documento falso y devuelve lo que dejó. */
function correrScript(cookie: string, conMeta = true) {
  const attrs: Record<string, string> = {}; const meta = { content: 'dark', setAttribute(_: string, v: string) { this.content = v; } };
  const documento = { cookie, documentElement: { setAttribute: (k: string, v: string) => { attrs[k] = v; } },
    querySelector: (s: string) => (conMeta && s === 'meta[name="color-scheme"]' ? meta : null) };
  new Function('document', TEMA_INICIAL_JS)(documento);
  return { tema: attrs['data-hf-theme'], meta: meta.content };
}

describe('T2: resolución del tema', () => {
  it('lista blanca exacta: oscuro, claro, sistema', () => {
    expect([...VALORES_TEMA]).toEqual(['oscuro', 'claro', 'sistema']);
    expect(MAPA_TEMA).toEqual({ oscuro: 'dark', claro: 'light', sistema: 'system' });
    expect(Object.isFrozen(MAPA_TEMA)).toBe(true);
    for (const v of VALORES_TEMA) expect(resolverTema(v)).toBe(MAPA_TEMA[v]);
  });
  it('sin cookie o con cualquier otro valor: oscuro (la marca)', () => {
    for (const malo of HOSTILES) expect(resolverTema(malo), JSON.stringify(malo)).toBe('dark');
  });
  it('lee solo la cookie hf-tema, por nombre exacto, sin lanzar', () => {
    expect(COOKIE_TEMA).toBe('hf-tema');
    expect(leerCookieTema('')).toBeUndefined();
    expect(leerCookieTema('hf-tema=claro')).toBe('claro');
    expect(leerCookieTema('a=1; hf-tema=sistema; b=2')).toBe('sistema');
    expect(leerCookieTema('xhf-tema=claro; hf-temas=claro')).toBeUndefined();
    expect(leerCookieTema('hf-tema=%E0%A4%A')).toBe('%E0%A4%A');
  });
  it('meta color-scheme: dark por omisión', () => {
    expect(colorSchemeDe('dark')).toBe('dark'); expect(colorSchemeDe('light')).toBe('light'); expect(colorSchemeDe('system')).toBe('dark light');
  });
  it('del atributo al botón activo', () => {
    expect(valorDeAtributo('light')).toBe('claro'); expect(valorDeAtributo('system')).toBe('sistema');
    for (const a of ['dark', null, '', 'x']) expect(valorDeAtributo(a)).toBe('oscuro');
  });
  it('la cookie (variante estática): Path=/, 5 años como forever(), SameSite=Lax, Secure solo en https, nunca HttpOnly', () => {
    expect(cadenaCookieTema('claro', true)).toBe('hf-tema=claro; Path=/; Max-Age=157680000; SameSite=Lax; Secure');
    expect(cadenaCookieTema('sistema', false)).toBe('hf-tema=sistema; Path=/; Max-Age=157680000; SameSite=Lax');
    expect(cadenaCookieTema('oscuro', true)).not.toMatch(/HttpOnly|Domain=/i);
  });
});

describe('T2: el script en línea hace lo mismo que resolverTema', () => {
  it('para cada valor válido y hostil, con y sin otras cookies', () => {
    for (const v of [...VALORES_TEMA, ...HOSTILES.filter((h): h is string => typeof h === 'string')]) {
      for (const cookie of [`hf-tema=${v}`, `a=1; hf-tema=${v}; b=2`]) {
        const { tema, meta } = correrScript(cookie);
        expect(tema, cookie).toBe(resolverTema(leerCookieTema(cookie)));
        expect(meta, cookie).toBe(colorSchemeDe(tema as never));
      }
    }
    expect(correrScript('').tema).toBe('dark');
    expect(correrScript('hf-tema=claro', false).tema).toBe('light');
  });
  it('es mínimo y no usa nada peligroso', () => {
    expect(TEMA_INICIAL_JS.length).toBeLessThan(600);
    expect(TEMA_INICIAL_JS).not.toMatch(/localStorage|eval|innerHTML|document\.write|\n|\/\*/);
    expect(createHash('sha256').update(TEMA_INICIAL_JS, 'utf8').digest('base64')).toMatch(/^[A-Za-z0-9+/]{43}=$/);
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/tema.test.ts` → ≠ 0 (no resuelve `../src/lib/tema`).
- Verde: `npx vitest run tests/tema.test.ts` → `Tests  8 passed (8)`.

## Tarea 3 — El anfitrión estático: meta, script en línea antes de pintar y su hash en la CSP

**Archivos:** `src/layouts/AppLayout.astro`, `public/manifest.webmanifest` (solo `background_color` y
`theme_color`), `tests/linea-hefesto.test.ts` (bloque T3), `e2e/tema-hefesto.e2e.ts` (nuevo).

**Contrato:**
- `<head>` en este orden: `<meta charset="utf-8" />`, `<meta name="viewport" …/>`,
  `<meta name="color-scheme" content="dark" />`, `<script is:inline set:html={TEMA_INICIAL_JS} />`, luego el resto. Se
  borran las dos `theme-color` con `media` (`:13-14`) y queda `<meta name="theme-color" content="#101110" />`. Se
  borra `:15` (`"dark light"`). `<html lang="es">` sin atributo de tema en el HTML (lo pone el script).
- `manifest.webmanifest`: `"background_color":"#101110"`, `"theme_color":"#101110"`.
- No se edita `public/_headers` ni `scripts/csp-headers.mjs`: el build agrega el hash solo.

**Test (escribirlo primero) — se agrega a `tests/linea-hefesto.test.ts`** (sus `import` suben al inicio del archivo):

```ts
import { mkdtempSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { createHash } from 'node:crypto';
import { renderHeaders, extractCsp, assertInlineScriptsCovered } from '../scripts/csp-headers.mjs';
import { TEMA_INICIAL_JS } from '../src/lib/tema';

describe('T3: anfitrión estático', () => {
  const layout = leer('src/layouts/AppLayout.astro');
  it('meta color-scheme dark por omisión, una sola vez, antes del script', () => {
    expect(layout.match(/<meta name="color-scheme"[^>]*>/g)).toEqual(['<meta name="color-scheme" content="dark" />']);
    expect(layout).not.toMatch(/media="\(prefers-color-scheme/);
    const meta = layout.indexOf('name="color-scheme"'), script = layout.indexOf('<script is:inline set:html={TEMA_INICIAL_JS} />');
    expect(script).toBeGreaterThan(meta);
    expect(layout.indexOf('<link'), 'el script va antes de toda hoja o enlace').toBeGreaterThan(script);
  });
  it('theme-color y manifiesto valen el --hf-bg oscuro de la hoja', () => {
    const h = sinComentarios(leer(HOJA)); const bg = hexDe(h, bloque(h, SEL_OSCURO), '--hf-bg');
    expect(layout.match(/<meta name="theme-color" content="(#[0-9a-fA-F]{6})" \/>/g)).toHaveLength(1);
    expect(layout).toContain(`<meta name="theme-color" content="${bg}" />`);
    const man = JSON.parse(leer('public/manifest.webmanifest'));
    expect([man.background_color.toLowerCase(), man.theme_color.toLowerCase()]).toEqual([bg, bg]);
  });
  it('el script en línea coincide con un hash sha256 de script-src y no abre la política', () => {
    const dist = mkdtempSync(join(tmpdir(), 'calify-tema-'));
    writeFileSync(join(dist, 'index.html'), `<!doctype html><html><head><meta name="color-scheme" content="dark"><script>${TEMA_INICIAL_JS}</script></head><body></body></html>`);
    const csp = extractCsp(renderHeaders(leer('public/_headers'), {}, { distRoot: dist }));
    const token = `'sha256-${createHash('sha256').update(TEMA_INICIAL_JS, 'utf8').digest('base64')}'`;
    const scriptSrc = csp.split(';').map(d => d.trim()).find(d => d.startsWith('script-src ')) ?? '';
    expect(scriptSrc.split(/\s+/)).toContain(token);
    expect(scriptSrc).not.toMatch(/'unsafe-inline'|'unsafe-eval'/);
    expect(() => assertInlineScriptsCovered(dist, csp)).not.toThrow();
  });
});
```

**Test de navegador (escribirlo primero) — `e2e/tema-hefesto.e2e.ts`** (Playwright del repo, servidor de
`playwright.config.ts`; `test.use({ reducedMotion: 'reduce', launchOptions: { args: ['--disable-webgl','--disable-3d-apis','--disable-gpu'] } })`):
- Con `withCsp(page, CSP)` y `watchPolicyViolations(page)` (`e2e/support/csp.ts`), por cada `colorScheme` del contexto
  (`no-preference`, `light`, `dark`) × cookie (`ninguna`, `hf-tema=oscuro`, `claro`, `sistema`, `__proto__`,
  `claro"><b>`) agregada con `context.addCookies([{ name:'hf-tema', value, url: baseURL }])`:
  - `document.documentElement.getAttribute('data-hf-theme')` = `dark` (ninguna, oscuro, hostiles), `light` (claro),
    `system` (sistema); el meta `color-scheme` = `dark` / `light` / `dark light`.
  - Fondo computado del `<body>` = `--hf-bg` oscuro de la hoja salvo: `claro` (crema con cualquier esquema) y `sistema`
    con `colorScheme: 'light'` (crema).
  - El atributo ya está puesto en el primer `DOMContentLoaded` (se lee con un `addInitScript` que registra el valor
    en ese evento): el tema existe antes de pintar.
  - `await violaciones()` → `[]` (ninguna violación de CSP, en particular `script-src`).

**Verificación:**
- Rojo: `npx vitest run tests/linea-hefesto.test.ts` → ≠ 0 (falla el bloque T3).
- Verde: `npx vitest run tests/linea-hefesto.test.ts` → `Tests  6 passed (6)`.
- `~/bin/carga-segura calify-build -- npm run build` → 0 (el propio build corre `assertInlineScriptsCovered` y falla
  si el script quedó sin hash).
- `grep -c '<script>(function(){var m={"oscuro":"dark"' dist/index.html` → `1` (el texto llegó tal cual al HTML).
- `~/bin/carga-segura calify-e2e-tema -- npx playwright test e2e/tema-hefesto.e2e.ts` → `passed`, 0 `failed`.
- `~/bin/carga-segura calify-e2e-csp -- npx playwright test e2e/csp-estilos.e2e.ts` → sigue verde (estilos en línea intactos).

## Tarea 4 — Selector de tema accesible que escribe la cookie

**Archivos:** `src/components/ThemeSelector.tsx` (nuevo), `src/components/App.tsx` (`:56`, dentro de
`.header-right`), `src/components/AuthGate.tsx` (`:27`, al pie de `.auth-card`), `src/components/LockScreen.tsx`
(`:53`, al pie de la primera `.lock-card`), `src/styles/global.css` (solo reglas `.theme-selector`, con tokens),
`tests/selector-tema.test.tsx` (nuevo).

**Contrato:** decisión 5. `aplicarTema` (tarea 2) hace, en este orden: `document.cookie = cadenaCookieTema(v,
location.protocol === 'https:')`, `setAttribute('data-hf-theme', MAPA_TEMA[v])`, `content` del meta `color-scheme`
con `colorSchemeDe`, `content` del meta `theme-color` con `getComputedStyle(documentElement).getPropertyValue('--hf-bg').trim()`
(si viene vacío, no lo toca). El componente no guarda nada en `localStorage` ni en el contexto de la app.
CSS: `.theme-selector{display:inline-flex;gap:4px;border:0;padding:0;margin:0}` y botones con `min-height:44px` en
`(max-width:680px),(pointer:coarse)` (bloque existente `:269-274`) y `min-height:32px;min-width:44px` en escritorio,
`aria-pressed="true"` con `--hf-accent-soft` + borde `--hf-accent` **y** `font-weight:800` (el estado no depende solo
del color), foco `outline:2px solid var(--hf-focus);outline-offset:2px`.

**Test (escribirlo primero) — `tests/selector-tema.test.tsx`** (jsdom, como `tests/beta-cerrada.test.tsx`):

```tsx
// @vitest-environment jsdom
import { describe, it, expect, beforeEach } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { readFileSync } from 'node:fs';
import ThemeSelector from '../src/components/ThemeSelector';

beforeEach(() => {
  document.cookie = 'hf-tema=; Path=/; Max-Age=0';
  document.documentElement.setAttribute('data-hf-theme', 'dark');
  document.head.innerHTML = '<meta name="color-scheme" content="dark"><meta name="theme-color" content="#101110">';
});

describe('T4: selector de tema', () => {
  it('grupo con nombre y tres botones (Oscuro primero, la omisión), uno solo pulsado', () => {
    render(<ThemeSelector />);
    expect(screen.getByRole('group', { name: 'Tema de color' })).toBeTruthy();
    const botones = screen.getAllByRole('button');
    expect(botones.map(b => b.textContent)).toEqual(['Oscuro', 'Claro', 'Sistema']);
    expect(botones.filter(b => b.getAttribute('aria-pressed') === 'true').map(b => b.textContent)).toEqual(['Oscuro']);
  });
  it('arranca marcando lo que dejó el script del head', () => {
    document.documentElement.setAttribute('data-hf-theme', 'system');
    render(<ThemeSelector />);
    expect(screen.getByRole('button', { name: 'Sistema' }).getAttribute('aria-pressed')).toBe('true');
  });
  it('Claro escribe la cookie, el atributo, los meta y lo anuncia', async () => {
    render(<ThemeSelector />);
    await userEvent.click(screen.getByRole('button', { name: 'Claro' }));
    expect(document.cookie).toContain('hf-tema=claro');
    expect(document.documentElement.getAttribute('data-hf-theme')).toBe('light');
    expect(document.querySelector('meta[name="color-scheme"]')!.getAttribute('content')).toBe('light');
    expect(screen.getByRole('status').textContent).toBe('Tema: Claro');
    expect(screen.getByRole('button', { name: 'Claro' }).getAttribute('aria-pressed')).toBe('true');
  });
  it('Sistema deja dark light en el meta; se maneja con teclado', async () => {
    render(<ThemeSelector />);
    screen.getByRole('button', { name: 'Oscuro' }).focus();
    await userEvent.tab(); await userEvent.tab(); await userEvent.keyboard('{Enter}');
    expect(document.documentElement.getAttribute('data-hf-theme')).toBe('system');
    expect(document.querySelector('meta[name="color-scheme"]')!.getAttribute('content')).toBe('dark light');
  });
  it('no usa localStorage y está en la cabecera, la puerta de acceso y el bloqueo', () => {
    expect(readFileSync('src/components/ThemeSelector.tsx', 'utf8')).not.toMatch(/localStorage/);
    expect(readFileSync('src/components/App.tsx', 'utf8')).toMatch(/header-right[\s\S]*<ThemeSelector/);
    expect(readFileSync('src/components/AuthGate.tsx', 'utf8')).toContain('<ThemeSelector');
    expect(readFileSync('src/components/LockScreen.tsx', 'utf8')).toContain('<ThemeSelector');
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/selector-tema.test.tsx` → ≠ 0 (no existe el componente).
- Verde: `npx vitest run tests/selector-tema.test.tsx` → `Tests  5 passed (5)`.
- `npx vitest run tests/no-plaintext-health.test.ts tests/beta-cerrada.test.tsx` → verde sin tocarlos.

## Tarea 5 — Tipografía del sistema: fuera las fuentes web

**Archivos:** `src/layouts/AppLayout.astro` (`:2-4`), `package.json` y `package-lock.json` (solo por
`npm uninstall @fontsource-variable/inter @fontsource-variable/jetbrains-mono`), `src/styles/global.css`
(`font-family` de `:4`, la variable `--mono` y sus usos en `:5` y `:266`), `tests/linea-hefesto.test.ts` (bloque T5).

**Contrato:** `font-family` del documento = `var(--hf-font-sans)`; todo `var(--mono)` → `var(--hf-font-mono)`;
`font:600 .52rem var(--mono)` → `font:600 .52rem var(--hf-font-mono)` (misma forma abreviada). Se borra el
comentario de `AppLayout.astro:2`. `astro.config.mjs:17-19` y `scripts/write-precache.mjs:8` **no** se tocan (quedan
inertes sin `.woff2`; limpieza aparte).

**Test (escribirlo primero) — bloque T5:**

```ts
describe('T5: tipografía del sistema', () => {
  it('sin paquetes ni imports de fuentes web', () => {
    const pkg = JSON.parse(leer('package.json'));
    expect(Object.keys({ ...pkg.dependencies, ...pkg.devDependencies }).filter(n => n.startsWith('@fontsource'))).toEqual([]);
    expect(leer('src/layouts/AppLayout.astro')).not.toMatch(/fontsource|\.woff2?/);
  });
  it('global.css solo nombra las pilas del kit', () => {
    const css = sinComentarios(leer('src/styles/global.css'));
    expect(css).not.toMatch(/@font-face|@import\s+url|fonts\.googleapis|Inter Variable|JetBrains/);
    const familias = [...css.matchAll(/font-family:\s*([^;}]+)/g)].map(m => m[1]!.trim());
    for (const f of familias) expect(f, `font-family:${f}`).toMatch(/^(var\(--hf-font-(sans|mono)\)|inherit)$/);
    expect(css).not.toMatch(/var\(--mono\)|--mono:/);
  });
});
```

**Verificación:**
- Rojo/verde: `npx vitest run tests/linea-hefesto.test.ts` → rojo antes; verde `Tests  8 passed (8)`.
- `~/bin/carga-segura calify-uninstall -- npm uninstall @fontsource-variable/inter @fontsource-variable/jetbrains-mono` → 0.
- `~/bin/carga-segura calify-build -- npm run build && find dist -name '*.woff*' | wc -l` → `0`.

## Tarea 6 — `global.css` y las gráficas consumen solo `var(--hf-*)`; fuera los bloques del SO

**Archivos:** `src/styles/global.css`, `src/components/MindCharts.tsx` (`:10-13`, `:29`, `:45-46`),
`src/components/views/Goals.tsx` (`:65`), `tests/linea-hefesto.test.ts` (bloque T6), `tests/tema-claro.test.ts`
(se reescribe al contrato nuevo, mismas exigencias de contraste).

**Contrato:**
- Decisión 6 aplicada a `:4-5`, `:8`, `:11-47`, `:123-275`, `:362-375`, `:417`. El `:root` de `:4` queda solo con lo
  que no es color ni fuente (`font-synthesis:none`) y `color:var(--hf-text);background:var(--hf-bg)`; se borra
  `color-scheme:dark` del `:root` propio (lo maneja el meta y la hoja).
- Se **borran** los siete bloques `@media (prefers-color-scheme:light)` (`:48-121`, `:277-296`, `:298-304`,
  `:306-318`, `:323-360`, `:376`, `:380-416`) y el comentario `:276`, `:320-322`, `:378-379`. Lo que esos bloques
  corregían a mano (contraste del claro) ya lo da la hoja: cada regla usa un token que cambia con el tema.
- `MindCharts.tsx`/`Goals.tsx`: `var(--series-*)`/`var(--chart-*)` → los tokens de la fila «gráficas» de la decisión 6.
- Se conserva la forma minificada y las cadenas que exigen `wcag-aa.test.ts:90-91`, `boveda-cableado.test.ts:91-94` y
  `account-ui-cableado.test.ts:50-57`.
- `tests/tema-claro.test.ts`: se reescribe con el mismo nombre de archivo. Ya no busca `@media (prefers-color-scheme:
  light)` en `global.css`; mide sobre la hoja copiada: en `SEL_CREMA` y en `SEL_OSCURO`, `--hf-text`, `--hf-muted` y
  `--hf-hint` ≥ 4,5:1 sobre `--hf-bg`, `--hf-surface`, `--hf-surface-2`, `--hf-surface-3` y `--hf-panel`;
  `--hf-field-border` y `--hf-focus` ≥ 3:1 sobre las mismas superficies; `--hf-on-accent` sobre `--hf-accent` y
  `--hf-on-danger` sobre `--hf-danger-fg` ≥ 4,5:1 (ayudantes de `tests/support/hojaKit.ts`). Ningún umbral baja.

**Test (escribirlo primero) — bloque T6 (ningún color literal fuera de la hoja):**

```ts
const PERMITIDAS = new Set(['--fixed-bottom']);
const LITERAL = /#[0-9a-f]{3,8}\b|\b(?:rgba?|hsla?|hwb|lab|lch|oklab|oklch)\(|(?<![\w-])(?:white|black|red|green|blue|gray|grey|silver|orange|yellow|purple|pink|navy|teal|maroon|olive|lime|aqua|fuchsia)(?![\w-])/i;
const fuentes = (dir: string, re: RegExp) => readdirSync(dir, { recursive: true, encoding: 'utf8' }).map(f => `${dir}/${f}`).filter(f => re.test(f));

describe('T6: solo var(--hf-*)', () => {
  const css = sinComentarios(leer('src/styles/global.css'));
  it('ningún valor de declaración de global.css trae un color literal', () => {
    const malos = [...css.matchAll(/([a-z-]+)\s*:\s*([^;{}]+)/gi)]
      .filter(([, prop, val]) => !/^(content|grid-template-areas)$/.test(prop!) && LITERAL.test(val!))
      .map(([d]) => d);
    expect(malos).toEqual([]);
  });
  it('solo se leen variables del kit (y las de caja permitidas); no se declaran colores propios', () => {
    const usadas = [...css.matchAll(/var\((--[a-z0-9-]+)/gi)].map(m => m[1]!);
    expect(usadas.filter(v => !v.startsWith('--hf-') && !PERMITIDAS.has(v))).toEqual([]);
    expect([...css.matchAll(/(--[a-z0-9-]+)\s*:/gi)].map(m => m[1]).filter(v => !PERMITIDAS.has(v!))).toEqual([]);
  });
  it('el SO ya no decide el tema en global.css', () => {
    expect(css).not.toMatch(/prefers-color-scheme/);
  });
  it('TSX y Astro sin colores literales (salvo el theme-color atado a la hoja)', () => {
    for (const f of [...fuentes('src', /\.(tsx|ts)$/), 'src/layouts/AppLayout.astro'].filter(f => !f.endsWith('generated.d.ts'))) {
      const s = leer(f).replace(/<meta name="theme-color" content="#[0-9a-fA-F]{6}" \/>/, '');
      expect(s, f).not.toMatch(/['"`]#[0-9a-fA-F]{3,8}['"`]|\brgba?\(|var\(--(?!hf-)(series|chart)/);
    }
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/linea-hefesto.test.ts tests/tema-claro.test.ts` → ≠ 0 (T6 y el `tema-claro` nuevo fallan).
- Verde: mismo comando → `Tests  12 passed` en `linea-hefesto` y verde `tema-claro`, 0 fallos.
- `npx vitest run tests/wcag-aa.test.ts tests/boveda-cableado.test.ts tests/account-ui-cableado.test.ts` → verde sin tocarlos.
- `~/bin/carga-segura calify-check -- npm run check` → 0.

## Tarea 7 — Las pruebas de navegador al contrato nuevo, medidas en el render

**Archivos:** `e2e/tema-claro.e2e.ts`, `e2e/tema-claro-controles.e2e.ts`, `e2e/accesibilidad.e2e.ts`,
`e2e/movil-cabecera-layout.e2e.ts`, `e2e/movil-cabecera-anillo.e2e.ts`, `e2e/beta-cerrada.e2e.ts` (solo cómo se pide el
crema), `e2e/tema-hefesto.e2e.ts` (bloque de medición), `e2e/support/tema.ts` (nuevo: `conTema(context, 'oscuro'|'claro'|'sistema')`
agrega la cookie `hf-tema`).

**Contrato:**
- Donde hoy se pide el claro con `colorScheme: 'light'`, se pide con la cookie `claro` (y se conserva el `colorScheme`
  para verificar que no influye); `e2e/tema-claro.e2e.ts:113-155` itera `oscuro | claro` por cookie, y agrega el caso
  `sistema` × `colorScheme: 'light'` (crema) y `sistema` × `'dark'` (oscuro). Las aserciones de contraste
  (`expectSeriesContrast` 3:1, axe sin violaciones serias, ejes legibles, barra de iOS) **no cambian ni bajan**.
- `e2e/tema-hefesto.e2e.ts` agrega, en 1440×900 y 390×844 × oscuro/claro, en las cuatro vistas y la puerta de acceso:
  - Contraste computado de todo nodo de texto visible ≥ 4,5:1 (≥ 3:1 si ≥ 24 px o ≥ 18,66 px en negrita) contra el
    primer fondo opaco hacia arriba; bordes de campos y anillo de foco ≥ 3:1. Se imprime el peor par por vista.
  - Foco por teclado en un botón del selector, el botón primario y un campo: `outline` visible con color ≥ 3:1 y no
    tapado (`elementFromPoint` en el centro devuelve el elemento o un descendiente; la cabecera fija no lo cubre).
  - Selector: botones ≥ 24×24 (≥ 44×44 a 390 px); al pulsar «Claro», el atributo cambia antes de cualquier red
    (`page.route('**/*')` retenida) y un `PerformanceObserver({ type: 'event', durationThreshold: 16 })` registra la
    interacción con duración < 200 ms; tras recargar, sigue crema.
  - CLS: suma de `layout-shift` sin `hadRecentInput` < 0,1 tras la carga y 0 al cambiar el tema.
  - `performance.getEntriesByType('resource')` sin `.woff`, `.woff2`, `.ttf`, `.otf`; `font-family` computado del
    `<body>` empieza por `ui-sans-serif` o `system-ui`.
  - `prefers-reduced-motion: reduce`: `getComputedStyle(.page).animationDuration` ≤ `0.01ms` (regla `:10`).
  - A 390 px `document.documentElement.scrollWidth <= innerWidth`.

**Verificación:**
- `~/bin/carga-segura calify-build -- npm run build` → 0.
- `~/bin/carga-segura calify-e2e -- npx playwright test` → toda la suite `passed`, 0 `failed`, 0 `flaky`.
- `~/bin/carga-segura calify-lh -- npx -y node@24 scripts/lighthouse.mjs` → sale 0 (compuerta: performance ≥ 90,
  accessibility = 100, **umbrales sin tocar**) y en `docs/lighthouse/lighthouse-movil.json`: `cls` = 0 y `lcpMs` ≤
  1,05 × la base. Base: worktree desacoplado de solo lectura `~/ai-worktrees/linea-hefesto-calify-base` en el mismo
  commit de partida, `npm ci` + build + el mismo comando de Lighthouse, cifras a
  `.superpowers/minimax/linea-hefesto-calify/notas.md`; se mide **antes de la tarea 1** y el worktree se borra al
  terminar (`git worktree remove` tras `status --short` limpio; sus `docs/lighthouse/` no se commitean). Si la base ya no
  pasa la compuerta: `bloqueo.md`. Lo mismo para escritorio. Los JSON nuevos de
  `docs/lighthouse/` se commitean (es como el repo guarda la medición).

## Tarea 8 — Capturas para César (PARADA OBLIGATORIA antes de main)

**Archivos:** `e2e/capturas-linea-hefesto.e2e.ts` (nuevo; fuera de la suite por defecto con
`test.skip(!process.env.CAPTURAS, …)`), `.gitignore` (agrega `capturas-linea-hefesto/` si no está).

**Contrato:** Chromium del repo con `launchOptions.args = ['--disable-webgl','--disable-3d-apis','--disable-gpu']`,
`reducedMotion: 'reduce'`, el navegador cerrado por el fixture de Playwright (y `context.close()` en `finally` del
script), sin red externa (`page.route` aborta todo lo que no sea `127.0.0.1`). Modo demo, datos de prueba sembrados
como en `e2e/tema-claro.e2e.ts:64` (nunca datos reales). Vistas: puerta de acceso, HOY, NUTRICIÓN, MENTE, METAS y el
espacio de calma (pánico) abierto. Anchos 1440×900 y 390×844. Temas oscuro y claro (cookie). Total 6 × 2 × 2 = 24
PNG en `capturas-linea-hefesto/<vista>-<ancho>-<tema>.png`, página completa; más 4 de foco (selector y botón primario,
escritorio y móvil, oscuro).

**Verificación:**
- `CAPTURAS=1 ~/bin/carga-segura calify-capturas -- npx playwright test e2e/capturas-linea-hefesto.e2e.ts` → `passed`.
- `ls capturas-linea-hefesto/*.png | wc -l` → `28`.
- `pgrep -u "$USER" -f 'chrom|headless_shell' | wc -l` tras el comando → igual que antes de lanzarlo (ningún navegador
  del script quedó vivo).

**PARADA OBLIGATORIA (César).** Con la tarea 8 verde el constructor **se detiene** y escribe
`.superpowers/minimax/linea-hefesto-calify/parada-capturas.md` con la lista de las 28 capturas, el peor contraste por
vista (tarea 7) y las cifras de Lighthouse antes/después. El arquitecto se las muestra a César con **las decisiones
visibles, una por una, para que las apruebe explícitamente**:
1. **Oscuro por omisión:** quien tiene el sistema en claro verá Calify en oscuro hasta elegir «Claro» o «Sistema»
   (hoy el SO pone el claro solo; el cambio lo notan todos los que usan claro).
2. **De verde esmeralda a coral:** el acento (`--emerald` `#10b981` → `--hf-accent` `#ff744b` oscuro / `#aa3717`
   crema) en botón primario, logo CSS, selección, anillo de pasos y barras; el favicon y los íconos PNG siguen verdes
   hasta que César decida rediseñarlos (Fuera de alcance), así que por un tiempo convivirán ícono verde y app coral.
3. **Fuera Inter y JetBrains Mono:** tipografía del sistema (cambia el aspecto de cifras y rótulos).
4. **Cookie `hf-tema` en el navegador** (variante estática, sin `HttpOnly`) y el selector en cabecera, puerta de
   acceso y pantalla de bloqueo.
**Sin el visto bueno explícito de César no hay PR a main.** Las capturas no se commitean.

## Verificación final

Todo por `bash $S/verificar.sh linea-hefesto-calify <N|final> '<comando>'`:
- `npx vitest run tests/tema.test.ts tests/linea-hefesto.test.ts tests/selector-tema.test.tsx tests/tema-claro.test.ts` → 0 fallos.
- `~/bin/carga-segura calify-check -- npm run check` → 0 · `~/bin/carga-segura calify-test -- npm test` → 0 fallos ·
  `~/bin/carga-segura calify-build -- npm run build` → 0 · `~/bin/carga-segura calify-e2e -- npx playwright test` → 0 fallos.
- `~/bin/carga-segura calify-lh -- npx -y node@24 scripts/lighthouse.mjs` → 0, sin regresión de LCP/CLS contra la base.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.
- `git diff origin/main --name-only` no incluye `.env*`, `compose.yaml`, `Dockerfile`, `nginx.conf`, `public/_headers`,
  `scripts/csp-headers.mjs` ni `scripts/lighthouse-gate.mjs`; `git diff origin/main -- src/styles/hefesto-ui.css` solo agrega el archivo.

## Fuera de alcance

- Editar la hoja copiada o pedir tokens nuevos dentro de este plan (si falta uno: `bloqueo.md`). Publicar un
  `tokens.css` instalable en el kit (cuando exista, un plan aparte cambia la copia por la dependencia).
- `public/favicon.svg`, `public/icons/*.png` y el `logo-mark` como imagen (el color del recuadro CSS sí pasa a
  `--hf-accent`): rediseñar el ícono de Calify en coral lo decide César tras la parada.
- Endurecer más la CSP (`font-src 'none'` ahora que no hay fuentes), `astro.config.mjs:17-19` y el patrón `woff2?` de
  `write-precache.mjs:8` (quedan inertes; limpieza aparte).
- Subir el ancho del foco a 3 px como el kit (lo fijan pruebas existentes en 2 px; no es exigencia AA).
- Migrar la preferencia vieja: no existía (el tema seguía al SO), así que no hay nada que trasladar.
- La variante con servidor del contrato (ruta POST con CSRF y throttle, cookie `HttpOnly`, mapeo al renderizar): Calify
  no tiene backend en su host. Si lo gana (Pages Functions o similar), plan aparte que reemplace `document.cookie` por
  esa ruta y conserve `src/lib/tema.ts` como fuente de las constantes.
- Cambiar textos, estructura de vistas, la bóveda, la API, el service worker o el pedómetro.
- Tailwind (la app no usa utilidades de color) y el CSS que Tailwind genera.
- Docker, `nginx.conf`, push, PR, merge y despliegue (cierre, tras la parada).

PLAN_LISTO
