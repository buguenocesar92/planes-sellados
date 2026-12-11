# Reporte — md-crud-lote

Worktree `~/ai-worktrees/hefesto-md-crud-lecturas` · rama `fix/md-crud-lecturas` · base `8e932fe`.
Commit: `50d4df5 fix(hefesto-crud): el lote autentica antes de leer el cuerpo`.

## Qué se implementó

`batch_ingest` (`data-py/src/hefesto_crud/factory.py`) dejó de declarar `body: BatchIngestBody` y
recibe `request: Request`. El cuerpo se lee a mano dentro del endpoint, ya pasadas las
dependencias de la ruta (autenticación → step-up → `_limit_body`):

1. `await request.json()`; si lanza `json.JSONDecodeError` o `UnicodeDecodeError` →
   `_error_response([{"field": "", "rule": "type"}])` (422).
2. `BatchIngestBody.model_validate(payload)`; si lanza `PydanticValidationError` →
   `_error_response(_pydantic_errors(exc))` (422).
3. El resto (tope `MAX_BATCH_ROWS`, validación por fila, inserción) no cambió.

Es el mismo patrón que ya usan `create_record` y `update_record`: no se introduce ningún patrón
de diseño nuevo, como pide el plan.

## Causa (verificada en el código de la versión instalada)

- `fastapi/routing.py:471-488` lee y parsea el JSON **antes** de `solve_dependencies`
  (`routing.py:528`): un JSON inválido levantaba `RequestValidationError` → 422 antes de que
  corriera la autenticación.
- La **validación** contra el modelo sí ocurre después (`dependencies/utils.py:704-771` frente a
  `:800`), por eso un cuerpo bien formado pero inválido ya devolvía 401 sin sesión: solo el
  *parseo* JSON era el problema.

## Desviación del plan (una, de formato)

El plan pedía el archivo de test «exactamente así», pero esa redacción no pasa
`ruff format --check .`: la llamada a `make(...)` en una sola línea mide 101 caracteres y el tope
del repo es 100. Se aplicó `ruff format` a ese archivo; el único cambio es esa llamada, sin tocar
aserciones ni lógica. La verificación final del plan exige `ruff format --check .` en verde, y el
formato del repo manda sobre la literalidad del texto.

## Comprobaciones del plan que resultaron innecesarias

- **Aserciones a actualizar**: no hizo falta ninguna. El plan anticipaba que
  `test_hefesto_crud_router.py:188` (`test_batch_ingest_cuerpo_invalido`) comparara el cuerpo
  exacto del 422; solo compara el código de estado, y sigue en verde.
- **Constante `REMATE`**: no hubo que copiarla ni cambiarla. La del plan valida en
  `remate_cierre` con `NOW = 2026-11-26T12:00:00Z` tal cual (`expira_en` es futura respecto del
  reloj), y las aserciones no cambian.

## Evidencia

`verificacion.txt` (códigos de salida reales, todos 0 salvo el rojo esperado):

| Tarea | Comando | Exit |
|---|---|---|
| 1 (rojo) | `pytest tests/test_hefesto_crud_lote.py -q` | 1 (falló, como se esperaba) |
| 1 | `pytest tests/test_hefesto_crud_lote.py -q` | 0 |
| 1 | `pytest -q` | 0 |
| final | `pytest -q && ruff check . && ruff format --check . && mypy src` | 0 |
| final | `red-team-fuzzer .` | 0 |
| final | `universal-pattern-detector --with-semgrep .` | 0 |
| final | `red-team-fuzzer --base HEAD~1 .` | 0 |
| final | `universal-pattern-detector --with-semgrep --base HEAD~1 .` | 0 |
| final | `red-team-fuzzer data-py/src/hefesto_crud/factory.py` | 0 |
| final | `universal-pattern-detector --with-semgrep data-py/src/hefesto_crud/factory.py` | 0 |

El rojo falló exactamente en los tres tests que el arquitecto predijo
(`test_json_roto_sin_sesion_es_401_no_422`, `test_json_roto_sin_auth_dep_es_401_auth_required`,
`test_con_sesion_json_roto_es_422_tipo`); los otros cinco ya pasaban y quedaron como guardia de
regresión.

Los escáneres se corrieron dos veces: contra la base de la rama y contra `HEAD~1` (el commit de
esta tarea), porque el detector excluye `tests/` del alcance. Los 7 hallazgos BAJO que reporta
`universal-pattern-detector` sobre `factory.py` (clase larga, métodos extensos, listas de
parámetros) **son preexistentes**: se comprobó corriendo el detector sobre la versión de base del
archivo (571 líneas, mismos 7 hallazgos) y el archivo ya excedía los umbrales antes de este
cambio. 0 ALTO y 0 MEDIO en todos los casos.

## Fuera de alcance respetado

Solo se tocaron `data-py/src/hefesto_crud/factory.py` y
`data-py/tests/test_hefesto_crud_lote.py`. No se modificaron rutas, README, ni
`data-py/.venv`. Sin push.
