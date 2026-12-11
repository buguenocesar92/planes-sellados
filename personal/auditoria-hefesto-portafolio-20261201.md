# Auditoría portafolio (1-dic-2026)

Rama y commit auditados: `origin/main` @ `d5b123c` («fix(deps): astro 7.4.12 (GHSA-mh32-jxcr-mh9f) y deploy.yml válido (#5)»); no existe `develop` ni `master` en el remoto. Worktree: `~/ai-worktrees/auditoria-20261201/portafolio`.
· Stack: Astro 7.4 en salida estática (`output: 'static'`) + React 19 en islas + Tailwind 4 + GSAP; despliegue a GitHub Pages y Cloudflare Pages por GitHub Actions.
· Qué hace: sitio personal bilingüe (portafolio/«dossier» de ingeniería) con casos de estudio que vienen de un CMS en tiempo de compilación o, si falla, de Markdown local.
· Toca: auth no (sitio estático, sin sesión ni formularios) / cobro no / datos personales no (solo los del propio autor).

Alcance leído: `package.json`, `astro.config.mjs`, `.env.example`, `public/_headers`, los tres workflows de `.github/workflows/`, `src/lib/cms.ts`, `src/pages/cases/[slug].astro`, `src/pages/index.astro`, `src/components/Landing.astro`, `src/components/SEO.astro`, `src/layouts/BaseLayout.astro`, `src/lib/motion/index.ts` y `effects.ts` (parcial), CSS de foco/movimiento/contraste en `src/styles/*.css`. Gitleaks sobre 88 commits: sin secretos. Comparación rápida con `origin/feature/contenido-firmado` (sin fusionar) para saber qué ya está en camino.
· No se leyó: `src/data/dossier.ts` en detalle, componentes React de `infrastructure/` (no se montan desde ninguna página en `main`), `scripts/*.mjs`, `docs/`, `shadcn-tailwind.css` completo. Nada se verificó en navegador; contrastes calculados a mano desde los colores del CSS.

## Hallazgos

### [MEDIA] F1 El HTML del CMS se inyecta sin sanear en la página del caso y el JSON-LD permite salir del `<script>`
- Categoría: seguridad (XSS almacenado en el sitio público)
- Dónde: `src/lib/cms.ts:52` (`html = raw.body_html` sin sanear) → `src/pages/cases/[slug].astro:35` (`<Fragment set:html={c.html} />`); `src/lib/cms.ts:50,60` (`title`/`summary` del CMS) → `src/pages/cases/[slug].astro:19-20` → `src/components/SEO.astro:31-41,82` (`<script type="application/ld+json" set:html={JSON.stringify(jsonLd)} />`: `JSON.stringify` no escapa `</script>`). Además `public/_headers` no define `Content-Security-Policy`, así que no hay segunda barrera.
- Vector: quien pueda escribir en el CMS (cuenta del panel, token `write:cms`, o quien intercepte la respuesta: `cms.ts:76` acepta cualquier `FILAMENT_API_URL`, incluso `http://`, y no verifica firma) publica un caso con `body_html` `<img src=x onerror=…>` o un título `</script><script>…</script>`; tras el siguiente build, todo visitante de `cesarbugueno.dev/cases/<slug>/` ejecuta ese JS en el origen del sitio (defacement, redirección o phishing con la identidad del autor). No hay sesión ni cookies que robar, de ahí MEDIA y no ALTA. Hoy está latente: el contrato que espera `cms.ts` (`title`, `body_html`, `published_at`) no coincide con lo que entrega `portafolio-backend` (instantánea firmada con `titulo{es,en}` y `cuerpo` Markdown), así que en la práctica se usa el respaldo local; el riesgo aparece al conectar cualquier CMS a ese contrato. La rama `feature/contenido-firmado` ya cambia el JSON-LD a `serializarJsonLd()` y añade verificación de firma, pero sigue usando `set:html={c.html}` en `src/components/CasePage.astro:30`.
- Test que lo reproduce (vitest + Astro Container API):
  ```ts
  import { experimental_AstroContainer as AstroContainer } from 'astro/container';
  import { expect, test, vi } from 'vitest';
  import Pagina from '../src/pages/cases/[slug].astro';

  test('el contenido del CMS no inyecta HTML activo', async () => {
    const c = { slug: 'x', lang: 'es', category: 'g', criticality: 'low', stack: [], readingMinutes: 1,
      publishedAt: '2026-01-01', source: 'cms',
      title: 'T</script><script>window.pwn=1</script>',
      summary: 's', html: '<img src=x onerror="window.pwn=1"><p>ok</p>' };
    const html = await (await AstroContainer.create()).renderToString(Pagina, { props: { c } });
    expect(html).not.toMatch(/onerror=/i);                 // hoy: falla
    expect(html).not.toContain('</script><script>');       // hoy: falla
  });
  ```
- Arreglo sugerido: no aceptar HTML del CMS: recibir Markdown y renderizarlo en el build con un saneador de lista blanca (p. ej. `rehype-sanitize`), escapar `<`, `>` y `&` como `<…` en el JSON-LD, exigir `https:` y firma verificada (lo de la rama), y añadir una CSP con `script-src 'self'` en `public/_headers`.

### [BAJA] F2 Sin `Content-Security-Policy` en el sitio publicado
- Categoría: seguridad (endurecimiento)
- Dónde: `public/_headers:1-6` (trae X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy y HSTS, pero no CSP).
- Vector: cualquier inyección futura (F1 u otra) ejecuta sin restricción; el sitio no carga terceros, así que una política estricta no rompe nada.
- Test que lo reproduce (vitest):
  ```ts
  import { readFileSync } from 'node:fs';
  import { test, expect } from 'vitest';
  test('_headers declara una CSP sin unsafe-inline en script-src', () => {
    const h = readFileSync('public/_headers', 'utf8');
    expect(h).toMatch(/Content-Security-Policy:.*script-src 'self'/);   // hoy: falla
  });
  ```
- Arreglo sugerido: `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; object-src 'none'; base-uri 'none'; frame-ancestors 'none'` (ajustar si Astro inyecta scripts inline: usar `experimental.csp` de Astro o hashes). Nota: `_headers` solo lo aplica Cloudflare Pages; GitHub Pages ignora el archivo, así que la copia de GitHub Pages tampoco tiene HSTS ni X-Frame-Options.

### [BAJA] F3 Las acciones de terceros en los workflows no están fijadas por SHA
- Categoría: seguridad (cadena de suministro de CI)
- Dónde: `.github/workflows/deploy.yml:23,24,36,48,62` (`actions/checkout@v4`, `setup-node@v4`, `upload-pages-artifact@v4`, `cloudflare/wrangler-action@v3`, `deploy-pages@v4`); igual en `quality.yml` y `dossier-preview.yml`. En `deploy.yml:33-34` el `FILAMENT_API_TOKEN` está en el entorno de `npm run build`, que ejecuta código de todas las dependencias.
- Vector: un tag movido en una acción de terceros (`wrangler-action` recibe `CLOUDFLARE_API_TOKEN`) exfiltra el token de Cloudflare o publica otro sitio; requiere comprometer al tercero.
- Test que lo reproduce (vitest):
  ```ts
  import { readFileSync, readdirSync } from 'node:fs';
  import { test, expect } from 'vitest';
  test('toda acción de terceros va fijada por SHA', () => {
    for (const f of readdirSync('.github/workflows')) {
      const usos = [...readFileSync(`.github/workflows/${f}`, 'utf8').matchAll(/uses:\s*([^\s#]+)/g)].map(m => m[1]);
      for (const u of usos) expect(u, `${f}: ${u}`).toMatch(/@[0-9a-f]{40}$/);   // hoy: falla
    }
  });
  ```
- Arreglo sugerido: fijar por SHA completo con comentario de versión y dejar que Dependabot (silenciado) proponga los bumps.

### [BAJA] A1 Metadatos de la página de caso por debajo de 4,5:1 y enlace de salto en inglés en páginas en español
- Categoría: accesibilidad (WCAG 1.4.3, 3.1.2). Calculado desde el CSS, no verificado en navegador.
- Dónde: `src/pages/cases/[slug].astro:26` (`text-xs text-slate-500` = `#64748b` sobre `#090a0f` de `src/styles/global.css:142` ≈ 4,2:1 en texto de 12 px); `src/layouts/BaseLayout.astro:34-38` («Skip to content» fijo, sin `lang` aunque `<html lang>` sea `es-CL`).
- Vector: la categoría, criticidad y tiempo de lectura de cada caso quedan bajo el mínimo para baja visión; un lector de pantalla en español pronuncia mal el enlace de salto.
- Test que lo reproduce (Playwright + axe):
  ```ts
  import AxeBuilder from '@axe-core/playwright';
  test('página de caso sin violaciones de contraste', async ({ page }) => {
    await page.goto('/cases/aislamiento-docker-rootless/');
    const r = await new AxeBuilder({ page }).withTags(['wcag2aa']).analyze();
    expect(r.violations.filter(v => v.id === 'color-contrast')).toEqual([]);   // hoy: falla
  });
  ```
- Arreglo sugerido: `text-slate-400` (`#94a3b8`, ≈ 7:1) para esos metadatos; traducir el enlace de salto con `ui[lang]`.

## Rendimiento
Sin hallazgos con impacto. Sitio estático, sin imágenes de contenido (no hay riesgo de CLS por `<img>` sin dimensiones), GSAP se carga dinámicamente solo cuando una sección animable entra en pantalla y nunca con `prefers-reduced-motion: reduce` (`src/lib/motion/index.ts:10`). `three` y `@types/three` siguen en `package.json` aunque `InfrastructureExperience` no se monta desde ninguna página: no entran al bundle, pero son peso de instalación y superficie de dependencias (candidato a quitar).

## Por confirmar
- **Slug del CMS como ruta de salida.** `getStaticPaths` (`src/pages/cases/[slug].astro:6-9`) usa `c.slug` del CMS sin validar. Si un slug trae `../` o `/`, no está comprobado qué hace Astro al escribir `dist/`. El backend restringe slugs a `[a-z0-9-]`, pero el front no debería confiar en eso: validar con `/^[a-z0-9]+(-[a-z0-9]+)*$/`.
- **Foco visible en la página de caso.** Fuera de `.dossier` solo rige `outline-ring/50` (`src/styles/global.css:124`: esmeralda al 50 %) sobre el estilo nativo del navegador. Hay que medirlo en el navegador para ver si llega a 3:1.
- **Contador de filtros fijo.** `counts` en `src/components/Landing.astro:16` está escrito a mano (`platform:2, security:2, infra:1`) mientras `categoryOf` se calcula. Si cambian los proyectos, el número que se anuncia por `aria-live` deja de coincidir con lo filtrado.
- **Contrato con portafolio-backend.** `cms.ts` espera `title`/`body_html`/`published_at` y el backend exporta otra forma (bilingüe, Markdown, firmada). La integración real vive en `feature/contenido-firmado` y no se auditó a fondo.

## Lo que está bien (breve)
- Salida 100 % estática: sin servidor, sesión, formularios ni datos de visitantes. Tampoco hay analítica de terceros ni fuentes remotas (fuentes con `@fontsource`, servidas desde el propio sitio).
- Enlaces externos con `rel="noopener noreferrer"`. El token del CMS no lleva prefijo `PUBLIC_` y `quality.yml` revisa que no quede en `dist/`. Los permisos de los workflows son mínimos (`contents: read`; `pages`/`id-token` solo en deploy) y no hay `pull_request_target`.
- Accesibilidad bien encaminada en la portada: enlace de salto, `aria-labelledby` por sección, navegación móvil con `<details>` (teclado nativo), filtros con `aria-pressed` y conteo con `aria-live`, foco visible de 3 px en `.dossier`, y movimiento desactivado con `prefers-reduced-motion`.
- Sin secretos en el árbol ni en el historial (gitleaks, 88 commits).
