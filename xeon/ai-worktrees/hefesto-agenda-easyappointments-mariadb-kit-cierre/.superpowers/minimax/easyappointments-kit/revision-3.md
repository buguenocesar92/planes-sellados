Encontré estos cambios necesarios:

1. `scripts/backup.py:31-39`, `catalogo.yaml:50-71`: el plan exige respaldar también `deploy/`, pero el backup lo excluye y la documentación lo declara pendiente. Añadir `deploy/` a los artefactos hasheados, actualizar catálogo/docs y cubrirlo con tests.

2. `scripts/estado-coolify.sh:70-71,147-164`: solo consulta `applications`, aunque el plan exige también `databases`, `projects` y `resources`; el catálogo afirma datos que el script no verifica. Consultar esos endpoints en modo lectura, validar sus respuestas y probarlo con fixtures.

3. `scripts/estado-coolify.sh:102-104`: `COOLIFY_URL` y `BUSQUEDA` se incorporan sin escapar al comando remoto de `ssh`; contienen una inyección de shell posible. Escapar ambos argumentos con `printf '%q'` o pasarlos por un canal estructurado, y añadir un test con metacaracteres.

4. `scripts/restore.py:164-170`: fallos de manifiesto/checksum y el rechazo por `app` activa ocurren fuera del bloque que audita abortos; no dejan `resultado=abortado`, incumpliendo la regla 12. Auditar todos los abortos de una restauración confirmada y añadir tests para esos caminos.

5. `tests/backup_restore.bats:113-188`, `tests/stubs/docker:84-122`: los tests de destino ocupado/base no vacía solo comprueban código 5 y ausencia del informe; no prueban que no se ejecuten el import SQL ni la extracción del tar. Instrumentar el stub y verificar que el destino permanece intacto.

6. `tests/backup_restore.bats:22-41`: no se verifica que el valor sensible de prueba esté ausente de stdout, stderr y logs, aunque ese es un criterio explícito. Capturar ambas salidas y revisar también `logs/restore.log` y el informe.

VEREDICTO: CAMBIOS
Encontré estos cambios necesarios:

1. `scripts/backup.py:31-39`, `catalogo.yaml:50-71`: el plan exige respaldar también `deploy/`, pero el backup lo excluye y la documentación lo declara pendiente. Añadir `deploy/` a los artefactos hasheados, actualizar catálogo/docs y cubrirlo con tests.

2. `scripts/estado-coolify.sh:70-71,147-164`: solo consulta `applications`, aunque el plan exige también `databases`, `projects` y `resources`; el catálogo afirma datos que el script no verifica. Consultar esos endpoints en modo lectura, validar sus respuestas y probarlo con fixtures.

3. `scripts/estado-coolify.sh:102-104`: `COOLIFY_URL` y `BUSQUEDA` se incorporan sin escapar al comando remoto de `ssh`; contienen una inyección de shell posible. Escapar ambos argumentos con `printf '%q'` o pasarlos por un canal estructurado, y añadir un test con metacaracteres.

4. `scripts/restore.py:164-170`: fallos de manifiesto/checksum y el rechazo por `app` activa ocurren fuera del bloque que audita abortos; no dejan `resultado=abortado`, incumpliendo la regla 12. Auditar todos los abortos de una restauración confirmada y añadir tests para esos caminos.

5. `tests/backup_restore.bats:113-188`, `tests/stubs/docker:84-122`: los tests de destino ocupado/base no vacía solo comprueban código 5 y ausencia del informe; no prueban que no se ejecuten el import SQL ni la extracción del tar. Instrumentar el stub y verificar que el destino permanece intacto.

6. `tests/backup_restore.bats:22-41`: no se verifica que el valor sensible de prueba esté ausente de stdout, stderr y logs, aunque ese es un criterio explícito. Capturar ambas salidas y revisar también `logs/restore.log` y el informe.

VEREDICTO: CAMBIOS
