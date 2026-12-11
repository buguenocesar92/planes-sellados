# Revisión 1 — compuertas mecánicas
1. Verificación en rojo (tarea 2, exit 1): ~/bin/carga-segura tc-t2-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/MotorDeEsquemaTest.php
2. Verificación en rojo (tarea 2, exit 1): ~/bin/carga-segura tc-t2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G generador/Traductor
3. Verificación en rojo (tarea 4, exit 1): ~/bin/carga-segura tc-t4-lint -- bash -c "cd data-py && uv run --locked --all-extras ruff check . && uv run --locked --all-extras ruff format --check . && uv run --locked --all-extras mypy && uv run --locked --all-extras bandit -q -r src"
4. Tarea 6 sin verificación en verde.
VEREDICTO: CAMBIOS
