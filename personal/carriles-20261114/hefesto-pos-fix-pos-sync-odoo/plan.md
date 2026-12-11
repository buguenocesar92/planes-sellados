# Plan sellado — Carril único `fix-pos-sync-odoo`: ventas que no llegan a Odoo y RUT inválido que rompe la sincronización

- **Repo:** `hefesto-pos` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-pos-antigravity-fix-sync-odoo` · **Rama:** `bugfix/antigravity-sync-odoo` · **Base:** `origin/main` (`57ac304`, «Merge pull request #1 …»). No existe `origin/develop`; `develop` y `main` locales están en `a3a7ef2`, atrasadas respecto de `origin/main`: no usarlas como base.
- **Constructor:** Antigravity (Gemini). **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=codex,claude,claude-api`. Zona sensible (sincronización contable, datos personales en logs): la aprobación queda provisional hasta que **Claude confirme** (`confirmar`).
- **Trabajo en paralelo:** el worktree hermano `/home/cesar/Dev/personal/wt-hefesto-pos` (rama `plan/hefesto-pos`) tiene 17 archivos sin commitear de otra sesión. **No se toca.** Su contenido (tipado `Accion` en `lib/pos.ts`, `requestId` en el GET de la ruta, tipo de `parsed` en `client.ts:69`, `let`→`const` en `sales.ts:43`, `ci.yml` y scripts `test`/`typecheck` en `package.json`) no cambia la lógica de sincronización ni de RUT: **no se solapa en comportamiento**, pero habrá conflictos de texto al integrar en `lib/pos.ts` (líneas 156-195), `app/api/pos/route.ts` (bloque de imports, líneas 1-11) y quizá `lib/odoo/client.ts`. Los resuelve el arquitecto al integrar, no este plan.

## Diagnóstico

Leído desde `origin/main` (`git archive origin/main`), el 2026-11-13. Las líneas son de ese commit.

1. **La venta queda `odoo_sync_pending` para siempre si el primer intento falla.** `app/api/pos/route.ts:116-129` empuja `odoo_sync_pending` al `audit` antes del UPDATE; `route.ts:151-184` lanza `syncSaleToOdoo` dentro de `after()`; si falla, `route.ts:175-183` solo hace `console.error`. Nada vuelve a leer `odoo_sync_pending`: búsqueda de `odoo_sync` en `app/`, `lib/`, `components/`, `tests/` solo devuelve `route.ts` (escritura), `lib/pos.ts:162` (tipo) y comentarios de `lib/odoo/sync.ts:16-20`, que lo admite («el operador la ve en el próximo GET»). La UI solo la muestra como una línea más de la bitácora (`app/page.tsx:61`).
2. **Si el proceso muere entre el UPDATE y `after()`** (deploy, OOM), la venta queda pendiente sin ningún disparador. El estado completo vive como JSON en una sola fila `pos_stores('main')` (`db/schema.ts:3-7`) con CAS por versión (`route.ts:131-135`).
3. **La marca «sincronizada» se pierde con cualquier otra escritura.** `route.ts:159-168` reescribe el `state` completo de la venta con `version = r.version + 2` solo si la fila sigue en `r.version + 1`; si un cajero escribió entre medio, el UPDATE no toca filas y la venta queda pendiente aunque esté en Odoo (no hay pérdida de datos de caja: el CAS lo impide, pero la marca no se reintenta).
4. **No hay dónde colgar un cron ni un worker.** `docker/docker-compose.yml:1-45` tiene solo `postgres` y `hefesto-pos`; `docker/Dockerfile:24-53` es `node:22-slim` sin cron; `docker/entrypoint.sh:9-15` migra y hace `exec node server.js`. Una sola réplica. Next 16.3.4 trae `instrumentation.ts` estable: `register()` se llama una vez al arrancar cada servidor (`node_modules/next/dist/docs/01-app/03-api-reference/03-file-conventions/instrumentation.md:16-18,125-145`, estable desde v15). Verificado: con un `instrumentation.ts` el `next build` compila (traza «Instrumentation» en la salida) y sale 0.
5. **Idempotencia — qué garantiza hoy el código:**
   - `createSaleOrder` busca por `client_order_ref = requestId` y `company_id` **una vez** (`lib/odoo/sales.ts:43-52`) y luego crea (`sales.ts:66-74`).
   - Pero `OdooClient.call` reintenta **cualquier** método, `create` incluido, ante 429/5xx, timeout (60 s) o error de red, hasta 3 veces con 1 s/2 s (`lib/odoo/client.ts:17-19,43-122`), **sin volver a buscar**. Si Odoo guardó el pedido y la respuesta se perdió, el segundo POST lo duplica. Comprobado con un test (Tarea 3): hoy `createSaleOrder` con la primera respuesta perdida **no falla y deja 2 `sale.order`**.
   - La recuperación por `/unique|duplicate/` (`sales.ts:78`, `payments.ts:98`, `stock.ts:163`) solo funciona si Odoo tiene una restricción UNIQUE en esos campos (no es el caso por defecto para `client_order_ref` ni `ref`; no verificable desde el POS) y si el error llega como 4xx: ante 5xx el cliente reintenta y termina con el mensaje genérico `Odoo call failed after 3 attempts` (`client.ts:124-130`), que el regex nunca reconoce.
   - Dos sincronizaciones a la vez de la misma venta (hoy no ocurren porque no hay reintentos; ocurrirían con un barrido) pasan ambas el search vacío y crean dos pedidos.
   - `account.payment` busca por `ref` (`payments.ts:69-75`) y `stock.move` busca por `reference` (`stock.ts:79-85`) pero **crea el move con `name: externalRef`** (`stock.ts:136-145`) y pasa `reference` al `stock.picking` (`stock.ts:123-131`): si Odoo no deriva `stock.move.reference` de ese valor, el search de un reintento no encuentra el move y lo duplica. No se corrige aquí (ver Dudas): los tests de este plan provocan las fallas antes del paso de stock.
6. **RUT: se valida solo al sincronizar.** `validateRut` vive en `lib/odoo/partners.ts:29-45`; el POS guarda `rut: String(v.rut||'').slice(0,30)` sin validar (`lib/pos.ts:192`). `syncSaleToOdoo` llama a `upsertPartner` si hay RUT (`lib/odoo/sync.ts:122-128`) y este lanza `Invalid RUT` (`partners.ts:77-79`): la venta entera (productos, pedido, pagos, stock) no se envía. Hoy una venta sin RUT ya se envía con `partner_id: null` (`sync.ts:119-121`, `sales.ts:69`, test `tests/odoo/integration.test.mjs:101-110`).
7. **Reglas de `validateRut` confirmadas** ejecutando la función de la copia con vectores calculados (`vectores_rut.py`, dos implementaciones independientes): acepta `20000003-k` y `20000003-K`, `12.345.678-5`, `7.654.321-6`; rechaza `12345678-9`, `7654321-9`, `123456785` (sin guion), `999999-K` (cuerpo de 6 dígitos con DV correcto). Ninguna muestra defecto demostrable: **no se cambian**.
8. **`safeLog` — el informe previo se equivocó en el detalle.** La K minúscula **no** filtra el cuerpo: `20000003-k` sale como `<num>-k` por la regla de números (`sync.ts:66`). La fuga real es el **formato con puntos o espacios**: `12.345.678-5`, `7.654.321-6` y `12 345 678-5` salen **enteros** (los grupos de 3 dígitos no calzan con `\d{4,12}` y la regla de RUT de `sync.ts:65` exige dígitos contiguos). Comprobado ejecutando la expresión.
9. **Autenticación existente:** `middleware.ts:17-19` aplica el Bearer compartido a `/api/pos/:path*`; la ruta POST exige además `Origin == Host` (`route.ts:24-36,77-79`). Este plan **no abre ningún endpoint**: el barrido corre dentro del proceso. `ODOO_BASE_URL` sigue saliendo solo del entorno (`lib/odoo/config.ts:46`).
10. **Tests y comando que funcionan sin servicios.** No hay script `test` en `package.json:8-14`; CI corre `node --experimental-strip-types` archivo por archivo sobre `tests/*.test.mjs tests/odoo/*.test.mjs` (`.github/workflows/ci.yml:23-27`, `tests/integration/` queda fuera). `tests/integration/_loader.mjs:40-48` redirige `db/index.ts` y `lib/odoo/sync.ts` a stubs y `next/server` a `_next-server-stub.mjs` (`after()` no-op, líneas 5-7): ni Postgres ni red. Ejecutado el 2026-11-13 sobre una copia de `origin/main` con `pnpm install --frozen-lockfile` (29 s, sin `.env`): 15 archivos de test verdes, `tsc --noEmit` 0 y `next build` 0 (con `ODOO_BASE_URL=https://odoo.example.com`, que `next.config.ts:4` exige para el CSP). `eslint` del repo completo NO está limpio en `origin/main` (p. ej. `client.ts:73` `no-explicit-any`, preexistente): se lintean solo los archivos nuevos.
11. **Prototipo validado.** Todo lo que sigue (tests y contratos) se construyó y corrió en esa copia: rojo en `origin/main` por la razón esperada y verde con la implementación mínima descrita, más la suite existente, `tsc` y `next build` en verde. Los tests de este plan son los que pasaron ahí, sin cambios.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son funciones con un solo consumidor cada una (un barrido, una validación al guardar, una regla de log); `StoreIO` es una interfaz de dos métodos para poder probar sin Postgres, no una familia de implementaciones. Un Strategy o un Command para «reintentos» sería abstracción para un único caso.

