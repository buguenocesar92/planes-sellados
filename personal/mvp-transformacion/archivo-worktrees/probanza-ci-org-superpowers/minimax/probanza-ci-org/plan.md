# Plan: probanza-ci-org

- **Repo:** Hefesto-spa/hefesto-probanza (Hefesto, cuenta personal).
- **Worktree:** `~/ai-worktrees/probanza-ci-org`, rama `feature/ci-org-probanza`, sacada de `origin/develop af7bb95`.
- **Encargo:** traspaso de MVP, grupo B, transformación total (dev-8e, 6-dic). Esta es la tarea 1 de unas 6: la CI de la organización.

## Datos de cliente: no


## Diagnóstico

1. **No hay CI.** `.github/` solo trae `copilot-instructions.md`. No hay workflows y nunca corrió nada en GitHub (diagnóstico del 6-dic en `~/Dev/reports/personal/mvp-transformacion/diag-b2.md`, sección «hefesto-probanza»).
2. **El repo es Node puro, sin dependencias.** `package.json` declara `"dependencies": {}`, `engines.node >=20` y `"test": "node tools/probar.mjs"`. Ese runner descubre `tests/*.test.mjs` y falla con 2 si no encuentra ninguno (`tools/probar.mjs:18-26`). No hay `package-lock.json` ni nada que instalar.
3. **El patrón de la organización** se toma de `Hefesto-spa/hefesto-lead-finder`, `.github/workflows/ci.yml`:
   - `permissions: contents: read` a nivel de workflow;
   - acciones fijadas por SHA de 40 caracteres:
     - `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7`;
     - `actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7`;
   - gitleaks 8.30.1 instalado desde el binario oficial y verificado con `sha256sum -c` contra `551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb` (`gitleaks_8.30.1_linux_x64.tar.gz`). El tar se descomprime entero, sin selector de miembro, y el binario se instala con `install`;
   - un job agregador «CI listo».

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Es un workflow de CI y un test de contrato que lee un archivo de texto. No hay variantes ni acoplamiento que lo justifiquen.

## Reglas para el constructor

- **Sin carga en el Xeon (César, 2-dic).**
  - Prohibido en local: `docker`, `npm install`, `npm ci`, `npm test` completo, builds, `~/bin/carga-segura` y `gh`.
  - Permitido en local: editar, `git`, `node --check`, `node --test tests/ci-workflow.test.mjs` (solo ese archivo, que corre en milisegundos y sin dependencias) y los escáneres de la verificación final.
  - La suite completa corre en el CI del PR.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando que use `$S`.
- **Commits:**
  - `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin `Co-Authored-By` ni atribución a una IA;
  - nunca `--no-verify`, `core.hooksPath=/dev/null`, `SKIP_PREPUSH_TESTS` ni `*_OMITIR`;
  - nada de push ni de PR: el PR lo abre el arquitecto.
- **Verificación:**
  - cada verificación se registra con `bash $S/verificar.sh probanza-ci-org <N|final> [--rojo] '<comando literal>'`;
  - `verificacion.txt` solo se anexa, nunca se edita a mano;
  - si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.
- **Alcance:** no toques código de `nucleo/`, `mesa/`, `puerta/`, `server/`, `panel/` ni `vendor/`. Solo los archivos que nombra cada tarea.

## Tarea 1: test de contrato del workflow (rojo)

**Archivo:** `tests/ci-workflow.test.mjs` (nuevo), con este contenido exacto:

```js
// Contrato de la CI de la organización.
//
// Sin `.github/workflows/ci.yml` un PR corre cero checks y nadie lo nota. Este test
// fija lo que la organización exige de todo workflow: permisos mínimos, acciones
// fijadas por SHA completo (un tag es mutable), gitleaks verificado por sha256 y
// que la suite real se ejecute. No usa un parser de YAML porque el paquete no tiene
// dependencias: lee el texto, que basta para estas reglas.

import {test} from 'node:test';
import assert from 'node:assert/strict';
import {existsSync, readFileSync} from 'node:fs';
import {fileURLToPath} from 'node:url';
import {dirname, resolve} from 'node:path';

const raiz = resolve(dirname(fileURLToPath(import.meta.url)), '..');
const ruta = resolve(raiz, '.github/workflows/ci.yml');

function leer() {
  assert.ok(existsSync(ruta), 'falta .github/workflows/ci.yml');
  return readFileSync(ruta, 'utf8');
}

test('el workflow corre en pull_request y en push a main y develop', () => {
  const ci = leer();
  assert.match(ci, /^on:\s*$/m);
  assert.match(ci, /^\s{2}pull_request:/m);
  assert.match(ci, /^\s{2}push:\s*\n\s{4}branches:\s*\[\s*main\s*,\s*develop\s*\]/m);
  assert.doesNotMatch(ci, /pull_request_target|workflow_run/);
});

test('permisos mínimos: contents read a nivel de workflow y nada de write', () => {
  const ci = leer();
  assert.match(ci, /^permissions:\s*\n\s{2}contents:\s*read\s*$/m);
  assert.doesNotMatch(ci, /:\s*write\b/);
});

