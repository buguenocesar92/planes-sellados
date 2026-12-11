# seguridad-graneros: seg-scheduler-candados (2026-11-27)

Rama `feature/claude-seg-scheduler-candados-20261127` (worktree `~/ai-worktrees/seg-scheduler-candados`), HEAD `e7f07e9a`, sin push.

- `7d07e5e2` test de arquitectura `tests/Feature/CandadosDelPlanificadorTest.php` (rojo primero).
- `fd7aa6ea` `withoutOverlapping(N)`: escalamiento 3, avisos de patrulla 4, salud/avisador/latido 2; `schedule:clear-cache` al arrancar el planificador (solo `docker/supervisord.conf`).
- `e7f07e9a` CHANGELOG y `docs/DESPLIEGUE.md`.

Verificación: Pest del área exit 0 (19 passed), Pint exit 0, DocumentacionAlDiaTest exit 0, red-team-fuzzer y universal-pattern-detector exit 0. Revisión: Claude Opus, ronda 1, APROBADO (final).

Pendiente fuera de alcance: las tareas diarias y la horaria conservan el candado de 24 h.
