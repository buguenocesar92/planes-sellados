# venta-puestos — venta-rut-inscripcion (la venta exige que el RUT de la inscripción sea el del comprador)

Rama `fix/claude-unicidad-funciones-20261110` · worktree `~/Dev/muni/.worktrees/vp-unicidad-2a-20261110`
· base `56da373` · plan `.superpowers/minimax/venta-rut-inscripcion/plan.md` (sellado).

**Todo queda en local**: sin push, sin PR, sin merge y sin despliegue (el plan los deja fuera de alcance).

## El defecto

Con `inscripcionId`, la venta solo miraba que la inscripción siguiera `pendiente` y que el operador tuviera
permiso: **nada comparaba el RUT de la inscripción con el del comprador**. Un admin podía vender los puestos
a una persona citando la inscripción pendiente de otra: la inscripción quedaba «asignada» con puestos que
nadie compró y el comprador quedaba sin inscripción.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | `verificarRutDeInscripcion` en el núcleo: compara el RUT canónico de la inscripción (`rutId`, o `rut` normalizado si es antigua) con el del comprador; sin RUT legible no se asigna y el RUT de relleno (`111111111`) nunca asigna | `7ff7172` |
| 2 | La transacción de la venta lo exige antes de escribir nada: una inscripción de otra persona (o sin RUT) no recibe los puestos | `80c2361` |

Archivos tocados (4): `app/functions/src/venta/nucleo.js`, `app/functions/src/venta/registrarVenta.js`,
`app/functions/tests/unit/nucleo.test.js`, `app/functions/tests/integracion/registrarVentaAsignacion.test.js`.

No se agregó ningún código ni mensaje nuevo: el error es el que ya existía (`inscripcion_no_asignable`,
`failed-precondition`). No se tocó el front, las reglas de Firestore ni la parte 2b.

## Verificación (en `.superpowers/minimax/venta-rut-inscripcion/verificacion.txt`, con su código de salida real)

- **Tarea 1, rojo**: los 5 casos nuevos de `verificarRutDeInscripcion` fallan (la función no existía) — `exit=1`.
- **Tarea 1, verde**: `npm --prefix functions run test:unit` → 284 tests, `exit=0`.
- **Tarea 2, rojo**: los dos tests nuevos fallan con `expected 'ok' to be 'inscripcion_no_asignable'`
  (la venta asignaba la inscripción de otra persona) — `exit=1`.
- **Tarea 2, verde**: `npm run test:funciones` → 284 unitarios + 136 de integración, `exit=0`.
- **Final**: `npm run test:funciones` `exit=0`; `red-team-fuzzer .` → 0 ALTO, 0 MEDIO, `exit=0`;
  `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 61 BAJO (heredados, ninguno en los
  archivos tocados), `exit=0`.
- Compuerta de entrega (`comprobar-entrega.sh`) contra el plan y la base `56da373`: `exit=0`, sin motivos.

## Estado

Implementación completa y verificada; **pendiente de la revisión del arquitecto** (Copilot/Codex) y de la
confirmación en la rama `main`. No se hizo push, PR, merge ni despliegue.

## Notas

1. **Entorno**: el emulador de Firestore de pruebas usa el puerto fijo 8385 (`app/firebase.test.json`) y
   otra sesión lo tenía tomado. Se esperó y se reintentó, sin tocar el emulador ajeno. En `verificacion.txt`
   hay un rojo de la Tarea 2 que abortó por ese puerto (no llegó a correr un test) y dos verdes con `exit=1`
   por el mismo choque; el rojo válido es el segundo bloque rojo=1 de la Tarea 2 y el verde es el último.
2. **El mensaje de error es el que ya existía**: `inscripcion_no_asignable` dice «ya tiene puestos asignados
   o no está pendiente». Con el RUT de otra persona el texto no describe el motivo exacto; el plan deja los
   mensajes fuera de alcance, así que no se tocó.
3. **El panel sigue asignando inscripciones por su cuenta** (`app/src/components/GestionPuestos.jsx`, vía las
   reglas de Firestore): esa vía no pasa por esta función y queda para la parte 2b.
4. **El panel no conoce el código `inscripcion_no_asignable`**: el cliente (`app/src/lib/ventaServidor.js`)
   lista 13 códigos y el servidor ya tenía 14 desde el commit base `56da373` (parte 2a). Con este cambio el
   rechazo por RUT llega al panel como error genérico hasta que la parte 2b agregue el código. El front está
   fuera de alcance del plan, así que no se tocó.
5. **Tests rojos preexistentes en `app/tests/unit`** (no los causa este cambio; vienen del commit base
   `56da373`, que revirtió `app/functions/compartido/inscritos.js` sin sincronizar `app/src/lib/inscritos.js`):
   - `compartidoFunciones.test.js` → «la copia de functions/compartido es byte a byte igual a src/lib»:
     `['distinto inscritos.js']`. Arreglo de una línea: `cd app/functions && npm run copiar-compartido`.
   - `ventaServidor.test.js` → «los códigos del cliente son exactamente los del servidor»: 13 contra 14
     (falta `inscripcion_no_asignable` en el cliente, ver el punto 4).
   La batería del plan (`npm run test:funciones`, unitarios + integración de `app/functions`) sale 0.
