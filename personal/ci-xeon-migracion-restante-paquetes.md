# CI al Xeon: paquetes que quedaban en runners de GitHub (23-nov)

Origen: auditoría de dev-b4 (jobs de 3 días en `ubuntu-24.04`/`ubuntu-latest`).

| Repo | Estado | Qué se hizo |
|---|---|---|
| infra-contabo | **Ya en el Xeon** | `main` ya tiene `runs-on` con RUNNER_CI en los 3 jobs; los últimos runs (main y PR) corrieron en `xeon-ci-4/5/6`. La auditoría vio ramas viejas basadas en el `main` anterior. No se tocó `.github/` (3 sesiones infra-contabo-* activas). |
| hefesto-laravel-mfa | **Lo lleva dev-23** | Commit `f03e46b` en el PR #8 (`feature/claude-mfa-canales-20261116` → develop), en revisión. Repo ya en CI_REPOS y con RUNNER_CI=xeon. Carril propio descartado para no duplicar. |
| hefesto-laravel-candados | **PR #10 → develop, aprobado** | Plan `candados-ci-xeon` sellado; MiniMax construyó (561ac12: `runs-on` con RUNNER_CI + `tests/Unit/PoliticaDeWorkflowsTest.php`); revisión: Antigravity y Copilot sin cuota → Claude APROBADO. Pest 161/161, PHPStan OK, Pint OK, escáneres 0. Se creó la rama `develop` (no existía) desde `main` 8a20a12. Se agregó a CI_REPOS personal y se reinició el despachador. |

## Pendiente para César

- **CI del PR #10 en cola**: el Xeon personal tenía ~95 jobs esperando (hefesto-scaffold 37, cotizador 26, calify 13…),
  atiende del más viejo al más nuevo. Un vigilante (`setsid`) fusiona el PR #10 a develop cuando salga verde en
  561ac12 y lo anota abajo; si falla o cambia el PR, no fusiona.
- **PR duplicados en candados**: #7 (`feature/claude-runner-ci` → main, del 16-nov) y #9 (`bugfix/ci-al-xeon` → main,
  borrador, de otra sesión, con fallback `ubuntu-24.04`) hacen lo mismo. Con #10 en develop, #7 y #9 sobran: cerrarlos
  (no los cerré porque #9 es de otra sesión). El fallback da igual: con RUNNER_CI=xeon nunca se usa salvo en forks.
- `develop → main` de candados queda para el release normal.
- Observaciones no bloqueantes: el mensaje de 561ac12 dice que Dependabot va a GitHub (va al Xeon); MiniMax sugiere
  CODEOWNERS sobre `.github/workflows/**` y `composer install --no-scripts` en PR de Dependabot.
- DeepSeek sin saldo (402): el plan se selló sin su crítica.

## Bitácora del vigilante
- 2026-11-23T03:46:19-03:00 vigilante: CI del Xeon verde; PR #10 fusionado a develop.
- 2026-11-23T03:47:58-03:00 #7 comentado y cerrado (sin marcador ni worktree vivo).
- 2026-11-23T03:47:58-03:00 #9 comentado; NO cerrado: su worktree /tmp/ai-worktrees/hefesto-laravel-candados-ci-al-xeon existe y no se identificó la sesión dueña. Cerrarlo si nadie lo reclama.
- 2026-11-23 #9 lo fusionó otra sesión directo a main (no pasó por develop): develop y main chocaban en ci.yml y el test.
  PR #11 `chore/devuelve-main-a-develop` → develop devuelve main (versión de main, fallback `ubuntu-24.04`); árbol
  idéntico a main, Pest 161/161. Vigilante lo fusiona con CI verde del Xeon.
- 2026-11-23T12:27:03-03:00 vigilante: CI del Xeon verde; PR #11 fusionado a develop.
