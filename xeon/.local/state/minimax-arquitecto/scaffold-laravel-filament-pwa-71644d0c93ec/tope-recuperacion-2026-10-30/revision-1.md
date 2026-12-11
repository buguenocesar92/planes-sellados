Revisión de la ronda 1 contra el plan sellado.

**Lo que coincide con el plan**

- Los seis archivos del diff (`Ingresar.php`, `SolicitarRecuperacion.php`, `AdminPanelProvider.php`, los tres tests y el `CHANGELOG.md`) son textualmente los del plan. No hay cambios fuera de alcance, y los tres commits llevan exactamente los archivos y mensajes pedidos, sin `verificacion.txt` ni atribución.
- El `request()` sobrescrito conserva lo que hace el vendor (freno por IP con su aviso `danger`, validación del formulario, filtro `canAccessPanel`, evento `PasswordResetLinkSent`) y cambia solo lo previsto: cupo por cuenta gastado únicamente al enviar, y respuesta siempre la de `getSentNotification`. `getFailureNotification` no se invoca.
- Los tests prueban el comportamiento de verdad: las dos mutaciones deliberadas (quitar el tope y volver a la respuesta de fallo) ponen en rojo los tests correctos, y la restauración vuelve a verde. Las líneas que cita la salida de las mutaciones coinciden con el archivo del diff.
- Seguridad: ni el correo ni su SHA-1 van a la caché, la respuesta es neutra para cuenta inexistente, tope superado y freno del broker, y no hay secretos ni entradas sin validar.
- PHPStan `[OK] No errors` y Pest `84 passed` sobre los ocho archivos que exige la Tarea 4.

**Cambios**

1. `verificacion.txt:3-4` (bloque `== Pint ==`). La salida es `{"tool":"pint","result":"passed"}`, que no es la salida nativa de Pint ni la que exige el plan (`PASS ... 6 files`). Con ese resumen no se puede comprobar que se revisaron los seis archivos del comando de la Tarea 4. Corrección esperada: volver a correr exactamente `./vendor/bin/pint --test` con los seis archivos listados en el plan y pegar la salida tal cual la imprime Pint, que debe mostrar `PASS` y el conteo de archivos.

VEREDICTO: CAMBIOS
