# Plan `linea-hefesto-ordenia` — Ordenia con la línea original Hefesto: oscuro por omisión, crema opcional, solo `var(--hf-*)` (cierra ORD-04)

> Contrato confirmado por dev-2c (1-dic): kit-linea-original saldrá como hefesto-laravel-ui v0.3.0 (tag de César) y
> llenará `<SHA_KIT>` al llegar a develop. «sistema» → `data-hf-theme="system"` (nunca removeAttribute); la ruta POST
> es del anfitrión (con backend): lista blanca oscuro|claro|sistema y 422 ante otro valor. Selector en orden Oscuro,
> Claro, Sistema; sin cookie queda marcado «Oscuro».

BORRADOR (2026-12-01). **No sellar** hasta completar `<SHA_KIT>` (lo publica dev-2c cuando `kit-linea-original`
esté en `develop` de `hefesto-laravel-ui`). El nombre de la cookie ya no es un hueco: es `hf-tema` (contrato
definitivo del kit, abajo).

Repo `ordenia` (GitHub `buguenocesar92/ordenia-docker-coolify-supabase`, checkout `~/Dev/personal/ordenia`).
Worktree propio `~/ai-worktrees/linea-hefesto-ordenia` (nunca `/tmp`), rama `feature/claude-linea-hefesto` desde
`origin/main` **con `calidad-ordenia` ya fusionado** (rama `feature/claude-calidad-mundial`: agrega `app/modal.tsx`,
`lib/dialogo.ts`, `lib/rate-limit.ts` con `createLimiter({max, windowMs, now?, maxKeys?})` → `{check(key) → {ok,
retryAfter}, size}`, `dialog.modal-shell::backdrop{background:#21362e66…}` en `globals.css` y cambia textos de
`login/page.tsx`). Este plan reutiliza `createLimiter` para el throttle de la escritura del tema; si
`lib/rate-limit.ts` no está en `origin/main` o su firma difiere de la citada, `bloqueo.md` (no se reimplementa). Si al crear el worktree esa rama no está en `origin/main`, el constructor escribe `bloqueo.md` y
no sigue: los dos planes tocan `app/globals.css` y `app/dashboard.tsx`. Ordenia no tiene `develop`: el PR va a
`main` (si César quiere gitflow aquí, crear `develop` antes; no lo decide el constructor).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Entidad: Hefesto/personal.

Contrato fijo del kit (dev-2c; contrato de tema definitivo de `hefesto-laravel-ui`, `selector-tema.blade.php` y
`README.md:250`): hoja `resources/css/hefesto-ui.css` (CSS plano), copiada tal cual hasta que exista un `tokens.css`
instalable · **cookie `hf-tema`** con valores `oscuro|claro|sistema`, escrita por una ruta POST **del servidor** con
CSRF y throttle, equivalente a `cookie()->forever()` de Laravel: `Max-Age=157680000` (5 años), `Path=/`,
`SameSite=Lax`, `Secure` · **atributo `data-hf-theme`** en `<html>` con valores `dark|light|system`; el mapeo
`oscuro→dark`, `claro→light`, `sistema→system` lo hace el servidor al renderizar; sin cookie o con valor basura →
`dark` · crema = `light` · `system` sigue `prefers-color-scheme: light` solo con ese valor · meta `color-scheme`
`dark` por omisión · pila tipográfica del sistema, sin fuentes web · el consumidor usa **solo** `var(--hf-*)`.
Ordenia **tiene servidor** (Next 16, `force-dynamic`): aplica la variante con backend del contrato, no la estática.

## Diagnóstico

Leído en `origin/main` `8dd1810` (worktree `~/ai-worktrees/calidad-ordenia`, archivos sin seguimiento ignorados).

**Versiones** (`package.json`): next 16.4.3, react/react-dom 19.2.6, typescript 5.9.3; Node local v22.23.4
(`engines` ≥ 22.13). `npm test` = `node --test tests/*.test.mjs`; `npm run check` = `tsc --noEmit`. No hay ESLint,
Playwright de npm, axe ni jsdom. El worktree no trae `node_modules`. Node 22.23 importa `.ts` quitando tipos **solo si
el módulo no tiene imports**: la lógica nueva va en `lib/tema.ts` sin imports, y lo que depende de Next se comprueba
sobre el código fuente (patrón ya usado en `calidad-ordenia`, `tests/modal.test.mjs`). `tests/app.test.mjs:3` exige
`.next/standalone` (build previo), así que las verificaciones por tarea nombran sus archivos de test.

**Tailwind:** `postcss.config.mjs:3` carga `@tailwindcss/postcss` y `package.json` lo trae en `devDependencies`, pero
ninguna hoja hace `@import "tailwindcss"`: en la práctica la app no usa Tailwind. No se toca (fuera de alcance).

**Tema y documento** (`app/layout.tsx`):
- `:2` importa solo `./globals.css`; `:4` `<html lang="es"><body>` sin atributo de tema, sin `viewport`/meta
  `color-scheme`, sin lectura de cookie. No hay selector de tema en ninguna pantalla.

**Fuentes** (`app/globals.css`, hoja minificada en 6 líneas, 14 172 bytes):
- `:1` `@import url('https://fonts.googleapis.com/css2?family=DM+Sans…&family=Manrope…&display=swap')`: bloquea el
  render (petición encadenada a un tercero antes de pintar) y envía la IP del visitante a Google.
- `:2` `:root{font-family:'DM Sans',sans-serif;…}`; `font-family:Manrope` ×4, `Manrope,sans-serif` ×2, `'DM Sans'`
  ×1 (p. ej. `.brand{…font-family:Manrope,sans-serif;font-size:28px…}`). `font:inherit` en controles (se conserva).

**Colores fijos:** 140 literales hex en `globals.css` (0 `rgb(`, 0 `hsl(`, 0 `color-mix(`, 0 variables CSS):
- `:2` 122 (todo el cuerpo de la hoja): `:root{color:#283d39;background:#f8faf8}`; `#fff` ×11 (tarjetas); ~45 tintes
  verdes/crema de fondo (`#f2f6eb`, `#edf4e9`, `#f5f8ef`…); textos secundarios `#8c9a90`, `#9aa69c`, `#a0aba0`,
  `#abb4ad`, `#94a087`, `#a9b5a6`; bordes `#e4eae1`, `#dce6d6`, `#d5dfd1`; acento `#547244`/`#628864`; foco
  `button:focus-visible,a:focus-visible{outline:3px solid #8ec6ac}`; categorías `.green{#edf4e9/#7b9d6d}`,
  `.orange{#fcf0e5/#be976c}`, `.blue{#ecf1fc/#7b96c2}`, `.purple{#f2edf9/#a08cbc}` (usadas en
  `dashboard.tsx` y `connections-panel.tsx`, siempre con el nombre de la categoría en texto); estados
  `.mic.recording{#fee6e2/#b45642}`, `.row-action:hover{#bb6451}`, `.alert{#fff0e7/#ad6946}`, `.error{#b36945}`,
  `.avatar{#f0e9dc/#8d7254}`; velo `.overlay{#21362e66}`; sombras `0 20px 100px #20362c33`, `0 3px 12px #2f463504`;
  `::placeholder{#abb4ad}` y `{#a4b0a7}`.
