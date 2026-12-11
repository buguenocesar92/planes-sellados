# Fase 2 de e2e-mfa-nucleo: workflow nocturno y ajustes tras la corrida del arquitecto

Anexo del plan sellado. El arquitecto lo copia a `fase.md` después de su primera corrida local del E2E y anexa abajo
la salida recortada de los fallos, si los hubo.

## Alcance
- Tarea 4: `.github/workflows/e2e-noche.yml` tal como lo especifica el plan, hasta que `E2eMfaNocheTest` y
  `actionlint` pasen (los corre el arquitecto; tú puedes correr `actionlint` en el host).
- Ajustes del page object (`e2e/tests/mfa/pantalla.ts`) y de `soporte.ts` que exija la salida anexada abajo. **No**
  cambies las aserciones del spec `e2e/tests/mfa-nucleo.spec.ts` ni de `E2eMfaNocheTest.php`; si una parece
  imposible, `bloqueo.md` y te detienes.
- Comprobaciones en el host: `tsc --noEmit`, `playwright test --list`, `php -l`, PHPStan y Pint. Nunca navegador
  ni docker.
- Commits locales con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin atribución.

## Salida de la corrida del arquitecto
(el arquitecto la anexa aquí antes de copiar a `fase.md`)
