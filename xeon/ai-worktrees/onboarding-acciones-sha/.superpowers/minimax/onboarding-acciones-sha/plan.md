# Plan: acciones del CI fijadas por SHA, con guarda — hefesto-laravel-onboarding

Repo `buguenocesar92/hefesto-laravel-onboarding`, rama `bugfix/claude-acciones-por-sha` creada desde `origin/main` (HEAD de partida `35ce3e2`, merge del
PR #6). Worktree `/home/cesar/ai-worktrees/onboarding-acciones-sha`. El PR va contra `main`.

Objetivo: las tres acciones de `.github/workflows/ci.yml` quedan fijadas por el SHA completo del commit de su versión,
con la versión en un comentario, y un test (que ya corre en el CI) rechaza cualquier `uses:` fijado por tag.

Variable usada en los comandos: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

Solo un workflow de CI y un test que lo lee como texto; ningún dato de cliente ni de la municipalidad.

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman (este plan NO tiene `## Docker permitido`), inspeccionar contenedores o procesos ajenos, leer
  `.env`, entornos o credenciales ajenas.
- Prohibido editar a mano `verificacion.txt` (es de solo anexar) y cambiar el test de aceptación para que pase: se
  copia **byte a byte** desde este plan.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de carga en el Xeon: el constructor SOLO corre `node --test`, `node --check`, `python3` (para validar el YAML)
  y los comandos `git` del plan. NO corre `composer`, Pest, PHPStan, Pint, `npm` de ningún tipo ni escáneres pesados
  fuera de la Verificación final.
- Nunca definir `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify` ni `HUMAN_OVERRIDE`; no editar `~/bin/carga-segura`, la
  skill ni `~/.config-claude`. NUNCA envolver al constructor en `carga-segura`.
- Sin push, sin PR, sin `gh`: el push, el PR y la evidencia remota los hace el arquitecto.
- Rutas cerradas (únicos archivos que cambian): `.github/workflows/ci.yml` y `tests/js/ci-workflow.test.mjs`.
- Los SHA son los de este plan, verificados por el arquitecto. El constructor no los busca ni los cambia.
- Si algo es imposible, escribirlo en `.superpowers/minimax/onboarding-acciones-sha/bloqueo.md` y detenerse.

## Diagnóstico

- `.github/workflows/ci.yml` fija las acciones por tag: `actions/checkout@v7` (línea 44), `actions/setup-node@v7`
  (línea 50) y `shivammathur/setup-php@v2` (línea 59). Un tag se puede mover: el código que corre en el CI cambiaría
  sin que cambie el workflow (ataque de cadena de suministro). Ningún test lo impide: `tests/js/ci-workflow.test.mjs`
  hasta exige `setup-node@v\d+` (la convención anterior del repo).
- SHA verificados por el arquitecto el 3-dic con `gh api repos/<dueño>/<acción>/git/ref/tags/<tag>` (y desreferencia
  del tag anotado de setup-php con `git/tags/<sha>`):
  - `actions/checkout` `v7.0.1` (última) → commit `3d3c42e5aac5ba805825da76410c181273ba90b1` (el mismo que ya usa
    calify-fit);
  - `actions/setup-node` `v7.2.0` (última) → commit `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce`;
  - `shivammathur/setup-php` `2.40.0` (última de v2) → commit `eb7c497e18156a6bbabfef1d3a82760b9eda3962`.
- La guarda va en `tests/js/ci-workflow.test.mjs`, que el CI ya ejecuta (paso «Test de Node (pre-acción del tour)»):
  así rige en local y en el CI. Comprobado por el arquitecto sobre una copia: con el `ci.yml` actual el test sale
  `# fail 3`; con las tres líneas fijadas, `# pass 8`, `# fail 0`, y el YAML sigue siendo válido.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: tres líneas declarativas de un workflow y un test que lee texto.

## Tarea 1: fijar las acciones por SHA y la guarda

### Paso 1 (rojo): reemplazar `tests/js/ci-workflow.test.mjs` exactamente así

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

test('setup-node fijado por SHA de v7, Node 22, sin caché y una sola vez', () => {
    const node = pasos().filter((paso) => /uses:\s*actions\/setup-node@/.test(paso));
    assert.equal(node.length, 1, 'un solo paso setup-node');
    assert.match(node[0], /uses:\s*actions\/setup-node@[0-9a-f]{40} # v7\.\d+\.\d+\s*$/m);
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

// Toda acción externa va fijada por el SHA completo del commit, con su versión en un comentario:
// un tag se puede mover y cambiar el código que corre en el CI sin que el workflow cambie.
const ACCION_FIJADA = /^\s*(?:- )?uses:\s*[\w.-]+\/[\w./-]+@[0-9a-f]{40} # v?\d+\.\d+\.\d+\s*$/;

function lineasUses() {
    return readFileSync(RUTA, 'utf8')
        .replace(/\r\n/g, '\n')
        .split('\n')
        .filter((linea) => /^\s*(?:- )?uses:/.test(linea));
}

test('toda acción externa va fijada por SHA de 40 hex con su versión en un comentario', () => {
    const lineas = lineasUses();
    assert.ok(lineas.length > 0, 'el workflow usa acciones');
    for (const linea of lineas) {
        assert.match(linea, ACCION_FIJADA, `acción sin fijar por SHA: ${linea.trim()}`);
    }
});

test('la guarda rechaza una acción fijada por tag o por SHA corto', () => {
    assert.doesNotMatch('      - uses: actions/checkout@v7', ACCION_FIJADA);
    assert.doesNotMatch('        uses: shivammathur/setup-php@v2', ACCION_FIJADA);
    assert.doesNotMatch('      - uses: actions/checkout@3d3c42e # v7.0.1', ACCION_FIJADA);
    assert.doesNotMatch('      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1', ACCION_FIJADA);
    assert.match('      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1', ACCION_FIJADA);
});

test('las tres acciones quedan en los commits verificados de sus versiones', () => {
    const lineas = lineasUses().map((linea) => linea.trim());
    assert.deepEqual(lineas, [
        '- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1',
        'uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0',
        'uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0',
    ]);
});
```

Rojo (antes de tocar el workflow; debe salir ≠ 0):

```
bash $S/verificar.sh onboarding-acciones-sha 1 --rojo 'node --test tests/js/ci-workflow.test.mjs'
```

### Paso 2 (verde): editar `.github/workflows/ci.yml`

Solo cambian estas tres líneas, sin tocar indentación ni nada más:

- `      - uses: actions/checkout@v7` → `      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`
- `        uses: actions/setup-node@v7` → `        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0`
- `        uses: shivammathur/setup-php@v2` → `        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0`

Verde (cada uno → 0):

```
bash $S/verificar.sh onboarding-acciones-sha 1 'node --check tests/js/ci-workflow.test.mjs'
bash $S/verificar.sh onboarding-acciones-sha 1 'node --test tests/js/pre-accion.test.mjs tests/js/ci-workflow.test.mjs'
bash $S/verificar.sh onboarding-acciones-sha 1 'python3 -c "import sys, yaml; yaml.safe_load(open(sys.argv[1]))" .github/workflows/ci.yml'
```

### Paso 3: commit local

```
git -c core.fsmonitor=false commit --only -m "$(printf 'ci: fija por SHA las acciones del workflow y lo exige un test\n\nUn tag de una acción se puede mover y cambiar lo que corre en el CI sin\nque cambie el workflow. checkout, setup-node y setup-php quedan fijadas\nal commit de su versión, con la versión en un comentario, y el test del\nworkflow rechaza cualquier uses: fijado por tag o por SHA corto.')" -- .github/workflows/ci.yml tests/js/ci-workflow.test.mjs
```

Sin Co-Authored-By ni atribución a IA. No agregar al commit el directorio `.superpowers/`.

Tras el commit (cada uno → 0):

```
bash $S/verificar.sh onboarding-acciones-sha 1 'test "$(git diff --name-only 35ce3e2 HEAD -- . ":!.superpowers" | LC_ALL=C sort | paste -sd,)" = ".github/workflows/ci.yml,tests/js/ci-workflow.test.mjs"'
bash $S/verificar.sh onboarding-acciones-sha 1 'test "$(git diff 35ce3e2 HEAD -- .github/workflows/ci.yml | grep -cE "^[-+][^-+]")" -eq 6'
bash $S/verificar.sh onboarding-acciones-sha 1 'python3 /home/cesar/Dev/reports/personal/herramientas/tests-del-plan.py /home/cesar/.local/state/minimax-arquitecto/onboarding-acciones-sha-931840c8f03b/onboarding-acciones-sha/plan.md tests/js/ci-workflow.test.mjs'
```


## Verificación final

El constructor, con `verificar.sh onboarding-acciones-sha final`, uno a la vez:

1. `bash $S/verificar.sh onboarding-acciones-sha final 'node --test tests/js/pre-accion.test.mjs tests/js/ci-workflow.test.mjs'` → 0.
2. `bash $S/verificar.sh onboarding-acciones-sha final 'red-team-fuzzer .'` → 0.
3. `bash $S/verificar.sh onboarding-acciones-sha final 'universal-pattern-detector --with-semgrep .'` → 0.

El arquitecto (no el constructor), tras `git push` de `bugfix/claude-acciones-por-sha`, abrir el PR `P` contra `main`
y solo cuando Actions de la cuenta personal vuelva a tener billing:

4. `bash $S/verificar.sh onboarding-acciones-sha final 'gh pr checks P -R buguenocesar92/hefesto-laravel-onboarding --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-laravel-onboarding --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-laravel-onboarding --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pest + PHPStan + Pint + audit (8.3)" "Pest + PHPStan + Pint + audit (8.4)" "Pest + PHPStan + Pint + audit (8.5)"; do test "$(gh pr checks P -R buguenocesar92/hefesto-laravel-onboarding --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'` → 0
   (`P` = número del PR). Jobs obligatorios en `pass` por nombre exacto: los tres de la matriz,
   `Pest + PHPStan + Pint + audit (8.3)`, `(8.4)` y `(8.5)`. Ningún job se declara no aplicable.

## Fuera de alcance

Actualizar el código de las acciones a otra mayor, Dependabot para `github-actions`, cambiar `runs-on`, la matriz o los
pasos de PHP, `resources/js/`, `tests/js/pre-accion.test.mjs`, protección de ramas, release/tag y `.env*`.

PLAN_LISTO
