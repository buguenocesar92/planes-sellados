# Plan: cierre de integración del Grupo A, hefesto-activos-snipeit-mariadb (versión 3, corrige la revisión 2)

Repo: `/home/cesar/ai-worktrees/hefesto-activos-snipeit-mariadb-minimax-cierre`, rama `feature/integracion-activos-cierre`, base `8b6a50d`. Aquí no se hace push, PR ni merge: eso lo hace el coordinador.

Objetivo: los cinco puntos del Grupo A, cada uno con evidencia propia y repetible:
1. Una sola receta de despliegue.
2. Un contrato de respaldo probado de verdad: restaurar sobre una base vacía y un almacenamiento vacío.
3. Secretos solo por variable de entorno.
4. Una entrada en el catálogo del portal.
5. El estado real del despliegue en Coolify.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada comando de verificación se corre **desde la raíz del repo**.

## Datos de cliente: no

## Diagnóstico

Lo que ya se cumplió (se conserva):
- **Tarea 1 (receta).** `tests/receta.bats:39-76` tiene las 4 pruebas nuevas y están en verde. `deploy/README.md:15-17` renderiza `deploy/compose.yaml`. Lo único que falta es la **evidencia de la fase roja** (revisión 2, ítem 8).
- **Tarea 3 (`tests/secretos.bats`).** Cumplida.
- **Tarea 4 (`tests/catalogo.bats`).** Cumplida.

Lo que la revisión 2 encontró mal, verificado hoy en el código:
1. **`scripts/restore.py:8-12, 67-113, 131-137` incumple la regla 6 del contrato.**
   - Hoy acepta un destino con datos («estado inicial») y hace `DROP TABLE` (`borrar_tablas`).
   - `docs/CONTRATO-RESPALDO.md:27-30` exige un **destino vacío** y dice «Nunca vacía ni sobrescribe datos existentes».
   - Dependen de ese cambio:
     - `scripts/linea_base.py` (nuevo);
     - el campo `filas` de `scripts/backup.py`;
     - `scripts/check_backup.py`;
     - `tests/stubs/docker`;
     - las pruebas `tests/backup_restore.bats:157-236`.
   - Nada de eso estaba en el plan: se revierte a `8b6a50d`.
   - El `restore.py` de la base (el mismo que `/home/cesar/ai-worktrees/hefesto-activos-snipeit-mariadb-integ/scripts/restore.py:46-62`) exige 0 tablas y 0 archivos. Solo cuenta archivos (`-type f`), así que los directorios `keys/` y `ssl/` que la imagen repone no bloquean.
2. **`tests/ensayo-restauracion.sh:112-121` no prueba nada.**
   - No recrea la base, solo borra el archivo sembrado. La fila testigo nunca sale del destino, así que `restored_rows=1` es verdadero aunque `restore.py` no haga nada.
   - La cabecera (`:9-10`) dice lo contrario. `:17-18` y `deploy/README.md:53` nombran una ruta personal (`/home/cesar/bin/carga-segura`).
   - El ensayo de la sesión del 6-dic (`…-integ/tests/ensayo-restauracion.sh:100-106`) sí hacía `DROP DATABASE` y `CREATE DATABASE`, y borraba los archivos con `find … -type f -delete`.
3. **`catalogo.yaml:34-39`** dice «se recrea la base vacia (0 tablas)», pero la última corrida imprimió `tables_del_destino=62`. Es falso.
4. **`deploy/README.md:28-57`** documenta el «estado inicial» y que se restaura «sin vaciarlo», lo que contradice el contrato.
5. **No hay evidencia del criterio 4 de la Tarea 2:** falta comprobar que no quedan contenedores, volúmenes ni respaldos.
6. **`deploy/README.md:59-64`** no registra el resultado de la consulta a Coolify (criterio 3 de la Tarea 5).
7. **Commits ajenos en la rama:** `937abe6`, `3f61cfa`, `b3c89ce`, `de904c0`, `0e79efd` y `5eb2d6f`.
   - Archivos que tocan: `scripts/tls_destino.sh`, `scripts/verificar_base_de_datos.sh`, `scripts/coolify-check.sh`, `tests/tls_destino.bats`, `tests/coolify_base_datos.bats` y `tests/gitleaks_allowlist.bats`.
   - Son de otra línea de trabajo (guard TLS y gitleaks) y este plan no los autoriza (ver «Cambios al plan»).
8. **Falta el registro `rojo=1` de la Tarea 1.**
9. **`scripts/estado-coolify.sh:73`** pasa `--arg id "${KIT_ID%%-*}"`, que el filtro jq nunca usa: es código muerto.

## Patrones de diseño (Refactoring Guru)

**No.** Se trata de revertir un cambio fuera de contrato y de alinear un script de ensayo y unos documentos con los hechos; no hay ninguna estructura de objetos que reorganizar.

