# Plan sellado — Carril único `fix-pos-datos`: datos personales en logs, stock duplicado en Odoo, ventas por kilo y redondeo de dinero

- **Repo:** `hefesto-pos` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-pos-antigravity-fix-pos-datos` · **Rama:** `bugfix/antigravity-pos-datos` · **Base:** `origin/main` (`c855990`, «Merge pull request #2 … bugfix/codex-sync-odoo»: reintentos de sincronización con Odoo y validación de RUT al guardar).
- **Constructor:** Antigravity (Gemini). **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=codex,claude`. Zona sensible (dinero y datos personales): la aprobación queda provisional hasta que **Claude confirme** (`confirmar`).
- **Trabajo ajeno que NO se toca:** `~/Dev/personal/wt-hefesto-pos` y `~/Dev/personal/wt-hefesto-pos-source` tienen cambios sin commitear de otra sesión. `wt-hefesto-pos` modifica `lib/pos.ts` (+41), `lib/advanced.ts`, `app/api/pos/route.ts`, `app/page.tsx`, `components/operations.tsx`, `package.json` y `ci.yml`: habrá conflictos de texto al integrar la Tarea 4 (que toca `pos.ts`, `advanced.ts`, `page.tsx`, `operations.tsx`). Los resuelve quien integre lo segundo; este plan no lo anticipa.

## Diagnóstico

Leído y ejecutado en el worktree desde `origin/main` (`c855990`) el 2026-11-14. Las líneas son de ese commit. El PR #2 ya corrigió parte de lo que listaba el informe `04-pos-facturacion.md` (ver puntos 1 y 5): **no se rehace**.

