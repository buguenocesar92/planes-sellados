Eres el constructor del plan sellado `.superpowers/minimax/gemini-candado-reentrante/plan.md` de este repo. Léelo entero.

FASE B (código). Los tests ya están commiteados (5cdc326) y gr1, gr2, gr3, gr4 fallan. Implementa:
1. Tarea 1, criterios 1 a 5, en `skills/minimax-con-arquitecto-claude/scripts/criticos.sh`. Única vía de detección: `/proc/<pid>/fd` + `/proc/<pid>/fdinfo` con dispositivo:inodo (`stat -L -c '%d:%i'`) y línea `lock:` con FLOCK y WRITE; nada de `/proc/locks`, rutas en texto ni variables de entorno. Nunca `flock -u` ni reutilizar un descriptor heredado. Cerrar en el subshell de agy todo descriptor >2 del candado (por dispositivo:inodo).
2. Tarea 2 en `skills/minimax-con-arquitecto-claude/SKILL.md`, con los textos exactos del plan y en las posiciones exactas.

NO modifiques ningún archivo de `tests/`. No toques otros archivos. Puedes correr `bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/criticos.bats` y `shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh` hasta verde. Si un test falla, arregla el código, no los mensajes ni los tests. No corras la suite completa, ni `verificar.sh`, ni `carga-segura`, ni `git commit`. Sin red, docker, gh, push, ~/.gemini real, agy real ni .env. Al terminar imprime `git status --short`, `git diff` completo y la última línea de cada bats.
