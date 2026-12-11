Ya revisé el plan contra el código del kit. Les dejo las objeciones.

1. **La verificación de la Tarea 1 falla tal como está escrita.** `deploy/.env.example:2` declara `COMPOSE_PROJECT_NAME=`. El `sed` lo convierte en `__PLACEHOLDER__`, y `docker compose --env-file` usa ese valor como nombre de proyecto. Compose exige que ese nombre esté en minúsculas y empiece con letra o número, así que `config -q` sale distinto de 0. La raíz no tiene el problema porque `.env.example:1` trae `hefesto-agenda-cliente-demo`. Además, `$TMP_ENV` aparece dentro del comando de `verificar.sh` sin que nadie lo defina.
   **Corrección:** fijar el comando literal:
   `TMP_ENV=$(mktemp) && sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1placeholder/' deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc`.
   El marcador va en minúsculas (`placeholder`). La otra opción es reemplazar solo `COMPOSE_PROJECT_NAME` por `ensayo-render`.

2. **El ensayo de la Tarea 2 plantea una base "en contenedor propio" que los scripts no pueden usar.**
   - `scripts/backup.py:45,51,53,58` y `restore.py` trabajan con `docker compose ps/stop/exec db/run app` sobre el compose del kit.
   - Una base suelta `ensayo-…-$$` fuera de Compose hace fallar a `backup.py` con "app no esta activa".
   **Corrección:** escribirlo explícito:
   - El ensayo levanta el `compose.yaml` del kit en la copia temporal, con `COMPOSE_PROJECT_NAME=ensayo-agenda-$$` en el `.env` sintético. Con eso los volúmenes quedan como `ensayo-agenda-$$_database` y `ensayo-agenda-$$_storage`.
   - El `trap` hace `docker compose -p ensayo-agenda-$$ down -v --remove-orphans` y `rm -rf` de la copia.
   - No se usa TLS ni CA (MariaDB interno, red `backend`). La viñeta de TLS/`verify-full` no aplica a este kit y conviene borrarla para que el implementador no la invente.

3. **Faltan los requisitos del `.env` sintético, y sin ellos la app no arranca.** `container/configure.php:15-16` lanza una excepción si `ENCRYPTION_KEY` no son 64 caracteres hex o si `DB_PASSWORD` tiene menos de 24. `container/start.sh:3` corre con `set -eu`, así que el contenedor `app` muere y `backup.py:45` aborta.
   **Corrección:** especificar `ENCRYPTION_KEY=$(openssl rand -hex 32)`, `DB_PASSWORD=$(openssl rand -hex 16)` (32 caracteres), `DB_ROOT_PASSWORD=$(openssl rand -hex 16)` y `AGENDA_HOST=ensayo.invalid`. Nunca se imprimen.

4. **El estado de servicios que pide el plan es ambiguo.** Las reglas reales son estas:
   - `backup.py` exige `app` **y** `db` en marcha (`:45` y `exec db` en `:53`).
   - `restore.py` exige `app` parada (salida 5) **y** `db` en marcha, porque importa con `exec -T db`.
   - `restore.py` nunca vuelve a levantar `app`.

   "Antes de restore.py, ninguno si así lo exige" puede llevar a parar `db`, y la restauración fallaría.
   **Corrección:** secuencia literal:
   1. `up -d --build --wait db app`
   2. sembrar
   3. `backup.py` + `check_backup.py`
   4. `DROP TABLE` y vaciado del storage
   5. `docker compose stop app`
   6. `restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`
   7. contar las filas restauradas con `exec db`.

5. **"Vacía los volúmenes" y `restored_files=<n>` dan pie a errores.**
   - El volumen `database` no se respalda como archivos (es un dump). Vaciarlo reinicializa MariaDB.
   - `restore.py` ignora `index.html` y `.htaccess` (`GUARDAS_DE_DIRECTORIO`), y el tar restaurado los trae de vuelta, así que contar todos los archivos infla `n`.

   **Corrección:**
   - Vaciar solo `storage` con `run --rm --no-deps --entrypoint find app /var/www/html/storage -mindepth 1 -type f ! -name index.html ! -name .htaccess -delete`.
   - Sembrar un archivo de nombre único (`storage/ensayo-testigo.txt`).
   - Imprimir exactamente `restored_files=1 (storage)`, verificando que el contenido de ese archivo coincide.

