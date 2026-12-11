# Plan: exclusión de Graneros y muni-kit del portafolio publicado (sub-plan a)

Repo: `Hefesto-spa/portafolio` · rama `feature/portafolio-exclusion` desde `hefesto/develop` (0ac3c3d).
Entidad: **Hefesto / personal**. Sub-plan (a) de cinco en que se partió `portafolio-rediseno` (bloqueado en la
ronda 6). Va primero porque el sitio publicado hoy (`cesarbugueno.dev`) nombra a la Municipalidad de Graneros.
**No rediseña nada**: mantiene la portada «dossier verde» actual y solo cambia contenido, guardas y conteos.

## Datos de cliente: no

Sitio estático y público. No hay datos personales de terceros. Este plan **quita** menciones a una institución; no
agrega ninguna.

## Objetivo

Que ningún archivo del repo público ni del build (`dist/`) nombre a la Municipalidad de Graneros, muni-kit, Codelco,
«institucional/institutional» ni la marca retirada «KraftDo». Únicos textos de reemplazo permitidos:
«Sector público» / «Public sector» (sin nombre ni detalle) y «Producto NFC/QR propio, hoy parte de Hefesto» /
«Own NFC/QR product, now part of Hefesto».

## Diagnóstico

Regex de veto: `/graneros|municipal|muni-kit|codelco|institucional|institutional|kraftdo/i`. Corrida por el
arquitecto sobre todo `git ls-files` en 0ac3c3d: coinciden solo estos archivos.

1. `src/data/dossier.ts`
   - `:70` y `:171` (`caseDisclaimer`): «sistemas institucionales» / «Institutional systems».
   - `:73-83` y `:174-184`: proyecto `recovery`, kicker «SECTOR PÚBLICO / INCIDENT RESPONSE», con contexto y
     contribución de trabajo institucional (`:77-78`, `:178`). Es detalle de un empleador público: se elimina el
     proyecto completo.
   - `:115-124` y `:216-225`: proyecto `kraftdo` (`:118`, `:219` nombran «KraftDo»).
   - `:140` «Ilustre Municipalidad de Graneros», `:241` «Municipality of Graneros».
   - `:142`, `:243`: organización «KraftDo».
   - `:92-93`, `:193-194`: enlace a `github.com/buguenocesar92/laravel-anonimizacion`. Ese repo hoy es
     `Hefesto-spa/laravel-anonimizacion` y es **privado**: el enlace da 404 y el `proof` dice «público
     verificable», que es falso. Se quita el enlace y se corrige el texto (no es entidad vetada, pero publica algo
     falso; César decide si vuelve a ser público).
2. `src/i18n/ui.ts:32-33` y `:68-69`: `subtitle` dice «arquitecturas institucionales» / «institutional
   architectures». La clave no se usa en ningún componente.
3. `src/content/cases/aislamiento-docker-rootless.md:16`: «Varios sistemas institucionales…». Borrador de
   procedencia institucional. `src/content/cases/portable-migrations-gate.md:12`: «Draft: replace this text…»
   (borrador sin evidencia). `deploy.yml` no define `CONTENIDO_DIR`, así que hoy producción publica estos dos
   borradores como páginas `/cases/<slug>/` desde el respaldo local (`src/lib/contenido/index.ts:56-60`, glob
   `../../content/cases/*.md`). Se borran los dos; con el directorio vacío el glob devuelve `{}` y
   `getStaticPaths` queda vacío.
4. `.github/workflows/quality.yml:37`: nombra `KRAFTDO_SUPERADMIN_EMAIL` como patrón de la guarda de secretos del
   `dist`. Se generaliza a `[A-Z_]*SUPERADMIN_EMAIL` (atrapa la variable anterior y no nombra la marca), así
   `quality.yml` no necesita excepción.
