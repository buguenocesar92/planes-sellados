# ci-listo — informe de construcción

Repo: `Hefesto-spa/hefesto-scaffold` · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-ci-listo` · rama `ci/ci-listo`
Base: `adbc1927bcde71197877fe742552dfc818f101fa` (cabeza de `feature/ci-rapido`, PR #231 sin fusionar)

## Qué se construyó

Tarea 1 (única del plan): el job agregador «CI listo» en `.github/workflows/ci.yml`, con su test.

- `.github/workflows/ci.yml` (+22 líneas, al final): job `ci-listo`, `name: CI listo`, `if: always()`,
  `needs: [estatico, tests, seguridad, e2e, secretos]`, `runs-on: ubuntu-24.04`, `timeout-minutes: 5`,
  `permissions: {}`, un solo paso que recibe `needs.*.result` por `env` y falla si algún resultado no es
  `success` o `skipped`. Sin checkout, sin acciones de terceros, sin secretos.
- `tests/Generador/CiListoTest.php` (nuevo, 88 líneas): fija la estructura del job y del paso (claves exactas,
  `env` y `run` literales), ejecuta el `run` real extraído del YAML con `bash --noprofile --norc -eo pipefail -c`
  (el intérprete de Actions en Linux) sobre cinco casos simulados de `needs.*.result`, y comprueba que ningún job
  fuera de la isla (`desplegar`, `migrar`) corra en un runner self-hosted.
- `tests/Generador/CiReutilizableTest.php` (+4/−3, solo las líneas 87-91): la aserción pasa a exigir seis jobs
  (`estatico`, `tests`, `seguridad`, `e2e`, `secretos`, `ci-listo`) y a que solo `ci-listo` tenga `needs`. Ninguna
  otra aserción se tocó ni se debilitó.

Sin patrón de diseño: el plan lo descarta (agregador nativo de GitHub Actions, sin código de aplicación).

## Evidencia

Todo registrado en `verificacion.txt` por `verificar.sh`, en serie.

| Fase | Resultado |
|---|---|
| Rojo (test antes del código) | `Tests: 8 failed, 7 warnings (167 assertions)`; el mensaje `ci.yml no tiene el job ci-listo` presente |
| Verde (11 archivos de test) | `Tests: 106 warnings (1239 assertions)`, sin fallos; `actionlint -shellcheck=`, `check-toolchain-pins`, `probar-guardia-token` y `probar-auth-composer` en 0 |
| Alcance tras el commit | 1 commit, 3 archivos exactos, `numstat` `22,0` y `4,3`, `ci.yml` idéntico a la base en sus 560 primeras líneas, `CiReutilizableTest.php` idéntico fuera de 87-91, árbol limpio |
| Final | precondición 0 · lint 0 · Pest bajo `carga-segura` 0 · `red-team-fuzzer` 0 (0 ALTO, 0 MEDIO) · `universal-pattern-detector --with-semgrep` 0 (0 ALTO/MEDIO/BAJO) · `gitleaks git` 0 · integridad de git 0 |

Los `warnings` de Pest son del entorno sin `.env` en este worktree (los tests pasan igual); el plan los anticipa.

`universal-pattern-detector .` reports `0 archivos analizados` porque excluye `tests/` y solo lee extensiones de
código; por eso se corrió también sobre `tests/Generador/CiListoTest.php` archivo por archivo (1 archivo, 0
hallazgos). El YAML lo cubre `actionlint`.

## Commit

`a4dd266a` — `ci: job «CI listo» que resume los resultados de ci.yml para el ruleset de la org`
(mensaje en español, sin atribución a IA).

## Lo que falta (no corresponde al constructor)

El plan reserva al arquitecto lo remoto: push de `ci/ci-listo`, PR apilado sobre `feature/ci-rapido` (se redirige a
`develop` cuando #231 se fusione), `ci-github.sh` y el filtro de `gh pr checks` que exige un único check `CI listo`
en `pass` del workflow `CI`. El constructor tiene prohibidos push, PR, `gh` y red.
