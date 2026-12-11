# Plan: el HTML y el título que vienen del CMS no pueden ejecutar script en el portafolio (F1)

Repo: `portafolio` (Hefesto, cuenta `buguenocesar92`) · worktree `/home/cesar/ai-worktrees/portafolio-cms-saneado` ·
rama `feature/cms-html-saneado`, creada desde `origin/main` (d5b123c). Viene del hallazgo MEDIA F1 de la auditoría
del 1-dic (`~/Dev/reports/personal/auditoria-hefesto-portafolio-20261201.md`): el `body_html` del CMS se inyecta
sin sanear en la página del caso y el JSON-LD deja que un título con `</script>` cierre el bloque. Es XSS almacenado
en `cesarbugueno.dev`. Hoy está latente, porque el contrato del CMS no coincide con `portafolio-backend` y el sitio usa
el respaldo Markdown local, pero se activa en cuanto se conecte cualquier CMS con ese contrato.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA** (nada de
  `Co-Authored-By`). Usa `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leas `.env`. No toques nada fuera de este worktree: ni el checkout principal `~/Dev/personal/portafolio` (otras
  sesiones trabajan ahí), ni la skill del arquitecto, ni sus scripts, ni `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`: `npm ci`, `npm install`, vitest y `astro build`.
  **No cambies `CARGA_MAX_*`** ni ninguna otra variable de carga-segura. Si la cola no avanza, espera.
- Dependencias: puedes agregar **solo** estas tres, con la versión exacta y sin `^`:
  `sanitize-html@2.18.2` (dependencia), y `@types/sanitize-html@2.16.2` y `vitest@5.1.2` (desarrollo). Ninguna otra.
  No corras `npm update` ni `npm audit fix`. El `package-lock.json` solo cambia por estas tres.
- No hay ejecutor de tests en el repo. La Tarea 1 lo agrega. vitest 5.1.2 acepta `vite ^8` como peer, y el lock
  tiene vite 8.3.8. Es la misma versión que usa la rama `feature/contenido-firmado`.
- No hay chequeo de tipos en el repo (no hay `typescript` ni `@astrojs/check`). **No lo agregues**: es tarea aparte.
- No hagas commit de `dist/` ni de `.astro/`, que están en `.gitignore`.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.

## Diagnóstico

- `src/lib/cms.ts:52`: `const html = typeof raw.body_html === 'string' ? raw.body_html : '';` guarda el HTML del CMS
  tal cual. Esa es la fuente del XSS.
- Sumidero: `src/pages/cases/[slug].astro:35`, `<Fragment set:html={c.html ?? ''} />`. `set:html` no escapa nada,
  así que `<img src=x onerror=…>`, `<script>` y `<a href="javascript:…">` llegan al HTML estático.
- JSON-LD: `src/lib/cms.ts:50` (`title`) y `:60` (`summary`) → `src/pages/cases/[slug].astro:19-20` →
  `src/components/SEO.astro:31-41` (`headline: title`, `description`) →
  `src/components/SEO.astro:82`, `<script type="application/ld+json" set:html={JSON.stringify(jsonLd)} />`.
  `JSON.stringify` no escapa `<`, así que un título `</script><script>alert(1)</script>` cierra el bloque y abre un
  script nuevo. En el resto de la página, `{c.title}` y los atributos `content=` sí quedan escapados por Astro.
- Slug: `src/lib/cms.ts:49` acepta cualquier `slug` y lo usa como parámetro de `getStaticPaths`
  (`[slug].astro:8`). Un `../` o una `/` escriben fuera de `dist/cases/`.
- Origen: `src/lib/cms.ts:71-76` hace `fetch` a cualquier `FILAMENT_API_URL`, incluido `http://`. Quien intercepte esa
  respuesta en el build inyecta el HTML.
- Saneadores en el repo: **ninguno**. `package.json` y `package-lock.json` no traen `sanitize-html`, `dompurify`,
  `isomorphic-dompurify`, `rehype-sanitize`, `hast-util-sanitize` ni `htmlparser2`. Astro está en 7.4.12 según el
  lock (`^7.4.4` en `package.json`) y vite en 8.3.8.
- Elección: `sanitize-html@2.18.2`. Es de Apostrophe, tiene publicación del 11-nov-2026, sanea en el servidor sin DOM
  (usa `htmlparser2`) y su lista blanca es declarativa. DOMPurify necesitaría jsdom en el build.
