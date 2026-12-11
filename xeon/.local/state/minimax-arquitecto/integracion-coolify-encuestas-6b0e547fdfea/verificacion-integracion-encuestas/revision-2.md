## Revisión ronda 2: `verificacion-integracion-encuestas`

Los cinco ítems de la revisión 1 quedaron resueltos. La tarea final pasó en verde a las 7:13 y a las 7:18, las tareas 3 y 4 tienen su verificación en verde, y los dos escáneres salieron con código 0. Las tareas 1 y 2 tienen salida real coherente con el diff: `ENSAYO OK`, `ENSAYO REAL OK`, `restored_rows=1`, 59 tablas y 52 archivos. El arreglo de la Enmienda 1 está implementado y tiene sus dos tests en el stub.

Hay problemas nuevos:

1. **`.gitleaks.toml:6-7,13-15` y commit `0fb52aa`**
   - **Commit sin verificar.** El commit es de las 12:56. Todas las verificaciones de `verificacion.txt` terminan a las 7:18, así que ni `gitleaks` ni la tarea final se corrieron con esta configuración.
   - **El comentario promete algo que la configuración no hace.** Dice que la excepción está «acotada a un commit y a un archivo exacto». En la `[allowlist]` global de gitleaks 8.18, `commits` y `paths` funcionan por separado: cualquiera de los dos basta para eximir. Por eso `paths = ['^scripts/coolify-check\.sh$']` le apaga el escáner a ese archivo en todo el historial, también en commits futuros.
   - **El mensaje del commit no coincide con el diff.** Habla de quitar una exención por ruta de `.env.example` y `*.example.*`, pero esa exención no existe en la base `32094ed`.
   - **Corrección:**
     - Eliminar el bloque `paths` y dejar solo `commits = ['a81d63921a7eaf33db9346f21b7704ffaaea5163']`.
     - Corregir el comentario para que diga eso.
     - Volver a correr con `verificar.sh final` el comando de la Tarea 4 y los dos escáneres, y anexar la salida.

2. **`tests/ensayo-imagen-real.sh:40`: Docker fuera del alcance autorizado.** `PROYECTO="ensayo-real-encuestas-$$"` crea proyecto, red y volúmenes con el prefijo `ensayo-real-encuestas-`. La sección `## Docker permitido` del plan solo autoriza el prefijo `ensayo-encuestas-`.
   - **Corrección:** `PROYECTO="ensayo-encuestas-real-$$"`. Por coherencia, también el `mktemp` de la línea 39: `ensayo-encuestas-real-XXXXXX`.
   - Después hay que volver a correr `bash tests/ensayo-imagen-real.sh` con `verificar.sh 2`.

3. **`scripts/restore.py:73-75`: la línea base puede salir de una imagen descargada.** El `docker run --rm --entrypoint find <imagen> …` no lleva `--pull never`. Si la imagen no está en local, Docker intenta descargarla de un registro. En ese caso la línea base sale de una imagen ajena, lo que puede volver permisivo el control. Además contradice el propio docstring: «imagen no disponible en local ⇒ exigencia estricta».
   - **Corrección en `restore.py`:** agregar `"--pull", "never"` antes de `"--entrypoint"`.
   - **Corrección en `tests/ensayo-imagen-real.sh:159`:** lo mismo.
   - **Corrección en `tests/stubs/docker:26`:** agregar `--pull` a la lista de opciones que consumen argumento (`shift 2`).

4. **`scripts/restore.py:74` y `:105-107`: la comparación solo mira el primer nivel.** Ambos `find` usan `-mindepth 1 -maxdepth 1`. Un destino que tenga un directorio de la línea base (`upload/plugins`, `upload/surveys`) con archivos de otra instancia adentro pasa el control. Eso no cumple la Enmienda 1, que pide rechazar «cuando el destino tiene algo ADEMÁS de esa línea base».
   - **Corrección:**
     - Quitar `-maxdepth 1` en los dos `find` de `restore.py`, para comparar el listado recursivo.
     - Hacer lo mismo en `tests/ensayo-imagen-real.sh:159-162`.
     - Agregar en `tests/backup_restore.bats` el caso `STUB_FIND_BASELINE="plugins"` y `STUB_FIND_OUTPUT=$'plugins\nplugins/ajeno.php'`, que debe terminar con status 5 y sin `restore-report.json`.

5. **`catalogo.yaml:53-58`: la evidencia de Coolify no está respaldada.**
   - La Tarea 3 exige dejar la respuesta HTTP real de `http://10.77.0.1:8000/api/v1/projects`. No aparece en `verificacion.txt` ni en el repo.
   - El catálogo dice que la consulta se hizo con un token en `~/.config/coolify/token`. Eso contradice el diagnóstico del plan, que dice que no hay token y que la API responde 401.
   - **Falta un dato para decidir:** la evidencia de esa consulta.
   - **Corrección:**
     - Registrar con `verificar.sh 3` un comando que imprima solo el código HTTP y los conteos, nunca el token. Por ejemplo, `curl -s -o /dev/null -w '%{http_code}'` contra ese endpoint, más la consulta de aplicaciones y servicios del proyecto si responde 200.
     - Si responde 401, reescribir `evidencia` con ese motivo y con «último dato verificable: 2026-12-06», como manda el plan.

6. **`tests/catalogo.bats:39-40`: el test no mide la evidencia.** «Verificado con una fecha y con un motivo» mide el largo de todo el bloque `despliegue:`…`respaldo:`, no el campo `evidencia`. Pasa aunque `evidencia` esté vacía.
   - **Corrección:** extraer solo el bloque `evidencia:`, desde esa línea hasta la siguiente clave del mismo nivel. Exigir que no esté vacío y que mencione `Coolify` y, o bien un código HTTP (`401`), o bien el conteo verificado (`0 aplicaciones`).

VEREDICTO: CAMBIOS
