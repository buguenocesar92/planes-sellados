# Compuerta mecánica apagada — mejora-primer-uso-r4 (arquitecto, 10-dic)

Motivo: error de comando del plan sellado (heredado de r3). El segundo comando `final` (`plan.md:281`) corre
`red-team-fuzzer "$T"` y `universal-pattern-detector --with-semgrep "$T"` sobre un temporal que no es repo git; las dos
herramientas exigen `--todo` en ese caso y salen 1 sin escanear. La marca roja en `verificacion.txt` es del comando, no
del cambio.

Evidencia del arquitecto (mismos archivos, `git diff --name-only --diff-filter=d 7acd23b3 HEAD`, con `--todo`):
- `red-team-fuzzer --todo` → exit 0; «6 archivos analizados · Hallazgos: 0 ALTO, 0 MEDIO».
- `universal-pattern-detector --with-semgrep --todo` → exit 0; «0 ALTO, 0 MEDIO, 0 BAJO» (solo `tests/` y `.md`, esperado).

El bloqueo del constructor queda resuelto por esta decisión (`bloqueo-escaneres-resuelto.md`). Se revisa con
`ARQ_COMPUERTA_ENTREGA=0`.
