Lo crítico: tal como está escrita, la Tarea 2 no se puede ejecutar contra este kit. Además, la Tarea 3 choca con el `catalogo.yaml` actual y la Tarea 4 permite cambiar la versión de gitleaks que ya usa la CI. Hay 12 objeciones.

1. **El ensayo de la Tarea 2 no puede funcionar sin una decisión que el plan no toma.** `scripts/kit.json:10-19` hace que `backup.py` exija `web`, `worker` y `redis` en marcha (`scripts/backup.py:73-78`). `web` y `worker` arrancan con `ops/start.sh:3`, que corre `preflight.rb --ready`. Ese preflight exige varias cosas:
   - `SUPABASE_DEDICATED_CONFIRMED=true` y `SUPABASE_DATA_API_DISABLED=true` (`ops/preflight.rb:2-3`).
   - El rol `chatwoot_app` (`:17`).
   - Las extensiones `pg_stat_statements pg_trgm pgcrypto plpgsql vector` (`:18-20`). La imagen `postgres:17-alpine` no trae `vector`.
   - Las tablas de Chatwoot ya migradas (`:31`), es decir, correr antes `prepare` → `db:chatwoot_prepare` (`ops/prepare.sh:4`).

   La frase «deja en marcha solo los servicios que el kit exige» deja al implementador sin criterio.
   **Corrección:** elegir y escribir una de estas dos opciones.
   - (a) **Ensayo real.** Imagen `pgvector/pgvector:pg17` fijada por digest. Inicialización que cree el rol `chatwoot_app` con contraseña sintética, las cinco extensiones y `GRANT USAGE, CREATE ON SCHEMA public`. `.env` sintético con `SUPABASE_*=true`. Luego `docker compose --profile setup run --rm prepare` y `up -d redis web worker`, esperando `healthy` (`start_period 180s`, `compose.yaml:73`). Hay que confirmar antes que cabe en el cupo de `carga-segura`.
   - (b) **Ensayo parcial.** Un `compose.override.yaml` solo dentro de la copia temporal, que cambie el `entrypoint` de `web` y `worker` a `sleep infinity` conservando imagen y volúmenes. La cabecera del script debe declararlo como límite: «no prueba el arranque de Chatwoot».

   En los dos casos hay que nombrar los archivos y comandos exactos.

2. **La red y el TLS de la base efímera no están definidos.** `dbtools` solo está en la red `default` (`compose.yaml:102`) y `web` en `default` y `backend`. El TLS es `verify-full` con la CA montada desde `./certs` (`compose.yaml:41,99,101`). Si la base corre en un «contenedor propio» suelto, no se alcanza por nombre y el SAN no coincide.
   **Corrección:** declarar la base como servicio `ensayo-db` en el override de la copia temporal, en la red `default`. Fijar `POSTGRES_HOST=ensayo-db` y generar el certificado de servidor con `subjectAltName=DNS:ensayo-db`. Escribir `ca.crt` en `certs/ca.crt` de la copia. La clave del servidor va fuera de `certs/` o con permisos `0600` y propietario `postgres`, porque si no Postgres no arranca con `ssl=on`.

3. **Los recursos no saldrían con el prefijo `ensayo-`.** `backup.py`, `restore.py` y `restore_db.py` invocan `docker compose` sin `-p` (`scripts/backup.py:34`, `scripts/restore.py:17`, `scripts/restore_db.py:33`). El nombre del proyecto saldría del directorio temporal, no de `ensayo-…-$$`, y los volúmenes `storage` y `redis` tomarían otro nombre.
   **Corrección:** exigir `export COMPOSE_PROJECT_NAME="ensayo-chatwoot-$$"` antes de cualquier llamada, y en el `trap`: `docker compose down -v --remove-orphans` sobre ese proyecto, más `rm -rf` de la copia temporal.

4. **«Borra la tabla» no basta: `restore_db.py` rechazaría la restauración.** El script exige que haya 0 tablas en `public` (`scripts/restore_db.py:108-112`). Con Chatwoot migrado hay cientos de tablas. Además omite el `SCHEMA public` del dump (`:116-118`), así que el esquema tiene que existir y ser escribible por `chatwoot_app`.
   **Corrección:**
   - Con la opción 1a: `DROP SCHEMA public CASCADE; CREATE SCHEMA public; GRANT USAGE, CREATE ON SCHEMA public TO chatwoot_app;` ejecutado como superusuario del contenedor efímero.
   - Con la opción 1b: borrar la única tabla testigo.

   `tables_after_drop` debe salir de `SELECT count(*) FROM pg_tables WHERE schemaname='public'`.

