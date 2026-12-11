# Plan pos-paridad-nucleo-2: cierre de las objeciones de la crítica y CI en GitHub

Worktree: `/home/cesar/ai-worktrees/hefesto-pos-paridad-nucleo`. Rama: la actual del worktree (no cambiar de rama).
Reemplaza al slug `pos-paridad-nucleo`: su `verificacion.txt` quedó con un bloque cortado y no se edita a mano, así que
la evidencia se rehace acá con un slug nuevo. Las Tareas 1 a 3 de ese plan ya están commiteadas (`af1b27f`, `d9da377`,
`5b0d768`, `f94371a`).

Desde el 2-dic no hay CI en el Xeon (orden de César): en el Xeon solo se construye código y se corren los tests puntuales
de la tarea (`node` sobre archivos de `tests/`, segundos). Nada de docker, `pnpm install`, `pnpm build` ni `tsc` local:
el typecheck y el build los hace GitHub Actions (`.github/workflows/ci.yml`, `ubuntu-latest`).

## Diagnóstico

Lo que la crítica de Opus (`~/Dev/reports/personal/critica-opus-planes-sensibles-20261201.md` §1) pedía y ya está en el
código (no se toca): `allocate` con total 0 devuelve ceros y valida en orden `negative_amount` → `no_weights` →
`exceeds_weights` (`lib/money.ts:77-92`); `portion` tiene las cinco reglas (`lib/money.ts:59-70`); todo es BigInt;
`receivePurchase` usa `weightedCost` (`lib/advanced.ts:27`).

Lo que falta:
1. `lib/money.ts:100-109` (`weightedCost`): con stock negativo y denominador positivo, el numerador queda negativo y se
   lanza `negative_amount` (p. ej. `weightedCost(-900,1000,1000,10)`: `-900000+10000 < 0`). Eso deja una compra sin poder
   recibirse si un estado heredado u Odoo trae stock negativo. Regla nueva: **si `stockMilli <= 0`, devolver `unitCost`**
   (el stock negativo o nulo no aporta costo). El resultado nunca es negativo.
2. No hay tests que obliguen a BigInt (todos los casos actuales también pasan en coma flotante) ni un test de integración
   que pruebe que `receivePurchase` usa el costo exacto con cantidades fraccionarias.
3. `.github/workflows/ci.yml:6-7`: `pull_request` solo corre contra `main`. Los PR van a `develop` (gitflow), así que un PR
   a `develop` no tiene checks y no hay evidencia de CI.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una guarda en una función pura y una lista de ramas en un workflow.

## Reglas para el constructor

- Solo este worktree y solo los archivos de cada tarea. No cambiar de rama.
- Prohibido: docker en cualquier forma, `pnpm install`/`npm install`, `pnpm build`, `tsc`, suites completas fuera de los
  comandos del plan, inspeccionar procesos o contenedores ajenos, leer entorno o credenciales de otras sesiones, `.env`,
  editar `verificacion.txt` a mano (solo lo escribe `verificar.sh`), subir `CARGA_MAX*`, `pkill -f`, push.
- No modificar los tests de aceptación de este plan una vez escritos.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA (ni `Co-Authored-By`).

## Tarea 1: costo ponderado con stock negativo y tests que obligan a la aritmética exacta

**Archivos:** `tests/money-exacto.test.mjs` (nuevo, contenido exacto de abajo), `tests/compra-costo-exacto.test.mjs`
(nuevo, contenido exacto de abajo) y `lib/money.ts` (solo `weightedCost` y su comentario).

`tests/money-exacto.test.mjs`:

```js
import assert from 'node:assert/strict';
import {portion,allocate,weightedCost} from '../lib/money.ts';
// Casos que la coma flotante resuelve mal (verificados con BigInt y con Python): obligan a la aritmética exacta.
assert.equal(portion(9007199254658815, 516, 897), 5181398902345539); // el flotante da …538
assert.deepEqual(allocate(13552500000000, [28033000000000, 7585000000000, 45697000000000]),
  [4672166666667, 1264166666667, 7616166666666]); // el flotante desempata mal
// Stock negativo o nulo no aporta costo: se usa el costo de la entrada y nunca da negativo.
assert.equal(weightedCost(-900, 1000, 1000, 10), 10);
assert.equal(weightedCost(-1, 5, 1000, 10), 10);
assert.equal(weightedCost(0, 999, 350, 1290), 1290);
assert.equal(weightedCost(-1000, 500, 1000, 700), 700);
// Con stock positivo sigue la fórmula exacta.
assert.equal(weightedCost(350, 999, 350, 1290), 1145);
console.log('PASS: aritmética exacta (BigInt) y costo ponderado con stock negativo.');
```

