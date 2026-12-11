# Plan: compuerta de LCP con Lighthouse en los PR hacia main — calify-fit

Repo `buguenocesar92/calify-fit`, rama `ci/claude-lighthouse-lcp` creada desde `origin/feature/claude-integracion-20261121`
(HEAD de partida `7c8b141`). El PR de este carril va contra `feature/claude-integracion-20261121`; el PR #10 lleva esa
rama a `main`.

Objetivo: un job liviano de GitHub Actions que corra SOLO en `pull_request` con base `main` (y a mano por
`workflow_dispatch`), una sola corrida móvil, sin matriz, en `ubuntu-24.04` de GitHub, que FALLE si el LCP pasa de
2500 ms. Reutiliza la compuerta existente de CF-7 (`scripts/lighthouse.mjs` + `scripts/lighthouse-gate.mjs`): no se
duplica ningún umbral ni se agrega ninguna dependencia.

Variable usada en los comandos: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman (este plan NO tiene `## Docker permitido`), inspeccionar contenedores o procesos ajenos, leer
  `.env`, entornos o credenciales ajenas.
- Prohibido editar a mano `verificacion.txt` (es de solo anexar) y cambiar tests para que pasen.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Regla de César (2-dic), nada de carga en el Xeon: el constructor NO corre `npm run build`, `astro build`,
  `npm run check`, `tsc`, `npm test` completo, `npm run lighthouse`, `playwright install`, Playwright/E2E ni
  Lighthouse. Solo corre: la instalación única del Paso 0, los `vitest run` puntuales de abajo (archivos nombrados),
  `node --check` y los comandos `git` del plan.
- Nunca definir `CARGA_MAX*` ni usar `nice`/`ionice`; no editar `~/bin/carga-segura` ni la skill. NUNCA envolver al
  constructor en `carga-segura` (solo el `npm ci` del Paso 0 va por `carga-segura`, como comando suelto).
- Sin push, sin PR, sin `gh`: el push, el PR y la evidencia remota los hace el arquitecto.
- Prohibido usar `secrets.*`, tokens, `temporary-public-storage`, `@lhci/cli` o cualquier subida de informes.
- Rutas cerradas (únicos archivos que se crean o cambian): `scripts/lighthouse-gate.mjs`, `scripts/lighthouse.mjs`,
  `tests/lighthouse-formatos.test.ts`, `.github/workflows/lighthouse.yml`, `tests/ci-lighthouse.test.ts`,
  `tests/workflows-runner.test.ts`. `package.json` y `package-lock.json` NO se tocan.
- Si algo es imposible, escribirlo en `.superpowers/minimax/calify-lighthouse-lcp/bloqueo.md` y detenerse.

## Diagnóstico

- **La compuerta ya existe (CF-7, commit `df0e90a`).** `scripts/lighthouse-gate.mjs:4` fija
  `THRESHOLDS = { performance: 90, accessibility: 100 }` y `scripts/lighthouse-gate.mjs:47` fija
  `METRIC_LIMITS = { lcpMs: 2500 }`; `evaluateMetrics` (`:49-57`) rechaza `lcpMs > 2500` y también la falta de
  medición. `scripts/lighthouse.mjs:76-79` aplica `evaluateGate` y `evaluateMetrics` a la corrida mediana y marca
  `failed`; `:93` sale con código 1. `tests/lighthouse-lcp.test.ts:8-11` y `:29-33` ya fijan el tope en 2500 y que el
  script lo aplica. **El job nuevo invoca ese script tal cual**: el umbral vive en un solo lugar.
- `package.json:16`: script `"lighthouse": "node scripts/lighthouse.mjs"`. `package.json:43`: `lighthouse ^13.6.0` ya es
  devDependency (lock: 13.6.0); `@playwright/test` 1.65.0 (`package.json:33`) da el Chromium
  (`scripts/lighthouse.mjs:11` y `:56`, `CHROME_PATH: chromium.executablePath()`). **`@lhci/cli` no está y no hace
  falta**: nada de `npx` de versiones sueltas.
