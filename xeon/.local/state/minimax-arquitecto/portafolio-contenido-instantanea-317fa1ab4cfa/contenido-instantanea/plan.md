# Plan: lector de instantánea de contenido (sitio Astro)

Spec: `docs/superpowers/specs/2026-11-29-backend-contenido-y-redes-design.md` (rama `feature/backend-redes-spec`),
secciones 6.2 y 7. Este plan cubre **solo el lado del sitio** y **solo los casos**: leer una instantánea firmada de
contenido desde un directorio local, verificarla, validarla y entregar los casos a las páginas que ya existen.
No crea pantallas nuevas.

## Diagnóstico

- `src/lib/cms.ts:70-94` consulta `FILAMENT_API_URL` por HTTP en el build y, si falla, cae en silencio a
  `src/content/cases/*.md` (`src/lib/cms.ts:96-117`). El backend nuevo no será alcanzable desde el build: el
  contenido llegará como un directorio (instantánea) que un paso previo del workflow descarga.
- `src/lib/cms.ts:52` espera `body_html` y la página lo inyecta sin sanear:
  `src/pages/cases/[slug].astro:35` (`<Fragment set:html={c.html ?? ''} />`). El contrato nuevo trae Markdown.
- `src/lib/cms.ts:18` modela un idioma por caso (`lang`). El contrato nuevo trae campos bilingües; un mismo slug
  puede existir en `es` y `en`, y hoy ambos chocarían en `/cases/<slug>/` (`src/pages/cases/[slug].astro:8`).
- Usos de `cms.ts`: `src/components/CaseCard.astro:2`, `src/components/Landing.astro:6` (enlace armado a mano en
  `src/components/Landing.astro:113`), `src/pages/cases/[slug].astro:3`.
- El repo no tiene pruebas unitarias ni Zod (`package.json`). `quality.yml` solo corre `check-dossier` y el build.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un lector con dos orígenes fijos (instantánea o respaldo
  local) y funciones puras de validación; no hay tres variantes ni acoplamiento probado que justifique un patrón.

## Contrato de la instantánea (versión 1)

Un directorio con:

- `manifiesto.json` — UTF-8:
  `{"esquema":1,"generado_en":"<ISO 8601>","archivos":{"<ruta relativa>":"<sha256 hex en minúsculas>"},"conteo":{"casos":<n>}}`
- `manifiesto.sig` — firma Ed25519 de los **bytes exactos** de `manifiesto.json`, en base64, una sola línea.
- `contenido.json` — declarado en `archivos`:

```json
{
  "esquema": 1,
  "generado_en": "2026-11-29T12:00:00Z",
  "casos": [
    {
      "slug": "caso-demo",
      "categoria": "Architecture",
      "criticidad": "high",
      "titulo":  { "es": "Título", "en": "Title" },
      "resumen": { "es": "Resumen", "en": "Summary" },
      "cuerpo":  { "es": "## Contexto\n\nTexto.", "en": "## Context\n\nText." },
      "stack": ["Laravel", "Astro"],
      "publicado_en": "2026-11-20"
    }
  ],
  "medios": [
    { "ruta": "medios/captura.jpg", "tipo": "image/jpeg", "alt": { "es": "Captura", "en": "Screenshot" } }
  ]
}
```

Reglas del contrato:

- `slug`: `^[a-z0-9]+(-[a-z0-9]+)*$`. `criticidad`: `low|medium|high|critical`.
- Campo bilingüe: objeto con `es` y `en`, cada uno cadena no vacía o `null`, y **al menos uno no nulo**.
- Un caso existe en un idioma si `titulo` y `cuerpo` no son nulos en ese idioma (`resumen` nulo se trata como `''`).
- `publicado_en`: `AAAA-MM-DD` o ISO 8601 completo.
- `medios` es opcional (por omisión `[]`). Cada `ruta` empieza por `medios/`.
- Las claves desconocidas se ignoran (el contrato crece sin romper). Un `esquema` distinto de 1 es incompatible.

## Tarea 1 — Dependencias de prueba y esquema

