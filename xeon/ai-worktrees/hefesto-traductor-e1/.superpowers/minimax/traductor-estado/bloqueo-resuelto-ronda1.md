# Bloqueo parcial — tarea 4, `pest --testsuite=Generador`

`~/bin/carga-segura tr-estado-4 -- php -d memory_limit=1G vendor/bin/pest --testsuite=Generador` sale con 1:
1 fallo de 9525 aserciones, ajeno a este carril.

- Test: `tests/Generador/ImportadorNoViajaAProyectosTest.php:72`, «ningún test del importador vive fuera de
  data-py/tests/importer».
- Lo marcan `data-py/tests/traductor/test_observar_modulo.py:199` (`from hefesto_data.importer.ir_validation import
  ir_errors`) y `data-py/tests/traductor/test_observar_cli.py:245` (`"hefesto_data.importer.scanner"`).
- Los dos archivos vienen del carril 3b (último commit que los toca: `f05dc3a5`), anterior a la base de este carril
  (`e2e8deab`). Este carril no los modifica (`git diff --name-only e2e8deab -- data-py/tests` solo lista
  `test_observar_vistos.py`, que no menciona `hefesto_data.importer`).
- Están fuera del alcance de este plan (`data-py/tests/traductor/test_observar_vistos.py` es el único test de
  Python permitido), así que no se corrigen aquí. Decisión para el arquitecto: mover esas referencias o ampliar la
  excepción del test (el CI ya excluye `traductor` del diff de data-py).

El resto del cierre de la tarea 4 se corrió igual.
