1. `generador/Graduar/Corte/PasoCifradoAge.php:136`: para comprobar la cabecera se carga el cifrado completo con `file_get_contents()`. Un volcado mayor que el límite de memoria abortará el proceso antes de borrar el texto plano. Leer únicamente `strlen(self::CABECERA)` bytes mediante una manija y agregar una prueba con un archivo cifrado grande/disperso que falle con la implementación actual.

2. `generador/Graduar/Corte/PasoCifradoAge.php:119 y :162`: no se cumple el contrato de que los errores terminen en `ResultadoDePaso::rechazo()`. El constructor de `Process` está fuera del `try` y `InformeDeDatos::registrar()` puede lanzar `ErrorDeGraduacion` después de borrar el texto plano. Encerrar construcción y ejecución del proceso en el mismo `try`, capturar el error del informe y agregar pruebas que confirmen que ambos fallos devuelven rechazo sin escapar del paso.

3. `generador/Graduar/Corte/PasoCifradoAge.php:142`: se ignora el resultado de `chmod()`, y en la línea 149 un `hash_file()` fallido se convierte en `''`. El paso puede borrar el original y devolver `ok` con permisos o huella inválidos. Comprobar ambas operaciones antes de `BorradoSeguro::borrar()`; ante fallo, devolver rechazo conservando el texto plano. Agregar pruebas de esos fallos.

4. `generador/Graduar/Corte/BorradoSeguro.php:87`: se ignoran los resultados de `fflush()` y `fsync()`, pero después se elimina el archivo y se informa éxito. Exigir que ambas operaciones devuelvan `true`; si alguna falla, cerrar la manija, no ejecutar `unlink()` y lanzar `ErrorDeGraduacion`.

5. `generador/Consola/ComandoGraduar.php:365`: `errorDeUso()` consulta las opciones mediante `opcion()`, que convierte `--destinatario-age=` y `--documento-aprobacion=` en `null`. En modo verificación esas opciones suministradas quedan aceptadas y se toca el MVP, contrario al plan. Detectar presencia usando el valor crudo de `getOption()` y agregar casos para ambas formas vacías que exijan salida 2 y ausencia de `graduacion/`.

6. `tests/Generador/Graduar/Corte/PasoAprobacionDelClienteTest.php:187`: la prueba “nunca se copia ni se guarda” solo compara nombres de archivos y busca un nombre concreto; no demuestra el criterio del plan de que ningún archivo bajo el MVP contenga el documento. Recorrer todos los archivos regulares bajo la copia del MVP y afirmar que ninguno contiene `DOCUMENTO_DE_PRUEBA`.

7. `tests/Generador/Graduar/Corte/PasoPrepararCifradoTest.php:124`: el dataset “sin age” apunta a un directorio sin `islas/<slug>.age.pub`, por lo que rechaza antes de buscar el binario y no prueba esa rama ni que ella no escriba. Preparar un destinatario válido y usar `age-que-no-existe`, comparando el conjunto exacto de archivos antes y después.

8. `verificacion.txt:10533`: faltan las verificaciones finales exigidas por el plan: modos `100755` de ambos binarios falsos, ausencia de `clave.txt`, `*.age`, `aprobacion-firmada.pdf` y `volcado.dump`, estado Git limpio y confirmación de que la skill del arquitecto no fue tocada. Incorporar los comandos de solo inspección y sus salidas; el diff permite inferir parte de ello, pero no sustituye la salida requerida.

VEREDICTO: CAMBIOS
1. `generador/Graduar/Corte/PasoCifradoAge.php:136`: para comprobar la cabecera se carga el cifrado completo con `file_get_contents()`. Un volcado mayor que el límite de memoria abortará el proceso antes de borrar el texto plano. Leer únicamente `strlen(self::CABECERA)` bytes mediante una manija y agregar una prueba con un archivo cifrado grande/disperso que falle con la implementación actual.

2. `generador/Graduar/Corte/PasoCifradoAge.php:119 y :162`: no se cumple el contrato de que los errores terminen en `ResultadoDePaso::rechazo()`. El constructor de `Process` está fuera del `try` y `InformeDeDatos::registrar()` puede lanzar `ErrorDeGraduacion` después de borrar el texto plano. Encerrar construcción y ejecución del proceso en el mismo `try`, capturar el error del informe y agregar pruebas que confirmen que ambos fallos devuelven rechazo sin escapar del paso.

3. `generador/Graduar/Corte/PasoCifradoAge.php:142`: se ignora el resultado de `chmod()`, y en la línea 149 un `hash_file()` fallido se convierte en `''`. El paso puede borrar el original y devolver `ok` con permisos o huella inválidos. Comprobar ambas operaciones antes de `BorradoSeguro::borrar()`; ante fallo, devolver rechazo conservando el texto plano. Agregar pruebas de esos fallos.

4. `generador/Graduar/Corte/BorradoSeguro.php:87`: se ignoran los resultados de `fflush()` y `fsync()`, pero después se elimina el archivo y se informa éxito. Exigir que ambas operaciones devuelvan `true`; si alguna falla, cerrar la manija, no ejecutar `unlink()` y lanzar `ErrorDeGraduacion`.

5. `generador/Consola/ComandoGraduar.php:365`: `errorDeUso()` consulta las opciones mediante `opcion()`, que convierte `--destinatario-age=` y `--documento-aprobacion=` en `null`. En modo verificación esas opciones suministradas quedan aceptadas y se toca el MVP, contrario al plan. Detectar presencia usando el valor crudo de `getOption()` y agregar casos para ambas formas vacías que exijan salida 2 y ausencia de `graduacion/`.

6. `tests/Generador/Graduar/Corte/PasoAprobacionDelClienteTest.php:187`: la prueba “nunca se copia ni se guarda” solo compara nombres de archivos y busca un nombre concreto; no demuestra el criterio del plan de que ningún archivo bajo el MVP contenga el documento. Recorrer todos los archivos regulares bajo la copia del MVP y afirmar que ninguno contiene `DOCUMENTO_DE_PRUEBA`.

7. `tests/Generador/Graduar/Corte/PasoPrepararCifradoTest.php:124`: el dataset “sin age” apunta a un directorio sin `islas/<slug>.age.pub`, por lo que rechaza antes de buscar el binario y no prueba esa rama ni que ella no escriba. Preparar un destinatario válido y usar `age-que-no-existe`, comparando el conjunto exacto de archivos antes y después.

8. `verificacion.txt:10533`: faltan las verificaciones finales exigidas por el plan: modos `100755` de ambos binarios falsos, ausencia de `clave.txt`, `*.age`, `aprobacion-firmada.pdf` y `volcado.dump`, estado Git limpio y confirmación de que la skill del arquitecto no fue tocada. Incorporar los comandos de solo inspección y sus salidas; el diff permite inferir parte de ello, pero no sustituye la salida requerida.

VEREDICTO: CAMBIOS
