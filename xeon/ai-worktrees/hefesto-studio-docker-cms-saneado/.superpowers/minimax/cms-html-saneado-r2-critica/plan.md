## Datos de cliente: no

Copia literal del plan sellado `cms-html-saneado-r2` (sellado sin crítica externa el 2-dic); se critica post hoc, sin re-sellar.

# Plan: el HTML y las URL del CMS no pueden ejecutar script en hefesto-studio.cl, y la CSP deja de aceptar script en línea (HSD-02) (r2)

Repo: `hefesto-studio-docker` (Hefesto, cuenta `buguenocesar92`) · worktree
`/home/cesar/ai-worktrees/hefesto-studio-docker-cms-saneado` · rama `feature/cms-html-saneado`, creada desde
`origin/main` (f0e9596). Viene del hallazgo MEDIA HSD-02 de la auditoría del 1-dic
(`~/Dev/reports/personal/auditoria-hefesto-hefesto-studio-docker-20261201.md`). Hay dos caminos:
- un documento legal remoto con slug nuevo se publica como `text/html` crudo;
- las URL `url`/`live` del CMS se ponen en `href` sin validar el esquema.
En los dos casos, la CSP del servidor permite `script-src 'unsafe-inline'`. El resultado es XSS almacenado en el
dominio público para quien tenga escritura en el panel.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA** (nada de
  `Co-Authored-By`). Usa `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leas `.env`. No toques nada fuera de este worktree: ni el checkout principal
  `~/Dev/personal/hefesto-studio-docker` (otras sesiones trabajan ahí), ni la skill del arquitecto, ni sus scripts,
  ni `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`: `npm ci`, `npm install`, vitest, `tsc`,
  `npm run build` y `node --test`. **No cambies `CARGA_MAX_*`** ni ninguna otra variable de carga-segura. Si la cola
  no avanza, espera.
- Dependencias: puedes agregar **solo** estas dos, con la versión exacta y sin `^`: `sanitize-html@2.18.2`
  (dependencia) y `@types/sanitize-html@2.16.2` (desarrollo). Ninguna otra. No corras `npm update` ni
  `npm audit fix`. El `package-lock.json` solo cambia por estas dos.
- Ya hay ejecutor de tests: vitest 5.0.5 según el lock (`tests/**/*.test.ts`, `vitest.config.ts`). Las pruebas del
  servidor portable usan `node:test` (`portable/tests/*.test.mjs`, `npm test --prefix portable`). El chequeo de tipos
  es `npm run check` (`tsc --noEmit`, TypeScript 6.0.3).
- `dist/` está versionado, pero CI lo reconstruye antes de `docker build` (`.github/workflows/docker.yml:25`).
  **Nunca hagas commit de `dist/`**. Después de la verificación final, devuélvelo a su estado con
  `git checkout -- dist && git clean -fdq dist`, solo dentro de este worktree.


## Ronda r2 (por qué existe)

r2 de `cms-html-saneado`. En la r1 quedó un bloque `VERIFICAR inicio` sin su `fin`: la herramienta Bash del constructor headless cortaba
los comandos a los 10 minutos y `verificar.sh` esperaba más que eso su turno en `carga-segura` (causa raíz confirmada por
tooling el 2-dic; ahora los lanzadores exportan `BASH_DEFAULT_TIMEOUT_MS=3600000`). Por la regla de solo anexar, ese archivo
no se toca y el carril sigue aquí.
- El trabajo ya hecho está en los commits de la rama: revisa `git log` y consérvalo. Termina lo que falte del plan.
- La evidencia va **desde cero** en `.superpowers/minimax/cms-html-saneado-r2/verificacion.txt`: registra con `verificar.sh cms-html-saneado-r2 <N> '<comando>'`
  el verde de archivo único de **cada** tarea (y el rojo de las tareas que aún no tengan código), `./vendor/bin/pint --test`
  (o `npm run check` en repos Node) como `final`, y los dos escáneres como `final`: `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .`
  y `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .`.
- El CI del PR (verde de las tareas con suites y final) lo registra el arquitecto.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Régimen del 2-dic: qué se verifica en local y qué en GitHub (manda sobre cualquier comando de abajo)

Orden de César (2-dic 02:30), retransmitida por el coordinador: en el Xeon no hay carga, solo construcción de código.
La verificación pesada la hace el CI del PR en GitHub. Por eso:
- **En local** corres solo: los tests de **un archivo** (`pest.sh tests/.../Archivo.php`, con o sin `--filter`), el rojo y el
  verde de cada tarea, y `./vendor/bin/pint --test` (o `npm run check` en repos Node). Siempre por `carga-segura`.
- **No corres en local** (aunque el plan los liste más abajo): suites por carpeta, la suite completa, `phpstan`,
  `npm run build`, `npm ci`, Playwright ni E2E. Quedan retirados de las tareas y los cubre el CI del PR.
- Cada tarea necesita al menos su verde de archivo único registrado con `verificar.sh <slug> <N>`.
- La verificación final la registra el arquitecto, no tú: abre el PR borrador a `develop` y corre
  `verificar.sh <slug> final 'gh pr checks <N> --watch --interval 300 --fail-fast -R buguenocesar92/<repo>'`.
- Si un test de archivo único falla por algo ajeno al cambio, lo anotas en `bloqueo.md` y **sigues con la tarea
  siguiente**; no te detienes. El CI decide.

## Diagnóstico

- Documentos legales: `src/lib/hefesto-scaffolding.ts:506-526`. `getLegalDocuments` acepta cualquier documento
  remoto con slug nuevo:
  - el slug pasa solo con `trim()` (`:516`), así que `../index` o `a/b` llegan como parámetro de `getStaticPaths`;
  - el HTML pasa crudo (`:517`, `r.html ?? r.body_html`).
  Sumidero: `src/pages/legal/[slug]/index.html.ts:14`, `new Response(doc.html, { 'Content-Type': 'text/html' })`.
  Los 6 documentos locales (`src/data/legal/*.html`) son documentos completos y versionados, con su `<style>` y un
  `<script>` en línea de tema/idioma. Son confiables y no se tocan.
- URL sin validar el esquema, que terminan en `href`:
  - `getEcosystemSolutions` `:366` (`url`) → `src/components/studio/EcosystemSection.astro:75` y
    `src/pages/soluciones/[id].astro:56`;
  - `normalizeProductRecord` `:295` (`live`) → `src/components/studio/ProductPage.astro:102`;
  - `getDynamicCases` `:460` (`url`) → `src/pages/casos/[slug].astro:55`.
  Astro escapa las comillas del atributo, pero `javascript:` pasa igual.
- Identificadores remotos que terminan en rutas de `getStaticPaths` sin validar: `products` `:253`, `ecosystem`
  `:353`, `cases` `:449` y `templates` `:484` (`id`).
- CSP: `portable/security.mjs:32`, `script-src 'self' 'unsafe-inline'`. El comentario `:9-12` explica el motivo: el
  HTML construido lleva scripts en línea. Medido sobre el `dist/` actual: 551 HTML, 66 con script en línea y **14
  scripts en línea distintos** en total (portada con Three.js, GSAP y la interfaz; legales; islas de Astro en rubros
  y soluciones; vistas previas de plantillas). Además:
  - no hay manejadores en atributos (`onclick=`, `onload=`…) en ningún HTML de `dist/`;
  - no hay `javascript:` en ningún HTML de `dist/`;
  - `modules/plantillas/dist/demo.js:15-26` reinyecta los scripts en línea de las vistas previas con `textContent`, y
    la CSP también les aplica el hash, porque viven en `dist/plantillas/packs/*/preview-*.html`.
  Conclusión: se puede quitar `'unsafe-inline'` de `script-src` si se listan los hashes SHA-256 calculados en el
  build. `style-src 'unsafe-inline'` queda como está (fuera de alcance).
- `public/_headers` (Cloudflare Pages) no tiene CSP ni HSTS.
- El servidor inyecta `<script src="/portable-runtime.js">` en la portada (`portable/server.mjs:238-245`). Es
  externo y lo cubre `'self'`.
- Saneadores en el repo: **ninguno**. `package.json` y `package-lock.json` no traen `sanitize-html`, `dompurify`,
  `isomorphic-dompurify`, `rehype-sanitize` ni `htmlparser2`. jsdom 26.1.0 es solo de desarrollo y lo usan los tests
  DOM. Elección: `sanitize-html@2.18.2`, que sanea en el servidor sin DOM, tiene lista blanca declarativa y
  publicación del 11-nov-2026. Astro está en 7.4.12 según el lock.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son funciones puras de validación y saneado que se llaman en el
  punto único de entrada del CMS (`hefesto-scaffolding.ts`), más una función que calcula hashes en el build. Un
  patrón no aporta nada.

## Tarea 1: saneador de HTML, URL públicas y slugs seguros

### Paso previo (antes del rojo)

1. `~/bin/carga-segura studio-npm -- npm ci`
2. `~/bin/carga-segura studio-npm -- npm install --save-exact sanitize-html@2.18.2`
3. `~/bin/carga-segura studio-npm -- npm install --save-dev --save-exact @types/sanitize-html@2.16.2`

### Test de aceptación (archivo nuevo `tests/contenido-seguro.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción)

