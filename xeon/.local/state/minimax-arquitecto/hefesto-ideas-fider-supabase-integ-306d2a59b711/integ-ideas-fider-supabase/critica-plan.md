Contrasté el plan con `compose.yaml`, `scripts/backup.py`, `scripts/restore_db.py`, `ops/*.sh|sql`, `sql/01-supabase-app.sql`, `.gitignore` y `README.md` del worktree. Encontré 14 objeciones.

1. **`scripts/restore.py` y `scripts/check_backup.py` no existen; existe `scripts/restore_db.py`.** El Diagnóstico (plan.md:28) marca restore.py como FALTA. Aun así, la Tarea 2 (plan.md:111) dice tocar los scripts «solo si un defecto real impide el contrato». Su verificación (plan.md:132) exige además ≥3 coincidencias de `scripts/(backup|check_backup|restore)\.py`, y `restore_db.py` no cumple esa expresión. El implementador no sabe si debe crear, renombrar o envolver.
   **Corrección:** decirlo de forma explícita. Crear `scripts/check_backup.py` (salidas 0/1/2/4) y `scripts/restore.py` como envoltorio delgado de `restore_db.py`, o renombrar este último y actualizar `docs/` y `README.md`. En cualquier caso, `restore.py` debe exigir `--confirmar CONFIRMAR_RESTAURACION`, exigir destino vacío y dejar `restore-report.json`.

2. **El contrato contradice lo que hace `backup.py`, y el plan no decide cómo resolverlo.**
   - `scripts/backup.py:11` copia `.env` en claro dentro del respaldo y solo avisa «cifrar antes de transferir». Eso viola «el `.env` nunca sale en claro» (plan.md:114). El kit no usa age y el plan solo dice «si el kit usa age».
   - El manifest usa `product` y `version` y no trae `base` ni `software` (`backup.py:15`). `restore_db.py:8-9` valida justamente `product`. Cambiar las claves rompe la restauración.
   **Corrección:** fijar el formato. Por ejemplo: `.env` cifrado con `age -r $AGE_RECIPIENT` y, si falta el destinatario, abortar. Añadir `software`, `base` y `sha256`, conservando `product` y `version` por compatibilidad con `restore_db.py`. Y nombrar el código de salida 4 de `check_backup.py` para el caso de un `.env` en claro.

3. **Hay un defecto real que el plan no menciona: la restauración escribe en otra base.** `restore_db.py:16` comprueba que `public` esté vacío usando `PGDATABASE`, que es `DB_NAME`. Pero `restore_db.py:25` restaura con `--dbname=postgres` fijo. En Coolify, `DB_NAME=mvp_<slug>` (README.md:23), así que la restauración cae en otra base mientras la comprobación de vacío mira la correcta.
   **Corrección:** quitar `--dbname=postgres` para que use `PGDATABASE`. Además, el ensayo debe usar `DB_NAME=ensayo_ideas`, distinto de `postgres`, para que este defecto rompa el ensayo.

4. **Una base efímera `postgres:17-alpine` no pasa el SQL del kit.**
   - `sql/01-supabase-app.sql:15-18` hace `REVOKE` sobre los roles `anon` y `authenticated`, que no existen en un Postgres normal.
   - `sql/01-supabase-app.sql:11,13` fija la base `postgres`.
   - `preflight.sql:4-13` exige `pg_trgm` en el esquema `extensions`, el rol `fider_app` y `CREATE` sobre `public`. Sin ese permiso, `pg_restore` como `fider_app` falla en PG17.
   **Corrección:** listar el arranque exacto del ensayo, ejecutado como superusuario del contenedor: crear los roles `anon` y `authenticated` NOLOGIN, la base `$DB_NAME` y aplicar `sql/01-supabase-app.sql` con `postgres` sustituido por `$DB_NAME` vía `sed` en la copia temporal. Luego `ALTER ROLE fider_app PASSWORD` con una clave hexadecimal; `start.sh:6` exige hexadecimal.

5. **«Borra la tabla» (plan.md:125) deja `tables_after_drop≠0`.** `restore_db.py:17` exige 0 tablas en `public`. Si el esquema viene de `fider migrate`, hay decenas de tablas. A la vez, `restore_db.py:21` omite la entrada que crea el esquema `public`, así que el esquema tiene que seguir existiendo.
   **Corrección:** «borra todas las tablas de `public` sin borrar el esquema» (por ejemplo, `DROP OWNED BY fider_app` como superusuario y luego volver a dar los permisos, o un `DO` que haga `DROP TABLE ... CASCADE` sobre `pg_tables`). Después, `tables_after_drop` = `count(*)` de `pg_tables` con `schemaname='public'`.

6. **La regla de base sintética no aplica a este kit.** Fider crea su esquema sin asistente: `ops/start.sh:19` ejecuta `./fider migrate`.
   **Corrección:** el ensayo corre `docker compose run --rm --no-deps --entrypoint /app/fider app migrate`. Con eso la fila testigo va en una tabla real, por ejemplo `tenants`. Así se prueba que el esquema real de Fider se restaura. Si no, declarar el límite en la cabecera.

