Leí el plan contra `compose.yaml`, `scripts/backup-langfuse.sh`, `scripts/restore-langfuse.sh`, `scripts/coolify-check.sh`, `.env.example` y `docs/05-RESPALDOS-Y-RESTAURACION.md`. Mi conclusión: el plan es la plantilla genérica de otros kits y no se adaptó a este. Las Tareas 2 y 4 no se pueden cumplir tal como están escritas.

## Objeciones

1. **La Tarea 2 llama a scripts que no existen** (plan:121, 128-130). El kit no tiene `scripts/backup.py`, `check_backup.py` ni `restore.py`; su contrato de respaldo está en `scripts/backup-langfuse.sh` y `scripts/restore-langfuse.sh`, como dice `docs/05-RESPALDOS-Y-RESTAURACION.md:7-8`. El plan pide a la vez «no reescribirlos» y un `grep` de `scripts/(backup|check_backup|restore)\.py` que dé ≥3. El implementador tendría que crear tres scripts Python nuevos (eso es reescribir) o dejar fallar la verificación.
   **Corrección:** que el ensayo llame a `bash scripts/backup-langfuse.sh --dir "$TMP/respaldos"` y a `bash scripts/restore-langfuse.sh "$TMP/respaldos/langfuse-*"`. Cambiar el grep a `grep -cE 'scripts/(backup|restore)-langfuse\.sh'` con un resultado ≥2. Quitar `python3 -m py_compile scripts/*.py` de las Tareas 2 y 4 y poner `bash -n scripts/*.sh && shellcheck -S warning scripts/*.sh`.

2. **El «contrato común» no corresponde a este kit** (plan:112-114). Este kit no tiene `manifest.json`, códigos de salida 0/1/2/4, `--confirmar CONFIRMAR_RESTAURACION` ni `restore-report.json`. Sus equivalentes son `MANIFESTO.sha256` y `MANIFESTO.estado`, el marcador `estado: completo` (backup:301-321, restore:110-116), y `--force` en lugar de una confirmación (restore:278). Con la regla de «corrección mínima», el implementador acabaría reimplementando el contrato entero.
   **Corrección:** fijar el contrato de este kit en el plan:
   - el `.env` no se respalda (docs/05:55);
   - se verifica el SHA-256 antes de escribir (restore:287);
   - se rechazan rutas `..` o absolutas en los tar (restore:145-163);
   - se rechaza un volumen ocupado sin `--force` (restore:168-192).
   Declarar fuera de alcance manifest.json, check_backup y restore-report.

3. **Hay un defecto real en `backup-langfuse.sh:219` que el diagnóstico no recoge.** La línea `[ -n "${valor}" ] && [ -n "${valor}" != "null" ] || valor="${por_defecto}"` tiene 4 argumentos en el segundo `[`, así que da error 2 y siempre se queda con el valor por defecto. Resultado: `pg_user=postgres` y `pg_db=langfuse` aunque el `.env` diga otra cosa. Con `.env.example:88` (`POSTGRES_USER=langfuse`) el rol `postgres` no existe y `pg_dump` falla. Con los valores por defecto del compose (`POSTGRES_DB` = `postgres`, compose:251) la base `langfuse` tampoco existe. `restore-langfuse.sh:88` está bien escrito, pero su valor por defecto `langfuse` tampoco coincide con el del compose (`postgres`).
   **Corrección:** añadir al plan una subtarea con test rojo:
   - cambiar la línea 219 a `[ "${valor}" != "null" ]`;
   - alinear los valores por defecto de `POSTGRES_DB` en backup:183 y restore:204 con `postgres`, como en compose:57 y 251;
   - escribir un test que ejecute `obtener_var_postgres` con un `.env` sintético con `POSTGRES_USER=otro` y exija `otro`.
   Con esto también hay que cambiar la cabecera de `## Archivos` de la Tarea 2: los `.sh` sí se tocan.

4. **El ensayo no fija el nombre del proyecto Compose.** Los scripts sacan el nombre de los volúmenes de `config --format json` (backup:126-132, restore:119-124). La regla «nombre con `ensayo-` y `$$`» (plan:62) solo se cumple si el `.env` sintético pone `COMPOSE_PROJECT_NAME=ensayo-langfuse-$$`; sin eso el nombre sale del directorio temporal. Además, el `trap` tiene que hacer `docker compose -p ensayo-langfuse-$$ down -v --remove-orphans`.
   **Corrección:** escribir ambas cosas de forma literal en la Tarea 2.

5. **El ensayo levanta y descarga todo Langfuse sin que el plan lo diga.** `backup-langfuse.sh:291` hace `compose up -d` de todos los servicios. Eso arranca `langfuse-web` y `langfuse-worker` (imágenes grandes que corren migraciones) y descarga `cgr.dev/chainguard/minio:latest`, que no está fijada (compose:205). Las migraciones de Prisma crean tablas en Postgres después del respaldo, y eso cambia lo que encuentra `pg_restore` sin `--clean` (restore:230): puede fallar o pasar según el orden de los pasos.
   **Corrección:** fijar la secuencia exacta:
   - `up -d postgres clickhouse minio redis`, nunca web ni worker antes del respaldo;
   - crear la fila testigo en una tabla sintética `ensayo_testigo`;
   - ejecutar el backup;
   - `compose stop langfuse-web langfuse-worker && compose rm -f langfuse-web langfuse-worker`;
   - `DROP SCHEMA public CASCADE; CREATE SCHEMA public;`, para que la base quede de verdad vacía y no solo sin la tabla testigo;
   - vaciar los volúmenes de clickhouse y minio y ejecutar el restore.
   Declarar en la cabecera del script que la base es sintética y que el ensayo descarga las imágenes de Langfuse.

