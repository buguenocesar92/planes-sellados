# Fase 2 de nucleo-adopta-mfa: implementación

Anexo del plan sellado. El arquitecto lo copia a `fase.md` después de registrar los rojos de la fase 1.

## Alcance
- Implementa las Tareas 1 a 6 en orden, tal como las describe el plan (incluido portar los tests existentes que
  nombra cada tarea y borrar el MFA propio en la Tarea 4).
- **No edites** los tests de aceptación commiteados en la fase 1 (lista en `fase-1-tests.md`) ni `tests/Pest.php`
  salvo `cuentaQueCumpleMfa()` (Tarea 6). Si un test de aceptación parece imposible, escríbelo en
  `bloqueo.md` y detente en esa tarea.
- Comprobaciones en el host: `php -l`, `composer`, `vendor/bin/phpstan analyse --memory-limit=2G` (vía
  `~/bin/carga-segura`) y `vendor/bin/pint`. No Pest, no docker: los verdes los registra el arquitecto.
- Un commit local por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin atribución.
- Al terminar, `reporte.md` con lo hecho por tarea y cualquier desvío.
