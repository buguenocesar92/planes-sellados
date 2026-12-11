Los cuatro ítems de la ronda 1 quedaron corregidos. Reviso el diff incremental y `verificacion.txt` sin ejecutar nada.

1. **Tarjeta oculta, solo enfocar:** `enfocarTarjeta.ts` llama ahora a `desplazarHasta` únicamente si `destino.getClientRects().length > 0`. El `focus({ preventScroll: true })` se mantiene siempre. El test nuevo fija `scrollTop` en 200, comprueba que `scrollTo` no se llama y que el foco queda en la tarjeta. En `verificacion.txt` falló en rojo con 0 contra 200 y pasó en verde.
2. **Desplazamiento aplicado:** `aplicado` se calcula con el tope `scrollHeight - clientHeight` y el piso en 0, y `pedido` suma `aplicado` en lugar del delta teórico. El test pedido da `columna.scrollTop` 0 y `principal.scrollTop` 520. Falló en rojo con 600 y pasó en verde.
3. **`preventScroll`:** el test nuevo espía `focus` y comprueba `toHaveBeenCalledWith({ preventScroll: true })`.
4. **Anotación de la opción elegida:** el cuerpo del commit `e266f492` dice «Se eligió la comprobación sin tildes ni mayúsculas en RegistrarIncidenteEnSalaTest; no se borró».

`verificacion.txt` trae los bloques posteriores a la corrección. Vitest dio rojo (2 fallos) y luego verde con 615 de 615. Pest de la Tarea 1 salió con exit 0. Después vienen los bloques de la verificación final, que cierran con exit 0.

No hay cambios fuera de alcance: solo se tocaron `enfocarTarjeta.ts` y su test. No veo problemas de seguridad.

VEREDICTO: APROBADO