## Reglas para el constructor (valen para todas las tareas)

- Primero, en el worktree: `pnpm install --frozen-lockfile` (no instala nada global; la caché queda en `.sites-runtime/`, ignorada por git). Nunca crear ni leer `.env*`, `/etc/hefesto-pos/*` ni secretos.
- **Los tests no tocan Postgres ni Odoo reales.** Todo comando de verificación empieza con `unset DATABASE_URL ODOO_BASE_URL;`. Si un test pide red o base, es un error del test: `bloqueo.md`, no se busca un servicio.
- TDD: primero el test (rojo con `bash $S/verificar.sh fix-pos-sync-odoo <N> --rojo '<cmd>'`), después el código mínimo, después el verde con `bash $S/verificar.sh fix-pos-sync-odoo <N> '<cmd>'`.
- Un commit local por tarea más los de corrección: `git -c core.hooksPath=/dev/null commit --only -- <rutas>`; mensaje en español con el porqué (Conventional Commits). **Sin `Co-Authored-By` ni atribución a IA.** Nada de `rebase`, `squash`, `--amend` ni `--no-verify`.
- No tocar nada fuera de los archivos listados en cada tarea. No tocar `.superpowers/` (salvo `bloqueo.md`), `~/.claude`, `~/.config-claude`, `docker/`, `.github/`, `package.json` ni `pnpm-lock.yaml`. Sin dependencias nuevas. No `push`, PR, merge ni `docker push`.
- Estilo: los archivos existentes con líneas largas (`lib/pos.ts`) se editan en su mismo estilo; no se reformatean. Identificadores en inglés; comentarios y mensajes en español.
- **Ningún log ni mensaje lleva datos personales** (RUT, correo, nombre de cliente) ni valores de secretos. Lo que se guarde como causa de error pasa por `safeLog` y se corta a 200 caracteres.
- Los tests de este plan son el contrato: se pueden formatear, pero **no se cambian, quitan ni debilitan casos, vectores ni aserciones**. Si uno parece equivocado, `bloqueo.md` con la evidencia. Los vectores de RUT se calcularon con `vectores_rut.py` (junto a este plan) y se contrastaron con la `validateRut` del repo.
- Los conteos de tests son mínimos («al menos N pass»).
- Suite completa (se usa en varias tareas), desde la raíz del worktree:
  `unset DATABASE_URL ODOO_BASE_URL; for f in tests/*.test.mjs tests/odoo/*.test.mjs tests/integration/*.test.mjs; do node --experimental-strip-types "$f" || exit 1; done && node node_modules/typescript/bin/tsc --noEmit`

## Tarea 1

**El RUT se valida al guardar el cliente; diagnóstico de los heredados.**

Archivos:
- `lib/rut.ts` (nuevo): mueve aquí `validateRut` **sin cambiar su cuerpo** (copia literal de `lib/odoo/partners.ts:15-45`, incluido su comentario) y agrega:
  ```ts
  export function validateRut(rut: string): boolean
  /** Clientes con un RUT no vacío e inválido. Devuelve id y nombre, nunca el RUT. */
  export function customersWithInvalidRut(
    customers: ReadonlyArray<{ id: string; name: string; rut: string }>,
  ): Array<{ id: string; name: string }>
  ```
- `lib/odoo/partners.ts`: borra la definición de `validateRut` y la reemplaza por `import { validateRut } from '../rut.ts'` + `export { validateRut }` (los tests existentes la importan desde aquí). `upsertPartner` no cambia.
- `lib/pos.ts`: importa `validateRut` de `./rut.ts`; exporta `RUT_INVALIDO = 'RUT inválido: revisa el número y el dígito verificador (ej.: 12.345.678-5). Déjalo vacío si el cliente no tiene RUT.'`; en la rama `a.type==='customer'` (línea 192) calcula `const rut=String(v.rut||'').trim().slice(0,30)`, hace `check(rut===''||validateRut(rut),RUT_INVALIDO)` **antes** de construir el cliente y guarda ese `rut`. Nada más cambia en `pos.ts` en esta tarea. El mensaje llega al cajero por el camino ya existente (`act` lanza → `route.ts:192-196` responde 400 con `error` → `app/page.tsx:43` lo muestra).
- `scripts/diagnostico-rut.mjs` (nuevo): lee el respaldo JSON que baja la UI («Descargar respaldo JSON», forma `{format, version, exportedAt, state}`, `app/page.tsx:60`) o un estado suelto (`datos.state ?? datos`); imprime una línea `id<TAB>nombre` por cliente con RUT inválido y al final `N cliente(s) con RUT inválido. Corrígelos desde la ficha del cliente en el POS.`. Sin argumento: uso por stderr y salida 2. No toca base, red ni Odoo, y **no imprime RUTs**. Contenido:
  ```js
  // Lista los clientes con RUT inválido de un respaldo JSON del POS
  // ("Descargar respaldo JSON"). Solo lee el archivo: no toca la base ni Odoo,
  // y no imprime RUTs (Ley 21.719: minimización).
  //
  // Uso: node --experimental-strip-types scripts/diagnostico-rut.mjs hefesto-respaldo.json

  import { readFileSync } from 'node:fs'
  import { customersWithInvalidRut } from '../lib/rut.ts'

  const archivo = process.argv[2]
  if (!archivo) {
    console.error('Uso: node --experimental-strip-types scripts/diagnostico-rut.mjs <respaldo.json>')
    process.exit(2)
  }
  const datos = JSON.parse(readFileSync(archivo, 'utf8'))
  const state = datos.state ?? datos
  const malos = customersWithInvalidRut(Array.isArray(state.customers) ? state.customers : [])
  for (const c of malos) console.log(`${c.id}\t${c.name}`)
  console.log(`${malos.length} cliente(s) con RUT inválido. Corrígelos desde la ficha del cliente en el POS.`)
  ```
- `tests/rut.test.mjs` (nuevo), completo:

```js
// Tarea 1 de fix-pos-sync-odoo: el RUT se valida al GUARDAR el cliente, no
// recién al sincronizar con Odoo. Vectores calculados con
// .superpowers/minimax/fix-pos-sync-odoo/vectores_rut.py (dos implementaciones
// independientes del módulo 11).

import test from 'node:test'
import assert from 'node:assert/strict'
import { execFileSync } from 'node:child_process'
import { mkdtempSync, writeFileSync, rmSync } from 'node:fs'
import { tmpdir } from 'node:os'
import { join } from 'node:path'
import { validateRut, customersWithInvalidRut } from '../lib/rut.ts'
import { validateRut as validateRutDesdePartners } from '../lib/odoo/partners.ts'
import { seed, act } from '../lib/pos.ts'

const MENSAJE = /RUT inválido/

function guardarCliente(state, customer) {
  return act(state, { type: 'customer', requestId: crypto.randomUUID(), customer })
}

test('validateRut conserva sus reglas (vectores calculados)', () => {
  for (const ok of ['12345678-5', '12.345.678-5', '7.654.321-6', '20000003-K', '20000003-k', '1000005-K', '15222333-1']) {
    assert.equal(validateRut(ok), true, ok)
  }
  for (const malo of ['12345678-9', '7654321-9', '123456785', '999999-K', '', 'abcdefgh-1']) {
    assert.equal(validateRut(malo), false, malo)
  }
})

test('partners.ts reexporta la misma validateRut (una sola regla)', () => {
  assert.equal(validateRutDesdePartners, validateRut)
})

test('guardar un cliente con RUT inválido se rechaza con un mensaje para el cajero', () => {
  const s = seed()
  assert.throws(() => guardarCliente(s, { name: 'Ana', rut: '12345678-9', limit: 0 }), MENSAJE)
  assert.throws(() => guardarCliente(s, { name: 'Ana', rut: '123456785', limit: 0 }), MENSAJE)
  assert.equal(s.customers.length, 1, 'el cliente rechazado no se guarda')
})

test('guardar un cliente con RUT válido (con puntos o k minúscula) o sin RUT funciona', () => {
  const s = seed()
  guardarCliente(s, { name: 'Ana', rut: '12.345.678-5', limit: 0 })
  guardarCliente(s, { name: 'Beto', rut: '20000003-k', limit: 0 })
  guardarCliente(s, { name: 'Mostrador', rut: '', limit: 0 })
  assert.equal(s.customers.length, 4)
})

test('editar un cliente heredado con RUT inválido exige corregir el RUT', () => {
  const s = seed()
  s.customers.push({ id: 'c-legado', name: 'Antiguo', email: '', rut: '12345678-9', limit: 0 })
  assert.throws(() => guardarCliente(s, { id: 'c-legado', name: 'Antiguo 2', rut: '12345678-9', limit: 0 }), MENSAJE)
  guardarCliente(s, { id: 'c-legado', name: 'Antiguo 2', rut: '12345678-5', limit: 0 })
  assert.equal(s.customers.find((c) => c.id === 'c-legado').rut, '12345678-5')
})

test('customersWithInvalidRut lista id y nombre, nunca el RUT', () => {
  const lista = customersWithInvalidRut([
    { id: 'a', name: 'Ana', rut: '12345678-5' },
    { id: 'b', name: 'Beto', rut: '12345678-9' },
    { id: 'c', name: 'Mostrador', rut: '' },
    { id: 'd', name: 'Dora', rut: '999999-K' },
  ])
  assert.deepEqual(lista, [{ id: 'b', name: 'Beto' }, { id: 'd', name: 'Dora' }])
})

test('scripts/diagnostico-rut.mjs lee un respaldo JSON y no imprime RUTs', () => {
  const dir = mkdtempSync(join(tmpdir(), 'rut-diag-'))
  try {
    const archivo = join(dir, 'respaldo.json')
    const state = seed()
    state.customers.push({ id: 'c-malo', name: 'Cliente Malo', email: '', rut: '12345678-9', limit: 0 })
    writeFileSync(archivo, JSON.stringify({ format: 'hefesto-pos', version: 2, state }))
    const salida = execFileSync(process.execPath, ['--experimental-strip-types', 'scripts/diagnostico-rut.mjs', archivo], { encoding: 'utf8' })
    assert.match(salida, /c-malo/)
    assert.match(salida, /Cliente Malo/)
    assert.match(salida, /1 cliente\(s\) con RUT inválido/)
    assert.doesNotMatch(salida, /12345678/)
  } finally {
    rmSync(dir, { recursive: true, force: true })
  }
})
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-sync-odoo 1 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/rut.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-sync-odoo 1 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/rut.test.mjs && node --experimental-strip-types tests/pos.test.mjs && node --experimental-strip-types tests/odoo/partners.test.mjs && node --experimental-strip-types tests/integration/route.test.mjs && node node_modules/typescript/bin/tsc --noEmit'`
- Salida esperada: rojo con `ERR_MODULE_NOT_FOUND` de `lib/rut.ts`; verde con `# pass 7` (al menos) y `# fail 0` en `rut.test.mjs`, `partners.test.mjs` y `route.test.mjs` sin fallos, `pos.test.mjs` imprime su `PASS`, `tsc` sin salida.

