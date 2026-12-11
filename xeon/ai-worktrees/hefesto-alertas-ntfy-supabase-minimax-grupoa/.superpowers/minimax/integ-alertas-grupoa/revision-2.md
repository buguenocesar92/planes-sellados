1. `scripts/restore.py:159-161`: `--dry-run` termina antes de validar el hash de `files.tar.gz`; acepta respaldos alterados o sin hash. Corrección: validar `files_sha256` antes del retorno de simulación y añadir esos casos al test.

2. `scripts/restore.py:165-176`: la validación de destino solo ocurre si existe `files.tar.gz`; un respaldo sin adjuntos puede restaurar la base con la app activa o el volumen ocupado. Además, `--directo` omite siempre la validación del volumen. Corrección: validar app detenida y volumen vacío antes de restaurar la base en todos los modos, o fallar cerrado si el modo directo no puede inspeccionarlo.

3. `scripts/restore.py:195-207`: el informe escribe `archivos` como cadena (`"omitidos"`), pero el contrato exige `archivos.estado`, especialmente `estado: omitido` para resultado `parcial`. Corrección: usar una estructura como `{"estado": "omitido"}` y probar el esquema completo.

4. `scripts/restore.py:182-212`, `scripts/restore_db.py:154`, `scripts/restore_files.py:82`: una restauración completa genera varias líneas de auditoría porque los especialistas y el punto de entrada auditan por separado. El contrato exige una sola línea por operación. Corrección: dejar la auditoría únicamente en `restore.py`, con todos los campos requeridos.

5. `scripts/restore.py:153-190,220-233`: los errores devueltos por `check_backup.py`, `restore_db.py`, `restore_files.py` o Docker retornan sin registrar `resultado=error`; el manejador de excepciones tampoco usa el formato completo y concatena `str(exc)` en stderr. Corrección: centralizar todos los fallos, registrar una única línea completa de error y mostrar mensajes genéricos sin datos potencialmente sensibles.

6. `scripts/restore.py:211-212`: `origen` se inserta sin escapar en la auditoría; una ruta con saltos de línea permite inyección de registros y rompe la garantía de una línea única. Corrección: serializar o escapar controles antes de escribir el campo.

7. `tests/ensayo-restauracion.sh:191-192`: el ensayo ejecuta `check_backup.py` sin `--software hefesto-alertas`, incumpliendo el comando exigido por el plan. Corrección exacta: añadir `--software hefesto-alertas`.

8. `tests/restore.bats:111-166`: los tests no prueban `--dry-run` con adjuntos corruptos/sin hash, destino ocupado antes de tocar la base, estructura de `restore-report.json`, auditoría única/error ni restauración parcial. Corrección: añadir casos que verifiquen esos comportamientos y no solo códigos de salida.

9. `deploy/README.md:21-50`: se modificó un archivo no incluido entre los archivos autorizados por las tareas del plan. Corrección: revertir este cambio o justificarlo explícitamente incorporándolo al alcance sellado.

VEREDICTO: CAMBIOS
1. `scripts/restore.py:159-161`: `--dry-run` termina antes de validar el hash de `files.tar.gz`; acepta respaldos alterados o sin hash. Corrección: validar `files_sha256` antes del retorno de simulación y añadir esos casos al test.

2. `scripts/restore.py:165-176`: la validación de destino solo ocurre si existe `files.tar.gz`; un respaldo sin adjuntos puede restaurar la base con la app activa o el volumen ocupado. Además, `--directo` omite siempre la validación del volumen. Corrección: validar app detenida y volumen vacío antes de restaurar la base en todos los modos, o fallar cerrado si el modo directo no puede inspeccionarlo.

3. `scripts/restore.py:195-207`: el informe escribe `archivos` como cadena (`"omitidos"`), pero el contrato exige `archivos.estado`, especialmente `estado: omitido` para resultado `parcial`. Corrección: usar una estructura como `{"estado": "omitido"}` y probar el esquema completo.

4. `scripts/restore.py:182-212`, `scripts/restore_db.py:154`, `scripts/restore_files.py:82`: una restauración completa genera varias líneas de auditoría porque los especialistas y el punto de entrada auditan por separado. El contrato exige una sola línea por operación. Corrección: dejar la auditoría únicamente en `restore.py`, con todos los campos requeridos.

5. `scripts/restore.py:153-190,220-233`: los errores devueltos por `check_backup.py`, `restore_db.py`, `restore_files.py` o Docker retornan sin registrar `resultado=error`; el manejador de excepciones tampoco usa el formato completo y concatena `str(exc)` en stderr. Corrección: centralizar todos los fallos, registrar una única línea completa de error y mostrar mensajes genéricos sin datos potencialmente sensibles.

6. `scripts/restore.py:211-212`: `origen` se inserta sin escapar en la auditoría; una ruta con saltos de línea permite inyección de registros y rompe la garantía de una línea única. Corrección: serializar o escapar controles antes de escribir el campo.

7. `tests/ensayo-restauracion.sh:191-192`: el ensayo ejecuta `check_backup.py` sin `--software hefesto-alertas`, incumpliendo el comando exigido por el plan. Corrección exacta: añadir `--software hefesto-alertas`.

8. `tests/restore.bats:111-166`: los tests no prueban `--dry-run` con adjuntos corruptos/sin hash, destino ocupado antes de tocar la base, estructura de `restore-report.json`, auditoría única/error ni restauración parcial. Corrección: añadir casos que verifiquen esos comportamientos y no solo códigos de salida.

9. `deploy/README.md:21-50`: se modificó un archivo no incluido entre los archivos autorizados por las tareas del plan. Corrección: revertir este cambio o justificarlo explícitamente incorporándolo al alcance sellado.

VEREDICTO: CAMBIOS