1. **`safeLog` ya redacta el RUT con puntos, espacios y `k` minúscula** (`lib/odoo/sync.ts:63-70`; el PR #2 cambió la regla de `sync.ts:67`). Lo que el informe daba por abierto («K minúscula, puntos, sin guion, 9 dígitos») está cerrado. **Lo que sigue filtrando**, comprobado ejecutando la función real con una tabla de más de 40 casos (2026-11-14):
   - RUT con guion Unicode entre cuerpo y dígito verificador (`12.345.678–5` en-dash U+2013, `‑` U+2011, `−` U+2212, `—` U+2014), con punto antes del DV (`12.345.678.5`), con comas (`12,345,678-5`) o con guiones entre grupos (`12-345-678-5`): salen **enteros**.
   - **Correos**: `ana@example.com` sale entero. Ninguna regla los toca.
   - **Teléfonos**: `+56 9 1234 5678` sale como `+56 9 <rut>` (queda el prefijo y el código de área), `9-1234-5678` como `9-<num>-<num>`, `+56-9-1234-5678` como `+56-9-<num>-<num>`.
   - Un mensaje de Odoo puede devolver estos valores (p. ej. «el contacto ya existe»), y `lib/odoo/sweep.ts:102` guarda `safeLog(err).slice(0,200)` en `audit[].sync.lastError`, que `GET /api/pos` entrega a la pantalla; también va a `console.error` (`sweep.ts:149`, `stock.ts:158`, `route.ts:145`). `console.*` solo se usa con `safeLog` o con datos sin PII (`route.ts:64`, `lib/auditoria.ts`).
2. **Duplicación de stock al reintentar una venta — reproducida.** `moveStock` crea el movimiento con `name: input.externalRef` (`lib/odoo/stock.ts:136-137`) y el picking con `reference` (`stock.ts:129`), pero busca el movimiento por `['reference','=',externalRef]` (`stock.ts:79-82` y la recuperación de `stock.ts:164-167`). En el modelo estándar de Odoo `stock.move.reference` es un campo calculado desde el picking (su nombre de secuencia), no desde `name` (no verificado contra el tenant: ver Verificación manual 1): el search de un reintento no encuentra lo ya creado y crea otro movimiento y otro picking. El Odoo falso del repo (`tests/odoo/_fake-odoo.mjs`, guarda lo que recibe tal cual) reproduce exactamente eso. Sincronizar dos veces una venta de 2 líneas deja **4** `stock.move` en vez de 2; una venta cuya 2ª línea falla en stock y se reintenta duplica la 1ª. El barrido (PR #2) reintenta hasta 8 veces (`lib/odoo/sweep.ts:5,112`), así que el daño es real desde que se integró. El resto de la cadena sí es idempotente por `requestId`: `sale.order` por `client_order_ref` (`sales.ts:43-52`), `account.payment` por `ref` (`payments.ts:69-75`, y el campo con el que se crea, `payments.ts:89`), y el cliente ya no reenvía un `create` (`lib/odoo/client.ts`, PR #2). El lado POS ya es idempotente por `requestId` (`lib/pos.ts:188`, `processed[]`).
3. **Ventas por kilo: el paso de stock falla siempre.** `lib/pos.ts:193` admite cantidades con hasta 3 decimales (`Math.abs(q*1000-Math.round(q*1000))<0.00001`) y los productos tienen `unit:'kg'` (`pos.ts:177`), pero `moveStock` exige entero (`stock.ts:59-61`, `Invalid quantity: must be an integer`). Una venta de 0,125 kg crea el pedido y el pago en Odoo, lanza en el paso 5 de `syncSaleToOdoo` (`sync.ts:178-188`) y termina en «requiere atención» tras 8 intentos: **el stock de Odoo nunca baja** por ninguna venta por kilo. Reproducido con el Odoo falso.
4. **Dinero con coma flotante — error real de $1.** `lib/pos.ts:193` calcula `subtotal: Math.round(q*p.price)`; `lib/advanced.ts:22` calcula `total: Math.round(qty*cost)`. Con `q` de 3 decimales el producto en `Number` puede caer justo bajo la mitad: `0.35*1290 = 451.49999999999994` → `Math.round` da 451 (correcto: 451,5 → 452); `1.15*1590` da 1828 (correcto 1829); `2.05*1590` → 3259 (3260); `4.35*1590` → 6916 (6917). Barrido de 899.991 combinaciones (cantidad en milésimas 1..99.999 × 9 precios): **1.301 difieren** de la mitad-hacia-arriba exacta. El cliente repite el mismo cálculo (`app/page.tsx:20,45,53` y `components/operations.tsx:29`): una venta combinada («mixed») exige `Los pagos deben sumar el total exacto` (`pos.ts:193`), y si cliente y servidor discrepan por $1 el cajero no puede cerrar esa venta. Otros `Math.round` del repo (prorrateo de devoluciones `advanced.ts:10`, costo promedio `advanced.ts:23`, normalización de milésimas `pos.ts:193-195`, `advanced.ts:13,20,27`) **no se tocan** (ver Fuera de alcance).
5. **Cantidad y precio hacia Odoo.** El pedido envía `product_uom_qty: line.quantity` (float, `sales.ts:61`) y `price_unit: unitPriceCents/100` (`sales.ts:62`): ya soporta decimales; el único tope era `moveStock`. `price*100` y `/100` (`sync.ts:149,161,173`) es un ida y vuelta entero: sin pérdida para CLP.
6. **`GET /api/pos` y los datos personales — no se puede minimizar sin rediseñar.** `route.ts:57-75` devuelve el estado completo. La pantalla **usa todos los campos personales**: clientes `rut`, `email`, `limit` (`app/page.tsx:58` tabla y ficha `:66`), proveedores `rut`, `email`, `phone`, `contact` (`components/operations.tsx:22,27`, incluida la búsqueda por RUT y contacto); y el «Respaldo JSON» y los CSV de «De Hefesto a Odoo» (`page.tsx:60`) se arman en el navegador desde ese mismo estado. Quitar campos de la respuesta rompe formularios de edición, búsqueda y exportaciones. El único campo que viaja sin que la pantalla lo use es `processed[]` (identificadores de operación, no son datos personales; `page.tsx:21` solo lo lee para decidir un reintento). El acceso ya queda registrado sin copiar los datos (`lib/auditoria.ts`, `route.ts:64-70`). Se deja **fuera de alcance** (ver abajo).
7. **Tests y comandos — comprobado el 2026-11-14 en el worktree** (`pnpm install --frozen-lockfile` ya hecho, sin `.env`): los 20 archivos de `tests/*.test.mjs`, `tests/odoo/*.test.mjs` y `tests/integration/*.test.mjs` salen 0 (p. ej. `stock.test.mjs` 16 pass, `safe-log.test.mjs` 10 pass, `sweep.test.mjs` 11 pass, `pos.test.mjs` y `advanced.test.mjs` imprimen `PASS`/sin salida con código 0); `node node_modules/typescript/bin/tsc --noEmit` sale 0; `pnpm run build` (con `ODOO_BASE_URL=https://odoo.example.com`, que `next.config.ts` exige) sale 0; `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen 0. **CI** (`.github/workflows/ci.yml:23-27`) corre `tests/*.test.mjs` y `tests/odoo/*.test.mjs` con `node --experimental-strip-types` más `tsc` y `pnpm run build`; no corre `tests/integration/` (los tests nuevos de este plan viven en las carpetas que CI sí corre). `package.json` no define script `test`; `lint` es `eslint . --ignore-pattern dist --ignore-pattern .next`. **`eslint` del repo NO está limpio en `origin/main`** (72 problemas previos, p. ej. `no-explicit-any` en `lib/pos.ts:188`): se lintean solo los archivos nuevos y los que este plan reescribe enteros (`lib/money.ts`, `lib/odoo/sync.ts`, `lib/odoo/stock.ts` y los tests nuevos), que salen limpios.
8. **Prototipo validado.** Todo el código y los tests de abajo se construyeron y corrieron en una copia del worktree: rojo en `origin/main` por el motivo esperado (23 fallos de 38 en `safe-log-pii`; 3 de 4 en `stock-idempotencia`; 2 de 3 en `stock-decimales`; `money` falla por módulo inexistente y, con el módulo y sin tocar `pos.ts`, fallan los 3 tests de venta y compra) y verde con la implementación mínima, más la suite completa, `tsc`, `eslint` de los archivos listados y `next build`. Los tests de este plan son los que pasaron ahí, sin cambios.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son funciones puras con un solo consumidor cada una (redactar un texto, buscar un movimiento por nombre, multiplicar en enteros); no hay familia de variantes ni acoplamiento que lo pida. Un Strategy para «redondeo» o un Chain of Responsibility para «reglas de redacción» sería abstracción para un único caso.

## Decisiones de diseño

- **Redacción por reglas ordenadas, sobre-redactar es aceptable.** `safeLog` aplica correo → teléfono → RUT → número largo → hex, y prefiere perder diagnóstico a filtrar un dato (ya lo dice su comentario). Los mensajes de diagnóstico sin datos (`Odoo HTTP 503`, `status 429`, `ids 1 2 3`) quedan intactos y hay test.
- **Los nombres de contacto no se redactan.** Un nombre propio no tiene forma reconocible por expresión regular; redactarlo exigiría conocer la lista de clientes. Queda como riesgo residual anotado en Fuera de alcance.
- **Idempotencia del stock buscando por `name`, no por `reference`.** `name` es el único campo que el POS controla en `stock.move` (lo escribe al crear, `stock.ts:137`) y el que ya llevan los movimientos creados por versiones anteriores, así que el reintento también reconoce lo que se creó antes del arreglo. Se descarta un dominio con `OR` entre ambos campos: el Odoo falso solo entiende `AND` y `reference` nunca coincide con `externalRef`.
- **Cantidad de stock con hasta 3 decimales**, la misma regla que valida `lib/pos.ts:193`. No se convierte a gramos para Odoo: el pedido ya viaja en kilos decimales y Odoo trata ambos campos como float.
- **Aritmética entera con `lineTotal` (milésimas × precio, mitad hacia arriba exacta).** Dos funciones: `lineTotal` lanza ante entradas fuera de rango (la usa el servidor, que ya validó la cantidad) y `lineTotalOrZero` no lanza (la usa la pantalla, donde un campo vacío, negativo o `NaN` mientras se escribe no debe romper el render; el servidor rechaza la operación al cobrar). Mismo resultado para toda entrada válida.
- **No se cambian reglas de `validateRut` ni se valida el RUT de proveedores** (decisión del plan anterior, sin evidencia nueva).

## Reglas para el constructor (valen para todas las tareas)

- Primero, en el worktree: `pnpm install --frozen-lockfile` si falta `node_modules/` (no instala nada global). Nunca crear ni leer `.env*`, `/etc/hefesto-pos/*` ni secretos.
- **Los tests no tocan Postgres ni Odoo reales.** Todo comando de verificación empieza con `unset DATABASE_URL ODOO_BASE_URL;`. Los tests nuevos usan `tests/odoo/_fake-odoo.mjs` (Odoo en memoria, sin red). Si un test pide red o base, es un error del test: `bloqueo.md`, no se busca un servicio.
- TDD: primero el test (rojo con `bash $S/verificar.sh fix-pos-datos <N> --rojo '<cmd>'`), después el código mínimo, después el verde con `bash $S/verificar.sh fix-pos-datos <N> '<cmd>'`.
- Un commit local por tarea más los de corrección: `git -c core.hooksPath=/dev/null commit --only -- <rutas>`; mensaje en español con el porqué (Conventional Commits). **Sin `Co-Authored-By` ni atribución a IA.** Nada de `rebase`, `squash`, `--amend` ni `--no-verify`.
- Solo se tocan los archivos listados en cada tarea. **Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/fix-pos-datos/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.** No tocar `docker/`, `.github/`, `package.json` ni `pnpm-lock.yaml`; sin dependencias nuevas. No `push`, PR, merge ni `docker push`. No tocar `~/.claude`, `~/.config-claude` ni el arnés de revisión. En este repo `.superpowers/` está versionado: **no agregar ni commitear nada bajo `.superpowers/`** (solo `bloqueo.md` y `desviaciones.md` se escriben ahí, sin `git add`).
- Estilo: los archivos con líneas largas (`lib/pos.ts`, `lib/advanced.ts`, `app/page.tsx`, `components/operations.tsx`) se editan en su mismo estilo, con reemplazos exactos de la subcadena indicada; no se reformatean. Identificadores en inglés; comentarios y mensajes en español.
- **Ningún log ni mensaje lleva datos personales** (RUT, correo, teléfono, nombre de cliente) ni valores de secretos.
- Los tests de este plan son el contrato: se pueden formatear, pero **no se cambian, quitan ni debilitan casos, vectores ni aserciones**. La única modificación a un test existente es la que la Tarea 2 autoriza expresamente. Si un test parece equivocado, `bloqueo.md` con la evidencia.
- Los conteos de tests son mínimos («al menos N pass»).
- Suite completa (se usa en varias tareas), desde la raíz del worktree:
  `unset DATABASE_URL ODOO_BASE_URL; for f in tests/*.test.mjs tests/odoo/*.test.mjs tests/integration/*.test.mjs; do node --experimental-strip-types "$f" || exit 1; done && node node_modules/typescript/bin/tsc --noEmit`

## Tarea 1

**`safeLog` redacta correos, teléfonos y todas las formas del RUT.**

Archivos:
- `lib/odoo/sync.ts`: en el bloque de `safeLog` (líneas 56-70) agrega, justo encima de `export function safeLog`, las tres expresiones y reemplaza el cuerpo de la función. Actualiza el comentario de documentación para decir «Quita correos, teléfonos, RUTs (con o sin puntos, guion ASCII o Unicode, k minúscula), montos numéricos (4-12 dígitos) y refs hexadecimales largas». El resto del archivo no cambia.

```ts
const EMAIL = /[^\s@<>()"',;]+@[^\s@<>()"',;]+\.[^\s@<>()"',;]+/g
const PHONE = /(?<!\d)(?:\+\s?)?56[\s.-]?\(?\d{1,2}\)?[\s.-]?\d{3,4}[\s.-]?\d{4}(?!\d)|\(\d{1,2}\)[\s.-]?\d{3,4}[\s.-]?\d{4}(?!\d)|(?<!\d)[29][\s.-]\d{4}[\s.-]\d{4}(?!\d)/g
const RUT = /\b\d{1,2}(?:[.\s,-]?\d{3}){2}[\s.‐-―−-]*[\dkK]\b/g

export function safeLog(err: unknown): string {
  const msg = err instanceof Error ? err.message : String(err)
  return msg
    .replace(EMAIL, '<email>')
    .replace(PHONE, '<tel>')
    .replace(RUT, '<rut>')
    .replace(/\b\d{4,12}\b/g, '<num>')
    .replace(/\b[0-9a-f]{32,}\b/g, '<ref>')
}
```
  El orden importa: el teléfono va antes que el RUT (para que `+56 9 1234 5678` no deje el prefijo suelto) y el RUT antes que los números largos. `safeLog` conserva su firma y su exportación; `stock.ts`, `sweep.ts` y `route.ts` no cambian.
- `tests/odoo/safe-log-pii.test.mjs` (nuevo), completo. `tests/odoo/safe-log.test.mjs` e `integration.test.mjs` no cambian y siguen en verde.

```js
// Tarea 1 de fix-pos-datos: safeLog no deja pasar datos personales a los logs
// ni a `audit[].sync.lastError` (que el GET /api/pos devuelve a la pantalla).
// Hoy se filtran: RUT con guion Unicode (–, ‑, −, —), con punto antes del
// dígito verificador o con comas; correos completos; y teléfonos (quedan el
// prefijo y el código de área sueltos: '+56 9 <rut>').

import test from 'node:test'
import assert from 'node:assert/strict'
import { safeLog } from '../../lib/odoo/sync.ts'

// [texto con el dato, etiqueta esperada]
const CASOS = [
  // RUT: cada forma en que un cajero puede escribirlo o Odoo puede devolverlo
  ['12.345.678-5', '<rut>'],
  ['1.234.567-8', '<rut>'],
  ['12345678-5', '<rut>'],
  ['12345678-k', '<rut>'],
  ['12345678K', '<rut>'],
  ['123456785', '<rut>'],
  ['1234567-8', '<rut>'],
  ['12 345 678-5', '<rut>'],
  ['12 345 678-5', '<rut>'],
  ['12.345.678 - 5', '<rut>'],
  ['12.345.678-k', '<rut>'],
  ['76.543.210-K', '<rut>'],
  ['12.345.678–5', '<rut>'],
  ['12.345.678‐5', '<rut>'],
  ['12.345.678‑5', '<rut>'],
  ['12.345.678−5', '<rut>'],
  ['12.345.678—5', '<rut>'],
  ['12.345.678.5', '<rut>'],
  ['12,345,678-5', '<rut>'],
  ['12-345-678-5', '<rut>'],
  ['12345678 5', '<rut>'],
  // correos
  ['ana@example.com', '<email>'],
  ['Ana.Perez+pos@correo.cl', '<email>'],
  ['ANA@EXAMPLE.COM', '<email>'],
  // teléfonos
  ['+56912345678', '<tel>'],
  ['+56 9 1234 5678', '<tel>'],
  ['+56-9-1234-5678', '<tel>'],
  ['56912345678', '<tel>'],
  ['569 1234 5678', '<tel>'],
  ['9 1234 5678', '<tel>'],
  ['9-1234-5678', '<tel>'],
  ['(2) 2345 6789', '<tel>'],
  ['+56 2 2345 6789', '<tel>'],
  ['+56 72 2123456', '<tel>'],
  ['(72) 2123456', '<tel>'],
]

for (const [dato, etiqueta] of CASOS) {
  test(`safeLog redacta ${JSON.stringify(dato.replace(/\d/g, '#'))} como ${etiqueta}`, () => {
    const salida = safeLog(new Error(`falló ${dato} en Odoo`))
    assert.equal(salida, `falló ${etiqueta} en Odoo`)
  })
}

test('safeLog redacta varios datos personales en un mismo mensaje', () => {
  const salida = safeLog('partner Ana (ana@example.com, +56 9 1234 5678) con RUT 12.345.678–5 ya existe')
  assert.equal(salida, 'partner Ana (<email>, <tel>) con RUT <rut> ya existe')
})

test('safeLog sigue redactando montos largos y referencias como antes', () => {
  assert.equal(safeLog('monto 50000 ref abcdef0123456789abcdef0123456789'), 'monto <num> ref <ref>')
  assert.equal(safeLog('id 12345678901'), 'id <num>')
})

test('safeLog no toca mensajes de diagnóstico sin datos personales', () => {
  for (const texto of [
    'Odoo HTTP 503',
    'Odoo call failed after 3 attempts',
    'status 429 en 2 intentos',
    'ids 1 2 3',
    'qty 0.125 en 3 líneas',
  ]) {
    assert.equal(safeLog(texto), texto)
  }
})
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-datos 1 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/safe-log-pii.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-datos 1 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/safe-log-pii.test.mjs && node --experimental-strip-types tests/odoo/safe-log.test.mjs && node --experimental-strip-types tests/odoo/integration.test.mjs && node --experimental-strip-types tests/odoo/sweep.test.mjs && node node_modules/typescript/bin/tsc --noEmit'`
- Salida esperada: rojo con `# fail 23` (los formatos con guion Unicode, punto, coma, correos y teléfonos; los 15 casos que ya funcionan pasan); verde con `# pass 38` (al menos) y `# fail 0` en el archivo nuevo, y `safe-log` (10), `integration` (12) y `sweep` (11) sin fallos; `tsc` sin salida.

Criterios de aceptación: solo cambia `safeLog` (y su comentario) en `lib/odoo/sync.ts`; ningún test existente cambia; `eslint` limpio sobre `lib/odoo/sync.ts` y el test nuevo.

## Tarea 2

**Un reintento de la sincronización no duplica los movimientos de stock en Odoo.**

Archivos:
- `lib/odoo/stock.ts`: agrega, justo encima del comentario `// Authorization is enforced at the middleware layer`, el helper; reemplaza las dos búsquedas por él (la de la idempotencia inicial, `stock.ts:79-82`, y la de la recuperación tras UNIQUE, `stock.ts:164-167`); actualiza el comentario de cabecera `stock.ts:17` («Idempotencia: `name` en stock.move es la idempotency key (el POS lo crea con name = externalRef)») y el de `stock.ts:19-21` si menciona `reference`.

```ts
// El movimiento se crea con name = externalRef (más abajo). `reference` NO sirve
// para buscarlo: Odoo lo calcula desde el nombre del picking, no desde `name`.
function findMoveByRef(client: OdooClient, externalRef: string): Promise<number[]> {
  return client.call<number[]>('stock.move', 'search', {
    domain: [['name', '=', externalRef]],
    limit: 1,
  })
}
```
  y los dos usos pasan a `const existing = await findMoveByRef(client, input.externalRef)` y `const retry = await findMoveByRef(client, input.externalRef)`. El `reference` del `stock.picking.create` (`stock.ts:129`) **no se toca**.
- `tests/odoo/stock.test.mjs`: **cambio autorizado de un test existente** que fijaba el comportamiento viejo. En el «Test 5» (línea 302-303) reemplaza
  `// search usa reference` por `// search usa name (el campo con el que se crea el movimiento)` y
  `assert.deepEqual(calls[0].body.domain, [['reference', '=', 'mv-dup']])` por
  `assert.deepEqual(calls[0].body.domain, [['name', '=', 'mv-dup']])`; en la cabecera, la línea 13 pasa a decir «si ya existe stock.move con name = externalRef, devolver id.». Ningún otro test de ese archivo cambia (el «Test 6» no mira el dominio).
- `tests/odoo/stock-idempotencia.test.mjs` (nuevo), completo:

```js
// Tarea 2 de fix-pos-datos: un reintento de la sincronización no duplica los
// movimientos de stock en Odoo.
//
// moveStock crea el stock.move con `name = externalRef` pero lo buscaba por
// `reference`, y en Odoo `stock.move.reference` se calcula desde el picking
// (su nombre de secuencia), no desde `name`. El search del reintento no
// encontraba el movimiento ya creado y lo creaba otra vez. El Odoo falso
// (_fake-odoo.mjs) guarda lo que recibe tal cual, así que reproduce lo mismo:
// el move guardado tiene `name` y ningún `reference`.

import test from 'node:test'
import assert from 'node:assert/strict'
import { OdooClient } from '../../lib/odoo/client.ts'
import { loadOdooConfigFromEnv } from '../../lib/odoo/config.ts'
import { moveStock } from '../../lib/odoo/stock.ts'
import { syncSaleToOdoo } from '../../lib/odoo/sync.ts'
import { fakeOdoo, ODOO_ENV } from './_fake-odoo.mjs'

const config = loadOdooConfigFromEnv(ODOO_ENV)

const products = [
  { id: 'p1', name: 'Arroz', sku: 'HF-001', price: 1590 },
  { id: 'p2', name: 'Aceite', sku: 'HF-002', price: 2490 },
]
const sale = {
  id: 's1',
  requestId: 'req-stock-0001',
  number: 1,
  lines: [
    { product: 'p1', name: 'Arroz', qty: 1, price: 1590 },
    { product: 'p2', name: 'Aceite', qty: 2, price: 2490 },
  ],
  tenders: [{ method: 'cash', amount: 6570 }],
  customer: null,
}

// Responde 503 a la n-ésima llamada de 'modelo/método' y deja pasar el resto.
function fallaEnLaLlamada(odoo, clave, n) {
  let vistas = 0
  return async (url, init) => {
    const [, , , model, method] = new URL(url).pathname.split('/')
    if (`${model}/${method}` === clave && ++vistas === n) {
      return new Response(JSON.stringify({ name: 'ServiceUnavailable', message: 'Odoo no disponible' }), {
        status: 503,
        headers: { 'content-type': 'application/json' },
      })
    }
    return odoo.fetch(url, init)
  }
}

test('moveStock con el mismo externalRef dos veces crea un solo movimiento', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const client = new OdooClient(config)
  const input = { productId: 7, quantity: -2, reason: 'sale', externalRef: 'req-mv-0001-stock-0' }

  const primero = await moveStock(client, config, input)
  const segundo = await moveStock(client, config, input)

  assert.equal(segundo, primero, 'el reintento devuelve el movimiento existente')
  assert.equal(odoo.count('stock.move/create'), 1, 'un solo stock.move/create')
  assert.equal(odoo.records('stock.move').length, 1)
})

test('moveStock busca el movimiento por name, que es lo que crea', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const client = new OdooClient(config)
  await moveStock(client, config, { productId: 7, quantity: -1, reason: 'sale', externalRef: 'req-mv-0002-stock-0' })
  assert.equal(odoo.records('stock.move')[0].name, 'req-mv-0002-stock-0')
})

test('reintento de una venta cuya 2ª línea falló en stock: no duplica el movimiento de la 1ª', async () => {
  const odoo = fakeOdoo()

  // 1er intento: el stock.move/create de la 2ª línea responde 503.
  globalThis.fetch = fallaEnLaLlamada(odoo, 'stock.move/create', 2)
  await assert.rejects(() => syncSaleToOdoo(ODOO_ENV, sale, products, null), /503|Odoo/)
  assert.equal(odoo.records('stock.move').length, 1, 'quedó solo el movimiento de la 1ª línea')

  // 2º intento (el del barrido): todo responde bien.
  globalThis.fetch = odoo.fetch
  const resultado = await syncSaleToOdoo(ODOO_ENV, sale, products, null)
  assert.deepEqual(resultado, { partnerOmitted: false })

  const nombres = odoo.records('stock.move').map((m) => m.name).sort()
  assert.deepEqual(nombres, ['req-stock-0001-stock-0', 'req-stock-0001-stock-1'], 'un movimiento por línea, sin repetir')
  assert.equal(odoo.records('sale.order').length, 1, 'el pedido tampoco se duplica')
  assert.equal(odoo.records('account.payment').length, 1, 'el pago tampoco se duplica')
})

test('sincronizar dos veces una venta completa no agrega nada la segunda vez', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  await syncSaleToOdoo(ODOO_ENV, sale, products, null)
  const antes = odoo.count('stock.move/create')
  await syncSaleToOdoo(ODOO_ENV, sale, products, null)
  assert.equal(odoo.count('stock.move/create'), antes)
  assert.equal(odoo.records('stock.move').length, 2)
})
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-datos 2 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/stock-idempotencia.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-datos 2 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/stock-idempotencia.test.mjs && node --experimental-strip-types tests/odoo/stock.test.mjs && node --experimental-strip-types tests/odoo/idempotencia.test.mjs && node --experimental-strip-types tests/odoo/integration.test.mjs && node --experimental-strip-types tests/odoo/sweep.test.mjs && node node_modules/typescript/bin/tsc --noEmit'`
- Salida esperada: rojo con `# fail 3` (el movimiento duplicado: p. ej. `expected: 102 / actual: 104` y `expected: 2 / actual: 4`; el test «busca por name» ya pasa); verde con `# pass 4` (al menos) y `# fail 0` en el archivo nuevo, `stock.test.mjs` con 16 pass, `idempotencia` 6, `integration` 12, `sweep` 11; `tsc` sin salida.

Criterios de aceptación: ningún `['reference', '=', …]` queda en `lib/odoo/stock.ts` (comprobado hoy: las dos únicas apariciones son las dos búsquedas que se reemplazan, `stock.ts:80` y `stock.ts:165`; el `reference:` del `stock.picking.create` es una clave de objeto, no un dominio, y no se toca); el único test existente que cambia es el «Test 5» de `stock.test.mjs`, y solo en esas tres líneas.

## Tarea 3

**Las ventas por kilo (hasta 3 decimales) llegan completas a Odoo, incluido el stock.**

Archivos:
- `lib/odoo/stock.ts`: reemplaza el bloque `stock.ts:59-61` (`if (!Number.isInteger(input.quantity)) { throw new Error('Invalid quantity: must be an integer') }`) por la regla del POS. El resto de validaciones (finito, tope `10^6`) no cambia y el orden se conserva (finito → decimales → tope).

```ts
  // El POS vende por kilo con hasta 3 decimales (lib/pos.ts valida q*1000).
  if (Math.abs(input.quantity * 1000 - Math.round(input.quantity * 1000)) >= 0.00001) {
    throw new Error('Invalid quantity: at most 3 decimals')
  }
```
- `tests/odoo/stock-decimales.test.mjs` (nuevo), completo:

```js
// Tarea 3 de fix-pos-datos: las ventas por kilo (cantidades con hasta 3
// decimales, que el POS admite: lib/pos.ts valida `q*1000` entero) llegan a
// Odoo. moveStock exigía cantidad entera, así que una venta de 0,125 kg creaba
// el pedido y el pago, fallaba siempre en el paso de stock y terminaba en
// «requiere atención» tras 8 intentos.

import test from 'node:test'
import assert from 'node:assert/strict'
import { OdooClient } from '../../lib/odoo/client.ts'
import { loadOdooConfigFromEnv } from '../../lib/odoo/config.ts'
import { moveStock } from '../../lib/odoo/stock.ts'
import { syncSaleToOdoo } from '../../lib/odoo/sync.ts'
import { fakeOdoo, ODOO_ENV } from './_fake-odoo.mjs'

const config = loadOdooConfigFromEnv(ODOO_ENV)

test('venta por kilo (0,125 kg) se sincroniza completa, incluido el stock', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const sale = {
    id: 's-kg',
    requestId: 'req-kilo-0001',
    number: 7,
    lines: [{ product: 'p1', name: 'Arroz', qty: 0.125, price: 1590 }],
    tenders: [{ method: 'cash', amount: 199 }],
    customer: null,
  }
  const resultado = await syncSaleToOdoo(ODOO_ENV, sale, [{ id: 'p1', name: 'Arroz', sku: 'HF-001', price: 1590 }], null)
  assert.deepEqual(resultado, { partnerOmitted: false })
  const [move] = odoo.records('stock.move')
  assert.equal(move.quantity, -0.125)
  assert.equal(move.product_uom_qty, 0.125)
  assert.equal(odoo.records('sale.order')[0].order_line[0][2].product_uom_qty, 0.125)
})

test('moveStock acepta hasta 3 decimales y rechaza 4 o más', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const client = new OdooClient(config)
  const base = { productId: 7, reason: 'sale' }
  for (const [i, quantity] of [-0.001, -0.35, -1.15, -2.5, 3, -99999.999].entries()) {
    await moveStock(client, config, { ...base, quantity, externalRef: `ok-${i}` })
  }
  assert.equal(odoo.records('stock.move').length, 6)
  for (const quantity of [-0.0005, -0.1234, 1.0001]) {
    await assert.rejects(
      () => moveStock(client, config, { ...base, quantity, externalRef: 'mal' }),
      /Invalid quantity/,
      String(quantity),
    )
  }
  assert.equal(odoo.records('stock.move').length, 6, 'las rechazadas no llegan a Odoo')
})

test('moveStock sigue rechazando NaN, Infinity y |q| > 10^6', async () => {
  const odoo = fakeOdoo()
  globalThis.fetch = odoo.fetch
  const client = new OdooClient(config)
  for (const quantity of [NaN, Infinity, -Infinity, 1_000_001, -1_000_000.5]) {
    await assert.rejects(
      () => moveStock(client, config, { productId: 7, reason: 'sale', quantity, externalRef: 'x' }),
      /Invalid quantity/,
    )
  }
  assert.equal(odoo.calls.length, 0)
})
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-datos 3 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/stock-decimales.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-datos 3 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/odoo/stock-decimales.test.mjs && node --experimental-strip-types tests/odoo/stock.test.mjs && node --experimental-strip-types tests/odoo/stock-idempotencia.test.mjs && node --experimental-strip-types tests/odoo/integration.test.mjs && node --experimental-strip-types tests/odoo/sweep.test.mjs && node node_modules/typescript/bin/tsc --noEmit'`
- Salida esperada: rojo con `# fail 2` y el error `Invalid quantity: must be an integer`; verde con `# pass 3` (al menos) y `# fail 0` en el archivo nuevo; `stock.test.mjs` 16 pass, `stock-idempotencia` 4, `integration` 12, `sweep` 11; `tsc` sin salida.

Criterios de aceptación: ningún test existente cambia (comprobado: ningún test fija hoy el mensaje `must be an integer`); `eslint` limpio sobre `lib/odoo/stock.ts` y los dos tests nuevos de stock.

## Tarea 4

**El importe de una línea se calcula en enteros, en servidor y en pantalla.**

Archivos:
- `lib/money.ts` (nuevo), completo:

```ts
// Aritmética de dinero en enteros (pesos chilenos, sin decimales).
//
// Una cantidad con hasta 3 decimales (ventas por kilo) se pasa a milésimas
// ENTERAS y se multiplica por el precio entero: nunca se multiplica el float
// por el precio. `Math.round(0.35 * 1290)` da 451 porque 0.35 * 1290 vale
// 451.49999999999994; el importe correcto es 451,5 → 452 (mitad hacia arriba).

/**
 * Importe de una línea: `qty * price` redondeado a pesos, mitad hacia arriba.
 * `qty` admite hasta 3 decimales; `price` es un entero de pesos >= 0.
 */
export function lineTotal(qty: number, price: number): number {
  const milli = Math.round(qty * 1000)
  const gross = milli * price
  if (
    !Number.isSafeInteger(milli) || milli < 0 ||
    !Number.isSafeInteger(price) || price < 0 ||
    !Number.isSafeInteger(gross) || gross > Number.MAX_SAFE_INTEGER - 500
  ) {
    throw new Error('Importe fuera de rango')
  }
  const t = gross + 500
  return (t - (t % 1000)) / 1000
}

/**
 * Para la pantalla: igual que `lineTotal`, pero una cantidad o un precio
 * inválidos (campo vacío, negativo, NaN mientras se escribe) dan 0 en vez de
 * lanzar y romper el render. El servidor rechaza la operación al cobrar.
 */
export function lineTotalOrZero(qty: number, price: number): number {
  try {
    return lineTotal(qty, price)
  } catch {
    return 0
  }
}
```
- `lib/pos.ts`: agrega bajo la línea 2 (`import { validateRut } from './rut.ts';`) la línea `import { lineTotal } from './money.ts';` y, en la rama `a.type==='sale'` (línea 193), reemplaza la subcadena exacta `subtotal:Math.round(q*p.price)}` por `subtotal:lineTotal(q,p.price)}`.
- `lib/advanced.ts`: agrega bajo la línea 1 (`import type {State,Session,Sale} from './pos';`) la línea `import {lineTotal} from './money.ts';` y, en la rama `purchase` (línea 22), reemplaza la subcadena exacta `total:Math.round(qty*cost)}` por `total:lineTotal(qty,cost)}`.
- `app/page.tsx`: agrega bajo la línea 5 (`import {netSale,supplierBalance} from '../lib/advanced';`) la línea `import {lineTotalOrZero} from '../lib/money';` y haz estos tres reemplazos exactos (cada subcadena aparece una sola vez):
  - `n+Math.round(l.qty*(data.state.products.find(p=>p.id===l.id)?.price||0))` → `n+lineTotalOrZero(l.qty,data.state.products.find(p=>p.id===l.id)?.price||0)` (línea 20, el total que se usa al cobrar con pago combinado);
  - `a+Math.round(l.qty*(s.products.find(p=>p.id===l.id)?.price||0))` → `a+lineTotalOrZero(l.qty,s.products.find(p=>p.id===l.id)?.price||0)` (línea 45, el subtotal del carrito);
  - `{money(Math.round(p.price*l.qty))}` → `{money(lineTotalOrZero(l.qty,p.price))}` (línea 53, el importe de cada línea del carrito).
- `components/operations.tsx`: agrega bajo la línea 5 (`import {netSale,tenders,supplierBalance,lineRefund} from '../lib/advanced';`) la línea `import {lineTotalOrZero} from '../lib/money';` y reemplaza la subcadena exacta `n+Math.round(l.qty*l.cost),0)` por `n+lineTotalOrZero(l.qty,l.cost),0)` (línea 29, el total de la orden de compra).
- `tests/money.test.mjs` (nuevo), completo. La referencia es una implementación independiente con `BigInt`; los esperados literales de la tabla se calcularon con ella (`(milésimas × precio + 500) / 1000` entero).

```js
// Tarea 4 de fix-pos-datos: el importe de una línea se calcula en enteros.
// `Math.round(qty * price)` con coma flotante cobra $1 de menos en casos como
// 0,35 kg x $1.290 (451,5 se calcula como 451,49999999999994 y da 451).

