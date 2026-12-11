He revisado el plan contra el código real: `compose.yaml`, `scripts/*.py`, `ops/preflight.sh`, `ci.yml` y `tests/backup_restore.bats`. Encontré 12 objeciones. Las tres primeras impiden cumplir el plan o pueden tocar recursos reales del host.

## Objeciones

**1. `scripts/restore.py` no existe: la restauración está dividida en dos scripts, y el plan no lo dice.**
- El diagnóstico marca `restore.py` como FALTA (plan:28) sin explicar que existen `scripts/restore_db.py` y `scripts/restore_files.py`.
- El ensayo (plan:132) y el contrato (plan:120, 125) mandan llamar a `scripts/restore.py`. Un implementador literal creará un `restore.py` nuevo, y eso contradice "no reescribirlos".
- **Corrección:** en el diagnóstico, escribir que la restauración está dividida en `restore_db.py` (`restore_db.py:30-67`) y `restore_files.py` (`restore_files.py:28-61`), y que no se crea `restore.py`. El ensayo llama a `python3 scripts/restore_db.py <respaldo> --confirmar CONFIRMAR_RESTAURACION` y a `python3 scripts/restore_files.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`, en ese orden, como pide el mensaje de `restore_db.py:66`.

**2. El chequeo de la Tarea 2 (plan:141) pasaría aunque el ensayo no restaurara nada.**
- `grep -cE "scripts/(backup|check_backup|restore)\.py" ... -ge 3` cuenta líneas, no scripts distintos. Tres menciones de `backup.py` bastan para pasarlo, y nunca encuentra `restore_db.py`.
- **Corrección:** cuatro comprobaciones separadas:
  - `grep -q 'scripts/backup\.py'`
  - `grep -q 'scripts/check_backup\.py'`
  - `grep -q 'scripts/restore_db\.py'`
  - `grep -q 'scripts/restore_files\.py'`
- Además, prohibir comandos de volcado directos: `! grep -qE '(^|[^_])(pg_dump|pg_restore)[[:space:]]' tests/ensayo-restauracion.sh`.

**3. Riesgo de pisar el volumen y el proyecto reales del host.**
- El volumen se llama `${VOLUME_PREFIX:-hefesto-biblioteca}-files` (`compose.yaml:87`) y es global en Docker. El nombre del proyecto compose sale del nombre del directorio.
- Si el `.env` sintético no fija `VOLUME_PREFIX` (o lo toma de `.env.example`, que trae `hefesto-biblioteca`), el ensayo vaciaría y reescribiría `hefesto-biblioteca-files`. Ese volumen puede existir en el Xeon, y `restore_files.py:53-55` le cambia el propietario.
- **Corrección:** el `.env` sintético debe fijar `VOLUME_PREFIX=ensayo-biblioteca-$$`. El script debe exportar `COMPOSE_PROJECT_NAME=ensayo-biblioteca-$$` antes de cualquier `docker compose`. El `trap` debe ejecutar `docker compose down -v --remove-orphans` sobre ese proyecto y `docker volume rm ensayo-biblioteca-$$-files`.
- Añadir una aserción al inicio: `[[ "$VOLUME_PREFIX" == ensayo-* ]] || exit 1`.

**4. No se dice cómo llega `dbtools` a la base efímera.**
- `backup.py` y `restore_db.py` usan `docker compose run dbtools`, que conecta a `PGHOST=${DB_HOST}` desde la red del proyecto (`compose.yaml:2`). Un `docker run` suelto de Postgres no está en esa red, y `127.0.0.1` no sirve desde dentro del contenedor.
- **Corrección:** en la copia temporal, crear un `compose.override.yaml` con un servicio `ensayo-db` (imagen `postgres:17-alpine` con el mismo digest), con TLS y el certificado de servidor montado. Los scripts llaman a `docker compose` sin `-f`, así que el override se carga solo.
- Fijar `DB_HOST=ensayo-db` y generar el certificado con `subjectAltName=DNS:ensayo-db`.
- Mantener `DB_SSLMODE=verify-full` y escribir la CA en `<copia>/certs/ca.crt`, que es el bind `./certs:/certs:ro`.

**5. Postgres 17 no deja crear tablas en `public` a un rol que no es su dueño.**
- El rol por defecto es `linkding_app` (`compose.yaml:5`). `restore_db.py:59-61` restaura con ese rol sobre `--dbname=postgres` (fijo), y la siembra también la haría ese rol. Sin ajuste, fallan con "permission denied for schema public".
- **Corrección:** en la inicialización de `ensayo-db`:
  - `CREATE ROLE linkding_app LOGIN PASSWORD '<aleatoria>'`;
  - `GRANT USAGE, CREATE ON SCHEMA public TO linkding_app` en la base `postgres`;
  - `DB_NAME=postgres`, porque `restore_db.py:61` fija `--dbname=postgres` aunque `DB_NAME` diga otra cosa.

