Revisión completada contra el plan sellado (`plan.md`):

- **Contrato y corrección (`data-py/src/hefesto_crud/factory.py:457-470`)**: `batch_ingest` reemplaza el parámetro `body: BatchIngestBody` por `request: Request`, de modo que FastAPI ejecuta primero la cadena de dependencias `writes` (`auth_dep`/`_auth_required` → `step_up_dep` → `_limit_body`) antes de leer o parsear el cuerpo. Dentro del endpoint se lee `await request.json()` capturando `(json.JSONDecodeError, UnicodeDecodeError)` para responder `422` con `[{"field": "", "rule": "type"}]`, y luego se valida `BatchIngestBody.model_validate(payload)` capturando `PydanticValidationError` con `_error_response(_pydantic_errors(exc))`, manteniendo intacta la lógica posterior.
- **Tests (`data-py/tests/test_hefesto_crud_lote.py:1-95`)**: cubre los 8 escenarios especificados en el plan (JSON roto sin sesión, JSON roto sin `auth_dep`, forma inválida sin sesión, cuerpo gigante sin sesión, y sus contrapartes con sesión válida para `422`, `413` y `200`).
- **Verificaciones (`verificacion.txt`)**: se registraron la corrida en rojo (con fallo exacto en los 3 tests previstos), el paso a verde del archivo y de la suite completa, `ruff check .`, `ruff format --check .`, `mypy src`, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` sin hallazgos altos ni medios.
- **Alcance y seguridad (`diff.patch`, `log.txt`)**: cambios limitados exclusivamente a `data-py/src/hefesto_crud/factory.py` y `data-py/tests/test_hefesto_crud_lote.py`, commit en español sin atribución a IA y sin exposición de secretos.

VEREDICTO: APROBADO