- `:5` 1 (`@media(max-width:760px)` `.sidebar{border-bottom:1px solid #e4eae1}`).
- `:6` 17 (`.field`, `.field input{…background:#fcfdf8;color:#3c5933;outline-color:#8cac77}`, `.button-row`…).
- Tras `calidad-ordenia`: `dialog.modal-shell::backdrop{background:#21362e66}` (lo dejó así a propósito para este plan).
- TSX/TS: **0** colores, 0 `fontFamily`. Estilos en línea solo de caja: `app/page.tsx:5` (botón «Cerrar sesión» fijo),
  `app/login/page.tsx:3`, `app/reset-password/page.tsx:3`, `app/not-found.tsx:1`. No se tocan.
- `public/favicon.svg`: `#0C79D8`, `#2E9EFF`, `#68C4FF` (imagen, no CSS; fuera de alcance).

**ORD-04** (`~/Dev/reports/personal/auditoria-hefesto-ordenia-20261201.md:80-95`, todo en `globals.css:2`):
`p #8c9a90` sobre `#fff` 2,94:1; placeholders 2,13:1; `.entry small` 2,38:1; `.count` y `.input-tools>span`
2,53:1; `.examples` 2,51:1; pie `#a9b5a6` 2,03:1; `.delete` `#b9c1b6` 1,85:1; borde de la casilla 1,37:1; foco
`#8ec6ac` 1,94:1. `.inputbox textarea{…outline:0…}` y `.search input{…outline:0…}` quitan el foco visible del campo
de captura y del buscador. Tamaños de 8–11 px: `font-size:8px` ×6, `9px` ×11, `10px` ×10, `11px` ×14
(`.eyebrow`, `.pill`, `.examples`, `.count`, `.entry small`).

**Movimiento:** `globals.css:2` `button,a{transition:background .18s,color .18s,transform .18s}` con duración fija; no
hay `prefers-reduced-motion` en la hoja. No hay `@keyframes`.

**Lo que trae la hoja del kit** (hoy en `origin/develop` `3100f62`, 504 líneas: `[x-cloak]`, dos `:root`, bloques de
tema, `@media (prefers-reduced-motion: reduce){:root{--hf-dur:0ms;--hf-dur-slow:0ms}}`, `@page`, `@media print`).
Tokens que existen hoy: `--hf-bg --hf-surface --hf-surface-2 --hf-surface-3 --hf-panel --hf-text --hf-muted
--hf-hint --hf-accent --hf-accent-strong --hf-accent-soft --hf-on-accent --hf-on-danger --hf-focus --hf-border
--hf-border-2 --hf-field-border --hf-field-border-error --hf-overlay-border --hf-scrim --hf-{ok,warn,danger,info}-{fg,bg,border}
--hf-font-sans --hf-font-mono --hf-radius{,-sm,-lg} --hf-shadow{,-md,-lg} --hf-ring --hf-glow --hf-dur --hf-dur-slow
--hf-ease --hf-topbar-h --hf-brand-*`. `kit-linea-original` (borrador `plan-kit-linea-original.md`, decisiones 1, 5–9)
agrega `--hf-label-color`, `--hf-heading-muted`, `--hf-label-{font,size,tracking,case}`, `--hf-fs-display`,
`--hf-fs-page-title`, `--hf-lh-display`, `--hf-tracking-display`, `--hf-brand-on-dark`, `--hf-wordmark`; quita toda
regla `prefers-color-scheme: dark` sobre `:root` y declara el crema en `[data-hf-theme="light"]` y en
`@media (prefers-color-scheme: light){[data-hf-theme="system"]…}`. **No existen** `--hf-accent-fg` ni
`--hf-accent-display`. `--hf-scrim` es opaco (`#050605`): la opacidad la pone el consumidor con `color-mix()`.
Contrastes de la paleta (tabla del plan del kit, peor de las cuatro superficies): text 14,16 / 12,34 · muted 6,66 /
5,21 · hint 5,08 / 4,80 · accent 6,07 / 5,17 · field-border 3,47 / 3,12 (oscuro / crema).

## Reglas de aislamiento (obligatorias)

