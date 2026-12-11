Comparé el plan con el código real del kit (`compose.yaml`, `scripts/*.py`, `ops/preflight.*`, `sql/01-supabase-app.sql`, `.gitignore`, `README.md`). La Tarea 2 no puede pasar tal como está escrita, y hay que corregir las Tareas 1 y 4 antes de sellar.

1. **El plan usa `scripts/restore.py`, que no existe; el kit tiene `scripts/restore_db.py`.** El propio diagnóstico lo lista en la línea 51 del plan, y aun así la Tarea 2 (líneas 115, 120 y 127) y el grep de la línea 136 (`scripts/(backup|check_backup|restore)\.py`) exigen `restore.py`. El script real tiene otra interfaz:
   - pide `/ruta --accept-restored-mail` (`scripts/restore_db.py:5`), no `--confirmar CONFIRMAR_RESTAURACION`;
   - no escribe `restore-report.json`;
   - exige un esquema vacío vía `count!='0'` (`restore_db.py:15`).

   El implementador no sabe si crear, renombrar o envolver el script. **Corrección:** fijar que se conserva `restore_db.py` con su interfaz (`python3 scripts/restore_db.py "$BK" --accept-restored-mail`). El grep pasa a `scripts/(backup|check_backup|restore_db)\.py`. Del contrato de la línea 120 se quitan `--confirmar` y `restore-report.json`, o se pide explícitamente como añadido mínimo dentro de `restore_db.py` (solo escribir el informe al final, sin cambiar los argumentos).

2. **El contrato «el `.env` nunca sale en claro» choca con el diseño del kit.** `.env` está en `FILES` (`scripts/common.py:6`) y `backup.py:14` lo copia tal cual. Además, `restore_db.py:8-11` lee `backup/.env` en claro para comprobar que `SECRET_PASSWORD` se conservó. Si el implementador cifra con age para cumplir el contrato, rompe la restauración. Si no lo hace, incumple un criterio del plan. **Corrección:** decidirlo en el plan. Opción mínima: mantener el `.env` en claro, que el respaldo quede en `0700` (ya lo hace `backup.py:4,7`), que `backups/` siga en `.gitignore`, y declarar en el catálogo y en `deploy/README.md` que el respaldo contiene secretos. Si se exige cifrado, la tarea debe incluir el cambio coordinado en `common.verify`, `backup.py` y `restore_db.py` (descifrar solo para comparar `SECRET_PASSWORD`), con su test.

3. **Los códigos de salida 0/1/2/4 de `check_backup.py` no existen.** `common.verify` usa `raise SystemExit('texto')` (`common.py:13-18`), que siempre sale con 1. La frase «si algo falta, corrección mínima» obliga a reescribir la validación, cosa que la línea 115 prohíbe. **Corrección:** limitar el contrato a «`check_backup.py` sale 0 si el respaldo está íntegro y ≠0 si no». El ensayo lo comprueba corrompiendo un byte de `public.dump` en una copia y exigiendo salida distinta de 0. Se elimina la mención al código 4.

4. **`sql/01-supabase-app.sql` falla en un PostgreSQL estándar.** Las líneas 15-18 hacen `REVOKE ... FROM anon, authenticated`, roles que solo existen en Supabase. Sin ese SQL tampoco existen `rallly_app` NOINHERIT ni `citext` en `public`, y `ops/preflight.sql:6,17,18` aborta, mientras que `restore_db.py:13` corre ese preflight antes de restaurar. El plan no menciona nada de esto. **Corrección:** el ensayo, como superusuario y antes de todo:
   - crea `anon` y `authenticated` NOLOGIN;
   - ejecuta `sql/01-supabase-app.sql` contra la base `postgres` (`DB_NAME=postgres`, porque el SQL concede CONNECT sobre `postgres`);
   - asigna una clave sintética a `rallly_app`;
   - usa `postgres:17-alpine` con el mismo digest de `compose.yaml:3`, porque el preflight admite solo 16 y 17.

5. **El plan no dice cómo llega `dbtools` a la base efímera.** `common.dc` lanza `dbtools`/`preflight` dentro del proyecto compose de la copia temporal (`common.py:8`), es decir, en la red `<dir>_default`. Un contenedor `ensayo-...-$$` suelto no es alcanzable por nombre. **Corrección:** crear la red `ensayo-net-$$` y conectar la base con un alias fijo (por ejemplo `ensayo-db`). Como el compose no admite redes extra, conectar la base con `docker network connect <proyecto>_default` después de un `docker compose ... create dbtools`, o fijar `COMPOSE_PROJECT_NAME=ensayo-reuniones-$$` y conectar la base a `ensayo-reuniones-$$_default`. `DB_HOST` debe ser ese alias y también debe ir en el SAN del certificado. El `trap` borra base, red, imágenes construidas (ninguna) y la copia temporal.

6. **TLS: fijar el modo en lugar de dejarlo condicional.** El valor por defecto es `verify-full` con `certs/ca.crt` (`compose.yaml:14-15`), `preflight.sh:6-8` exige la CA, y `certs/ca.crt` está en `FILES`, así que `backup.py:6` aborta si falta aunque se use `disable`. **Corrección:** el ensayo siempre genera una CA desechable en `certs/ca.crt` de la copia y un certificado de servidor con `SAN=DNS:ensayo-db`. Arranca postgres con `ssl=on`, deja `DB_SSLMODE` sin definir (queda `verify-full`) y se asegura de que la CA sea legible dentro del contenedor (permisos `0644`).

