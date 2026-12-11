# Plan `wcag-ci` — medición WCAG 2.2 AA de fábrica en el CI generado

Spec: `docs/superpowers/specs/2026-11-28-wcag-ci-design.md`. Repo Hefesto (`hefesto-scaffold`), worktree
`/home/cesar/ai-worktrees/hefesto-wcag-ci`, rama `feature/wcag-ci`. **Nada de push, PR ni CI.**

Adjuntos de copia literal en `.superpowers/minimax/wcag-ci/adjuntos/` (A = esa carpeta). Se copian con `cp` y
se verifican con `cmp`; **no se editan** (si uno parece incorrecto, escribir `bloqueo.md`).

## Diagnóstico

- El scaffold se copia a sí mismo al proyecto generado filtrado por `generador/Operaciones/Exclusiones.php:43`
  (`delArbolBase()`); `e2e/` y `.github/workflows/*` viajan salvo los excluidos en `Exclusiones.php:117-153`.
  `storage/logs` viaja vacío por las reglas de `Exclusiones.php:77-79`.
- La medición axe existe pero con el filtro copiado en tres lugares y sin informe por máquina ni excepciones:
  - `e2e/tests/accesibilidad.spec.ts:1` importa `AxeBuilder`; `:35` `NORMAS`; `:132-134` `analizar()`;
    `:169-181` filtra `serious|critical` y hace `expect(graves…).toEqual([])`.
  - `e2e/tests/sitio.spec.ts:1`, `:10` `NORMAS`, `:20-28` mismo filtro sobre `/` (la landing sigue
    `prefers-color-scheme`).
  - `presets/inertia-react/archivos/e2e/tests/consola-accesibilidad.spec.ts:1`, `:58`, `:201-203`,
    `:239-251` mismo filtro sobre `/consola` y `/consola/eventos`; `:81` `test.use({ bypassCSP: true })`
    (debe quedarse).
- `e2e/package.json:15-21` usa rangos `^4.14.0` y `^1.65.0`; el lock ya resuelve 4.14.0 y 1.65.0.
  `@axe-core/playwright` 4.14.1 es del 2026-11-24 (< 2 semanas): **no** se sube.
- `e2e/tsconfig.json:29` `include` no cubre una carpeta `wcag/`; no tiene `allowImportingTsExtensions`
  (necesario para `import … from './informe.ts'` en la prueba de `node --test`; `noEmit` ya está).
- `.github/workflows/ci.yml:243-436` (job `e2e`) es el modelo de arranque (servicios, MFA_SHOW_CODE, seed,
  build). **No se toca** (lo tocan otros carriles); el nuevo workflow es un archivo aparte.
- `tests/Generador/CiDelNucleoTest.php:13` `WORKFLOWS_HOSPEDADOS` debe incluir todo workflow raíz nuevo
  (lo exige el test «ningún workflow de la raíz queda fuera del candado», `:89-103`).
- Contrato del informe (acordado con dev-09): job `a11y`, artefacto `wcag-report` con
  `storage/a11y/wcag-report.json` de forma
  `{"version":1,"estandar":"WCAG22AA","commit":"<sha 40 hex: GITHUB_SHA o git rev-parse HEAD>","ok":bool,"bloqueantes":N,"rutas":[{"url","tema":"claro|oscuro","violaciones":[{"id","impacto","nodos":N,"exceptuada":bool}]}],"excepciones":[{"id","url","motivo"}]}`.

