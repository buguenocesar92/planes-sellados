# Retirar la copia PHP heredada de arcop-open-gen-auditor-sistema-completo (v1.0.0)

**Sellado con ARQ_CRITICA_PLAN=0: no es zona sensible (retiro de código no consumido y textos; sin auth, datos ni infra).**

**Verificación ajustada 2-dic: sin Xeon.** Regla de César (2-dic): en el Xeon solo se construye código y se corre el
test puntual de cada tarea (`node --test <archivo>`, rojo y verde). Nada de `npm ci`, `npm run check`, build de Vite,
`npm test` completo, Playwright/Chromium ni docker en local: eso lo corre el CI en runners **hospedados** de GitHub
(`ubuntu-24.04`). La evidencia final la registra el orquestador tras publicar la PR (ver «Verificación final»).

- Repo: `buguenocesar92/arcop-open-gen-auditor-sistema-completo` (Hefesto, cuenta personal).
- Rama: `fix/retirar-copia-php` · worktree: `/home/cesar/ai-worktrees/arcop-sistema-completo-retirar-php`.
- Base: `origin/develop` = `origin/main` = `96734e2d50c1b03dadecb246956c6d8f019a1891`, **sin rebase**: este carril
  va **primero** (ver «Orden»).
- Slug: `retirar-copia-php`. Informe que lo origina:
  `/home/cesar/Dev/reports/personal/arcop-sistema-completo-sala-limpia-20261201.md`.
- Decisiones de César (1-dic, vía coordinador):
  1. Retirar la copia PHP de la raíz, con su `composer.json`, sus herramientas, el plan municipal de `docs/` y el
     job PHP del CI. El CI pasa a `npm run check` y `npm test`.
  2. Las PR #4 y #5 ya se cerraron sin fusionar.
  3. Sin panel Blade en el monorepo mientras no haya cliente. El README lleva **una sola línea** que dice que el
     panel Blade vive en `hefesto/laravel-arcop-panel`, sin presentarlo como reemplazo ni documentar su instalación.
  4. El código JS (`apps/gen-auditor`, `packages/arcop-open`) es de César, que lo hizo por su cuenta y después lo
     copió a una municipalidad. Esa procedencia queda escrita en un `NOTICE` nuevo y en el README (sección
     «Procedencia»), con fecha y sin más dato personal que el nombre del titular. Publicarlo como MIT queda sujeto a
     la aprobación de César repo por repo: **este carril no cambia ninguna licencia**, solo lo anota.

## Orden respecto de `fix/auditoria-modales-contraste`

**Decisión (2-dic, arquitecto): este carril va PRIMERO y `fix/auditoria-modales-contraste` después.** Se invierte el
orden original.

- **Por qué:** hoy el único job de `.github/workflows/ci.yml` es PHP (Pint, PHPStan, Pest). Ningún CI corre los tests
  Node de modales-contraste, y con la regla del 2-dic ya no se corren en el Xeon: si modales entrara primero, su
  `gh pr checks` en verde no probaría nada de lo que cambia. Este carril reescribe `ci.yml` a Node (`node --test
  tests/*.test.mjs`, `npm ci && npm run check` en `apps/gen-auditor`, que incluye `npm test` y `vite build`, y
  `npm ci && npm test` en `packages/arcop-open`). Con él fusionado, la PR de modales, rebasada, queda probada por CI
  real. Este carril solo necesita sus propios tests de la raíz, que leen archivos y `git ls-files`: no depende de
  modales.
- **Lo que deja de hacer este carril por el cambio de orden:** ya no edita `apps/gen-auditor/tests/texto-legal.test.js`
  (aún no existe; lo crea modales en su Tarea 3 sin `composer.json` en `FILES`). El README nuevo de la Tarea 2 trae
  **ya** la frase legal de la Ley 21.719 que exigirá ese test, así que modales deja de editar `README.md` y
  `composer.json`.
- **Precondición, la comprueba el constructor antes de la Tarea 1:**
  `test "$(git rev-parse HEAD)" = 96734e2d50c1b03dadecb246956c6d8f019a1891 && test ! -e apps/gen-auditor/tests/texto-legal.test.js`.
  Si falla, se escribe `bloqueo.md` con la salida literal y no se empieza. El constructor no rebasa ni cambia de rama.
- Después de fusionar esta PR en `develop`, **el orquestador** rebasa `fix/auditoria-modales-contraste` sobre
  `origin/develop` antes de lanzar a su constructor.
- **No se toca `apps/gen-auditor/web/main.jsx`** (lo edita modales-contraste en sus tareas 1, 2 y 3). Sus menciones
  residuales de «paquete municipal» y «paquete Laravel histórico» (`main.jsx:162`) no están en la lista cerrada y
  quedan fuera de alcance. Tampoco se tocan `web/style.css`, `docs/SEGURIDAD.md`, `apps/gen-auditor/tests/` ni
  `apps/gen-auditor/scripts/`.
- Archivo que tocan los dos carriles: `ESTADO-Y-PENDIENTES.md` (este carril cambia las líneas 39, 41 y 70; modales
  cambia después la 83 por texto literal: no se pisan).

## Diagnóstico

Comprobado en `96734e2` (archivo:línea de esa base).