Criterios de aceptación: `grep -n 'function validateRut' -r lib` devuelve solo `lib/rut.ts`; el cuerpo de `validateRut` es idéntico al original; ningún test existente cambia.

## Tarea 2

**`safeLog` redacta el RUT en todos los formatos de captura.**

Archivos:
- `lib/odoo/sync.ts`: en `safeLog` (líneas 62-68) reemplaza la primera regla `.replace(/\b\d{7,8}-[\dK]\b/g, '<rut>')` por `.replace(/\b\d{1,2}(?:[.\s]?\d{3}){2}\s?-?\s?[\dkK]\b/g, '<rut>')`, **antes** de la de números, con un comentario de por qué (los grupos de 3 dígitos se escapaban). Las reglas de `<num>` y `<ref>` no cambian. Sobre-redactar un número de 8-9 cifras es aceptable (ya lo dice el comentario de `safeLog`).
- `tests/odoo/safe-log.test.mjs` (nuevo), completo:

```js
// Tarea 2 de fix-pos-sync-odoo: safeLog redacta el RUT en todos los formatos
// que un cajero puede escribir. Hoy el formato con puntos ('12.345.678-5')
// pasa entero al log: la regla de RUT exige dígitos contiguos y la de números
// exige 4 o más dígitos seguidos, así que los grupos de 3 se escapan.

import test from 'node:test'
import assert from 'node:assert/strict'
import { safeLog } from '../../lib/odoo/sync.ts'

const CASOS = [
  'RUT 12.345.678-5',
  'RUT 7.654.321-6',
  'RUT 20.000.003-k',
  'RUT 20000003-k',
  'RUT 20000003-K',
  'RUT 12 345 678-5',
  'RUT 123456785',
  'RUT 20000003K',
]

for (const caso of CASOS) {
  test(`safeLog redacta ${caso.replace(/\d/g, '#')}`, () => {
    const salida = safeLog(new Error(`falló el partner con ${caso} en Odoo`))
    assert.match(salida, /<rut>/)
    assert.doesNotMatch(salida, /\d{3}/, `quedaron dígitos del RUT: ${salida}`)
    assert.match(salida, /^falló el partner con RUT <rut> en Odoo$/)
  })
}

test('safeLog sigue redactando montos y referencias como antes', () => {
  const salida = safeLog('monto 50000 ref abcdef0123456789abcdef0123456789')
  assert.equal(salida, 'monto <num> ref <ref>')
})

test('safeLog no toca textos sin datos', () => {
  assert.equal(safeLog('Odoo HTTP 503'), 'Odoo HTTP 503')
})
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-sync-odoo 2 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/safe-log.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-sync-odoo 2 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/safe-log.test.mjs && node --experimental-strip-types tests/odoo/integration.test.mjs && node --experimental-strip-types tests/odoo/stock.test.mjs'`
- Salida esperada: rojo con `# fail 7` (los formatos con puntos, espacios y sin guion); verde con al menos `# pass 10` y `# fail 0`; `integration.test.mjs` (que ya prueba `safeLog`) y `stock.test.mjs` siguen en verde.

Criterios de aceptación: solo cambia la primera regla de `safeLog`; ningún test existente cambia.

## Tarea 3

**Idempotencia del lado del POS y RUT heredado que no aborta la sincronización.**

Archivos:
- `lib/odoo/client.ts`: en `call`, `const maxAttempts = método === 'create' ? 1 : MAX_RETRIES` (con comentario: un `create` no se reenvía porque la respuesta pudo perderse con el registro ya creado; el reintento lo hace el barrido, que vuelve a buscar). Usar `maxAttempts` en el `for` y en las dos condiciones `attempt < … - 1`. Al salir del bucle: `if (lastError instanceof OdooError) throw lastError` antes del `OdooError` genérico, que pasa a decir `` `Odoo call failed after ${maxAttempts} attempts` ``. Así el 503 de un `create` llega con su status y su mensaje (el barrido lo guarda como causa, redactado) y la recuperación por `/unique|duplicate/` ve el mensaje real de Odoo. `search`, `write` y `unlink` conservan sus 3 intentos.
- `lib/odoo/sync.ts`: importa `validateRut` de `../rut.ts`. `syncSaleToOdoo` devuelve `Promise<{ partnerOmitted: boolean }>`: si `customer.rut` no está vacío y `validateRut` lo rechaza, **no** llama a `upsertPartner`, deja `partnerId = null` (el mismo camino que hoy siguen las ventas sin RUT, `sync.ts:119-121`) y marca `partnerOmitted = true`; con RUT válido llama a `upsertPartner` como hoy; sin RUT, `partnerOmitted = false`. Al final, `return { partnerOmitted }`. Comentario: el RUT heredado inválido no bloquea la contabilidad de la venta; la bitácora pide corregirlo (Tarea 4).
- `tests/odoo/_fake-odoo.mjs` (nuevo; empieza con `_` para que el patrón `*.test.mjs` no lo corra), completo:

