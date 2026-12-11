1. `tools/ci/cambios-por-ruta.sh:12-64`: el plan exige un único `printf` final; hay múltiples `printf` y salidas anticipadas. Consolidar todas las ramas en una variable/advertencia y emitir una sola línea al final.

2. `tests/Unit/FiltrosPorRutaDelCiTest.php:345-621` y `tools/ci/ci-listo.sh:1-53`: no hay tests de comportamiento para `ci-listo.sh`; la verificación solo ejecuta `shellcheck`. Añadir la matriz completa del plan y ejecutarla: éxitos, `skipped` permitido/no permitido, fallos, cancelaciones, resultados nulos/desconocidos, JSON inválido y ausencia de `cambios`.

3. `tests/Unit/FiltrosPorRutaDelCiTest.php:466-472`: el candado de E2E usa una lista exenta hardcodeada y `glob` no cubre recursivamente todos los specs ni `playwright.config.*`. Parsear `EXENTOS_DE_E2E` directamente del script y recorrer todos esos archivos, excluyendo comentarios.

4. `tests/Unit/FiltrosPorRutaDelCiTest.php:353-358,560-566`: los tests solo comprueban dos rutas concretas, no que ninguna ruta de `FAKE_CAMBIOS` aparezca en la salida. Comparar cada ruta inyectada, línea por línea, contra `stdout + stderr` en todos los casos de ambos scripts.

5. `.superpowers/minimax/inv-ci-rapido-r2/plan.md:1` y `.superpowers/minimax/inv-ci-rapido/plan.md:31,181,221`: son cambios fuera de la lista permitida por el plan. Revertir la modificación del plan anterior y retirar el plan r2 del diff de implementación.

6. `verificacion.txt:305-312`: `universal-pattern-detector` informa `0 archivos analizados`, aunque el diff contiene 162 archivos. Reejecutar la verificación con la base/diff correctos y conservar evidencia de que analizó los cambios.

7. `verificacion.txt:1-312`: falta la evidencia final exigida por el plan de un PR real que toque `ci.yml`, con `CI listo` exitoso y medición por job. Ejecutar y registrar esos checks antes de aprobar.

VEREDICTO: CAMBIOS
1. `tools/ci/cambios-por-ruta.sh:12-64`: el plan exige un único `printf` final; hay múltiples `printf` y salidas anticipadas. Consolidar todas las ramas en una variable/advertencia y emitir una sola línea al final.

2. `tests/Unit/FiltrosPorRutaDelCiTest.php:345-621` y `tools/ci/ci-listo.sh:1-53`: no hay tests de comportamiento para `ci-listo.sh`; la verificación solo ejecuta `shellcheck`. Añadir la matriz completa del plan y ejecutarla: éxitos, `skipped` permitido/no permitido, fallos, cancelaciones, resultados nulos/desconocidos, JSON inválido y ausencia de `cambios`.

3. `tests/Unit/FiltrosPorRutaDelCiTest.php:466-472`: el candado de E2E usa una lista exenta hardcodeada y `glob` no cubre recursivamente todos los specs ni `playwright.config.*`. Parsear `EXENTOS_DE_E2E` directamente del script y recorrer todos esos archivos, excluyendo comentarios.

4. `tests/Unit/FiltrosPorRutaDelCiTest.php:353-358,560-566`: los tests solo comprueban dos rutas concretas, no que ninguna ruta de `FAKE_CAMBIOS` aparezca en la salida. Comparar cada ruta inyectada, línea por línea, contra `stdout + stderr` en todos los casos de ambos scripts.

5. `.superpowers/minimax/inv-ci-rapido-r2/plan.md:1` y `.superpowers/minimax/inv-ci-rapido/plan.md:31,181,221`: son cambios fuera de la lista permitida por el plan. Revertir la modificación del plan anterior y retirar el plan r2 del diff de implementación.

6. `verificacion.txt:305-312`: `universal-pattern-detector` informa `0 archivos analizados`, aunque el diff contiene 162 archivos. Reejecutar la verificación con la base/diff correctos y conservar evidencia de que analizó los cambios.

7. `verificacion.txt:1-312`: falta la evidencia final exigida por el plan de un PR real que toque `ci.yml`, con `CI listo` exitoso y medición por job. Ejecutar y registrar esos checks antes de aprobar.

VEREDICTO: CAMBIOS
