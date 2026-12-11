# Reporte

El bloqueo anterior quedó resuelto por el arquitecto al limpiar la base de test. La repetición exacta de «El rol no queda» pasó: el test terminó con 1 warning, 10 assertions y `roles solicitante: 0`.

Tarea 1 completada:

- Rojo TDD del lock: falló exactamente por `consultas_previas_al_bloqueo`; `presets/` quedó limpio tras restaurar el archivo temporal.
- Los cuatro tests objetivo: exit 0, 39 warnings y 244 assertions.
- Módulo completo: exit 0, 274 warnings y 1492 assertions.
- Sintaxis y Pint (`--dirty --format agent` y `--test`): exit 0.

Revisión 2 aplicada exactamente: en `PortalTransicionesTest.php:152`, el HTML del PDF ahora afirma el `kid` y la `firma` reales de la respuesta JSON, en lugar de la comprobación débil de `'f'`.

Verificación de la corrección: los cuatro tests objetivo pasaron con exit 0, 39 warnings y 244 assertions; el módulo completo pasó con exit 0, 274 warnings y 1492 assertions. Los cuatro `php -l` y Pint (`--dirty --format agent`) pasaron con exit 0.

Commit nuevo: `51fd38a0` (`test(requerimientos): el PDF afirma la firma y el kid reales`).

Verificación final: `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos; el árbol quedó limpio y el diff contra `e4326739` solo contiene los cuatro tests permitidos.
