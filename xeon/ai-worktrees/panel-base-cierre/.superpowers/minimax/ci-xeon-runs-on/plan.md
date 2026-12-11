# Plan: el CI corre en el Xeon (runs-on)

Repo: hefesto-laravel-panel-base. Rama `feature/filament-5-12-2-seguridad` (PR a `main`; el repo no tiene
`develop`). Decisión del coordinador (dev-8d): este cambio va en el mismo PR, como tarea propia y con revisión.

## Diagnóstico

- `.github/workflows/ci.yml:14` dice `runs-on: ubuntu-latest` (único job, `tests`). En la cuenta, los runners
  hospedados de GitHub no arrancan: «The job was not started because recent account payments have failed or your
  spending limit needs to be increased» (visto en hefesto-laravel-acceso PR #11).
- dev-8d puso la variable de repo `RUNNER_CI=xeon` (2026-11-30 15:23 UTC). El repo está en la lista del despachador
  personal (`~/.config/ci-xeon/personal.env`). La expresión de `runs-on` del Xeon es la misma que usa
  hefesto-laravel-acceso (PR #10 de ese repo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es cambiar el valor de una clave de configuración del CI.

## Tarea 1: `runs-on` del Xeon en el job `tests`

Archivo: `.github/workflows/ci.yml` y nada más. Solo cambia la línea 14. Queda exactamente así, con la misma
sangría (4 espacios) y precedida por este comentario de dos líneas:

```yaml
    # Corre en el Xeon con RUNNER_CI=xeon (o dependabot); los forks nunca
    # corren en hardware propio.
    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
```

No hacer ningún otro cambio en el workflow.

Verificación (con `verificar.sh`, desde la raíz del worktree, **antes** del commit el último):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh ci-xeon-runs-on 1 'test "$(grep -c "fromJSON(.\[\"self-hosted\",\"xeon-ci\"\].)" .github/workflows/ci.yml)" = 1 && ! grep -q "runs-on: ubuntu-latest" .github/workflows/ci.yml'
bash $S/verificar.sh ci-xeon-runs-on 1 'python3 -c "import yaml,sys; d=yaml.safe_load(open(\".github/workflows/ci.yml\")); assert all(\"xeon-ci\" in j[\"runs-on\"] for j in d[\"jobs\"].values()), d"'
bash $S/verificar.sh ci-xeon-runs-on 1 'git diff -U0 HEAD -- .github/workflows/ci.yml | grep -E "^[-+][^-+]" | grep -vE "^[-+] +(runs-on:|# )" | wc -l | grep -qx 0'
```

Salida esperada: los tres con código 0.

Commit: `git -c core.fsmonitor=false commit --only -m "ci: el job corre en el runner del Xeon" -m "Los runners hospedados de GitHub no arrancan por el límite de gasto; misma expresión de runs-on que hefesto-laravel-acceso." -- .github/workflows/ci.yml`.
Español, sin `Co-Authored-By` ni atribución a ninguna IA.

## Tarea final: escáneres

```bash
bash $S/verificar.sh ci-xeon-runs-on final 'red-team-fuzzer .'
bash $S/verificar.sh ci-xeon-runs-on final 'universal-pattern-detector --with-semgrep .'
```

## Reglas de trabajo

- No cambies `CARGA_MAX_*` ni ninguna variable de carga-segura. No leas `.env`. Sin `git stash`, `--no-verify` ni
  `HUMAN_OVERRIDE`. Sin push, PR, merge ni tags. No crees `develop`. No toques variables del repo ni la config del
  despachador (`~/.config/ci-xeon`).

## Fuera de alcance

- Cualquier otro cambio del workflow (`persist-credentials`, versiones de PHP, pasos).
- Configuración del despachador o de variables del repo.

PLAN_LISTO
