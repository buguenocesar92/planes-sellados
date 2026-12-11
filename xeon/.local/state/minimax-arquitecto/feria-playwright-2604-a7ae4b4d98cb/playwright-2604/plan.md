# Plan: el E2E de feria vuelve a instalar Chromium en el runner de GitHub (Ubuntu 26.04)

## Objetivo
develop de feria-graneros (CI 47581092106, 5-dic) tiene rojo el job «Playwright E2E»:
`Error: ERROR: Playwright does not support chromium on ubuntu26.04-x64`. `ubuntu-latest` ya es Ubuntu 26.04 y el
`e2e/package-lock.json` fija @playwright/test 1.60.0, que no conoce esa plataforma. Desde la 1.61.0 sí la conoce
(verificado en el paquete publicado de playwright-core: 1.61.0, 1.63.0, 1.64.1, 1.65.1 y 1.65.2). Los demás repos
muni usan 1.61 o más y el scaffold usa 1.65.1. Se sube Playwright en `e2e/` a 1.65.1, sin tocar nada más.

## Diagnóstico
- `e2e/package.json:20` declara `"@playwright/test": "^1.50.0"`; el lock resuelve 1.60.0.
- `.github/workflows/ci.yml:401` ejecuta `npx playwright install --with-deps chromium` en `e2e/`.
- `@axe-core/playwright` (`e2e/package.json:19`) no cambia.

## Patrones de diseño (Refactoring Guru)
No aplica: es un bump de dependencia de desarrollo.

## Entorno
- Node 22.23.4: todo comando node, npm o npx va con `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH`.
- Sin Docker. Sin push ni PR. No tocar `.env`, `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- Commit: `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- e2e/package.json e2e/package-lock.json`.
  Mensaje en español, sin atribución a IA. Nunca `--no-verify`.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh playwright-2604 <1|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar.

## Tarea 1: Playwright 1.65.1 en e2e/

### Test de aceptación
Comando que verifica la plataforma con el paquete instalado. Falla con 1.60.0 y pasa con 1.65.1:
`grep -rqs ubuntu26.04 e2e/node_modules/playwright-core/lib`

### Pasos
1. `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npm ci --prefix e2e`.
2. Rojo: `verificar.sh playwright-2604 1 --rojo 'grep -rqs ubuntu26.04 e2e/node_modules/playwright-core/lib'`.
3. En `e2e/package.json`, cambiar `"@playwright/test": "^1.50.0"` por `"@playwright/test": "^1.65.1"`, y luego
   `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npm install --prefix e2e`.
   El `git diff --stat` tiene que mostrar SOLO `e2e/package.json` y `e2e/package-lock.json`.
4. Verde: el mismo comando del paso 2, sin `--rojo`.
5. Versión resuelta: `verificar.sh playwright-2604 1 'grep -m1 -F "\"version\": \"1.65" e2e/node_modules/@playwright/test/package.json'`.
6. Sin avisos de seguridad altos en producción:
   `verificar.sh playwright-2604 1 'npm audit --prefix e2e --omit=dev --audit-level=high'` (con el PATH de Node de arriba).
7. Commit: `test(e2e): Playwright 1.65.1, que reconoce Ubuntu 26.04 del runner de GitHub`.

## Verificación final
- `verificar.sh playwright-2604 final 'red-team-fuzzer --base origin/develop .'`
- `verificar.sh playwright-2604 final 'universal-pattern-detector --with-semgrep --base origin/develop .'`
- `.superpowers/minimax/playwright-2604/reporte.md` con el diff (`--stat`), la versión resuelta y las salidas.

## Criterio del arquitecto después de publicar
En el PR, «Playwright E2E» tiene que pasar la instalación de navegadores y quedar en verde.

## Fuera de alcance
Los workflows, los tests E2E, `@axe-core/playwright` y el resto de las dependencias.

## Crítica del plan
Se sella con `ARQ_CRITICA_PLAN=0`: es un bump de una dependencia de desarrollo con test de plataforma. Codex no
tiene cuota hasta el 10-dic y gemini está vetado en el arnés.

PLAN_LISTO
