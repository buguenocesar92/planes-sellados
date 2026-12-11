Contrasté el plan con `ci.yml`, `JobsLivianosEnGitHubTest.php`, `ReleaseSinRepetirLaSuiteTest.php`, `RunnersPropiosDelCiTest.php`, `PuertaDelEmuladorAndroidCiTest.php`, `DocumentacionAlDiaTest.php`, `tests/TestCase.php` y `tests/Pest.php`. Sin Bash no pude correr `grep` ni Pest, así que revisé leyendo archivos.

**Lo que está bien.** Todas las referencias citadas existen y dicen lo que el plan afirma:
- `ci.yml:83`, `:1103`, `:1142`, `:1154` y `:1158` corresponden.
- `RunnersPropiosDelCiTest.php:141-148`, `PuertaDelEmuladorAndroidCiTest.php:28-33` y `DocumentacionAlDiaTest.php:291-310` también.
- `ReleaseSinRepetirLaSuiteTest.php:158` usa `(array) $job['needs']`, así que pasar `needs` a lista no lo rompe.
- `jq` y `shellcheck` están en el host (`/usr/bin`). `jq` también viene en la imagen de las VMs del Xeon (`ci-xeon/guest/provisionar.sh:57`). `lint-workflows.sh` existe.
- Los valores que vienen del PR (`BASE_REF`, `BASE_DEL_PR`) entran por `env:`, no interpolados dentro de `run:`, y el script no imprime rutas. No veo inyección.

## Objeciones

1. **Un test de aceptación puede quedar ambiguo o mentir por subcadenas.** En «todo success → 0», el plan pide que la salida «contenga cada job exactamente una vez». Pero `e2e` es subcadena de `e2e-android` y `cambios` lo es de `cambios-terreno`. Con `substr_count` el test falla con un script correcto, y si el constructor relaja la aserción para que pase, deja de medir.
   **Corrección:** partir la salida por líneas y tomar el primer campo de cada una (`preg_split('/\s+/', $linea)[0]`). Exigir que haya exactamente `count($jobs)` líneas y que cada id aparezca una sola vez como primer campo.

2. **Los casos de salto en `ci-listo.sh` pasan aunque el script confunda qué clave corresponde a qué job.** El caso «`e2e`, `vision`, `transcriptor` saltados con su clave en false → 0» pasa también si el script lee la clave de otro job (por ejemplo `pest` para `vision`) cuando todas las claves valen `false`.
   **Corrección:** el par job→clave es `tests→pest`, `e2e→e2e`, `vision→vision`, `transcriptor→transcriptor`. Para cada par, un caso con solo esa clave en `false` y las otras tres en `true` (job saltado, `probado=false`) → 0. Y un caso con esa clave en `true` y las otras tres en `false` (job saltado, `probado=false`) → 1.

3. **El comando de verificación pasa dos veces el mismo archivo.** `DocumentacionAlDiaTest.php:317` contiene literalmente `.github/workflows/ci.yml`, así que ya entra en `$T`. El test nuevo también entrará, porque parsea `.../workflows/ci.yml`. Y los dos van además nombrados aparte. Si Pest carga dos veces un archivo con funciones globales con nombre (`pruebasDeclaradas()`, o los helpers `filtrosPorRutaCi…` que el plan permite), puede caer con «Cannot redeclare function» o correr el archivo dos veces.
   **Corrección:** `T=$( { grep -rlE "workflows/ci\.yml|workflows/\*" tests --include=*.php; echo tests/Unit/FiltrosPorRutaDelCiTest.php; echo tests/Feature/DocumentacionAlDiaTest.php; } | sort -u ); ./vendor/bin/pest $T --fail-on-skipped --fail-on-incomplete`, sin repetir rutas fuera de `$T`.

4. **El comando de verificación podría no salir verde nunca, ni siquiera con el código correcto.** `--fail-on-skipped` se aplica a todos los archivos de `$T`. Nadie midió si alguno se salta o necesita base de datos fuera del CI. El plan prohíbe Docker, y `TestCase` solo tolera la falta de base en `ultimoInterruptorGuardado()`, no en un test con `RefreshDatabase`.
   **Corrección:** antes de sellar, el arquitecto corre `$T` sobre `develop` (sin el test nuevo) con `--fail-on-skipped`. Si sale verde, deja el resultado escrito en el plan. Si no, saca de `$T`, por nombre y con su motivo, los archivos que se saltan o necesitan base.

5. **El `git` falso está mal especificado.** «Anexa `"$@"` a `<tmp>/args`» se puede leer como un argumento por línea (`printf '%s\n' "$@"`). Así, la aserción `contiene "-c core.quotePath=false diff --no-renames --name-only <sha>...HEAD"` falla con un script correcto, o el constructor la afloja.
   **Corrección:** escribirlo literal: `printf '%s ' "$@" >> "$DIR/args"; printf '\n' >> "$DIR/args"`. La aserción es `str_contains` sobre esa línea.

6. **Falta decir cómo usar en PHP la regex de `cambios-terreno`.** El patrón de `ci.yml:1142` tiene `/`. Un `preg_match('/'.$re.'/', …)` da error o falso resultado. Tampoco se puede llamar a `patronDeCambiosTerreno()` de `PuertaDelEmuladorAndroidCiTest`: es de otro archivo y además Feature, no Unit.
   **Corrección:** extraer con `preg_match("/grep -Eq '([^']+)'/", $run, $m)` del paso `id: filtro` del job `cambios-terreno`. Compilar con `'#'.$m[1].'#'` y exigir `preg_match(...) === 0` para cada `<prefijo>x.py`, comprobando antes que la extracción dio 1.

7. **`ci-listo.sh` hace lista negra donde debería hacer lista blanca.** Hoy sale 1 solo ante `failure`, `cancelled` o un `skipped` no permitido. Un `result` vacío, `null` o desconocido pasaría como 0.
   **Corrección:** sale 0 solo si cada job está en `success` o en un `skipped` permitido; cualquier otro valor → 1. Agregar el caso «`tests` con `result` vacío → 1».

8. **Falta un caso que fije el fallo abierto cuando el PR no trae base.** Con `EVENTO=pull_request`, `BASE_REF=develop` y `BASE_DEL_PR=''`, el `git diff` corre con `...HEAD`.
   **Corrección:** agregar el caso «`BASE_DEL_PR` vacío con diff vacío → t/t/t/t», con el `::warning` en la salida.

9. **Faltan nombres en la prueba posterior al merge.** Los nombres reales son `Escenarios de terreno (app real contra API real)` y `Trivy (vulnerabilidades)`.
   **Corrección:** escribirlos completos o decir explícitamente «cuyo nombre empieza con».

10. **Riesgo no declarado: `pip-audit` deja de correr en casi todos los PR.** Corre dentro de los jobs `vision` y `transcriptor`, que ahora se saltan salvo que el PR toque esas carpetas. Un aviso nuevo de una dependencia de Python aparecería recién en el push a develop.
    **Corrección:** declararlo en «Fuera de alcance» o en el informe como riesgo aceptado. La alternativa es sacar `pip-audit` a un paso que corra siempre, pero eso amplía el alcance.

CRITICA: OBJECIONES
