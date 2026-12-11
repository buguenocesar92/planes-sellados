Los cuatro ítems de la ronda 1 quedaron corregidos. Revisé el diff incremental y `verificacion.txt`; no ejecuté nada.

1. **Segundo Echo (corregido).** `useSalaEnVivo.ts` suscribe `central.telefonia` en su mismo Echo. Usa el permiso `view_any_incidente` y se salta la pantalla de solo aviso (`incidentesSoloAvisan`). Despacha `llamada1511/aviso` al store y suelta el canal al desmontar. `useLlamadas1511` ahora solo lee del store, sin `crearEcho`. Hay tests de la suscripción por el mismo Echo, de la llamada que llega atrasada y de que sin permiso no se suscribe.
2. **Región viva y contador (corregido).** El contador va fuera de `role="status"` y con `aria-hidden`. La región lleva solo texto estático. El test con timers falsos comprueba que el texto de la región no cambia entre ticks, mientras el contador sí cambia.
3. **«Llamadas previas» (corregido).** El texto ahora dice llamada o llamadas previas. Las etiquetas usan `replaceAll`, la `key` incluye el índice y la aserción del test se actualizó.
4. **Caso solo emergencias (corregido).** `LlamadaEnLaSalaTest` agrega el caso con el rol `GESTION_RIESGO` más `view_any_incidente`. Comprueba antes con `soloEmergencias()` y luego `assertForbidden`, que no aparezca el número y cero entradas `numero_consultado`.

Las verificaciones coinciden con el diff:
- **Pest:** `tests/Feature/Telefonia` y `tests/Feature/Consola` salen en 0. Incluyen el test nuevo de emergencias. Los avisos de `file_get_contents(/app/.env)` son el ruido conocido del worktree.
- **Vitest:** `resources/js/consola` pasa con 144 archivos y 1417 tests, salida 0. La corrida está en el registro después del Pest de la Tarea 1.
- **tsc y PHPStan:** salen en 0.
- **Escáneres:** `red-team-fuzzer` da 0 hallazgos. `universal-pattern-detector` da 0 altos y 0 medios, con 64 bajos.

Queda pendiente la parada de diseño con César antes de integrar, como dice el plan.

VEREDICTO: APROBADO