- `public/_headers` no tiene CSP. Ese es el hallazgo F2 (BAJA) y queda fuera de este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos funciones puras (`sanearHtmlDelCms`,
  `serializarJsonLd`) que se llaman en el único punto de entrada del CMS y en `SEO.astro`. Un patrón no aporta nada.

## Tarea 1: vitest y el saneador de HTML con lista blanca

### Paso previo (antes del rojo)

1. `~/bin/carga-segura portafolio-npm -- npm ci`
2. `~/bin/carga-segura portafolio-npm -- npm install --save-exact sanitize-html@2.18.2`
3. `~/bin/carga-segura portafolio-npm -- npm install --save-dev --save-exact @types/sanitize-html@2.16.2 vitest@5.1.2`
4. En `package.json`, agrega a `scripts` la entrada `"test": "vitest run"`.
5. Crea `vitest.config.ts`. Usa `getViteConfig` porque la Tarea 3 renderiza una página `.astro`:

```ts
/// <reference types="vitest/config" />
import { getViteConfig } from 'astro/config';

export default getViteConfig({
  test: {
    environment: 'node',
    include: ['tests/**/*.test.ts'],
  },
});
```

### Test de aceptación (archivo nuevo `tests/seguridad/html.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción)

```ts
import { describe, expect, it } from 'vitest';
import { sanearHtmlDelCms } from '../../src/lib/seguridad/html';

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

  it('descarta las URL con protocolo relativo', () => {
    const salida = sanearHtmlDelCms('<a href="//malo.test/x">x</a><img src="//malo.test/i.png" alt="i">');
    expect(salida).not.toContain('malo.test');
  });

  it('las imágenes solo aceptan https', () => {
    expect(sanearHtmlDelCms('<img src="http://ejemplo.cl/i.png" alt="i">')).not.toContain('http://ejemplo.cl');
  });

  it('conserva el formato seguro', () => {
    const entrada =
      '<h2>Título</h2><p>Hola <strong>mundo</strong> y <em>más</em></p>' +
      '<ul><li>uno</li><li>dos</li></ul><ol><li>tres</li></ol>' +
      '<p><a href="https://ejemplo.cl/x" title="t">enlace</a></p>' +
      '<pre><code class="language-bash">echo hola</code></pre>' +
      '<img src="https://ejemplo.cl/i.png" alt="foto">';
    const salida = sanearHtmlDelCms(entrada);

    expect(salida).toContain('<h2>Título</h2>');
    expect(salida).toContain('<p>Hola <strong>mundo</strong> y <em>más</em></p>');
    expect(salida).toContain('<ul><li>uno</li><li>dos</li></ul><ol><li>tres</li></ol>');
    expect(salida).toContain('<a href="https://ejemplo.cl/x" title="t">enlace</a>');
    expect(salida).toContain('<pre><code class="language-bash">echo hola</code></pre>');
    expect(salida).toMatch(/<img src="https:\/\/ejemplo\.cl\/i\.png" alt="foto" ?\/?>/);
  });

  it('quita clases que no son de lenguaje de código', () => {
    expect(sanearHtmlDelCms('<code class="language-ts evil">x</code>')).toBe('<code class="language-ts">x</code>');
    expect(sanearHtmlDelCms('<p class="fixed inset-0">x</p>')).toBe('<p>x</p>');
  });

  it('devuelve cadena vacía para entradas que no son texto', () => {
    expect(sanearHtmlDelCms(undefined)).toBe('');
    expect(sanearHtmlDelCms(42)).toBe('');
  });
});
```

Rojo:
`bash $S/verificar.sh cms-html-saneado 1 --rojo '~/bin/carga-segura portafolio-vitest -- npx vitest run tests/seguridad/html.test.ts'`

### Cambio