## Cambios al plan

Ningún criterio de aceptación cambia de sentido. Lo que cambia es esto:
- **Revisión 2, ítem 7.** Los seis commits ajenos listados en el Diagnóstico quedan **excluidos del rango de esta revisión** y **no se revierten**: son trabajo ajeno y se conserva. No hay un plan sellado `snipeit-kit` que los ampare. El coordinador debe citar el plan que los autoriza o moverlos a su propia rama antes de fusionar. El constructor **no toca** esos archivos.
- **Tarea 2.** La prueba estática del ensayo pasa de `tests/backup_restore.bats` a un archivo nuevo, `tests/ensayo.bats`, porque `backup_restore.bats` vuelve exacto a `8b6a50d`. El criterio 4 (sin restos) ahora lo imprime el propio ensayo (`leftover_*=0`, `backups_in_repo=0`), así queda en `verificacion.txt`.
- **Tarea 5.** Se agrega `tests/despliegue.bats` para que el criterio 3 (README y catálogo coinciden) sea verificable. La fecha de `despliegue.verificado` pasa a ser la de la corrida de hoy.

## Tarea 1: la receta de despliegue es la única fuente de verdad (CUMPLIDA; solo falta la evidencia roja)

Ya están hechos y no se tocan: `tests/receta.bats`, `.env.example`, `scripts/configure.py`, `deploy/README.md` (paso 4), `docs/COOLIFY.md` y `README.md`.

**Paso pendiente 1.R** (ítem 8): registrar la fase roja contra la base `8b6a50d`, con solo el test nuevo. Ejecutar exactamente:

```bash
D="$HOME/.cache/snipeit-kit-rojo"
git worktree remove --force "$D" 2>/dev/null; rm -rf "$D"
git worktree add --detach "$D" 8b6a50d
cp tests/receta.bats "$D/tests/receta.bats"
bash $S/verificar.sh snipeit-kit 1 --rojo "cd $D && bats tests/receta.bats"
git worktree remove --force "$D"
```

- **Salida esperada:**
  - `verificar.sh` sale 0, y `verificacion.txt` termina en `### VERIFICAR fin tarea=1 rojo=1 exit=1`.
  - En la salida aparecen como `not ok` al menos estas pruebas: `el .env.example de la raiz no declara variables huerfanas`, `configure.py y el .env.example de la raiz no nombran variables de volumen` y `la README de la receta no manda renderizar el compose de la raiz`.
- **Si `git worktree add` falla:** no corras `verificar.sh`. Escribe en `.superpowers/minimax/snipeit-kit/bloqueo.md` la causa y la frase «fase roja de la Tarea 1 no reproducible», y sigue con la Tarea 2.
- **Después**, en verde: `bash $S/verificar.sh snipeit-kit 1 'bats tests/receta.bats'` → exit 0, 8 pruebas `ok`.

**Criterios de aceptación** (los mismos de antes):
1. `bats tests/receta.bats` en verde.
2. Las dos plantillas declaran las mismas variables obligatorias, sin variables huérfanas.
3. `configure.py` no escribe ninguna variable de volumen.
4. `deploy/README.md` no manda renderizar el compose de la raíz.
5. Existe el bloque `rojo=1`.

Sin commit: no hay cambios de código.

## Tarea 2: prueba real de restauración sobre un destino vacío (REESCRITA)

Hacer los pasos en este orden. **No cambies `restore.py`, `backup.py` ni el contrato para que el ensayo pase.** Si el ensayo real falla, registra la salida, escribe la causa en `bloqueo.md` y detente en esta tarea.

### Paso 2.1: test primero, en rojo

Crear `tests/ensayo.bats` con exactamente este contenido:

```bash
#!/usr/bin/env bats
# Punto 2 del Grupo A: el ensayo real (tests/ensayo-restauracion.sh) cumple la
# regla 6 del contrato: restaura sobre una base y un almacenamiento vacios.
# Pruebas estaticas: no levantan Docker.
setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  E="$RAIZ/tests/ensayo-restauracion.sh"
}

@test "el ensayo esta versionado y no trabaja en /tmp" {
  [ -f "$E" ]
  run grep -nE '^[^#]*(\$\{TMPDIR|/tmp/)' "$E"
  [ "$status" -eq 1 ]
}

@test "el .env del ensayo se genera 0600 y no se imprime" {
  grep -qF '} > .env' "$E"
  grep -qF 'chmod 600 .env' "$E"
  run grep -nE 'cat [^|]*\.env' "$E"
  [ "$status" -eq 1 ]
}

@test "el ensayo recrea la base vacia como root y lo comprueba" {
  grep -qF 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb -u root' "$E"
  grep -qF "sql_root 'DROP DATABASE snipeit; CREATE DATABASE snipeit;'" "$E"
  grep -qF 'echo "tables_after_drop=$TABLAS_VACIA"' "$E"
  grep -qF '[ "$TABLAS_VACIA" = "0" ] || ' "$E"
}

@test "el ensayo vacia el almacenamiento y lo comprueba" {
  grep -qF "en_app 'find /var/lib/snipeit -mindepth 1 -type f -delete'" "$E"
  grep -qF 'echo "files_after_wipe=$ARCHIVOS_VACIO"' "$E"
  grep -qF '[ "$ARCHIVOS_VACIO" = "0" ] || ' "$E"
}

@test "orden: recrear la base, vaciar archivos y recien despues restaurar" {
  drop="$(grep -nF 'DROP DATABASE snipeit' "$E" | grep -vE '^[0-9]+:[[:space:]]*#' | head -1 | cut -d: -f1)"
  wipe="$(grep -nF -- '-type f -delete' "$E" | head -1 | cut -d: -f1)"
  rest="$(grep -nF 'restore.py "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION' "$E" | head -1 | cut -d: -f1)"
  [ -n "$drop" ] && [ -n "$wipe" ] && [ -n "$rest" ]
  [ "$drop" -lt "$wipe" ] && [ "$wipe" -lt "$rest" ]
}

@test "el ensayo ya no tolera un destino con datos" {
  run grep -nE 'tables_del_destino|fabrica_archivos|fabrica_tablas|estado inicial' "$E"
  [ "$status" -eq 1 ]
}

@test "el ensayo comprueba que no deja contenedores, volumenes ni respaldos" {
  grep -qF 'docker ps -a --filter "label=com.docker.compose.project=$PROYECTO" -q' "$E"
  grep -qF 'docker volume ls --filter "label=com.docker.compose.project=$PROYECTO" -q' "$E"
  for clave in leftover_containers leftover_volumes leftover_workdir backups_in_repo; do
    grep -qF "echo \"$clave=" "$E" || { echo "falta $clave"; false; }
  done
}

@test "ni el ensayo ni la receta nombran rutas personales del host" {
  run grep -nF '/home/' "$E" "$RAIZ/deploy/README.md"
  [ "$status" -eq 1 ]
}

@test "la README de la receta exige destino vacio, como el contrato" {
  R="$RAIZ/deploy/README.md"
  run grep -nE 'estado inicial|Estado inicial|sin vaciarlo|conteo de filas' "$R"
  [ "$status" -eq 1 ]
  grep -qF 'se restaura sobre una base y un almacenamiento vacíos' "$R"
  grep -qF 'recrea la base vacía, vacía el almacenamiento, restaura' "$R"
}

@test "restore.py vuelve al contrato: sin linea base ni borrado de tablas" {
  [ ! -e "$RAIZ/scripts/linea_base.py" ]
  run grep -nE 'linea_base|DROP TABLE|borrar_tablas|validar_base' "$RAIZ/scripts/restore.py"
  [ "$status" -eq 1 ]
}

@test "el catalogo registra la corrida con base y almacenamiento vacios" {
  C="$RAIZ/catalogo.yaml"
  for marca in tables_after_drop=0 files_after_wipe=0 restored_rows=1 restored_files=1 leftover_containers=0 leftover_volumes=0; do
    grep -qF "$marca" "$C" || { echo "falta $marca"; false; }
  done
  run grep -nE 'tables_del_destino|estado inicial' "$C"
  [ "$status" -eq 1 ]
}
```

Verificación roja: `bash $S/verificar.sh snipeit-kit 2 --rojo 'bats tests/ensayo.bats'` → `verificar.sh` sale 0 y el bloque cierra con `exit=1`.

### Paso 2.2: revertir el cambio fuera de contrato (ítem 1)

```bash
git checkout 8b6a50d -- scripts/restore.py scripts/backup.py scripts/check_backup.py scripts/respaldo_contrato.py tests/stubs/docker tests/backup_restore.bats
git rm -q scripts/linea_base.py
```

No toques `tests/ayudante.bash` ni ningún archivo de los commits ajenos.

Verificación:

```bash
bash $S/verificar.sh snipeit-kit 2 'git diff --exit-code 8b6a50d -- scripts/restore.py scripts/backup.py scripts/check_backup.py scripts/respaldo_contrato.py tests/stubs/docker tests/backup_restore.bats && test ! -e scripts/linea_base.py && ! grep -rn --exclude=ensayo.bats linea_base scripts tests && bats tests/backup_restore.bats'
```

Esperado: exit 0, todas las pruebas `ok`.

### Paso 2.3: reescribir `tests/ensayo-restauracion.sh` completo

Reemplazar el archivo entero por esto (conserva `chmod +x`):