import test from 'node:test'
import assert from 'node:assert/strict'
import { lineTotal, lineTotalOrZero } from '../lib/money.ts'
import { seed, act } from '../lib/pos.ts'
import { upgrade } from '../lib/advanced.ts'

// Referencia independiente: BigInt, mitad hacia arriba, cantidad en milésimas.
const referencia = (milli, price) => Number((BigInt(milli) * BigInt(price) + 500n) / 1000n)

test('lineTotal: tabla de casos con mitad hacia arriba', () => {
  const casos = [
    // [cantidad, precio, esperado]
    [1, 1590, 1590],
    [2, 1590, 3180],
    [0.125, 1590, 199],     // 198,75
    [0.35, 1290, 452],      // 451,5 (float daba 451)
    [1.15, 1590, 1829],     // 1828,5 (float daba 1828)
    [2.05, 1590, 3260],     // 3259,5 (float daba 3259)
    [4.35, 1590, 6917],     // 6916,5 (float daba 6916)
    [1.001, 500, 501],      // 500,5 (float daba 500)
    [0.145, 100, 15],       // 14,5 (float daba 14)
    [0.001, 499, 0],        // 0,499 -> 0
    [0.001, 500, 1],        // 0,5 -> 1
    [0.001, 1, 0],
    [99999, 1, 99999],
    [99999.999, 1590, 158_999_998], // 158.999.998,41
    [0.5, 1, 1],            // 0,5 -> 1
    [0, 1590, 0],
  ]
  for (const [qty, price, esperado] of casos) {
    const milli = Math.round(qty * 1000)
    // el esperado literal de la tabla debe coincidir con la referencia BigInt
    assert.equal(referencia(milli, price), lineTotal(qty, price), `ref vs lineTotal ${qty} x ${price}`)
    assert.equal(lineTotal(qty, price), esperado, `${qty} x ${price}`)
  }
})