Archivo nuevo `src/lib/seguridad/html.ts`, que exporta `sanearHtmlDelCms(valor: unknown): string`:
- Si `valor` no es `string`, devuelve `''`.
- Usa `import sanitizeHtml from 'sanitize-html'` con una configuración **constante del módulo**, sin partir de
  `sanitizeHtml.defaults`:
  - `allowedTags`: `h2, h3, h4, p, br, hr, strong, b, em, i, u, s, small, sub, sup, code, pre, blockquote, ul, ol,
    li, a, img, figure, figcaption, table, thead, tbody, tr, th, td`.
  - `allowedAttributes`: `a: ['href', 'title', 'hreflang']`;
    `img: ['src', 'alt', 'title', 'width', 'height', 'loading']`; `th: ['colspan', 'rowspan', 'scope']`;
    `td: ['colspan', 'rowspan']`. Nada en `'*'`: ni `style`, ni `class`, ni `id`, ni `on*`.
  - `allowedClasses`: `{ code: ['language-*'] }`. Es la única clase permitida, y la usa el resaltado de código.
  - `allowedSchemes: ['https', 'http', 'mailto']` y `allowedSchemesByTag: { img: ['https'] }`.
  - `allowedSchemesAppliedToAttributes: ['href', 'src']`, `allowProtocolRelative: false`.
  - `disallowedTagsMode: 'discard'`. Deja el valor por defecto de `nonTextTags`, que ya descarta el contenido de
    `script`, `style`, `textarea` y `option`.
- Comentario de cabecera de 2-3 líneas: por qué existe (F1) y que la lista blanca solo se amplía con un test nuevo.

Verificación (cada una por `verificar.sh cms-html-saneado 1 '<comando>'`):
- `~/bin/carga-segura portafolio-vitest -- npx vitest run tests/seguridad/html.test.ts` → 0.

Commit: `package.json`, `package-lock.json`, `vitest.config.ts`, `src/lib/seguridad/html.ts` y
`tests/seguridad/html.test.ts`.

## Tarea 2: el cliente del CMS sanea, valida el slug y exige https

### Test de aceptación (archivo nuevo `tests/cms.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción)

```ts
import { describe, expect, it } from 'vitest';
import { normalizeCms, urlDelCmsPermitida } from '../src/lib/cms';

describe('normalizeCms', () => {
  it('sanea body_html antes de que llegue a la página', () => {
    const c = normalizeCms({
      slug: 'caso-x',
      title: 'Título',
      body_html:
        '<p>ok</p><img src=x onerror=alert(1)><script>alert(1)</script><a href="javascript:alert(1)">x</a>',
      published_at: '2026-01-01',
    });

    expect(c).not.toBeNull();
    expect(c!.html).toContain('<p>ok</p>');
    expect(c!.html).not.toMatch(/onerror|<script|javascript:/i);
    expect(c!.html).not.toContain('alert(1)');
    expect(c!.source).toBe('cms');
  });

  it('conserva el formato seguro del cuerpo', () => {
    const c = normalizeCms({
      slug: 'caso-y',
      title: 'Título',
      body_html: '<p><strong>a</strong></p><ul><li>b</li></ul><a href="https://ejemplo.cl/">c</a>',
    });
    expect(c!.html).toBe('<p><strong>a</strong></p><ul><li>b</li></ul><a href="https://ejemplo.cl/">c</a>');
  });

  it.each(['../index', 'a/b', 'Caso', 'con espacio', '-x', 'x-', 'x--y', '%2e%2e', 'a'.repeat(81), ''])(
    'descarta el caso con slug %j',
    (slug) => {
      expect(normalizeCms({ slug, title: 'T', body_html: '<p>x</p>' })).toBeNull();
    },
  );

  it('acepta slugs en kebab-case', () => {
    expect(normalizeCms({ slug: 'aislamiento-docker-rootless-2', title: 'T' })?.slug).toBe(
      'aislamiento-docker-rootless-2',
    );
  });
});

describe('urlDelCmsPermitida', () => {
  it.each([
    'https://cms.ejemplo.cl/api/cases',
    'http://localhost:8000/api/cases',
    'http://127.0.0.1:8000/api/cases',
  ])('acepta %s', (url) => {
    expect(urlDelCmsPermitida(url)).toBe(true);
  });

  it.each([
    'http://cms.ejemplo.cl/api/cases',
    'ftp://cms.ejemplo.cl/',
    'javascript:alert(1)',
    'https://usuario:clave@cms.ejemplo.cl/api',
    'no es una url',
    '',
  ])('rechaza %s', (url) => {
    expect(urlDelCmsPermitida(url)).toBe(false);
  });
});
```

Rojo:
`bash $S/verificar.sh cms-html-saneado 2 --rojo '~/bin/carga-segura portafolio-vitest -- npx vitest run tests/cms.test.ts'`

### Cambio

