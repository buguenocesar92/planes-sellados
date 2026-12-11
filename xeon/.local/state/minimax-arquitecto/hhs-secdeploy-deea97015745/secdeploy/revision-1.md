# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea final): cd deploy && uv run --extra dev pytest -q && bash smoke.sh
2. Verificación en rojo (tarea 2, exit 1): cd deploy && uv run --extra dev pytest -q && for s in core bot voice agent; do docker build -q -t hhs-$s:digest services/$s >/dev/null || exit 1; done
3. Verificación en rojo (tarea final, exit 2): for s in core bot voice agent; do (cd services/$s && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy --strict src) || exit 1; done && cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy --strict . && shellcheck smoke.sh && shellcheck scripts/*.sh
VEREDICTO: CAMBIOS
