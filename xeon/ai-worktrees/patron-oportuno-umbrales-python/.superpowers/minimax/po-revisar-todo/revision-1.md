# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea 3): .venv/bin/ruff check src/patron_oportuno/revision.py src/patron_oportuno/flanco.py tests/test_revision_base.py
2. Verificación interrumpida (tarea final): red-team-fuzzer --base 3d92d22 .
3. Verificación en rojo (tarea 3, exit 1): grep -nE "subprocess|\"diff\"" src/patron_oportuno/revision.py
VEREDICTO: CAMBIOS
