Contrasté el plan con `ci.yml`, los dos scripts sin commitear, `JobsLivianosEnGitHubTest.php`, `RunnersPropiosDelCiTest.php`, `VersionDePythonFijadaPorDigestTest.php` y `provisionar.sh` del Xeon. Las citas que revisé son correctas:

- **Jobs y dependencias:** `e2e-android` en `ci.yml:1185` solo acepta `tests` saltado con probado=true. La regex de `cambios-terreno` en `ci.yml:1169`, anclada con `^(`, no calza con ningún prefijo exento. `escenarios-terreno` y `redis-reinicio` no dependen de `tests`.
- **Requisitos de los tests existentes:** la expresión exacta de los jobs livianos (`JobsLivianosEnGitHubTest.php:31,68-71`) y la prohibición de `permissions` en cualquier job salvo `ya-probado` (`RunnersPropiosDelCiTest.php:141-148`).
- **Disponibilidad de jq:** `jq` está en la VM del Xeon (`provisionar.sh:57`).
- **Defectos que el plan dice corregir:** son reales en el código construido. `cambios-por-ruta.sh:33` solo trata `main`. `ci-listo.sh:39,55,72` sale con `exit 1` al primer rechazo e imprime en orden alfabético.

El diseño se sostiene. Quedan estas objeciones:

1. **Un test pasaría aunque el código siguiera mal: no se cobra que la segunda pasada de `ci-listo.sh` termine completa.** La especificación exige que las dos pasadas siempre terminen y acumulen rechazos (líneas 106-117). Pero solo comprueba el conteo de `count($jobs)` líneas en «todo success» y en «un `failure`». Ninguno de los dos pone a prueba la segunda pasada. El código actual hace `exit 1` dentro de esa pasada (`ci-listo.sh:72` y `:55`). Un constructor que solo arregle la primera pasada dejaría verdes todos los casos de salto: «`redis-reinicio` skipped → 1», «`seguridad` skipped con probado=true → 1» y «`e2e-android` skipped con terreno=true…». Así, un salto ilegal ocultaría las líneas de los jobs que vienen después.
   **Corrección:** agregar el caso «`redis-reinicio` skipped **y** `seguridad` skipped, probado=false → 1». Debe exigir lo siguiente:
   - stdout tiene exactamente `count($jobs)` líneas;
   - aparecen `::error::redis-reinicio skipped` y `::error::seguridad skipped`;
   - cada id es el primer campo una sola vez.

   En el caso existente «`tests` failure + `e2e-android` skipped con terreno=true → 1» hay que exigir además una línea `::error::e2e-android skipped …` y el conteo de `count($jobs)` líneas en stdout.

2. **El mensaje de error obligatorio diagnostica mal un caso que sí puede ocurrir.** `cambios` y `cambios-terreno` corren `git diff` por separado, en runners distintos. Si el de `cambios-terreno` falla (`ci.yml:1159-1162`), este cae abierto a `terreno=true`. Si al mismo tiempo el de `cambios` funciona en un PR que solo toca `vision/app/`, sale `pest=false`. Esa es la combinación del rechazo, y la causa sería un fallo pasajero, no un choque de listas. El texto obligatorio («EXENTOS_DE_PEST choca con cambios-terreno; corregir la lista…») mandaría a editar una lista que está bien.
   **Corrección:** cambiar el texto literal de la línea 113 a `::error::e2e-android skipped (tests saltado por pest=false con terreno=true: EXENTOS_DE_PEST choca con cambios-terreno, o cambios-terreno falló abierto; revisar su ::warning, relanzar o correr con workflow_dispatch)`. Conserva la subcadena `EXENTOS_DE_PEST` que cobra el test.

3. **(Menor) La regla de comentarios del candado de deriva (línea 242) está ambigua para PHP.** Trata como comentario toda línea que empieza con `#`, y en PHP 8 `#[...]` es un atributo, no un comentario. Hoy no cambia ningún resultado, pero el constructor podría implementarlo de dos maneras.
   **Corrección:** decir explícitamente «una línea que empieza con `#[` NO es comentario». Ningún caso nuevo es obligatorio.

CRITICA: OBJECIONES
