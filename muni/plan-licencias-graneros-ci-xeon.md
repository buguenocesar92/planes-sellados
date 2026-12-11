# Plan

Que ningún job de CI de `licencias-graneros` quede atado a runners de GitHub: todo CI/CD corre en el Xeon (decisión de César, 22-nov).
Hoy los workflows de este repo están deshabilitados a mano justamente porque corrían en GitHub.

## Diagnóstico

Jobs con `runs-on: ubuntu-latest` fijo (sin la expresión del Xeon):

- `.github/workflows/cd.yml:226`

- El job `desplegar` de `cd.yml` solo corre con `workflow_dispatch` y hoy solo imprime pasos; igual pasa a la expresión, para que nada quede fijo en GitHub.

- El resto del ecosistema usa esta expresión (p. ej. `feria-graneros/.github/workflows/ci.yml:73`):
  `runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}`
- `RUNNER_CI=xeon` ya está definida en el repo y el repo ya está en `CI_REPOS` del despachador
  (`/home/cesar/Dev/scripts/ci-xeon/config.sh:94`). Los `services:` (p. ej. `mariadb:11`) funcionan en el Xeon
  (`feria-graneros`, `credenciales-graneros`, `seguridad-graneros` los usan).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es cambiar el runner de cada job; no hay diseño.

## Tarea 1

- En cada línea listada arriba, reemplaza `runs-on: ubuntu-latest` por la expresión de arriba, idéntica. No cambies
  pasos, disparadores ni permisos.
- Si un job usa algo que en el Xeon no existe tal cual (por ejemplo `npx playwright install --with-deps` que pide
  `sudo apt`), mira cómo lo resuelve `seguridad-graneros/.github/workflows/ci.yml` o `feria-graneros` en el Xeon y
  replica ESE patrón; dilo en `reporte.md`. Si no hay forma, deja el job como está y explícalo (no lo borres).
- No habilites workflows ni toques variables del repo (lo hace el arquitecto).

Verificación:

```bash
bash "$S/verificar.sh" ci-xeon 1 --rojo '! grep -nE "runs-on:[[:space:]]*ubuntu-latest[[:space:]]*$" .github/workflows/*.yml'
bash "$S/verificar.sh" ci-xeon 1 '! grep -nE "runs-on:[[:space:]]*ubuntu-latest[[:space:]]*$" .github/workflows/*.yml'
bash "$S/verificar.sh" ci-xeon 1 'actionlint .github/workflows/*.yml'
```

Salida esperada: el rojo (antes del cambio) sale con exit 1 porque encuentra las líneas; el verde, exit 0 sin
coincidencias; `actionlint` exit 0 (si reporta avisos PREEXISTENTES ajenos a `runs-on`, lístalos en `reporte.md` y
regístralo igual; no los arregles).

Commit: `ci: los jobs corren en el Xeon con la misma expresión de runner que el resto del ecosistema`.

## Tarea final

```bash
bash "$S/verificar.sh" ci-xeon final 'actionlint .github/workflows/*.yml'
bash "$S/verificar.sh" ci-xeon final 'red-team-fuzzer .'
bash "$S/verificar.sh" ci-xeon final 'universal-pattern-detector --with-semgrep .'
```

Una línea al CHANGELOG si el repo lo lleva.

## Fuera de alcance

- Cambiar pasos de los jobs, versiones de acciones o el despachador del Xeon.
- Push, PR, merge o habilitar workflows.

PLAN_LISTO
