# Insumo: paridad del POS MVP con el núcleo (lane `pos-paridad-nucleo`)

Fecha 2026-12-01. Solo lectura. Refs: hefesto-pos `develop` = a3a7ef2; `bugfix/strix-hefesto-pos-2026-10-20` = 0766f32;
scaffold `origin/develop` = a62d497a (vectores v1 leídos de ese sha).

## 1. Ramas, diferencias y runner

- `develop` (a3a7ef2) es ancestro directo de `bugfix/strix-*` (merge-base = a3a7ef2). La rama strix lleva 3 commits más:
  7eced9c (`middleware.ts`, `tests/middleware.test.mjs`, SECURITY.md), adc589c (`app/api/pos/route.ts`, `lib/auditoria.ts`,
  `lib/ip.ts`, `middleware.ts`, tests de auditoría e integración) y 0766f32 (`.gitignore`).
- **`lib/pos.ts` y `lib/advanced.ts` son byte a byte idénticos en ambas ramas** (`cmp` sin diferencias; 195 y 29 líneas).
  Un commit que solo toque `lib/montos.ts`, `lib/pos.ts`, `lib/advanced.ts` y `tests/` se aplica con `git cherry-pick` limpio
  sobre strix. Evitar tocar `middleware.ts`, `route.ts` y SECURITY.md en esos commits.
- Dato del checkout actual: HEAD está en la rama strix (la raíz compartida). Planificar en worktree desde `origin/develop`
  (CLAUDE.md del repo §3). `origin/develop` no existe como remota (`git branch -r` no lista develop): `develop` es solo local.
  Hay que verificarlo/publicarlo antes de abrir PR (riesgo de proceso).
- Runner: sin tsx ni build. `package.json` no tiene script `test` (solo dev, build, start, lint, db:generate). CI
  (`.github/workflows/ci.yml:25-27`) corre `for f in tests/*.test.mjs tests/odoo/*.test.mjs; do node --experimental-strip-types "$f"; done`,
  luego `tsc --noEmit` y `pnpm run build`. Node 22.23.4 local (engines >=22.13).
- Los tests actuales **no usan `node:test`**: son scripts con `node:assert/strict` que importan `../lib/pos.ts`
  (`tests/pos.test.mjs:2`, `advanced.test.mjs:2-3`, `recovery.test.mjs:2-3`). `node:test` también corre con el mismo comando
  (`node --experimental-strip-types tests/montos.test.mjs`).
- Restricciones de strip-types: sin `enum`/`namespace`, imports con extensión `.ts`; `lib/montos.ts` debe ser autocontenido.
  Nota: CI solo toca `tests/*.test.mjs`, así que el fixture JSON va en `tests/fixtures/` (no se ejecuta como test).
- Ya existe un caso con fracción: `tests/pos.test.mjs:22` `0,125 × 1590 → 199` y hoy pasa (198,75 es inequívoco en flotante).

## 2. Cálculos de dinero en `lib/*.ts` (develop; el código está minificado en pocas líneas)

Aritmética flotante (Math.round sobre producto/cociente de números con decimales) marcada con [F]; entera pura con [E].

