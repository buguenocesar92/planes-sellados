Revisé el plan contra el código real del worktree. HEAD = `hefesto/develop` = `e578a2b`. El plan tiene un fallo de fondo: tal como está, el ensayo de la Tarea 2 puede salir verde aunque el respaldo no guarde ni una tabla de Moodle. Hay además varias instrucciones que chocan con lo que de verdad hay en el repo.

## Objeciones

**1. Bloqueante: el respaldo vuelca el esquema equivocado y el ensayo no lo detectaría**
- **Qué pasa:** Moodle guarda sus tablas en el esquema `moodle` (`docker/config.php:26-27`: `'dbschema' => 'moodle'`; `sql/01-supabase.sql:16,19`: el esquema se crea y queda como `search_path` del rol). Pero el respaldo solo vuelca `public` (`scripts/kit.json:30-41`: `pg_dump ... --schema=public`). Y la restauración solo comprueba que `public` esté vacío y filtra la línea `SCHEMA - public` (`scripts/restore_db.py:107-116`).
- **Por qué el plan no lo detecta:** permite una «base sintética» (línea 151-152) sin decir en qué esquema va la fila testigo. Si la siembra en `public`, el ensayo da `restored_rows=1` aunque en producción los datos de Moodle nunca se respalden.
- **Corrección. Añadir a la Tarea 2:**
  - El ensayo aplica el equivalente de `sql/01-supabase.sql`: crea los roles `anon` y `authenticated` si no existen, porque `postgres:17` no los trae, y usa una contraseña desechable de 32 caracteres o más.
  - Siembra la fila testigo como `moodle_app` en `moodle.mdl_ensayo_testigo`.
  - Comprueba con `SELECT count(*) FROM pg_tables WHERE schemaname='moodle'`.
  - Corrección mínima obligatoria: en `kit.json`, `--schema=moodle`. En `restore_db.py:108` y `:116`, cambiar `public` por `moodle`. El esquema `moodle` lo crea antes el script SQL, así que se filtra su línea `SCHEMA`.
  - Test bats nuevo en `tests/backup_restore.bats` que compruebe que el comando de `public.dump`/`kit.json` contiene `--schema=moodle`. Renombrar la pieza a `moodle.dump` es opcional; si se hace, actualizar `piezas`, `pasos` y `restore_db.py:101`.

**2. La base de destino está fija en el código**
- **Qué pasa:** `scripts/restore_db.py:126` usa `--dbname=postgres` y pisa el `PGDATABASE=${DB_NAME}` de `dbtools`. Si `DB_NAME≠postgres`, el respaldo se toma de una base y se restaura en otra.
- **Corrección:** quitar `--dbname=postgres`, porque libpq ya toma `PGDATABASE`. El ensayo usa un `DB_NAME` distinto de `postgres`, por ejemplo `ensayo_moodle`, para que el defecto aparezca. Si se decide mantener `postgres`, el plan debe decirlo y cambiar el ensayo a `DB_NAME=postgres` de forma explícita.

**3. La restauración de archivos está en otro script que el plan no nombra**
- **Qué pasa:** `scripts/restore.py:3` solo importa `restore_db.main`. La restauración de `moodledata` está en `scripts/restore_files.py`, que el plan no menciona. Con el texto actual, el implementador llama a `restore.py` y nunca restaura los archivos, o termina restaurándolos con `tar`/`docker cp` directos, lo que el propio plan prohíbe.
- **Corrección:** el ensayo llama, en este orden, a `backup.py`, `check_backup.py`, `restore.py --confirmar CONFIRMAR_RESTAURACION` y `restore_files.py --confirmar CONFIRMAR_RESTAURACION`. Antes de restaurar hace `docker compose stop web` y vacía el volumen; `restore_files.py:76` lo exige vacío. La verificación de la línea 156 pasa a `grep -cE "scripts/(backup|check_backup|restore|restore_files)\.py" ... -ge 4`, contando solo líneas que no sean comentario: `grep -vE '^\s*#' | grep -cE ...`.

