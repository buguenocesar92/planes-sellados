# seg-android-runner — El emulador Android corre en el larger runner de 4 núcleos

Worktree `/home/cesar/ai-worktrees/seg-android-runner`, rama `fix/emulador-runner-grande`, base `origin/develop` 6c926b8b. Sin push.

## Diagnóstico

Con `RUNNER_CI=github`, el job `e2e-android` («E2E del APK en emulador Android», `.github/workflows/ci.yml:1121-1123`) cae en `ubuntu-latest`. Para un repo privado ese runner tiene 2 vCPU, y el AVD pide `AVD_CORES: 4`, con swiftshader y sin GPU. Las pruebas miden tiempos (Doze, la cola en menos de 3 s), y en cada run cae una distinta:

- run 47007157218 (#407): Doze y «Resolver» deshabilitado 30 s;
- 4 runs de `bugfix/evidencia-cedula-sin-hash`: la cola en ≤ 3 s.

El último run verde (46993509383) corrió sobre un árbol que solo difiere de develop en #406, que no toca la app de terreno.

César aprobó un larger runner de 4 núcleos con KVM. La etiqueta es `ubuntu-4-cores` y está en la variable de repo `RUNNER_ANDROID`, que crea el coordinador.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es una expresión de `runs-on` y su test de contrato.

## Docker permitido

Solo para la base y Redis de prueba de Pest, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Tarea 1 — `e2e-android` usa `vars.RUNNER_ANDROID` cuando no va al Xeon

**Cambios** (solo en el job `e2e-android`):
- En `runs-on`, el respaldo final `|| 'ubuntu-latest'` pasa a `|| vars.RUNNER_ANDROID || 'ubuntu-latest'`.
- La rama del Xeon, Dependabot y el fork quedan idénticos.
- Un comentario de dos o tres líneas encima del job explica el porqué: 2 vCPU no alcanzan para un AVD de 4 núcleos con pruebas de tiempo; se usa el larger runner `ubuntu-4-cores` aprobado por César el 3-dic.
- Ningún otro job usa `RUNNER_ANDROID`. No cambiar `AVD_CORES` ni las pruebas Android.

**Tests** (agregar a `tests/Feature/RunnersPropiosDelCiTest.php`, sin aflojar los existentes):
- El `runs-on` de `e2e-android` contiene `vars.RUNNER_ANDROID || 'ubuntu-latest'`, y `vars.RUNNER_ANDROID` aparece después de `fromJSON('["self-hosted","xeon-ci","xeon-android"]')`. Es decir, el Xeon sigue mandando cuando corresponde.
- Ningún otro job de `ci.yml` menciona `RUNNER_ANDROID`. Tampoco otro workflow de `.github/workflows/` (el larger runner cobra por núcleo).
- Siguen en verde todos los tests existentes del archivo. Entre ellos, el que exige `|| 'ubuntu-latest'`, que no se cobre `municipal` y que exige `"xeon-android"` en `e2e-android`.

**Verificación** (el rojo primero, con los tests nuevos antes de tocar `ci.yml`):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-android-runner 1 [--rojo] '~/bin/carga-segura seg-and-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-android-runner tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php'`

Commit: `ci(android): el emulador corre en el larger runner de 4 núcleos (vars.RUNNER_ANDROID); con 2 vCPU las pruebas de tiempo caían al azar`.

## Verificación final

- `verificar.sh seg-android-runner final '~/bin/carga-segura seg-and-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-android-runner tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php'`
- `verificar.sh seg-android-runner final 'red-team-fuzzer .'`
- `verificar.sh seg-android-runner final 'universal-pattern-detector --with-semgrep --todo tests/Feature/RunnersPropiosDelCiTest.php'`

Sin suite completa, Playwright, PHPStan completo, emulador ni builds en local.

Reglas:
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- Si no hay `vendor/`, copiarlo de `/home/cesar/ai-worktrees/seg-e2e-develop/vendor` solo si `composer.lock` es idéntico (`cmp`). Si no lo es, `~/bin/carga-segura seg-and-composer -- composer install --no-interaction`.

## Fuera de alcance

- El job de Pest y otros jobs.
- Las pruebas Android.
- La variable del repo.
- Push, PR y merge.

PLAN_LISTO