| Operación | Sitio | Estado |
|---|---|---|
| Total de línea | `pos.ts:188` `subtotal:Math.round(q*p.price)`, q decimal | [F] **el defecto** (451,49999 → 451) |
| Subtotal / descuento / total | `pos.ts:188` `reduce(v+l.subtotal)`, `amount()` (`pos.ts:174`, exige entero seguro), `total=subtotal-discount` | [E] |
| Pagos mixtos, vuelto | `pos.ts:188` suma de tenders `===total`; `change:received-total` | [E] |
| Efectivo esperado de caja | `pos.ts:176` `expected` (apertura + efectivo − devoluciones efectivo + abonos + ajustes) | [E] |
| Saldo cliente fiado | `pos.ts:175` `balance`, `advanced.ts:5` `netSale` | [E] |
| Stock (cantidades) | `pos.ts:188,189,190` `Math.round((stock-qty)*1000)/1000`; `advanced.ts:20,23` | [F] (cantidad, no dinero; redondeo a milésima) |
| Validación de 3 decimales | `pos.ts:188,190`, `advanced.ts:13,20` `Math.abs(q*1000-Math.round(q*1000))<.00001` | [F] tolerancia |
| Espera (hold) | `advanced.ts:25` guarda `{id,qty}` y `discount` (`cash()`); no calcula montos | [E] (solo `quantity()` decimal) |
| Prorrateo de devolución | `advanced.ts:10` `lineRefund`: `Math.round(after*total/subtotal)-Math.round(before*total/subtotal)` y `Math.round(budget*qty/l.qty)` | [F] (división flotante, qty decimal) |
| Total de devolución | `advanced.ts:27` `lineRefund(..,round((qty+prev)*1000)/1000)-lineRefund(..,prev)` | [F] (qty acumulada decimal) |
| Chequeo "no más de lo pendiente" | `advanced.ts:27` `Math.round((qty+prev)*1000)<=Math.round(l.qty*1000)` | [E] sobre milésimas (ya es el patrón correcto) |
| Total de línea de compra | `advanced.ts:22` `Math.round(qty*cost)` | [F] |
| Costo promedio ponderado | `advanced.ts:23` `prod.cost=Math.round((prod.stock*prod.cost+l.qty*l.cost)/stock)` | [F] (stock/qty decimales) |
| IVA / neto | **no existe** en el POS: los precios son brutos y no se desglosa nada | sin cálculo |

## 3. Forma de los vectores v1 (sha a62d497a, `core-rs/vectores/v1/`)

Convención común: **montos en CLP enteros y cantidades en milésimas, siempre como cadenas decimales** (hasta i64:
hay casos con 9223372036854775807 y 9007199254740992 que no caben en `number` seguro), tasas en puntos básicos
(`rate_bps`, 1900 = 19 %). Redondeo: **half-up en enteros** (el punto medio se aleja de cero).

**`iva.json`** (`schema hefesto.vectores/v1`, `suite iva`, 75 casos): `{id, fn, in, out}`.
- `from_net` (42): `in {net, rate_bps}` → `out {net, vat, total}`. Ej. `{"net":"3","rate_bps":1900}` → vat 1, total 4;
  `{"net":"8403"}` → vat 1597, total 10000.
- `from_gross` (33): `in {total, rate_bps}` → `out {net, vat, total}`. Ej. `{"total":"10000"}` → net 8403, vat 1597;
  `{"total":"119"}` → net 100, vat 19. Regla (`Iva.php:36-38`): `net = round_half_up(total×10000/(10000+rate))`, **`vat = total − net`**.

**`sale.json`** (77 casos): `breakdown_from_gross_lines` (27) `in {line_totals[], rate_bps}` → `{net,vat,total}`;
`allocate` (50) `in {total, weights[]}` → `out [..]` (reparto por mayor resto, empate: índice menor).
- Ej. `["8620","19900","200"]` @1900 → net 24134, vat 4586, total 28720 (política: sumar brutos y desglosar UNA vez).
- Ej. `allocate {"total":"10","weights":["3","3","3","3"]}` → `["3","3","2","2"]`.

**`venta.json`** (`version 1`, sin `cases`; secciones con `nombre`, entradas y `esperado`/`error`):
`linea` (25; 20 con `esperado`, el resto `error` overflow/negative_amount), `totales` (14), `pagos` (12), `vuelto` (8),
`prorrateo` (40), `porcion` (14), `desglose_bruto` (11), `dte_cuadratura` (62). `linea` trae además `js_ingenuo` (lo que da el JS flotante).
- `linea`: `{precio:"1290", cantidad_milli:"350", esperado:"452", js_ingenuo:"451"}`;
  `{precio:"15", cantidad_milli:"4100", esperado:"62", js_ingenuo:"61"}`; `{precio:"1000", cantidad_milli:"500", esperado:"500"}`.
