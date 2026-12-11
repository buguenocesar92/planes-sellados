# import-endurecimiento — revisión Codex (otra casa), 2026-12-04 11:35

codex
Resultado: los commits implementan el plan en los caminos probados, pero quedan dos defectos vigentes en HEAD.

1. **Media — amplificación de enums en la API**

   `data-py/src/hefesto_data/importer/synthesizer.py:425`

   El límite de 100.000 valores solo se aplica en `build_resumen()`, usado por el escáner. `synthesize()` acepta directamente un resumen válido de hasta 2 MiB y `_enum_values()` (`:145`) copia el mismo enum para cada columna; luego `_field()` (`:370`) lo normaliza otra vez.

   Escenario: un enum compartido de 100.000 valores referenciado por decenas de columnas pasa el esquema y puede multiplicar memoria, CPU y tamaño de respuesta hasta agotar el worker autenticado.

   Corrección: aplicar el presupuesto de enums también antes de sintetizar/API, contando referencias efectivas, y devolver 422 cuando se exceda. Falta un test específico sobre `POST /extract-ir`.

2. **Baja — `validate_resumen()` aún acepta números no finitos**

   `data-py/src/hefesto_data/importer/summary.py:138`

   Usa `Draft202012Validator` sin el comprobador estricto de números. Un resumen construido directamente con `float("inf")` o `NaN` se valida; `dumps_resumen()` (`:151`) puede emitir entonces `Infinity`/`NaN`, que no es JSON estricto.

   El flujo normal del scanner lo evita mediante `build_resumen()`, y `synthesize()` sí usa validación estricta. El test existente solo prueba `schema_errors()`, no `validate_resumen()`.

   Corrección: compartir el validador estricto y añadir pruebas directas para `validate_resumen()` y `dumps_resumen()`.

No observé hallazgos vigentes de inyección, SSRF, IDOR, traversal, deserialización insegura ni fuga directa de secretos/PII. Los commits posteriores no corrigen estos dos puntos.

REVISION: CAMBIOS