Archivos compartidos que se tocan **solo añadiendo**: `generador/Operaciones/Exclusiones.php` (dos reglas),
`tests/Generador/CiDelNucleoTest.php` (un nombre en la lista). No se tocan archivos de los carriles
observabilidad, registro-21719 ni propagacion (`ComandoUpgrade`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una función pura de clasificación más un ayudante que
  reemplaza tres copias del mismo filtro (Extract Function, un refactor, no un patrón); un Strategy o un
  Template Method para tres specs que solo comparten una llamada sería patternitis.

## Tarea 1 — Núcleo puro del informe y versiones fijas

Archivos:
- `e2e/wcag/informe.test.ts` ← `cp A/informe.test.ts` (literal).
- `e2e/wcag/informe.ts` (nuevo, lo escribes tú). **Sin imports de paquetes** (solo `import type` si hiciera
  falta; mejor ninguno). Sin `enum`, sin propiedades de parámetro, sin `namespace` (Node lo ejecuta con type
  stripping). Exporta exactamente:
  ```ts
  export type Tema = 'claro' | 'oscuro';
  export interface Excepcion { id: string; url: string; motivo: string; vence: string }
  export interface ViolacionAxe { id: string; impact?: string | null; nodes: readonly unknown[] }
  export interface ViolacionInforme { id: string; impacto: string; nodos: number; exceptuada: boolean }
  export interface RutaInforme { url: string; tema: Tema; violaciones: ViolacionInforme[] }
  export interface Informe {
    version: 1; estandar: 'WCAG22AA'; commit: string; ok: boolean; bloqueantes: number;
    rutas: RutaInforme[]; excepciones: Array<{ id: string; url: string; motivo: string }>;
  }
  export const NORMAS: readonly string[]; // ['wcag2a','wcag2aa','wcag21a','wcag21aa','wcag22aa']
  export function temaDe(modo: 'light' | 'dark'): Tema;
  export function validarExcepciones(datos: unknown, hoy: string): Excepcion[];
  export function clasificar(url: string, tema: Tema, violaciones: readonly ViolacionAxe[], excepciones: readonly Excepcion[]): RutaInforme;
  export function esBloqueante(v: ViolacionInforme): boolean;
  export function consolidar(rutas: readonly RutaInforme[], excepciones: readonly Excepcion[], commit: string): Informe;
  export function commitMedido(env: Record<string, string | undefined>, respaldo: () => string): string;
  export function nombreDeParte(url: string, tema: Tema): string;
  ```
  Reglas (las fija el test):
  - `validarExcepciones`: `datos` debe ser objeto con `version === 1` (si no, `Error` cuyo mensaje contiene
    `version`) y `excepciones` arreglo (si no, mensaje con `excepciones`). Cada entrada: `id` string no vacío
    (mensaje con `id`), `url` string que empieza por `/` (mensaje con `url`), `motivo` con `trim()` de 20
    caracteres o más (mensaje con `motivo`), `vence` que casa `/^\d{4}-\d{2}-\d{2}$/` y `vence >= hoy`
    comparando cadenas (mensaje con `vence`); un par (`id`,`url`) repetido → mensaje con `duplicad`. Los
    mensajes nombran el índice de la entrada. Devuelve las entradas tal cual (mismas claves).
  - `clasificar`: una entrada por violación, en orden: `impacto = v.impact ?? 'desconocido'`,
    `nodos = v.nodes.length`, `exceptuada` = existe excepción con el mismo `id` **y** la misma `url`.
    Objeto con claves en el orden `url, tema, violaciones`.
  - `esBloqueante`: `!exceptuada && (impacto === 'serious' || impacto === 'critical')`.
  - `consolidar`: si `commit` no casa exactamente `/^[0-9a-f]{40}$/` lanza `Error` con `commit` en el
    mensaje (falla cerrado: graduar rechaza un informe sin commit); claves en orden
    `version, estandar, commit, ok, bloqueantes, rutas, excepciones`;
    `bloqueantes` = cantidad de violaciones bloqueantes en todas las rutas; `ok = bloqueantes === 0 &&
    rutas.length > 0`; `rutas` ordenadas por `url` y luego `tema` (comparación de cadenas, sin mutar la
    entrada); `excepciones` mapeadas a `{ id, url, motivo }` (sin `vence`).
  - `commitMedido`: `env.GITHUB_SHA` si es una cadena no vacía; si no, `respaldo().trim()`. No valida (lo
    valida `consolidar`). El string `GITHUB_SHA` y la regex `[0-9a-f]{40}` deben aparecer en `informe.ts`.
  - `nombreDeParte`: `url` en minúsculas, todo carácter fuera de `[a-z0-9]` → `-`, colapsar guiones, quitar
    guiones de los bordes; vacío → `raiz`; resultado `${base}.${tema}.json`.
- `e2e/tsconfig.json`: añadir `"allowImportingTsExtensions": true` en `compilerOptions` e incluir
  `"wcag/**/*.ts"` en `include` (conservar el comentario y lo demás).
- `e2e/package.json`: `devDependencies` `"@axe-core/playwright": "4.14.0"` y `"@playwright/test": "1.65.0"`
  (exactas, sin `^`); `scripts` añadir exactamente
  `"test:wcag": "playwright test --config wcag.config.ts"`,
  `"test:wcag:unit": "node --test wcag/informe.test.ts"`,
  `"wcag:comprobar": "node wcag/comprobar.ts"`.
- `e2e/package-lock.json`: sincronizar la raíz del lock (`packages[""].devDependencies`) con
  `~/bin/carga-segura wcag-lock -- npm --prefix /home/cesar/ai-worktrees/hefesto-wcag-ci/e2e install --package-lock-only --ignore-scripts`.
  Los `version` resueltos deben seguir en 4.14.0 / 1.65.0 y no debe cambiar ninguna otra versión resuelta
  (revisar `git diff --stat e2e/package-lock.json`: solo líneas de la raíz).

Verificación (rojo antes de escribir `informe.ts`, verde después):
```bash
bash $S/verificar.sh wcag-ci 1 --rojo 'node --test e2e/wcag/informe.test.ts'
bash $S/verificar.sh wcag-ci 1 'node --test e2e/wcag/informe.test.ts'
bash $S/verificar.sh wcag-ci 1 'cmp .superpowers/minimax/wcag-ci/adjuntos/informe.test.ts e2e/wcag/informe.test.ts'
```
Salida esperada: `# fail 0`, 20 tests `ok`.

Criterios: el test pasa sin `node_modules`; el lock solo cambia en la raíz.

## Tarea 2 — Ayudante, config de medición, excepciones y specs

Archivos:
- `e2e/wcag-excepciones.json` ← `cp A/wcag-excepciones.json`.
- `storage/a11y/.gitignore` ← `cp A/storage-a11y.gitignore storage/a11y/.gitignore` (y `git add -f`).
- `e2e/wcag/rutas.ts`: solo `node:path`; exporta `DIR_A11Y = path.resolve('..', 'storage', 'a11y')`,
  `DIR_PARTES = path.join(DIR_A11Y, 'partes')`, `INFORME = path.join(DIR_A11Y, 'wcag-report.json')`,
  `EXCEPCIONES = path.resolve('wcag-excepciones.json')`. Comentario: rutas relativas al cwd `e2e/`, que es
  desde donde corren `npm run` y el CI (`working-directory: e2e`).
- `e2e/wcag/auditar.ts`: 
  ```ts
  export async function auditarWcag(
    page: Page, info: TestInfo, opciones: { url: string; modo: 'light' | 'dark' },
  ): Promise<{ bloqueantes: ViolacionInforme[]; detalle: string }>;
  ```
  Corre `new AxeBuilder({ page }).withTags([...NORMAS]).analyze()`, lee y valida `EXCEPCIONES`
  (`validarExcepciones(JSON, hoy)`, `hoy = new Date().toISOString().slice(0, 10)`), `clasificar(url,
  temaDe(modo), resultado.violations, excepciones)`, escribe el `RutaInforme` en
  `path.join(DIR_PARTES, nombreDeParte(url, tema))` (crear carpeta con `recursive`), adjunta el JSON completo
  de axe con `info.attach('axe-' + nombreDeParte(...), { body, contentType: 'application/json' })` y devuelve
  los bloqueantes (`esBloqueante`) y un `detalle` con una línea por bloqueante
  `• [impacto] id: help\n  → primer target` (help y target tomados de la violación axe con ese id).
  Imports locales **sin extensión** (`'./informe'`, `'./rutas'`).
- `e2e/wcag/preparar.ts` (`globalSetup`, `export default async function`): valida `EXCEPCIONES` (si falla,
  lanza: la corrida no empieza con una excepción vencida o sin motivo) y borra `DIR_PARTES` e `INFORME`
  (`fs.rmSync(..., { recursive: true, force: true })`).
- `e2e/wcag/consolidar.ts` (`globalTeardown`): lee `DIR_PARTES/*.json` (si no existe, ninguna ruta),
  `consolidar(rutas, excepciones, commitMedido(process.env, () => execFileSync('git', ['-c',
  'core.fsmonitor=false', 'rev-parse', 'HEAD'], { encoding: 'utf8' })))` (literal `'rev-parse', 'HEAD'`
  en el código; `execFileSync` de `node:child_process`, nunca una cadena de shell), escribe `INFORME` con `JSON.stringify(informe, null, 2) + '\n'`, imprime
  `WCAG 2.2 AA: <n> rutas, <b> bloqueantes, ok=<ok>` y avisa por `console.warn` cada excepción que ninguna
  violación usó. No cambia el código de salida (eso lo hace `comprobar.ts`).
- `e2e/wcag/comprobar.ts` (CLI para `node`, import local **con** `.ts`: `'./rutas.ts'`): si `INFORME` no
  existe → `console.error` y `process.exitCode = 1`; si `informe.commit` no es string que casa
  `/^[0-9a-f]{40}$/` → `console.error` (mensaje con `commit`) y `process.exitCode = 1`; si no, imprime el
  resumen (con el commit) y cada bloqueante (`url tema id impacto`) y
  `process.exitCode = informe.ok === true ? 0 : 1`.
- `e2e/wcag.config.ts`:
  ```ts
  import { defineConfig } from '@playwright/test';
  import base from './playwright.config';
  export default defineConfig({
    ...base,
    testMatch: /(accesibilidad|sitio)\.spec\.ts$/,
    globalSetup: './wcag/preparar.ts',
    globalTeardown: './wcag/consolidar.ts',
  });
  ```
  (el proyecto `setup` conserva su propio `testMatch` de `auth.setup.ts` heredado de la base).
- Los tres specs (`e2e/tests/accesibilidad.spec.ts`, `e2e/tests/sitio.spec.ts`,
  `presets/inertia-react/archivos/e2e/tests/consola-accesibilidad.spec.ts`): quitar el import de
  `AxeBuilder`, la constante `NORMAS` local, `analizar()` y el filtro `serious|critical`; en su lugar
  ```ts
  const { bloqueantes, detalle } = await auditarWcag(page, testInfo, { url: pantalla.ruta, modo });
  expect(bloqueantes, `Violaciones de accesibilidad en «${pantalla.nombre}» (${modo}):\n${detalle}`).toEqual([]);
  ```
  (en `sitio.spec.ts` la url es `'/'`). El callback del test recibe `testInfo` como segundo argumento. Import
  `import { auditarWcag } from '../wcag/auditar';`. Todo lo demás de los specs (prepararModo, esperarRecorrido,
  comprobación de 200 y de modo, contraste del recorrido, teclado, `bypassCSP`) **se conserva intacto**.
- `generador/Operaciones/Exclusiones.php`: justo después de `['excluir', 'storage/logs/*'],` (línea 79)
  añadir, con un comentario de una línea:
  ```php
  ['incluir', 'storage/a11y/.gitignore'],
  ['excluir', 'storage/a11y/*'],
  ```

Verificación (instalar dependencias de e2e por carga-segura; **sin** navegadores en esta tarea):
```bash
~/bin/carga-segura wcag-npm -- npm --prefix /home/cesar/ai-worktrees/hefesto-wcag-ci/e2e ci --ignore-scripts
bash $S/verificar.sh wcag-ci 2 'npm --prefix e2e run typecheck'
bash $S/verificar.sh wcag-ci 2 'env -C e2e npx playwright test --config wcag.config.ts --list'
bash $S/verificar.sh wcag-ci 2 'node --test e2e/wcag/informe.test.ts'
bash $S/verificar.sh wcag-ci 2 'cmp .superpowers/minimax/wcag-ci/adjuntos/wcag-excepciones.json e2e/wcag-excepciones.json'
bash $S/verificar.sh wcag-ci 2 'cmp .superpowers/minimax/wcag-ci/adjuntos/storage-a11y.gitignore storage/a11y/.gitignore'
```
Salida esperada: `tsc` sin errores; `--list` lista `auth.setup.ts` y los tests de `accesibilidad.spec.ts` y
`sitio.spec.ts` (ningún `interaccion`, `movil`, `rendimiento`, `animacion-panel`); `# fail 0`.

Criterios: ningún spec conserva `new AxeBuilder` ni `v.impact === 'serious'`; el comportamiento de los specs
fuera de la medición axe no cambia.

## Tarea 3 — Workflow `a11y`, candado Pest y clasificación del núcleo

Archivos:
- `.github/workflows/accesibilidad.yml` ← `cp A/accesibilidad.yml` (literal).
- `tests/Generador/AccesibilidadWcagEnCiTest.php` ← `cp A/AccesibilidadWcagEnCiTest.php` (literal).
- `tests/Generador/CiDelNucleoTest.php:13`: añadir `'accesibilidad'` a `WORKFLOWS_HOSPEDADOS` (en orden
  alfabético, primero). Nada más en ese archivo.

Prerrequisito (no lo hagas tú si ya existe `vendor/`): el arquitecto copia `vendor` desde el carril
observabilidad. **No corras `composer install`.** Si `vendor/bin/pest` no existe, escribe `bloqueo.md` con
ese motivo y no inventes otra instalación.

Verificación:
```bash
bash $S/verificar.sh wcag-ci 3 --rojo './vendor/bin/pest tests/Generador/AccesibilidadWcagEnCiTest.php'   # tras copiar SOLO el test, antes del workflow
bash $S/verificar.sh wcag-ci 3 '~/bin/carga-segura wcag-pest-a11y -- ./vendor/bin/pest tests/Generador/AccesibilidadWcagEnCiTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/TestAisladoViajaAlProyectoTest.php tests/Generador/CarpetasDeCacheViajanConSuGitkeepTest.php tests/Generador/Nucleo/ExclusionesTest.php'
bash $S/verificar.sh wcag-ci 3 'actionlint -config-file .github/actionlint.yaml .github/workflows/accesibilidad.yml'
bash $S/verificar.sh wcag-ci 3 'bash tools/security/check-workflow-policy.sh .'
bash $S/verificar.sh wcag-ci 3 'cmp .superpowers/minimax/wcag-ci/adjuntos/accesibilidad.yml .github/workflows/accesibilidad.yml'
bash $S/verificar.sh wcag-ci 3 'cmp .superpowers/minimax/wcag-ci/adjuntos/AccesibilidadWcagEnCiTest.php tests/Generador/AccesibilidadWcagEnCiTest.php'
```
(El orden es: copiar el test → `--rojo` → copiar el workflow y editar `CiDelNucleoTest` → verde.)
Salida esperada: Pest todo en verde; actionlint sin salida; `Política de workflows OK`.

## Verificación final

```bash
bash $S/verificar.sh wcag-ci final '~/bin/carga-segura wcag-pest -- ./vendor/bin/pest tests/Generador'
bash $S/verificar.sh wcag-ci final '~/bin/carga-segura wcag-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh wcag-ci final './vendor/bin/pint --test generador/Operaciones/Exclusiones.php tests/Generador/CiDelNucleoTest.php tests/Generador/AccesibilidadWcagEnCiTest.php'
bash $S/verificar.sh wcag-ci final 'node --test e2e/wcag/informe.test.ts'
bash $S/verificar.sh wcag-ci final 'npm --prefix e2e run typecheck'
bash $S/verificar.sh wcag-ci final 'actionlint -config-file .github/actionlint.yaml .github/workflows/accesibilidad.yml'
bash $S/verificar.sh wcag-ci final 'red-team-fuzzer .'
bash $S/verificar.sh wcag-ci final 'universal-pattern-detector --with-semgrep .'
```
Si `pint --test` falla sobre un archivo copiado literal, **no** lo formatees: escribe `bloqueo.md`.

Commits: uno por tarea, en español, sin atribución a IA, con
`git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`. Nunca push.

## Fuera de alcance

- Modificar `.github/workflows/ci.yml` (incluido quitar el paso de accesibilidad del job `e2e`: pregunta para
  César en la spec).
- Agregar rutas nuevas a la medición, descubrimiento automático de rutas, Lighthouse, pa11y.
- Correr la medición real con navegador y base de datos en local (la corre el CI; en esta máquina todo lo
  pesado va por `carga-segura` y no se levantan contenedores).
- Instalar navegadores de Playwright o `composer install`.
- Tocar archivos de los carriles observabilidad, registro-21719 y propagacion (`ComandoUpgrade`).

PLAN_LISTO