- **Lo que falta para "una sola corrida móvil":** `scripts/lighthouse.mjs:62` mide siempre móvil Y escritorio, y
  `:18` corre 3 veces por formato salvo `LH_RUNS`. `LH_RUNS=1` ya existe; falta una forma de pedir solo móvil. Se
  agrega `LH_FORMATS` (Tarea 1) con una función pura `selectFormats` en `lighthouse-gate.mjs`, probada con vitest.
  Sin `LH_FORMATS` el comportamiento local no cambia (móvil + escritorio).
- **La compuerta completa también exige performance ≥ 90 y accesibilidad 100** (`lighthouse-gate.mjs:4`,
  `lighthouse.mjs:77-79`). Se mantiene a propósito: es la compuerta de CF-7 y separarla duplicaría la lógica. Riesgo
  anotado: una sola corrida en un runner compartido es ruidosa; si el puntaje de performance oscila, el ajuste se
  decide aparte (Fuera de alcance), no bajando umbrales aquí.
- **Línea base:** `docs/lighthouse/lighthouse-movil.json` (12-nov) registra `lcpMs: 2741.448` con performance 95; el
  commit `3c42bda` sacó Recharts del JS inicial después. El job puede salir rojo en el PR #10 si el LCP sigue sobre
  2500: eso es la compuerta funcionando.
- **El script exige el sitio construido** (`lighthouse.mjs:24-27`: `dist/index.html` y `dist/precache.json`) y su
  cabecera (`:3`) indica `astro build` + `node scripts/write-precache.mjs`. El job usa exactamente eso (sin
  `astro check`, que ya corre `ci.yml:23`, ni `write-headers`, que el servidor local no usa). `ci.yml:25` construye sin
  variables de entorno, así que el build no necesita valores ni secretos.
- **Chromium en el runner:** `ubuntu-24.04` no trae el Chromium de Playwright; se instala con
  `npx --no-install playwright install --with-deps chromium` (versión del lock, descarga desde la CDN de Playwright; no
  sube nada). En `ubuntu-24.04` AppArmor restringe los user namespaces sin privilegios y el sandbox de Chromium lanzado
  por chrome-launcher no arranca: `LH_CHROME_FLAGS='--headless=new --no-sandbox'` (`lighthouse.mjs:19` ya lee esa
  variable). Aceptable: runner efímero que solo carga el `dist/` propio desde `127.0.0.1`.
- **`.github/workflows/ci.yml:13`** decide el runner con `vars.RUNNER_CI`; el job nuevo NO copia esa expresión:
  va SIEMPRE en `ubuntu-24.04` literal (regla de César, 2-dic). Acciones fijadas por SHA como `ci.yml:15` y `ci.yml:18`
  (`actions/checkout@3d3c42e…` v7.0.1, `actions/setup-node@949feb2…` v7.1.0), Node `'24'` y `cache: 'npm'`
  (`ci.yml:20-21`).
- **Choque con un test existente:** `tests/workflows-runner.test.ts:94-107` rechaza cualquier runner fijo
  `ubuntu-*` y `:117-124` exige la expresión del Xeon en todo job salvo firma/attest/SBOM (`:12`). Esa política es del
  22-nov y la regla del 2-dic la reemplaza para este job. La Tarea 2 agrega una excepción explícita y cerrada
  (`lighthouse.yml/lcp`) y un caso que exige `ubuntu-24.04` literal para ella; las demás reglas del archivo no cambian.
- **Convención de tests:** vitest (`package.json:11`, `"test": "vitest run"`), archivos `tests/*.test.ts`, y los
  tests de workflows parsean YAML con `yaml` (devDependency, `tests/workflows-runner.test.ts:2`). Por eso los tests de
  aceptación son `.test.ts` de vitest y no `node:test` (un `.test.mjs` con `node:test` lo recogería igual el `include`
  por omisión de vitest y fallaría como «No test suite found»).
