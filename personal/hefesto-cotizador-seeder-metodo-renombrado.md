# hefesto-cotizador: seeder-metodo-renombrado (23-nov-2026)

- PR #13 `bugfix/seeder-metodo-renombrado` → develop, commit 233fd4c. No está fusionado.
- Bug: 9461e06 renombró `esEntornoDeDemostracion()` a `isDemoEnvironment()`, pero `DatabaseSeeder.php:23` seguía llamando al nombre viejo. Por eso `db:seed` fallaba, tanto en el CI de Playwright como en cada arranque del contenedor.
- Fix: se cambió una línea y se agregó `tests/Feature/DatabaseSeederCompletoTest.php`, con 4 casos: `db:seed` en testing, sembrar dos veces, y production/staging sin el catálogo de ejemplo.
- Verificación local:
  - El test nuevo falla sin el fix (4 fallidos) y pasa con él (4 aprobados).
  - Suite completa: 912 aprobados, 24 omitidos, 1 risky preexistente y 0 fallidos.
  - PHPStan nivel 8: OK. Los escáneres salieron 0.
  - `db:seed --force` real salió 0.
- Revisión: VEREDICTO APROBADO, revisado por Claude Opus porque Gemini no tenía cuota. El veredicto está en `.superpowers/minimax/seeder-metodo-renombrado/revision-1.md` del worktree.
- No quedan otros colgantes de 9461e06.
- Seguimiento: agregar `database/` a `phpstan.neon`. Antes hay que corregir los 5 errores que ya existen ahí.
- CI del PR: los checks seguían en cola en el Xeon al cerrar este informe, porque había 25 jobs del cotizador esperando slot.