En `src/lib/cms.ts`:
1. `normalizeCms` pasa a ser `export function normalizeCms(...)`, con la misma firma.
2. El slug se valida con `/^[a-z0-9]+(?:-[a-z0-9]+)*$/` y un largo máximo de 80. Si no cumple, devuelve `null`. Se
   valida el valor **sin** `trim`, tal como llega.
3. `const html = sanearHtmlDelCms(raw.body_html);`, importado de `./seguridad/html`. `readingMinutes` sigue
   calculándose sobre ese `html` ya saneado.
4. `title` y `summary` siguen como texto. Astro los escapa en el HTML y la Tarea 3 cubre el JSON-LD.
5. Agrega `export function urlDelCmsPermitida(url: string): boolean`:
   - verdadero solo si `new URL(url)` no lanza error, no trae `username` ni `password`, y además el protocolo es
     `https:`, o es `http:` con `hostname` igual a `localhost` o `127.0.0.1`.
   - en `fetchFromCms`, si la URL no está permitida, deja un `console.warn('[cms] FILAMENT_API_URL rechazada: se exige https')`
     **sin imprimir la URL** y devuelve `null`, igual que hoy cuando falta la URL.
6. El token sigue sin imprimirse en ningún log.

Verificación (cada una por `verificar.sh cms-html-saneado 2 '<comando>'`):
- `~/bin/carga-segura portafolio-vitest -- npx vitest run tests/cms.test.ts tests/seguridad/html.test.ts` → 0.

## Tarea 3: JSON-LD que no puede cerrar el `<script>` y página del caso sin HTML activo

Para `src/lib/seo/jsonld.ts` y `tests/seo/jsonld.test.ts` se usa **exactamente** el contenido que ya tiene la rama
`feature/contenido-firmado`. Así, cuando las dos ramas se integren, esos archivos son idénticos y no chocan.

### Test de aceptación 1 (archivo nuevo `tests/seo/jsonld.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción)

```ts
import { describe, expect, it } from 'vitest';
import { serializarJsonLd } from '../../src/lib/seo/jsonld';

describe('serializarJsonLd', () => {
  const malicioso = {
    headline: '</script><script>alert(1)</script>',
    description: 'a & b <!-- c -->     ]]>',
  };

  it('no deja ningún carácter capaz de cerrar o abrir marcado', () => {
    const salida = serializarJsonLd(malicioso);
    expect(salida).not.toMatch(/[<>&  ]/);
    expect(salida.toLowerCase()).not.toContain('</script');
  });

  it('sigue siendo el mismo JSON al parsearlo', () => {
    expect(JSON.parse(serializarJsonLd(malicioso))).toEqual(malicioso);
  });

  it('SEO.astro ya no serializa JSON-LD con JSON.stringify a secas', async () => {
    const { readFile } = await import('node:fs/promises');
    const fuente = await readFile('src/components/SEO.astro', 'utf8');
    expect(fuente).toContain('serializarJsonLd(jsonLd)');
    expect(fuente).not.toContain('set:html={JSON.stringify(');
  });
});
```

### Test de aceptación 2 (archivo nuevo `tests/paginas/caso.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción)

```ts
import { experimental_AstroContainer as AstroContainer } from 'astro/container';
import { expect, test } from 'vitest';
import Pagina from '../../src/pages/cases/[slug].astro';
import { normalizeCms } from '../../src/lib/cms';

test('la página del caso no ejecuta nada de lo que mande el CMS', async () => {
  const c = normalizeCms({
    slug: 'caso-x',
    title: 'T</script><script>window.pwn=1</script>',
    summary: 'resumen </script><script>alert(1)</script>',
    body_html:
      '<img src=x onerror="window.pwn=1"><p>ok</p><script>alert(1)</script><a href="javascript:alert(1)">x</a>',
    published_at: '2026-01-01',
  });
  expect(c).not.toBeNull();

  const contenedor = await AstroContainer.create();
  const html = await contenedor.renderToString(Pagina, { props: { c } });

  expect(html).not.toMatch(/onerror/i);
  expect(html).not.toMatch(/javascript:/i);
  expect(html).not.toContain('</script><script>');
  expect(html).not.toContain('<script>alert(1)');
  expect(html).not.toContain('<script>window.pwn');
  expect(html).toContain('<p>ok</p>');

  const enLinea = [...html.matchAll(/<script\b([^>]*)>/gi)]
    .filter((m) => !/\bsrc\s*=/i.test(m[1]))
    .map((m) => m[0]);
  expect(enLinea).toEqual(['<script type="application/ld+json">']);

  const ld = /<script type="application\/ld\+json">([\s\S]*?)<\/script>/.exec(html);
  expect(ld).not.toBeNull();
  expect(ld![1]).not.toMatch(/[<>]/);
  const datos = JSON.parse(ld![1]);
  expect(datos.headline).toBe('T</script><script>window.pwn=1</script> | César Bugueño');
  expect(datos.description).toBe('resumen </script><script>alert(1)</script>');
});

test('el formato seguro del CMS llega a la página', async () => {
  const c = normalizeCms({
    slug: 'caso-y',
    title: 'Caso',
    body_html: '<h2>Sección</h2><p><strong>a</strong></p><ul><li>b</li></ul><a href="https://ejemplo.cl/">c</a>',
  });
  const html = await (await AstroContainer.create()).renderToString(Pagina, { props: { c } });
  expect(html).toContain('<h2>Sección</h2><p><strong>a</strong></p><ul><li>b</li></ul><a href="https://ejemplo.cl/">c</a>');
});
```

