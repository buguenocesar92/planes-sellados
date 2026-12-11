# Plan `wcag-ci-fix` — el informe WCAG no puede decir `ok:true` con el job rojo, y `commit` es la cabeza de la PR

Repo Hefesto (`hefesto-scaffold`), worktree `/home/cesar/ai-worktrees/hefesto-wcag-ci`, rama `feature/wcag-ci`
(sobre `aa8c57a`). **Nada de push, PR ni merge. No leas `.env`.**

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Adjuntos de copia literal en
`.superpowers/minimax/wcag-ci-fix/adjuntos/` (A = esa carpeta). Se copian con `cp`, se verifican con `cmp` y
**no se editan**: si uno parece incorrecto, escribe `.superpowers/minimax/wcag-ci-fix/bloqueo.md` y detente.

## Diagnóstico

Contrato que **no cambia**: `storage/a11y/wcag-report.json` con las claves, en este orden,
`version, estandar, commit, ok, bloqueantes, rutas, excepciones`. Lo lee otra compuerta («graduar»). Este plan
cambia cuándo `ok` es verdadero y de dónde sale `commit`; no agrega ni renombra claves.

**Defecto 1 — `ok:true` con el job rojo.**

- `e2e/wcag/informe.ts:235`: `ok: bloqueantes === 0 && ordenadas.length > 0`. Solo mira las partes que
  existen: no sabe cuántas se esperaban ni cómo terminó la corrida.
- `e2e/wcag/consolidar.ts:30-36`: lee los `.json` que haya en `storage/a11y/partes/`. Una ruta que no dejó
  parte simplemente no está.
- `e2e/wcag/auditar.ts:43-44`: la parte se escribe **dentro** de `auditarWcag`. En
  `e2e/tests/accesibilidad.spec.ts:131-165` la llamada está en la línea 165, después de `goto`, del
  `expect(status).toBe(200)` (140-143), de la comprobación de modo (150) y de `esperarRecorrido` (156). Si la
  prueba falla o expira antes (ingreso caído, 500, recorrido que no aparece), no hay parte.
- `e2e/wcag.config.ts:19`: la consolidación es un `globalTeardown`. Un `globalTeardown` no recibe ni la lista
  de pruebas ni su resultado: no tiene cómo saber que faltó algo.
- Consecuencia reproducible: pasan las dos pruebas de `sitio.spec.ts:19-25` (dos partes limpias de `/`) y
  fallan antes de medir las doce de `accesibilidad.spec.ts` → `npm run test:wcag` sale 1 (job rojo), el
  informe dice `ok:true, bloqueantes:0, rutas:[2]`, y `e2e/wcag/comprobar.ts:48` sale 0. El artefacto miente.
- Mismo hueco si falla una prueba del mismo job que no mide (teclado `accesibilidad.spec.ts:212`,
  `sitio.spec.ts:36`, `:45`): job rojo, informe `ok:true`.

**Defecto 2 — `commit` no es la cabeza de la PR.**

- `e2e/wcag/informe.ts:251-258`: `commitMedido` solo mira `GITHUB_SHA` y el respaldo.
- `.github/workflows/accesibilidad.yml:163-165`: el paso «Medir WCAG 2.2 AA» no pasa ningún `env`. En
  `pull_request` (`:20-21`), `GITHUB_SHA` es el commit de fusión de prueba (`refs/pull/N/merge`), que no
  existe en la rama: quien cruce el informe con la cabeza de la PR nunca lo encuentra.
  `docs/superpowers/specs/2026-11-28-wcag-ci-design.md:61` ya lo advertía como «ojo».

**Solución (probada por el arquitecto en un prototipo fuera del repo con Playwright 1.65.0 instalado).**

- Cada prueba que mide **declara** su medición al definirse, con una anotación:
  `test(titulo, { annotation: anotacionWcag(url, modo) }, async (…) => …)`.
- Un **reportero** de Playwright (`e2e/wcag/reportero.ts`) reemplaza al `globalTeardown`: en `onBegin` junta
  las mediciones declaradas de `suite.allTests()` (antes de correr nada) y en `onEnd(result)` consolida con
  `result.status`. El informe se escribe también cuando la corrida falla.
- `ok = bloqueantes === 0 && estado === 'passed' && esperadas.length > 0 && faltantes.length === 0`.
- `auditarWcag` rechaza medir una ruta que la prueba no declaró (así no puede haber mediciones fuera de la
  lista esperada).