6. **La fila testigo y `tables_after_drop` no están definidas.** Easy!Appointments crea su esquema con el asistente web (`/installation`); `configure.php` solo escribe la configuración.
   **Corrección:** declarar la base sintética en la cabecera. Usar `CREATE TABLE ensayo_testigo(id INT PRIMARY KEY, v VARCHAR(64))` en `easyappointments` con el usuario `hefesto_agenda` (`MYSQL_PWD="$MARIADB_PASSWORD"` dentro del contenedor, nunca en la línea de comandos del host) y una fila. `tables_after_drop` queda definido como `SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='easyappointments' AND table_name='ensayo_testigo'`.

7. **La verificación de la Tarea 2 no comprueba lo que dice comprobar.** `verificar.sh` solo guarda el código de salida. Un script que imprima las tres líneas con `echo` y salga 0 pasaría.
   **Corrección 1:** meter el `grep` dentro del comando:
   `out=$(/home/cesar/bin/carga-segura ensayo-hefesto-agenda-easyappointments-mariadb -- bash tests/ensayo-restauracion.sh) && for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 'restored_files=1 (storage)'; do grep -qxF "$l" <<<"$out" || exit 1; done`.
   **Corrección 2:** añadir una prueba en rojo, `verificar.sh … 2 --rojo` con `ENSAYO_OMITIR_RESTORE=1` (variable que el script debe soportar y que salta `restore.py`). Debe salir distinto de 0, lo que prueba que los conteos se miden y no se escriben fijos.

8. **El test de catálogo de la Tarea 3 pasa sin contenido real.**
   - `catalogo.yaml:10,22-26` ya tiene `licencia`, `despliegue`, `estado:` y `url:`.
   - Lo único nuevo es `ensayo_resultado:`, y cualquier valor lo satisface.
   - Además, `respaldo.prueba` (`catalogo.yaml:31-34`) ya afirma un resultado; dos claves quedarían diciendo lo mismo.

   **Corrección:**
   - El test exige `grep -qE '^[[:space:]]+ensayo:[[:space:]]+tests/ensayo-restauracion\.sh$'`, `[ -f "$RAIZ/tests/ensayo-restauracion.sh" ]` y `grep -qE 'ensayo_resultado:.*restored_rows=1'`.
   - Se actualiza `respaldo.prueba` en lugar de duplicarla, o se dice explícitamente que se conserva.
   - El `verificado` de `despliegue` ya existe con otra redacción: decir que no se toca.

9. **La Tarea 4 es ambigua sobre el render con `deploy/.env.example`.** `ci.yml:79` ya renderiza `deploy/compose.yaml`, pero con el `.env.example` de la raíz. El implementador puede darlo por cubierto o cambiarlo, y si lo cambia se topa con la objeción 1 también en CI. Lo que falta de verdad es shellcheck y `bash -n` sobre `tests/*.sh`, porque `ci.yml:112-114` solo mira `scripts/`.
   **Corrección:** decir que los únicos cambios son:
   - (a) un paso nuevo con `shellcheck -S warning -x tests/*.sh && for f in tests/*.sh; do bash -n "$f"; done`;
   - (b) en `ci.yml:79`, usar `deploy/.env.example` con el marcador en minúsculas de la objeción 1.

   Lo demás (`permissions`, gitleaks 8.18.4, `bats tests/`) ya existe y no se toca.

10. **El build deja una etiqueta compartida.** El ensayo construye `hefesto-agenda:1.6.0` (`compose.yaml:21-22`), una etiqueta global del host que no lleva prefijo `ensayo-`. Eso contradice "recursos propios y efímeros" de `## Docker permitido`.
    **Corrección:** en la copia temporal, un `compose.override.yaml` del ensayo (`app: image: ensayo-agenda-$$:local`), cargado con `COMPOSE_FILE=compose.yaml:compose.override.yaml` en el `.env` sintético. Esto funciona porque `backup.py:27-28` no pasa `-f`. El `trap` lo borra con `docker image rm`.

11. **`VALIDACION.txt` queda indefinido.** El diagnóstico (`plan.md:28`) lo marca como "FALTA" y la Tarea 2 dice "si existe", así que nunca se crea, aunque la crítica previa lo había incorporado como criterio.
    **Corrección:** decidirlo. Crear `VALIDACION.txt` con fecha, comando y las cuatro líneas reales del ensayo, o quitarlo del plan.

12. **Los tests de `receta.bats` no tienen fase roja.** Los tres primeros pasan contra el estado actual: `deploy/compose.yaml` es la forma (A) y `deploy/.env.example` ya declara las cuatro variables `:?`. No hay rojo verificable.
    **Corrección:** asumirlo en el plan: registrar con `verificar.sh 1 --rojo` una mutación temporal (por ejemplo, sobre una copia en `$BATS_TEST_TMPDIR`, quitar `ENCRYPTION_KEY`), o declarar que la Tarea 1 es de regresión y no de TDD.

CRITICA: OBJECIONES
