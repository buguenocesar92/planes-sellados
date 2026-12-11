# seguridad-graneros: anonimizar-enlaces (2026-11-27)

- Rama `bugfix/claude-anonimizar-enlaces-ubicacion-20261127` (desde `ee1446c5`), worktree
  `~/ai-worktrees/seg-anonimizar-enlaces`, HEAD `eb0ac103`. Sin push.
- Bug (Ley 21.719): `Persona::anonimizar()` dejaba los `enlaces_ubicacion` de los incidentes de la persona
  (`ip_hash` del teléfono y vínculo al incidente). Uno vigente podía escribir de nuevo la posición GPS exacta.
- Arreglo: borrado (no desvinculación: `incidente_id` es NOT NULL y el comando ya los borra) de todos los enlaces de
  sus incidentes, papelera incluida, dentro de la transacción y antes de vaciar `persona_id`.
- Commits: 8e2ff8bf (test rojo), 236b26cf (fix), eb0ac103 (CHANGELOG).
- Verificación: rojo 1 fallo esperado; verde PersonaTitularDeDatos + AnonimizarDenunciantes + EnlaceUbicacion,
  PHPStan, pint, DocumentacionAlDia, red-team-fuzzer y universal-pattern-detector en 0.
- Revisión: Claude Opus, ronda 2, VEREDICTO: APROBADO (ronda 1 fue rechazo mecánico por falta de verde de Tarea 1).
