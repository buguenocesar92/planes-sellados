# Bloqueo — Tarea 2 (sandbox bwrap)

`test_nunca_monta_la_raiz_ni_el_home` (plan, Tarea 2) no puede pasar en este checkout:

    assert not any(str(Path.home()) in argumento for argumento in args)

Los argumentos de bwrap incluyen, por contrato del propio plan y del propio test (`MONTAJES`),
`--ro-bind <str(ARNES)> /arnes/arnes.mjs`, con `ARNES = Path(__file__).resolve().parent / "arnes.mjs"`.
Este worktree vive en `/home/cesar/ai-worktrees/hefesto-traductor-e1/...`, es decir, bajo `Path.home()`
(`/home/cesar`), así que `str(ARNES)` contiene el HOME y la aserción falla. Pasaría solo con un checkout
fuera del HOME (en el CI de GitHub el workspace también cuelga de `/home/runner`, así que tampoco ahí).
No hay forma de cumplirla sin cambiar la aserción, cambiar la ubicación de `ARNES` (que el test usa para
construir lo esperado) o ejecutar los tests desde una ruta fuera del HOME; el plan prohíbe lo primero.

Estado: 16 de 17 tests de `test_oraculo_sandbox.py` en verde (sin omisiones); falla solo ese.
`mypy` y `bandit -q -r src` en 0; `ruff check` y `ruff format --check` en verde.
La Tarea 2 **no se commitea** y la 3 y la 4 no se empezaron. Los archivos de la Tarea 2 quedan sin commit
en el árbol de trabajo (`sandbox.py`, `test_oraculo_sandbox.py`, `fixtures/hostil/dominio.ts`).

Decisión que se necesita del arquitecto: cambiar la aserción (p. ej. comprobar que ningún argumento
**distinto del montaje de ARNES** contiene el HOME) o cambiar de dónde sale la ruta del arnés.
