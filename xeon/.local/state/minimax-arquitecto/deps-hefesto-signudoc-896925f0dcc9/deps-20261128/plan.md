# Plan: dependencias y CVE 28-nov (hefesto-signudoc)

## Diagnóstico

- Base: `origin/develop` @ `4719e6e`. Rama: `chore/deps-20261128` (worktree `~/ai-worktrees/deps-hefesto-signudoc`). Node del repo: `.nvmrc` = 24 (usar `~/.nvm/versions/node/v24.22.0/bin` en el PATH).
- `npm audit` del lock de la base: **7 avisos moderados, 0 altos/críticos**. Todos en la cadena de lint (devDependencies):
  - `typescript-eslint` `<=8.72.2` y `@typescript-eslint/{eslint-plugin,parser,type-utils,typescript-estree,utils}` (`6.16.0 - 8.72.2`): versión instalada `8.72.2`.
  - `minimatch` `7.0.0 - 11.0.0`, anidado en `node_modules/@typescript-eslint/typescript-estree/node_modules/minimatch` = `10.2.6`.
  - Fix disponible: `typescript-eslint@8.74.0` (dist-tag latest de 8.x). Su `typescript-estree` depende de `minimatch ^11.0.1` (fuera del rango vulnerable). `minimatch` latest 11.0.9.
- `package.json` no cambia: `typescript-eslint` es dependencia transitiva vía `eslint-config-next@16.4.6` / `eslint-import-resolver-typescript`, con rango `^8.56.0` que admite 8.74.0. Solo cambia `package-lock.json`.
- Prototipo (`~/.cache/deps-hefesto-signudoc-plan`, Node 24.22.0): base en verde con `npm ci --ignore-scripts`: `lint` 0, `typecheck` 0, `npm test` 589/589, `format:check` 0, `next build` 0 (con `.env.example` copiado a `.env.local` solo dentro del prototipo). Tras `npm update typescript-eslint` (lock-only): `lint` 0, `typecheck` 0, `npm test` 589/589, `format:check` 0, `npm audit --audit-level=moderate` 0 vulnerabilidades, `next build` 0.
- Cambios de versión en el lock (prototipo): `typescript-eslint`, `@typescript-eslint/*` 8.72.2 → 8.74.0; `minimatch` anidado 10.2.6 → 11.0.9; `ignore` 7.0.14 → 7.0.17; `brace-expansion` 5.0.13 → 5.1.0; nuevos `@isaacs/nonrecursive-glob-match` 1.1.0, `balanced-match`/`semver` transitivos.
- PR abiertos (no tocar, son de otras sesiones):
  - **#2** `feature/puente-hefesto` (puente Hefesto): **modifica `package.json` y `package-lock.json`**. Conflicto probable en el lock al integrar. Este carril no toca `package.json`; si #2 se integra primero, regenerar el lock con `npm update typescript-eslint` sobre la base resultante.
  - **#1** ImgBot (imágenes): no aplica a deps.
- No hay PR dependabot abiertos en este repo. `dependency-audit.yml` corre `npm audit --omit=dev --audit-level=high` (ya pasa) y dependency review en PR.

## Patrones de diseño (Refactoring Guru)

- **No**: actualización de dependencias. Es un cambio de versión transitiva en el lock de herramientas de lint, sin cambio de código ni de comportamiento.

## Tarea 1: typescript-eslint 8.74.0 (lock-only)

Comando, dentro del worktree y con Node 24:

```
export PATH=~/.nvm/versions/node/v24.22.0/bin:$PATH && npm update typescript-eslint --ignore-scripts --no-audit --no-fund
```

Verificar que `package.json` queda idéntico a `HEAD` (`git diff --quiet HEAD -- package.json`) y que `package-lock.json` resuelve `typescript-eslint` y `@typescript-eslint/*` a `8.74.0`. No editar el lock a mano.

- Sin rojo: no cambia comportamiento de la app ni del código de lint; es versión de herramienta de desarrollo. La verificación es la suite completa en verde y auditoría limpia.
- Comando de verificación (con `.env.local` temporal copiado desde `.env.example`, que se borra al final; no se lee ni edita `.env`):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 1 'export PATH=$HOME/.nvm/versions/node/v24.22.0/bin:$PATH && npm ci --ignore-scripts --no-audit --no-fund && npm run lint && npm run typecheck && npm test && npm run format:check && npm audit --audit-level=moderate && npm ls typescript-eslint && cp -n .env.example .env.local && NEXT_TELEMETRY_DISABLED=1 npx next build; rc=$?; rm -f .env.local; exit $rc'
```

- Salida esperada: código 0. `npm test` 589 pass / 0 fail; `npm audit` "found 0 vulnerabilities"; `npm ls typescript-eslint` muestra `typescript-eslint@8.74.0`; `next build` termina con exit 0.
- Commit (solo el lock):

```
git commit --only -m "Sube typescript-eslint a 8.74.0 para cerrar 7 avisos moderados de minimatch en el lint: solo cambia el lock de herramientas de desarrollo" -- package-lock.json
```

## Verificación final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 final 'export PATH=$HOME/.nvm/versions/node/v24.22.0/bin:$PATH && npm audit --audit-level=moderate && npm audit --omit=dev --audit-level=high && npm test && red-team-fuzzer . ; universal-pattern-detector --with-semgrep .'
```

Nota: `red-team-fuzzer` y `universal-pattern-detector` son escáneres estáticos sobre el diff; salida 1 = hallazgo alto a corregir. No prueban ausencia de vulnerabilidades.

## Fuera de alcance

- `npm run test:db` (requiere Postgres por Docker): no cambia SQL ni la capa de datos; no se levanta Docker en este carril.
- `test:e2e` (Playwright): no toca UI ni rutas; no se corre.
- Cambios en `package.json` (rango de `typescript-eslint`): no se necesitan; no se sube el rango a mano.
- Integrar el PR #2 o resolver su conflicto de lock: es de otra sesión. Solo se reporta.
- Push, PR, CI, merge o cierre de PR: solo local.
- `.env` del repo y `.githooks/`: no se leen ni se tocan.

PLAN_LISTO