- `commitMedido`: `WCAG_COMMIT` → `GITHUB_SHA` → `git rev-parse HEAD`. El workflow pasa
  `WCAG_COMMIT: ${{ github.event.pull_request.head.sha || github.sha }}` por `env`. La validación de 40 hex
  sigue en `consolidar` (`informe.ts:218`) y en `comprobar.ts:30`: un valor inválido deja la corrida sin
  informe y `wcag:comprobar` en rojo; **no** se cae en silencio al siguiente origen.

Estado actual comprobado por el arquitecto (rojo antes de construir):

- `node --test` de `A/informe.test.ts` contra el `informe.ts` actual:
  `SyntaxError: The requested module './informe.ts' does not provide an export named 'anotacionWcag'`,
  `# pass 0`, `# fail 1`.
- `bash A/humo-reportero.sh "$PWD/e2e"`: `ROJO: no existe …/e2e/wcag/reportero.ts`, salida 1.
- Hoy: `npm --prefix e2e run test:wcag:unit` → `# pass 20`, `# fail 0`; `npm --prefix e2e run typecheck` → 0.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: se implementa la interfaz `Reporter` que Playwright ya
  ofrece (dos métodos que delegan en funciones puras) y se agrega un parámetro a `consolidar`; no hay una
  familia de variantes ni una jerarquía que diseñar, y envolverlo en un patrón propio sería patternitis.

## Tarea 1: núcleo del informe, reportero y declaración de mediciones (TypeScript)

Archivos:

1. `e2e/wcag/informe.test.ts` ← `cp A/informe.test.ts e2e/wcag/informe.test.ts` (literal; es el test de
   aceptación completo: 32 pruebas, las 20 de antes adaptadas a la nueva firma más 12 nuevas).
2. `e2e/wcag/informe.ts` (modificar). Sigue **sin imports**, sin `enum`, sin propiedades de parámetro, sin
   `namespace` (lo ejecuta `node` con type stripping). Conserva todo lo que no se nombra acá. Agrega/cambia
   exactamente estas exportaciones:
   ```ts
   export interface Medicion { url: string; tema: Tema }
   export interface Corrida { estado: string; esperadas: readonly Medicion[] }
   export interface Anotacion { type: string; description?: string }
   export const ANOTACION_WCAG = 'wcag';
   export function anotacionWcag(url: string, modo: 'light' | 'dark'): { type: string; description: string };
   export function medicionesEsperadas(pruebas: readonly { annotations: readonly Anotacion[] }[]): Medicion[];
   export function exigirDeclarada(anotaciones: readonly Anotacion[], url: string, tema: Tema): void;
   export function medicionesFaltantes(esperadas: readonly Medicion[], rutas: readonly Medicion[]): Medicion[];
   export function consolidar(rutas: readonly RutaInforme[], excepciones: readonly Excepcion[], commit: string, corrida: Corrida): Informe;
   export function commitMedido(env: Record<string, string | undefined>, respaldo: () => string): string;
   ```
   Reglas (las fija el test):
   - `anotacionWcag(url, modo)` → `{ type: 'wcag', description: JSON.stringify({ url, tema: temaDe(modo) }) }`
     (claves en ese orden).
   - `medicionesEsperadas`: recorre las anotaciones de cada prueba; ignora las que no son `type === 'wcag'`;
     de las `wcag` lee `description` como JSON `{url, tema}`. Si no es JSON u objeto → `Error` cuyo mensaje
     contiene `wcag`; si `url` no es string que empieza por `/` → mensaje con `url`; si `tema` no es `'claro'`
     ni `'oscuro'` → mensaje con `tema`. Devuelve sin repetidas (misma `url` y `tema`), ordenadas por `url` y
     luego `tema` con la misma comparación por punto de código que ya usa `consolidar` (`comparar`,
     `informe.ts:201-203`), como objetos `{ url, tema }`.
   - `exigirDeclarada`: no hace nada si alguna anotación `wcag` declara exactamente esa `url` y ese `tema`; si
     no, lanza `Error` cuyo mensaje contiene el texto literal `anotacionWcag` (dice cómo arreglarlo).
   - `medicionesFaltantes`: las `esperadas` que no tienen una ruta con la misma `url` y `tema`; ordenadas igual;
     objetos `{ url, tema }` (sin `violaciones`).
   - `consolidar`: igual que hoy (validación de commit, orden, conteo de bloqueantes, mismas claves en el mismo
     orden) salvo `ok`:
     ```ts
     ok: bloqueantes === 0
       && corrida.estado === 'passed'
       && corrida.esperadas.length > 0
       && medicionesFaltantes(corrida.esperadas, ordenadas).length === 0,
     ```
     El informe **no** gana claves. Actualiza el comentario de la función para que diga esta regla.
   - `commitMedido`: devuelve el primer valor no vacío tras `trim()` de `env.WCAG_COMMIT`, luego
     `env.GITHUB_SHA`; si ninguno, `respaldo().trim()`. No valida (valida `consolidar`). Actualiza el comentario.