- `vuelto`: `{total:"1840", recibido:"2000", esperado:"160"}`; `{recibido:"1839"}` → `error:"insufficient_payment"`.
- `porcion`: `{monto:"1000", parte_milli:"2000", total_milli:"3000", esperado:"667"}`.

**Verificación propia (Python, exacta):** la regla D1 `(cant_milli×precio×2+1000)/2000` reproduce los 20 casos `linea` con
`esperado` (0 discrepancias). Los 7 casos donde `js_ingenuo` difiere de `esperado`: 4 son los empates .5 (0,35×1290; 15×4,1; 25×0,58;
30×2,05) y 3 son de rango i64. `porcion` = `round_half_up(monto×parte/total)` coincide.

**Mapeo POS ↔ vectores**
- `linea` ↔ `pos.ts:188` subtotal de línea y `advanced.ts:22` total de compra (misma fórmula, otro precio).
- `totales` ↔ subtotal/descuento/total (`pos.ts:188`; ojo: el vector admite total 0, el POS exige `total>0`; la política es del POS).
- `pagos`, `vuelto` ↔ `pos.ts:188` (pagos que suman el total exacto; `received>=total`).
- `porcion` ↔ `advanced.ts:10` paso `budget*qty/l.qty` (usar `portion(budget, qtyMilli, lineQtyMilli)`).
- `prorrateo` / `allocate` ↔ prorrateo del descuento en `lineRefund`: **no es el mismo algoritmo**. El POS usa redondeo acumulado;
  el vector, mayor resto con empate al índice menor. Comprobado sobre `venta.prorrateo`: diverge en empates, p. ej.
  `total 1, pesos [1,1]`: vector `[1,0]`, POS `[0,1]`; `total 2, [5,5,5]`: vector `[1,1,0]`, POS `[1,0,1]`.
- `desglose_bruto`, `breakdown_from_gross_lines`, `iva.from_gross` ↔ **sin operación en el POS hoy** (no hay IVA). Entran solo si se agrega desglose.
- `iva.from_net`, `dte_cuadratura` ↔ sin equivalente (el POS no emite DTE).
- `rut.json` no se inspeccionó en profundidad; el POS no valida RUT (campo `rut` libre en clientes).
- **Sin vector:** costo promedio ponderado (`advanced.ts:23`), efectivo esperado de caja (`pos.ts:176`), saldo fiado, stock/conteo,
  validación de máximo 3 decimales. Hay que cubrirlos con tests propios (valores calculados a mano abajo).

## 4. Diseño de `lib/montos.ts`

Puro, sin imports. Cantidad en milésimas enteras, dinero en CLP enteros, BigInt internamente.

```ts
const MAX = BigInt(Number.MAX_SAFE_INTEGER);
const big = (n: number) => { if (!Number.isSafeInteger(n)) throw new RangeError('entero seguro requerido'); return BigInt(n); };
const out = (b: bigint) => { if (b > MAX || b < -MAX) throw new RangeError('desborda'); return Number(b); };
/** Cantidad decimal ya validada (<=3 decimales) -> milésimas. Único punto de entrada del flotante. */
export const toMilli = (q: number) => out(BigInt(Math.round(q * 1000)));
export const fromMilli = (m: number) => m / 1000;               // solo para mostrar/persistir
/** half-up entero: round(n/d), n>=0, d>0. */
const hu = (n: bigint, d: bigint) => (2n * n + d) / (2n * d);
/** = Checkout::lineTotal(precio, milésimas). D1: (m*p*2+1000)/2000. */
export function lineTotal(qtyMilli: number, unitPrice: number): number {
  if (qtyMilli < 0 || unitPrice < 0) throw new RangeError('negative_amount');
  return out(hu(big(qtyMilli) * big(unitPrice), 1000n));
}
/** = Checkout::portion(monto, parte, todo) — para devoluciones. */
export const portion = (amount: number, partMilli: number, wholeMilli: number) =>
  out(hu(big(amount) * big(partMilli), big(wholeMilli)));
/** = Iva::fromGross: net=round(total*10000/(10000+bps)), vat=total-net. */
export function fromGross(total: number, rateBps = 1900) {
  const d = 10000n + big(rateBps); const net = out(hu(big(total) * 10000n, d));
  return { net, vat: total - net, total };
}
/** = Checkout::saleTotals: descuento acotado al subtotal. */
export const saleTotals = (lines: number[], discount: number) => { /* sum, check discount<=subtotal */ };
export function allocate(total: number, weights: number[]): number[] { /* mayor resto, empate índice menor (sale.json) */ }
export const wac = (stock: number, cost: number, qtyMilli: number, unitCost: number) => ...;
```

