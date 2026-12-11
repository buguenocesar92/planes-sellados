Revisé el plan de r3 contra el código. No encontré objeciones que bloqueen la construcción.

**Lo que comprobé:**

- **El título está en la línea correcta.** `tests/retiro-prueba-aislamiento.bats:23` es el título viejo de la prueba 1. Contiene `~/.config/hefesto` y `carga-segura` enteros, y la prueba se detecta a sí misma porque `carril()` incluye el propio archivo (`:14-17`). El título nuevo (plan:24 y plan:755) no contiene ninguno de los cinco fragmentos de `fragmentos()` (`:9-11`).
- **Con ese cambio deberían pasar las cuatro pruebas.** El bloqueo de r2 (`tenant-volcado-prueba-r2/bloqueo.md:17-31`) registra que las pruebas 2 a 4 ya pasan con la salida real. También dice que una revisión a mano no encontró los fragmentos en ningún otro archivo del carril ni en la sección del README. Con eso, el rojo de la Tarea 3 («falla solo la prueba 1») y su verde son verificables. No pude repetir esa revisión yo mismo: no tengo grep ni shell, y el subagente que mandé tampoco pudo.
- **El rojo `t1d` falla por la razón correcta.** El stub de HEAD tiene la rama de descarga (`tests/stubs/retiro-rclone:31-34`). Sin ella, el stub de `911067d` toma `copyto hefestoretiro:… <local>` como una subida: hace `cp` de una ruta remota que no existe, sale distinto de 0 y el script da `descarga_fallida`.
- **Los rojos y los restauros dejan el árbol limpio.** Tanto `git checkout <commit> -- ruta` como `git checkout HEAD -- ruta` actualizan el índice y el árbol de trabajo, y `.superpowers/` está ignorado. Los nombres de `carga-segura` distintos (`t1d`, `t3c`) evitan que se mezclen los pares (tarea, comando) de la compuerta.
- **El commit está bien escrito.** `git commit --only -m "…" -- ruta` (plan:33) pone `-m` antes de `--`, como debe ser.
- **El arranque cuadra.** HEAD es `b7a753f`, así que la comprobación de entrada (plan:7) pasa. `scripts/retiro-prueba.sh:17` documenta las variables «solo de prueba», que es lo que exige la prueba 3.
- **Los otros usuarios del stub tienen salvaguarda.** Además de los de `t1b` y `t1c` hay otros `.bats` de retiro (`ops-dispatch-retiro`, `retiro-no-interferencia`, `retiro-quitar`, `retiro-llavero*`). No pude ver si llaman a `preparar_retiro`, pero la comprobación previa a `t1c` (plan:545-547) suma a `t1c` cualquier archivo que aparezca.

**Una discrepancia menor, que no bloquea porque es un paso del arquitecto y no del constructor:**

- `sellar-r2.sh:15` escribe en `base.txt` el SHA corto (`echo "$base"`, o sea `911067d`). En cambio, el camino a mano del plan (plan:40-41) escribe el SHA completo y comprueba `test "$(cat base.txt)" = "$(git rev-parse 911067d)"`. Si alguien corre esa comprobación después de usar el script, falla aunque la base sea la correcta.
  - **Corrección:** en plan:41, comparar con `git rev-parse "$(cat "$STATE/base.txt")"`, o pasarle al script `$(git rev-parse 911067d)` en vez de `911067d`.

Recuerda que, aunque el plan esté bien, este carril no se puede cerrar en verde mientras el CI de la cuenta personal siga pausado. El plan mismo lo dice (plan:878).

CRITICA: SIN_OBJECIONES
