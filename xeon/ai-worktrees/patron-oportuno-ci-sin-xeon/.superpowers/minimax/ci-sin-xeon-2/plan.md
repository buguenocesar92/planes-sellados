# Plan ci-sin-xeon-2: los PR de dependabot dejan de ir al Xeon (evidencia desde cero)

Worktree: `/home/cesar/ai-worktrees/patron-oportuno-ci-sin-xeon`, rama `fix/ci-sin-dependabot-xeon`, PR #15 hacia
`develop`. Reemplaza al slug `ci-sin-xeon`: su constructor dejó dos `gh pr checks` interrumpidos en `verificacion.txt`
(que no se edita), pusheó y lanzó él mismo las revisiones, contra el plan. El cambio ya está commiteado (`0ad8e77`) y no
se toca; este slug rehace la evidencia y la revisión desde la sesión arquitecto.

## Diagnóstico

- `.github/workflows/ci.yml:12` (en `dda0de9`): `runs-on` mandaba el job al runner `self-hosted, xeon-ci` si
  `vars.RUNNER_CI == 'xeon'` **o** si el actor era `dependabot[bot]`. La segunda cláusula ignora `RUNNER_CI=github` y
  deja los PR de dependabot en cola para siempre (el CI del Xeon está apagado por orden de César, 2-dic).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es quitar una condición de una expresión.

## Reglas

- Sin constructor: el código ya está. Solo verificaciones con `verificar.sh` desde la sesión arquitecto.
- Nada de docker ni suites locales; la evidencia de CI es remota.

## Tarea 1: la cláusula de dependabot no está y la línea queda exacta

La línea 12 tiene que ser exactamente:

```yaml
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
```

**Verificación:**
- Verde: `bash $S/verificar.sh ci-sin-xeon-2 1 '! grep -q "dependabot\[bot\]" .github/workflows/ci.yml && python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))" && test "$(git diff --name-only dda0de9 -- . | grep -v "^\.superpowers/")" = ".github/workflows/ci.yml"'` sale 0.

## Verificación final

- `bash $S/verificar.sh ci-sin-xeon-2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh ci-sin-xeon-2 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh ci-sin-xeon-2 final 'bash /home/cesar/Dev/reports/personal/pr-verde.sh 15 buguenocesar92/patron-oportuno'`
  (headRefOid = HEAD y todos los checks en pass/skipping).

## Fuera de alcance

- Quitar la rama `self-hosted` de la expresión.
- `main`: se corrige por release desde develop (gitflow).

PLAN_LISTO
