Los cuatro ítems de la ronda 1 quedaron corregidos. Lo contrasté con el diff incremental y con `verificacion.txt`.

1. **Cobertura del archivo borrador:** el archivo `ModalDeRegistro.borrador.test.tsx` ya está en las corridas registradas de la tarea 1 y de la final. Son 51 archivos y 581 tests en verde. `tsc --noEmit` también sale en verde. Esto cubre b2, b6 y el caso de `localStorage` lanzando. Quedó la alternativa que ofrecía la revisión anterior.
2. **b3 en `salir.test.ts`:** el mock de `router.post` captura `localStorage` en el instante de la llamada, y el test afirma `[null]` junto con el orden `clearHistory`, `post`. Ahora sí prueba el «antes».
3. **Borrador vencido:** el borrador sembrado lleva `usuario_id: 1`, así que se descarta por caducidad. En «no mezcla borradores de dos usuarios» se agregó la aserción de que `CLAVE(1)` queda en `null`.
4. **Spec:** la decisión nueva pasó a P10 y está al final de la lista. El encabezado dice P1–P10 y P8 vuelve a ser «Cuándo ocurrió».

El diff incremental solo toca tests y el spec. No hay código de producción nuevo ni problemas de seguridad. Los escáneres dan 0 ALTO y 0 MEDIO.

El `grep "12 h\|12 horas"` del plan no aparece registrado en `verificacion.txt`. Lo anoto como observación y no como bloqueo, porque la ronda anterior ya confirmó los cuatro reemplazos y esta ronda no toca esas líneas.

VEREDICTO: APROBADO
