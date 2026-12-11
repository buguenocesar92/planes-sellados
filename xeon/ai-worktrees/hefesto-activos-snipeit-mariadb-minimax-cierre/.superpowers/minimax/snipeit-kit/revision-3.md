Las 9 observaciones de la revisión 2 quedaron corregidas y todos los criterios del plan v3 se cumplen. Contrasté `verificacion.txt` con el código del repo y los valores coinciden.

**Cómo quedó cada observación**

1. **`restore.py`, `backup.py`, `check_backup.py`, `respaldo_contrato.py`, `tests/stubs/docker` y `tests/backup_restore.bats`:** el commit `a471e82` los devuelve a su estado en `8b6a50d`.
   - `scripts/linea_base.py` se borró.
   - En `verificacion.txt`, el comando `git diff --exit-code 8b6a50d -- …` sale con 0. La primera vez falló por unos `.pyc` que no están en git; la segunda pasó.
   - `tests/backup_restore.bats` pasa sus 12 pruebas, incluida «restore aborta si el destino no esta vacio».
2. **`tests/ensayo-restauracion.sh`:** es idéntico al texto del plan.
   - Borra y vuelve a crear la base como root (`:114`), vacía los archivos (`:118`) y aborta si quedó algo (`:117`, `:121`).
   - Ahora la fila testigo solo puede volver si la restauración funciona. La corrida real lo confirma: `tables_after_drop=0`, `files_after_wipe=0`, `restored_rows=1`, `restored_files=1 (storage)` y `ensayo=ok`, con exit 0.
3. **`catalogo.yaml:34-40`:** trae los valores tal como los imprimió esa corrida (`tables=62`, `tables_after_restore=62`). La fecha 2026-12-10 coincide con la del respaldo `20261210T180306502019Z`.
4. **`deploy/README.md:24-48`:** exige un destino vacío, como el contrato, y ya no aparece la ruta `/home/…`. Lo comprueba la prueba 8 de `tests/ensayo.bats`.
5. **Criterio 4 de la Tarea 2:** el ensayo imprime `leftover_containers=0`, `leftover_volumes=0`, `leftover_workdir=0` y `backups_in_repo=0`, y esas líneas quedaron en `verificacion.txt`.
6. **`deploy/README.md:55-57`:** registra la consulta del 2026-12-10 con los cuatro valores, que coinciden con `catalogo.yaml:23-28`. `tests/despliegue.bats` está en verde y la consulta real a Coolify salió con exit 0.
7. **Los seis commits ajenos:** el plan v3 los saca del rango de esta revisión. El constructor no tocó ninguno de sus archivos: los dos commits de esta ronda cambian solo archivos de su lista.
8. **Fase roja de la Tarea 1:** está el bloque `rojo=1 exit=1`, con las tres pruebas que el plan esperaba en `not ok`.
9. **`scripts/estado-coolify.sh:73`:** se quitó `--arg id`.

**Pruebas en rojo antes del cambio:** `ensayo.bats` y `despliegue.bats` se corrieron primero en rojo, como pide el plan. El primer intento en rojo de `ensayo.bats` falló por un error de sintaxis en el propio test; luego se repitió y dio el rojo esperado, con 9 de 11 pruebas en `not ok`.

**Verificación final:** `bats tests/` pasa las 91 pruebas, y `gitleaks` (detector de secretos) no encuentra nada. `red-team-fuzzer` y `universal-pattern-detector` no reportan hallazgos altos ni medios.

**Seguridad:** el SQL del ensayo se pasa como argumento separado, así que no hay inyección. El `.env` del ensayo se crea con permisos 0600 y nunca se imprime. `estado-coolify.sh` no muestra el token. El ensayo usa Docker solo dentro de lo que permite el plan: su propio proyecto efímero, sin puertos publicados y sin conectarse a la red del host.

**Pendiente para el coordinador:** antes de fusionar, debe indicar qué plan autoriza los seis commits ajenos o moverlos a su propia rama.

VEREDICTO: APROBADO
