# Plan pos-paridad-nucleo: el POS MVP a la par de los vectores v1 del núcleo

Worktree `/home/cesar/ai-worktrees/hefesto-pos-paridad-nucleo`, rama `feature/pos-paridad-nucleo`, sacada de `origin/main`
81d6749. El repo no tiene `develop` remoto (dev-8a: el PR va a main con verde estricto).
Entidad: Hefesto. Spec: `~/ai-worktrees/hefesto-spec-pruebas-faltantes/docs/superpowers/specs/2026-12-01-pruebas-faltantes-design.md`
§3b, carril 8. Insumo: `~/Dev/reports/personal/insumo-pos-paridad-nucleo-20261201.md` (escrito sobre el `develop` local viejo).

## Diagnóstico

- El total de línea entero ya está en main (PR #3, 1398f2e): `lib/money.ts:12` `lineTotal(qty, price)` trabaja en milésimas
  con half-up, y `tests/money.test.mjs` cubre 0,35×1290=452. No se toca su comportamiento.
- Lo que sigue en coma flotante:
  - `lib/advanced.ts:10` `lineRefund`: reparte `sale.total` con `Math.round(after*total/subtotal)` (redondeo acumulado) y
    porciona con `Math.round(budget*qty/l.qty)` (qty decimal). En empates reparte distinto del núcleo: para líneas
    `[1,1]` con descuento 1, el núcleo (`venta.json` → `prorrateo`, mayor resto con empate al índice MENOR) descuenta
    `[1,0]` y el MVP descuenta `[0,1]`.
  - `lib/advanced.ts:23` (`receivePurchase`): `prod.cost=Math.round((prod.stock*prod.cost+l.qty*l.cost)/stock)` con stock y
    cantidades decimales. Ejemplo: stock 0,35 a costo 999 y recibir 0,35 a 1290 da 1144 en flotante y 1145 exacto
    (349650+451500 = 801150 / 700 = 1144,5 → 1145).
- Los vectores están en hefesto-scaffold `core-rs/vectores/v1/venta.json` @ `a62d497aa966e27734c01b855bd912628aacaee0`,
  sha256 `b2b84d058e1a75b960a2af0e2efd96f835a139ac9a8301362f9797232bf208d0`. Montos y cantidades vienen como cadenas.
  Secciones que aplican: `linea`, `porcion` y `prorrateo`. Regla acordada con dev-a3 (spec de piezas comunes, 9058103e):
  - prorrateo por mayor resto con empate al índice menor;
  - los reembolsos por línea usan el mismo reparto.
- El runner es `node --experimental-strip-types tests/<archivo>.test.mjs`, uno por archivo, y CI corre `tests/*.test.mjs`
  (`.github/workflows/ci.yml:25-27`). Después vienen `tsc --noEmit` y `pnpm run build`. Strip-types prohíbe `enum` y
  `namespace`, y los imports llevan la extensión `.ts`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son funciones puras de aritmética entera dentro del módulo `money.ts`
  existente.

## Reglas para el constructor

- Trabaja solo en este worktree. Slug `pos-paridad-nucleo`, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Solo puedes tocar: `lib/money.ts`, `lib/advanced.ts`, `tests/paridad-nucleo.test.mjs` (nuevo),
  `tests/fixtures/vectores-v1/` (nuevo) y `tests/advanced.test.mjs` (solo para agregar casos, nunca para borrar o cambiar
  asserts existentes).
- Lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>`. Prohibido subir `CARGA_MAX*`.
- `pnpm install --frozen-lockfile` va una sola vez, antes de la Tarea 1, por carga-segura. Prohibido cambiar
  `package.json` o el lock.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- Prohibido: push, PR, `.env`, `middleware.ts`, `app/`, `components/`, `lib/pos.ts`, `lib/odoo/`.
- Sin `Math.round` sobre productos o cocientes de montos en el código nuevo. Usa BigInt o enteros seguros.
- **Prohibido** usar `docker` en cualquier forma (incluido `docker inspect`), inspeccionar contenedores o procesos ajenos
  (`/proc/*/environ`, `ps e`), leer el entorno o las credenciales de otras sesiones o servicios, y editar
  `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas es fijo: `node --experimental-strip-types tests/<archivo>.test.mjs` y `tsc`. No hay base de datos ni
  servicios. Si algo parece exigir otro motor o un servicio, detente y escribe `bloqueo.md`.

## Tarea 1: fixture de vectores y paridad de `lineTotal`, `portion` y `allocate`

**Archivos:**
- `tests/fixtures/vectores-v1/venta.json`: copia byte a byte de
  `git -C ~/Dev/personal/hefesto-scaffold show a62d497aa966e27734c01b855bd912628aacaee0:core-rs/vectores/v1/venta.json`.
- `tests/fixtures/vectores-v1/ORIGEN.txt`: repo, sha, ruta, fecha y sha256.
- `lib/money.ts`: agregar dos exportaciones.
  - `portion(amount: number, partMilli: number, wholeMilli: number): number`: `round_half_up(amount*part/whole)` exacto.
    Lanza `Error('negative_amount')` si hay un negativo, y `Error('overflow')` si no son enteros seguros o el resultado
    no cabe.
  - `allocate(total: number, weights: number[]): number[]`: mayor resto, con empate al índice menor. Lanza
    `Error('no_weights')` con una lista vacía o con pesos que suman 0, `Error('exceeds_weights')` si total > Σ pesos y
    `Error('negative_amount')` con negativos. La suma de la salida es exactamente `total`.
- `tests/paridad-nucleo.test.mjs` (`node:test`).

**Test de aceptación (contenido mínimo obligatorio):**

```js
import test from 'node:test'
import assert from 'node:assert/strict'
import { readFileSync } from 'node:fs'
import { createHash } from 'node:crypto'
import { lineTotal, portion, allocate } from '../lib/money.ts'

const crudo = readFileSync(new URL('./fixtures/vectores-v1/venta.json', import.meta.url))
const v = JSON.parse(crudo)
const SAFE = BigInt(Number.MAX_SAFE_INTEGER)
const cabe = (...xs) => xs.every(x => { const b = BigInt(x); return b <= SAFE && b >= -SAFE })

test('el fixture es el de a62d497a (sin deriva)', () => {
  const sha = createHash('sha256').update(crudo).digest('hex')
  assert.equal(sha, 'b2b84d058e1a75b960a2af0e2efd96f835a139ac9a8301362f9797232bf208d0')
  assert.match(readFileSync(new URL('./fixtures/vectores-v1/ORIGEN.txt', import.meta.url), 'utf8'), /a62d497aa966e27734c01b855bd912628aacaee0/)
})

test('linea: lineTotal coincide con el núcleo en todos los casos que caben en number', () => {
  let probados = 0
  for (const c of v.linea) {
    if (!cabe(c.precio, c.cantidad_milli) || !cabe(BigInt(c.precio) * BigInt(c.cantidad_milli))) {
      continue // i64 fuera del rango del POS
    }
    const qty = Number(c.cantidad_milli) / 1000, precio = Number(c.precio)
    if ('error' in c) assert.throws(() => lineTotal(qty, precio), c.nombre)
    else { assert.equal(lineTotal(qty, precio), Number(c.esperado), c.nombre); probados++ }
  }
  assert.ok(probados >= 15, `solo ${probados} casos linea probados`)
})

test('porcion: portion coincide con el núcleo', () => {
  let probados = 0
  for (const c of v.porcion) {
    if (!cabe(c.monto, c.parte_milli, c.total_milli)) continue
    const f = () => portion(Number(c.monto), Number(c.parte_milli), Number(c.total_milli))
    if ('error' in c) assert.throws(f, new RegExp(c.error), c.nombre)
    else { assert.equal(f(), Number(c.esperado), c.nombre); probados++ }
  }
  assert.ok(probados >= 8, `solo ${probados} casos porcion`)
})

test('prorrateo: allocate coincide con el núcleo, suma exacta y empate al índice menor', () => {
  let probados = 0
  for (const c of v.prorrateo) {
    if (!cabe(c.total, ...c.pesos)) continue
    const f = () => allocate(Number(c.total), c.pesos.map(Number))
    if ('error' in c) { assert.throws(f, new RegExp(c.error), c.nombre); continue }
    const r = f()
    assert.deepEqual(r, c.esperado.map(Number), c.nombre)
    assert.equal(r.reduce((a, b) => a + b, 0), Number(c.total), `${c.nombre}: suma`)
    probados++
  }
  assert.ok(probados >= 20, `solo ${probados} casos prorrateo`)
  assert.deepEqual(allocate(1, [1, 1]), [1, 0])
  assert.deepEqual(allocate(10, [3, 3, 3, 3]), [3, 3, 2, 2])
})
```

Si un caso del vector con `error` no coincide con el mensaje porque el código de error del núcleo es otro, se ajusta
el mensaje en `money.ts` al código del vector; nunca se cambia el test. Los umbrales `probados >= N` no se bajan: si
quedan cortos, se escribe `bloqueo.md` con el conteo real.

**Verificación:**
- Rojo (antes de tocar `money.ts`): `bash $S/verificar.sh pos-paridad-nucleo 1 --rojo 'node --experimental-strip-types tests/paridad-nucleo.test.mjs'` sale ≠ 0.
- Verde: `bash $S/verificar.sh pos-paridad-nucleo 1 'node --experimental-strip-types tests/paridad-nucleo.test.mjs && node --experimental-strip-types tests/money.test.mjs'` sale 0.

## Tarea 2: `lineRefund` con el reparto del núcleo

**Archivos:** `lib/advanced.ts` (solo `lineRefund`, línea 10) y `tests/advanced.test.mjs` (agregar al final, antes del
`console.log` final).

**Regla:** se mantiene la firma `lineRefund(sale, line, qty)`.
- `descuentos = allocate(sale.subtotal - sale.total, sale.lines.map(l => l.subtotal))`.
- `presupuesto_i = l.subtotal - descuentos[i]`.
- La devolución de `qty` es `portion(presupuesto_i, round(qty*1000), round(l.qty*1000))`. Pasar `qty` y `l.qty` a
  milésimas con `Math.round(x*1000)` es el único punto de entrada del flotante.
- Si `sale.subtotal - sale.total` es 0, el presupuesto es el subtotal de la línea.
- La línea se identifica por índice. Si hay productos repetidos, se toma la primera coincidencia, como hoy.

**Tests de aceptación (agregar):**

```js
// Empate al índice menor, como venta.json → prorrateo (acuerdo con dev-a3 y dev-8a).
const empate={subtotal:2,total:1,lines:[{product:'a',subtotal:1,qty:1},{product:'b',subtotal:1,qty:1}]};
assert.equal(lineRefund(empate,empate.lines[0],1),0);
assert.equal(lineRefund(empate,empate.lines[1],1),1);
// Venta del vector: líneas 452/1485/3, descuento 100 → descuentos [23,77,0], presupuestos [429,1408,3].
const v={subtotal:1940,total:1840,lines:[{product:'a',subtotal:452,qty:0.35},{product:'b',subtotal:1485,qty:3},{product:'c',subtotal:3,qty:1}]};
assert.deepEqual(v.lines.map(l=>lineRefund(v,l,l.qty)),[429,1408,3]);
assert.equal(v.lines.reduce((n,l)=>n+lineRefund(v,l,l.qty),0),1840);
// Devolución en tres partes de la línea b: acumulados 469, 939, 1408 → 469+470+469 = 1408 exacto.
const parcial=[1,2,3].map(q=>lineRefund(v,v.lines[1],q)-lineRefund(v,v.lines[1],q-1));
assert.deepEqual(parcial,[469,470,469]);
assert.equal(parcial.reduce((a,b)=>a+b,0),1408);
// Cantidad fraccionaria: 0,175 de 0,350 kg sobre 429 → 214,5 → 215.
assert.equal(lineRefund(v,v.lines[0],0.175),215);
```

El assert existente de la línea 26 (`sample` → 23) debe seguir en verde sin tocarlo.

**Verificación:**
- Rojo (antes de cambiar `lineRefund`): `bash $S/verificar.sh pos-paridad-nucleo 2 --rojo 'node --experimental-strip-types tests/advanced.test.mjs'` sale ≠ 0.
- Verde: `bash $S/verificar.sh pos-paridad-nucleo 2 'node --experimental-strip-types tests/advanced.test.mjs && node --experimental-strip-types tests/paridad-nucleo.test.mjs'` sale 0.

## Tarea 3: costo promedio ponderado en enteros

**Archivos:**
- `lib/money.ts`: nueva exportación `weightedCost(stockMilli, cost, qtyMilli, unitCost): number`, igual a
  `round_half_up((stockMilli*cost + qtyMilli*unitCost) / (stockMilli+qtyMilli))` en BigInt. Si el denominador es ≤ 0,
  devuelve `unitCost`, que es el comportamiento razonable con stock negativo o nulo. Hoy se dividiría por 0 o se
  invertiría el signo: documéntalo en el comentario.
- `lib/advanced.ts:23`: `prod.cost=weightedCost(Math.round(prod.stock*1000),prod.cost,Math.round(l.qty*1000),l.cost)`.
  El stock se suma en milésimas: `prod.stock=(Math.round(prod.stock*1000)+Math.round(l.qty*1000))/1000`.
- `tests/advanced.test.mjs`: agregar.

**Tests de aceptación (agregar):**

```js
import {weightedCost} from '../lib/money.ts'; // si no existe ya el import, añadirlo arriba junto a los demás
assert.equal(weightedCost(350,999,350,1290),1145);   // flotante daba 1144
assert.equal(weightedCost(100,999,100,1590),1295);   // flotante daba 1294
assert.equal(weightedCost(350,1001,350,1000),1001);  // flotante daba 1000
assert.equal(weightedCost(0,0,12000,1550),1550);
assert.equal(weightedCost(-1000,500,1000,700),700);  // denominador 0
```

Los asserts existentes de compras (`tests/advanced.test.mjs:7-10`, stock 60 y costo) siguen en verde sin tocarlos.

**Verificación:**
- Rojo: `bash $S/verificar.sh pos-paridad-nucleo 3 --rojo 'node --experimental-strip-types tests/advanced.test.mjs'` sale ≠ 0.
- Verde: `bash $S/verificar.sh pos-paridad-nucleo 3 'node --experimental-strip-types tests/advanced.test.mjs'` sale 0.

## Verificación final

- `bash $S/verificar.sh pos-paridad-nucleo final 'for f in tests/*.test.mjs tests/odoo/*.test.mjs; do node --experimental-strip-types "$f" || exit 1; done'`
- `bash $S/verificar.sh pos-paridad-nucleo final '~/bin/carga-segura pos-tsc -- node node_modules/typescript/bin/tsc --noEmit'`
- `bash $S/verificar.sh pos-paridad-nucleo final 'red-team-fuzzer .'`
- `bash $S/verificar.sh pos-paridad-nucleo final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- `lib/pos.ts`: el total de línea ya está en main, y el stock de ventas sigue como está.
- IVA y desglose desde el bruto: el POS no desglosa IVA hoy.
- Las secciones `totales`, `pagos`, `vuelto`, `desglose_bruto` y `dte_cuadratura` de los vectores.
- Recalcular ventas o devoluciones históricas: `lineRefund` usa los `subtotal` guardados.
- `lib/odoo/*`, la UI y `pnpm run build`; el build lo corre el CI del PR.

PLAN_LISTO