1. **La raíz es una copia del paquete municipal `muni-graneros/laravel-arcop-panel` v0.4.1.** 43 de los 45 archivos
   de `src/ tests/ resources/ routes/ config/ database/` tienen el mismo hash de blob que el tag municipal v0.4.1, y
   los otros 2 solo traen el arreglo de la PR #3. Árbol versionado de la copia: `src/` (12), `tests/` (18, todos
   PHP), `resources/` (12: `css/arcop-panel.css` y 11 vistas), `routes/arcop.php`, `config/arcop-panel.php`,
   `database/migrations/` (1), `composer.json`, `phpstan.neon`, `phpunit.xml` y
   `docs/superpowers/plans/2026-08-24-ciclo1-panel-arcop-blade.md` (plan municipal original, con
   `/home/cesar/Dev/laravel-arcop-panel` en la línea 15). `composer.lock` y `pint.json` **no están versionados**
   (`.gitignore:20` ignora `composer.lock`).
2. `composer.json:2` `"name": "muni-graneros/laravel-arcop-panel"`, `:13` `muni-graneros/laravel-muni-shared`,
   `:23,28,38` `Muni\\Arcop\\…`, `:43-46` repositorio VCS de `github.com/muni-graneros`.
3. `.github/workflows/ci.yml:9-29`: el único job es «Pint + PHPStan + Pest» + `composer audit` de la copia PHP, en
   `ubuntu-latest`. **Ningún paso prueba los productos Node.** Se toma de
   `hefesto-laravel-arcop-panel/.github/workflows/ci.yml` solo `permissions: contents: read`. El `runs-on`
   condicionado a `vars.RUNNER_CI == 'xeon'` de ese modelo **no** se copia: desde el 2-dic el CI va solo a runners
   hospedados (`runs-on: ubuntu-24.04` fijo, sin `self-hosted` ni `xeon`, sin matriz).
4. `.github/dependabot.yml:6-15` vigila `composer` en `/`. Ninguna entrada vigila npm, aunque existen
   `apps/gen-auditor/package-lock.json` y `packages/arcop-open/package-lock.json`.
