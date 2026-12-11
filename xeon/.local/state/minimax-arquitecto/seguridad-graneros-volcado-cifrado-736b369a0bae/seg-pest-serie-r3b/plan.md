# seg-pest-serie-r3b — El test de Pest en serie corre con `sh -e`, delimita los argumentos y exige que el código de salida se propague

Worktree `/home/cesar/ai-worktrees/seg-pest-serie`, rama `fix/pest-serie-por-runner` (PR #412). Base = HEAD (12e3e743 + planes). Sin push.

## Diagnóstico

La re-crítica de Gemini del plan `seg-pest-serie-r2` (`.superpowers/minimax/seg-pest-serie-r2-gemini/critica-plan.md`, objeciones 4 y 5) encontró dos problemas en el test de comportamiento de `tests/Feature/PestEnSerieSegunElRunnerTest.php:118-162`:

1. **El shell no es el de Actions.** El test ejecuta el `run` con `sh -c` (línea ~138), pero el paso «Pest» (`ci.yml:407-426`) no declara `shell`, así que GitHub Actions usa su shell predeterminado en Linux: `bash -e {0}` (el `shell` explícito de otro paso está en `ci.yml:112`). Sin `-e`, un comando intermedio que falle no corta el script en el test y sí en el CI.
2. **El `php` falso es demasiado permisivo.**
   - Imprime `PHP $*` (línea ~131): pierde los límites entre argumentos, así que un `"--processes=$procesos"` partido en dos pasaría igual.
   - Siempre sale 0: si alguien añadiera `|| true` tras la llamada a Pest en `ci.yml:420` o `:425`, el CI se tragaría los fallos de la suite y las 7 filas seguirían en verde.

Gemini también objetó otros puntos que no requieren cambios:
- **1, «`-le 3` activo».** Era transitorio: Gemini leyó `ci.yml` mientras el constructor hacía la mutación de r2. Hoy `git diff --quiet HEAD -- .github/workflows/ci.yml` sale 0 y HEAD tiene `-le 2`.
- **3, mutación con `;`.** El bloque de r3 se encadena con `&&` y comprueba que la mutación cambió el archivo.
- **6, condición de cierre.** Queda como condición del arquitecto (ver abajo).
- **7, Pint antes del commit.** Queda incorporado.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es un test de contrato.

## Datos de cliente: no

Solo un test de CI; sin datos personales ni de producción.

## Docker permitido

Solo para la base y Redis de prueba de Pest, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Hooks omitidos: ninguno

Las críticas de Gemini de este plan corren bajo `flock /run/user/1000/critica-gemini.lock`.

Los commits se hacen con `git commit --only -- <rutas>`, con el pre-commit del repo activo y sin `-c core.hooksPath=/dev/null`.

## Tarea 1 — `sh -e`, argumentos delimitados y propagación del código de salida

**Cambios, solo en `tests/Feature/PestEnSerieSegunElRunnerTest.php`** (`ci.yml` no se toca):

1. **El `php` falso** pasa a ser exactamente este script:
   ```sh
   #!/bin/sh
   printf 'PHP'
   for a in "$@"; do printf ' [%s]' "$a"; done
   printf '\n'
   exit "${PHP_FALSO_RC:-0}"
   ```
2. **La ejecución** pasa a `new Process(['env', '-i', 'PATH='.$dir.':/usr/local/bin:/usr/bin:/bin', 'RUNNER_ES_GITHUB='.$runner, 'PHP_FALSO_RC='.$rc, 'sh', '-ec', $run])`.
   - Es `-ec`, no `-c`.
   - En el test de comportamiento existente, `$rc` es `'0'`.
3. **Dataset de 7 filas** (mismos nombres que hoy), con las cadenas literales exactas. En PHP van entre comillas dobles, con `\n`:

| fila | runner | núcleos | salida exacta |
|---|---|---|---|
| GitHub con 1 núcleo | `'true'` | 1 | `pest-modo=serie nproc=1\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--exclude-group=prefork]\n` |
| GitHub con 2 núcleos | `'true'` | 2 | `pest-modo=serie nproc=2\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--exclude-group=prefork]\n` |
| GitHub con 3 núcleos | `'true'` | 3 | `pest-modo=paralelo nproc=3 procesos=2\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--parallel] [--processes=2] [--exclude-group=prefork]\n` |
| GitHub con 4 núcleos | `'true'` | 4 | `pest-modo=paralelo nproc=4 procesos=3\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--parallel] [--processes=3] [--exclude-group=prefork]\n` |
| Xeon con 1 núcleo | `'false'` | 1 | `pest-modo=paralelo nproc=1 procesos=2\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--parallel] [--processes=2] [--exclude-group=prefork]\n` |
| Xeon con 2 núcleos | `'false'` | 2 | `pest-modo=paralelo nproc=2 procesos=2\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--parallel] [--processes=2] [--exclude-group=prefork]\n` |
| Xeon con 6 núcleos | `'false'` | 6 | `pest-modo=paralelo nproc=6 procesos=5\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--parallel] [--processes=5] [--exclude-group=prefork]\n` |

   En el test existente, `$rc = '0';` se declara **dentro** de la closure, no como parámetro del dataset.

4. **Helper único y test nuevo.**
   - Extraer **un** helper compartido por los dos tests de comportamiento: `function ejecutarPasoPestSegunRunner(string $runner, int $nucleos, string $codigoPhp = '0'): Process`.
     - Crea el directorio temporal, el `nproc` y el `php` falsos, y corre `new Process(['env', '-i', 'PATH='.$dir.':/usr/local/bin:/usr/bin:/bin', 'RUNNER_ES_GITHUB='.$runner, 'PHP_FALSO_RC='.$codigoPhp, 'sh', '-ec', $run])`.
     - Borra el directorio en un `finally` y devuelve el `Process` ya ejecutado.
     - El `$run` sale del paso con nombre exacto `Pest`.
   - Ningún otro sitio del archivo crea un `Process`: los dos tests llaman al helper.
   - El test existente «corre en serie sólo en un runner de GitHub con dos núcleos o menos» usa el helper con `codigoPhp` `'0'`. Exige código 0, stderr vacío y la salida exacta de la tabla.
   - Test nuevo, con este nombre exacto: `it('el código de salida de Pest se propaga en las dos ramas', function (string $runner, int $nucleos, string $salidaExacta): void { … })`.
     - Llama al helper con `codigoPhp` `'3'`.
     - Exige, sin `toContain`: `getExitCode() === 3`, `getErrorOutput() === ''` y `getOutput() === $salidaExacta`.
     - Dataset de 3 parámetros:
       - `'serie' => ['true', 2, "pest-modo=serie nproc=2\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--exclude-group=prefork]\n"]`
       - `'paralelo' => ['false', 6, "pest-modo=paralelo nproc=6 procesos=5\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--parallel] [--processes=5] [--exclude-group=prefork]\n"]`
   - Sin redeclarar funciones existentes; prohibido `skip` y `markTestSkipped`.
5. Actualizar el comentario del bloque: `sh -e` reproduce la semántica de corte de `bash -e` (lo que importa para este script POSIX) sin bashismos. El test no prueba el binario `bash` (la imagen local es Alpine y no lo trae); el shell real lo prueba la línea `pest-modo=` del log del CI.

**Tres rojos por mutación.** El cambio es solo de test, así que cada defecto se introduce en `ci.yml` y se revierte siempre. Para cada mutación hay que cumplir tres reglas:
- Correr **en una sola invocación de bash**, con cwd = worktree y **después** de editar el test, el bloque siguiente, reemplazando `<SED>` y `<FILTRO>`. Todo va encadenado con `&&`, y el `trap` solo se instala tras un `cp` correcto:
  ```bash
  git diff --quiet HEAD -- .github/workflows/ci.yml && antes=$(git hash-object .github/workflows/ci.yml) && tmp=$(mktemp) && cp .github/workflows/ci.yml "$tmp" && trap 'cp "$tmp" .github/workflows/ci.yml; rm -f "$tmp"' EXIT INT TERM && sed -i <SED> .github/workflows/ci.yml && [ "$(git hash-object .github/workflows/ci.yml)" != "$antes" ] && bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b 1 --rojo '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php <FILTRO>'
  ```
- Si el `sed` no cambia el archivo, el bloque se corta antes de verificar: se revisa el patrón, no se fuerza.
- El `trap` cubre `EXIT`, `INT` y `TERM`, pero no `HUP` ni `KILL`. Si una mutación se corta así, al reanudar lo primero es `git diff --quiet HEAD -- .github/workflows/ci.yml`; si falla, `git checkout -- .github/workflows/ci.yml`. Esto es seguro porque la precondición del bloque garantiza que no había cambios previos. Antes de cada mutación y al terminar, se vuelve a comprobar.
- Después de cada rojo hay que comprobar dos cosas:
  - `git diff --quiet HEAD -- .github/workflows/ci.yml` sale 0;
  - **el rojo falló por la razón correcta**, con el script versionado `/home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-serie-r3b/razon-del-rojo.sh`. Lee solo el **cuerpo** del último bloque `rojo=1` (sin las cabeceras `### VERIFICAR`, que repiten el comando, y sin ANSI) y exige `Tests: N failed` anclado, la aserción esperada, y que no haya `Fatal error`, `ParseError` ni `Cannot redeclare`.

Estas son las mutaciones:

| # | qué prueba | `<SED>` | `<FILTRO>` | resultado esperado |
|---|---|---|---|---|
| R1 | propagación en serie | `'s#php -d memory_limit=1G ./vendor/bin/pest --exclude-group=prefork$#php -d memory_limit=1G ./vendor/bin/pest --exclude-group=prefork \|\| true#'` | `--filter=propaga.*serie` | 1 failed, `Failed asserting that 0 is identical to 3` |
| R2 | propagación en paralelo | `'s#--processes="$procesos" --exclude-group=prefork$#--processes="$procesos" --exclude-group=prefork \|\| true#'` | `--filter=propaga.*paralelo` | 1 failed, `Failed asserting that 0 is identical to 3` |
| R3 | que el helper usa `sh -e` | `'/^            echo "pest-modo=serie/i\            false'` | `--filter="corre en serie\|se propaga"` | 3 failed (las 2 filas serie del test existente y la fila `serie` del nuevo), `Failed asserting that 1 is identical to 0` |

En la tabla, `\|` es `|`; va escapado por el formato de tabla.

Si R3 no falla, el helper no quedó con `-ec`: con `-c`, el `false` se ignoraría y las filas pasarían.

**Comprobación de la razón**, inmediatamente después de cada rojo:
- R1: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b 1 'bash /home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-serie-r3b/razon-del-rojo.sh /home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-serie-r3b/verificacion.txt 1 "Failed asserting that 0 is identical to 3"'`
- R2: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b 1 'bash /home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-serie-r3b/razon-del-rojo.sh /home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-serie-r3b/verificacion.txt 1 "Failed asserting that 0 is identical to 3"'`
- R3: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b 1 'bash /home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-serie-r3b/razon-del-rojo.sh /home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-serie-r3b/verificacion.txt 3 "Failed asserting that 1 is identical to 0"'`

**Verde**, con `ci.yml` restaurado:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b 1 '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/CiEnParaleloTest.php'`

**Antes del commit:** `php8.4 vendor/bin/pint tests/Feature/PestEnSerieSegunElRunnerTest.php`.

Commit: `test(ci): el test de Pest en serie corre con sh -e, delimita los argumentos y exige que el código de salida de Pest se propague`.

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b final '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b final 'php8.4 vendor/bin/pint --test tests/Feature/PestEnSerieSegunElRunnerTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b final 'git diff --quiet HEAD -- .github/workflows/ci.yml && git diff --quiet 090e49dcfe9e2206fef2fc25d60ba4505ae379d2 HEAD -- .github/workflows/ci.yml'`. `ci.yml` no cambia en todo el rango desde la base del plan, sea cual sea la cantidad de commits.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r3b final 'universal-pattern-detector --with-semgrep --todo tests/Feature/PestEnSerieSegunElRunnerTest.php'`. El detector solo analiza PHP/TS/Py.

**Condición de cierre del #412** (la registra el arquitecto después del push, que hace él). Precondición externa, comprobada el 3-dic con `gh variable list -R Graneros-Municipalidad/seguridad-graneros`: `RUNNER_CI=github` y `RUNNER_CI_LIVIANO` no existe. Por eso el job `tests` del PR cae en `ubuntu-latest` (`ci.yml:251`) con el tope de 55 min (`ci.yml:265`). Si esas variables cambian, la condición se reevalúa con el runner real. En el run del CI del PR:
- el job «Pint + Pest» corre en un runner `github-hosted` y termina en `success` dentro de su tope de 55 min;
- el log del paso «Pest» trae una línea `pest-modo=serie nproc=N` con N ≤ 2. Si GitHub asignara más núcleos, la línea esperada es la paralela correspondiente, y se informa.

El cierre cita `run_id`, `job_id`, la duración del job y la del paso «Pest».

Reglas:
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- No tocar la skill del arquitecto.

## Fuera de alcance

- `ci.yml` (solo se muta de forma temporal en el rojo).
- Otros tests.
- Push, PR y merge.

## Crítica del plan

- **Gemini.** Una ronda sobre r3 (`critica-plan.md`, CRITICA: OBJECIONES), incorporada completa: razón del rojo con script, helper único con `sh -ec`, filtros por fila, rango de `ci.yml`. La segunda ronda no corrió: Gemini en enfriamiento de cuota desde las 16:17.
- **Codex** (`/home/cesar/ai-worktrees/_logs/codex-critica-seg-pest-serie-r3b.log`). Veredicto literal: «CRITICA: OBJECIONES». Incorporé 1 (referencia de `ci.yml`), 2 (justificación de `sh -e`), 3 (precondición de las variables), 5 (rango completo desde la base) y 6 (recuperación ante `HUP` o `KILL`). La 4 (infraestructura local no versionada) es el entorno estándar de todos los carriles de seguridad, no un defecto del plan.

Sellado con `ARQ_CRITICA_PLAN=0`. Motivo: Gemini en enfriamiento de cuota, crítica de Codex registrada (excepción de Brain del 3-dic, 16:20, hasta que vuelva Gemini).

## Por qué r3b

r3 se construyó (commit `494581c3`) y se verificó entero en verde, pero su `verificacion.txt` arrastra una entrada `rojo=0` con exit 1: el constructor (Codex, en su sandbox) escribió mal la ruta del `verificacion.txt` en la comprobación de razón (`/home/cesar/ai-worktrees/seg-pest-serie-r3/verificacion.txt`). Ese comando nunca puede salir 0 y el archivo es de solo anexar, así que la compuerta de r3 no se puede cumplir sin manipular la evidencia.

r3b es el mismo plan (ya criticado: Gemini una ronda + Codex, objeciones incorporadas) sobre el mismo commit de código, con la evidencia repetida desde cero por el arquitecto. Sellado con `ARQ_CRITICA_PLAN=0` por eso.

PLAN_LISTO
