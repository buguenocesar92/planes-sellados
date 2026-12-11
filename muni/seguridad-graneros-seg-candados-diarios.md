# seguridad-graneros — seg-candados-diarios (2026-11-27)

Rama local `feature/claude-seg-candados-diarios-20261127` (desde `origin/release/claude-r6-20261127`), HEAD `47b611b4`, sin push.

- 19 tareas diarias/horarias de `routes/console.php` pasan de `withoutOverlapping()` (1.440 min) a un vencimiento propio:
  respaldo 360; vigilante, reporte jefatura y cierre de turnos (horaria) 30; limpieza de respaldos y purgas/podas 60.
- `tests/Feature/CandadosDelPlanificadorTest.php`: regla «vencimiento < intervalo» para toda tarea de intervalo > 5 min
  y lista cerrada de los 19 números. Las frecuentes quedan con sus tests previos (una de cada minuto no puede bajar de 1 min).
- CHANGELOG «Sin publicar» → Corregido, viñeta ampliada. Al desplegar: nada.
- Revisión: Antigravity (gemini-4-argon-high) APROBADO provisional (zona `routes/`), confirmado por Claude Opus: APROBADO.
- Pendiente menor: el docblock del test dice «Ninguna tarea programada, frecuente o no» y el test excluye las frecuentes.
