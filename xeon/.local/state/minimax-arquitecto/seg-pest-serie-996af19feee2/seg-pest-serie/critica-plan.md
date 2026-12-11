## Crítica de `seg-pest-serie`

El diagnóstico se sostiene. En `ci.yml:251` el job `tests` cae en `ubuntu-latest` por varios caminos, y la serie depende solo de `vars.RUNNER_CI_LIVIANO` (`ci.yml:410-412`). `runner.environment` existe en el contexto `runner`, se puede usar en el `env:` de un paso, y vale `self-hosted` en el Xeon (`self-hosted, xeon-ci`). La rama paralela no cambia, así que `CiEnParaleloTest.php:53-56` sigue en verde.

Ningún test existente afirma nada sobre `RUNNER_CI_LIVIANO` en el paso «Pest». La única mención de la variable en `docs/CI-RUNNERS-XEON.md:20-40` es sobre `runs-on`, así que la documentación no cambia. Las cuatro filas de la tabla de comportamiento distinguen las variantes incorrectas: «solo nproc» falla en `false/2` y «solo github» falla en `true/4`.

Encontré estos problemas:

1. **El `PATH` del test de comportamiento es ambiguo.** «Ese directorio va primero en el `PATH`» deja abierto si se conserva el resto. `Process` resuelve `sh` con el `PATH` que recibe el hijo. Si el implementador pasa `'PATH' => $dir`, `sh` no se encuentra y el test falla por el entorno, no por el `ci.yml`.
   **Corrección:** escribir literalmente `env: ['RUNNER_ES_GITHUB' => $valor, 'PATH' => $dir.':'.getenv('PATH')]` y crear `$dir` con `sys_get_temp_dir().'/pest-serie-'.bin2hex(random_bytes(4))`. Los dos falsos llevan `chmod 0755` y se borran en un `finally` dentro del `it()`. `afterEach` no sirve, porque con un dataset `$dir` queda fuera de alcance.

2. **Pint en el host puede usar un PHP que no corresponde.** En `/usr/bin` hay `php8.2`, `php8.4`, `php8.5` y `php8.6`, y el `php` genérico es una alternativa que no sé hacia dónde apunta. `composer.json` exige `^8.4`, y con `php` → 8.2 el `platform_check` de `vendor/` corta antes de que corra Pint. Eso afecta tanto al formateo previo al commit (línea 55) como a la verificación final (línea 69).
   **Corrección:** usar `php8.5 vendor/bin/pint …` en los dos lugares, porque 8.5 es la versión del CI y de la imagen.

3. **El rojo puede salir distinto de 0 por un motivo equivocado.** Un error de sintaxis, una función redeclarada o un `Yaml` sin importar también dan una salida distinta de 0, y `verificar.sh --rojo` lo aceptaría igual.
   **Corrección:** agregar al paso (a) que la salida del rojo debe mostrar fallos de aserción, no errores. Lo esperado es que fallen la aserción del `env` con `RUNNER_ES_GITHUB`, la de la línea exacta del `if` y la fila `true/2` del dataset, que con el `ci.yml` actual sale `--parallel`. La corrida no debe contener `Fatal error`, `Cannot redeclare` ni `ParseError`. Si aparece alguno, hay que corregir el test antes de tocar `ci.yml`.

4. **Falta afirmar que el `env` del paso no tiene otras claves.** El plan afirma que existe `RUNNER_ES_GITHUB` y que `RUNNER_CI_LIVIANO` no está, pero no fija el conjunto completo de claves. Una variable sobrante podría reintroducir una dependencia oculta de `vars.*`.
   **Corrección:** agregar `expect(array_keys($paso['env']))->toBe(['RUNNER_ES_GITHUB'])`.

5. **El comentario del bloque anterior al paso queda impreciso.** En `ci.yml:398-399` dice «un proceso por vCPU menos uno, que queda para MariaDB». Con el cambio, eso ya no vale en un runner alojado de 2 núcleos. El plan solo pide añadir la salvedad al final del bloque, y el implementador podría ponerla después de la frase sobre los archivos de demo (`:403-404`), donde se lee como si fuera parte de ella.
   **Corrección:** indicar que la salvedad va justo después de «…que queda para MariaDB.» (`ci.yml:399`), como frase propia.

CRITICA: OBJECIONES
