Revisión completada contra el plan sellado (`plan.md`):

- **Tarea 1 (`HorizonPreforkProcesaJobsTest.php` y `RegistrarProcesoDelWorker.php`)**:
  - Se agregó `volcarSalidaDeHorizonQueuePrefork(Process $horizon, string $momento): void` en [HorizonPreforkProcesaJobsTest.php](file:///home/cesar/ai-worktrees/seguridad-graneros-queue-prefork/tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php#L61-L67), volcando STDOUT y STDERR de Horizon a `STDERR` con el formato requerido y filtrando ambos textos con `RegistrarProcesoDelWorker::sinSecretos()`.
  - `RegistrarProcesoDelWorker::sinSecretos()` en [RegistrarProcesoDelWorker.php](file:///home/cesar/ai-worktrees/seguridad-graneros-queue-prefork/tests/Fixtures/QueuePrefork/RegistrarProcesoDelWorker.php#L109-L112) pasó a `public static` y se reutiliza en ambos lugares.
  - Se invoca únicamente cuando la condición ya falló: `$template === null`, `str_contains($salida, 'runs as before') || str_contains($salida, 'stock mode')` y `count($resultados) < 2`.
- **Seguridad y alcance**: Sin cambios fuera de alcance (solo los 2 archivos previstos), sin exposición de secretos y con verificación en verde (`535 passed`, `0 failed`).

VEREDICTO: APROBADO
