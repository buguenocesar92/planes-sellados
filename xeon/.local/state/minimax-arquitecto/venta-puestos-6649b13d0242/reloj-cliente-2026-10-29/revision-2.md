Ronda 2: los ítems 1 y 2 de la revisión anterior quedaron corregidos. El ítem 3 está en el código, pero la verificación no lo ejecutó, así que lo dejo como pendiente.

- **Ítem 1, corregido.** `panelVentas.rules.test.js:142` ya usa `it.skipIf(sinJornadaPosible)`. La corrida de `verificacion.txt:406-430` (emulador en 8396) termina con `EXIT=0`, 14 archivos y 161 tests pasados.
- **Ítem 2, corregido.** Las corridas nuevas terminan con su línea `EXIT=`. No se pidió rehacer las antiguas.
- **Ítem 3, sin verificar.** Las aserciones del ítem 3 están en el test de las líneas 133-139. La corrida verde se hizo a las 00:41, dentro de la franja ambigua, y reportó 35 omitidos contra 33 antes. Esos 2 extra son los tests de "jornada vencida" y "abre la jornada", ambos con `skipIf`. Por eso nunca se ejecutaron la comprobación de que no se escribió nada ni el control positivo con `hasta` en el futuro.
  - **Riesgo concreto.** La segunda venta reutiliza `molino_1` tras el intento rechazado. Puede fallar si el rechazo dejó algo escrito o si la transacción no se limpia. Hasta correrlo, eso es una suposición.

No se tocaron las reglas de Firestore. No vi secretos ni problemas de inyección, IDOR o SSRF en el diff incremental, que solo toca ese archivo de tests.

**CAMBIOS:**

1. **`verificacion.txt:406-430` y `panelVentas.rules.test.js:128-140`:** las aserciones de la revisión 1, ítem 3, nunca se ejecutaron en verde.
   - **Corrección:** correr `npm run test:reglas` de nuevo fuera de 23:00–01:00, en el puerto 8398 o 8396 y con `./node_modules/.bin/vitest`.
   - **Registro:** agregar la salida con `tee -a` y su línea `EXIT=0`.
   - **Qué debe mostrar:** los tests "con la jornada vencida tampoco se vende" y "el admin abre la jornada de hoy…" ejecutados, no omitidos.
   - **Si falla:** si la segunda venta falla, ajustar el test, por ejemplo usando otro puesto en el control positivo.

VEREDICTO: CAMBIOS
