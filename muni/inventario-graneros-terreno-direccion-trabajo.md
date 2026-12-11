# inventario-graneros: terreno-direccion-trabajo (6-dic-2026)

- PR #39 → develop, fusionado (2ed5a9f). Cabeza 60c3f97, CI GitHub 8/8; DireccionDeTrabajoTest PASS en el log (run 47697059251).
- Qué: la cuenta general elige dirección de trabajo (sesión atada a la cuenta) y lecturas/escrituras de terreno quedan acotadas; alta sin oráculo de recintos (403 antes de validar para cuentas sin rol); auditorías ajenas 404.
- Plan: 16 rondas de crítica de Opus. Construcción: sonnet, TDD con rojo registrado vía test-aislado.sh. Revisión: Opus, CAMBIOS (2 menores) → APROBADO.
- Pendiente: UI terreno-asistentes con dos precondiciones (bloquear cambio de dirección con cola pendiente; resincronizar la dirección al bootstrap). Release a main: no autorizado aún.