Rojo:
`bash $S/verificar.sh cms-html-saneado 3 --rojo '~/bin/carga-segura portafolio-vitest -- npx vitest run tests/seo/jsonld.test.ts tests/paginas/caso.test.ts'`

### Cambio

1. Archivo nuevo `src/lib/seo/jsonld.ts`, **idéntico** al de la rama `feature/contenido-firmado`:

```ts
/**
 * Serializa JSON-LD para incrustarlo en un `<script type="application/ld+json">`.
 * `JSON.stringify` no escapa `<`: un valor con `</script>` cerraría el bloque.
 * Se sustituyen `<`, `>`, `&` y los separadores de línea Unicode por `\uXXXX`,
 * que sigue siendo JSON equivalente.
 */
export function serializarJsonLd(valor: unknown): string {
  return JSON.stringify(valor).replace(
    /[<>&  ]/g,
    (c) => '\\u' + c.charCodeAt(0).toString(16).padStart(4, '0'),
  );
}
```

2. `src/components/SEO.astro`: importar `serializarJsonLd` desde `'../lib/seo/jsonld'` y cambiar la línea 82 por
   `<script type="application/ld+json" set:html={serializarJsonLd(jsonLd)} />`. No toques nada más del componente.
3. `src/pages/cases/[slug].astro` queda igual. `c.html` ya llega saneado desde `normalizeCms`, que es la única
   entrada del CMS.
4. Si el contenedor de Astro no carga la página dentro de vitest, diagnostica la causa y arregla solo la
   configuración de `vitest.config.ts`. **No** cambies el test por uno que lea archivos. Si después de diagnosticarlo
   no se puede, detente y repórtalo con el error exacto.

Verificación (cada una por `verificar.sh cms-html-saneado 3 '<comando>'`):
- `~/bin/carga-segura portafolio-vitest -- npx vitest run` → 0 (toda la suite).

## Verificación final

Por `verificar.sh cms-html-saneado final '<comando>'`:
- `~/bin/carga-segura portafolio-vitest -- npx vitest run` → 0.
- `~/bin/carga-segura portafolio-build -- npm run build` → 0. Lo construye con el respaldo Markdown local, sin
  `FILAMENT_API_URL`.
- `node scripts/check-dossier.mjs` → 0 (el guardia que ya corre en CI).
- `test -z "$(git diff --name-only origin/main -- src/content public/_headers .github)"` → 0. No se tocó contenido,
  cabeceras ni CI.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- La CSP en `public/_headers`, que es el hallazgo F2. El sitio usa islas React, y su script de hidratación en línea
  necesita hashes. Va en otro plan.
- La rama `feature/contenido-firmado`, que reemplaza `cms.ts` por `src/lib/contenido/*` con instantánea firmada y
  Markdown vía markdown-it (`html: false`). Al integrarla, `CasePage.astro` debería pasar también
  `renderizarMarkdown()` por `sanearHtmlDelCms` como defensa en profundidad. Eso lo decide quien integre.
- Agregar chequeo de tipos (`typescript`, `@astrojs/check`) y la verificación de firma del CMS.
- Cambiar el contrato del CMS o `portafolio-backend`.
- Push, PR y despliegue.

PLAN_LISTO
