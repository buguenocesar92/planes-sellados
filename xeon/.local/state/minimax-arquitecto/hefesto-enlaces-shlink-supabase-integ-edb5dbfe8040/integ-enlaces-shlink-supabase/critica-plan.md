Revisé el plan contra el código real del kit: `compose.yaml`, `scripts/backup.py`, `scripts/restore_db.py`, `ops/*`, `sql/01-supabase-app.sql`, `scripts/coolify-check.sh` y `README.md`. No pude listar `.github/` porque el hook de entorno bloquea Glob sobre ese patrón. Tampoco pude comprobar que la rama `feature/integracion-ensayo-6dic` parta de `hefesto/main`, porque no tengo Bash.

## Objeciones

1. **El plan exige un `scripts/restore.py` que no existe; el kit trae `scripts/restore_db.py`.** El plan habla de `restore.py` (Tarea 2, líneas 116 y 128) y su chequeo busca `scripts/(backup|check_backup|restore)\.py` (línea 137). El implementador crearía un segundo restaurador paralelo, lo que contradice «no reescribir». Además, el `grep -c ≥3` pasa con solo mencionar `scripts/backup.py` tres veces.
   **Corrección:** fijar `scripts/restore_db.py` como el restaurador del contrato, con corrección mínima: añadir `--confirmar CONFIRMAR_RESTAURACION` y escribir `restore-report.json`. El chequeo debe ser tres `grep -q` separados: `scripts/backup\.py`, `scripts/check_backup\.py` y `scripts/restore_db\.py`.

2. **Bug real que el plan no detecta: base de destino distinta en `restore_db.py`.** `restore_db.py:15` comprueba que esté vacía la base `PGDATABASE=${DB_NAME}` (`compose.yaml:4`), pero `restore_db.py:24` restaura con `--dbname=postgres` fijo. Con `DB_NAME=mvp_x`, que es el despliegue Coolify documentado en `README.md:38-41`, se restaura en la base equivocada. Un ensayo con `DB_NAME` por defecto pasaría en verde igual.
   **Corrección:** el ensayo usa `DB_NAME=mvp_ensayo`. `restore_db.py:24` pasa a `--dbname=` con el valor de `PGDATABASE`, o simplemente sin `--dbname` (libpq toma `PGDATABASE`). Hay que añadir un test que falle antes del arreglo.

3. **El `.env` sale en claro en el respaldo, y el plan no dice qué hacer.** `backup.py:13` copia `.env` sin cifrar y `backup.py:15` lo incluye en el sha256. El contrato dice «el `.env` nunca sale en claro», y `check_backup.py` debe salir con 4 ante un secreto en claro. Pero el plan solo habla de age «si el kit usa age», y este kit no lo usa. El implementador no sabe si cifrar o excluir.
   **Corrección:** decidirlo en el plan. Hay dos opciones:
   - cifrar `.env` con `age -r "$BACKUP_AGE_RECIPIENT"` y guardar `.env.age`;
   - no copiar `.env` y dejar en el manifest solo los nombres de las variables.

   En cualquiera de los dos casos, el manifest debe añadir `software`, `base` y `status`, y hay que crear `scripts/check_backup.py` (hoy no existe). El ensayo debe afirmar que no hay ningún `.env` en claro dentro de `backups/`.

4. **El rol de base está mal descrito.** El plan dice «usa el rol que fija el compose del kit» (línea 126), pero el compose no fija ningún rol. Lo exigen `ops/preflight.sql:6` y `ops/check-config.php:44` (`shlink_app`). Además, `sql/01-supabase-app.sql:15-18` revoca permisos a `anon` y `authenticated`, roles que no existen en `postgres:17-alpine`, así que el script aborta. También fija la base `postgres` en las líneas 11 y 13.
   **Corrección:** en la base efímera, como superusuario:
   - crear los roles `anon` y `authenticated` (NOLOGIN);
   - crear la base `mvp_ensayo`;
   - aplicar `sql/01-supabase-app.sql` con `postgres` sustituido por `mvp_ensayo` sobre una copia temporal, sin tocar el original;
   - `ALTER ROLE shlink_app PASSWORD` con un valor aleatorio generado en el ensayo;
   - en el `.env` sintético, `POSTGRES_USERNAME=shlink_app`, `SUPABASE_DEDICATED_CONFIRMED=true` y `SUPABASE_DATA_API_DISABLED=true` (lo exige `preflight.sh:3-4`).

5. **No se dice cómo llegan los servicios del kit a la base efímera.** `backup.py:5` y `restore_db.py:11` invocan `docker compose` sin `-f` ni `-p`. El proyecto toma el nombre del directorio y la red por defecto es `<proyecto>_default`. Con `verify-full`, el SAN debe coincidir con `POSTGRES_HOST`.
   **Corrección:**
   - copiar el kit en `$(mktemp -d)/ensayo-enlaces-$$`, de modo que el nombre del proyecto sea único;
   - exportar `COMPOSE_PROJECT_NAME=ensayo-enlaces-$$`;
   - definir la base en un `compose.ensayo.yaml` dentro de la copia, activado con `COMPOSE_FILE=compose.yaml:compose.ensayo.yaml` (que `docker compose` sí respeta);
   - o, alternativamente, conectar el contenedor efímero a `ensayo-enlaces-$$_default` con alias `db-ensayo`.

   Además: SAN `DNS:db-ensayo`, `POSTGRES_HOST=db-ensayo`, `DB_SSLMODE=verify-full`, y la CA copiada a `certs/ca.crt` de la copia. El `trap` hace `docker compose down -v` del proyecto y borra el contenedor y la red.

