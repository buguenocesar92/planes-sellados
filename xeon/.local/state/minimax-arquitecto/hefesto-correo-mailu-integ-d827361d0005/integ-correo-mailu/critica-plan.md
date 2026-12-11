# Crítica del plan `integ-correo-mailu`

El plan es la plantilla escrita para kits con scripts en Python (`backup.py`/`restore.py`/`check_backup.py`, `manifest.json`, age y base en contenedor). Este kit no funciona así: usa `scripts/backup-mailu.sh` y `scripts/restore-mailu.sh`, guarda SQLite dentro del volumen `data` y no tiene servidor de base. Si se ejecuta tal cual, el implementador o se bloquea o reescribe el contrato de respaldo en Python.

1. **Tarea 2 y verificación final: los comandos fallan siempre.**
   - `grep -cE "scripts/(backup|check_backup|restore)\.py" … -ge 3` y `python3 -m py_compile scripts/*.py` dan error: no hay ningún `.py`, y el patrón queda literal (diagnóstico, `plan.md:51-52`).
   - El paso final de la Tarea 4 (`plan.md:165`) tiene el mismo problema.
   - Además, empuja al implementador a crear scripts en Python, en contra de «no reescribir».
   - **Corrección:** cambiar ambos comandos por `bash -n scripts/*.sh tests/ensayo-restauracion.sh && shellcheck -S warning -x scripts/*.sh tests/ensayo-restauracion.sh && test "$(grep -cE 'scripts/(backup|restore)-mailu\.sh' tests/ensayo-restauracion.sh)" -ge 2`.

2. **El «contrato común» (`plan.md:119-121`) no corresponde al kit.**
   - **Lo que el kit cumple de otra forma** (no copia el `.env`, verifica sumas antes de escribir, exige destino vacío y valida las rutas del tar):
     - `backup-mailu.sh:186-188` escribe `manifiesto.txt`, `SHA256SUMS` y `.completo`.
     - `restore-mailu.sh:127-155` verifica antes de escribir.
     - `restore-mailu.sh:173-180` valida las rutas.
     - `restore-mailu.sh:221-241` exige destino vacío.
   - **Lo que no existe:** no hay `check_backup.py`, ni códigos 2/4, ni `--confirmar`, ni `restore-report.json`.
   - Con «si algo falta, corrección mínima», el implementador añadiría todo eso.
   - **Corrección:** reescribir el contrato para este kit:
     - Se cumple con: `SHA256SUMS` + `.completo` + `manifiesto.txt`; restauración que verifica sumas y rutas antes de escribir y aborta con volúmenes no vacíos sin `--force`.
     - Queda explícitamente fuera de alcance: `check_backup`, `manifest.json`, `--confirmar` y `restore-report.json`.

3. **Bloqueante: los scripts leen el `Mountpoint` del volumen directamente en el host.**
   - Ocurre en `backup-mailu.sh:225,240,249` y `restore-mailu.sh:203,215,283`.
   - `/var/lib/docker/volumes` es de root. Corriendo como usuario bajo `carga-segura`, `ls -A … 2>/dev/null` devuelve vacío y `backup` aborta con «volumen de correo VACIO» (`:241-242`). El ensayo no puede pasar.
   - **Corrección:** declararlo como «defecto real que impide el contrato» y autorizar este cambio mínimo y exacto:
     - Respaldo: `docker run --rm -v "$volumen_real":/v:ro <imagen fijada por digest> tar -C /v -cf - . > "$archivo_tar"`.
     - Comprobación de vacío: `docker run --rm -v "$volumen_real":/v:ro <img> sh -c 'ls -A /v'`.
     - Extracción: `docker run --rm -i -v "$volumen_real":/v <img> tar -C /v -xpf - < "$archivo"`.
   - Fijar la imagen en el plan (por ejemplo, `alpine` con su digest). Exigir un test bats que compruebe que no queda `Mountpoint` en `scripts/*.sh`.

4. **Riesgo alto: el respaldo puede levantar el stack completo y publicar el puerto 25.**
   - Con `DETENER=true`, `backup-mailu.sh:209-210` marca los servicios como detenidos y `relanzar_servicios` (`:95`, `:317`) ejecuta `docker compose up -d` al final.
   - En el ensayo eso descarga 8 imágenes y publica 25/80/443/465/587/993/4190 en `0.0.0.0` (`compose.yaml:37-65`). También crea la red fija `192.168.203.0/24` (`compose.yaml:242`), que puede chocar con redes ajenas.
   - **Corrección:** el ensayo llama obligatoriamente a `scripts/backup-mailu.sh --sin-parar "$DESTINO"` y la cabecera lo declara como límite. Añadir al ensayo `! grep -q 'up -d'` sobre su propio texto, y la regla «el ensayo nunca ejecuta `docker compose up`».

5. **Riesgo de tocar datos reales: el nombre del proyecto.**
   - Ambos scripts toman `COMPOSE_PROJECT_NAME` de `./.env` (en el directorio actual) y, si falta, usan `mailu` (`backup-mailu.sh:156-158`, `restore-mailu.sh:137-139`).
   - Si el `.env` sintético no lo define, o el ensayo no hace `cd` a la copia, se leen o escriben los volúmenes `mailu_*` reales del host.
   - **Corrección:** exigir lo siguiente:
     - El `.env` sintético contiene `COMPOSE_PROJECT_NAME=ensayo-mailu-$$`.
     - El ensayo hace `cd "$COPIA"` antes de llamar a los scripts.
     - Antes de llamarlos, un guardia aborta si `grep -c '^COMPOSE_PROJECT_NAME=ensayo-mailu-' .env` es distinto de 1.
     - El `trap` borra solo `docker volume ls -q --filter name=^ensayo-mailu-$$_`.
     - `DESTINO` es un `mktemp -d` fuera de la copia (`backup-mailu.sh:165-171` rechaza un destino dentro del kit o ya existente; el ensayo debe pasar una ruta nueva dentro de ese temporal).