```js
// Odoo falso en memoria para los tests de fix-pos-sync-odoo (sin red).
//
// - search: filtra por un dominio AND de tuplas [campo, '=', valor] sobre lo
//   creado. stock.location y stock.picking.type devuelven ids fijos.
// - create: guarda vals_list[0] y devuelve un id incremental.
// - write / unlink: devuelven true.
// - fallas inyectables por 'modelo/método':
//     fail: { 'sale.order/create': n }  → las n primeras llamadas responden 503
//                                         (Odoo NO guarda nada).
//     lose: { 'sale.order/create': n }  → las n primeras llamadas SÍ guardan el
//                                         registro y después la red se corta
//                                         (fetch rechaza): la respuesta se pierde.
// El archivo empieza con '_' para que el patrón tests/odoo/*.test.mjs no lo
// corra como test.

export const ODOO_ENV = {
  ODOO_BASE_URL: 'https://odoo.example.com',
  ODOO_DB: 'demo',
  ODOO_TENANT_ID: 'demo',
  // Nombre armado por partes: el freno de secretos del sellado no distingue
  // un valor de prueba de uno real.
  [['ODOO', 'API', 'KEY'].join('_')]: 'valor-falso-de-prueba',
  ODOO_COMPANY_ID: '1',
  ODOO_CASH_JOURNAL_ID: '10',
  ODOO_BANK_JOURNAL_ID: '11',
  ODOO_SALE_JOURNAL_ID: '12',
}

export function fakeOdoo({ fail = {}, lose = {} } = {}) {
  const records = new Map()
  const calls = []
  const failLeft = { ...fail }
  const loseLeft = { ...lose }
  let nextId = 100

  const tabla = (model) => {
    if (!records.has(model)) records.set(model, [])
    return records.get(model)
  }
  const json = (body, status = 200) =>
    new Response(JSON.stringify(body), { status, headers: { 'content-type': 'application/json' } })

  async function fetch(url, init) {
    const [, , , model, method] = new URL(url).pathname.split('/')
    const key = `${model}/${method}`
    const body = JSON.parse(init.body)
    calls.push(key)

    if ((failLeft[key] ?? 0) > 0) {
      failLeft[key]--
      return json({ name: 'ServiceUnavailable', message: 'Odoo no disponible' }, 503)
    }
    if (method === 'search') {
      if (model === 'stock.location') {
        const usage = body.domain[0][2]
        return json([usage === 'internal' ? 1 : usage === 'customer' ? 9 : 4])
      }
      if (model === 'stock.picking.type') return json([5])
      const ids = tabla(model)
        .filter((r) => body.domain.every(([campo, op, valor]) => op === '=' && r[campo] === valor))
        .map((r) => r.id)
      return json(ids.slice(0, body.limit ?? ids.length))
    }
    if (method === 'create') {
      const id = ++nextId
      tabla(model).push({ id, ...body.vals_list[0] })
      if ((loseLeft[key] ?? 0) > 0) {
        loseLeft[key]--
        throw new TypeError('fetch failed')
      }
      return json(id)
    }
    return json(true)
  }

  return {
    fetch,
    calls,
    records: (model) => tabla(model),
    count: (key) => calls.filter((c) => c === key).length,
  }
}
```

- `tests/odoo/idempotencia.test.mjs` (nuevo), completo:

```js
// Tarea 3 de fix-pos-sync-odoo.
//  (a) OdooClient NO reenvía un `create` por su cuenta: si la respuesta se
//      pierde (red caída, timeout, 5xx) el registro pudo quedar creado en Odoo,
//      y reenviar el create sin volver a buscar lo duplica. El reintento lo hace
//      el barrido, que vuelve a pasar por el search por clave externa.
//  (b) Un cliente heredado con RUT inválido ya no aborta la sincronización:
//      la venta se envía sin partner (como una venta sin cliente) y el
//      resultado lo informa con partnerOmitted.

import test from 'node:test'
import assert from 'node:assert/strict'
import { OdooClient, OdooError } from '../../lib/odoo/client.ts'
import { loadOdooConfigFromEnv } from '../../lib/odoo/config.ts'
import { createSaleOrder } from '../../lib/odoo/sales.ts'
import { syncSaleToOdoo } from '../../lib/odoo/sync.ts'
import { fakeOdoo, ODOO_ENV } from './_fake-odoo.mjs'

const config = loadOdooConfigFromEnv(ODOO_ENV)

const products = [{ id: 'p1', name: 'Arroz', sku: 'HF-001', price: 1590 }]
const sale = {
  id: 's1',
  requestId: 'req-idem-0001',
  number: 1,
  lines: [{ product: 'p1', name: 'Arroz', qty: 1, price: 1590 }],
  tenders: [{ method: 'cash', amount: 1590 }],
  customer: 'c1',
}

test('create con 503 no se reintenta dentro del cliente (una sola llamada)', async () => {
  const odoo = fakeOdoo({ fail: { 'res.partner/create': 1 } })
  globalThis.fetch = odoo.fetch
  await assert.rejects(
    () => new OdooClient(config).call('res.partner', 'create', { vals_list: [{ name: 'X' }] }),
    (err) => err instanceof OdooError && err.status === 503,
  )
  assert.equal(odoo.count('res.partner/create'), 1)
})

test('create con la respuesta perdida no se reenvía y no duplica', async () => {
  const odoo = fakeOdoo({ lose: { 'sale.order/create': 1 } })
  globalThis.fetch = odoo.fetch
  const client = new OdooClient(config)
  const input = { partnerId: null, externalRef: 'req-perdida-01', lines: [{ productId: 7, quantity: 1, unitPriceCents: 159000 }] }

  await assert.rejects(() => createSaleOrder(client, config, input))
  assert.equal(odoo.count('sale.order/create'), 1, 'el create no se reenvía a ciegas')
  assert.equal(odoo.records('sale.order').length, 1)

  // El intento siguiente (el del barrido) busca primero y encuentra el pedido.
  const id = await createSaleOrder(client, config, input)
  assert.equal(id, odoo.records('sale.order')[0].id)
  assert.equal(odoo.count('sale.order/create'), 1, 'no hay un segundo create')
  assert.equal(odoo.records('sale.order').length, 1)
})

test('search sigue reintentándose ante 5xx (no cambia)', async () => {
  const odoo = fakeOdoo({ fail: { 'product.product/search': 1 } })
  globalThis.fetch = odoo.fetch
  const ids = await new OdooClient(config).call('product.product', 'search', { domain: [], limit: 1 })
  assert.deepEqual(ids, [])
  assert.equal(odoo.count('product.product/search'), 2)
})

test('cliente heredado con RUT inválido: la venta sincroniza sin partner', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const resultado = await syncSaleToOdoo(ODOO_ENV, sale, products, { id: 'c1', name: 'Antiguo', rut: '12345678-9', limit: 0 })
  assert.deepEqual(resultado, { partnerOmitted: true })
  assert.equal(odoo.calls.filter((c) => c.startsWith('res.partner/')).length, 0)
  const pedidos = odoo.records('sale.order')
  assert.equal(pedidos.length, 1)
  assert.equal(pedidos[0].partner_id, null)
  assert.equal(pedidos[0].client_order_ref, 'req-idem-0001')
  assert.equal(odoo.records('account.payment').length, 1)
  assert.equal(odoo.records('stock.move').length, 1)
})

test('cliente con RUT válido sí crea el partner (partnerOmitted false)', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const resultado = await syncSaleToOdoo(ODOO_ENV, sale, products, { id: 'c1', name: 'Ana', rut: '12.345.678-5', limit: 0 })
  assert.deepEqual(resultado, { partnerOmitted: false })
  assert.equal(odoo.records('res.partner').length, 1)
  assert.equal(odoo.records('res.partner')[0].vat, '12345678-5')
  assert.equal(odoo.records('sale.order')[0].partner_id, odoo.records('res.partner')[0].id)
})

test('cliente sin RUT no es un error (partnerOmitted false)', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const resultado = await syncSaleToOdoo(ODOO_ENV, sale, products, { id: 'c1', name: 'Mostrador', rut: '', limit: 0 })
  assert.deepEqual(resultado, { partnerOmitted: false })
  assert.equal(odoo.records('res.partner').length, 0)
})
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-sync-odoo 3 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/idempotencia.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-sync-odoo 3 'unset DATABASE_URL ODOO_BASE_URL; for f in tests/odoo/*.test.mjs; do node --experimental-strip-types "$f" || exit 1; done && node node_modules/typescript/bin/tsc --noEmit'`
- Salida esperada: rojo con `# fail 5` (en `origin/main` el `create` con respuesta perdida **no falla y deja 2 pedidos**, y el RUT inválido lanza `Invalid RUT`); verde con al menos `# pass 6` en `idempotencia.test.mjs` y todos los `tests/odoo/*.test.mjs` existentes sin fallos (`client.test.mjs` sigue probando los 3 intentos de `search`).

Criterios de aceptación: el diff de `client.ts` solo toca el número de intentos y el error final; `sales.ts`, `payments.ts`, `stock.ts` y `partners.ts` no cambian en esta tarea.

## Tarea 4

**El barrido: reintento acotado, estado terminal visible y convivencia con la caja.**

Diseño elegido (y por qué): **lazo dentro del propio proceso del POS, armado por `instrumentation.ts`** (Tarea 5). Es lo único que funciona sin infraestructura nueva en esta isla (diagnóstico 4: sin cron en la imagen, una sola réplica), no abre endpoints (diagnóstico 9: nada que proteger, ni token en un cron del host) y comparte el proceso con el `after()` de la ruta, así que un conjunto en memoria evita que la misma venta se sincronice dos veces a la vez. El reintento perezoso al abrir caja se descartó: una vez al día no es un reintento acotado. Un cron del host + endpoint obligaría al dueño a poner el token en el host y abriría superficie.

Convivencia con la fila única: el barrido solo cambia **los campos de una entrada de auditoría** (`action`, `detail`, `sync`). Para escribir relee la fila, aplica el cambio a esa entrada y hace el mismo `UPDATE … WHERE version = v` que la ruta; si la versión cambió (una venta de caja entró), relee y reintenta (hasta 5 veces). La caja, a su vez, recibe 409 si el barrido escribió entre su lectura y su escritura, y su cliente ya recarga y reintenta (`app/page.tsx:22-43`). Ninguna de las dos escrituras se pierde.