5. Acoples con el número de proyectos (al quitar `recovery` quedan 4):
   - `src/components/Landing.astro:14`: `categoryOf` menciona `'recovery'`.
   - `:16`: `counts` fijo `{all:…,platform:2,security:2,infra:1}`.
   - `:91`: `{project.number} / 05` fijo.
   - `scripts/check-dossier.mjs:18-19,21` afirman textos del proyecto `recovery`.
   - `scripts/verify-dossier-browser.mjs:12,15,19,27,35,47` esperan 5 proyectos y 2 en «security»
     (lo corre `.github/workflows/dossier-preview.yml:40-41` en cada PR).
6. No hay guarda del build: `quality.yml:26-40` corre `check-dossier`, tests, typecheck y build, pero nada
   comprueba que `dist/` esté libre de las entidades vetadas. Y quien publica es `deploy.yml:31-40` (build y
   subida de `dist` a GitHub Pages y Cloudflare), que también corre por `workflow_dispatch` y
   `repository_dispatch: cms-updated` (`deploy.yml:6-8`) sin pasar por la CI: la guarda tiene que ir **también**
   en `deploy.yml`, entre el build (`:31-36`) y la subida (`:37`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es reemplazo de contenido más una guarda de texto; no hay tres
  variantes ni acoplamiento probado que lo justifique.

## Restricciones para el constructor

- **No tocar**: `src/lib/contenido/**`, `tests/contenido/**`, `tests/ci/**`, `tests/seo/**`,
  `.github/workflows/deploy.yml` (salvo el único paso que agrega la Tarea 2), `.github/workflows/dossier-preview.yml`, `public/**`, `astro.config.mjs`,
  `src/pages/**`, `src/components/CasePage.astro`, `src/components/CaseCard.astro`, `src/styles/**`, y el bloque de
  `scripts/check-dossier.mjs` desde `// Higiene de repo público` (línea 30) hasta el final: **byte a byte**.
- **Contenido**: solo los textos literales de este plan. No inventar métricas, URLs, correos ni perfiles.
- **Sin dependencias nuevas.** Sin Docker, sin `git push`, sin PR, sin merge, sin `bash -x`, sin `pkill -f`.
  `npm ci` sí (no hay `node_modules`). Commit local por tarea con `git commit --only -- <rutas>`, mensaje en
  español, sin atribución a IA. No editar este plan ni `verificacion.txt`.
- Los tests de este plan van **tal cual**; si uno no puede pasar sin cambiarlo, `bloqueo.md`.

## Tarea 1: Contenido sin entidades vetadas y borradores fuera

Archivos:
- crear `tests/portafolio/exclusion.test.ts` (abajo, literal) → correrlo **en rojo** primero.
- `src/data/dossier.ts`:
  - borrar el proyecto `recovery` en `es` y `en` (objeto completo).
  - renumerar `number` de los 4 restantes en orden: `privacy` `'01'`, `platform` `'02'`, `scaffold` `'03'`,
    `nfc-qr` `'04'`. `emphasis:true` pasa a `privacy` (en `es` y `en`).
  - `caseDisclaimer` es: `'Los proyectos privados se describen de forma general; no exponen configuraciones, personas ni infraestructura interna.'`
    en: `'Private projects are described at a high level to avoid disclosing internal configurations, people or infrastructure.'`
  - proyecto `privacy`: quitar `link` (es y en). `proof` es:
    `'Paquete Laravel propio; el repositorio no es público por ahora. El cumplimiento depende de cada implementación.'`
    en: `'Own Laravel package; the repository is not public for now. Compliance depends on each implementation.'`
    Encima del objeto `privacy` de `es`, la línea
    `// TODO(César): agregar enlace solo si el paquete de anonimización vuelve a ser público.`
  - proyecto `kraftdo` → `id:'nfc-qr'`. `summary` es:
    `'Producto NFC/QR propio, hoy parte de Hefesto: experiencias NFC/QR con un ecosistema SaaS, administración, APIs y automatizaciones.'`
    en: `'Own NFC/QR product, now part of Hefesto: NFC/QR experiences connected to a SaaS ecosystem with administration and integrations.'`
    `proof` es: `'Producto propio, hoy parte de Hefesto. No se presentan métricas de usuarios, ventas o disponibilidad.'`
    en: `'Own product, now part of Hefesto. No sales, user or uptime metrics are claimed.'` El resto del objeto igual.
  - `experience.rows`:
    - fila de Graneros es → `{period:'2026 — HOY',role:'Software Engineering & DevSecOps',organization:'Sector público',text:'Desarrollo de sistemas y seguridad defensiva.'}`
      en → `{period:'2026 — NOW',role:'Software Engineering & DevSecOps',organization:'Public sector',text:'Application development and defensive security.'}`
    - fila KraftDo es → `organization:'Producto NFC/QR propio, hoy parte de Hefesto'`; en →
      `organization:'Own NFC/QR product, now part of Hefesto'` (period, role y text iguales).
- `src/i18n/ui.ts`: `subtitle` es = `'Del código al servidor. Desarrollo plataformas, recupero sistemas heredados y diseño controles de seguridad que se sostienen en producción.'`;
  en = `'From source code to production infrastructure. I build platforms, recover legacy systems and design security controls that hold up beyond the diagram.'`
  (son los `heroCopy` de `dossier.ts`). Nada más del archivo.
- `git rm src/content/cases/aislamiento-docker-rootless.md src/content/cases/portable-migrations-gate.md`
  (incluir las rutas en el `git commit --only`).
- `src/components/Landing.astro`:
  - `:14-15` → `const categoryOf = (id:string) => id === 'privacy' ? 'security' : id === 'platform' ? 'infra' : 'platform';`
  - `:16` → conteo derivado de los datos, no fijo:
    `const counts: Record<string,number> = {all:d.projects.length,platform:0,security:0,infra:0};`
    seguido de `for (const p of d.projects) counts[categoryOf(p.id)]++;`
  - `:91` → `<span>{project.number} / {String(d.projects.length).padStart(2,'0')}</span>`. Nada más del archivo.
- `scripts/check-dossier.mjs`: solo las líneas 18, 19 y 21 cambian a, respectivamente,
  `assert.match(data, /Seguridad integrada al código/);`, `assert.match(data, /Security inside the codebase/);`,
  `assert.match(data, /hoy parte de Hefesto/);`. La 20 y todo lo demás, igual.
- `.github/workflows/quality.yml:37`: dentro de la regex de la guarda de secretos, `KRAFTDO_SUPERADMIN_EMAIL` pasa a
  `[A-Z_]*SUPERADMIN_EMAIL` (el resto de la línea igual; nada más del archivo en esta tarea). Sin esto el test de
  exclusión no puede pasar: `quality.yml` no está exceptuado.
- `scripts/verify-dossier-browser.mjs`: el número `5` de las líneas 12, 19, 27, 35 y 47 pasa a `4`; el mensaje
  de la 19 a `'All restores four entries'`; la línea 15 pasa a esperar `1` con mensaje
  `'Security should filter one entry'`. Nada más.

Test `tests/portafolio/exclusion.test.ts` (literal):

```ts
import { execFileSync } from 'node:child_process';
import { readFileSync } from 'node:fs';
import { describe, expect, it } from 'vitest';
import { dossier } from '../../src/data/dossier';

const VETADO = /graneros|municipal|muni-kit|codelco|institucional|institutional|kraftdo/i;
const PROPIOS = new Set([
  'tests/portafolio/exclusion.test.ts',
  'tests/portafolio/check-exclusion.test.ts',
  'scripts/check-exclusion.mjs',
]);
const BINARIO = /\.(ico|png|jpe?g|webp|avif|gif|woff2?|ttf|otf|eot|webm|mp4|pdf|zip|gz)$/i;

function archivosDelRepo(): string[] {
  return execFileSync('git', ['ls-files', '-z', '--cached', '--others', '--exclude-standard'], { encoding: 'utf8' })
    .split('\0')
    .filter((f) => f && !BINARIO.test(f) && !PROPIOS.has(f))
    .filter((f) => !f.startsWith('.superpowers/') && !f.startsWith('node_modules/') && !f.startsWith('dist/'));
}

function leerSiExiste(f: string): string {
  try { return readFileSync(f, 'utf8'); } catch { return ''; }
}

describe('exclusión de entidades ajenas a Hefesto', () => {
  it('recorre el repo de verdad (no una lista vacía)', () => {
    expect(archivosDelRepo().length).toBeGreaterThan(40);
    expect(archivosDelRepo()).toContain('src/data/dossier.ts');
  });

  it('ningún archivo del repo menciona a la Municipalidad, muni-kit, Codelco, «institucional» ni KraftDo', () => {
    const fugas = archivosDelRepo().filter((f) => VETADO.test(leerSiExiste(f)));
    expect(fugas).toEqual([]);
  });

  it('el empleador público aparece solo como «Sector público», sin detalle', () => {
    expect(dossier.es.experience.rows.map((r) => r.organization)).toContain('Sector público');
    expect(dossier.en.experience.rows.map((r) => r.organization)).toContain('Public sector');
    expect(dossier.es.experience.rows.find((r) => r.organization === 'Sector público')?.text).toBe('Desarrollo de sistemas y seguridad defensiva.');
    expect(dossier.en.experience.rows.find((r) => r.organization === 'Public sector')?.text).toBe('Application development and defensive security.');
    expect(JSON.stringify(dossier)).not.toMatch(/incident response|recuperar lo que otros|recover what others/i);
    expect(dossier.es.projects.map((p) => p.id)).not.toContain('recovery');
  });

  it('el producto NFC/QR se nombra como producto propio, hoy parte de Hefesto', () => {
    expect(dossier.es.experience.rows.map((r) => r.organization)).toContain('Producto NFC/QR propio, hoy parte de Hefesto');
    expect(dossier.en.experience.rows.map((r) => r.organization)).toContain('Own NFC/QR product, now part of Hefesto');
    expect(dossier.es.projects.map((p) => p.id)).toEqual(['privacy', 'platform', 'scaffold', 'nfc-qr']);
    expect(dossier.en.projects.map((p) => p.id)).toEqual(dossier.es.projects.map((p) => p.id));
    expect(dossier.es.projects.map((p) => p.number)).toEqual(['01', '02', '03', '04']);
  });

  it('no enlaza el repositorio privado de anonimización ni lo llama público', () => {
    const json = JSON.stringify(dossier);
    expect(json).not.toMatch(/laravel-anonimizacion/);
    expect(dossier.es.projects.every((p) => p.link === undefined || !/anonimizacion/.test(p.link.url))).toBe(true);
    expect(dossier.en.projects.every((p) => p.id !== 'privacy' || p.link === undefined)).toBe(true);
    expect(dossier.es.projects.find((p) => p.id === 'privacy')?.proof).toMatch(/no es público/);
    expect(dossier.en.projects.find((p) => p.id === 'privacy')?.proof).toMatch(/not public/);
  });

  it('los borradores de casos ya no existen', () => {
    const vivos = execFileSync('git', ['ls-files', '--', 'src/content/cases/aislamiento-docker-rootless.md', 'src/content/cases/portable-migrations-gate.md'], { encoding: 'utf8' });
    expect(vivos.trim()).toBe('');
  });

  it('la portada no fija el número de proyectos', () => {
    const landing = readFileSync('src/components/Landing.astro', 'utf8');
    expect(landing).not.toContain('/ 05');
    expect(landing).not.toMatch(/platform:2,security:2,infra:1/);
    expect(landing).not.toContain("'recovery'");
  });
});
```

Verificación (con `verificar.sh portafolio-exclusion 1 …`):
1. `--rojo 'npx vitest run tests/portafolio/exclusion.test.ts'` antes de tocar el contenido (debe fallar).
2. `npx vitest run tests/portafolio/exclusion.test.ts` → 7 tests verdes.
3. `npm test` → toda la suite verde.
4. `node scripts/check-dossier.mjs` → `Engineering dossier: content, privacy and progressive UX guards passed.`
5. `npm run typecheck` → sin errores.
6. `npm run build && test -z "$(find dist -path '*/cases/*' -name '*.html')"` (sin `CONTENIDO_DIR`) → salida 0.
7. `git diff 0ac3c3d -- scripts/check-dossier.mjs | grep -c '^[-+][^-+]'` → `6` (3 líneas quitadas, 3 agregadas).
8. Portada coherente en el build (tras el paso 6):
   `node -e "const fs=require('fs');for(const f of ['dist/index.html','dist/en/index.html']){const h=fs.readFileSync(f,'utf8');const n=r=>(h.match(r)||[]).length;if(n(/data-project-category=\"/g)!==4||n(/data-project-category=\"security\"/g)!==1||n(/data-project-category=\"infra\"/g)!==1||n(/data-project-category=\"platform\"/g)!==2||!/01 \/ 04/.test(h)||/\/ 05/.test(h)){console.error('portada incoherente: '+f);process.exit(1)}}"`
   → salida 0.

`verify-dossier-browser.mjs` (navegador) no se ejecuta en local: corre en GitHub (`dossier-preview.yml`) cuando el
coordinador abra el PR.

Criterios de aceptación: los 7 tests verdes; suite, typecheck, build y `check-dossier` verdes; la portada ES y EN
muestra 4 proyectos con filtros coherentes; no quedan páginas de caso en `dist/`.

## Tarea 2: Guarda del build contra entidades vetadas

Archivos:
- crear `tests/portafolio/check-exclusion.test.ts` (abajo, literal) → en rojo primero (el script no existe).
- crear `scripts/check-exclusion.mjs` (ESM, solo `node:*`, sin dependencias). Contrato exacto:
  - uso `node scripts/check-exclusion.mjs [dir]`, `dir` por omisión `dist`.
  - si `<dir>/index.html` no existe: `console.error('check-exclusion: <dir>/index.html no existe; ¿corrió el build?')` y `process.exit(2)`.
  - recorre `<dir>` recursivo con `lstatSync`: los directorios se recorren; los enlaces simbólicos se omiten (no se
    siguen) y no cuentan; los archivos cuyo nombre cumple
    `/\.(ico|png|jpe?g|webp|avif|gif|woff2?|ttf|otf|eot|webm|mp4|pdf|zip|gz)$/i` se omiten y no cuentan; el resto
    de archivos regulares se lee como UTF-8. `<n>` cuenta **solo** los archivos regulares leídos como texto.
  - regex `const VETADO = /graneros|municipal|muni-kit|codelco|institucional|institutional|kraftdo/i;`
  - por cada archivo que coincide, una línea en stderr `check-exclusion: <ruta relativa a dir, con />`; al final,
    si hubo alguno, `process.exit(1)`.
  - si no hubo: `console.log('check-exclusion: <n> archivos revisados en <dir>, sin entidades vetadas.')` y salida 0.
- `.github/workflows/quality.yml`: un paso nuevo **inmediatamente después** de `Astro production build`:
  ```yaml
        - name: Build without vetoed entities
          run: node scripts/check-exclusion.mjs dist
  ```
  Nada más del archivo (la línea 37 ya la cambió la Tarea 1).
- `.github/workflows/deploy.yml`: el mismo paso, con la misma indentación que los demás pasos del job `build`,
  **entre** el paso `Build Astro SSG …` (que termina en `:36`) y `Upload artifact for GitHub Pages` (`:37`):
  ```yaml
        - name: Build without vetoed entities
          run: node scripts/check-exclusion.mjs dist
  ```
  Nada más del archivo.

Test `tests/portafolio/check-exclusion.test.ts` (literal):

```ts
import { spawnSync } from 'node:child_process';
import { mkdirSync, mkdtempSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { afterEach, describe, expect, it } from 'vitest';

const dirs: string[] = [];
function sitio(archivos: Record<string, string>): string {
  const dir = mkdtempSync(join(tmpdir(), 'check-exclusion-'));
  dirs.push(dir);
  for (const [ruta, texto] of Object.entries(archivos)) {
    mkdirSync(join(dir, ruta, '..'), { recursive: true });
    writeFileSync(join(dir, ruta), texto);
  }
  return dir;
}
const correr = (dir: string) => spawnSync(process.execPath, ['scripts/check-exclusion.mjs', dir], { encoding: 'utf8' });

afterEach(() => { for (const d of dirs.splice(0)) rmSync(d, { recursive: true, force: true }); });

describe('scripts/check-exclusion.mjs', () => {
  it('falla si no hay build (sin index.html)', () => {
    const r = correr(join(tmpdir(), 'no-existe-check-exclusion'));
    expect(r.status).toBe(2);
    expect(r.stderr).toContain('index.html no existe');
    expect(correr(sitio({ 'otra.html': '<p>x</p>' })).status).toBe(2);
  });

  it('pasa con un build limpio', () => {
    const r = correr(sitio({ 'index.html': '<h1>Sector público</h1>', 'en/index.html': '<h1>Public sector</h1>', '_astro/a.js': 'x' }));
    expect(r.status).toBe(0);
    expect(r.stdout).toContain('3 archivos revisados');
    expect(r.stdout).toContain('sin entidades vetadas');
  });

  it('falla y nombra el archivo si una página anidada menciona a la municipalidad', () => {
    const r = correr(sitio({ 'index.html': '<h1>ok</h1>', 'cases/x/index.html': '<p>Municipalidad de GRANEROS</p>' }));
    expect(r.status).toBe(1);
    expect(r.stderr).toContain('cases/x/index.html');
  });

  it('revisa también JS, XML y archivos sin extensión', () => {
    expect(correr(sitio({ 'index.html': 'ok', '_astro/app.js': 'const m="KraftDo"' })).status).toBe(1);
    expect(correr(sitio({ 'index.html': 'ok', 'sitemap-0.xml': '<loc>/institucional/</loc>' })).status).toBe(1);
    expect(correr(sitio({ 'index.html': 'ok', 'CNAME': 'muni-kit.cl' })).status).toBe(1);
  });

  it('ignora binarios', () => {
    const r = correr(sitio({ 'index.html': 'ok', 'media/a.webp': 'codelco' }));
    expect(r.status).toBe(0);
    expect(r.stdout).toContain('1 archivos revisados');
  });
});
```

Verificación (con `verificar.sh portafolio-exclusion 2 …`):
1. `--rojo 'npx vitest run tests/portafolio/check-exclusion.test.ts'` antes de crear el script.
2. `npx vitest run tests/portafolio` → 12 tests verdes (7 + 5).
3. `npm test` → suite completa verde (incluye `tests/ci/politica-workflows.test.ts`).
4. `npm run build && node scripts/check-exclusion.mjs dist` → salida 0 y la línea `sin entidades vetadas`.
5. `grep -n 'check-exclusion.mjs dist' .github/workflows/deploy.yml .github/workflows/quality.yml` → una línea en
   cada archivo; `grep -c 'KRAFTDO' .github/workflows/quality.yml` → `0`.

## Verificación final

`verificar.sh portafolio-exclusion final` con, en este orden: `npm test`, `npm run typecheck`,
`node scripts/check-dossier.mjs`, `npm run build && node scripts/check-exclusion.mjs dist`,
`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (si alguno de los dos no está instalado,
registrar el `command -v` en rojo y seguir: no reemplazarlo por otro).
La suite del navegador (`verify-dossier-browser.mjs`) corre en GitHub (`dossier-preview.yml`).

## Fuera de alcance

- Rediseño de la portada (sub-planes b-e: hero Three.js/GSAP, casos y videos, Ecosistema, accesibilidad y CWV).
- Reescribir el historial de git (los commits viejos siguen nombrando a Graneros): lo decide César.
- Release a `main` y despliegue: no en esta tanda. **Hasta el release a `main`, el sitio en producción sigue
  nombrando a Graneros** (y Cloudflare Pages `cesarbugueno-dev` y GitHub Pages pueden servir builds anteriores):
  conviene desplegar este sub-plan pronto. Tras el despliegue, comprobar
  `curl -s https://cesarbugueno.dev/ | grep -ciE 'graneros|kraftdo|institucional'` → `0`, y lo mismo con `/en/`.
- Correo, LinkedIn, foto y video propio de César; si el paquete de anonimización vuelve a ser público.
- Contenido de la instantánea firmada del CMS (`CONTENIDO_DIR`): no se usa en el despliegue actual.

PLAN_LISTO
