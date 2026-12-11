1. **`src/xeon_rc/paneles.py:108-113`** — Si `.git` es una FIFO, el código la trata como archivo y `git.open("rb")` puede bloquear indefinidamente durante el traspaso. Antes de leer, acepta únicamente archivos regulares; para evitar una sustitución entre comprobación y apertura, abre sin bloqueo y verifica el tipo con `fstat`. Añade una prueba con `.git` como FIFO que confirme que `panel_permitido` devuelve `False` sin bloquear. Las verificaciones reportan 414 tests aprobados, pero no cubren este caso.

VEREDICTO: CAMBIOS
