# Plan: integrar los PR aplicables de dependabot — laravel-muni-ui

Rama `bugfix/claude-deps-20261128` desde `origin/develop` (89602e9), en el worktree `/home/cesar/ai-worktrees/laravel-muni-ui-deps`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

## Diagnóstico

dependabot dejó PR abiertos con actualizaciones menores que el arquitecto clasificó como aplicables (sin saltos de versión
mayor). No se fusionan tal cual: sus locks parten de un develop viejo y chocan con el bump de seguridad ya aprobado
(`origin/develop`). Se rehace el mismo cambio sobre la base actual.

PR a integrar (número, rama de dependabot y qué sube):

```
#38  dependabot/npm_and_yarn/develop/menores-e834385350  (demo/catalogo/package-lock.json, demo/catalogo/package.json, package-lock.json, package.json)
    
```

Para ver cada cambio: `git -C /home/cesar/ai-worktrees/laravel-muni-ui-deps -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin <rama>`
y luego `git diff 89602e9c73e0108dd05663a3a4054f1773034802...FETCH_HEAD -- <archivo>`.

Línea base de la suite Unit sobre la base: sin medir

## Patrones de diseño (Refactoring Guru)

No. Son actualizaciones de dependencias declaradas en los manifiestos y sus locks; no hay código de aplicación que
diseñar.

## Tarea 1: npm en `.` (#38)

1. Aplicar a `./package.json` exactamente los cambios de versión que trae cada PR de npm en ese directorio (mirar su
   diff de `package.json`).
2. `cd . && npm install --package-lock-only --ignore-scripts --no-audit --no-fund` y luego
   `npm ci --ignore-scripts --no-audit --no-fund`.
3. Las versiones finales de los paquetes del PR deben ser iguales o mayores que las del PR, sin saltos de versión
   mayor. Solo pueden cambiar `./package.json` y `./package-lock.json`.

Commit local: `git -c core.fsmonitor= commit --only -- ./package.json ./package-lock.json`, mensaje
`chore(deps): …` en español con los PR integrados (`#N`) y las versiones; sin atribución a IA.

Verificación (cada una con `verificar.sh … 1`):
1. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/laravel-muni-ui-deps 89602e9c73e0108dd05663a3a4054f1773034802 ./package-lock.json`
2. `cd . && npm audit --omit=dev --audit-level=high`



## Tarea 2: npm en `demo/catalogo` (#38)

1. Aplicar a `demo/catalogo/package.json` exactamente los cambios de versión que trae cada PR de npm en ese directorio (mirar su
   diff de `package.json`).
2. `cd demo/catalogo && npm install --package-lock-only --ignore-scripts --no-audit --no-fund` y luego
   `npm ci --ignore-scripts --no-audit --no-fund`.
3. Las versiones finales de los paquetes del PR deben ser iguales o mayores que las del PR, sin saltos de versión
   mayor. Solo pueden cambiar `demo/catalogo/package.json` y `demo/catalogo/package-lock.json`.

Commit local: `git -c core.fsmonitor= commit --only -- demo/catalogo/package.json demo/catalogo/package-lock.json`, mensaje
`chore(deps): …` en español con los PR integrados (`#N`) y las versiones; sin atribución a IA.

Verificación (cada una con `verificar.sh … 2`):
1. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/laravel-muni-ui-deps 89602e9c73e0108dd05663a3a4054f1773034802 demo/catalogo/package-lock.json`
2. `cd demo/catalogo && npm audit --omit=dev --audit-level=high`



## Final

Registrar con `final`:
1. `cd . && npm audit --omit=dev --audit-level=high`
2. `cd demo/catalogo && npm audit --omit=dev --audit-level=high`

## Fuera de alcance

- Push, PR y CI. Cerrar o comentar los PR de dependabot.
- Saltos de versión mayor y PR que el arquitecto clasificó como «rompe»: ninguno en este repo.
- Código de la aplicación, tests y workflows, salvo lo que diga una tarea.
- Los fallos de la suite Unit que ya existían en la base (lista en `/home/cesar/ai-worktrees/dev26/base-fallos-*.txt`),
  la suite Feature y las suites que piden MariaDB: las corre el CI.

PLAN_LISTO
