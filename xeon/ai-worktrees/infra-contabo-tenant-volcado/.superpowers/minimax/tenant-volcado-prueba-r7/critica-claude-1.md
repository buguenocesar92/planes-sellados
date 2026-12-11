# Crítica Codex 1 de tenant-volcado-prueba-r7 (2026-12-04 06:06, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

Sin objeciones. Revisé el plan completo, `construir-b.py`, `verificar.sh`, el `Makefile`, `README.md` y los `.bats` que cita.

- **Comandos del guion:** los que pasan por `verificar.sh` en los bloques 0–5 y en el final son idénticos, byte a byte, a los del cuerpo del plan (tareas 0b y 1–5, y la sección Final). El final remoto no aparece en ningún bloque `guion`.
- **Rojos:**
  - `--rojo` invierte la salida (`verificar.sh:181-185`), así que `test "$rc" = 0` después de restaurar es correcto.
  - En la Tarea 5, `tests/retiro-no-interferencia.bats:82-83` busca la cadena literal `tenant-volcado-prueba` y emite `falta en README: tenant-volcado-prueba`. En el README esa cadena aparece una sola vez, en la línea 1150, y el bloque python la quita sin tocar lo que trajeron #73 y #86.
  - Los cinco `@test` esperados en t4 y «orden existe» de t4b existen con esos títulos (`tests/retiro-prueba.bats:88,252,260,301` y `tests/retiro-prueba-muestra.bats:142,148`). Con `-f`, t4b corre un solo test, numerado 1.
- **Restauraciones:** cada bloque que modifica el árbol tiene `trap` y una restauración explícita antes de `test "$rc"`. La mutación de la Tarea 3 se restaura desde el índice, que está limpio porque el bloque lo exige al empezar.
- **Final:** en r6 los escáneres analizaron el diff contra el merge-base. Con `main` mezclado, ese diff es el contenido del PR #83 (inferencia: no lo comprobé contra el código de los escáneres).
- **Docker, red, secretos y servidores reales:** ningún comando del guion los usa. El final remoto lo corre el arquitecto, fuera del guion. `make hooks` solo hace `git config core.hooksPath .githooks` (`Makefile:60-61`).
- **Lo que no pude comprobar con solo lectura:** ascendencia de commits, `tests/stubs/retiro-rclone` en `911067d` y el remoto. El bloque 0 comprueba lo primero con `git rev-parse` y se detiene si falla. Lo segundo ya funcionó así en r6, y esos archivos no cambiaron.

VEREDICTO: APROBADO