- **Sin `node_modules` en el worktree:** el Paso 0 instala una vez para poder correr vitest puntual.
- **Disparo:** con `pull_request: branches: [main]` el job NO corre en el PR de este carril (base
  `feature/claude-integracion-20261121`); en ese PR corre `ci.yml` (`on: pull_request` sin filtro, `ci.yml:4`), que
  ejecuta `npm run check` y `npm test` con los tests nuevos. La prueba real del job es el PR #10.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: es una función pura de selección (`selectFormats`) más un workflow declarativo y sus tests;
un Strategy por formato o un objeto de configuración agregarían estructura sin variación real (son dos formatos fijos).

## Paso 0: instalar dependencias una vez (sin evidencia, no es un test)

```
~/bin/carga-segura calify-npm-ci -- npm ci --no-audit --no-fund --ignore-scripts
```

Solo una vez, desde la raíz del worktree. No repetir, no `npm install`, no tocar el lock. Si falla, `bloqueo.md`.

## Tarea 1: `LH_FORMATS` en la compuerta (selección de formatos)

Rutas: `scripts/lighthouse-gate.mjs`, `scripts/lighthouse.mjs`, `tests/lighthouse-formatos.test.ts`.

### Paso 1 (rojo): crear `tests/lighthouse-formatos.test.ts` exactamente así

```ts
import { readFileSync } from 'node:fs';
import { describe, expect, it } from 'vitest';
import { FORMAT_NAMES, selectFormats } from '../scripts/lighthouse-gate.mjs';

describe('LH_FORMATS: qué formatos mide la compuerta de Lighthouse', () => {
  it('sin valor mide los dos, en el orden de siempre', () => {
    expect(FORMAT_NAMES).toEqual(['movil', 'escritorio']);
    expect(selectFormats(undefined)).toEqual(['movil', 'escritorio']);
    expect(selectFormats('')).toEqual(['movil', 'escritorio']);
    expect(selectFormats('   ')).toEqual(['movil', 'escritorio']);
  });

  it('acepta uno o ambos, con espacios, y conserva el orden canónico', () => {
    expect(selectFormats('movil')).toEqual(['movil']);
    expect(selectFormats('escritorio')).toEqual(['escritorio']);
    expect(selectFormats(' escritorio , movil ')).toEqual(['movil', 'escritorio']);
  });

  it('rechaza nombres desconocidos y listas sin nombres: mejor fallar que medir nada y aprobar', () => {
    expect(() => selectFormats('tablet')).toThrow('LH_FORMATS desconocido: tablet (válidos: movil, escritorio)');
    expect(() => selectFormats('movil,mobile')).toThrow('LH_FORMATS desconocido: mobile');
    expect(() => selectFormats(',')).toThrow('LH_FORMATS sin formatos');
  });

  it('el script de medición filtra sus formatos con LH_FORMATS', () => {
    const script = readFileSync('scripts/lighthouse.mjs', 'utf8');
    expect(script).toMatch(/import\s*\{[^}]*\bselectFormats\b[^}]*\}\s*from\s*'\.\/lighthouse-gate\.mjs'/);
    expect(script).toContain('selectFormats(process.env.LH_FORMATS)');
    expect(script).toContain('ALL_FORMATS.filter(format => wanted.includes(format.name))');
  });
});
```

Rojo (falla porque `selectFormats` y `FORMAT_NAMES` no existen):

```
bash $S/verificar.sh calify-lighthouse-lcp 1 --rojo 'npx --no-install vitest run tests/lighthouse-formatos.test.ts'
```

### Paso 2 (verde): implementar

En `scripts/lighthouse-gate.mjs`, agregar al final del archivo (después de `evaluateMetrics`, línea 57):

```js
/** Formatos que mide scripts/lighthouse.mjs, en su orden. */
export const FORMAT_NAMES = Object.freeze(['movil', 'escritorio']);
/** Formatos pedidos en LH_FORMATS ("movil", "escritorio" o ambos separados por coma), en el orden de FORMAT_NAMES.
 * Sin valor: todos. Un nombre desconocido o una lista sin nombres lanza: mejor fallar que medir nada y aprobar.
 * @param {string | undefined} value @returns {string[]} */
export function selectFormats(value) {
  if (value === undefined || value.trim() === '') return [...FORMAT_NAMES];
  const names = value.split(',').map(name => name.trim()).filter(name => name !== '');
  if (!names.length) throw new Error(`LH_FORMATS sin formatos: "${value}" (válidos: ${FORMAT_NAMES.join(', ')})`);
  const unknown = names.filter(name => !FORMAT_NAMES.includes(name));
  if (unknown.length) throw new Error(`LH_FORMATS desconocido: ${unknown.join(', ')} (válidos: ${FORMAT_NAMES.join(', ')})`);
  return FORMAT_NAMES.filter(name => names.includes(name));
}
```