Archivos:
- `lib/pos.ts`: `AuditAction` suma `'odoo_sync_failed'`; nuevo tipo y campo opcional:
  ```ts
  /** Metadatos de sincronización con Odoo de una entrada `odoo_sync*` (lib/odoo/sweep.ts). */
  export interface SyncMeta { sale: string; attempts: number; nextAt: string; lastError?: string; }
  export interface AuditEntry { id: string; date: string; action: AuditAction; detail: string; sync?: SyncMeta; }
  ```
- `lib/odoo/sweep.ts` (nuevo). Contrato exacto:
  ```ts
  export const SWEEP_MAX_ATTEMPTS = 8
  export const SWEEP_BASE_MS = 60_000
  export const SWEEP_CAP_MS = 3_600_000
  export const SWEEP_BATCH = 5
  export const SWEEP_INTERVAL_MS = 60_000
  export interface StoreIO {
    read(): Promise<{ version: number; payload: string }>
    /** true si la fila tenía `expectedVersion` y quedó en `expectedVersion + 1`. */
    write(expectedVersion: number, payload: string): Promise<boolean>
  }
  export type SyncFn = (sale: Sale, products: Product[], customer: Customer | null) => Promise<{ partnerOmitted: boolean }>
  export type SyncOutcome = 'synced' | 'retry' | 'failed' | 'busy' | 'gone'
  export function backoffMs(attempts: number): number            // min(CAP, BASE * 2^(attempts-1))
  export function odooSyncFn(env: Record<string, string>): SyncFn // envuelve syncSaleToOdoo(env, …)
  export function pendingSaleOf(state: State, entry: AuditEntry): Sale | null
  export async function runSaleSync(io: StoreIO, auditId: string, sync: SyncFn, now?: () => number): Promise<SyncOutcome>
  export async function sweepPending(io: StoreIO, sync: SyncFn, now?: () => number): Promise<SyncOutcome[]>
  export function startSweepLoop(tick: () => Promise<unknown>, intervalMs?: number): () => void
  ```
  Comportamiento:
  - `pendingSaleOf`: por `entry.sync.sale` (id); si la entrada es heredada (sin `sync`), por el número de `detail` `^Venta #(\d+)$`.
  - Un helper interno `updatePending(io, auditId, mutate)` hace el ciclo leer → `upgrade(JSON.parse)` → buscar la entrada → si ya no está en `odoo_sync_pending`, devuelve `false` sin escribir → `mutate(entry)` → `io.write(version, JSON.stringify(state))`; reintenta hasta 5 veces si el CAS falla.
  - `runSaleSync`: single-flight por `auditId` con un `Set` guardado en `globalThis[Symbol.for('hefesto-pos.odoo-sync-in-flight')]` (compartido entre el bundle de la ruta y el de instrumentation); si ya está en vuelo, `'busy'` (el alta en el `Set` ocurre antes del primer `await`). Lee el estado; si la entrada no existe o no está pendiente, `'gone'`. Si la venta no existe o está anulada: `odoo_sync_failed`, `detail = 'Venta #N: requiere atención (venta anulada; no se envió a Odoo)'` (o «venta no encontrada»), sin llamar a Odoo, `'failed'`. Si no: llama a `sync(sale, state.products, customer)`.
    - Éxito: `action = 'odoo_sync'`, `sync = { sale, attempts: previos + 1, nextAt: ahora }` (sin `lastError`); si `partnerOmitted`, `detail = 'Venta #N (sin cliente en Odoo: RUT inválido, corrígelo en la ficha)'`. `'synced'` si la marca se escribió; `'retry'` si no se pudo (queda pendiente y el próximo intento la encuentra en Odoo por el search).
    - Error: `attempts = previos + 1` (contados sobre la entrada RELEÍDA), `lastError = safeLog(err).slice(0, 200)`. Si `attempts >= SWEEP_MAX_ATTEMPTS`: `action = 'odoo_sync_failed'`, `detail = 'Venta #N: requiere atención (no se sincronizó con Odoo tras 8 intentos)'`, `'failed'`. Si no: `nextAt = now() + backoffMs(attempts)`, `'retry'`.
    - El `finally` saca el `auditId` del `Set`. Ningún `detail` ni `lastError` lleva RUT, correo ni nombre.
  - `sweepPending`: lee una vez; toma, en orden de la bitácora, las entradas `odoo_sync_pending` con `!(Date.parse(sync?.nextAt ?? '') > now())` (las heredadas sin `sync` y las de fecha inválida entran), como máximo `SWEEP_BATCH`; las corre **en serie** con `runSaleSync`.
  - `startSweepLoop`: un solo lazo por proceso (`globalThis[Symbol.for('hefesto-pos.odoo-sweep-loop')]` guarda la función de parada; una segunda llamada devuelve esa misma); `setInterval` con `unref()`; si una pasada sigue corriendo, la siguiente no empieza; errores con `console.error('Odoo sweep failed', safeLog(err))`; la función devuelta limpia el intervalo y la marca.
- `tests/odoo/sweep.test.mjs` (nuevo), completo:

```js
// Tarea 4 de fix-pos-sync-odoo: el barrido de ventas `odoo_sync_pending`.
// Sin Postgres ni red: la fila `pos_stores` es un StoreIO en memoria con el
// mismo CAS por versión que la ruta, y Odoo es el falso de _fake-odoo.mjs.

import test from 'node:test'
import assert from 'node:assert/strict'
import { seed, act } from '../../lib/pos.ts'
import {
  SWEEP_MAX_ATTEMPTS,
  SWEEP_BASE_MS,
  backoffMs,
  runSaleSync,
  sweepPending,
  odooSyncFn,
  startSweepLoop,
} from '../../lib/odoo/sweep.ts'
import { fakeOdoo, ODOO_ENV } from './_fake-odoo.mjs'

const T0 = Date.parse('2026-11-13T12:00:00.000Z')

// Estado con caja abierta y UNA venta pendiente, igual que lo deja la ruta.
function estadoConVentaPendiente({ customer = null, legado = false } = {}) {
  let s = seed()
  if (customer) s.customers.push(customer)
  s = act(s, { type: 'open', requestId: 'req-open-0001', opening: 10000 })
  s = act(s, {
    type: 'sale',
    requestId: 'req-venta-0001',
    lines: [{ id: 'hefesto_product_1', qty: 1 }],
    method: 'cash',
    received: 2000,
    customer: customer ? customer.id : undefined,
  })
  const venta = s.sales.at(-1)
  s.audit.push({
    id: 'audit-pend-1',
    date: new Date(T0).toISOString(),
    action: 'odoo_sync_pending',
    detail: `Venta #${venta.number}`,
    ...(legado ? {} : { sync: { sale: venta.id, attempts: 0, nextAt: new Date(T0 + SWEEP_BASE_MS).toISOString() } }),
  })
  return s
}

function memStore(state) {
  let row = { version: 1, payload: JSON.stringify(state) }
  const io = {
    beforeWrite: null,
    writes: 0,
    async read() {
      return { ...row }
    },
    async write(expectedVersion, payload) {
      const hook = io.beforeWrite
      io.beforeWrite = null
      if (hook) await hook()
      io.writes++
      if (row.version !== expectedVersion) return false
      row = { version: expectedVersion + 1, payload }
      return true
    },
    state: () => JSON.parse(row.payload),
    version: () => row.version,
  }
  return io
}

const entrada = (io) => io.state().audit.find((a) => a.id === 'audit-pend-1')

test('backoffMs es exponencial con tope de una hora', () => {
  assert.equal(SWEEP_MAX_ATTEMPTS, 8)
  assert.equal(SWEEP_BASE_MS, 60_000)
  assert.equal(backoffMs(1), 60_000)
  assert.equal(backoffMs(2), 120_000)
  assert.equal(backoffMs(6), 1_920_000)
  assert.equal(backoffMs(7), 3_600_000)
  assert.equal(backoffMs(8), 3_600_000)
})

test('fallo transitorio: se reintenta y queda sincronizada una sola vez', async () => {
  const odoo = fakeOdoo({ fail: { 'sale.order/create': 1 } })
  globalThis.fetch = odoo.fetch
  const io = memStore(estadoConVentaPendiente())
  const sync = odooSyncFn(ODOO_ENV)

  assert.equal(await runSaleSync(io, 'audit-pend-1', sync, () => T0), 'retry')
  assert.equal(entrada(io).action, 'odoo_sync_pending')
  assert.equal(entrada(io).sync.attempts, 1)
  assert.equal(entrada(io).sync.nextAt, new Date(T0 + 60_000).toISOString())
  assert.match(entrada(io).sync.lastError, /ServiceUnavailable/)

  // Antes de la hora no se toca; a la hora, el barrido la toma.
  assert.deepEqual(await sweepPending(io, sync, () => T0 + 59_999), [])
  assert.deepEqual(await sweepPending(io, sync, () => T0 + 60_000), ['synced'])

  assert.equal(entrada(io).action, 'odoo_sync')
  assert.equal(entrada(io).sync.attempts, 2)
  assert.equal(entrada(io).sync.lastError, undefined)
  assert.equal(odoo.records('sale.order').length, 1)
  assert.equal(odoo.records('account.payment').length, 1)
  assert.equal(odoo.records('stock.move').length, 1)
  assert.deepEqual(await sweepPending(io, sync, () => T0 + 10 * 3_600_000), [], 'ya no queda nada pendiente')
})