```bash
#!/usr/bin/env bash
# Ensayo REAL del contrato de respaldo y restauracion de hefesto-activos
# (Snipe-IT + MariaDB), sin stubs.
#
# Levanta el stack completo del kit en un proyecto Compose efimero
# (ensayo-activos-<pid>) sobre una copia del kit con un .env sintetico,
# siembra una fila testigo (tabla ensayo_testigo) y un archivo en el volumen
# storage, respalda con scripts/backup.py, verifica con scripts/check_backup.py,
# recrea la base vacia y vacia el almacenamiento (regla 6 del contrato: el
# destino esta vacio) y restaura con scripts/restore.py. Al final borra el
# proyecto y comprueba que no quedan contenedores, volumenes ni respaldos.
# Solo sale 0 si vuelve exactamente lo sembrado y no queda nada.
#
# LIMITE: la app real crea su esquema al arrancar; la fila testigo vive en una
# tabla propia junto a ese esquema. Lo que se prueba es el contrato de
# respaldo, no el uso funcional de Snipe-IT. Sin cifrado de produccion: la
# clave age es desechable y vive solo en la copia temporal.
#
# Correr con el limitador de carga del host (cupo de CPU, disco y memoria):
# descarga dos imagenes y levanta Snipe-IT y MariaDB reales.
set -euo pipefail

RAIZ="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
PROYECTO="ensayo-activos-$$"
# El directorio de trabajo NO va a la carpeta temporal del sistema: sus inodos
# son un recurso compartido del host y este ensayo escribe respaldos.
BASE_TRABAJO="${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-activos-ensayos"
TRABAJO="$BASE_TRABAJO/$PROYECTO"
export COMPOSE_PROJECT_NAME="$PROYECTO"
# Los scripts del kit llaman a `docker compose` sin -f: el ajuste del ensayo
# entra por COMPOSE_FILE.
export COMPOSE_FILE="compose.yaml:compose.ensayo.yaml"
# Un receptor age heredado del entorno no debe colarse en el ensayo.
unset AGE_RECIPIENT SOPS_AGE_RECIPIENT

mkdir -p "$BASE_TRABAJO"

limpiar() {
  ( cd "$TRABAJO" 2>/dev/null && docker compose down -v --remove-orphans --timeout 5 >/dev/null 2>&1 ) || true
  rm -rf "$TRABAJO"
}
trap limpiar EXIT

# Copia del kit sin .git, sin respaldos y sin ningun .env real.
mkdir -p "$TRABAJO"
tar -C "$RAIZ" --exclude=.git --exclude=.superpowers --exclude=backups \
  --exclude='.env' --exclude='.env.*' -cf - . | tar -C "$TRABAJO" -xf -
cd "$TRABAJO"

# Sin redes propias: el host puede tener agotados los rangos de subredes de
# Docker. Ambos servicios usan el bridge por defecto y app llega a db por link.
cat > compose.ensayo.yaml <<'YAML'
services:
  db:
    networks: !reset null
    network_mode: bridge
  app:
    networks: !reset null
    network_mode: bridge
    links: [db]
YAML

aleatorio() { openssl rand -hex 16; }

{
  echo "COMPOSE_PROJECT_NAME=$PROYECTO"
  echo "APP_KEY=base64:$(openssl rand -base64 32)"
  echo "ASSETS_HOST=ensayo.invalid"
  echo "DB_PASSWORD=$(aleatorio)"
  echo "DB_ROOT_PASSWORD=$(aleatorio)"
} > .env
chmod 600 .env

# Clave age desechable: solo la publica se exporta; se borra con la copia.
if command -v age-keygen >/dev/null 2>&1; then
  age-keygen -o "$TRABAJO/ensayo.agekey" >/dev/null 2>&1
  AGE_RECIPIENT="$(age-keygen -y "$TRABAJO/ensayo.agekey")"
  export AGE_RECIPIENT
fi

sql() {  # como el usuario del kit, sobre la base snipeit
  docker compose exec -T db sh -c \
    'MYSQL_PWD="$MARIADB_PASSWORD" mariadb -u "$MARIADB_USER" "$MARIADB_DATABASE" -Nse "$1"' _ "$1"
}
sql_root() {  # como root, sin base por defecto: solo para recrear la base
  docker compose exec -T db sh -c \
    'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb -u root -Nse "$1"' _ "$1"
}
en_app() {  # comando en un contenedor efimero de app, sin arrancar dependencias
  docker compose run --rm --no-deps -T --entrypoint sh app -c "$1"
}
CUENTA_TABLAS='SELECT COUNT(*) FROM information_schema.tables WHERE table_schema=DATABASE()'

docker compose up -d --wait --wait-timeout 900 >/dev/null
echo "app_healthy=1"

# Siembra: una fila testigo y un archivo en el volumen storage.
sql 'CREATE TABLE ensayo_testigo (id int PRIMARY KEY, nota varchar(40) NOT NULL);
     INSERT INTO ensayo_testigo VALUES (1, "fila sembrada");' >/dev/null
echo "seeded_rows=$(sql 'SELECT COUNT(*) FROM ensayo_testigo')"
echo "tables=$(sql "$CUENTA_TABLAS")"
docker compose exec -T app sh -c \
  'echo "archivo sembrado" > /var/lib/snipeit/ensayo-testigo.txt' >/dev/null
SEMBRADO_SHA="$(docker compose exec -T app sha256sum /var/lib/snipeit/ensayo-testigo.txt | cut -d' ' -f1)"

python3 scripts/backup.py
RESPALDO="$(find backups -mindepth 1 -maxdepth 1 -type d | sort | tail -n 1)"
python3 scripts/check_backup.py "$RESPALDO"
echo "check_backup=ok"

# El desastre: app parada, base recreada vacia, almacenamiento sin archivos.
# backup.py la dejo arrancada; restore.py la exige detenida.
docker compose stop app >/dev/null
sql_root 'DROP DATABASE snipeit; CREATE DATABASE snipeit;' >/dev/null
TABLAS_VACIA="$(sql "$CUENTA_TABLAS")"
echo "tables_after_drop=$TABLAS_VACIA"
[ "$TABLAS_VACIA" = "0" ] || { echo "ensayo: la base no quedo vacia" >&2; exit 1; }
en_app 'find /var/lib/snipeit -mindepth 1 -type f -delete' >/dev/null
ARCHIVOS_VACIO="$(en_app 'find /var/lib/snipeit -mindepth 1 -type f | wc -l' | tr -d '[:space:]')"
echo "files_after_wipe=$ARCHIVOS_VACIO"
[ "$ARCHIVOS_VACIO" = "0" ] || { echo "ensayo: el almacenamiento no quedo sin archivos" >&2; exit 1; }

python3 scripts/restore.py "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION

FILAS="$(sql "SELECT COUNT(*) FROM ensayo_testigo WHERE id = 1 AND nota = 'fila sembrada'")"
echo "restored_rows=$FILAS"
echo "tables_after_restore=$(sql "$CUENTA_TABLAS")"
RESTAURADO_SHA="$(en_app 'sha256sum /var/lib/snipeit/ensayo-testigo.txt' | cut -d' ' -f1 || true)"
ARCHIVO_OK=0
if [ -n "$SEMBRADO_SHA" ] && [ "$RESTAURADO_SHA" = "$SEMBRADO_SHA" ]; then ARCHIVO_OK=1; fi
echo "restored_files=$ARCHIVO_OK (storage)"

# Limpieza explicita y comprobacion de que no queda nada del ensayo.
cd "$RAIZ"
limpiar
trap - EXIT
CONT="$(docker ps -a --filter "label=com.docker.compose.project=$PROYECTO" -q | wc -l | tr -d '[:space:]')"
VOLS="$(docker volume ls --filter "label=com.docker.compose.project=$PROYECTO" -q | wc -l | tr -d '[:space:]')"
RESTOS=0
if [ -e "$TRABAJO" ]; then RESTOS=1; fi
EN_REPO="$(git -C "$RAIZ" status --porcelain -- backups | wc -l | tr -d '[:space:]')"
echo "leftover_containers=$CONT"
echo "leftover_volumes=$VOLS"
echo "leftover_workdir=$RESTOS"
echo "backups_in_repo=$EN_REPO"

if [ "$FILAS" = "1" ] && [ "$ARCHIVO_OK" = "1" ] && [ "$CONT" = "0" ] && [ "$VOLS" = "0" ] \
   && [ "$RESTOS" = "0" ] && [ "$EN_REPO" = "0" ]; then
  echo "ensayo=ok"
  exit 0
fi
echo "ensayo=fallo" >&2
exit 1
```

