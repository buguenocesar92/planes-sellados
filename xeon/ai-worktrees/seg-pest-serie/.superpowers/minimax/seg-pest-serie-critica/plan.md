# seg-pest-serie — Pest decide serie o paralelo según el runner real, no según una variable

Worktree `/home/cesar/ai-worktrees/seg-pest-serie`, rama `fix/pest-serie-por-runner`, base `origin/develop` 6c926b8b. Sin push.

## Diagnóstico

Codex revisó los commits sin revisar del #409 (`/home/cesar/ai-worktrees/_logs/codex-revision-409-post.log`) y devolvió CAMBIOS (hallazgo 1, alto). Lo confirmo en el código:

- El job `tests` («Pint + Pest») va a `ubuntu-latest` en varios casos: con `vars.RUNNER_CI_LIVIANO == 'github'`, con `RUNNER_CI` vacío o `github`, con `inputs.runner == 'github'` y en PRs de forks (`.github/workflows/ci.yml:251`).
- En cambio, el paso «Pest» (`ci.yml:~407-418`) solo corre en serie si `RUNNER_CI_LIVIANO == "github"`.
- Hoy el repo **no tiene** la variable `RUNNER_CI_LIVIANO` (`gh variable list`: solo `RUNNER_CI=github`, `RUNNER_ANDROID`, etc.). Por eso, en `ubuntu-latest` (2 vCPU, repo privado), Pest corre en paralelo, que es justo el caso en que MariaDB 11 deja tablas con error 123 y los workers no terminan (comentario en `ci.yml`, commit 30fa80fc).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es una condición de shell en un workflow y su test de contrato.

## Docker permitido

Solo para la base y Redis de prueba de Pest, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Tarea 1 — La serie depende de `runner.environment` y de los núcleos reales

**Cambios** (solo en el paso «Pest» del job `tests` de `.github/workflows/ci.yml`):
- En `env:`, reemplazar `RUNNER_CI_LIVIANO: ${{ vars.RUNNER_CI_LIVIANO }}` por `RUNNER_ES_GITHUB: ${{ runner.environment == 'github-hosted' }}`.
- En `run:`, la condición de la serie pasa a ser `if [ "$RUNNER_ES_GITHUB" = "true" ] && [ "$(nproc)" -le 2 ]; then` (serie); si no, sigue la rama paralela actual, sin cambios. En runners alojados de 4 o más núcleos (larger runners) y en el Xeon se mantiene la corrida paralela.
- Actualizar los comentarios del paso:
  - en el comentario dentro de `env:`, el motivo (2 vCPU + MariaDB 11, error 123) y que la decisión mira el runner efectivo porque la variable podía faltar, como pasó el 3-dic;
  - en el bloque de comentario que precede al paso, justo después de «…que queda para MariaDB.» y como frase propia, agregar: «salvo en runners alojados por GitHub con 2 núcleos o menos, que corren en serie (ver el `env` del paso)».
- No tocar el `runs-on`, el tope, el paso «Pest (integración de queue-prefork…)» ni otros jobs.

**Tests** (archivo nuevo `tests/Feature/PestEnSerieSegunElRunnerTest.php`, con el estilo de `tests/Feature/CiEnParaleloTest.php`, leyendo `ci.yml` con `Symfony\Component\Yaml\Yaml`):
- **Búsqueda exacta:** en el job `tests` hay **exactamente un** paso con `name === 'Pest'`. No usar `str_starts_with`, porque «Pest (integración de queue-prefork…)» también empieza así.
- El `env` de ese paso tiene `RUNNER_ES_GITHUB` con un valor **idéntico** a `${{ runner.environment == 'github-hosted' }}`.
- Ni el `run` ni el `env` del paso contienen `RUNNER_CI_LIVIANO`, y `expect(array_keys($paso['env']))->toBe(['RUNNER_ES_GITHUB'])`.
- El `run` contiene, como línea exacta (con `trim`), `if [ "$RUNNER_ES_GITHUB" = "true" ] && [ "$(nproc)" -le 2 ]; then`.
- **Test de comportamiento** (dataset con las 4 filas):
  - El `run` del paso **se ejecuta sin modificarlo**.
  - En un directorio temporal se crean dos ejecutables falsos: `nproc` (`#!/bin/sh` + `echo N`) y `php` (`#!/bin/sh` + `echo "PHP $*"`). Ese directorio se crea con `$dir = sys_get_temp_dir().'/pest-serie-'.bin2hex(random_bytes(4))`; los dos falsos llevan `chmod($f, 0755)`, y se borran en un `finally` dentro del `it()` (no `afterEach`).
  - Se ejecuta con `new Process(['sh', '-c', $run], env: [...])` (Symfony Process), con exactamente `env: ['RUNNER_ES_GITHUB' => $valor, 'PATH' => $dir.':'.getenv('PATH')]`. **`sh`, no `bash`**: la imagen de prueba es alpine.
  - Comprobar la salida:

    | `RUNNER_ES_GITHUB` | nproc | la salida contiene | la salida NO contiene |
    |---|---|---|---|
    | `true` | 2 | `./vendor/bin/pest --exclude-group=prefork` | `--parallel` |
    | `true` | 4 | `--parallel --processes=3` | — |
    | `false` | 2 | `--parallel --processes=2` | — |
    | `false` | 6 | `--parallel --processes=5` | — |

  - El proceso debe salir 0, y el directorio temporal se borra al terminar.
  - **Prohibido** `skip`, `markTestSkipped` o `markTestIncomplete` en este archivo.
  - Aserción adicional: el `run` no contiene bashismos (`[[`, `function `).
