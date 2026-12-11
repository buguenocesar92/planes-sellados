# Reporte seg-hc-prefork

- Desviación mínima en el test del plan: `base_path()` no existe en `tests/Unit` (la suite unitaria no arranca la app; el primer rojo falló con Error en `base_path`, sin medir nada). Se usa `dirname(__DIR__, 2)` como `QueuePreforkContenedoresTest`. Aserciones intactas.
- Esa primera corrida roja (exit=2) quedó registrada como evidencia de rojo inválido; luego se registra el rojo real.
- Las verificaciones esperaron largo rato el cerrojo `seg-suite.lock`, tomado por otra sesión (seg-filament-512).
- `DrenadoDelWorkerAlDesplegarTest` (test existente) fijaba literalmente los patrones viejos de pgrep; se actualizó para exigir el patrón nuevo único en ambos servicios. Sin esto la Tarea 1 lo rompía.