### Paso 2.4: `deploy/README.md`, sección de respaldo (ítem 4)

Reemplazar **desde la línea `## Respaldo y restauración` hasta la línea anterior a `## Estado de despliegue`** (hoy, las líneas 24-58) por este bloque. Copia cada línea tal cual: las pruebas buscan frases que tienen que quedar en una sola línea.

~~~markdown
## Respaldo y restauración

scripts/backup.py + scripts/restore.py + scripts/check_backup.py; MariaDB y almacenamiento persistente.
Criterio: diario; conservar una copia cifrada fuera del VPS y probar restauración mensualmente.
El servicio se verifica antes de declarar éxito y nunca se restaura encima de producción:
se restaura sobre una base y un almacenamiento vacíos (regla 6 de `docs/CONTRATO-RESPALDO.md`)
y el resultado se prueba en privado.

**Qué se respalda**: la base MariaDB completa (volumen `database`) y el volumen de archivos
`storage` (`/var/lib/snipeit`: adjuntos públicos y privados, imágenes de los activos, claves y
respaldos internos de la app), más el compose y los **nombres** de las variables de entorno. El
`.env` nunca viaja en claro: va como `env.vars` (solo nombres) y, si hay receptor `age`, cifrado
como `env.age`.

**Destino vacío**: `restore.py` aborta (salida 5) si la base del destino tiene alguna tabla o si
el volumen de archivos tiene algún archivo. Los directorios vacíos que la imagen deja en el
volumen (`keys/`, `ssl/`) no cuentan: solo cuentan archivos.

