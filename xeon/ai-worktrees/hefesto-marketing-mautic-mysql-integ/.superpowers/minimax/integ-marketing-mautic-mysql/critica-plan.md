He revisado el plan contra el código real. Tiene objeciones de fondo: la Tarea 2 se basa en un contrato de respaldo en Python que este kit no tiene, y tal como está escrito no se puede ejecutar.

1. **Tarea 2 llama a scripts que no existen.** `plan.md:129` y `plan.md:138` exigen `scripts/backup.py`, `scripts/check_backup.py` y `scripts/restore.py`, y la verificación pide que aparezcan al menos 3 veces en el ensayo. El diagnóstico del propio plan (`plan.md:28`) dice que faltan. El kit solo trae `scripts/backup.sh` (`scripts/backup.sh:1-26`, que se llama desde `scripts/manage.sh:27`). No hay script de restauración: `docs/RESPALDO-Y-TRASPASO.md:7` solo describe pasos manuales. Además, `plan.md:117` prohíbe crearlos salvo que «un defecto real impida el contrato», así que el constructor queda sin salida.
   **Corrección:** fijar el contrato para este kit:
   - el respaldo es `bash scripts/backup.sh` y no se toca;
   - se crea `scripts/restore.sh`, que pide `--confirmar CONFIRMAR_RESTAURACION`, valida `SHA256SUMS` con `sha256sum -c` antes de escribir, exige destino vacío y hace lo que ya describe `RESPALDO-Y-TRASPASO.md:7`: importar `database.sql`, extraer el tar con dueño `www-data` y quitar `config/.hefesto-ready` hasta que pase `ready.php`;
   - `check_backup` puede ser un modo `--verificar` del mismo script;
   - el grep de verificación pasa a ser `grep -cE 'scripts/(backup|restore)\.sh'` con resultado mayor o igual a 2, más un `shellcheck` sobre `scripts/restore.sh`.

2. **`backup.sh` no se puede ejecutar sin una instalación completa de Mautic.** `scripts/backup.sh:9` aborta si `web`, `proxy`, `cron` o `worker` no están corriendo. `web` solo queda sano si existe `config/.hefesto-ready` (`compose.yaml:65`), y ese archivo lo crea `manage.sh install` (`scripts/manage.sh:9-15`). Por eso no aplica la vía de «base sintética» de `plan.md:133`.
   **Corrección:** el ensayo debe seguir esta secuencia:
   1. `manage.sh prepare`;
   2. `manage.sh install`;
   3. sembrar la fila testigo con `docker compose exec -T db mysql` en una tabla propia (por ejemplo `hefesto_ensayo`), no en tablas de Mautic;
   4. sembrar 1 archivo en cada uno de `config`, `logs`, `files` e `images`;
   5. `backup.sh`, luego `down -v`, luego `restore.sh`, luego las comprobaciones.

   Hay que aceptar explícitamente que se construye la imagen desde `mautic/mautic:7.2.1-20260923-apache` (`Dockerfile:1`). El `.env` sintético tiene que pasar `preflight.php:3-10`: valores sin la cadena `REEMPLAZAR`, `ADMIN_PASSWORD` de 32 caracteres o más, `MARKETING_HOST` sin esquema (por ejemplo `ensayo.invalid`) y `TRUSTED_PROXIES` distinto de `0.0.0.0/0`. `MAILER_DSN` debe quedar en `null://null`.

3. **No se dice cómo los recursos de compose quedan aislados y efímeros.** `backup.sh` y `manage.sh` llaman a `docker compose` sin `-p` (`backup.sh:5`, `manage.sh:4`). El nombre del proyecto saldría del directorio temporal, sin el prefijo `ensayo-` que exige `plan.md:70`. Además, `build: .` etiqueta la imagen global `hefesto-marketing-mautic:7.2.1` (`compose.yaml:23,58`).
   **Corrección:**
   - `export COMPOSE_PROJECT_NAME=ensayo-mautic-$$` antes de cualquier llamada;
   - un `trap` que ejecute `docker compose down -v --remove-orphans` con ese proyecto;
   - declarar en `## Docker permitido` que se construye la etiqueta local `hefesto-marketing-mautic:7.2.1` y que no se borra (o retaguearla como `ensayo-...`).