```ts
import { describe, expect, it } from 'vitest';
import { escaparHtml, sanearHtmlDelCms, slugSeguro, urlPublicaSegura } from '../src/lib/contenido-seguro';

describe('sanearHtmlDelCms', () => {
  it.each([
    ['img con onerror', '<p>ok</p><img src=x onerror=alert(1)>'],
    ['img con ONERROR en mayúsculas', '<p>ok</p><IMG SRC=x ONERROR=alert(1)>'],
    ['script', '<p>ok</p><script>alert(1)</script>'],
    ['script en mayúsculas', '<p>ok</p><SCRIPT>alert(1)</SCRIPT>'],
    ['svg con onload', '<p>ok</p><svg onload=alert(1)></svg>'],
    ['iframe', '<p>ok</p><iframe src="https://malo.test/"></iframe>'],
    ['enlace javascript', '<p>ok</p><a href="javascript:alert(1)">x</a>'],
    ['enlace javascript con mayúsculas', '<p>ok</p><a href="JaVaScRiPt:alert(1)">x</a>'],
    ['enlace javascript con entidad', '<p>ok</p><a href="jav&#x09;ascript:alert(1)">x</a>'],
    ['enlace data', '<p>ok</p><a href="data:text/html;base64,PHNjcmlwdD4=">x</a>'],
    ['imagen data', '<p>ok</p><img src="data:image/svg+xml;base64,PHN2Zz4=">'],
    ['atributo style', '<p style="background:url(javascript:alert(1))">ok</p>'],
    ['manejador en un enlace válido', '<p>ok</p><a href="https://ejemplo.cl/" onclick="alert(1)">x</a>'],
    ['formulario', '<p>ok</p><form action="https://malo.test/"><input name="rut"></form>'],
  ])('neutraliza %s', (_nombre, entrada) => {
    const salida = sanearHtmlDelCms(entrada);

    expect(salida).toContain('ok');
    expect(salida).not.toMatch(/<script/i);
    expect(salida).not.toMatch(/\son[a-z]+\s*=/i);
    expect(salida).not.toMatch(/javascript:/i);
    expect(salida).not.toMatch(/data:/i);
    expect(salida).not.toMatch(/<(svg|iframe|object|embed|style|form|input)\b/i);
    expect(salida).not.toMatch(/\sstyle\s*=/i);
    expect(salida).not.toContain('alert(1)');
  });

  it('descarta las URL con protocolo relativo y las imágenes que no son https', () => {
    const salida = sanearHtmlDelCms(
      '<a href="//malo.test/x">x</a><img src="//malo.test/i.png" alt="i"><img src="http://ejemplo.cl/i.png" alt="j">',
    );
    expect(salida).not.toContain('malo.test');
    expect(salida).not.toContain('http://ejemplo.cl');
  });

  it('conserva el formato seguro, incluidos los mailto de los textos legales', () => {
    const entrada =
      '<h1>Política</h1><h2>Título</h2><p>Hola <strong>mundo</strong> y <em>más</em></p>' +
      '<ul><li>uno</li><li>dos</li></ul><ol><li>tres</li></ol>' +
      '<p><a href="https://ejemplo.cl/x" title="t">enlace</a> <a href="mailto:hola@hefesto-studio.cl">correo</a></p>' +
      '<table><thead><tr><th scope="col">A</th></tr></thead><tbody><tr><td>1</td></tr></tbody></table>' +
      '<img src="https://ejemplo.cl/i.png" alt="foto">';
    const salida = sanearHtmlDelCms(entrada);

    expect(salida).toContain('<h1>Política</h1><h2>Título</h2>');
    expect(salida).toContain('<p>Hola <strong>mundo</strong> y <em>más</em></p>');
    expect(salida).toContain('<ul><li>uno</li><li>dos</li></ul><ol><li>tres</li></ol>');
    expect(salida).toContain('<a href="https://ejemplo.cl/x" title="t">enlace</a>');
    expect(salida).toContain('<a href="mailto:hola@hefesto-studio.cl">correo</a>');
    expect(salida).toContain('<table><thead><tr><th scope="col">A</th></tr></thead><tbody><tr><td>1</td></tr></tbody></table>');
    expect(salida).toMatch(/<img src="https:\/\/ejemplo\.cl\/i\.png" alt="foto" ?\/?>/);
  });

  it('devuelve cadena vacía para entradas que no son texto', () => {
    expect(sanearHtmlDelCms(undefined)).toBe('');
    expect(sanearHtmlDelCms(42)).toBe('');
  });
});

describe('urlPublicaSegura', () => {
  it.each(['https://ejemplo.cl/', 'https://www.keycloak.org/', 'https://ordenia-asistente-personal.cbm3lla.chatgpt.site'])(
    'acepta %s tal cual',
    (url) => {
      expect(urlPublicaSegura(url)).toBe(url);
    },
  );

  it('quita los espacios de los extremos', () => {
    expect(urlPublicaSegura('  https://ejemplo.cl/  ')).toBe('https://ejemplo.cl/');
  });

  it.each([
    'javascript:alert(1)',
    ' JavaScript:alert(1)',
    'java\tscript:alert(1)',
    'data:text/html,<script>alert(1)</script>',
    'vbscript:msgbox(1)',
    'http://ejemplo.cl/',
    '//malo.test/x',
    '/relativa',
    'https://',
    'https://usuario:clave@ejemplo.cl/',
    '',
    42,
    null,
    undefined,
  ])('rechaza %j', (url) => {
    expect(urlPublicaSegura(url)).toBeNull();
  });
});

describe('slugSeguro', () => {
  it.each(['terminos', 'proteccion-datos', 'nueva-politica-2027', 'public-lead-finder'])('acepta %s', (slug) => {
    expect(slugSeguro(slug)).toBe(slug);
  });

  it.each(['../index', '..', 'a/b', 'a\\b', 'Mayus', 'con espacio', '-inicio', 'fin-', 'doble--guion', '%2e%2e', 'nueva\n', '', 'a'.repeat(65), 7, null])(
    'rechaza %j',
    (slug) => {
      expect(slugSeguro(slug)).toBeNull();
    },
  );
});

describe('escaparHtml', () => {
  it('neutraliza un título con marcado', () => {
    expect(escaparHtml(`</title><script>alert(1)</script>&"'`)).toBe(
      '&lt;/title&gt;&lt;script&gt;alert(1)&lt;/script&gt;&amp;&quot;&#39;',
    );
  });
});
```

Rojo:
`bash $S/verificar.sh cms-html-saneado 1 --rojo '~/bin/carga-segura studio-vitest -- npx vitest run tests/contenido-seguro.test.ts'`

### Cambio

Archivo nuevo `src/lib/contenido-seguro.ts`, con un comentario de cabecera de 2-3 líneas que diga por qué existe
(HSD-02) y que la lista blanca solo se amplía con un test nuevo. Exporta:

1. `sanearHtmlDelCms(valor: unknown): string`. Si `valor` no es `string`, devuelve `''`. Usa
   `import sanitizeHtml from 'sanitize-html'` con una configuración **constante del módulo**, sin partir de
   `sanitizeHtml.defaults`:
   - `allowedTags`: `h1, h2, h3, h4, p, br, hr, strong, b, em, i, u, s, small, sub, sup, code, pre, blockquote, ul,
     ol, li, a, img, figure, figcaption, table, thead, tbody, tr, th, td`.
   - `allowedAttributes`: `a: ['href', 'title', 'hreflang']`;
     `img: ['src', 'alt', 'title', 'width', 'height', 'loading']`; `th: ['colspan', 'rowspan', 'scope']`;
     `td: ['colspan', 'rowspan']`. Nada en `'*'`: ni `style`, ni `class`, ni `id`, ni `on*`.
   - `allowedSchemes: ['https', 'http', 'mailto']` y `allowedSchemesByTag: { img: ['https'] }`.
   - `allowedSchemesAppliedToAttributes: ['href', 'src']`, `allowProtocolRelative: false`.
   - `disallowedTagsMode: 'discard'`. Deja el valor por defecto de `nonTextTags`.
2. `urlPublicaSegura(valor: unknown): string | null`. Si no es `string`, devuelve `null`. Hace `trim()` y luego
   `new URL(...)` dentro de `try`. Devuelve el texto recortado **tal cual**, no `url.href`, para no alterar las URL
   locales que ya son válidas. Exige las tres condiciones: `protocol === 'https:'`, `hostname` no vacío, y sin
   `username` ni `password`. En cualquier otro caso devuelve `null`.
3. `slugSeguro(valor: unknown): string | null`. Exige un `string` que cumpla `/^[a-z0-9]+(?:-[a-z0-9]+)*$/` y mida
   como máximo 64 caracteres, **sin** `trim`. Si no, devuelve `null`.
4. `escaparHtml(texto: string): string`. Reemplaza `&` (primero), `<`, `>`, `"` y `'` por `&amp;`, `&lt;`, `&gt;`,
   `&quot;` y `&#39;`.

