# seguridad-graneros: anonimizar-papelera (2026-11-27)

Rama local `bugfix/claude-anonimizar-incluye-papelera-20261127` (worktree ~/ai-worktrees/seg-anonimizar-papelera),
desde origin/develop bec55033. HEAD 046fbc9c. Sin push.

- f4c54279 tests de reproducción (2 rojos en Persona; 2 de regresión verdes en el comando).
- bf7446c5 plan sellado. c37474b9 fix en `Persona::anonimizar()` (withTrashed en candado y update). 046fbc9c CHANGELOG.
- Revisión Opus ronda 1: APROBADO (salida 0). Constructor: sonnet headless.
- `AnonimizarDenunciantes`: ya usaba withTrashed en las cuatro consultas; sin cambios, queda candado de regresión.
- Decisión tomada: un incidente ABIERTO en la papelera también impide anonimizar (se puede restaurar).
- `direccion` intacta (decisión abierta César + Jurídica).
- Hallazgo pendiente: `Persona::anonimizar()` no borra los códigos de consulta (el comando sí).
