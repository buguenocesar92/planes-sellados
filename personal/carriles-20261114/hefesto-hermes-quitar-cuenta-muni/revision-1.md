1. `tests/test_sin_cuenta_municipal.py:40-75`: no coincide con el contenido exacto del plan; agrega `MENCIONES_PERMITIDAS` y excluye referencias municipales en otros tests. Esto debilita el candado que debía detectar cualquier mención en tests vivos. Corrección: eliminar esa allowlist y filtrar únicamente según `PATRON.search(linea)`, como especifica el plan.

2. `tests/chat-hermes.bats:34,51,56,58`: el commit adicional `c04e530` modifica tests preexistentes fuera de las tres tareas y deja cuatro commits cuando el plan exige tres. Corrección: incorporar ese saneamiento de fixtures dentro del commit de la Tarea 2 y conservar el historial esperado, sin cambiar la semántica de las aserciones.

VEREDICTO: CAMBIOS
1. `tests/test_sin_cuenta_municipal.py:40-75`: no coincide con el contenido exacto del plan; agrega `MENCIONES_PERMITIDAS` y excluye referencias municipales en otros tests. Esto debilita el candado que debía detectar cualquier mención en tests vivos. Corrección: eliminar esa allowlist y filtrar únicamente según `PATRON.search(linea)`, como especifica el plan.

2. `tests/chat-hermes.bats:34,51,56,58`: el commit adicional `c04e530` modifica tests preexistentes fuera de las tres tareas y deja cuatro commits cuando el plan exige tres. Corrección: incorporar ese saneamiento de fixtures dentro del commit de la Tarea 2 y conservar el historial esperado, sin cambiar la semántica de las aserciones.

VEREDICTO: CAMBIOS