**4. Faltan las condiciones de ejecución que exigen los scripts del kit**
- **Qué exigen los scripts:**
  - `backup.py:66-70` exige un `.env` en la raíz de la copia.
  - `backup.py:73-78` exige `web` en ejecución (`kit.json:9-11`).
  - `web` usa `build: .`, y el `Dockerfile:8-12` descarga `moodle-5.3.tgz` de download.moodle.org. Eso choca con «no red salvo la descarga de imágenes» (línea 199).
  - La imagen tiene una etiqueta global fija, `hefesto-academia-moodle:5.3` (`compose.yaml:3`).
  - `dbtools` y la base deben compartir red y escuchar en 5432 (`compose.yaml:8,51`).
- **Corrección, a escribir en la Tarea 2:**
  - Se permite el build de la imagen con la descarga verificada por sha256 del `Dockerfile`.
  - `COMPOSE_PROJECT_NAME=ensayo-academia-$$`.
  - Un `compose.override.yaml` en la copia temporal conecta `web` y `dbtools` a la red externa `ensayo-net-$$`, donde corre el PostgreSQL efímero con alias `ensayo-db`. `backup.py` y `restore_*.py` llaman a `docker compose` sin `-f`, así que el override se toma solo.
  - `DB_HOST=ensayo-db`.
  - El `trap` hace `docker compose down -v --remove-orphans`, `docker rm -f` del contenedor de base y `docker network rm`.
  - Se decide si la imagen `hefesto-academia-moodle:5.3` se conserva o se borra.

**5. TLS sin fijar**
- **Qué pasa:** `dbtools` usa `PGSSLMODE=${DB_SSLMODE:-require}` (`compose.yaml:55`), y `postgres:17-alpine` arranca sin SSL, así que `require` falla. El plan solo habla de TLS para `verify-full`.
- **Corrección:** el ensayo arranca PostgreSQL con `ssl=on` y un certificado de servidor desechable (`openssl`, SAN `DNS:ensayo-db`) y usa `DB_SSLMODE=require`. Si prefiere `verify-full`, deja la CA en `certs/supabase-ca.crt` de la copia temporal. Nunca usar `disable`.

**6. La verificación de la Tarea 2 no comprueba la salida**
- **Qué pasa:** `verificar.sh` guarda el código de salida, no el contenido. «La salida contiene…» (línea 155) queda sin comprobar, y `restored_files` no se comprueba nunca.
- **Corrección:** comando único:
  ```
  out=$(/home/cesar/bin/carga-segura ensayo-hefesto-academia-moodle-supabase -- bash tests/ensayo-restauracion.sh) || exit 1; printf '%s\n' "$out"; for l in seeded_rows=1 tables_after_drop=0 restored_rows=1; do grep -qx "$l" <<<"$out" || exit 1; done; grep -qE '^restored_files=[1-9][0-9]* \(moodledata\)$' <<<"$out"
  ```

**7. Shellcheck: la CI es más estricta que la verificación**
- **Qué pasa:** la CI corre `shellcheck -S style -x` sobre `tests` (`.github/workflows/ci.yml:19-20`). La Tarea 2 verifica con `-S warning`, así que el ensayo puede pasar en local y romper la CI.
- **Corrección:** la Tarea 2 usa `shellcheck -S style -x tests/ensayo-restauracion.sh`.

**8. Tres archivos empiezan con un `+` sobrante, y el diagnóstico no lo menciona**
- **Dónde:** `deploy/.env.example:1` (`+MOODLE_URL=`), `deploy/README.md:1` (`+# Receta…`) y `catalogo.yaml:1` (`+id:`, lo que crea la clave `+id` en vez de `id`).
- **Consecuencia:** el tercer test de `receta.bats` y el `config -q` con `TMP_ENV` fallarán por `MOODLE_URL`, y el implementador no sabrá si puede «reescribir».
- **Corrección:** añadir al diagnóstico y a la Tarea 1 y la Tarea 3: «quitar el `+` inicial de esos tres archivos». Añadir un test en `receta.bats`: `! grep -qE '^\+' "$RAIZ/catalogo.yaml" "$RAIZ/deploy/.env.example" "$RAIZ/deploy/README.md"`.

**9. `$TMP_ENV` no está definido en el comando que se registra**
- **Qué pasa:** el comando de la Tarea 1 (línea 130) va entre comillas simples, y nada garantiza que `verificar.sh` herede `TMP_ENV` ni que el archivo se borre.
- **Corrección:** comando autocontenido:
  ```
  T=$(mktemp) && sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' deploy/.env.example >"$T" && bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q; rc=$?; rm -f "$T"; exit $rc
  ```
  Ojo: con `__PLACEHOLDER__` no hay `https://`, pero `config` no valida eso, así que vale.

