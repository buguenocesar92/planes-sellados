# Plan: diferencias de `drizzle-kit generate` entre local y CI y el error `orders.created_at`

## Diagnóstico

El error no puede venir del código versionado en `main`. En el repo no existe ninguna tabla `orders` ni ninguna columna `created_at`.

1. **El schema solo tiene `pos_stores`.** `db/schema.ts:3-7` define una tabla con las columnas `id`, `version` y `payload`. La migración `drizzle/0000_little_ogun.sql:1-5` y el snapshot `drizzle/meta/0000_snapshot.json:6-38` coinciden exactamente con eso. El journal `drizzle/meta/_journal.json:4-12` tiene una sola entrada (`0000_little_ogun`).
2. **El único código que consulta la base usa solo `stores`.** Está en `app/api/pos/route.ts:36-51` y `:117-121`. Las "orders" del repo son `sale.order` de Odoo, que se piden por JSON-RPC y no por Postgres (`lib/odoo/sales.ts:43-74`).
3. **`drizzle-kit generate` funciona sin conexión.** Compara `db/schema.ts` con `drizzle/meta/*_snapshot.json` y nunca consulta la base. Un error de Postgres del tipo "column … does not exist" sale de un SQL ejecutado: `drizzle-kit migrate`/`push`, la app o una migración. No sale de `generate`.
4. **CI nunca ejecuta drizzle-kit.** `.github/workflows/ci.yml:21-31` solo hace install, tests, `tsc` y `next build`. Así que "SQL distinto en CI" no se puede observar hoy, porque no hay ningún paso que genere o compare migraciones. Además, `drizzle-kit` está fijado a `0.31.10` (`package.json:47`) y CI instala con `--frozen-lockfile` (`ci.yml:22`). Si bajaste la versión en local sin commitear el lockfile, local y CI usan versiones distintas.
5. **Hay dos configs y una URL de respaldo.**
   - Existen `drizzle.config.ts` y `drizzle.config.cjs`.
   - `package.json:13` (`"db:generate": "drizzle-kit generate"`) no indica `--config`, así que qué archivo se carga depende de cómo drizzle-kit busca su config por defecto.
   - `drizzle.config.ts:8-10` usa `postgres://hefesto:hefesto@localhost:5432/hefesto` si falta `DATABASE_URL`. En local, `migrate`/`push` pueden apuntar a otra base Postgres que ya tenga una tabla `orders`.
6. **"Borrar migraciones y regenerar" empeora el problema.** Crea un `0000_<nombre_aleatorio>.sql` y un snapshot nuevos, con otro hash y otro nombre. Esto rompe el registro `__drizzle_migrations` de cualquier base que ya aplicó `0000_little_ogun` (la aplica `docker/entrypoint.sh:10-12` en producción).
7. **Lo más probable** es que el error venga de cambios locales sin commitear (algo de "billing" con `orders` en `db/schema.ts` o en `drizzle/`), o de una base local distinta a la de CI. No viene de drizzle-kit.

Por eso el plan no "arregla" `orders`, que no existe en el repo. Hace tres cosas:
- detener el trabajo si el árbol local no está limpio (Tarea 0);
- dejar una sola config sin ambigüedad (Tarea 2);
- añadir un test que compruebe en local y en CI que `generate` no produce cambios y que schema, snapshot y journal coinciden (Tarea 1).

**Datos que faltan del usuario (MiniMax no debe inventarlos):** el comando exacto que da el error (¿`generate`, `migrate`, `push` o la app?), la salida de `git status` y de dónde sale el SQL "de CI", ya que CI no genera SQL.

## Tarea 0: Comprobación previa (solo lectura, obligatoria)

Archivos: ninguno.

Ejecuta:
```bash
cd /home/cesar/Dev/hefesto-pos
git status --porcelain -- db/ drizzle/ drizzle.config.ts drizzle.config.cjs package.json pnpm-lock.yaml
git ls-files drizzle/
```
Salida esperada:
- el primer comando no imprime nada;
- el segundo imprime exactamente:
```
drizzle/0000_little_ogun.sql
drizzle/meta/0000_snapshot.json
drizzle/meta/_journal.json
```
Si el primer comando imprime algo, **DETENTE** y reporta la salida literal al usuario. No ejecutes `git checkout`, `git stash` ni borres nada. Esos cambios locales son la causa probable y el usuario decide qué hacer con ellos.

Criterio de aceptación: las dos salidas son las esperadas.

## Tarea 1: Test de drift de Drizzle (TDD)

Crear: `tests/drizzle-drift.test.mjs`. CI lo ejecutará solo, porque el glob `tests/*.test.mjs` de `ci.yml:25` ya lo incluye.

Contrato:
- (a) cada entrada del journal tiene su `.sql` y su snapshot, y no hay `.sql` de más;
- (b) las tablas y columnas de `db/schema.ts` son exactamente las del último snapshot;
- (c) `drizzle-kit generate`, ejecutado sobre una **copia temporal** de `drizzle/`, termina con código 0 y no crea ni modifica archivos.