Los casos i64 de los vectores (> 2^53) exceden `number`: la prueba los salta a propósito y verifica que `lineTotal`
lanza `RangeError` (el POS no maneja montos de esa escala). La regla D1 de César (coordinador, commit 71b74c6c) es idéntica
a `Checkout::lineTotal` en todos los vectores `linea`.

### Costo promedio ponderado (sin vector)
`nuevo = round_half_up((stockMilli×costo + qtyMilli×costoNuevo) / (stockMilli+qtyMilli))` en BigInt (la división de milésimas se
cancela). Mismo resultado que hoy salvo empates .5 en flotante.

### Puntos de reemplazo
1. `pos.ts:188`: `const q=Number(l.qty)` se valida igual; `subtotal:Math.round(q*p.price)` → `subtotal:lineTotal(toMilli(q),p.price)`.
   La verificación de decimales (`Math.abs(q*1000-Math.round(q*1000))<.00001`) se puede reemplazar por `Number.isInteger(Math.round(q*1000))` con
   `toMilli` rechazando >3 decimales de forma exacta (`q.toFixed(3)` comparado) para no depender de la tolerancia.
2. `advanced.ts:22`: `total:Math.round(qty*cost)` → `lineTotal(toMilli(qty),cost)`.
3. `advanced.ts:23`: costo promedio → `wac(...)`; stock = `(stockMilli+qtyMilli)/1000` (sin `Math.round(x*1000)/1000`).
4. `advanced.ts:10` `lineRefund`: acumulados con `portion(after, total, subtotal)` (cociente entero half-up) y
   `portion(budget, qtyMilli, lineQtyMilli)`. Cuidado: cambiar a `allocate` (vector) cambia resultados en empates; decidir con César
   si el prorrateo del MVP sigue al vector (la decisión indica "seguir los v1 tal cual", entonces usar `allocate` para el descuento).
5. `pos.ts:188,189,190`, `advanced.ts:20,23`: stock `Math.round((s±q)*1000)/1000` → aritmética en milésimas (`toMilli`) y
   `fromMilli` al guardar. Opcional y separable (no es dinero): puede ir en un commit aparte.
6. IVA: no se agrega al MVP salvo que se pida; si se muestra, `fromGross(sale.total)`. **Tensión con D1:** la regla del
   coordinador «IVA por documento = round_half_up(Σ neto afecto × 19/100)» parte del neto; el POS tiene precios brutos y los vectores
   usan `from_gross` (`net` redondeado, `vat = total − net`). Caso exacto donde difieren: total 28720 → vector net 24134 / vat 4586;
   desde el neto 24134, `from_net` da vat 4585 y total 28719 (`sale.rs:35-40`, `iva-from_gross`). Los vectores v1 son los que valen para el POS (brutos).
   Con precios netos aplica D1 sin conflicto.