- Prohibido `docker`, `podman`, `docker compose` y prohibido inspeccionar contenedores, procesos o servicios ajenos
  (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`…). Si algo lo exigiera:
  `bloqueo.md` con el motivo y se detiene la tarea; no se busca atajo.
- Prohibido leer `.env`, archivos de entorno, llaves o credenciales de este u otros repos, servicios o usuarios. El
  servidor de las capturas arranca con valores de relleno explícitos (como `tests/app.test.mjs:3`), nunca con un `.env`.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- Todo lo pesado (`npm ci`, `npm run build`, `tsc`, el script de navegador) va por `~/bin/carga-segura`, un trabajo a
  la vez; prohibido subir `CARGA_MAX_*`.
- El motor de pruebas es el que fija el plan (comandos literales); no se agrega otro. Si un comando no corre:
  `bloqueo.md` con la salida literal.
- La hoja copiada `app/hefesto-ui.css` **no se edita nunca**: se reemplaza entera desde el kit. Un token que falte se
  pide al kit (`bloqueo.md`), no se declara en Ordenia.
- Navegador: siempre cerrado en `finally`, sin WebGL (`--disable-gpu --disable-webgl`), `reduced_motion="reduce"`.
- Sin push, sin PR, sin despliegue: los hace el cierre tras la parada de capturas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es sustituir literales CSS por tokens, una función pura de
  resolución de tema y un componente con tres botones; no hay jerarquía de objetos ni colaboración que ordenar (un
  `switch` de tres valores no justifica State ni Strategy).

## Decisiones de diseño

1. **Tema en el servidor, sin script inline.** `app/tema/servidor.ts` lee la cookie `hf-tema` con `cookies()` de
   `next/headers` y la pasa por `resolverTema()` de `lib/tema.ts` (función pura: `oscuro→dark`, `claro→light`,
   `sistema→system`, todo lo demás → `dark`). `layout.tsx` pone **siempre** `data-hf-theme` en `<html>` con ese
   valor (sin cookie o con basura: `dark`) y `generateViewport()` devuelve `colorScheme`: `dark` → `dark`,
   `light` → `light`, `system` → `dark light`. El
   primer byte de HTML ya trae el tema: no hay parpadeo ni hidratación distinta. Costo: leer cookies en el layout raíz
   vuelve dinámicas todas las rutas; `page.tsx:4` y `login/page.tsx:2` ya son `force-dynamic`, solo cambia el 404.
2. **«Sistema» lo resuelve CSS, no JS.** Con `data-hf-theme="system"` la hoja del kit aplica crema solo bajo
   `prefers-color-scheme: light`. El servidor no necesita conocer la preferencia del sistema.
3. **Selector de tema** (`app/selector-tema.tsx`, cliente): `<fieldset>` con `<legend>Tema</legend>` y tres
   `<button type="submit" name="hf-tema" value="oscuro|claro|sistema" aria-pressed>` (nombre y valores del campo del
   kit) con texto visible «Oscuro», «Claro», «Sistema» (rótulos del kit); el formulario llama a la server action
   `guardarTema` (funciona sin JS). Con JS, el `onClick` aplica el tema al instante
   (`document.documentElement.setAttribute('data-hf-theme', MAPA_TEMA[v])` y el `content` del meta `color-scheme`) y
   actualiza un `<span role="status">` («Tema: Claro»). Así el INP no espera la ida y vuelta al servidor. Lugar: el
   `<header>` del panel (visible en los tres anchos: `.sidebar-bottom` se oculta a ≤ 760 px, `globals.css:5`) y el pie
   de `login` y `reset-password`. Botones ≥ 24×24 px (se apunta a 40 px de alto).
4. **Cookie `hf-tema`, escrita solo por el servidor** (Server Action `guardarTema`, el equivalente Next de la ruta
   POST del kit): `Path=/`, `SameSite=Lax`, `HttpOnly` (solo la lee el servidor; el cliente aplica el atributo por su
   cuenta), `Secure` en producción (el despliegue es https; en `http://127.0.0.1` de las pruebas va sin `Secure`),
   `Max-Age=157680000` (5 años, como `cookie()->forever()`). Valor validado contra la lista blanca
   `oscuro|claro|sistema` **antes** de escribirlo, y lo que llega al atributo es siempre la salida de `resolverTema()`
   (nada del cliente llega sin filtrar al HTML). La action no redirige (sin redirección abierta).
   **CSRF:** Next 16 compara `Origin` con `Host`/`X-Forwarded-Host` en toda Server Action y `proxy.ts:4-7` ya exige
   `Origin` = `APP_URL` en todo POST de `/`, `/login` y `/reset-password` (su `matcher`); además la action lo
   comprueba explícitamente con `origenValido()` (defensa en profundidad, pura y probada). **Throttle:**
   `createLimiter(LIMITE_TEMA)` de `lib/rate-limit.ts` (20 escrituras por 60 s y clave) a nivel de módulo de la action;
   clave `claveLimiteTema(x-forwarded-for)` = el **último** salto (el que agrega el proxy de Coolify; los anteriores
   los controla el cliente). Excedido u origen ajeno: la action vuelve sin escribir; el tema ya aplicado en la
   pestaña se mantiene y la próxima carga vuelve al guardado (sin 429 visible: no hay respuesta que mostrar en una
   action de formulario).
5. **Mapa de roles → tokens para `globals.css`** (se asigna por rol del elemento, no por parecido del hex):

   | Rol hoy | Token |
   |---|---|
   | fondo de página (`:root` `#f8faf8`, `#fbfcf8`…) | `--hf-bg` |
   | tarjeta, panel, campo (`#fff`, `#fcfdf8`) | `--hf-surface` (campo y `.panel`: `--hf-panel` si es caja elevada) |
   | tintes de fondo secundarios (`#f2f6eb`, `#f5f8ef`, `#edf2e6`…) | `--hf-surface-2` / `--hf-surface-3` |
   | seleccionado, activo, chip destacado | `--hf-accent-soft` con texto `--hf-text` o `--hf-accent` |
   | texto principal (`#283d39`, `#3c5933`) | `--hf-text` |
   | texto secundario (`p`, `.field`, `#7b8d74`, `#8c9a90`) | `--hf-muted` |
   | texto terciario, placeholder, contador, pie, `.entry small`, `.delete` | `--hf-hint` |
   | rótulos `.eyebrow`, `.navlabel` | `--hf-label-color` + `--hf-label-{font,size,tracking,case}` |
   | acento y botón primario (`#547244`, `#628864`) | `--hf-accent` (fondo) + `--hf-on-accent` (texto); hover `--hf-accent-strong` |
   | separadores (`#e4eae1`, `#edf1e9`) | `--hf-border` / `--hf-border-2` (decorativos) |
   | borde de campo, casilla, `.pill` interactiva (`#dce6d6`, `#d5dfd1`) | `--hf-field-border` (≥ 3:1) |
   | foco (`#8ec6ac`, `#8cac77`) | `--hf-focus` |
   | `.green` · `.orange` · `.blue` | `--hf-ok-{bg,fg}` · `--hf-warn-{bg,fg}` · `--hf-info-{bg,fg}` |
   | `.purple` | `--hf-accent-soft` + `--hf-accent` |
   | `.alert`, `.error`, `.mic.recording`, `.row-action:hover` | `--hf-danger-{bg,fg,border}` (el estado sigue dicho en texto o con `aria-label`) |
   | `.avatar` | `--hf-surface-3` + `--hf-text` |
   | velo (`.overlay`, `dialog.modal-shell::backdrop`) | `color-mix(in srgb, var(--hf-scrim) 55%, transparent)` |
   | sombras | `--hf-shadow` / `--hf-shadow-md` / `--hf-shadow-lg` |
   | `.brand` (Manrope 800) | `var(--hf-font-sans)`, peso 800, color `--hf-text` (sin coral en el texto de la marca) |

6. **ORD-04 de raíz:** fuera `outline:0`; foco único `:focus-visible{outline:3px solid var(--hf-focus);
   outline-offset:2px}` para `button, a, input, textarea, select, [tabindex]`; ningún `font-size` < 12 px
   (`--hf-label-size` es 12 px); `color` solo con tokens de texto (un borde o separador nunca se usa como color de
   texto). Las cifras de contraste las garantiza la hoja del kit en los dos modos y la tarea 5 las vuelve a medir.
7. **Movimiento:** `transition: … var(--hf-dur) var(--hf-ease)`; la hoja del kit baja `--hf-dur` a 0 ms con
   `prefers-reduced-motion: reduce`.
8. **`--hf-wordmark` no aplica:** el pie de Ordenia (`dashboard.tsx:30`) son dos frases, no la marca gigante. No se
   agrega.

## Tarea 1 — La hoja del kit, copiada sin editar desde `<SHA_KIT>`

**Archivos:** `app/hefesto-ui.css` (nuevo, copia), `tests/linea-hefesto.test.mjs` (nuevo; esta tarea agrega el
primer bloque), `app/layout.tsx` (solo la línea de import).

**Paso de copia (literal; `<SHA_KIT>` lo completa el arquitecto antes de sellar):**

```bash
KIT=~/Dev/personal/hefesto-laravel-ui; SHA=<SHA_KIT>
git -C "$KIT" fetch origin develop
git -C "$KIT" merge-base --is-ancestor "$SHA" origin/develop || { echo "SHA fuera de develop" > bloqueo.md; exit 1; }
{ printf '/* hefesto-laravel-ui@%s resources/css/hefesto-ui.css — copia sin editar; se reemplaza, no se edita */\n' "$SHA"
  git -C "$KIT" show "$SHA:resources/css/hefesto-ui.css"; } > app/hefesto-ui.css
```

`layout.tsx`: `import './hefesto-ui.css';` en la línea anterior a `import './globals.css';`.

**Test (escribirlo primero) — inicio de `tests/linea-hefesto.test.mjs`:**

```js
import {test} from 'node:test';import assert from 'node:assert/strict';import {readFileSync,readdirSync} from 'node:fs';
const leer=p=>readFileSync(new URL('../'+p,import.meta.url),'utf8');
const sinComentarios=s=>s.replace(/\/\*[\s\S]*?\*\//g,'');
const archivos=(dir,re)=>readdirSync(new URL('../'+dir,import.meta.url),{recursive:true}).map(f=>`${dir}/${f}`).filter(f=>re.test(f));
const HOJA='app/hefesto-ui.css';

test('T1: la hoja del kit está copiada con su commit de origen',()=>{
 const h=leer(HOJA);const cab=h.split('\n')[0];
 assert.match(cab,/^\/\* hefesto-laravel-ui@[0-9a-f]{40} resources\/css\/hefesto-ui\.css — copia sin editar; se reemplaza, no se edita \*\/$/);
});
test('T1: es la línea original (oscuro por omisión, crema solo por elección) y sin fuentes web',()=>{
 const h=sinComentarios(leer(HOJA));
 assert.doesNotMatch(h,/prefers-color-scheme:\s*dark/,'la hoja copiada es anterior a kit-linea-original');
 assert.match(h,/\[data-hf-theme="light"\]/);
 assert.match(h,/prefers-color-scheme:\s*light\)\s*\{\s*\[data-hf-theme="system"\]/);
 assert.match(h,/prefers-reduced-motion:\s*reduce\)\s*\{[^}]*--hf-dur:\s*0ms/);
 assert.doesNotMatch(h,/@import|@font-face|fonts\.googleapis|fonts\.bunny/);
 assert.doesNotMatch(h,/--hf-accent-fg\s*:|--hf-accent-display\s*:/);
});
test('T1: el layout carga la hoja del kit antes que la propia',()=>{
 const s=leer('app/layout.tsx');const k=s.indexOf("import './hefesto-ui.css'"),g=s.indexOf("import './globals.css'");
 assert.ok(k>-1&&g>-1&&k<g);
});
```

**Verificación:**
- Rojo: `node --test tests/linea-hefesto.test.mjs` → ≠ 0 (`ENOENT … app/hefesto-ui.css`).
- Verde: `node --test tests/linea-hefesto.test.mjs` → `# tests 3`, `# pass 3`, `# fail 0`.
- Copia fiel: `git -C ~/Dev/personal/hefesto-laravel-ui show <SHA_KIT>:resources/css/hefesto-ui.css | diff - <(tail -n +2 app/hefesto-ui.css) && echo IDENTICA` → `IDENTICA`.

**Criterios:** la hoja es byte a byte la del kit salvo la cabecera; nada más se edita en esta tarea.

## Tarea 2 — `lib/tema.ts`: resolución del tema por cookie como función pura

**Archivos:** `lib/tema.ts` (nuevo, **sin imports**, solo sintaxis borrable: nada de `enum` ni `namespace`),
`tests/tema.test.mjs` (nuevo).

**Contrato exacto:**

```ts
export const COOKIE_TEMA = 'hf-tema';
export const VALORES_TEMA = ['oscuro', 'claro', 'sistema'] as const;      // valores de la cookie (contrato del kit)
export type ValorTema = (typeof VALORES_TEMA)[number];
export type AtributoTema = 'dark' | 'light' | 'system';                   // valores de data-hf-theme
export const MAPA_TEMA: Readonly<Record<ValorTema, AtributoTema>>;        // { oscuro:'dark', claro:'light', sistema:'system' }, congelado
/** Valor crudo de la cookie → atributo. Lista blanca exacta (Object.hasOwn); sin cookie o basura → 'dark'. */
export function resolverTema(valor: unknown): AtributoTema;
/** Valor del campo POST → ValorTema válido, o null (no se escribe nada). */
export function valorTema(valor: unknown): ValorTema | null;
/** Atributo → valor de la cookie (botón activo): 'light'→'claro', 'system'→'sistema', lo demás→'oscuro'. */
export function valorDeAtributo(atributo: string | null | undefined): ValorTema;
/** Contenido del meta color-scheme. */
export function colorSchemeDe(atributo: AtributoTema): 'dark' | 'light' | 'dark light';
/** Texto visible y anunciado. */
export function etiquetaTema(atributo: AtributoTema): 'Oscuro' | 'Claro' | 'Sistema';
/** Equivalente a cookie()->forever() de Laravel: 5 años. */
export function opcionesCookieTema(produccion: boolean): {
  path: '/'; sameSite: 'lax'; httpOnly: true; secure: boolean; maxAge: 157680000;
};
/** CSRF explícito: Origin presente, parseable y = origen de APP_URL; sin APP_URL, host de Origin = Host. */
export function origenValido(origin: string | null, appUrl: string | undefined, host: string | null): boolean;
/** Clave del throttle: último salto de X-Forwarded-For recortado, o 'sin-ip'. */
export function claveLimiteTema(xff: string | null): string;
export const LIMITE_TEMA: { readonly max: 20; readonly windowMs: 60000 };
```

**Test (escribirlo primero) — `tests/tema.test.mjs`:**

```js
import {test} from 'node:test';import assert from 'node:assert/strict';import {readFileSync} from 'node:fs';
import {COOKIE_TEMA,VALORES_TEMA,MAPA_TEMA,resolverTema,valorTema,valorDeAtributo,colorSchemeDe,etiquetaTema,
 opcionesCookieTema,origenValido,claveLimiteTema,LIMITE_TEMA} from '../lib/tema.ts';

const BASURA=[undefined,null,'',' claro','claro ','CLARO','Oscuro','light','dark','system','auto',
 '__proto__','constructor','toString','hasOwnProperty','claro"><script>alert(1)</script>','claro; Path=/','oscuro%00',
 123,{},['claro']];

test('T2: tabla de mapeo del contrato (oscuro→dark, claro→light, sistema→system)',()=>{
 assert.equal(COOKIE_TEMA,'hf-tema');
 assert.deepEqual([...VALORES_TEMA],['oscuro','claro','sistema']);
 assert.deepEqual({...MAPA_TEMA},{oscuro:'dark',claro:'light',sistema:'system'});
 assert.ok(Object.isFrozen(MAPA_TEMA));
 for(const [v,a] of [['oscuro','dark'],['claro','light'],['sistema','system']])assert.equal(resolverTema(v),a,v);
});
test('T2: sin cookie o valor basura → dark',()=>{
 for(const malo of BASURA)assert.equal(resolverTema(malo),'dark',JSON.stringify(malo));
});
test('T2: el POST solo acepta la lista blanca exacta',()=>{
 for(const v of VALORES_TEMA)assert.equal(valorTema(v),v);
 for(const malo of BASURA)assert.equal(valorTema(malo),null,JSON.stringify(malo));
});
test('T2: del atributo al botón activo y etiquetas visibles',()=>{
 assert.equal(valorDeAtributo('light'),'claro');assert.equal(valorDeAtributo('system'),'sistema');
 for(const a of ['dark',null,undefined,'','x'])assert.equal(valorDeAtributo(a),'oscuro');
 assert.equal(etiquetaTema('dark'),'Oscuro');assert.equal(etiquetaTema('light'),'Claro');assert.equal(etiquetaTema('system'),'Sistema');
});
test('T2: meta color-scheme dark por omisión',()=>{
 assert.equal(colorSchemeDe('dark'),'dark');assert.equal(colorSchemeDe('light'),'light');assert.equal(colorSchemeDe('system'),'dark light');
 assert.equal(colorSchemeDe(resolverTema(undefined)),'dark');
});
test('T2: cookie equivalente a cookie()->forever()',()=>{
 assert.deepEqual(opcionesCookieTema(true),{path:'/',sameSite:'lax',httpOnly:true,secure:true,maxAge:157680000});
 assert.deepEqual(opcionesCookieTema(false),{path:'/',sameSite:'lax',httpOnly:true,secure:false,maxAge:157680000});
});
test('T2: POST sin Origin válido → rechazado',()=>{
 const APP='https://ordenia.hefesto.cl';
 assert.equal(origenValido(APP,APP,'ordenia.hefesto.cl'),true);
 assert.equal(origenValido('https://ordenia.hefesto.cl/',APP,'x'),false,'Origin trae solo esquema+host');
 for(const o of [null,'','null','https://malo.example','http://ordenia.hefesto.cl','https://ordenia.hefesto.cl.malo.example','no es url'])
  assert.equal(origenValido(o,APP,'ordenia.hefesto.cl'),false,String(o));
 assert.equal(origenValido('http://127.0.0.1:13019',undefined,'127.0.0.1:13019'),true);
 assert.equal(origenValido('http://127.0.0.1:13019',undefined,'otro:1'),false);
 assert.equal(origenValido(null,undefined,'127.0.0.1:13019'),false);
});
test('T2: throttle con el último salto del proxy',()=>{
 assert.deepEqual({...LIMITE_TEMA},{max:20,windowMs:60000});
 assert.equal(claveLimiteTema('1.1.1.1, 10.0.0.2'),'10.0.0.2');
 assert.equal(claveLimiteTema(' 10.0.0.2 '),'10.0.0.2');
 for(const v of [null,'',' , '])assert.equal(claveLimiteTema(v),'sin-ip');
});
test('T2: lib/tema.ts no importa nada (node:test lo carga sin compilar)',()=>{
 assert.doesNotMatch(readFileSync(new URL('../lib/tema.ts',import.meta.url),'utf8'),/^\s*import\s/m);
});
```

**Verificación:**
- Rojo: `node --test tests/tema.test.mjs` → ≠ 0 (`ERR_MODULE_NOT_FOUND … lib/tema.ts`).
- Verde: `node --test tests/tema.test.mjs` → `# tests 9`, `# pass 9`, `# fail 0`.

## Tarea 3 — El servidor aplica el tema antes de pintar; selector accesible

**Archivos:** `app/tema/servidor.ts` (nuevo), `app/tema/actions.ts` (nuevo), `app/selector-tema.tsx` (nuevo),
`app/layout.tsx`, `app/page.tsx` (pasa `tema` a `Dashboard`), `app/dashboard.tsx` (prop `tema` y `<SelectorTema>` en
`<header>`), `app/login/page.tsx`, `app/reset-password/page.tsx` (selector al pie), `tests/linea-hefesto.test.mjs`
(agrega el bloque T3).

**Contrato:**
- `app/tema/servidor.ts`: `import {cookies} from 'next/headers';`
  y `export async function temaDeLaPeticion(): Promise<AtributoTema> { return resolverTema((await cookies()).get(COOKIE_TEMA)?.value); }`.
- `layout.tsx`: `export async function generateViewport(): Promise<Viewport> { return { colorScheme: colorSchemeDe(await temaDeLaPeticion()) }; }`;
  `Layout` pasa a `async`, `const tema = await temaDeLaPeticion();` y `<html lang="es" data-hf-theme={tema}>` (siempre
  presente; `dark` sin cookie). Sin `<script>` ni `dangerouslySetInnerHTML`. Antes de escribir, confirmar con context7
  o `node_modules/next/dist/lib/metadata/types/extra-types.d.ts` que `colorScheme` acepta `'dark light'`; si no,
  `bloqueo.md` (no se castea).
- `app/tema/actions.ts`: `'use server'`; `import {cookies, headers} from 'next/headers';`,
  `import {createLimiter} from '../../lib/rate-limit';`, `const limite = createLimiter(LIMITE_TEMA);` (sin exportar:
  un archivo `'use server'` solo exporta funciones async); `export async function guardarTema(formData: FormData): Promise<void>`,
  en este orden: `const h = await headers();`
  `if (!origenValido(h.get('origin'), process.env.APP_URL, h.get('host'))) return;`
  `if (!limite.check(claveLimiteTema(h.get('x-forwarded-for'))).ok) return;`
  `const v = valorTema(formData.get('hf-tema')); if (!v) return;`
  `(await cookies()).set(COOKIE_TEMA, v, opcionesCookieTema(process.env.NODE_ENV === 'production'));`. Sin `redirect`.
- `proxy.ts` **no se toca**: su chequeo de `Origin` en POST y su `matcher` (`'/'`, `'/login'`, `'/reset-password'`)
  ya cubren las páginas que llevan el selector; la prueba T3 lo fija para que nadie lo quite.
- `app/selector-tema.tsx`: `'use client'`; props `{inicial: AtributoTema}`; estado `tema: AtributoTema`; `<form
  action={guardarTema} className="tema-selector"><fieldset><legend>Tema</legend>` + tres botones `name="hf-tema"`
  (`oscuro` «Oscuro», `claro` «Claro», `sistema` «Sistema») con `aria-pressed={valorDeAtributo(tema)===v}`;
  `onClick={() => aplicar(v)}` que hace `document.documentElement.setAttribute('data-hf-theme', MAPA_TEMA[v])`,
  actualiza `meta[name="color-scheme"]` con `colorSchemeDe(MAPA_TEMA[v])` y `setTema(MAPA_TEMA[v])`;
  `<span role="status" className="tema-estado">Tema: {etiquetaTema(tema)}</span>`. Sin `localStorage` ni
  `document.cookie` (la cookie la escribe solo el servidor).
- CSS del selector (en `globals.css`, solo tokens): `.tema-selector fieldset{border:0;margin:0;padding:0;display:flex;gap:4px}`,
  `.tema-selector button{min-height:40px;min-width:40px;…}`, `[aria-pressed="true"]` con `--hf-accent-soft` y borde
  `--hf-accent` (el estado también lo dice `aria-pressed` y el texto de estado, no solo el color),
  `legend` y `.tema-estado` visualmente ocultos con la técnica de recorte (no `display:none`).

**Test (escribirlo primero) — agregar a `tests/linea-hefesto.test.mjs`:**

```js
test('T3: el servidor lee la cookie y la valida',()=>{
 const s=leer('app/tema/servidor.ts');
 assert.match(s,/from 'next\/headers'/);assert.match(s,/await cookies\(\)/);
 assert.match(s,/resolverTema\(/);assert.match(s,/COOKIE_TEMA/);
});
test('T3: el layout pone el tema en <html> y el meta color-scheme, sin script inline',()=>{
 const s=leer('app/layout.tsx');
 assert.match(s,/export async function generateViewport\(/);
 assert.match(s,/colorScheme:\s*colorSchemeDe\(await temaDeLaPeticion\(\)\)/);
 assert.match(s,/<html lang="es" data-hf-theme=\{tema\}>/);
 assert.doesNotMatch(s,/dangerouslySetInnerHTML|<script/);
});
test('T3: la action comprueba Origin, limita y valida antes de escribir; no redirige',()=>{
 const a=leer('app/tema/actions.ts');
 assert.match(a,/^'use server';/);
 assert.match(a,/import\s*\{\s*createLimiter\s*\}\s*from '\.\.\/\.\.\/lib\/rate-limit'/);
 assert.match(a,/createLimiter\(LIMITE_TEMA\)/);
 const o=a.indexOf('origenValido('),l=a.indexOf('limite.check(claveLimiteTema('),v=a.indexOf("valorTema(formData.get('hf-tema'))"),w=a.indexOf('.set(COOKIE_TEMA');
 assert.ok(o>-1&&l>o&&v>l&&w>v,'orden: Origin → throttle → lista blanca → escribir');
 assert.match(a,/opcionesCookieTema\(/);assert.doesNotMatch(a,/redirect\(/);
});
test('T3: proxy.ts sigue rechazando POST sin Origin propio en las páginas del selector',()=>{
 const p=leer('proxy.ts');
 assert.match(p,/if\(!origin\|\|origin!==allowed\)return NextResponse\.json\(\{error:'Origen no autorizado'\},\{status:403\}\)/);
 for(const r of ["'/'","'/login'","'/reset-password'"])assert.ok(p.includes(r),r);
});
test('T3: selector de tema con nombre, estado anunciado y sin almacenamiento local',()=>{
 const c=leer('app/selector-tema.tsx');
 assert.match(c,/^'use client';/);assert.match(c,/action=\{guardarTema\}/);
 assert.match(c,/<fieldset\b/);assert.match(c,/<legend\b[^>]*>Tema<\/legend>/);
 for(const [v,txt] of [['oscuro','Oscuro'],['claro','Claro'],['sistema','Sistema']]){
  assert.match(c,new RegExp(`value="${v}"`));assert.match(c,new RegExp(`>${txt}<`));
 }
 assert.match(c,/type="submit"/);assert.match(c,/name="hf-tema"/);assert.match(c,/aria-pressed=\{/);
 assert.match(c,/role="status"/);assert.match(c,/setAttribute\('data-hf-theme',\s*MAPA_TEMA\[/);
 assert.match(c,/meta\[name="color-scheme"\]/);assert.doesNotMatch(c,/localStorage|document\.cookie/);
});
test('T3: el selector está en el panel (cabecera) y en login y recuperación',()=>{
 const d=leer('app/dashboard.tsx');
 assert.match(d,/<header>[\s\S]*<SelectorTema inicial=\{tema\}\/>[\s\S]*<\/header>/);
 for(const f of ['app/login/page.tsx','app/reset-password/page.tsx'])assert.match(leer(f),/<SelectorTema inicial=\{await temaDeLaPeticion\(\)\}\/>/,f);
 assert.match(leer('app/page.tsx'),/tema=\{await temaDeLaPeticion\(\)\}/);
});
```

**Verificación:**
- Rojo: `node --test tests/linea-hefesto.test.mjs` → ≠ 0 (falla T3, `ENOENT … app/tema/servidor.ts`).
- Verde: `node --test tests/linea-hefesto.test.mjs tests/tema.test.mjs` → `# tests 18`, `# pass 18`, `# fail 0`.
- Tipos: `~/bin/carga-segura npm run check` → sale 0 (requiere `~/bin/carga-segura npm ci` una vez en el worktree).

## Tarea 4 — `globals.css` consume solo `var(--hf-*)` (cierra ORD-04 en el código)

**Archivos:** `app/globals.css` (reescritura de valores; se puede desminificar, una regla por línea),
`tests/linea-hefesto.test.mjs` (agrega el bloque T4). Nada más.

**Contrato:** decisiones 5–7. `:root{color:var(--hf-text);background:var(--hf-bg);font-family:var(--hf-font-sans);font-synthesis:none}`.
Se borra la línea 1 (`@import` de Google Fonts). Ninguna declaración `--hf-*` en `globals.css` (Ordenia consume, no
declara); variables propias, si hacen falta, con prefijo `--ord-` y valor `var(--hf-*)` o no cromático. Las clases
`.green/.orange/.blue/.purple` conservan su nombre (las usan `dashboard.tsx` y `connections-panel.tsx`). Tamaños
< 12 px suben a 12 px (o `var(--hf-label-size)` en rótulos); si eso desborda a 390 px, se ajusta el espaciado, no el
tamaño.

**Test (escribirlo primero) — agregar a `tests/linea-hefesto.test.mjs`:**

```js
const CSS=()=>sinComentarios(leer('app/globals.css'));
const TEXTO=/^(var\(--hf-(text|muted|hint|accent|accent-strong|on-accent|on-danger|(ok|warn|danger|info)-fg|label-color|heading-muted|brand-on-dark)\)|inherit|currentColor|transparent)$/;

test('T4: globals.css sin colores literales ni fuentes web',()=>{
 const css=CSS();
 assert.doesNotMatch(css,/#[0-9a-fA-F]{3,8}\b/,'color hex');
 assert.doesNotMatch(css,/\b(rgba?|hsla?|hwb|lab|lch|oklab|oklch)\(/,'función de color literal');
 assert.doesNotMatch(css,/:\s*(white|black|gr[ae]y|red|green|blue|orange|purple)\s*[;}!]/i,'color con nombre');
 assert.doesNotMatch(css,/@import|@font-face|fonts\.googleapis|fonts\.gstatic/);
});
test('T4: tipografía solo por token',()=>{
 const css=CSS();
 for(const m of css.matchAll(/font-family\s*:\s*([^;}]+)/g))assert.match(m[1].trim(),/^(var\(--hf-font-(sans|mono)\)|var\(--hf-label-font\)|inherit)$/,m[0]);
 for(const m of css.matchAll(/(?:^|[;{\s])font\s*:\s*([^;}]+)/g))assert.equal(m[1].trim(),'inherit',m[0]);
});
test('T4: Ordenia consume tokens y no los declara',()=>{
 assert.doesNotMatch(CSS(),/--hf-[a-z0-9-]+\s*:/);
});
test('T4: todo var(--hf-*) que usa Ordenia existe en la hoja del kit',()=>{
 const hoja=leer(HOJA);const usados=new Set();
 for(const f of [...archivos('app',/\.(css|tsx?)$/)].filter(f=>f!==HOJA))
  for(const m of leer(f).matchAll(/var\((--hf-[a-z0-9-]+)/g))usados.add(m[1]);
 assert.ok(usados.size>=15,`muy pocos tokens: ${usados.size}`);
 for(const t of usados)assert.match(hoja,new RegExp(`${t}\\s*:`),`${t} no existe en la hoja del kit`);
});
test('T4: color de texto solo con tokens de texto (ORD-04)',()=>{
 for(const m of CSS().matchAll(/(?:^|[;{\s])color\s*:\s*([^;}]+)/g))assert.match(m[1].trim(),TEXTO,m[0]);
});
test('T4: foco visible con --hf-focus y nunca quitado (ORD-04)',()=>{
 const css=CSS();
 assert.doesNotMatch(css,/outline\s*:\s*(0|none)\s*[;}!]/);
 assert.doesNotMatch(css,/outline-color\s*:\s*(?!var\(--hf-focus\))/);
 for(const sel of ['button','a','input','textarea','select'])
  assert.match(css,new RegExp(`(^|[,}\\s])${sel}:focus-visible[^{]*\\{[^}]*outline\\s*:\\s*3px solid var\\(--hf-focus\\)`),sel);
});
test('T4: ningún texto por debajo de 12 px (ORD-04)',()=>{
 for(const m of CSS().matchAll(/font-size\s*:\s*(\d+(?:\.\d+)?)px/g))assert.ok(Number(m[1])>=12,m[0]);
});
test('T4: movimiento por token (prefers-reduced-motion lo baja a 0)',()=>{
 for(const m of CSS().matchAll(/(?:transition|animation)(?:-duration)?\s*:\s*([^;}]+)/g))
  assert.doesNotMatch(m[1],/(^|[\s,])\d*\.?\d+m?s\b/,m[0]);
});
test('T4: velo con el scrim del kit y selector con área táctil',()=>{
 const css=CSS();
 assert.match(css,/::backdrop\s*\{[^}]*color-mix\(in srgb,\s*var\(--hf-scrim\)/);
 const m=css.match(/\.tema-selector button\s*\{[^}]*min-height\s*:\s*(\d+)px/);assert.ok(m&&Number(m[1])>=24);
});
test('T4: los componentes no fijan colores ni fuentes',()=>{
 for(const f of archivos('app',/\.tsx?$/)){const s=leer(f);
  assert.doesNotMatch(s,/['"`]#[0-9a-fA-F]{3,8}['"`]/,f);assert.doesNotMatch(s,/\b(rgba?|hsla?|oklch)\(/,f);assert.doesNotMatch(s,/fontFamily/,f);}
});
```

**Verificación:**
- Rojo: `node --test tests/linea-hefesto.test.mjs` → ≠ 0 (T4 cae en «color hex»).
- Verde: `node --test tests/linea-hefesto.test.mjs tests/tema.test.mjs` → `# tests 28`, `# pass 28`, `# fail 0`.
- Sin regresión: `~/bin/carga-segura npm run check` → 0; `~/bin/carga-segura npm run build` → 0;
  `node --test tests/*.test.mjs` → `# fail 0` (incluye `app.test.mjs` sobre el build y los de `calidad-ordenia`).