Verificación (cada una por `verificar.sh cms-html-saneado 1 '<comando>'`):
- `~/bin/carga-segura studio-vitest -- npx vitest run tests/contenido-seguro.test.ts` → 0.

Commit: `package.json`, `package-lock.json`, `src/lib/contenido-seguro.ts` y `tests/contenido-seguro.test.ts`.

## Tarea 2: el cliente del CMS sanea los legales remotos y valida URL e identificadores

### Test de aceptación (archivo nuevo `tests/cms-saneado.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción)

```ts
import { describe, expect, it } from 'vitest';
import {
  getDynamicCases,
  getEcosystemSolutions,
  getLegalDocuments,
  getProducts,
  getRubrosCatalog,
} from '../src/lib/hefesto-scaffolding';

const apiUrl = 'https://panel.hefesto-studio.cl/api/v1';

function fetcherCon(porRecurso: Record<string, unknown>): typeof fetch {
  return (async (entrada: string | URL | Request) => {
    const url = String(entrada);
    const recurso = Object.keys(porRecurso).find((r) => url.endsWith(`/${r}`));
    return {
      ok: true,
      status: 200,
      json: async () => ({ data: recurso ? porRecurso[recurso] : [] }),
    };
  }) as unknown as typeof fetch;
}

const LEGALES_LOCALES = ['accesibilidad', 'aviso-legal', 'cookies', 'privacidad', 'proteccion-datos', 'terminos'];

describe('documentos legales remotos', () => {
  it('sanea el HTML de un documento nuevo y escapa su título', async () => {
    const docs = await getLegalDocuments({
      apiUrl,
      fetcher: fetcherCon({
        legal: [
          {
            slug: 'nueva-politica',
            title: 'Nueva</title><script>x()</script>',
            html:
              '<h2>Política</h2><p>ok</p><script>alert(1)</script><img src=x onerror=alert(1)>' +
              '<a href="javascript:alert(1)">x</a><a href="mailto:hola@hefesto-studio.cl">correo</a>',
          },
        ],
      }),
    });
    const doc = docs.find((d) => d.slug === 'nueva-politica');

    expect(doc).toBeDefined();
    expect(doc!.source).toBe('scaffolding-api');
    expect(doc!.html.startsWith('<!doctype html>')).toBe(true);
    expect(doc!.html).toContain(
      '<title>Nueva&lt;/title&gt;&lt;script&gt;x()&lt;/script&gt; · Hefesto Studio</title>',
    );
    expect(doc!.html).toContain('<main><h2>Política</h2><p>ok</p>');
    expect(doc!.html).toContain('<a href="mailto:hola@hefesto-studio.cl">correo</a>');
    expect(doc!.html).not.toMatch(/<script|onerror|javascript:/i);
    expect(doc!.html).not.toContain('alert(1)');
  });

  it('ignora documentos remotos con slug inseguro', async () => {
    const docs = await getLegalDocuments({
      apiUrl,
      fetcher: fetcherCon({
        legal: ['../index', '..', 'a/b', 'Mayus', 'con espacio'].map((slug) => ({ slug, title: 't', html: '<p>x</p>' })),
      }),
    });
    expect(docs.map((d) => d.slug).sort()).toEqual(LEGALES_LOCALES);
  });

  it('no publica un documento remoto que solo trae HTML peligroso', async () => {
    const docs = await getLegalDocuments({
      apiUrl,
      fetcher: fetcherCon({ legal: [{ slug: 'vacia', title: 't', html: '<script>alert(1)</script>' }] }),
    });
    expect(docs.some((d) => d.slug === 'vacia')).toBe(false);
  });

  it('las páginas legales verificadas no se reemplazan desde la API', async () => {
    const docs = await getLegalDocuments({
      apiUrl,
      fetcher: fetcherCon({ legal: [{ slug: 'privacidad', title: 't', html: '<p>otra</p>' }] }),
    });
    expect(docs.find((d) => d.slug === 'privacidad')!.source).toBe('local');
  });
});

describe('URL e identificadores remotos', () => {
  it('descarta soluciones del ecosistema con URL o id inseguros', async () => {
    const base = { name: 'X', category: 'growth', title_es: 't', title_en: 't', body_es: 'b', body_en: 'b' };
    const soluciones = await getEcosystemSolutions({
      apiUrl,
      fetcher: fetcherCon({
        ecosystem: [
          { ...base, id: 'chatwoot', name: 'Chatwoot', url: 'https://www.chatwoot.com/' },
          { ...base, id: 'malo-js', url: 'javascript:alert(1)' },
          { ...base, id: 'malo-js-mayus', url: ' JavaScript:alert(1)' },
          { ...base, id: 'malo-data', url: 'data:text/html,<script>alert(1)</script>' },
          { ...base, id: 'malo-http', url: 'http://inseguro.test/' },
          { ...base, id: 'malo-relativo', url: '//malo.test/' },
          { ...base, id: '../fuera', url: 'https://ejemplo.cl/' },
        ],
      }),
    });

    expect(soluciones.length).toBe(9);
    expect(soluciones.some((s) => s.id === 'chatwoot' && s.source === 'scaffolding-api')).toBe(true);
    expect(soluciones.every((s) => s.url.startsWith('https://'))).toBe(true);
    expect(soluciones.some((s) => s.id.startsWith('malo') || s.id.includes('/'))).toBe(false);
  });

  it('anula el enlace en vivo de un producto si no es https y descarta slugs inseguros', async () => {
    const base = { name: 'Producto', intro_es: 'i', intro_en: 'i' };
    const productos = await getProducts({
      apiUrl,
      fetcher: fetcherCon({
        products: [
          { ...base, slug: 'prod-js', live: 'javascript:alert(1)' },
          { ...base, slug: 'prod-bueno', live: 'https://demo.hefesto-studio.cl/' },
          { ...base, slug: '../../fuera', live: 'https://ejemplo.cl/' },
        ],
      }),
    });

    expect(productos.find((p) => p.slug === 'prod-js')?.live).toBeNull();
    expect(productos.find((p) => p.slug === 'prod-bueno')?.live).toBe('https://demo.hefesto-studio.cl/');
    expect(productos.some((p) => p.slug.includes('/') || p.slug.includes('.'))).toBe(false);
  });

  it('anula la URL de un caso remoto si no es https y descarta slugs inseguros', async () => {
    const casos = await getDynamicCases({
      apiUrl,
      fetcher: fetcherCon({
        cases: [
          { slug: 'caso-js', name: 'Caso', url: 'javascript:alert(1)' },
          { slug: 'caso-bueno', name: 'Caso', url: 'https://cliente.cl/' },
          { slug: 'a/b', name: 'Caso', url: 'https://cliente.cl/' },
        ],
      }),
    });

    expect(casos.find((c) => c.slug === 'caso-js')?.url).toBeNull();
    expect(casos.find((c) => c.slug === 'caso-bueno')?.url).toBe('https://cliente.cl/');
    expect(casos.some((c) => c.slug.includes('/'))).toBe(false);
  });

  it('descarta rubros remotos con id inseguro', async () => {
    const rubros = await getRubrosCatalog({
      apiUrl,
      fetcher: fetcherCon({
        templates: [
          { id: 'nuevo-rubro', name: 'Nuevo' },
          { id: '../fuera', name: 'Malo' },
          { id: 'a/b', name: 'Malo' },
        ],
      }),
    });

    expect(rubros.length).toBe(49);
    expect(rubros.some((r) => r.id === 'nuevo-rubro')).toBe(true);
  });
});
```