**Prueba real del ciclo completo** (imagen real, sin stubs), con el limitador de carga del host:
```sh
bash tests/ensayo-restauracion.sh
```
Levanta Snipe-IT 8.8.0 y MariaDB 11.4 en un proyecto Compose efímero, siembra una fila y un adjunto,
recrea la base vacía, vacía el almacenamiento, restaura y exige que vuelvan la fila y el adjunto.
Al terminar comprueba que no quedan contenedores, volúmenes ni respaldos del ensayo.

~~~

### Paso 2.5: correr el ensayo real (ítems 2 y 5)

```bash
bash $S/verificar.sh snipeit-kit 2 '"$HOME/bin/carga-segura" ensayo-activos-snipeit -- bash tests/ensayo-restauracion.sh'
```

- **Esperado:** exit 0, y la salida contiene en este orden:
  - `app_healthy=1`, `seeded_rows=1`, `tables=<N>`, `check_backup=ok`;
  - `tables_after_drop=0`, `files_after_wipe=0`;
  - `restored_rows=1`, `tables_after_restore=<N>`, `restored_files=1 (storage)`;
  - `leftover_containers=0`, `leftover_volumes=0`, `leftover_workdir=0`, `backups_in_repo=0`, `ensayo=ok`.
- **Si no es exit 0:** no edites nada para forzarlo. Anota en `bloqueo.md` la última línea `clave=valor` impresa y detente en la Tarea 2.

### Paso 2.6: `catalogo.yaml`, `respaldo.prueba` (ítem 3)

Reemplazar el bloque `prueba: >-` (líneas 34-39) por esta plantilla, con los **valores literales** de la salida del Paso 2.5 (`<N>` = `tables`, `<M>` = `tables_after_restore`, `<FECHA>` = fecha de la corrida, en formato AAAA-MM-DD). **Ningún `clave=valor` puede quedar partido en dos líneas.**

```yaml
  prueba: >-
    <FECHA>, con tests/ensayo-restauracion.sh (Snipe-IT 8.8.0 y MariaDB 11.4 reales en un
    proyecto Compose efimero): app sana, tables=<N>, seeded_rows=1; el respaldo pasa
    check_backup.py; se recrea la base vacia (tables_after_drop=0) y se vacia el
    almacenamiento (files_after_wipe=0); se restaura -> restored_rows=1,
    restored_files=1 (storage), tables_after_restore=<M>; sin restos
    (leftover_containers=0, leftover_volumes=0).
```

### Verificación final de la tarea

```bash
bash $S/verificar.sh snipeit-kit 2 'bats tests/ensayo.bats tests/catalogo.bats tests/backup_restore.bats'
```

Esperado: exit 0, todas `ok`.

Commit:

```bash
git commit --only -m "El ensayo y la restauracion vuelven al contrato: destino vacio y prueba que lo demuestra" -- tests/ensayo.bats tests/ensayo-restauracion.sh deploy/README.md catalogo.yaml scripts/restore.py scripts/backup.py scripts/check_backup.py scripts/respaldo_contrato.py scripts/linea_base.py tests/stubs/docker tests/backup_restore.bats
```

**Criterios de aceptación** (sin cambios):
1. El ensayo sale 0 con `restored_rows=1` y `restored_files=1 (storage)`.
2. `check_backup.py` sale 0 antes de restaurar (`check_backup=ok`).
3. La restauración ocurre sobre una base y un almacenamiento vacíos: `tables_after_drop=0` y `files_after_wipe=0`.
4. No quedan restos: `leftover_containers=0`, `leftover_volumes=0`, `leftover_workdir=0`, `backups_in_repo=0`.
5. `catalogo.yaml` describe esta corrida, con su fecha.

## Tarea 3: secretos, el escáner repetible (CUMPLIDA)

No se toca. Verificación: `bash $S/verificar.sh snipeit-kit 3 'bats tests/secretos.bats'` → exit 0.

**Criterios:**
1. `bats tests/secretos.bats` en verde.
2. `gitleaks detect --source . --no-banner --redact` sale 0.