- **Sin funciones globales nuevas.** `CiEnParaleloTest` y `JobsLivianosEnGitHubTest` ya declaran funciones globales y una redeclaración tumba la suite. Usar closures locales dentro de cada `it()`, o funciones con el sufijo `SegunRunner` (p. ej. `pasoPestSegunRunner()`).
- **El paso hermano no cambia:** el `run` de «Pest (integración de queue-prefork, sin paralelo)» sigue siendo exactamente `php -d memory_limit=1G ./vendor/bin/pest --group=prefork`, y el `env` del job `tests` no tiene `RUNNER_ES_GITHUB` (vive solo en el paso).
- **Documentación:** correr `grep -rn 'RUNNER_CI_LIVIANO' docs/ .github/ tests/`. Toda mención que ate **la corrida en serie de Pest** a esa variable se actualiza en el mismo commit. Las que hablan del `runs-on` de los jobs livianos no se tocan.
- **Formato:** antes del commit, `php8.4 vendor/bin/pint tests/Feature/PestEnSerieSegunElRunnerTest.php` en el host (con `php8.4` del host, porque `composer.json` pide `^8.4`; es liviano).
- La rama paralela conserva `--parallel` y `--processes=`, así que `CiEnParaleloTest` sigue en verde sin tocarlo.

**Verificación**, en dos comandos explícitos, sin corchetes:
- (a) **Rojo**, con el test nuevo escrito y **antes** de tocar `ci.yml`, solo con el archivo nuevo. Debe salir distinto de 0 **por fallos de aserción**: `env`, la línea del `if` y la fila `true/2`. Si la salida trae `Fatal error`, `Cannot redeclare` o `ParseError`, se corrige el test antes de tocar `ci.yml`:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie 1 --rojo '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php'`
- (b) **Verde**, después de cambiar `ci.yml`, con los 5 archivos (debe salir 0):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie 1 '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php'`

Commit: `ci(pest): la corrida en serie depende del runner real (github-hosted con 2 núcleos), no de RUNNER_CI_LIVIANO, que hoy no existe`.

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie final '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie final 'php8.4 vendor/bin/pint --test tests/Feature/PestEnSerieSegunElRunnerTest.php'`. PHPStan nivel 8 completo lo corre el CI del PR, porque en el Xeon no hay carga pesada (orden de César, 2-dic).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie final 'universal-pattern-detector --with-semgrep --todo tests/Feature/PestEnSerieSegunElRunnerTest.php'`
  - El flag `--todo` existe (`universal-pattern-detector --help`).
  - El detector solo analiza PHP, TS y Python: con `ci.yml` o `.` en modo diff no evalúa ningún archivo de este cambio. Por eso apunta al único archivo PHP nuevo.
  - `ci.yml` queda cubierto por el test de comportamiento y por `red-team-fuzzer .`.

**Pendiente fuera del alcance local** (lo registra el arquitecto, no el constructor): el objetivo real se cumple solo cuando el CI del PR en GitHub muestre el paso «Pest» en verde en `ubuntu-latest`, en serie y dentro del tope de 55 minutos. Evidencia: el log del paso «Pest» del run del PR, sin `--parallel`, en `ubuntu-latest` y con una duración menor que 55 min. El informe de cierre cita el id del run y la duración. Un test de contrato en verde no basta para declararlo arreglado.

Sin suite completa, Playwright, PHPStan completo, emulador ni builds en local; eso lo corre el CI del PR en GitHub.

Reglas:
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- No tocar la skill del arquitecto ni sus scripts.

## Fuera de alcance

- El `runs-on` del job `tests` y la variable `RUNNER_ANDROID` (otro carril, dev-ce).
- El tope de minutos.
- Otros jobs.
- Crear o cambiar variables del repo.
- Push, PR y merge.

## Crítica del plan

Tres rondas de Opus; incorporé todas las objeciones de fondo:
- test de comportamiento con `php` y `nproc` falsos;
- `sh` en vez de `bash`;
- nombres sin colisión;
- paso hermano y claves exactas del `env`;
- rojo por aserción;
- Pint con `php8.4`;
- `PATH` y limpieza literales;
- evidencia del CI.

Sello con `ARQ_CRITICA_PLAN=0` para no seguir iterando: Pest correr en paralelo sobre 2 vCPU bloquea el release #407 a producción, con prioridad máxima según César.

## Datos de cliente: no

Solo workflows de CI y tests; sin datos personales ni de producción.

PLAN_LISTO
