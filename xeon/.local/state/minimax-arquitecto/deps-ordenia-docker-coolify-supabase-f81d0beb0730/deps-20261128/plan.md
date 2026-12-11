# Plan: next 16.4.3 -> 16.4.5 (GHSA de next, npm audit moderate)

## Diagnóstico

- Base: `origin/main` @ 8dd1810. Rama `chore/deps-20261128`, worktree `~/ai-worktrees/deps-ordenia-docker-coolify-supabase`.
- PRs abiertos de dependabot o cve-auto en `buguenocesar92/ordenia-docker-coolify-supabase`: ninguno (`gh pr list --state open` vacío). No hay PR que clasificar.
- Ramas remotas de deps/CVE: solo `origin/bugfix/cve-20261029` (ya fusionada en main, PR #1). No hay rama de deps en curso.
- Aviso: `npm audit` (1 moderate, `next`, directo). Reporte: `/home/cesar/Dev/reports/personal/barrido-deps-20261128/audit/ordenia-docker-coolify-supabase.npm.json`.
  - Versión actual en `package.json` y `package-lock.json` de la base: `next` `16.4.3` (`"next": "16.4.3"`).
  - GHSA afectadas (todas moderate, rangos hasta 16.4.4): GHSA-mfr8-8qww-v76h, GHSA-vc7v-qv4w-wrv8, GHSA-7qx7-33qx-rqx2, GHSA-f3mh-rxg3-f5g2, GHSA-pc58-hwjq-p385, GHSA-rhh4-g77r-r9qj, GHSA-vvgp-ww4w-46vf.
  - Versión mínima que lo cierra en la major 16: **16.4.5** (publicada 2026-11-03; `npm view next@16.4.5 version` = 16.4.5). `npm audit` sobre el lock con `next@16.4.5` da `found 0 vulnerabilities`.
  - `fixAvailable` del reporte apunta a 16.4.6 (la última parche); 16.4.5 basta y es la mínima. Sin salto de major.
- Prototipo en `~/.cache/deps-ordenia-docker-coolify-supabase-plan/` (fuera del repo), resultados:
  - `npm install --package-lock-only` con `"next": "16.4.5"` (pin exacto, igual que el manifiesto actual): `npm audit --audit-level=moderate` = 0 vulnerabilidades.
  - `npm ci` limpio: OK.
  - `npm run build` (next build): exit 0.
  - `npm test` (`node --test tests/*.test.mjs`): 2/2 pass (el test levanta `.next/standalone/server.js`, por eso requiere build previo).
  - `npx tsc --noEmit`: exit 0.
  - El prototipo no necesitó `.env` (no se leyó ni copió ningún `.env`).
- Cambio de lock esperado: solo `node_modules/next` y los paquetes `@next/env` y `@next/swc-*` a 16.4.5 (mismas dependencias de Next, sin cambio de React ni de Supabase).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una actualización de dependencias de versión parche; no hay código propio que reestructurar.

## Tarea 1: actualizar next a 16.4.5 y regenerar el lock

Archivos exactos:
- `package.json`: línea `"next": "16.4.3"` -> `"next": "16.4.5"` (pin exacto, sin `^`).
- `package-lock.json`: regenerado con npm, no a mano.

Comandos (en la raíz del worktree):
1. `sed -i 's/"next": "16.4.3"/"next": "16.4.5"/' package.json`
2. `npm install --package-lock-only --ignore-scripts`

Verificación (sin rojo: no cambia comportamiento, es actualización de dependencias):

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 1 'npm audit --package-lock-only --audit-level=moderate && grep -q "\"next\": \"16.4.5\"" package.json && node -e "const l=require(\"./package-lock.json\");if(l.packages[\"node_modules/next\"].version!==\"16.4.5\"){process.exit(1)}"'`

Salida esperada: `found 0 vulnerabilities`, exit 0.

Commit:
`git add -f` no es necesario (el lock y el manifiesto no están ignorados).
`git commit --only -m "Actualiza next 16.4.3 a 16.4.5 para cerrar 7 GHSA moderate del parche de caché y SVG" -- package.json package-lock.json`

Criterio de aceptación: el lock tiene `node_modules/next` en 16.4.5, `npm audit --audit-level=moderate` limpio, y solo cambian `package.json` (una línea) y `package-lock.json`.

## Verificación final

Suite completa, con el orden que el test necesita (build antes de test), más escáneres:

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 final 'npm ci && npm audit --audit-level=moderate && npm run build && npm test && npx tsc --noEmit'`

Escáneres sobre el diff (salida 1 = hallazgo alto, se corrige):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Salida esperada: todo exit 0. Si `npm ci` instala lo mismo que el lock, no debe cambiar el lock (verificar con `git status --short` = vacío tras la verificación).

## Fuera de alcance

- Otras dependencias (react, react-dom, drizzle-orm, @supabase/*, tailwind, typescript, tipos): sin cambios. No hay avisos de audit para ellas.
- Salto a next 16.5.x (canary/preview o minor): no pedido ni necesario para cerrar el aviso.
- Cambios en `.github/workflows` y en el checkout `/home/cesar/Dev/personal/ordenia-docker-coolify-supabase` (rama `plan/...` con cambios sin commitear de otra sesión): no se tocan.
- Push, PR, CI y merge: fuera de este carril (solo local).

PLAN_LISTO