## Tarea 4: entrada de catálogo (CUMPLIDA)

`tests/catalogo.bats` no se toca. `respaldo.prueba` ya se reescribió en el Paso 2.6, y `despliegue.verificado` se actualiza en la Tarea 5.

Verificación: `bash $S/verificar.sh snipeit-kit 4 'bats tests/catalogo.bats'` → exit 0.

**Criterios:**
1. `bats tests/catalogo.bats` en verde.
2. La evidencia es de esta corrida y tiene fecha.
3. `url: null`.

## Tarea 5: estado de despliegue registrado en la receta (REESCRITA: ítems 6 y 9)

### Paso 5.1: test primero

Crear `tests/despliegue.bats`:

```bash
#!/usr/bin/env bats
# Punto 5 del Grupo A: la receta registra la ultima consulta a Coolify y
# coincide con el catalogo (fecha, valores y estado).
setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  R="$RAIZ/deploy/README.md"
  C="$RAIZ/catalogo.yaml"
}

@test "la README registra la ultima consulta a Coolify con fecha y sus cuatro valores" {
  grep -qE 'Última consulta \(20[0-9]{2}-[0-9]{2}-[0-9]{2}, `bash scripts/estado-coolify.sh`\)' "$R"
  for clave in aplicaciones_de_la_instancia= aplicaciones_del_proyecto= aplicaciones_de_este_kit= estado=; do
    grep -qF "\`$clave" "$R" || { echo "falta $clave"; false; }
  done
}

@test "la README y el catalogo dicen la misma fecha, los mismos valores y el mismo estado" {
  fecha="$(grep -oE 'Última consulta \(20[0-9]{2}-[0-9]{2}-[0-9]{2}' "$R" | grep -oE '20[0-9]{2}-[0-9]{2}-[0-9]{2}')"
  [ -n "$fecha" ]
  verificado="$(sed -n '/^  verificado: >-/,/^  url:/p' "$C" | tr -s ' \n' ' ')"
  case "$verificado" in *"$fecha"*) ;; *) echo "el catalogo no tiene $fecha"; false ;; esac
  for clave in aplicaciones_de_la_instancia aplicaciones_del_proyecto aplicaciones_de_este_kit estado; do
    en_readme="$(grep -oE "\`$clave=[a-z0-9-]+\`" "$R" | head -1 | tr -d '\`')"
    [ -n "$en_readme" ] || { echo "README sin $clave"; false; }
    case "$verificado" in *"$en_readme"*) ;; *) echo "catalogo sin $en_readme"; false ;; esac
  done
  estado_cat="$(sed -nE 's/^  estado: ([a-z-]+)$/\1/p' "$C")"
  grep -qF "\`estado=$estado_cat\`" "$R"
}

@test "estado-coolify.sh no pasa a jq argumentos que no usa" {
  run grep -nF -- '--arg id' "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 1 ]
}
```

Rojo: `bash $S/verificar.sh snipeit-kit 5 --rojo 'bats tests/despliegue.bats'` → `verificar.sh` sale 0 y el bloque cierra con `exit=1`.

### Paso 5.2: código muerto (ítem 9)

En `scripts/estado-coolify.sh:73`, cambiar:

```
coincide="$(printf '%s' "$aplicaciones" | jq -r --arg kit "$KIT_ID" --arg id "${KIT_ID%%-*}" \
```

por:

```
coincide="$(printf '%s' "$aplicaciones" | jq -r --arg kit "$KIT_ID" \
```

### Paso 5.3: consultar la API hoy

```bash
bash $S/verificar.sh snipeit-kit 5 'bash scripts/estado-coolify.sh'
```

- **Esperado:** exit 0 y cuatro líneas `aplicaciones_de_la_instancia=…`, `aplicaciones_del_proyecto=…`, `aplicaciones_de_este_kit=…`, `estado=…`.
- **Si sale 4:** escribe en `bloqueo.md` «API de Coolify no disponible», no escribas el README ni el catálogo con valores inventados y detente en la Tarea 5.

### Paso 5.4: README y catálogo con los valores literales de esa salida

Usa `<FECHA>` = fecha de hoy y los valores tal como los imprimió el script.

En `deploy/README.md`, reemplazar la sección `## Estado de despliegue` completa (hasta el final del archivo) por:

~~~markdown
## Estado de despliegue

Este repositorio no afirma un despliegue que no haya sido observado desde la API de Coolify;
`../scripts/estado-coolify.sh` hace esa consulta en solo lectura y es repetible.

Última consulta (<FECHA>, `bash scripts/estado-coolify.sh`):
`aplicaciones_de_la_instancia=<A>`, `aplicaciones_del_proyecto=<B>`, `aplicaciones_de_este_kit=<K>`,
`estado=<E>`. Coincide con `despliegue.verificado` de `../catalogo.yaml`.
~~~

