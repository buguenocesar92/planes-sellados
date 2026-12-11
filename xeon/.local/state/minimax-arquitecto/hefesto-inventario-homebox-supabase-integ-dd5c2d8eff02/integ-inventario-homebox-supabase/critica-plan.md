Contrasté el plan con `compose.yaml`, `scripts/*.py`, `ops/*`, `sql/01-admin.sql` y `docs/RESPALDOS.md`. No pude abrir las referencias de gokapi porque Bash no está disponible en esta sesión ni para los subagentes. Por eso la objeción 9 parte de lo que el propio plan dice de esa plantilla.

## Objeciones

1. **El contrato de respaldo que pide la Tarea 2 no es el que tiene este kit, y cumplirlo obligaría a reescribir los scripts.**
   - `scripts/restore.py:5` exige `--accept-restored-content`, no `--confirmar CONFIRMAR_RESTAURACION`. Además no genera `restore-report.json`.
   - `scripts/check_backup.py:1-3` sale con 1 ante cualquier fallo, porque `SystemExit(str)` termina con código 1. No tiene los códigos 2 y 4.
   - `scripts/common.py:4` incluye `.env` en `CONFIG`. `backup.py:18-19` copia ese archivo en claro a propósito, como avisa `docs/RESPALDOS.md:4`. Con la regla «4 = secreto en claro», todo respaldo válido fallaría.
   - El manifiesto usa `product/version/status` y `verify()` comprueba esas mismas claves y el conjunto exacto de sha256 (`common.py:19-20`). No hay campo `software` ni `base`.
   - Con «si algo falta, corrección mínima», el implementador reescribirá la interfaz y dejará `docs/RESPALDOS.md:12` y `README.md` desactualizados.
   - **Corrección:** cambiar el «Contrato común» por el contrato real del kit: `restore.py <dir> --accept-restored-content`, `check_backup.py` que sale 0 si el respaldo está íntegro y distinto de 0 si no, manifiesto `product/version/status/sha256` y `.env` incluido en claro como límite documentado. Prohibir de forma explícita que se cambien esa interfaz y `common.CONFIG`. Si César quiere cifrado con age, que sea una tarea aparte.

2. **Hay un defecto real en `restore.py` que el plan no ve.** `scripts/restore.py:20` fija `--dbname=postgres` y así pisa el `PGDATABASE=${DB_NAME}` que define `compose.yaml:83`. Pero el README (`README.md:33`) anuncia `DB_NAME` con valores como `mvp_inventario`. Con ese valor:
   - el recuento de tablas vacías (`restore.py:12`) se hace en `DB_NAME`;
   - la restauración se hace en `postgres`, o sea en otra base.

   **Corrección:**
   - Añadir a la Tarea 2: «quitar `--dbname=postgres` de `restore.py:20` para que pg_restore use `PGDATABASE`».
   - Hacer que el ensayo use `DB_NAME=ensayo_inventario`, distinto de `postgres`, para que el ensayo detecte el defecto, primero en rojo.
   - Aclarar en `sql/01-admin.sql:3`, sea en un comentario o en `deploy/README.md`, que `GRANT CONNECT ON DATABASE` va sobre la base de `DB_NAME`.

3. **La Tarea 2 no dice cómo llega la base efímera a la red del compose.** `PGPORT` está fijado en `'5432'` (`compose.yaml:18,82`), así que publicar la base en el host chocaría con el puerto. `backup.py` y `restore.py` llaman a `dc` solo con `-f compose.yaml` (`common.py:6`), así que tampoco cabe un override.
   **Corrección:** fijar el procedimiento:
   - la copia temporal va en un directorio `ensayo-homebox-$$`, así el proyecto de compose, `<proj>_default` y `<proj>_data` llevan el prefijo `ensayo-`;
   - arrancar la base con `docker run -d --name ensayo-homebox-db-$$`, sin publicar puertos y con la imagen `postgres:17-alpine@sha256:b0f9…` del compose (preflight exige PG16/17, `ops/preflight.sql:5`);
   - correr `docker compose -p <proj> run --rm permissions` para que se creen la red y el volumen;
   - conectar la base con `docker network connect --alias ensayo-db <proj>_default ensayo-homebox-db-$$`;
   - usar `DB_HOST=ensayo-db`, con ese nombre en el SAN del certificado;
   - en el `trap`: `docker compose -p <proj> down -v --remove-orphans`, luego `docker rm -f ensayo-homebox-db-$$` y por último borrar el directorio temporal.

