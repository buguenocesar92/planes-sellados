# Plan sitios-astro-scaffold: el segundo sitio Astro y la configuración de Next-IA Sitios

## Datos de cliente: no

## Contexto fijo (vale para todo el plan)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` en todos los comandos.
- Estado sellado del plan: `$ST=/home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/<slug>`;
  la base real es `$(cat $ST/base.txt)`. Toda comprobación «no se tocó astro-front» usa esa base, nunca `HEAD~N`.
- Repo `next-ia`, worktree `~/ai-worktrees/next-ia-sitios`, rama `feature/next-ia-sitios`. Todas las rutas de
  este plan son relativas a la raíz del worktree. Los comandos de verificación corren desde esa raíz.
- Spec: `docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md`. Catálogo fuente:
  `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json`. Diseño aprobable (referencia visual, no
  código): https://claude.ai/artifact/EtCyHV33UNkXdedxQHTtUE
- Base acordada con César: `68fa4b71492a2600443559a1321a1284f63df146` más los commits de documentación de la
  spec. El estado sellado guarda la base real en `base.txt`.
- **El repo no tiene remoto ni CI de GitHub.** Toda la verificación es local con `verificar.sh`. No hay
  `ci-github.sh` para este plan. Prohibido `git push`, PR y merge.
- **Prohibido editar cualquier archivo bajo `astro-front/`.** La verificación final lo comprueba con
  `B=$(cat $ST/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"`.
- Marca: «Powered by Hefesto» (en el logo de Next-IA) y «Una plataforma de Hefesto» en el pie son las únicas
  menciones de Hefesto; no se agregan otras en el texto visible.
- Los tests TypeScript compilan con `noUncheckedIndexedAccess` (heredado de `astro-front/tsconfig.json`): usar
  guardas o `!` en accesos indexados.
- Commits: uno por tarea, `git commit --only -- <rutas>`, Conventional Commits en español, sin atribución a IA.
- Versiones reales (no asumir otras): Laravel `^13.17`, Filament `^5.12.2`, Pest `^4.7`, PHP `^8.4`, Astro
  `^7.4.14`, React `^19.3.1`, Tailwind `^4.3.5`, Vitest `^5.1.2`, TypeScript `^5.9.3`.

## Límites del constructor

- Sin Docker ni Podman; no inspecciones contenedores ajenos.
- No leas `.env` ni archivos de credenciales; los valores secretos viven en `.env` y en este plan solo aparecen
  como nombres de variable. Ningún secreto en código, tests, commits ni logs.
- `verificacion.txt` lo escribe solo `verificar.sh`; nunca lo edites a mano. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- El motor de pruebas queda fijo: Pest para PHP (`filament-admin`, SQLite `:memory:` de `phpunit.xml`), Vitest
  para TypeScript (`astro-sitios`). No cambies `phpunit.xml` ni la configuración de Vitest salvo que la tarea lo
  diga.
- Comandos pesados (instalación de dependencias, build, suites) por `~/bin/carga-segura <nombre> -- <cmd>`.
- Dependencias: `~/bin/carga-segura composer -- composer install --no-interaction --working-dir=filament-admin`
  y `~/bin/carga-segura npm -- npm ci --prefix astro-sitios` (después de que exista su `package-lock.json`).
  No agregues paquetes que el plan no nombre.
- Si algo del plan resulta imposible o contradice el código real, escribe `bloqueo.md` con el motivo exacto y
  continúa con las tareas independientes.
- Un `verificar.sh <slug> N` por cada `## Tarea N`, más `verificar.sh <slug> final` con los escáneres.

## Hefesto UI: qué reutilizar y qué no inventar

