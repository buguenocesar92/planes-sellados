Eres el constructor del plan sellado `.superpowers/minimax/ci-github/plan.md` de este repo. Léelo ENTERO, incluidas las «Precisiones tras la crítica 2, 3 y 4», que mandan sobre lo anterior.

FASE A (solo tests). En esta pasada escribe ÚNICAMENTE:
1. `skills/minimax-con-arquitecto-claude/tests/ci-github.bats`: todos los tests de la Tarea 1 (1 a 19, más 20, 21, 22, 23 y 24 de las precisiones), con el mock de `gh` descrito, `load aislar` + `aislar_entorno`, `--intervalo 0`, `--timeout` ≤ 5, cada invocación envuelta en `timeout 30`, rutas `bash "$BATS_TEST_DIRNAME/../scripts/ci-github.sh"`.
2. En `skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats`: `bats_require_minimum_version 1.5.0` al principio y los tests 1 a 9 de la Tarea 2 (con las precisiones 8, 9, 10, 20 y 22). Mira cómo los tests existentes del archivo preparan un plan válido para `sellar` y síguelo.

No toques `scripts/`, `SKILL.md` ni `CLAUDE.md` en esta fase. No modifiques ni borres tests existentes. No corras la suite completa, ni `verificar.sh`, ni `carga-segura`, ni `git commit`, ni `claude-arquitecto.sh` fuera de los tests. Puedes correr `bats` sobre esos dos archivos solo para comprobar que la sintaxis carga (los tests nuevos deben FALLAR porque el código no existe). No uses red, docker, gh real ni push. No leas `.env` ni credenciales. Al terminar, imprime `git status --short` y `git diff --stat`.
