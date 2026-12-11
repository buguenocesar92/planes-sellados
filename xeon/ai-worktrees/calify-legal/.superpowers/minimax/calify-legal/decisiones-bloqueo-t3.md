# Decisión del arquitecto sobre bloqueo.md (Tarea 3), 6-dic

Se reescribe la línea 30 de `resources/legal/borradores/politica-privacidad.md` (autorizado: es el único cambio a un borrador). Queda, literal:

`[REVISAR CÉSAR: confirmar qué cuentas quedan en cada caso; la aplicación (privacyCopy.ts, LIVE_NOTICE) describe solo el primero, y el candado de la API contra promesas falsas de cifrado describe el segundo.]`

No se toca `NoPromesaDeConocimientoCeroTest` ni su `$excluir`. El cambio entra en el commit de la Tarea 3 (sumar la ruta del borrador a sus «Archivos del commit»). Luego se registran de nuevo `cl-3` y `cl-3-post` con `verificar.sh` y el comando literal del plan, y se sigue con las Tareas 4 y 5.
La corrida `cl-3-diag` fuera de `verificar.sh` no se repite: toda verificación pasa por `verificar.sh`.
