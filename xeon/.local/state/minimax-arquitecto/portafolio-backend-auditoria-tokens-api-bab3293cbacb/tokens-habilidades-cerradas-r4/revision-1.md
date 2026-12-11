# Revisión 1 — compuertas mecánicas
1. Verificación en rojo (tarea 3, exit 1): ~/bin/carga-segura tok4-unit -- bash -c 'o=$(vendor/bin/pest tests/Unit/HeadlessApiTokenAllowsAbilityTest.php --fail-on-incomplete --fail-on-skipped 2>&1); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qE "Tests:[[:space:]]+4 passed"'
VEREDICTO: CAMBIOS
