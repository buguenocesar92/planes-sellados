# import-semantica-py — revisión Codex (otra casa), 2026-12-04 07:40

codex
Encontré dos hallazgos medios vigentes en HEAD. El carril no cumple completamente el plan.

1. `data-py/src/hefesto_data/importer/ir_validation.py:142-171` y `data-py/src/hefesto_data/importer/overlay.py:230-239`

   El validador solo tokeniza y balancea paréntesis; no valida la gramática ni la aridad de funciones. Acepta expresiones como `peso_kg +`, `+ peso_kg`, `round(peso_kg, 1, 2)` o incluso espacios.

   Escenario: el API devuelve un IR aparentemente válido, pero el emisor PHP falla después en `CompiladorDeRegla.php` al encontrar tokens sobrantes, expresión incompleta o aridad inválida. Las pruebas no cubren estos casos.

   Severidad: media.

   Corrección: implementar un parser completo en Python, incluyendo operandos, operadores, expresión no vacía y aridad de `round`, `min`, `max` y `abs`; añadir pruebas negativas y alinear la validación con el compilador PHP.

2. `data-py/src/hefesto_data/importer/security_tagger.py:56-110,141-150,186-213` y `generador/Importador/Emisor/FastApiModuleEmitter.php:255-260`

   El diccionario no reconoce campos de credenciales como `password`, `token`, `api_key` o `secret`. Quedan clasificados como `public`, y el emisor los considera campos públicos.

   Escenario: una tabla `users(password)` o `accounts(api_key)` importada con preset `python-fastapi` genera esos campos en `models.py` y `schema_polars.py`, dejándolos disponibles para consumidores posteriores del paquete. Esto contradice la minimización de secretos y datos personales; solo se excluyen PII clasificada y nombres terminados en `_hash`.

   Severidad: media.

   Corrección: introducir clasificación de credenciales con exclusión por defecto de todos los emisores, reconocer nombres y metadatos como `format: password`, y añadir pruebas que verifiquen que nunca aparecen en los artefactos Python/Polars.

No encontré evidencias adicionales de inyección, SSRF, IDOR, path traversal o deserialización insegura en este carril. Los commits posteriores no corrigen ninguno de los dos defectos. La suite completa no pudo ejecutarse porque el entorno de solo lectura impidió a `uv`/`pytest` crear temporales.

REVISION: CAMBIOS
