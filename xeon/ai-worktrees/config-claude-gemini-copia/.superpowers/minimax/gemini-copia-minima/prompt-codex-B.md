Eres el constructor del plan sellado `.superpowers/minimax/gemini-copia-minima/plan.md` de este repo. Léelo entero.

FASE B (código). Los tests ya están commiteados (fase A) y fallan. Implementa:
1. Tarea 1: todos los criterios 1 a 7 en `skills/minimax-con-arquitecto-claude/scripts/criticos.sh`.
2. Tarea 2: `skills/minimax-con-arquitecto-claude/SKILL.md`.

NO modifiques ningún archivo de `tests/` (están fijos). No toques otros archivos. Puedes correr `bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/criticos.bats` directamente (sin carga-segura) para iterar hasta verde, y `shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh`. No corras la suite completa, ni `verificar.sh`, ni `carga-segura`, ni `git commit`, ni `claude-arquitecto.sh`: eso lo hace el arquitecto. No uses red, docker, gh ni push. No leas `~/.gemini` real ni `.env`; no corras `agy` real. Al terminar, imprime `git status --short`, `git diff --stat` y la última línea de bats.
