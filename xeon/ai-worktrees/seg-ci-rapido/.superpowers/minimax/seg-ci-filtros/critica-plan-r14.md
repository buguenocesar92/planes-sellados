Revisé el plan contra `ci.yml` y contra los tests que leen el workflow. Rutas, números de línea, el `if` actual en las líneas 256/559/899/936, el `needs` de los jobs, `RunnersPropiosDelCiTest.php:141-148`, `ReleaseSinRepetirLaSuiteTest.php:153-206`, `JobsLivianosEnGitHubTest.php:31`, `Pest.php:46-48` y el uso de `dirname(__DIR__, 2)` en tests Unit son todos correctos. Ningún test existente compara por igualdad exacta el `if` o el `needs` de los jobs pesados, así que el cambio no choca con los candados. Quedan estas objeciones:

1. **La regla 0 (el `trap` de respaldo) no tiene ningún test.** Ningún caso hace que el script termine sin escribir la decisión. Un script sin `trap`, o con un `trap` que escriba `false`, pasaría los 35 casos. `ReleaseSinRepetirLaSuiteTest.php:324` sí cubre el `trap` de `ya-probado`.
   **Corrección:** agregar al bloque de estructura de `FiltrosPorRutaDelCiTest.php`:
   - que el script calce con `/trap '[^']*exit 0' EXIT/`;
   - que el cuerpo del `trap` contenga `pest=true`, `e2e=true`, `vision=true`, `transcriptor=true` y `::warning`;
   - que el script no contenga `set -e` ni `set -euo`.

2. **La lista de exentos de `e2e` no queda fijada por el test, aunque la sección «Portabilidad» lo exige.** «Portabilidad» pide que esté en un solo arreglo. La Tarea 1 (línea 68) solo describe la lista, sin nombre de arreglo. El test lee únicamente `EXENTOS_DE_PEST`. El constructor puede escribir la lista en línea dentro de un `case` o de un `if`, y nadie lo detectaría.
   **Corrección:** declarar `EXENTOS_DE_E2E=(tests/Unit/ tests/Feature/ vision/ transcriptor/ android/ tools/e2e-android/ deploy/ .githooks/ .github/workflows/)` en una sola línea del script. El test lo lee igual que a `EXENTOS_DE_PEST` y exige exactamente ese arreglo, en ese orden.
   Lo mismo para los pares job→clave de `ci-listo.sh`: un arreglo o un objeto `jq` declarado una vez, también leído y comparado por el test.

3. **Los comentarios de `ci.yml` quedan desmintiendo al código.**
   - `ci.yml:72-73` dice: «Todo lo demás (PR a develop, forks, workflow_dispatch) prueba completo». Con este plan es falso.
   - El comentario de `tests` y el de `e2e` no mencionan el filtro.
   - El plan no ordena tocar esos textos, y otra sesión que los lea razonará con información equivocada.

   **Corrección:** agregar una viñeta en la sección de `ci.yml`: actualizar `ci.yml:72-73` para decir que en un PR a develop los jobs pesados se saltan además según `cambios` (`tools/ci/cambios-por-ruta.sh`). Sumar un comentario de cabecera a los jobs `cambios` y `ci-listo`, siguiendo el estilo de `cambios-terreno` (`ci.yml:1098-1102`), que diga qué decide cada uno y que «CI listo» es el check a exigir.

4. **El rango del `paths-ignore` no coincide entre secciones.** El diagnóstico (línea 9) cita `ci.yml:17-30` y «Fuera de alcance» (línea 247) cita `ci.yml:19-34`. El bloque real es `ci.yml:19-25` (push) y `ci.yml:28-34` (pull_request).
   **Corrección:** unificar a `ci.yml:19-34`.

5. **No hay comprobación de que el script consulte git una sola vez y solo con la forma exigida.** El git falso devuelve `FAKE_CAMBIOS` a cualquier invocación, y el control usa `str_contains` sobre `args`. Si el script llamara además, por ejemplo, a `git diff` sin `--no-renames` o a `git log` y usara esa salida, los casos seguirían en verde. El caso `o` (renombre) no prueba el efecto de `--no-renames`, solo que el argumento aparezca.
   **Corrección:** en los casos de PR que llegan a git, exigir que `<tmp>/args` tenga exactamente una línea no vacía y que sea `-c core.quotePath=false diff --no-renames --name-only <sha>...HEAD ` (con el espacio final que deja `printf '%s '`). Usar `toBe` sobre la línea recortada, no `str_contains`.

Sin otras objeciones de seguridad:
- `BASE_DEL_PR` se valida por regex antes de llegar a git (caso r4).
- Las rutas del diff no se reimprimen (caso s).
- `ci-listo.sh` no repite valores de `outputs`.
- `toJSON(needs)` entra por `env`, no interpolado en `run`.
- Que un PR pueda editar sus propios `tools/ci/*` es lo mismo que poder editar `ci.yml` en un `pull_request`, así que no agrega superficie nueva.

CRITICA: OBJECIONES
