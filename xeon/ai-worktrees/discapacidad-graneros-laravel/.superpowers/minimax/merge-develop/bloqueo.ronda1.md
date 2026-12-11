# Bloqueo: verificaciones 12 y 13 no pueden pasar sin base de datos

Commit de merge local hecho (9a6ef31, padres 0189ab8 y c3fac55). Pasos 1-10 ejecutados sin desviaciones.

- Verif. 13: `Tests: 776 failed` antes y después, 0 passed. El comando exige "N passed" (vacío en ambos) y
  `test -n "$a"` falla (exit 1). Fallos nuevos: ninguno (comm vacío). Defecto del plan: la suite Feature sin MariaDB
  no tiene ningún test en verde.
- Verif. 12: exit 2, `3 failed` (MuniUiAlDiaTest, OverrideDeLayoutDeFilamentTest, LayoutDelPanelRenderizadoTest);
  fallan por falta de BD/tablas en este entorno (a confirmar en el CI con MariaDB).
- Verif. 1-11, 14 (sin fallos nuevos, 34 previos) y 15 (PHPStan sin errores): exit 0.
- No se enmendó el commit. Faltan los registros "Final" (escáneres red-team/semgrep) hasta decisión del arquitecto.
- Nota: pest crea `graneros_test` (SQLite) sin rastrear; se borró tras cada corrida.
