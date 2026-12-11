El plan no se puede ejecutar tal como está. Su contrato de respaldo se basa en scripts Python que este kit no tiene, y varias de sus verificaciones o fallan siempre o pasan aunque el código esté mal.

1. **La Tarea 2 llama a scripts que no existen y exige un contrato que el kit no tiene.** El kit no tiene `scripts/backup.py`, `scripts/restore.py` ni `scripts/check_backup.py`. Tiene `scripts/backup-baserow.sh` y `scripts/restore-baserow.sh`. Su contrato es otro:
   - genera `MANIFIESTO.txt`, `SHA256SUMS` y el sello `RESPUALDO_COMPLETO` (`backup-baserow.sh:161-190`);
   - el restore pide `--force`, no `--confirmar`, y no deja `restore-report.json` (`restore-baserow.sh:35-45`).
   
   El plan dice a la vez «llama a `python3 scripts/backup.py`» y «no reescribirlos», así que el implementador va a inventar scripts Python o va a quedar bloqueado.
   - **Corrección:** reescribir el «Contrato común» para este kit. El ensayo llama a `bash scripts/backup-baserow.sh -d "$TMP/backups"` y a `bash scripts/restore-baserow.sh "<carpeta>"`.
   - Prohibir crear `backup.py`, `check_backup.py` y `restore.py`.
   - Dejar fuera de alcance `manifest.json`, los códigos de salida 2/4, `--confirmar` y `restore-report.json`, o declararlos como brecha en `catalogo.yaml`.
   - Prohibir expresamente corregir la errata `RESPUALDO_COMPLETO`: rompería los respaldos que ya existen.

2. **Las verificaciones de la Tarea 2 y la final fallan siempre.** `python3 -m py_compile scripts/*.py` falla cuando no hay `.py`, porque el glob queda literal y py_compile no encuentra el archivo. Además, `grep -cE "scripts/(backup|check_backup|restore)\.py" … -ge 3` no se puede cumplir sin crear los `.py` del punto 1.
   - **Corrección:** usar `bash -n tests/ensayo-restauracion.sh && shellcheck -S warning -x tests/ensayo-restauracion.sh scripts/*.sh && test "$(grep -cE 'scripts/(backup|restore)-baserow\.sh' tests/ensayo-restauracion.sh)" -ge 2`.
   - En la verificación final (línea 163), cambiar `python3 -m py_compile scripts/*.py` por `shellcheck -S warning -x scripts/*.sh tests/*.sh`.

3. **El ensayo no limpia sus recursos de Docker.** Los scripts del kit llaman `docker compose` sin `-p` (`backup-baserow.sh:120,137,150,194`; `restore-baserow.sh:106,113,147,156`). Sin nombre de proyecto fijo, el proyecto se llama como la carpeta temporal y el `trap` no puede encontrar los volúmenes.
   - **Corrección:** el ensayo hace `export COMPOSE_PROJECT_NAME="ensayo-baserow-$$"` antes de cualquier llamada.
   - El `trap` ejecuta `docker compose -p "$COMPOSE_PROJECT_NAME" --profile inbound-email down -v --remove-orphans` dentro de la copia y después `rm -rf` de la copia.

4. **«Borra la tabla» no alcanza para que el restore acepte el destino.**
   - `backup-baserow.sh:194` termina con `docker compose up -d` y levanta todo el stack. Con `MIGRATE_ON_STARTUP=true` (`compose.yaml:57`), el backend crea las tablas de Baserow en `public`.
   - `restore-baserow.sh:118-141` aborta si encuentra cualquier tabla en `public`.
   
   **Corrección**, con la secuencia explícita:
   1. `up -d db`.
   2. Sembrar la tabla `testigo` con 1 fila vía `psql` y 1 archivo en `media` con `docker compose run --rm --no-deps --user 0 --entrypoint sh backend -c 'echo x > /baserow/media/testigo.txt'`.
   3. Correr el backup.
   4. `docker compose down`, seguido de `docker volume rm "${COMPOSE_PROJECT_NAME}_pgdata" "${COMPOSE_PROJECT_NAME}_media"`.
   5. `up -d db` y esperar a `pg_isready`.
   6. Imprimir `tables_after_drop=` con el conteo real de tablas en `information_schema.tables` (esquema `public`).
   7. `down`, correr el restore, `up -d db`.
   8. Contar las filas de `testigo` y los archivos de `/baserow/media`.
   
   La línea queda fija como `restored_files=1 (media)`. pgdata no cuenta como volumen de archivos.

5. **Un ensayo con valores fijos pasaría la verificación.** `verificar.sh` guarda solo el código de salida. «La salida contiene seeded_rows=1…» no se comprueba de forma automática, así que un ensayo que imprima los valores con `echo` fijo pasa igual.
   - **Corrección:** exigir que cada valor salga de una consulta (`psql -tAc` o `find … | wc -l`) y que el script compare con `[ "$x" -eq 1 ] || exit 1`.
   - La verificación pasa a `… bash tests/ensayo-restauracion.sh | tee "$LOG"; rc=${PIPESTATUS[0]}; grep -qx 'seeded_rows=1' "$LOG" && grep -qx 'tables_after_drop=0' "$LOG" && grep -qx 'restored_rows=1' "$LOG" && grep -qx 'restored_files=1 (media)' "$LOG" && exit $rc`, con `LOG=$(mktemp)` definido dentro del mismo comando.

