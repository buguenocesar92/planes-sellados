Eres el constructor del plan sellado `.superpowers/minimax/gemini-candado-reentrante/plan.md` de este repo. Léelo entero.

FASE A (solo tests). Escribe ÚNICAMENTE en `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats`:
1. Reemplaza el test gc6 completo por el bloque a) del plan, byte a byte.
2. Agrega al final del archivo los tests gr1–gr6 del bloque b) del plan, byte a byte.
No toques `scripts/` ni `SKILL.md` ni otros tests. Puedes correr `bats -f "gc6|gr3|gr5|gr6" skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats` (deben pasar ya) y `bats -f "gr1|gr2|gr4" …` (deben fallar; gr1/gr2/gr4 esperan hasta 30 s cada uno). No corras la suite completa, ni `verificar.sh`, ni `carga-segura`, ni `git commit`. Sin red, docker, gh, push, ~/.gemini real, agy real ni .env. Al terminar imprime `git status --short`, `git diff --stat` y el resultado de ambas corridas de bats.