`tests/compra-costo-exacto.test.mjs`:

```js
import assert from 'node:assert/strict';
import {seed,act} from '../lib/pos.ts';
import {upgrade} from '../lib/advanced.ts';
let s=upgrade(seed());const call=a=>{const next=structuredClone(s);act(next,{requestId:crypto.randomUUID(),...a});s=next};
call({type:'product',product:{name:'Queso por kilo',sku:'QK-EXACTO',unit:'kg',price:1500,cost:999,min:0}});
const p=()=>s.products.find(x=>x.sku==='QK-EXACTO');
call({type:'stocktake',id:p().id,counted:0.35,reason:'Inicial'});
assert.equal(p().stock,0.35);assert.equal(p().cost,999);
call({type:'supplier',name:'Proveedor exacto',rut:'',email:'test@example.com'});
const supplier=s.suppliers.at(-1).id;
call({type:'purchase',supplier,reference:'OC-EXACTO',lines:[{id:p().id,qty:0.35,cost:1290}]});
call({type:'receivePurchase',id:s.purchases.at(-1).id});
assert.equal(p().cost,1145); // (350·999 + 350·1290)/700 = 1144,5 → 1145; el flotante da 1144
assert.equal(p().stock,0.7);
console.log('PASS: recepción de compra con costo ponderado exacto.');
```

Rojo esperado: `money-exacto` falla en `weightedCost(-900,…)` (hoy lanza `negative_amount`). Los casos de `portion`,
`allocate` y el test de compra deberían pasar ya (son guardas); si alguno falla, corregir `lib/money.ts` o
`lib/advanced.ts` sin tocar el test. Si un caso es imposible tal como está escrito, escribir `bloqueo.md` con la salida
real y no cambiar el test.

**Verificación:**
- Rojo: `bash $S/verificar.sh pos-paridad-nucleo-2 1 --rojo 'node --experimental-strip-types tests/money-exacto.test.mjs'` sale ≠ 0.
- Verde: `bash $S/verificar.sh pos-paridad-nucleo-2 1 'node --experimental-strip-types tests/money-exacto.test.mjs && node --experimental-strip-types tests/compra-costo-exacto.test.mjs && node --experimental-strip-types tests/advanced.test.mjs && node --experimental-strip-types tests/paridad-nucleo.test.mjs && node --experimental-strip-types tests/money.test.mjs'` sale 0.

## Tarea 2: el CI corre en los PR a develop

**Archivo:** `.github/workflows/ci.yml`, solo la línea `branches` de `pull_request` (`:7`), que pasa a
`branches: [main, develop]`. Nada más del workflow cambia.

**Verificación:**
- Verde: `bash $S/verificar.sh pos-paridad-nucleo-2 2 'grep -A1 "^  pull_request:" .github/workflows/ci.yml | grep -qx "    branches: \[main, develop\]"'` sale 0.

## Verificación final (la corre el arquitecto, no el constructor)

- `bash $S/verificar.sh pos-paridad-nucleo-2 final 'for f in tests/*.test.mjs tests/odoo/*.test.mjs; do node --experimental-strip-types "$f" || exit 1; done'`
- `bash $S/verificar.sh pos-paridad-nucleo-2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh pos-paridad-nucleo-2 final 'universal-pattern-detector --with-semgrep .'`
- Tras push y PR a `develop`: `bash $S/verificar.sh pos-paridad-nucleo-2 final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-pos'`
  (tsc y build corren ahí), con todos los checks pass/skipping y `headRefOid` = HEAD.

## Fuera de alcance

- La nota 8 de la crítica (±1 peso entre una devolución parcial vieja y una nueva): sin migración de datos.
- Fijar las acciones del workflow por sha, `timeout-minutes` y `concurrency` en `ci.yml` (plan aparte).
- Tipar la unión de acciones de `lib/pos.ts`.

PLAN_LISTO
