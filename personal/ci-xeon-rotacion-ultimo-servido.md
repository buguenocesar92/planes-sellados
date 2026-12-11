# ci-xeon (personal) — rotacion-ultimo-servido (dev-45), 2026-11-30

- Bug: `despachador.sh` avanzaba `ROTACION_OFFSET` por `slots_servidos`; con 1 slot y repos sin demanda delante, el mismo repo se servía k+1 vueltas seguidas (slot 5 → calify-fit-api 4 veces, 14:03–14:29).
- Fix: `ROTACION_OFFSET = (ROTACION_OFFSET + ult + 1) % n`, con `ult` = índice en ORDEN del último repo lanzado.
- Test A4 (`tests/test-reparto-slots.bats`): rojo antes («q4 q6» falla), verde después; 12 bats que usan despachador.sh: 133/133; escáneres 0.
- Revisión: APROBADO en ronda 2 (Claude opus; Copilot y Codex sin cuota; ronda 1 = rechazo mecánico por falta del verde de la Tarea 1).
- PR #40 mergeado (a2f6dec). ff de ~/Dev/scripts/ci-xeon-personal a a2f6dec.
- Pendiente anotado en docs/PENDIENTE.md: mismo defecto en la instancia muni (PR aparte tras feature/ci-prioridad-deploy-20261129).
