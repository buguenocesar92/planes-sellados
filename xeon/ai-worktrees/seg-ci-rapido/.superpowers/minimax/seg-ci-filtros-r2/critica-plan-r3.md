He revisado el plan contra el código. Las reglas del filtro, los casos de prueba, el job `ci-listo` y el acoplamiento con `e2e-android` coinciden con `ci.yml` y con los scripts que ya están en el árbol. Lo que sigue son huecos de especificación que dejarían pasar errores que hoy ya existen en el código construido.

1. **El candado de deriva no dice qué archivos revisa.** El plan pide recorrer `tests/js/**` y `tools/**` salvo `tools/ci/`, y como prueba cita una línea de un `.sh` (`tools/demo/verificar-calidad.sh:436`). Pero el test ya construido solo mira archivos `.php`, `.test.*` y `.vitest.*` (`tests/Unit/FiltrosPorRutaDelCiTest.php:378`). Con eso no revisa ningún `.sh` ni `.mjs` de `tools/`, ni los ayudantes de `tests/js/` cuyo nombre no termina en `.test.js`. El plan da el código actual por bueno.
   **Corrección:** fijar la lista exacta de extensiones por carpeta. Por ejemplo: `tools/**` con `{sh,php,js,mjs,ts,py}`, `tests/js/**` con `{js,mjs,ts}` y `tests/**` con `.php`. Exigir además un caso de control con un `.sh` y un `.mjs` temporales que contengan `vision/app` y que sean detectados.

2. **Faltan casos de control para dos fallos que el código actual ya tiene.**
   - **`base_path('')` no se detecta.** La expresión de `FiltrosPorRutaDelCiTest.php:354` (`base_path\(\s*['"']\s*\)`) busca una sola comilla. Nunca reconoce `base_path('')`, aunque el plan dice que debe detectarse.
   - **`dirname(__DIR__)` sin número tampoco.** Esa misma línea exige `,\s*\d+`, y el plan pide detectar `dirname(__DIR__)` a secas.
   - **Delimitador opcional.** En `:351` el delimitador antes de `vision` es opcional (`['"\/]?`), mientras el plan lo exige (`['"\/]`). Con la versión opcional, una línea con `revision` y `ExecutableFinder` da un falso positivo.

   **Corrección:** agregar estos controles. Deben detectarse: `new RecursiveDirectoryIterator(base_path(''))`, `new RecursiveDirectoryIterator(dirname(__DIR__))` y `File::files(base_path())`. No debe detectarse: `$revision = (new ExecutableFinder)->find('bash');`.

3. **«`NECESIDADES` vacío» es ambiguo.** El test actual codifica `[]` como JSON (`:224`, `:261-262`) y le llega la cadena `"[]"`. Eso prueba «JSON que no es objeto», no «vacío». Además falta el caso «no es JSON».
   **Corrección:** definir tres casos literales, cada uno con salida 1 y el texto `::error::NECESIDADES inválidas`:
   - `NECESIDADES => ''`
   - `NECESIDADES => 'no-json'`
   - `NECESIDADES => '[]'`

   Para los dos primeros, pasar la cadena cruda al `Process`, sin `json_encode`.

4. **Las prerrequisitas del comando de verificación están incompletas.** `~/.local/share/arquitecto-carriles/lint-workflows.sh` necesita PyYAML (`import yaml`, líneas 28 y 53) y la referencia `origin/develop` (`git merge-base HEAD origin/develop`, línea 10). Si falta PyYAML, el script termina con «YAML inválido» y salida 1. Eso se leería como un fallo del código, no como «falta herramienta».
   **Corrección:** sumar al chequeo inicial `python3 -c 'import yaml' && git rev-parse --verify -q origin/develop >/dev/null`, que también salga con 3 si falla.

5. **El caso `android terreno true` del test actual usa la clave equivocada.** Modifica `cambios-terreno.outputs.android` (`FiltrosPorRutaDelCiTest.php:246`), pero esa clave no existe; la que cuenta es `ya-probado.outputs.android`. El test pasa por casualidad, porque la base ya trae `android=false`. Como el constructor revisa lo existente y no reescribe, este error puede quedarse.
   **Corrección:** decir explícitamente que ese caso fija `cambios-terreno.outputs.terreno = 'true'` y `ya-probado.outputs.android = 'false'`, y que ninguno toca claves fuera del formato de `toJSON(needs)`.

6. **Menor: un comentario de `ci.yml` contradice la red de seguridad del plan.** Las líneas 4-6 dicen «El push directo a develop NO gasta CI». Pero `on.push.branches` incluye `develop` (línea 18), y el plan cuenta con ese push para cubrir la deriva y las auditorías saltadas.
   **Corrección:** actualizar ese comentario en `ci.yml` (archivo ya permitido) para que diga que el push a develop corre todo.

CRITICA: OBJECIONES
