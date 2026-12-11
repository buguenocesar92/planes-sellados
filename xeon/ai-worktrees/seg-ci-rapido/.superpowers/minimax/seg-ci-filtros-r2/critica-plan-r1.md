## Crítica del plan `seg-ci-filtros-r2`

Revisé el plan contra `tools/ci/cambios-por-ruta.sh`, `tools/ci/ci-listo.sh` y `.github/workflows/ci.yml` (sin commit, en el árbol), más `tests/Feature/JobsLivianosEnGitHubTest.php` y `tests/Unit/FiltrosPorRutaDelCiTest.php`. Lo que el plan dice de `ci.yml` coincide con el archivo: los `if` literales en `:283`, `:586`, `:926` y `:963`, `ci-listo` con `always()` en `:1766`, `cambios` sin `needs` en `:257` y el `e2e-android` de `:1185`. Encontré tres problemas en lo que el plan exige y uno de menor peso.

1. **`ci-listo.sh` deja saltar a cualquier job cuando el árbol ya estaba probado (`probado=true`), aunque la especificación lo prohíbe, y ningún test de aceptación lo detecta.**
   - En `tools/ci/ci-listo.sh:58-67`, un job que no está en `PARES_DE_SALTO` (`redis-reinicio`, `escenarios-terreno`, `seguridad`, `cambios-terreno`, `ya-probado`, `cambios`) deja `clave` vacía. Entonces `filtrado` también queda vacío y la rama `elif [ "$probado" = true ]` acepta el salto.
   - El plan (líneas 96-99) permite `skipped` solo a `tests`, `e2e`, `vision`, `transcriptor` y `e2e-android`, cada uno con su motivo.
   - El único caso «`redis-reinicio` skipped → 1» usa la base con `probado:"false"`, así que pasa aunque el código esté mal.
   - Ejemplo concreto: en el PR develop→main el árbol ya está probado; si Trivy (`seguridad`) o `escenarios-terreno` salen `skipped` por cualquier motivo, «CI listo» queda verde.
   - **Corrección del plan:**
     - Agregar a la lista de `ci-listo.sh` los casos «`redis-reinicio` skipped con probado=true → 1 y `::error::redis-reinicio skipped`», «`seguridad` skipped con probado=true → 1» y «`escenarios-terreno` skipped con probado=true → 1».
     - Exigir en el texto que el salto por `probado=true` aplique **solo** a los jobs que son clave de `PARES_DE_SALTO`. Un job fuera de `PARES_DE_SALTO` y distinto de `e2e-android` que esté `skipped` da siempre `::error::<job> skipped` y sale 1.

2. **La regla 1 nombra la base a la que no se aplica el filtro (`main`), en vez de la única a la que sí (`develop`).** El título y el objetivo dicen «en un PR a develop». Pero `cambios-por-ruta.sh:33` filtra cualquier PR cuya base no sea `main`: un PR a una rama de release, a `hotfix/*` o a una rama de feature apilada también se saltaría los jobs pesados. El plan menciona «la rama de release» como algo que no se toca, y con esta regla sí se toca su CI. Fallar hacia probar es el criterio del propio plan (regla 3).
   - **Corrección:**
     - Regla 1: «`EVENTO != pull_request`, `BASE_REF` vacío o sin definir, o **`BASE_REF != develop`** → todo `true`, sin git y sin `::warning`».
     - Agregar el caso fijo «b2: PR a `release/x` + `vision/app/caras.py` → t/t/t/t, sin consultar git (`args` vacío)», y sumar b2 a la lista de casos de la línea 149.
     - Corregir el código en `cambios-por-ruta.sh:33`.

3. **Se piden dos formas incompatibles de comprobar `ci-listo.needs`.** El plan pide comparar `needs` ordenado contra los ids de los jobs ordenados (línea 194). El test que ya existe (`tests/Unit/FiltrosPorRutaDelCiTest.php:329-331`) hace `array_pop` sobre los ids en el orden del archivo, así que exige además que `ci-listo` sea el último job. Un implementador al pie de la letra puede dejar las dos aserciones o reemplazar una por otra sin criterio.
   - **Corrección:** fijar una sola forma: `sort(ci-listo.needs) === sort(array_diff(array_keys(jobs), ['ci-listo']))`, y eliminar la dependencia de `array_pop` y del orden del archivo.

4. **(Menor) Cuando falla `tests`, el diagnóstico apunta al job equivocado.** `ci-listo.sh:25` recorre los jobs en el orden alfabético de `jq keys`, así que `e2e-android` se evalúa antes que `tests`. Si `tests` termina en `failure`, `e2e-android` queda `skipped` con terreno=true. El script sale con `::error::e2e-android skipped` y nunca llega a reportar `::error::tests failure`. El veredicto rojo es correcto, pero el mensaje engaña.
   - **Corrección:**
     - Hacer dos pasadas: primero reportar todos los `failure`, `cancelled` y resultados desconocidos; después evaluar los saltos.
     - O bien, para `e2e-android` `skipped` cuando `tests.result` no es `success|skipped`, imprimir `::error::e2e-android skipped (tests <result>)`.
     - Agregar el caso «`tests` failure + `e2e-android` skipped con terreno=true → 1 y la salida contiene `::error::tests failure`».

CRITICA: OBJECIONES
