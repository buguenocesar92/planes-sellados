Contrasté el plan con `.github/workflows/ci.yml` y con los tests que leen el workflow (`ReleaseSinRepetirLaSuiteTest`, `JobsLivianosEnGitHubTest`, `RunnersPropiosDelCiTest`, `PuertaDeAccesibilidadCiTest`, `DocumentacionAlDiaTest`). Casi todas sus citas son correctas: `ci.yml:83`, `:1103`, `:1142`, `:1154`, `:1158`, `:205-206`, `:390-392`, `:483-487`, `:513`, `:736-809` y `:1110`.

También se sostienen las restricciones de fondo:
- **Jobs nuevos sin `permissions`:** `RunnersPropiosDelCiTest.php:147` lo exige.
- **Ningún job con `continue-on-error` y todo `timeout-minutes` entero:** `PuertaDeAccesibilidadCiTest.php:74-94`.
- **`cambios` y `ci-listo` en la lista de livianos:** `JobsLivianosEnGitHubTest.php:641-671` lo obliga, porque copian el `runs-on` de `cambios-terreno`.
- **Pedir `needs` e `if` con `toContain`:** `ReleaseSinRepetirLaSuiteTest.php:158-160` no impide agregar `cambios` a los cuatro jobs.
- **Herramientas locales:** `jq`, `shellcheck` y `bash` están en `/usr/bin`, así que `--fail-on-skipped` no rompe el test nuevo en local.

Objeciones:

1. **El caso g2 pasa aunque el script no descarte las líneas vacías.** Las dos líneas vacías van al final de `FAKE_CAMBIOS`, y `$(…)` en bash borra los saltos de línea finales. El caso no comprueba nada de la regla 2.
   **Corrección:** que g2 use `FAKE_CAMBIOS = "\nvision/app/caras.py\n\nvision/tests/test_x.py"`, con líneas vacías al principio y en medio, y espere `f/f/t/f`. Con una línea vacía sin descartar, `""` no empieza con ningún prefijo exento y daría `pest=true`, así que el test sí detecta el error.

2. **El caso r2 es ambiguo y puede trabar al constructor.** En r2, `BASE_DEL_PR` va vacío. El plan no dice si el script corta antes de llamar a `git` o llama a `git diff …...HEAD` con la base vacía. Pero r2 no está entre los casos «a, b, r, r3» que piden `<tmp>/args` vacío, así que el test exige que se llame a `git`. Un constructor que agregue `[ -z "$BASE_DEL_PR" ] && fallo abierto` (lo más natural) rompe esa aserción sin haber hecho nada mal.
   **Corrección:** decidirlo por escrito. Opción A: «con `BASE_DEL_PR` vacío, el script no llama a git y aplica el fallo abierto de la regla 2 con `::warning`», y agregar r2 a la lista de casos con `args` vacío. Opción B: «el script siempre llama a git cuando la regla 1 no aplica», dicho en la regla 2. Recomiendo la A.

3. **El candado de deriva de Pest solo revisa `tests/`.** `pest=false` también salta el código de la app que corren los tests: `app/`, `config/`, `routes/`, `database/` y `bootstrap/`. Si algo ahí lee `vision/app/…` o `transcriptor/app/…` (una versión, un manifiesto), un PR que solo toque `vision/app/` lo rompería sin que corra Pest. Ni el barrido del diagnóstico (líneas 21-32) ni el candado (líneas 152-155) miran esas carpetas.
   **Corrección:** sumar al recorrido del candado `app/**/*.php`, `config/**/*.php`, `routes/**/*.php`, `database/**/*.php` y `bootstrap/**/*.php`, con la misma regla de líneas de comentario y el mismo mensaje. Agregar al diagnóstico una línea que diga que hoy ninguno de esos archivos contiene los cuatro prefijos exentos. Si el arquitecto no lo ha medido, que lo mida antes de sellar.

4. **El JSON base de `ci-listo.sh` y su salida no están fijados.** El plan pide que la salida tenga exactamente `count($jobs)` líneas, pero no dice si se cuenta stdout o stdout+stderr. Tampoco da los valores de los outputs del caso base.
   **Corrección:**
   - Salida: las líneas por job van a stdout; los `::error::` van a stdout o a stderr, pero el conteo se hace solo sobre stdout (`$proceso->getOutput()`).
   - Caso base, con todos los jobs en `success`: `cambios.outputs = {pest:"true", e2e:"true", vision:"true", transcriptor:"true"}`, `ya-probado.outputs = {probado:"false", android:"false"}` y `cambios-terreno.outputs = {terreno:"true"}`.
   - Los casos «falta la clave X» quitan la clave del objeto de primer nivel.

5. **(menor) Una cita está mal.** El plan atribuye el aviso «Cannot redeclare function» a `tests/Pest.php:95-97`, pero esas líneas son el docblock de `folioSinteticoDePrueba()`. Lo que de verdad importa es que `tests/Pest.php:46-48` aplica `TestCase` solo a `->in('Feature')`, y por eso en `tests/Unit` no hay `base_path()`.
   **Corrección:** cambiar la cita por `tests/Pest.php:46-48` y justificar el prefijo `filtrosPorRutaCi…` porque los helpers de todos los archivos comparten espacio global (como `jobsLivianosDelCi()` en `JobsLivianosEnGitHubTest.php:28`).

6. **(menor, ahorra una vuelta) Las claves con guion fallan en jq si se escriben con punto.** Tres de las claves que lee `ci-listo.sh` llevan guion: `ya-probado`, `cambios-terreno` y `e2e-android`. jq no acepta `.ya-probado`: lo lee como una resta y no compila. Los tests lo detectarían, pero solo después de una iteración.
   **Corrección:** agregar a la especificación de `ci-listo.sh` que «las claves con guion se leen con `.["ya-probado"]`, `.["cambios-terreno"]` y `.["e2e-android"]`».

CRITICA: OBJECIONES
