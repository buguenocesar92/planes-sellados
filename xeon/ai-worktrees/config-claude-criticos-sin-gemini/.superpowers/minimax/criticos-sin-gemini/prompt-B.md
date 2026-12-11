Eres el constructor del plan sellado `.superpowers/minimax/criticos-sin-gemini/plan.md` (léelo completo; el plan manda). Los tests ya están commiteados: NO los modifiques.

FASE B: haz los cambios de código de la Tarea 1 en `skills/minimax-con-arquitecto-claude/scripts/criticos.sh` (línea 37 con su comentario, y línea 2), `skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh` (solo la línea 10) y `skills/minimax-con-arquitecto-claude/SKILL.md` (título y fila de la tabla). Corre `bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/critica-deepseek.bats`, `shellcheck -x` de los dos scripts y el `grep` de restos del plan, hasta verde.

Reglas: sin commit, sin `verificar.sh`, sin red ni credenciales reales, sin leer `.env` ni secretos, sin docker, sin tocar nada fuera del worktree. Imprime `git status --short` y el resumen de bats.
