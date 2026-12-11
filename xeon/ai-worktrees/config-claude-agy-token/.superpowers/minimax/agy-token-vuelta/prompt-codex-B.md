Eres el constructor del plan sellado `.superpowers/minimax/agy-token-vuelta/plan.md` de este repo. Léelo ENTERO.

FASE B (código). Los tests ya están escritos y commiteados en `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats`; NO los modifiques. Implementa en `skills/minimax-con-arquitecto-claude/scripts/criticos.sh` exactamente lo que pide la Tarea 1: `token_orig` en el bucle de copia, `CRITICO_PY_DEVOLVER` (forma exacta del plan), `_critico_devolver_token`, la llamada entre las líneas 657 y 658, los códigos 0/10/11/12 y los comentarios reescritos.

No toques ningún otro archivo. Corre `bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/criticos.bats` y `shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh` hasta verde. No corras `verificar.sh`, `carga-segura`, la suite completa, `git commit` ni agy real. Sin red, docker ni push. No leas `.env`, `~/.gemini` real ni credenciales. No subas CARGA_MAX_TRABAJOS ni uses variables *_OMITIR.

Al terminar, imprime `git status --short`, `git diff --stat` y el resumen de bats.
