# Decisión del arquitecto, verde T2 (4-dic)

El verde de la Tarea 2 cayó en `tests/Generador/ComposeExtractIrGeneracionTest.php:210` (`$posMotor` es `false`).
El error es del test de aceptación del plan, no del código: `presets/completo/Preset.php:107-110` solo agrega
`tools/aplicar-motor-db.php` cuando `$proyecto->db === 'postgres'`, y el test construía `Proyecto` sin el argumento
`db` (`generador/Operaciones/Proyecto.php:26`, por omisión `mariadb`). Sin ese paso no hay «motor» con el que comparar.

Corrección (la hace el arquitecto, dueño de los tests de aceptación): el `new Proyecto(...)` de ese caso pasa
`'postgres'` como octavo argumento. Es el único cambio; la intención del caso (rescate va después de completo y del
motor de base de datos) queda igual y ahora se prueba de verdad. El verde de T2 se registra de nuevo con el comando
literal del plan.
