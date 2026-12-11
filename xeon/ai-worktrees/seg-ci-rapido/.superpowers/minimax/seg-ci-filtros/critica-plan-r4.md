Objeciones al plan `.superpowers/minimax/seg-ci-filtros/plan.md`, contrastadas con el código real:

1. **La afirmación del caso q es falsa** (plan.md:27-29). El caso q no detecta que alguien amplíe la lista cerrada de la regla 4. Fija `vision/app/x.py + android/...` → `t/f/t/f`. Si mañana se agrega `tools/` o `android/` a la lista, el autor solo ajusta la fila y el acoplamiento con `e2e-android` (`ci.yml:1158`) se rompe en silencio. Al saltarse `tests`, «CI listo» queda en rojo.
   - **Corrección:** agregar un caso de estructura que lea la regex de `cambios-terreno` desde `jobs.cambios-terreno.steps[id=filtro].run` (`ci.yml:1142`). Para cada prefijo de la lista cerrada, `<prefijo>x.py` no debe calzar con esa regex.
   - Para que el test lea la lista sin duplicarla, `cambios-por-ruta.sh` la declara una sola vez como arreglo bash `EXENTOS_DE_PEST=(...)`.
   - Borrar la frase «el caso q del test lo detecta».

2. **La suposición «ningún test de Pest lee `vision/{app,tests}`» se verificó solo con un `grep` de literales** (plan.md:21-26). Ese grep no ve rutas armadas (`base_path('vision').'/app'`) ni recorridos genéricos del repo (`RecursiveDirectoryIterator`, `File::allFiles(base_path())`, `Finder`, `git ls-files`, `glob` recursivo).
   - En esta sesión no tuve Bash ni Grep: no pude cerrar el barrido. Solo confirmé que `phpstan.neon` (`paths: [app]`) y `vitest.config.ts:49-68` no alcanzan esos directorios.
   - Si existe un recorrido así, `pest=false` deja una regresión sin probar.
   - **Corrección:** el plan agrega a la Tarea 1 un paso previo obligatorio, registrado con `verificar.sh`:
     `grep -rnE "RecursiveDirectoryIterator|allFiles|Finder::create|ls-files|scandir|glob\(.*\*\*" tests vendor/muni-graneros/*/src`
   - Además una nota en `verificacion.txt` por cada hallazgo, diciendo qué directorio recorre. Si alguno alcanza `vision/` o `transcriptor/`, ese prefijo sale de la lista cerrada.

3. **Los casos del filtro no blindan contra mutaciones de la lista de exclusión de `e2e`** (plan.md:47, 90-98). Hoy ningún caso toca `deploy/`, `.githooks/`, `tools/e2e-android/` ni `tests/Unit/`. Borrar cualquiera de esos prefijos del script deja todos los casos en verde.
   - Tampoco hay casos de límite de prefijo.
   - **Corrección:** agregar estos casos:

     | Caso | Ruta | Esperado (pest/e2e/vision/transcriptor) |
     |---|---|---|
     | t | `deploy/vision-remoto/Caddyfile` | t/f/f/f |
     | u | `.githooks/pre-commit` | t/f/f/f |
     | v | `tools/e2e-android/avd.conf` | t/f/f/f |
     | w | `tests/Unit/X.php` | t/f/f/f |
     | x | `vision/application.py` | t/f/t/f (no es `vision/app/`) |
     | y | `visionaria/x.py` | t/t/f/f |
     | z | `transcriptor/tests_extra/a.py` | t/f/f/t |

4. **El criterio de la prueba en PR real no es verificable tal como está** (plan.md:130-133). Pide ver «`Pint + Pest` (los 4)» y «`Playwright E2E` (los 2)» en `skipping`. Cuando el `if` a nivel de job salta una matriz, GitHub no la expande: aparece un solo check, con el nombre sin evaluar (`Pint + Pest (${{ matrix.shard }}/4)`). Esto lo afirmo de memoria, no lo comprobé en este repo.
   - **Corrección:** redactarlo así: «el o los checks cuyo nombre empieza con `Pint + Pest` y con `Playwright E2E`, en `skipping`, sea uno sin expandir o uno por fragmento». Registrar la salida de `gh pr checks` tal cual.

5. **El comando de verificación omite tests existentes que parsean `ci.yml`** (plan.md:118). Lista 13 a mano. El plan mismo dice «los demás tests que parsean `ci.yml` mandan», pero no los corre.
   - Hay más fuera de la lista: en Pest, `QueuePreforkSinZmqEnElCiTest` y `PuertaDeLasE2eDelBundleTest`; en node, `tests/js/release-sin-red-de-ci.test.js`.
   - **Corrección:** anteponer al comando:

     ```
     T=$(grep -rlE "workflows/ci\.yml|workflows/\*" tests --include=*.php | sort -u)
     J=$(grep -lE "ci\.yml" tests/js/*.test.js)
     ```

     y correr `./vendor/bin/pest tests/Unit/FiltrosPorRutaDelCiTest.php $T --fail-on-skipped …` y `node --test $J`.

6. **Un caso de `ci-listo.sh` pasa aunque el código esté mal** (plan.md:106). «`tests` skipped con `cambios.result == "failure"` → 1» ya da 1 por la regla general de `failure`. No prueba que un `pest=false` de un `cambios` fallido no habilite el salto.
   - **Corrección:** el caso debe ser `cambios: {result: "success", outputs: {pest: ""}}` con `tests` skipped y `probado=false` → 1.
   - Agregar otro: `cambios.result == "success"` y `outputs` sin la clave `pest` (ausente, no vacía) → 1.

7. **«Imprime una línea por job (resultado y motivo)» no tiene ningún caso** (plan.md:55).
   - **Corrección:** en «todo success → 0», exigir que la salida contenga cada nombre de job de `NECESIDADES` exactamente una vez.
   - En «`tests` skipped con pest=false → 0», exigir la palabra `pest=false` en la línea de `tests`.

8. **El cierre contradice el flujo único** (plan.md:143). El plan dice «El constructor no commitea», pero el paso 3 del CLAUDE.md global exige un commit local por tarea con `git commit --only -- <rutas>`. Si `revisar` espera el commit, va a rechazar la entrega.
   - **Corrección:** dejar el commit local por tarea con `git commit --only -- tools/ci/cambios-por-ruta.sh tools/ci/ci-listo.sh .github/workflows/ci.yml tests/Unit/FiltrosPorRutaDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php [README.md]`. Mensaje en español, sin atribución a IA. Sin push ni PR.
   - Si la exclusión es deliberada, citar la orden que la autoriza.

9. **El repo de la verificación final puede ser el equivocado** (plan.md:124). El plan usa `-R Graneros-Municipalidad/seguridad-graneros`. La regla global y el contexto de `JobsLivianosEnGitHubTest.php:447` usan `muni-graneros/seguridad-graneros`.
   - **Corrección:** usar `-R muni-graneros/seguridad-graneros`, o fijar en el plan el nombre canónico que devuelve `gh repo view --json nameWithOwner` y usar ese.

Contra el código, lo demás del plan se sostiene:
- Añadir `cambios` y `ci-listo` a la lista de jobs livianos es compatible con `RunnersPropiosDelCiTest` (sin `permissions`, `runs-on` con la expresión liviana).
- `ReleaseSinRepetirLaSuiteTest.php:158-160` sigue en verde con `needs` como lista.
- `jq` existe en la VM del Xeon (`provisionar.sh:57`).
- `lint-workflows.sh` existe.
- Las variables del PR van por `env`, sin interpolarse en `run`, así que no hay vector de inyección.

CRITICA: OBJECIONES