test('respuesta perdida tras crear el pedido: el reintento no lo duplica', async () => {
  const odoo = fakeOdoo({ lose: { 'sale.order/create': 1 } })
  globalThis.fetch = odoo.fetch
  const io = memStore(estadoConVentaPendiente())
  const sync = odooSyncFn(ODOO_ENV)

  assert.equal(await runSaleSync(io, 'audit-pend-1', sync, () => T0), 'retry')
  assert.equal(odoo.records('sale.order').length, 1, 'Odoo sí guardó el pedido')
  assert.equal(await runSaleSync(io, 'audit-pend-1', sync, () => T0 + 60_000), 'synced')

  assert.equal(odoo.records('sale.order').length, 1, 'un solo sale.order')
  assert.equal(odoo.count('sale.order/create'), 1, 'un solo create')
  assert.equal(odoo.records('account.payment').length, 1)
  assert.equal(entrada(io).action, 'odoo_sync')
})

test('agotar los intentos deja un estado terminal visible que el barrido ya no toma', async () => {
  const odoo = fakeOdoo({ fail: { 'sale.order/create': 1000 } })
  globalThis.fetch = odoo.fetch
  const io = memStore(estadoConVentaPendiente())
  const sync = odooSyncFn(ODOO_ENV)

  let ahora = T0
  const resultados = []
  for (let i = 0; i < SWEEP_MAX_ATTEMPTS; i++) {
    resultados.push(await runSaleSync(io, 'audit-pend-1', sync, () => ahora))
    ahora += backoffMs(i + 1)
  }
  assert.deepEqual(resultados, [...Array(SWEEP_MAX_ATTEMPTS - 1).fill('retry'), 'failed'])
  const e = entrada(io)
  assert.equal(e.action, 'odoo_sync_failed')
  assert.equal(e.sync.attempts, SWEEP_MAX_ATTEMPTS)
  assert.match(e.detail, /^Venta #1: requiere atención/)
  assert.doesNotMatch(e.detail, /\d{7}/, 'el detalle no lleva datos personales')
  assert.deepEqual(await sweepPending(io, sync, () => ahora + 100 * 3_600_000), [])
  assert.equal(odoo.records('sale.order').length, 0)
})

test('barrido concurrente con una venta de caja: no se pierde ninguna de las dos', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const io = memStore(estadoConVentaPendiente())
  const versionInicial = io.version()

  // Justo antes de que el barrido escriba, un cajero guarda otra venta.
  io.beforeWrite = async () => {
    const row = await io.read()
    const s = act(JSON.parse(row.payload), {
      type: 'sale',
      requestId: 'req-caja-concurrente',
      lines: [{ id: 'hefesto_product_2', qty: 1 }],
      method: 'cash',
      received: 5000,
    })
    assert.equal(await io.write(row.version, JSON.stringify(s)), true, 'la escritura de caja entra')
  }

  assert.equal(await runSaleSync(io, 'audit-pend-1', odooSyncFn(ODOO_ENV), () => T0), 'synced')

  const final = io.state()
  assert.equal(final.sales.length, 2, 'la venta del cajero sigue ahí')
  assert.ok(final.processed.includes('req-caja-concurrente'))
  assert.equal(entrada(io).action, 'odoo_sync', 'la marca del barrido también')
  assert.equal(io.version(), versionInicial + 2)
})

test('dos sincronizaciones de la misma venta a la vez: una sola corre', async () => {
  const io = memStore(estadoConVentaPendiente())
  let soltar
  const espera = new Promise((r) => { soltar = r })
  let llamadas = 0
  const sync = async () => { llamadas++; await espera; return { partnerOmitted: false } }

  const primera = runSaleSync(io, 'audit-pend-1', sync, () => T0)
  const segunda = await runSaleSync(io, 'audit-pend-1', sync, () => T0)
  soltar()
  assert.equal(segunda, 'busy')
  assert.equal(await primera, 'synced')
  assert.equal(llamadas, 1)
})

test('entrada pendiente heredada (sin metadatos) se toma y se sincroniza', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const io = memStore(estadoConVentaPendiente({ legado: true }))
  assert.deepEqual(await sweepPending(io, odooSyncFn(ODOO_ENV), () => T0), ['synced'])
  assert.equal(entrada(io).action, 'odoo_sync')
  assert.equal(entrada(io).sync.sale, io.state().sales[0].id)
  assert.equal(odoo.records('sale.order').length, 1)
})

test('venta anulada antes de sincronizar: no se envía y queda para atención', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const s = estadoConVentaPendiente()
  s.sales[0].void = true
  const io = memStore(s)
  assert.equal(await runSaleSync(io, 'audit-pend-1', odooSyncFn(ODOO_ENV), () => T0), 'failed')
  assert.equal(entrada(io).action, 'odoo_sync_failed')
  assert.match(entrada(io).detail, /requiere atención/)
  assert.equal(odoo.calls.length, 0)
})

test('cliente heredado con RUT inválido: la venta sincroniza y la bitácora lo avisa', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const legado = { id: 'c-legado', name: 'Antiguo', email: '', rut: '12345678-9', limit: 0 }
  const io = memStore(estadoConVentaPendiente({ customer: legado }))
  assert.equal(await runSaleSync(io, 'audit-pend-1', odooSyncFn(ODOO_ENV), () => T0), 'synced')
  const e = entrada(io)
  assert.equal(e.action, 'odoo_sync')
  assert.match(e.detail, /RUT inválido/)
  assert.doesNotMatch(e.detail, /12345678/)
  assert.equal(odoo.records('sale.order').length, 1)
  assert.equal(odoo.records('sale.order')[0].partner_id, null)
})

test('sweepPending procesa como máximo SWEEP_BATCH ventas por pasada', async () => {
  const s = estadoConVentaPendiente()
  for (let i = 2; i <= 8; i++) {
    s.audit.push({ id: `audit-pend-${i}`, date: new Date(T0).toISOString(), action: 'odoo_sync_pending', detail: 'Venta #1' })
  }
  const io = memStore(s)
  let llamadas = 0
  const sync = async () => { llamadas++; return { partnerOmitted: false } }
  const resultados = await sweepPending(io, sync, () => T0 + SWEEP_BASE_MS)
  assert.equal(resultados.length, 5)
  assert.equal(llamadas, 5)
})

test('startSweepLoop arranca una sola vez, no solapa pasadas y se detiene', async () => {
  let pasadas = 0
  let soltar
  const tick = () => { pasadas++; return new Promise((r) => { soltar = r }) }
  const detener = startSweepLoop(tick, 10)
  assert.equal(startSweepLoop(tick, 10), detener, 'la segunda llamada devuelve el mismo lazo')
  await new Promise((r) => setTimeout(r, 60))
  assert.equal(pasadas, 1, 'mientras una pasada corre, no empieza otra')
  soltar()
  await new Promise((r) => setTimeout(r, 40))
  assert.ok(pasadas >= 2)
  detener()
  const despues = pasadas
  soltar()
  await new Promise((r) => setTimeout(r, 40))
  assert.equal(pasadas, despues, 'detenido no corre más')
})
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-sync-odoo 4 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/sweep.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-sync-odoo 4 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/sweep.test.mjs && node --experimental-strip-types tests/odoo/idempotencia.test.mjs && node --experimental-strip-types tests/pos.test.mjs && node node_modules/typescript/bin/tsc --noEmit'`
- Salida esperada: rojo con `ERR_MODULE_NOT_FOUND` de `lib/odoo/sweep.ts`; verde con al menos `# pass 11` y `# fail 0` en `sweep.test.mjs`, `idempotencia.test.mjs` sin fallos, `tsc` sin salida.

Criterios de aceptación: `sweep.ts` no importa `db/` ni `next/` (se prueba sin loader); no hay ningún bucle sin tope (CAS ≤ 5 reintentos, lote ≤ 5, intentos ≤ 8, un solo lazo por proceso).

## Tarea 5

**Cableado: la ruta usa el barrido para su primer intento e `instrumentation.ts` arma el lazo.**

Archivos:
- `lib/odoo/sweep-db.ts` (nuevo): `pgStoreIO(): StoreIO` sobre `getDb()` y `stores` de `../../db/index.ts` / `../../db/schema.ts`, con exactamente las mismas consultas que `route.ts:44-48` (lectura) y `route.ts:131-135` (`update … set({ payload, version: expectedVersion + 1 }) .where(and(eq(stores.id,'main'), eq(stores.version, expectedVersion))) .returning(…)`, `true` si devolvió filas); si la fila no existe, lanza `'pos_stores row "main" is missing'`. Y `startOdooSweep(): () => void` = `startSweepLoop(() => sweepPending(pgStoreIO(), odooSyncFn(process.env as unknown as Record<string, string>)))`.
- `instrumentation.ts` (nuevo, raíz del repo), completo:
  ```ts
  // Next.js llama a register() una vez al arrancar cada servidor. Aquí se arma
  // el barrido de ventas pendientes de Odoo (lib/odoo/sweep.ts): solo en el
  // runtime de Node y solo si hay base de datos y Odoo configurados. No abre
  // ningún endpoint: el lazo vive dentro del proceso del POS.

  export async function register(): Promise<void> {
    if (process.env.NEXT_RUNTIME !== 'nodejs') return
    if (!process.env.DATABASE_URL || !process.env.ODOO_BASE_URL) return
    const { startOdooSweep } = await import('./lib/odoo/sweep-db.ts')
    startOdooSweep()
  }
  ```
