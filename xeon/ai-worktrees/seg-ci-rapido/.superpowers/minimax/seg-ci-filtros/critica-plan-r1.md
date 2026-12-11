Contrasté el plan con `ci.yml` y con los tests que lo parsean. La objeción 1 rompe la suite con seguridad. La 3 y la 4 pueden dejar a Pest sin correr cuando sí debía.

1. **Permisos prohibidos por un test existente.** El plan pide `permissions: contents: read` en `cambios` y en `ci-listo` (plan:57 y plan:67). `tests/Feature/RunnersPropiosDelCiTest.php:141-148` exige que ningún job salvo `ya-probado` declare `permissions`. Con lo que manda el plan, ese test cae. La nota de plan:69 («se ajusta el YAML») contradice una instrucción explícita, y un implementador literal seguirá la explícita.
   **Corrección:** quitar `permissions` de los dos jobs nuevos. Heredan `contents: read` del nivel workflow (`ci.yml:39-40`). Quitar también esa exigencia de plan:57 y plan:67.

2. **El test de aceptación nunca corre antes del PR.** En Fuera de alcance quedan prohibidos Pest y la suite local. El comando de la Tarea 1 (plan:114) solo hace `php -l` sobre el test. El ciclo rojo→verde de `FiltrosPorRutaDelCiTest` queda sin evidencia, y los candados que parsean `ci.yml` se ven recién en CI:
   - `RunnersPropiosDelCiTest`, `ReleaseSinRepetirLaSuiteTest`, `PuertaDelEmuladorAndroidCiTest`, `PuertaDeAccesibilidadCiTest`;
   - `PestEnFragmentosTest`, `AccionesDeTercerosFijadasTest`, `TopeDelJobDePestEnElCiTest`, `RedisSobreviveAlReinicioEnElCiTest`.

   **Corrección:**
   - Copiar `vendor/` de otro worktree con el mismo `composer.lock`.
   - Registrar con `verificar.sh` (primero `--rojo`) `./vendor/bin/pest <test nuevo> tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/PuertaDelEmuladorAndroidCiTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PestEnFragmentosTest.php tests/Feature/AccionesDeTercerosFijadasTest.php`.
   - Si `tests/Feature` exige base de datos, poner el test nuevo en `tests/Unit/` (como `tests/Unit/VersionDePythonFijadaPorDigestTest.php`, que solo lee archivos). Lo que no pueda correr sin base queda declarado como «solo CI».

3. **La regla «ningún test cita el archivo» es frágil.** Depende de que la ruta aparezca escrita entera (`grep -rqF`, plan:42 y plan:93-95). Los «7 tests» del diagnóstico (plan:23) son casi todos mensajes y nombres. Por ejemplo, `VisionAisladoEnElComposeTest.php:41` dice «.dockerignore no excluye vision/». Un test que arme la ruta con `base_path('vision').'/x'` no se detecta, y Pest se salta en silencio. Además, el test busca los casos g, h e i de forma dinámica y exige que existan: eso no es determinista.
   **Corrección:** una regla cerrada.
   - `pest=false` solo si TODOS los cambios están bajo `vision/app/`, `vision/tests/`, `transcriptor/app/` o `transcriptor/tests/`.
   - Cualquier otro archivo de esos directorios (`Dockerfile`, `requirements*.txt`, `pytest.ini`) da `pest=true`.
   - Casos fijos: g = `vision/app/patente.py` → pest false; h = `vision/Dockerfile` → pest true (lo lee `tests/Unit/VersionDePythonFijadaPorDigestTest.php:61-62`); i = `transcriptor/app/audio.py` → pest false.
   - Eliminar el grep dinámico del script y del test.

4. **Los renombres esconden el archivo de origen.** `git diff --name-only` (plan:37) detecta renombres por defecto y lista solo el destino. Si un PR mueve `app/...` a `vision/app/...`, la lista solo muestra `vision/...`: el filtro da `pest=false` aunque desapareció código PHP. Además, con `core.quotePath` las rutas con tildes salen entre comillas y escapadas.
   **Corrección:** usar `git -c core.quotePath=false diff --no-renames --name-only "$BASE_DEL_PR"...HEAD`. Agregar un caso: el `git` falso devuelve `app/Viejo.php` y `vision/app/nuevo.py`, y se espera `pest=true`.

5. **El `git` falso ignora con qué argumentos lo llaman.** Plan:73 solo lo hace imprimir `$FAKE_CAMBIOS`. Si el script llama a otro comando (otra base, `..` en vez de `...`, sin `--no-renames`), todos los casos pasan igual. Tampoco se fija el directorio de trabajo del `Process`, y el script hace grep sobre `tests/` relativo.
   **Corrección:**
   - El falso escribe `"$@"` en un archivo, y el test exige `diff --no-renames --name-only <sha>...HEAD` con el sha de `BASE_DEL_PR` y `-c core.quotePath=false`.
   - El `Process` corre con cwd `base_path()` y `PATH=<tmp>:`.getenv('PATH').
   - El falso es un archivo ejecutable con `#!/usr/bin/env bash`.

6. **Faltan casos en `ci-listo.sh` y la forma del JSON no está definida.** Faltan:
   - `e2e-android` saltado con `terreno=true` y `android=false` → 1;
   - `e2e-android` saltado con `android=true` → 0;
   - `vision`, `transcriptor` y `e2e` saltados con su output en `false` → 0;
   - `cambios` en `failure` → 1;
   - `cambios` sin outputs y `tests` saltado → 1.

   **Corrección:** agregar esos casos. Fijar en el plan la forma del JSON: las claves `cambios`, `ya-probado` y `cambios-terreno` siempre presentes, con `result` y `outputs`, igual que `toJSON(needs)`.

7. **El PR de entrega nunca ejercita el filtro.** La verificación final (plan:118) corre sobre un PR que toca `ci.yml`, así que por la regla 3 todo corre. Nada demuestra que en un PR real Pest y E2E se salten y que «CI listo» quede verde.
   **Corrección:** como evidencia final, agregar un PR borrador de prueba a develop, apilado sobre la rama, que toque solo `vision/app/<archivo>`. Registrar con `gh pr checks` que `Pint + Pest` y `Playwright E2E` salen `skipping` y `CI listo` sale `pass`, y luego cerrarlo. Usar `GH_TOKEN` por cuenta según la regla fija, sin `gh auth switch`.

8. **`if: ${{ always() }}` en `ci-listo` (plan:67 y plan:111).** Con `cancel-in-progress: true` (`ci.yml:42-44`), cada corrida reemplazada igual levanta `ci-listo` y deja un rojo de ruido por jobs `cancelled`.
   **Corrección:** `if: ${{ !cancelled() }}`, que también corre si alguna dependencia falló. Ajustar la aserción de estructura a ese texto exacto.

9. **El cambio de `needs` es ambiguo.** «Agregar `cambios` a `needs`» (plan:63) no dice que hoy es un string (`needs: ya-probado` en `ci.yml:255`, 558, 898 y 935).
   **Corrección:** escribir la forma exacta, `needs: [ya-probado, cambios]`, y que el test de estructura compare con `toContain('cambios')` sobre una lista.

CRITICA: OBJECIONES
