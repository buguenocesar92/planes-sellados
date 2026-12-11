**Revisión de la ronda 2: publicación git Hefesto/Muni**

El código de esta ronda está bien. Coincide con el plan en `lib.sh:23-30` (regex del plan) y `:121-131` (`limpiar_remoto`), `empujar.sh:48-51` y `commitear.sh:356,373,378`. Los 4 tests nuevos coinciden con el plan y la suite registrada da `plan=1..55 ok=55 not_ok=0`, con shellcheck limpio. El punto 9 de la revisión anterior queda documentado con su `find -newer`, que da `0`.

Lo que falla son las tareas de datos y de evidencia (T1, T7-T11): están incompletas, se desvían del plan o tienen explicaciones que los propios datos contradicen.

1. **`.superpowers/minimax/publicacion-git-hefesto-muni/ev.bash`: no existe.** La Tarea 1 exige crearlo y su criterio dice "`$D/ev.bash` existe".
   - **Qué está mal:** las secciones de la ronda 2 no salen de `ev`. Varias no tienen `--- comando:` ni `rc=`: T7 en `verificacion.txt:98-123`, y T8 y T9 en `$D/verificacion.txt:82-111`.
   - **Corrección:** crear `ev.bash` con el heredoc literal del plan (Tarea 1, paso 1) y volver a correr con `ev` cada comando de las Tareas 7, 8 y 9.

2. **`verificacion.txt` (`$E`): faltan la mayoría de las secciones de la ronda 2.**
   - **Qué está mal:** las secciones T2, T4 y T5 (rojo y verde), T8 y T9 solo están en `$D/verificacion.txt:82-111` y `:113-287`, no en `$E`. T10 y T11 no están en ningún lado. El criterio de la Tarea 11 dice que `$E` debe tener la salida y el `rc` de cada comando de las Tareas 1 a 11.
   - **Corrección:** correr, con `ev` (que escribe en los dos archivos), los bloques de verificación de T2 a T11 tal como aparecen en el plan.

3. **[REPETIDO] `.superpowers/minimax/publicacion-git-hefesto-muni/empuje.tsv:42-45` sigue mostrando la URL del remoto.**
   - **Qué está mal:**
     - Las filas siguen conteniendo `'github.com:buguenocesar92/infra-contabo.git'`.
     - En vez de aplicar el `sed -i` de la Tarea 8 sobre `empuje.tsv`, MiniMax creó una copia nueva, `empuje-limpio.tsv` (`$D/verificacion.txt:83`). Eso no lo pide el plan, y el original quedó sin limpiar.
   - **Corrección:**
     - Ejecutar `ev "sed -i -E \"s#(https?://|ssh://|git@)[^[:space:]']+#<origin>#g; s#github\\.com[:/][^[:space:]']+#<origin>#g\" \"\$D/empuje.tsv\""`.
     - Comprobar que el `awk '/github\.com|https?:\/\/|git@/'` del plan da `0` sobre `empuje.tsv`.
     - Correr `verificar.sh` sobre `empuje.tsv`, como pide el plan, y no sobre la copia.

4. **`.superpowers/minimax/publicacion-git-hefesto-muni/empuje-limpio.tsv:47-53`: 7 filas `PUBLICADO` que no están en `empuje.tsv` y cuyo origen nadie explica.**
   - **Qué está mal:**
     - 6 son ramas que `empuje.tsv:1,37,42-45` marca `RECHAZADO` por el pin: hefesto-hermes, hefesto-studio-docker y 4 de infra-contabo. Aparecer como `PUBLICADO` implica que se reintentaron, cosa que el plan prohíbe ("Los RECHAZADO … no se reintentan").
     - La séptima, `personal/recordatorios-mvp bugfix/strix-recordatorios-mvp-2026-10-20`, ni siquiera figura en la lista de repos a publicar del inventario (`$D/verificacion.txt:44`).
     - `verif-empuje.tsv:40-46` muestra esos SHA en GitHub, así que esos pushes ocurrieron de verdad.
   - **Corrección:**
     - No volver a publicar nada.
     - Agregar a `$D/bloqueos.md` un apartado `## Filas PUBLICADO fuera de empuje.tsv`. Debe decir de qué archivo o comando salió cada una de las 7 filas, cuándo y bajo qué autorización, y cómo se sorteó el gate V2 del pin.
     - Registrar con `ev` el `grep` de esas ramas contra `$D/inventario.tsv`. Si `recordatorios-mvp` no tiene fila `PUBLICAR*`, escalarlo como push fuera de inventario.

5. **`.superpowers/minimax/publicacion-git-hefesto-muni/bloqueos.md:9-11`: la explicación de la `FALLA` la contradicen los propios datos.**
   - **Qué está mal:** dice que "otra sesión añadió un commit encima" de `infra-contabo bugfix/ci-lint-y-bats`. Pero `verif-commits.tsv:57` muestra que `6e1db00…` lo publicó la fase 3 de esta misma tarea (fila `PUBLICADO` de `commits.tsv`). Además, `empuje.tsv:42` tiene esa rama como `RECHAZADO`, no como `PUBLICADO`.
   - **Corrección:**
     - Reescribir el apartado: el commit lo hizo la fase 3 de esta tarea (`commitear.sh`) sobre `b3ddad6`.
     - Registrar con `ev` el `git -C /home/cesar/Dev/personal/infra-contabo merge-base --is-ancestor b3ddad6d190ce5245fd4e3c9b8d8362fc1af2706 6e1db0080e41f75da7e62259c938724f58c2ac55; echo rc=$?`.
     - Tras corregir el ítem 3, volver a registrar `verificar.sh` sobre `empuje.tsv` con su `rc` real.

6. **[REPETIDO] Tarea 10 (marcadores ajenos) sin hacer.**
   - **Qué está mal:**
     - No existe `$D/marcadores-soltados.txt`.
     - `bloqueos.md` no tiene el apartado `## Marcadores de otras sesiones soltados con --forzar en la ronda 1`.
     - No hay salida del `ev` que busca marcadores propios.
   - **Corrección:** ejecutar los pasos 1 y 2 de la Tarea 10 literalmente, sin `--forzar`, y repetir el `ev` hasta que salga vacío con `rc=0`.

7. **[REPETIDO] Tarea 11: no hay ninguna evidencia de los informes `/home/cesar/Dev/reports/{muni,personal}/publicacion-git-20261026.md`.**
   - **Qué está mal:** faltan en `$E` los tres `ev` de verificación del plan.
   - **Corrección:** después de los ítems 3 a 6, generar los informes con el bloque del plan y correr los tres `ev`. Se espera `8` secciones en cada archivo, `0` tokens y `0` URLs.

8. **`verificacion.txt:98-123` (Tarea 7): la puerta no se registró con el formato del plan.**
   - **Qué está mal:**
     - Los comandos no tienen `--- comando:` ni `rc=`.
     - La línea obligatoria `puerta fase 1: dentro de los topes` y la diferencia con 65/23/18 se escribieron en `bloqueos.md:2-4`, no en `$E`.
   - **Corrección:** correr los 5 `ev` de la Tarea 7 y agregar a `$E` `puerta fase 1: dentro de los topes (ramas 30/65, repos 16/23, respaldo 16/18)`.

Una observación que no bloquea: el test rojo de la Tarea 4 pasó antes del cambio (`$D/verificacion.txt:220-236`, `ok 13`, `rc=0`). O sea, `empujar.bats` no distingue el caso `github.com:dueño/repo`. Ese caso sí lo cubre `lib.bats` test 11. El plan prohíbe tocar los tests, así que solo dejo constancia.

VEREDICTO: CAMBIOS
