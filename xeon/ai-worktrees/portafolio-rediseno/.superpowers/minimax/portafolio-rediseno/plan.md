# Plan: rediseño del portafolio personal (cesarbugueno.dev)

> **ESTADO: BLOQUEADO (ronda 6, 10-dic).** La ronda 6 (opus) dejó objeciones mayores: el skip link ocupa 44 px en el flujo de todas las páginas, el canvas sin apilamiento ni aspecto 4:3, `destruir()` no idempotente y `three` colándose en la carga inicial. Se aplicaron en
> `## Correcciones de la ronda 6`, que PREVALECE sobre cualquier texto anterior del plan. No hay ronda 7: no se
> sella ni se construye hasta que César decida. Crítica: `objeciones-ronda6.md`.

Repo: `Hefesto-spa/portafolio` · rama `feature/portafolio-rediseno` desde `hefesto/develop` (0ac3c3d).
Entidad: **Hefesto / personal**. Diseño aprobado como referencia visual: artifact «Portafolio César · rediseño»
(https://claude.ai/artifact/6Qq697WEmjXQkksSFRzNPN), artboards `Main` (escritorio), `Movil` y `Movimiento`.
**No normativo**: requiere sesión y el constructor no lo abre. Solo valen las tablas, medidas y textos de este plan.

## Datos de cliente: no

El sitio es estático y público. No hay datos personales de terceros, ni de clientes, ni de la Municipalidad de
Graneros ni de muni-kit/Codelco. Las únicas personas nombradas son César (autor) y sus empleadores pasados que ya
figuran en el sitio publicado (Babel, Europa Press, Gux).

## Objetivo

Reemplazar la portada «dossier verde» por el rediseño editorial «forja»: hero con escena Three.js + GSAP (mejora
progresiva), casos con imagen y video, capacidades, sección discreta «Ecosistema» (Hefesto, Next-IA, Next-IA Sitios)
y contacto, en español (`/`) e inglés (`/en/`), con tokens de Hefesto UI, WCAG 2.2 AA medido y Core Web Vitals
(LCP < 2,5 s, CLS < 0,1, INP < 200 ms) como criterio de aceptación medido en navegador.

## Diagnóstico

Stack verificado en `package.json` (develop): Astro `^7.4.4` (lock 7.4.12, salida `static`), React 19, Tailwind 4,
`three ^0.186.1`, `gsap ^3.15.0`, vitest 5 (`environment: 'node'`, `tests/**/*.test.ts`), TypeScript 5.9.
Dominio `cesarbugueno.dev` confirmado en `public/CNAME:1`, `src/data/site.ts:3` y `astro.config.mjs:9`.
La regla de las tres capas se cumple: el portafolio es una landing pública estática en Astro + islas (regla de
César para lo público de Hefesto: Astro, sin servidor).

1. **Portada actual.** `src/components/Landing.astro:1-176` arma toda la portada con `src/data/dossier.ts` y dos
   hojas (`src/styles/dossier.css`, `src/styles/dossier-green.css`, paleta verde `#5ee294`/`#07110e`). No usa
   tokens de Hefesto UI.
2. **Exclusión de entidades (bloqueante).** El contenido publicado nombra a la Municipalidad:
   `src/data/dossier.ts:140` («Ilustre Municipalidad de Graneros») y `:241` («Municipality of Graneros»); describe
   trabajo institucional en `:70`, `:74-84` (caso «recovery», «SECTOR PÚBLICO / INCIDENT RESPONSE») y en
   `src/content/cases/aislamiento-docker-rootless.md:16` («sistemas institucionales…»); `src/i18n/ui.ts:32-33`
   y `:68-69` (`subtitle`, sin uso en componentes) hablan de «arquitecturas institucionales». Además
   `src/data/dossier.ts` nombra «KraftDo» 6 veces (marca retirada: la empresa es Hefesto). Regla: solo se conserva
   la mención genérica «Sector público», sin detalles nuevos.
3. **Three.js huérfano.** `src/components/infrastructure/*` (escena de 4 octaedros verdes) no se importa desde
   ninguna página: `Landing.astro` no lo usa y `scripts/check-dossier.mjs:28` incluso prohíbe
   `InfrastructureBlueprint3D` en la portada. Su compuerta de capacidad sí sirve y se reutiliza:
   `src/components/infrastructure/capability.ts:13-28` (`canRender3D()`: sin reduced motion, sin ahorro de datos,
   >4 núcleos, >4 GB, ancho >640 px, WebGL2) y el ciclo de vida de `scene.ts` (pausa por
   `IntersectionObserver`/`visibilitychange`, `forceContextLoss` en `scene.ts:111-179`). **Pero** `capability.ts:1`
   importa `useReducedMotion.ts`, cuya línea 1 importa `react`: usarlo arrastraría React a la carga inicial. Por
   eso la compuerta se **replica** sin React en `src/lib/forja/capacidad.ts` (mismos criterios) y `capability.ts`
   no se importa.
4. **GSAP ya está bien cargado.** `src/lib/motion/registry.ts:11-25` (`loadGsap()`, import dinámico de gsap,
   ScrollTrigger y SplitText, nunca en el chunk crítico): se reutiliza tal cual. `useReducedMotion.ts` **no** se
   reutiliza (su línea 1 importa `react`, ver punto 3): la consulta de movimiento reducido se hace con
   `matchMedia('(prefers-reduced-motion: reduce)')` directo en `capacidad.ts`, `montar.ts` y `video-bucle.ts`.
5. **Guardas y CI acopladas al diseño viejo.** `scripts/check-dossier.mjs:7-29` afirma textos, clases y colores
   del dossier verde; sus líneas `:30-59` son la guarda de privacidad del repo público (rutas de usuario, IPs
   privadas, redes internas) y **se conservan byte a byte**. `scripts/check-motion.mjs:5-17` lee
   `Landing.astro` e `infrastructure/*`. `scripts/verify-dossier-browser.mjs:1-55` espera 5 proyectos, filtros y
   fondo `rgb(7, 17, 14)`. `.github/workflows/dossier-preview.yml:40-46` lo ejecuta; `quality.yml:26-40` corre
   la guarda, tests, typecheck y build, pero no `check:motion` ni ninguna medición del build.
6. **Enlace roto en producción.** `src/data/dossier.ts` enlaza `github.com/buguenocesar92/laravel-anonimizacion`;
   el repo hoy es `Hefesto-spa/laravel-anonimizacion` y es **privado** (verificado con `gh api`): el enlace da
   404. El caso nuevo de privacidad no enlaza repositorio.
7. **Contacto.** `src/data/site.ts:5-8`: `linkedin: null`, `cv: {en:null, es:null}` y no existe campo de correo.
   No se inventan: el bloque de contacto los muestra solo si dejan de ser `null`.
8. **Activos reales disponibles** (todos de Hefesto): capturas y video del hero de Next-IA en el repo hermano
   `~/Dev/personal/next-ia/astro-front` (`docs/capturas/landing-escritorio.png` 1440×900,
   `docs/capturas/landing-movil.png`, `public/video/hero-loop.webm` 562 KB, `public/video/hero-loop.mp4` 2,6 MB,
   `public/video/hero-poster.webp` 23 KB). No hay foto de César ni video propio de un caso: quedan como pendiente
   de César (ver «Fuera de alcance»).
9. **Tokens de Hefesto UI.** Fuente: `~/Dev/personal/hefesto-laravel-ui/resources/css/hefesto-ui.css`
   (contrato en su `DESIGN.md` §1-6). El paquete es Blade, así que en Astro se replica el patrón de Next-IA
   (`next-ia/astro-front/src/styles/global.css:16-50`): los `--hf-*` se declaran en la hoja del sitio con los
   mismos nombres. Componentes Blade cuyo contrato se porta a Astro (mismo nombre de clase, mismo CSS):
   `skip-link.blade.php` (`.hf-skip-link`), `brand-stripe.blade.php` (`.hf-brand-stripe`), `button.blade.php`
   (`.hf-btn`, variantes `primary` y `ghost`, tamaño `lg`) y `timeline.blade.php` (lista ordenada con `time`).

Contraste medido (WCAG, fórmula de luminancia relativa) de los pares que usa el diseño:

| Texto / UI | Fondo | Ratio |
|---|---|---|
| `#e2e8f4` (text, oscuro) | `#0b0f14` (bg) / `#111620` (surface) / `#223b59` (brand-dark) | 15,63 / 14,73 / 9,29 |
| `#7a8ba8` (muted, oscuro) | `#0b0f14` / `#111620` / `#181e2a` | 5,57 / 5,25 / 4,84 |
| `#feaf84` (accent del sitio) | `#0b0f14` / `#111620` / `#223b59` | 10,69 / 10,07 / 6,35 |
| `#0b0f14` (on-accent) | `#feaf84` / `#eab02c` | 10,69 / 9,83 |
| `#1a1d24` (text, claro) | `#f5f6f8` / `#ffffff` | 15,60 / 16,87 |
| `#5a6070` (muted, claro) | `#f5f6f8` / `#ffffff` / `#eceef2` | 5,81 / 6,28 / 5,41 |
| `#0f766e` (focus, claro) | `#f5f6f8` | 5,06 |
| `#ffffff` (on-accent, claro) | `#0f766e` / `#115e59` | 5,47 / 7,58 |
| `#5f719d` (field-border, oscuro, UI) | `#0b0f14` | 3,97 |

**Prohibido** `--hf-field-border` sobre `--hf-brand-dark` (2,36:1, UI), `--hf-muted` sobre `--hf-brand-dark` (3,31:1) y `--hf-brand-ember` como texto sobre claro (2,69:1).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una portada estática con una sola escena y una sola línea de
  tiempo; no hay tres variantes concretas ni un acoplamiento probado que justifiquen Strategy, Facade u Observer.
  La orquestación vive en una función (`montarForja`) y los datos en un módulo puro.

## Restricciones para el constructor (qué NO puede tocar ni inventar)

- **No tocar**: `src/lib/contenido/**`, `tests/contenido/**`, `tests/ci/**`, `tests/seo/**`,
  `.github/workflows/deploy.yml`, `public/CNAME`, `public/_headers`, `astro.config.mjs`, `src/pages/cases/**`,
  `src/pages/en/cases/**`, `src/components/CasePage.astro`, `src/components/CaseCard.astro`,
  `src/components/infrastructure/**` (no se importa: ver Diagnóstico 3), `src/lib/motion/**` (solo se importa `registry.ts`; **no**
  `useReducedMotion.ts`, que trae React),
  y las líneas 30-59 de `scripts/check-dossier.mjs` (guarda de privacidad: byte a byte).
- **Dependencias**: solo se agregan `@fontsource-variable/dm-sans@5.3.1` y `@fontsource/dm-mono@5.3.1`
  (`npm install --save-exact`). Versiones verificadas por el arquitecto el 2026-12-10 con `npm view`: las dos
  fuentes `5.3.1`, `@axe-core/playwright` `4.14.1`. Antes de instalar, repetir `npm view <pkg>@<ver> version`;
  si alguna no resolviera, detenerse y escribir `bloqueo.md` (no elegir otra versión). El `exports` de
  `@fontsource-variable/dm-sans@5.3.1` expone `./files/*.woff2` (verificado en el tarball), así que la importación
  `?url` de la Tarea 1 resuelve; aun así, tras instalar, correr `npm run build` antes de seguir: si falla con
  `ERR_PACKAGE_PATH_NOT_EXPORTED`, `bloqueo.md` (no improvisar otra ruta). Ninguna otra dependencia de runtime; nada de CDN, Google Fonts, analytics ni
  recursos de terceros en producción.
- **Contenido**: el texto sale **literal** de la Tarea 3. No inventar métricas, clientes, testimonios, cifras,
  premios, URLs, correos ni perfiles. Nada de Graneros, municipalidad, muni-kit, Codelco ni «institucional»; nada
  de «KraftDo». Un dato que falte queda oculto (no se rellena).
- **Colores**: ningún literal de color en componentes nuevos; solo `var(--hf-*)`. Los literales viven únicamente en
  `src/styles/hefesto-tokens.css` y en `src/lib/forja/reticula.ts` (paleta de la escena, documentada).
- **Proceso**: sin Docker, sin `git push`, sin PR, sin merge, sin `bash -x`, sin `pkill -f`, sin borrar ramas.
  Commit local por tarea con `git commit --only -- <rutas>`. No editar este plan ni `verificacion.txt` (solo
  `verificar.sh` anexa).
- **Movimiento**: el `<h1>` nunca empieza invisible ni con `opacity: 0` (es el LCP); solo se anima `transform`.
  Nada destella más de 3 veces por segundo.

## Tarea 1: Tokens de Hefesto UI, fuentes autoalojadas y componentes base portados

Archivos:
- crear `src/styles/hefesto-tokens.css`
- crear `src/components/hf/SkipLink.astro`, `src/components/hf/BrandStripe.astro`, `src/components/hf/Button.astro`,
  `src/components/hf/Timeline.astro`
- modificar `src/layouts/BaseLayout.astro` (importar la hoja; reemplazar el skip link de `:34-38` por `<SkipLink>`)
- modificar `package.json` y `package-lock.json` (dos fuentes, versión exacta)
- crear `tests/diseno/tokens.test.ts`

Contrato de `src/styles/hefesto-tokens.css` (valores exactos; los de tema salen de `hefesto-ui.css`, salvo los
cuatro marcados «portafolio», que el sitio redefine como hace Next-IA):

```css
@import "@fontsource-variable/dm-sans";
@import "@fontsource/dm-mono/400.css";
@import "@fontsource/dm-mono/500.css";

:root {
  --hf-brand-primary: #44566c; --hf-brand-dark: #223b59; --hf-brand-accent: #feaf84;
  --hf-brand-ember: #dd7f4b; --hf-brand-gold: #eab02c;
  --hf-logo-plate-fg: #0b0f14;
  --hf-radius-sm: 7px; --hf-radius: 10px; --hf-radius-lg: 14px;
  --hf-ease: cubic-bezier(0.22, 1, 0.36, 1); --hf-dur: 160ms; --hf-dur-slow: 600ms;
  --hf-font-sans: "DM Sans Variable", "DM Sans", system-ui, sans-serif;
  --hf-font-mono: "DM Mono", ui-monospace, monospace;
  --hf-topbar-h: 72px;
}
@media (prefers-reduced-motion: reduce) { :root { --hf-dur: 0ms; --hf-dur-slow: 0ms; } }

[data-hf-theme="dark"] {
  color-scheme: dark;
  --hf-bg: #0b0f14; --hf-surface: #111620; --hf-surface-2: #181e2a; --hf-surface-3: #1c2333; --hf-panel: #1c2333;
  --hf-text: #e2e8f4; --hf-muted: #7a8ba8; --hf-hint: #7c8daa;
  --hf-border: #2a3347; --hf-border-2: #3a4560; --hf-field-border: #5f719d; --hf-overlay-border: #5f719d;
  --hf-accent: #feaf84;        /* portafolio: brasa clara (Hefesto UI usa #f59e0b) */
  --hf-accent-strong: #eab02c; /* portafolio: oro */
  --hf-on-accent: #0b0f14;
  --hf-focus: #feaf84;         /* portafolio */
  --hf-shadow-md: 0 8px 24px rgba(0, 0, 0, 0.45);
}
[data-hf-theme="light"] {
  color-scheme: light;
  --hf-bg: #f5f6f8; --hf-surface: #ffffff; --hf-surface-2: #f5f6f8; --hf-surface-3: #eceef2; --hf-panel: #ffffff;
  --hf-text: #1a1d24; --hf-muted: #5a6070; --hf-hint: #656c79;
  --hf-border: #e0e3ea; --hf-border-2: #c8ccd6; --hf-field-border: #7b849c; --hf-overlay-border: #7b849c;
  --hf-accent: #0f766e; --hf-accent-strong: #115e59; --hf-on-accent: #ffffff; --hf-focus: #0f766e;
  --hf-shadow-md: 0 4px 16px rgba(16, 24, 40, 0.10);
}
```

Componentes (markup y CSS copiados del contrato Blade; CSS en `<style>` del propio componente Astro, que Astro
acota; el selector global se marca con `:global()` donde haga falta):
- `SkipLink.astro`: props `{ target?: string = '#main'; label: string }`. `<a href={target} class="hf-skip-link">`.
  `display: inline-flex; align-items: center; min-height: 44px; padding: 0 16px`. Oculto con `clip-path: inset(50%)`
  (nunca `display:none`); en `:focus` lleva exactamente `position: fixed; top: 8px; left: 8px; z-index: 100;
  clip-path: none` (queda encima de la cabecera sticky, `z-index: 10`), con
  `outline: 3px solid var(--hf-focus); outline-offset: 2px`. Es el primer hijo de `<body>`.
- `BrandStripe.astro`: props `{ height?: string = '5px' }`. Exactamente
  `<div class="hf-brand-stripe" role="presentation" aria-hidden="true"><i/><i/><i/></div>` con bordes
  superiores `--hf-brand-ember`, `--hf-brand-primary`, `--hf-brand-gold` (bordes, no degradado).
- `Button.astro`: props `{ href?: string; variant?: 'primary'|'ghost' = 'primary'; size?: 'md'|'lg' = 'lg';
  type?: 'button'|'submit' = 'button'; attrs?: Record<string,string> }`. Con `href` es `<a>`, si no `<button>`.
  Clases `hf-btn hf-btn--{variant}`. `primary`: fondo `--hf-accent`, texto `--hf-on-accent`, hover
  `--hf-accent-strong`. `ghost`: transparente, texto `--hf-text`, borde `--hf-field-border`; **dentro de las secciones con fondo
  `--hf-brand-dark`** (Hero, Contacto) el borde es `--hf-brand-accent` (field-border sobre brand-dark da 2,36:1,
  prohibido). `lg`:
  `min-height: 52px; padding: 0 24px; font-size: 17px`; `md`: `min-height: 44px; padding: 0 16px`. Foco:
  `.hf-btn:focus-visible { outline: 3px solid var(--hf-focus); outline-offset: 2px; }`. Transiciones con
  `var(--hf-dur) var(--hf-ease)`.
- `Timeline.astro`: props `{ items: { time: string; title: string; description: string }[] }`. `<ol class="hf-timeline">`
  con un `<li>` por ítem: `<span class="hf-timeline__time">` (fuente mono) + `<p><strong>{title}</strong>, {description}</p>`.
  Sin tono ni color de estado (no comunica estado).

`BaseLayout.astro`: importar `../styles/hefesto-tokens.css` después de `global.css` (nunca `portafolio.css`: sus
reglas globales cambiarían `CasePage`, fuera de alcance). Nueva prop `preloadFont?: boolean` (por defecto `false`);
**solo si** `preloadFont` es verdadero, precargar la fuente del h1 (mitiga CLS por cambio de fuente; las páginas de
caso no usan DM Sans y no deben descargarla) con
`import dmSans from '@fontsource-variable/dm-sans/files/dm-sans-latin-wght-normal.woff2?url';` y
`{preloadFont && <link rel="preload" as="font" type="font/woff2" href={dmSans} crossorigin />}` en `<head>` (nombre de archivo
verificado por el arquitecto en el tarball 5.3.1: `files/dm-sans-latin-wght-normal.woff2`); la etiqueta `<html>` conserva
`class="dark"` y suma `data-hf-theme="dark"`; reemplazar el `<a href="#main" …>Skip to content</a>` por
`<SkipLink label={lang === 'en' ? 'Skip to main content' : 'Saltar al contenido principal'} />`.

Test (escribirlo primero, completo) `tests/diseno/tokens.test.ts`:

```ts
import { readFileSync, existsSync } from 'node:fs';
import { describe, expect, it } from 'vitest';

const css = readFileSync('src/styles/hefesto-tokens.css', 'utf8');

function bloque(selector: string): Record<string, string> {
  const ini = css.indexOf(selector + ' {');
  expect(ini, `falta el bloque ${selector}`).toBeGreaterThanOrEqual(0);
  const fin = css.indexOf('}', ini);
  const cuerpo = css.slice(ini, fin).replace(/\/\*[\s\S]*?\*\//g, '');
  const out: Record<string, string> = {};
  for (const m of cuerpo.matchAll(/(--hf-[a-z0-9-]+)\s*:\s*([^;]+);/g)) out[m[1]] = m[2].trim().toLowerCase();
  return out;
}

function lum(hex: string): number {
  const [r, g, b] = [1, 3, 5].map((i) => parseInt(hex.slice(i, i + 2), 16) / 255)
    .map((c) => (c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4));
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}
function ratio(a: string, b: string): number {
  const [x, y] = [lum(a), lum(b)].sort((p, q) => q - p);
  return (x + 0.05) / (y + 0.05);
}

describe('tokens de Hefesto UI en el portafolio', () => {
  const raiz = bloque(':root');
  const oscuro = bloque('[data-hf-theme="dark"]');
  const claro = bloque('[data-hf-theme="light"]');

  it('declara los cinco invariantes de marca con los valores del paquete', () => {
    expect(raiz).toMatchObject({
      '--hf-brand-primary': '#44566c', '--hf-brand-dark': '#223b59', '--hf-brand-accent': '#feaf84',
      '--hf-brand-ember': '#dd7f4b', '--hf-brand-gold': '#eab02c',
    });
  });

  it('declara los mismos tokens de tema en claro y en oscuro', () => {
    const nombres = ['--hf-bg', '--hf-surface', '--hf-surface-2', '--hf-surface-3', '--hf-panel', '--hf-text',
      '--hf-muted', '--hf-hint', '--hf-border', '--hf-border-2', '--hf-field-border', '--hf-overlay-border',
      '--hf-accent', '--hf-accent-strong', '--hf-on-accent', '--hf-focus', '--hf-shadow-md'];
    for (const n of nombres) {
      expect(oscuro[n], `oscuro ${n}`).toBeTruthy();
      expect(claro[n], `claro ${n}`).toBeTruthy();
    }
  });

  it('cumple 4,5:1 en texto y 3:1 en UI con los pares que usa el diseño', () => {
    const texto: Array<[string, string]> = [
      [oscuro['--hf-text'], oscuro['--hf-bg']], [oscuro['--hf-text'], oscuro['--hf-surface']],
      [oscuro['--hf-text'], raiz['--hf-brand-dark']], [oscuro['--hf-muted'], oscuro['--hf-bg']],
      [oscuro['--hf-muted'], oscuro['--hf-surface']], [oscuro['--hf-muted'], oscuro['--hf-surface-2']],
      [oscuro['--hf-accent'], oscuro['--hf-bg']], [oscuro['--hf-accent'], oscuro['--hf-surface']],
      [raiz['--hf-brand-accent'], raiz['--hf-brand-dark']], [oscuro['--hf-on-accent'], oscuro['--hf-accent']],
      [oscuro['--hf-on-accent'], oscuro['--hf-accent-strong']], [claro['--hf-text'], claro['--hf-bg']],
      [claro['--hf-text'], claro['--hf-surface']], [claro['--hf-muted'], claro['--hf-bg']],
      [claro['--hf-muted'], claro['--hf-surface']], [claro['--hf-muted'], claro['--hf-surface-3']],
      [claro['--hf-on-accent'], claro['--hf-accent']], [claro['--hf-on-accent'], claro['--hf-accent-strong']],
    ];
    for (const [a, b] of texto) expect(ratio(a, b), `${a} sobre ${b}`).toBeGreaterThanOrEqual(4.5);
    const ui: Array<[string, string]> = [
      [oscuro['--hf-field-border'], oscuro['--hf-bg']], [oscuro['--hf-focus'], oscuro['--hf-bg']],
      [oscuro['--hf-focus'], raiz['--hf-brand-dark']], [claro['--hf-focus'], claro['--hf-bg']],
      [claro['--hf-field-border'], claro['--hf-surface']], [raiz['--hf-brand-accent'], raiz['--hf-brand-dark']],
    ];
    for (const [a, b] of ui) expect(ratio(a, b), `${a} sobre ${b}`).toBeGreaterThanOrEqual(3);
  });

  it('apaga la duración con prefers-reduced-motion', () => {
    expect(css).toMatch(/@media \(prefers-reduced-motion: reduce\)\s*\{\s*:root\s*\{\s*--hf-dur:\s*0ms;\s*--hf-dur-slow:\s*0ms;/);
  });

  it('autoaloja las fuentes: ninguna URL externa', () => {
    expect(css).toContain('@import "@fontsource-variable/dm-sans"');
    expect(css).toContain('@import "@fontsource/dm-mono/400.css"');
    expect(css).not.toMatch(/https?:\/\//);
    const pkg = JSON.parse(readFileSync('package.json', 'utf8'));
    expect(pkg.dependencies['@fontsource-variable/dm-sans']).toBe('5.3.1');
    expect(pkg.dependencies['@fontsource/dm-mono']).toBe('5.3.1');
  });

  it('porta los componentes de Hefesto UI con su clase y sin colores literales', () => {
    const comp = {
      SkipLink: 'hf-skip-link', BrandStripe: 'hf-brand-stripe', Button: 'hf-btn', Timeline: 'hf-timeline',
    } as const;
    for (const [nombre, clase] of Object.entries(comp)) {
      const ruta = `src/components/hf/${nombre}.astro`;
      expect(existsSync(ruta), ruta).toBe(true);
      const fuente = readFileSync(ruta, 'utf8');
      expect(fuente).toContain(clase);
      expect(fuente, `${ruta} lleva un color literal`).not.toMatch(/#[0-9a-f]{3,8}\b|rgba?\(/i);
    }
    const skip = readFileSync('src/components/hf/SkipLink.astro', 'utf8');
    expect(skip).toMatch(/clip-path:\s*inset\(50%\)/);
    expect(skip).not.toMatch(/display:\s*none/);
    expect(skip).toMatch(/min-height:\s*44px/);
    expect(skip).toMatch(/z-index:\s*100/);
    expect(readFileSync('src/components/hf/Button.astro', 'utf8')).toMatch(/outline:\s*3px solid var\(--hf-focus\)/);
  });

  it('el layout carga los tokens y el skip link portado', () => {
    const layout = readFileSync('src/layouts/BaseLayout.astro', 'utf8');
    expect(layout).toContain("../styles/hefesto-tokens.css");
    expect(layout).toContain('<SkipLink');
    expect(layout).toContain('data-hf-theme="dark"');
    expect(layout).not.toContain('>Skip to content<');
    expect(layout).toContain('dm-sans-latin-wght-normal.woff2?url');
    expect(layout).toMatch(/rel="preload" as="font"/);
    expect(layout).toContain('preloadFont &&');
    expect(layout).not.toContain('portafolio.css');
  });
});
```

Verificación: `npx vitest run tests/diseno/tokens.test.ts` → `Tests  7 passed (7)`; luego `npm test` (toda la suite)
y `npm run typecheck` en verde.

Criterios de aceptación: los 7 tests pasan; `npm run build` sigue en verde; el CSS generado en `dist/_astro/*.css`
no contiene `fonts.googleapis` ni `fonts.gstatic`.

## Tarea 2: Activos de medios (póster de la escena, capturas de Next-IA, video WebM + MP4)

Archivos:
- crear `scripts/generar-poster-forja.py` (contenido exacto abajo)
- crear `src/lib/forja/reticula.ts` (módulo puro, contrato abajo)
- crear en `public/media/`: `forja-1600.webp`, `forja-800.webp`, `nextia-escritorio-1440.webp`,
  `nextia-escritorio-720.webp`, `nextia-movil-390.webp`, `nextia-hero.webm`, `nextia-hero.mp4`,
  `nextia-hero-poster.webp`
- crear `tests/diseno/medios.test.ts`

Paso 0: `python3 -c "import PIL; print(PIL.__version__)"` y `ffmpeg -version | head -1` (el arquitecto midió Pillow
12.1.1 y ffmpeg 8.0.1 en esta máquina). Si falta alguno, `bloqueo.md`; prohibido `pip install` y `apt`.

Fuentes de los activos (repo hermano de la misma entidad; copiar, no enlazar):
- `../next-ia/astro-front/docs/capturas/landing-escritorio.png` → webp q82 a 1440 y 720 de ancho.
- `../next-ia/astro-front/docs/capturas/landing-movil.png` → webp q82 a 390 de ancho.
- `../next-ia/astro-front/public/video/hero-loop.webm` → `nextia-hero.webm` con
  `ffmpeg -i SRC -map_metadata -1 -c copy DST` (sin metadatos, sin recodificar).
- `../next-ia/astro-front/public/video/hero-loop.mp4` → `nextia-hero.mp4`, igual (`-map_metadata -1 -c copy`).
- `../next-ia/astro-front/public/video/hero-poster.webp` → `nextia-hero-poster.webp`, reabierto y guardado con
  Pillow (`quality=82`) para no arrastrar metadatos.
Antes del commit, `node scripts/check-dossier.mjs`: si su guarda de privacidad falla por un binario, escribir
`bloqueo.md` (no tocar la guarda). El arquitecto ya lo probó: con `-map_metadata -1 -c copy` salen
`nextia-hero.webm` 562 296 B y `nextia-hero.mp4` 2 608 383 B, y las diez expresiones de la lista `vetados` de `check-dossier.mjs`
leídas como UTF-8 sobre ambos (y sobre los originales) no coinciden: limpio.
`../next-ia/…` es la abreviatura de `/home/cesar/Dev/personal/next-ia/…` (verificado que existen). Esa ruta
absoluta se usa **solo en la shell**: nunca se escribe en un archivo versionado (la guarda de privacidad prohíbe
rutas de usuario). Conversión con Pillow:
`python3 -c "from PIL import Image; im=Image.open(SRC); im.thumbnail((W, 10000)); im.save(DST, 'WEBP', quality=82)"`.

`src/lib/forja/reticula.ts` (contrato exacto; la paleta de la escena es la única excepción a «sin literales»):

```ts
export const NX = 11, NY = 5, NZ = 6;
export const ROT_Y_GRADOS = -32, ROT_X_GRADOS = 22;
/** De caliente a frío: blanco brasa → brasa clara → brasa → óxido → acero claro → acero. */
export const RAMPA = ['#fff1e0', '#feaf84', '#dd7f4b', '#8a5a3c', '#5f719d', '#44566c'] as const;
export interface Nodo { i: number; j: number; k: number; x: number; y: number; z: number; r: number }
/** Nodos centrados en el origen, separación 1; r = sqrt(x² + (1,4·y)² + z²) dividido por el máximo de esa
 *  distancia entre todos los nodos (r ∈ [0,1], el nodo más lejano vale 1). Orden: i, luego j, luego k. */
export function nodos(): Nodo[];
/** Aristas entre vecinos (+1 en un solo eje): pares de índices dentro de nodos(). */
export function aristas(): Array<[number, number]>;
/** Color hex de la rampa para t en [0,1] (interpolación lineal por canal, t fuera de rango se acota). */
export function colorRampa(t: number): string;
/** Temperatura mostrada: t = clamp(r * 1.05 * enfriamiento + scroll * (1 - r * 1.05 * enfriamiento)). */
export function temperatura(r: number, enfriamiento: number, scroll: number): number;
```

`scripts/generar-poster-forja.py` (genera el fotograma final de la escena: póster sin JS y estado final de la
animación; las constantes deben coincidir con `reticula.ts`, el test lo vigila):

```python
"""Póster de la escena del hero: el lingote de nodos ya templado.

Uso: python3 scripts/generar-poster-forja.py public/media
Las constantes son las de src/lib/forja/reticula.ts (un test lo vigila)."""
import math
import sys

from PIL import Image, ImageDraw, ImageFilter

NX, NY, NZ = 11, 5, 6
ROT_Y_GRADOS, ROT_X_GRADOS = -32, 22
RAMPA = ['#fff1e0', '#feaf84', '#dd7f4b', '#8a5a3c', '#5f719d', '#44566c']
W, H = 1600, 1200


def rgb(h):
    h = h.lstrip('#')
    return tuple(int(h[i:i + 2], 16) for i in (0, 2, 4))


def rampa(t):
    t = min(max(t, 0.0), 1.0) * (len(RAMPA) - 1)
    i = int(t)
    if i >= len(RAMPA) - 1:
        return rgb(RAMPA[-1])
    a, b, f = rgb(RAMPA[i]), rgb(RAMPA[i + 1]), t - i
    return tuple(int(a[c] + (b[c] - a[c]) * f) for c in range(3))


ry, rx = math.radians(ROT_Y_GRADOS), math.radians(ROT_X_GRADOS)


def proyectar(x, y, z):
    x1 = x * math.cos(ry) + z * math.sin(ry)
    z1 = -x * math.sin(ry) + z * math.cos(ry)
    y1 = y * math.cos(rx) - z1 * math.sin(rx)
    z2 = y * math.sin(rx) + z1 * math.cos(rx)
    s = 118 * 16.0 / (16.0 - z2)  # cámara en z = +16 mirando a -z, como en escena.ts
    return W * 0.5 + x1 * s, H * 0.5 - y1 * s, z2  # el origen cae al centro, como con lookAt(0,0,0)


def distancia(x, y, z):
    return math.sqrt(x * x + (y * 1.4) ** 2 + z * z)


CENTROS = [(i - (NX - 1) / 2, j - (NY - 1) / 2, k - (NZ - 1) / 2) for i in range(NX) for j in range(NY) for k in range(NZ)]
rmax = max(distancia(*c) for c in CENTROS)
P = {}
for i in range(NX):
    for j in range(NY):
        for k in range(NZ):
            x, y, z = i - (NX - 1) / 2, j - (NY - 1) / 2, k - (NZ - 1) / 2
            u, v, zz = proyectar(x, y, z)
            P[(i, j, k)] = (u, v, zz, distancia(x, y, z) / rmax)

lineas = Image.new('RGBA', (W, H), (0, 0, 0, 0))
dl = ImageDraw.Draw(lineas)
for (i, j, k), (u, v, _, r) in P.items():
    for d in ((1, 0, 0), (0, 1, 0), (0, 0, 1)):
        n = (i + d[0], j + d[1], k + d[2])
        if n in P:
            u2, v2, _, r2 = P[n]
            dl.line([(u, v), (u2, v2)], fill=rampa((r + r2) / 2 * 1.05) + (int(150 - 90 * (r + r2) / 2),), width=2)

halo = Image.new('RGBA', (W, H), (0, 0, 0, 0))
dh = ImageDraw.Draw(halo)
puntos = Image.new('RGBA', (W, H), (0, 0, 0, 0))
dp = ImageDraw.Draw(puntos)
for (i, j, k), (u, v, zz, r) in sorted(P.items(), key=lambda kv: kv[1][2]):  # lejanos primero
    rad = 5.5 - 2.0 * r + zz * 0.08
    dp.ellipse([u - rad, v - rad, u + rad, v + rad], fill=rampa(r * 1.05) + (255,))
    if r < 0.55:
        g = 34 * (1 - r)
        dh.ellipse([u - g, v - g, u + g, v + g], fill=rgb('#dd7f4b') + (int(70 * (1 - r)),))
halo = halo.filter(ImageFilter.GaussianBlur(38))

salida = Image.new('RGBA', (W, H), (0, 0, 0, 0))
for capa in (halo, lineas, puntos):
    salida = Image.alpha_composite(salida, capa)
destino = sys.argv[1]  # directorio de salida, p. ej. public/media
fondo = Image.new('RGB', (W, H), rgb('#223b59'))  # --hf-brand-dark: póster opaco, el alfa triplica el peso
fondo.paste(salida, (0, 0), mask=salida.getchannel('A'))
fondo.save(f'{destino}/forja-1600.webp', 'WEBP', quality=82, method=6)
fondo.resize((800, 600), Image.LANCZOS).save(f'{destino}/forja-800.webp', 'WEBP', quality=82, method=6)
```

Generar: `python3 scripts/generar-poster-forja.py public/media` escribe `forja-1600.webp` (medido por el
arquitecto con este mismo código: 89 KB) y `forja-800.webp` (27 KB), opacos sobre `#223b59`.

Test `tests/diseno/medios.test.ts`:

```ts
import { readFileSync, statSync, existsSync } from 'node:fs';
import { describe, expect, it } from 'vitest';
import { NX, NY, NZ, ROT_X_GRADOS, ROT_Y_GRADOS, RAMPA, nodos, aristas, colorRampa, temperatura } from '../../src/lib/forja/reticula';

const KB = 1024;
const topes: Record<string, number> = {
  'forja-1600.webp': 120 * KB, 'forja-800.webp': 45 * KB,
  'nextia-escritorio-1440.webp': 220 * KB, 'nextia-escritorio-720.webp': 90 * KB, 'nextia-movil-390.webp': 90 * KB,
  'nextia-hero.webm': 600 * KB, 'nextia-hero.mp4': 2800 * KB, 'nextia-hero-poster.webp': 40 * KB,
};

/** Ancho y alto de un WebP (VP8, VP8L o VP8X). */
function tamWebp(ruta: string): [number, number] {
  const b = readFileSync(ruta);
  expect(b.toString('ascii', 0, 4)).toBe('RIFF');
  expect(b.toString('ascii', 8, 12)).toBe('WEBP');
  const tipo = b.toString('ascii', 12, 16);
  if (tipo === 'VP8X') return [1 + b.readUIntLE(24, 3), 1 + b.readUIntLE(27, 3)];
  if (tipo === 'VP8L') { const v = b.readUInt32LE(21); return [(v & 0x3fff) + 1, ((v >> 14) & 0x3fff) + 1]; }
  return [b.readUInt16LE(26) & 0x3fff, b.readUInt16LE(28) & 0x3fff];
}

describe('activos de medios', () => {
  it('existen y respetan su presupuesto de peso', () => {
    for (const [nombre, tope] of Object.entries(topes)) {
      const ruta = `public/media/${nombre}`;
      expect(existsSync(ruta), ruta).toBe(true);
      expect(statSync(ruta).size, `${ruta} pesa de más`).toBeLessThanOrEqual(tope);
    }
  });

  it('las imágenes tienen las dimensiones que declara el markup', () => {
    expect(tamWebp('public/media/forja-1600.webp')).toEqual([1600, 1200]);
    expect(tamWebp('public/media/forja-800.webp')).toEqual([800, 600]);
    expect(tamWebp('public/media/nextia-escritorio-1440.webp')).toEqual([1440, 900]);
    expect(tamWebp('public/media/nextia-escritorio-720.webp')).toEqual([720, 450]);
    expect(tamWebp('public/media/nextia-movil-390.webp')).toEqual([390, 844]);
  });

  it('el video MP4 y el WebM son contenedores válidos', () => {
    const webm = readFileSync('public/media/nextia-hero.webm');
    expect(webm.readUInt32BE(0)).toBe(0x1a45dfa3);
    const mp4 = readFileSync('public/media/nextia-hero.mp4');
    expect(mp4.toString('ascii', 4, 8)).toBe('ftyp');
  });
});

describe('retícula de la forja', () => {
  it('tiene 330 nodos y las aristas entre vecinos', () => {
    expect(nodos()).toHaveLength(NX * NY * NZ);
    expect(nodos()).toHaveLength(330);
    expect(aristas()).toHaveLength((NX - 1) * NY * NZ + NX * (NY - 1) * NZ + NX * NY * (NZ - 1));
  });

  it('el núcleo es el más caliente y r queda en [0,1]', () => {
    const n = nodos();
    const rs = n.map((p) => p.r);
    expect(Math.min(...rs)).toBeGreaterThanOrEqual(0);
    expect(Math.max(...rs)).toBeCloseTo(1, 5);
    const centro = n.reduce((a, b) => (a.r < b.r ? a : b));
    expect(Math.abs(centro.x) + Math.abs(centro.y) + Math.abs(centro.z)).toBeLessThan(1);
  });

  it('la rampa va de caliente a frío y se acota', () => {
    expect(colorRampa(0)).toBe(RAMPA[0]);
    expect(colorRampa(1)).toBe(RAMPA[RAMPA.length - 1]);
    expect(colorRampa(-3)).toBe(RAMPA[0]);
    expect(colorRampa(9)).toBe(RAMPA[RAMPA.length - 1]);
    expect(colorRampa(0.5)).toMatch(/^#[0-9a-f]{6}$/);
  });

  it('temperatura: recién forjado todo caliente; templado = póster; scroll enfría a acero', () => {
    expect(temperatura(0.8, 0, 0)).toBe(0);
    expect(temperatura(0.5, 1, 0)).toBeCloseTo(0.525, 5);
    expect(temperatura(0.5, 1, 1)).toBe(1);
    expect(temperatura(1, 1, 0)).toBe(1);
  });

  it('el generador del póster usa las mismas constantes que la escena', () => {
    const py = readFileSync('scripts/generar-poster-forja.py', 'utf8');
    expect(py).toContain(`NX, NY, NZ = ${NX}, ${NY}, ${NZ}`);
    expect(py).toContain(`ROT_Y_GRADOS, ROT_X_GRADOS = ${ROT_Y_GRADOS}, ${ROT_X_GRADOS}`);
    expect(py).toContain(`RAMPA = [${RAMPA.map((c) => `'${c}'`).join(', ')}]`);
    expect(py).toContain("rgb('#223b59')");
  });
});
```

Verificación: `npx vitest run tests/diseno/medios.test.ts` → `Tests  8 passed (8)`; `node scripts/check-dossier.mjs`
en verde **después de copiar los dos videos** (su guarda de privacidad lee también los binarios no listados en
`check-dossier.mjs:32`); si falla por un video, `bloqueo.md`.

Criterios de aceptación: los 8 tests pasan; ningún archivo versionado contiene rutas absolutas de usuario.

## Tarea 3: Contenido nuevo, portada estática sin JS y exclusión de entidades

Archivos:
- crear `src/data/portafolio.ts` (contenido literal abajo)
- reescribir `src/components/Landing.astro` (compone las secciones; sin JS más allá del `<script>` de la Tarea 4/5).
  Prop `lang: 'es' | 'en'`, `const t = portafolio[lang]` y la raíz exacta
  `<BaseLayout {lang} title={t.title} description={t.description} alternates={{ es: '/', en: '/en/' }} preloadFont>`,
  con `import '../styles/portafolio.css';` en el frontmatter de `Landing.astro` (único lugar que la importa) (igual que
  `Landing.astro:18` hoy, para que `SEO.astro:61-67` siga emitiendo `hreflang` y `x-default`)
- crear `src/components/portafolio/Cabecera.astro`, `Hero.astro`, `Casos.astro`, `Capacidades.astro`,
  `Ecosistema.astro`, `Trayectoria.astro`, `Contacto.astro`, `VideoBucle.astro`
- crear `src/styles/portafolio.css` (componentes en `@layer components`; solo `var(--hf-*)`). **Excepción sin
  capa**, al inicio del archivo, porque `BaseLayout.astro:33` pone utilidades Tailwind en `<body>` y
  `global.css:162-167` define un `body { background-image }` sin capa, que ganan a toda capa:
  `html[data-hf-theme] body { font-family: var(--hf-font-sans); color: var(--hf-text); background: var(--hf-bg); background-image: none; }`
  y `:where(a, summary, button):focus-visible { outline: 3px solid var(--hf-focus); outline-offset: 2px; }`
  (reemplaza el `outline-ring/50` verde de `global.css:124`). Cada sección de la tabla de abajo declara en su raíz
  `color: var(--hf-text); background: var(--hf-<fondo de la tabla>)`. También, sin capa:
  `[hidden] { display: none !important; }` (que un `display` de autor no anule `hidden` en el canvas y los botones) y
  `@media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } .hf-btn, .pf-menu { transition: none; } }`.
- borrar con `git rm src/data/dossier.ts src/styles/dossier.css src/styles/dossier-green.css src/content/cases/aislamiento-docker-rootless.md src/content/cases/portable-migrations-gate.md`
  (los dos últimos son borradores sin evidencia: el primero de procedencia institucional, el segundo dice
  «Draft: replace this text…» en su línea 12; el contenido real llega por la instantánea firmada del CMS) e incluir esas rutas en el
  `git commit --only`
- modificar `src/components/SEO.astro:49` (`jobTitle` → `'Software Engineer'`) y `:59` (`theme-color` →
  `#223b59`); nada más de ese archivo
- modificar `src/i18n/ui.ts:32-33` y `:68-69`: el valor de `subtitle` pasa a ser el `heroCopy` de cada idioma
- modificar `src/i18n/ui.ts:16-18` y `:52-54` (`title`, `description` por defecto): los valores `title` y
  `description` de `portafolio.ts` de cada idioma
- modificar `src/data/site.ts`: agregar `email: null` (con `// TODO(user): correo público; no inventar.`)
- reescribir `scripts/check-dossier.mjs:7-29` (guardas de contenido nuevas, abajo); el bloque desde
  `// Higiene de repo público` (líneas 30-59 de develop) queda **byte a byte**
- crear `tests/portafolio/exclusion.test.ts` y `tests/portafolio/portada.test.ts`

Paso 0 (antes de escribir): correr en seco la regex `VETADO` sobre **todo** `git ls-files` (sin binarios) y anotar
el resultado con `verificar.sh`. El arquitecto lo corrió sobre 0ac3c3d: solo coinciden
`src/content/cases/aislamiento-docker-rootless.md`, `src/data/dossier.ts`, `src/i18n/ui.ts` (los tres tratados en
esta tarea) y `.github/workflows/quality.yml` (nombra `KRAFTDO_SUPERADMIN_EMAIL` como patrón de la guarda de
secretos: se deja y va en `PROPIOS`). `README.md`, `CHANGELOG.md` y `docs/*` no coinciden. Si aparece una ruta intocable, `bloqueo.md`.

Estructura de la portada (orden y ids exactos; referencia visual: artboard `Main` y `Movil`):

| Sección | Elemento raíz | id | Tema | Fondo |
|---|---|---|---|---|
| Cabecera | `<header>` con `<BrandStripe/>` arriba | `top` | oscuro | `--hf-brand-dark` |
| Hero | `<section aria-labelledby="h-hero">` | `inicio` | oscuro | `--hf-brand-dark` |
| Casos | `<section aria-labelledby="h-casos">` | `casos` | `data-hf-theme="light"` | `--hf-bg` |
| Capacidades | `<section aria-labelledby="h-capacidades">` | `capacidades` | oscuro | `--hf-bg` |
| Ecosistema | `<section aria-labelledby="h-ecosistema">` | `ecosistema` | oscuro | `--hf-surface` |
| Trayectoria | `<section aria-labelledby="h-trayectoria">` | `trayectoria` | oscuro | `--hf-bg` |
| Contacto | `<footer aria-labelledby="h-contacto">` | `contacto` | oscuro | `--hf-brand-dark` |

- `<main id="main" tabindex="-1">` envuelve de Hero a Trayectoria; `scroll-margin-top: var(--hf-topbar-h)` en
  cada sección con id.
- Color de texto sobre `--hf-brand-dark` (Hero, Cabecera y Contacto): **solo** `--hf-text` o `--hf-brand-accent`.
- Cabecera: `position: sticky; top: 0; z-index: 10; min-height: var(--hf-topbar-h)`, y en `portafolio.css`
  `html { scroll-padding-top: var(--hf-topbar-h); }` y `body { font-family: var(--hf-font-sans); }` (el foco nunca
  queda tapado, WCAG 2.4.11). Firma «César Bugueño» + «ingeniero de software» (en `--hf-brand-accent`), `<nav aria-label>` con
  Casos, Capacidades, Ecosistema, Contacto, y el enlace de idioma (`hreflang`, `lang`). En ≤900 px la nav pasa a
  `<details class="pf-menu">` nativo (funciona sin JS), con `<summary aria-label="Abrir menú">` de 44×44 px.
- Hero: `<h1 id="h-hero">` con tres `<span class="forja-linea">` (una por línea, `display:block`). Tipografía:
  `font-weight: 800; font-size: clamp(44px, 9.6vw, 152px); line-height: .88; letter-spacing: -.05em`. Dentro del
  hero solo `--hf-text` y `--hf-brand-accent` como color de texto. Botones: `<Button href="#casos">` (primary,
  lg) y «Escribirme» como `<Button href="#contacto" variant="ghost">`. En `portafolio.css` (hoja global):
  `:is(#inicio, #contacto) .hf-btn--ghost { border-color: var(--hf-brand-accent); }`. Columna derecha: `<figure class="forja">` con
  `<img class="forja__poster" src="/media/forja-1600.webp" srcset="/media/forja-800.webp 800w, /media/forja-1600.webp 1600w"
  sizes="(max-width: 900px) 100vw, 50vw" width="1600" height="1200" alt="" decoding="async">` (sin `fetchpriority` ni `loading="lazy"`: en ≤640 px el
  póster puede ser el LCP)
  y un `<canvas class="forja__lienzo" aria-hidden="true" hidden>` encima, más el botón
  `<button type="button" class="forja__pausa" data-pausar={t.pausar} data-reanudar={t.reanudar} hidden>{t.pausar}</button>` y el pie
  «Un sistema se forja en caliente y se templa antes de producción.»
- Casos: dos casos destacados en grilla asimétrica 7/5 y 5/7 con franja izquierda 4 px `--hf-brand-ember`
  (decorativa) y tres casos compactos en grilla de 3 con franja superior `--hf-brand-primary` y `<details>`
  «Decisiones de ingeniería». Caso Next-IA: `<picture>` con `nextia-escritorio-720/1440.webp` (width 1440,
  height 900, `loading="lazy"`) y superpuesta `nextia-movil-390.webp` (width 390, height 844: `landing-movil.png` mide 390×844, medido,
  `loading="lazy"`). Caso contenido firmado: `<figure data-hf-theme="dark">` (dentro de la sección clara,
  así `--hf-text` vuelve a ser `#e2e8f4`) con `color: var(--hf-text); background: var(--hf-brand-dark)` y un `<ol>`
  de las cinco comprobaciones. Cada caso (destacado o compacto) es `<article class="pf-caso" data-caso={c.id}>`.
- Archivo de casos (debajo de los compactos, dentro de `#casos`): `<div id="cases" class="pf-archivo">` con un
  `<h3>` «Archivo» / «Archive» y una lista que recorre `await getCasesByLang(lang)` (de `../../lib/contenido`) y
  enlaza cada `c.href` con `c.title` y `c.category`. Es la salida del lector de instantánea firmada en la portada
  y además repara el enlace «volver» de `CasePage.astro:20`, que apunta a `#cases`. Si la lista viene vacía, el
  bloque no se emite.
- Capacidades: tres columnas Producto/Confianza/Operación con borde superior 2 px (`--hf-brand-ember`,
  `--hf-brand-gold`, `--hf-brand-primary`) y listas en `--hf-font-mono`.
- Enlaces externos (ecosistema, Next-IA, GitHub): sin `target="_blank"`. Todo enlace fuera de un párrafo es
  `display: block` o `inline-flex` con `min-height: 44px` (nav, CTA, filas del ecosistema, menú) o `24px` (resto).
- Ecosistema: discreto, no de venta. Columna izquierda: título, frase y `<VideoBucle>`; derecha: `<ul>` con tres
  filas (Hefesto, Next-IA, Next-IA Sitios), cada una con nombre y una línea; si `url` no es `null`, la fila es un
  `<a href={url}>` y muestra el dominio en mono; si es `null`, es texto sin enlace ni dominio.
- `VideoBucle.astro`: `<figure class="video-bucle"><video muted loop playsinline preload="none" width="1280"
  height="720" poster="/media/nextia-hero-poster.webp" data-video-bucle><source src="/media/nextia-hero.webm"
  type="video/webm"><source src="/media/nextia-hero.mp4" type="video/mp4"></video><figcaption><button type="button"
  data-video-pausa data-pausar={t.videoPausar} data-reproducir={t.videoReproducir} hidden>{t.videoReproducir}</button>
  {t.videoPie}</figcaption></figure>` (recibe `t` por prop). Sin `autoplay` en el HTML (por
  defecto estático); la Tarea 5 lo reproduce solo si se permite movimiento y está en pantalla.
- Trayectoria: `<Timeline items={t.trayectoria}/>`.
- Contacto: `<h2 id="h-contacto">` grande; `Button` primary `mailto:` **solo si** `SITE.email` no es `null`; si
  es `null`, el botón primario es «Código en GitHub» (`SITE.github`). LinkedIn solo si `SITE.linkedin` no es
  `null`. Pie con «César Bugueño, {año}» y «Código MIT. Textos e imágenes, derechos reservados.» /
  «Code under MIT. Text and images, all rights reserved.»

`src/data/portafolio.ts` (texto literal; tipado `Record<'es'|'en', Portafolio>`; exportar también el tipo):

```ts
export type Lang = 'es' | 'en';
export interface Caso { id: string; meta: string; titulo: string; resumen: string; stack?: string;
  enlace?: { url: string; texto: string }; decisiones?: readonly string[] }
export interface Portafolio {
  lang: string; title: string; description: string;
  nav: { casos: string; capacidades: string; ecosistema: string; contacto: string; idioma: string; idiomaHref: string; etiqueta: string; abrirMenu: string };
  firma: string; antetitulo: string; heroLineas: readonly [string, string, string]; heroCopy: string;
  heroCta: string; heroSecundario: string; pausar: string; reanudar: string; pieForja: string;
  casosTitulo: string; casosIntro: string; destacados: readonly [Caso, Caso]; compactos: readonly [Caso, Caso, Caso];
  decisionesEtiqueta: string; comprobacionesTitulo: string; comprobaciones: readonly string[];
  capacidadesTitulo: string; capacidades: readonly { titulo: string; bajada: string; items: readonly string[] }[];
  ecosistemaTitulo: string; ecosistemaIntro: string; videoPie: string; videoPausar: string; videoReproducir: string;
  ecosistema: readonly { nombre: string; linea: string; url: string | null; dominio: string | null }[];
  trayectoriaTitulo: string; trayectoria: readonly { time: string; title: string; description: string }[];
  contactoTitulo: string; contactoGithub: string; contactoLinkedin: string; derechos: string;
}
```

Valores `es`:
- lang `es-CL`; title `César Bugueño · Ingeniero de software: plataformas, seguridad y operación`;
  description `Portafolio de César Bugueño: desarrollo de plataformas, seguridad de aplicaciones e infraestructura reproducible, con casos y evidencia pública.`
- nav: Casos · Capacidades · Ecosistema · Contacto · idioma `English`, idiomaHref `/en/`, etiqueta `Principal`, abrirMenu `Abrir menú`.
- firma `ingeniero de software`; antetitulo `Ingeniero de software en Chile, desde 2018`.
- heroLineas `Construyo.` `Recupero.` `Protejo.`
- heroCopy `Del código al servidor. Desarrollo plataformas, recupero sistemas heredados y diseño controles de seguridad que se sostienen en producción.`
- heroCta `Ver casos`; heroSecundario `Escribirme`; pausar `Pausar escena`; reanudar `Reanudar escena`;
  pieForja `Un sistema se forja en caliente y se templa antes de producción.`
- casosTitulo `Casos, con lo que se puede comprobar.`; casosIntro `Cada caso dice qué problema había, qué decidí y qué evidencia es pública. Lo que no se puede mostrar se describe en general o no aparece.`
- destacados[0] id `nextia`, meta `2026 · producto propio · en producción`, titulo `Next-IA: operación para PyMEs sin depender de un solo lenguaje.`, resumen `Backoffice, automatización con aprobación humana, facturación y datos. Cada lenguaje entra donde rinde y la frontera entre capas se cruza por contratos.`, stack `Astro · React · Laravel · Filament · Rust · Go · Python · PostgreSQL`, sin `enlace` (dominio sin confirmar).
- destacados[1] id `firmado`, meta `2026 · este sitio · código público`, titulo `Un portafolio que se niega a publicar contenido alterado.`, resumen `El contenido llega al build como una instantánea firmada con Ed25519. Se verifica la firma, el hash de cada archivo y que no sobre ninguno. Si algo no cuadra, el build se detiene y no se publica nada.`, enlace `https://github.com/Hefesto-spa/portafolio` / `Ver el código`.
- comprobacionesTitulo `Lo que el build comprueba antes de escribir una sola página`; comprobaciones:
  `La firma Ed25519 del manifiesto coincide con la clave pública.` · `El SHA-256 de contenido.json es el declarado en el manifiesto.` · `No hay ningún archivo de más en el directorio.` · `La fecha de generación no es anterior al umbral: no se repone una versión vieja.` · `El Markdown sale saneado, sin HTML crudo.`
- compactos[0] id `scaffold`, meta `2026 · herramienta interna`, titulo `Hefesto Scaffold: sistemas Laravel que nacen con pruebas y seguridad.`, resumen `Un generador gobernado por manifiestos: paneles, permisos, CI y despliegue incluidos desde el primer commit.`, decisiones `Generación determinista desde un manifiesto.` · `Pruebas y documentación como requisito, no como extra.`
- compactos[1] id `infra`, meta `2026 · repositorio privado`, titulo `Infraestructura que se puede reconstruir desde cero.`, resumen `Servidores endurecidos con Ansible, acceso administrativo solo por VPN, secretos cifrados y contenedores sin privilegios.`, decisiones `Cambios declarativos e idempotentes.` · `Restauraciones verificadas, no supuestas.`
- compactos[2] id `privacidad`, meta `2026 · paquete Laravel`, titulo `Privacidad escrita en el código, no en un PDF.`, resumen `Tokenización de datos personales y gestión auditable de las solicitudes de sus titulares.`, decisiones `Auditoría sin guardar valores sensibles.` · `Comportamiento fall-closed con pruebas.`
- decisionesEtiqueta `Decisiones de ingeniería`.
- capacidadesTitulo `Un sistema es más que su interfaz.`; capacidades:
  Producto / `APIs, experiencia y datos.` / `Laravel · PHP`, `Filament · Livewire`, `Astro · React · TypeScript`, `Python para datos`;
  Confianza / `Identidad, privacidad y pruebas.` / `MFA · CSP · firmas Ed25519`, `Ley 21.719 en el diseño`, `Pest · PHPStan nivel 8`, `Accesibilidad WCAG 2.2 AA`;
  Operación / `Linux, contenedores y CI/CD.` / `Docker rootless · FrankenPHP`, `Ansible · WireGuard`, `SOPS + age`, `GitHub Actions · Cloudflare`.
- ecosistemaTitulo `Ecosistema: lo que construyo hoy.`; ecosistemaIntro `Hefesto es mi empresa. Next-IA y Next-IA Sitios son sus dos productos.`; videoPie `Fondo del hero de Next-IA, renderizado en local.`; videoPausar `Pausar video`; videoReproducir `Reproducir video`; ecosistema:
  `Hefesto` / `La tesis: arquitectura del motor, seguridad y gobernanza.` / `https://hefesto-studio.cl` / `hefesto-studio.cl`;
  `Next-IA` / `Agentes, automatización e integraciones para operar una PyME.` / `null` / `null`;
  `Next-IA Sitios` / `Sitios, landings y MVP SaaS publicados rápido.` / `null` / `null`.
  Evidencia (medida por el arquitecto el 2026-12-10): `hefesto-studio.cl` responde HTTP 200 y ya se enlaza desde
  `Landing.astro` en develop; `next-ia.cl` y `sitios.next-ia.cl` **no resuelven DNS** y ningún repo los declara
  como dominio propio (`next-ia/astro-front` no tiene `CNAME` ni `site`). Por eso van con `url: null`: la fila se
  muestra con nombre y línea, **sin enlace ni dominio**, hasta que César los confirme.
- trayectoriaTitulo `Del backend a la plataforma.`; trayectoria:
  `2026 – hoy` / `Hefesto` / `fundador. Herramientas y arquitectura reproducible.`;
  `2026 – hoy` / `Sector público` / `Software Engineering & DevSecOps.`;
  `2024 – 2026` / `Producto NFC/QR propio` / `hoy parte de Hefesto. Full stack.`;
  `2023 – 2024` / `Babel` / `backend. Servicios públicos e integraciones Laravel.`;
  `2020 – 2023` / `Europa Press` / `backend. Plataformas editoriales y AWS.`;
  `2018 – 2019` / `Gux` / `backend. Modernización de sistemas heredados.`
- contactoTitulo `¿Construimos algo que resista?`; contactoGithub `Código en GitHub`; contactoLinkedin `LinkedIn`; derechos `Código MIT. Textos e imágenes, derechos reservados.`

Valores `en` (misma estructura, mismos ids, URLs y dominios):
- lang `en-US`; title `César Bugueño · Software engineer: platforms, security and operations`; description `César Bugueño's portfolio: platform development, application security and reproducible infrastructure, with case studies and public evidence.`
- nav: Case studies · Capabilities · Ecosystem · Contact · idioma `Español`, idiomaHref `/`, etiqueta `Main`, abrirMenu `Open menu`.
- firma `software engineer`; antetitulo `Software engineer in Chile, since 2018`; heroLineas `Build.` `Recover.` `Secure.`
- heroCopy `From source code to production. I build platforms, recover legacy systems and design security controls that hold up in production.`
- heroCta `See case studies`; heroSecundario `Get in touch`; pausar `Pause scene`; reanudar `Resume scene`; pieForja `A system is forged hot and tempered before production.`
- casosTitulo `Case studies, with what can be checked.`; casosIntro `Each case states the problem, what I decided and which evidence is public. What cannot be shown is described in general terms or left out.`
- destacados[0] meta `2026 · own product · in production`, titulo `Next-IA: operations for small businesses without betting on one language.`, resumen `Back office, automation with human approval, invoicing and data. Each language goes where it performs best, and layers meet through contracts.`, sin `enlace`.
- destacados[1] meta `2026 · this site · public code`, titulo `A portfolio that refuses to publish tampered content.`, resumen `Content reaches the build as an Ed25519-signed snapshot. The signature, every file hash and the absence of extra files are verified. If anything is off, the build stops and nothing is published.`, enlace texto `Read the code`.
- comprobacionesTitulo `What the build checks before writing a single page`; comprobaciones: `The manifest's Ed25519 signature matches the public key.` · `The SHA-256 of contenido.json is the one declared in the manifest.` · `There is no extra file in the directory.` · `The generation date is not older than the threshold: no old version is replayed.` · `Markdown comes out sanitized, with no raw HTML.`
- compactos[0] meta `2026 · internal tool`, titulo `Hefesto Scaffold: Laravel systems born with tests and security.`, resumen `A manifest-driven generator: panels, permissions, CI and deployment from the first commit.`, decisiones `Deterministic generation from a manifest.` · `Tests and documentation as requirements, not extras.`
- compactos[1] meta `2026 · private repository`, titulo `Infrastructure that can be rebuilt from scratch.`, resumen `Servers hardened with Ansible, administrative access only through VPN, encrypted secrets and unprivileged containers.`, decisiones `Declarative, idempotent changes.` · `Restores verified, not assumed.`
- compactos[2] meta `2026 · Laravel package`, titulo `Privacy written in code, not in a PDF.`, resumen `Personal-data tokenization and auditable handling of data-subject requests.`, decisiones `Audit trails without storing sensitive values.` · `Fail-closed behaviour with tests.`
- decisionesEtiqueta `Engineering decisions`.
- capacidadesTitulo `A system is more than its interface.`; capacidades: Product / `APIs, experience and data.`; Trust / `Identity, privacy and tests.` (`Chile's Law 21.719 by design` en lugar de `Ley 21.719 en el diseño`, `Accessibility WCAG 2.2 AA`); Operations / `Linux, containers and CI/CD.`; el resto de ítems igual que en `es`.
- ecosistemaTitulo `Ecosystem: what I build today.`; ecosistemaIntro `Hefesto is my company. Next-IA and Next-IA Sitios are its two products.`; videoPie `Next-IA hero background, rendered locally.`; videoPausar `Pause video`; videoReproducir `Play video`; ecosistema líneas: `The thesis: engine architecture, security and governance.` · `Agents, automation and integrations to run a small business.` · `Websites, landing pages and SaaS MVPs, shipped fast.`
- trayectoriaTitulo `From back end to platform.`; trayectoria: `2026 – now` / `Hefesto` / `founder. Tools and reproducible architecture.`; `2026 – now` / `Public sector` / `Software Engineering & DevSecOps.`; `2024 – 2026` / `Own NFC/QR product` / `now part of Hefesto. Full stack.`; `2023 – 2024` / `Babel` / `back end. Public services and Laravel integrations.`; `2020 – 2023` / `Europa Press` / `back end. Editorial platforms and AWS.`; `2018 – 2019` / `Gux` / `back end. Legacy system modernization.`
- contactoTitulo `Shall we build something that lasts?`; contactoGithub `Code on GitHub`; contactoLinkedin `LinkedIn`; derechos `Code under MIT. Text and images, all rights reserved.`

Nuevo bloque `scripts/check-dossier.mjs:7-29` (reemplaza las aserciones viejas; las líneas 1-6 y 30-59 quedan
iguales):

```js
const page=read('src/components/Landing.astro');
const data=read('src/data/portafolio.ts');
const css=read('src/styles/portafolio.css');
const tokens=read('src/styles/hefesto-tokens.css');
assert.match(page, /import BaseLayout from '\.\.\/layouts\/BaseLayout\.astro'/);
for (const s of ['Cabecera','Hero','Casos','Capacidades','Ecosistema','Trayectoria','Contacto']) {
  assert.match(page, new RegExp(`import ${s} from '\\./portafolio/${s}\\.astro'`), `Landing no importa ${s}`);
  assert.match(page, new RegExp(`<${s}\\b`), `Landing no usa <${s}>`);
}
assert.match(page, /<main id="main" tabindex="-1"/);
assert.match(page, /alternates=\{\{\s*es:\s*'\/',\s*en:\s*'\/en\/'\s*\}\}/);
assert.match(page, /import '\.\.\/styles\/portafolio\.css'/);
assert.match(page, /\bpreloadFont\b/);
assert.match(css, /:is\(#inicio, #contacto\) \.hf-btn--ghost\s*\{\s*border-color:\s*var\(--hf-brand-accent\)/);
assert.match(data, /Construyo\./);
assert.match(data, /Build\./);
assert.match(data, /Next-IA Sitios/);
assert.match(css, /@layer components/);
assert.match(css, /prefers-reduced-motion/);
assert.match(tokens, /--hf-brand-dark:\s*#223b59/);
assert.doesNotMatch(css, /#[0-9a-f]{3,8}\b/i, 'portafolio.css usa solo tokens --hf-*');
assert.doesNotMatch(page, /--security=strict/);
```

Test `tests/portafolio/exclusion.test.ts`:

```ts
import { execFileSync } from 'node:child_process';
import { readFileSync } from 'node:fs';
import { describe, expect, it } from 'vitest';

const VETADO = /graneros|municipal|muni-kit|codelco|institucional|institutional|kraftdo/i;
const PROPIOS = new Set(['tests/portafolio/exclusion.test.ts', 'scripts/check-build.mjs', '.github/workflows/quality.yml']);
const BINARIO = /\.(ico|png|jpe?g|webp|avif|gif|woff2?|ttf|otf|webm|mp4|pdf)$/i;

describe('exclusión de entidades ajenas a Hefesto', () => {
  it('ningún archivo del repo público menciona a la Municipalidad, muni-kit, Codelco ni KraftDo', () => {
    const archivos = execFileSync('git', ['ls-files', '-z', '--cached', '--others', '--exclude-standard'], { encoding: 'utf8' })
      .split('\0').filter((f) => f && !BINARIO.test(f) && !PROPIOS.has(f))
      .filter((f) => !f.startsWith('.superpowers/') && !f.startsWith('node_modules/') && !f.startsWith('dist/'));
    const fugas = archivos.filter((f) => { try { return VETADO.test(readFileSync(f, 'utf8')); } catch { return false; } });
    expect(fugas).toEqual([]);
  });

  it('la única referencia al sector público es la genérica, sin detalle', () => {
    const datos = readFileSync('src/data/portafolio.ts', 'utf8');
    expect(datos).toContain("'Sector público'");
    expect(datos).toContain("'Public sector'");
    expect(datos).not.toMatch(/incident response|recuperar lo que otros/i);
  });

  it('el portafolio viejo ya no existe', () => {
    const vivos = execFileSync('git', ['ls-files', '--', 'src/data/dossier.ts', 'src/styles/dossier.css', 'src/styles/dossier-green.css', 'src/content/cases/aislamiento-docker-rootless.md', 'src/content/cases/portable-migrations-gate.md'], { encoding: 'utf8' });
    expect(vivos.trim()).toBe('');
  });
});
```

Test `tests/portafolio/portada.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { describe, expect, it } from 'vitest';
import { portafolio } from '../../src/data/portafolio';

const leer = (r: string) => readFileSync(r, 'utf8');

describe('contenido de la portada', () => {
  it('es y en tienen la misma forma', () => {
    const { es, en } = portafolio;
    expect(en.destacados.map((c) => c.id)).toEqual(es.destacados.map((c) => c.id));
    expect(en.compactos.map((c) => c.id)).toEqual(es.compactos.map((c) => c.id));
    expect(en.ecosistema.map((e) => e.url)).toEqual(es.ecosistema.map((e) => e.url));
    expect(en.trayectoria).toHaveLength(es.trayectoria.length);
    expect(es.heroLineas).toEqual(['Construyo.', 'Recupero.', 'Protejo.']);
    expect(en.heroLineas).toEqual(['Build.', 'Recover.', 'Secure.']);
  });

  it('el ecosistema nombra a Hefesto, Next-IA y Next-IA Sitios y solo enlaza dominios verificados', () => {
    expect(portafolio.es.ecosistema.map((e) => e.nombre)).toEqual(['Hefesto', 'Next-IA', 'Next-IA Sitios']);
    expect(portafolio.es.ecosistema.map((e) => e.url)).toEqual(['https://hefesto-studio.cl', null, null]);
    expect(leer('src/data/portafolio.ts')).not.toMatch(/https:\/\/(sitios\.)?next-ia\.cl/);
  });

  it('no enlaza el repositorio privado de anonimización', () => {
    expect(leer('src/data/portafolio.ts')).not.toContain('laravel-anonimizacion');
  });

  it('no inventa correo ni LinkedIn: se muestran solo si existen', () => {
    const site = leer('src/data/site.ts');
    expect(site).toMatch(/email:\s*null/);
    const contacto = leer('src/components/portafolio/Contacto.astro');
    expect(contacto).toMatch(/SITE\.email\s*&&|SITE\.email\s*\?/);
    expect(contacto).toMatch(/SITE\.linkedin\s*&&|SITE\.linkedin\s*\?/);
  });
});

describe('markup de la portada', () => {
  const hero = leer('src/components/portafolio/Hero.astro');
  const video = leer('src/components/portafolio/VideoBucle.astro');
  const casos = leer('src/components/portafolio/Casos.astro');

  it('el h1 es texto real con tres líneas y sin opacidad inicial', () => {
    expect(hero).toContain('id="h-hero"');
    expect(hero.match(/class="forja-linea"/g)?.length ?? 0).toBeGreaterThanOrEqual(1);
    const SIN_OPACIDAD = /opacity:\s*0(?![.\d])|visibility:\s*hidden/;
    expect(hero).not.toMatch(SIN_OPACIDAD);
    const css = leer('src/styles/portafolio.css');
    for (const sel of ['.forja-linea', '#h-hero', '.hero h1']) {
      for (const m of css.matchAll(new RegExp(sel.replace(/[.#]/g, '\\$&') + '[^{]*\\{([^}]*)\\}', 'g'))) {
        expect(m[1], `${sel} no puede empezar oculto`).not.toMatch(SIN_OPACIDAD);
      }
    }
  });

  it('el póster tiene dimensiones, srcset y no se posterga', () => {
    expect(hero).toContain('src="/media/forja-1600.webp"');
    expect(hero).toContain('/media/forja-800.webp 800w');
    expect(hero).toMatch(/width="1600"[\s\S]*height="1200"|height="1200"[\s\S]*width="1600"/);
    expect(hero).not.toContain('fetchpriority="low"');
    expect(hero).not.toMatch(/forja__poster[^>]*loading="lazy"/);
    expect(hero).toMatch(/<canvas[^>]*aria-hidden="true"[^>]*hidden/);
    expect(hero).toMatch(/<button[^>]*type="button"[^>]*class="forja__pausa"[^>]*hidden/);
    expect(hero).toContain('data-reanudar');
  });

  it('el video trae WebM y MP4, póster, dimensiones y no se reproduce solo', () => {
    expect(video).toContain('type="video/webm"');
    expect(video).toContain('type="video/mp4"');
    expect(video).toContain('poster="/media/nextia-hero-poster.webp"');
    expect(video).toContain('width="1280"');
    expect(video).toContain('height="720"');
    expect(video).toContain('preload="none"');
    expect(video).toMatch(/\bmuted\b/);
    expect(video).toMatch(/\bplaysinline\b/);
    expect(video).not.toMatch(/\bautoplay\b/);
    expect(video).toContain('data-video-pausa');
    expect(video).toContain('data-reproducir');
  });

  it('la portada sigue listando el contenido firmado y repara el ancla #cases', () => {
    expect(casos).toContain('getCasesByLang(lang)');
    expect(casos).toContain('id="cases"');
    expect(casos).toContain('c.href');
  });

  it('cada caso es un article y la figura oscura fija su tema', () => {
    expect(casos).toContain('class="pf-caso"');
    expect(casos).toMatch(/<figure[^>]*data-hf-theme="dark"/);
  });

  it('las capturas de casos se cargan diferidas y con tamaño', () => {
    expect(casos).toContain('nextia-escritorio-1440.webp');
    expect(casos).toContain('loading="lazy"');
    expect(casos).toMatch(/alt="[^"]{12,}"/);
  });

  it('el CSS gana a Tailwind y cada sección fija su color', () => {
    const css = leer('src/styles/portafolio.css');
    const sinCapa = css.split('@layer')[0];
    expect(sinCapa).toMatch(/html\[data-hf-theme\] body\s*\{[^}]*font-family:\s*var\(--hf-font-sans\)[^}]*background-image:\s*none/);
    expect(sinCapa).toMatch(/:where\(a, summary, button\):focus-visible\s*\{\s*outline:\s*3px solid var\(--hf-focus\)/);
    expect(css.match(/color:\s*var\(--hf-text\)/g)?.length ?? 0).toBeGreaterThanOrEqual(5);
  });

  it('hidden no se puede anular con display', () => {
    expect(leer('src/styles/portafolio.css').split('@layer')[0]).toMatch(/\[hidden\]\s*\{\s*display:\s*none\s*!important/);
  });

  it('el menú móvil funciona sin JavaScript', () => {
    const cab = leer('src/components/portafolio/Cabecera.astro');
    expect(cab).toMatch(/<details[^>]*class="pf-menu"/);
    expect(cab).toContain('<summary');
  });
});
```

Verificación: `npx vitest run tests/portafolio` → todos verdes (13 + 3 = 16 tests); `node scripts/check-dossier.mjs`
→ `Engineering dossier: content, privacy and progressive UX guards passed.`; `npm run typecheck`; `npm run build`.

Criterios de aceptación: portada completa sin JavaScript (se ve todo con JS desactivado), ES en `/` y EN en
`/en/`, ningún archivo publicable con las entidades vetadas, `git diff 0ac3c3d -- scripts/check-dossier.mjs`
solo toca el bloque de aserciones de contenido (antiguas líneas 7-29): desde `// Higiene de repo público` hasta el
final, el archivo es idéntico byte a byte.

## Tarea 4: Escena Three.js «forja» con carga diferida y respaldo estático

Archivos:
- crear `src/lib/forja/escena.ts` (Three.js; único archivo del sitio que importa `three`)
- crear `src/lib/forja/montar.ts` (orquestador; decide si hay escena)
- crear `src/lib/forja/capacidad.ts`: `export function puedeRender3D(): boolean` sin dependencias, con los mismos
  criterios que `capability.ts:13-28` (falso si `matchMedia('(prefers-reduced-motion: reduce)').matches`,
  `navigator.connection?.saveData`, `hardwareConcurrency <= 4` si existe, `deviceMemory <= 4` si existe,
  `innerWidth <= 640`, o `canvas.getContext('webgl2')` nulo; si hubo contexto, cerrarlo con
  `gl.getExtension('WEBGL_lose_context')?.loseContext()` como `capability.ts:23`; todo dentro de `try`, ante error
  devuelve `false`). Usa los globales sin `window.` (`matchMedia`, `navigator`, `innerWidth`, `document`)
- crear `tests/forja/capacidad.test.ts` (código abajo)
- modificar `src/components/Landing.astro`: un `<script>` con exactamente
  `import { montarForja } from '../lib/forja/montar'; const hero = document.getElementById('inicio'); if (hero) void montarForja(hero);`
  (la raíz es la sección `#inicio`: contiene el canvas, el póster, el botón y las `.forja-linea`; es el `trigger`
  del ScrollTrigger). En la Tarea 5 se suma `montarVideos(document);` al mismo script.
- crear `tests/forja/montar.test.ts`
- modificar `scripts/check-motion.mjs` (reemplazar `:5-17` por las guardas nuevas, abajo)

Contratos:

```ts
// src/lib/forja/escena.ts
export interface EstadoForja { progreso: number; calor: number; enfriamiento: number; scroll: number }
/** Crea la escena sobre el canvas. Devuelve el estado mutable que anima GSAP, y controles. */
export function crearEscena(canvas: HTMLCanvasElement, opciones?: { alPerderContexto?: () => void }): {
  estado: EstadoForja; pausar(): void; reanudar(): void; destruir(): void;
};

// src/lib/forja/montar.ts
export interface DependenciasForja {
  puedeRender3D: () => boolean;                       // por defecto: puedeRender3D de ./capacidad
  cargarEscena: () => Promise<typeof import('./escena')>; // por defecto: () => import('./escena')
  // La Tarea 5 agrega aquí: cargarLineaDeTiempo?: () => Promise<typeof import('./linea-tiempo')>;
  // (no declararlo en la Tarea 4: el módulo aún no existe y `tsc --noEmit` fallaría con TS2307)
}
/** Devuelve una función de limpieza. Nunca lanza: ante cualquier fallo deja el póster. */
export function montarForja(raiz: HTMLElement, deps?: Partial<DependenciasForja>): Promise<() => void>;
```

Reglas de `escena.ts`:
- `WebGLRenderer({ canvas, alpha: true, antialias: true, powerPreference: 'low-power' })`,
  `setPixelRatio(Math.min(devicePixelRatio || 1, 1.5))`, `outputColorSpace = SRGBColorSpace`.
- Nodos: un `InstancedMesh(new SphereGeometry(0.07, 10, 10), new MeshBasicMaterial(), 330)` con
  `setColorAt` (color de `colorRampa(temperatura(r, enfriamiento, scroll))`) e `instanceColor.needsUpdate = true`
  cuando cambian. Aristas: un solo `LineSegments` con `BufferGeometry` y colores por vértice
  (`vertexColors: true`, `transparent: true`, `opacity: 0.55`). Dos draw calls en total.
- Posición de cada nodo: `progreso` interpola desde una posición «mineral» determinista (semilla fija, PRNG
  mulberry32(7), dispersión ±6) hasta su lugar en la retícula. Rotación base `ROT_Y_GRADOS`/`ROT_X_GRADOS` + 
  `scroll * 20°` en Y + `0.02 rad/s` de giro lento cuando no está pausada.
- Cámara `PerspectiveCamera(35, aspecto, 0.1, 100)` en `(0, 0, 16)` mirando al origen; el encuadre final coincide
  con el póster (mismo ángulo).
- Ciclo de vida igual que `infrastructure/scene.ts:111-179`: render solo si visible (`IntersectionObserver`) y
  `!document.hidden`; `ResizeObserver` para el tamaño; `destruir()` libera geometrías, materiales, observadores,
  `renderer.dispose()` y `renderer.forceContextLoss()`. Listener `webglcontextlost` → `destruir()` y luego
  `opciones.alPerderContexto?.()`.

Reglas de `montar.ts` (en la Tarea 5 se suma la línea de tiempo; estas reglas y su test siguen valiendo).
Selectores exactos: canvas = `raiz.querySelector('canvas.forja__lienzo')`, botón =
`raiz.querySelector('button.forja__pausa')`, póster = `raiz.querySelector('.forja__poster')`.
1. Si `raiz.querySelector('canvas.forja__lienzo')` no existe → devuelve limpieza vacía.
2. Si `!puedeRender3D()` → no importa nada, no muestra el canvas ni el botón; devuelve limpieza vacía. (Cubre:
   reduced motion, ≤640 px, ahorro de datos, ≤4 núcleos, ≤4 GB, sin WebGL2.)
3. Espera a `requestIdleCallback` (o `setTimeout(…, 200)` si no existe) y a que el hero esté en pantalla
   (`IntersectionObserver`), y solo entonces llama `cargarEscena()`.
4. Si la importación o `crearEscena` fallan → deja el póster, no muestra nada nuevo, no lanza.
   La promesa de `montarForja` se resuelve cuando la decisión es final (escena montada o respaldo), nunca antes.
5. Con escena viva: `canvas.hidden = false` con un fundido de 300 ms del **canvas** (nunca del h1), con este
   mecanismo exacto: `canvas.style.transition = 'opacity 300ms'`, `canvas.style.opacity = '0'`, en el siguiente
   `requestAnimationFrame` (o `setTimeout(…, 16)` si no existe) `canvas.style.opacity = '1'`, y
   `setTimeout(() => { if (poster) poster.style.visibility = 'hidden'; }, 300)`. Prohibidos `Element.animate` y
   `transitionend` en `montar.ts`. Al terminar el fundido, el póster pasa a `visibility: hidden` (el canvas es transparente y no deben verse dos lingotes);
   `botonPausa.hidden = false`. Si la escena se destruye (pausa por reduced motion, contexto perdido, limpieza),
   el póster vuelve a `visibility: visible` y el canvas a `hidden`.
   El póster se busca con `raiz.querySelector('.forja__poster')`; si no existe, todo lo demás funciona igual.
   `montar.ts` pasa a `crearEscena` un `alPerderContexto` que hace exactamente esa restauración y oculta el botón. El botón alterna
   `pausar()`/`reanudar()` y su texto entre `data-pausar` y `data-reanudar` (sin `aria-pressed`).
6. Escucha `matchMedia('(prefers-reduced-motion: reduce)')`: si cambia a `reduce`, destruye la escena y vuelve al
   póster. La función de limpieza devuelta y este cambio a `reduce` llaman **también** a la limpieza que devolvió
   `animarForja` (Tarea 5), si existe, antes de `destruir()`.

`scripts/check-motion.mjs` líneas 5-17 nuevas:

```js
const landing = read('src/components/Landing.astro');
const montar = read('src/lib/forja/montar.ts');
const escena = read('src/lib/forja/escena.ts');
const motion = read('src/lib/motion/registry.ts');
assert.match(montar, /import\('\.\/escena'\)/);
assert.doesNotMatch(montar, /from 'three'/);
assert.doesNotMatch(landing, /from 'three'|from "three"/);
assert.match(escena, /forceContextLoss/);
assert.match(escena, /visibilitychange/);
assert.match(escena, /IntersectionObserver/);
assert.match(escena, /webglcontextlost/);
assert.match(motion, /import\('gsap'\)/);
assert.match(landing, /getElementById\('inicio'\)/);
assert.doesNotMatch(montar, /useReducedMotion|infrastructure\/capability/);
assert.doesNotMatch(landing, /--security=strict/);
```

Test `tests/forja/montar.test.ts` (entorno node: se simulan los objetos del navegador que usa `montar.ts`):

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { montarForja } from '../../src/lib/forja/montar';

type Fake = { hidden: boolean; textContent: string; dataset: Record<string, string>; listeners: Record<string, () => void>;
  addEventListener: (t: string, f: () => void) => void; removeEventListener: () => void; style: Record<string, string> };
const el = (data: Record<string, string> = {}): Fake => {
  const f: Fake = { hidden: true, textContent: '', dataset: data, listeners: {}, style: {},
    addEventListener: (t, fn) => { f.listeners[t] = fn; }, removeEventListener: () => {} };
  return f;
};

let canvas: Fake, boton: Fake, raiz: HTMLElement;
beforeEach(() => {
  canvas = el(); boton = el({ pausar: 'Pausar escena', reanudar: 'Reanudar escena' }); boton.textContent = 'Pausar escena';
  raiz = { querySelector: (s: string) => (s.includes('canvas') ? canvas : s.includes('forja__pausa') ? boton : null) } as unknown as HTMLElement;
  vi.stubGlobal('requestIdleCallback', (fn: () => void) => { fn(); return 1; });
  vi.stubGlobal('IntersectionObserver', class { constructor(private cb: (e: { isIntersecting: boolean }[]) => void) {}
    observe() { this.cb([{ isIntersecting: true }]); } disconnect() {} unobserve() {} });
  vi.stubGlobal('matchMedia', () => ({ matches: false, addEventListener() {}, removeEventListener() {} }));
  vi.stubGlobal('window', globalThis);
});
afterEach(() => vi.unstubAllGlobals());

describe('montarForja', () => {
  it('sin capacidad no descarga Three.js ni muestra nada', async () => {
    const cargarEscena = vi.fn();
    await montarForja(raiz, { puedeRender3D: () => false, cargarEscena });
    expect(cargarEscena).not.toHaveBeenCalled();
    expect(canvas.hidden).toBe(true);
    expect(boton.hidden).toBe(true);
  });

  it('con capacidad carga la escena, muestra el canvas y el botón de pausa', async () => {
    const escena = { estado: { progreso: 0, calor: 0, enfriamiento: 0, scroll: 0 }, pausar: vi.fn(), reanudar: vi.fn(), destruir: vi.fn() };
    const limpiar = await montarForja(raiz, { puedeRender3D: () => true, cargarEscena: async () => ({ crearEscena: () => escena }) as never });
    expect(canvas.hidden).toBe(false);
    expect(boton.hidden).toBe(false);
    boton.listeners.click();
    expect(escena.pausar).toHaveBeenCalledOnce();
    expect(boton.textContent).toBe('Reanudar escena');
    boton.listeners.click();
    expect(escena.reanudar).toHaveBeenCalledOnce();
    expect(boton.textContent).toBe('Pausar escena');
    limpiar();
    expect(escena.destruir).toHaveBeenCalledOnce();
  });

  it('si se pierde el contexto WebGL vuelve el póster y se oculta el botón', async () => {
    let perder: (() => void) | undefined;
    const escena = { estado: { progreso: 0, calor: 0, enfriamiento: 0, scroll: 0 }, pausar: vi.fn(), reanudar: vi.fn(), destruir: vi.fn() };
    await montarForja(raiz, { puedeRender3D: () => true, cargarEscena: async () => ({ crearEscena: (_c: unknown, o?: { alPerderContexto?: () => void }) => { perder = o?.alPerderContexto; return escena; } }) as never });
    expect(canvas.hidden).toBe(false);
    expect(perder).toBeTypeOf('function');
    perder!();
    expect(canvas.hidden).toBe(true);
    expect(boton.hidden).toBe(true);
  });

  it('si la importación falla deja el póster y no lanza', async () => {
    await expect(montarForja(raiz, { puedeRender3D: () => true, cargarEscena: () => Promise.reject(new Error('chunk')) })).resolves.toBeTypeOf('function');
    expect(canvas.hidden).toBe(true);
    expect(boton.hidden).toBe(true);
  });

  it('sin canvas en el DOM no hace nada', async () => {
    const vacia = { querySelector: () => null } as unknown as HTMLElement;
    const cargarEscena = vi.fn();
    await montarForja(vacia, { puedeRender3D: () => true, cargarEscena });
    expect(cargarEscena).not.toHaveBeenCalled();
  });
});
```

Test `tests/forja/capacidad.test.ts`:

```ts
import { afterEach, describe, expect, it, vi } from 'vitest';
import { puedeRender3D } from '../../src/lib/forja/capacidad';

type Entorno = { reduce?: boolean; saveData?: boolean; hilos?: number; memoria?: number; ancho?: number; webgl2?: boolean; lanza?: boolean };
function entorno(o: Entorno = {}) {
  const loseContext = vi.fn();
  vi.stubGlobal('matchMedia', (q: string) => ({ matches: q.includes('reduce') ? Boolean(o.reduce) : false }));
  vi.stubGlobal('navigator', { hardwareConcurrency: o.hilos ?? 8, deviceMemory: o.memoria ?? 8, connection: { saveData: Boolean(o.saveData) } });
  vi.stubGlobal('innerWidth', o.ancho ?? 1440);
  vi.stubGlobal('document', { createElement: () => ({ getContext: () => {
    if (o.lanza) throw new Error('gl');
    return o.webgl2 === false ? null : { getExtension: () => ({ loseContext }) };
  } }) });
  return { loseContext };
}
afterEach(() => vi.unstubAllGlobals());

describe('puedeRender3D', () => {
  it('acepta un equipo capaz y cierra el contexto de prueba', () => {
    const { loseContext } = entorno();
    expect(puedeRender3D()).toBe(true);
    expect(loseContext).toHaveBeenCalledOnce();
  });
  it.each<[string, Entorno]>([
    ['movimiento reducido', { reduce: true }], ['ahorro de datos', { saveData: true }], ['4 hilos', { hilos: 4 }],
    ['4 GB', { memoria: 4 }], ['640 px', { ancho: 640 }], ['sin WebGL2', { webgl2: false }], ['getContext lanza', { lanza: true }],
  ])('rechaza: %s', (_n, o) => {
    entorno(o);
    expect(puedeRender3D()).toBe(false);
  });
});
```

Verificación: `npx vitest run tests/forja/capacidad.test.ts` → `Tests  8 passed (8)`;
`npx vitest run tests/forja/montar.test.ts` → `Tests  5 passed (5)`; `npm run check:motion` →
`Motion guards: OK (pruebas estáticas, no Lighthouse).`; `npm run typecheck`; `npm run build`.

Criterios de aceptación: `three` solo aparece importado en `src/lib/forja/escena.ts`
(`grep -rln "from 'three'" src/lib src/components/portafolio src/components/Landing.astro` devuelve solo
`src/lib/forja/escena.ts`); con JS desactivado o reduced motion el hero muestra el póster y ningún botón.

## Tarea 5: Línea de tiempo GSAP (forja → temple → producción) y video del ecosistema

Archivos:
- crear `src/lib/forja/linea-tiempo.ts`
- crear `src/lib/medios/video-bucle.ts`
- modificar `src/lib/forja/montar.ts` (tras crear la escena, carga la línea de tiempo por la dependencia opcional)
- modificar `src/components/Landing.astro` (el mismo `<script>` monta también `montarVideos(document)`)
- crear `tests/forja/linea-tiempo.test.ts` y `tests/medios/video-bucle.test.ts`

Contratos:

```ts
// src/lib/forja/linea-tiempo.ts
export const PULSOS = [0.2, 0.55, 0.9] as const; // segundos; ≤3 cambios de brillo por segundo
export const DURACION_TOTAL = 2.4;
/** Plan declarativo de la animación (testeable sin GSAP). */
export function planForja(conLineas: boolean): Array<{ objetivo: 'estado' | 'lineas'; prop: string; desde?: number; hasta: number; inicio: number; duracion: number; ease: string }>;
/** Monta el plan con GSAP (loadGsap de lib/motion/registry) y el ScrollTrigger con scrub sobre el hero. */
export function animarForja(hero: HTMLElement, estado: import('./escena').EstadoForja): Promise<() => void>;

// src/lib/medios/video-bucle.ts
export function montarVideos(raiz: ParentNode, opciones?: { movimientoReducido?: () => boolean }): () => void;
```

`planForja(conLineas)` devuelve exactamente (las entradas `lineas` solo si `conLineas`):
- `estado.progreso` 0→1, inicio 0.2, duración 1.2, ease `power3.out`;
- `estado.calor` 0→1, inicio en cada `PULSOS[i]`, duración 0.12, ease `power1.inOut` (con `yoyo` en GSAP);
- `lineas.yPercent` desde -12 hasta 0, inicio `PULSOS[i]` para la línea `i`, duración 0.5, ease `power4.out`;
- `estado.enfriamiento` 0→1, inicio 1.4, duración 1.0, ease `power2.inOut`.
`animarForja` llama `planForja(performance.now() < 1200)`: si GSAP llega tarde, el título ya pintado no se mueve
(un salto tardío del LCP sería peor que no animarlo) y solo se anima `estado`. Nada anima `opacity` de
`.forja-linea` ni del `<h1>`. El ScrollTrigger: `trigger: hero`, `start: 'top top'`,
`end: 'bottom top'`, `scrub: true`, `onUpdate: (st) => { estado.scroll = st.progress }`. Limpieza con
`gsap.context(...).revert()`.

Integración en `montar.ts`: después de crear la escena, `cargarLineaDeTiempo()` y `await animarForja(raiz, escena.estado)`;
`montarForja` resuelve después de ese `await` (o del respaldo templado).
El valor por defecto de `cargarLineaDeTiempo` es `() => import('./linea-tiempo')` **solo si**
`typeof document !== 'undefined'`; si no, la carga se omite y se fija el estado templado. Si la carga o la
animación fallan, se fija el estado final templado (`progreso = 1`, `enfriamiento = 1`, `calor = 0`) y la escena
queda quieta: nunca lanza. Los 5 tests de la Tarea 4 no se modifican; se **agregan** tres al final de
`tests/forja/montar.test.ts` (dentro del mismo `describe`):

```ts
  it('anima la escena con la línea de tiempo cuando carga', async () => {
    const escena = { estado: { progreso: 0, calor: 0, enfriamiento: 0, scroll: 0 }, pausar: vi.fn(), reanudar: vi.fn(), destruir: vi.fn() };
    const animarForja = vi.fn(async () => () => {});
    await montarForja(raiz, { puedeRender3D: () => true, cargarEscena: async () => ({ crearEscena: () => escena }) as never,
      cargarLineaDeTiempo: async () => ({ animarForja }) as never });
    expect(animarForja).toHaveBeenCalledWith(raiz, escena.estado);
  });

  it('al limpiar revierte la línea de tiempo y destruye la escena', async () => {
    const escena = { estado: { progreso: 0, calor: 0, enfriamiento: 0, scroll: 0 }, pausar: vi.fn(), reanudar: vi.fn(), destruir: vi.fn() };
    const revertir = vi.fn();
    const limpiar = await montarForja(raiz, { puedeRender3D: () => true, cargarEscena: async () => ({ crearEscena: () => escena }) as never,
      cargarLineaDeTiempo: async () => ({ animarForja: async () => revertir }) as never });
    limpiar();
    expect(revertir).toHaveBeenCalledOnce();
    expect(escena.destruir).toHaveBeenCalledOnce();
  });

  it('si la línea de tiempo no carga, la escena queda templada y no lanza', async () => {
    const escena = { estado: { progreso: 0, calor: 0.4, enfriamiento: 0, scroll: 0 }, pausar: vi.fn(), reanudar: vi.fn(), destruir: vi.fn() };
    await expect(montarForja(raiz, { puedeRender3D: () => true, cargarEscena: async () => ({ crearEscena: () => escena }) as never,
      cargarLineaDeTiempo: () => Promise.reject(new Error('gsap')) })).resolves.toBeTypeOf('function');
    expect(escena.estado).toMatchObject({ progreso: 1, enfriamiento: 1, calor: 0 });
  });
```

`montarVideos`: para cada `video[data-video-bucle]`: si `movimientoReducido()` (por defecto
`matchMedia('(prefers-reduced-motion: reduce)').matches`, sin importar `useReducedMotion.ts`) → no reproduce, deja el póster y muestra el botón
con «Reproducir video»; su clic es una acción explícita: llama `play()`, el texto pasa a «Pausar video» (y vuelve
a «Reproducir video» con otro clic) y **no** se conecta el `IntersectionObserver`. Si no, un `IntersectionObserver` (`threshold: 0.25`) llama `play()` al entrar y `pause()`
al salir; el botón se obtiene con `video.closest('figure')?.querySelector<HTMLButtonElement>('[data-video-pausa]')`
(texto en `data-pausar`/`data-reproducir`) queda visible y su pausa es
persistente (si la persona pausó, al volver a la vista no se reanuda solo). `play()` rechazado → botón en
«Reproducir video», sin error en consola.

Test `tests/forja/linea-tiempo.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { readFileSync } from 'node:fs';
import { DURACION_TOTAL, PULSOS, planForja } from '../../src/lib/forja/linea-tiempo';

describe('línea de tiempo de la forja', () => {
  const plan = planForja(true);
  it('dura 2,4 s y nada termina después', () => {
    expect(DURACION_TOTAL).toBe(2.4);
    for (const p of plan) expect(p.inicio + p.duracion).toBeLessThanOrEqual(DURACION_TOTAL + 1e-9);
  });
  it('no destella: a lo sumo 3 pulsos de calor, separados por al menos 0,34 s', () => {
    const calor = plan.filter((p) => p.prop === 'calor');
    expect(calor.length).toBeLessThanOrEqual(3);
    const inicios = calor.map((p) => p.inicio).sort();
    for (let i = 1; i < inicios.length; i++) expect(inicios[i] - inicios[i - 1]).toBeGreaterThanOrEqual(0.34);
    expect([...PULSOS]).toEqual([0.2, 0.55, 0.9]);
  });
  it('el título solo se desplaza: nunca opacidad', () => {
    const lineas = plan.filter((p) => p.objetivo === 'lineas');
    expect(lineas).toHaveLength(3);
    expect(lineas.every((p) => p.prop === 'yPercent' && p.desde === -12 && p.hasta === 0)).toBe(true);
    expect(plan.some((p) => p.prop === 'opacity' || p.prop === 'autoAlpha')).toBe(false);
  });
  it('termina templado: enfriamiento llega a 1 y progreso a 1', () => {
    expect(plan.find((p) => p.prop === 'enfriamiento')?.hasta).toBe(1);
    expect(plan.find((p) => p.prop === 'progreso')?.hasta).toBe(1);
  });
  it('si GSAP llega tarde no mueve el título', () => {
    expect(planForja(false).filter((p) => p.objetivo === 'lineas')).toHaveLength(0);
    expect(planForja(false).some((p) => p.prop === 'enfriamiento')).toBe(true);
  });
  it('el archivo no menciona opacity', () => {
    expect(readFileSync('src/lib/forja/linea-tiempo.ts', 'utf8')).not.toMatch(/opacity|autoAlpha/);
  });
});
```

Test `tests/medios/video-bucle.test.ts`:

```ts
import { afterEach, describe, expect, it, vi } from 'vitest';
import { montarVideos } from '../../src/lib/medios/video-bucle';

function escenario() {
  let cb: (e: { isIntersecting: boolean; target: unknown }[]) => void = () => {};
  vi.stubGlobal('IntersectionObserver', class { constructor(f: typeof cb) { cb = f; } observe() {} disconnect() {} unobserve() {} });
  const listeners: Record<string, () => void> = {};
  const boton = { hidden: true, textContent: '', dataset: { pausar: 'Pausar video', reproducir: 'Reproducir video' },
    addEventListener: (t: string, f: () => void) => { listeners[t] = f; }, removeEventListener: () => {} };
  const video = { paused: true, play: vi.fn(async function (this: { paused: boolean }) { this.paused = false; }),
    pause: vi.fn(function (this: { paused: boolean }) { this.paused = true; }),
    closest: () => ({ querySelector: () => boton }) };
  const raiz = { querySelectorAll: () => [video] } as unknown as ParentNode;
  return { raiz, video, boton, entrar: (v: boolean) => cb([{ isIntersecting: v, target: video }]), clic: () => listeners.click() };
}
afterEach(() => vi.unstubAllGlobals());

describe('video en bucle', () => {
  it('con movimiento reducido no se reproduce y ofrece reproducir', () => {
    const e = escenario();
    montarVideos(e.raiz, { movimientoReducido: () => true });
    e.entrar(true);
    expect(e.video.play).not.toHaveBeenCalled();
    expect(e.boton.hidden).toBe(false);
    expect(e.boton.textContent).toBe('Reproducir video');
  });
  it('se reproduce en pantalla, se pausa fuera y respeta la pausa de la persona', async () => {
    const e = escenario();
    montarVideos(e.raiz, { movimientoReducido: () => false });
    e.entrar(true);
    expect(e.video.play).toHaveBeenCalledTimes(1);
    await Promise.resolve();
    expect(e.boton.textContent).toBe('Pausar video');
    e.entrar(false);
    expect(e.video.pause).toHaveBeenCalledTimes(1);
    e.entrar(true);
    expect(e.video.play).toHaveBeenCalledTimes(2);
    await Promise.resolve();
    e.clic();
    expect(e.boton.textContent).toBe('Reproducir video');
    e.entrar(false); e.entrar(true);
    expect(e.video.play).toHaveBeenCalledTimes(2);
  });
  it('con movimiento reducido, el clic de la persona reproduce', async () => {
    const e = escenario();
    montarVideos(e.raiz, { movimientoReducido: () => true });
    e.clic();
    expect(e.video.play).toHaveBeenCalledOnce();
    await Promise.resolve();
    expect(e.boton.textContent).toBe('Pausar video');
  });
  it('si play() se rechaza, ofrece reproducir y no ensucia la consola', async () => {
    const e = escenario();
    e.video.play = vi.fn(() => Promise.reject(new Error('NotAllowedError')));
    const error = vi.spyOn(console, 'error');
    montarVideos(e.raiz, { movimientoReducido: () => false });
    e.entrar(true);
    await new Promise((r) => setTimeout(r, 0));
    expect(e.boton.textContent).toBe('Reproducir video');
    expect(error).not.toHaveBeenCalled();
  });
});
```

Verificación: `npx vitest run tests/forja tests/medios` → todos verdes (8 de capacidad + 8 de montar + 6 de línea de tiempo + 4 de video = 26); `npm run typecheck`;
`npm run build`; `npm run check:motion`.

Criterios de aceptación: con movimiento permitido la secuencia dura 2,4 s y el título solo se desplaza; con
`prefers-reduced-motion: reduce` no se descarga GSAP ni Three.js ni se reproduce el video.

## Tarea 6: Verificación en navegador, accesibilidad, Core Web Vitals y guardas del build en CI

Archivos:
- crear `scripts/check-build.mjs` (post-build, sin dependencias; directorio por argumento: `process.argv[2] ?? 'dist'`)
- crear `tests/build/check-build.test.ts` (código abajo)
- crear `scripts/verify-portfolio-browser.mjs` (Playwright + axe; reemplaza al viejo)
- borrar `scripts/verify-dossier-browser.mjs`
- modificar `.github/workflows/quality.yml` (después de «Astro production build»: `node scripts/check-build.mjs` y
  `npm run check:motion`; nada más cambia, el job `ci-listo` sigue igual)
- modificar `.github/workflows/dossier-preview.yml:39-41` (instalar `playwright@1.56.1 @axe-core/playwright@4.14.1`
  con `--no-save --package-lock=false` y correr `node scripts/verify-portfolio-browser.mjs`) y `:43-46` (sumar
  una captura `--viewport-size="390,844"` de `/en/`; el nombre del artefacto pasa a `portfolio-preview`)
- modificar `package.json` scripts: `"check:build": "node scripts/check-build.mjs"`, `"verify:browser": "node scripts/verify-portfolio-browser.mjs"`
- actualizar `README.md` (secciones «Stack», «Comandos», «Despliegue y CI»: tokens Hefesto UI, DM Sans/DM Mono,
  escena forja, los dos scripts nuevos) y `docs/PENDIENTE.md` (ver «Fuera de alcance»), `CHANGELOG.md` (entrada
  con fecha del commit; sin nombrar entidades vetadas: «Retiradas del sitio las menciones a entidades ajenas a
  Hefesto»). Después de editarlos, `npx vitest run tests/portafolio/exclusion.test.ts` sigue en verde

`scripts/check-build.mjs` debe, sobre `dist/`, y salir 1 con un mensaje por falla:
1. Existir `dist/index.html` y `dist/en/index.html`.
2. **Sin recursos de terceros:** en todo `dist/**/*.html`, ningún `src`, `poster` ni `srcset` de
   `<script>`/`<img>`/`<video>`/`<source>`/`<iframe>`, ni `href` de `<link rel>` con `rel` en
   `stylesheet|preload|modulepreload|icon|manifest|prefetch`, empieza con `http:`, `https:` o `//`. Los
   `<link rel="canonical">` y `<link rel="alternate">` (absolutos a `https://cesarbugueno.dev`, de
   `SEO.astro:56-67`) y los `<a href>` quedan permitidos. En `dist/**/*.css` ningún `url(http`, `url(//` ni `@import` remoto; ninguna aparición de
   `fonts.googleapis` o `fonts.gstatic` en `dist/`.
3. **Three.js y GSAP fuera de la carga inicial:** para `dist/index.html` y `dist/en/index.html`, tomar los
   `<script type="module" src>`, los `<link rel="modulepreload" href>` **y el contenido de los `<script type="module">`
   incrustados**, y recorrer recursivamente sus imports **estáticos**
   (`/(?:import|export)\s*(?:[\w$*{}\s,]*from\s*)?["']((?:\.{1,2}\/|\/_astro\/)[^"']+)["']/g`, sin contar `import(`;
   `/_astro/…` se resuelve contra `dist/`, `./` y `../` contra el archivo que importa). Si el grafo inicial queda
   vacío, o ningún archivo/script del grafo contiene `forja__lienzo` (prueba de que el orquestador se recorrió),
   salida 1 con «grafo inicial vacío o incompleto». Marcadores que sobreviven a la minificación: Three = `isWebGLRenderer`; GSAP = `_gsap`. **Control
   positivo:** en `dist/_astro/*.js` debe existir al menos un archivo con cada marcador; si falta alguno, salida 1
   con «marcador no encontrado: <marcador>». Ningún archivo del grafo inicial contiene ninguno de los dos.
4. **Presupuestos (gzip, `zlib.gzipSync`):** grafo inicial de JS (archivos + scripts incrustados) ≤ 20 KB; el chunk que
   contiene `isWebGLRenderer` ≤ 160 KB (medido por el arquitecto con rolldown 1.2.15 + three 0.186.1 y las
   clases de `escena.ts`: 126 KB gzip; GSAP + ScrollTrigger: 26 + 17 KB, ambos con el marcador `_gsap`); CSS total (archivos + `<style>` incrustados de `index.html`) ≤ 40 KB. Si un
   presupuesto no se cumple: `bloqueo.md`; prohibido subir el presupuesto.
5. **Exclusión en el producto final:** ningún `dist/**/*.{html,js,css,xml,txt}` coincide con
   `/graneros|municipal|muni-kit|codelco|kraftdo/i`.
6. Imprimir al final `Build guards: OK (terceros, carga inicial, presupuestos, exclusión).`

Test `tests/build/check-build.test.ts` (prueba la guarda contra fixtures, para que no pueda imprimir «OK» sin mirar):

```ts
import { execFileSync } from 'node:child_process';
import { mkdirSync, mkdtempSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';

const HTML = '<html><head><link rel="canonical" href="https://cesarbugueno.dev/"><script type="module" src="/_astro/entrada.js"></script></head><body><h1>Construyo.</h1></body></html>';
function fixture(o: { html?: string; entrada?: string; sinGsap?: boolean } = {}): string {
  const d = mkdtempSync(join(tmpdir(), 'check-build-'));
  mkdirSync(join(d, 'en')); mkdirSync(join(d, '_astro'));
  for (const f of ['index.html', 'en/index.html']) writeFileSync(join(d, f), o.html ?? HTML);
  writeFileSync(join(d, '_astro/entrada.js'), o.entrada ?? 'const c="canvas.forja__lienzo";import("./escena.js");import("./gsap.js");');
  writeFileSync(join(d, '_astro/escena.js'), 'export const r={isWebGLRenderer:!0};');
  if (!o.sinGsap) writeFileSync(join(d, '_astro/gsap.js'), 'export const g={_gsap:1};');
  return d;
}
function salida(d: string): number {
  try { execFileSync('node', ['scripts/check-build.mjs', d], { stdio: 'pipe' }); return 0; }
  catch (e) { return (e as { status: number }).status; } finally { rmSync(d, { recursive: true, force: true }); }
}

describe('check-build.mjs', () => {
  it('pasa con un build limpio: Three y GSAP solo en chunks dinámicos', () => expect(salida(fixture())).toBe(0));
  it('falla con un script de terceros', () =>
    expect(salida(fixture({ html: HTML.replace('</head>', '<script src="https://cdn.example.com/x.js"></script></head>') }))).toBe(1));
  it('falla si Three entra por import estático', () =>
    expect(salida(fixture({ entrada: 'import "./escena.js";const c="canvas.forja__lienzo";import("./gsap.js");' }))).toBe(1));
  it('falla si Three entra por import con $ (salida minificada)', () =>
    expect(salida(fixture({ entrada: 'import{r as $}from"./escena.js";const c="canvas.forja__lienzo";import("./gsap.js");' }))).toBe(1));
  it('falla si una página nombra una entidad vetada', () =>
    expect(salida(fixture({ html: HTML.replace('Construyo.', ['Gra', 'neros'].join('')) }))).toBe(1));
  it('falla si falta un marcador (control positivo)', () => expect(salida(fixture({ sinGsap: true }))).toBe(1));
  it('falla si el grafo inicial está vacío', () =>
    expect(salida(fixture({ html: HTML.replace(/<script[^>]*><\/script>/, '') }))).toBe(1));
});
```

`scripts/verify-portfolio-browser.mjs` (contra `npm run preview` en `http://127.0.0.1:4321`, Chromium):
1. **Escritorio 1440×900, `/` y `/en/`:** `#h-hero .forja-linea` tiene count 3 con los textos exactos de
   `heroLineas` de cada idioma; `article.pf-caso` tiene count 5; existen `#casos`, `#capacidades`, `#ecosistema`,
   `#trayectoria`, `#contacto`; en `#ecosistema` hay exactamente un enlace, `https://hefesto-studio.cl`, y se leen
   los nombres «Next-IA» y «Next-IA Sitios» sin enlace; cero `pageerror`; ninguna
   petición de red a un host distinto de `127.0.0.1` (`page.on('request')`).
2. **Teclado:** el primer `Tab` enfoca el skip link y es visible (`boundingBox().y >= 0`); `Enter` mueve el foco a
   `#main`; recorrer 40 `Tab` y comprobar en cada foco que `outline-style` no es `none` y que el elemento no queda
   tapado por la cabecera (`elementFromPoint` en su centro devuelve el elemento o un descendiente).
3. **axe** (`@axe-core/playwright`, etiquetas `wcag2a`, `wcag2aa`, `wcag21aa`, `wcag22aa`): cero violaciones en
   `/` y `/en/`, en 1440×900 y 390×844, con y sin `reducedMotion: 'reduce'`.
4. **Móvil 390×844 y 320×640** (`/` y `/en/`): sin desborde horizontal (`scrollWidth <= innerWidth + 2`, WCAG 1.4.10); el `<details class="pf-menu">`
   abre y muestra «Contacto»; todos los `button`, `summary` y `a` visibles miden ≥ 24×24, **excepto** los `a` con
   `display` calculado `inline` dentro de un `p` o `figcaption` (exentos por WCAG 2.5.8); los de la nav, el menú y
   los CTA miden ≥ 44×44;
   el canvas sigue `hidden` (la compuerta excluye ≤640 px).
5. **Sin JS (`javaScriptEnabled: false`), `/` y `/en/`:** el h1 con sus 3 `.forja-linea`, `article.pf-caso` count 5, el póster (`naturalWidth > 0`) y el menú
   nativo funcionan; el botón de pausa no se ve.
6. **Reduced motion (`reducedMotion: 'reduce'`):** ninguna petición a un chunk que contenga `isWebGLRenderer` ni
   `_gsap` (comparar con el grafo de la Tarea 6.3 por nombre de archivo); el video no está reproduciendo
   (`paused === true`) y su botón dice «Reproducir video».
7. **Movimiento permitido, escritorio con WebGL de software (`--use-angle=swiftshader`, `--enable-unsafe-swiftshader`):**
   tras 3 s el canvas es visible y el botón «Pausar escena» alterna a «Reanudar escena» con clic y con `Enter`.
   Si la compuerta `puedeRender3D()` descarta la escena, el script imprime el motivo medido en la página
   (`hardwareConcurrency`, `deviceMemory`, WebGL2 sí/no) y comprueba que el póster quedó. Ese respaldo solo se
   tolera si `hardwareConcurrency <= 4`, `deviceMemory <= 4` o no hay WebGL2: con más de 4 hilos, más de 4 GB (o
   sin el dato) y WebGL2, que el canvas no aparezca es **fallo** (salida 1). En CI (`ubuntu-24.04`, 4 vCPU) se
   espera el respaldo; por eso la evidencia de la escena real es la corrida en la máquina donde corre
   `verificar.sh … final` (el script imprime `hardwareConcurrency`, `deviceMemory` y WebGL2 medidos), incluido el
   INP del clic en «Pausar escena». Si esa máquina no supera la compuerta, `bloqueo.md`: no se da por cumplido.
8. **Core Web Vitals (laboratorio, criterio de aceptación):** con CDP `Emulation.setCPUThrottlingRate { rate: 4 }`
   en móvil 390×844 y sin throttling en escritorio, por cada idioma:
   - LCP por `PerformanceObserver({ type: 'largest-contentful-paint', buffered: true })` tras 4 s de carga
     → **< 2500 ms**, y el elemento LCP es el `<h1>` o el póster;
   - CLS: suma de `layout-shift` sin `hadRecentInput`, hasta 5 s después de cargar y tras un scroll completo
     de la página → **< 0.1**;
   - INP (aproximación de laboratorio): `PerformanceObserver({ type: 'event', durationThreshold: 16, buffered: true })`
     mientras se hace clic en «Pausar escena» (si está), en un `summary` de «Decisiones de ingeniería», en el
     menú móvil y en «Reproducir video»; el máximo `duration` → **< 200 ms**.
   Imprimir una tabla `idioma · viewport · LCP · CLS · INP` y salir 1 si algún valor supera su umbral. Si un
   umbral no se cumple: `bloqueo.md` con la tabla; prohibido subir umbrales, igual que los presupuestos.
9. Imprimir `Portfolio E2E passed: ES/EN, teclado, axe, móvil, sin JS, movimiento reducido, CWV`.

Verificación (en local, en este orden):
```bash
npm ci && npm test && npm run typecheck && npm run build && npm run check:build && npm run check:motion && node scripts/check-dossier.mjs
npm install --no-save --package-lock=false playwright@1.56.1 @axe-core/playwright@4.14.1 && npx playwright install chromium
(npm run preview -- --host 127.0.0.1 > /tmp/preview-portafolio.log 2>&1 &) ; sleep 6 ; npm run verify:browser
```
Salidas esperadas: `Build guards: OK (terceros, carga inicial, presupuestos, exclusión).`, `Motion guards: OK …`,
`Engineering dossier: … passed.` y `Portfolio E2E passed: …` con la tabla de CWV bajo los tres umbrales.
Detener el preview por su PID (`ps -eo pid,args | grep "astro preview"`, luego `kill <PID>`), nunca con `pkill -f`.

Criterios de aceptación: `npx vitest run tests/build` → `Tests  7 passed (7)` (correr después de crear
`check-build.mjs`); todo lo anterior en verde en local; `tests/ci/politica-workflows.test.ts` sigue verde
(runner `ubuntu-24.04`, `ci-listo` agrega todos los jobs); README/CHANGELOG/PENDIENTE actualizados.

## Correcciones de la ronda 6 (prevalecen sobre el resto del plan)

1. **Skip link (Tarea 1).** Se porta tal cual el CSS de `hefesto-laravel-ui/resources/views/components/skip-link.blade.php:44-69`:
   `.hf-skip-link { position: fixed; top: 0; left: 0; width: 1px; height: 1px; overflow: hidden; padding: 0; background: var(--hf-surface); }`
   y en `:focus` `width: auto; height: auto; min-height: 44px; display: inline-flex; padding: 0 16px;` con el
   `box-shadow` del contrato. Nunca `clip-path` como único ocultamiento. `tokens.test.ts` suma
   `toMatch(/\.hf-skip-link\s*\{[^}]*position:\s*fixed[^}]*width:\s*1px/)` y `toMatch(/background:\s*var\(--hf-surface\)/)`.
2. **Áreas táctiles (Tarea 6, punto 4).** Se excluye `a.hf-skip-link:not(:focus)` de la medición; aparte se enfoca
   con `Tab` y su caja debe medir al menos 44 de alto.
3. **Apilamiento y encuadre de la forja (Tareas 3 y 4).** CSS literal en `portafolio.css`:
   `.forja { position: relative; aspect-ratio: 4 / 3; }`,
   `.forja__poster, .forja__lienzo { position: absolute; inset: 0; width: 100%; height: 100%; }`,
   `.forja__lienzo { pointer-events: none; }`, `.forja__pausa { position: relative; z-index: 1; }`; el botón va en
   el `figcaption`, fuera de la caja del canvas. `portada.test.ts` asevera esas cuatro reglas con `toMatch`.
4. **`destruir()` idempotente (Tarea 4).** Bandera `destruida`: si ya corrió, `return`. Quita el listener de
   `webglcontextlost` (`removeEventListener('webglcontextlost', …)`) ANTES de `renderer.forceContextLoss()`.
   `check-motion.mjs` suma `assert.match(escena, /removeEventListener\('webglcontextlost'/)`.
5. **Sin `three` en la carga inicial (Tareas 4 y 5).** Desde `./escena` y `./linea-tiempo` solo `import type …`
   (nunca `import { type X }`). `check-motion.mjs` suma
   `assert.doesNotMatch(montar, /^import\s+(?!type\b)[^;]*from '\.\/(escena|linea-tiempo)'/m)`.
6. **Colores literales en componentes (Tarea 3).** `portada.test.ts` recorre los 8 `.astro` de
   `src/components/portafolio/` y aplica `not.toMatch(/#[0-9a-f]{3,8}\b|rgba?\(/i)` sobre su bloque `<style>`.
7. **Verificación de la Tarea 3.** Se agrega `npm test` (suite completa) y `npm run build` sin `CONTENIDO_DIR`, que
   debe terminar en 0 con `getStaticPaths` vacío.
8. **Comillas en `exclusion.test.ts`.** La aserción pasa a ``toMatch(/['"`]Sector público['"`]/)`` y
   ``toMatch(/['"`]Public sector['"`]/)``.
9. **Peso de las capturas (Tarea 2).** Si `nextia-escritorio-1440.webp` o `nextia-movil-390.webp` supera su tope con
   q82, reintentar con `quality=75, method=6`; si aun así lo supera, `bloqueo.md`. Prohibido subir el tope.
10. **Sugerencia aceptada.** `montarVideos` respeta `navigator.connection?.saveData`: con ahorro de datos no
    reproduce solo y muestra «Reproducir video»; un caso más en `video-bucle.test.ts` (los conteos suben en 1).

## Fuera de alcance

- Publicar: push, PR, merge a `develop` o `main` y despliegue a Cloudflare Pages (lo hace el coordinador tras la
  revisión). Medición de CWV **de campo** (CrUX/RUM): solo hay laboratorio hasta que el sitio esté publicado.
- Rediseño de las páginas de caso (`/cases/*`, `CasePage.astro`, `CaseCard.astro`) y del lector de instantánea
  firmada (`src/lib/contenido/**`).
- Borrar el código muerto del diseño anterior (`Hero.tsx`, `Contador.tsx`, `StatusBar.astro`,
  `components/motion/*`, `components/infrastructure/*`, `components/ui/*`): queda para una limpieza aparte.
- Cabecera CSP en `public/_headers` y el campo `medios[]` del contrato v2 (siguen en `docs/PENDIENTE.md`).
- Historial de git y despliegue vigente: conservan las menciones retiradas hasta que se publique este cambio;
  `git rm` no reescribe el historial. Anotar en `docs/PENDIENTE.md` con este texto literal: «El historial de git y
  el despliegue vigente conservan menciones a una entidad ajena a Hefesto retiradas en este cambio; decidir si se
  reescribe el historial (dueño: César).»
- `deploy.yml` (no se toca): el build que se publica, con contenido del CMS, no pasa por `check-build.mjs`.
  Anotar en `docs/PENDIENTE.md`, dueño César: «agregar `node scripts/check-build.mjs` después de `npm run build`
  en `deploy.yml`».
- Restilar `CasePage.astro` con los tokens nuevos (su ancla `#cases` queda reparada por el archivo de la portada).
- Imagen OG en PNG.
- **Pendientes de César** (anotar en `docs/PENDIENTE.md`, dueño «César», sin inventar nada):
  foto o retrato propio; video propio de un caso (hoy solo existe el bucle del hero de Next-IA); captura de
  Next-IA Sitios; confirmar los dominios de Next-IA (`next-ia.cl`) y Next-IA Sitios (`sitios.next-ia.cl`), hoy sin
  DNS: al confirmarlos se completan `url`/`dominio` en `portafolio.ts` y el `enlace` del caso Next-IA; correo de contacto público y URL de
  LinkedIn (`src/data/site.ts`); confirmar «Sector público» sin nombre en la trayectoria; confirmar
  «Producto NFC/QR propio, hoy parte de Hefesto»; decidir si `laravel-anonimizacion` vuelve a ser público (el
  enlace del sitio actual da 404); procedencia del borrador `aislamiento-docker-rootless.md` (se retiró).

PLAN_LISTO
