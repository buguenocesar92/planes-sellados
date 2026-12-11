Eres el constructor del plan sellado `.superpowers/minimax/agy-token-vuelta/plan.md` de este repo. Léelo ENTERO.

FASE A (solo tests y mocks). Escribe ÚNICAMENTE en:
- `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats`: la extensión del agy simulado (entre las líneas 52 y 53) y los tests gt1–gt31, tal como los describe el plan (mocks de python3 dentro de cada test, con la forma `printf 'REAL_PY=%q'` + heredoc `<<'EOF'`).
- `skills/minimax-con-arquitecto-claude/tests/aislar.bash`: agregar `ARQ_GEMINI_TOKEN_RECUPERAR` al `unset`.

No toques `scripts/` ni nada fuera de esos dos archivos. No modifiques ni relajes los tests gc1–gc10 y gr1–gr6. Puedes correr `bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats` para comprobar que carga. Lo esperado es que los tests nuevos de la lista «Rojo esperado» FALLEN porque falta el código, y que gc*/gr* sigan pasando. No corras `verificar.sh`, `carga-segura`, la suite completa, `git commit` ni agy real. Sin red, docker ni push. No leas `.env`, `~/.gemini` real ni credenciales.

Al terminar, imprime `git status --short`, `git diff --stat` y la lista de tests que fallan (solo los nombres).
