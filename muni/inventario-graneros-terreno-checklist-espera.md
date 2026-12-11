# inventario-graneros — terreno-checklist-espera (30-nov-2026)

- **Qué:** `e2e/tests/terreno-checklist.spec.ts:16` usaba `isVisible()` (no espera) justo tras `page.goto()`; la pantalla aún
  mostraba el esqueleto, el clic en «Empezar el checklist» se saltaba y el spec fallaba de forma intermitente sin reintentos.
- **Arreglo:** `abrirChecklist` espera con `expect(empezar.or(primerGrupo)).toBeVisible()` antes de bifurcar; sin `.catch(() => false)`.
  Único archivo tocado. Barrido de `isVisible()/isHidden()` en `e2e/tests`: sin más casos.
- **Evidencia** (`--project=chromium --repeat-each=5 --retries=0`, stack local desechable en 127.0.0.1:8042, datos sintéticos):
  antes `13 failed, 13 passed`; después `26 passed (46,5 s)`. `tsc --noEmit` 0; escáneres sin hallazgos.
- **Roles:** plan del arquitecto de la sesión; construyó haiku headless (MiniMax sin saldo, salida 6); revisó Claude Opus
  (Codex sin cuota, Gemini/agy sin autenticación): `VEREDICTO: APROBADO`, ronda 1, salida 0.
- **Rama / PR:** `bugfix/dev-68-terreno-checklist-espera` @ `90caf1f` → PR #4 a `develop` (sin fusionar).
- **Pendiente:** no se corrió `make test` (el diff no toca PHP; queda al CI). En el worktree
  `~/ai-worktrees/inv-terreno-checklist-espera` quedan archivos ignorados del stack de prueba (archivo de entorno generado
  desde el ejemplo, `vendor/`, `public/build/`, `e2e/node_modules/`); los contenedores y la red `inv-b-checklist*` se borraron.
