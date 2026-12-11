Todos los ítems de la revisión anterior quedaron corregidos. Revisé el diff y `verificacion.txt`, pero no pude ejecutar nada.

**Ítem 1 (`cierre.js`, fixture que dependía de la hora):**
- `jornadaAbierta` acota ahora `desde` y `hasta` al día local de `FECHA`, con las fórmulas exactas pedidas (`app/tests/helpers/cierre.js:10-23`).
- `sinJornadaPosible` se exporta con la condición pedida: `desde >= hasta` o `desde > Date.now()`.
- Entre 02:00 y 03:00 UTC, `hasta` queda en 03:00 UTC y `hasta - 1 s` sigue dentro de `FECHA`. La venta puede pasar y no se omite nada.
- Entre 03:00 y ~04:01 UTC, `desde` es 04:00 UTC, mayor que ahora, así que el flag es `true`.
- Con UTC-4, `hasta <= desde` y el flag también es `true`.

**Tests omitidos:**
- Conté 29 `it.skipIf(sinJornadaPosible)` en el diff: 3 en cuposCodigos, 2 en firestore, 1 en hallazgosCodex, 2 en inscripciones, 5 en panelVentas, 2 en reservas, 12 en s1PorFeria, 1 en strixCierreS2 y 1 en strixRefuerzoS2.
- Ese total coincide con "167 passed | 29 skipped" de la simulación de la franja mala (`verificacion.txt:249`).
- Por eso ningún test sin omitir depende de una jornada válida cuando el flag es `true`.

**Verificación (`verificacion.txt`):**
- La suite completa de reglas da 196/196 con `EXIT=0` (`:225-248`).
- `test:unit` da 365/365 y `build` da `EXIT=0`.
- No hay otros cambios fuera de alcance ni problemas de seguridad en el diff incremental.

**Salvedad menor, sin bloquear:** el volcado completo de la simulación de la franja mala no está en `verificacion.txt`, solo la línea de resumen. Los 29 tests omitidos que cuadran con el diff respaldan ese resumen.

VEREDICTO: APROBADO
