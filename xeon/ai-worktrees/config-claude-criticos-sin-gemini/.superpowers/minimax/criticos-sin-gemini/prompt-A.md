Eres el constructor del plan sellado `.superpowers/minimax/criticos-sin-gemini/plan.md` (léelo completo; el plan manda). Trabajas en el worktree actual.

FASE A, solo tests: escribe csg1, csg2 y csg3 en `skills/minimax-con-arquitecto-claude/tests/criticos.bats`, agrega el `export ARQ_CRITICOS=…` a los siete tests existentes que nombra el plan, cambia el comentario de la línea 2 y aplica la excepción de t4 (las dos aserciones sobre SKILL.md a los textos nuevos). Corre `bats --filter "csg[12]" skills/minimax-con-arquitecto-claude/tests/criticos.bats` y confirma que csg1 y csg2 fallan. Después crea el archivo vacío `.superpowers/minimax/criticos-sin-gemini/FASE_A_LISTA` y DETENTE: no toques `criticos.sh`, `claude-arquitecto.sh` ni `SKILL.md`.

Reglas: sin commit, sin `verificar.sh`, sin red ni credenciales reales, sin leer `.env` ni secretos, sin docker, sin tocar nada fuera del worktree. Imprime `git status --short` y el resumen de bats.