4. **El rol y el TLS quedan ambiguos.**
   - `ops/preflight.sql:4` exige `current_user = 'homebox_app'` y CREATE sobre `public`.
   - Con `sslmode` no hay ambigüedad posible para este archivo: `backup.py:5-6` exige `certs/ca.crt` sea cual sea el modo (`common.py:4`).

   **Corrección:**
   - El ensayo aplica `sql/01-admin.sql` como superusuario, sustituyendo la clave por una sintética con `sed`, y añade el GRANT CONNECT sobre `DB_NAME`.
   - Usar `DB_SSLMODE=verify-full`, que es el camino de producción.
   - Generar la CA y el certificado con `openssl` (SAN `DNS:ensayo-db`) y copiar la CA a `certs/ca.crt` dentro de la copia temporal.
   - Arrancar Postgres con `-c ssl=on -c ssl_cert_file=… -c ssl_key_file=…`. La clave debe pertenecer al uid 70 de alpine y tener modo 0600.
   - El `.env` sintético no debe contener `REEMPLAZAR` (`preflight.sh:3`) ni `tudominio.cl` (`start.sh:3`).

5. **«Si la app no crea su base sin asistente web» no se puede decidir con lo que dice el plan.** Homebox no puede arrancar con el compose normal sobre una base vacía: `ops/production.sql:2-3` exige que exista `public.users` con al menos una fila. El arranque alternativo, `compose.bootstrap.yaml:6-7`, publica `127.0.0.1:8117`, que puede chocar con otro proceso del host.
   **Corrección:** decidirlo en el plan. Recomiendo una base sintética, sin arrancar `app` ni descargar su imagen:
   - tabla `public.ensayo_testigo(id int, valor text)` creada como `homebox_app`, con una fila de valor aleatorio;
   - archivo `/files/testigo.txt` con contenido aleatorio, creado con `docker compose -p <proj> run --rm -T filetools -c '…'`;
   - la cabecera del script declara el límite: no se ejerció el esquema real de Homebox.

   Para «borra la tabla», exigir que se borren **todas** las tablas de `public`, porque `restore.py:12-13` rechaza la restauración si queda cualquiera. Y que el ensayo compare el **valor** de la fila y el sha256 del archivo, no solo los conteos. Fijar la salida exacta `restored_files=1 (data)`.

6. **Falta la precondición de `backup.py` sobre los servicios.** `backup.py:7-8` aborta si hay en marcha algún servicio del proyecto distinto de `app`.
   **Corrección:** decir que la base efímera debe quedar **fuera** del proyecto compose (un `docker run` aparte, como en la objeción 3), que antes de `backup.py` no debe haber servicios del proyecto en marcha y que `restore.py` exige el proyecto completamente detenido (`restore.py:10`).

7. **La receta (A) rompe los scripts de respaldo y el plan no lo advierte.**
   - Si se despliega con `docker compose -f deploy/compose.yaml up`, el nombre de proyecto sale de `deploy/` y el `.env` se busca en `deploy/`.
   - `backup.py` y `restore.py` usan `--project-directory ROOT` (`common.py:6`) y exigen `ROOT/.env` (`backup.py:5`). Operarían sobre otro proyecto, con su propio volumen `<root>_data`, y respaldarían un volumen vacío.
   - En Coolify ocurre lo mismo, porque el proyecto lleva el nombre que asigna Coolify (`README.md:25`).

   **Corrección:**
   - Exigir en `deploy/README.md` que el despliegue manual se haga desde la raíz con `docker compose --project-directory . -f deploy/compose.yaml …` y el `.env` en la raíz.
   - Para Coolify, documentar que hay que exportar `COMPOSE_PROJECT_NAME=<nombre del proyecto en Coolify>` antes de `backup.py`/`restore.py`, o declararlo como límite pendiente.
   - Pedir que `deploy/README.md` remita a `docs/RESPALDOS.md` en vez de duplicarlo.

