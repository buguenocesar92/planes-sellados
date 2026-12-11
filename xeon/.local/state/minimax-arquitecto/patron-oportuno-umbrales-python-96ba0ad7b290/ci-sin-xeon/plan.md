# Plan ci-sin-xeon: los PR de dependabot dejan de ir al Xeon

Worktree: `/home/cesar/ai-worktrees/patron-oportuno-ci-sin-xeon`, rama `fix/ci-sin-dependabot-xeon` desde
`origin/develop` (`dda0de9`). Orden de César (2-dic): el CI/CD del Xeon está apagado; todo corre en GitHub Actions.

## Diagnóstico

- `.github/workflows/ci.yml:12`: `runs-on` manda el job al runner `self-hosted, xeon-ci` si `vars.RUNNER_CI == 'xeon'`
  **o** si el actor es `dependabot[bot]`. La segunda cláusula ignora `RUNNER_CI=github` y deja los PR de dependabot en
  cola para siempre (el despachador del Xeon está deshabilitado).
- Nada más en el repo referencia esa cláusula (`git grep "dependabot\[bot\]"`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es quitar una condición de una expresión.

## Reglas para el constructor

- Solo este worktree y solo `.github/workflows/ci.yml`, línea 12. Nada más.
- Prohibido: docker, suites (`pytest`, `pip install`), inspeccionar procesos ajenos, `.env`, editar `verificacion.txt` a
  mano, push, `pkill -f`.
- Commit con `git commit --only -- .github/workflows/ci.yml`, mensaje en español, sin atribución a IA.

## Tarea 1: quitar la cláusula de dependabot

La línea 12 queda exactamente así (se quitan el `|| github.actor == 'dependabot[bot]'` y el paréntesis que lo agrupaba):

```yaml
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh ci-sin-xeon 1 --rojo '! grep -q "dependabot\[bot\]" .github/workflows/ci.yml'` sale ≠ 0.
- Verde: `bash $S/verificar.sh ci-sin-xeon 1 '! grep -q "dependabot\[bot\]" .github/workflows/ci.yml && grep -qF "runs-on: \${{ vars.RUNNER_CI == '"'"'xeon'"'"' && (github.event_name" .github/workflows/ci.yml && python3 -c "import yaml,sys; yaml.safe_load(open(\".github/workflows/ci.yml\"))" && test "$(git diff --name-only dda0de9 -- . | grep -v "^\.superpowers/")" = ".github/workflows/ci.yml"'` sale 0.

## Verificación final (la corre el arquitecto)

- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` con `verificar.sh ci-sin-xeon final`.
- Tras push y PR a `develop`: `bash $S/verificar.sh ci-sin-xeon final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/patron-oportuno'`, todo pass/skipping y `headRefOid` = HEAD.

## Fuera de alcance

- Quitar la rama `self-hosted` de la expresión (sigue sirviendo si `RUNNER_CI` vuelve a `xeon`).
- `main`: se corrige por release desde develop (gitflow).

PLAN_LISTO
