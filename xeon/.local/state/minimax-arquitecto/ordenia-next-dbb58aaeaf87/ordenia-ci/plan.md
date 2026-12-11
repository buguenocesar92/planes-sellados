# Plan: CI mínimo en GitHub Actions (check, build y tests) — ordenia

Rama `bugfix/claude-next-16-4-6` (PR #4, head `16579b2`), por orden del coordinador: el workflow entra en el mismo PR
para que la propia subida de next quede verificada por CI de GitHub. El repo no tiene `.github/workflows/`.

Sellado con `ARQ_CRITICA_PLAN=0`: son dos archivos nuevos (un workflow declarativo y su test), sin lógica de
aplicación, sin datos ni secretos; no es zona sensible (CI sin secretos, `permissions: contents: read`).

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman, inspeccionar contenedores o procesos ajenos, leer `.env`, entornos o credenciales ajenas.
- Prohibido editar a mano `verificacion.txt` (es de solo anexar) y cambiar tests para que pasen.
- Regla de César (2-dic), nada de carga en el Xeon: el constructor SOLO corre `node --test tests/ci-workflow.test.mjs`,
  `node --check tests/ci-workflow.test.mjs` y los comandos `git` de abajo. NO corre `npm ci`, `npm install`,
  `npm run check`, `npm run build`, `npm test` completo, `npx next ...`, docker ni escáneres pesados.
- Nunca definir `CARGA_MAX*` ni usar nice/ionice; no tocar `~/bin/carga-segura` ni la skill.
- Sin push, sin PR, sin `gh`: el push y la verificación por CI los hace el arquitecto.
- Prohibido usar `secrets.*`, tokens o valores reales en el workflow.
- Si algo es imposible, escribirlo en `.superpowers/minimax/ordenia-ci/bloqueo.md` y detenerse.

## Diagnóstico

- `package.json:15-22`: scripts disponibles `check` (`tsc --noEmit`, línea 19), `build` (`next build`, línea 16) y
  `test` (`node --test tests/*.test.mjs`, línea 22). **No hay script `lint`**: no se inventa uno.
- `package.json:6-8`: `engines.node` `>=22.13.0`; `Dockerfile:1` y `Dockerfile:9` usan `node:22-bookworm-slim`. El CI usa
  `node-version: '22'` (no `node-version-file: package.json`, que resolvería `>=22.13.0` a la última mayor y se
  apartaría de la imagen de producción).
- **Trampa de `npm run check` en checkout limpio**: `next-env.d.ts:3-4` (versionado) importa
  `./.next/types/routes.d.ts` y `./.next/types/root-params.d.ts`, y `.gitignore:2` ignora `.next/`. En un runner
  recién clonado `tsc --noEmit` antes de `next build` falla con TS2307. Solución sin tocar `package.json`: un paso
  `npx --no-install next typegen` entre `npm ci` y `npm run check`. El comando existe en next 16.4.6
  (`node_modules/next/dist/bin/next:245`, «Generate TypeScript definitions for routes, pages, and layouts without
  running a full build»). El orden pedido `npm ci → check → build → test` se mantiene.
- **Variables de entorno para `next build`: ninguna.** Todas las páginas son dinámicas (`app/page.tsx:4`,
  `app/login/page.tsx:2`, `app/reset-password/page.tsx:2`, `app/api/health/route.ts:2`: `dynamic='force-dynamic'`);
  `process.env.SUPABASE_URL`/`SUPABASE_PUBLISHABLE_KEY` se leen en tiempo de petición (`lib/supabase/server.ts:5`,
  `proxy.ts:9`), `APP_URL` en `proxy.ts:5`, `app/auth/confirm/route.ts:4`, `app/login/actions.ts:5-6`, y
  `DATABASE_URL` en `db/index.ts:5` dentro de una función. No hay `NEXT_PUBLIC_*` ni `next/font` (nada que pida red
  o valores al compilar). Prueba de producción: `Dockerfile:3-7` ya compila sin ninguna variable salvo
  `NEXT_TELEMETRY_DISABLED=1`. El job declara solo `NEXT_TELEMETRY_DISABLED: '1'` (no es secreto: apaga la telemetría
  de Next, igual que `Dockerfile:6`). **No hacen falta valores ficticios de Supabase.**
- **Tests sin secretos ni red externa**: `tests/app.test.mjs:3` arranca `.next/standalone/server.js` e inyecta su
  propio entorno (`APP_URL=http://127.0.0.1:13009`, `SUPABASE_URL=http://127.0.0.1:14999`,
  `SUPABASE_PUBLISHABLE_KEY=placeholder`, `DATABASE_URL=''`); todo es loopback y el 503 de `/api/health` es lo
  esperado (línea 9). `tests/whatsapp.test.mjs:3` arranca `integrations/whatsapp-gateway.mjs` con valores
  `test-*` y `ORDENIA_URL=http://localhost:1`; el evento válido lleva `entry:[]` (línea 9) y no sale a la red. Ninguno
  necesita servicios externos: no hay que aislar nada. `tests/app.test.mjs` exige que `npm run build` corra antes que
  `npm test` (usa `.next/standalone`), de ahí el orden.
- Versiones vigentes de las actions oficiales (consultado con `gh api .../releases/latest` el 2-dic):
  `actions/checkout` v7.0.1 y `actions/setup-node` v7.2.0; `setup-node@v7` mantiene las entradas `node-version` y
  `cache` (valores npm, yarn, pnpm). Se fijan por mayor: `@v7`.
- Minutos gratis: un job, sin matriz, sin reintentos, sin artefactos, sin caché de `.next`; caché solo de npm
  (`cache: npm`, clave por `package-lock.json`); `concurrency` cancela corridas viejas del mismo ref; `timeout-minutes: 10`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: es un archivo de configuración declarativo de CI y su test, sin código de aplicación.

## Tarea 1: workflow `ci.yml` y su test

Rutas cerradas (únicos archivos que se crean o cambian): `.github/workflows/ci.yml` y `tests/ci-workflow.test.mjs`.
`package.json` NO se toca (`npm test` incluye el test nuevo por el glob `tests/*.test.mjs`, y es liviano: solo lee un
archivo).

### Paso 1 (rojo): crear `tests/ci-workflow.test.mjs` exactamente así

```js
import {test} from 'node:test';
import assert from 'node:assert/strict';
import {existsSync, readFileSync} from 'node:fs';

const PATH = '.github/workflows/ci.yml';

function load() {
  assert.ok(existsSync(PATH), `falta ${PATH}`);
  return readFileSync(PATH, 'utf8')
    .replace(/\r\n/g, '\n')
    .split('\n')
    .filter((line) => !/^\s*#/.test(line))
    .join('\n');
}

// Cuerpo de una clave de primer nivel: las líneas indentadas que la siguen hasta la próxima clave de primer nivel.
function block(text, key) {
  const lines = text.split('\n');
  const start = lines.findIndex((line) => new RegExp(`^["']?${key}["']?:\\s*$`).test(line));
  assert.notEqual(start, -1, `falta la clave de primer nivel ${key}`);
  const body = [];
  for (const line of lines.slice(start + 1)) {
    if (/^\S/.test(line)) break;
    body.push(line);
  }
  return body.join('\n');
}

// Claves con exactamente dos espacios de indentación dentro de un bloque.
function childKeys(body) {
  return [...body.matchAll(/^ {2}([\w-]+):/gm)].map((m) => m[1]);
}

test('existe el workflow de CI', () => {
  assert.ok(existsSync(PATH), `falta ${PATH}`);
});

test('se dispara solo en pull_request y push a main', () => {
  const on = block(load(), 'on');
  assert.deepEqual(childKeys(on).sort(), ['pull_request', 'push']);
  for (const event of ['pull_request', 'push']) {
    const re = new RegExp(`^ {2}${event}:\\s*\\n\\s+branches:\\s*\\[\\s*["']?main["']?\\s*\\]\\s*$`, 'm');
    assert.match(on, re, `${event} debe limitarse a branches: [main]`);
  }
});

test('permisos mínimos: solo contents: read', () => {
  const body = block(load(), 'permissions');
  const lines = body.split('\n').filter((line) => line.trim() !== '');
  assert.deepEqual(lines.map((line) => line.trim()), ['contents: read']);
});

test('concurrency por ref con cancel-in-progress', () => {
  const body = block(load(), 'concurrency');
  assert.match(body, /^\s+group:.*github\.ref/m);
  assert.match(body, /^\s+cancel-in-progress:\s*true\s*$/m);
});

test('un solo job, en ubuntu-latest, sin matriz y con timeout corto', () => {
  const text = load();
  assert.equal(childKeys(block(text, 'jobs')).length, 1, 'debe haber exactamente un job');
  assert.match(text, /^\s+runs-on:\s*ubuntu-latest\s*$/m);
  assert.doesNotMatch(text, /^\s*(strategy|matrix):/m, 'sin strategy ni matrix');
  const timeout = text.match(/^\s+timeout-minutes:\s*(\d+)\s*$/m);
  assert.ok(timeout, 'falta timeout-minutes');
  const minutes = Number(timeout[1]);
  assert.ok(minutes > 0 && minutes <= 15, `timeout-minutes debe ser 1..15 y es ${minutes}`);
});

test('setup-node con caché npm', () => {
  const text = load();
  assert.match(text, /uses:\s*actions\/setup-node@v\d+\s*$/m);
  assert.match(text, /^\s+cache:\s*["']?npm["']?\s*$/m);
});

test('pasos npm ci, typegen, check, build y test en ese orden', () => {
  const runs = [...load().matchAll(/^\s*(?:-\s+)?run:\s*(.+?)\s*$/gm)].map((m) => m[1]);
  const expected = [
    /^npm ci(\s|$)/,
    /^npx --no-install next typegen$/,
    /^npm run check$/,
    /^npm run build$/,
    /^npm test$/,
  ];
  const positions = expected.map((re) => runs.findIndex((cmd) => re.test(cmd)));
  positions.forEach((pos, i) => assert.notEqual(pos, -1, `falta el paso ${expected[i]}`));
  for (let i = 1; i < positions.length; i++) {
    assert.ok(positions[i] > positions[i - 1], `el paso ${expected[i]} debe ir después de ${expected[i - 1]}`);
  }
});

test('no usa secretos', () => {
  assert.ok(!load().includes('secrets.'), 'el workflow no debe referenciar secrets.*');
});
```

Verificación del rojo (antes de crear el workflow; debe salir ≠ 0 porque el archivo no existe):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ordenia-ci 1 --rojo 'node --test tests/ci-workflow.test.mjs'
```

### Paso 2 (verde): crear `.github/workflows/ci.yml` exactamente así

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    env:
      NEXT_TELEMETRY_DISABLED: '1'
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: actions/setup-node@v7
        with:
          node-version: '22'
          cache: npm
      - run: npm ci --no-audit --no-fund
      - run: npx --no-install next typegen
      - run: npm run check
      - run: npm run build
      - run: npm test
```

Notas para el constructor: no agregar pasos, comentarios con `secrets`, `strategy`, artefactos, `actions/cache` ni
reintentos. `persist-credentials: false` evita dejar el token de checkout en `.git/config` (ningún paso lo necesita).

Verificación (cada comando literal, en este orden; salida esperada a la derecha):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ordenia-ci 1 'node --check tests/ci-workflow.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ordenia-ci 1 'node --test tests/ci-workflow.test.mjs'
```

- `node --check` → 0.
- `node --test` → 0, con `# pass 8` y `# fail 0`.

### Paso 3: commit local

```
git commit --only -- .github/workflows/ci.yml tests/ci-workflow.test.mjs
```

(antes, `git add` solo de esas dos rutas). Mensaje en español, sin Co-Authored-By ni atribución a IA:

```
ci: agrega workflow mínimo de GitHub Actions (check, build y tests)

El repo no tenía CI y la subida de next solo se verificaba a mano. Un job en
ubuntu-latest con Node 22 corre npm ci, next typegen, tsc, next build y la
suite node:test en cada PR y push a main, con permisos de solo lectura y sin
secretos. next typegen va antes de tsc porque next-env.d.ts importa tipos de
.next/ que no existen en un checkout limpio.
```

Tras el commit:

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ordenia-ci 1 'test "$(git diff --name-only 16579b2 HEAD | LC_ALL=C sort | paste -sd,)" = ".github/workflows/ci.yml,tests/ci-workflow.test.mjs"'
```

→ 0 (solo esos dos archivos cambian respecto del head aprobado del PR).

## Verificación final

El constructor, con `verificar.sh ordenia-ci final`, uno a la vez:

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ordenia-ci final 'node --test tests/ci-workflow.test.mjs'` → 0.
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ordenia-ci final 'red-team-fuzzer .'` → 0.
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ordenia-ci final 'universal-pattern-detector --with-semgrep .'` → 0.

El arquitecto (no el constructor), tras `git push` de la rama `bugfix/claude-next-16-4-6`:

4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ordenia-ci final 'gh pr checks 4 --watch --fail-fast -R buguenocesar92/ordenia-docker-coolify-supabase'` → 0,
   comprobando además que el check `ci` aparece en verde (bucket pass) y que el `headRefOid` del PR es el HEAD local.
   Esta es la evidencia de `npm ci`, `npm run check`, `npm run build` y `npm test`: no se corren en el Xeon.

## Fuera de alcance

CD y despliegue (Coolify, rama `coolify`), Dockerfile y docker-compose, imágenes de contenedor, lint (no hay script y
no se crea), cualquier cambio en `package.json`, `package-lock.json` u otras dependencias, `next-env.d.ts`,
`tsconfig.json`, código de `app/`, `lib/`, `db/`, `integrations/`, los tests existentes, protección de ramas, Dependabot
y `.env*`.

PLAN_LISTO