4. **El contrato pide que nada salga en claro, pero `backup.sh` saca secretos en claro.** `backup.sh:14` mete `config/` (con `local.php`, que contiene `secret_key` y la clave de la base) sin cifrar en el tar, y lo reconoce en `backup.sh:26`. Eso choca con «el `.env` nunca sale en claro» y con «4 secreto en claro» (`plan.md:120-121`).
   **Corrección:** decidirlo en el plan. Una opción es dejarlo como límite documentado en `deploy/README.md` y en el catálogo («respaldo en claro; cifrar con age fuera del VPS»). La otra es añadir un paso `age -r` opcional en un script nuevo, sin modificar `backup.sh`. No dejarlo a criterio del constructor.

5. **La verificación de la Tarea 1 no funciona.** En `plan.md:110-112`, `TMP_ENV` no se define dentro del comando que recibe `verificar.sh`: llega vacío y `--env-file ""` falla. Además, con las variables vacías los `${VAR:?}` (`compose.yaml:6,30,34,46-49`) abortan el render.
   **Corrección:** poner la creación del archivo dentro del comando:
   ```
   'TMP_ENV=$(mktemp) && trap "rm -f $TMP_ENV" EXIT && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)$/\1__PLACEHOLDER__/" deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'
   ```

6. **La forma de `deploy/compose.yaml` queda abierta y el test solo cubre una.** `plan.md:78-87` ofrece las formas A, B y C, pero el kit no tiene ninguna y el test escrito solo valida la A.
   **Corrección:** fijar la forma (A) (`include: - ../compose.yaml`) y quitar B y C del plan. Añadir al bats un test que ejecute `bash scripts/coolify-check.sh` (o justificar su ausencia), porque ese contrato existe en `scripts/coolify-check.sh:1-191`.

7. **La CI de la Tarea 4 fallaría al renderizar con `deploy/.env.example`.** Los valores vacíos chocan con los `:?`, como en el punto 5.
   **Corrección:** el paso de CI debe usar la misma sustitución por `__PLACEHOLDER__`, o renderizar con el `.env.example` de la raíz como hace gokapi (`ci.yml:33`).

   Además, al copiar el workflow de gokapi (`hefesto-transferencias-gokapi-sqlite/.github/workflows/ci.yml:25-45`):
   - quitar `age` de la instalación;
   - extender `shellcheck` y `bash -n` a `tests/*.sh`;
   - no conservar la rama `coolify` sin motivo.

   La Tarea 4 no verifica en local lo mismo que correrá la CI. Añadir: `shellcheck -S warning -x scripts/*.sh tests/*.sh && for f in scripts/*.sh tests/*.sh; do bash -n "$f"; done` con salida 0. Hoy nada impide que `backup.sh`, `manage.sh` o `coolify-check.sh` rompan la CI al primer push.

8. **El test del catálogo pasa aunque el ensayo no se haya hecho.** En `plan.md:150-154`, los greps sin ancla de `licencia`, `estado:` y `url:` pasan con cualquier contenido, y `ensayo_resultado:` pasa con texto inventado.
   **Corrección:**
   ```
   grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1' catalogo.yaml && grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado' catalogo.yaml
   ```
   Fijar también las licencias concretas que se esperan (Mautic GPL-3.0, MySQL GPL-2.0, nginx BSD-2-Clause) o `NO VERIFICADO`. Sobre el digest: el compose no fija ninguno, y la imagen base está en `Dockerfile:1` sin digest. Decir que se registre esa etiqueta y `digest: NO VERIFICADO`.

9. **Se pide actualizar un archivo que no existe y se deja sin tocar el que sí existe.** `plan.md:118-119` habla de `VALIDACION.txt`, pero el kit tiene `VALIDACION.md`, y su línea 5 dice que la restauración no se ha probado.
   **Corrección:** actualizar `VALIDACION.md` con fecha, comando y las líneas reales del ensayo, y quitar la afirmación de «restauración sin probar».

10. **La verificación de la Tarea 2 no compara lo restaurado con lo sembrado.** El criterio de `plan.md:136-137` solo busca las cadenas en la salida; un `echo` las cumple.
    **Corrección:** exigir que el ensayo calcule `restored_rows` con `SELECT COUNT(*)` sobre la base restaurada y `restored_files` comparando el sha256 de cada archivo testigo antes y después. También que la verificación compruebe `restored_files=4 (config logs files images)`.

CRITICA: OBJECIONES