5. **Los volúmenes no quedan vacíos sin un paso explícito.** `restore.py:44-47` exige `/app/storage` y `/data` vacíos. Después del respaldo, `/data` de Redis contiene `dump.rdb` y lo que haya generado Chatwoot.
   **Corrección:** después de `backup.py` y antes de `restore.py`: `docker compose stop` y `docker compose rm -f web worker redis`, luego `docker volume rm "${COMPOSE_PROJECT_NAME}_storage" "${COMPOSE_PROJECT_NAME}_redis"`. Solo de ese proyecto.

6. **El criterio de aceptación de la Tarea 2 se puede falsear.** La verificación solo hace grep de `seeded_rows=1` y otras líneas; un `echo` fijo pasa. El conteo `grep -cE "scripts/(backup|check_backup|restore)\.py" ≥ 3` se satisface con comentarios. Además `restored_files` no se comprueba.
   **Corrección:**
   - Cada valor impreso debe venir de una consulta real: `psql -Atc` vía `dbtools` y `find … -type f | wc -l` dentro de los volúmenes. El valor se compara con lo esperado y si no coincide se sale con 1.
   - Comprobar también el contenido del archivo testigo con `sha256sum`.
   - Añadir a la verificación: `grep -q 'restored_files=2 (storage redis)'` sobre la salida.
   - En `restore.py` y `check_backup.py`, comprobar con `grep -E '^[^#]*python3 .*scripts/…'` que haya llamadas reales y no solo menciones.
   - Hacer que verificar.sh guarde la salida del ensayo en un archivo, porque si no ningún revisor ve las líneas.

7. **El nivel de shellcheck del plan es más laxo que el de la CI.** El plan verifica con `shellcheck -S warning` y la CI corre `shellcheck -S style -x` sobre `tests/*.sh` (`.github/workflows/ci.yml:19-20`). El ensayo puede pasar la verificación local y romper la CI.
   **Corrección:** verificar con `shellcheck -S style -x tests/ensayo-restauracion.sh`.

8. **La Tarea 3 contradice el catálogo actual.**
   - El test exige `'^receta:'`, pero el catálogo usa `recipe:` (`catalogo.yaml:26`). El test falla o empuja a duplicar la clave, cuando el propio plan prohíbe tocar claves.
   - El catálogo ya tiene `respaldo.ultimo_ensayo.resultado` (`:49-51`), y además afirma un ensayo que nunca se versionó.
   - Ya tiene `despliegue.coolify.verificado: true` con fecha y detalle (`:31-36`). El plan manda añadir otro `verificado` como string con un texto distinto, lo que deja dos fuentes contradictorias.

   **Corrección:**
   - En el test, `'^(receta|recipe):'`.
   - Sustituir el valor de `respaldo.ultimo_ensayo.resultado` por las líneas reales del ensayo y añadir `respaldo.ultimo_ensayo.script: tests/ensayo-restauracion.sh`, en vez de crear `ensayo_resultado`.
   - En el test, `'(ensayo_resultado|ultimo_ensayo):'`.
   - No tocar `despliegue`, porque ya cumple.

9. **`$TMP_ENV` no queda definido en la verificación de la Tarea 1.** La cadena entre comillas simples usa `"$TMP_ENV"` sin crearlo dentro del comando que ejecuta verificar.sh.
   **Corrección:** comando literal:
   `'set -e; TMP_ENV=$(mktemp); trap "rm -f $TMP_ENV" EXIT; sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$TMP_ENV"; bats tests/receta.bats; docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'`.

10. **La verificación final no corre la suite existente.** `tests/backup_restore.bats` y `tests/env_example.bats` existen y la CI corre `bats tests/` (`ci.yml:38`). Si se toca `backup.py` o `restore.py`, se puede romper `backup_restore.bats` sin que la verificación lo detecte.
    **Corrección:** cambiar la verificación final a `bats tests/ && python3 -m py_compile scripts/*.py`.

11. **La Tarea 4 permite cambiar la versión de gitleaks.** La CI ya tiene `permissions: contents: read`, shellcheck, el render de la receta, `bats tests/` y gitleaks v8.21.2 (`ci.yml:7-8,17-41`). Pedir «gitleaks 8.18.4» invita a bajar la versión o a duplicar el paso. Solo falta `bash -n`.
    **Corrección:** limitar la Tarea 4 a añadir `bash -n` sobre `tests/*.sh` y escribir «no cambiar la versión de gitleaks». Para la verificación local, comprobar `command -v gitleaks`. Si no existe, usar la misma imagen de la CI solo si hay `## Docker permitido` para esto, que hoy no lo cubre.

12. **El `.env` sintético no cubre el contrato de `check-env.py`.** `kit.json:97-114` declara también `DB_HOST`, `DB_PASSWORD` y una longitud mínima de 32 para los secretos.
    **Corrección:** generar todas las `env_requeridas` con `openssl rand -hex 32`, `POSTGRES_USERNAME=chatwoot_app` y `CHAT_HOST=ensayo.invalid`, y no imprimir nunca el `.env`.

CRITICA: OBJECIONES