test('lineTotal coincide con la referencia BigInt en un barrido amplio', () => {
  const precios = [1, 5, 10, 50, 100, 250, 500, 990, 1000, 1190, 1290, 1590, 1890, 2290, 2490, 3490, 3990, 4990]
  for (let milli = 0; milli <= 100_000; milli += 1) {
    const qty = milli / 1000
    for (const price of precios) {
      assert.equal(lineTotal(qty, price), referencia(milli, price), `${qty} x ${price}`)
    }
  }
})

test('lineTotal rechaza entradas fuera de rango o no enteras', () => {
  assert.throws(() => lineTotal(1, 1.5), /fuera de rango/)
  assert.throws(() => lineTotal(1, -1), /fuera de rango/)
  assert.throws(() => lineTotal(-1, 100), /fuera de rango/)
  assert.throws(() => lineTotal(NaN, 100), /fuera de rango/)
  assert.throws(() => lineTotal(Infinity, 100), /fuera de rango/)
  assert.throws(() => lineTotal(99999, Number.MAX_SAFE_INTEGER), /fuera de rango/)
})

test('lineTotalOrZero (para la pantalla) nunca lanza: lo inválido da 0 y lo válido igual que lineTotal', () => {
  assert.equal(lineTotalOrZero(1.15, 1590), 1829)
  assert.equal(lineTotalOrZero(NaN, 1590), 0)
  assert.equal(lineTotalOrZero(-2, 1590), 0)
  assert.equal(lineTotalOrZero(Infinity, 1590), 0)
  assert.equal(lineTotalOrZero(1, NaN), 0)
  assert.equal(lineTotalOrZero(1, 12.5), 0)
})

