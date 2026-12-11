No encontré incumplimientos del plan ni problemas de seguridad. El diff toca solo `gate-8a51.sh`, `merge-gated.sh` y los dos `.bats` nuevos.

- **Implementación:** el código de `gate_checks_verdes` y del paso (3) de `merge-gated.sh` es el del plan. La cuenta se hace en `jq`, no queda ningún `awk` ni la variable `CHECKS`, y el contrato del encabezado y el índice de la línea 2 están actualizados.
- **Tests:** los dos `.bats` coinciden con los del plan. Cubren todo skipped, aprobado más skipped, cancelado, fallido, pendiente y neutral, lista vacía y Dependabot. También cubren la corrida más nueva, las páginas, el nombre hostil del check y la lectura ilegible.
- **Verificación según `verificacion.txt`:** el rojo previo da 6 de 11 y 5 de 10 `not ok`, como pedía el plan. El verde da 11/11 y 10/10, y `shellcheck` sale limpio. La última corrida `final` sale con exit 0: 21 tests ok, 0 hallazgos ALTO ni MEDIO en el fuzzer y 0 ALTO ni MEDIO en el detector.
- **Corridas `final` con exit 1:** dos corridas anteriores fallaron solo por los dos tests de aislamiento, que leen el estado vivo del host. Es el flaky ya conocido. La comparación determinista sin esos dos tests da 40 rojos en la base y 40 en la rama, sin diferencias.
- **Seguridad:** el nombre del check ya no puede fabricar campos ni filas, porque `@tsv` escapa y `gsub` quita los caracteres de control. Un `x|completed|success` fallido sigue contando como rojo. El head leído sigue atado al merge con `--match-head-commit`.

VEREDICTO: APROBADO