3. `e2e/wcag/consolidar.ts` (modificar). Deja de ser un `globalTeardown`:
   - quita el `export default async function consolidarInforme(): Promise<void>`;
   - exporta `export function consolidarInforme(corrida: Corrida): Informe` (síncrona, con nombre) que hace lo
     mismo que hoy pero llama `consolidar(rutas, excepciones, commit, corrida)`, y devuelve el informe;
   - conserva `commitMedido(process.env, () => execFileSync('git', ['-c', 'core.fsmonitor=false', 'rev-parse', 'HEAD'], …))`;
   - la línea de resumen pasa a
     `` `WCAG 2.2 AA: ${informe.rutas.length} de ${corrida.esperadas.length} rutas, ${informe.bloqueantes} bloqueantes, corrida ${corrida.estado}, ok=${informe.ok}` ``
     y después, por cada `medicionesFaltantes(corrida.esperadas, informe.rutas)`, un
     `` console.error(`Sin medir: «${faltante.url}» (${faltante.tema}).`) ``;
   - conserva el aviso de excepciones sin usar. Actualiza el comentario de cabecera.
4. `e2e/wcag/reportero.ts` (nuevo). Completo es más corto que describirlo; agrégale un comentario de cabecera
   en español que explique por qué es un reportero y no un `globalTeardown`:
   ```ts
   import type { FullConfig, FullResult, Reporter, Suite } from '@playwright/test/reporter';
   import { consolidarInforme } from './consolidar';
   import { medicionesEsperadas, type Medicion } from './informe';

   export default class ReporteroWcag implements Reporter {
     private esperadas: Medicion[] = [];

     onBegin(_config: FullConfig, suite: Suite): void {
       this.esperadas = medicionesEsperadas(suite.allTests());
     }

     onEnd(resultado: FullResult): void {
       consolidarInforme({ estado: resultado.status, esperadas: this.esperadas });
     }
   }
   ```
   No atrapes errores en `onEnd`: si el commit es inválido el informe **no** debe escribirse.
5. `e2e/wcag.config.ts` (modificar): quita la línea `globalTeardown: './wcag/consolidar.ts',` y pon
   ```ts
     reporter: [['list'], ['html', { open: 'never' }], ['./wcag/reportero.ts']],
   ```
   (los dos primeros son los de `playwright.config.ts:17`; se repiten literales porque `base.reporter` es una
   unión que no se puede esparcir con tipos). `globalSetup: './wcag/preparar.ts'` se queda. Actualiza el
   comentario: al terminar consolida el reportero, que sí ve qué se esperaba y cómo terminó la corrida.
6. `e2e/wcag/auditar.ts` (modificar): importa `exigirDeclarada` de `./informe` y, justo después de
   `const tema = temaDe(modo);` (línea 34) y **antes** de correr axe, llama
   `exigirDeclarada(info.annotations, url, tema);`. Una línea en el comentario de la función.
