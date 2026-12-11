1. `infra/asterisk/tests/ci-imagen.bats:10-12`: `setup()` ignora `WF_OVERRIDE`, por lo que las mutaciones del workflow no prueban el archivo temporal indicado por el plan. Corrección exacta: usar `WF="${WF_OVERRIDE:-$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml}"` y ejecutar ambas mutaciones esperando fallo.

2. [REPETIDO] `infra/asterisk/tests/ci-imagen.bats:98-120`: `c7` valida pares y cuenta `:`, pero acepta comentarios dentro de `env:` y no compara el bloque completo. Corrección: extraer únicamente `env:` y comparar su contenido exactamente con los 11 pares esperados.

3. `.superpowers/minimax/asterisk-endurecido-r3/verificacion.txt:136-161`: la verificación reporta `1..9`, pero el archivo actual tiene 10 tests (`c10` en `ci-imagen.bats:189-193`); por tanto, `c10` no quedó verificado. Corrección: repetir la suite sobre el estado actual y registrar `1..10`, incluyendo `c10`, además de las pruebas de mutación con `WF_OVERRIDE`.

No encontré problemas adicionales de inyección, IDOR, SSRF, secretos ni cambios fuera del alcance planificado.

VEREDICTO: CAMBIOS
1. `infra/asterisk/tests/ci-imagen.bats:10-12`: `setup()` ignora `WF_OVERRIDE`, por lo que las mutaciones del workflow no prueban el archivo temporal indicado por el plan. Corrección exacta: usar `WF="${WF_OVERRIDE:-$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml}"` y ejecutar ambas mutaciones esperando fallo.

2. [REPETIDO] `infra/asterisk/tests/ci-imagen.bats:98-120`: `c7` valida pares y cuenta `:`, pero acepta comentarios dentro de `env:` y no compara el bloque completo. Corrección: extraer únicamente `env:` y comparar su contenido exactamente con los 11 pares esperados.

3. `.superpowers/minimax/asterisk-endurecido-r3/verificacion.txt:136-161`: la verificación reporta `1..9`, pero el archivo actual tiene 10 tests (`c10` en `ci-imagen.bats:189-193`); por tanto, `c10` no quedó verificado. Corrección: repetir la suite sobre el estado actual y registrar `1..10`, incluyendo `c10`, además de las pruebas de mutación con `WF_OVERRIDE`.

No encontré problemas adicionales de inyección, IDOR, SSRF, secretos ni cambios fuera del alcance planificado.

VEREDICTO: CAMBIOS
