Revisé el plan contra el código del kit en la rama `feature/integracion-ensayo-6dic`. La receta y la CI van bien encaminadas. El fallo grave está en la Tarea 2: tal como está redactada, el ensayo no puede pasar. Además, varias verificaciones pasarían aunque el trabajo estuviera mal.

**Objeciones**

1. **Tarea 2: «borra la tabla» hace fallar `restore.py`.** `scripts/restore.py:55-62` cuenta todas las tablas de la base y aborta con salida 5 si queda alguna. La base de Snipe-IT real tiene unas 62 tablas (`catalogo.yaml:32`). Si el implementador borra solo la tabla testigo, la restauración aborta siempre.
   **Corrección:** con `app` detenida, ejecutar `DROP DATABASE snipeit; CREATE DATABASE snipeit;` vía `docker compose exec -T db` con el usuario del kit, que tiene todos los permisos sobre `snipeit`. `tables_after_drop` debe medirse con la misma consulta de `restore.py:58-59` (`COUNT(*) FROM information_schema.tables WHERE table_schema=DATABASE()`).

2. **Tarea 2: el plan describe una base en «contenedor propio», pero el kit funciona con `docker compose`.** `backup.py:28-41` exige que `app` esté corriendo en el proyecto Compose del directorio. `restore.py:43-51` usa `docker compose run app` y `exec db`. No sirve un contenedor suelto.
   **Corrección:** el `.env` sintético de la copia temporal debe fijar `COMPOSE_PROJECT_NAME=ensayo-activos-$$`. Así se cumple la regla de nombres de «Docker permitido». Con eso:
   - se levanta el stack completo con `docker compose up -d --wait --wait-timeout 600`, porque el `start_period` de la app es de 180 s y sus migraciones corren al arrancar (`compose.yaml:66-71`);
   - el `trap` ejecuta `docker compose down -v --remove-orphans` desde la copia.

   Además hay que fijar los valores sintéticos:
   - `APP_KEY=base64:$(openssl rand -base64 32)`; si no tiene ese formato, Laravel no arranca y `backup.py:38` falla;
   - `ASSETS_HOST=ensayo.invalid`;
   - `DB_PASSWORD` y `DB_ROOT_PASSWORD` con `openssl rand -hex 16`.

3. **Tarea 2: falta la secuencia de servicios.** `backup.py:62-63` vuelve a arrancar `app` en su `finally`. `restore.py:43-45` exige `app` detenida.
   **Corrección:** fijar el orden:
   - `up --wait`;
   - sembrar la fila y el archivo;
   - correr `backup.py` y luego `check_backup.py`;
   - `docker compose stop app`;
   - recrear la base (objeción 1);
   - vaciar el almacenamiento con `docker compose run --rm --no-deps -T --entrypoint sh app -c 'find /var/lib/snipeit -mindepth 1 -type f -delete'`;
   - correr `restore.py --confirmar CONFIRMAR_RESTAURACION`.

   No se debe arrancar `app` entre el vaciado y la restauración: al iniciar, la app regenera archivos en `/var/lib/snipeit`, y `restore.py:49-54` abortaría.

4. **Tarea 2: `restored_files` y «exactamente lo sembrado» son ambiguos.** `storage.tar.gz` incluye los archivos que genera la propia imagen (claves en `keys/`), no solo el testigo. Además, solo el volumen `storage` se respalda como archivos; la base viaja como `database.sql` (`backup.py:47-54`).
   **Corrección:** imprimir `restored_files=1 (storage)` solo si el `sha256` del archivo testigo restaurado coincide con el sembrado, y salir distinto de 0 en caso contrario. La fila testigo va en una tabla propia, `ensayo_testigo`, dentro de `snipeit`, y `restored_rows` es `SELECT COUNT(*)` sobre ella.

5. **Tarea 2: la verificación no comprueba lo que dice comprobar.** `verificar.sh` guarda solo el código de salida. Que «la salida contiene `seeded_rows=1`…» no lo verifica nadie. La segunda verificación cuenta las apariciones de `scripts/…py` con `grep -c`, y un comentario basta para pasarla.
   **Corrección:** usar un comando que falle si faltan las líneas:
   `bash -c 'set -o pipefail; /home/cesar/bin/carga-segura ensayo-hefesto-activos-snipeit-mariadb -- bash tests/ensayo-restauracion.sh 2>&1 | tee /tmp/ensayo-activos.out; rc=$?; [ $rc -eq 0 ] && grep -qx seeded_rows=1 /tmp/ensayo-activos.out && grep -qx tables_after_drop=0 /tmp/ensayo-activos.out && grep -qx restored_rows=1 /tmp/ensayo-activos.out && grep -qE "^restored_files=1 \(storage\)$" /tmp/ensayo-activos.out'`.
   El `grep -c` debe ignorar comentarios: `grep -vE '^\s*#' tests/ensayo-restauracion.sh | grep -cE 'python3 .*scripts/(backup|check_backup|restore)\.py'`.

