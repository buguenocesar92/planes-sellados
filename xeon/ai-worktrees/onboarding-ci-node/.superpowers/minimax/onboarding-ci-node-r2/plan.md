# Plan: el test de Node corre en el CI existente — hefesto-laravel-onboarding

Repo `buguenocesar92/hefesto-laravel-onboarding`, rama `ci/claude-test-node` creada desde `origin/main` (HEAD de
partida `66fd99e`). El PR va contra `main`.

Objetivo: que `tests/js/pre-accion.test.mjs` corra en el CI actual como UN PASO MÁS del job `pruebas` (no job nuevo,
no matriz nueva), una sola vez aunque la matriz tenga tres versiones de PHP, con Node 22 y sin `npm install`.

Variable usada en los comandos: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Por qué r2

El slug `onboarding-ci-node` registró por error un final remoto con el número de PR vacío (`gh pr checks  -R …`, exit 1), porque el push lo bloqueó el hook del Xeon: la rama `ci/*` no está permitida y se renombró a `bugfix/claude-ci-test-node`. La compuerta no deja anular ese bloque, así que la evidencia se rehace desde cero en este slug, sin tocar ni copiar el verificacion.txt viejo. El código ya está commiteado (`7a47c64`): el rojo se demuestra en un worktree temporal en la base `66fd99e`, con solo el test copiado.

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman (este plan NO tiene `## Docker permitido`), inspeccionar contenedores o procesos ajenos, leer
  `.env`, entornos o credenciales ajenas.
- Prohibido editar a mano `verificacion.txt` (es de solo anexar) y cambiar tests para que pasen.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Regla de César (2-dic), nada de carga en el Xeon: el constructor SOLO corre `node --test` y `node --check` sobre los
  dos archivos de `tests/js/` nombrados abajo y los comandos `git` del plan. NO corre `composer install`, Pest,
  PHPStan, Pint, `composer audit`, `npm` de ningún tipo ni escáneres pesados fuera de la Verificación final.
- Nunca definir `CARGA_MAX*` ni usar `nice`/`ionice`; no editar `~/bin/carga-segura` ni la skill. NUNCA envolver al
  constructor en `carga-segura`.
- Sin push, sin PR, sin `gh`: el push, el PR y la evidencia remota los hace el arquitecto.
- Prohibido usar `secrets.*`, tokens o valores reales en el workflow.
- Rutas cerradas (únicos archivos que se crean o cambian): `.github/workflows/ci.yml` y `tests/js/ci-workflow.test.mjs`.
  No crear `package.json` ni `package-lock.json`.
- Si algo es imposible, escribirlo en `.superpowers/minimax/onboarding-ci-node-r2/bloqueo.md` y detenerse.

## Diagnóstico

- `.github/workflows/ci.yml:29-41`: un solo job `pruebas` (`runs-on: ubuntu-latest`, línea 32; GitHub, no el Xeon)
  con `strategy.matrix.php: ['8.3', '8.4', '8.5']` (línea 41) y `fail-fast: false` (línea 39). Pasos (`:43-67`):
  checkout, setup-php, `composer install`, Pint, PHPStan, `composer audit`, Pest. **Ningún paso corre Node**: el test
  `tests/js/pre-accion.test.mjs` existe pero el CI nunca lo ejecuta.
- **Convención de acciones del repo:** fijadas por mayor (`actions/checkout@v7`, línea 44; `shivammathur/setup-php@v2`,
  línea 47). Se sigue igual: `actions/setup-node@v7` (v7.2.0 es la última, consultado con `gh api` el 2-dic para el
  carril hermano `ordenia-ci`; `setup-node@v7` mantiene la entrada `node-version`).
- **El test no tiene dependencias:** `tests/js/pre-accion.test.mjs:1-3` importa solo `node:test`, `node:assert/strict`
  y `../../resources/js/onboarding-pre-accion.js`, que no importa nada (sus exportaciones empiezan en la línea 4,
  `export const PATRON_PRE_ACCION`). El repo no tiene `package.json` ni `package-lock.json`: **sin `npm install`** y
  **sin `cache: npm`** (setup-node falla si pide caché sin lockfile). Comprobado por el arquitecto con Node 22.23.4:
  `node --test tests/js/pre-accion.test.mjs` → `# pass 7`, `# fail 0`.
- **Una sola vez:** el paso va con `if: matrix.php == '8.3'` (el mínimo de `composer.json:14`, `"php": "^8.3"`). El JS
  no depende de PHP; correrlo tres veces solo gasta minutos.
- **Posición:** justo después del checkout (línea 44) y antes de setup-php: falla rápido y no depende de
  `composer install`.
