Eres el constructor del plan sellado `.superpowers/minimax/minimax-entorno-minimo/plan.md` (léelo completo; el plan manda). FASE A: solo los tests, en rojo.

Escribe exactamente los tests de aceptación del plan:
- `skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats` (nuevo): em1…em34 con sus variantes (em1b, em7b-d, em8b-c, em15b…), cada `@test` empieza con su ID y dos puntos.
- `skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats`: los ajustes del setup (HOME falso con .gitconfig, TMPDIR, ENTORNO_MINIMO_BWRAP con el mock descrito, mock de claude-switch que escribe en `$(dirname "$PWD")`, `mock.exit`) y mc22…mc29d. Los 21 tests existentes no cambian sus aserciones.
- `skills/minimax-con-arquitecto-claude/tests/seccion-entorno-minimo.sh` (Tarea 2).
- Agrega `ENTORNO_MINIMO_BWRAP` y `ENTORNO_MINIMO_PERMITIR_SKIP` al `unset` de `tests/aislar.bash`.

NO escribas `scripts/entorno-minimo.sh`, `scripts/entorno-minimo-landlock.py` ni toques `scripts/minimax-construye.sh` ni `SKILL.md`. Los tests deben fallar ahora porque falta el código (no por errores de sintaxis de bats: `bats --count` de cada archivo debe funcionar). Sin commit, sin verificar.sh, sin credenciales reales, sin red. Corre `bats --count` de los dos .bats y `shellcheck` de seccion-entorno-minimo.sh. Imprime git status --short.
