1. `tests/ReintentoConTopeTest.php:66`: `toBeLessThanOrEqual(3)` permite cero reintentos reales y no prueba que el primer reintento vuelva a consultar. Cambiarlo por `toBe(3)`.

2. `tests/AlcanceEnSqlTest.php:80-147`: no se prueban scopes globales ni registros soft-deleted, aunque son criterios explícitos. Agregar fixtures y casos que verifiquen la preservación del scope y ambos valores de `subject_returns_soft_deleted_models`.

VEREDICTO: CAMBIOS
1. `tests/ReintentoConTopeTest.php:66`: `toBeLessThanOrEqual(3)` permite cero reintentos reales y no prueba que el primer reintento vuelva a consultar. Cambiarlo por `toBe(3)`.

2. `tests/AlcanceEnSqlTest.php:80-147`: no se prueban scopes globales ni registros soft-deleted, aunque son criterios explícitos. Agregar fixtures y casos que verifiquen la preservación del scope y ambos valores de `subject_returns_soft_deleted_models`.

VEREDICTO: CAMBIOS