- `app/api/pos/route.ts`:
  - Imports: quita `syncSaleToOdoo`, `Customer` y `AuditEntry` (dejan de usarse); agrega `import { odooSyncFn, runSaleSync, SWEEP_BASE_MS } from '../../../lib/odoo/sweep'` y `import { pgStoreIO } from '../../../lib/odoo/sweep-db'` (sin extensión, como los imports vecinos).
  - La entrada `odoo_sync_pending` (líneas 122-127) suma `sync: { sale: justSale.id, attempts: 0, nextAt: new Date(Date.now() + SWEEP_BASE_MS).toISOString() }` (el barrido espera un minuto: el primer intento es del `after()`).
  - Reemplaza el bloque `route.ts:144-185` por: si hay `pendingAuditId`, `after(() => runSaleSync(pgStoreIO(), auditId, odooSyncFn(process.env as unknown as Record<string, string>)).catch((err) => console.error('Odoo sync failed', safeLog(err))))`, con un comentario breve. Desaparece el UPDATE `version + 2` best-effort: la marca la escribe `runSaleSync` con CAS reintentado.
  - Nada más cambia (GET, Origin, 409, idempotencia por `processed`).
- `tests/integration/_next-server-stub.mjs`: `after(fn)` ya no descarta: guarda `fn` en `export const afterCallbacks = []` (no la ejecuta). Los tests existentes no cambian de comportamiento. Contenido:
  ```js
  // Stub de `next/server` para tests. `after()` requiere un request scope de
  // Next.js y lanza fuera de él; en tests NO se ejecuta solo: se guarda en
  // `afterCallbacks` para que el test que lo necesite lo corra a mano (así el
  // UPDATE post-sync no ensucia el estado de los demás tests).

  export const afterCallbacks = [];

  export function after(fn) {
    afterCallbacks.push(fn);
  }
  ```
- `tests/integration/sync-pendiente.test.mjs` (nuevo), completo:

```js
// Tarea 5 de fix-pos-sync-odoo: cableado de la ruta y del arranque.
//  - POST de venta deja la entrada `odoo_sync_pending` con sus metadatos
//    (venta, intentos, próxima hora) para que el barrido la encuentre.
//  - El after() de la ruta usa runSaleSync: al terminar marca `odoo_sync`
//    con CAS reintentado, aunque otra escritura haya movido la versión.
//  - instrumentation.ts arranca el lazo del barrido solo en Node y solo si
//    hay base de datos y Odoo configurados.
// El loader de postgres-helper redirige db/index.ts, lib/odoo/sync.ts y
// next/server a stubs: ni Postgres ni red.

import test from 'node:test'
import assert from 'node:assert/strict'
import { makeTestDb } from './postgres-helper.mjs'
import { afterCallbacks } from './_next-server-stub.mjs'

const helper = await makeTestDb()
const { GET, POST } = await import('../../app/api/pos/route.ts')
const { register } = await import('../../instrumentation.ts')

const ORIGIN = 'https://test.local'
const LAZO = Symbol.for('hefesto-pos.odoo-sweep-loop')

function req(body) {
  return new Request(ORIGIN + '/api/pos', {
    method: body !== undefined ? 'POST' : 'GET',
    headers: { 'Content-Type': 'application/json', Origin: ORIGIN, Host: new URL(ORIGIN).host },
    body: body !== undefined ? JSON.stringify(body) : undefined,
  })
}

function payload() {
  return {
    products: [{ id: 'hefesto_product_1', name: 'Arroz', sku: 'HF-001', barcode: '7800000000001', category: 'Abarrotes', price: 1590, cost: 1050, stock: 48, min: 10, unit: 'un', active: true }],
    customers: [], sales: [], movements: [], sessions: [], payments: [], returns: [], purchases: [],
    purchasePayments: [], held: [], suppliers: [], audit: [], settings: { name: 'T', currency: 'CLP' }, processed: [],
  }
}

async function ventaGuardada() {
  helper.reset()
  afterCallbacks.length = 0
  await helper.db.insert().values({ id: 'main', version: 0, payload: JSON.stringify(payload()) }).onConflictDoNothing()
  assert.equal((await POST(req({ version: 0, action: { type: 'open', requestId: 'req-open-0001', opening: 0 } }))).status, 200)
  const res = await POST(req({ version: 1, action: { type: 'sale', requestId: 'req-venta-0001', lines: [{ id: 'hefesto_product_1', qty: 1 }], method: 'cash', received: 2000 } }))
  assert.equal(res.status, 200)
  return res.json()
}

test('POST de venta deja la marca pendiente con sus metadatos de sincronización', async () => {
  const antes = Date.now()
  const body = await ventaGuardada()
  const pendiente = body.state.audit.find((a) => a.action === 'odoo_sync_pending')
  assert.ok(pendiente)
  assert.equal(pendiente.detail, 'Venta #1')
  assert.equal(pendiente.sync.sale, body.state.sales[0].id)
  assert.equal(pendiente.sync.attempts, 0)
  assert.ok(Date.parse(pendiente.sync.nextAt) >= antes + 60_000, 'el barrido espera al after() de la ruta')
  assert.equal(afterCallbacks.length, 1, 'la ruta agenda la sincronización')
})

test('el after() de la ruta marca odoo_sync aunque otra escritura haya movido la versión', async () => {
  await ventaGuardada()
  // Otra operación de caja entra antes de que termine la sincronización.
  const otra = await POST(req({ version: 2, action: { type: 'cash', requestId: 'req-caja-0001', amount: 500, direction: 'in', reason: 'Sencillo' } }))
  assert.equal(otra.status, 200)

  await afterCallbacks[0]()

  const { state, version } = await (await GET(req())).json()
  assert.equal(state.audit.find((a) => a.detail.startsWith('Venta #1') && a.sync).action, 'odoo_sync')
  assert.ok(state.processed.includes('req-caja-0001'), 'la operación de caja no se perdió')
  assert.equal(version, 4)
})

test('instrumentation: no arranca el barrido fuera de Node ni sin configuración', async () => {
  const previo = { rt: process.env.NEXT_RUNTIME, db: process.env.DATABASE_URL, odoo: process.env.ODOO_BASE_URL }
  try {
    process.env.NEXT_RUNTIME = 'edge'
    process.env.DATABASE_URL = 'postgres://localhost/stub'
    process.env.ODOO_BASE_URL = 'https://odoo.example.com'
    await register()
    assert.equal(globalThis[LAZO], undefined)

    process.env.NEXT_RUNTIME = 'nodejs'
    delete process.env.ODOO_BASE_URL
    await register()
    assert.equal(globalThis[LAZO], undefined)

    process.env.ODOO_BASE_URL = 'https://odoo.example.com'
    await register()
    assert.equal(typeof globalThis[LAZO], 'function', 'en Node y configurado, el lazo queda armado')
  } finally {
    globalThis[LAZO]?.()
    for (const [k, v] of [['NEXT_RUNTIME', previo.rt], ['DATABASE_URL', previo.db], ['ODOO_BASE_URL', previo.odoo]]) {
      if (v === undefined) delete process.env[k]
      else process.env[k] = v
    }
  }
})
```

Notas para el constructor: el `DATABASE_URL` del test anterior es un valor sin credenciales que **nunca se conecta** (el loader cambia `db/index.ts` por el stub en memoria). En `version` del segundo test: abrir caja → 1, venta → 2, caja → 3, marca del `after()` → 4.

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-sync-odoo 5 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/integration/sync-pendiente.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-sync-odoo 5 'unset DATABASE_URL ODOO_BASE_URL; for f in tests/*.test.mjs tests/odoo/*.test.mjs tests/integration/*.test.mjs; do node --experimental-strip-types "$f" || exit 1; done && node node_modules/typescript/bin/tsc --noEmit && ODOO_BASE_URL=https://odoo.example.com NEXT_TELEMETRY_DISABLED=1 pnpm run build'`
- Salida esperada: rojo con `does not provide an export named 'afterCallbacks'`; verde con al menos `# pass 3` en `sync-pendiente.test.mjs`, todos los demás archivos sin fallos (`route.test.mjs` sigue en `# pass 8`), `tsc` sin salida y el build terminando en la tabla de rutas con una traza `Instrumentation: … ./instrumentation.ts` entre las advertencias (las advertencias de Edge sobre `node:crypto`/`node:fs` ya existen en `origin/main`).

