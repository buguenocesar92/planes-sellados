# CERRADO: asterisk-endurecido-r2 (ref/asterisk-endurecido-r2-evidencia-incompleta)

- Fecha: 2026-12-10
- Motivo: SUPERADO. La ref guarda la evidencia incompleta de r2 (tres revisiones CAMBIOS). Su contenido se rehizo en la rama `ci/asterisk-endurecido-r2` (worktree `~/ai-worktrees/asterisk-endurecido-r3`), que lo contiene y lo amplía.
- Comprobación (10-dic): `git cherry ci/asterisk-endurecido-r2 <ref>` da 1 equivalente y 3 reescritos; los tres tienen su commit gemelo en la rama r3 (`8ce2cc14` IP de tailnet de ejemplo, `ac3dd228` workflow solo-CI, `3469ee52` hostname de ejemplo), y `git diff <ref> ci/asterisk-endurecido-r2` fuera de `.superpowers` solo agrega endurecimiento posterior (`ci-imagen.bats`, `ci-imagen-mutaciones.bats`, `publicacion.bats` con más casos).
- Lo cubre: rama `ci/asterisk-endurecido-r2`, slug `asterisk-endurecido-r4` (APROBADO por Codex el 3-dic y confirmado por Claude Opus el 10-dic), empujada a origin el 10-dic. La rama es solo de CI: no se fusiona a develop.
- La ref no se borra (regla: nunca borrar ramas).
