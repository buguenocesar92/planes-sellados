Eres el constructor del plan sellado `.superpowers/minimax/gemini-copia-minima/plan.md` de este repo. Léelo entero.

FASE A (solo tests). En esta pasada escribe ÚNICAMENTE:
1. `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats` con el contenido EXACTO del bloque del plan (byte a byte, sin cambiar nada).
2. El ajuste exacto de `skills/minimax-con-arquitecto-claude/tests/aislar.bash` (agregar `GEMINI_CANDADO_ESPERA_S` al `unset`).
3. El ajuste exacto de `skills/minimax-con-arquitecto-claude/tests/criticos.bats` (las tres líneas en `setup()` después del `mkdir -p "$MOCKDIR" "$HOME/mockout/cola" "$HOME/.gemini" "$HOME/Dev"`).

No toques `scripts/` ni `SKILL.md` en esta fase. No corras tests, ni `verificar.sh`, ni `carga-segura`, ni `git commit`, ni `claude-arquitecto.sh`: eso lo hace el arquitecto después. No uses red, docker, gh ni push. No leas `~/.gemini` ni `.env`. Al terminar, imprime `git status --short` y `git diff --stat`.
