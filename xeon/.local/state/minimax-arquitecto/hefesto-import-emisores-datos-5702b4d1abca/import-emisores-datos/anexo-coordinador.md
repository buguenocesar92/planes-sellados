# Anexo del coordinador

- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-emisores-datos <N|final> [--rojo] '<comando>'`
  (reemplaza el `tee` del prompt; la compuerta solo lee esas marcas). El número de tarea va en cada registro: la
  tarea de escáneres también se registra con su número N además de `final`.
- Para uv: exporta `UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/import-emisores-datos` antes de cualquier `uv sync`/`uv run`.
  Nunca dejes `data-py/.venv` ni enlaces simbólicos que salgan del repo (el revisor se niega a revisar).
- Antes de terminar, corre de nuevo TODAS las verificaciones de todas las tareas sobre el último commit (la
  revisión rechaza evidencia anterior a los commits finales).
- Worktree: /home/cesar/ai-worktrees/hefesto-import-emisores-datos. Solo código y commits locales: nunca push, merge, PR, stash ni cambio de rama.