6. **Las métricas del ensayo no aplican a Mailu.**
   - `seeded_rows`, `tables_after_drop` y la «base efímera en contenedor con TLS/rol» (`plan.md:124-133`) suponen un servidor de base.
   - **Corrección:**
     - Quitar la base en contenedor y el TLS.
     - Sembrar `main.db` sintético en el volumen `data` con `docker run … python:<tag>@sha256:… python -c 'import sqlite3…'` (tabla `testigo`, 1 fila). Declarar en la cabecera que el esquema es sintético, porque el admin no corre.
     - Sembrar 1 archivo por cada uno de los 7 volúmenes de `VOLUMENES_A_RESPALDAR` (`backup-mailu.sh:63-71`).
     - En vez de «vaciar», borrar los volúmenes (`docker volume rm`); `restore-mailu.sh` los recrea (`:273-276`).
     - `tables_after_drop` = número de tablas en `data/main.db` tras el borrado, es decir 0 porque el volumen no existe.
     - Salida exacta: `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`, `restored_files=7 (mail data dkim certs mailqueue filter webmail)`.
     - Además, comparar el contenido byte a byte con `cmp`.

7. **Llamada de red fuera de alcance.**
   - `backup-mailu.sh:196-202` abre `/dev/tcp/mx.gmail.com/25`. Eso choca con «no red salvo la descarga de imágenes» (`plan.md:180`).
   - **Corrección:** o se autoriza explícitamente en «Fuera de alcance», o se permite añadir `MAILU_SIN_SONDA_25=1` (cambio mínimo) y el ensayo lo exporta.

8. **Tarea 1: renderizar con `deploy/.env.example` lleno de placeholders rompe el render.**
   - La regla «solo nombres» más `__PLACEHOLDER__` produce `SUBNET=__PLACEHOLDER__`. compose-go valida `ipam.config.subnet` con el formato `subnet_ip_address`, así que `config -q` falla (`compose.yaml:242`).
   - Pasa lo mismo con `RESOLVER_IP` en `ipv4_address` (`:108`). Y con `include` no está claro que `--env-file` del padre interpole el archivo incluido.
   - Como todas las `${VAR}` del compose tienen `:-default`, el tercer test pasa sin comprobar nada.
   - **Corrección:**
     - (a) `deploy/.env.example` no declara `SUBNET`, `RESOLVER_IP`, `BIND4` ni `PUERTO_*` (tienen valor por defecto). En su lugar, un test exige que contenga todos los nombres de `.env.example` de la raíz salvo esa lista.
     - (b) La verificación copia la raíz a un `mktemp -d` con `deploy/` y el `.env` generado en la raíz de la copia (donde vive el `env_file: .env` del compose incluido), y ejecuta `docker compose --project-directory "$T/deploy" -f "$T/deploy/compose.yaml" config -q`.
     - (c) El paso de CI de la Tarea 4 usa exactamente ese mismo comando.

9. **Defecto previo que la receta debe documentar.**
   - `.env.example:88` pone `WEBMAIL=webmail` y lo describe como «subdominio». Pero `compose.yaml:216` lo usa para la ruta `./config/overrides/${WEBMAIL:-roundcube}`, y en Mailu `WEBMAIL` es el tipo de webmail (`roundcube`/`snappymail`/`none`).
   - Con el valor de ejemplo, el bind apunta a `config/overrides/webmail`, que no existe.
   - **Corrección:** declararlo en `deploy/README.md` y en el catálogo como «NO VERIFICADO / defecto conocido», o autorizar cambiar la línea a `WEBMAIL=roundcube` con un test bats. No dejarlo implícito.

10. **El test del catálogo (`plan.md:149-153`) es débil.**
    - `licencia`, `estado:` y `url:` sin anclar pasan aunque estén en un comentario.
    - **Corrección:** usar `grep -qE '^[[:space:]]+ensayo: tests/ensayo-restauracion\.sh$'`, `'^[[:space:]]+estado: no-desplegado$'`, `'^[[:space:]]+url: null$'` y `'^licencia:|^[[:space:]]+licencia:'` excluyendo las líneas `#`. Añadir `python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))' catalogo.yaml`.

11. **`VALIDACION.txt` es ambiguo.**
    - `plan.md:117` dice «si existe», el diagnóstico dice que FALTA, y el criterio de cierre heredado lo cuenta.
    - **Corrección:** «crear `VALIDACION.txt` con fecha, comando exacto y las líneas reales del ensayo», con un test que compruebe que contiene `restored_rows=1`.

12. **Tarea 4: hay que listar los huecos reales.**
    - La CI ya tiene `permissions`, gitleaks 8.18.4 y `bats tests/` (`ci.yml:8-9,29,98,101`). shellcheck y `bash -n` solo cubren `scripts/` (`:83-86`).
    - **Corrección:** el único cambio es (a) añadir `tests/*.sh` a shellcheck y `bash -n`, y (b) añadir el render de `deploy/` del punto 8. Nada más.

CRITICA: OBJECIONES
