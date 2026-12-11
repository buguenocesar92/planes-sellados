# Plan: el CI corre en el Xeon (runs-on)

Repo: hefesto-laravel-acceso. Rama `feature/filament-5-12-2-seguridad` (PR #11 a `develop`). Decisión del
coordinador (dev-8d): este cambio va en el mismo PR, como tarea propia y con revisión.

## Diagnóstico

- `.github/workflows/ci.yml:15` y `:61` dicen `runs-on: ubuntu-latest`. En el PR #11 los dos jobs fallaron en 2 s
  sin arrancar: «The job was not started because recent account payments have failed or your spending limit needs
  to be increased». Los runners hospedados de GitHub no están disponibles para la cuenta.
- La variable del repo `RUNNER_CI` ya vale `xeon` y el repo está en la lista del despachador personal
  (`~/.config/ci-xeon/personal.env`). La expresión de `runs-on` del Xeon ya existe en el PR #10
  (`feature/adopcion-ui-1`), que sigue abierto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es cambiar el valor de dos claves de configuración del CI.

## Tarea 1: `runs-on` del Xeon en los dos jobs

Archivo: `.github/workflows/ci.yml` y nada más. Solo cambian las dos líneas `runs-on` (15 y 61). Cada una queda
exactamente así, con la misma sangría (4 espacios) y precedida por el mismo comentario de dos líneas que usa el
PR #10:

```yaml
    # Corre en el Xeon con RUNNER_CI=xeon (o dependabot); los forks nunca
    # corren en hardware propio.
    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
```

No agregar `persist-credentials` ni ningún otro cambio de #10: solo `runs-on`.

Verificación (con `verificar.sh`, desde la raíz del worktree):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh ci-xeon-runs-on 1 'test "$(grep -c "fromJSON(.\[\"self-hosted\",\"xeon-ci\"\].)" .github/workflows/ci.yml)" = 2 && ! grep -q "runs-on: ubuntu-latest" .github/workflows/ci.yml'
bash $S/verificar.sh ci-xeon-runs-on 1 'python3 -c "import yaml,sys; d=yaml.safe_load(open(\".github/workflows/ci.yml\")); assert all(\"xeon-ci\" in j[\"runs-on\"] for j in d[\"jobs\"].values()), d"'
bash $S/verificar.sh ci-xeon-runs-on 1 'git diff -U0 HEAD -- .github/workflows/ci.yml | grep -E "^[-+][^-+]" | grep -vE "^[-+] +(runs-on:|# )" | wc -l | grep -qx 0'
```

Salida esperada: los tres con código 0 (dos `runs-on` del Xeon, YAML válido, el diff solo toca `runs-on` y
comentarios). El último comando se corre **antes** del commit (sobre el árbol de trabajo).

Commit: `git -c core.fsmonitor=false commit --only -m "ci: los jobs corren en el runner del Xeon" -m "Los runners hospedados de GitHub no arrancan por el límite de gasto; misma expresión de runs-on que el PR #10." -- .github/workflows/ci.yml`.
Español, sin `Co-Authored-By` ni atribución a ninguna IA.

## Tarea final: escáneres

```bash
bash $S/verificar.sh ci-xeon-runs-on final 'red-team-fuzzer .'
bash $S/verificar.sh ci-xeon-runs-on final 'universal-pattern-detector --with-semgrep .'
```

## Reglas de trabajo

- No cambies `CARGA_MAX_*` ni ninguna variable de carga-segura. No leas `.env`. Sin `git stash`, `--no-verify` ni
  `HUMAN_OVERRIDE`. Sin push, PR, merge ni tags. No toques la config del despachador (`~/.config/ci-xeon`).

## Fuera de alcance

- El resto del PR #10 (`persist-credentials`, laravel-ui 1.0).
- Configuración del despachador o de variables del repo.

PLAN_LISTO
