# Plan — ci-sin-dependabot-xeon (hefesto-laravel-candados)

- Repo: buguenocesar92/hefesto-laravel-candados (Hefesto, cuenta personal). Worktree
  `~/ai-worktrees/hefesto-laravel-candados-ci-sin-dependabot-xeon`, rama `bugfix/ci-sin-dependabot-xeon`, desde `origin/develop 641ef01`.
- Encargo: dev-86 por orden de César (2-dic). El CI/CD del Xeon está apagado («nada de carga en este xeon nunca más,
  todo por github»). Las PR de dependabot todavía se mandan al runner del Xeon por la cláusula
  `|| github.actor == 'dependabot[bot]'` del `runs-on`. Sale esa cláusula; la condición de `RUNNER_CI` se queda.
- **Crítica del plan omitida (`ARQ_CRITICA_PLAN=0`):** es el cambio de una sola expresión en un workflow, ordenado por
  César, sin código de aplicación, auth, datos ni migraciones; la verificación es mecánica (grep + actionlint) y el CI
  del PR lo ejecuta en GitHub.

## Diagnóstico

- `.github/workflows/ci.yml:36` (job `pruebas`) tiene
  `runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (...) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`.
- El comentario de `:33-34` justifica la cláusula («Dependabot no recibe `vars`: sin su término sus PR quedarían en GitHub»).
- Ningún otro workflow del repo menciona dependabot (`grep -rn dependabot .github/` sobre `origin/develop 641ef01`).
- En las expresiones de GitHub Actions `&&` liga más fuerte que `||`; la forma actual es
  `(A || B) && C && fromJSON(...) || 'ubuntu-24.04'`. Quitando B queda `(A) && C && ...`; los paréntesis de A se
  eliminan junto con la cláusula para dejar `A && C && fromJSON(...) || 'ubuntu-24.04'`, que conserva el significado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es el reemplazo de una subexpresión en un workflow YAML; no hay
  código, variantes ni acoplamiento que lo justifiquen.

## Reglas para el constructor

- Entorno (2-dic): en el Xeon no hay carga. Prohibido en local: `docker`, `pest`, `phpstan`, `pint`, `composer`,
  `npm`, builds, y subir `CARGA_MAX_TRABAJOS`. Solo editar, `git`, `grep`, `actionlint` y los escáneres de la
  verificación final. Lee también `anexo-reglas-20261202.md` en esta carpeta.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- Commit con `git commit --only -- .github/workflows/ci.yml`, en español, sin `Co-Authored-By` ni atribución a una IA.
  Nada de push: el PR lo abre el arquitecto.
- Registrar cada verificación con `bash $S/verificar.sh ci-sin-dependabot-xeon <N|final> '<comando literal>'`.
  Prohibido editar `verificacion.txt` a mano.

## Tarea 1 — Quitar la cláusula de dependabot del runs-on

Archivo: `.github/workflows/ci.yml` y nada más.

Cambio exacto, en cada línea `runs-on` indicada (línea 36): reemplazar el prefijo

```
runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name
```

por

```
runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name
```

El resto de la línea queda igual, byte a byte. Además, en el comentario de las líneas 31-35 borrar la frase «Dependabot no recibe `vars`: sin su término sus PR quedarían en GitHub.» y reemplazarla por «Dependabot no recibe `vars`: sus PR corren siempre en GitHub.», reacomodando el ancho de las líneas del comentario.

Prueba de aceptación (equivale al test; el cambio no tiene código ejecutable local):
- `grep -c "dependabot\[bot\]" .github/workflows/*.yml` da `0` en cada archivo (sale con código 1 porque no hay
  coincidencias: por eso la verificación usa `! grep -q`).
- `grep -c "runs-on: \${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('\[\"self-hosted\",\"xeon-ci\"\]') || 'ubuntu-24.04' }}" .github/workflows/ci.yml`
  da el número de líneas runs-on cambiadas.
- `actionlint .github/workflows/ci.yml` sale 0.
- `git diff --stat` toca solo `.github/workflows/ci.yml`.

Verificación:
1. `bash $S/verificar.sh ci-sin-dependabot-xeon 1 '! grep -q "dependabot\[bot\]" .github/workflows/*.yml && actionlint .github/workflows/*.yml && git diff --check HEAD~1'`

## Verificación final

En local, con `bash $S/verificar.sh ci-sin-dependabot-xeon final '<cmd>'`, salida 0:
1. `red-team-fuzzer .`
2. `universal-pattern-detector --with-semgrep .`

Después el arquitecto empuja, abre el PR y registra `gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-laravel-candados`
(pass/skipping, `headRefOid` = HEAD).

## Fuera de alcance

- Quitar el conmutador `RUNNER_CI` entero (decisión aparte; hoy `RUNNER_CI=github` lo deja en GitHub).
- Cualquier otro archivo, otro job o paso del workflow, versiones de acciones, `composer.json`.
- El PR #14 de seguridad de acceso y los demás worktrees del repo.

PLAN_LISTO
