# Anexo del coordinador
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-migraciones-portables-mariadb <N|final> [--rojo] '<comando>'`, siempre con el número de tarea (la de escáneres también con su N además de `final`).
- uv: `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/fix-migraciones-portables-mariadb`. Nunca `data-py/.venv` ni symlinks fuera del repo.
- Docker solo con contenedores desechables con nombre propio del carril; bájalos al terminar aunque algo falle.
- Una suite pesada a la vez: usa los tests acotados del plan; la suite completa solo al cierre.
- Antes de terminar, vuelve a correr TODAS las verificaciones sobre el último commit.
- Solo código y commits locales: nunca push, merge, PR, stash ni cambio de rama. Nada de CI remoto.
