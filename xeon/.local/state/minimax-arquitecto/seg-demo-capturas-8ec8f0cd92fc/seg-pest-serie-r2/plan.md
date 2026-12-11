# seg-pest-serie-r2 — Bordes y salida exacta en el test de Pest en serie

Worktree `/home/cesar/ai-worktrees/seg-pest-serie`, rama `fix/pest-serie-por-runner` (PR #412), base = HEAD (068dc1bf + plan). Sin push.

## Diagnóstico

La crítica de Codex al plan `seg-pest-serie` (`/home/cesar/ai-worktrees/_logs/codex-critica-seg-pest-serie.log`) objeta el dataset de `tests/Feature/PestEnSerieSegunElRunnerTest.php:155-160`, que tiene dos problemas:
- **No cubre los bordes:** solo prueba 2, 4 y 6 núcleos. Un `-le 3` (defectuoso) pasaría las 4 filas.
- **Compara con `toContain`:** una salida con invocaciones o flags de más pasaría igual.

**Lo que ya está resuelto:**
- `actionlint -shellcheck= -pyflakes= .github/workflows/ci.yml` sale 0.
- Que la variable `RUNNER_CI_LIVIANO` no exista es estado de GitHub y quedó comprobado con `gh variable list -R Graneros-Municipalidad/seguridad-graneros` (solo `RUNNER_CI=github`, `RUNNER_ANDROID`, …).
- El cuelgue en paralelo quedó demostrado en CI: run 47157432388 del #411, cancelado a los 55 min con `--parallel`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es un dataset de test.

## Datos de cliente: no

Solo un test de CI; sin datos personales ni de producción.

## Docker permitido

Solo para la base y Redis de prueba de Pest, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Tarea 1 — Rama elegida visible en el log, bordes y salida exacta

**Cambios en `.github/workflows/ci.yml`** (solo el `run` del paso «Pest»):
- Primera línea de la rama en serie: `echo "pest-modo=serie nproc=$(nproc)"`.
- Primera línea de la rama paralela, después de calcular `procesos`: `echo "pest-modo=paralelo nproc=$(nproc) procesos=$procesos"`.
- Nada más. Motivo: el log de GitHub muestra el bloque `run` completo, con `--parallel` incluido, así que sin estas líneas no se puede demostrar qué rama corrió.

**Cambios en `tests/Feature/PestEnSerieSegunElRunnerTest.php`:**

1. **Firma y ejecución del test de comportamiento.**
   - La firma pasa a `(string $runner, int $nucleos, string $salidaExacta)`.
   - Se ejecuta con un entorno mínimo explícito, sin heredar nada: `new Process(['env', '-i', 'PATH='.$dir.':/usr/local/bin:/usr/bin:/bin', 'RUNNER_ES_GITHUB='.$runner, 'sh', '-c', $run])`.
   - Aserciones: código de salida 0, `getErrorOutput()` === `''` y `getOutput()` === `$salidaExacta` (con su `"\n"` final, sin `trim`).
   - Se quita `$impedido`.
2. **Dataset con 7 filas y la salida exacta** (dos líneas, cada una terminada en `\n`):

| nombre | runner | núcleos | salida exacta |
|---|---|---|---|
| GitHub con 1 núcleo | `true` | 1 | `pest-modo=serie nproc=1\nPHP -d memory_limit=1G ./vendor/bin/pest --exclude-group=prefork\n` |
| GitHub con 2 núcleos | `true` | 2 | igual que la anterior, con `nproc=2` |
| GitHub con 3 núcleos | `true` | 3 | `pest-modo=paralelo nproc=3 procesos=2\nPHP -d memory_limit=1G ./vendor/bin/pest --parallel --processes=2 --exclude-group=prefork\n` |
| GitHub con 4 núcleos | `true` | 4 | `pest-modo=paralelo nproc=4 procesos=3\nPHP -d memory_limit=1G ./vendor/bin/pest --parallel --processes=3 --exclude-group=prefork\n` |
| Xeon con 1 núcleo | `false` | 1 | `pest-modo=paralelo nproc=1 procesos=2\nPHP … --parallel --processes=2 --exclude-group=prefork\n` |
| Xeon con 2 núcleos | `false` | 2 | igual que la anterior, con `nproc=2` |
| Xeon con 6 núcleos | `false` | 6 | `pest-modo=paralelo nproc=6 procesos=5\nPHP … --parallel --processes=5 --exclude-group=prefork\n` |

   «PHP …» abrevia `PHP -d memory_limit=1G ./vendor/bin/pest`. En el código va completo.
3. **Comentario corregido:** donde dice «El runner es Alpine» (~líneas 96 y 115), poner «la imagen de prueba local es Alpine; `sh` mantiene el script POSIX en cualquier runner».

**Orden TDD:**
- (a) Primero el test nuevo, con `ci.yml` todavía sin los `echo`, y se corre el rojo. El Pest interno tiene que fallar (`verificar.sh --rojo` registra ese fallo como rojo esperado y el wrapper sale 0). Si la salida trae `Fatal error`, `Cannot redeclare` o `ParseError`, se corrige el test.
- (b) Después se agregan los `echo` en `ci.yml` y se corre el verde.

**Comandos:**
- Rojo:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 1 --rojo '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php'`
- Verde:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 1 '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/CiEnParaleloTest.php'`

**Prueba de mutación** (comprueba que el test detecta un `-le 3`; restaura `ci.yml` siempre, incluso si falla). Con cwd = worktree y sin cambios sin commitear en `ci.yml` (`git diff --quiet -- .github/workflows/ci.yml`), correr **este bloque tal cual** en una sola invocación de bash:
```bash
antes=$(git hash-object .github/workflows/ci.yml); tmp=$(mktemp); cp .github/workflows/ci.yml "$tmp"; trap 'cp "$tmp" .github/workflows/ci.yml; rm -f "$tmp"' EXIT INT TERM; sed -i 's/"$(nproc)" -le 2/"$(nproc)" -le 3/' .github/workflows/ci.yml; bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 mutacion --rojo '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php'
```
Después: `git diff --quiet HEAD -- .github/workflows/ci.yml` (sale 0, sin rastro de la mutación).

**Límites declarados del test:**
- `env -i` no es un sandbox: evita heredar secretos del entorno, pero el script del YAML corre con el UID del proceso. Es aceptable porque el YAML es del propio repo y se revisa en PR.
- El test usa `sh`. GitHub Actions corre el `run` con `bash -e {0}`, y el script es POSIX, así que se comporta igual.
- La prueba de que el shell real eligió la rama correcta es la línea `pest-modo=… nproc=…` del log del CI del PR, que es la condición de cierre.
- La imagen de prueba local es Alpine y no trae bash.

Commit (después del verde y antes de la mutación): `ci(pest): el log dice qué rama corrió (serie/paralelo) y el test cubre los bordes de 1 y 3 núcleos con salida exacta`.

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 final '~/bin/carga-segura seg-pserie-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 final 'php8.4 vendor/bin/pint --test tests/Feature/PestEnSerieSegunElRunnerTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 final 'timeout 120 actionlint -shellcheck= -pyflakes= .github/workflows/ci.yml'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 final 'git diff --quiet HEAD -- .github/workflows/ci.yml'`. No queda la mutación.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-serie-r2 final 'universal-pattern-detector --with-semgrep --todo tests/Feature/PestEnSerieSegunElRunnerTest.php'`

**Condición de cierre del #412** (la registra el arquitecto después del push, que hace él): el log del paso «Pest» del CI del PR en `ubuntu-latest` contiene la línea `pest-modo=serie nproc=2` (registrar el `nproc` real), el paso termina en verde y en menos de 55 min. El cierre cita el id del run y la duración.

Reglas:
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`, y `ci.yml` sin la mutación.
- Sin `--no-verify`.
- No tocar la skill del arquitecto.

## Fuera de alcance

- `ci.yml` fuera de las dos líneas `echo`.
- Otros tests.
- Push, PR y merge.

## Crítica del plan

Codex hizo 3 rondas (`/home/cesar/ai-worktrees/_logs/codex-critica-seg-pest-serie-r2*.log`). Veredicto literal de la última: «CRITICA: OBJECIONES». Incorporé las de fondo:
- rojo con el wrapper aclarado;
- salida exacta con `\n` y stderr vacío;
- `env -i`;
- mutación con `trap`;
- línea `pest-modo` con `nproc` en el log;
- condición de cierre verificable.

Quedan declaradas como límite: bash frente a sh y que `env -i` no es un sandbox. `universal-pattern-detector` solo analiza PHP/TS/Py, por eso va con `--todo` sobre el test.

Sellado con `ARQ_CRITICA_PLAN=0`. Motivo: agy sin sesión, crítica de Codex registrada (regla acordada con Brain el 3-dic, hasta que César reautentique agy; al volver Gemini, se re-critica si sigue abierto).

PLAN_LISTO

