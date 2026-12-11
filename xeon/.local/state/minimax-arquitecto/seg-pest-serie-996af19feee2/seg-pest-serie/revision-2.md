No hay ítems pendientes: la implementación cumple el plan y la ronda 1 no dejó correcciones abiertas.

**Lo que revisé contra el plan:**
- **`ci.yml`:**
  - En el `env` del paso «Pest» queda solo `RUNNER_ES_GITHUB: ${{ runner.environment == 'github-hosted' }}`.
  - La condición es exactamente la pedida y es POSIX (sin bashismos).
  - La rama paralela no cambió, y los comentarios del bloque y del `env` dicen lo que pide el plan.
  - No se tocaron `runs-on`, el tope de minutos, el paso de queue-prefork ni otros jobs (`.github/workflows/ci.yml:398-429`).
- **Test `tests/Feature/PestEnSerieSegunElRunnerTest.php`:**
  - Busca el paso por nombre exacto y exige que sea uno solo.
  - Comprueba el valor exacto del `env` y que sus claves sean solo `['RUNNER_ES_GITHUB']`.
  - Comprueba que no aparezca `RUNNER_CI_LIVIANO`, la línea exacta del `if` y que no haya `[[` ni `function `.
  - Comprueba que el paso hermano no cambió y que la variable no está en el `env` del job.
  - Ejecuta el `run` sin modificarlo con `sh -c`, con `php` y `nproc` falsos en un directorio temporal aleatorio que se borra en un `finally` dentro del `it()`. Lo comprueba con las 4 filas de la tabla.
  - Las funciones globales llevan el sufijo `SegunRunner` y no hay `skip` ni `markTest*`.
  - Repasé el script a mano: `true/2` corre en serie; `true/4` da `--processes=3`; `false/2` da 2 por el mínimo de 2 procesos; `false/6` da 5. Coincide con lo esperado.
- **Documentación:** `docs/CI-RUNNERS-XEON.md:185-191` ya explica que la serie depende del runner real y no de la variable. No pude correr el `grep` completo de `RUNNER_CI_LIVIANO` porque no tengo shell. Las líneas que pude leer no atan la serie a la variable.
- **`verificacion.txt`:**
  - El rojo salió con código 1 por fallos de aserción: `env`, la línea del `if` y la fila `true/2`. No hubo `Fatal`, `Cannot redeclare` ni `ParseError`.
  - El verde de la Tarea 1 y el final salieron con 0, en 26 tests. Los avisos son el ruido conocido de `/app/.env` en un worktree.
  - Pint, `red-team-fuzzer` y `universal-pattern-detector` salieron con 0 y sin hallazgos.
- **Seguridad y alcance:** no hay secretos, inyección ni cambios fuera de alcance. `ProcessBuilder` recibe un argv y el valor del `env` es fijo, así que no hay entrada externa.

**Tres observaciones que no bloquean:**
- La verificación usó el lock `/home/cesar/ai-worktrees/_plans/seg-suite.lock`, no el `_planes/` que escribe el plan. Es el directorio real de esa convención: el error de tipeo está en el plan. Solo cambia el cerrojo que serializa la suite, no lo que se prueba.
- El comentario del test, `tests/Feature/PestEnSerieSegunElRunnerTest.php:96` y `:115`, dice «el runner es Alpine». Alpine es la imagen de prueba local; `ubuntu-latest` no lo es.
- Sigue pendiente lo que el plan deja fuera del alcance local. Para dar el problema por resuelto falta el log del paso «Pest» en el CI del PR, en `ubuntu-latest`, sin `--parallel` y en menos de 55 minutos.

VEREDICTO: APROBADO