- Conteo: `grep -cE '#[0-9a-fA-F]{3,8}\b' app/globals.css` → `0` (antes 140 literales).

## Tarea 5 — Medido en el navegador y capturas para César (PARADA OBLIGATORIA)

**Archivos:** `tests/navegador/linea-hefesto.py` (nuevo; Python Playwright ya instalado en `~/.local/bin`, como el
kit; **no** se agrega Playwright ni axe a `package.json`), `tests/navegador/README.md` **no** (el uso va en el
docstring del script).

**Servidor:** `.next/standalone/server.js` del build de la tarea 4, en `127.0.0.1:13019`, con el entorno de relleno de
`tests/app.test.mjs:3` (`SUPABASE_URL=http://127.0.0.1:14999`, `SUPABASE_PUBLISHABLE_KEY=placeholder`,
`DATABASE_URL=''`, `APP_URL` = la raíz). Sin `.env`, sin docker. Rutas anónimas: `/login`, `/reset-password`,
`/no-existe` (404). El panel exige sesión de Supabase: **no se captura aquí** (ver parada).

**`linea-hefesto.py <url> --capturas <dir>` imprime una línea `OK …` por medición o falla:**
1. Chromium `args=["--disable-gpu","--disable-webgl"]`, `reduced_motion="reduce"`, por ruta × ancho (1440×900 y
   390×844) × cookie `hf-tema` (`ninguna`, `oscuro`, `claro`, `sistema`) × `color_scheme` del contexto
   (`no-preference`, `light`, `dark`):
   - sin cookie y con `oscuro`: `data-hf-theme="dark"` en el HTML servido (leído de la respuesta, no del DOM), fondo
     computado del `<body>` = `--hf-bg` oscuro de la hoja **también con `color_scheme="light"`**; meta `color-scheme` = `dark`.
   - `claro`: `data-hf-theme="light"`, crema con cualquier preferencia; meta `light`.
   - `sistema`: `data-hf-theme="system"`, crema solo con `color_scheme="light"`, oscuro con `dark` y `no-preference`;
     meta `dark light`.
   - cookie basura (`claro"><b>`, `light`, `__proto__`): igual que sin cookie (`dark`) y el HTML no contiene `<b>`.
   - **CSRF:** `request.post('/login')` con `Next-Action` de relleno y cuerpo `hf-tema=claro` **sin** `Origin`, y otro
     con `Origin: https://malo.example` → 403 y ninguna cabecera `Set-Cookie` con `hf-tema`. El POST del selector desde
     la página (Origin propio) sí deja `Set-Cookie: hf-tema=claro` con `Max-Age=157680000`, `Path=/`, `SameSite=Lax`
     y `HttpOnly`.
   - El selector se pulsa una vez por ruta × ancho (6 envíos en total), bajo `LIMITE_TEMA` (20/min): el throttle no
     se mide aquí, lo cubren la prueba de orden de T3 y las de `createLimiter` de `calidad-ordenia`.
   - Contraste medido en el render (colores computados, compuestos sobre el primer fondo opaco hacia arriba) de todo
     nodo de texto visible ≥ 4,5:1 (≥ 3:1 si ≥ 24 px o ≥ 18,66 px en negrita); borde de los campos contra su superficie
     ≥ 3:1. Se imprime el peor par por página con su selector.
   - Foco por teclado (foco explícito en el elemento anterior + `Tab`): campo de correo, botón primario y botones del
     selector muestran `outline` de 3 px con color ≥ 3:1 contra el fondo que lo rodea y no tapado (`elementFromPoint`
     en el centro del elemento devuelve el elemento o un descendiente).
   - Selector: tres botones con nombre accesible «Oscuro», «Claro», «Sistema»; exactamente uno con
     `aria-pressed="true"`; al pulsar «Claro» cambia `data-hf-theme` a `light` antes de cualquier respuesta de red
     (se mide con la ruta del POST retenida) y el `role="status"` dice «Tema: Claro»; tras recargar, la cookie
     `hf-tema=claro` mantiene crema. Cada botón mide ≥ 24×24 px.
   - Ninguna entrada de `performance.getEntriesByType('resource')` termina en `.woff`, `.woff2`, `.ttf`, `.otf` ni
     apunta a `fonts.googleapis.com`; `font-family` computado del `<body>` empieza por `ui-sans-serif`.
   - CLS: `PerformanceObserver` de `layout-shift` (sin `hadRecentInput`) suma < 0,1 tras la carga; tras cambiar el
     tema con el selector, 0 desplazamientos.
   - A 390 px `document.documentElement.scrollWidth <= innerWidth`. Sin errores de consola salvo la conexión
     rechazada al Supabase de relleno (filtrada por URL `127.0.0.1:14999`, nunca por texto genérico).