6. **El restore no exige que Postgres esté vacío** (restore:197-236). Solo comprueba los volúmenes de ClickHouse y MinIO. El objetivo («restaurando sobre destino vacío», plan:48-49) no queda probado para Postgres.
   **Corrección:** que el ensayo imprima `tables_after_drop=0` con `SELECT count(*) FROM information_schema.tables WHERE table_schema='public'` justo antes del restore. Que el plan declare la falta de esa comprobación como límite conocido, o que añada una mínima en restore (fallar si esa cuenta es mayor que 0 sin `--force`) con su test.

7. **La verificación de la Tarea 2 no comprueba la salida.** `verificar.sh` guarda el código de salida, no el contenido. «La salida contiene seeded_rows=1…» (plan:128-129) no lo vigila nadie, y `restored_files` ni siquiera se comprueba.
   **Corrección:** `... -- bash tests/ensayo-restauracion.sh | tee /tmp/ensayo-$$.log && grep -qx 'seeded_rows=1' /tmp/ensayo-$$.log && grep -qx 'tables_after_drop=0' … && grep -qx 'restored_rows=1' … && grep -qxE 'restored_files=2 \(clickhouse,minio\)' …`, con `set -o pipefail`.

8. **`$TMP_ENV` de la Tarea 1 no está definido en el comando** (plan:102-104). El comando que se pasa a `verificar.sh` usa `"$TMP_ENV"` sin crearlo antes, y el implementador lo improvisará.
   **Corrección:** poner un comando completo: `'T=$(mktemp) && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T" && bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q; r=$?; rm -f "$T"; exit $r'`. Añadir además `bash scripts/coolify-check.sh` y `COOLIFY_CHECK_TARGETS="deploy/compose.yaml|"` para no romper el contrato de Coolify (coolify-check.sh:31-37).

9. **Hay dos plantillas `.env.example` que pueden divergir.** La raíz ya tiene `.env.example` con valores de ejemplo y `COMPOSE_PROJECT_NAME=langfuse`, que la propia plantilla advierte no definir en Coolify (`.env.example:42-44`). La Tarea 1 crea `deploy/.env.example` con solo nombres. Un test de la Tarea 1 debe garantizar que `deploy/.env.example` no declara `COMPOSE_PROJECT_NAME`, y que todas sus variables existen también en la raíz.
   **Corrección:** añadir esos dos tests a `receta.bats`. En `deploy/README.md`, remitir a `docs/05-RESPALDOS-Y-RESTAURACION.md` en lugar de duplicarlo.

10. **El test del catálogo pasa aunque el catálogo esté mal** (plan:142-146). `licencia`, `estado:`, `url:` y `ensayo_resultado:` se buscan sin anclar y en cualquier parte del archivo, y nada compara `ensayo_resultado` con la salida real del ensayo.
    **Corrección:**
    - usar `yq -e '.software and .licencia and .receta and .respaldo.ensayo == "tests/ensayo-restauracion.sh" and .despliegue.estado == "no-desplegado" and .despliegue.url == null'`, o greps anclados con sangría (`^  estado: no-desplegado$`);
    - añadir `grep -q 'seeded_rows=1.*restored_rows=1' catalogo.yaml`;
    - fijar la versión real: Langfuse v4.63.0 (compose:4, backup:312), licencia a verificar en `docs/10-LICENCIAS-Y-FUENTES.md`;
    - declarar que la imagen de MinIO no tiene digest (compose:202-205) en lugar de inventarlo.

11. **Tarea 4: copiar el workflow de gokapi a ciegas no sirve.** El diagnóstico confirma que no hay workflows. El de gokapi probablemente compila scripts Python y valida claves propias de ese kit (inferido, no lo vi: no pude ejecutar `git show`). Además prohíbe tocar «el job `trivy`», que puede no existir.
    **Corrección:** listar los pasos exactos del workflow nuevo:
    - `bash -n` y `shellcheck -S warning` sobre `scripts/*.sh tests/*.sh`;
    - `bats tests/receta.bats`;
    - `bash scripts/coolify-check.sh` (necesita `jq` y docker compose en el runner);
    - el render de `deploy/compose.yaml` con la plantilla;
    - gitleaks 8.18.4;
    - `permissions: contents: read`.
    Y quitar `py_compile`.

12. **gitleaks puede marcar los valores falsos de `.env.example` de la raíz.** `ENCRYPTION_KEY=CAMBIAR-clave-falsa-…` y los `*_SECRET_ACCESS_KEY` (`.env.example:104`, `139`, `142`) podrían dispararlo. El plan solo permite «`[allowlist]` si hace falta», sin acotarlo.
    **Corrección:** si dispara, el allowlist será por `regexes = ['''CAMBIAR-''']` y nunca por ruta, para no apagar el escaneo del archivo entero (y así cumplir la regla de plan:167).

13. **Cabecera de `## Docker permitido`.** Debe añadir de forma explícita que el ensayo solo puede tocar recursos con la etiqueta o el prefijo `ensayo-langfuse-$$`. Los scripts del kit tienen una ruta de error que ejecuta `compose up -d` (backup:284), y eso solo es seguro si el proyecto está fijado (ver objeción 4).
    **Corrección:** la misma de la 4, citada también en esta sección.

CRITICA: OBJECIONES
