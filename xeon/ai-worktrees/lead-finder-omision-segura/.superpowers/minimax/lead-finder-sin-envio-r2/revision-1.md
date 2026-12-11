1. `scripts/demo.py:48`: se fija material criptográfico determinista en `SUPPRESSION_HMAC_KEY`. Aunque sea una demo, contradice la prohibición de secretos en código. Generar una clave efímera con `secrets.token_hex(32)` o `os.urandom(32).hex()` en cada ejecución, sin imprimirla.

2. `tests/test_caddy.py:1187-1209`: las pruebas Docker verifican el `410`, el enmascarado y la ausencia de secretos, pero no comprueban los headers de seguridad en respuestas `410` ni `502`. Añadir `assert_security_headers(r)` en ambas pruebas después de validar el estado HTTP.

VEREDICTO: CAMBIOS
1. `scripts/demo.py:48`: se fija material criptográfico determinista en `SUPPRESSION_HMAC_KEY`. Aunque sea una demo, contradice la prohibición de secretos en código. Generar una clave efímera con `secrets.token_hex(32)` o `os.urandom(32).hex()` en cada ejecución, sin imprimirla.

2. `tests/test_caddy.py:1187-1209`: las pruebas Docker verifican el `410`, el enmascarado y la ausencia de secretos, pero no comprueban los headers de seguridad en respuestas `410` ni `502`. Añadir `assert_security_headers(r)` en ambas pruebas después de validar el estado HTTP.

VEREDICTO: CAMBIOS