2. Capturas `<dir>/<ruta>-<ancho>-<oscuro|claro>.png` (cookie `hf-tema=oscuro`/`claro`): 3 rutas × 2 anchos × 2 temas = 12.
3. Cada contexto y el navegador se cierran en `finally`; un `TimeoutError` cuenta como fallo; la salida termina con
   `TOTAL OK <n>`.

**Verificación:**
- `~/bin/carga-segura python3 tests/navegador/linea-hefesto.py http://127.0.0.1:13019 --capturas build/linea-hefesto/capturas`
  → última línea `TOTAL OK <n>` con n ≥ 150, sale 0.
- `ls build/linea-hefesto/capturas/*.png | wc -l` → `12`.
- `pgrep -f 'chrom|headless_shell' -u "$USER"` tras el script → sin procesos del script (el servidor standalone
  también se detiene en `finally`).

**PARADA OBLIGATORIA (César).** Con la tarea 5 verde, el constructor **se detiene** y escribe en
`.superpowers/minimax/linea-hefesto-ordenia/parada-capturas.md` la lista de las 12 capturas y el peor contraste por
página. El arquitecto completa las del **panel** (`/`, que exige sesión) con el MCP `playwright` o `chrome-devtools`
contra el entorno de desarrollo de César con su sesión (escritorio 1440 y móvil 390, oscuro y crema, más el foco en
el campo de captura y en el buscador), y se las muestra a César junto con **las decisiones visibles, una por una,
para que las apruebe explícitamente**:
1. **Oscuro por omisión:** quien tiene el sistema en claro verá Ordenia en oscuro hasta elegir «Claro» o «Sistema»
   (hoy Ordenia es clara para todos: el cambio es grande para quien ya la usa).