Rojo:
`bash $S/verificar.sh cms-html-saneado 2 --rojo '~/bin/carga-segura studio-vitest -- npx vitest run tests/cms-saneado.test.ts'`

### Cambio

En `src/lib/hefesto-scaffolding.ts`, importando de `./contenido-seguro`:
1. `getLegalDocuments` (`:511-528`), solo en la rama remota:
   - `slug = slugSeguro(String(r.slug ?? '').trim())`; si es `null`, se ignora el documento.
   - `cuerpo = sanearHtmlDelCms(String(r.html ?? r.body_html ?? '')).trim()`; si queda vacío, se ignora.
   - El slug existente se conserva como hoy (`!merged.has(slug)`): los 6 locales nunca se reemplazan.
   - `html` pasa a ser el documento completo, armado con esta plantilla fija y sin estilos ni scripts en línea:
     `<!doctype html><html lang="es-CL"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>${escaparHtml(titulo)} · Hefesto Studio</title></head><body><main>${cuerpo}</main></body></html>`,
     con `titulo = String(r.title ?? slug)`. El campo `title` del `LegalDocument` guarda `titulo` sin escapar.
   - Los documentos locales no cambian. `src/pages/legal/[slug]/index.html.ts` no cambia.
2. `normalizeProductRecord` (`:252-300`):
   - `cleanSlug` pasa por `slugSeguro`; si es `null`, se devuelve `null`;
   - `live: urlPublicaSegura(raw.live)`.
   Los productos locales (`ordenia`, `public-lead-finder`) siguen pasando igual: sus slugs y su `live` ya son válidos.