**10. El test del catálogo contradice «conserva sus claves»**
- **Qué pasa:** el `catalogo.yaml` real usa `recipe:` (línea 5), `nombre:`, y `estado:`/`url:` de primer nivel. No tiene `software:` ni `despliegue:`. El test exige `^receta:` y `^software:`, y sus `grep` de `estado:`/`url:`/`licencia` ya pasan con las claves existentes o con un comentario. El resultado es un test débil y una instrucción ambigua: ¿duplicar o renombrar?
- **Corrección:** decidirlo en el plan:
  - Renombrar `recipe` a `receta`, o hacer que el test acepte `^(receta|recipe):`.
  - Añadir `software:` con `nombre`, `version: "5.3"` y `licencia: GPL-3.0-or-later` (verificable en el `LICENSE` del kit/upstream; si no se verifica, `NO VERIFICADO`).
  - Eliminar el `estado: pendiente-verificacion-coolify` y el `url: null` de primer nivel en favor de `despliegue.estado`/`despliegue.url`, para que no haya dos estados contradictorios.
  - Validar con un parser en vez de `grep`:
    ```
    python3 -c "import yaml,sys;d=yaml.safe_load(open('catalogo.yaml'));assert d['id']=='hefesto-academia-moodle-supabase';assert d['despliegue']['estado'] and 'url' in d['despliegue'];assert d['respaldo']['ensayo_resultado'];assert d['software']['licencia']"
    ```
    (comprobar antes que PyYAML está disponible).

**11. `VALIDACION.txt` no existe; el kit tiene `VALIDACION.md`**
- **Qué pasa:** «si existe» (línea 136) deja el resultado del ensayo sin registrar.
- **Corrección:** «añadir a `VALIDACION.md` una sección `## Ensayo de restauración 2026-12-06` con el comando y las cuatro líneas reales; no crear `VALIDACION.txt`».

**12. La Tarea 4 describe un workflow que no existe**
- **No hay job `trivy`** (`ci.yml` tiene un solo job, `pruebas`).
- **El YAML está roto:** en `ci.yml:22-23`, `run: |` va seguido de una línea con la misma indentación que la clave, así que el workflow no parsea. La regla «el ÚNICO cambio permitido es añadir» impide arreglarlo.
- **Gitleaks ya existe** en 8.21.2 (`ci.yml:28`). El plan pide 8.18.4 y, con su redacción, el implementador añadiría un segundo paso.
- **El render actual usa la raíz:** `--env-file .env.example -f compose.yaml`, no `deploy/`.
- **Corrección:**
  - Permitir explícitamente indentar la línea 23.
  - Añadir un paso que renderice `deploy/compose.yaml` con el `.env.example` de `deploy/` y los placeholders.
  - Conservar gitleaks 8.21.2 y añadir `with: fetch-depth: 0` al checkout, para que escanee el historial (lo exige la regla 9 de `docs/CONTRATO-RESPALDO.md`).
  - Añadir `bash -n tests/*.sh`.
  - Borrar la mención a `trivy`.
  - Verificación: `python3 -c "import yaml;yaml.safe_load(open('.github/workflows/ci.yml'))"`.

**13. El contrato pide rechazar un destino no vacío y ningún test lo prueba**
- **Qué pasa:** la regla 7 del contrato y la línea 140 del plan lo exigen, pero `tests/backup_restore.bats` no lo comprueba.
- **Corrección:** en la Tarea 2, el ensayo intenta restaurar sobre un destino ya restaurado, verifica que `restore.py` y `restore_files.py` salen distinto de 0, e imprime `nonempty_rejected=1`, que se añade al `grep` de la objeción 6.

**14. Contradicciones menores**
- `deploy/README.md:13` manda ejecutar `config` con `-f compose.yaml` desde `deploy/`, lo que en realidad renderiza la receta. Corregir a `-f deploy/compose.yaml --env-file deploy/.env.example` desde la raíz del repo.
- `python3 -m py_compile scripts/*.py` deja `scripts/__pycache__`. Confirmar que está en `.gitignore`, o usar `PYTHONDONTWRITEBYTECODE=1 python3 -c "import py_compile,glob;[py_compile.compile(f,doraise=True) for f in glob.glob('scripts/*.py')]"`.

CRITICA: OBJECIONES
