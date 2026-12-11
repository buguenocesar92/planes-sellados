# ferias-api-graneros: develop en verde (2026-12-04)

PR #137 → develop, merge 1d94bd8. El CI de develop está en verde: Pint + Pest, E2E, reinicio de Redis, Trivy y gitleaks.

- **Test de alta única por RUT:** la fecha quedó fija (`travelTo`), con un test que avisa si la fecha deja de servir.
- **Reloj fijo:** queda fijado en 2026-12-04 06:58 para todo `tests/Feature/Ferias` y para los tests de fuera que dependían de la fecha.
- **Cuelgue de Pest:** el reloj fijo dejaba colgado `Lock::block()`, que mide el tiempo con Carbon, y el CI llegaba a su tope de 30 minutos. Se resolvió con `Sleep::fake(syncWithCarbon: true)`. El test de concurrencia y el de piso de tiempo contra la enumeración siguen usando esperas reales.
- **CD:** el nombre de la imagen va en minúsculas (`${GITHUB_REPOSITORY,,}`). Hubo que hacerlo desde que el repo pasó a la organización.
- **CI:** se fijó `fs.protected_regular=1` en el runner hospedado y quedó vacía la lista de excepciones de npm audit.

Construyó Sonnet, porque Codex no tenía cuota, y revisó Opus con la excepción escrita. Falta la confirmación de Codex.
Pendiente, fuera de alcance: hay una fuga de filas en `activity_log` cuando `tests/Feature/Ferias` corre antes que `CentroDeOperacionesTest` en el mismo proceso. En el orden normal de la suite no aparece.