No toca `drizzle/` del repo, no necesita `DATABASE_URL` y no necesita red.

Contenido COMPLETO:
```js
import test from 'node:test'
import assert from 'node:assert/strict'
import { spawnSync } from 'node:child_process'
import { mkdtempSync, cpSync, readdirSync, readFileSync, writeFileSync, rmSync, existsSync, statSync } from 'node:fs'
import { tmpdir } from 'node:os'
import { join, resolve, dirname, relative } from 'node:path'
import { fileURLToPath } from 'node:url'
import { getTableConfig, PgTable } from 'drizzle-orm/pg-core'
import * as schema from '../db/schema.ts'

const ROOT = resolve(dirname(fileURLToPath(import.meta.url)), '..')
const DRIZZLE = join(ROOT, 'drizzle')
const BIN = join(ROOT, 'node_modules', '.bin', 'drizzle-kit')

function listFiles(dir) {
  return readdirSync(dir, { recursive: true })
    .map((p) => String(p))
    .filter((p) => statSync(join(dir, p)).isFile())
    .map((p) => relative(dir, join(dir, p)).split('\\').join('/'))
    .sort()
}

function readJournal(dir) {
  return JSON.parse(readFileSync(join(dir, 'meta', '_journal.json'), 'utf8'))
}

test('journal, .sql y snapshots son consistentes', () => {
  const journal = readJournal(DRIZZLE)
  assert.equal(journal.dialect, 'postgresql')
  assert.ok(journal.entries.length > 0, 'journal sin entradas')
  const tags = journal.entries.map((e) => e.tag)
  journal.entries.forEach((e, i) => {
    assert.equal(e.idx, i, `idx fuera de orden en ${e.tag}`)
    assert.ok(existsSync(join(DRIZZLE, `${e.tag}.sql`)), `falta drizzle/${e.tag}.sql`)
    const snap = join(DRIZZLE, 'meta', `${String(i).padStart(4, '0')}_snapshot.json`)
    assert.ok(existsSync(snap), `falta ${relative(ROOT, snap)}`)
  })
  const sqlFiles = readdirSync(DRIZZLE).filter((f) => f.endsWith('.sql')).map((f) => f.slice(0, -4)).sort()
  assert.deepEqual(sqlFiles, [...tags].sort(), '.sql huérfano o faltante respecto del journal')
})

test('tablas y columnas de db/schema.ts == último snapshot', () => {
  const journal = readJournal(DRIZZLE)
  const last = journal.entries.length - 1
  const snap = JSON.parse(
    readFileSync(join(DRIZZLE, 'meta', `${String(last).padStart(4, '0')}_snapshot.json`), 'utf8'),
  )
  const fromSchema = {}
  for (const value of Object.values(schema)) {
    if (!(value instanceof PgTable)) continue
    const cfg = getTableConfig(value)
    fromSchema[`${cfg.schema ?? 'public'}.${cfg.name}`] = cfg.columns.map((c) => c.name).sort()
  }
  const fromSnapshot = {}
  for (const [key, t] of Object.entries(snap.tables)) {
    fromSnapshot[key] = Object.keys(t.columns).sort()
  }
  assert.deepEqual(fromSchema, fromSnapshot, 'db/schema.ts difiere del snapshot: falta commitear una migración')
})

test('drizzle-kit generate no produce cambios (sin drift local/CI)', () => {
  assert.ok(existsSync(BIN), `no existe ${BIN}; corre pnpm install --frozen-lockfile`)
  const tmp = mkdtempSync(join(tmpdir(), 'hefesto-drift-'))
  try {
    const out = join(tmp, 'drizzle')
    cpSync(DRIZZLE, out, { recursive: true })
    const cfg = join(tmp, 'drizzle.drift.config.cjs')
    writeFileSync(
      cfg,
      `module.exports = ${JSON.stringify({ schema: join(ROOT, 'db', 'schema.ts'), out, dialect: 'postgresql' })};\n`,
    )
    const env = { ...process.env }
    delete env.DATABASE_URL
    const r = spawnSync(BIN, ['generate', '--config', cfg], {
      cwd: ROOT,
      env,
      encoding: 'utf8',
      stdio: ['ignore', 'pipe', 'pipe'],
      timeout: 120000,
    })
    const log = `status=${r.status}\nstdout:\n${r.stdout}\nstderr:\n${r.stderr}`
    assert.equal(r.error, undefined, log)
    assert.equal(r.status, 0, log)
    assert.deepEqual(listFiles(out), listFiles(DRIZZLE), `generate creó/borró archivos:\n${log}`)
    for (const f of listFiles(DRIZZLE)) {
      assert.equal(
        readFileSync(join(out, f), 'utf8'),
        readFileSync(join(DRIZZLE, f), 'utf8'),
        `generate modificó ${f}:\n${log}`,
      )
    }
  } finally {
    rmSync(tmp, { recursive: true, force: true })
  }
})
```

Verificación en verde:
```bash
node --experimental-strip-types tests/drizzle-drift.test.mjs
```
Salida esperada: el resumen de `node:test` muestra `# tests 3`, `# pass 3` y `# fail 0`, con código de salida 0.