function nuevaCaja() {
  let s = upgrade(seed())
  const call = (a) => { const next = structuredClone(s); act(next, { requestId: crypto.randomUUID(), ...a }); s = next }
  call({ type: 'open', opening: 0 })
  return { get s() { return s }, call }
}

test('venta de 1,15 kg de arroz ($1.590) cobra $1.829 y el pago exacto cierra', () => {
  const caja = nuevaCaja()
  const arroz = caja.s.products[0]
  assert.equal(arroz.price, 1590)
  caja.call({ type: 'sale', lines: [{ id: arroz.id, qty: 1.15 }], method: 'cash', received: 1829 })
  const venta = caja.s.sales[0]
  assert.equal(venta.lines[0].subtotal, 1829)
  assert.equal(venta.subtotal, 1829)
  assert.equal(venta.total, 1829)
  assert.equal(venta.change, 0)
})

test('venta combinada de 0,35 kg a $1.290: los pagos deben sumar $452', () => {
  const caja = nuevaCaja()
  const azucar = caja.s.products.find((p) => p.price === 1290)
  caja.call({
    type: 'sale',
    lines: [{ id: azucar.id, qty: 0.35 }],
    method: 'mixed',
    tenders: [{ method: 'cash', amount: 400 }, { method: 'card', amount: 52 }],
  })
  assert.equal(caja.s.sales[0].total, 452)
  assert.throws(
    () => caja.call({
      type: 'sale',
      lines: [{ id: azucar.id, qty: 0.35 }],
      method: 'mixed',
      tenders: [{ method: 'cash', amount: 400 }, { method: 'card', amount: 51 }],
    }),
    /sumar el total exacto/,
  )
})

