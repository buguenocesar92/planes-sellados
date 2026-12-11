# Crítica Codex 1 de islas-aislamiento-vivo-r3 (2026-12-04 03:43, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan. Revisé el plan, `construir-b.py`, `tests/islas-aislamiento-vivo-docker.bats`, el comienzo de `tests/islas-aislamiento.bats`, el arranque de la sonda, `verificar.sh` y la evidencia de r2.

- **El arreglo de la Tarea 3 funciona.** La sonda corta antes de leer una línea si no puede leer la conf (`islas-aislamiento:31`). Root dentro del contenedor puede copiarla aunque esté en `/p:ro`. Con la copia `0:2101 0640` en `/etc` del contenedor, la sonda corre con `setpriv --regid 2101` y lee la conf por el grupo. `install` sale del `/usr` del host, que el contenedor monta.
- **El test estático pasa por el motivo correcto.**
  - Con el archivo en HEAD, el primer `grep -qxF` falla, así que el rojo sale y se imprime como `not ok 1 …`, el texto que espera el guion.
  - Después del cambio, el patrón `(^|[[:space:]])/p/portal\.conf` encuentra solo la línea del `install`. Las líneas 51, 110 y 124 no coinciden porque antes de `/p` llevan `$p` o `TMPDIR`.
  - `install` queda en la línea 91 y `sonda() {` en la 92, así que «antes de la sonda» se cumple. Ninguna línea tiene `chmod` sobre `portal.conf`.
- **Los chequeos del guion cuadran.**
  - `numstat 4\t1` es correcto: 3 líneas nuevas y 1 cambiada.
  - Con `LC_ALL=C`, `-` va antes que `.`, así que el orden de rutas de las líneas 362 y 388 es el correcto.
  - `n0=7` coincide con los 7 `@test` del archivo.
  - El texto que reemplaza python aparece una sola vez en el archivo (`chmod 0660 …\nsleep 1\n` y `--clear-groups … /p/portal.conf; echo`).
- **Rojos y restauraciones.** Los dos rojos de re-evidencia restauran el archivo en el mismo bloque, con `trap`, y vuelven a exigir árbol limpio. `verificar.sh --rojo` sale 1 si el comando pasa, y con `-e` eso termina en `bloqueo.md`, que es lo que se busca. Si el bloque de la Tarea 3 se corta a medias, su comentario explica cómo recuperarlo.
- **Coherencia con el cuerpo del plan.** Los comandos de `verificar.sh` del guion son los mismos, letra por letra, que los del cuerpo para las tareas 1, 2, 3 y final. El mensaje de commit también coincide.
- **Docker, servidores y secretos.** Ningún bloque `guion` corre `docker`, `gh` ni push. Solo usa `bats --count` sobre el archivo de Docker, que únicamente lo parsea. No hay `## Docker permitido`, y no hace falta. No lee secretos ni toca servidores reales.
- **Escáneres finales.** En r2, `red-team-fuzzer` y `universal-pattern-detector` salieron con código 0, así que no deberían frenar el bloque final.

VEREDICTO: APROBADO
