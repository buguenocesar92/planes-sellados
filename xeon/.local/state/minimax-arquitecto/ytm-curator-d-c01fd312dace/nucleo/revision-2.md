1. `ytm_curator/engines/folders.py:74-80`: si un contexto queda vacío y su ID guardado apunta a una playlist que el usuario eliminó, `_sync()` llama a `ensure_playlist()` y crea una nueva playlist vacía. Esto contradice que las carpetas sin miembros no se creen y puede recrear contenido borrado. Corrección: comprobar que el ID siga presente en la biblioteca; si no, omitir la sincronización. Añadir una prueba equivalente a la de playlist de género eliminada.

2. `tests/test_ai_curator.py:55-64`: la prueba de protección contra prompt injection solo cuenta etiquetas de cierre; no verifica que `<` y `>` sean reemplazados por `‹` y `›`, como exige el plan. Corrección: afirmar explícitamente que el título contiene `‹/datos_usuario›` y que el bloque no contiene la cadena sin escapar.

VEREDICTO: CAMBIOS
1. `ytm_curator/engines/folders.py:74-80`: si un contexto queda vacío y su ID guardado apunta a una playlist que el usuario eliminó, `_sync()` llama a `ensure_playlist()` y crea una nueva playlist vacía. Esto contradice que las carpetas sin miembros no se creen y puede recrear contenido borrado. Corrección: comprobar que el ID siga presente en la biblioteca; si no, omitir la sincronización. Añadir una prueba equivalente a la de playlist de género eliminada.

2. `tests/test_ai_curator.py:55-64`: la prueba de protección contra prompt injection solo cuenta etiquetas de cierre; no verifica que `<` y `>` sean reemplazados por `‹` y `›`, como exige el plan. Corrección: afirmar explícitamente que el título contiene `‹/datos_usuario›` y que el bloque no contiene la cadena sin escapar.

VEREDICTO: CAMBIOS