7. **La línea `restored_files=<n> (<volúmenes>)` no tiene sentido en este kit.** No hay volúmenes de datos (solo binds `:ro`, `compose.yaml:21-23,71-73,92-94`; `README.md:89`), y `restore_db.py` no restaura archivos. **Corrección:** fijar la salida exacta `restored_files=0 (sin volúmenes: datos solo en PostgreSQL)` y prohibir «sembrar un archivo por volumen».

8. **La siembra y el borrado chocan con el preflight y con `restore_db.py:15`.**
   - Para restaurar, `public` debe tener 0 tablas en total, no basta con «borrar la tabla».
   - `preflight.sql:13-16` exige `public.users` y `public.polls` si hay alguna tabla en `public`; afecta al preflight de `restore_db.py:13` si se borró a medias.

   **Corrección:** como `rallly_app` (para que `tableowner` sea `rallly_app`), crear una sola tabla testigo `public.ensayo_testigo(id int primary key, nota text)` con 1 fila. Tras el respaldo, `DROP SCHEMA public CASCADE` no sirve porque el dueño del esquema es el superusuario; usar `DROP TABLE public.ensayo_testigo` y verificar que `pg_tables` de `public` da 0 (`tables_after_drop=0`). Declarar en la cabecera que la base es sintética: Rallly crea su esquema con Prisma desde `ops/start.sh` solo si arranca la app con SMTP y admin, y eso queda fuera del ensayo.

9. **El `.env` sintético debe cumplir requisitos que el plan no lista.**
   - `SUPABASE_DEDICATED_CONFIRMED=true` y `SUPABASE_DATA_API_DISABLED=true` (`preflight.sh:3-4`);
   - el mismo `SECRET_PASSWORD` en origen y destino (`restore_db.py:11`), por lo que no se debe regenerar el `.env` entre respaldo y restauración;
   - todas las `:?` de la Tarea 1;
   - `INITIAL_ADMIN_EMAIL`, que no se usa con `BOOTSTRAP_MODE=true` pero sí se interpola.

   **Corrección:** listar esas claves con valores sintéticos y exigir que la app nunca se arranque (`backup.py:8` detecta que no corre y no la toca).

10. **Tarea 1: la forma A/B/C queda abierta y el comando de verificación no se puede ejecutar.**
    - «Se conserva la que ya tenga el kit» no aplica, porque `deploy/` no existe. **Corrección:** fijar la forma (A), `include: - ../compose.yaml`, coherente con el `README.md:38` (Coolify usa el `compose.yaml` de la raíz).
    - `$TMP_ENV` no está definido dentro de la cadena que recibe `verificar.sh`. **Corrección:** dar el comando literal: `bash $S/verificar.sh integ-reuniones-rallly-supabase 1 'T=$(mktemp) && trap "rm -f $T" EXIT && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T" && bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q && bash scripts/coolify-check.sh'`.
    - Ese comando ya incluye `scripts/coolify-check.sh`, que hoy no corre en ninguna verificación y es el contrato Coolify del kit.

11. **Tarea 1, test de `deploy/.env.example`:** debe declarar exactamente `DB_HOST DB_PASSWORD INITIAL_ADMIN_EMAIL SECRET_PASSWORD PUBLIC_URL SUPPORT_EMAIL NOREPLY_EMAIL ALLOWED_EMAILS`. Añadir al bats un test que compare esa lista literal, para que el test no pase vacío si el grep de la línea 101 deja de encontrar coincidencias. También conviene declarar, vacías y comentadas, `SUPABASE_DEDICATED_CONFIRMED` y `SUPABASE_DATA_API_DISABLED`: sin ellas el preflight falla en Coolify (`README.md:70`).

12. **Tarea 4: copiar el workflow de gokapi tal cual mete referencias ajenas.** No hay `.github/workflows/*.yml` en el kit (lo comprobé). El job `trivy` de gokapi escanea las imágenes de gokapi. **Corrección:** al copiarlo, sustituir las imágenes del job `trivy` por las dos de `compose.yaml` (`lukevella/rallly:4.15.4@sha256:8f29…` y `postgres:17-alpine@sha256:b0f9…`) y añadir un paso `bash scripts/coolify-check.sh`, que necesita `jq` y `docker compose`. La regla «no toques el job `trivy`» solo aplica a un workflow existente.

13. **Catálogo, criterios sin precisar:**
    - licencia: indicar la del archivo `LICENSE-Rallly.txt`, verificada leyendo su cabecera, sin escribirla de memoria;
    - versión: `4.15.4` y los digests de `compose.yaml:3,25`;
    - `respaldo`: debe declarar que incluye `.env` con secretos (ver punto 2) y que el script de restauración es `scripts/restore_db.py`.

    El test de la línea 149 pasa con cualquier aparición de `licencia` o `url:`. Mejor anclarlo con `'^[[:space:]]+estado: no-desplegado'` y `'ensayo_resultado:.*restored_rows=1'`.

14. **Seguridad de la copia temporal.** El ensayo copia el kit «sin `.env` real», pero `backup.py` escribe `backups/` dentro de la copia con el `.env` sintético; es aceptable. Hay que exigir:
    - `cp` excluyendo `.env*` (salvo `.env.example`), `backups/` y `certs/*.crt` del árbol real;
    - `mktemp -d` con `umask 077`;
    - que el ensayo nunca imprima `docker compose config` sin `-q`, porque el render incluye `DB_PASSWORD` y `SECRET_PASSWORD`.

CRITICA: OBJECIONES