8. **El comando de verificación de la Tarea 1 no se puede ejecutar tal cual.** `$TMP_ENV` no se define en ninguna parte de la cadena que recibe `verificar.sh`.
   **Corrección:** poner el comando completo:
   ```
   'TMP_ENV=$(mktemp) && sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc'
   ```
   Añadir además que, en este kit, la forma es **(A)** (hay `compose.yaml` en la raíz y no hay `deploy/`) y que `deploy/.env.example` debe declarar `APP_URL`, `DB_HOST` y `DB_PASSWORD`.

9. **La Tarea 4 copia a ciegas el workflow de gokapi.** El propio plan menciona un job `trivy`, que en gokapi apuntará a imágenes y rutas de gokapi. Este kit no tiene ningún workflow (`.github/workflows/*.yml` está vacío).
   **Corrección:** «copiar y **adaptar**: sustituir toda imagen o ruta de gokapi por las de `compose.yaml` (las dos imágenes con digest); el render usa `deploy/.env.example` con placeholders, como en la objeción 8; añadir `bash scripts/coolify-ops-test.sh` y `bash scripts/coolify-check-supabase-pg-test.sh` si corren sin red ni Docker». Comprobarlo después con `grep -ci gokapi .github/workflows/*.yml` → 0.

10. **El control estático de la Tarea 2 pasa aunque no se invoque nada.** `grep -cE "scripts/(backup|check_backup|restore)\.py" … -ge 3` se cumple con tres comentarios.
    **Corrección:** `test "$(grep -cE '^[^#]*python3 [^ ]*scripts/(backup|check_backup|restore)\.py' tests/ensayo-restauracion.sh)" -ge 3`. Añadir `! grep -nE '^[^#]*\b(pg_dump|pg_restore)\b' tests/ensayo-restauracion.sh`.

11. **La Tarea 3 pide un dato que el implementador no puede comprobar y no le da la fuente de los que sí puede.**
    - El campo `verificado` sobre Coolify no lo puede confirmar el implementador, porque tiene prohibido usar red o la API. El plan debe decir que ese texto es un dato aportado por el arquitecto.
    - Para la licencia: indicar que la fuente es `LICENSE-Homebox.txt` y `FUENTES.md` del propio repo.
    - El test `'licencia'` pasa con cualquier línea que contenga la palabra. Cambiarlo por `'^[[:space:]]*licencia:[[:space:]]*[^[:space:]]'`.

12. **El ensayo depende de la versión de Python del host.** `common.py:8` usa `hashlib.file_digest`, que necesita Python 3.11 o superior.
    **Corrección:** que el ensayo empiece con `python3 -c 'import sys; sys.exit(sys.version_info < (3,11))' || { echo "requiere Python >= 3.11"; exit 1; }`.

13. **Seguridad (es un riesgo, no un error del plan).** Por diseño, el respaldo guarda `.env` y la CA en claro (`common.py:4`, `backup.py:22`). El ensayo debe borrar `backups/` en el `trap`, aunque solo contenga secretos sintéticos, y no imprimir nunca el contenido del `.env` sintético.
    **Corrección:** que el catálogo, en `respaldo`, declare `cifrado: no (el .env viaja en claro; cifrar fuera del servidor, docs/RESPALDOS.md)`, para que el riesgo quede visible en el traspaso.

CRITICA: OBJECIONES