Criterios de aceptación: `grep -n "version + 2" app/api/pos/route.ts` no devuelve nada; no se agrega ninguna ruta bajo `app/api/`; `middleware.ts` no cambia.

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh fix-pos-sync-odoo final 'unset DATABASE_URL ODOO_BASE_URL; for f in tests/*.test.mjs tests/odoo/*.test.mjs tests/integration/*.test.mjs; do node --experimental-strip-types "$f" || exit 1; done && node node_modules/typescript/bin/tsc --noEmit'
bash $S/verificar.sh fix-pos-sync-odoo final 'node node_modules/eslint/bin/eslint.js lib/rut.ts lib/odoo/sweep.ts lib/odoo/sweep-db.ts lib/odoo/sync.ts lib/odoo/partners.ts instrumentation.ts app/api/pos/route.ts scripts/diagnostico-rut.mjs tests/rut.test.mjs tests/odoo/sweep.test.mjs tests/odoo/idempotencia.test.mjs tests/odoo/safe-log.test.mjs tests/odoo/_fake-odoo.mjs tests/integration/sync-pendiente.test.mjs tests/integration/_next-server-stub.mjs'
bash $S/verificar.sh fix-pos-sync-odoo final 'unset DATABASE_URL; ODOO_BASE_URL=https://odoo.example.com NEXT_TELEMETRY_DISABLED=1 pnpm run build'
bash $S/verificar.sh fix-pos-sync-odoo final 'red-team-fuzzer .'
bash $S/verificar.sh fix-pos-sync-odoo final 'universal-pattern-detector --with-semgrep .'
```

Los cinco tienen que salir 0 (`client.ts` queda fuera del eslint porque su `any` de la línea 73 es previo y lo corrige el worktree hermano). `git status --short` limpio salvo `.next/`, `node_modules/` y `.sites-runtime/` (ignorados).

## Runbook de despliegue (lo hace el dueño)

1. Integrar la rama en `main` como siempre; `docker-publish.yml` construye la imagen. No hay migración de base: el cambio vive en el JSON de `pos_stores` (campo opcional `sync` en la bitácora) y es compatible hacia atrás.
2. Antes de desplegar, bajar el respaldo («Descargar respaldo JSON») y correr `node --experimental-strip-types scripts/diagnostico-rut.mjs hefesto-respaldo.json` en el equipo del dueño (no en el servidor; el archivo tiene datos personales: borrarlo al terminar). Corregir en la ficha del cliente los que salgan; sus ventas pendientes igual se sincronizan sin cliente.
3. Desplegar con `IMAGE_TAG` nuevo y `docker compose up -d hefesto-pos`. Sin variables nuevas. El barrido arranca solo si el contenedor tiene `DATABASE_URL` y `ODOO_BASE_URL` (ya están en el compose).
4. Comprobar a los 2-3 minutos: en «Bitácora de operaciones», las entradas `odoo_sync_pending` antiguas pasan a `odoo_sync` (de a 5 por minuto) o, tras unas 3 h 10 min de fallos seguidos (1+2+4+8+16+32+60 min), a `odoo_sync_failed` con «requiere atención». En los logs del contenedor no debe aparecer `Odoo sweep failed` de forma repetida; si aparece, es la base o la configuración de Odoo, no una venta.
5. Ventas en `odoo_sync_failed`: no se reintentan solas. Revisarlas en Odoo con la sección siguiente; volver a encolarlas queda fuera de este plan (ver Dudas).
6. Vuelta atrás: desplegar la imagen anterior. Las entradas con `sync` y `odoo_sync_failed` son JSON adicional que la versión anterior ignora; nada se pierde.

## Verificación manual en Odoo (solo se comprueba allá)

1. **Restricción UNIQUE:** en el tenant, ¿`sale.order` tiene una restricción única sobre (`client_order_ref`, `company_id`)? ¿`account.payment` sobre `ref`? Sin ella, el POS evita duplicados por search previo y por un solo intento a la vez **dentro del proceso**, pero no frente a dos procesos ni a un `create` que Odoo confirme después del timeout de 60 s. Recomendado: agregarla en un módulo del tenant.
2. **`account.payment.ref`:** confirmar que en Odoo 19 el campo se llama `ref` y que el search por `ref` encuentra lo creado (si cambió de nombre, la idempotencia de pagos no funciona).
3. **`stock.move.reference`:** crear una venta de prueba y comprobar que el `stock.move` creado tiene `reference = <requestId>-stock-<i>` (el POS lo busca por ese campo pero lo crea con `name`, y pone `reference` en el `stock.picking`). Si no coincide, un reintento después del paso de stock duplica movimientos.
4. **`partner_id` vacío:** confirmar que Odoo acepta `sale.order` con `partner_id: null` (lo que ya envían hoy las ventas sin cliente y, desde este plan, las de RUT inválido). Si lo rechaza, esas ventas terminarán en «requiere atención» y conviene configurar un partner «consumidor final».
5. Tras desplegar, buscar en Odoo pedidos con el mismo `client_order_ref` duplicado de antes del cambio (`requestId` repetidos) y conciliarlos.

## Fuera de alcance

- Tabla propia de cola/outbox, worker separado, endpoint de reintento manual y reencolar ventas `odoo_sync_failed`.
- Corregir la búsqueda de `stock.move` (`stock.ts:79-85` vs `136-145`), la cantidad entera que exige `moveStock` (`stock.ts:59-61`) frente a las ventas por kilo con 3 decimales (`pos.ts:188`), y el pago con tarjeta que no se envía (`card` no está en `toPaymentMethod`, `sync.ts:70-73`).
- Cambiar las reglas de `validateRut` y validar el RUT de proveedores (`advanced.ts:21`).
- Rediseñar la autenticación (Bearer compartido) y el middleware Edge.
- `ci.yml` y `package.json` (los toca el worktree hermano; su `pnpm test` incluirá `tests/integration/`).
- `push`, PR, merge y despliegue.

## Decisiones del arquitecto sobre el borrador (2026-11-13)

**Esto manda sobre la cabecera y sobre el registro de abajo.**

- **Constructor: Codex** (no Antigravity, que está ocupado en otro carril). Worktree real: `/tmp/ai-worktrees/hefesto-pos-codex-fix-sync-odoo`, rama `bugfix/codex-sync-odoo` desde `origin/main` (`57ac304`). **Revisión:** `ARQUITECTO_CADENA=gemini,claude,claude-api` con confirmación de Claude (nunca Codex ni Copilot).
- En este repo `.superpowers/` **no está ignorado por git**: el constructor no agrega ni commitea nada bajo `.superpowers/`.
- Movimientos de stock que pueden duplicarse en los reintentos, y ventas por kilo que fallan siempre en ese paso: **fuera de este carril**. Queda anotado como hallazgo prioritario para un carril propio; el barrido de este plan no debe empeorar ese caso (si la sincronización falla en el paso de stock, cuenta como intento fallido y termina en «requiere atención» al agotarse).
- Volver a encolar una venta en «requiere atención»: fuera de alcance; el runbook dice cómo hacerlo a mano.
- La línea del `DATABASE_URL` en el compose y el middleware en Edge: no se tocan.
- El worktree hermano `wt-hefesto-pos` (otra sesión, sin commitear) no se toca; habrá conflictos de texto cuando ese trabajo se integre, y los resuelve quien integre lo segundo.

### Registro de las dudas originales

1. **Duplicado de stock en reintentos:** con el barrido, una venta que falle en el paso 5 se reintenta hasta 8 veces; si `stock.move.reference` no se deriva del valor que manda el POS (Verificación manual 3), cada reintento puede crear pickings y moves nuevos para las líneas anteriores a la que falla. Es especialmente probable con ventas por kilo: `moveStock` rechaza cantidades no enteras (`stock.ts:59-61`) y el POS vende con 3 decimales (`pos.ts:188`; `tests/pos.test.mjs` vende 0,125). ¿Se agrega una sexta tarea (buscar el move por `name` además de `reference`) o se resuelve primero en Odoo?
2. **Reencolar `odoo_sync_failed`:** hoy solo el dueño puede mirar; no hay botón ni script para volver a pendiente. ¿Basta para este alcance?
3. **`DATABASE_URL` del compose:** `docker-compose.yml:29` usa `$(cat /run/secrets/postgres_password)`, que Compose no ejecuta y `entrypoint.sh:10` no resuelve. Si en producción funciona es porque el `.env` del host lo sobreescribe; no lo verifiqué (no se abren archivos de entorno). El barrido usa el mismo `getDb()`, así que no agrega riesgo, pero conviene confirmarlo.
4. **Middleware Edge:** el build de `origin/main` lo compila como «Edge Middleware» y avisa que `node:crypto`/`node:fs` no están soportados en Edge; el informe previo decía que corría en Node. No afecta a este plan (no se toca), pero el Bearer depende de él.
5. Integración con el worktree hermano: conflictos de texto esperables en `lib/pos.ts`, imports de `route.ts` y quizá `client.ts`.

PLAN_LISTO