test('compra de 0,35 unidades a costo $1.290 totaliza $452', () => {
  const caja = nuevaCaja()
  const producto = caja.s.products[0]
  caja.call({ type: 'supplier', name: 'Proveedor de prueba', rut: '' })
  caja.call({
    type: 'purchase',
    supplier: caja.s.suppliers[0].id,
    reference: 'OC-REDONDEO',
    lines: [{ id: producto.id, qty: 0.35, cost: 1290 }],
  })
  assert.equal(caja.s.purchases[0].lines[0].total, 452)
  assert.equal(caja.s.purchases[0].total, 452)
})
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-pos-datos 4 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/money.test.mjs'`
- Verde: `bash $S/verificar.sh fix-pos-datos 4 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/money.test.mjs && node --experimental-strip-types tests/pos.test.mjs && node --experimental-strip-types tests/advanced.test.mjs && node --experimental-strip-types tests/recovery.test.mjs && node node_modules/typescript/bin/tsc --noEmit && env -u DATABASE_URL ODOO_BASE_URL=https://odoo.example.com NEXT_TELEMETRY_DISABLED=1 pnpm run build'`
- Salida esperada: rojo con `ERR_MODULE_NOT_FOUND` de `lib/money.ts` (con el módulo presente y sin tocar `pos.ts`, fallan los 3 tests de venta y compra); verde con `# pass 7` (al menos) y `# fail 0` en `money.test.mjs`, `pos.test.mjs` y `advanced.test.mjs` imprimen su `PASS`/salen 0 (el total de `0.125 × 1590` sigue en 199), `tsc` sin salida y `next build` con la tabla de rutas y salida 0.

