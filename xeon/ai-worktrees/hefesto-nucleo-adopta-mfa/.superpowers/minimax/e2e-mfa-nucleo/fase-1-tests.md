# Fase 1 de e2e-mfa-nucleo: soporte, page object, spec y test del workflow

Anexo del plan sellado. El arquitecto lo copia a `fase.md` antes del primer lanzamiento.

## Alcance
- Tarea 1 completa: proyecto `mfa` en `e2e/playwright.config.ts`, `e2e/tests/mfa/soporte.ts` y
  `e2e/tests/mfa/pantalla.ts`, literales del plan. `totp()` se importa de `e2e/tests/support/totp.ts`, que ya dejó
  `nucleo-adopta-mfa` (Tarea 6); no se duplica.
- Tarea 2 completa: `e2e/tests/mfa-nucleo.spec.ts` (8 casos).
- Tarea 3, parte del constructor: solo `.env.e2emfa` en `.gitignore`.
- Tarea 4, solo el test: `tests/Feature/Mfa/E2eMfaNocheTest.php` (queda en rojo sin el workflow; es esperado).
- No crear `.github/workflows/e2e-noche.yml` todavía. No tocar `app/`, `config/` ni `routes/`.
- Comprobaciones en el host: `npm run typecheck` (o `npx tsc --noEmit`) y `npx playwright test --list --project=mfa`
  en `e2e/`, y `php -l` del test. Nunca levantar un navegador ni docker: la corrida la hace el arquitecto.
- Un commit local por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin atribución.
- Al terminar, `reporte.md` con archivos y commits.