Verificación en rojo, para probar que el test detecta drift. Hazla en este orden exacto:
```bash
cp db/schema.ts /tmp/schema.backup.ts
sed -i "s/payload: text('payload').notNull(),/payload: text('payload').notNull(),\n  driftProbe: text('drift_probe'),/" db/schema.ts
node --experimental-strip-types tests/drizzle-drift.test.mjs; echo "exit=$?"
cp /tmp/schema.backup.ts db/schema.ts
git status --porcelain -- db/ drizzle/
```
Salida esperada: `# fail 2` (fallan los tests 2 y 3) y `exit=1`. Al final, `git status` no imprime nada.

Si el test 3 falla en verde porque el `stderr` habla de cargar la config, **no cambies la lógica del test**. Reporta el `log` literal.

Criterios de aceptación:
- los 3 tests pasan sobre `main` limpio;
- la prueba en rojo da `fail 2`;
- `drizzle/` y `db/schema.ts` quedan sin cambios (`git status --porcelain` vacío para esas rutas).

## Tarea 2: Quitar la ambigüedad de config en `db:generate`

Modificar: `package.json:13`, solo dentro de `"scripts"`.
- Cambiar `"db:generate": "drizzle-kit generate"` por `"db:generate": "drizzle-kit generate --config drizzle.config.ts"`.
- Añadir justo debajo: `"db:check": "node --experimental-strip-types tests/drizzle-drift.test.mjs"`.

No toques otras claves, versiones ni el lockfile.

Verificación:
```bash
pnpm run db:check
pnpm run db:generate
git status --porcelain -- drizzle/
```
Salida esperada:
- `db:check` termina con `# pass 3` y `# fail 0`;
- `db:generate` termina con código 0 y un mensaje de "no schema changes"; el texto exacto depende de la versión, pero no debe crear archivos;
- `git status --porcelain -- drizzle/` no imprime nada.

Criterios de aceptación:
- `git diff package.json` muestra solo esas dos líneas;
- `node node_modules/typescript/bin/tsc --noEmit` sigue sin errores.

## Tarea 3: Documentar el síntoma en Troubleshooting

Modificar: `DEPLOY-CHECKLIST.md`, tabla de la sección 7 (líneas 204-212). Añade al final de la tabla, después de la fila "Imagen no aparece en ghcr" (línea 212), exactamente esta fila:

```
| `column orders.created_at does not exist` / `drizzle-kit generate` distinto local vs CI | `git status --porcelain -- db/ drizzle/` · `pnpm run db:check` · `node -e "const u=new URL(process.env.DATABASE_URL);console.log(u.host+u.pathname)"` | `main` no define `orders`: hay schema/migraciones locales sin commitear, o `DATABASE_URL` apunta a otra DB (fallback `localhost:5432/hefesto` en `drizzle.config.ts`). Nunca borrar `drizzle/` y regenerar: rompe `__drizzle_migrations` en DBs ya migradas |
```

El comando `node -e` imprime solo el host y el nombre de la base, sin la contraseña. No añadas ningún comando que imprima `DATABASE_URL` completo.

Verificación:
```bash
grep -c "orders.created_at" DEPLOY-CHECKLIST.md
```
Salida esperada: `1`.

Criterio de aceptación: la tabla sigue renderizando con 3 columnas (la fila tiene exactamente 4 caracteres `|` sin escapar).

## Verificación final

```bash
for f in tests/*.test.mjs tests/odoo/*.test.mjs; do node --experimental-strip-types "$f" || echo "FALLO $f"; done
node node_modules/typescript/bin/tsc --noEmit
git status --porcelain
```
Salida esperada:
- ningún `FALLO`;
- `tsc` sin salida;
- `git status` muestra solo `M DEPLOY-CHECKLIST.md`, `M package.json` y `?? tests/drizzle-drift.test.mjs`.

## Fuera de alcance

- **No** crear una tabla `orders` ni la columna `created_at`, ni tocar `db/schema.ts`, salvo la prueba en rojo, que se revierte.
- **No** borrar, renombrar ni regenerar `drizzle/0000_little_ogun.sql`, `drizzle/meta/*`, ni editar `_journal.json`.
- **No** cambiar la versión de `drizzle-kit` ni de `drizzle-orm`, ni `pnpm-lock.yaml`.
- **No** modificar `.github/workflows/*.yml`: el glob existente ya ejecuta el nuevo test.
- **No** tocar `drizzle.config.ts`, `drizzle.config.cjs`, `docker/entrypoint.sh`, `docker/Dockerfile` ni `docker/docker-compose.yml`.
- **No** ejecutar `drizzle-kit migrate`/`push` contra ninguna base, ni leer `.env*`, `/run/secrets/*` o `/etc/hefesto-pos/*`, ni imprimir `DATABASE_URL` completo.
- **No** hacer `git checkout`/`stash`/`reset` sobre cambios locales del usuario. Si la Tarea 0 los encuentra, detente y repórtalos.

PLAN_LISTO