Criterios de aceptación: ningún test existente cambia; `grep -rnF 'Math.round(q*p.price)' lib` y `grep -rnF 'Math.round(qty*cost)' lib` no devuelven nada (comprobado hoy: cada subcadena aparece una sola vez, en la línea que se reemplaza, y no hay comentarios que las contengan); `grep -rnF 'Math.round(p.price*l.qty)' app`, `grep -rnF 'Math.round(l.qty*l.cost)' components` y `grep -rnF 'Math.round(l.qty*(' app` no devuelven nada (idem); `eslint` limpio sobre `lib/money.ts` y `tests/money.test.mjs` (los demás archivos de la tarea ya tenían avisos de `no-explicit-any` antes y no se lintean).

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh fix-pos-datos final 'unset DATABASE_URL ODOO_BASE_URL; for f in tests/*.test.mjs tests/odoo/*.test.mjs tests/integration/*.test.mjs; do node --experimental-strip-types "$f" || exit 1; done && node node_modules/typescript/bin/tsc --noEmit'
bash $S/verificar.sh fix-pos-datos final 'node node_modules/eslint/bin/eslint.js lib/money.ts lib/odoo/sync.ts lib/odoo/stock.ts tests/money.test.mjs tests/odoo/safe-log-pii.test.mjs tests/odoo/stock-idempotencia.test.mjs tests/odoo/stock-decimales.test.mjs'
bash $S/verificar.sh fix-pos-datos final 'unset DATABASE_URL; ODOO_BASE_URL=https://odoo.example.com NEXT_TELEMETRY_DISABLED=1 pnpm run build'
bash $S/verificar.sh fix-pos-datos final 'red-team-fuzzer .'
bash $S/verificar.sh fix-pos-datos final 'universal-pattern-detector --with-semgrep .'
```

Los cinco tienen que salir 0. `git status --short` limpio salvo `.next/`, `node_modules/` y `.sites-runtime/` (ignorados por git) y los archivos de `.superpowers/minimax/fix-pos-datos/` (no se commitean).

## Verificación manual en Odoo (solo se comprueba allá; la hace el dueño)

1. **`stock.move.name`:** tras una venta de prueba, comprobar que el movimiento creado tiene `name = <requestId>-stock-<i>` y que sincronizar la misma venta otra vez no crea un segundo movimiento. Si Odoo reescribe `name`, la idempotencia del stock no funciona y hay que buscar por otro campo (p. ej. `origin`).
2. **Precisión decimal:** el POS envía 3 decimales (`0,125`). Odoo redondea `product_uom_qty` con la precisión «Product Unit of Measure» (por defecto 2 decimales): ajustarla a 3 en Ajustes → Técnico → Precisión decimal, y la unidad de medida de los productos por kilo a «kg» (`lib/odoo/products.ts` no envía `uom_id`; hoy quedan en «Unidad(es)»).
3. **`stock.picking.reference`:** el POS lo envía al crear el picking (`stock.ts:129`); confirmar si ese campo existe en el tenant (si no, Odoo lo ignora o avisa; no afecta la idempotencia, que ya no depende de él).
4. Tras desplegar, buscar en Odoo `stock.move` con el mismo `name` repetido (`<requestId>-stock-<i>`) creados por el barrido anterior al arreglo, y conciliarlos a mano.

## Fuera de alcance

- **Minimizar `GET /api/pos` (punto 6 del Diagnóstico).** La pantalla usa todos los campos personales y los exportables se arman en el navegador con el estado completo; reducir la respuesta exige rediseñar la identidad por cajero (hoy hay un Bearer compartido, `middleware.ts`) y cargar clientes y proveedores bajo demanda por pestaña. El acceso ya queda registrado sin copiar datos (`lib/auditoria.ts`). Es un carril propio con decisión de producto.
- **Nombres de clientes y proveedores en `safeLog`:** no tienen forma reconocible; el riesgo residual es que un mensaje de Odoo que cite un nombre propio llegue a `lastError` o a los logs.
- **Prorrateo de devoluciones** (`lib/advanced.ts:10`, `Math.round(budget*qty/l.qty)` y `Math.round(after*total/subtotal)`): usa float y puede diferir $1 entre la suma de devoluciones parciales y el total; corregirlo exige fijar la política de reparto (línea vs total) y tocar `tests/advanced.test.mjs`. **Costo promedio ponderado** (`advanced.ts:23`): float, pero es una estimación de costo, no un importe cobrado.
- **Pago con tarjeta no se envía a Odoo** (`card` no está en `toPaymentMethod`, `sync.ts:72-75`) y el fiado tampoco (`sync.ts:165-166`): decisión contable pendiente.
- **Pérdida de respuesta en `stock.move/create`:** si Odoo guarda el movimiento y la respuesta se pierde, el código limpia el picking recién creado (`stock.ts:154-159`); con el movimiento ya guardado el `unlink` podría fallar o dejar el movimiento sin picking. Caso raro, depende del comportamiento real de Odoo; se prueba en la verificación manual 1.
- **Validar el RUT de proveedores** (`lib/advanced.ts:21`) y cambiar reglas de `validateRut`.
- **`ci.yml` no corre `tests/integration/`** y `package.json` no tiene script `test`: los toca el worktree hermano (`wt-hefesto-pos`).
- `push`, PR, merge y despliegue.

PLAN_LISTO
