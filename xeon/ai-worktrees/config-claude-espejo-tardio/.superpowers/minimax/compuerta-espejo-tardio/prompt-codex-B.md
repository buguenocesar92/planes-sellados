Eres el constructor del plan sellado `.superpowers/minimax/compuerta-espejo-tardio/plan.md` de este repo. Léelo entero.

FASE B (código). Los tests están commiteados (17475b2). Implementa:
1. Tarea 1, criterios 1 a 5, en `skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh`. La comparación de la cola es byte a byte (nada de comparar líneas con diff ni ignorar espacios). Reglas 1–5 leen `$EVIDENCIA`; la regla 7 sigue leyendo `$VERIFICACION` completo; el motivo de la regla 9 queda literal.
2. Tarea 2 en `skills/minimax-con-arquitecto-claude/SKILL.md`, con el texto exacto y en la posición exacta del plan.

NO modifiques archivos de `tests/` ni otros archivos. Itera con `bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats` y `shellcheck -x skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh` hasta verde. Si un test falla, arregla el código, no los tests. Sin suite completa, verificar.sh, carga-segura, commits, red, docker, gh, push ni .env. Al terminar imprime `git status --short`, `git diff` completo y la última línea de bats.