**Archivos:** `package.json`, `package-lock.json`, `vitest.config.ts`, `src/lib/contenido/esquema.ts`,
`tests/contenido/esquema.test.ts`.

- Agregar `zod` (dependencies) y `vitest` (devDependencies) en sus últimas versiones estables compatibles con
  Node 22.23.4; fijarlas en el lockfile. Script `"test": "vitest run"`.
- `vitest.config.ts`: entorno `node`, `include: ['tests/**/*.test.ts']`.
- `src/lib/contenido/esquema.ts` exporta: `VERSION_ESQUEMA = 1`, `EsquemaContenido` (Zod), `EsquemaManifiesto`
  (Zod) y los tipos `Contenido`, `Caso`, `Medio`, `Manifiesto`, `Bilingue` derivados con `z.infer` (ningún tipo
  escrito a mano en paralelo).

**Test (crear tal cual)** `tests/contenido/esquema.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { EsquemaContenido, EsquemaManifiesto, VERSION_ESQUEMA } from '../../src/lib/contenido/esquema';

const caso = {
  slug: 'caso-demo',
  categoria: 'Architecture',
  criticidad: 'high',
  titulo: { es: 'Título', en: 'Title' },
  resumen: { es: 'Resumen', en: null },
  cuerpo: { es: '## Contexto', en: '## Context' },
  stack: ['Laravel'],
  publicado_en: '2026-11-20',
};
const base = { esquema: 1, generado_en: '2026-11-29T12:00:00Z', casos: [caso] };

describe('EsquemaContenido', () => {
  it('acepta un contenido válido y deja medios en [] por omisión', () => {
    const c = EsquemaContenido.parse(base);
    expect(VERSION_ESQUEMA).toBe(1);
    expect(c.casos[0].slug).toBe('caso-demo');
    expect(c.medios).toEqual([]);
  });

  it('ignora claves desconocidas', () => {
    const c = EsquemaContenido.parse({ ...base, futuro: { x: 1 } }) as Record<string, unknown>;
    expect(c.futuro).toBeUndefined();
  });

  it.each([
    ['slug con mayúsculas', { ...caso, slug: 'Caso' }],
    ['slug con barra', { ...caso, slug: 'a/b' }],
    ['criticidad desconocida', { ...caso, criticidad: 'urgent' }],
    ['bilingüe con ambos nulos', { ...caso, titulo: { es: null, en: null } }],
    ['bilingüe con cadena vacía', { ...caso, titulo: { es: '', en: 'Title' } }],
    ['fecha inválida', { ...caso, publicado_en: 'ayer' }],
    ['stack no es lista', { ...caso, stack: 'Laravel' }],
  ])('rechaza %s', (_nombre, malo) => {
    expect(EsquemaContenido.safeParse({ ...base, casos: [malo] }).success).toBe(false);
  });

  it('rechaza un medio fuera de medios/', () => {
    const medios = [{ ruta: '../secreto.txt', tipo: 'text/plain', alt: { es: 'x', en: null } }];
    expect(EsquemaContenido.safeParse({ ...base, medios }).success).toBe(false);
  });
});

describe('EsquemaManifiesto', () => {
  it('acepta un manifiesto válido', () => {
    const m = EsquemaManifiesto.parse({
      esquema: 1,
      generado_en: '2026-11-29T12:00:00Z',
      archivos: { 'contenido.json': 'a'.repeat(64) },
      conteo: { casos: 1 },
    });
    expect(m.archivos['contenido.json']).toHaveLength(64);
  });

  it('rechaza un hash que no es sha256 hex', () => {
    const r = EsquemaManifiesto.safeParse({
      esquema: 1, generado_en: '2026-11-29T12:00:00Z', archivos: { 'contenido.json': 'XYZ' }, conteo: {},
    });
    expect(r.success).toBe(false);
  });
});
```

**Verificación:**
- Rojo (antes del código): `npx vitest run tests/contenido/esquema.test.ts` falla.
- Verde: `npx vitest run tests/contenido/esquema.test.ts` → todos los tests pasan, salida 0.

**Aceptación:** el test pasa sin modificarlo; los tipos salen de `z.infer`.