### Prueba `tests/montos.test.mjs` (formato del repo, `node --experimental-strip-types`)
- Fixture: **copiar** `venta.json`, `iva.json`, `sale.json` a `tests/fixtures/vectores-v1/` con un `ORIGEN.txt`
  (repo hefesto-scaffold, sha **a62d497a**, ruta `core-rs/vectores/v1/`, fecha). Razón: CI no tiene acceso al repo privado ni a la red; un fetch
  haría las pruebas no deterministas. Añadir comprobación de sha256 en `ORIGEN.txt` para detectar deriva.
- Cargar con `JSON.parse(fs.readFileSync(new URL(...)))`; para cada caso `venta.linea` con `esperado` comparar `lineTotal(Number(c.cantidad_milli),Number(c.precio))`;
  con `error` esperar `throws`. Idem `porcion`, `vuelto`, `totales`, `iva.from_gross`, `sale.breakdown_from_gross_lines` y `allocate` (ignorando i64 > 2^53).

### Casos ROJOS (hoy fallan con `Math.round(q*p.price)`; calculados con node 22 y a mano)
1. **0,350 × 1290 → 452** (dev-f7, R-TOT @ 9fc04aec): `350×1290 = 451500` → `(903000+1000)/2000 = 452`. Hoy `0.35*1290 = 451.49999999999994` → **451**.
2. 15 × 4,1 → **62**: `4100×15 = 61500` → `(123000+1000)/2000 = 62`. Hoy `4.1*15 = 61.49999999999999` → 61.
3. 25 × 0,58 → **15** (580×25=14500 → 15); hoy 14. 30 × 2,05 → **62** (2050×30=61500); hoy 61.
4. Integración con `act`: `call({type:'sale',lines:[{id:p.id,qty:.35}],...})` requiere un producto con precio 1290: `seed()` ya trae
   «Azúcar 1 kg» a 1290 (índice 9). `s.sales.at(-1).total` debe valer 452 (hoy 451, venta con `method:'card'`).
- Control verde ya existente: 0,125 × 1590 → **199** (125×1590=198750 → (397500+1000)/2000 = 199, `pos.test.mjs:22`). Y 0,333 × 1990 → 663 (ambos).
  Debe seguir en verde: es la prueba de que el cambio no regresa.

## 5. Riesgos

- **Estado persistido:** el POS guarda un único documento JSON con `qty` decimales (`0.125`) y montos ya enteros (`subtotal`, `total`, `price`, `cost`).
  No hace falta migrar: `toMilli(0.125) = 125` exacto para ≤3 decimales; las ventas históricas conservan su `subtotal` redondeado con el método viejo
  (puede diferir en 1 peso de lo que daría el nuevo en empates). **No recalcular el historial**: `lineRefund` usa los `subtotal` guardados, así que las
  devoluciones sobre ventas viejas se prorratean contra lo realmente cobrado. Añadir un test: venta guardada con `subtotal` viejo + devolución → total coherente.
- Diferencia de 1 peso entre `total` guardado y recálculo si alguna vista/exportación (Odoo sync, `lib/odoo/*`) recomputa `qty*price`: buscar usos antes de integrar (no auditado aquí).
- Prorrateo `allocate` vs redondeo acumulado: cambia repartos en empates; afecta totales de devoluciones nuevas (no las guardadas).
- Visualización: la UI muestra cantidades y precios con decimales (`es-CL`); `fromMilli` solo para mostrar. Evitar `toFixed` sobre montos CLP. `Number` basta
  (límite 2^53, el POS exige `Number.isSafeInteger`); los casos i64 del vector están fuera de alcance.
- Proceso: commits 1) `lib/montos.ts` + fixtures + test (verde, con casos rojos añadidos primero), 2) `pos.ts:188`, 3) `advanced.ts:22,23`, 4) `lineRefund`, 5) stock en milésimas.
  Cada uno toca solo `lib/`, `tests/` y se cherry-pickea a strix sin conflicto (archivos idénticos). Verificar con `node --experimental-strip-types` por archivo
  y `tsc --noEmit` (el CI los corre así). Faltante: no se ejecutó la suite aquí (solo lectura).
