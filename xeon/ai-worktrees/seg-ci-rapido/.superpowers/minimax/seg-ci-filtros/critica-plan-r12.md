## Crítica del plan `seg-ci-filtros`

Comprobé el plan contra el código real. Las citas son correctas: los `if:` en `ci.yml:256/559/899/936`, `cambios-terreno` en 1103–1146, el `if` de `e2e-android` en 1158, la lista cerrada en `JobsLivianosEnGitHubTest.php:31`, la regla de `permissions` en `RunnersPropiosDelCiTest.php:141-148`, `ReleaseSinRepetirLaSuiteTest.php:327-331/369-371`, `DocumentacionAlDiaTest.php:291-310` y `VersionDePythonFijadaPorDigestTest.php:61-62`. Los `if` nuevos no chocan con `ReleaseSinRepetirLaSuiteTest.php:158-160`, que solo usa `toContain`. El listado de jobs coincide: `redis-reinicio`, `seguridad` y `escenarios-terreno` nunca se saltan a nivel de job. Aun así, hay huecos.

1. **El test puede pasar con el código mal escrito, porque no exige un directorio temporal nuevo por caso** (líneas 116-123). El plan llama `<tmp>` al directorio del `git` falso y nunca dice que deba ser único y nuevo en cada caso. Si el constructor reutiliza uno, `<tmp>/args` acumula llamadas de casos anteriores. Como todos los casos usan el mismo sha `0123abcd`, la comprobación `str_contains(... diff --no-renames --name-only 0123abcd...HEAD)` pasaría aunque el script no llamara a git en ese caso. Al revés, los casos a/b/r/r2/r3/r4 («args vacío») fallarían por arrastre.
   **Corrección:** «Cada caso crea su propio directorio con `sys_get_temp_dir().'/filtros-ci-'.bin2hex(random_bytes(6))`, escribe ahí el `git` falso, el `args` y el `GITHUB_OUTPUT`, y lo borra al terminar. `FAKE_FALLA` y `FAKE_CAMBIOS` van explícitos en todos los casos (`false` si no se usan).»

2. **«El script sale SIEMPRE con 0» no está garantizado.** Con `set -uo pipefail`, cualquier error no previsto o variable sin definir termina con un código distinto de 0. El job `cambios` queda en `failure`, los pesados corren igual (salida vacía) y «CI listo» queda en rojo sin motivo real. Falta además el caso de `BASE_DEL_PR` **sin definir** en un PR a develop: r2 cubre el vacío, no el ausente.
   **Corrección:** exigir el mismo patrón que `ci.yml:121`, un `trap '…; exit 0' EXIT` que, si no se llegó a escribir la decisión, escriba las cuatro claves en `true`, emita `::warning` y salga con 0. Agregar el caso **r5**: PR a develop con `'BASE_DEL_PR' => false` → t/t/t/t, salida 0, `args` vacío y `::warning`.

3. **Al caso r4 le falta la comprobación del aviso.** La regla 2 exige `::warning` cuando `BASE_DEL_PR` no calza con el formato, pero la línea 125 solo comprueba el aviso en c, d y r2.
   **Corrección:** «En los casos c, d, r2, r4 y r5 la salida contiene `::warning`.»

4. **El candado de deriva no detecta un recorrido del repo entero.** Solo marca líneas que nombran `vision`/`transcriptor` junto a `glob(`, `scandir(`, `RecursiveDirectoryIterator`, `Finder`, `readdir` o `allFiles`. Un test futuro del tipo «ningún archivo del repo trae X» (`git ls-files` sin pathspec, `new RecursiveDirectoryIterator(base_path())`, `File::allFiles(base_path())`, `FilesystemIterator`/`DirectoryIterator`) leería `vision/app/*.py` sin nombrarlo. Un PR con `pest=false` lo saltaría en silencio. El barrido del diagnóstico (línea 30) sí miró `ls-files`, pero el candado no lo hace.
   **Corrección:** agregar al helper `filtrosPorRutaCiDeriva` dos reglas:
   - una línea que no sea comentario con `ls-files` y sin pathspec (`ls-files` seguido de `'`, `"`, `]` o fin de cadena), o con `RecursiveDirectoryIterator(`, `FilesystemIterator(`, `DirectoryIterator(`, `File::allFiles(`, `File::files(` o `Finder::create()->in(` cuyo argumento sea `base_path()`, `base_path('')` o un `dirname(__DIR__, N)` sin subcarpeta → hallazgo;
   - dos casos de control con archivos temporales: `$p = new Process(['git', 'ls-files']);` y `new RecursiveDirectoryIterator(base_path())` son detectados.
   Si el candado cae sobre código existente, va a `bloqueo.md`, como ya dice el plan.

5. **Falta una regla de redacción para los mensajes de `ci-listo.sh`.** En `cambios-por-ruta.sh` los valores vienen del autor del PR, y en `ci-listo.sh` vienen de `toJSON(needs)`. Hoy son valores de GitHub y salidas `true`/`false`, pero el plan no prohíbe imprimir `outputs` arbitrarios. Si un job futuro expone una salida que controle el autor del PR, `ci-listo` la reimprimiría dentro de `::error::…`.
   **Corrección:** «`ci-listo.sh` imprime solo el id del job (de la lista blanca de ids del JSON), su `result` si pertenece a `success|failure|cancelled|skipped` (si no, la palabra `desconocido`) y el motivo con valores fijos (`pest=false`, `probado=true`, `terreno=false`, `android=true`). Nunca reimprime un valor de `outputs`.» Caso de control: `tests` con `result: "::error::x"` → salida 1, y stdout/stderr no contienen `::error::x`.

6. **«CI listo» no es el veredicto único que dice el diagnóstico (líneas 18-19).** Gitleaks (`secretos`) vive en `secretos.yml` (`ReleaseSinRepetirLaSuiteTest.php:36`, `JobsLivianosEnGitHubTest.php:32`) y queda fuera de `needs`. Una protección de rama que exija solo «CI listo» dejaría pasar un secreto filtrado.
   **Corrección:** agregar en «Fuera de alcance»: «"CI listo" resume solo `ci.yml`. Una protección de rama debe exigir también el check de `secretos.yml`.»

7. **Nit sobre `if: always()` en `ci-listo`.** Con `concurrency.cancel-in-progress: true` (`ci.yml:42-44`), cada push nuevo a un PR cancela la corrida anterior, y su `ci-listo` igual arranca y ocupa un runner. Con `RUNNER_CI=xeon` y sin `RUNNER_CI_LIVIANO`, es un slot de VM del Xeon.
   **Corrección:** mantener `always()` (la razón del plan es válida) y dejarlo escrito como costo aceptado en «Fuera de alcance», junto al riesgo ya aceptado de las auditorías.

8. **Bug que ya existe y queda sin dueño.** `cambios-terreno` (`ci.yml:1132`) llama a `git diff` sin `-c core.quotePath=false`. Una ruta no ASCII bajo `android/` o `resources/app-terreno/` sale entre comillas, no calza con `^(android/|…)` y deja `terreno=false`. El plan prohíbe tocar ese job, con razón, pero no lo deja anotado.
   **Corrección:** agregar en «Fuera de alcance»: «Ya existía: `cambios-terreno` y `redis-reinicio` no usan `core.quotePath=false`; se corrige en otro plan.»

CRITICA: OBJECIONES