## Tarea 2 — Verificación de firma y hashes

**Archivos:** `src/lib/contenido/verificar.ts`, `tests/contenido/ayuda.ts`, `tests/contenido/verificar.test.ts`.

Contrato:

```ts
export type CodigoDeError =
  | 'sin_manifiesto' | 'firma_invalida' | 'manifiesto_invalido' | 'esquema_incompatible'
  | 'ruta_invalida' | 'archivo_faltante' | 'hash_distinto' | 'archivo_no_declarado' | 'contenido_invalido';

export class ErrorDeInstantanea extends Error { readonly codigo: CodigoDeError; }

/** Verifica y devuelve el manifiesto. Lanza ErrorDeInstantanea; nunca devuelve un resultado parcial. */
export function verificarInstantanea(dir: string, clavePublicaPem: string): Promise<Manifiesto>;
```

Orden obligatorio de comprobaciones (cada una corta con su código):

1. Faltan `manifiesto.json` o `manifiesto.sig` → `sin_manifiesto`.
2. Firma: `crypto.verify(null, <bytes de manifiesto.json>, <clave pública PEM>, <firma base64 decodificada>)` de
   `node:crypto`. Si es falsa, o la clave o la firma no se pueden leer → `firma_invalida`. **El manifiesto no se
   interpreta (`JSON.parse`) antes de verificar la firma.**
