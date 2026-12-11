# calify-fit-api — pr40-pint (23-nov-2026)

- Rama `bugfix/supply-chain-al-xeon` (PR #40 → develop), commit `d1c32cc` «style: formato Pint en PoliticaDeRunnersTest para que pase el CI». Empujado.
- Causa: `tests/Feature/PoliticaDeRunnersTest.php:38` con tipo de retorno FQCN (`fully_qualified_strict_types`) + orden de `use`.
- Verificación local en `calify-fit-api-runnerci:local` (composer install propio, vendor = lock): `pint --test` PASS 531 files; Pest PoliticaDeRunnersTest 12 passed (42 assertions); suite completa del constructor 1964 passed, 10 skipped.
- Revisión: APROBADO (revisión con Claude Opus; Gemini y Copilot no respondieron en la cadena). Ruta: wt/.superpowers/minimax/pr40-pint/revision-1.md.
- CI del PR: NO corrió. El PR está CONFLICTING con develop (#39 ya fusionado hace lo mismo: provenance al Xeon + candado de runners). Conflictos en `.github/workflows/supply-chain.yml` y `tests/Feature/CiInstalaConTokenAcotadoTest.php`. Hay que decidir si el #40 se cierra como duplicado o si se rebasa conservando solo `PoliticaDeRunnersTest` + `check-workflow-policy.sh`.
