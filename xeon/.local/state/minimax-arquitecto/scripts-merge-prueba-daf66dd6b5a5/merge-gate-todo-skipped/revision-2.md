Revisión de la ronda 2 de `merge-gate-todo-skipped`: sin ítems de cambios.

**Ítems de la revisión anterior**
La ronda 1 terminó sin ítems de cambios, así que no hay nada que marcar como [REPETIDO].

**Incremental desde `fa6abb7`**
Lo único que cambia es `.superpowers/minimax/merge-gate-todo-skipped/construccion-1.log` (sin commitear): el resumen final de MiniMax, que es evidencia y no código. Sus afirmaciones calzan con el diff y con `verificacion.txt`. No hay cambios nuevos en `ci-xeon/`.

**Corrección** (recontrastada contra `diff.patch`)
- **jq de check-runs** (`ci-xeon/cve-merge-gate:422-424`): tras rojo y pendiente, una conclusión fuera de `success|skipped` da `indeterminado`, algún `success` da `verde` y el resto `solo_skipped`, como pide el plan.
- **Validación** (`ci-xeon/cve-merge-gate:426`): acepta `solo_skipped`.
- **`case` final** (`ci-xeon/cve-merge-gate:440-448`): `solo_skipped/ninguno` va antes de `*/ninguno` y `solo_skipped/verde` está en el brazo verde. `solo_skipped` no puede salir de la función: los estados de commit rojo, pendiente e indeterminado lo absorben con los comodines.
- **Comentarios** (líneas 21-22 y 406-410): son el texto del plan.

**Criterios de aceptación**
- **Tests nuevos:** `ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats` es transcripción literal del plan (137 líneas, modo 644) y los 12 pasan.
- **Rojo:** exactamente 7 `not ok` (1, 5, 6, 7, 8, 9 y 11), con exit 1. Las líneas de los fallos calzan con el archivo.
- **Verde de la tarea 1:** `1..45`, ningún `not ok`, `shellcheck` sin salida, exit 0. Las suites `-github`, `-solo-parche` y `-pendientes` no aparecen en el diff.
- **Verificación final:** exit 0 con el comando exacto del plan; el `diff` contra `linea-base-rojos.txt` no imprimió nada.
- **Escáneres:** `red-team-fuzzer` da 0 ALTO. `universal-pattern-detector` analizó 0 archivos porque no cubre shell: no es un fallo, pero tampoco certifica nada sobre el cambio.
- **`solo_skipped`:** aparece en 5 líneas (comentario, jq, validación y dos brazos del `case`), y ningún llamador se toca.

**Tests**
Prueban comportamiento real: la función sola con fixtures y la corrida completa, donde comprueban que no fusiona, que `MG_LOG` queda vacío, que el marcador sigue en `pendiente/` y que sale la alerta.

**Seguridad**
Sin superficie nueva: no hay entrada interpolada en el jq ni en el `case`, ni hosts, ni secretos. El cambio solo restringe (falla cerrado).

**Alcance**
El código toca solo `ci-xeon/cve-merge-gate` y el `.bats` nuevo; el resto es evidencia en `.superpowers/`. Los commits no llevan atribución a IA y el mensaje es el del plan.

VEREDICTO: APROBADO