test('toda acción de terceros va fijada por SHA de 40 caracteres', () => {
  const ci = leer();
  const usos = [...ci.matchAll(/uses:\s*([^\s#]+)/g)].map((m) => m[1]);
  assert.ok(usos.length > 0, 'el workflow no usa ninguna acción');
  for (const u of usos) {
    assert.match(u, /^[\w.-]+\/[\w.-]+@[0-9a-f]{40}$/, `acción sin SHA completo: ${u}`);
  }
});

test('corre la suite real y el informe con Node 22', () => {
  const ci = leer();
  assert.match(ci, /node-version:\s*["']?22["']?/);
  assert.match(ci, /run:\s*npm test\s*$/m);
  assert.match(ci, /run:\s*node --check server\/index\.mjs\s*$/m);
});

test('gitleaks se instala verificado por sha256 y escanea árbol e historial', () => {
  const ci = leer();
  assert.match(ci, /SHA256:\s*551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb/);
  assert.match(ci, /sha256sum -c/);
  assert.match(ci, /gitleaks dir \. [^\n]*--redact/);
  assert.match(ci, /gitleaks git \. [^\n]*--redact/);
  assert.match(ci, /fetch-depth:\s*0/);
});

test('hay un job agregador «CI listo» que depende de todos los demás', () => {
  const ci = leer();
  assert.match(ci, /name:\s*CI listo/);
  assert.match(ci, /needs:\s*\[\s*pruebas\s*,\s*secretos\s*\]/);
  assert.match(ci, /if:\s*\$\{\{\s*always\(\)\s*\}\}/);
});
```

**Verificación (rojo, antes de crear el workflow):**

`bash $S/verificar.sh probanza-ci-org 1 --rojo 'node --test tests/ci-workflow.test.mjs'`

Commit: `git -c core.fsmonitor=false commit --only -- tests/ci-workflow.test.mjs`

## Tarea 2: el workflow (verde)

**Archivo:** `.github/workflows/ci.yml` (nuevo).

Tiene que cumplir el test de la tarea 1 sin tocarlo:

- `name: CI`;
- `on:` con `pull_request:`, `push:` con `branches: [main, develop]` y `workflow_dispatch:`;
- `permissions:` con `contents: read`;
- `concurrency` por `github.ref` con `cancel-in-progress: true`.

**Job `pruebas`** («Pruebas (node --test)»):

- `runs-on: ubuntu-24.04` y `timeout-minutes: 10`;
- `actions/checkout` fijado por SHA;
- `actions/setup-node` fijado por SHA, con `node-version: "22"` y SIN `cache:`, porque no hay lockfile;
- pasos con `run: node --check server/index.mjs`, `run: npm test` y `run: npm run informe -- --help || true`. Este último NO se agrega si `cli/informe.mjs` no acepta `--help`: léelo y decide; si dudas, no lo pongas.

**Job `secretos`** («Escaneo de secretos (gitleaks)»):

- checkout con `fetch-depth: 0`;
- el paso «Instalar gitleaks» se copia de la sección Diagnóstico punto 3 (VERSION, SHA256 y TARFILE como `env:`, `curl -fsSL --retry 3`, `sha256sum -c -`, tar sin selector e `install`);
- luego `gitleaks dir . --no-banner --redact` y `gitleaks git . --no-banner --redact`;
- sin `--config`, salvo que agregues `.gitleaks.toml`. Agrégalo solo si los fixtures dan falsos positivos, con la lista blanca anclada por ruta exacta (`paths`) y nunca por regex amplia; si lo agregas, usa `--config .gitleaks.toml` en los dos comandos.

**Job `ci-listo`** («CI listo»):

- `needs: [pruebas, secretos]` e `if: ${{ always() }}`;
- un paso que falle si algún `needs.*.result` no es `success`. Usa `${{ toJSON(needs) }}` en `env:` y `jq`, o compara los dos resultados explícitamente.

**Verificación:**

`bash $S/verificar.sh probanza-ci-org 2 'node --test tests/ci-workflow.test.mjs && node --check server/index.mjs && git diff --check HEAD~1'`

Commit: `git -c core.fsmonitor=false commit --only -- .github/workflows/ci.yml` (y `.gitleaks.toml` si lo agregaste).

## Verificación final

En local, con salida 0, registrado con `bash $S/verificar.sh probanza-ci-org final '<cmd>'`:

1. `red-team-fuzzer .`
2. `universal-pattern-detector --with-semgrep .`

Después el arquitecto empuja, abre el PR a `develop` y registra el final remoto con `ci-github.sh --repo Hefesto-spa/hefesto-probanza --sha <cabeza> --intervalo 120`. Los jobs obligatorios en pass son «Pruebas (node --test)», «Escaneo de secretos (gitleaks)» y «CI listo».

## Fuera de alcance

- Dockerfile, despliegue y guarda de acceso del servidor: son las tareas siguientes, y la guarda es zona sensible y espera a Codex.
- Base legal de la Ley 21.719 en `docs/LIMITES.md` (privacidad: zona sensible).
- Tema Hefesto y WCAG del panel.
- Merge de `develop` a `main`.

PLAN_LISTO