3. JSON o forma inválidos (`EsquemaManifiesto`) → `manifiesto_invalido`.
4. `esquema !== VERSION_ESQUEMA` → `esquema_incompatible`.
5. Cada ruta de `archivos`: relativa, sin segmentos `..`, sin `\`, sin empezar por `/`, y que resuelta quede dentro
   de `dir`; si no → `ruta_invalida`. No se siguen enlaces simbólicos: un enlace simbólico → `ruta_invalida`.
6. Archivo declarado que no existe → `archivo_faltante`. SHA-256 distinto → `hash_distinto`.
7. Cualquier archivo regular presente en `dir` (recursivo) que no esté en `archivos` y no sea `manifiesto.json` ni
   `manifiesto.sig` → `archivo_no_declarado`.

**Ayuda de pruebas (crear tal cual)** `tests/contenido/ayuda.ts`:

```ts
import { createHash, generateKeyPairSync, sign, type KeyObject } from 'node:crypto';
import { mkdirSync, mkdtempSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { dirname, join } from 'node:path';

export function claves(): { publica: string; privada: KeyObject } {
  const { publicKey, privateKey } = generateKeyPairSync('ed25519');
  return { publica: publicKey.export({ type: 'spki', format: 'pem' }).toString(), privada: privateKey };
}

export const casoDemo = {
  slug: 'caso-demo',
  categoria: 'Architecture',
  criticidad: 'high',
  titulo: { es: 'Título demo', en: 'Demo title' },
  resumen: { es: 'Resumen demo', en: 'Demo summary' },
  cuerpo: { es: '## Contexto\n\nTexto de ejemplo.', en: '## Context\n\nSample text.' },
  stack: ['Laravel', 'Astro'],
  publicado_en: '2026-11-20',
};

export function contenidoDemo(extra: Record<string, unknown> = {}): string {
  return JSON.stringify({ esquema: 1, generado_en: '2026-11-29T12:00:00Z', casos: [casoDemo], ...extra });
}

export interface Opciones {
  esquema?: number;
  /** Entradas extra o sobrescritas del mapa `archivos` del manifiesto (ruta → hash). */
  archivosManifiesto?: Record<string, string>;
}

/** Escribe una instantánea firmada en un directorio temporal y devuelve su ruta. */
export function escribirInstantanea(
  archivos: Record<string, string | Buffer>,
  privada: KeyObject,
  opciones: Opciones = {},
): string {
  const dir = mkdtempSync(join(tmpdir(), 'instantanea-'));
  const hashes: Record<string, string> = {};
  for (const [ruta, datos] of Object.entries(archivos)) {
    const destino = join(dir, ruta);
    mkdirSync(dirname(destino), { recursive: true });
    writeFileSync(destino, datos);
    hashes[ruta] = createHash('sha256').update(datos).digest('hex');
  }
  const manifiesto = JSON.stringify({
    esquema: opciones.esquema ?? 1,
    generado_en: '2026-11-29T12:00:00Z',
    archivos: { ...hashes, ...(opciones.archivosManifiesto ?? {}) },
    conteo: { casos: 1 },
  });
  writeFileSync(join(dir, 'manifiesto.json'), manifiesto);
  writeFileSync(join(dir, 'manifiesto.sig'), sign(null, Buffer.from(manifiesto), privada).toString('base64'));
  return dir;
}
```

**Test (crear tal cual)** `tests/contenido/verificar.test.ts`:

```ts
import { rmSync, symlinkSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { ErrorDeInstantanea, verificarInstantanea } from '../../src/lib/contenido/verificar';
import { claves, contenidoDemo, escribirInstantanea } from './ayuda';

async function codigo(promesa: Promise<unknown>): Promise<string> {
  try {
    await promesa;
  } catch (e) {
    expect(e).toBeInstanceOf(ErrorDeInstantanea);
    return (e as ErrorDeInstantanea).codigo;
  }
  return 'sin_error';
}

describe('verificarInstantanea', () => {
  const k = claves();
  const archivos = { 'contenido.json': contenidoDemo(), 'medios/a.jpg': Buffer.from([1, 2, 3]) };

  it('acepta una instantánea íntegra y devuelve el manifiesto', async () => {
    const dir = escribirInstantanea(archivos, k.privada);
    const m = await verificarInstantanea(dir, k.publica);
    expect(Object.keys(m.archivos).sort()).toEqual(['contenido.json', 'medios/a.jpg']);
  });

  it('sin firma → sin_manifiesto', async () => {
    const dir = escribirInstantanea(archivos, k.privada);
    rmSync(join(dir, 'manifiesto.sig'));
    expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('sin_manifiesto');
  });

  it('firmada con otra clave → firma_invalida', async () => {
    const dir = escribirInstantanea(archivos, claves().privada);
    expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('firma_invalida');
  });

  it('manifiesto alterado tras firmar → firma_invalida', async () => {
    const dir = escribirInstantanea(archivos, k.privada);
    writeFileSync(join(dir, 'manifiesto.json'), '{"esquema":1}');
    expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('firma_invalida');
  });

  it('clave pública ilegible → firma_invalida', async () => {
    const dir = escribirInstantanea(archivos, k.privada);
    expect(await codigo(verificarInstantanea(dir, 'no es un PEM'))).toBe('firma_invalida');
  });

  it('esquema distinto → esquema_incompatible', async () => {
    const dir = escribirInstantanea(archivos, k.privada, { esquema: 2 });
    expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('esquema_incompatible');
  });

  it('contenido alterado → hash_distinto', async () => {
    const dir = escribirInstantanea(archivos, k.privada);
    writeFileSync(join(dir, 'contenido.json'), contenidoDemo({ casos: [] }));
    expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('hash_distinto');
  });

  it('archivo declarado que no existe → archivo_faltante', async () => {
    const dir = escribirInstantanea(archivos, k.privada);
    rmSync(join(dir, 'medios/a.jpg'));
    expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('archivo_faltante');
  });

  it.each(['../fuera.txt', '/etc/hostname', 'medios/../../x', 'medios\\x'])(
    'ruta %s en el manifiesto → ruta_invalida',
    async (ruta) => {
      const dir = escribirInstantanea(archivos, k.privada, { archivosManifiesto: { [ruta]: 'a'.repeat(64) } });
      expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('ruta_invalida');
    },
  );

  it('enlace simbólico declarado → ruta_invalida', async () => {
    const dir = escribirInstantanea(archivos, k.privada, { archivosManifiesto: { 'medios/enlace': 'a'.repeat(64) } });
    symlinkSync('/etc/hostname', join(dir, 'medios/enlace'));
    expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('ruta_invalida');
  });

  it('archivo presente y no declarado → archivo_no_declarado', async () => {
    const dir = escribirInstantanea(archivos, k.privada);
    writeFileSync(join(dir, 'medios/colado.jpg'), 'x');
    expect(await codigo(verificarInstantanea(dir, k.publica))).toBe('archivo_no_declarado');
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/contenido/verificar.test.ts` falla antes del código.
- Verde: `npx vitest run tests/contenido/verificar.test.ts` → todos pasan, salida 0.

**Aceptación:** los tests pasan sin modificarlos; `JSON.parse` del manifiesto ocurre después de verificar la firma.

## Tarea 3 — Markdown seguro

**Archivos:** `src/lib/contenido/markdown.ts`, `tests/contenido/markdown.test.ts`, `package.json`,
`package-lock.json`.

Contrato: `export function renderizarMarkdown(md: string): string` — síncrona, devuelve HTML. El HTML crudo dentro
del Markdown **no pasa como HTML** (se escapa o se descarta). Los enlaces e imágenes solo admiten `http:`,
`https:`, `mailto:` y rutas relativas o que empiecen por `/` o `#`; cualquier otro esquema se elimina del
atributo. La biblioteca la elige el constructor (una dependencia mantenida, sin ejecutar código del contenido);
debe quedar anotado en el commit cuál y por qué.

**Test (crear tal cual)** `tests/contenido/markdown.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { renderizarMarkdown } from '../../src/lib/contenido/markdown';

describe('renderizarMarkdown', () => {
  it('convierte encabezados, listas, énfasis y código', () => {
    const html = renderizarMarkdown('## Contexto\n\n- uno\n- **dos**\n\n`php artisan`\n\n```\nlinea\n```');
    expect(html).toMatch(/<h2[^>]*>Contexto<\/h2>/);
    expect(html).toMatch(/<li>uno<\/li>/);
    expect(html).toMatch(/<strong>dos<\/strong>/);
    expect(html).toMatch(/<code>php artisan<\/code>/);
    expect(html).toMatch(/<pre>/);
  });

  it('conserva enlaces http y relativos', () => {
    const html = renderizarMarkdown('[a](https://example.org/x) [b](/cases/y/)');
    expect(html).toContain('href="https://example.org/x"');
    expect(html).toContain('href="/cases/y/"');
  });

  it.each([
    '<script>alert(1)</script>',
    'texto <img src=x onerror=alert(1)> más',
    '<iframe src="https://example.org"></iframe>',
    '<a href="https://example.org" onclick="x()">y</a>',
    '<style>body{display:none}</style>',
  ])('no deja pasar HTML crudo: %s', (md) => {
    const html = renderizarMarkdown(md);
    expect(html).not.toMatch(/<(script|img|iframe|a|style)[\s>]/i);
  });

  it.each(['javascript:alert(1)', 'JaVaScRiPt:alert(1)', 'data:text/html;base64,PHNjcmlwdD4=', 'vbscript:x'])(
    'elimina el esquema %s de enlaces e imágenes',
    (url) => {
      const html = renderizarMarkdown(`[x](${url}) ![y](${url})`);
      expect(html).not.toMatch(/(href|src)="\s*(javascript|data|vbscript):/i);
    },
  );
});
```

**Verificación:**
- Rojo: `npx vitest run tests/contenido/markdown.test.ts` falla antes del código.
- Verde: `npx vitest run tests/contenido/markdown.test.ts` → todos pasan, salida 0.

**Aceptación:** los tests pasan sin modificarlos.

## Tarea 4 — Carga de la instantánea y casos

**Archivos:** `src/lib/contenido/instantanea.ts`, `src/lib/contenido/casos.ts`,
`tests/contenido/instantanea.test.ts`, `tests/contenido/casos.test.ts`.

Contratos:

```ts
// instantanea.ts
/** Verifica (Tarea 2) y luego valida contenido.json con EsquemaContenido. Fallo de forma → 'contenido_invalido'. */
export function cargarInstantanea(dir: string, clavePublicaPem: string): Promise<Contenido>;

// casos.ts
export type Criticality = 'low' | 'medium' | 'high' | 'critical';
export type CaseLang = 'es' | 'en';
export interface CaseStudy {
  slug: string; lang: CaseLang; category: string; criticality: Criticality; title: string; summary: string;
  stack: string[]; readingMinutes: number; publishedAt: string;
  /** Ruta pública del caso, con barra final. */
  href: string;
  html?: string;
  Content?: unknown; // lo completa el respaldo local (Tarea 5); aquí nunca se define
  source: 'cms' | 'local';
}
/** Función pura: un CaseStudy por cada idioma disponible de cada caso, más recientes primero. */
export function casosDesdeContenido(contenido: Contenido): CaseStudy[];
/** `/cases/<slug>/` salvo el inglés de un caso que también existe en español: `/en/cases/<slug>/`. */
export function rutaDeCaso(slug: string, lang: CaseLang, existeEnEspanol: boolean): string;
```

Reglas: `html = renderizarMarkdown(cuerpo[lang])`; `readingMinutes = max(1, round(palabras/200))` sobre el
Markdown; `summary = resumen[lang] ?? ''`; `source = 'cms'`; orden por `publishedAt` descendente y, a igualdad,
por `slug` ascendente y `es` antes que `en`.

**Tests (crear tal cual)** `tests/contenido/instantanea.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { cargarInstantanea } from '../../src/lib/contenido/instantanea';
import { ErrorDeInstantanea } from '../../src/lib/contenido/verificar';
import { claves, contenidoDemo, escribirInstantanea } from './ayuda';

describe('cargarInstantanea', () => {
  const k = claves();

  it('devuelve el contenido validado', async () => {
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, k.privada);
    const c = await cargarInstantanea(dir, k.publica);
    expect(c.casos).toHaveLength(1);
    expect(c.casos[0].titulo.en).toBe('Demo title');
  });

  it('contenido firmado pero con forma inválida → contenido_invalido', async () => {
    const malo = JSON.stringify({ esquema: 1, generado_en: '2026-11-29T12:00:00Z', casos: [{ slug: 'X' }] });
    const dir = escribirInstantanea({ 'contenido.json': malo }, k.privada);
    await expect(cargarInstantanea(dir, k.publica)).rejects.toMatchObject({ codigo: 'contenido_invalido' });
  });

  it('sin contenido.json declarado → archivo_faltante', async () => {
    const dir = escribirInstantanea({ 'medios/a.jpg': Buffer.from([1]) }, k.privada);
    await expect(cargarInstantanea(dir, k.publica)).rejects.toBeInstanceOf(ErrorDeInstantanea);
    await expect(cargarInstantanea(dir, k.publica)).rejects.toMatchObject({ codigo: 'archivo_faltante' });
  });

  it('no valida el contenido si la firma falla', async () => {
    const dir = escribirInstantanea({ 'contenido.json': 'no es json' }, claves().privada);
    await expect(cargarInstantanea(dir, k.publica)).rejects.toMatchObject({ codigo: 'firma_invalida' });
  });
});
```

`tests/contenido/casos.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { casosDesdeContenido, rutaDeCaso } from '../../src/lib/contenido/casos';
import { EsquemaContenido } from '../../src/lib/contenido/esquema';
import { casoDemo } from './ayuda';

const contenido = EsquemaContenido.parse({
  esquema: 1,
  generado_en: '2026-11-29T12:00:00Z',
  casos: [
    casoDemo,
    {
      ...casoDemo,
      slug: 'solo-ingles',
      titulo: { es: null, en: 'English only' },
      resumen: { es: null, en: null },
      cuerpo: { es: null, en: 'Body <script>alert(1)</script>' },
      publicado_en: '2026-11-25',
    },
    {
      ...casoDemo,
      slug: 'sin-cuerpo-en',
      cuerpo: { es: 'Solo español.', en: null },
      publicado_en: '2026-11-01',
    },
  ],
});

describe('casosDesdeContenido', () => {
  const casos = casosDesdeContenido(contenido);

  it('genera un caso por idioma disponible, más recientes primero', () => {
    expect(casos.map((c) => `${c.slug}:${c.lang}`)).toEqual([
      'solo-ingles:en',
      'caso-demo:es',
      'caso-demo:en',
      'sin-cuerpo-en:es',
    ]);
  });

  it('asigna rutas sin colisiones', () => {
    expect(new Set(casos.map((c) => c.href)).size).toBe(casos.length);
    expect(Object.fromEntries(casos.map((c) => [`${c.slug}:${c.lang}`, c.href]))).toEqual({
      'solo-ingles:en': '/cases/solo-ingles/',
      'caso-demo:es': '/cases/caso-demo/',
      'caso-demo:en': '/en/cases/caso-demo/',
      'sin-cuerpo-en:es': '/cases/sin-cuerpo-en/',
    });
  });

  it('renderiza el cuerpo como HTML seguro y completa los campos', () => {
    const es = casos.find((c) => c.slug === 'caso-demo' && c.lang === 'es')!;
    expect(es.html).toMatch(/<h2[^>]*>Contexto<\/h2>/);
    expect(es.title).toBe('Título demo');
    expect(es.summary).toBe('Resumen demo');
    expect(es.readingMinutes).toBeGreaterThanOrEqual(1);
    expect(es.source).toBe('cms');
    expect(es.Content).toBeUndefined();

    const en = casos.find((c) => c.slug === 'solo-ingles')!;
    expect(en.summary).toBe('');
    expect(en.html).not.toMatch(/<script/i);
  });
});

describe('rutaDeCaso', () => {
  it('solo el inglés de un caso con español va bajo /en/', () => {
    expect(rutaDeCaso('a', 'es', true)).toBe('/cases/a/');
    expect(rutaDeCaso('a', 'en', true)).toBe('/en/cases/a/');
    expect(rutaDeCaso('a', 'en', false)).toBe('/cases/a/');
  });
});
```

**Verificación:**
- Rojo: `npx vitest run tests/contenido/instantanea.test.ts tests/contenido/casos.test.ts` falla antes del código.
- Verde: el mismo comando → todos pasan, salida 0.

**Aceptación:** los tests pasan sin modificarlos; `casos.ts` no importa nada de Astro ni lee archivos.

## Tarea 5 — Integración en el sitio y retiro de `cms.ts`

**Archivos:** `src/lib/contenido/index.ts`, `src/lib/cms.ts` (eliminar), `src/components/CaseCard.astro`,
`src/components/Landing.astro`, `src/components/CasePage.astro` (nuevo, extraído de la página actual),
`src/pages/cases/[slug].astro`, `src/pages/en/cases/[slug].astro` (nuevo), `scripts/instantanea-demo.mjs` (nuevo),
`.env.example`, `.github/workflows/quality.yml`, `README.md`.

- `src/lib/contenido/index.ts` exporta `getCases(): Promise<CaseStudy[]>` y
  `getCasesByLang(lang): Promise<CaseStudy[]>` (misma firma que hoy) y reexporta los tipos de `casos.ts`.
  Variables leídas de `process.env` en el build (nunca con prefijo `PUBLIC_`):
  - `CONTENIDO_DIR`: directorio de la instantánea.
  - `CONTENIDO_CLAVE_PUBLICA`: ruta al PEM de la clave pública (por omisión `config/contenido-clave-publica.pem`).
  - `CONTENIDO_EXIGIR`: si vale `1`, no hay respaldo.
  Comportamiento:
  1. Con `CONTENIDO_DIR`: `cargarInstantanea` + `casosDesdeContenido`. **Cualquier error aborta el build** con el
     código del error en el mensaje; nunca se cae al respaldo.
  2. Sin `CONTENIDO_DIR` y `CONTENIDO_EXIGIR=1`: aborta el build con un mensaje claro.
  3. Sin `CONTENIDO_DIR` y sin exigir: respaldo local desde `src/content/cases/*.md` (la lógica de
     `src/lib/cms.ts:96-117`, con `source: 'local'`, `Content` y `href` calculado con `rutaDeCaso`), y un aviso
     por consola.
  Se elimina toda la lectura por HTTP (`FILAMENT_API_URL`, `FILAMENT_API_TOKEN`).
- Rutas: `src/pages/cases/[slug].astro` genera los casos cuyo `href` empieza por `/cases/`;
  `src/pages/en/cases/[slug].astro`, los que empiezan por `/en/cases/`. Ambas usan `CasePage.astro`, que conserva
  **exactamente** el marcado y los estilos de la página actual (`src/pages/cases/[slug].astro:17-48`). No se
  cambia el diseño.
- `Landing.astro:113` y `CaseCard.astro` enlazan con `c.href` en vez de armar la ruta.
- `scripts/instantanea-demo.mjs <dir-destino>`: genera un par de claves Ed25519, escribe en `<dir-destino>` una
  instantánea válida con un caso bilingüe de slug `caso-demo` (título en español `Caso de demostración`) y un
  caso solo en inglés de slug `demo-english-only`, y deja la clave pública en `<dir-destino>.pub.pem`. Solo datos
  inventados. No escribe nada dentro del repo.
- `quality.yml`: agregar el paso `npm test` antes del build; en el grep de secretos del `dist`, agregar
  `CONTENIDO_CLAVE_PRIVADA|BEGIN PRIVATE KEY` al patrón existente (`.github/workflows/quality.yml:33`).
- `.env.example` y `README.md`: documentar las tres variables y quitar `FILAMENT_API_*`.
- No se crea `config/contenido-clave-publica.pem`: la clave real llegará con el backend. Mientras no exista, un
  build con `CONTENIDO_DIR` y sin `CONTENIDO_CLAVE_PUBLICA` falla con `firma_invalida` (falla cerrado).

**Verificación** (todas con `verificar.sh`, en este orden):

1. `npm test` → salida 0.
2. `npm run build` → salida 0 (respaldo local).
3. `test -f dist/cases/aislamiento-docker-rootless/index.html && test -f dist/cases/portable-migrations-gate/index.html`
   → salida 0 (las rutas actuales no cambian).
4. `--rojo`: `CONTENIDO_EXIGIR=1 npm run build` → debe fallar.
5. `node scripts/instantanea-demo.mjs "$TMPDIR/inst-demo" && CONTENIDO_EXIGIR=1 CONTENIDO_DIR="$TMPDIR/inst-demo" CONTENIDO_CLAVE_PUBLICA="$TMPDIR/inst-demo.pub.pem" npm run build && test -f dist/cases/caso-demo/index.html && test -f dist/en/cases/caso-demo/index.html && test -f dist/cases/demo-english-only/index.html && grep -q "Caso de demostración" dist/cases/caso-demo/index.html`
   → salida 0.
6. `--rojo`: `node scripts/instantanea-demo.mjs "$TMPDIR/inst-mala" && echo x >> "$TMPDIR/inst-mala/contenido.json" && CONTENIDO_DIR="$TMPDIR/inst-mala" CONTENIDO_CLAVE_PUBLICA="$TMPDIR/inst-mala.pub.pem" npm run build`
   → debe fallar (instantánea alterada; no cae al respaldo).
7. `! grep -rn "FILAMENT_API\|lib/cms" src .env.example README.md` → salida 0. (`deploy.yml` conserva sus
   referencias: se retira en otro plan. `quality.yml` conserva `FILAMENT_API_TOKEN` en su grep de secretos.)
8. `node scripts/check-dossier.mjs` → salida 0.
9. Final: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0.

**Aceptación:** las nueve verificaciones en el estado indicado; `git status` limpio; ningún archivo de clave
privada ni instantánea queda dentro del repo; el HTML de los casos existentes no cambia salvo el atributo `href`
de sus enlaces.

## Fuera de alcance

- Proyectos, bitácora, CV y cualquier pantalla o ruta nueva distinta de `/en/cases/<slug>/` (requieren mostrar el
  diseño a César antes).
- Descarga de la instantánea desde R2, compuerta contra instantáneas antiguas, workflow `publicar-sitio.yml` y
  retiro de `deploy.yml`: viven en el repo privado del backend y van en su propio plan.
- Copia de `medios/` al sitio: llega con las pantallas que los usen.
- Cualquier cambio visual, de dependencias no nombradas aquí, o de `dossier-preview.yml`.
- Push, PR y despliegue.

PLAN_LISTO