En `scripts/lighthouse.mjs`, tres cambios y nada más:

1. Línea 4, reemplazar por:
   `// Variables: LH_RUNS (corridas por formato, 3 por omisión), LH_CHROME_FLAGS (por omisión --headless=new) y LH_FORMATS (movil, escritorio o ambos con coma; por omisión los dos).`
2. Línea 12, agregar `selectFormats` a la importación:
   `import { METRIC_LIMITS, THRESHOLDS, evaluateGate, evaluateMetrics, pickMedianRun, selectFormats, summarize } from './lighthouse-gate.mjs';`
3. Línea 62 (`const FORMATS = [...]`), reemplazar por:

```js
const ALL_FORMATS = [{ name: 'movil', extra: /** @type {string[]} */ ([]) }, { name: 'escritorio', extra: ['--preset=desktop'] }];
/** @type {string[]} */
let wanted = [];
try { wanted = selectFormats(process.env.LH_FORMATS); } catch (e) { console.error(e instanceof Error ? e.message : e); process.exit(2); }
const FORMATS = ALL_FORMATS.filter(format => wanted.includes(format.name));
```

Verificación (literal, en este orden; todas → 0):

```
bash $S/verificar.sh calify-lighthouse-lcp 1 'node --check scripts/lighthouse.mjs && node --check scripts/lighthouse-gate.mjs'
bash $S/verificar.sh calify-lighthouse-lcp 1 'npx --no-install vitest run tests/lighthouse-formatos.test.ts tests/lighthouse-lcp.test.ts tests/lighthouse-gate.test.ts'
```

### Paso 3: commit local

```
git add -- scripts/lighthouse-gate.mjs scripts/lighthouse.mjs tests/lighthouse-formatos.test.ts && git commit --only -m "$(printf 'Permite medir solo móvil en la compuerta de Lighthouse con LH_FORMATS\n\nEl job de LCP de los PR a main necesita una sola corrida móvil y el script\nmedía siempre móvil y escritorio. Sin LH_FORMATS todo sigue igual; un nombre\ndesconocido o vacío corta con código 2 para no aprobar sin medir.')" -- scripts/lighthouse-gate.mjs scripts/lighthouse.mjs tests/lighthouse-formatos.test.ts
```

Sin Co-Authored-By ni atribución a IA.

## Tarea 2: workflow `lighthouse.yml` y excepción de runner

Rutas: `.github/workflows/lighthouse.yml`, `tests/ci-lighthouse.test.ts`, `tests/workflows-runner.test.ts`.

### Paso 1 (rojo): crear `tests/ci-lighthouse.test.ts` exactamente así

