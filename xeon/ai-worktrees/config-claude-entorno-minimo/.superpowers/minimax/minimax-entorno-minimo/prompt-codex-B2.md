Eres el constructor del plan sellado `.superpowers/minimax/minimax-entorno-minimo/plan.md` (léelo completo; el plan manda). FASE B: el código. Los tests ya están commiteados y NO se modifican (si un test te parece contradictorio con el plan, no lo cambies: anótalo en `.superpowers/minimax/minimax-entorno-minimo/reporte.md`).

Implementa:
- `skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh` (biblioteca, todas las funciones del plan).
- `skills/minimax-con-arquitecto-claude/scripts/entorno-minimo-landlock.py`.
- Los cambios de `skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh` (Tarea 1).
- La sección de `SKILL.md` (Tarea 2).

Corre lo que tu sandbox permita: `bats` de `tests/minimax-construye.bats` y `tests/minimax-cuentas.bats`, `shellcheck -x` de los dos .sh, `ruff check` del .py, `bash tests/seccion-entorno-minimo.sh`. `tests/entorno-minimo.bats` necesita bwrap y user namespaces: si en tu sandbox no se puede, anótalo en reporte.md (la evidencia la registra el coordinador afuera). Sin commit, sin verificar.sh, sin credenciales reales. Imprime git status --short y los resúmenes.

Nota: hay un `scripts/entorno-minimo.sh` a medias (sin commitear) de un constructor anterior que se quedó sin cuota; revísalo y complétalo o reescríbelo. Lee también `.superpowers/minimax/minimax-entorno-minimo/reporte.md` (precisiones de la fase A).
