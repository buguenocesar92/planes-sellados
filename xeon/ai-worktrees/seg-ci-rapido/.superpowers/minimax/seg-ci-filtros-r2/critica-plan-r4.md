Revisé el plan contra `tools/ci/cambios-por-ruta.sh`, `tools/ci/ci-listo.sh`, `tests/Unit/FiltrosPorRutaDelCiTest.php`, `tests/Feature/JobsLivianosEnGitHubTest.php`, `ReleaseSinRepetirLaSuiteTest.php` y el `ci.yml` del árbol de trabajo. Lo central se sostiene:

- Los cuatro `if` (`ci.yml:283`, `586`, `926`, `963`) están bien.
- `ci-listo.needs` coincide con los 11 jobs (`ci.yml:1765`).
- La regex de `cambios-terreno` (`ci.yml:1169`) no calza con ningún prefijo exento de Pest.
- La expresión de runner de los jobs livianos coincide con `JobsLivianosEnGitHubTest.php:31`.

Las correcciones de la crítica r1 están en la especificación: `!= develop`, salto por `probado` solo dentro de `PARES_DE_SALTO`, dos pasadas y la comparación de `needs` sin `array_pop`. Queda esto:

1. **El formato de `EXENTOS_DE_PEST` y `EXENTOS_DE_E2E` es ambiguo.** El plan los escribe sin comillas (`EXENTOS_DE_PEST=(vision/app/ vision/tests/ …)`, líneas 83 y 88). El script actual los tiene con comillas simples (`cambios-por-ruta.sh:14-15`). El test actual solo extrae lo que va entre comillas (`FiltrosPorRutaDelCiTest.php:176-182`). Si el implementador copia el texto del plan tal cual, el test lee `[]` y falla, o el implementador «arregla» el test. Además, nada comprueba que cada lista esté declarada UNA sola vez. **Corrección:** fijar las líneas literales `EXENTOS_DE_PEST=('vision/app/' 'vision/tests/' 'transcriptor/app/' 'transcriptor/tests/')` y lo mismo para E2E. El test debe exigir `preg_match_all('/^EXENTOS_DE_PEST=\(/m', $script) === 1` (ídem para E2E y para `PARES_DE_SALTO=`) y extraer con `"/'([^']+)'/"`.

2. **El candado de deriva recorre `node_modules` y `vendor` sin excluirlos.** El plan pide recorrer `e2e/**`, `resources/**` y `tools/**` con `.js`, `.mjs` y `.ts`. El código actual usa `RecursiveDirectoryIterator` sin filtro (`FiltrosPorRutaDelCiTest.php:366`). Si existe `e2e/node_modules` o un `tools/*/node_modules` (en local o en otro job), el candado lee miles de archivos de terceros. Ahí pueden aparecer `Finder` y `'vision'`, `ls-files'` o `->in(` en la misma línea: el resultado sería un falso hallazgo y un `bloqueo.md` espurio. **Corrección:** exigir un `RecursiveCallbackFilterIterator` que descarte los directorios llamados `node_modules`, `vendor` y `.git`, y sumar un caso de control: un `tools/x/node_modules/a.js` temporal con `glob('vision/*')` NO se reporta.

3. **El candado no ve `tests/**` en formatos que no sean `.php`.** La regla de extensiones (líneas 221-223) limita `tests/**` a `.php`, salvo `tests/js/`. Pest ejecuta scripts de `tests/fixtures/` (p. ej. `tests/fixtures/redis-reinicio/`). Un `.sh` o `.py` de fixtures que lea `vision/app` escaparía al candado y `pest=false` saltaría un test que sí depende de ese prefijo. **Corrección:** `tests/**` → `{php,sh,js,mjs,ts,py}`, con un control: un `.sh` temporal bajo `tests/fixtures/` con `vision/app` se detecta.

4. **No queda definido qué imprime `ci-listo.sh` cuando falla.** Las líneas 101-109 dicen «dos pasadas» y «si no, 0 e imprime exactamente una línea por job». No dicen si la segunda pasada se ejecuta cuando la primera encontró un `failure`, ni si los rechazos de salto se acumulan o salen al primero. El caso «`tests` failure + `e2e-android` skipped con terreno=true» solo exige `::error::tests failure`, así que dos implementaciones distintas pasan. **Corrección:**
   - Escribir que ambas pasadas siempre se ejecutan completas y acumulan.
   - Cada job rechazado produce exactamente una línea `::error::<job> …`.
   - El código de salida se decide al final.
   - Añadir el caso «`tests` failure + `redis-reinicio` skipped → la salida contiene `::error::tests failure` Y `::error::redis-reinicio skipped`».

5. **Falta un caso que pruebe el salto por `probado=true` en `e2e`, `vision` y `transcriptor`.** La regla «el salto por `probado=true` aplica SOLO a las claves de `PARES_DE_SALTO`» (línea 106) solo se prueba con `tests` en positivo y con `redis-reinicio`, `seguridad` y `escenarios-terreno` en negativo. Una implementación que mire `probado` solo para `tests` pasa todos los casos y deja rojo un PR develop→main legítimo, donde `ya-probado` salta los cuatro jobs. **Corrección:** añadir el caso «`tests`, `e2e`, `vision` y `transcriptor` skipped con probado=true y las cuatro claves de `cambios` en true → 0, con `probado=true` en las cuatro líneas».

6. **Nota de seguridad, no bloqueante: fijarla en «Fuera de alcance».** `cambios` y `ci-listo` ejecutan los scripts del checkout del propio PR. Un PR puede editar `tools/ci/ci-listo.sh` para que salga 0, o `cambios-por-ruta.sh` para que dé `pest=false`. La regla 4 la aplica el propio script modificado. No es un vector nuevo, porque el PR también puede editar `ci.yml`, pero el plan presenta «CI listo» como el check único que una protección de rama exigiría. **Corrección:** añadir una línea en «Fuera de alcance»: antes de hacer requerido «CI listo», exigir revisión de CODEOWNERS sobre `.github/workflows/` y `tools/ci/`, porque el veredicto lo calcula código que el PR controla.

Verifiqué que `~/.local/share/arquitecto-carriles/lint-workflows.sh` existe y que los patrones citados de `ReleaseSinRepetirLaSuiteTest.php:327-331` y `:369-371` son reales. No pude ejecutar comandos en esta sesión, así que no comprobé de nuevo las mediciones del plan («436 passed», los barridos con grep, las 55 pruebas de node); las tomo como declaradas por el arquitecto.

CRITICA: OBJECIONES