7. Los tres specs declaran su medición. Solo cambia la firma de `test(...)` y un import; el cuerpo queda intacto:
   - `e2e/tests/accesibilidad.spec.ts:131`:
     `` test(`${pantalla.nombre} cumple …`, { annotation: anotacionWcag(pantalla.ruta, modo) }, async ({ page }, testInfo) => { ``
   - `e2e/tests/sitio.spec.ts:19`:
     `` test(`la portada cumple …`, { annotation: anotacionWcag('/', modo) }, async ({ page }, testInfo) => { ``
   - `presets/inertia-react/archivos/e2e/tests/consola-accesibilidad.spec.ts:207`:
     `` test(`${pantalla.nombre} cumple …`, { annotation: anotacionWcag(pantalla.ruta, modo) }, async ({ page }, testInfo) => { ``
   - en los tres, debajo de `import { auditarWcag } from '../wcag/auditar';`:
     `import { anotacionWcag } from '../wcag/informe';`
   El título de cada prueba (el template string) **no** cambia. El texto `annotation: anotacionWcag(` debe
   aparecer literal en los tres (lo comprueba el candado de la Tarea 2).

Verificación (en este orden; `A=.superpowers/minimax/wcag-ci-fix/adjuntos`):

```bash
# tras copiar SOLO el test, antes de tocar informe.ts
bash $S/verificar.sh wcag-ci-fix 1 --rojo 'node --test e2e/wcag/informe.test.ts'
bash $S/verificar.sh wcag-ci-fix 1 --rojo 'bash .superpowers/minimax/wcag-ci-fix/adjuntos/humo-reportero.sh "$PWD/e2e"'
# tras implementar
bash $S/verificar.sh wcag-ci-fix 1 'node --test e2e/wcag/informe.test.ts'
bash $S/verificar.sh wcag-ci-fix 1 'npm --prefix e2e run typecheck'
bash $S/verificar.sh wcag-ci-fix 1 'bash .superpowers/minimax/wcag-ci-fix/adjuntos/humo-reportero.sh "$PWD/e2e"'
bash $S/verificar.sh wcag-ci-fix 1 'cmp .superpowers/minimax/wcag-ci-fix/adjuntos/informe.test.ts e2e/wcag/informe.test.ts'
bash $S/verificar.sh wcag-ci-fix 1 'grep -c "annotation: anotacionWcag(" e2e/tests/accesibilidad.spec.ts e2e/tests/sitio.spec.ts presets/inertia-react/archivos/e2e/tests/consola-accesibilidad.spec.ts'
```

Salida esperada:
- rojo 1: `does not provide an export named 'anotacionWcag'`, `# fail 1`; rojo 2: `ROJO: no existe …reportero.ts`.
- `node --test`: `# tests 32`, `# pass 32`, `# fail 0`.
- `typecheck`: sin salida de error, código 0.
- humo: siete líneas `VERDE …` (dos `verde`, `falla-antes`, `saltada`, `otra-falla`, `bloqueante`,
  `commit-invalido`) y la última línea `HUMO_REPORTERO_OK`, código 0. El humo no usa navegador, servidor ni
  base: arma un proyecto mínimo en un temporal y enlaza `e2e/wcag` y `e2e/node_modules`.
- `cmp`: sin salida. `grep -c`: `1` en cada uno de los tres archivos.

Criterios de aceptación:
- Con una medición esperada sin parte, o con la corrida en `failed`/`timedout`/`interrupted`, el informe se
  escribe y dice `ok:false`; `wcag:comprobar` sale 1.
- Con `WCAG_COMMIT` y `GITHUB_SHA` presentes, `commit` es `WCAG_COMMIT`.
- Las claves del informe y su orden son las de antes.
- `informe.ts` sigue sin `import`.

Commit (uno): `wcag-ci-fix: ok solo con todo lo esperado medido y la corrida en verde; commit de la cabeza de la PR`,
con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas de esta tarea>`.

## Tarea 2: workflow, candado Pest y spec

Archivos:

1. `tests/Generador/AccesibilidadWcagEnCiTest.php` ← `cp A/AccesibilidadWcagEnCiTest.php tests/Generador/AccesibilidadWcagEnCiTest.php`
   (literal; es el candado completo: agrega `e2e/wcag/reportero.ts` a lo que viaja, exige el reportero y que
   no haya `globalTeardown`, exige `WCAG_COMMIT` en el paso que mide y `annotation: anotacionWcag(` en los
   tres specs).
2. `.github/workflows/accesibilidad.yml` ← `cp A/accesibilidad.yml .github/workflows/accesibilidad.yml`
   (literal). Único cambio funcional, en el paso «Medir WCAG 2.2 AA (claro y oscuro)»:
   ```yaml
           env:
             WCAG_COMMIT: ${{ github.event.pull_request.head.sha || github.sha }}
   ```
   El valor va por `env`, nunca interpolado dentro de un `run`.
3. `docs/superpowers/specs/2026-11-28-wcag-ci-design.md` (modificar, solo estas frases):
   - `:39-40`: en vez de «`globalTeardown` consolida», «un reportero (`e2e/wcag/reportero.ts`) consolida al
     terminar, con la lista de mediciones declaradas y el estado final de la corrida».
   - `:59-62`: `commit` sale de `WCAG_COMMIT` (en PR, la cabeza de la rama, que pasa el workflow), si no de
     `GITHUB_SHA`, si no de `git rev-parse HEAD`. Agrega una frase: en una PR el árbol que se mide es el de la
     fusión de prueba con la base (el `checkout` por omisión); `commit` identifica la cabeza de la rama.
   - Agrega, junto al contrato, la regla de `ok`: verdadero solo si la corrida terminó `passed`, se esperaba
     medir algo, todo lo esperado dejó su parte y no hay bloqueantes.
   - `:74-75`: la decisión «un reporter propio sería más código para lo mismo» queda revertida; di por qué
     (un `globalTeardown` no ve ni las pruebas ni su resultado).

Verificación:

```bash
# tras copiar SOLO el test, antes del workflow
bash $S/verificar.sh wcag-ci-fix 2 --rojo '~/bin/carga-segura wcagfix-pest -- ./vendor/bin/pest tests/Generador/AccesibilidadWcagEnCiTest.php'
# tras copiar el workflow
bash $S/verificar.sh wcag-ci-fix 2 '~/bin/carga-segura wcagfix-pest -- ./vendor/bin/pest tests/Generador/AccesibilidadWcagEnCiTest.php tests/Generador/CiDelNucleoTest.php'
bash $S/verificar.sh wcag-ci-fix 2 'actionlint -config-file .github/actionlint.yaml .github/workflows/accesibilidad.yml'
bash $S/verificar.sh wcag-ci-fix 2 'bash tools/security/check-workflow-policy.sh .'
bash $S/verificar.sh wcag-ci-fix 2 'cmp .superpowers/minimax/wcag-ci-fix/adjuntos/accesibilidad.yml .github/workflows/accesibilidad.yml'
bash $S/verificar.sh wcag-ci-fix 2 'cmp .superpowers/minimax/wcag-ci-fix/adjuntos/AccesibilidadWcagEnCiTest.php tests/Generador/AccesibilidadWcagEnCiTest.php'
```

Salida esperada: el rojo falla solo en «el paso que mide recibe en WCAG_COMMIT…»; después Pest todo en verde;
actionlint sin salida; `Política de workflows OK`; los `cmp` sin salida.

Commit (uno): `wcag-ci-fix: el workflow pasa la cabeza de la PR y el candado exige el reportero`.

## Verificación final

```bash
bash $S/verificar.sh wcag-ci-fix final '~/bin/carga-segura wcagfix-pest -- ./vendor/bin/pest tests/Generador'
bash $S/verificar.sh wcag-ci-fix final '~/bin/carga-segura wcagfix-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh wcag-ci-fix final './vendor/bin/pint --test tests/Generador/AccesibilidadWcagEnCiTest.php'
bash $S/verificar.sh wcag-ci-fix final 'node --test e2e/wcag/informe.test.ts'
bash $S/verificar.sh wcag-ci-fix final 'npm --prefix e2e run typecheck'
bash $S/verificar.sh wcag-ci-fix final 'bash .superpowers/minimax/wcag-ci-fix/adjuntos/humo-reportero.sh "$PWD/e2e"'
bash $S/verificar.sh wcag-ci-fix final 'actionlint -config-file .github/actionlint.yaml .github/workflows/accesibilidad.yml'
bash $S/verificar.sh wcag-ci-fix final 'red-team-fuzzer .'
bash $S/verificar.sh wcag-ci-fix final 'universal-pattern-detector --with-semgrep .'
```

Si `pint --test` falla sobre el archivo copiado literal, **no** lo formatees: escribe `bloqueo.md`.
Todo lo pesado (Pest, PHPStan) va por `~/bin/carga-segura`; nada de contenedores.

## Fuera de alcance

- Cambiar las claves o el orden del informe, o agregarle claves (`faltantes`, `estado`, etc.).
- `e2e/wcag/comprobar.ts`, `preparar.ts`, `rutas.ts`, `e2e/package.json`, `e2e/tsconfig.json`,
  `e2e/playwright.config.ts`, `generador/`.
- Hacer `checkout` de la cabeza de la PR en vez de la fusión de prueba (decisión de César; queda anotada en
  la spec).
- Correr la medición real con navegador, servidor o base de datos; instalar navegadores; `npm ci`;
  `composer install`.
- `.github/workflows/ci.yml` y cualquier otro workflow.
- Agregar rutas a la medición o tocar el cuerpo de las pruebas de los specs (solo la firma de `test(...)`).
- Los scripts de la skill (`~/.claude/skills/…`) y los adjuntos de este plan.
- Push, PR, merge, tags.

PLAN_LISTO