6. **Tarea 1: la verificación usa `$TMP_ENV` sin definirlo.** El plan lo describe en prosa, pero la orden que recibe `verificar.sh` no lo crea, así que llega vacía.
   **Corrección:** hacer la orden autocontenida:
   `bash -c 'set -e; T=$(mktemp); trap "rm -f $T" EXIT; sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T"; bats tests/receta.bats; docker compose --env-file "$T" -f deploy/compose.yaml config -q'`.
   **Riesgo adicional:** `deploy/compose.yaml` es un `include` de `../compose.yaml`, y Compose puede cargar el `.env` del directorio incluido, es decir, la raíz del worktree. Para no leer un `.env` real, renderizar en una copia temporal de `compose.yaml` y `deploy/` que no tenga `.env`.

7. **Tarea 1: el test de receta ya pasa antes de empezar.** `deploy/compose.yaml:1-2` tiene la forma (A) y `deploy/.env.example:1-7` ya declara `APP_KEY`, `ASSETS_HOST`, `DB_PASSWORD` y `DB_ROOT_PASSWORD`. No hay fase roja y el test no detecta nada nuevo.
   **Corrección:** declararlo como test de contrato sin fase roja, para que la revisión no lo rechace. Añadir también un test de que toda variable de `deploy/.env.example` existe en `compose.yaml` o en la lista de Coolify. Hoy `DB_VOLUME` y `STORAGE_VOLUME` (`deploy/.env.example:6-7`) no aparecen en `compose.yaml`: o se documentan como usadas por Coolify o se eliminan.

8. **Tarea 3: el plan contradice el catálogo actual y su test es débil.**
   - `catalogo.yaml:21-25` ya tiene `despliegue`, con un texto de `verificado` distinto al que dicta el plan.
   - `catalogo.yaml:30-34` (`respaldo.prueba`) ya afirma un ensayo con `restored_rows=1` que el repositorio no contiene.
   - El test busca claves sueltas como `licencia`, `estado:` y `url:`, que ya están; solo `ensayo_resultado:` es nueva, y no se revisa su contenido.

   **Corrección:**
   - conservar el `despliegue.verificado` existente;
   - sustituir el texto de `respaldo.prueba` por uno que remita a `ensayo_resultado`, para no dejar dos afirmaciones sin respaldo;
   - el test debe leer el YAML con Python y afirmar que `respaldo.ensayo == "tests/ensayo-restauracion.sh"`, que ese archivo existe, y que `respaldo.ensayo_resultado` contiene `restored_rows=1` y `tables_after_drop=0`;
   - fijar la clave del digest: `software.digest: sha256:973da940…`, copiada literal de `compose.yaml:21`.

9. **Tarea 4: no está claro qué cambiar en la CI.** El paso «La receta de deploy renderiza» (`.github/workflows/ci.yml:70-80`) usa el `.env.example` de la raíz, que tiene valores, no `deploy/.env.example`. Así, la CI nunca detecta que a la receta le falte una variable.
   **Corrección:** añadir un paso nuevo, sin editar los que existen, que renderice `deploy/compose.yaml` con `deploy/.env.example` y los vacíos sustituidos. Añadir también un paso nuevo con `shellcheck -S warning` y `bash -n` sobre `tests/*.sh`.

10. **`VALIDACION.txt` queda sin decisión.** El diagnóstico dice FALTA y la Tarea 2 dice «si existe», así que el implementador no lo creará. Sin embargo, el preámbulo lo presenta como objeción incorporada.
    **Corrección:** decidirlo explícitamente. O se crea en la Tarea 2 con fecha, comando y las cuatro líneas reales del ensayo, o se pasa a «Fuera de alcance».

11. **Tarea 2: un receptor `age` heredado puede colarse en el ensayo.** `respaldo_contrato.py:87-91` lee `AGE_RECIPIENT` y `SOPS_AGE_RECIPIENT` del entorno.
    **Corrección:** el ensayo hace `unset AGE_RECIPIENT SOPS_AGE_RECIPIENT`. Si se ejercita el cifrado, debe exportar solo una clave pública creada con `age-keygen` en el directorio temporal, que se borra en el `trap`.

CRITICA: OBJECIONES
