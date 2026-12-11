# Anexo del coordinador (reanudación tras reinicio del equipo)

- Las Tareas 1, 2 y 3 ya están commiteadas (fce315e, f5d1b2f, e1b504e). El `verificacion.txt` anterior se perdió
  con el reinicio: **vuelve a correr y registrar** las verificaciones de las Tareas 1-3 (sin `--rojo`, ya están
  implementadas) y corrige lo que falle. Luego sigue con las Tareas 4 y 5.
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-ir-contrato <N|final> [--rojo] '<comando>'`.
  Eso reemplaza el `tee` del prompt: la compuerta de entrega solo lee las marcas de `verificar.sh`.
- El worktree ahora vive en `/home/cesar/ai-worktrees/hefesto-import`. `vendor/` y `schemas/typespec/node_modules` instalados.
- No crees `data-py/.venv` ni enlaces simbólicos que apunten fuera del repo.
- Nunca push, merge, stash ni cambio de rama.