```ts
import { existsSync, readFileSync } from 'node:fs';
import { parse } from 'yaml';
import { describe, expect, it } from 'vitest';
import { METRIC_LIMITS } from '../scripts/lighthouse-gate.mjs';

const RUTA = '.github/workflows/lighthouse.yml';

type Paso = { uses?: unknown; run?: unknown; with?: Record<string, unknown>; env?: Record<string, unknown> };
type Trabajo = {
  'runs-on'?: unknown;
  'timeout-minutes'?: unknown;
  strategy?: unknown;
  'continue-on-error'?: unknown;
  steps?: Paso[];
};
type Workflow = {
  on?: Record<string, unknown>;
  permissions?: unknown;
  concurrency?: { group?: unknown; 'cancel-in-progress'?: unknown };
  jobs?: Record<string, Trabajo>;
};

const texto = () => readFileSync(RUTA, 'utf8');
const workflow = () => parse(texto()) as Workflow;
const job = (): Trabajo => workflow().jobs?.lcp ?? {};
const pasos = (): Paso[] => job().steps ?? [];
const corre = (paso: Paso, patron: RegExp) => typeof paso.run === 'string' && patron.test(paso.run);
const indice = (patron: RegExp) => pasos().findIndex(paso => corre(paso, patron));
const accion = (prefijo: string) => pasos().find(paso => typeof paso.uses === 'string' && paso.uses.startsWith(prefijo));

describe('workflow de LCP en los PR hacia main', () => {
  it('existe', () => {
    expect(existsSync(RUTA)).toBe(true);
  });

  it('se dispara solo en pull_request hacia main y a mano', () => {
    const on = workflow().on ?? {};
    expect(Object.keys(on).sort()).toEqual(['pull_request', 'workflow_dispatch']);
    expect(on.pull_request).toEqual({ branches: ['main'] });
    expect(on.workflow_dispatch ?? null).toBeNull();
  });

  it('permisos de solo lectura y concurrencia por ref', () => {
    const wf = workflow();
    expect(wf.permissions).toEqual({ contents: 'read' });
    expect(String(wf.concurrency?.group)).toContain('${{ github.ref }}');
    expect(wf.concurrency?.['cancel-in-progress']).toBe(true);
  });

  it('un solo job, en ubuntu-24.04 de GitHub, sin matriz y con 15 minutos como máximo', () => {
    expect(Object.keys(workflow().jobs ?? {})).toEqual(['lcp']);
    const trabajo = job();
    expect(trabajo['runs-on']).toBe('ubuntu-24.04');
    expect(trabajo.strategy).toBeUndefined();
    expect(trabajo['continue-on-error']).toBeUndefined();
    const minutos = trabajo['timeout-minutes'];
    expect(typeof minutos).toBe('number');
    expect(minutos as number).toBeGreaterThan(0);
    expect(minutos as number).toBeLessThanOrEqual(15);
    expect(texto()).not.toMatch(/matrix|RUNNER_CI|self-hosted/);
  });

  it('checkout y setup-node fijados por SHA, Node 24 con caché npm', () => {
    const checkout = accion('actions/checkout@');
    expect(checkout?.uses).toMatch(/^actions\/checkout@[0-9a-f]{40}$/);
    expect(checkout?.with?.['persist-credentials']).toBe(false);
    const node = accion('actions/setup-node@');
    expect(node?.uses).toMatch(/^actions\/setup-node@[0-9a-f]{40}$/);
    expect(node?.with).toEqual({ 'node-version': '24', cache: 'npm' });
  });

  it('mide con la compuerta existente: una corrida móvil y LCP de 2500 ms como máximo', () => {
    expect(METRIC_LIMITS).toEqual({ lcpMs: 2500 });
    const pkg = JSON.parse(readFileSync('package.json', 'utf8')) as { scripts?: Record<string, string> };
    expect(pkg.scripts?.lighthouse).toBe('node scripts/lighthouse.mjs');
    const medir = pasos().filter(paso => corre(paso, /lighthouse/));
    expect(medir).toHaveLength(1);
    expect(medir[0]?.run).toBe('npm run lighthouse');
    expect(medir[0]?.env).toEqual({ LH_FORMATS: 'movil', LH_RUNS: '1', LH_CHROME_FLAGS: '--headless=new --no-sandbox' });
  });

  it('instala, prepara Chromium y construye antes de medir', () => {
    const ci = indice(/^npm ci --no-audit --no-fund$/);
    const chromium = indice(/^npx --no-install playwright install --with-deps chromium$/);
    const build = indice(/^npx --no-install astro build && node scripts\/write-precache\.mjs$/);
    const medir = indice(/^npm run lighthouse$/);
    for (const i of [ci, chromium, build, medir]) expect(i).toBeGreaterThanOrEqual(0);
    expect(ci).toBeLessThan(chromium);
    expect(chromium).toBeLessThan(build);
    expect(build).toBeLessThan(medir);
  });

  it('privacidad: sin secretos y sin subir informes a ningún servicio', () => {
    const t = texto();
    expect(t).not.toContain('temporary-public-storage');
    expect(t).not.toMatch(/secrets\./);
    expect(t).not.toMatch(/upload-artifact|@lhci|lhci |curl |wget /);
  });
});
```

