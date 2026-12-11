# Plan

Rehacer desde develop el cambio de la PR #83 (cerrada por ir directo a main): que el CI corra en cada push/PR las
pruebas de reinicio de Redis y del worker que ya existen en `tests/despliegue/redis-reinicio.sh`.

## Diagnóstico

- La PR #83 (rama `hotfix/claude-ci-redis-reinicio-20261116`, commit `54f0df1b6e9a366004462aa5811cde374f302d52`)
  agrega un job a `.github/workflows/ci.yml` (+84/−3) y el test `tests/Feature/CiCorreLasPruebasDeReinicioTest.php`
  (+135) que vigila que el CI lo corra. Ninguno de los dos está en `origin/develop` ni en `origin/main`; el script
  `tests/despliegue/redis-reinicio.sh` sí está, pero ningún job lo llama.
- El cherry-pick sobre `origin/develop` aplica limpio (probado por el arquitecto con `git merge-tree`).
- Regla vigente del CI: todo job corre en el Xeon. El `runs-on` del job nuevo debe usar la MISMA expresión que el
  resto de jobs de `ci.yml` (`vars.RUNNER_CI == 'xeon'` → `["self-hosted","xeon-ci"]`), nunca `ubuntu-latest` fijo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es traer un commit existente.

## Tarea 1

- Rojo: trae SOLO el test (`git checkout 54f0df1b6e9a366004462aa5811cde374f302d52 -- tests/Feature/CiCorreLasPruebasDeReinicioTest.php`)
  y córrelo: debe fallar porque `ci.yml` aún no tiene el job.
- Verde: `git cherry-pick -x 54f0df1b6e9a366004462aa5811cde374f302d52` (si el test ya quedó en el índice, primero
  `git restore --staged --worktree tests/Feature/CiCorreLasPruebasDeReinicioTest.php`). Si el job nuevo no usa la
  expresión de `runs-on` del Xeon, ajústala en un commit aparte y amplía el test para exigirla.
- Commit: el del cherry-pick conserva su mensaje (`chore(ci): las pruebas de reinicio de Redis y del worker corren en cada CI`
  + la línea `(cherry picked from commit …)`).

Verificación:

```bash
bash "$S/verificar.sh" ci-reinicio-redis 1 --rojo 'bash tools/dev/test-aislado.sh cireinicio_t1 tests/Feature/CiCorreLasPruebasDeReinicioTest.php'
bash "$S/verificar.sh" ci-reinicio-redis 1 'bash tools/dev/test-aislado.sh cireinicio_t1 tests/Feature/CiCorreLasPruebasDeReinicioTest.php'
bash "$S/verificar.sh" ci-reinicio-redis 1 '! grep -nE "runs-on:[[:space:]]*ubuntu-latest[[:space:]]*$" .github/workflows/ci.yml'
```

Salida esperada: rojo exit ≠ 0 por aserción; verde exit 0; el grep no encuentra nada (exit 0).

## Tarea final

Cada comando con `bash "$S/verificar.sh" ci-reinicio-redis final '<comando>'`, todos con exit 0:

```bash
bash tools/dev/test-aislado.sh cireinicio_final
bash tools/dev/test-aislado.sh cireinicio_final --pint
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Una línea al CHANGELOG si el repo lo lleva.

## Fuera de alcance

- Cambiar `tests/despliegue/redis-reinicio.sh` o el Dockerfile.
- Push, PR o merge (los hace el arquitecto).

PLAN_LISTO
