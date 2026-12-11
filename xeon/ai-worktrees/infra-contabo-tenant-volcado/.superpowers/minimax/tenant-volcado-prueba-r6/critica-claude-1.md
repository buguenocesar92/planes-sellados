# Crítica Codex 1 de tenant-volcado-prueba-r6 (2026-12-04 04:08, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan de r6. Revisé esto:

- **Comandos de verificación.** Los comandos `verificar.sh` del guion coinciden literalmente con los del cuerpo del plan en todas las tareas (t1, t1d, t1b, t1c, t2, t3, t3b, t3c, t4, t4b, t4c, t5, t5b, t5c y final). El rojo y el primer verde de la Tarea 5 usan el mismo comando.
- **Rojos.** `verificar.sh --rojo` sale 0 cuando el test falla (`verificar.sh:181-184`), así que esos bloques no cortan el `bash -euo pipefail` de `construir-b.py`.
  - El rojo de la Tarea 5 fallará por el motivo pedido. `README.md:1087` contiene exactamente la línea vieja, y `tests/retiro-no-interferencia.bats:82` exige `tenant-volcado-prueba`, que hoy no aparece en el README.
  - Los títulos que busca el rojo t4 existen (`retiro-prueba.bats:252,260,301`, `retiro-prueba-muestra.bats:142,148`).
  - Los `awk` que leen el último bloque funcionan porque `_con_prefijo` solo antepone texto a las líneas `### VERIFICAR`, no a las `not ok`.
- **Verdes.** El verde de la Tarea 5 solo pasa con el cambio. La línea nueva queda fuera de `seccion_readme` (que empieza en la 1108) y no contiene `en el Xeon, por muestreo`. `-f "^README: "` encuentra tests reales en los tres archivos hermanos.
- **Restauraciones.** Cada `git checkout <padre> --` y el `mv` se deshacen en el mismo bloque, con `trap`, y el bloque comprueba `git status` limpio. La mutación de t3c se restaura desde el índice, que es igual a HEAD.
- **Comprobaciones de partida.** `make hooks` existe (`Makefile:60`). La cadena de padres `4800e4f → ca4d775 → 36b72dc → b7a753f` que comprueba el bloque 0 es coherente con los rojos.
- **Commit.** Es uno solo (`commit --only -- README.md`), sin atribución a la IA, y el bloque final exige exactamente un commit sobre `4800e4f` que solo toque el README.
- **Seguridad.** No hay Docker, red, `gh` ni secretos en ningún bloque `guion`. El final remoto queda fuera del guion.

VEREDICTO: APROBADO