- **Tokens:** solo las variables `--hf-*` de `astro-sitios/src/styles/global.css` (copiadas de Next-IA en
  `sitios-astro-scaffold`). Paleta Hefesto UI naranja/cian de Next-IA: acción `--hf-accent` (#f97316) con texto
  `--hf-on-accent`, información `--hf-ia`/`--hf-ia-strong`, estados `--hf-success|warning|danger`. Prohibido
  escribir un color hexadecimal nuevo en un componente o página: si falta un tono, `bloqueo.md`.
- **Primitivas React** (islas): `astro-sitios/src/components/ui/{button,input,label,select,textarea,accordion,dialog}.tsx`
  y `src/lib/utils.ts`, copiadas tal cual de `astro-front` en el commit base. No se crean primitivas nuevas ni se
  editan estas salvo para importar rutas.
- **Patrones visuales de Hefesto UI** (en `.astro`): tarjeta = `--hf-surface` + borde `--hf-border` + radio
  `--hf-radius-lg`; fila de estado = franja izquierda de 3 px con el color del estado **más** el texto del estado
  (el color nunca va solo); cifras y códigos en `--hf-font-mono` con `font-variant-numeric: tabular-nums`; foco
  `outline: 3px solid var(--hf-focus); outline-offset: 2px`.
- **Panel Filament:** recursos nuevos bajo el panel existente, con `hefesto/laravel-ui` ya instalado
  (`config/hefesto-ui.php`); no se cambia la marca ni el tema del panel.
- **No inventar:** precios, plazos, textos legales, datos de contacto, testimonios, cifras de clientes, logos o
  fotos. El copy sale del catálogo; lo que falte queda como `[PENDIENTE CÉSAR: …]` visible en el texto.


## Diagnóstico

- `next-ia` tiene un solo sitio Astro, `astro-front/` (Next-IA, herramientas de IA). Su `package.json`
  (`astro-front/package.json:1-52`) define los scripts `build` (`astro check && astro build`), `test`
  (`vitest run`) y `typecheck` (`tsc --noEmit -p tsconfig.typecheck.json`). Sus tokens están en
  `astro-front/src/styles/global.css` (variables `--hf-*`); `global.css:1-6` importa `tailwindcss`,
  `tw-animate-css`, `shadcn/tailwind.css` y las tres fuentes fontsource; `global.css:335-351` define `.skip-link`
  y `global.css:365-385` fija 44 px de alto en inputs y botones bajo `html.dark`.
- `astro-front/src/components/Encabezado.astro:43,55` usa `min-h-[44px]` en los enlaces de la navegación: es el
  patrón que se sigue para el área táctil.
- `astro-front/astro.config.mjs` usa comillas simples, `output: 'static'`, `integrations: [react()]`,
  `vite.plugins: [tailwindcss()]`, `build.inlineStylesheets: 'auto'`, `compressHTML: true`,
  `devToolbar: { enabled: false }`.
- Next-IA Sitios necesita su propio sitio estático, `astro-sitios/`, con la misma identidad (tokens, fuentes,
  logo) y la paleta naranja/cian de Next-IA (spec §19, César 10-dic), sin tocar `astro-front/` (spec §4).
- **La antimeta A4 de la spec (`design.md:89`) queda superada para logo, tokens y paleta** por `design.md:5-6`
  y §19 (César, 10-dic). Solo sigue vigente para vídeos y contenido: por eso este plan copia logo y tokens y no
  copia los vídeos del hero.
- **Precios: dos compuertas en «y».** La spec (§6.2 regla 1, `design.md:233`, y §8) publica un precio solo si el
  catálogo marca `aprobado_por_cesar`. `SITIOS_PRECIOS_APROBADOS` es una compuerta **adicional** y global: los
  precios se muestran solo si la variable es `true` **y** el servicio del catálogo tiene `aprobado_por_cesar`.
  Este plan solo crea la variable; `sitios-cotizador` y `sitios-catalogo-y-paginas` aplican el «y».
- `filament-admin/config/nextia.php:1-67` guarda la configuración de los Cupos Fundadores (`cupos_fundadores`
  en la línea 17, `panel.marca` en la 27). No hay configuración para Sitios ni verificador de Turnstile.
- `filament-admin/vendor/` **no existe** en el worktree, y `filament-admin/composer.json:87-98` declara dos
  repositorios VCS de GitHub (`hefesto-laravel-ui`, `hefesto-laravel-shared`). `filament-admin/phpstan.neon`
  analiza `app`, `config`, `database` y `routes` a nivel 8: `config/sitios.php` entra en el análisis.
- `filament-admin/tests/Pest.php` extiende `Tests\TestCase` con `RefreshDatabase` en `Feature`: los tests de
  `tests/Feature/Sitios/` arrancan la aplicación (hay `base_path()` y `config()`).
- Assets de marca en el commit base: `astro-front/public/brand/next-ia-logo-navbar.svg`,
  `next-ia-logo-navbar.png`, `next-ia-logo-vertical.svg` y `astro-front/public/favicon.svg`. Los SVG solo
  contienen el host `www.w3.org` (atributo `xmlns`).
- `astro-front/` no cambió entre `68fa4b71492a2600443559a1321a1284f63df146` y `HEAD`
  (`git diff --stat 68fa4b7 HEAD -- astro-front` vacío): las copias por `git show` de ese SHA son las vigentes.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es andamiaje (archivos de configuración, layout y
  estilos); no hay variación de comportamiento que encapsular.

## Precisiones a las reglas comunes

Prevalecen sobre el preámbulo común en este plan:

- **Dependencias de `astro-sitios`:** la primera instalación es `~/bin/carga-segura npm -- npm install --prefix
  astro-sitios` (genera el lock, Tarea 1, paso 2). Después, `npm ci --prefix astro-sitios`.
- **Dependencias de `filament-admin`:** el `composer install` es el paso 0 de la Tarea 3, con la regla de
  bloqueo que ahí se indica. Nunca configures credenciales ni tokens de GitHub para Composer.

## Tarea 1: esqueleto de `astro-sitios/` con tokens, layout, cabecera y pie

`B=68fa4b71492a2600443559a1321a1284f63df146` en toda esta tarea. Toda copia se hace con
`git show $B:astro-front/<ruta> > astro-sitios/<ruta>` (nunca con `cp` desde `astro-front/`).

**Orden obligatorio de los pasos:**

1. Crear la base del proyecto: `package.json`, `package-lock.json` semilla, `vitest.config.ts`, `tsconfig.json`,
   `tsconfig.typecheck.json` y `.gitignore` (detalle abajo).
2. Instalar: `~/bin/carga-segura npm -- npm install --prefix astro-sitios`.
3. Escribir `astro-sitios/tests/identidad.test.ts` (abajo, completo).
4. Correr el rojo (comando abajo). Debe fallar por aserciones o por lectura de archivos de `src/` y `public/`
   que aún no existen (`src/styles/global.css`, etc.), **no** por ENOENT de `package.json` ni por
   `vitest: command not found`. Si falla por esto último, el paso 2 no se hizo: corregir y repetir.
5. Crear el resto de los archivos y correr el verde y el typecheck.

**Base del proyecto (paso 1):**

- `astro-sitios/package.json`: `"name": "next-ia-sitios"`, `"version": "0.1.0"`, `"private": true`,
  `"type": "module"`, `"description": "Next-IA Sitios: desarrollo web, landings y MVPs (Powered by Hefesto)"`.
  Scripts: `dev` = `astro dev`, `start` = `astro dev`, `build` = `astro check && astro build`,
  `preview` = `astro preview`, `check` = `astro check`, `typecheck` = `tsc --noEmit -p tsconfig.typecheck.json`,
  `test` = `vitest run`, `test:watch` = `vitest`, `test:dist` = `vitest run --config vitest.dist.config.ts`.
  (`contrast` no se copia: su `scripts/contrast.mjs` lo trae otro plan; ver Fuera de alcance.)
  Rangos **exactos** copiados de `astro-front/package.json:19-50`, en la misma sección que allá:
  - `dependencies`: `"@astrojs/react": "^7.1.9"`, `"@fontsource-variable/inter": "5.3.1"`,
    `"@fontsource-variable/jetbrains-mono": "5.3.1"`, `"@fontsource-variable/plus-jakarta-sans": "5.3.1"`,
    `"astro": "^7.4.14"`, `"class-variance-authority": "^0.7.1"`, `"clsx": "^2.1.1"`, `"cn": "^0.5.2"`,
    `"lucide-react": "^1.89.0"`, `"radix-ui": "^1.8.4"`, `"react": "^19.3.1"`, `"react-dom": "^19.3.1"`,
    `"shadcn": "^4.24.1"`, `"tailwind-merge": "^3.7.3"`.
  - `devDependencies`: `"@astrojs/check": "^0.9.12"`, `"@tailwindcss/vite": "^4.3.5"`,
    `"@types/node": "22.20.8"`, `"@types/react": "^19.3.3"`, `"@types/react-dom": "^19.3.0"`,
    `"tailwindcss": "^4.3.5"`, `"tw-animate-css": "^1.4.0"`, `"typescript": "^5.9.3"`, `"vitest": "^5.1.2"`.
  - **Excluidos a propósito** (ni `global.css:1-6` ni las primitivas los importan):
    `@fontsource-variable/geist`, `next-themes`, `sonner`, `fontkit`, `gsap`, `three`, `@types/three`.
- `astro-sitios/package-lock.json`: **semilla** = `git show $B:astro-front/package-lock.json >
  astro-sitios/package-lock.json`, antes del `npm install` del paso 2. Así npm reutiliza las versiones ya
  resueltas por Next-IA para los paquetes compartidos y poda los excluidos; el lock resultante es el que se
  commitea.
- `astro-sitios/vitest.config.ts`: copia exacta de `astro-front/vitest.config.ts` (`environment: "node"`,
  `include: ["tests/**/*.test.ts"]`, `reporters: ["default"]`).
- `astro-sitios/tsconfig.json` y `astro-sitios/tsconfig.typecheck.json`: copias exactas de los de `astro-front`
  (traen `noUncheckedIndexedAccess`, alias `@/*` → `src/*`, y el typecheck incluye `tests/**/*.ts`).
- `astro-sitios/.gitignore`: cuatro líneas, `node_modules/`, `dist/`, `.astro/`, `.env`.
- `astro-sitios/.env.example`: exactamente dos líneas,
  `# URL pública del sitio (canónicas y sitemap). Vacía = https://sitios.next-ia.cl.` y `PUBLIC_SITE_URL=`.
  (`PUBLIC_WHATSAPP_NUMERO` y `PUBLIC_TELEGRAM_USUARIO`, spec §6.7, las agrega `sitios-contacto-seguro`.)

**Resto de archivos (paso 5):**

- `astro-sitios/astro.config.mjs`: igual en forma al de `astro-front` (comillas simples) con
  `site: process.env.PUBLIC_SITE_URL || 'https://sitios.next-ia.cl'` (spec §11, `design.md:541`: canónica desde
  `PUBLIC_SITE_URL`, como `astro-front/astro.config.mjs:6-9`), `output: 'static'`, `trailingSlash: 'always'`,
  `integrations: [react()]`, `vite: { plugins: [tailwindcss()] }`, `build: { inlineStylesheets: 'auto' }`,
  `compressHTML: true`, `devToolbar: { enabled: false }`.
- `astro-sitios/src/styles/global.css`: copia **exacta** de `astro-front/src/styles/global.css` del SHA `$B`
  (tokens `--hf-*`, `.skip-link`, `@custom-variant dark`, `prefers-reduced-motion`), sin cambiar ningún valor
  ni agregar colores. Si el build exige un `@import` distinto, no editar: `bloqueo.md`.
- `astro-sitios/src/components/ui/{button,input,label,select,textarea,accordion,dialog}.tsx` y
  `astro-sitios/src/lib/utils.ts`: copias exactas de `astro-front/src/components/ui/<archivo>` y
  `astro-front/src/lib/utils.ts` del SHA `$B`. Ajustar solo rutas de import si `tsc` lo exige.
- `astro-sitios/src/layouts/Base.astro`: props `title` y `description` (string). Estructura:
  `<html lang="es" class="dark">` (los 44 px de `global.css:365-385` solo aplican bajo `html.dark`), `<head>` con
  `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>`,
  `<meta name="description">`, `<link rel="icon" type="image/svg+xml" href="/favicon.svg">` y
  `<link rel="canonical" href={new URL(Astro.url.pathname, Astro.site)}>`. El `<body>` empieza **exactamente**
  con `<a class="skip-link" href="#contenido">Saltar al contenido</a>` (ningún elemento antes), sigue
  `<Cabecera />`, `<main id="contenido" tabindex="-1"><slot /></main>` y `<Pie />`. Importa **solo** `../styles/global.css`
  (que ya importa las fuentes en sus líneas 4-6).
- `astro-sitios/src/components/Cabecera.astro`: elemento raíz `<header class="flex flex-wrap items-center gap-x-2 gap-y-1 …">`
  (landmark, WCAG 1.3.1; reflow
  a 320 px, WCAG 1.4.10; la navegación **no** se oculta en móvil y funciona sin JS). Enlace a `/` con
  `<img src="/brand/next-ia-logo-navbar.svg" alt="Next-IA, Powered by Hefesto" width="320" height="88"
  class="h-10 w-auto">` (el SVG dibuja «POWERED BY HEFESTO»: el `alt` lo dice, WCAG 1.1.1; los atributos evitan
  CLS y la clase da el tamaño visible) y, **dentro del mismo enlace**, la insignia de texto `<span …>Sitios</span>`
  con borde `var(--hf-ia)` y texto `var(--hf-ia-strong)`. Esa es la única mención de Hefesto en la cabecera.
  `<nav aria-label="Principal">`
  con enlaces a `/#servicios` («Servicios»), `/plantillas/` («Plantillas»), `/dominio/` («Dominio»),
  `/estudio/` («Estudio») y el botón «Cotizar» (`/cotizar/`, `bg-hf-accent text-hf-on-accent`). **Cada uno de
  esos cinco `<a>` y el del logo** lleva la clase `min-h-[44px]` (patrón de `Encabezado.astro:43`) e
  `inline-flex items-center`.
- `astro-sitios/src/components/Pie.astro`: elemento raíz `<footer>` (landmark) con enlaces `/legal/terminos/` («Términos») y `/legal/privacidad/`
  («Privacidad»), con `min-h-[44px]`, el texto exacto `Una plataforma de Hefesto` y el marcador visible
  `[PENDIENTE CÉSAR: razón social, RUT y domicilio]` (spec §5.1 y §10, Ley 19.496: identidad del proveedor; el
  plan no inventa esos datos).
- `astro-sitios/src/pages/index.astro`: provisional, exactamente
  `<Base title="Next-IA Sitios" description="Next-IA Sitios: desarrollo web, landings y MVPs."><h1>Next-IA Sitios</h1></Base>`
  (sin la palabra Hefesto). Lo reemplaza
  el plan `sitios-catalogo-y-paginas`.
- `astro-sitios/public/brand/next-ia-logo-navbar.svg`, `next-ia-logo-navbar.png`, `next-ia-logo-vertical.svg`
  y `astro-sitios/public/favicon.svg`: copias exactas por `git show $B:astro-front/public/<ruta>`. **Sin
  vídeos** (ver Respuesta a la crítica, punto 13).

**Test (paso 3):** `astro-sitios/tests/identidad.test.ts`

```ts
import { describe, expect, it } from "vitest";
import { execFileSync } from "node:child_process";
import { existsSync, readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";

const BASE = "68fa4b71492a2600443559a1321a1284f63df146";
const raiz = new URL("..", import.meta.url).pathname;
const leer = (rel: string): string => readFileSync(join(raiz, rel), "utf8");

function css(): string {
  return leer("src/styles/global.css");
}
function hex(nombre: string): string {
  const m = css().match(new RegExp(`--${nombre}:\\s*(#[0-9a-fA-F]{6})\\s*;`));
  if (!m?.[1]) throw new Error(`falta el token --${nombre}`);
  return m[1].toLowerCase();
}
function luminancia(h: string): number {
  const [r = 0, g = 0, b = 0] = [1, 3, 5]
    .map((i) => parseInt(h.slice(i, i + 2), 16) / 255)
    .map((v) => (v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4));
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}
function contraste(a: string, b: string): number {
  const [x = 0, y = 0] = [luminancia(a), luminancia(b)].sort((p, q) => q - p);
  return (x + 0.05) / (y + 0.05);
}
function archivos(dir: string): string[] {
  return readdirSync(dir).flatMap((n) => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? archivos(p) : [p];
  });
}
function anclas(fuente: string): string[] {
  return fuente.match(/<a\b[^>]*>/g) ?? [];
}

