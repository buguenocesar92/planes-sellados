La ronda 2 corrige el único ítem pendiente y no introduce nada nuevo: apruebo.

**Ítem 1 de la revisión anterior (unicidad de `modulos[].id`): corregido.**
- `schemas/mvp/v1.schema.json:60`: la descripción de `modulos` trae el texto pedido: los `id` son únicos y existen en el catálogo con esa versión y sin estar `planificado`, JSON Schema no lo expresa, y lo comprueban el test de contrato y el consumidor.
- `schemas/mvp/README.md:53-70`: existe la sección «Qué exige el esquema y qué exige el consumidor». Dice que el esquema no valida la unicidad de `modulos[].id`, su existencia en el catálogo ni que el módulo no esté `planificado`. La sección de cómo agregar un módulo apunta a ella.
- `schemas/test/mvp.test.mjs:33-74`: tres tests nuevos.
  - Uno fija el comportamiento real: el esquema acepta dos entradas con el mismo `id` y distinta `version`, y el contrato (`revisarModulos`) las rechaza.
  - Los otros dos comprueban que la limitación quedó escrita en el esquema y en el README.
- Los tests del plan siguen intactos, incluidas las 13 mutaciones.

**Verificación (`verificacion.txt`, contrastada con el diff):**
- `cd schemas && npm test` en la fase final: 131 de 131 en verde, salida 0. Son los 128 de la ronda anterior más los 3 nuevos, que aparecen por nombre en la salida (116 a 118).
- `red-team-fuzzer .`: 0 hallazgos, salida 0.
- `universal-pattern-detector --with-semgrep .`: salida 0 con «0 archivos analizados». Es lo esperable, porque el escáner no lee `.json`, `.mjs` ni `tests/`; no certifica nada, pero el cambio no trae código ejecutable fuera de los tests.

**Alcance y seguridad:**
- El incremental toca solo `schemas/mvp/README.md`, `schemas/mvp/v1.schema.json` y `schemas/test/mvp.test.mjs`. No hay PHP, workflows ni cambios en `core`, `statemachine` o `typespec`.
- No hay secretos ni datos personales: el esquema sigue con `additionalProperties: false` y `env_requeridas` solo admite nombres.
- La unicidad de ids y el cruce con el catálogo quedan como obligación del consumidor en F3 (`scaffold mvp`, `graduar`, `desplegar`). Está documentado y fuera de alcance de este plan.

VEREDICTO: APROBADO
