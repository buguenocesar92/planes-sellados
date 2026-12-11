# Plan: integrar los PR aplicables de dependabot — dahua-reports

Rama `bugfix/claude-deps-20261128` desde `origin/develop` (0f2d6bf), en el worktree `/home/cesar/ai-worktrees/dahua-reports-deps`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

## Diagnóstico

dependabot dejó PR abiertos con actualizaciones menores que el arquitecto clasificó como aplicables (sin saltos de versión
mayor). No se fusionan tal cual: sus locks parten de un develop viejo y chocan con el bump de seguridad ya aprobado
(`origin/develop`). Se rehace el mismo cambio sobre la base actual.

PR a integrar (número, rama de dependabot y qué sube):

```
#25  dependabot/github_actions/develop/acciones-ab053d56de  (.github/workflows/ci.yml)
    
```

Para ver cada cambio: `git -C /home/cesar/ai-worktrees/dahua-reports-deps -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin <rama>`
y luego `git diff 0f2d6bf92b0649b9bba903436a6a561b83e15725...FETCH_HEAD -- <archivo>`.

Línea base de la suite Unit sobre la base: sin medir

## Patrones de diseño (Refactoring Guru)

No. Son actualizaciones de dependencias declaradas en los manifiestos y sus locks; no hay código de aplicación que
diseñar.

## Tarea 1: acciones de GitHub (#25)

1. Aplicar a los workflows exactamente los cambios de versión de cada PR de `github_actions` (mirar su diff). Si una
   acción va fijada por SHA, se conserva fijada por el SHA nuevo del PR, con el comentario de la versión.
2. Solo pueden cambiar los archivos de `.github/workflows/` que tocan esos PR.

Commit local: `git -c core.fsmonitor= commit --only -- <workflows tocados>`, mensaje `chore(ci): …` en español con los
PR integrados (`#N`); sin atribución a IA.

Verificación (cada una con `verificar.sh … 1`):
1. `actionlint -shellcheck= -ignore 'label ".+" is unknown' .github/workflows/*.yml`
2. `test -z "$(git -c core.fsmonitor= diff --name-only 0f2d6bf92b0649b9bba903436a6a561b83e15725..HEAD | grep -v '^\.github/workflows/' | grep -v -E '(^|/)(composer\.(json|lock)|package(-lock)?\.json)$')"`


## Final

Registrar con `final`:
1. `actionlint -shellcheck= -ignore 'label ".+" is unknown' .github/workflows/*.yml`

## Fuera de alcance

- Push, PR y CI. Cerrar o comentar los PR de dependabot.
- Saltos de versión mayor y PR que el arquitecto clasificó como «rompe»: ninguno en este repo.
- Código de la aplicación, tests y workflows, salvo lo que diga una tarea.
- Los fallos de la suite Unit que ya existían en la base (lista en `/home/cesar/ai-worktrees/dev26/base-fallos-*.txt`),
  la suite Feature y las suites que piden MariaDB: las corre el CI.

PLAN_LISTO
