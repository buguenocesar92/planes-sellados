[plan.md:946](/home/cesar/ai-worktrees/hefesto-graduar-g5/.superpowers/minimax/graduar-g5/plan.md:946) acepta `sslmode=verify-full` sin certificado, contradiciendo D8’ en la línea 1423, que exige `sslrootcert`; las tareas detalladas dejan ambiguo qué contrato construir y probar.

[PasoVolcadoCorteMariaDb.php:106](/home/cesar/ai-worktrees/hefesto-graduar-g5/generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:106) convierte un fallo de `hash_file()` en `''` y devuelve `ok`; después `age` rechaza el estado, pero el volcado con PII queda en claro.

[VolcadorMariaDbDump.php:71](/home/cesar/ai-worktrees/hefesto-graduar-g5/generador/Graduar/Datos/MariaDb/VolcadorMariaDbDump.php:71) ignora escrituras parciales o fallidas de `fwrite()`, por lo que un disco lleno puede producir un volcado truncado aceptado como válido.

[ContenedorDePaso.php:86](/home/cesar/ai-worktrees/hefesto-graduar-g5/generador/Graduar/Datos/MariaDb/ContenedorDePaso.php:86) hereda `DOCKER_HOST` y `DOCKER_CONTEXT` sin exigir un daemon local; puede inspeccionar un contenedor remoto y no demuestra que la MariaDB local que recibe PII sea ese contenedor efímero.

[PasoVolcadoCorteMariaDb.php:175](/home/cesar/ai-worktrees/hefesto-graduar-g5/generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:175) solo rechaza rutas absolutas externas en `innodb_data_file_path`; una entrada relativa con `../` supera la comprobación y puede escribir fuera del `tmpfs`.

[CopiadorAMariaDb.php:190](/home/cesar/ai-worktrees/hefesto-graduar-g5/generador/Graduar/Datos/MariaDb/CopiadorAMariaDb.php:190) elimina de la comparación las columnas generadas de ambos motores; una columna generada ausente o con expresión distinta pasa esquema y suma de control, permitiendo pérdida o alteración silenciosa.

[MigracionesPortablesTest.php:108](/home/cesar/ai-worktrees/hefesto-graduar-g5/tests/Feature/MigracionesPortablesTest.php:108) deduce tablas únicamente con `Schema::create('literal')`; tablas creadas dinámicamente, con comillas dobles o renombradas por un `down()` defectuoso pueden quedar tras `migrate:reset` y el test seguir verde.

[ValorTest.php:97](/home/cesar/ai-worktrees/hefesto-graduar-g5/tests/Generador/Graduar/Datos/MariaDb/ValorTest.php:97) no comprueba que `setlocale()` haya activado un locale decimal no-C; si esos locales faltan, una implementación dependiente del locale pasa y el test no demuestra su afirmación.

VEREDICTO: CAMBIOS