Revisión de la ronda 1 de `merge-gate-todo-skipped`: sin ítems de cambios.

**Corrección**
- `ci-xeon/cve-merge-gate:422-424`: el jq quedó como pide el plan. Tras rojo y pendiente, cualquier conclusión fuera de `success|skipped` da `indeterminado`; algún `success` da `verde`; el resto da `solo_skipped`.
- `ci-xeon/cve-merge-gate:426`: la validación acepta `solo_skipped`.
- `ci-xeon/cve-merge-gate:440-448`: el `case` final coincide con el plan, con `solo_skipped/ninguno` antes de `*/ninguno` y `solo_skipped/verde` en el brazo verde.
- `solo_skipped` no puede salir de la función: con estados rojo, pendiente o indeterminado lo absorben los brazos comodín, y con `ninguno` o `verde` los brazos nuevos.
- Los comentarios de las líneas 21-22 y 406-410 son el texto exacto del plan.

**Criterios de aceptación**
- **Tests nuevos:** `ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats` es transcripción literal del plan (137 líneas, modo 644). Los 12 pasan.
- **Rojo:** exactamente 7 `not ok` (1, 5, 6, 7, 8, 9 y 11), exit 1, como exigía el plan.
- **Verde de la tarea 1:** `1..45`, ningún `not ok`, `shellcheck` sin salida, exit 0. Las suites `-github`, `-solo-parche` y `-pendientes` no aparecen en el diff, así que no se editaron.
- **Verificación final:** exit 0 con el comando exacto del plan. Como la cadena usa `&&` y el `diff` contra `linea-base-rojos.txt` no imprimió nada, los rojos de la suite completa son los tres de la línea base.
- **Escáneres:** `red-team-fuzzer` da 0 ALTO. `universal-pattern-detector` analizó 0 archivos porque no cubre shell; no es un fallo, pero tampoco certifica nada sobre el cambio.
- **`solo_skipped`:** aparece en 5 líneas (comentario, jq, validación y dos brazos del `case`). El diff no toca ningún llamador.

**Tests**
Prueban el comportamiento real: la función sola con fixtures (todo skipped, mixto, cancelado, neutral, pendiente, fallido, lista vacía, Dependabot, re-ejecución, estados de commit) y la corrida completa. En la corrida completa comprueban que no fusiona, que `MG_LOG` queda vacío, que el marcador sigue en `pendiente/` y que sale la alerta. La salida de `verificacion.txt` es coherente con el diff: los números de línea de los fallos en rojo (23, 29, 37, 72, 79, 93, 99, 105, 125) calzan con el archivo.

**Seguridad**
Sin superficie nueva: no hay entrada interpolada en el jq ni en el `case`, ni hosts, ni secretos. El cambio es estrictamente más restrictivo (falla cerrado).

**Alcance**
El diff de código toca solo `ci-xeon/cve-merge-gate` y el `.bats` nuevo. El resto es evidencia en `.superpowers/` (`construccion-1.log`, `verificacion.txt`). Los commits no llevan atribución a IA y el mensaje es el del plan. No hubo push.

VEREDICTO: APROBADO