Rojo (falla porque el workflow no existe):

```
bash $S/verificar.sh calify-lighthouse-lcp 2 --rojo 'npx --no-install vitest run tests/ci-lighthouse.test.ts'
```

### Paso 2 (verde): crear `.github/workflows/lighthouse.yml` exactamente así

```yaml
name: Lighthouse (LCP)

# Compuerta de LCP en los PR hacia main: una corrida móvil con la compuerta de CF-7
# (scripts/lighthouse-gate.mjs: LCP de 2500 ms como máximo, performance 90 y accesibilidad 100).
# Corre siempre en GitHub (ubuntu-24.04): regla de César del 2-dic, nada de carga en el Xeon.
# El informe se queda en el runner efímero: no se sube a ningún servicio (privacidad).
on:
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: lighthouse-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lcp:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: '24'
          cache: 'npm'
      - name: Instalar dependencias
        run: npm ci --no-audit --no-fund
      - name: Instalar Chromium de Playwright
        run: npx --no-install playwright install --with-deps chromium
      - name: Construir el sitio
        run: npx --no-install astro build && node scripts/write-precache.mjs
      # --no-sandbox: en ubuntu-24.04 AppArmor impide el sandbox de Chromium lanzado por chrome-launcher;
      # el runner es efímero y solo carga el dist/ propio desde 127.0.0.1.
      - name: Medir LCP (una corrida móvil)
        run: npm run lighthouse
        env:
          LH_FORMATS: movil
          LH_RUNS: '1'
          LH_CHROME_FLAGS: --headless=new --no-sandbox
```

Notas: no agregar `strategy`, artefactos, `actions/cache`, reintentos, `continue-on-error`, `@lhci/cli`, `secrets` ni
la expresión `vars.RUNNER_CI`. No escribir en el YAML las palabras `matrix`, `self-hosted`, `RUNNER_CI` ni
`ubuntu-latest` (ni en comentarios: los tests las buscan en el texto).

Con el workflow creado, `tests/workflows-runner.test.ts` queda en rojo (runner fijo `ubuntu-24.04`). Registrarlo:

```
bash $S/verificar.sh calify-lighthouse-lcp 2 --rojo 'npx --no-install vitest run tests/workflows-runner.test.ts'
```

### Paso 3 (verde): excepción cerrada en `tests/workflows-runner.test.ts`

Tres cambios y nada más:

1. Después de la línea 12 (`const EXCEPCION_GITHUB = …;`), agregar:

```ts

/** Jobs fijos en GitHub por regla de César (2-dic: nada de carga en el Xeon): la compuerta de LCP de los PR a main. */
const FIJOS_EN_GITHUB = new Set(['lighthouse.yml/lcp']);
```

2. En el caso `'no deja runners fijos de GitHub ni self-hosted sin la etiqueta xeon-ci'` (línea 95), reemplazar
   `const malos = trabajos()` por:

```ts
    const malos = trabajos()
      .filter(({ archivo, nombre }) => !FIJOS_EN_GITHUB.has(`${archivo}/${nombre}`))
```

3. En el caso `'todos los jobs siguen la política de main: …'` (línea 118), reemplazar `const fuera = trabajos()` por:

```ts
    const fuera = trabajos()
      .filter(({ archivo, nombre }) => !FIJOS_EN_GITHUB.has(`${archivo}/${nombre}`))
```

   y, justo después del cierre de ese `it(...)` (línea 124), agregar este caso:

```ts

  it('los jobs fijos en GitHub existen y usan ubuntu-24.04 literal', () => {
    for (const clave of FIJOS_EN_GITHUB) {
      const [archivo = '', nombre = ''] = clave.split('/');
      expect(workflows.get(archivo)?.jobs?.[nombre]?.['runs-on'], clave).toBe('ubuntu-24.04');
    }
  });
```

