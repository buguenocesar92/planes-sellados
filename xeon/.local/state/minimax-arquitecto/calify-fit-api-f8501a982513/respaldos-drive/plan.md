# Plan `respaldos-drive` — copia cifrada de la base de Calify en Google Drive personal

Spec: `/home/cesar/Dev/personal/calify-fit/docs/superpowers/specs/2026-11-11-calify-cierre-design.md` (etapa
`produccion`, respaldos). Entidad: KraftDo/Hefesto, cuenta **personal** de César. **Nada de `~/Dev/muni` se lee,
copia ni toca**, y el remoto de Drive nunca es una cuenta municipal ni de otra entidad.

**Prerrequisito.** `backend-api` aprobado (existen `docker-compose.prod.yml`, `README-despliegue.md`, `Makefile`,
`tools/backup/`). Rama `feature/respaldos-drive`, creada desde la rama que contenga `backend-api` aprobado.
No se modifica ningún archivo de `calify-fit` ni de `infra-contabo`.

**Entorno y comandos.** `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. En el Xeon están instalados
`bats`, `age`, `age-keygen`, `rclone` y `shellcheck` (comprobado: `/usr/bin/bats`, `~/.local/bin/age`,
`/usr/bin/rclone`). Los tests **no usan red, ni Google, ni Docker real**: `docker` y `rclone` son stubs; `age` es el
binario real con una identidad generada en el directorio temporal del test.

- Tests: `bats tools/backup/tests` (o `make backup-drive-test`).
- Lint: `shellcheck -x tools/backup/drive-backup.sh tools/backup/tests/stubs/*`.
- Toda verificación se registra con `bash $S/verificar.sh respaldos-drive <N|final> [--rojo] '<comando>'`.
- Commits en español, uno por tarea, con `git commit --only -- <rutas>`, **sin** `Co-Authored-By` ni atribución a IA.
- Cargar la skill `bash-bats` antes de escribir el script o sus tests.

**Tests literales.** Se escriben primero y exactamente como están. Si una opción de `bats` no existe en la versión
instalada se ajusta solo esa línea, sin debilitar la aserción, y se anota en `verificacion.txt`.

## Diagnóstico

- `README-despliegue.md:143-155` — los respaldos los hace el host con el rol `respaldos` de `infra-contabo`
  (restic → Cloudflare R2). `infra-contabo/roles/respaldos/defaults/main.yml:4` — `respaldos_activo: false` por
  omisión, y depende de credenciales de R2 que carga el dueño. Hoy **no hay** ninguna copia de la base de Calify
  fuera de Contabo/Cloudflare.
- `routes/console.php` (scaffold) — dentro de una isla (`ISLA_SLUG` definido) el respaldo de la aplicación
  (`spatie/laravel-backup`) se apaga a propósito. El contenedor `app` no trae `age`, `rclone` ni el socket de Docker,
  y no debe traerlos: un RCE en la aplicación no tiene que alcanzar el token de Drive.
- `docker-compose.prod.yml` (servicio `db`) — `container_name: ${ISLA_SLUG}-db`, imagen `mariadb:11`, clave en la
  variable `MARIADB_PASSWORD` **del contenedor**. Es el contrato del dump desde el host.
- `infra-contabo/roles/respaldos/files/respaldo:42-55` (`cargar_env`: el archivo de configuración se lee como datos
  con lista blanca, nunca con `source`) y `:156-162` (el dump lee la clave **dentro** del contenedor con
  `printenv`, así no aparece en ningún `argv`). Se siguen los dos patrones. El rol usa restic+R2, no `age` ni Drive:
  se sigue su forma, no se reutiliza su script.
- `infra-contabo/tests/stubs/respaldos-rclone` y `tests/respaldos.bats:1-30` — patrón de stubs por variable
  (`DOCKER_BIN`, `RCLONE_BIN`) con registro de llamadas en `STUB_LOG`.
- `tools/backup/{validate-retention,verify-restore,test-backup-recovery,rollback-safe}.sh` y `Makefile:86-104`
  (`backup-policy`, `backup-verify`, `backup-restore-test`, `backup-test`) — convención del repo para las
  herramientas de respaldo. El script nuevo vive ahí.
- `rclone` + Drive (documentación oficial, leída el 2026-11-11): el `client_id` compartido de rclone «se retira
  durante 2026» → hace falta un **OAuth client propio**; con la app en estado *Testing* las autorizaciones
  **caducan a la semana** → debe publicarse (*In production*); el scope `drive.file` limita a rclone a los archivos
  que él mismo crea; `--drive-use-trash` es `true` por omisión. Una service account no sirve para un Gmail personal
  (no tiene cuota de almacenamiento): el remoto se autoriza con OAuth de usuario.
- Los datos de salud ya van cifrados por columna con `APP_KEY` (`backend-api`, decisión 6). El dump lleva además
  correos, hashes de contraseñas y metadatos en claro: **el archivo completo se cifra con `age`** antes de salir.

### Decisiones de arquitectura

1. **Script del host + timer de systemd de usuario**, no el scheduler de Laravel (motivo en el Diagnóstico). Lo corre
   el usuario de la isla contra su dockerd rootless.
2. **Flujo en tubería, sin texto plano en disco:** `docker exec … mariadb-dump | gzip | age -r <destinatario>` →
   archivo `.sql.gz.age` en un directorio temporal privado → `rclone copyto`. Solo el texto cifrado toca el disco.
3. **Solo la clave pública en el servidor.** El destinatario `age1…` va en el archivo de configuración. La identidad
   (clave privada) vive en el equipo de César y en su gestor de contraseñas. El script **se niega a correr** si
   encuentra una `AGE-SECRET-KEY-` junto a su configuración.
4. **La restauración de prueba no corre en el servidor** (no tiene la clave privada, por diseño): `restore-test` se
   ejecuta en el equipo de César, baja el último respaldo, lo descifra, lo importa en un MariaDB desechable sin red
   y comprueba las tablas. En el servidor el subcomando se rechaza.
5. **Retención por nombre:** `diarios/calify-AAAA-MM-DD.sql.gz.age` (7) y `semanales/calify-GGGG-Sww.sql.gz.age` (4,
   semana ISO). El semanal se crea en la primera corrida exitosa de cada semana ISO (copia en el remoto), no «solo
   el domingo»: si el domingo falla, la semana no se queda sin copia. Nunca se borra un archivo cuyo nombre no
   calce con el patrón.
6. **Token de Drive:** en `rclone.conf` del usuario de la isla, modo `600`, fuera del repo y fuera de sops del
   repo (lo crea César con `rclone config`, scope `drive.file`). El script exige ese modo y nunca imprime el archivo.
7. **Sin secretos en el repo:** se versiona un `drive-backup.env.example` sin destinatario real ni token.

### Contrato del script `tools/backup/drive-backup.sh`

```text
drive-backup.sh backup                         dump | gzip | age → Drive; semanal si falta; rotación
drive-backup.sh prune                          solo la rotación (7 diarios, 4 semanales)
drive-backup.sh status                         último diario y su antigüedad; rc 1 si supera el máximo
drive-backup.sh restore-test --identity <archivo>   solo fuera del servidor
```

Configuración: archivo `${CALIFY_BACKUP_CONF:-$HOME/respaldo/drive-backup.env}`, leído **como datos** con lista
blanca (una clave que no esté en la lista se ignora y no se exporta). Claves:

| Clave | Por omisión | Uso |
|---|---|---|
| `CALIFY_BACKUP_AGE_RECIPIENT` | — (obligatoria) | clave pública `age1…` |
| `CALIFY_BACKUP_REMOTE` | — (obligatoria) | p. ej. `calify-drive:calify-fit-respaldos` |
| `CALIFY_BACKUP_RCLONE_CONF` | `$HOME/.config/rclone/rclone.conf` | debe existir con modo `600` |
| `CALIFY_BACKUP_DB_CONTAINER` | — (obligatoria) | `<slug>-db` |
| `CALIFY_BACKUP_DB_NAME` / `CALIFY_BACKUP_DB_USER` | — (obligatorias) | base y usuario |
| `CALIFY_BACKUP_DB_PASSWORD_VAR` | `MARIADB_PASSWORD` | **nombre** de la variable dentro del contenedor |
| `CALIFY_BACKUP_KEEP_DAILY` / `CALIFY_BACKUP_KEEP_WEEKLY` | `7` / `4` | no se aceptan valores menores |
| `CALIFY_BACKUP_MAX_AGE_HOURS` | `48` | umbral de `status` |
| `CALIFY_BACKUP_IS_SERVER` | `0` | `1` en la isla: prohíbe `restore-test` |

Variables de entorno para pruebas (no van en el archivo): `DOCKER_BIN`, `RCLONE_BIN`, `AGE_BIN` (por omisión
`docker`, `rclone`, `age`), `CALIFY_BACKUP_NOW` (fecha ISO que sustituye a «ahora», siempre en UTC) y `TMPDIR`.

Códigos de salida: `0` bien; `1` fallo de operación (dump, cifrado, subida, respaldo viejo); `2` configuración
inválida; `3` clave privada presente en el servidor; `4` operación prohibida en el servidor; `5` la restauración
no produjo las tablas esperadas.

Salida estándar (una línea, sin secretos): `BACKUP_OK file=<nombre> bytes=<n> weekly=<nombre|none>
pruned=<n>`, `STATUS file=<nombre> hours=<n>`, `RESTORE_OK file=<nombre> tables=<n>`, y en fallo
`BACKUP_FAILED stage=<dump|encrypt|upload|verify|prune>` o `RESTORE_FAILED stage=<…> file=<nombre si se conoce>` por stderr.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un script de shell lineal con un solo motor de base
  (MariaDB), un solo cifrado (`age`) y un solo destino (un remoto de rclone). Abstraer «destinos» o «motores» con
  un *Strategy* sería una tabla de una fila; rclone ya es el *Adapter* hacia Drive y se sustituye en pruebas por
  variable (`RCLONE_BIN`), que es la costura que hace falta. Subcomandos con un `case` y funciones pequeñas.

## Tarea 1 — `backup`: dump cifrado con `age` y subida con `rclone`

**Archivos:** `tools/backup/drive-backup.sh` (nuevo, ejecutable), `tools/backup/tests/helper.bash`,
`tools/backup/tests/stubs/docker`, `tools/backup/tests/stubs/rclone` (nuevos, ejecutables, exactos),
`tools/backup/tests/drive-backup-upload.bats` (nuevo, exacto), `Makefile` (target `backup-drive-test`).

**Reglas de implementación:**

- `#!/usr/bin/env bash`, `set -euo pipefail`, `export LC_ALL=C`, `umask 077`. Sin `eval`, sin `source` de la
  configuración.
- Orden de validación antes de tocar Docker o la red (rc `2` salvo donde se indica): la configuración existe; el
  directorio de la configuración **no contiene** ningún archivo con `AGE-SECRET-KEY-` (rc `3`, mensaje «clave
  privada de age en el servidor»); `CALIFY_BACKUP_AGE_RECIPIENT` calza con `^age1[a-z0-9]{58}$`; el remoto calza
  con `^[a-z0-9][a-z0-9-]*:[A-Za-z0-9._/-]+$`; contenedor, base, usuario y nombre de variable calzan con
  `^[A-Za-z0-9_.-]+$`; `rclone.conf` existe y `stat -c %a` es `600`; `KEEP_DAILY ≥ 7`, `KEEP_WEEKLY ≥ 4`.
- Dump (la clave nunca en `argv` ni en el entorno del script):

  ```bash
  "$DOCKER" exec "$container" sh -c \
    'MYSQL_PWD="$(printenv "$1")" exec mariadb-dump --single-transaction --routines --triggers --quick -u "$2" "$3"' \
    sh "$password_var" "$db_user" "$db_name"
  ```

- La tubería `dump | gzip -9 | "$AGE" -r "$recipient" -o "$tmp/$file"` corre con `pipefail`. Un dump que no termina
  con la línea `-- Dump completed` (la que escribe `mariadb-dump` al final) es un dump truncado: rc `1`,
  `stage=dump`, y **no se sube nada**. La comprobación se hace sobre el flujo, sin escribir el SQL en disco.
- Tras cifrar: el archivo empieza con `age-encryption.org/v1` y pesa más de 200 bytes; si no, `stage=encrypt`.
- Subida: `"$RCLONE" --config "$rclone_conf" copyto "$tmp/$file" "$remote/diarios/$file"`, y luego
  `"$RCLONE" --config "$rclone_conf" lsf "$remote/diarios" --files-only` debe listar el archivo (`stage=verify`).
- Directorio temporal con `mktemp -d` (respeta `TMPDIR`) y `trap` de limpieza en `EXIT`: no queda ningún archivo,
  tampoco cuando falla.
- Nombre: `calify-$(date -u -d "$now" +%F).sql.gz.age`. Una segunda corrida el mismo día reemplaza el archivo.
- `Makefile`: `backup-drive-test: ## Pruebas del respaldo cifrado a Drive (bats, sin red)` → `bats tools/backup/tests`.

**Stub `tools/backup/tests/stubs/rclone`** (un «remoto» es un directorio local):

```bash
#!/usr/bin/env bash
# Stub de rclone para las pruebas: remoto:ruta → $STUB_REMOTE_DIR/ruta. Registra los argumentos, nunca el
# contenido de la configuración. STUB_RCLONE_FAIL=<operación> hace fallar esa operación.
set -euo pipefail
echo "rclone $*" >> "${STUB_LOG:?}"
args=()
while (($#)); do
  case $1 in
    --config) shift 2 ;;
    --files-only | --drive-use-trash=*) shift ;;
    *) args+=("$1"); shift ;;
  esac
done
[[ ${STUB_RCLONE_FAIL:-} == "${args[0]:-}" ]] && exit 1
path() {
  if [[ $1 =~ ^[a-z0-9-]+:(.*)$ ]]; then
    printf '%s/%s' "${STUB_REMOTE_DIR:?}" "${BASH_REMATCH[1]}"
  else
    printf '%s' "$1"
  fi
}
case ${args[0]:-} in
  copyto)
    src=$(path "${args[1]}")
    dst=$(path "${args[2]}")
    mkdir -p "$(dirname "$dst")"
    cp "$src" "$dst"
    ;;
  lsf)
    dir=$(path "${args[1]}")
    [[ -d $dir ]] || exit 3
    ls -1 "$dir"
    ;;
  deletefile) rm -f "$(path "${args[1]}")" ;;
  *)
    echo "stub rclone: operación no soportada: ${args[0]:-}" >&2
    exit 64
    ;;
esac
```

**Stub `tools/backup/tests/stubs/docker`:**

```bash
#!/usr/bin/env bash
# Stub de docker para las pruebas. Registra los argumentos y si le llegó LD_PRELOAD (no debe).
#   exec … mariadb-dump …          → imprime $STUB_DUMP (rc $STUB_DUMP_RC)
#   run …                          → simula un contenedor desechable
#   exec … healthcheck.sh …        → listo
#   exec -i … (importación)        → guarda la entrada en $STUB_STATE/imported.sql
#   exec … information_schema …    → cuenta las tablas esperadas que trae lo importado
#   rm …                           → nada
set -euo pipefail
echo "docker ld=${LD_PRELOAD:-} $*" >> "${STUB_LOG:?}"
all="$*"
state="${STUB_STATE:?}"
case $1 in
  run)
    echo "stub-container"
    ;;
  rm) ;;
  exec)
    if [[ $all == *mariadb-dump* ]]; then
      cat "${STUB_DUMP:?}"
      exit "${STUB_DUMP_RC:-0}"
    elif [[ $all == *healthcheck.sh* ]]; then
      exit 0
    elif [[ $all == *information_schema* ]]; then
      count=0
      for table in users migrations calify_daily_activity calify_weights calify_journal calify_panic_events \
        calify_meal_records calify_nutrition_plans calify_habits calify_profiles; do
        grep -q "CREATE TABLE \`$table\`" "$state/imported.sql" 2>/dev/null && count=$((count + 1))
      done
      echo "$count"
    elif [[ ${2:-} == -i ]]; then
      cat > "$state/imported.sql"
    else
      echo "stub docker: exec no soportado: $all" >&2
      exit 64
    fi
    ;;
  *)
    echo "stub docker: operación no soportada: $1" >&2
    exit 64
    ;;
esac
```

**`tools/backup/tests/helper.bash`:**

```bash
# Ayudante común de las pruebas de drive-backup.sh.
ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../../.." && pwd)"
SCRIPT="$ROOT/tools/backup/drive-backup.sh"
STUBS="$ROOT/tools/backup/tests/stubs"
TABLES=(users migrations calify_daily_activity calify_weights calify_journal calify_panic_events
  calify_meal_records calify_nutrition_plans calify_habits calify_profiles)

common_setup() {
  command -v age > /dev/null || { echo "falta age" >&2; return 1; }
  command -v age-keygen > /dev/null || { echo "falta age-keygen" >&2; return 1; }
  export STUB_LOG="$BATS_TEST_TMPDIR/calls.log"
  export STUB_STATE="$BATS_TEST_TMPDIR/state"
  export STUB_REMOTE_DIR="$BATS_TEST_TMPDIR/remote"
  export STUB_DUMP="$BATS_TEST_TMPDIR/dump.sql"
  export DOCKER_BIN="$STUBS/docker"
  export RCLONE_BIN="$STUBS/rclone"
  export TMPDIR="$BATS_TEST_TMPDIR/tmp"
  export CALIFY_BACKUP_CONF="$BATS_TEST_TMPDIR/conf/drive-backup.env"
  export CALIFY_BACKUP_NOW="2026-11-11T03:20:00Z"
  IDENTITY="$BATS_TEST_TMPDIR/keys/identity.txt"
  RCLONE_CONF="$BATS_TEST_TMPDIR/rclone/rclone.conf"
  mkdir -p "$STUB_STATE" "$STUB_REMOTE_DIR" "$TMPDIR" "$(dirname "$CALIFY_BACKUP_CONF")" \
    "$(dirname "$IDENTITY")" "$(dirname "$RCLONE_CONF")"
  : > "$STUB_LOG"
  age-keygen -o "$IDENTITY" 2> /dev/null
  RECIPIENT="$(age-keygen -y "$IDENTITY")"
  printf '[calify-drive]\ntype = drive\nscope = drive.file\ntoken = TOKEN-SECRETO-XYZ\n' > "$RCLONE_CONF"
  chmod 600 "$RCLONE_CONF"
  write_dump "${TABLES[@]}"
  write_conf
}

# write_dump <tablas…>: dump de mentira con una marca sensible y el cierre de mariadb-dump.
write_dump() {
  {
    echo "-- MariaDB dump 10.19"
    for table in "$@"; do
      echo "CREATE TABLE \`$table\` (\`id\` bigint unsigned NOT NULL);"
    done
    echo "INSERT INTO \`users\` VALUES (1,'DATO-SENSIBLE-XYZ');"
    echo "-- Dump completed on 2026-11-11  3:20:00"
  } > "$STUB_DUMP"
}

# write_conf [líneas extra…]
write_conf() {
  {
    echo "CALIFY_BACKUP_AGE_RECIPIENT=$RECIPIENT"
    echo "CALIFY_BACKUP_REMOTE=calify-drive:calify-fit-respaldos"
    echo "CALIFY_BACKUP_RCLONE_CONF=$RCLONE_CONF"
    echo "CALIFY_BACKUP_DB_CONTAINER=calify-db"
    echo "CALIFY_BACKUP_DB_NAME=calify"
    echo "CALIFY_BACKUP_DB_USER=calify"
    for line in "$@"; do echo "$line"; done
  } > "$CALIFY_BACKUP_CONF"
}

remote() { echo "$STUB_REMOTE_DIR/calify-fit-respaldos/$1"; }

# seed <diarios|semanales> <nombres…>: archivos ya presentes en el remoto.
seed() {
  local dir
  dir="$(remote "$1")"
  shift
  mkdir -p "$dir"
  for name in "$@"; do echo cifrado > "$dir/$name"; done
}

listing() { ls -1 "$(remote "$1")" | tr '\n' ' '; }

tmp_files() { find "$TMPDIR" -type f | wc -l | tr -d ' '; }

# refute <comando…>: falla si el comando tiene éxito (un `! cmd` a mitad de test no hace fallar a bats).
refute() {
  if "$@"; then
    return 1
  fi
}
```

**Test de aceptación:** `tools/backup/tests/drive-backup-upload.bats`

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load helper

setup() { common_setup; }

@test "backup sube un archivo cifrado con age que solo abre la identidad" {
  run "$SCRIPT" backup
  [ "$status" -eq 0 ]
  [[ $output == *"BACKUP_OK file=calify-2026-11-11.sql.gz.age"* ]]

  file="$(remote diarios)/calify-2026-11-11.sql.gz.age"
  [ -f "$file" ]
  [ "$(head -c 21 "$file")" = "age-encryption.org/v1" ]
  refute grep -a -q "DATO-SENSIBLE-XYZ" "$file"
  refute grep -a -q "CREATE TABLE" "$file"

  age -d -i "$IDENTITY" "$file" | gunzip > "$BATS_TEST_TMPDIR/restored.sql"
  cmp "$BATS_TEST_TMPDIR/restored.sql" "$STUB_DUMP"
}

@test "backup no deja archivos temporales ni texto plano en disco" {
  run "$SCRIPT" backup
  [ "$status" -eq 0 ]
  [ "$(tmp_files)" = "0" ]
  refute grep -r -a -l "DATO-SENSIBLE-XYZ" "$STUB_REMOTE_DIR" "$TMPDIR"
}

@test "la clave de la base se lee dentro del contenedor y nunca viaja en los argumentos" {
  run "$SCRIPT" backup
  [ "$status" -eq 0 ]
  grep -q "docker ld= exec calify-db sh -c" "$STUB_LOG"
  grep -q "printenv" "$STUB_LOG"
  grep -q "MARIADB_PASSWORD calify calify" "$STUB_LOG"
  refute grep -q -E -- ' (-p[^ ]*|--password[^ ]*) ' "$STUB_LOG"
}

@test "ni la salida ni el registro muestran el token de rclone ni la identidad" {
  run "$SCRIPT" backup
  [ "$status" -eq 0 ]
  [[ $output != *"TOKEN-SECRETO-XYZ"* ]]
  [[ $output != *"AGE-SECRET-KEY-"* ]]
  refute grep -q "TOKEN-SECRETO-XYZ" "$STUB_LOG"
}

@test "si el dump falla no se sube nada" {
  STUB_DUMP_RC=1 run "$SCRIPT" backup
  [ "$status" -eq 1 ]
  [[ $output == *"BACKUP_FAILED stage=dump"* ]]
  [ ! -e "$(remote diarios)/calify-2026-11-11.sql.gz.age" ]
  refute grep -q "rclone .*copyto" "$STUB_LOG"
  [ "$(tmp_files)" = "0" ]
}

@test "un dump truncado (sin la línea de cierre) no se sube" {
  sed -i '/^-- Dump completed/d' "$STUB_DUMP"
  run "$SCRIPT" backup
  [ "$status" -eq 1 ]
  [[ $output == *"BACKUP_FAILED stage=dump"* ]]
  refute grep -q "rclone .*copyto" "$STUB_LOG"
  [ "$(tmp_files)" = "0" ]
}

@test "si la subida falla el comando falla y limpia" {
  STUB_RCLONE_FAIL=copyto run "$SCRIPT" backup
  [ "$status" -eq 1 ]
  [[ $output == *"BACKUP_FAILED stage=upload"* ]]
  [ "$(tmp_files)" = "0" ]
}

@test "un destinatario inválido se rechaza antes de tocar la base" {
  write_conf "CALIFY_BACKUP_AGE_RECIPIENT=no-es-una-clave"
  run "$SCRIPT" backup
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "falta de una clave obligatoria se rechaza" {
  grep -v "^CALIFY_BACKUP_REMOTE=" "$CALIFY_BACKUP_CONF" > "$CALIFY_BACKUP_CONF.tmp"
  mv "$CALIFY_BACKUP_CONF.tmp" "$CALIFY_BACKUP_CONF"
  run "$SCRIPT" backup
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "una clave privada de age junto a la configuración aborta todo" {
  cp "$IDENTITY" "$(dirname "$CALIFY_BACKUP_CONF")/identidad.txt"
  run "$SCRIPT" backup
  [ "$status" -eq 3 ]
  [[ $output == *"clave privada"* ]]
  [[ $output != *"AGE-SECRET-KEY-1"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "rclone.conf legible por otros se rechaza" {
  chmod 644 "$RCLONE_CONF"
  run "$SCRIPT" backup
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "la configuración se lee como datos: no ejecuta nada ni cuela variables" {
  write_conf "LD_PRELOAD=/tmp/malo.so" 'CALIFY_BACKUP_DB_USER=calify$(touch '"$BATS_TEST_TMPDIR"'/pwned)'
  run "$SCRIPT" backup
  [ "$status" -eq 2 ]
  [ ! -e "$BATS_TEST_TMPDIR/pwned" ]
  refute grep -q "ld=/tmp/malo.so" "$STUB_LOG"
}

@test "un subcomando desconocido muestra el uso" {
  run "$SCRIPT" destruir
  [ "$status" -eq 2 ]
  [[ $output == *"backup"*"prune"*"status"*"restore-test"* ]]
}
```

**Verificación:**

- `bash $S/verificar.sh respaldos-drive 1 --rojo 'cd /home/cesar/Dev/personal/calify-fit-api && bats tools/backup/tests/drive-backup-upload.bats'` (antes del script).
- `bash $S/verificar.sh respaldos-drive 1 'cd /home/cesar/Dev/personal/calify-fit-api && bats tools/backup/tests/drive-backup-upload.bats'` → 13 tests pasan.
- `bash $S/verificar.sh respaldos-drive 1 'cd /home/cesar/Dev/personal/calify-fit-api && shellcheck -x tools/backup/drive-backup.sh tools/backup/tests/stubs/docker tools/backup/tests/stubs/rclone'` → sin hallazgos.

## Tarea 2 — Retención (7 diarios, 4 semanales), copia semanal y `status`

**Archivos:** `tools/backup/drive-backup.sh`, `tools/backup/tests/drive-backup-retention.bats` (nuevo, exacto).

**Reglas de implementación:**

- Tras subir y verificar el diario: si en `semanales/` no existe `calify-$(date -u -d "$now" +%G-S%V).sql.gz.age`, se
  crea con `rclone copyto "$remote/diarios/$file" "$remote/semanales/<ese nombre>"` (copia en el remoto).
- Rotación (`prune`, y al final de `backup`): de `lsf` se toman **solo** los nombres que calzan con
  `^calify-[0-9]{4}-[0-9]{2}-[0-9]{2}\.sql\.gz\.age$` (diarios) y `^calify-[0-9]{4}-S[0-9]{2}\.sql\.gz\.age$`
  (semanales), se ordenan y se borran con `rclone deletefile` todos menos los `KEEP_*` más recientes. Cualquier otro
  archivo se deja. Un directorio remoto inexistente (`lsf` con rc 3) equivale a vacío.
- Si la subida o la verificación fallan **no se rota** (nunca se borra un respaldo bueno tras uno fallido).
- `status`: toma el diario más reciente por nombre; `hours` = horas enteras entre las 00:00 UTC de su fecha y
  «ahora». Sin respaldos, o con `hours > MAX_AGE_HOURS` → rc `1`. Imprime `STATUS file=… hours=…`.

**Test de aceptación:** `tools/backup/tests/drive-backup-retention.bats`

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load helper

setup() { common_setup; }

daily() { echo "calify-$1.sql.gz.age"; }
weekly() { echo "calify-$1.sql.gz.age"; }

@test "la primera corrida de la semana crea la copia semanal ISO" {
  run "$SCRIPT" backup
  [ "$status" -eq 0 ]
  [[ $output == *"weekly=calify-2026-S46.sql.gz.age"* ]]
  cmp "$(remote diarios)/$(daily 2026-11-11)" "$(remote semanales)/$(weekly 2026-S46)"
}

@test "la segunda corrida de la misma semana no duplica la semanal" {
  run "$SCRIPT" backup
  [ "$status" -eq 0 ]
  CALIFY_BACKUP_NOW="2026-11-12T03:20:00Z" run "$SCRIPT" backup
  [ "$status" -eq 0 ]
  [[ $output == *"weekly=none"* ]]
  [ "$(listing semanales)" = "calify-2026-S46.sql.gz.age " ]
  [ "$(listing diarios)" = "calify-2026-11-11.sql.gz.age calify-2026-11-12.sql.gz.age " ]
}

@test "conserva 7 diarios y 4 semanales y borra solo los más viejos" {
  seed diarios "$(daily 2026-11-02)" "$(daily 2026-11-03)" "$(daily 2026-11-04)" "$(daily 2026-11-05)" \
    "$(daily 2026-11-06)" "$(daily 2026-11-07)" "$(daily 2026-11-08)" "$(daily 2026-11-09)" "$(daily 2026-11-10)"
  seed semanales "$(weekly 2026-S41)" "$(weekly 2026-S42)" "$(weekly 2026-S43)" "$(weekly 2026-S44)" "$(weekly 2026-S45)"

  run "$SCRIPT" backup
  [ "$status" -eq 0 ]
  [[ $output == *"pruned=5"* ]]
  [ "$(listing diarios)" = "calify-2026-11-05.sql.gz.age calify-2026-11-06.sql.gz.age calify-2026-11-07.sql.gz.age calify-2026-11-08.sql.gz.age calify-2026-11-09.sql.gz.age calify-2026-11-10.sql.gz.age calify-2026-11-11.sql.gz.age " ]
  [ "$(listing semanales)" = "calify-2026-S43.sql.gz.age calify-2026-S44.sql.gz.age calify-2026-S45.sql.gz.age calify-2026-S46.sql.gz.age " ]
}

@test "nunca borra archivos que no son respaldos suyos" {
  seed diarios LEEME.txt "calify-2020-01-01.sql.gz.age.bak" "otro-2020-01-01.sql.gz.age" \
    "$(daily 2026-11-01)" "$(daily 2026-11-02)" "$(daily 2026-11-03)" "$(daily 2026-11-04)" \
    "$(daily 2026-11-05)" "$(daily 2026-11-06)" "$(daily 2026-11-07)" "$(daily 2026-11-08)"

  run "$SCRIPT" prune
  [ "$status" -eq 0 ]
  [ -e "$(remote diarios)/LEEME.txt" ]
  [ -e "$(remote diarios)/calify-2020-01-01.sql.gz.age.bak" ]
  [ -e "$(remote diarios)/otro-2020-01-01.sql.gz.age" ]
  [ ! -e "$(remote diarios)/$(daily 2026-11-01)" ]
  [ -e "$(remote diarios)/$(daily 2026-11-02)" ]
  refute grep -q "mariadb-dump" "$STUB_LOG"
}

@test "prune sobre un remoto vacío no falla" {
  run "$SCRIPT" prune
  [ "$status" -eq 0 ]
}

@test "si la subida falla no se rota nada" {
  seed diarios "$(daily 2026-11-02)" "$(daily 2026-11-03)" "$(daily 2026-11-04)" "$(daily 2026-11-05)" \
    "$(daily 2026-11-06)" "$(daily 2026-11-07)" "$(daily 2026-11-08)" "$(daily 2026-11-09)" "$(daily 2026-11-10)"

  STUB_RCLONE_FAIL=copyto run "$SCRIPT" backup
  [ "$status" -eq 1 ]
  [ -e "$(remote diarios)/$(daily 2026-11-02)" ]
  refute grep -q "rclone .*deletefile" "$STUB_LOG"
}

@test "una retención menor que 7 diarios o 4 semanales se rechaza" {
  write_conf "CALIFY_BACKUP_KEEP_DAILY=3"
  run "$SCRIPT" prune
  [ "$status" -eq 2 ]
  write_conf "CALIFY_BACKUP_KEEP_WEEKLY=1"
  run "$SCRIPT" prune
  [ "$status" -eq 2 ]
  refute grep -q "deletefile" "$STUB_LOG"
}

@test "status informa la antigüedad y falla si el respaldo es viejo o no existe" {
  run "$SCRIPT" status
  [ "$status" -eq 1 ]

  run "$SCRIPT" backup
  [ "$status" -eq 0 ]

  CALIFY_BACKUP_NOW="2026-11-12T12:00:00Z" run "$SCRIPT" status
  [ "$status" -eq 0 ]
  [[ $output == *"STATUS file=calify-2026-11-11.sql.gz.age hours=36"* ]]

  CALIFY_BACKUP_NOW="2026-11-13T01:00:00Z" run "$SCRIPT" status
  [ "$status" -eq 1 ]
  [[ $output == *"hours=49"* ]]
}
```

**Verificación:**

- `--rojo` del archivo antes del código.
- `bash $S/verificar.sh respaldos-drive 2 'cd /home/cesar/Dev/personal/calify-fit-api && bats tools/backup/tests'` → 21 tests pasan.
- `shellcheck` como en la Tarea 1 → sin hallazgos.

## Tarea 3 — `restore-test`: bajar, descifrar e importar en una base desechable

**Archivos:** `tools/backup/drive-backup.sh`, `tools/backup/tests/drive-backup-restore.bats` (nuevo, exacto).

**Reglas de implementación:**

- `restore-test --identity <archivo>`: si `CALIFY_BACKUP_IS_SERVER=1` → rc `4`, mensaje «la restauración de prueba
  no corre en el servidor: la clave privada no vive ahí», **sin** llamar a `age`, `rclone` ni `docker`. Sin
  `--identity` o con un archivo ilegible → rc `2`. Aquí **no** aplica la guarda de «clave privada junto a la
  configuración» si la identidad está fuera del directorio de la configuración.
- Pasos: (1) último diario por nombre (`lsf`); sin respaldos → `RESTORE_FAILED stage=list`, rc `1`.
  (2) `rclone copyto` a un temporal. (3) contenedor desechable:
  `"$DOCKER" run -d --rm --network none --name "calify-restore-$$" -e MARIADB_ROOT_PASSWORD -e
  MARIADB_DATABASE=calify_restore mariadb:11`, con `MARIADB_ROOT_PASSWORD` aleatorio exportado en el entorno del
  proceso (no en `argv`). (4) esperar `"$DOCKER" exec <c> healthcheck.sh --connect --innodb_initialized` hasta 60
  intentos. (5) `"$AGE" -d -i "$identity" "$tmp/$file" | gunzip | "$DOCKER" exec -i <c> sh -c
  'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" exec mariadb -u root calify_restore'` con `pipefail` (`stage=decrypt` si
  falla). (6) contar con una consulta a `information_schema.tables` las diez tablas esperadas (`users`,
  `migrations` y las ocho `calify_*` de `backend-api`); si no son 10 → rc `5`, `RESTORE_FAILED stage=tables`.
  (7) `RESTORE_OK file=… tables=10`.
- El contenedor se elimina **siempre** (`"$DOCKER" rm -f` en el `trap`), y el temporal también.
- El SQL descifrado nunca se escribe en disco del host.

**Test de aceptación:** `tools/backup/tests/drive-backup-restore.bats`

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load helper

setup() {
  common_setup
  "$SCRIPT" backup > /dev/null
  : > "$STUB_LOG"
}

@test "restore-test baja, descifra e importa el último respaldo completo" {
  run "$SCRIPT" restore-test --identity "$IDENTITY"
  [ "$status" -eq 0 ]
  [[ $output == *"RESTORE_OK file=calify-2026-11-11.sql.gz.age tables=10"* ]]
  cmp "$STUB_STATE/imported.sql" "$STUB_DUMP"
  grep -q "docker ld= run -d --rm --network none" "$STUB_LOG"
  grep -q "docker ld= rm -f" "$STUB_LOG"
  [ "$(tmp_files)" = "0" ]
}

@test "restore-test usa el respaldo más reciente" {
  write_dump users migrations
  CALIFY_BACKUP_NOW="2026-11-12T03:20:00Z" "$SCRIPT" backup > /dev/null
  run "$SCRIPT" restore-test --identity "$IDENTITY"
  [ "$status" -eq 5 ]
  [[ $output == *"RESTORE_FAILED stage=tables"* ]]
  [[ $output == *"calify-2026-11-12.sql.gz.age"* ]]
  grep -q "docker ld= rm -f" "$STUB_LOG"
}

@test "la contraseña de la base desechable no viaja en los argumentos" {
  run "$SCRIPT" restore-test --identity "$IDENTITY"
  [ "$status" -eq 0 ]
  refute grep -q "MARIADB_ROOT_PASSWORD=" "$STUB_LOG"
  grep -q -- "-e MARIADB_ROOT_PASSWORD " "$STUB_LOG"
}

@test "con otra identidad no descifra, falla y limpia" {
  age-keygen -o "$BATS_TEST_TMPDIR/keys/otra.txt" 2> /dev/null
  run "$SCRIPT" restore-test --identity "$BATS_TEST_TMPDIR/keys/otra.txt"
  [ "$status" -eq 1 ]
  [[ $output == *"RESTORE_FAILED stage=decrypt"* ]]
  grep -q "docker ld= rm -f" "$STUB_LOG"
  [ "$(tmp_files)" = "0" ]
}

@test "en el servidor la restauración de prueba está prohibida" {
  write_conf "CALIFY_BACKUP_IS_SERVER=1"
  run "$SCRIPT" restore-test --identity "$IDENTITY"
  [ "$status" -eq 4 ]
  [[ $output == *"no corre en el servidor"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "sin identidad o sin respaldos falla con un mensaje claro" {
  run "$SCRIPT" restore-test
  [ "$status" -eq 2 ]
  run "$SCRIPT" restore-test --identity "$BATS_TEST_TMPDIR/no-existe.txt"
  [ "$status" -eq 2 ]

  rm -rf "$STUB_REMOTE_DIR/calify-fit-respaldos"
  run "$SCRIPT" restore-test --identity "$IDENTITY"
  [ "$status" -eq 1 ]
  [[ $output == *"RESTORE_FAILED stage=list"* ]]
}
```

**Verificación:**

- `--rojo` del archivo antes del código.
- `bash $S/verificar.sh respaldos-drive 3 'cd /home/cesar/Dev/personal/calify-fit-api && bats tools/backup/tests'` → 27 tests pasan.
- `shellcheck` como en la Tarea 1 → sin hallazgos.

## Tarea 4 — Programación, ejemplo de configuración, guía y cierre

**Archivos:** `tools/backup/systemd/calify-drive-backup.service` y `calify-drive-backup.timer` (nuevos),
`tools/backup/drive-backup.env.example` (nuevo), `README-despliegue.md` (sección «Respaldo cifrado a Google
Drive»), `tools/backup/tests/drive-backup-artifacts.bats` (nuevo, exacto).

**Reglas de implementación:**

- Unidades de systemd **de usuario** (las instala el usuario de la isla en `~/.config/systemd/user/`):
  - `.service`: `Type=oneshot`, `ExecStart=%h/respaldo/drive-backup.sh backup`,
    `Environment=CALIFY_BACKUP_CONF=%h/respaldo/drive-backup.env`, `UMask=0077`, `NoNewPrivileges=yes`, `Nice=10`,
    `TimeoutStartSec=1h`, `After=network-online.target`. Sin secretos ni rutas de otra entidad.
  - `.timer`: `OnCalendar=*-*-* 03:20:00`, `RandomizedDelaySec=20m`, `Persistent=true`, `WantedBy=timers.target`.
- `drive-backup.env.example`: todas las claves del contrato, con `CALIFY_BACKUP_AGE_RECIPIENT=` **vacío**,
  `CALIFY_BACKUP_REMOTE=calify-drive:calify-fit-respaldos`, `CALIFY_BACKUP_IS_SERVER=1`, y un comentario por clave.
- `README-despliegue.md`, sección nueva (después de «Respaldos»), con estos apartados: qué hace y por qué es una
  segunda copia independiente de restic/R2; **lo que hace César una sola vez** (generar la identidad `age` en su
  equipo y guardarla en su gestor de contraseñas; crear el OAuth client propio y **publicarlo** —en *Testing* el
  token caduca a la semana—; `rclone config` con scope `drive.file` en la cuenta personal; copiar `rclone.conf` a la
  isla con modo `600`); instalación del script, el `.env` y las unidades (`systemctl --user enable --now
  calify-drive-backup.timer`, `loginctl enable-linger`); cómo correr `status`; cómo correr `restore-test` **desde su
  equipo** y con qué frecuencia (mensual); qué hace falta además del archivo para restaurar de verdad (`APP_KEY`
  de sops: sin ella las columnas de salud no se descifran); retención 7/4; y que borrar una cuenta no la purga de
  los respaldos ya hechos (desaparece al rotar: 4 semanas como máximo).
- Ningún archivo versionado contiene una clave `age1…` real, una `AGE-SECRET-KEY-`, un token ni un `client_secret`.

**Test de aceptación:** `tools/backup/tests/drive-backup-artifacts.bats`

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load helper

UNITS="$ROOT/tools/backup/systemd"
EXAMPLE="$ROOT/tools/backup/drive-backup.env.example"
GUIDE="$ROOT/README-despliegue.md"

@test "el timer corre a diario, con retardo aleatorio y recupera corridas perdidas" {
  grep -q '^OnCalendar=\*-\*-\* 03:20:00$' "$UNITS/calify-drive-backup.timer"
  grep -q '^Persistent=true$' "$UNITS/calify-drive-backup.timer"
  grep -q '^RandomizedDelaySec=20m$' "$UNITS/calify-drive-backup.timer"
  grep -q '^WantedBy=timers.target$' "$UNITS/calify-drive-backup.timer"
}

@test "el servicio llama al script con su configuración y sin privilegios nuevos" {
  grep -q '^Type=oneshot$' "$UNITS/calify-drive-backup.service"
  grep -q '^ExecStart=%h/respaldo/drive-backup.sh backup$' "$UNITS/calify-drive-backup.service"
  grep -q '^Environment=CALIFY_BACKUP_CONF=%h/respaldo/drive-backup.env$' "$UNITS/calify-drive-backup.service"
  grep -q '^UMask=0077$' "$UNITS/calify-drive-backup.service"
  grep -q '^NoNewPrivileges=yes$' "$UNITS/calify-drive-backup.service"
}

@test "el ejemplo de configuración trae todas las claves y ningún secreto" {
  for key in CALIFY_BACKUP_AGE_RECIPIENT CALIFY_BACKUP_REMOTE CALIFY_BACKUP_RCLONE_CONF CALIFY_BACKUP_DB_CONTAINER \
    CALIFY_BACKUP_DB_NAME CALIFY_BACKUP_DB_USER CALIFY_BACKUP_DB_PASSWORD_VAR CALIFY_BACKUP_KEEP_DAILY \
    CALIFY_BACKUP_KEEP_WEEKLY CALIFY_BACKUP_MAX_AGE_HOURS CALIFY_BACKUP_IS_SERVER; do
    grep -q "^$key=" "$EXAMPLE"
  done
  grep -q '^CALIFY_BACKUP_AGE_RECIPIENT=$' "$EXAMPLE"
  grep -q '^CALIFY_BACKUP_IS_SERVER=1$' "$EXAMPLE"
  grep -q '^CALIFY_BACKUP_KEEP_DAILY=7$' "$EXAMPLE"
  grep -q '^CALIFY_BACKUP_KEEP_WEEKLY=4$' "$EXAMPLE"
}

@test "nada versionado trae claves de age, tokens ni secretos de OAuth" {
  cd "$ROOT"
  run git grep -l -E 'AGE-SECRET-KEY-1[A-Z0-9]{20,}|age1[a-z0-9]{58}|client_secret *= *[A-Za-z0-9_-]{8,}|"refresh_token"' -- . ':!tools/backup/tests'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "la guía explica lo que solo César puede hacer y cómo se restaura" {
  for text in "Respaldo cifrado a Google Drive" "age-keygen" "drive.file" "In production" "rclone config" \
    "restore-test" "APP_KEY" "calify-drive-backup.timer" "enable-linger" "cuenta personal"; do
    grep -q -- "$text" "$GUIDE"
  done
  refute grep -q -E 'age1[a-z0-9]{58}|AGE-SECRET-KEY-1' "$GUIDE"
}

@test "el script es ejecutable y hay un target de make para sus pruebas" {
  [ -x "$ROOT/tools/backup/drive-backup.sh" ]
  [ -x "$STUBS/docker" ]
  [ -x "$STUBS/rclone" ]
  grep -q '^backup-drive-test:' "$ROOT/Makefile"
}
```

**Verificación (final):**

- `--rojo` del archivo antes de los cambios.
- `bash $S/verificar.sh respaldos-drive final 'cd /home/cesar/Dev/personal/calify-fit-api && make backup-drive-test'` → 33 tests pasan.
- `bash $S/verificar.sh respaldos-drive final 'cd /home/cesar/Dev/personal/calify-fit-api && shellcheck -x tools/backup/drive-backup.sh tools/backup/tests/stubs/docker tools/backup/tests/stubs/rclone'` → sin hallazgos.
- `bash $S/verificar.sh respaldos-drive final 'cd /home/cesar/Dev/personal/calify-fit-api && make backup-test'` → las pruebas de respaldo que ya existían siguen en verde.
- `bash $S/verificar.sh respaldos-drive final 'cd /home/cesar/Dev/personal/calify-fit-api && make test'` → suite Pest en verde (`EstructuraDelReadmeTest`, `DeploymentArtifactTest` e `HigieneDeDespliegueTest` incluidos).
- Prueba real sin Google ni producción (rclone real con un remoto `alias` local, `age` real, MariaDB real desechable), registrada en `verificacion.txt`:
  `bash $S/verificar.sh respaldos-drive final 'cd /home/cesar/Dev/personal/calify-fit-api && tools/backup/tests/e2e-local.sh'`
  — el constructor escribe `tools/backup/tests/e2e-local.sh`: levanta `mariadb:11` con una base de ocho tablas
  `calify_*` más `users` y `migrations`, define `RCLONE_CONFIG_CALIFYLOCAL_TYPE=alias` y
  `RCLONE_CONFIG_CALIFYLOCAL_REMOTE=<directorio temporal>`, corre `backup` y `restore-test` con los binarios reales
  y termina con `RESTORE_OK … tables=10`; borra contenedores y temporales al salir. Salida esperada: rc 0.
- `bash $S/verificar.sh respaldos-drive final 'cd /home/cesar/Dev/personal/calify-fit-api && red-team-fuzzer .'` y `bash $S/verificar.sh respaldos-drive final 'cd /home/cesar/Dev/personal/calify-fit-api && universal-pattern-detector --with-semgrep .'` → salida 0.

**Criterios de aceptación:** los cuatro archivos `.bats` en verde (33 tests); `shellcheck` limpio; la prueba real
local termina en `RESTORE_OK`; ningún secreto versionado; ningún test existente modificado; un commit local por
tarea en `feature/respaldos-drive`; ningún archivo de `calify-fit` ni de `infra-contabo` modificado.

## Álbum de fotos de la PWA

La copia del álbum **cifrado** de la PWA a Google Drive del propio usuario es trabajo de frontend y va en su propio
plan: `/home/cesar/Dev/personal/calify-fit/.superpowers/minimax/album-drive/plan.md`. No comparte nada con este
script: usa Google Identity Services en el navegador con scope `drive.file` y otro OAuth client (tipo «aplicación
web»), no el de rclone. Las fotos nunca pasan por el backend ni entran en este respaldo.

## Fuera de alcance

- Instalar el script, el `.env`, `rclone.conf` y las unidades en la isla real, y darla de alta en `infra-contabo`
  (etapa `produccion`; el coordinador lo ejecuta por VPN cuando César haya hecho sus pasos).
- Crear la identidad `age`, el OAuth client y autorizar rclone: solo César (ver guía).
- Alertas por correo/Telegram cuando `status` falla: se conecta al rol `alertas` en la etapa `produccion`.
- Job de CI para `bats` (hoy se corre con `make backup-drive-test`; el `ci.yml` del scaffold no instala `age`).
- Respaldo de `storage/`, de Redis o de los volúmenes: lo cubre restic/R2 del rol `respaldos`.
- Retención mensual y anual (la tiene restic/R2), purga selectiva de un usuario dentro de respaldos ya hechos.
- Push de la rama, PR y merge: los hace el arquitecto tras la revisión.

PLAN_LISTO
