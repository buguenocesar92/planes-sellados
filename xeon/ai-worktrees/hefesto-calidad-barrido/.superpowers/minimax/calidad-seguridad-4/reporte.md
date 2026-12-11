# Reporte calidad-seguridad-4

- Tarea 1: 746031fa — tests de aceptación copiados con `cp` (diff vacío), job `tests-pgsql` («Pest sobre PostgreSQL») en ci.yml. Clave de prueba tomada del servicio postgres del job `tests` (`sistema_pass`); los `uses:` coinciden con los del job `tests`. Rojo local: 1 falla (HY000/1366), 12 pasan. actionlint, diff y pint en verde.
- Tarea 2: f9bc50fd (commit «seguridad: cada escritura de la API headless en su transacción…»). Transacciones en `store` y `update`, 1366 mapeado a 422, docblock, comentario y CHANGELOG. Unit 13/13, Pint y PHPStan (solo el controlador) sin errores. No hizo falta ajustar el cierre.
- Nota: el archivo nuevo de tests/Unit requirió `git add` previo al `commit --only`.
- No se corrieron Feature, suite completa ni la «Verificación del arquitecto».