**6. No se decide entre base sintética o Linkding real.**
- El plan deja la decisión abierta (plan:136-137). Arrancar `app` exige que pase `preflight`, que pide `SUPABASE_DEDICATED_CONFIRMED=true` y `SUPABASE_DATA_API_DISABLED=true` y ejecuta `preflight.sql` (`ops/preflight.sh:3-4,25`). Esa consulta probablemente asume Supabase, y `bootstrap.sh` además descarga y migra.
- **Corrección:** fijarlo. El ensayo no arranca `app`; siembra la tabla sintética `public.ensayo_testigo(id int primary key, nota text)` con 1 fila, vía `docker compose run --rm --no-deps -T --entrypoint psql dbtools`. La cabecera del script declara el límite: "no prueba las migraciones de Linkding ni `preflight.sql`".
- "Siembra 1 archivo por volumen": el único volumen es `files`, y se siembra con `filetools`. La línea esperada es entonces `restored_files=1 (files)`.

**7. "Vacía los volúmenes" es ambiguo.**
- `restore_files.py:48-51` exige que `/files` no tenga ninguna entrada, y `restore_db.py:42-46` exige que `public` no tenga tablas.
- **Corrección:** borrar la tabla con `DROP TABLE public.ensayo_testigo`, medir `tables_after_drop` con la misma consulta de `restore_db.py:43`, y vaciar el volumen con `docker compose down -v` seguido de `docker compose run --rm --no-deps permissions`, que lo recrea vacío.

**8. La verificación de la Tarea 2 no comprueba la salida.**
- `verificar.sh` guarda el código de salida, pero "la salida contiene…" (plan:139-140) no lo comprueba nadie.
- **Corrección:** comando de verificación así:

  ```
  out=$(/home/cesar/bin/carga-segura ensayo-hefesto-biblioteca-linkding-supabase -- bash tests/ensayo-restauracion.sh) && printf '%s\n' "$out" && for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 'restored_files=1 (files)'; do grep -qxF "$l" <<<"$out" || exit 1; done
  ```

**9. Falta probar las ramas negativas del contrato que el plan dice "probado".**
- **Corrección:** el ensayo también debe comprobar:
  - `restore_db.py <respaldo>` sin `--confirmar` sale 3 (`respaldo_contrato.py:326-327`);
  - `restore_db.py` sobre una base con tablas sale distinto de 0 y no cambia el conteo;
  - `check_backup.py` sobre una copia con un byte alterado en `public.dump` sale 2;
  - el respaldo no contiene `.env` ni valores del `.env` sintético: `grep -R -F "$DB_PASSWORD" <respaldo>` debe fallar.

**10. Tarea 1: la forma de `deploy/compose.yaml` queda abierta, aunque solo vale la (A).**
- El plan dice "se conserva la que ya tenga el kit" (plan:81), pero el kit no tiene `deploy/`.
- **Corrección:** fijar la forma (A), porque existe `compose.yaml` en la raíz: el archivo contiene `include:` y `  - ../compose.yaml`.
- Fijar el contenido exacto de `deploy/.env.example`: `DB_HOST=`, `DB_PASSWORD=`, `APP_HOST=`, más las opcionales vacías `DB_NAME=`, `DB_USER=`, `DB_SSLMODE=`, `VOLUME_PREFIX=`, `SUPABASE_DEDICATED_CONFIRMED=`, `SUPABASE_DATA_API_DISABLED=`.
- Riesgo a anotar: con las opcionales vacías, `${DB_SSLMODE:-verify-full}` toma el valor por defecto, así que el render es correcto.

**11. El test de catálogo de la Tarea 3 es débil.**
- `'licencia'`, `'estado:'` y `'url:'` sin anclar coinciden con comentarios, y `ensayo_resultado` no se contrasta con nada.
- **Corrección:** anclar las claves (`'^[[:space:]]+estado:[[:space:]]*no-desplegado'`, `'^[[:space:]]+url:[[:space:]]*null'`) y añadir:
  - `grep -qE 'ensayo_resultado:.*seeded_rows=1.*restored_rows=1' "$RAIZ/catalogo.yaml"`;
  - `[ -f "$RAIZ/tests/ensayo-restauracion.sh" ]`.
- La licencia de Linkding es MIT, pero el implementador debe verificarla con `git show` o con el LICENSE upstream, no darla por supuesta.

**12. Detalles menores.**
- **(a)** `$S` no está definido en el plan. Añadir `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **(b)** `VALIDACION.txt` figura como FALTA (plan:27), pero la Tarea 2 solo lo actualiza "si existe": nunca se creará. Decidir explícitamente: crearlo o declararlo fuera de alcance.
- **(c)** Defecto previo: `backup.py:33` copia `custom.py` desde la raíz, pero el archivo está en `ops/custom.py`, así que nunca entra al respaldo. Decidir si se corrige con el cambio mínimo `COPIAS = ["ops/custom.py", ...]` (ojo: `shutil.copy2` hacia una subcarpeta exige `mkdir`) o se deja anotado.
- **(d)** Tarea 4: ya están `bats tests/`, gitleaks 8.18.4 y `permissions: contents: read` (`ci.yml:8-9,29,98`). Lo único que falta es shellcheck y `bash -n` sobre `tests/*.sh`, y el render de `deploy/compose.yaml`. Decirlo explícitamente para que no se dupliquen pasos.
- **(e)** `tests/backup_restore.bats` usa el stub `tests/stubs/docker`. Si `bats tests/` corre en una máquina con Docker real, el ensayo `.sh` no se ejecuta (no termina en `.bats`), pero el plan debería afirmar que `receta.bats` no invoca Docker.

CRITICA: OBJECIONES
