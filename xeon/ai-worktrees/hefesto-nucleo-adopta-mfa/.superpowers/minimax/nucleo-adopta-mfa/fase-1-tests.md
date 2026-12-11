# Fase 1 de nucleo-adopta-mfa: solo tests de aceptación

Anexo del plan sellado. El arquitecto lo copia a `fase.md` antes del primer lanzamiento.

## Alcance
- Escribe, copiados **literales** del plan, los tests de aceptación de las Tareas 1 a 6:
  - `tests/Feature/Mfa/AdopcionDelPaqueteTest.php` (Tarea 1)
  - `tests/Feature/Mfa/UsuarioConMetodosFuertesTest.php` (Tarea 2)
  - `tests/Feature/Mfa/MigracionDelMfaPropioTest.php` (Tarea 3)
  - `tests/Feature/Mfa/EndurecimientoIntegradoTest.php` y `tests/Feature/Mfa/SinMfaPropioTest.php` (Tarea 4)
  - `tests/Feature/Mfa/ArranqueConElPaqueteTest.php` y `tests/Generador/ReposLocalesVersionPorPaqueteTest.php` (Tarea 5)
  - `tests/Feature/Mfa/FactorFuerteObligatorioTest.php` (Tarea 6)
  - el helper `sesionConMfa()` en `tests/Pest.php` (Tarea 4).
- Nada de código de producción: no `composer require`, no tocar `app/`, `config/`, `routes/`, `bootstrap/`,
  `resources/`, `presets/`, `tools/`, `e2e/` ni `.env.example`, y no portar todavía los tests existentes que usan los
  nombres viejos (eso es fase 2).
- Comprobación en el host: `php -l` de cada archivo nuevo. No PHPStan (falla sin el paquete, es esperado).
- Un commit local por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español
  «test: aceptación de la Tarea N de nucleo-adopta-mfa». Sin atribución a IA.
- Al terminar, escribe en `reporte.md` la lista de archivos y commits. No corras Pest ni docker: los rojos los
  registra el arquitecto.
