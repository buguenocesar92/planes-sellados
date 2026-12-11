Contrasté el plan con `ci.yml`, `JobsLivianosEnGitHubTest.php`, `ReleaseSinRepetirLaSuiteTest.php`, `HilosDeServiciosPesadosTest.php`, `DocumentacionAlDiaTest.php` y `tests/Pest.php`. Coinciden los números de línea y los `if:` que cita, y también:
- la regex de `cambios-terreno` en `ci.yml:1142`;
- el `if` de `e2e-android` en `ci.yml:1158`;
- el patrón `false` para quitar variables en `ReleaseSinRepetirLaSuiteTest.php:369-371`;
- que `TestCase` solo aplica a `Feature` (`tests/Pest.php:46-48`).

`HilosDeServiciosPesadosTest` solo lee los compose y `transcriptor/Dockerfile`, así que `transcriptor/app` no se lee. Los candados que se mantienen son compatibles con los jobs nuevos:
- `ReleaseSinRepetirLaSuiteTest.php:158-160` pide que `needs` *contenga* `ya-probado` y que el `if` *contenga* la condición de `probado`.
- `RunnersPropiosDelCiTest` (exige `RUNNER_CI` en todo `runs-on`) se cumple con la misma expresión de `cambios-terreno`.

Quedan estas objeciones:

1. **Los casos de `cambios-por-ruta.sh` no miden el código de salida.** Los 30 casos comprueban las salidas, `args` y `::warning`, pero ninguno exige que el script termine en 0. Un script que escriba las cuatro líneas y después salga con 1 (por ejemplo, por un `set -u` al leer una variable ausente en los casos r y r3, o por el `exit` de un `grep` al final) pasaría todos los tests. En CI dejaría `cambios` en `failure` y «CI listo» en rojo en cada PR. Las salidas vacías harían correr los jobs igual: el fallo queda abierto, pero no se ve.
   **Corrección:** agregar a la regla 2 «el script sale siempre con 0, también en el fallo abierto», y en el test, en cada caso de `cambios-por-ruta.sh` (a…z, g2, r, r2, r3, r4, s), `expect($proceso->getExitCode())->toBe(0)`.

2. **Hay partes de los jobs nuevos que ningún test cobra.** El plan exige `timeout-minutes: 5` y `uses: actions/checkout@3d3c42e5…# v7.0.1` en `cambios` y `ci-listo`, y la prueba de estructura no mide ninguno de los dos. `fetch-depth: 0` solo se mide en `cambios`. Un `cambios` sin tope o con `actions/checkout@v7` sin fijar a sha pasaría.
   **Corrección:** en la prueba de estructura, que `jobs.cambios.timeout-minutes === 5` y `jobs.ci-listo.timeout-minutes === 5`, y que el primer paso de ambos tenga `uses === 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1'`. Hay que comparar sin el comentario `# v7.0.1`, porque el parser de YAML lo descarta.

3. **El candado de deriva da por medida una regla que nadie midió.** La nota «Medido 4-dic: los cuatro prefijos solo aparecen en comentarios» cubre la primera condición (la subcadena literal). No cubre la tercera: `/['"\/](vision|transcriptor)['"\/]?\s*\)?/` junto con `glob(` o `Finder` en la misma línea. Esa calza con cualquier `'vision/…'` y no hay evidencia de que hoy no exista una línea con `glob(base_path('vision/…'))` o un `Finder` sobre `transcriptor/`. Si existe, el test nuevo nace rojo y el constructor, sin criterio propio, no sabrá si corregir el código o la regex.
   **Corrección:** antes de sellar, que el arquitecto corra `rg -n --pcre2 "['\"/](vision|transcriptor)['\"/]?\s*\)?" tests app config routes database bootstrap resources e2e tools --glob '!tools/ci/**' | rg "glob\(|scandir\(|RecursiveDirectoryIterator|Finder|readdir|allFiles"` y anote el resultado en el Diagnóstico. Y una regla para el constructor: si el candado cae sobre código existente, se detiene y lo deja en `bloqueo.md`; no relaja la regex ni toca ese archivo.

4. **El comando de verificación supone `shellcheck`, `jq` y `lint-workflows.sh` sin comprobarlos.** Si falta `shellcheck`, el `set -e` corta antes de Pest y el `--rojo` sale rojo por una causa que no es la del plan. Si falta `jq`, `--fail-on-skipped` hace caer los casos de `ci-listo.sh` sin explicar por qué. Que `lint-workflows.sh` exista no lo comprobé.
   **Corrección:** anteponer `command -v shellcheck >/dev/null && command -v jq >/dev/null && test -f ~/.local/share/arquitecto-carriles/lint-workflows.sh || { echo "falta herramienta"; exit 3; };` y dejar dicho en el plan que la salida 3 va a `bloqueo.md` y no a una corrección del código.

CRITICA: OBJECIONES
