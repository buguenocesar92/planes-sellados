# seguridad-graneros — seg-terreno-oraculos-2 (2026-11-27)

Rama `bugfix/claude-seg-terreno-oraculos-2-20261127` (desde `bugfix/claude-seg-terreno-autorizar-20261127`, `103280f9`),
HEAD `04b4b487`, worktree `~/ai-worktrees/seg-terreno-oraculos-2`. Sin push. Revisión: APROBADO (Opus, ronda 1, salida 0).

- Rutas de terreno con `{incidente}`, `{procedimiento}`, `{paso}` y `{audio}` resueltas a mano: inexistente, mal escrito,
  papelera y ajeno responden el mismo 403 (antes 404 vs 403; «12abc» se leía como 12).
- `dictado()` lee el id del cuerpo sin `(int)`.
- `ArmadorDeCronologia` filtraba la transcripción y el enlace de audio fuera de alcance a «Gestión de riesgo»: corregido
  vía `AlcanceDeIncidentes` (`TramosDeAudio::alcanceDelExpediente`). `CronologiaDeAudio` no filtraba: quedan tests.
- Pendiente de decisión de César: audio suelto (sin expediente) concedido a Gestión de riesgo con el permiso; y que la
  línea de tiempo liste folio/tipo/estado de procedimientos de la ronda fuera de su alcance.
