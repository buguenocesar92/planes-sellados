Contrasté el plan con `.github/workflows/ci.yml` (jobs en las líneas 83, 252, 515, 555, 895, 932, 984, 1103, 1151 y 1612; los `needs` en 255, 558, 898, 935 y 1154), con `tests/Feature/JobsLivianosEnGitHubTest.php` y con `tests/Feature/ReleaseSinRepetirLaSuiteTest.php`. Las referencias que cita son correctas: `ci.yml:1110` y `ci.yml:1142`, `ci.yml:1158`, `JobsLivianosEnGitHubTest.php:31`, `RunnersPropiosDelCiTest.php:141-148`, `VersionDePythonFijadaPorDigestTest.php:61-62`, `Pest.php:46-48`, `ReleaseSinRepetirLaSuiteTest.php:327-331` y `369-371`, y `provisionar.sh:57` (jq). La tabla de casos de `cambios-por-ruta.sh` (a…z, g2, r2, r3) es coherente con las reglas 1 a 4, y los candados de `ReleaseSinRepetirLaSuiteTest.php:141-209` siguen pasando con `needs: [ya-probado, cambios]`. Quedan estas objeciones:

1. **El barrido de exentos de `e2e` no mira el código que Playwright ejecuta.** El barrido (plan, línea 36) recorre `e2e`, `resources/js`, `resources/app-terreno`, las configs de Vite y Vitest, y `package.json`. No recorre `app/`, `config/`, `routes/`, `database/`, `bootstrap/`, `resources/views/` ni `public/`, que son lo que sirve Laravel durante las E2E (job `e2e`, `ci.yml:754-763`). Si algo ahí lee `android/`, `deploy/`, `tools/e2e-android/`, `vision/` o `transcriptor/`, un PR que solo cambie eso saltaría Playwright sin motivo. No pude descartarlo: en esta sesión no hay grep ni Bash.
   **Corrección:** antes de sellar, el arquitecto corre `grep -rnE "android/|tools/e2e-android|deploy/|\.githooks|vision/|transcriptor/|base_path\('(android|deploy|vision|transcriptor|tools)" app config routes database bootstrap resources/views public` y anota el resultado en el Diagnóstico. Si aparece una lectura, ese prefijo sale de la lista de exentos de `e2e`.

2. **El candado de deriva de Pest solo mira `tests/`.** Un test de Pest puede leer `vision/app` sin escribir esa cadena: a través de código de `app/`, `config/` o un script de `tools/` que el test ejecuta, o armando la ruta por partes (`base_path('vision').'/app'`). En ese caso el candado no salta y el PR sale con `pest=false` por error.
   **Corrección:**
   - Ampliar el recorrido del candado a `app/**/*.php`, `config/**/*.php`, `database/**/*.php`, `routes/**/*.php` y `tools/**` (sin `tools/ci/`).
   - Agregar el patrón `/['"]vision['"]\s*\.\s*['"]\/?(app|tests)|['"]transcriptor['"]\s*\.\s*['"]\/?(app|tests)/`.
   - Agregar un caso que mute un archivo temporal con ese patrón y exija que el candado falle.

3. **No dice qué hacer si un test existente contradice lo que el plan exige.** La línea 93 dice «si uno cae, se ajusta el YAML, nunca el test». Pero si un test existente prohíbe algo que el plan ordena (por ejemplo `always()` a nivel de job, un job sin `!cancelled()` o un `needs` exacto), el constructor queda atrapado: no puede cumplir ambos y sin criterio propio relajará uno de los dos.
   **Corrección:** añadir «Si un test existente choca con un elemento que este plan exige (`if: ${{ always() }}`, `needs`, `runs-on`, checkout), el constructor no elige: se detiene y lo deja en `bloqueo.md` con el test y la línea.»

4. **Ambigüedad en el `git` falso.** Su cuerpo usa `$DIR`, pero el plan no dice si el test interpola la ruta al escribir el archivo o la pasa por entorno. Si queda sin definir, `printf … >> "/args"` falla en silencio y los casos que exigen `<tmp>/args` vacío (a, b, r, r2, r3) pasan aunque el script sí haya llamado a git.
   **Corrección:**
   - Fijar `'DIR' => $tmp` en el entorno de cada `Process` del script.
   - Añadir una aserción de control: en el caso g, `<tmp>/args` existe y no está vacío. Así se prueba que el doble escribe.

5. **No está fijado cómo se invoca el script.** «Corre `tools/ci/cambios-por-ruta.sh` con Process» no dice si va vía `bash` o como ejecutable. El commit lo hace el arquitecto con `git commit --only`, y si el archivo pierde el bit de ejecución el test y el CI se comportan distinto.
   **Corrección:** el test usa siempre `new Process(['bash', 'tools/ci/cambios-por-ruta.sh'], …)` (y lo mismo con `ci-listo.sh`), igual que el YAML (`bash tools/ci/…`).

6. **Endurecimiento de `BASE_DEL_PR`.** Hoy pasa tal cual a `git diff "$BASE_DEL_PR"...HEAD`. No lo controla quien abre el PR, pero el script va a portarse como workflow reutilizable (sección Portabilidad), y un valor que empiece con `-` se leería como opción de git.
   **Corrección:**
   - En la regla 2, si `BASE_DEL_PR` no calza con `^[0-9a-f]{7,40}$`, fallo abierto (todo `true` y `::warning`, sin llamar a git).
   - Caso nuevo `r4`: `BASE_DEL_PR='--output=/tmp/x'` → t/t/t/t, `<tmp>/args` vacío.
   - En los casos que exigen el sha en `args`, el sha de prueba debe ser hexadecimal (por ejemplo `0123abcd`).

7. **El caso s no fija la salida esperada.** Solo exige que no aparezca `::error::inyectada`. Un script que trate esa línea como ruta desconocida da t/t/t/f; uno que la descarte da f/f/t/f. Los dos pasan.
   **Corrección:** fijar s → t/t/t/f (una línea que no empieza con un prefijo exento hace `pest` y `e2e` true) y exigir las 4 líneas de `GITHUB_OUTPUT`.

CRITICA: OBJECIONES
