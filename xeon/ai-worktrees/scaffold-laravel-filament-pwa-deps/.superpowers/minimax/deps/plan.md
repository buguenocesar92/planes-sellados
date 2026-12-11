# Plan: integrar los PR aplicables de dependabot — scaffold-laravel-filament-pwa

Rama `bugfix/claude-deps-20261128` desde `origin/develop` (d8c4e2d), en el worktree `/home/cesar/ai-worktrees/scaffold-laravel-filament-pwa-deps`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

## Diagnóstico

dependabot dejó PR abiertos con actualizaciones menores que el arquitecto clasificó como aplicables (sin saltos de versión
mayor). No se fusionan tal cual: sus locks parten de un develop viejo y chocan con el bump de seguridad ya aprobado
(`origin/develop`). Se rehace el mismo cambio sobre la base actual.

PR a integrar (número, rama de dependabot y qué sube):

```
#184  dependabot/npm_and_yarn/e2e/develop/menores-d03c11e428  (e2e/package-lock.json, e2e/package.json)
    
#169  dependabot/npm_and_yarn/develop/menores-35c56a0c12  (package-lock.json, package.json)
    
```

Para ver cada cambio: `git -C /home/cesar/ai-worktrees/scaffold-laravel-filament-pwa-deps -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin <rama>`
y luego `git diff d8c4e2de79263943c4b45bae0f29038ffe4b868b...FETCH_HEAD -- <archivo>`.

Línea base de la suite Unit sobre la base: sin medir

## Patrones de diseño (Refactoring Guru)

No. Son actualizaciones de dependencias declaradas en los manifiestos y sus locks; no hay código de aplicación que
diseñar.

## Tarea 1: npm en `.` (#169)

1. Aplicar a `./package.json` exactamente los cambios de versión que trae cada PR de npm en ese directorio (mirar su
   diff de `package.json`).
2. `cd . && npm install --package-lock-only --ignore-scripts --no-audit --no-fund` y luego
   `npm ci --ignore-scripts --no-audit --no-fund`.
3. Las versiones finales de los paquetes del PR deben ser iguales o mayores que las del PR, sin saltos de versión
   mayor. Solo pueden cambiar `./package.json` y `./package-lock.json`.

Commit local: `git -c core.fsmonitor= commit --only -- ./package.json ./package-lock.json`, mensaje
`chore(deps): …` en español con los PR integrados (`#N`) y las versiones; sin atribución a IA.

Verificación (cada una con `verificar.sh … 1`):
1. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/scaffold-laravel-filament-pwa-deps d8c4e2de79263943c4b45bae0f29038ffe4b868b ./package-lock.json`
2. `cd . && npm audit --omit=dev --audit-level=high`
3. `cd . && npm run build`


## Tarea 2: npm en `e2e` (#184)

1. Aplicar a `e2e/package.json` exactamente los cambios de versión que trae cada PR de npm en ese directorio (mirar su
   diff de `package.json`).
2. `cd e2e && npm install --package-lock-only --ignore-scripts --no-audit --no-fund` y luego
   `npm ci --ignore-scripts --no-audit --no-fund`.
3. Las versiones finales de los paquetes del PR deben ser iguales o mayores que las del PR, sin saltos de versión
   mayor. Solo pueden cambiar `e2e/package.json` y `e2e/package-lock.json`.

Commit local: `git -c core.fsmonitor= commit --only -- e2e/package.json e2e/package-lock.json`, mensaje
`chore(deps): …` en español con los PR integrados (`#N`) y las versiones; sin atribución a IA.

Verificación (cada una con `verificar.sh … 2`):
1. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/scaffold-laravel-filament-pwa-deps d8c4e2de79263943c4b45bae0f29038ffe4b868b e2e/package-lock.json`
2. `cd e2e && npm audit --omit=dev --audit-level=high`



## Final

Registrar con `final`:
1. `cd . && npm audit --omit=dev --audit-level=high`
2. `cd e2e && npm audit --omit=dev --audit-level=high`

## Fuera de alcance

- Push, PR y CI. Cerrar o comentar los PR de dependabot.
- Saltos de versión mayor y PR que el arquitecto clasificó como «rompe»: #170 (MariaDB 13) y #171 (Redis 8) de docker-compose; #168 (imagen de node en el Dockerfile) se evalúa aparte.
- Código de la aplicación, tests y workflows, salvo lo que diga una tarea.
- Los fallos de la suite Unit que ya existían en la base (lista en `/home/cesar/ai-worktrees/dev26/base-fallos-*.txt`),
  la suite Feature y las suites que piden MariaDB: las corre el CI.

PLAN_LISTO
