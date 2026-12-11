# Reporte plat-polars2

## Tarea 1
- `analytics/requirements.txt`: `polars==2.2.0` y `polars-runtime-32==2.2.0` (el runtime 2.2.0 existe según `pip index versions polars-runtime-32`).
- `analytics/tests/test_serie.py`: caso nuevo `test_serie_contrato_de_columnas_y_dtypes`. Fija columnas y dtypes de `_frame_serie` (fecha Datetime naive, serie String, valor Float64, también con frame vacío) y los tipos de la respuesta de `/serie`. Solo se agregó; no se tocó ningún caso existente.
- Línea base: con el venv `~/ai-worktrees/.venvs/plat-polars1` (polars 1.44.2) el caso nuevo pasa ANTES del bump (11 passed; los 10 originales también).
- `app.py` NO se modificó.

## Migración polars 2.0 (context7, guía upgrade/2.md)
Cambios que documenta la guía y que se revisaron contra app.py: `melt`→`unpivot`, `with_row_count`→`with_row_index`, `join(join_nulls=)`→`nulls_equal`, `from_dataframe(allow_copy)`, `read_ipc(memory_map)` y `__dataframe__`. Ninguno aplica: app.py no usa esas APIs. La doc indexada no tenía versión 2.0 y devolvió la actual, así que la lista es parcial; lo concluyente son los tests.
Las APIs que sí usa (`str.to_datetime("%+")`, `dt.replace_time_zone`, `datetime_range`, `group_by_dynamic`, `dt.weekday`) corren sin errores ni warnings de polars en 2.2.0.

## Commits
- `95386c1` analytics: sube polars y polars-runtime-32 a 2.2.0 juntos y fija el contrato de dtypes de /serie

## Verificaciones
- Tarea 1 `--rojo` (requirements subido, app.py sin adaptar): exit 0, 11 passed. **No hubo rojo**: los tests pasan con polars 2.2.0 sin adaptar nada.
- Tarea 1 verde: exit 0, 11 passed (2 warnings de fastapi/starlette, no de polars).
- final `red-team-fuzzer .`: exit 0, 0 hallazgos.
- Pendiente del arquitecto: push, PR, CI (imagen `python:3.14-slim` y `make test-analytics` en GitHub).

## Datos
No se contrastaron datos reales; solo los datos sintéticos de los tests (no hay datos de cliente en este plan).

## Desvíos
Ninguno.