Verificación (literal, en este orden; todas → 0):

```
bash $S/verificar.sh calify-lighthouse-lcp 2 'npx --no-install vitest run tests/ci-lighthouse.test.ts tests/workflows-runner.test.ts tests/lighthouse-formatos.test.ts tests/lighthouse-lcp.test.ts tests/lighthouse-gate.test.ts'
```

### Paso 4: commit local

```
git add -- .github/workflows/lighthouse.yml tests/ci-lighthouse.test.ts tests/workflows-runner.test.ts && git commit --only -m "$(printf 'Agrega la compuerta de LCP de Lighthouse en los PR hacia main\n\nUn job en ubuntu-24.04 de GitHub (regla del 2-dic: nada de carga en el Xeon)\ncorre una sola medición móvil con la compuerta de CF-7 y falla si el LCP pasa\nde 2500 ms. Sin secretos ni subida de informes. El test de runners admite esta\nexcepción cerrada y exige ubuntu-24.04 literal para ella.')" -- .github/workflows/lighthouse.yml tests/ci-lighthouse.test.ts tests/workflows-runner.test.ts
```

Tras el commit (→ 0: solo las seis rutas cerradas cambian respecto del punto de partida):

```
bash $S/verificar.sh calify-lighthouse-lcp 2 'test "$(git diff --name-only 7c8b141 HEAD -- . ":!.superpowers" | LC_ALL=C sort | paste -sd,)" = ".github/workflows/lighthouse.yml,scripts/lighthouse-gate.mjs,scripts/lighthouse.mjs,tests/ci-lighthouse.test.ts,tests/lighthouse-formatos.test.ts,tests/workflows-runner.test.ts"'
```

## Verificación final

El constructor, con `verificar.sh calify-lighthouse-lcp final`, uno a la vez:

1. `bash $S/verificar.sh calify-lighthouse-lcp final 'npx --no-install vitest run tests/ci-lighthouse.test.ts tests/workflows-runner.test.ts tests/lighthouse-formatos.test.ts tests/lighthouse-lcp.test.ts tests/lighthouse-gate.test.ts'` → 0.
2. `bash $S/verificar.sh calify-lighthouse-lcp final 'red-team-fuzzer .'` → 0.
3. `bash $S/verificar.sh calify-lighthouse-lcp final 'universal-pattern-detector --with-semgrep .'` → 0.

El arquitecto (no el constructor), tras `git push` de `ci/claude-lighthouse-lcp` y abrir el PR `P` contra
`feature/claude-integracion-20261121` (en ese PR corre `ci.yml`: `npm run check` con `tsc`, `npm test` completo y
`npm run build`; el job `lcp` NO corre porque la base no es `main`):

4. `bash $S/verificar.sh calify-lighthouse-lcp final 'gh pr checks P -R buguenocesar92/calify-fit --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/calify-fit --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/calify-fit --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` → 0
   (`P` = número del PR de este carril).

## Fuera de alcance

- **Verificación posterior del arquitecto:** la prueba real del job `lcp` es el PR #10 (`feature/claude-integracion-20261121`
  → `main`), tras integrar este carril: comprobar que el check `lcp` aparece, corre en `ubuntu-24.04`, termina en
  menos de 15 minutos y que su salida muestra la tabla con `LCP ms` y `compuerta`. Si sale rojo por LCP > 2500, es
  hallazgo de rendimiento para otro carril, no un defecto de este.
- Cambiar umbrales (`THRESHOLDS`, `METRIC_LIMITS`), separar la compuerta de puntajes de la de LCP, o subir `LH_RUNS`
  si una sola corrida resulta ruidosa en el runner compartido: se decide con datos del PR #10.
- `@lhci/cli`, `lighthouserc`, servidores LHCI, artefactos, subida de informes y comentarios en el PR.
- `ci.yml`, `pages.yml`, la política `RUNNER_CI`/Xeon de los demás jobs, `package.json`, `package-lock.json`,
  `docs/lighthouse/*.json`, código de `src/`, E2E y despliegue.
- `.env*` y cualquier secreto.

PLAN_LISTO