2. **De verde salvia a la paleta Hefesto** (acento coral del kit, crema en vez del blanco verdoso actual).
3. **Fuera DM Sans y Manrope**: tipografía del sistema (cambia el aspecto de la marca «Ordenia» en el panel).
4. **Rótulos del selector** «Oscuro / Claro / Sistema» (los del kit) en la cabecera del panel y al pie de login.
**Sin el visto bueno explícito de César no hay merge.** Las capturas no se commitean (`build/` ya está fuera del repo o se agrega a `.gitignore` en esta tarea).

## Verificación final

- `node --test tests/tema.test.mjs tests/linea-hefesto.test.mjs` → `# fail 0`.
- `~/bin/carga-segura npm run check` → 0 · `~/bin/carga-segura npm run build` → 0 · `node --test tests/*.test.mjs` → `# fail 0`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0.
- `git diff --stat origin/main -- app/hefesto-ui.css` solo agrega el archivo; `git diff origin/main --name-only` no
  incluye `.env*`, `docker-compose*`, `package.json` ni `package-lock.json`.
- Todo por `bash $S/verificar.sh linea-hefesto-ordenia <N|final> '<comando>'`.

## Despliegue (cómo llega a producción)

Coolify despliega Ordenia desde `origin/coolify`, que desciende de `main` (hoy `coolify` = `main` + el merge del PR #3
«from buguenocesar92/main»; `rev-list --left-right --count origin/main...origin/coolify` = `0 1`). Ordenia no tiene
`develop`: el PR de esta rama va a `main` con verde estricto (lo fusiona dev-8a), y después un PR `main → coolify`
(como el #3) lleva el cambio a producción; sin ese segundo PR el cambio queda sin desplegar. Mismo camino para
`calidad-ordenia`, que va antes. Verificación en vivo tras el despliegue (la hace el arquitecto).

## Capturas para César (parada)

Las del panel `/` necesitan sesión de Supabase: se sacan en la parada, con César presente, usando la sesión de dev y
con datos de prueba; ningún dato real visible en las capturas (si aparece alguno, se descartan y se rehacen).

## Fuera de alcance

- Publicar `tokens.css` instalable en el kit (cuando exista, un plan aparte cambia la copia por la dependencia).
- Editar `app/hefesto-ui.css` o pedirle al kit tokens nuevos dentro de este plan (si falta uno: `bloqueo.md`).
- `--hf-wordmark` (Ordenia no tiene marca gigante en el pie), `public/favicon.svg` y los SVG de `public/`.
- Quitar Tailwind de `postcss.config.mjs`/`devDependencies` (no se usa; limpieza aparte).
- ORD-05 (modales, ya en `calidad-ordenia`), ORD-13 (botones de icono sin nombre y áreas táctiles fuera del
  selector), ORD-06/07/08 y el resto de la auditoría.
- Reestructurar componentes, textos o el layout del panel; mover estilos en línea de caja (`page.tsx:5`,
  `login/page.tsx:3`, `reset-password/page.tsx:3`, `not-found.tsx:1`).
- Agregar Playwright, axe o cualquier dependencia npm; docker; push, PR, merge y despliegue (cierre, tras la parada).

PLAN_LISTO
