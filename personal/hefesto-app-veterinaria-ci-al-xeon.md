# hefesto-app-veterinaria — ci-al-xeon

**Estado: APROBADO** (ronda 4 de revisión de arquitecto, sobre el commit `4fe224f`).
Rama `bugfix/ci-al-xeon`. Sin push, PR ni merge (fuera de alcance del plan).

## Objetivo

Que el único job del CI de este repo (`api`) corra en la VM del Xeon y no en los runners
hosted de GitHub, que fallan por facturación de la cuenta `buguenocesar92`.

## Qué cambió

1. `.github/workflows/ci.yml`: el job `api` ya no está clavado a `runs-on: ubuntu-24.04`.
   Ahora usa la expresión que decide el runner según la variable de repositorio
   `RUNNER_CI=xeon`:

   ```
   ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
   ```

   La expresión es **byte a byte** la de `calify-fit-api` (rama `bugfix/supply-chain-al-xeon`,
   commit `ee3c7da`, `ci.yml:30`), verificada con `cmp`.

   Consecuencias: sin `RUNNER_CI=xeon` el CI sigue en GitHub; con la variable va a la VM del
   Xeon; las PR desde forks van SIEMPRE a GitHub (nunca código ajeno en hardware propio);
   Dependabot no recibe `vars`, por eso su propio término lo manda al Xeon.

   No se tocó ningún otro paso, trigger, permiso ni `timeout-minutes` del workflow.

2. `herramientas/test_politica_workflows.py` (nuevo): candado de política. Recorre
   `.github/workflows/*.yml|yaml` y falla si algún job queda con `runs-on: ubuntu-...` fijo, y
   exige que el job `api` siga llevando la expresión de arriba. Con eso, volver a clavar el
   runner a GitHub rompe la suite.

## Verificaciones (con su código de salida real, en `verificacion.txt`)

| Verificación | Resultado |
|---|---|
| test de política en rojo | `FAILED (failures=2)` — exit 1 (esperado) |
| test de política, verde | `Ran 3 tests ... OK` |
| `actionlint .github/workflows/ci.yml` | exit 0, sin salida |
| 4 verificaciones estáticas | exit 0 |
| `unittest discover` (suite completa) | `Ran 16 tests ... OK` (13 de línea base + 3) |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO |
| `bash herramientas/probar.sh` (el job `api` real, con PostgreSQL desechable) | exit 0 — 95 pruebas, 85 pasan, 10 conocidos, **sin fallos nuevos** |

## Pendiente (fuera del alcance del código)

- **Variable `RUNNER_CI=xeon` en el repo** y el repo en el `CI_REPOS` del despachador: los
  gestiona el arquitecto fuera del código. Sin esas dos cosas, el workflow apunta al Xeon pero
  el despachador no lo recoge. Verificado que el runner del Xeon se registra con los labels
  `["self-hosted","xeon-ci"]`, que son los que exige la expresión.
- Push, PR y merge: fuera de alcance del plan.
