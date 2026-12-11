# seg-registrar-incidente-r8 — el e2e de «Registrar incidente» no compila en el CI

Worktree `/home/cesar/ai-worktrees/seg-registrar-incidente`, rama `feature/registrar-incidente-sala` (PR #400), base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico

- El CI de #400 (run 46501208218, los dos fragmentos de Playwright) falla al compilar con este error: `tests/consola-sala-registrar-incidente.spec.ts(25,29): error TS2353: … 'reducedMotion' does not exist in type 'Fixtures<…PlaywrightTestOptions…>'`.
- La causa: `test.use({ bypassCSP: true, reducedMotion: 'reduce' })` en `e2e/tests/consola-sala-registrar-incidente.spec.ts:25`. `reducedMotion` no es una opción de `test.use` en la versión instalada; es una opción del contexto del navegador.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es una corrección de una línea.

## Tarea 1 — Que el spec compile y siga sin animaciones

1. Leer `e2e/package.json` y `node_modules/@playwright/test` (versión real) y usar la forma que esa versión admite. Puede ser `test.use({ bypassCSP: true, contextOptions: { reducedMotion: 'reduce' } })`, o `page.emulateMedia({ reducedMotion: 'reduce' })` en un `beforeEach`. Elegir una y documentarla en el comentario de las líneas 18-24.
2. Sin cambiar ninguna otra cosa del spec.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r8 1 [--rojo] 'cd e2e && npx tsc --noEmit -p .'`. El rojo previo debe mostrar el TS2353. Si `e2e` no tiene `tsconfig`, usar el comando con que el workflow `.github/workflows/*` compila los e2e, buscándolo con `grep -rn "tsc" .github/workflows`.
- `verificar.sh seg-registrar-incidente-r8 1 '~/bin/carga-segura seg-reg-e2e -- npx --prefix e2e playwright test --list tests/consola-sala-registrar-incidente.spec.ts'`, que lista los casos sin ejecutarlos.

Commit: `fix(e2e): reducedMotion va en el contexto del navegador, no en test.use; el spec de registrar incidente compila`.

## Verificación final

- `verificar.sh seg-registrar-incidente-r8 final 'cd e2e && npx tsc --noEmit -p .'` (o el equivalente de la Tarea 1).
- `verificar.sh seg-registrar-incidente-r8 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. Nunca edites `verificacion.txt` a mano.

## Fuera de alcance

Otros specs, código de la app, push, PR y merge.

## Crítica del plan

Corrección de una línea que encontró el CI; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