describe("identidad de Next-IA Sitios", () => {
  it("hereda los tokens de Next-IA", () => {
    expect(hex("hf-bg")).toBe("#0e1629");
    expect(hex("hf-surface")).toBe("#162038");
    expect(hex("hf-text")).toBe("#f8fafc");
    expect(hex("hf-muted")).toBe("#94a3b8");
    expect(hex("hf-accent")).toBe("#f97316");
    expect(hex("hf-ia")).toBe("#06b6d4");
  });
  it("global.css es idéntico al de Next-IA en el commit base, sin colores nuevos", () => {
    expect(css()).not.toMatch(/--sitios-/);
    expect(hex("hf-on-accent")).toBe("#0e1629");
    expect(hex("hf-ia-strong")).toBe("#22d3ee");
    const original = execFileSync("git", ["show", `${BASE}:astro-front/src/styles/global.css`], {
      cwd: raiz,
      encoding: "utf8",
    });
    expect(css()).toBe(original);
  });
  it("cumple WCAG 2.2 AA en los pares principales", () => {
    expect(contraste(hex("hf-text"), hex("hf-bg"))).toBeGreaterThanOrEqual(4.5);
    expect(contraste(hex("hf-muted"), hex("hf-surface"))).toBeGreaterThanOrEqual(4.5);
    expect(contraste(hex("hf-on-accent"), hex("hf-accent"))).toBeGreaterThanOrEqual(4.5);
    expect(contraste(hex("hf-ia-strong"), hex("hf-bg"))).toBeGreaterThanOrEqual(4.5);
  });
  it("respeta prefers-reduced-motion", () => {
    expect(css()).toMatch(/prefers-reduced-motion:\s*reduce/);
  });
  it("trae las primitivas de Hefesto UI sin inventar otras", () => {
    const ui = readdirSync(join(raiz, "src/components/ui")).sort();
    expect(ui).toEqual(["accordion.tsx", "button.tsx", "dialog.tsx", "input.tsx", "label.tsx", "select.tsx", "textarea.tsx"]);
  });
  it("trae los assets de marca reales y ningún vídeo", () => {
    for (const r of ["brand/next-ia-logo-navbar.svg", "brand/next-ia-logo-navbar.png",
      "brand/next-ia-logo-vertical.svg", "favicon.svg"]) {
      expect(existsSync(join(raiz, "public", r)), r).toBe(true);
    }
    expect(existsSync(join(raiz, "public/video"))).toBe(false);
  });
  it("en el texto visible de componentes y páginas, Hefesto aparece solo en el pie", () => {
    const visibles = archivos(join(raiz, "src")).filter((f) => /\.(astro|tsx)$/.test(f));
    const conHefesto = visibles.filter((f) => /hefesto/i.test(readFileSync(f, "utf8")));
    expect(conHefesto.map((f) => f.replace(raiz, "")).sort())
      .toEqual(["src/components/Cabecera.astro", "src/components/Pie.astro"]);
    expect(leer("src/components/Cabecera.astro").match(/hefesto/gi) ?? []).toHaveLength(1);
    expect(leer("src/components/Pie.astro")).toContain("Una plataforma de Hefesto");
  });
  it("el layout trae idioma, modo oscuro, contenido principal y canónica", () => {
    const base = leer("src/layouts/Base.astro");
    expect(base).toContain('<html lang="es" class="dark">');
    expect(base).toContain('<main id="contenido" tabindex="-1">');
    expect(base).toContain('rel="canonical"');
  });
  it("el salto al contenido es el primer elemento del body", () => {
    expect(leer("src/layouts/Base.astro")).toMatch(/<body[^>]*>\s*<a class="skip-link" href="#contenido">/);
  });
  it("la cabecera tiene navegación nombrada, logo con alt, insignia, reflow y áreas táctiles de 44 px", () => {
    const cab = leer("src/components/Cabecera.astro");
    expect(cab).toContain('<nav aria-label="Principal"');
    expect(cab).toContain('alt="Next-IA, Powered by Hefesto"');
    const enlaceLogo = cab.match(/<a\b[^>]*href="\/"[^>]*>[\s\S]*?<\/a>/)?.[0] ?? "";
    expect(enlaceLogo).toContain("<img");
    expect(enlaceLogo).toMatch(/>\s*Sitios\s*</);
    expect(cab).toContain("flex-wrap");
    expect(cab).toMatch(/^\s*(---[\s\S]*?---\s*)?<header\b/);
    const logo = anclas(cab).find((x) => x.includes('href="/"'));
    expect(logo).toBeDefined();
    expect(logo ?? "").toContain("min-h-[44px]");
    const nav = cab.match(/<nav aria-label="Principal"[\s\S]*?<\/nav>/)?.[0] ?? "";
    for (const h of ["/#servicios", "/plantillas/", "/dominio/", "/estudio/", "/cotizar/"]) {
      const a = anclas(nav).find((x) => x.includes(`href="${h}"`));
      expect(a, h).toBeDefined();
      expect(a ?? "", h).toContain("min-h-[44px]");
    }
  });
  it("la configuración fija el dominio y la barra final", () => {
    const conf = leer("astro.config.mjs");
    expect(conf).toMatch(/site:\s*process\.env\.PUBLIC_SITE_URL\s*\|\|\s*['"]https:\/\/sitios\.next-ia\.cl['"]/);
    expect(leer(".env.example")).toMatch(/^PUBLIC_SITE_URL=$/m);
    expect(conf).toMatch(/trailingSlash:\s*['"]always['"]/);
    expect(conf).toMatch(/output:\s*['"]static['"]/);
  });
  it("el pie enlaza los textos legales", () => {
    const pie = leer("src/components/Pie.astro");
    expect(pie).toContain("<footer");
    expect(pie).toContain("[PENDIENTE CÉSAR: razón social, RUT y domicilio]");
    for (const h of ["/legal/terminos/", "/legal/privacidad/"]) {
      const a = anclas(pie).find((x) => x.includes(`href="${h}"`));
      expect(a, h).toBeDefined();
      expect(a ?? "", h).toContain("min-h-[44px]");
    }
  });
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-astro-scaffold 1 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-astro-scaffold 1 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-astro-scaffold 1 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

Salida esperada: el rojo falla con errores de aserción o de lectura de `src/…`/`public/…` (no de
`package.json`); el verde muestra `12 passed`.

**Criterios de aceptación:** los 12 tests y el typecheck pasan; `astro-sitios/package.json` tiene exactamente
las dependencias listadas; nada cambia bajo `astro-front/`.

**Commit:** `git add -- astro-sitios` y luego `git commit --only -m "…" -- astro-sitios` (`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero). Antes del `git add`, `git status --porcelain --untracked-files=all astro-sitios` no debe listar nada bajo `node_modules/`, `dist/` ni `.astro/`.

## Tarea 2: política de red y de secretos del sitio nuevo

**Archivos:** `astro-sitios/src/lib/politicaRed.ts` (nuevo) con:

- `export function hostsExternos(texto: string): string[]`: regex `/(?:https?:)?\/\/(\[[0-9a-f:]+\]|(?:\d{1,3}\.){3}\d{1,3}|localhost|[a-z0-9.-]+\.[a-z]{2,})/gi`
  (también IPs, IPv6 entre corchetes y `localhost`: una URL de backend local colada al build),
  devuelve los hosts en minúsculas, sin repetir, en orden de aparición.
- `export function sinComentarios(texto: string): string`: quita los comentarios `/* … */` (incluidos los
  `/*! … */` de licencias) y `<!-- … -->` (regex no codiciosas `/\/\*[\s\S]*?\*\//g` y `/<!--[\s\S]*?-->/g`).
  Lo usa la Tarea 4 sobre los `.css` y `.html` de `dist/`; un comentario de licencia no es una petición de red.
- `export function sinLicencias(texto: string): string`: quita solo los bloques `/*! … */`
  (`/\/\*![\s\S]*?\*\//g`). Lo usa la Tarea 4 sobre los `.js`: en un bundle, `/*` puede aparecer dentro de
  una cadena o una regex y `sinComentarios` borraría código real.
- `export const HOSTS_PERMITIDOS: ReadonlySet<string>` = `sitios.next-ia.cl`, `next-ia.cl`, `wa.me`, `t.me`,
  `schema.org`, `www.w3.org`. **Sin `challenges.cloudflare.com`**: lo agrega `sitios-contacto-seguro` junto con
  Turnstile y su CSP.

Test `astro-sitios/tests/politicaRed.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";
import { HOSTS_PERMITIDOS, hostsExternos, sinComentarios, sinLicencias } from "../src/lib/politicaRed";

const raiz = new URL("..", import.meta.url).pathname;
function archivos(dir: string): string[] {
  return readdirSync(dir).flatMap((n) => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? archivos(p) : [p];
  });
}
const revisados = [
  ...archivos(join(raiz, "src")).filter((f) => /\.(astro|ts|tsx|css|mjs|json)$/.test(f)),
  ...archivos(join(raiz, "public")).filter((f) => /\.(svg|html|txt)$/.test(f)),
  join(raiz, "astro.config.mjs"),
];

describe("política de red de astro-sitios", () => {
  it("detecta hosts con y sin protocolo", () => {
    expect(hostsExternos('<script src="//cdn.ejemplo.com/a.js"></script> https://Fonts.googleapis.com/x'))
      .toEqual(["cdn.ejemplo.com", "fonts.googleapis.com"]);
  });
  it("detecta IPs y localhost", () => {
    expect(hostsExternos('fetch("http://127.0.0.1:8000/a") //localhost/b')).toEqual(["127.0.0.1", "localhost"]);
  });
  it("ignora los hosts dentro de comentarios, no los de las reglas", () => {
    const texto = '/*! tailwindcss | https://tailwindcss.com */ a{background:url(https://cdn.x.com/a.png)} <!-- https://y.com -->';
    expect(hostsExternos(sinComentarios(texto))).toEqual(["cdn.x.com"]);
  });
  it("en JS solo quita licencias y no esconde hosts tras un /* dentro de una cadena", () => {
    const js = '/*! lib | https://lib.example.org */ const g="a/*b"; fetch("https://evil.example.com/x"); /* c */';
    expect(hostsExternos(sinLicencias(js))).toEqual(["evil.example.com"]);
  });
  it("no abre hosts que este plan no usa", () => {
    expect(HOSTS_PERMITIDOS.has("challenges.cloudflare.com")).toBe(false);
  });
  it("no carga recursos de terceros fuera de la lista", () => {
    const fuera = new Set<string>();
    for (const f of revisados) {
      for (const h of hostsExternos(readFileSync(f, "utf8"))) {
        if (!HOSTS_PERMITIDOS.has(h)) fuera.add(`${h} en ${f.replace(raiz, "")}`);
      }
    }
    expect([...fuera]).toEqual([]);
  });
  it("no hay secretos ni números de teléfono chilenos en el código", () => {
    for (const f of revisados) {
      const t = readFileSync(f, "utf8");
      expect(t, f).not.toMatch(/(api[_-]?key|secret|token)\s*[:=]\s*["'][^"']{8,}/i);
      expect(t, f).not.toMatch(/\+?56\s?9\s?\d{4}\s?\d{4}/);
    }
  });
});
```

Nota: los SVG de marca traen `xmlns="http://www.w3.org/2000/svg"`; por eso `www.w3.org` está en la lista. Las
fotos de las plantillas se servirán desde el propio sitio: `unsplash.com` no entra.

**Verificación:**

```
bash $S/verificar.sh sitios-astro-scaffold 2 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- politicaRed'
bash $S/verificar.sh sitios-astro-scaffold 2 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-astro-scaffold 2 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

El rojo falla porque `src/lib/politicaRed.ts` aún no existe; el verde muestra `19 passed` (12 + 7).

**Commit:** `git add -- astro-sitios/src/lib/politicaRed.ts astro-sitios/tests/politicaRed.test.ts` y luego `git commit --only -m "…" -- astro-sitios/src/lib/politicaRed.ts astro-sitios/tests/politicaRed.test.ts` (`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero).

## Tarea 3: `config/sitios.php` en `filament-admin`

**Paso 0 (dependencias):** `~/bin/carga-segura composer -- composer install --no-interaction --working-dir=filament-admin`.
Si falla por acceso a `hefesto-laravel-ui` o `hefesto-laravel-shared` (autenticación de GitHub), **no
configures credenciales ni tokens**: escribe `bloqueo.md` con el mensaje de error (sin tokens ni URLs con
credenciales), deja la Tarea 3 sin construir y sigue con la parte Astro de la Tarea 4 (build y `test:dist`).

**Paso 0 bis (medición inicial, antes de escribir nada de la Tarea 3):**
`bash $S/verificar.sh sitios-astro-scaffold 3 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'`.
Este bloque es la **medición inicial**, no el verde de la Tarea 3. Si sale distinto de 0, la primera línea de
`bloqueo.md` lo dice («medición inicial de Pest en rojo antes del plan»), citando el número de línea del bloque en
`verificacion.txt`, y a continuación la lista exacta de tests que ya fallaban antes de este plan
(sin corregirlos: no son parte del alcance). En ese caso el criterio de la suite completa en la Tarea 4 pasa a
ser «ningún test en rojo fuera de esa lista».

**Archivos:** `filament-admin/config/sitios.php` (nuevo), `filament-admin/.env.example` (agregar al final el
bloque literal de abajo, sin tocar lo existente), `/.env.example` de la raíz (índice de todas las variables,
`.env.example:3-14`: agregar al final, precedido de una línea en blanco, el mismo bloque con la cabecera
`# ── Next-IA Sitios (panel) ──` en lugar de `# ── Next-IA Sitios ──`), `filament-admin/tests/Feature/Sitios/ConfiguracionTest.php`
(nuevo).

Contenido exacto de `config/sitios.php` (los valores por omisión **nunca** son secretos). Regla de booleanos:
fallan hacia lo seguro. `env()` de Laravel convierte `true`/`(true)` en `true` y `false`/`(false)` en `false`
y deja cualquier otro texto como cadena; por eso los sandbox solo se apagan con el literal `false` y los
precios solo se publican con el literal `true`:

```php
<?php

return [
    // Compuerta adicional: los precios se publican solo si esta variable es true Y el catálogo marca aprobado_por_cesar.
    'precios_aprobados' => env('SITIOS_PRECIOS_APROBADOS', false) === true,
    'contacto' => [
        'whatsapp_numero' => (string) env('SITIOS_WHATSAPP_NUMERO', ''),
        'telegram_usuario' => (string) env('SITIOS_TELEGRAM_USUARIO', ''),
    ],
    'avisos' => [
        'telegram_bot_token' => (string) env('SITIOS_TELEGRAM_BOT_TOKEN', ''),
        'telegram_chat_id' => (string) env('SITIOS_TELEGRAM_CHAT_ID', ''),
    ],
    'turnstile' => [
        'site_key' => (string) env('SITIOS_TURNSTILE_SITE_KEY', ''),
        'secret' => (string) env('SITIOS_TURNSTILE_SECRET', ''),
        'hosts' => array_values(array_filter(array_map('trim', explode(',', (string) env('SITIOS_TURNSTILE_HOSTS', 'sitios.next-ia.cl'))))),
    ],
    'privacidad' => [
        'ip_hash_key' => (string) env('SITIOS_IP_HASH_KEY', ''),
        'blind_index_key' => (string) env('SITIOS_BLIND_INDEX_KEY', ''),
    ],
    'api' => [
        'origenes' => array_values(array_filter(array_map('trim', explode(',', (string) env('SITIOS_API_ORIGENES', 'https://sitios.next-ia.cl'))))),
    ],
    'flow' => [
        'api_key' => (string) env('SITIOS_FLOW_API_KEY', ''),
        'secret_key' => (string) env('SITIOS_FLOW_SECRET_KEY', ''),
        'sandbox' => env('SITIOS_FLOW_SANDBOX', true) !== false,
    ],
    'namecheap' => [
        'api_user' => (string) env('SITIOS_NAMECHEAP_API_USER', ''),
        'api_key' => (string) env('SITIOS_NAMECHEAP_API_KEY', ''),
        'client_ip' => (string) env('SITIOS_NAMECHEAP_CLIENT_IP', ''),
        'sandbox' => env('SITIOS_NAMECHEAP_SANDBOX', true) !== false,
    ],
    'dominios' => [
        'tlds' => ['cl', 'com', 'net', 'org'],
        'costos' => [
            'cl' => (int) env('SITIOS_COSTO_CL', 0),
            'com' => (int) env('SITIOS_COSTO_COM', 0),
            'net' => (int) env('SITIOS_COSTO_NET', 0),
            'org' => (int) env('SITIOS_COSTO_ORG', 0),
        ],
    ],
];
```

Bloque literal que se agrega al final de `filament-admin/.env.example` (precedido de una línea en blanco):

```
# ── Next-IA Sitios ──
# Precios: solo el literal true los publica; cualquier otro valor los mantiene ocultos.
# Compuerta adicional: se publican solo si esta variable es true Y el catálogo marca aprobado_por_cesar.
SITIOS_PRECIOS_APROBADOS=false
# Contacto público. Lo completa César; vacío = no se muestra.
SITIOS_WHATSAPP_NUMERO=
SITIOS_TELEGRAM_USUARIO=
# Avisos internos por Telegram. El token es secreto.
SITIOS_TELEGRAM_BOT_TOKEN=
SITIOS_TELEGRAM_CHAT_ID=
# Turnstile (lo usa sitios-contacto-seguro). El secret es secreto.
SITIOS_TURNSTILE_SITE_KEY=
SITIOS_TURNSTILE_SECRET=
SITIOS_TURNSTILE_HOSTS=sitios.next-ia.cl
# Claves de pseudonimización (Ley 21.719). Secretas.
SITIOS_IP_HASH_KEY=
SITIOS_BLIND_INDEX_KEY=
# Orígenes permitidos para la API de Sitios, separados por coma.
SITIOS_API_ORIGENES=https://sitios.next-ia.cl
# Flow. Sandbox: solo el literal false sale del sandbox; vacío, 0, off o cualquier otro valor siguen en sandbox.
SITIOS_FLOW_API_KEY=
SITIOS_FLOW_SECRET_KEY=
SITIOS_FLOW_SANDBOX=true
# Namecheap. Misma regla de sandbox que Flow.
SITIOS_NAMECHEAP_API_USER=
SITIOS_NAMECHEAP_API_KEY=
SITIOS_NAMECHEAP_CLIENT_IP=
SITIOS_NAMECHEAP_SANDBOX=true
# Costo de cada TLD en CLP. Lo fija César; 0 = sin costo aprobado.
SITIOS_COSTO_CL=0
SITIOS_COSTO_COM=0
SITIOS_COSTO_NET=0
SITIOS_COSTO_ORG=0
```

**Test (primero):** `filament-admin/tests/Feature/Sitios/ConfiguracionTest.php`. Evalúa el archivo de
configuración con **todas** las variables `SITIOS_*` que usa borradas, para no depender del `.env` local:

```php
<?php

/** @return list<string> Las variables SITIOS_* que lee config/sitios.php. */
function nombresSitios(): array
{
    preg_match_all("/env\('(SITIOS_[A-Z_]+)'/", (string) file_get_contents(base_path('config/sitios.php')), $m);

    return array_values(array_unique($m[1]));
}

/**
 * Evalúa config/sitios.php con las variables SITIOS_* dadas y el resto borradas.
 *
 * @param  array<string, string>  $entorno
 * @return array<string, mixed>
 */
function configSitios(array $entorno = []): array
{
    $antes = [];
    foreach (nombresSitios() as $n) {
        $antes[$n] = [$_ENV[$n] ?? null, $_SERVER[$n] ?? null, getenv($n)];
        unset($_ENV[$n], $_SERVER[$n]);
        putenv($n);
    }
    foreach ($entorno as $n => $v) {
        $_ENV[$n] = $_SERVER[$n] = $v;
        putenv("{$n}={$v}");
    }
    try {
        return require base_path('config/sitios.php');
    } finally {
        foreach ($antes as $n => [$env, $server, $get]) {
            unset($_ENV[$n], $_SERVER[$n]);
            putenv($n);
            if ($env !== null) {
                $_ENV[$n] = $env;
            }
            if ($server !== null) {
                $_SERVER[$n] = $server;
            }
            if ($get !== false) {
                putenv("{$n}={$get}");
            }
        }
    }
}

it('trae la configuración de Sitios sin secretos por omisión', function (): void {
    expect(nombresSitios())->toHaveCount(22);
    $c = configSitios();
    expect($c['precios_aprobados'])->toBeFalse()
        ->and($c['turnstile']['secret'])->toBe('')
        ->and($c['flow']['api_key'])->toBe('')
        ->and($c['flow']['secret_key'])->toBe('')
        ->and($c['flow']['sandbox'])->toBeTrue()
        ->and($c['namecheap']['api_key'])->toBe('')
        ->and($c['namecheap']['sandbox'])->toBeTrue()
        ->and($c['avisos']['telegram_bot_token'])->toBe('')
        ->and($c['privacidad']['ip_hash_key'])->toBe('')
        ->and($c['privacidad']['blind_index_key'])->toBe('')
        ->and($c['contacto']['whatsapp_numero'])->toBe('')
        ->and($c['api']['origenes'])->toBe(['https://sitios.next-ia.cl'])
        ->and($c['turnstile']['hosts'])->toBe(['sitios.next-ia.cl'])
        ->and($c['dominios']['tlds'])->toBe(['cl', 'com', 'net', 'org'])
        ->and($c['dominios']['costos'])->toBe(['cl' => 0, 'com' => 0, 'net' => 0, 'org' => 0]);
});

it('un sandbox vacío, 0 o inválido sigue en sandbox; solo false lo apaga', function (): void {
    expect(configSitios(['SITIOS_FLOW_SANDBOX' => ''])['flow']['sandbox'])->toBeTrue()
        ->and(configSitios(['SITIOS_FLOW_SANDBOX' => '0'])['flow']['sandbox'])->toBeTrue()
        ->and(configSitios(['SITIOS_FLOW_SANDBOX' => 'off'])['flow']['sandbox'])->toBeTrue()
        ->and(configSitios(['SITIOS_NAMECHEAP_SANDBOX' => 'quizás'])['namecheap']['sandbox'])->toBeTrue()
        ->and(configSitios(['SITIOS_FLOW_SANDBOX' => 'false'])['flow']['sandbox'])->toBeFalse()
        ->and(configSitios(['SITIOS_NAMECHEAP_SANDBOX' => 'false'])['namecheap']['sandbox'])->toBeFalse();
});

it('los precios solo se publican con el literal true', function (): void {
    expect(configSitios(['SITIOS_PRECIOS_APROBADOS' => '1'])['precios_aprobados'])->toBeFalse()
        ->and(configSitios(['SITIOS_PRECIOS_APROBADOS' => 'yes'])['precios_aprobados'])->toBeFalse()
        ->and(configSitios(['SITIOS_PRECIOS_APROBADOS' => ''])['precios_aprobados'])->toBeFalse()
        ->and(configSitios(['SITIOS_PRECIOS_APROBADOS' => 'true'])['precios_aprobados'])->toBeTrue();
});

it('limpia espacios y vacíos en las listas', function (): void {
    expect(configSitios(['SITIOS_API_ORIGENES' => ' https://a.test , ,https://b.test '])['api']['origenes'])
        ->toBe(['https://a.test', 'https://b.test']);
});

it('documenta todas las variables de Sitios en .env.example con valores seguros', function (): void {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));
    foreach (nombresSitios() as $v) {
        expect($ejemplo)->toMatch('/^'.$v.'=/m');
    }
    foreach (['SITIOS_TURNSTILE_SECRET', 'SITIOS_FLOW_API_KEY', 'SITIOS_FLOW_SECRET_KEY', 'SITIOS_NAMECHEAP_API_KEY',
        'SITIOS_TELEGRAM_BOT_TOKEN', 'SITIOS_IP_HASH_KEY', 'SITIOS_BLIND_INDEX_KEY', 'SITIOS_WHATSAPP_NUMERO'] as $v) {
        expect($ejemplo)->toMatch('/^'.$v.'=$/m');
    }
    expect($ejemplo)->toMatch('/^SITIOS_FLOW_SANDBOX=true$/m')
        ->and($ejemplo)->toMatch('/^SITIOS_NAMECHEAP_SANDBOX=true$/m')
        ->and($ejemplo)->toMatch('/^SITIOS_PRECIOS_APROBADOS=false$/m')
        ->and($ejemplo)->toMatch('/^SITIOS_COSTO_CL=0$/m');
});
```

**Verificación** (en este orden, después del paso 0):

```
bash $S/verificar.sh sitios-astro-scaffold 3 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/ConfiguracionTest.php"'
bash $S/verificar.sh sitios-astro-scaffold 3 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/ConfiguracionTest.php"'
bash $S/verificar.sh sitios-astro-scaffold 3 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-astro-scaffold/base.txt) && test -n "$B" && N=$(git show "$B":filament-admin/.env.example | wc -c) && cmp -s <(git show "$B":filament-admin/.env.example) <(head -c "$N" filament-admin/.env.example)'
bash $S/verificar.sh sitios-astro-scaffold 3 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-astro-scaffold/base.txt) && test -n "$B" && N=$(git show "$B":.env.example | wc -c) && cmp -s <(git show "$B":.env.example) <(head -c "$N" .env.example) && grep -q "^SITIOS_FLOW_SANDBOX=true$" .env.example'
bash $S/verificar.sh sitios-astro-scaffold 3 '~/bin/carga-segura phpstan -- bash -c "cd filament-admin && vendor/bin/phpstan analyse --memory-limit=1G --no-progress"'
```

El rojo falla porque `config/sitios.php` aún no existe (el test ya escrito, el archivo de configuración no);
el verde muestra `5 passed`; el tercer comando comprueba, byte a byte, que el `.env.example`
de la base es prefijo exacto del nuevo (no se borró ni cambió ninguna línea, tampoco las vacías); el cuarto
hace lo mismo con el `.env.example` de la raíz y confirma que el bloque llegó.

**Criterios de aceptación:** los 5 tests pasan; PHPStan nivel 8 sale en 0 sin agregar `ignoreErrors`;
los dos `.env.example` solo crecen al final.

**Commit:** `git add -- filament-admin/config/sitios.php filament-admin/.env.example filament-admin/tests/Feature/Sitios/ConfiguracionTest.php .env.example` y luego `git commit --only -m "…" -- filament-admin/config/sitios.php filament-admin/.env.example filament-admin/tests/Feature/Sitios/ConfiguracionTest.php .env.example` (`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero).

## Tarea 4: build, política de red sobre lo publicado, suite completa y estado

**Orden:** primero se escriben `vitest.dist.config.ts` y `tests/redPublicada.dist.ts`; después el rojo (que
borra un `dist/` viejo, salida de build ignorada por git y propia de este plan); después el build y el verde.

**Archivos:**

- `astro-sitios/vitest.dist.config.ts` (nuevo): como `vitest.config.ts` pero con `include: ["tests/**/*.dist.ts"]`.
- `astro-sitios/tests/redPublicada.dist.ts` (nuevo; no lo recoge `npm test`, sí `npm run test:dist`, y lo
  revisa el typecheck porque cae en `tests/**/*.ts`):

```ts
import { describe, expect, it } from "vitest";
import { existsSync, readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";
import { HOSTS_PERMITIDOS, hostsExternos, sinComentarios, sinLicencias } from "../src/lib/politicaRed";

const dist = join(new URL("..", import.meta.url).pathname, "dist");
function archivos(dir: string): string[] {
  return readdirSync(dir).flatMap((n) => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? archivos(p) : [p];
  });
}

describe("lo publicado en dist/ no pide nada a terceros", () => {
  it("el build existe", () => {
    expect(existsSync(join(dist, "index.html"))).toBe(true);
  });
  it("html, css y js sin hosts fuera de la lista", () => {
    const publicados = existsSync(dist) ? archivos(dist).filter((f) => /\.(html|css|js)$/.test(f)) : [];
    expect(publicados.length).toBeGreaterThan(0);
    const fuera = new Set<string>();
    for (const f of publicados) {
      const t = readFileSync(f, "utf8");
      for (const h of hostsExternos(f.endsWith(".js") ? sinLicencias(t) : sinComentarios(t))) {
        if (!HOSTS_PERMITIDOS.has(h)) fuera.add(`${h} en ${f.replace(dist, "dist")}`);
      }
    }
    expect([...fuera]).toEqual([]);
  });
  it("el pie llega al HTML publicado", () => {
    expect(readFileSync(join(dist, "index.html"), "utf8")).toContain("Una plataforma de Hefesto");
  });
  it("el HTML publicado trae idioma, modo oscuro y canónica absoluta con barra final", () => {
    const html = readFileSync(join(dist, "index.html"), "utf8");
    expect(html).toMatch(/<html lang="es" class="dark"/);
    expect(html).toMatch(/<link rel="canonical" href="https:\/\/sitios\.next-ia\.cl\/"/);
  });
});
```

- `docs/ESTADO.md`: agregar al final, precedido de una línea en blanco, exactamente:

```
## Next-IA Sitios (en construcción, rama feature/next-ia-sitios)

- `astro-sitios/`: andamiaje listo (tokens, layout, cabecera, pie, política de red); páginas pendientes del plan `sitios-catalogo-y-paginas`.
- `filament-admin/config/sitios.php`: creado, con secretos vacíos y sandbox por omisión.
- Pendiente sin slug: `scripts/contrast.mjs`, `politica-red.mjs` y `politica-secretos.mjs` (spec §15, fase 0); la Tarea 2 de `sitios-astro-scaffold` cubre solo la lista de hosts y el grep de secretos.
```

  Si la Tarea 3 quedó bloqueada por el paso 0, la segunda viñeta dice en cambio
  «`filament-admin/config/sitios.php`: pendiente (dependencias privadas de Composer, ver bloqueo.md).».

**Verificación** (en este orden):

```
bash $S/verificar.sh sitios-astro-scaffold 4 --rojo 'rm -rf astro-sitios/dist && ~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-astro-scaffold 4 'env -u PUBLIC_SITE_URL ~/bin/carga-segura astro -- npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-astro-scaffold 4 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-astro-scaffold 4 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
bash $S/verificar.sh sitios-astro-scaffold 4 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
```

El rojo falla porque `dist/` todavía no existe (primer build del plan); después del build, `test:dist`
muestra `4 passed`. El último comando se omite solo si la Tarea 3 quedó bloqueada (y se dice en `bloqueo.md`).

**Verificación en vivo de la UI** (`CLAUDE.md` §2, captura → corregir → captura): con el build hecho,
levantar el preview solo en loopback, en su propio grupo de procesos:
`setsid npx --prefix astro-sitios astro preview --host 127.0.0.1 --port 4329 >/tmp/sitios-preview.log 2>&1 & echo $! >/tmp/sitios-preview.pid`
y, si el constructor tiene navegador (MCP
`playwright` o `chrome-devtools`), capturas de `/` a 360 px y a 1280 px guardadas en
`.superpowers/minimax/sitios-astro-scaffold/capturas/` (no se commitean) y un recorrido con Tab: el skip-link se
ve al recibir foco y el foco pasa visible por los 6 enlaces de la cabecera y los 2 del pie. Si no tiene
navegador, lo escribe en `bloqueo.md` como «verificación en vivo pendiente para el arquitecto»; nunca se da
por cubierta en silencio. Al terminar, `kill -- -"$(cat /tmp/sitios-preview.pid)"` (el grupo de ese PID; nunca `pkill -f`).

**Criterios:** el build termina en 0 (incluye `astro check`); `test:dist` y el typecheck pasan; la suite
completa de `filament-admin` queda verde (los tests existentes de Next-IA no se rompen), o, si el paso 0 bis
registró fallos previos en `bloqueo.md`, ningún test en rojo fuera de esa lista.

**Commit:** `git add -- astro-sitios/vitest.dist.config.ts astro-sitios/tests/redPublicada.dist.ts docs/ESTADO.md` y luego `git commit --only -m "…" -- astro-sitios/vitest.dist.config.ts astro-sitios/tests/redPublicada.dist.ts docs/ESTADO.md` (`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero).

## Verificación final

```
bash $S/verificar.sh sitios-astro-scaffold final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-astro-scaffold/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-astro-scaffold final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-astro-scaffold/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD | grep -vE "^(astro-sitios/|filament-admin/config/sitios\.php$|filament-admin/\.env\.example$|filament-admin/tests/Feature/Sitios/|docs/ESTADO\.md$|\.env\.example$|\.superpowers/)")"'
bash $S/verificar.sh sitios-astro-scaffold final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-astro-scaffold/base.txt)" .'
bash $S/verificar.sh sitios-astro-scaffold final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-astro-scaffold/base.txt)" .'
```

Los dos escáneres analizan por omisión **solo el diff contra `--base`** (sin `--todo`; ver `--help`), así que
`node_modules/`, `vendor/` y `dist/` (ignorados por git) no entran. Un hallazgo que señale código de terceros va
a `bloqueo.md` y no se corrige.

## Respuesta a la crítica

Ronda 2, punto por punto:

1. **Aceptada.** `filter_var('', …)` da `false`; los sandbox pasan a `env(…, true) !== false` y los precios a
   `env(…, false) === true` (simétrico: solo el literal abre). Tests con `''`, `0`, `off`, `quizás`, `1`, `yes`.
2. **Aceptada.** PHPStan nivel 8 en la Tarea 3, criterio de aceptación sin `ignoreErrors`.
3. **Aceptada.** Rojo antes del verde en la Tarea 3.
4. **Aceptada.** `composer install` es el paso 0 de la Tarea 3, con bloqueo sin credenciales.
5. **Aceptada.** Bloque literal completo; el test recorre todas las `SITIOS_*` de `config/sitios.php` (22).
   El número de WhatsApp queda vacío no por secreto sino porque el plan no puede inventar datos de contacto
   (preámbulo, «No inventar»); lo completa César.
6. **Aceptada.** Orden de pasos fijo en la Tarea 1; el rojo se corre con las dependencias ya instaladas.
7. **Aceptada.** Rangos exactos por sección y lista de excluidos; además, el lock semilla de `astro-front` fija
   las mismas versiones resueltas.
8. **Aceptada con otra forma.** El comando `grep` propuesto fallaría con un comentario de licencia como
   `/*! tailwindcss … | https://tailwindcss.com */`, que no es una petición. En su lugar, `test:dist` aplica la
   misma lista `HOSTS_PERMITIDOS` sobre `dist/` después de quitar comentarios, con `sinComentarios` probado por
   su propio test en la Tarea 2 (un solo lugar para la lista, sin duplicarla en un comando de shell).
9. **Aceptada.** `challenges.cloudflare.com` fuera; un test lo afirma.
10. **Aceptada.** Tests de cabecera (nav, alt, cinco `href` con `min-h-[44px]`), skip-link como primer hijo del
    `<body>`, `site`/`trailingSlash`/`output` y enlaces legales. Conteos: 12 en la Tarea 1, 19 tras la Tarea 2 (ronda 4)
    (la Tarea 2 suma dos tests más que los pedidos: `sinComentarios` y la ausencia de Turnstile).
11. **Aceptada.** Sin fixture; el test lee el blob del commit base con `execFileSync("git", ["show", …])`.
12. **Aceptada.** Ver Fuera de alcance.
13. **Aceptada.** Sin vídeos. La spec se contradice: §4 lista «copias … del vídeo del hero» y la antimeta A4
    prohíbe «tomar … los videos … de Next-IA». En un andamiaje sin hero, A4 manda; el plan que haga el hero
    decide con César (ver Fuera de alcance).
14. **Aceptada.** `docs/ESTADO.md` en la Tarea 4.
15. **Aceptada.** `configSitios()` limpia todas las `SITIOS_*` extraídas del archivo y el primer test afirma
    los secretos vacíos.

Ronda 3, punto por punto (todas aceptadas):

1. `alt="Next-IA, Powered by Hefesto"`; el test admite Hefesto en `Cabecera.astro` solo una vez (ese `alt`).
2. Logo `width="320" height="88" class="h-10 w-auto"`; la insignia «Sitios» va dentro del enlace a `/`.
3. Cabecera con `flex-wrap`, navegación visible en móvil, con test.
4. Verificación en vivo al cierre de la Tarea 4, o pendiente declarado en `bloqueo.md`.
5. El rojo de la Tarea 4 borra el `dist/` viejo y el orden de escritura queda explícito.
6. El bucle incluye `/`; test de la insignia; test de `lang`, `class="dark"` y canónica en `dist/index.html`.
7. Quitado el test de `nextia`: la verificación final de alcance (punto 9) prueba que `config/nextia.php` no
   cambia. La Tarea 3 queda en `5 passed`.
8. Comprobación de que `.env.example` no pierde ni cambia líneas.
9. Verificación final de alcance del diff.
10. `sinLicencias` para `.js`, con test del caso `"a/*b"`; `sinComentarios` solo para `.css` y `.html`.

Ronda 4, punto por punto:

1. **Aceptada.** `git add -- <rutas>` antes de cada `git commit --only`; en la Tarea 1, comprobación de que
   `node_modules/`, `dist/` y `.astro/` no aparecen.
2. **Aceptada.** `<header>` y `<footer>` como raíces, con tests; `<main id="contenido" tabindex="-1">` con test.
3. **Aceptada.** Los cinco enlaces de navegación se buscan dentro del bloque `<nav>`; el de `/` en la cabecera.
4. **Aceptada.** Medición inicial de la suite de Pest (paso 0 bis) y criterio relativo a ella.
5. **Falsa en parte.** Los escáneres analizan por omisión solo el diff git (`--todo` es lo que abre el repo
   completo), y `node_modules/`, `vendor/` y `dist/` están ignorados. Se agrega `--base` explícito con la base
   sellada, porque el repo no tiene remoto del que inferirla, y la regla de que un hallazgo en terceros va a
   `bloqueo.md`.
6. **Aceptada.** El regex detecta IPv4, IPv6 entre corchetes y `localhost`; la Tarea 2 queda en `19 passed`.
7. **Aceptada.** Línea explícita en el Diagnóstico sobre A4.
8. **Aceptada.** Comparación byte a byte del prefijo con `cmp` (sin archivos temporales).

Ronda 5, punto por punto (todas aceptadas, incorporadas antes del sellado forzado):

1. Scripts de política: pendientes sin slug, registrados en `docs/ESTADO.md` y en Fuera de alcance.
2. `site` desde `PUBLIC_SITE_URL` con valor por omisión, `astro-sitios/.env.example`, test y build con
   `env -u PUBLIC_SITE_URL`.
3. Las dos compuertas de precios se combinan en «y»: Diagnóstico, comentario en `config/sitios.php` y `.env.example`.
4. El bloque se agrega también al `/.env.example` de la raíz, con su comprobación de prefijo y el alcance.
5. El test comprueba que la insignia y el logo están dentro del mismo enlace a `/`.
6. Título y descripción de `index.astro` fijados, sin Hefesto.
7. Preview con `setsid`, en `127.0.0.1:4329`, y `kill` al grupo.
8. La medición inicial se rotula como tal en `bloqueo.md`.
9. Marcador `[PENDIENTE CÉSAR: razón social, RUT y domicilio]` en el pie, con test.
10. Línea del `.skip-link` corregida; nota de `react.dev` en Fuera de alcance.

## Fuera de alcance

- Cualquier archivo de `astro-front/`, y de `docs/` salvo `docs/ESTADO.md` en la Tarea 4.
- Contenido de páginas (lo hace `sitios-catalogo-y-paginas`). **Los enlaces de la cabecera y el pie
  (`/plantillas/`, `/dominio/`, `/estudio/`, `/cotizar/`, `/legal/terminos/`, `/legal/privacidad/`) apuntan a
  páginas que crea `sitios-catalogo-y-paginas`; hasta entonces dan 404 en local.** No es un defecto de este
  plan y el constructor no crea esas páginas.
- Turnstile, su host `challenges.cloudflare.com` y su CSP (lo hace `sitios-contacto-seguro`).
- Vídeos del hero (`hero-loop.*`, `hero-poster.webp`): ningún componente de este plan los usa y la antimeta A4
  los prohíbe; lo decide César en el plan del hero.
- `scripts/contrast.mjs`, `scripts/politica-red.mjs` y `scripts/politica-secretos.mjs` (spec §4 y §15, fase 0)
  y el script `contrast` del `package.json`. **Quedan pendientes sin slug**: la spec los asigna a esta fase,
  pero portarlos (≈690 líneas de `astro-front/scripts/` con sus tests) excede este andamiaje. La Tarea 2 cubre
  solo la lista de hosts y el grep de secretos; `docs/ESTADO.md` lo registra. Decide César a qué plan van.
- `react.dev` en `HOSTS_PERMITIDOS`: React 19 en producción incluye `https://react.dev/errors/` en el bundle, así
  que el primer plan que hidrate una isla React tendrá que admitir ese host (es un texto de error, no una
  petición) o `test:dist` fallará.
- Despliegue, DNS de `sitios.next-ia.cl`, push, PR y merge.

## Sellado forzado (César, 10-dic)

Ronda 5 de 5. Las diez objeciones de la última crítica (ronda 5) se incorporaron en este cuerpo (ver «Respuesta a
la crítica», ronda 5), pero no pasaron por una sexta crítica porque el tope es de 5 rondas. Ninguna era mayor:
eran tests más finos, comentarios, una línea citada mal y decisiones de alcance. Lo que sigue sin resolver,
por decisión explícita y no por olvido:

- Los scripts `contrast.mjs`, `politica-red.mjs` y `politica-secretos.mjs` (spec §15, fase 0) quedan sin plan
  dueño. Es una decisión de alcance que toma César; queda registrada en `docs/ESTADO.md`.
- La opción `--base` de `red-team-fuzzer` y `universal-pattern-detector` la comprobó el arquitecto con `--help`;
  el crítico no encontró los binarios y la dejó «no verificada», sin objetarla.

PLAN_LISTO