- **El test de aceptación también corre en el CI:** el paso ejecuta los dos archivos
  (`node --test tests/js/pre-accion.test.mjs tests/js/ci-workflow.test.mjs`), así la guarda del workflow no queda solo
  en local. Pest no recoge `.mjs` (`phpunit.xml:7-9` busca en `tests` con el sufijo por omisión `Test.php`).
- **No hay tests de workflow en Pest** (`tests/` no referencia `.github` ni `ci.yml`; no hay `vendor/` en el
  worktree), así que el test de aceptación es un `node:test` mínimo que lee el YAML como texto, sin dependencias, igual
  que `tests/js/pre-accion.test.mjs`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son dos pasos declarativos en un workflow y un test que lee texto; no hay código de aplicación.

## Tarea 1: paso de Node en el job `pruebas` y su test

### Paso 1 (rojo): crear `tests/js/ci-workflow.test.mjs` exactamente así

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { existsSync, readFileSync } from 'node:fs';

const RUTA = new URL('../../.github/workflows/ci.yml', import.meta.url);
const TEST_NODE = new URL('./pre-accion.test.mjs', import.meta.url);

function yaml() {
    return readFileSync(RUTA, 'utf8')
        .replace(/\r\n/g, '\n')
        .split('\n')
        .filter((linea) => !/^\s*#/.test(linea))
        .join('\n');
}

// Pasos del job: cada uno empieza con "      - " (seis espacios) después de "    steps:".
function pasos() {
    const texto = yaml();
    const marca = '\n    steps:\n';
    const inicio = texto.indexOf(marca);
    assert.notEqual(inicio, -1, 'falta steps en el job');

    return texto
        .slice(inicio + marca.length)
        .split(/\n(?= {6}- )/)
        .map((paso) => paso.trim())
        .filter((paso) => paso.startsWith('- '));
}

const SOLO_UNA_VEZ = /^\s*if:\s*matrix\.php\s*==\s*'8\.3'\s*$/m;

test('existe el test de Node que el CI debe correr', () => {
    assert.ok(existsSync(TEST_NODE), 'falta tests/js/pre-accion.test.mjs');
});

test('sigue habiendo un solo job y la matriz PHP intacta', () => {
    const texto = yaml();
    const jobs = texto.slice(texto.indexOf('\njobs:\n'));
    assert.equal([...jobs.matchAll(/^ {2}[\w-]+:\s*$/gm)].length, 1, 'debe haber exactamente un job');
    assert.match(texto, /^ {2}pruebas:\s*$/m);
    assert.equal([...texto.matchAll(/^\s+matrix:\s*$/gm)].length, 1, 'una sola matriz');
    assert.match(texto, /^\s+php:\s*\['8\.3', '8\.4', '8\.5'\]\s*$/m);
});

test('setup-node fijado por mayor, Node 22, sin caché y una sola vez', () => {
    const node = pasos().filter((paso) => /uses:\s*actions\/setup-node@/.test(paso));
    assert.equal(node.length, 1, 'un solo paso setup-node');
    assert.match(node[0], /uses:\s*actions\/setup-node@v\d+\s*$/m);
    assert.match(node[0], /node-version:\s*'22'\s*$/m);
    assert.match(node[0], SOLO_UNA_VEZ, 'setup-node debe ir con if: matrix.php == \'8.3\'');
    assert.doesNotMatch(node[0], /cache:/, 'sin lockfile no hay caché de npm');
});

test('corre el test de pre-acción con node --test, una sola vez y después de setup-node', () => {
    const lista = pasos();
    const indiceNode = lista.findIndex((paso) => /uses:\s*actions\/setup-node@/.test(paso));
    const corridas = lista.filter((paso) => /run:\s*node --test\b/.test(paso));
    assert.equal(corridas.length, 1, 'un solo paso node --test');
    assert.match(corridas[0], /run:\s*node --test tests\/js\/pre-accion\.test\.mjs tests\/js\/ci-workflow\.test\.mjs\s*$/m);
    assert.match(corridas[0], SOLO_UNA_VEZ, 'node --test debe ir con if: matrix.php == \'8.3\'');
    assert.ok(lista.indexOf(corridas[0]) > indiceNode, 'node --test va después de setup-node');
});

test('sin npm install, sin package.json y sin secretos', () => {
    const texto = yaml();
    assert.doesNotMatch(texto, /\bnpm\s+(ci|install|i)\b/);
    assert.ok(!existsSync(new URL('../../package.json', import.meta.url)), 'no se crea package.json');
    assert.ok(!texto.includes('secrets.'), 'el workflow no debe referenciar secrets.*');
});
```

Rojo (antes de tocar el workflow; debe salir ≠ 0 porque faltan los pasos de Node):

```
bash $S/verificar.sh onboarding-ci-node-r2 1 --rojo 't=$(mktemp -d -p "$HOME/ai-worktrees")/b && git worktree add -q --detach "$t" 66fd99e && mkdir -p "$t/tests/js" && cp tests/js/ci-workflow.test.mjs "$t/tests/js/" && (cd "$t" && node --test tests/js/ci-workflow.test.mjs); r=$?; git worktree remove --force "$t"; exit $r'
```

### Paso 2 (verde): editar `.github/workflows/ci.yml`

Insertar entre la línea 44 (`      - uses: actions/checkout@v7`) y la línea en blanco que precede a
`      - name: Preparar PHP` exactamente esto (nada más cambia en el archivo):

```yaml

      # Node una sola vez, no por versión de PHP: el JS del paquete no depende de
      # PHP. Sin package.json: el test solo usa node:test, sin npm install.
      - name: Preparar Node
        if: matrix.php == '8.3'
        uses: actions/setup-node@v7
        with:
          node-version: '22'

      - name: Test de Node (pre-acción del tour)
        if: matrix.php == '8.3'
        run: node --test tests/js/pre-accion.test.mjs tests/js/ci-workflow.test.mjs
```

El bloque de pasos queda así (referencia; las líneas de PHP no cambian):

```yaml
    steps:
      - uses: actions/checkout@v7

      # Node una sola vez, no por versión de PHP: el JS del paquete no depende de
      # PHP. Sin package.json: el test solo usa node:test, sin npm install.
      - name: Preparar Node
        if: matrix.php == '8.3'
        uses: actions/setup-node@v7
        with:
          node-version: '22'

      - name: Test de Node (pre-acción del tour)
        if: matrix.php == '8.3'
        run: node --test tests/js/pre-accion.test.mjs tests/js/ci-workflow.test.mjs

      - name: Preparar PHP
        uses: shivammathur/setup-php@v2
        ...
```

Verificación (literal, en este orden; todas → 0):

```
bash $S/verificar.sh onboarding-ci-node-r2 1 'node --check tests/js/ci-workflow.test.mjs'
bash $S/verificar.sh onboarding-ci-node-r2 1 'node --test tests/js/pre-accion.test.mjs tests/js/ci-workflow.test.mjs'
```

`node --test` → `# pass 12`, `# fail 0` (7 de pre-acción + 5 del workflow).

### Paso 3: commit local

```
git add -- .github/workflows/ci.yml tests/js/ci-workflow.test.mjs && git commit --only -m "$(printf 'ci: corre el test de Node de la pre-acción en el job de pruebas\n\nEl test tests/js/pre-accion.test.mjs existía pero el CI nunca lo ejecutaba.\nVa como un paso más del job actual, una sola vez (PHP 8.3) con Node 22 y\nsin npm install porque solo usa node:test. Un test lee el YAML y exige\nesos pasos para que no se pierdan.')" -- .github/workflows/ci.yml tests/js/ci-workflow.test.mjs
```

Sin Co-Authored-By ni atribución a IA. No agregar al commit el directorio `.superpowers/`.

Tras el commit (→ 0: solo esas dos rutas cambian respecto del punto de partida):

```
bash $S/verificar.sh onboarding-ci-node-r2 1 'test "$(git diff --name-only 66fd99e HEAD -- . ":!.superpowers" | LC_ALL=C sort | paste -sd,)" = ".github/workflows/ci.yml,tests/js/ci-workflow.test.mjs"'
```

## Verificación final

El constructor, con `verificar.sh onboarding-ci-node-r2 final`, uno a la vez:

1. `bash $S/verificar.sh onboarding-ci-node-r2 final 'node --test tests/js/pre-accion.test.mjs tests/js/ci-workflow.test.mjs'` → 0.
2. `bash $S/verificar.sh onboarding-ci-node-r2 final 'red-team-fuzzer .'` → 0.
3. `bash $S/verificar.sh onboarding-ci-node-r2 final 'universal-pattern-detector --with-semgrep .'` → 0.

El arquitecto (no el constructor), tras `git push` de `ci/claude-test-node` y abrir el PR `P` contra `main` (el CI
corre en `pull_request` sin filtro de rama, `ci.yml:16`; los tres jobs de la matriz deben salir verdes y el de PHP 8.3
debe mostrar el paso «Test de Node (pre-acción del tour)» ejecutado):

4. `bash $S/verificar.sh onboarding-ci-node-r2 final 'gh pr checks P -R buguenocesar92/hefesto-laravel-onboarding --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-laravel-onboarding --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-laravel-onboarding --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` → 0
   (`P` = número del PR de este carril).

## Fuera de alcance

Job o matriz nuevos, `package.json`/lockfile/ESLint/Prettier para el JS, cambiar `runs-on`, las versiones de PHP, los
pasos de Pint/PHPStan/audit/Pest, fijar acciones por SHA (el repo fija por mayor), `resources/js/` y el test existente
`tests/js/pre-accion.test.mjs`, protección de ramas, Dependabot, release/tag y `.env*`.

PLAN_LISTO
