# Bloqueo req-datapy-mock-llm

## Tarea 1: el gate `ruff check .` no pasa por el test de aceptación del plan

Lo implementado cumple la tarea; lo que falla es solo el lint, y lo causa el archivo que el plan fija tal cual.

- Rojo (`verificar.sh … 1 --rojo`): los dos tests `modo_mock` fallan con
  `Left contains one more item: <Request('POST', 'https://api.anthropic.com/v1/messages')>`. Como esperaba el plan.
- Código: `data-py/src/hefesto_requerimientos/api.py`, en `app_desde_entorno()`, el proveedor es `None` cuando
  `REQUERIMIENTOS_MODO == "mock"`. Comentario de una línea con el porqué. `data-py/README.md` fila `REQUERIMIENTOS_MODO`.
- Verde: `pytest tests/test_requerimientos_mock_llm.py` → `4 passed`; `mypy` → `Success: no issues found in 22 source files`;
  `ruff format --check .` → `38 files already formatted`.
- **Falla**: `ruff check .` → `Found 2 errors`, ambos en `data-py/tests/test_requerimientos_mock_llm.py`, que es el test
  copiado del plan:
  - `tests/test_requerimientos_mock_llm.py:1` I001 imports sin ordenar (`hefesto_requerimientos.anonimizador` debe ir antes
    de `hefesto_requerimientos.api`).
  - `tests/test_requerimientos_mock_llm.py:27` E501 la docstring de `salientes` mide 101 columnas (límite 100).
  El resto de `tests/` pasa `ruff check` sin errores (`ruff check tests/ --statistics` solo muestra estos dos), así que no
  es un problema del repo: el test del plan no cumple la regla de lint del proyecto.

Por qué no lo corregí: el plan dice que el test «se copia tal cual (solo se admite `ruff format`)», y `ruff format` no
arregla ni I001 ni E501. Arreglarlo con `ruff check --fix` o acortando la docstring cambiaría el test de aceptación, que
el plan prohíbe tocar. No lo improvisé.

Decisión que necesito de Claude: (a) autorizar un ajuste mínimo de lint sobre el test (reordenar los dos imports y acortar
la docstring, sin cambiar ningún caso ni aserción), o (b) cambiar el plan para exentar ese archivo, o (c) aceptar el gate
en rojo solo para ese archivo. Hasta entonces la Tarea 1 no está cerrada y **no hice commit** de ella: los cambios quedan
en el árbol de trabajo (`api.py`, `README.md`, `tests/test_requerimientos_mock_llm.py`) para revisión.

## Tarea 2: cobertura de regresión

- Verde: `pytest tests/test_requerimientos_mock_llm.py -k content_length -v` → `2 passed`. Los dos tests pasan desde el
  inicio, sin cambio de código, como dice el plan.
- No hay cambio propio que commitear: los tests ya están en el archivo de la Tarea 1.

## Verificación final (`final`)

- La cadena `uv lock --check && ruff check . && …` se corta en `ruff check .` (mismo error de arriba), así que `uv lock`
  pasó, pero `ruff format --check`, `mypy`, `bandit` y `pytest` con `HEFESTO_TSP_DIR` no llegaron a ejecutarse dentro de esa
  cadena. Salida registrada en `verificacion.txt` con `exit=1`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` no se han corrido todavía.