3. `getEcosystemSolutions`, en la rama remota (`:349-372`):
   - `id` pasa por `slugSeguro`; si es `null`, se descarta el ítem;
   - si `r.url` es `undefined`, `null` o `''`, se mantiene el valor por defecto `'https://hefesto-studio.cl'`;
   - si viene con otro valor y `urlPublicaSegura(r.url)` es `null`, **se descarta el ítem entero**.
4. `getDynamicCases`, en la rama remota (`:446-464`):
   - `slug` pasa por `slugSeguro`; si es `null`, se salta el ítem;
   - `url: urlPublicaSegura(r.url)`.
5. `getRubrosCatalog`, en la rama remota (`:483-488`): se exige `slugSeguro(String(pack.id)) !== null`.
6. No cambies las firmas exportadas ni el respaldo local.

Verificación (cada una por `verificar.sh cms-html-saneado 2 '<comando>'`):
- `~/bin/carga-segura studio-vitest -- npx vitest run tests/cms-saneado.test.ts tests/contenido-seguro.test.ts tests/hefesto-scaffolding.test.ts` → 0.
- `~/bin/carga-segura studio-tsc -- npm run check` → 0.

## Tarea 3: CSP sin `'unsafe-inline'` en `script-src`, con hashes calculados en el build

### Test de aceptación 1 (archivo nuevo `portable/tests/csp.test.mjs`, crearlo tal cual y sin cambiarle ninguna aserción)

