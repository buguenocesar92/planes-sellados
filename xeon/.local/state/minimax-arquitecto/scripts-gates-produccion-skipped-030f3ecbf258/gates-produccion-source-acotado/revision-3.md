Sin problemas que exijan cambios: el diff cumple el plan en las tres tareas y no toca nada fuera de alcance.

**Revisión anterior.** `revision-2.md` no dejó ítems pendientes (fue una aprobación), así que no hay nada repetido.

**Tarea 1 (tests en rojo).**
- `tests/gates-produccion-ayudante.bash` y `tests/gates-produccion-carga.bats` coinciden con los originales de `.superpowers/minimax/gates-produccion-source-acotado/tests/`; los comparé leyendo ambos, además del `cmp` con salida 0 registrado.
- El rojo registrado es el esperado: 7 fallos de 8 y pasa el control (test 4).
- El commit de tests (`e511548`) es anterior a los dos de implementación.

**Tarea 2 (solo `gate_pr_checks_verdes` desde ci-xeon).**
- `merge-4a.sh:19-25`, `produccion-2026-10-13.sh:19-25` y `produccion-2026-10-14.sh:19-25` llevan el bloque literal del plan.
- El aborto por falta de la función sigue intacto en la línea 27 de los tres.
- Los tests del gate estricto prueban el comportamiento real: exigen que el gate se consulte y que no haya `pr merge`, y el control con gate permisivo sí fusiona.

**Tarea 3 (sin token no se consulta).**
- `checks_verdes` está justo después de `gh_for` en ambos scripts (`produccion-2026-10-13.sh:126-133`, `produccion-2026-10-14.sh:114-121`), idéntica al plan.
- Las cinco llamadas están reemplazadas (13: líneas 195 y 198; 14: líneas 166, 169 y 209) y no queda ningún `GH_TOKEN="$(token_for` delante del gate.
- `merge-4a.sh:29` aborta con token vacío inmediatamente después del `export`.
- Seguí la secuencia de llamadas del `gh` simulado para los tests 5 a 7: el token falla justo en la petición del gate (antes y después del `update-branch`, y tras el `pr view` del release), no en otra.

**Verificación.** `verificacion.txt` coincide con las salidas esperadas del plan, todas con `exit=0`:
- Tarea 1: `1..36`.
- Tarea 2: `1..4` y `1..36`.
- Tarea 3: `1..8`.
- Final: `1..44`, shellcheck y los `git diff --quiet`, y `red-team-fuzzer` sin hallazgos.
- `universal-pattern-detector` reporta 0 archivos analizados: no analiza shell, así que no aporta evidencia ni en contra ni a favor.

**Seguridad.** El `eval` ejecuta texto del mismo archivo que antes se cargaba entero con `.`, así que reduce la superficie. El cambio cierra el uso de la credencial de otra cuenta cuando falta el token. No hay secretos en el código (el `tok-falso` es del simulador).

**Alcance.** El diff toca solo los cinco archivos previstos, en tres commits (uno por tarea), con mensajes en español y sin atribución a IA. `gate-8a51.sh` y los `.bats` anteriores no cambian.

**Lo que no pude comprobar.** El gate de ci-xeon (`/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh`) queda fuera de mi alcance de lectura, así que no verifiqué directamente que `gate_pr_checks_verdes` no dependa de otras funciones de ese archivo. Es una premisa del plan y la respaldan los tests, que pasan usando el gate real con solo esa función importada.

VEREDICTO: APROBADO
