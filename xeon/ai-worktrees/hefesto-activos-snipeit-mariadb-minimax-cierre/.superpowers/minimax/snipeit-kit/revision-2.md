Revisé el diff contra el plan sellado. Las Tareas 1, 3 y 4 cumplen en lo sustancial. Las Tareas 2 y 5 no cumplen sus criterios, y hay cambios de comportamiento fuera de alcance. La revisión anterior solo traía la compuerta mecánica de la Tarea 6, que ya está corregida, así que ningún ítem es [REPETIDO].

1. **`scripts/restore.py:67-113` y `:131-137`, `scripts/linea_base.py` (nuevo), `scripts/backup.py:63-66`: rompen el contrato de respaldo y están fuera de alcance.**
   - **Qué está mal:**
     - El plan da por cumplidos estos scripts (Diagnóstico, punto 2), deja fuera de alcance "agregar funcionalidades al producto" y prohíbe cambiar `docs/CONTRATO-RESPALDO.md`.
     - La regla 6 de ese contrato (`docs/CONTRATO-RESPALDO.md:27-30`) exige que el destino esté vacío y dice "Nunca vacía ni sobrescribe datos existentes".
     - El nuevo `restore.py` acepta una base con datos. Solo compara cuántas filas tiene cada tabla, no qué contienen. Si el destino tiene igual o menos filas que el respaldo, lo sobrescribe, y además borra tablas con `DROP TABLE` (`borrar_tablas`).
     - Consecuencia: una base de producción con menos filas que un respaldo más grande se sobrescribe sin aviso. Es un riesgo de pérdida de datos.
     - La justificación tampoco se sostiene: la primera corrida del ensayo (`verificacion.txt`, `tables_after_drop=0` y luego `restored_rows=1`) restauró bien sobre una base vacía con el comportamiento anterior.
   - **Corrección:** revertir `restore.py`, `backup.py` (el campo `filas`), `check_backup.py` y `tests/stubs/docker` al estado de `8b6a50d`. Eliminar `scripts/linea_base.py` y las pruebas nuevas de `tests/backup_restore.bats` que validan el "estado inicial". Si se quiere ese cambio, va en un plan propio que modifique el contrato.

2. **`tests/ensayo-restauracion.sh:112-121`: incumple el criterio 3 de la Tarea 2 y la prueba no demuestra nada.**
   - **Qué está mal:**
     - El ensayo ya no recrea la base. Solo detiene `app` y borra el archivo sembrado. La última corrida lo confirma: `tables_del_destino=62`.
     - La fila testigo `ensayo_testigo` nunca se borra del destino. Por eso `restored_rows=1` (línea 125) sale verdadero aunque la restauración no haga nada.
     - La cabecera (líneas 9-10) todavía dice "recrea la base vacia y vacia el almacenamiento", lo que contradice el código.
   - **Corrección:** antes de `restore.py`, el ensayo debe:
     - ejecutar `DROP DATABASE` y `CREATE DATABASE` sobre la base del kit, como root, con la app detenida;
     - imprimir `tables_after_drop=$(sql "$CUENTA_TABLAS")` y abortar con `[ "$(sql "$CUENTA_TABLAS")" = "0" ] || exit 1`;
     - vaciar los archivos de `/var/lib/snipeit` con `en_app` y comprobar que `find … -type f` queda vacío.
   - Después, volver a correrlo con `verificar.sh snipeit-kit 2`.

3. **`catalogo.yaml:34-39`: la evidencia no corresponde a la corrida y es falsa respecto del script versionado.**
   - **Qué está mal:**
     - El catálogo dice "se recrea la base vacia (0 tablas)", pero el script versionado no lo hace.
     - La última corrida registrada imprimió `tables_del_destino=62`.
     - El propio commit `9c5bffd` dice "no sobre una base vacia", y `deploy/README.md:56` dice "sin vaciarlo". Los tres textos se contradicen.
   - **Corrección:** cuando se corrija el ítem 2, reescribir `respaldo.prueba` con la fecha y los valores exactos de esa nueva corrida (`tables`, `seeded_rows`, `tables_after_drop=0`, `restored_rows`, `restored_files`, `tables_after_restore`).

4. **`deploy/README.md:28-57`: documenta la semántica de "estado inicial" del ítem 1, que contradice la regla 6 del contrato.**
   - **Corrección:** volver al criterio "se restaura sobre una base y un almacenamiento vacíos". Describir el ensayo como "recrea la base vacía, vacía el almacenamiento, restaura y exige la fila y el adjunto".
   - Quitar además la ruta personal `/home/cesar/bin/carga-segura` (línea 53) de la documentación del kit. Basta con `bash tests/ensayo-restauracion.sh`, con una nota de que debe correr con el limitador de carga del host.

5. **Falta evidencia del criterio 4 de la Tarea 2 (no quedan contenedores, volúmenes ni respaldos).**
   - **Qué está mal:** `verificacion.txt` no muestra ninguna comprobación después del ensayo.
   - **Corrección:** al final del ensayo, después del `trap`, o como paso aparte con `verificar.sh snipeit-kit 2`, registrar:
     - `docker ps -a --filter label=com.docker.compose.project=<proyecto> -q` vacío;
     - `docker volume ls --filter label=com.docker.compose.project=<proyecto> -q` vacío;
     - `git status --porcelain` sin `backups/`.

6. **`deploy/README.md:59-64`: incumple la Tarea 5, que pide que `deploy/README.md` registre el resultado de la consulta de hoy (criterio 3).**
   - **Qué está mal:** solo menciona el script y remite al catálogo.
   - **Corrección:** agregar una línea con la fecha y el resultado tal como lo devolvió `scripts/estado-coolify.sh`: `aplicaciones_de_la_instancia=0`, `aplicaciones_del_proyecto=0`, `aplicaciones_de_este_kit=0`, `estado=no-desplegado`. Debe coincidir con `catalogo.yaml:24-28`.

7. **Cambios fuera de alcance en el rango revisado:** `scripts/tls_destino.sh`, `scripts/verificar_base_de_datos.sh` (un guard TLS/DSN de PostgreSQL en un kit MariaDB), `scripts/coolify-check.sh:12-24,162-190`, `tests/tls_destino.bats`, `tests/coolify_base_datos.bats` y `tests/gitleaks_allowlist.bats`.
   - **Qué está mal:** vienen de los commits `937abe6`, `3f61cfa`, `b3c89ce`, `de904c0`, `0e79efd` y `5eb2d6f`. Ninguna tarea del plan `snipeit-kit` los autoriza.
   - **Qué falta:** no hay ningún plan sellado que los ampare. No puedo verificarlo desde aquí.
   - **Corrección:** indicar qué plan sellado autoriza esos commits y excluirlos del rango de esta revisión, o sacarlos de esta rama a una rama o plan propios.

8. **Falta la fase roja de la Tarea 1.**
   - **Qué está mal:** el plan exige que las 4 pruebas nuevas de `tests/receta.bats` estén "antes del cambio, en rojo". `verificacion.txt` solo trae `rojo=0` para la Tarea 1.
   - **Corrección:** registrar la corrida en rojo con `verificar.sh snipeit-kit 1 --rojo 'bats tests/receta.bats'` sobre el estado previo, por ejemplo en un worktree en `8b6a50d` con solo el test nuevo. Si ya no es reproducible, declararlo explícitamente en el informe.

9. **`scripts/estado-coolify.sh:364`: código muerto.** Se pasa `--arg id "${KIT_ID%%-*}"` y nunca se usa.
   - **Corrección:** eliminar ese argumento.

VEREDICTO: CAMBIOS