```js
import test from "node:test";
import assert from "node:assert/strict";
import crypto from "node:crypto";
import fs from "node:fs";
import os from "node:os";
import path from "node:path";
import { hashesDeScriptsEnLinea, recolectarHashes } from "../csp.mjs";
import { cabecerasDeSeguridad } from "../security.mjs";

const sha = (texto) =>
  `'sha256-${crypto.createHash("sha256").update(texto, "utf8").digest("base64")}'`;

const scriptSrcDe = (csp) => csp.split("; ").find((d) => d.startsWith("script-src"));

test("hashesDeScriptsEnLinea toma solo los scripts en línea ejecutables", () => {
  const html = [
    "<script>console.log(1)</script>",
    '<script id="x" type="module">import("/a.js")</script>',
    '<script type="text/javascript">console.log(3)</script>',
    '<script src="/externo.js"></script>',
    '<script type="application/ld+json">{"a":1}</script>',
    '<script type="application/json">{"b":2}</script>',
    "<SCRIPT>console.log(2)</SCRIPT>",
    "<script>console.log(1)</script>",
  ].join("\n");

  assert.deepEqual(
    [...hashesDeScriptsEnLinea(html)].sort(),
    [sha("console.log(1)"), sha('import("/a.js")'), sha("console.log(3)"), sha("console.log(2)")].sort(),
  );
});

test("normaliza CRLF como el navegador antes de calcular el hash", () => {
  assert.deepEqual(hashesDeScriptsEnLinea("<script>a()\r\nb()\rc()</script>"), [sha("a()\nb()\nc()")]);
});

test("recolectarHashes recorre todo el dist, solo HTML, y devuelve una lista ordenada sin repetidos", () => {
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), "csp-"));
  try {
    fs.mkdirSync(path.join(dir, "legal", "x"), { recursive: true });
    fs.writeFileSync(path.join(dir, "index.html"), "<script>uno()</script><script>dos()</script>");
    fs.writeFileSync(path.join(dir, "legal", "x", "index.html"), "<script>uno()</script>");
    fs.writeFileSync(path.join(dir, "no.js"), "<script>tres()</script>");

    assert.deepEqual(recolectarHashes(dir), [sha("dos()"), sha("uno()")].sort());
  } finally {
    fs.rmSync(dir, { recursive: true, force: true });
  }
});

test("script-src no lleva 'unsafe-inline' y sí los hashes del build", () => {
  const hashes = [sha("uno()"), sha("dos()")];
  const csp = cabecerasDeSeguridad(hashes)["Content-Security-Policy"];

  assert.equal(scriptSrcDe(csp), `script-src 'self' ${hashes.join(" ")}`);
  assert.doesNotMatch(csp, /script-src[^;]*'unsafe-(inline|eval)'/);
});

test("sin hashes, script-src queda en 'self' (falla cerrado)", () => {
  assert.equal(scriptSrcDe(cabecerasDeSeguridad([])["Content-Security-Policy"]), "script-src 'self'");
});

test("descarta valores que no son hashes sha256 válidos", () => {
  const csp = cabecerasDeSeguridad([
    "'unsafe-inline'",
    "https://malo.test",
    "'sha256-abc'; script-src *",
    "*",
  ])["Content-Security-Policy"];

  assert.equal(scriptSrcDe(csp), "script-src 'self'");
});

test("el resto de la política no cambia", () => {
  const csp = cabecerasDeSeguridad([])["Content-Security-Policy"];
  for (const directiva of [
    "default-src 'self'",
    "style-src 'self' 'unsafe-inline'",
    "img-src 'self' data:",
    "font-src 'self'",
    "connect-src 'self'",
    "frame-src 'self'",
    "object-src 'none'",
    "base-uri 'self'",
    "form-action 'self'",
    "frame-ancestors 'self'",
  ]) {
    assert.ok(csp.split("; ").includes(directiva), directiva);
  }
});
```

