# Plan rc-cicd3 — el CI corre solo en el Xeon (sin respaldo ubuntu-latest)

Rama `feat/rc-cicd` (worktree `~/Dev/personal/wt-rc-cicd`). **No hacer push.**

## Diagnóstico

- Política de César (22-nov, vía sesión `dev-b4`): todo CI/CD corre en el Xeon; nada de `runs-on: ubuntu-latest` nuevo
  (le llegan notificaciones de GitHub Actions). Excepción: firma/attestation/SBOM, que este repo no tiene.
- `.github/workflows/ci.yml:39` usa el interruptor `vars.RUNNER_CI == 'xeon' && … || 'ubuntu-latest'`: si se borra la
  variable o llega un PR desde un fork, el job cae en un runner de GitHub. El repo es privado y de una sola persona.
- `tests/test_ci_workflow.py` fija esa expresión literal (`RUNS_ON`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: cambiar una línea de configuración.

## Tarea 1 — runs-on fijo al Xeon

- `ci.yml`: `runs-on: [self-hosted, xeon-ci]`. Quitar el `pull_request` desde forks del alcance: agregar al job
  `if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository`
  (un fork nunca corre código en el Xeon ni en GitHub). Actualizar el comentario de cabecera: el CI corre solo en las
  VMs del Xeon por política; la variable `RUNNER_CI=xeon` queda como marca para el despachador, sin respaldo a GitHub.
- `tests/test_ci_workflow.py`: reemplazar `RUNS_ON` y su aserción por:

```python
def test_workflow_runs_only_on_xeon():
    text = WF.read_text()
    assert "runs-on: [self-hosted, xeon-ci]" in text
    assert "ubuntu-latest" not in text
    assert "github.event.pull_request.head.repo.full_name == github.repository" in text
```

  (las demás aserciones de `test_workflow_uses_xeon_switch_and_least_privilege` sobre permisos, SHAs y
  `persist-credentials` se conservan; renombrar ese test a `test_workflow_least_privilege` sin la línea de `RUNS_ON`).
- README «CI/CD»: «solo en las VMs del Xeon; no hay respaldo a GitHub».

Verificación: `uv run pytest -q tests/test_ci_workflow.py` → verde (rojo antes del cambio).

## Criterios de aceptación

- `uv run pytest -q` verde; `uv run ruff check .` limpio. Commit con `git commit --only -- <rutas>`, en español, sin
  atribución a IA. `verificar.sh rc-cicd3` tarea 1 (`--rojo` y verde) y `final` (suite, ruff,
  `red-team-fuzzer --base develop .`, `universal-pattern-detector --with-semgrep --base develop .`).

## Fuera de alcance

- Todo lo demás.

PLAN_LISTO
