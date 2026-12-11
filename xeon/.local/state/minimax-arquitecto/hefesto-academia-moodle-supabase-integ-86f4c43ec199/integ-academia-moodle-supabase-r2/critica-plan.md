Revisé el plan contra el código real del kit: `compose.yaml`, `scripts/backup.py`, `scripts/restore_db.py`, `scripts/restore_files.py`, `scripts/kit.json`, `sql/01-supabase.sql`, `Dockerfile`, los tests `tests/*.bats` y `tests/ayudante.bash`. Los diffs propuestos coinciden con las líneas citadas:

- `restore_db.py:108,111,116,126`
- `kit.json:39`
- `compose.yaml:55` frente a `compose.yaml:14`
- `sql/01-supabase.sql:6,17,18`
- `Dockerfile:9`

Los tres tests nuevos de la Tarea 2 fallan hoy por aserción, y el rojo exige justo esos tres. Las objeciones que quedan están en el ensayo, que se especifica en prosa y no en código.

1. **El ensayo no dice desde qué directorio se ejecutan los scripts, y eso puede exponer el `.env` real.** `backup.py:26-27`, `restore_db.py:26-27` y `restore_files.py:21-22` toman la raíz como la carpeta padre del propio script (`ROOT`) y hacen `os.chdir(ROOT)`. Además, `backup.py:66` lee `ROOT/.env` y `backup.py:111` lo cifra dentro del respaldo. Si el ensayo llama `python3 scripts/backup.py` desde el repo, usa el `.env` del repo, que puede ser real, y deja `backups/`, `logs/` y `restore-report.json` dentro del repo. Además, `COMPOSE_PROJECT_NAME=ensayo-academia-$$`, escrito sin `export`, no llega a los `docker compose` que lanzan los scripts por `subprocess`.
   **Corrección:** el ensayo hace `cd "$TMP/kit"` y llama solo `python3 "$TMP/kit/scripts/<x>.py"`. Hace `export COMPOSE_PROJECT_NAME=ensayo-academia-$$` y `unset COMPOSE_FILE COMPOSE_PROFILES`, para que se cargue el `compose.override.yaml` de la copia. En la verificación 2, añadir `grep -qE '^[^#]*export COMPOSE_PROJECT_NAME=ensayo-academia-' tests/ensayo-restauracion.sh` y `grep -qE '^[^#]*cd "\$' tests/ensayo-restauracion.sh`. Al final del ensayo, comprobar `test ! -e "$REPO/backups" -o "$(find "$REPO/backups" -newer "$0" | wc -l)" -eq 0` (que no apareció nada nuevo en `backups/` del repo).

2. **`$$` en el override: Compose lo convierte en un `$` literal.** Compose interpola `$$` como un `$`. Si el override se escribe con un heredoc entre comillas (`<<'EOF'`) o se copia de una plantilla, queda `image: ensayo-academia-web-$:5.3`, que es inválido o choca con otro ensayo. El `trap` (`docker image rm ensayo-academia-web-$$:5.3`) borraría además una etiqueta distinta.
   **Corrección:** fijar `ID=$$` al inicio del script y generar el override con un heredoc sin comillas usando `${ID}`. Comprobar con `docker compose config --images | grep -qx "ensayo-academia-web-${ID}:5.3"` antes del build.

3. **Postgres puede negarse a arrancar con TLS.** El script corre con `umask 077`, así que la clave del servidor queda con dueño del UID del host. El postgres de la imagen alpine corre como `postgres` (uid 70) y rechaza `ssl_key_file` si no le pertenece a él o a root con modo 0600/0640, o directamente no puede leer el directorio 0700. El plan solo dice «`ssl=on` con ese certificado».
   **Corrección:** montar el material TLS en `/tls:ro`. Arrancar `pgensayo` con `entrypoint: ["sh","-c","install -o postgres -g postgres -m 0600 /tls/server.key /var/lib/postgresql/server.key && install -o postgres -g postgres -m 0644 /tls/server.crt /var/lib/postgresql/server.crt && exec docker-entrypoint.sh postgres -c ssl=on -c ssl_cert_file=/var/lib/postgresql/server.crt -c ssl_key_file=/var/lib/postgresql/server.key"]`, o un equivalente explícito en el plan.

4. **Las claves privadas de la CA y del servidor pueden terminar montadas en `web` y `dbtools`.** `compose.yaml:22,58` monta `./certs` completo en esos dos servicios. El plan solo dice dónde va `supabase-ca.crt`.
   **Corrección:** las claves privadas (`ca.key`, `server.key`) y `server.crt` van en `$TMP/tls/`, fuera de `certs/`. En `certs/` de la copia solo queda `supabase-ca.crt`.

5. **La clave age está condicionada a la herramienta equivocada.** `backup.py:104-110` sale con código 5 si `AGE_RECIPIENTE` está definido y no existe el binario `age`. El plan condiciona la clave a `age-keygen`, y el Diagnóstico solo lista `age-keygen`, no `age`.
   **Corrección:** exportar `AGE_RECIPIENTE` solo si `command -v age && command -v age-keygen`; si no, `unset AGE_RECIPIENTE`. La clave privada va en `$TMP` con 0600 y nunca se imprime.

6. **La verificación de la Tarea 3 no muestra nada si bats falla.** Con `out=$(bats tests/receta.bats) && printf ...`, un fallo corta la cadena antes del `printf`, y `verificacion.txt` queda sin evidencia. La Tarea 1 ya corrigió este mismo problema.
   **Corrección:** `head -1 LICENSE | grep -qx "MIT License" && { out=$(bats tests/receta.bats 2>&1); printf "%s\n" "$out"; } && test "$(grep -c "^ok " <<<"$out")" -eq 5 && ! grep -q "^not ok" <<<"$out"`.

7. **Imprecisión sobre `$RAIZ`.** El plan dice que `$RAIZ` lo define el `setup` del archivo, pero `setup()` (`tests/backup_restore.bats:7-11`) no lo define: viene de `tests/ayudante.bash:7`, que se carga con `load ayudante`. Funciona igual, pero un implementador literal podría añadir un `RAIZ=` en `setup`.
   **Corrección:** cambiar la nota por «`$RAIZ` lo exporta `tests/ayudante.bash:7` (`load ayudante`); no redefinirlo».

8. **El `sed` que inyecta la clave del ensayo la deja en argv.** Hacer `sed "s/REEMPLAZAR_PASSWORD_LARGO_UNICO/$PASS/"` la pone en la línea de comandos, visible en `/proc` durante la ejecución. Eso contradice «ninguna contraseña en argv».
   **Corrección:** hacer el reemplazo con `python3 -c` leyendo la clave de una variable de entorno (`os.environ`), o con `sed -f` usando un script 0600 en `$TMP`.

CRITICA: OBJECIONES