6. **Un fallo del restore puede quedar oculto.** `restore-baserow.sh:118-125` convierte cualquier error de `psql` en `ocupada=0` y sigue adelante. Es un defecto previo al plan, pero el ensayo debe exigir que el `restore-baserow.sh` termine en 0 por sí mismo, con `set -euo pipefail` sin `|| true`.
   - **Corrección:** añadirlo y dejar el fail-open anotado como brecha conocida en `catalogo.yaml` o en `deploy/README.md`, sin tocar el script.

7. **El comando de verificación de la Tarea 1 no define `TMP_ENV`.** El comando referencia `"$TMP_ENV"` pero no lo crea, y `verificar.sh` lo ejecuta en su propio shell.
   - **Corrección:** `TMP_ENV=$(mktemp); sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' deploy/.env.example > "$TMP_ENV"; bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc`.

8. **La Tarea 1 no elige la forma de la receta.** «Se conserva la que ya tenga el kit» no aplica: `deploy/` no existe. Además, la forma (B) no funcionaría: el `sed` usa `[A-Za-z0-9_.-]+`, que no incluye `/`, y no reescribiría `./config/Caddyfile` (`compose.yaml:94`).
   - **Corrección:** fijar la forma (A): `deploy/compose.yaml` con solo `include:` y `  - ../compose.yaml`.
   - Fijar que `deploy/.env.example` contenga exactamente `SECRET_KEY=`, `DATABASE_PASSWORD=` y `REDIS_PASSWORD=`. Son las únicas `${VAR:?}` de `compose.yaml:19-21,247,267`. Se pueden añadir otras variables, siempre vacías.

9. **El test de catálogo es demasiado débil.** `'licencia'`, `'estado:'` y `'url:'` aparecen en cualquier parte del archivo, y nada comprueba que `ensayo_resultado` traiga las líneas reales.
   - **Corrección:** `grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1' catalogo.yaml`, `grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado' catalogo.yaml` y `grep -qE '^[[:space:]]+ensayo:[[:space:]]*tests/ensayo-restauracion\.sh' catalogo.yaml`.

10. **La licencia de Baserow tiene que quedar precisa en el catálogo.** La edición OSS es MIT, pero las imágenes `baserow/backend` y `baserow/web-frontend` incluyen código premium y enterprise con otra licencia, aunque esté desactivado con `BASEROW_OSS_ONLY=true` (`compose.yaml:70`).
    - **Corrección:** el catálogo registra «MIT (core); las imágenes incluyen código premium/enterprise bajo licencia propia de Baserow, desactivado por BASEROW_OSS_ONLY». Si no se puede contrastar con `LICENCIAS.md` o con el upstream, se escribe `NO VERIFICADO`.
    - Incluir también las licencias de los componentes `caddy:2.11.4`, `pgvector/pgvector:pg15`, `redis:6` y `bash:4.4`.

11. **La Tarea 4 no nombra el workflow y su alcance es ambiguo.** Hay dos workflows (`ci.yml` y `n8n.yml`), y `ci.yml` ya trae `permissions`, gitleaks 8.18.4 y `bats tests/` (`ci.yml:8-9,29,98,101`).
    - **Corrección:** el único archivo es `.github/workflows/ci.yml`.
    - Solo se añaden, como pasos del job `validacion`, (a) `shellcheck -S warning -x tests/*.sh` y `bash -n` sobre `tests/*.sh`, y (b) el render de `deploy/compose.yaml` con `deploy/.env.example` y placeholders, siguiendo el patrón de `ci.yml:53-67`.
    - No se toca `n8n.yml`.

12. **El ensayo descarga varios GB.** Por el `up -d` final del backup (`backup-baserow.sh:194`), arranca y descarga `baserow/backend`, `web-frontend`, `caddy`, `redis`, `pgvector` y `bash:4.4`. Puede chocar con el cupo de `carga-segura`, y el plan prohíbe subirlo.
    - **Corrección:** declarar en el plan que, si `carga-segura` aborta por cupo, la Tarea 2 queda «bloqueada por entorno». Se registra la salida real y no se reintenta con otro mecanismo.
    - El ensayo hace `docker compose pull db backend` antes de empezar, para que un fallo de red se distinga de un fallo del contrato.

13. **Riesgo previo de secretos (fuera del alcance, pero hay que avisarlo).** `backup-baserow.sh:138` y `restore-baserow.sh:118,147` pasan `-e PGPASSWORD="$DB_PASS"` en la línea de comandos de `docker`. La contraseña queda visible en `ps` del host.
    - **Corrección:** no arreglarlo en este plan, porque sería reescribir. Sí añadirlo a `## Fuera de alcance` como hallazgo pendiente y dejarlo indicado en `deploy/README.md`.

CRITICA: OBJECIONES