5. Rastros de identidad fuera de la copia PHP, con la lista cerrada `Muni\`, `muni-graneros`, `muni-ui`,
   `municipalidadgraneros`, `Graneros` y `--muni-`:
   - `README.md` entero (es el README del paquete PHP: `:17`, `:30-34`, `:54-55`, `:111`, `:226-243`);
   - `CLAUDE.md:11-12` (`Muni\Shared\…`, `muni-graneros/laravel-muni-shared`, `laravel-muni-ui`; el resto del
     archivo describe el paquete PHP: `:1-41` y `:53-77`);
   - `CHANGELOG.md:17-20` y `:142-150` (historial v0.x, que **se conserva**).

   `apps/` y `packages/` no tienen ningún rastro de la lista (grep sobre `96734e2`).
6. Menciones del paquete retirado en la documentación de los productos (no están en la lista, pero describen algo que
   deja de existir):
   - `apps/gen-auditor/docs/ARQUITECTURA.md:9` (fila «Paquete Composer histórico») y `:11` («…del paquete
     municipal»);
   - `apps/gen-auditor/README.md:3`;
   - `apps/gen-auditor/docs/OPERACION.md:45`;
   - `packages/arcop-open/README.md:47`;
   - `ESTADO-Y-PENDIENTES.md:39`, `:41` y `:70`.
7. Licencias: `apps/gen-auditor/LICENSE` y `packages/arcop-open/LICENSE` dicen «MIT License / Copyright (c) 2026
   Hefesto Studio contributors», y `packages/arcop-open/package.json:5` dice `"license": "MIT"`. **No se tocan**
   (decisión 4).
8. Procedencia: el zip se importó el 2026-10-17 (commit `162c79c`, «Importa el código desde
   ARCOP-Open-Gen-Auditor-sistema-completo.zip»). La copia a la municipalidad entró el 2026-10-18.
9. Consumidores: ninguno. Ningún `composer.json` de `~/Dev/personal` lo requiere, ni `hefesto-scaffold`,
   `infra-contabo` o el CI del Xeon. El cambio incompatible es solo nominal.
10. `.githooks/pre-commit:35` formatea y analiza solo los `.php` añadidos o modificados (`--diff-filter=ACMR`). Los
    borrados no lo activan, así que retirar la copia no exige `vendor/`.
11. Motor de pruebas: `node:test`, igual que `apps/gen-auditor/package.json:14` y `packages/arcop-open/package.json:12`
    (`node --test tests/*.test.js`). Modelo de estilo: `apps/gen-auditor/tests/security.test.js:1`. Node local:
    v22.23.4 (`engines: >=22.12`). Las guardas de la raíz no necesitan `node_modules`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No.** El carril borra archivos, reescribe textos y agrega tres pruebas
de lectura de archivos. No hay comportamiento que variar ni objetos que componer: no se cumple el mínimo de 3 casos
concretos ni hay un acoplamiento probado que lo justifique. Un Strategy o un Template Method para las guardas sería
*patternitis*: cada guarda es una función de 20 líneas sobre `git ls-files`.

## Reglas para el constructor

- TDD por tarea: primero se crea el test del plan **tal cual**. Se verifica rojo con
  `bash $S/verificar.sh retirar-copia-php <N> --rojo '<comando>'`, se hace el cambio mínimo y se verifica verde con
  `bash $S/verificar.sh retirar-copia-php <N> '<comando>'`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
  Los comandos se registran **literales**, como aparecen en el plan.
- Commit local por tarea con `git commit --only -- <rutas>` y el mensaje del plan, en español y sin atribución a IA.
  Para borrar se usa `git rm -r -q -- <rutas>`: un borrado que no llega al índice deja la guarda en rojo.
  En la Tarea 1 el borrado de `tests/` es `git rm -r -q -- 'tests/*.php' tests/Fixtures`, para no tocar la guarda nueva.
  Los archivos **nuevos** (los tres tests y `NOTICE`) se agregan con `git add -- <archivo>` antes de su
  `git commit --only`, porque `--only` no incluye archivos sin seguimiento.
- Verificación local **solo** con los `node --test <archivo>` puntuales de cada tarea (no necesitan `node_modules`).
  **Prohibido en local:** `npm ci`, `npm install`, `npm test`, `npm run check`, `npm run build`/Vite, Playwright,
  `npx playwright install`, cualquier navegador y docker. Eso lo corre el CI hospedado. Los dos escáneres estáticos
  de la verificación final van por `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez. No exportar
  variables `CARGA_*` ni subir cupos.
- No tocar `.env*`, `.githooks/`, `.gitignore`, ningún `LICENSE`, ningún `package.json` ni `package-lock.json`,
  `apps/gen-auditor/web/**`, `apps/gen-auditor/scripts/**` ni `apps/gen-auditor/tests/**`.
- No push, merge, rebase ni cambio de rama. No editar el plan ni los tests de aceptación para que pasen. No commitear
  nada de `.superpowers/`.
- Nada de credenciales en código, logs ni commits. Si un comando del plan no corre o falta un servicio: `bloqueo.md`
  con el error literal, y seguir con lo que no dependa de eso.

## Tarea 1: retirar la copia PHP y pasar el CI y dependabot a Node

**Archivos:**
- borrar (con `git rm -r -q --`): `src`, `tests/*.php`, `tests/Fixtures`, `resources`, `routes`, `config`,
  `database`, `composer.json`, `phpstan.neon`, `phpunit.xml`,
  `docs/superpowers/plans/2026-08-24-ciclo1-panel-arcop-blade.md`;
- reescribir: `.github/workflows/ci.yml` y `.github/dependabot.yml`;
- crear: `tests/retiro-copia-php.test.mjs`.

**Comportamiento exacto:**

1. Se borran los archivos de arriba. `tests/` queda solo con las guardas `.test.mjs`.
2. `.github/workflows/ci.yml` queda **exactamente** así:

```yaml
name: CI
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

# Solo lectura: ningún paso escribe en el repo con el GITHUB_TOKEN.
permissions:
  contents: read

jobs:
  test:
    name: Node (guardas + Gen-Auditor + ARCOP Open)
    # Runner hospedado de GitHub: este repo no usa hardware propio para CI.
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
      - name: Guardas del repositorio (node:test)
        run: node --test tests/*.test.mjs
      - name: Gen-Auditor (sintaxis, pruebas y build)
        working-directory: apps/gen-auditor
        run: npm ci && npm run check
      - name: ARCOP Open (pruebas)
        working-directory: packages/arcop-open
        run: npm ci && npm test
```

3. `.github/dependabot.yml` queda **exactamente** así:

```yaml
# Las actualizaciones entran por `develop`, no por `main`: el flujo de este
# ecosistema es develop → main y una PR de dependabot contra main se lo salta,
# llegando a producción sin pasar por la rama de integración.
version: 2
updates:
  - package-ecosystem: npm
    target-branch: develop
    directory: "/apps/gen-auditor"
    schedule:
      interval: weekly
      day: monday
    open-pull-requests-limit: 5
    groups:
      dependencias-menores:
        update-types: [minor, patch]
  - package-ecosystem: npm
    target-branch: develop
    directory: "/packages/arcop-open"
    schedule:
      interval: weekly
      day: monday
    open-pull-requests-limit: 5
    groups:
      dependencias-menores:
        update-types: [minor, patch]
  - package-ecosystem: github-actions
    target-branch: develop
    directory: "/"
    schedule:
      interval: weekly
    open-pull-requests-limit: 3
    # Un solo PR con todas las actions: antes cada una abría el suyo y cada PR
    # dispara el CI completo (minutos de Actions son un recurso escaso aquí).
    groups:
      actions:
        patterns: ["*"]
```

**Test de aceptación**: `tests/retiro-copia-php.test.mjs`, tal cual:

```js
// Tarea 1 (retirar-copia-php): la copia del paquete Laravel heredado ya no está en el árbol y el CI
// prueba los productos Node. Estilo node:test como apps/gen-auditor/tests/security.test.js.
import test from 'node:test';
import assert from 'node:assert/strict';
import { execFileSync } from 'node:child_process';
import { existsSync, readFileSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const leer = (rel) => readFileSync(path.join(raiz, rel), 'utf8');
const indice = execFileSync('git', ['ls-files', '-z'], { cwd: raiz, encoding: 'utf8' })
  .split('\0')
  .filter(Boolean);

const RETIRADOS = [
  'composer.json',
  'phpstan.neon',
  'phpunit.xml',
  'src',
  'resources',
  'routes',
  'config',
  'database',
  'docs/superpowers/plans/2026-08-24-ciclo1-panel-arcop-blade.md',
];

test('la copia PHP retirada no está en el índice ni en disco', () => {
  const quedan = [];
  for (const r of RETIRADOS) {
    if (existsSync(path.join(raiz, r))) quedan.push(`${r} (en disco)`);
    if (indice.some((f) => f === r || f.startsWith(`${r}/`))) quedan.push(`${r} (en el índice)`);
  }
  assert.deepEqual(quedan, []);
});

test('no queda ningún archivo .php versionado', () => {
  assert.deepEqual(indice.filter((f) => f.endsWith('.php')), []);
});

test('tests/ de la raíz solo tiene guardas node:test (.test.mjs)', () => {
  const ajenos = indice.filter((f) => f.startsWith('tests/') && !f.endsWith('.test.mjs'));
  assert.deepEqual(ajenos, []);
});

test('el CI prueba los productos Node y ya no corre herramientas PHP', () => {
  const ci = leer('.github/workflows/ci.yml');
  assert.doesNotMatch(ci, /composer|pest|phpstan|pint|setup-php/i);
  assert.match(ci, /permissions:\s*\n\s*contents:\s*read/);
  // Solo runners hospedados de GitHub (regla del 2-dic): nada de hardware propio ni matrices.
  assert.match(ci, /runs-on: ubuntu-24\.04/);
  assert.doesNotMatch(ci, /self-hosted|xeon|RUNNER_CI|matrix:/i);
  assert.match(ci, /uses: actions\/setup-node@/);
  assert.match(ci, /run: node --test tests\/\*\.test\.mjs/);
  assert.match(ci, /working-directory: apps\/gen-auditor\s*\n\s*run: npm ci && npm run check/);
  assert.match(ci, /working-directory: packages\/arcop-open\s*\n\s*run: npm ci && npm test/);
});

test('dependabot vigila npm en ambos productos y ya no Composer', () => {
  const d = leer('.github/dependabot.yml');
  assert.doesNotMatch(d, /package-ecosystem:\s*composer/);
  assert.match(d, /package-ecosystem: npm\s*\n\s*target-branch: develop\s*\n\s*directory: "\/apps\/gen-auditor"/);
  assert.match(d, /package-ecosystem: npm\s*\n\s*target-branch: develop\s*\n\s*directory: "\/packages\/arcop-open"/);
  assert.match(d, /package-ecosystem: github-actions/);
  assert.equal((d.match(/target-branch: develop/g) || []).length, 3);
});
```

Rojo esperado en la base: fallan los 5 tests (`composer.json`, los `.php`, `tests/*.php`, el CI con Pest y
dependabot con composer).

**Verificación** (desde la raíz del worktree; solo el test puntual):

```bash
bash $S/verificar.sh retirar-copia-php 1 --rojo 'node --test tests/retiro-copia-php.test.mjs'   # antes del cambio: # fail 5
bash $S/verificar.sh retirar-copia-php 1 'node --test tests/retiro-copia-php.test.mjs'          # → # pass 5, # fail 0
```

**Criterios de aceptación:** el comando en verde, `git status --short` sin archivos sueltos de la tarea y
`git ls-files '*.php'` vacío. Que el `ci.yml` nuevo funcione de verdad (`npm ci && npm run check` y
`npm ci && npm test`) **solo lo prueba el CI** de la PR.

**Commit:**
`git commit --only -- src tests resources routes config database composer.json phpstan.neon phpunit.xml docs/superpowers/plans/2026-08-24-ciclo1-panel-arcop-blade.md .github/workflows/ci.yml .github/dependabot.yml -m "Retirar la copia del paquete Laravel heredado: el CI y dependabot pasan a los productos Node"`

## Tarea 2: README, CLAUDE.md, NOTICE y documentación sin el paquete retirado

**Archivos:** `NOTICE` (nuevo), `README.md` (se reescribe), `CLAUDE.md` (se reescribe),
`ESTADO-Y-PENDIENTES.md`, `apps/gen-auditor/docs/ARQUITECTURA.md`, `apps/gen-auditor/README.md`,
`apps/gen-auditor/docs/OPERACION.md`, `packages/arcop-open/README.md` y `tests/procedencia.test.mjs` (nuevo).

TITULAR_PENDIENTE: el nombre del titular «César Bugueño» no está confirmado por César. Aparece literal en tres
bloques de esta tarea (NOTICE `Titular: …`, README «Procedencia» y la constante `TITULAR` del test). Cuando César
confirme la forma exacta, el arquitecto reemplaza esas apariciones en este plan (por ejemplo
`sed -i 's/César Bugueño/<forma confirmada>/g' plan.md`), borra este párrafo y recién ahí sella. **No se sella ni se
construye mientras este párrafo exista.**

**Comportamiento exacto:**

1. `NOTICE` en la raíz, **exactamente**:

```text
NOTICE

Procedencia del código de este repositorio
==========================================

Fecha de esta nota: 2026-12-01.

El código de apps/gen-auditor (Gen-Auditor) y de packages/arcop-open (ARCOP Open)
lo desarrolló su titular por cuenta propia. Se incorporó a este repositorio el
2026-10-17 (commit 162c79c, importación de ARCOP-Open-Gen-Auditor-sistema-completo.zip).
Después, el 2026-10-18, se entregó una copia a una municipalidad. Esa copia no
cambia la titularidad.

Titular: César Bugueño

El paquete Laravel que vivía en la raíz (panel Blade del ciclo ARCOP) provenía de
otro proyecto y se retiró en la versión 1.0.0. Ya no forma parte de este
repositorio.

Licencia: publicar apps/gen-auditor y packages/arcop-open bajo MIT queda sujeto a
la aprobación del titular, repositorio por repositorio. Esta nota no modifica los
archivos LICENSE existentes.
```

2. `README.md` queda **exactamente** así (la frase legal es la que exige `apps/gen-auditor/tests/texto-legal.test.js`):

~~~markdown
# ARCOP Open y Gen-Auditor

Monorepo con dos productos independientes:

- [ARCOP Open](packages/arcop-open/README.md): servicio HTTP y panel embebible para recibir y
  tramitar solicitudes de derechos sobre datos personales, consumible desde cualquier lenguaje.
- [Gen-Auditor](apps/gen-auditor/README.md): plataforma de gobernanza y ciberseguridad (dominios
  verificados, hallazgos, remediación con verificación por otra persona y reportes firmados).

Diseñado conforme a la **Ley 19.628**, que es la que rige hoy, y preparado para la **Ley 21.719**, que entra en vigencia el 15 de octubre de 2027.

Arquitectura y alcance: [apps/gen-auditor/docs/ARQUITECTURA.md](apps/gen-auditor/docs/ARQUITECTURA.md).
Estado y pendientes: [ESTADO-Y-PENDIENTES.md](ESTADO-Y-PENDIENTES.md). Validación: [VALIDACION.md](VALIDACION.md).

Este repositorio no incluye un panel para Laravel; si alguien lo necesita, el panel Blade vive en el paquete `hefesto/laravel-arcop-panel`.

## Verificación

```bash
node --test tests/*.test.mjs                        # guardas del repositorio
(cd apps/gen-auditor && npm ci && npm run check)    # sintaxis, pruebas y build
(cd packages/arcop-open && npm ci && npm test)
```

## Procedencia

El código de `apps/gen-auditor` y `packages/arcop-open` lo desarrolló su titular, César Bugueño,
por cuenta propia. Entró a este repositorio el 2026-10-17, y una copia se entregó después a una
municipalidad. El detalle y las fechas están en [NOTICE](NOTICE).

## Licencia

Cada producto declara su licencia en su carpeta (`LICENSE`). Publicarlos como MIT queda sujeto a
la aprobación del titular, repositorio por repositorio (ver [NOTICE](NOTICE)).
~~~

3. `CLAUDE.md` queda **exactamente** así. La sección «Sesiones en paralelo» es la de `CLAUDE.md:43-51` de la base,
   sin cambios:

~~~markdown
# ARCOP Open y Gen-Auditor

Monorepo de dos productos Node independientes: `packages/arcop-open` (servicio y panel ARCOP
embebible) y `apps/gen-auditor` (gobernanza y ciberseguridad). El `CLAUDE.md` global de César
(`~/.claude/CLAUDE.md`) manda sobre este archivo salvo en lo que sigue, que es propio de este repo.

## Qué NO va acá

Este repositorio no incluye un paquete Laravel desde la 1.0.0 y no se vuelve a copiar uno aquí.
La procedencia del código está en `NOTICE`. `tests/sin-identidad-municipal.test.mjs` falla si
reaparece una identidad ajena.

## Sesiones en paralelo (Claude Code / Gemini Antigravity / terminal manual)

Varias sesiones de Claude Code y Gemini Antigravity trabajan sobre las mismas
copias de trabajo de `~/Dev`, esta incluida. Antes de tocar nada:
`/home/cesar/Dev/scripts/sesion estado .`. Al empezar: `sesion tomar . "qué vas a
hacer"`. Al terminar: `sesion soltar .`. No bloquea — es un aviso — pero si el
marcador es ajeno, mirá `git log --oneline -5` y `git status` antes de cualquier
`reset`/checkout, y commiteá siempre con `git commit --only -- <rutas>` (el índice
es compartido). Detalle y motivo en `~/Dev/CLAUDE.md`.

## Verificación

```bash
node --test tests/*.test.mjs                        # guardas del repositorio
(cd apps/gen-auditor && npm ci && npm run check)    # sintaxis, pruebas y build
(cd packages/arcop-open && npm ci && npm test)
```
~~~

4. Reemplazos literales (cada texto viejo aparece una sola vez):
   - `ESTADO-Y-PENDIENTES.md:39`: `No necesita PHP ni el paquete municipal para ejecutarse.` →
     `No necesita PHP para ejecutarse.`
   - `ESTADO-Y-PENDIENTES.md:41`: la línea entera
     `- El paquete Composer histórico en la raíz conserva su funcionamiento y licencia. \`laravel-muni-shared\` figura como proprietary y no se ha relicenciado ni copiado dentro de los productos nuevos.`
     → `- El paquete Laravel que vivía en la raíz se retiró en la versión 1.0.0 (ver \`CHANGELOG.md\`). La procedencia del código está en \`NOTICE\`.`
   - `ESTADO-Y-PENDIENTES.md:70`: se **borra** la línea `- No se ejecutaron las pruebas PHP/Composer: este entorno no dispone de PHP.`
     No se toca la línea 83, que corresponde a modales-contraste.
   - `apps/gen-auditor/docs/ARQUITECTURA.md:9`: se **borra** la fila
     `| Paquete Composer histórico | Panel Blade del ciclo municipal existente | Laravel + muni-shared | Se conserva; no se convierte silenciosamente en el SaaS |`.
   - `apps/gen-auditor/docs/ARQUITECTURA.md:11`: se borra solo la oración
     `Gen-Auditor no contiene las decisiones legales del paquete municipal. ` (con su espacio final). El resto del
     párrafo queda igual.
   - `apps/gen-auditor/README.md:3`: `Código nuevo bajo MIT; no modifica la licencia del paquete Composer histórico.`
     → `Código bajo MIT (ver \`LICENSE\`); su publicación queda sujeta a la aprobación del titular, según \`NOTICE\` en la raíz.`
   - `apps/gen-auditor/docs/OPERACION.md:45`: `- Tests npm de ambos productos y build React correctos; pruebas Composer/Pest/PHPStan/Pint originales en entorno PHP compatible.`
     → `- Tests npm de ambos productos y build React correctos.`
   - `packages/arcop-open/README.md:47`: la línea entera →
     `Esta carpeta declara licencia MIT en su \`LICENSE\`. Su publicación como MIT queda sujeta a la aprobación del titular (ver \`NOTICE\` en la raíz del repositorio).`

**Test de aceptación**: `tests/procedencia.test.mjs`, tal cual:

```js
// Tarea 2 (retirar-copia-php): procedencia escrita (NOTICE + README) y documentación sin el paquete
// Laravel retirado. Las licencias NO cambian en este carril (decisión de César, 2026-12-01).
import test from 'node:test';
import assert from 'node:assert/strict';
import { existsSync, readFileSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const leer = (rel) => readFileSync(path.join(raiz, rel), 'utf8');
const TITULAR = 'César Bugueño'; // el mismo nombre que declara NOTICE

test('NOTICE deja escrita la procedencia del código JS, con fechas', () => {
  assert.ok(existsSync(path.join(raiz, 'NOTICE')), 'falta NOTICE en la raíz');
  const n = leer('NOTICE');
  for (const s of [
    'Procedencia',
    'apps/gen-auditor',
    'packages/arcop-open',
    `Titular: ${TITULAR}`,
    '2026-10-17',
    '2026-10-18',
    '2026-12-01',
    'MIT',
    'aprobación',
    'no modifica los\narchivos LICENSE',
  ]) {
    assert.ok(n.includes(s), `NOTICE no dice «${s}»`);
  }
});

test('NOTICE no trae datos personales más allá del nombre del titular', () => {
  const n = leer('NOTICE');
  assert.doesNotMatch(n, /[\w.+-]+@[\w-]+\.[\w.]+/, 'correo');
  assert.doesNotMatch(n, /\b\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]\b/, 'RUT');
  assert.doesNotMatch(n, /\+?56\s?9\s?\d{4}\s?\d{4}/, 'teléfono');
  assert.doesNotMatch(n, /https?:\/\//, 'enlaces');
});

test('README: portada del monorepo, con Procedencia y una sola línea sobre el panel Blade', () => {
  const r = leer('README.md');
  assert.match(r, /^# ARCOP Open y Gen-Auditor$/m);
  assert.match(r, /^## Procedencia$/m);
  assert.match(r, /\]\(NOTICE\)/);
  assert.ok(r.includes(TITULAR), 'la Procedencia nombra al titular');
  assert.equal(r.split('\n').filter((l) => l.includes('hefesto/laravel-arcop-panel')).length, 1);
  assert.doesNotMatch(r, /composer|vendor:publish|php artisan/i);
  // Frase que exigirá apps/gen-auditor/tests/texto-legal.test.js (modales-contraste, Tarea 3, va después).
  assert.ok(
    r.includes('preparado para la **Ley 21.719**, que entra en vigencia el 15 de octubre de 2027'),
    'falta la frase legal que exige texto-legal.test.js',
  );
});

test('CLAUDE.md describe el monorepo Node, no el paquete PHP', () => {
  const c = leer('CLAUDE.md');
  assert.doesNotMatch(c, /composer (test|stan)|vendor\/bin|PHPStan|Pest|vendor:publish/);
  assert.match(c, /npm run check/);
  assert.match(c, /sesion estado \./);
});

test('la documentación de los productos ya no habla del paquete retirado', () => {
  const docs = [
    'ESTADO-Y-PENDIENTES.md',
    'apps/gen-auditor/docs/ARQUITECTURA.md',
    'apps/gen-auditor/README.md',
    'apps/gen-auditor/docs/OPERACION.md',
    'packages/arcop-open/README.md',
  ];
  const fallas = [];
  for (const d of docs) {
    const m = /Composer histórico|paquete municipal|muni-shared|Laravel histórico|pruebas PHP|Composer\/Pest/i.exec(leer(d));
    if (m) fallas.push(`${d}: «${m[0]}»`);
  }
  assert.deepEqual(fallas, []);
});

test('las licencias no cambian en este carril', () => {
  for (const l of ['apps/gen-auditor/LICENSE', 'packages/arcop-open/LICENSE']) {
    const t = leer(l);
    assert.ok(t.startsWith('MIT License'), `${l} cambió`);
    assert.ok(t.includes('Copyright (c) 2026 Hefesto Studio contributors'), `${l} cambió`);
  }
  assert.equal(JSON.parse(leer('packages/arcop-open/package.json')).license, 'MIT');
});
```

Rojo esperado tras la Tarea 1: fallan 5 de 6 (sin NOTICE, README y CLAUDE.md viejos, documentación con «Composer
histórico»). El de licencias pasa desde el principio porque es una guarda de no regresión.

**Verificación** (desde la raíz del worktree; solo tests puntuales):

```bash
bash $S/verificar.sh retirar-copia-php 2 --rojo 'node --test tests/procedencia.test.mjs'   # antes del cambio: # fail 5
bash $S/verificar.sh retirar-copia-php 2 'node --test tests/procedencia.test.mjs'          # → # pass 6, # fail 0
bash $S/verificar.sh retirar-copia-php 2 'node --test tests/retiro-copia-php.test.mjs'     # → # fail 0 (sin regresión de la Tarea 1)
```

**Criterios de aceptación:** los comandos sin `--rojo` en verde. `NOTICE` y `README.md` con el texto exacto del plan.

**Commit:**
`git commit --only -- NOTICE README.md CLAUDE.md ESTADO-Y-PENDIENTES.md apps/gen-auditor/docs/ARQUITECTURA.md apps/gen-auditor/README.md apps/gen-auditor/docs/OPERACION.md packages/arcop-open/README.md tests/procedencia.test.mjs -m "Dejar escrita la procedencia del código JS (NOTICE y README) y quitar de la documentación el paquete Laravel retirado"`

## Tarea 3: guarda permanente contra la identidad municipal y CHANGELOG 1.0.0

**Archivos:** `tests/sin-identidad-municipal.test.mjs` (nuevo) y `CHANGELOG.md`.

**Comportamiento exacto:**

1. `CHANGELOG.md`: se reemplazan las líneas 1-8 de la base, desde `# Changelog` hasta `## Sin publicar` inclusive, por
   el texto de abajo. Desde `## [v0.4.1] - 2026-10-01` hacia abajo **no se toca nada** (historial, incluidos los
   enlaces finales):

```markdown
# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/).
Desde la 1.0.0 este repositorio es el monorepo de ARCOP Open (`packages/arcop-open`)
y Gen-Auditor (`apps/gen-auditor`) y sigue versionado semántico. Las entradas v0.x
son el historial del paquete Laravel que vivía en la raíz y se conservan como registro.

## Sin publicar

## [v1.0.0] - sin fecha de publicación

### Retirado

- **Cambio incompatible: sale de la raíz el paquete Laravel heredado (panel Blade del ciclo ARCOP).**
  Se retiran `src/`, las pruebas PHP de `tests/`, `resources/`, `routes/`, `config/`, `database/`,
  `composer.json`, `phpstan.neon`, `phpunit.xml` y su plan de diseño en `docs/superpowers/`. Ningún
  sistema lo consumía (comprobado el 2026-12-01). El paquete Composer deja de publicarse desde aquí.

### Cambiado

- El CI corre `node --test tests/*.test.mjs`, `npm ci && npm run check` en `apps/gen-auditor` y
  `npm ci && npm test` en `packages/arcop-open`, en runners hospedados de GitHub (`ubuntu-24.04`).
  Dependabot vigila npm en ambos productos en vez de Composer.

### Añadido

- `NOTICE` y la sección «Procedencia» del README: autoría y fechas del código de `apps/gen-auditor` y
  `packages/arcop-open`. La publicación como MIT queda sujeta a la aprobación del titular.
- Guarda `tests/sin-identidad-municipal.test.mjs`: falla si reaparece en el árbol vigente un rastro de
  una lista cerrada de identidades ajenas.
```

2. `tests/sin-identidad-municipal.test.mjs`, tal cual (es el test de aceptación):

```js
// Guarda permanente (retirar-copia-php, Tarea 3): el árbol vigente no lleva identidad municipal.
// Lista CERRADA, decisión de César (2026-12-01): agregar o quitar un patrón es decisión del dueño.
// Recorre los archivos versionados (git ls-files) y excluye: .git (no lo lista git), CHANGELOG.md
// (historial v0.x; su encabezado vigente sí se revisa abajo), vendor/, node_modules/, .superpowers/
// (arnés local, no versionado) y este mismo archivo, que contiene los patrones.
import test from 'node:test';
import assert from 'node:assert/strict';
import { execFileSync } from 'node:child_process';
import { existsSync, readFileSync, statSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const ESTE = 'tests/sin-identidad-municipal.test.mjs';

const PATRONES = [
  ['Muni\\', /Muni\\/],
  ['muni-graneros', /muni-graneros/i],
  ['muni-ui', /muni-ui/i],
  ['municipalidadgraneros', /municipalidadgraneros/i],
  ['Graneros', /graneros/i],
  ['--muni-', /--muni-/],
];

const excluido = (f) =>
  f === ESTE ||
  f === 'CHANGELOG.md' ||
  f.startsWith('.git/') ||
  f.startsWith('.superpowers/') ||
  /(^|\/)(vendor|node_modules)\//.test(f);

function archivosVigentes() {
  return execFileSync('git', ['ls-files', '-z'], { cwd: raiz, encoding: 'utf8' })
    .split('\0')
    .filter(Boolean)
    .filter((f) => !excluido(f))
    .filter((f) => {
      const p = path.join(raiz, f);
      return existsSync(p) && statSync(p).isFile();
    });
}

function rastros(texto, prefijo) {
  const hallados = [];
  texto.split('\n').forEach((linea, i) => {
    for (const [etiqueta, re] of PATRONES) {
      if (re.test(linea)) hallados.push(`${prefijo}:${i + 1}: ${etiqueta}`);
    }
  });
  return hallados;
}

test('el detector reconoce cada patrón de la lista cerrada', () => {
  const muestras = [
    'use Muni\\Arcop\\Permisos;',
    '"muni-graneros/laravel-muni-shared"',
    'laravel-muni-ui',
    'https://municipalidadgraneros.cl',
    'Municipalidad de Graneros',
    'var(--muni-bg, #fff)',
  ];
  muestras.forEach((m, i) => assert.ok(PATRONES[i][1].test(m), `no detecta ${PATRONES[i][0]}`));
});

test('el recorrido ve el árbol real (no está vacío)', () => {
  const a = archivosVigentes();
  for (const f of ['README.md', 'NOTICE', 'apps/gen-auditor/package.json', 'packages/arcop-open/package.json']) {
    assert.ok(a.includes(f), `el recorrido no incluye ${f}`);
  }
  assert.ok(!a.includes('CHANGELOG.md') && !a.includes(ESTE));
});

test('ningún archivo vigente lleva rastros de la lista cerrada', () => {
  const hallados = [];
  for (const f of archivosVigentes()) {
    const buf = readFileSync(path.join(raiz, f));
    if (buf.includes(0)) continue; // binario
    hallados.push(...rastros(buf.toString('utf8'), f));
  }
  assert.deepEqual(hallados, []);
});

test('CHANGELOG: el encabezado vigente declara la 1.0.0 y está limpio; el historial v0.x se conserva', () => {
  const c = readFileSync(path.join(raiz, 'CHANGELOG.md'), 'utf8');
  const corte = c.indexOf('\n## [v0.');
  assert.ok(corte > 0, 'falta el historial v0.x');
  const vigente = c.slice(0, corte);
  assert.match(vigente, /^## \[v1\.0\.0\]/m);
  assert.match(vigente, /^### Retirado$/m);
  assert.match(vigente, /panel Blade/);
  assert.doesNotMatch(vigente, /0\.x significa/);
  assert.deepEqual(rastros(vigente, 'CHANGELOG.md (vigente)'), []);
  assert.match(c, /^## \[v0\.4\.1\] - 2026-10-01$/m);
});
```

Rojo esperado tras las tareas 1 y 2: falla el test del CHANGELOG (no hay `## [v1.0.0]` y sigue «0.x significa»).
Los otros tres pasan si las tareas 1 y 2 quedaron completas. **Si el test del árbol falla, se corrige el archivo
que señala, nunca la lista ni las exclusiones.**

`NOTICE` tiene que estar commiteado (Tarea 2) para que `git ls-files` lo vea. Por eso esta tarea va después.

**Verificación** (desde la raíz del worktree):

```bash
bash $S/verificar.sh retirar-copia-php 3 --rojo 'node --test tests/sin-identidad-municipal.test.mjs'   # antes: # fail 1 (CHANGELOG)
bash $S/verificar.sh retirar-copia-php 3 'node --test tests/sin-identidad-municipal.test.mjs'          # → # pass 4, # fail 0
bash $S/verificar.sh retirar-copia-php 3 'node --test tests/*.test.mjs'                                # → # pass 15, # fail 0 (tres guardas de la raíz, sin dependencias)
```

**Criterios de aceptación:** los dos comandos en verde. `git diff HEAD~1 -- CHANGELOG.md` solo cambia el
encabezado, de la línea 1 a la 8.

**Commit:**
`git commit --only -- CHANGELOG.md tests/sin-identidad-municipal.test.mjs -m "Guarda permanente contra la identidad municipal en el árbol vigente y CHANGELOG 1.0.0"`

## Verificación final

**Local (constructor, Xeon)**, desde la raíz del worktree, cada uno con
`bash $S/verificar.sh retirar-copia-php final '<comando>'`:

```bash
node --test tests/*.test.mjs                                                          # guardas: # fail 0
~/bin/carga-segura red-team -- red-team-fuzzer .
~/bin/carga-segura patrones -- universal-pattern-detector --with-semgrep .
test "$(git ls-files "*.php" | wc -l)" -eq 0                                         # comillas dobles: va dentro de '...'
```

Los dos escáneres son estáticos (sin build, navegador ni docker) y la compuerta de entrega los exige con salida 0
porque el diff toca archivos que no son `.md`. Una salida 1 es un hallazgo alto y se corrige. No hay PHPStan, Pest ni
`tsc`: el repo deja de tener PHP y los productos son JavaScript sin TypeScript.

**Remota (orquestador, tras publicar la PR; el constructor no la corre).** El CI hospedado ejecuta `node --test
tests/*.test.mjs`, `npm ci && npm run check` en `apps/gen-auditor` (`node --check`, `npm test` completo y `vite
build`) y `npm ci && npm test` en `packages/arcop-open`. `__PR__` es el número de la PR:

```bash
bash $S/verificar.sh retirar-copia-php final 'gh pr checks __PR__ -R buguenocesar92/arcop-open-gen-auditor-sistema-completo --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/arcop-open-gen-auditor-sistema-completo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/arcop-open-gen-auditor-sistema-completo --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Forma validada por la coordinación (`~/Dev/reports/personal/dev64-herramientas/evidencia-remota.md`). Dentro del
argumento entre comillas simples solo hay comillas dobles, así que no hace falta escapar. HEAD empujado antes; justo
tras el push «no checks reported» o un check pendiente **no** valen como rojo: esperar a que aparezcan los checks. La entrega no se da por buena sin esta línea en verde: todos los checks en `pass` o `skipping` y
la PR apuntando al `HEAD` local.

## Fuera de alcance

- `apps/gen-auditor/web/main.jsx`, incluida su línea 162 («paquete municipal», «paquete Laravel histórico»), y
  `apps/gen-auditor/tests/bridge.test.js` (`product:'Municipal'`). No están en la lista cerrada y main.jsx lo edita
  modales-contraste. Se tratan en un carril posterior si César lo pide.
- Cambiar cualquier licencia (`LICENSE`, campo `license` de `package.json`). Publicar como MIT espera la aprobación
  de César repo por repo. Ojo: los `LICENSE` actuales ya dicen MIT con «Hefesto Studio contributors» como titular, lo
  que no coincide con el titular del NOTICE. Lo decide César.
- Las versiones de `apps/gen-auditor/package.json` y `packages/arcop-open/package.json` (0.1.0). La 1.0.0 es la del
  repo, no la de cada producto.
- `.githooks/` (incluido el comentario `muni-kit-host` de `pre-commit:62` y los pasos PHP ya inertes), `.gitignore`
  (líneas `composer.lock` y `.phpunit.result.cache`) y `VALIDACION.md:21`, que es el registro histórico de la
  validación del 16-oct.
- `apps/gen-auditor/docs/OPERACION.md:7` («migraciones Composer»): es una regla general y no nombra el paquete.
- Agregar `npm audit` al CI: el job viejo tenía `composer audit` bloqueante y su equivalente npm podría bloquear por
  avisos ajenos a este cambio. Es un carril aparte.
- El repo hermano `hefesto-arcop-open-gen-auditor` (otra copia con `muni-graneros/laravel-arcop-panel`). Lo
  decide César.
- Reescribir la historia de git: se retira por PR normal.
- Un job de navegador (Playwright/Chromium) en el CI: lo agrega modales-contraste (su Tarea 4), que es el carril que
  crea `scripts/dialog-check.mjs`. Este carril no ejecuta ni agrega nada de navegador.

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.

PLAN_LISTO
