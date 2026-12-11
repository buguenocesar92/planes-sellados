# Crítica del plan `seg-ci-filtros`

Contrasté el plan con el código. Las citas que da son correctas:
- `JOBS_PESADOS` está en `ci.yml:129-138`.
- La regex de `cambios-terreno` está en `ci.yml:1142`. Incluye `tools/`, así que el PR de entrega enciende el emulador; es coherente con la regla 3.
- El `if` de `e2e-android` está en `ci.yml:1158`.
- La lista de jobs livianos está en `JobsLivianosEnGitHubTest.php:31`.
- `RunnersPropiosDelCiTest.php:141-151` exige que solo `ya-probado` declare `permissions`.
- `tests/Pest.php:46-48` solo extiende el `TestCase` de Laravel en `Feature`; `Unit` no arranca la app.
- El job `e2e` solo levanta mariadb y redis (`ci.yml:588-607`), así que `vision/Dockerfile → e2e=false` es correcto.

Aun así, hay huecos que un implementador literal no resolvería solo.

1. **Pint no está en la verificación, y el shard 1 del CI lo exige.** `ci.yml:373-375` corre `./vendor/bin/pint --test` sobre todo el repo. El test nuevo y el `JobsLivianosEnGitHubTest.php` modificado pueden quedar mal formateados: la verificación local sale verde y el CI del PR, rojo.
   **Corrección:** agregar al comando de la Tarea 1, antes de Pest: `./vendor/bin/pint --test tests/Unit/FiltrosPorRutaDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php`. Además, una instrucción explícita: «correr `vendor/bin/pint` sobre esos dos archivos antes de verificar».

2. **PHPStan nivel 8 no está en la verificación.** Lo exige el CLAUDE.md global en cada tarea, y el CI lo corre en `ci.yml:377-379`. Los helpers como closures sin tipos pueden caer en nivel 8.
   **Corrección:** agregar `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress tests/Unit/FiltrosPorRutaDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php` al comando. Si `phpstan.neon` no analiza `tests/`, el plan debe decirlo con la cita de la línea.

3. **La aserción «la salida contiene cada job exactamente una vez» no se puede verificar con conteo de subcadenas.** Los nombres se pisan: `e2e` está dentro de `e2e-android` y `cambios` dentro de `cambios-terreno`. Un test con `substr_count` falla aunque el script esté bien, y uno laxo pasa aunque sobre una línea.
   **Corrección:** fijar el formato de cada línea, por ejemplo `printf '%s: %s%s\n' "$job" "$result" "${motivo:+ ($motivo)}"`. El test parte la salida en líneas, toma las que empiezan con `<job>: ` (prefijo exacto con dos puntos) y exige exactamente una por clave de `NECESIDADES`. Además, que no haya líneas de más fuera de las `::error::`.

4. **El plan dice que los tests `tests/js/*.test.js` que leen `ci.yml` «son Vitest y necesitan node_modules». Es falso.** El job de Pest los corre con `node --test tests/js/*.test.js` (`ci.yml:489-494`), sin Vitest. Uno de ellos es `release-sin-red-de-ci.test.js`, citado en `ci.yml:1370`, y exige una forma concreta de una línea del workflow. Quedan sin correr localmente cuando sí se pueden correr.
   **Corrección:** agregar al comando `J=$(grep -lE "workflows/ci\.yml|ci\.yml" tests/js/*.test.js || true); [ -z "$J" ] || node --test $J`, y quitar la nota de «solo CI» para esos archivos.

5. **El grep que arma `$T` es frágil.** El patrón `workflows/ci\.yml|workflows/\*` no ve los tests que construyen la ruta por partes, como `base_path('.github/workflows').'/'.$archivo` o `glob(...'/*.y*ml')`. `JobsLivianosEnGitHubTest.php:641-672` recorre todos los workflows, y `RunnersPropiosDelCiTest` y `WorkflowsMitiganCuelgueDeSetupPhpTest` también lo hacen: quedarían fuera si la ruta no aparece literal.
   **Corrección:** usar `grep -rlE "\.github/workflows|workflows['\"/]" tests --include=*.php`. Además, nombrar explícitamente en el comando estos archivos:
   - `RunnersPropiosDelCiTest.php`
   - `JobsLivianosEnGitHubTest.php`
   - `ReleaseSinRepetirLaSuiteTest.php`
   - `PuertaDelEmuladorAndroidCiTest.php`
   - `WorkflowsMitiganCuelgueDeSetupPhpTest.php`
   - `PermisosMinimosDeJobsCiTest.php`
   - `TopeDelJobDePestEnElCiTest.php`
   - `CiEnParaleloTest.php`

6. **No está comprobado que haya `jq` en el runner `xeon-ci`.** `ci-listo` es liviano y corre en `["self-hosted","xeon-ci"]` cuando `RUNNER_CI=xeon`. Ningún job actual de `ci.yml` usa `jq` como binario: `ya-probado` usa `gh --jq`, que va integrado. Si la VM no lo trae, `ci-listo.sh` sale 127 y «CI listo» queda rojo en todo PR.
   **Corrección:**
   - Que el script empiece con `command -v jq >/dev/null || { echo "::error::ci-listo necesita jq"; exit 1; }`.
   - Que el arquitecto confirme, citando `guest/provisionar.sh` del ci-xeon, que `jq` está instalado. Si no lo está, implementar el parseo con `python3 -c 'import json,os…'`, que sí está garantizado en ubuntu-latest y en la VM.

7. **El caso push no prueba que el script no consulte git.** En los casos a, b y r (y en los de la regla 1 en general), un script que hiciera el diff igual y después devolviera todo `true` pasaría el test.
   **Corrección:** en los casos a, b y r, exigir que `<tmp>/args` no exista o esté vacío.

8. **El caso d (diff vacío) y el caso c (git falla) no verifican el `::warning` que el plan exige en la regla 2.** Un script que no avise pasa igual.
   **Corrección:** en c y d, exigir que la salida contenga `::warning` y que no contenga ninguna ruta.

9. **La regla 1 se activa con `BASE_REF == main`, pero ningún caso ejercita `BASE_REF` vacío en un `pull_request`.** Ese caso sería una ruta inesperada, porque el script no distingue «vacío» de «develop».
   **Corrección:** explicitar en la regla 1 «`BASE_REF` vacío en un `pull_request` → todo `true`». Agregar el caso «PR con `BASE_REF` sin definir + `vision/app/caras.py` → t/t/t/t».

10. **Riesgo de seguridad o de proceso no declarado: con `pest=false` también se saltan `composer audit` y `npm audit`** (`ci.yml:390-392` y `483-487`), que dependen de bases de avisos que cambian con los días. Un PR que solo toque `vision/app/` no audita dependencias. Lo compensa el push a develop, pero el plan dice «cada job pesado corre solo si cambió lo suyo» y no nombra este efecto.
    **Corrección:** declarar este efecto en `## Fuera de alcance` o en el diagnóstico, con la razón de por qué se acepta (el push a develop vuelve a correr todo), para que el revisor no lo marque como regresión.

CRITICA: OBJECIONES
