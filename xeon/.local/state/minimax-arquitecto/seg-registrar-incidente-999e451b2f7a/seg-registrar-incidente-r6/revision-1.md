**Revisión ronda 1: `seg-registrar-incidente-r6`**

La base está bien: `scrollIntoView` desapareció de `enfocarTarjeta.ts`, el centrado se hace sobre el contenedor y `verificacion.txt` trae todos los bloques que pide el plan, con rojo y verde coherentes con el diff. El cambio toca solo los 4 archivos del alcance y no hay hallazgos de seguridad. Quedan cuatro puntos; no ejecuté nada, salen de leer el diff y el código.

1. **`resources/js/consola/sala/enfocarTarjeta.ts:81-85` (y `:93-99`): falta el caso «tarjeta oculta: solo enfocar» del plan (Tarea 1, punto 2, cuarta viñeta).**
   - **Qué está mal:** tras el cambio de pestaña, `moverse` llama siempre a `desplazarHasta`. Si la tarjeta sigue sin caja, su rectángulo es todo ceros y, con `centrar`, el delta queda en `0 − centro del marco`, distinto de cero en todo contenedor con scroll. Bajo 1280 px eso desplaza hacia arriba la columna raíz (`Sala.tsx:369`).
   - **Corrección:** en `moverse`, llamar a `desplazarHasta` solo si `destino.getClientRects().length > 0`; el `focus({ preventScroll: true })` se mantiene siempre.
   - **Test:** en `enfocarTarjeta.test.ts`, con `tarjeta.getClientRects = () => []`, columna con scroll y `scrollTop = 200`, llamar `enfocarTarjeta(124, { centrar: true })` y avanzar el `setTimeout(0)`. Debe quedar `columna.scrollTop` en 200, `columna.scrollTo` sin llamadas y `document.activeElement` en la tarjeta.

2. **`resources/js/consola/sala/enfocarTarjeta.ts:54-56`: el desplazamiento descontado no es el aplicado.**
   - **Qué está mal:** `pedido += delta` suma el delta teórico, pero `top` se recorta a 0 (y el navegador lo recorta al máximo). Con `centrar` el recorte es el caso normal cuando la tarjeta está cerca del inicio o del final de la lista. Bajo 1280 px hay dos contenedores anidados (`#zona-cola` en `Sala.tsx:505` dentro de la raíz en `Sala.tsx:369`), así que la raíz centra una posición que no es la real. La tarjeta puede quedar hasta media zona fuera del centro y, con la franja de pánico pegada arriba, bajo ella.
   - **Corrección:**
     ```ts
     const maximo = contenedor.scrollHeight - contenedor.clientHeight;
     const top = Math.min(maximo, Math.max(0, contenedor.scrollTop + delta));
     const aplicado = top - contenedor.scrollTop;
     if (aplicado === 0) { continue; }
     pedido += aplicado;
     ```
   - **Test:** `conScroll(columna, 300, 900)` con `scrollTop = 0`, `caja(columna, 700, 300)`, `caja(tarjeta, 710, 120)`, `conScroll(principal, 500, 1400)`, `caja(principal, 0, 500)` y `enfocarTarjeta(124, { centrar: true })`. Debe dar `columna.scrollTop` 0 y `principal.scrollTop` 520; el código actual da 600.

3. **`resources/js/consola/sala/enfocarTarjeta.test.ts:109-125`: (s3) no prueba `preventScroll`.**
   - **Qué está mal:** solo se comprueba `document.activeElement`. Si alguien quita `{ preventScroll: true }`, el foco vuelve a mover la ventana y ningún test falla.
   - **Corrección:** `const foco = vi.spyOn(tarjeta, 'focus');` antes de la llamada y `expect(foco).toHaveBeenCalledWith({ preventScroll: true });` después.

4. **`tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php:441`: falta anotar cuál opción se eligió (Tarea 1, punto 4).**
   - **Qué está mal:** el cambio a `Str::ascii(mb_strtolower($todos))` es correcto, pero el plan pide dejar anotado si se optó por la comprobación robusta o por borrar la línea. No existe `reporte.md` en `.superpowers/minimax/seg-registrar-incidente-r6/` y el log solo muestra el asunto del commit `fb447e69`, sin la anotación.
   - **Corrección:** anotarlo en el cuerpo del commit de esta corrección o en ese `reporte.md`: «se eligió la comprobación sin tildes ni mayúsculas; no se borró».

Tras corregir, hay que volver a registrar con `verificar.sh` el Vitest y el Pest de la Tarea 1 y los cuatro comandos de la verificación final.

VEREDICTO: CAMBIOS
