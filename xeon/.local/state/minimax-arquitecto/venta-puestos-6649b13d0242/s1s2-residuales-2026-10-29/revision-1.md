Revisé los dos commits (`1fc9ef1`, `0aef495`) contra el plan. Los dos residuales quedan cerrados. El cambio cumple el plan salvo por un test que falla durante una hora al día.

**Tarea 1 (A5/A6): cumple.**
- `app/firestore.rules:255-260`: `sinVentaFueraDeVendido` hace que un puesto que no queda `vendido` no pueda conservar `venta`.
- `app/firestore.rules:248-252`: `tocaVentaHecha` exige ticket a cualquier doc que tenga venta, aunque no esté vendido.
- Los tests (`app/tests/reglas/residualesS1S2.rules.test.js:235-272`) cubren los ataques A5 y A6, el caso de soltar la venta con `venta: null` y ticket, y los flujos que ya existían.
- El cliente ya liberaba bien: `liberarPuesto` (`app/src/hooks/useFirestore.js:717-735`) escribe `venta: null` o borra el doc.
- La verificación es coherente con el diff: hay rojo antes del cambio y verde después.

**Tarea 2 (B1): cumple.**
- `app/firestore.rules:142-152`: `enElDia` revisa `desde` y `hasta - 1 s` con los dos desfases (UTC-3 y UTC-4), y se eliminó la tolerancia de 26 h.
- `ventanaJornada` siempre produce una jornada que las reglas aceptan. El unit test lo comprueba barriendo 48 h alrededor de los cambios de hora.
- En la hora ambigua el cliente muestra un mensaje claro.
- Los tests en el límite (`utc(1,3)` pasa, `utc(1,3,1)` falla) y los de fecha de `desde` aíslan bien la condición.

**Tarea 3 (verificación): cumple.**
- Se corrieron unit, reglas (puerto 8396), los tests de ataque copiados y luego borrados, build y seed.
- `npm --prefix ../seed test` dio EXIT=127: falta vitest en `seed/node_modules`, es un problema del entorno. Se volvió a correr con el vitest de `app` y dio EXIT=0.

No encontré cambios fuera de alcance ni problemas de seguridad.

## CAMBIOS

1. `app/tests/reglas/hallazgosCodex.rules.test.js:124-129`: el test "solo admin y devs la escriben" falla siempre entre las 03:00 y las 04:00 UTC.
   - **Por qué:** desde B1, la regla rechaza que `desde` (la hora del servidor) caiga en esa hora. Eso deja en rojo `npm run test:reglas` en CI una hora al día: de 00:00 a 01:00 en Chile en verano, de 23:00 a 00:00 en invierno.
   - **Corrección:** hacer lo mismo que en `residualesS1S2.rules.test.js:284`. Definir en el `describe("H2: reglas de config/dia")` la constante `const horaAmbigua = new Date().getUTCHours() === 3;` y cambiar ese `it(...)` por `it.skipIf(horaAmbigua)(...)`.
   - El test de la línea 130 puede quedar como está: solo usa `assertFails`.

VEREDICTO: CAMBIOS
