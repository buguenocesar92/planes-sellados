Revisé la ronda 3 y los tres ítems de la revisión anterior quedaron corregidos.

1. **Vigilancia del constructor** (`minimax-construye.sh`).
   - El corte ahora exige una línea con forma de error de la API (`API Error`/`Error`, o 429/402 suelto). Un resumen del modelo que cita «(2056)» o «(1008)» ya no corta ni enfría.
   - Si el proceso terminó con rc 0 cuando llegó el corte, `corte` se descarta y el script sale con `fin rc=0`.
   - Los tests nuevos cubren el resumen que cita los códigos y el corte que llega con el proceso ya terminado en 0. Los tres tests de vigilancia existentes se actualizaron para que su stub emita `API Error: 429/402 …`.
2. **`minimax_lectura`** (`proveedores.sh`). Guarda la clase de la sonda y actúa según ella: `limite_ritmo` devuelve 7, `limite_plan` marca `minimax-plan-<n>` y cualquier otra marca `minimax-cuenta-<n>`. El test de `respaldo.bats` comprueba que queda `minimax-plan-principal` sin `minimax-cuenta-principal`. `sondear_cuenta` siempre sale 0, así que la asignación no se rompe con `set -e`.
3. **Sonda** (`minimax-cuentas.sh`). `re_1008` ahora reconoce también «(1008)» en el texto. El test nuevo con HTTP 429 y cuerpo `quota (1008)` espera `sin_saldo`.

**Verificación.** `verificacion.txt` trae la corrida `final` más reciente con 388 tests (los 384 anteriores más los 4 nuevos) y `exit=0`. También hay escáneres con `exit=0`. No ejecuté nada: me baso en el archivo y en el diff. No hay cambios fuera de alcance.

Un riesgo menor que no bloquea: una línea de la salida del modelo que empiece por «Error:» y cite (2056) mientras el proceso sigue vivo todavía cortaría. El plan aceptaba esa heurística y el guard de rc 0 cubre el caso común.

VEREDICTO: APROBADO