En `catalogo.yaml`, reemplazar el bloque `verificado: >-` (líneas 24-28) por:

```yaml
  verificado: >-
    <FECHA>, con scripts/estado-coolify.sh (consulta de solo lectura a la API de Coolify,
    token en el gestor de secretos del host): aplicaciones_de_la_instancia=<A>,
    aplicaciones_del_proyecto=<B>, aplicaciones_de_este_kit=<K>, estado=<E>. El alta es
    manual y requiere el asistente web de Snipe-IT en privado antes de exponer el dominio.
```

- `despliegue.estado` (línea 23) tiene que ser igual a `<E>`.
- Si `<E>` es `no-desplegado`, `url` sigue en `null`.

### Verificación de la tarea

```bash
bash $S/verificar.sh snipeit-kit 5 'bats tests/despliegue.bats tests/catalogo.bats tests/ensayo.bats'
```

Esperado: exit 0.

Commit:

```bash
git commit --only -m "La receta registra la consulta a Coolify de hoy y coincide con el catalogo" -- tests/despliegue.bats scripts/estado-coolify.sh deploy/README.md catalogo.yaml
```

**Criterios de aceptación** (sin cambios):
1. El script corre contra la API real e imprime el estado.
2. No imprime el token ni ningún valor de `.env`.
3. `catalogo.yaml` y `deploy/README.md` coinciden con lo que respondió la API (`tests/despliegue.bats` en verde).

## Tarea 6: verificación final

```bash
bash $S/verificar.sh snipeit-kit final 'bats tests/ && gitleaks detect --source . --no-banner --redact && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Esperado: exit 0. `bats tests/` incluye `ensayo.bats`, `despliegue.bats` y las suites ajenas, que no se tocan. Si una suite ajena falla, regístralo en `bloqueo.md` sin modificarla.

## Fuera de alcance

- **Los commits ajenos** `937abe6`, `3f61cfa`, `b3c89ce`, `de904c0`, `0e79efd` y `5eb2d6f`, y sus archivos: `scripts/tls_destino.sh`, `scripts/verificar_base_de_datos.sh`, `scripts/coolify-check.sh`, `tests/tls_destino.bats`, `tests/coolify_base_datos.bats` y `tests/gitleaks_allowlist.bats`. No se editan ni se revierten. El coordinador cita su plan o los mueve a otra rama.
- Cambiar la semántica de `restore.py` (destino «en estado inicial», conteo de filas): requiere un plan propio que modifique `docs/CONTRATO-RESPALDO.md`.
- Editar `docs/CONTRATO-RESPALDO.md`, `tests/ayudante.bash`, `tests/receta.bats`, `tests/secretos.bats` y `tests/catalogo.bats`.
- Push, PR, merge, tags y releases.
- El alta real del kit en Coolify, dominio, SMTP y cuenta de cliente.
- Cambiar versiones o digests de imágenes.
- Tocar `hefesto-mvps-coolify`.
- Imprimir tokens o valores de `.env`.

## Docker permitido

Alcance EXACTO, solo para el Paso 2.5:
- `docker pull` de las dos imágenes fijadas por digest en `compose.yaml`:
  - `snipe/snipe-it:v8.8.0@sha256:973da940ffcca77ccd31fd0197e182b8b8614531bf3e8ed7f8665b83722c67ce`
  - `mariadb:11.4@sha256:250e1609e93c0e6aecf64bfbab2d84d5e89d2481540fe77447ff6c855c3b1873`
- Un proyecto Compose efímero `ensayo-activos-<pid>` en una copia del kit bajo `${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-activos-ensayos/`, con dos volúmenes (`database`, `storage`) y sin redes propias.
- `docker compose up/down/ps/exec/run/stop/start` solo sobre ese proyecto. Eso incluye `exec` como root de MariaDB **dentro del `db` de ese proyecto** para `DROP DATABASE snipeit; CREATE DATABASE snipeit;`.
- De solo lectura y filtrados por `label=com.docker.compose.project=<ese proyecto>`: `docker ps -a --filter …` y `docker volume ls --filter …`.
- Prohibido:
  - puertos publicados;
  - `privileged` y `network_mode: host`;
  - montar el socket de Docker;
  - `docker system prune`;
  - tocar cualquier otro contenedor, volumen, red o imagen del host.

## Por qué se sella con ARQ_CRITICA_PLAN=0

Se conserva la nota original: la única cadena de críticos permitida en esta tarea (`ARQ_CRITICOS=deepseek`) respondió HTTP 402 el 2026-12-08, y no hay otro crítico disponible sin llamar a Copilot ni a Opus.

PLAN_LISTO
