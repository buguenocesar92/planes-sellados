1. [REPETIDO] `tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php:205`: solo se prueba que `age` termine con código 7; ningún test hace que la construcción o ejecución de `Process` lance. La corrección anterior exigía comprobar que ese `Throwable` se convierte en rechazo. Agregar un fallo determinista mediante una fábrica/ejecutor inyectable y afirmar rechazo, texto plano intacto y ausencia de temporales.

2. `generador/Graduar/Corte/BorradoSeguro.php:63`: si `fstat()` devuelve `false`, el código asume tamaño cero y un solo enlace, y puede eliminar el archivo sin sobrescribirlo ni comprobar enlaces duros. Comprobar explícitamente ese resultado, cerrar la manija y lanzar `ErrorDeGraduacion` antes de escribir o borrar. Agregar un stream wrapper cuyo `stream_stat()` falle y verificar cero escrituras y cero `unlink()`.

3. `generador/Graduar/Corte/PasoAprobacionDelCliente.php:73`: `json_decode(..., true)` convierte tanto `{}` como `[]` en `[]`; `array_is_list()` hace que el objeto JSON vacío sea informado erróneamente como “no es un objeto JSON válido”, en vez de pasar a las reglas de campos obligatorios. Distinguir primero `stdClass` de lista/escalar y luego convertir el objeto a arreglo. Agregar casos separados para `{}` y `[]`, con sus motivos exactos.

4. `generador/Graduar/ValidadorDeGraduacion.php:190`: una `categorias` asociativa no es una lista válida, pero `categoriasDeDatosPersonales()` la considera no vacía y añade indebidamente el error de plan básico, divergente del plan y del esquema JSON. Devolver categorías únicamente cuando `is_array($categorias) && array_is_list($categorias)`. Agregar un test que espere solamente `datos_personales.categorias: tiene que ser una lista de textos.` para un objeto asociativo.

VEREDICTO: CAMBIOS
1. [REPETIDO] `tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php:205`: solo se prueba que `age` termine con código 7; ningún test hace que la construcción o ejecución de `Process` lance. La corrección anterior exigía comprobar que ese `Throwable` se convierte en rechazo. Agregar un fallo determinista mediante una fábrica/ejecutor inyectable y afirmar rechazo, texto plano intacto y ausencia de temporales.

2. `generador/Graduar/Corte/BorradoSeguro.php:63`: si `fstat()` devuelve `false`, el código asume tamaño cero y un solo enlace, y puede eliminar el archivo sin sobrescribirlo ni comprobar enlaces duros. Comprobar explícitamente ese resultado, cerrar la manija y lanzar `ErrorDeGraduacion` antes de escribir o borrar. Agregar un stream wrapper cuyo `stream_stat()` falle y verificar cero escrituras y cero `unlink()`.

3. `generador/Graduar/Corte/PasoAprobacionDelCliente.php:73`: `json_decode(..., true)` convierte tanto `{}` como `[]` en `[]`; `array_is_list()` hace que el objeto JSON vacío sea informado erróneamente como “no es un objeto JSON válido”, en vez de pasar a las reglas de campos obligatorios. Distinguir primero `stdClass` de lista/escalar y luego convertir el objeto a arreglo. Agregar casos separados para `{}` y `[]`, con sus motivos exactos.

4. `generador/Graduar/ValidadorDeGraduacion.php:190`: una `categorias` asociativa no es una lista válida, pero `categoriasDeDatosPersonales()` la considera no vacía y añade indebidamente el error de plan básico, divergente del plan y del esquema JSON. Devolver categorías únicamente cuando `is_array($categorias) && array_is_list($categorias)`. Agregar un test que espere solamente `datos_personales.categorias: tiene que ser una lista de textos.` para un objeto asociativo.

VEREDICTO: CAMBIOS
