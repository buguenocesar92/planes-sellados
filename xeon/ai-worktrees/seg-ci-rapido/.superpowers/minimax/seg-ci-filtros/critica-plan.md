No encontré objeciones bloqueantes. Comparé el plan con el código real y estas referencias son correctas:

- **Ubicaciones en `ci.yml`:** el trap de `ya-probado` (`:121`), los `if` actuales de `tests`/`e2e`/`transcriptor`/`vision` (`:256`, `:559`, `:899`, `:936`), Vitest dentro del job de Pest (`:513`), el filtro de `cambios-terreno` y su regex (`:1103-1146`), el checkout fijado (`:1110`), y los `needs`/`if` de `e2e-android` (`:1154`, `:1158`).
- **Lista de jobs:** `ya-probado, tests, seguridad, e2e, transcriptor, vision, redis-reinicio, cambios-terreno, e2e-android, escenarios-terreno`. Con `cambios` agregado, que `ci-listo.needs` sea igual a todos los jobs menos él mismo tiene sentido. Y en la demostración posterior al merge, «Escenarios de terreno», Redis y Trivy sí deben salir en `pass` porque corren siempre (`ci.yml:1608`).
- **`ReleaseSinRepetirLaSuiteTest.php:158-160`** exige solo que `needs` contenga `ya-probado` y que el `if` contenga `!cancelled()` y `probado != 'true'`. El `if` nuevo lo cumple y `needs: [ya-probado, cambios]` también. El test `:187-193` exige que `seguridad` y `cambios-terreno` no tengan `if`, y el plan no los toca.
- **`RunnersPropiosDelCiTest.php`:** `:22-40` exige la expresión de runner en todo job y `:141-148` prohíbe `permissions` fuera de `ya-probado`. Los dos jobs nuevos los cumplen con la expresión liviana de `cambios-terreno` y sin `permissions`.
- **`JobsLivianosEnGitHubTest.php:31`:** ampliar la lista con `cambios` y `ci-listo` les aplica la expresión exacta y la tabla de verdad. El test `:641-672` fuerza a declararlos ahí; si no se declaran, cae.
- **Comportamiento de los dos scripts:**
  - **Fallo de `cambios`:** sus outputs quedan vacíos, `'' != 'false'` es verdadero y los pesados corren; además «CI listo» sale en rojo por `cambios failure`.
  - **Base del PR:** `--no-renames` lista el origen del renombre. La regex `^[0-9a-f]{7,40}$` corta la inyección de opciones en `git diff` (caso r4).
  - **Rutas del diff:** no se reimprimen, así que una ruta con `::error::` no ejecuta comandos de workflow.
  - **Acoplamiento con el emulador:** el caso de estructura «prefijos exentos contra la regex de `cambios-terreno`» impide el emulador saltado con `pest=false`.
- **`~/.local/share/arquitecto-carriles/lint-workflows.sh`** existe y hace lo que el comando de verificación supone.

Hay dos observaciones menores. Ninguna cambia el resultado de los tests:

1. **Mensaje ambiguo en `ci-listo.sh` (líneas 84-85 del plan).** Para «`NECESIDADES` vacío, no JSON o falta la clave X» pide `::error::<job> <result>`, pero en esos casos no hay `result`. Corrección sugerida: imprimir `::error::NECESIDADES invalido` para JSON vacío o inválido y `::error::<clave> ausente` cuando falta `cambios`, `ya-probado` o `cambios-terreno`. Los tests de esos casos solo exigen la salida 1, así que no cambian.
2. **El candado de deriva recorre todo `tools/**` (línea 196).** Si hay binarios, se leen línea por línea. Corrección sugerida: limitarlo a `tools/**/*.{sh,mjs,js,ts,php,py}` (salvo `tools/ci/`). Solo baja el riesgo de un falso positivo; no cambia lo que detecta.

No pude volver a medir los barridos que el plan declara («los cuatro prefijos solo aparecen en comentarios», «35 archivos, 1 cae») porque esta sesión no tiene Bash ni Grep. Si el candado cae sobre código existente, el propio plan lo manda a `bloqueo.md`.

CRITICA: SIN_OBJECIONES
