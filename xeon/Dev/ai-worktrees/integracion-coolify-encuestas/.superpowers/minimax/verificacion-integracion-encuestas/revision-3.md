## Revisión ronda 3: `verificacion-integracion-encuestas`

Los seis ítems de la revisión 2 están corregidos. Lo comprobé contra el diff incremental y contra `verificacion.txt`, no solo contra los mensajes de commit.

1. **`.gitleaks.toml`**: corregido.
   - Se quitó el bloque `paths` y la excepción queda solo por el commit exacto `a81d639…`. El comentario ahora dice eso.
   - Después de los commits del 2026-12-10 se volvieron a correr el comando final, `red-team-fuzzer` y `universal-pattern-detector`, con salida 0 en los tres. gitleaks escaneó 34 commits y no encontró fugas. El detector solo dejó dos avisos de nivel bajo de complejidad en `restore.py:83`, que no bloquean.
   - El mensaje equivocado de `0fb52aa` sigue en el historial. Corregirlo exige reescribir historia, y el commit `13b0e47` ya deja constancia del arreglo. Lo acepto.
2. **Prefijo Docker**: corregido. `tests/ensayo-imagen-real.sh:39-40` usa `ensayo-encuestas-real-`, que entra en el prefijo autorizado `ensayo-encuestas-`. El ensayo volvió a correr con `verificar.sh 2`:
   - El primer intento falló por el orden de `comm` según el idioma del sistema. Lo corrige `bbbc171` con `LC_ALL=C`.
   - El segundo terminó con `ENSAYO REAL OK`, `restored_rows=1`, `restored_tables=59` y `restored_files=52`.
3. **`--pull never`**: corregido en los tres lugares: `restore.py:73`, `ensayo-imagen-real.sh:166` y el stub (`tests/stubs/docker:26`). Si la imagen no está en local, Docker devuelve un código distinto de 0, la función entrega `None` (`restore.py:78-79`) y se aplica la exigencia estricta (volumen vacío), como dice la docstring.
4. **Comparación recursiva**: corregida.
   - Se quitó `-maxdepth 1` en `restore.py:74,107` y en el ensayo.
   - El caso nuevo de `backup_restore.bats:174-188` se vio fallar antes del arreglo (`rojo=1`, el `status -eq 5` falló) y pasar después.
   - El stub ahora respeta `-maxdepth 1`. Sin eso, el test no habría detectado el defecto.
5. **Evidencia de Coolify**: respaldada. `verificar.sh 3` registró `token_presente=si` y `http_code=200`, y luego los conteos: 2 proyectos, 0 aplicaciones, 1 servicio y 0 bases de datos. El valor del token no aparece en la salida.
   - `catalogo.yaml:51-59` coincide con esos datos y trae `verificado_el: 2026-12-10`.
   - El diagnóstico del plan suponía que no había token y que la API respondía 401. La evidencia real lo desmiente, y el plan exige registrar el motivo real.
6. **`tests/catalogo.bats:39-43`**: corregido.
   - Ahora el test extrae solo el bloque `evidencia:`, hasta la siguiente clave con 0 a 2 espacios de sangría. Las líneas de la evidencia llevan 4, así que no lo cortan.
   - Exige que no esté vacío, que mencione Coolify y que traiga un código HTTP o un conteo de aplicaciones.
   - Si `evidencia` quedara vacía, el bloque termina en `respaldo:` y el test falla.

Además, la Tarea 1 volvió a correr hoy con `ENSAYO OK`, y la suite completa tiene 40 tests en verde. El working tree está limpio.

**Observación que no bloquea:** `tests/ensayo-imagen-real.sh:136` también perdió el `-maxdepth 1` en `find backups -mindepth 1 -type d`, y nadie lo pidió. Hoy no cambia nada, porque `backup.py:43-45` crea carpetas de respaldo planas, sin subdirectorios. Pero si algún día aparecen subdirectorios, `tail -n 1` podría elegir uno de ellos en vez de la carpeta del respaldo. Conviene devolverle el `-maxdepth 1` en una próxima pasada.

VEREDICTO: APROBADO