### Test de aceptación 2 (archivo nuevo `portable/tests/csp-dist.test.mjs`, crearlo tal cual y sin cambiarle ninguna aserción)

```js
import test from "node:test";
import assert from "node:assert/strict";
import fs from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";
import { recolectarHashes } from "../csp.mjs";
import { cabecerasDeSeguridad } from "../security.mjs";

const aqui = path.dirname(fileURLToPath(import.meta.url));
const dist = path.resolve(aqui, "../../dist");
const archivo = path.join(dist, "csp-hashes.json");
const exigir = process.env.CSP_EXIGIR_DIST === "1";
const omitir = !exigir && !fs.existsSync(archivo) ? "dist sin construir con npm run build" : false;

test("csp-hashes.json cubre todos los scripts en línea del dist", { skip: omitir }, () => {
  const guardados = JSON.parse(fs.readFileSync(archivo, "utf8"));
  assert.ok(guardados.length > 0);
  assert.deepEqual(guardados, recolectarHashes(dist));
});

test("la CSP que sirve el servidor trae esos hashes y no 'unsafe-inline'", { skip: omitir }, () => {
  const guardados = JSON.parse(fs.readFileSync(archivo, "utf8"));
  const csp = cabecerasDeSeguridad()["Content-Security-Policy"];
  const scriptSrc = csp.split("; ").find((d) => d.startsWith("script-src"));
  assert.equal(scriptSrc, `script-src 'self' ${guardados.join(" ")}`);
});

test("_headers de Cloudflare lleva la misma CSP y HSTS, una sola vez", { skip: omitir }, () => {
  const cabeceras = fs.readFileSync(path.join(dist, "_headers"), "utf8");
  const csp = cabecerasDeSeguridad()["Content-Security-Policy"];
  assert.ok(cabeceras.includes(`  Content-Security-Policy: ${csp}\n`));
  assert.match(cabeceras, /^ {2}Strict-Transport-Security: max-age=\d+$/m);
  assert.equal(cabeceras.match(/Content-Security-Policy:/g).length, 1);
  assert.equal(cabeceras.match(/Strict-Transport-Security:/g).length, 1);
});
```

Rojo:
`bash $S/verificar.sh cms-html-saneado 3 --rojo '~/bin/carga-segura studio-node-test -- node --test portable/tests/csp.test.mjs'`

### Cambio

1. Archivo nuevo `portable/csp.mjs`, en JS plano y sin dependencias (el contenedor solo copia `portable/`, `content/`
   y `dist/`):
   - `hashesDeScriptsEnLinea(html)` busca las etiquetas script con una expresión equivalente a
     `/<script\b([^>]*)>([\s\S]*?)<\/script\s*>/gi` (el navegador cierra en el primer `</script`). Se salta las que
     tienen atributo `src`. Solo cuenta las que **no** tienen `type`, o tienen `type` vacío, `module`,
     `text/javascript` o `application/javascript`, sin distinguir mayúsculas. Normaliza `\r\n` y `\r` a `\n`. Calcula
     el `sha256` en base64 y lo devuelve como `'sha256-…'`, sin repetidos y en orden de aparición.
   - `recolectarHashes(dir)` recorre `dir` de forma recursiva, solo los archivos `*.html`, y devuelve la unión
     ordenada (`sort()`) y sin repetidos.
   - `HASH_VALIDO = /^'sha256-[A-Za-z0-9+/]{43}='$/`, exportado.