6. **Falta decir qué servicios deben estar en marcha y cuáles parados.** `backup.py:7` exige que `app` esté corriendo, y `app` necesita `build` del `Dockerfile` (derivado de `shlinkio/shlink:5.1.7`) y que `preflight` pase. `restore_db.py:12-14` exige `app` parado. El plan lo deja en «los que el kit exija».
   **Corrección:** fijarlo:
   - `docker compose up -d --build --wait app` antes del respaldo;
   - `docker compose stop app` (o `down` sin `-v`) antes de restaurar.

   Y avisar que el build etiqueta la imagen global `hefesto-enlaces:5.1.7` (`compose.yaml:26`). Para no pisar la imagen de otra sesión, usar `image` sobrescrito en `compose.ensayo.yaml` (`hefesto-enlaces:ensayo-$$`) y borrarla en el `trap`.

7. **«Borra la tabla» no alcanza.** `restore_db.py:16` rechaza la restauración si queda cualquier tabla en `public`, y Shlink crea varias tablas con sus migraciones. Borrar una sola tabla hace fallar la restauración por diseño.
   **Corrección:** fijar la tabla testigo en `public.short_urls` y sembrarla con `docker compose exec -T app shlink short-url:create --custom-slug=ensayo-$$ https://example.invalid/`. Luego, como superusuario, `DROP OWNED BY shlink_app` en `mvp_ensayo`. `tables_after_drop` cuenta todas las tablas de `pg_tables WHERE schemaname='public'` y `restored_rows` cuenta `short_urls WHERE short_code='ensayo-$$'`.

8. **`restored_files` no aplica.** El kit no tiene volúmenes con nombre: solo los binds `./certs` y `./ops`. El plan pide «1 archivo por volumen» e imprimir `restored_files=<n> (<volúmenes>)` sin decir qué hacer cuando no hay ninguno.
   **Corrección:** declararlo explícitamente: «sin volúmenes de datos; imprimir `restored_files=0 (sin volúmenes)`». La cabecera del ensayo debe recordar que `certs/ca.crt` se guarda fuera del respaldo, como dice `backup.py:19`.

9. **La verificación de la Tarea 2 no comprueba la salida.** `verificar.sh` solo registra el código de salida, así que «la salida contiene `seeded_rows=1`…» no se verifica.
   **Corrección:** el comando debe ser:
   `bash -o pipefail -c '/home/cesar/bin/carga-segura ensayo-hefesto-enlaces-shlink-supabase -- bash tests/ensayo-restauracion.sh | tee /tmp/ensayo-$$.out && grep -qx seeded_rows=1 /tmp/ensayo-$$.out && grep -qx tables_after_drop=0 /tmp/ensayo-$$.out && grep -qx restored_rows=1 /tmp/ensayo-$$.out'`

10. **El `TMP_ENV` de la Tarea 1 está fuera del comando registrado.** `TMP_ENV` se define en prosa, pero el comando entre comillas simples que recibe `verificar.sh` no lo crea.
    **Corrección:** el comando completo dentro de la cadena:
    `TMP_ENV=$(mktemp) && sed -E 's/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc`

    Comprobar además que `--env-file` interpola dentro del `include` (forma A). Si no lo hace, usar `include: - path: ../compose.yaml` con `env_file`, o pasar a la forma B.

11. **El render de la CI (Tarea 4) fallará.** «render de `deploy/compose.yaml` con `deploy/.env.example`» con los valores vacíos rompe todas las `${VAR:?}` (`compose.yaml:2,5,6,45,48`). Además, el kit ya tiene su propio validador, `scripts/coolify-check.sh` y `scripts/test-coolify-check-binds.sh`, y el plan no lo incluye en la CI. Por último, «no toques el job `trivy`» se refiere a algo que, según el diagnóstico, no existe.
    **Corrección:**
    - en la CI, usar la misma sustitución `__PLACEHOLDER__` del punto 10;
    - añadir los pasos `bash scripts/coolify-check.sh` y `bash scripts/test-coolify-check-binds.sh`;
    - al copiar el workflow de gokapi, eliminar los pasos específicos de gokapi y decirlo en el plan.

12. **El test del catálogo pasa aunque el catálogo esté mal.** Las claves `'licencia'`, `'estado:'` y `'url:'` coinciden en cualquier parte del archivo.
    **Corrección:** comprobar `grep -qE '^[[:space:]]+estado: no-desplegado$'`, `grep -qE '^[[:space:]]+ensayo: tests/ensayo-restauracion\.sh$'` y `grep -qE 'ensayo_resultado: ".*restored_rows=1.*2026-12-06"'`. Y exigir `licencia` como clave con valor no vacío o `NO VERIFICADO`, para Shlink 5.1.7 y para shlink-web-client 4.8.1 (`compose.yaml:74`).

13. **El diagnóstico se midió sobre otra rama.** Se midió «sobre `hefesto/main`», pero el worktree está en `feature/integracion-ensayo-6dic`, con HEAD `b2249db`.
    **Corrección:** como paso 0, `git merge-base --is-ancestor hefesto/main HEAD || exit 1`, y volver a medir la lista de archivos (incluida `.github/workflows/`) antes de la Tarea 1.

CRITICA: OBJECIONES
