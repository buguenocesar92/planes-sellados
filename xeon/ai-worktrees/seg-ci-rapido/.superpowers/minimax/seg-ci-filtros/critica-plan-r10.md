Revisé el plan contra `.github/workflows/ci.yml` y contra los tests que lo vigilan: `JobsLivianosEnGitHubTest`, `RunnersPropiosDelCiTest`, `ReleaseSinRepetirLaSuiteTest` y `VersionDePythonFijadaPorDigestTest`. Las referencias citadas se sostienen:

- **Filtros existentes:** el de `cambios-terreno` está en `ci.yml:1103-1146` y su regex en la línea 1142. La condición del emulador está en `ci.yml:1158`.
- **Auditorías:** `composer audit` y `npm audit` están en `ci.yml:390-392` y `483-487`.
- **Checkout:** el SHA fijado de checkout es el de `ci.yml:1110`.
- **Tests existentes:** la lista de jobs livianos está en `JobsLivianosEnGitHubTest.php:31`, la prohibición de `permissions` en `RunnersPropiosDelCiTest.php:141-148` y los patrones de `skip` y `false` en `ReleaseSinRepetirLaSuiteTest.php:327-331` y `369-371`.
- **Herramientas:** `jq` está en `provisionar.sh:57` y `lint-workflows.sh` existe.

Las reglas del filtro y sus casos (a–z, g2, r–r4, s) son coherentes entre sí. No encontré riesgos de inyección en los outputs: solo valen `true`/`false`, las rutas nunca se imprimen y `BASE_DEL_PR` se valida.

Quedan tres objeciones:

1. **Un test pasaría aunque el `if:` estuviera mal escrito (FiltrosPorRutaDelCiTest, sección «Estructura»).** El plan exige que el `if` de `tests`, `e2e`, `vision` y `transcriptor` *contenga* `!cancelled()`, `needs.ya-probado.outputs.probado != 'true'` y `needs.cambios.outputs.<clave> != 'false'`. Hoy esa línea es `ci.yml:256` (y `559`, `899`, `936`). Hay dos implementaciones incorrectas que pasan igual:
   - La condición nueva pegada fuera de `${{ … }}`: el `if` queda como texto y siempre es verdadero. actionlint lo detecta, pero el test no.
   - Una mezcla con `||`, por ejemplo `${{ !cancelled() && needs.ya-probado.outputs.probado != 'true' || needs.cambios.outputs.pest != 'false' }}`. Contiene las tres subcadenas y además rompe la omisión por `ya-probado` en la release.

   **Corrección:** cambiar el `contains` por igualdad exacta, para cada par job→clave:
   `$job['if'] === "\${{ !cancelled() && needs.ya-probado.outputs.probado != 'true' && needs.cambios.outputs.<clave> != 'false' }}"`.
   En la sección de `ci.yml` del plan, escribir literal la línea `if:` final de los cuatro jobs en vez de «a su `if:` actual se agrega».

2. **El candado contra la deriva de Pest no cubre todos los archivos de test.** Hoy recorre `resources/**/*.test.ts` y `e2e/**/*.vitest.ts`. Le faltan `resources/**/*.test.tsx`, `resources/**/*.vitest.ts(x)` y `*.test.js` bajo `resources/`, que Vitest también corre en el job de Pest (`ci.yml:513`). Además, solo busca las subcadenas literales `vision/app` y similares. Un test nuevo que lea `base_path('vision')` o `dirname(...).'/vision'` y recorra el directorio leería `vision/app/` sin que el candado lo note.

   **Corrección:**
   - Ampliar el recorrido a `resources/**/*.{test,vitest}.{ts,tsx,js}` y `e2e/**/*.vitest.ts`.
   - Hacer que falle también ante una línea que no sea comentario y que combine `vision` o `transcriptor` como directorio (`/['"\/](vision|transcriptor)['"\/]?\s*\)?/` junto a `glob(`, `scandir(`, `RecursiveDirectoryIterator`, `Finder`, `readdir` o `allFiles`), con el mismo mensaje «saca ese prefijo de EXENTOS_DE_PEST».
   - Agregar un caso de control: un archivo temporal con `glob(base_path('vision').'/*')` debe ser detectado. Así el candado se prueba fallando.

3. **Un CI rojo sin ningún test rojo.** `cambios` y `cambios-terreno` corren `git diff` cada uno por su lado. Si el de `cambios-terreno` falla (y por eso da `terreno=true`) mientras `cambios` sí obtiene el diff y da `pest=false`, el emulador queda saltado por `ci.yml:1158` y `ci-listo` sale 1 con `::error::e2e-android skipped`. Nadie sabrá por qué. Es raro y falla del lado seguro, pero el mensaje no lo explica.

   **Corrección:** en `ci-listo.sh`, cuando el rechazo sea `e2e-android skipped` con `terreno=true` y `tests` saltado por `pest=false`, imprimir `::error::e2e-android skipped (tests saltado por pest=false con terreno=true: relanzar la corrida)`. Agregar ese caso a los tests de `ci-listo.sh` (sale 1 y el mensaje contiene `relanzar`).

CRITICA: OBJECIONES