2. `portable/security.mjs`:
   - Al cargar el módulo, lee `new URL("../dist/csp-hashes.json", import.meta.url)` con `try`. Si el archivo falta o
     está mal formado, usa `[]` y deja **un** `console.warn("[csp] dist/csp-hashes.json ausente: los scripts en
     línea quedarán bloqueados")`.
   - `cabecerasDeSeguridad(hashes = HASHES_DEL_BUILD)`. Filtra `hashes` con `HASH_VALIDO`, y `script-src` queda como
     `'self'` seguido de los hashes válidos separados por un espacio. Sin hashes válidos, queda `script-src 'self'`.
   - Las demás directivas y cabeceras no cambian, en el mismo orden.
   - Reescribe el comentario de `:9-12` para explicar los hashes y que se generan en el build.
3. Archivo nuevo `scripts/csp-hashes.mjs`, que corre en el build:
   - si falta `dist/`, sale con código 1 y un mensaje;
   - escribe `dist/csp-hashes.json` (`JSON.stringify(recolectarHashes(dist))`);
   - reescribe `dist/_headers`: borra toda línea que empiece con `  Content-Security-Policy:` o
     `  Strict-Transport-Security:`, e inserta justo después de la primera línea igual a `/*` estas dos:
     `  Content-Security-Policy: ${cabecerasDeSeguridad(hashes)["Content-Security-Policy"]}` y
     `  Strict-Transport-Security: ${cabecerasDeSeguridad(hashes)["Strict-Transport-Security"]}`.
     Importa `cabecerasDeSeguridad` de `../portable/security.mjs`, para que la política sea la misma, y debe ser
     idempotente.
   - Imprime solo la cantidad de hashes.
4. `package.json`: `"build": "astro build && python3 scripts/sync-collection.py && node scripts/csp-hashes.mjs"`.
   Va al final porque `sync-collection.py` copia y modifica HTML en `dist/plantillas`.
5. `portable/tests/security.test.mjs:47`: reemplaza **solo** la línea
   `assert.match(csp, /script-src 'self' 'unsafe-inline'/);` por
   `assert.doesNotMatch(csp, /script-src[^;]*'unsafe-inline'/);`, y el título del test por
   `"La CSP deja pasar los estilos en línea pero no los scripts en línea"`. Las demás aserciones quedan iguales.
6. `.github/workflows/docker.yml:31`: `- run: CSP_EXIGIR_DIST=1 npm test --prefix portable`. En CI, el build corre
   antes, así que la prueba de `dist` no se puede saltar.

Verificación (cada una por `verificar.sh cms-html-saneado 3 '<comando>'`):
- `~/bin/carga-segura studio-node-test -- node --test portable/tests/csp.test.mjs portable/tests/security.test.mjs` → 0.

## Verificación final

Por `verificar.sh cms-html-saneado final '<comando>'`, en este orden:
- `~/bin/carga-segura studio-tsc -- npm run check` → 0.
- `~/bin/carga-segura studio-build -- npm run build` → 0. Lo construye con el respaldo local, sin `HEFESTO_API_URL`.
- `~/bin/carga-segura studio-test -- npm test` → 0 (vitest y los cuatro tests DOM).
- `~/bin/carga-segura studio-npm -- npm ci --prefix portable` → 0.
- `~/bin/carga-segura studio-node-test -- env CSP_EXIGIR_DIST=1 npm test --prefix portable` → 0. Ninguna prueba de
  `csp-dist.test.mjs` puede quedar saltada.
- `node -e 'const h=require("./dist/csp-hashes.json"); if(h.length<10||h.length>40) process.exit(1)'` → 0. Hoy
  son 14 hashes; si salen muchos más, algo genera scripts distintos por página y el encabezado crecería.
- `git checkout -- dist && git clean -fdq dist` → 0 (el `dist/` versionado vuelve a como estaba).
- `test -z "$(git diff --name-only origin/main -- dist src/data content modules)"` → 0. No se tocaron datos,
  plantillas ni el `dist/` versionado.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- Quitar `'unsafe-inline'` de `style-src`. Hay `<style>` y `style=""` en todo el sitio; va en otro plan.
- HSD-01 (XFF), HSD-03 (cotización con PII) y HSD-04 (servidor estático), que son otros hallazgos.
- El backend del panel (`scaffolding-kit/.../ScaffoldingCmsController.php:186`). Ahí sanear `body_html` al guardar
  es defensa en profundidad y va en su repo.
- Probar en un navegador que no haya violaciones de CSP en la consola: portada, `/legal/privacidad/`,
  `/plantillas/demo.html?…`, `/rubros/<id>/` y `/soluciones/<id>/`. Lo hace César, o el arquitecto con
  chrome-devtools, antes de desplegar. El constructor no levanta servidores.
- Volver a generar y commitear el `dist/` versionado. Push, PR y despliegue.

## Crítica externa del plan

Sellado con `ARQ_CRITICA_PLAN=0`. La skill solo critica planes con DeepSeek, que no tiene saldo (402). Gemini (agy)
todavía no está integrado como crítico de planes, solo como revisor: lo agrega dev-86 (tooling). Decisión de dev-8a,
1-dic. La segunda opinión de otra casa llega en `revisar`, con la cadena `codex,gemini,copilot,claude`.

PLAN_LISTO
