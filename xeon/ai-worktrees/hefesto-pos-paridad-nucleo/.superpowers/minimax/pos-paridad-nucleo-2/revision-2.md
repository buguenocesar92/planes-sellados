Revisé el diff completo desde `7ecbaf1` y lo comparé con el plan sellado `pos-paridad-nucleo-2`. La revisión anterior no dejó ítems pendientes. Cumple el plan.

**Tarea 1: costo ponderado y aritmética exacta**
- Los dos tests nuevos, `tests/money-exacto.test.mjs` y `tests/compra-costo-exacto.test.mjs`, son idénticos byte a byte al contenido que fija el plan. No se cambió ninguna aserción.
- En `lib/money.ts:103` se añadió la guarda `if (s <= B0) return unitCost`. Va después de `toBig`, así que la validación de entrada se mantiene, y antes del cálculo del numerador. Es la regla del diagnóstico: con stock negativo o nulo se usa el costo de la entrada.
- La guarda anterior `den <= B0` (`:105`) sigue en su sitio. No sobra, porque cubre el caso de una cantidad negativa con stock positivo.
- Solo cambió `weightedCost` y su comentario, tal como pide el plan.
- `verificacion.txt` tiene un rojo real: `negative_amount` en `money-exacto.test.mjs:8`, salida 1. Coincide con el rojo esperado. El verde corre los cinco tests del plan con salida 0.
- Los tests prueban comportamiento de verdad. Los vectores de `portion` y `allocate` fallan si el cálculo se hace con decimales en vez de BigInt. El test de integración pasa por `receivePurchase` con 0,35 kg y espera 1145 (con decimales daría 1144).

**Tarea 2: CI en los PR a develop**
- En `.github/workflows/ci.yml:7` solo cambió la línea `branches` de `pull_request`, que ahora es `[main, develop]`. La verificación con grep dio salida 0.

**Verificación final**
- Pasan todos los tests de `tests/` y de `tests/odoo/`.
- `red-team-fuzzer`: 0 hallazgos.
- `universal-pattern-detector`: 1 hallazgo BAJO en `lib/advanced.ts:14`, que este diff no toca.
- El PR #5 tiene `build pass`, y `PR_VERDE` informa el sha `99abfd6…`, que es el HEAD que indica `log.txt`.

**Seguridad y alcance**
- El diff no toca entradas externas, rutas ni credenciales.
- No hay cambios fuera de alcance, y los commits no llevan atribución a IA.

Una observación menor que no bloquea: el comentario de `lib/money.ts:97` dice "u omisión", que parece un error de redacción (probablemente quería decir "u Odoo"). Además afirma "Nunca negativo", lo que solo es cierto si `unitCost` ya viene validado como no negativo.

VEREDICTO: APROBADO
