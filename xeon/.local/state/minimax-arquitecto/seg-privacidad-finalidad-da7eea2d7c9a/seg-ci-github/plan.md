# seg-ci-github — Los jobs del CI que suponían el kernel del Xeon pasan en runners de GitHub

Worktree `/home/cesar/ai-worktrees/seg-ci-github`, rama `fix/ci-en-github`, base `fix/e2e-develop-1dic` bf14811d (PR #409). Sin push.

## Diagnóstico

César apagó el CI del Xeon el 2-dic: `RUNNER_CI=github` en la organización. En el PR #409 (run 46818719708, job 143246771441, `ubuntu-latest`) falla «Redis sobrevive al reinicio», en el paso «La prueba detecta la variante defectuosa (tiene que dar rojo)» (`.github/workflows/ci.yml:989-1015`).

- El paso verde pasa.
- La variante defectuosa `tests/fixtures/redis-reinicio/variante-root-chown.override.yml` también pasa. Esa variante solo falla si el kernel aplica `fs.protected_regular >= 1` (comentario del fixture, línea 8), y el runner de GitHub tiene `fs.protected_regular=0`: lo imprime el propio paso (`ci.yml:1008`).
- El Xeon lo tenía en 1 por defecto (Ubuntu de escritorio). El job comprueba el defecto real de producción (el VPS también lo aplica), así que el rojo tiene que seguir exigiéndose, no saltarse.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es un paso de preparación del runner en un workflow.

## Docker permitido

Solo para la base y Redis de prueba de Pest, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`. **No** correr `tools/dev/probar-reinicio-redis.sh` en local: eso es carga y lo prueba el CI de GitHub.

## Tarea 1 — El runner aplica fs.protected_regular antes del paso rojo

**Cambios en `ci.yml`, job `redis-reinicio`:**
- Un paso nuevo, con `if: steps.filtro.outputs.redis == 'true'`, ubicado **antes** del paso verde. Se llama «El kernel aplica fs.protected_regular como producción».
- El paso lee `/proc/sys/fs/protected_regular`. Si vale menos de 1:
  - corre `sudo -n sysctl -w fs.protected_regular=1`;
  - vuelve a leer el valor;
  - si sigue menor que 1, o si `sudo -n` falla, termina con `::error title=Kernel sin fs.protected_regular::…` y exit 1, sin seguir en silencio.
- Imprime el valor final.
- Ningún otro cambio en el job. Los pasos verde y rojo quedan intactos.

**Tests** (agregar a `tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php`, parseando el YAML como los tests vecinos):
- El job tiene un paso cuyo `run` contiene `fs.protected_regular` y `sudo -n sysctl -w fs.protected_regular=1`, con el mismo `if` del filtro, y está antes del paso con `id: verde`.
- El `run` de ese paso termina con `exit 1` y contiene `::error` en la rama de fallo. Ejecutar el `run` con bash en un entorno simulado:
  - extraer el script;
  - reemplazar `/proc/sys/fs/protected_regular` por un archivo temporal mediante una variable con valor por defecto (por ejemplo `RUTA_PROTECTED_REGULAR="${RUTA_PROTECTED_REGULAR:-/proc/sys/fs/protected_regular}"`);
  - poner en el PATH un `sudo` falso que falla.
  Con el valor 0 y `sudo` fallando, el script sale con 1 y escribe `::error`. Con el valor 1, sale con 0 sin llamar a `sudo`. Usar `Symfony\Component\Process\Process`, como otros tests del repo que ejecutan scripts.
- Siguen en verde los tests existentes del archivo.

**Verificación** (el rojo primero, con los tests nuevos antes de tocar `ci.yml`):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-github 1 [--rojo] '~/bin/carga-segura seg-cigh-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ci-github tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php'`

Commit: `ci(redis): en runners de GitHub el job activa fs.protected_regular como en producción, para que el rojo de la variante defectuosa siga valiendo`.

## Verificación final

- `verificar.sh seg-ci-github final '~/bin/carga-segura seg-cigh-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ci-github tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php'`
- `verificar.sh seg-ci-github final 'red-team-fuzzer .'`
- `verificar.sh seg-ci-github final 'universal-pattern-detector --with-semgrep .'`

No correr la suite completa, Playwright, PHPStan completo ni builds: van al CI del PR en GitHub.

Reglas:
- Comandos en primer plano.
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- No tocar otros jobs.

## Fuera de alcance

- Otros jobs.
- Dependabot en `runs-on`.
- Push, PR y merge.

PLAN_LISTO