7. **La red y los nombres de Compose no están resueltos.**
   - `backup.py` y `restore_db.py` ejecutan `docker compose` sin `-f` ni `-p` desde la raíz de la copia temporal. El proyecto tomará el nombre del directorio temporal, no `ensayo-…-$$`, y `dbtools` no llegará a un contenedor de base lanzado con `docker run` en otra red.
   **Corrección:** `export COMPOSE_PROJECT_NAME=ensayo-ideas-$$`. Levantar la base como servicio `db` en un `compose.override.yaml` dentro de la copia temporal (Compose lo lee solo), con `DB_HOST=db`. El `trap` debe hacer `docker compose down -v --remove-orphans`, además de `rm -rf` de la copia.
   - El certificado del servidor TLS debe llevar SAN `DNS:db`. `PGSSLROOTCERT` apunta a `/certs/ca.crt` (`compose.yaml:8`), así que la CA se escribe en `certs/ca.crt` de la copia temporal.

8. **«1 archivo por volumen respaldado» no tiene sentido aquí.** El kit usa `BLOB_STORAGE: sql` (`compose.yaml:37`) y no tiene volúmenes de datos.
   **Corrección:** la salida esperada es exactamente `restored_files=0 (ninguno: BLOB_STORAGE=sql)`, y la verificación la comprueba.

9. **La verificación de la Tarea 2 no comprueba la salida.** «Salida contiene…» (plan.md:131) no lo registra `verificar.sh`, que solo guarda el código de salida.
   **Corrección:** `bash -o pipefail -c '/home/cesar/bin/carga-segura … -- bash tests/ensayo-restauracion.sh | tee /tmp/ensayo-ideas.out && grep -qx seeded_rows=1 /tmp/ensayo-ideas.out && grep -qx tables_after_drop=0 /tmp/ensayo-ideas.out && grep -qx restored_rows=1 /tmp/ensayo-ideas.out'`. Además, el ensayo debe comparar el contenido de la fila testigo (un valor único `ensayo-$$`), no solo el conteo.

10. **La Tarea 1 está ambigua y su verificación no es reproducible.**
    - El kit no tiene forma A, B ni C, así que no hay «la que ya tenga». Hay que fijar la (A), que es la que el test codifica.
    - `$TMP_ENV` no se define dentro del comando registrado (plan.md:106).
    **Corrección:** meter todo en el comando: `bash -c 'T=$(mktemp); trap "rm -f $T" EXIT; sed -E "…" deploy/.env.example >"$T"; bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q'`.
    - Hay que añadir una prueba negativa: el render sin `--env-file` debe fallar por `DB_HOST:?`. Así se comprueba que `--env-file` llega al archivo incluido y que no se está leyendo un `.env` ajeno.
    - Con la forma (A), el directorio del proyecto pasa a ser `deploy/`, así que el `.env` se buscará en `deploy/.env`. `.gitignore:1` solo ignora `.env` de la raíz (la regla sin barra también cubre subdirectorios, pero conviene que el plan lo exija explícitamente), y `backup.py:11` copia `root/.env`. El `README` de `deploy` tiene que decir cuál es la fuente de verdad del `.env`.

11. **`deploy/.env.example` contra el `.env.example` raíz.** El `.env.example` raíz (líneas 1-13) tiene valores y el test de la Tarea 1 prohíbe valores solo en `deploy/`. El plan no dice si el raíz se conserva.
    **Corrección:** conservar el raíz sin cambios (no reescribir) y declarar en `deploy/.env.example` al menos `DB_HOST`, `DB_PASSWORD` y `JWT_SECRET` (los que detecta la expresión), más `DB_NAME`, `DB_SSLMODE` y `DB_SSLROOTCERT_QS` con comentario, porque Coolify los usa.

12. **El test de catálogo pasa con contenido falso** (plan.md:145). `licencia`, `estado:` y `url:` coinciden en cualquier parte del archivo, y `ensayo_resultado:` no valida su contenido.
    **Corrección:** `grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1'`, `grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado'` y `grep -qE '^licencia:|^[[:space:]]+licencia:'`. Fijar también la licencia de Fider como `AGPL-3.0` solo si se verifica en el repo upstream; si no, `NO VERIFICADO`. Y el digest del catálogo debe ser igual al de `compose.yaml:24`, comprobado con un `grep -F` del sha256.

13. **La base de la rama es inconsistente.** El plan dice «Base de la rama: `hefesto/main`» y que el diagnóstico se midió sobre esa rama. El worktree está en `feature/integracion-ensayo-6dic`, con commits de Coolify (`4681574`, `2b66568`) que cambian `DB_NAME`, `DB_SSLMODE` y `DB_SSLROOTCERT_QS`.
    **Corrección:** el primer paso es confirmar `git merge-base --is-ancestor hefesto/main HEAD` y volver a medir el diagnóstico sobre el HEAD real. Si difieren, detenerse.

14. **CI (Tarea 4):** no hay `.github/workflows/`. Copiar el de gokapi puede arrastrar pasos que no corresponden a este kit (Python o volúmenes ajenos).
    **Corrección:** listar los pasos exactos: `bash -n` y `shellcheck tests/*.sh ops/*.sh scripts/*.sh`; `python3 -m py_compile scripts/*.py`; render de `deploy/compose.yaml` con la plantilla; `bats tests/receta.bats`; gitleaks 8.18.4 fijado por digest o sha; `permissions: contents: read`. Además, gitleaks contra `.env.example` raíz: sus valores `GENERAR_CON_SCRIPT` no deben añadirse a la allowlist sin antes comprobar que no disparan.

CRITICA: OBJECIONES
