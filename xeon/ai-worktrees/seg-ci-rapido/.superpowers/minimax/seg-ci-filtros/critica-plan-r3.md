Revisé el plan contra el código real (`ci.yml`, `JobsLivianosEnGitHubTest`, `RunnersPropiosDelCiTest`, `ReleaseSinRepetirLaSuiteTest`, `PestEnFragmentosTest`, `tests/Pest.php` y la provisión de la VM del Xeon). Las citas archivo:línea del diagnóstico son correctas. El diseño general se sostiene: los `needs`, el `if: always()` de «CI listo», el fallo abierto y la lista cerrada de la regla 4. Encontré estas objeciones:

1. **`ci-listo.sh` deja saltar el emulador aunque falte el output, lo contrario de lo que el plan dice.** El plan permite saltar `e2e-android` «si `cambios-terreno.outputs.terreno != "true"`». Con `terreno` vacío o ausente, `!= "true"` da verdadero y el salto se acepta. Eso contradice la línea 54 del plan («un output ausente o vacío NO permite saltar»). Puede pasar si `cambios-terreno` termina en `success` sin escribir el output (`ci.yml:1119-1146` escribe a mano en cada rama, y basta un error en una rama nueva).
   **Corrección:** cambiar la condición a `cambios-terreno.outputs.terreno == "false"` y agregar a la lista de casos de `ci-listo.sh`: «`e2e-android` skipped con `cambios-terreno.outputs` vacío y android=false → 1».

2. **El test unitario no puede usar `base_path()`.** `tests/Pest.php:46-48` solo extiende `TestCase` en `Feature`, así que en `tests/Unit` no se arranca la aplicación. El plan deja elegir entre «`base_path()` o `dirname(__DIR__, 2)`», y si el constructor elige `base_path()` el test se cae por algo que no tiene que ver con el filtro.
   **Corrección:** «usar SOLO `dirname(__DIR__, 2)`, como `tests/Unit/VersionDePythonFijadaPorDigestTest.php:61`». Para leer el YAML, `Symfony\Component\Yaml\Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/ci.yml')`.

3. **No dice qué hacer donde no hay `bash` ni `jq`.** El test ejecuta scripts bash y `ci-listo.sh` necesita `jq`. El patrón del repo es saltar cuando falta `bash`, porque el contenedor de `make test` no lo trae (`ReleaseSinRepetirLaSuiteTest.php:327-331` y `:471`). Sin eso, el test nuevo falla en ese contenedor.
   **Corrección:** los casos que ejecutan scripts llevan `->skip(fn () => (new ExecutableFinder)->find('bash') === null || (new ExecutableFinder)->find('jq') === null, '…')`. Los casos de estructura del YAML no se saltan nunca. El `--fail-on-skipped` del comando de verificación ya garantiza que en el host sí corran.
   - `jq` está en la imagen del Xeon (`~/Dev/scripts/ci-xeon/guest/provisionar.sh:57`) y en `ubuntu-latest`, así que el job real no tiene problema.

4. **Riesgo de funciones globales duplicadas.** Si el archivo declara helpers con `function x()`, un nombre ya usado en otro test da «Cannot redeclare function» al cargar la suite (lo documentan `tests/Pest.php:95-97` y `:116-119`), y eso no se ve corriendo el archivo solo.
   **Corrección:** helpers como closures (`$correrFiltro = static function (...) {...}`, como `VersionDePythonFijadaPorDigestTest.php:43`) o con un prefijo único (`filtrosPorRutaCi…`).

5. **Cómo dejar `EVENTO` sin definir no está especificado (caso r).** Symfony Process hereda el entorno del proceso padre. Para quitar una variable hay que pasarla como `false`; omitirla del arreglo no basta. Es el patrón de `ReleaseSinRepetirLaSuiteTest.php:369-371`.
   **Corrección:** «caso r: `'EVENTO' => false` en el entorno del Process. En todos los casos, `BASE_REF` y `BASE_DEL_PR` explícitos, o `false` cuando el caso pide que falten».

6. **Inyección de comandos de workflow por nombre de archivo.** El script no tiene por qué imprimir rutas, pero si el constructor agrega un log «archivos cambiados», una ruta del PR que empiece con `::` se interpreta como comando de workflow (`::add-mask::`, `::error::`, etc.). El nombre de archivo lo controla el autor del PR.
   **Corrección:** agregar a la regla de `cambios-por-ruta.sh`: «no imprimir rutas del diff. Si se registran, solo la cantidad, o encerradas entre `::stop-commands::<token aleatorio>` y `::<token>::`». Y un caso de test: `FAKE_CAMBIOS` con una línea `::error::inyectada` → la salida del proceso no contiene `::error::inyectada`.

7. **Falta un job en el resultado esperado de la prueba en un PR real.** Con solo `vision/app/caras.py`, `cambios-terreno` da `false` y `E2E del APK en emulador Android` sale en `skipping`. El plan no lo lista, y quien compare la tabla puede leerlo como un defecto o pasarlo por alto.
   **Corrección:** agregar `E2E del APK en emulador Android` a la lista de `skipping`, y `¿Qué cambió en este PR?`, `¿Este árbol ya pasó el CI?` y `¿Cambió lo que instala el teléfono?` a la de `pass`.
   - Además, «después de que #407 llegue a main» no condiciona un PR a develop. Hay que reemplazarlo por «después de fusionar este PR en develop» o explicar la dependencia.

8. **Riesgo de un check requerido que nunca llega (dejarlo escrito, no se corrige acá).** `ci.yml` tiene `paths-ignore` a nivel de workflow (`ci.yml:19-34`). Un PR que solo toca docs no dispara el workflow y «CI listo» nunca aparece. Si algún día se marca como requerido en la protección de rama, esos PR quedan bloqueados en «Expected — Waiting».
   **Corrección:** agregar al informe, en «Fuera de alcance»: «antes de hacer requerido "CI listo", resolver los PR que solo tocan docs (quitar `paths-ignore` y saltar dentro de `cambios`, o un workflow gemelo)».

9. **«El único test que se modifica» puede chocar con `DocumentacionAlDiaTest`.** Ese test compara el número de pruebas del README contra los `it(`/`test(` reales, con 100 de margen (`DocumentacionAlDiaTest.php:291-310`). El archivo nuevo suma declaraciones. Si eso saca el número del margen, la regla «se ajusta el YAML, nunca el test» deja al constructor sin salida, porque el arreglo es el README.
   **Corrección:** «si `DocumentacionAlDiaTest` cae por el conteo, se actualiza el número de `README.md`. Es el único archivo fuera de `ci.yml`, `tools/ci/` y el test nuevo que se permite tocar».

CRITICA: OBJECIONES
