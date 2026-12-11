# Bloqueo — traductor-e1-integracion-r3 (Tarea final, línea 2 de Pest)

Tareas 1 (9092f139) y 2 (c17787ed) en verde y commiteadas. La Tarea final sale roja en:

    ~/bin/carga-segura e1i3-f-pest -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/GeneradoEnPullRequestTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php

Salida (rc=1):

    FAILED  Tests\Generador\ImportadorNoViajaAProyectosTest > it ningún test del importador vive fuera de data-py/tests/importer
    Failed asserting that two arrays are identical.
    -Array &0 []
    +Array &0 [
    +    0 => 'traductor/test_observar_cli.py',
    +    1 => 'traductor/test_traductor_credenciales.py',
    +]
    at tests/Generador/ImportadorNoViajaAProyectosTest.php:72

## Causa: el plan se contradice

- `tests/Generador/ImportadorNoViajaAProyectosTest.php:59-73` (candado existente) rechaza cualquier `.py` de
  `data-py/tests/` fuera de `importer/` cuyo texto contenga `hefesto_data.importer`.
- Los tests literales del plan lo contienen:
  - A (`test_traductor_credenciales.py:5`): `from hefesto_data.importer.security_tagger import CREDENTIAL`.
  - B y C (añadidos al final de `test_observar_cli.py`): `from hefesto_data.importer.ir_validation import ir_errors`
    y `from hefesto_data.importer.security_tagger import CREDENTIAL`.
- En la Tarea 1 el mismo comando salió verde porque A/B/C aún no existían.
- El código de producción (`lector/datos.py`, `observar/nucleo.py`) importa del importador sin problema: el candado
  solo mira `data-py/tests`.

## Opciones para el arquitecto (no apliqué ninguna: es cambiar tests del plan o un candado existente)

1. Que los tests no nombren el módulo: importar `CREDENTIAL`/`ir_errors` por una reexportación del traductor
   (p. ej. `from hefesto_data.traductor.lector.datos import CREDENTIAL` —ya está importado ahí— y
   `from hefesto_data.traductor.observar.nucleo import ir_errors`, también importado ahí), o comparar contra el dict
   literal de `CREDENTIAL`.
2. Ampliar el candado para eximir `traductor/` (ambos se excluyen juntos de los proyectos generados), lo que toca un
   test existente y su intención.

La opción 1 es la más chica y no relaja nada. Hace falta un re-plan o una r4.

Estado de la Tarea final: 1, 3–10 verdes (escáneres: red-team 0 ALTO/0 MEDIO; pattern-detector rc=0, solo un BAJO
de 13 ramas que el plan ya descartó como patrón). Solo la 2 está en rojo.
