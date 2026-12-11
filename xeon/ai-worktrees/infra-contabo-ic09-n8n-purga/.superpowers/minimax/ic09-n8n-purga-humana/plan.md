# Plan: la purga de respaldos de un tenant exige aprobación humana y falla cerrada ante un id desconocido (`ic09-n8n-purga-humana`)

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo `infra-contabo` (Hefesto, cuenta GitHub personal `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/infra-contabo-ic09-n8n-purga`, rama `bugfix/ic09-n8n-purga-humana`.
**Base apilada: `feature/respaldos-encender` @ `3287e19`** (rama local del carril en construcción en
`/home/cesar/ai-worktrees/infra-contabo-respaldos-encender`, todavía sin push; su base es
`origin/feature/hefesto-desplegar` @ `2c24f92`). Motivo: este plan tiene que cambiar `cmd_purgar` en
`roles/respaldos/files/respaldo`, que ese carril también edita (otras funciones), y además comparte `Makefile` y
`README.md`. Al integrar, esta rama va **después** de `feature/respaldos-encender` (rebase sobre su punta final).
Solo commits locales con `git commit --only -- <rutas>`. Nada de push, PR, CI, `make apply`, `make check`, sops, `.env`
ni conexión a Contabo. Cierra IC-09 de `~/Dev/reports/personal/auditoria-hefesto-infra-contabo-20261201.md`.

## Diagnóstico

Verificado en el worktree (números de línea de `3287e19`):

- `roles/tenants_host/files/ops-dispatch:141-142` acepta el verbo `backups-purge` en el perfil `ops` (la llave SSH de
  n8n) y `:163-165` solo valida `<id>` contra `^[a-z][a-z0-9]{2,19}$`; `:255-268` lo ejecuta como root por sudo
  (`acciones/<verbo>`).
- `roles/tenants_host/files/acciones/backups-purge:26-30`: la única condición antes de borrar es que haya backend y
  que el tenant no tenga contenedores **corriendo**; después llama a `respaldos-purgar <id> --confirmar-borrado=<id>`
  (`:30`) y borra `/var/lib/hefesto/exports/<id>` (`:33-36`). La «confirmación» la arma el propio script: ninguna
  persona interviene. Quien controle n8n (un workflow manipulado, la credencial `n8n-ops` o la llave `ops`) encadena
  `coolify detener <id>` (`ops-dispatch:204`) y `backups-purge <id>` y borra al instante todos los snapshots y las
  exportaciones del tenant. Hoy está latente: `backups-purge` no está en `tenants_host_acciones_externas`
  (`roles/tenants_host/defaults/main.yml:54-60`), pero el día que se agregue el defecto queda vivo.
- `roles/respaldos/files/respaldo:525-529` (`cmd_purgar`): comprueba `RESPALDOS_TIPO=tenant` **solo si existe**
  `repos/<id>.conf`. Con un id válido sin `.conf` en este host (el repo de otro servidor que comparte bucket y prefijo,
  o un repo adicional sin declarar) sigue de largo: `purgar_en_backend` (`:476-513`) hace `forget --prune` y
  `rclone purge respaldos:<bucket>/<prefijo>/<id>` (`:505`) con la credencial principal, sin necesitar la clave restic.
  El filtro «solo tenants» deja pasar ids desconocidos.
- `respaldos-purgar` (`roles/respaldos/files/respaldos-purgar:7`) solo hace `exec respaldo purgar "$@"`.
- Sudoers de `hefesto-ops` (`roles/tenants_host/templates/sudoers.j2:5-12`): solo los scripts fijos y
  `acciones/<lista>`. Un script nuevo en `/usr/local/sbin` que no esté ahí es inalcanzable para n8n.
- Tests actuales: `tests/acciones-respaldos.bats:124-175` fijan el comportamiento viejo (`backups-purge` purga y
  responde `purged`), y `tests/respaldos.bats:671-756` (`purgar: …`) siempre crean el `.conf` antes de purgar: ninguno
  prueba un id sin configuración.
- El IC-08 (`ic08-alertas-salen`, rama `bugfix/ic08-alertas-salen` sobre `origin/main`) ya clasifica
  `RESPALDO_PURGA_SOLICITADA` y `RESPALDO_PURGADO` como críticas (salen al momento por Resend). Este plan solo emite la
  primera; no toca `roles/alertas_envio`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. La aprobación es un archivo de una línea que deja la acción de n8n y que un script de root
(fuera del alcance de sudo de n8n) consume. Es la forma de «solicitud diferida» de un Command, pero en bash no hay objeto
que encapsular: un Command formal (https://refactoring.guru/design-patterns/command) agregaría indirección sin quitar
riesgo. Lo que da la seguridad es la frontera de privilegios (sudoers + 0700), no la estructura del código.

## Decisiones

1. **Mecanismo de confirmación humana: aprobación explícita por root, fuera del alcance de n8n.** `backups-purge <id>`
   (lo único que n8n puede llamar) ya **no borra nada**: valida, deja `/var/lib/hefesto/purgas/<id>` (root, 0600,
   `solicitada=<ISO-8601>`) y escribe `RESPALDO_PURGA_SOLICITADA id=<id> origen=n8n` (crítica: sale al momento por correo
   con IC-08). La purga real la hace una persona con `hefesto-purga aprobar <id> --confirmar-borrado=<id>` (root,
   `/usr/local/sbin/hefesto-purga`, modo 0700, **no** está en sudoers de `hefesto-ops` ni en los verbos de
   `ops-dispatch`), en el servidor por la VPN o con `make purga-aprobar TENANT=<id> CONFIRMAR=<id> VIA=vpn`. Se descartan:
   un token de un solo uso (habría que entregarlo por un canal que n8n no vea y guardarlo; más piezas, mismo resultado)
   y un timer que ejecute a los N días (sigue sin persona).
2. **Falla cerrada en las dos capas**: `cmd_purgar` exige `repos/<id>.conf` como archivo regular (no enlace) con
   `RESPALDOS_TIPO=tenant`; sin él, sale 2 sin llamar a restic, rclone ni systemctl. `backups-purge` aplica la misma
   regla antes de dejar la solicitud (`repo_sin_conf` / `no_es_tenant`) y `hefesto-purga aprobar` la hereda al llamar a
   `respaldos-purgar`. Consecuencia documentada: hay que aprobar la purga **antes** de sacar el tenant de
   `respaldos_tenants` (ese `make apply` borra su `.conf`).
3. **Contrato con n8n**: `backups-purge` responde `{"ok":true,"pending_approval":true,"id":"<id>","requested_at":"<ISO>"}`.
   Repetirla es idempotente (misma fecha, sin otra alerta). Los errores conservan los nombres de antes
   (`tenant_en_ejecucion`, `docker_no_disponible`, `respaldos_sin_backend`) más `repo_sin_conf`, `no_es_tenant` y
   `solicitud_invalida`. El workflow de n8n (otro repo) debe tratar `pending_approval` como «pedido, no purgado».
4. `backups-purge` sigue **fuera** de `tenants_host_acciones_externas` por omisión: agregarla ahora es seguro (solo pide),
   pero es decisión de César.

## Reglas para el constructor

- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Solo en este
  worktree. Si `git` o `grep` fallan por PATH: `export PATH=$HOME/.local/bin:$HOME/bin:$PATH`.
- **No toques nada del carril `respaldos-encender` salvo lo que este plan nombra**: en `roles/respaldos/files/respaldo`
  solo la función `cmd_purgar`; nada de `roles/respaldos/defaults`, `templates`, `tasks`, `hefesto-restauracion`,
  `tests/respaldos*.bats`, `tests/stubs/respaldos-*`, `scripts/respaldos-listo.py`, `group_vars/**`, `docs/**`. En
  `Makefile` y `README.md`, solo los bloques que nombra cada tarea. Nunca trabajes en
  `/home/cesar/ai-worktrees/infra-contabo-respaldos-encender`.
- TDD por tarea: crea el test, corre el rojo con `verificar.sh … <N> --rojo '<cmd>'` (el mismo comando literal que el
  verde), implementa, corre el verde con `verificar.sh … <N> '<cmd>'`, commitea con `git commit --only -- <rutas>`.
  Mensajes en español, sin atribución a IA ni `Co-Authored-By`. Nunca `git add -A`, `reset`, `rebase`, push.
- **Regla de stubs**: los stubs nuevos guardan cada llamada en un archivo propio de `STUB_ARGV_DIR` con
  `printf '%s\0' "$@"` (NUL: un argumento con espacios sigue siendo uno) y los tests lo leen con Python
  (`split('\0')`). Nunca reconstruyas argv desde `$*`.
- Ningún test llama a restic, rclone, docker, systemctl ni Ansible contra un host real; `ansible-playbook` solo en local
  (`tests/render/`, helpers `tarea` y `renderizar` de `tests/ayudante.bash`).
- El constructor NO corre dentro de `~/bin/carga-segura`: cada comando de test va envuelto una sola vez, sin anidar, y **no**
  subas `CARGA_MAX_*` (ni por entorno ni en archivos). Los bats van con `PATH=/usr/bin:$PATH` (pipx roto en el Xeon).
- No toques `~/.claude/skills/**`, `.env`, `group_vars/*/secretos.sops.yaml` ni este plan.
- Si un comando de verificación no se puede ejecutar por el entorno (no por el código), regístralo igual con
  `verificar.sh` y explica la causa en el commit.

## Tarea 1: `respaldo purgar` falla cerrado ante un id sin configuración local de tenant

Archivos: `roles/respaldos/files/respaldo` (solo `cmd_purgar`, `:515-544`), `tests/respaldos-purgar-cerrado.bats` (nuevo).

### Implementación

En `cmd_purgar`, reemplaza el bloque `if [[ -r "$DIR/repos/$id.conf" ]]; then … fi` (`:525-529`) por una comprobación
que **falla cerrada**, en este orden y antes de cualquier `cargar_backend`, restic, rclone o systemctl:

```bash
  local conf="$DIR/repos/$id.conf"
  if [[ ! -f $conf || -L $conf || ! -r $conf ]]; then
    echo "$id no tiene configuración de respaldos en este servidor: no se purga" >&2
    return 2
  fi
  tipo=$(sed -nE 's/^RESPALDOS_TIPO=(.*)$/\1/p' "$conf")
  [[ $tipo == tenant ]] || { echo "$id no es un tenant (tipo=$(valor "$tipo")): no se purga" >&2; return 2; }
  cuenta=$(sed -nE 's/^RESPALDOS_CUENTA=(.*)$/\1/p' "$conf")
```

Actualiza el comentario de cabecera de `cmd_purgar` (`:515-516`): «Solo repos de tenant con su configuración en este
servidor; un id desconocido no se purga (falla cerrada)». Nada más cambia en el archivo.

### Tests de aceptación: `tests/respaldos-purgar-cerrado.bats` (nuevo, completo)

```bash
#!/usr/bin/env bats
# IC-09: respaldos-purgar falla cerrado ante un id sin configuración local de tenant. Antes, sin repos/<id>.conf,
# seguía de largo y hacía forget --prune y rclone purge del prefijo <id> con la credencial principal.
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/tests/stubs"
P="$RAIZ/roles/respaldos/files/respaldos-purgar"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh"
  export LOGGER_BIN=true
  export RESTIC_BIN="$S/respaldos-restic" RCLONE_BIN="$S/respaldos-rclone" SYSTEMCTL_BIN="$S/systemctl"
  export DOCKER_BIN="$S/respaldos-docker"
  export STUB_RESTIC_DIR="$BATS_TEST_TMPDIR/restic"
  export RESPALDOS_DIR="$BATS_TEST_TMPDIR/etc"
  export RESPALDOS_ESTADO="$BATS_TEST_TMPDIR/estado"
  export RESPALDOS_SCRATCH="$BATS_TEST_TMPDIR/scratch"
  mkdir -p "$ESTADO_ALERTAS" "$RESPALDOS_DIR/repos" "$RESPALDOS_ESTADO" "$STUB_RESTIC_DIR/repos"
  : > "$LOG_ALERTAS"
  : > "$STUB_LOG"
  cat > "$RESPALDOS_DIR/backend-r2.env" <<'EOF'
AWS_ACCESS_KEY_ID=AKIDPRUEBASECRETO0001
AWS_SECRET_ACCESS_KEY=secretoawsdepruebaquenodebeaparecer00000000
AWS_DEFAULT_REGION=auto
RESPALDOS_ENDPOINT=https://cuenta.r2.cloudflarestorage.com
RESPALDOS_BUCKET=respaldos-prueba
RESPALDOS_PREFIJO=restic
RESPALDOS_PROVEEDOR=Cloudflare
EOF
  cat > "$RESPALDOS_DIR/general.env" <<'EOF'
RESPALDOS_CUOTA_BYTES=10000000000
RESPALDOS_CUOTA_UMBRAL=80
RESPALDOS_CHECK_SUBSET=5%
EOF
  # El repo "ajeno" existe en el bucket (otro servidor con el mismo bucket y prefijo), pero no en este host.
  touch "$STUB_RESTIC_DIR/repos/ajeno"
}

@test "purgar se niega (2) si el id no tiene configuración local, aunque su repo exista en el bucket" {
  run "$P" ajeno --confirmar-borrado=ajeno
  [ "$status" -eq 2 ]
  [[ "$output" == *"ajeno no tiene configuración de respaldos en este servidor: no se purga"* ]]
  [ ! -s "$STUB_LOG" ] || { echo "llamó a algo:"; cat "$STUB_LOG"; return 1; }
  run ! grep -q 'purge' "$STUB_LOG"
  [ ! -s "$LOG_ALERTAS" ]
}

@test "purgar se niega si la configuración es un enlace simbólico o un directorio" {
  printf 'RESPALDOS_TIPO=tenant\nRESPALDOS_PLAN=basico\n' > "$BATS_TEST_TMPDIR/otro.conf"
  ln -s "$BATS_TEST_TMPDIR/otro.conf" "$RESPALDOS_DIR/repos/enlace.conf"
  run "$P" enlace --confirmar-borrado=enlace
  [ "$status" -eq 2 ]
  [[ "$output" == *"enlace no tiene configuración de respaldos en este servidor"* ]]
  mkdir "$RESPALDOS_DIR/repos/carpeta.conf"
  run "$P" carpeta --confirmar-borrado=carpeta
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "purgar con configuración que no es de tenant sigue negándose sin tocar nada" {
  printf 'RESPALDOS_TIPO=isla\nRESPALDOS_PLAN=basico\n' > "$RESPALDOS_DIR/repos/islax.conf"
  run "$P" islax --confirmar-borrado=islax
  [ "$status" -eq 2 ]
  [[ "$output" == *"islax no es un tenant (tipo=isla): no se purga"* ]]
  [ ! -s "$STUB_LOG" ]
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 1 --rojo '~/bin/carga-segura ic09-n8n-purga-humana-t1 -- env PATH=/usr/bin:$PATH bats tests/respaldos-purgar-cerrado.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 1 '~/bin/carga-segura ic09-n8n-purga-humana-t1 -- env PATH=/usr/bin:$PATH bats tests/respaldos-purgar-cerrado.bats && ~/bin/carga-segura ic09-n8n-purga-humana-t1b -- env PATH=/usr/bin:$PATH bats --filter "^purgar:" tests/respaldos.bats'
```

Commit: `git commit --only -- roles/respaldos/files/respaldo tests/respaldos-purgar-cerrado.bats`.

## Tarea 2: `backups-purge` (n8n) solo deja una solicitud; nunca borra

Archivos: `roles/tenants_host/files/acciones/backups-purge`, `tests/purga-solicitud.bats` (nuevo),
`tests/acciones-respaldos.bats` (borrar su sección `# --- backups-purge ---`, `:124-175`, que fija el comportamiento
viejo; el resto del archivo no cambia).

### Implementación

Reescribe `roles/tenants_host/files/acciones/backups-purge` conservando la carga de la biblioteca (`:11-15`) y la
validación de argumentos (`:17`):

- Cabecera: `backups-purge <id>: PIDE la purga de los respaldos de un tenant dado de baja; no borra nada.` Explica la
  solicitud, la alerta, `hefesto-purga aprobar` y la respuesta.
- Rutas por `cfg` (como hoy): `RESPALDOS_DIR` (`/etc/respaldos`), `PURGAS=$(cfg ACC_PURGAS /var/lib/hefesto/purgas)`;
  biblioteca de alertas `source "$(cfg ALERTAS_LIB /usr/local/lib/alertas.sh)"` después de `acciones.sh`.
- En este orden:
  1. `[[ -r $RESPALDOS_DIR/backend-r2.env ]] || fallar respaldos_sin_backend`.
  2. `conf="$RESPALDOS_DIR/repos/$id.conf"`; si `! -f`, `-L` o `! -r` → `fallar repo_sin_conf`; si su
     `RESPALDOS_TIPO` no es `tenant` → `fallar no_es_tenant`.
  3. `docker ps -q --filter "label=cl.hefesto.client_id=$id"` como hoy (`docker_no_disponible`, `tenant_en_ejecucion`).
  4. Directorio de solicitudes: si `$PURGAS` existe y es enlace o no es directorio → `fallar solicitud_invalida`; si no
     existe, `mkdir -m 700 -- "$PURGAS"` (con `umask 077` de la biblioteca).
  5. `s="$PURGAS/$id"`: si existe y es enlace o no es archivo regular → `fallar solicitud_invalida`. Si ya existe
     (regular), lee su línea `solicitada=<ISO>` y responde con esa fecha **sin** volver a alertar. Si no existe,
     `fecha=$(date -Is)`, escribe `solicitada=$fecha` en un temporal del mismo directorio (`mktemp -p "$PURGAS"`),
     `chmod 600` y `mv -f` al nombre final; después `alerta RESPALDO_PURGA_SOLICITADA "id=$id" origen=n8n`.
  6. Imprime `{"ok":true,"pending_approval":true,"id":"<id>","requested_at":"<fecha>"}` y sale 0.
- No llama a `respaldos-purgar` ni borra exportaciones: eso pasa a `hefesto-purga` (Tarea 3).

### Tests de aceptación: `tests/purga-solicitud.bats` (nuevo, completo)

```bash
#!/usr/bin/env bats
# IC-09: lo que n8n puede llamar (ops-dispatch → acción backups-purge) solo PIDE la purga. Antes, backups-purge
# llamaba a respaldos-purgar con la confirmación armada por el propio script: nadie la aprobaba.
bats_require_minimum_version 1.5.0
load ayudante

P="$RAIZ/roles/tenants_host/files/acciones/backups-purge"
O="$RAIZ/roles/tenants_host/files/ops-dispatch"

setup() {
  unset SSH_CONNECTION SUDO_USER
  export ACCIONES_LIB="$RAIZ/roles/tenants_host/files/acciones.sh"
  export HEFESTO_CONF="$BATS_TEST_TMPDIR/conf" RESPALDOS_DIR="$BATS_TEST_TMPDIR/respaldos"
  export ACC_PURGAR="$BATS_TEST_TMPDIR/bin/respaldos-purgar" ACC_EXPORTS="$BATS_TEST_TMPDIR/exports"
  export ACC_PURGAS="$BATS_TEST_TMPDIR/purgas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh" LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas" LOGGER_BIN=true
  export STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv"
  B="$BATS_TEST_TMPDIR/bin"
  mkdir -p "$HEFESTO_CONF" "$RESPALDOS_DIR/repos" "$B" "$ACC_EXPORTS" "$ESTADO_ALERTAS" "$STUB_ARGV_DIR"
  : > "$LOG_ALERTAS"
  printf 'RESPALDOS_PREFIJO=restic\n' > "$HEFESTO_CONF/acciones.conf"
  printf 'AWS_ACCESS_KEY_ID=AKIDNODEBESALIR\nAWS_SECRET_ACCESS_KEY=secretoquenodebesalir\n' > "$RESPALDOS_DIR/backend-r2.env"
  printf 'RESPALDOS_TIPO=tenant\nRESPALDOS_PLAN=basico\n' > "$RESPALDOS_DIR/repos/acme.conf"
  # Stubs: cada llamada guarda su argv con NUL en STUB_ARGV_DIR/<stub>.<n> (se conservan los límites de argumentos).
  for n in respaldos-purgar docker sudo; do
    cat > "$B/$n" <<'EOF'
#!/usr/bin/env bash
n=$(basename "$0")
i=$(find "$STUB_ARGV_DIR" -name "$n.*" | wc -l)
printf '%s\0' "$n" "$@" > "$STUB_ARGV_DIR/$n.$((i + 1))"
case $n in
  docker)
    [[ ${STUB_DOCKER_RC:-0} == 0 ]] || exit "$STUB_DOCKER_RC"
    printf '%s\n' "${STUB_DOCKER_IDS:-}" | sed '/^$/d'
    ;;
  sudo)
    # Como sudo -n: solo ejecuta de verdad las acciones del directorio de acciones; el resto (registrador) se ignora.
    [[ ${1:-} == -n ]] && shift
    case ${1:-} in "$OPS_ACCIONES"/*) exec "$@" ;; esac
    ;;
  respaldos-purgar) echo "PURGADO repo=$1 backend=r2 snapshots=3" ;;
esac
EOF
  done
  chmod +x "$B"/*
  export PATH="$B:$PATH"
}

llamadas() { find "$STUB_ARGV_DIR" -name "$1.*" | wc -l; }
lineas() { grep -E "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}[+-][0-9]{2}:[0-9]{2} $1( |$)" "$LOG_ALERTAS" | cut -d' ' -f2- || true; }
RE_OK='^\{"ok":true,"pending_approval":true,"id":"acme","requested_at":"[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}[+-][0-9]{2}:[0-9]{2}"\}$'

@test "backups-purge: no borra nada; deja la solicitud (root 0600) y avisa RESPALDO_PURGA_SOLICITADA" {
  mkdir -p "$ACC_EXPORTS/acme"
  touch "$ACC_EXPORTS/acme/export-20261001T000000Z.tar.zst.age"
  run "$P" acme
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ $output =~ $RE_OK ]] || { echo "respuesta: $output"; return 1; }
  [ "$(llamadas respaldos-purgar)" -eq 0 ]
  [ -e "$ACC_EXPORTS/acme/export-20261001T000000Z.tar.zst.age" ]
  [ -f "$ACC_PURGAS/acme" ] && [ ! -L "$ACC_PURGAS/acme" ]
  [ "$(stat -c %a "$ACC_PURGAS/acme")" = 600 ]
  [ "$(stat -c %a "$ACC_PURGAS")" = 700 ]
  grep -qxE 'solicitada=[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}[+-][0-9]{2}:[0-9]{2}' "$ACC_PURGAS/acme"
  [ "$(lineas RESPALDO_PURGA_SOLICITADA)" = "RESPALDO_PURGA_SOLICITADA id=acme origen=n8n" ]
  [[ "$output" != *AKIDNODEBESALIR* && "$output" != *secretoquenodebesalir* ]]
}

@test "backups-purge: repetida conserva la fecha de la primera solicitud y no vuelve a avisar" {
  run "$P" acme
  [ "$status" -eq 0 ]
  primero=$output
  run "$P" acme
  [ "$status" -eq 0 ]
  [ "$output" = "$primero" ]
  [ "$(lineas RESPALDO_PURGA_SOLICITADA | wc -l)" -eq 1 ]
  [ "$(llamadas respaldos-purgar)" -eq 0 ]
}

@test "backups-purge: falla cerrado ante un id sin configuración local o que no es tenant (sin solicitud)" {
  run "$P" ajeno
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"repo_sin_conf"}' ]
  printf 'RESPALDOS_TIPO=tenant\n' > "$BATS_TEST_TMPDIR/falso.conf"
  ln -s "$BATS_TEST_TMPDIR/falso.conf" "$RESPALDOS_DIR/repos/enlace.conf"
  run "$P" enlace
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"repo_sin_conf"}' ]
  printf 'RESPALDOS_TIPO=isla\n' > "$RESPALDOS_DIR/repos/islax.conf"
  run "$P" islax
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"no_es_tenant"}' ]
  [ ! -e "$ACC_PURGAS/ajeno" ] && [ ! -e "$ACC_PURGAS/enlace" ] && [ ! -e "$ACC_PURGAS/islax" ]
  [ -z "$(lineas RESPALDO_PURGA_SOLICITADA)" ]
  [ "$(llamadas respaldos-purgar)" -eq 0 ]
}

@test "backups-purge: se niega con contenedores corriendo o docker caído, sin dejar solicitud" {
  STUB_DOCKER_IDS=c0ffee000001 run "$P" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"tenant_en_ejecucion"}' ]
  python3 -c '
import sys
a = open(sys.argv[1], "rb").read().split(b"\0")[:-1]
assert a == [b"docker", b"ps", b"-q", b"--filter", b"label=cl.hefesto.client_id=acme"], a
' "$STUB_ARGV_DIR/docker.1"
  STUB_DOCKER_RC=1 run "$P" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"docker_no_disponible"}' ]
  [ ! -e "$ACC_PURGAS/acme" ]
}

@test "backups-purge: sin backend → respaldos_sin_backend; id inválido, servidor o nfc → 2" {
  rm "$RESPALDOS_DIR/backend-r2.env"
  run "$P" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"respaldos_sin_backend"}' ]
  for args in '' 'Acme' 'acme beta' 'servidor' 'nfc' '../x'; do
    # shellcheck disable=SC2086
    run "$P" $args
    [ "$status" -eq 2 ] || { echo "aceptó: [$args]"; return 1; }
  done
}

@test "backups-purge: no sigue enlaces en el directorio ni en la solicitud" {
  mkdir -p "$BATS_TEST_TMPDIR/otro"
  ln -s "$BATS_TEST_TMPDIR/otro" "$ACC_PURGAS"
  run "$P" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"solicitud_invalida"}' ]
  rm "$ACC_PURGAS"
  mkdir -m 700 "$ACC_PURGAS"
  printf 'intacto\n' > "$BATS_TEST_TMPDIR/victima"
  ln -s "$BATS_TEST_TMPDIR/victima" "$ACC_PURGAS/acme"
  run "$P" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"solicitud_invalida"}' ]
  [ "$(cat "$BATS_TEST_TMPDIR/victima")" = intacto ]
  [ -z "$(ls -A "$BATS_TEST_TMPDIR/otro")" ]
}

@test "n8n por ops-dispatch (llave ops): backups-purge deja la solicitud y no purga nada" {
  export OPS_ACCIONES="$BATS_TEST_TMPDIR/acciones" OPS_ESTADO="$BATS_TEST_TMPDIR/estado-ops" OPS_SUDO="$B/sudo"
  mkdir -p "$OPS_ACCIONES" "$OPS_ESTADO"
  printf 'PLAN_basico=10\nPLAN_intermedio=25\nPLAN_premium=50\nEXTRA_MAX=10\n' > "$HEFESTO_CONF/planes.conf"
  cp "$P" "$OPS_ACCIONES/backups-purge"
  chmod 755 "$OPS_ACCIONES/backups-purge"
  mkdir -p "$ACC_EXPORTS/acme"
  touch "$ACC_EXPORTS/acme/export-20261001T000000Z.tar.zst.age"
  SSH_ORIGINAL_COMMAND='backups-purge acme' run "$O" ops < /dev/null
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ ${lines[0]} =~ $RE_OK ]] || { echo "respuesta: $output"; return 1; }
  [ "$(llamadas respaldos-purgar)" -eq 0 ]
  [ -f "$ACC_PURGAS/acme" ]
  [ -e "$ACC_EXPORTS/acme/export-20261001T000000Z.tar.zst.age" ]
  # La acción llegó por sudo con argv exacto (sin pasar por una shell).
  python3 -c '
import glob, sys
llamadas = [open(f, "rb").read().split(b"\0")[:-1] for f in sorted(glob.glob(sys.argv[1] + "/sudo.*"))]
esperada = [b"sudo", b"-n", (sys.argv[2] + "/backups-purge").encode(), b"acme"]
assert esperada in llamadas, llamadas
' "$STUB_ARGV_DIR" "$OPS_ACCIONES"
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 2 --rojo '~/bin/carga-segura ic09-n8n-purga-humana-t2 -- env PATH=/usr/bin:$PATH bats tests/purga-solicitud.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 2 '~/bin/carga-segura ic09-n8n-purga-humana-t2 -- env PATH=/usr/bin:$PATH bats tests/purga-solicitud.bats tests/acciones-respaldos.bats tests/ops-dispatch.bats'
```

El rojo se corre con el test nuevo y la acción **vieja**. Commit:
`git commit --only -- roles/tenants_host/files/acciones/backups-purge tests/purga-solicitud.bats tests/acciones-respaldos.bats`.

## Tarea 3: `hefesto-purga` (solo root): una persona aprueba, rechaza o lista; el rol lo instala fuera del alcance de n8n

Archivos: `roles/tenants_host/files/hefesto-purga` (nuevo, ejecutable), `roles/tenants_host/tasks/main.yml` (dos
tareas nuevas tras «Instalar los scripts del host de tenants», `:229-243`, dentro del mismo bloque), `Makefile` (dos
objetivos junto a `tenants-host-quitar`, `:211-214`; su nombre en `.PHONY` `:48-51`; la ruta en `SCRIPTS_SH` `:77-80`),
`tests/purga-humana.bats` (nuevo).

### Implementación

1. `roles/tenants_host/files/hefesto-purga` (bash). Carga la biblioteca como las acciones:
   `LIB=/usr/local/lib/hefesto-ops/acciones.sh; [[ -n ${SUDO_USER:-}${SSH_CONNECTION:-} ]] || LIB=${ACCIONES_LIB:-$LIB}`
   y `source "$LIB"` (con `set -euo pipefail` antes). Rutas por `cfg`: `ACC_PURGAS` (`/var/lib/hefesto/purgas`),
   `ACC_PURGAR` (`/usr/local/sbin/respaldos-purgar`), `RESPALDOS_DIR` (`/etc/respaldos`), `ACC_EXPORTS`
   (`/var/lib/hefesto/exports`); prefijo con `conf RESPALDOS_PREFIJO '^[a-z0-9][a-z0-9-]{0,40}$'` (por omisión `restic`).
   Subcomandos (cualquier otra cosa → `uso`, sale 2):
   - `listar`: por cada archivo **regular, no enlace** de `$PURGAS` cuyo nombre calce `$REGEX_ID`, en orden, una línea
     `<id> <contenido de su primera línea>` (p. ej. `acme solicitada=2026-12-01T10:00:00-03:00`). Sin ninguna:
     `sin solicitudes`. Sale 0. Ojo: `acciones.sh` hace `set -f` (sin globs); recorre el directorio con
     `find "$PURGAS" -mindepth 1 -maxdepth 1 -printf '%f\n' | sort`, no con `"$PURGAS"/*`.
   - `aprobar <id> --confirmar-borrado=<id>`: exactamente 2 argumentos; `<id>` calza `$REGEX_ID`, no es `servidor` ni
     `nfc`, y el segundo es exactamente `--confirmar-borrado=<id>`; si no, `uso` (2). Si `$PURGAS/<id>` no existe o no es
     archivo regular (o es enlace) → `fallar sin_solicitud 2`. Luego, como hacía `backups-purge`: sin
     `backend-r2.env` → `respaldos_sin_backend`; `docker ps -q --filter label=cl.hefesto.client_id=<id>` falla →
     `docker_no_disponible`, devuelve ids → `tenant_en_ejecucion`; `"$PURGAR" "$id" "--confirmar-borrado=$id" < /dev/null
     > /dev/null 2>&1 || fallar purga_fallida` (la solicitud y las exportaciones quedan); borra `$EXPORTS/<id>` si es
     directorio y no enlace (contando antes `export-*.tar.zst.age`); borra la solicitud; imprime
     `{"ok":true,"purged":"<prefijo>/<id>/","exportaciones_borradas":N}`. La alerta `RESPALDO_PURGADO` la escribe
     `respaldo` (no la dupliques).
   - `rechazar <id>`: exactamente 1 argumento válido; sin solicitud regular → `fallar sin_solicitud 2`; si existe, la
     borra e imprime `{"ok":true,"rejected":"<id>"}`.
   Cabecera: qué hace, que **n8n no puede llamarlo** (no está en sudoers ni en `ops-dispatch`) y que se usa con
   `make purgas-pendientes` / `make purga-aprobar TENANT=<id> CONFIRMAR=<id>`.
2. `roles/tenants_host/tasks/main.yml`, después de «Instalar los scripts del host de tenants» y en el mismo bloque:

   ```yaml
       - name: Instalar hefesto-purga (solo root, fuera de sudoers y de ops-dispatch)
         ansible.builtin.copy:
           src: hefesto-purga
           dest: /usr/local/sbin/hefesto-purga
           owner: root
           group: root
           mode: "0700"

       - name: Directorio de solicitudes de purga
         ansible.builtin.file:
           path: /var/lib/hefesto/purgas
           state: directory
           owner: root
           group: root
           mode: "0700"
   ```

   (Ajusta la sangría a la del bloque.) No cambies `templates/sudoers.j2` ni `ops-dispatch`.
3. `Makefile`:
   - En `SCRIPTS_SH` agrega `roles/tenants_host/files/hefesto-purga` junto a `hefesto-trabajos-purgar` (`:79`).
   - En `.PHONY` agrega `purgas-pendientes purga-aprobar`.
   - Tras `tenants-host-quitar`:

     ```make
     # Purgas de respaldos que pidió n8n (backups-purge) y esperan a una persona. Solo lista.
     purgas-pendientes:
     	ansible $(SERVIDOR) -b -m ansible.builtin.command -a "/usr/local/sbin/hefesto-purga listar" $(ANSIBLE_EXTRA)$(SELECCION)

     # BORRA para siempre los respaldos restic y las exportaciones del tenant que n8n pidió purgar. CONFIRMAR repite el id.
     # Antes de sacarlo de respaldos_tenants (sin su configuración, la purga se niega).
     purga-aprobar:
     	$(validar_tenant)$(validar_confirmar)ansible $(SERVIDOR) -b -m ansible.builtin.command -a "/usr/local/sbin/hefesto-purga aprobar $(TENANT) --confirmar-borrado=$(CONFIRMAR)" $(ANSIBLE_EXTRA)$(SELECCION)
     ```

### Tests de aceptación: `tests/purga-humana.bats` (nuevo, completo)

```bash
#!/usr/bin/env bats
# IC-09: la purga real solo la hace una persona con hefesto-purga (root). n8n no puede llamarlo.
bats_require_minimum_version 1.5.0
load ayudante

H="$RAIZ/roles/tenants_host/files/hefesto-purga"
R="$RAIZ/roles/tenants_host"
T=roles/tenants_host/tasks/main.yml

setup() {
  unset SSH_CONNECTION SUDO_USER
  export ACCIONES_LIB="$RAIZ/roles/tenants_host/files/acciones.sh"
  export HEFESTO_CONF="$BATS_TEST_TMPDIR/conf" RESPALDOS_DIR="$BATS_TEST_TMPDIR/respaldos"
  export ACC_PURGAR="$BATS_TEST_TMPDIR/bin/respaldos-purgar" ACC_EXPORTS="$BATS_TEST_TMPDIR/exports"
  export ACC_PURGAS="$BATS_TEST_TMPDIR/purgas"
  export STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv"
  B="$BATS_TEST_TMPDIR/bin"
  mkdir -p "$HEFESTO_CONF" "$RESPALDOS_DIR/repos" "$B" "$ACC_EXPORTS" "$STUB_ARGV_DIR"
  mkdir -m 700 "$ACC_PURGAS"
  printf 'RESPALDOS_PREFIJO=restic\n' > "$HEFESTO_CONF/acciones.conf"
  printf 'AWS_ACCESS_KEY_ID=AKIDNODEBESALIR\n' > "$RESPALDOS_DIR/backend-r2.env"
  printf 'RESPALDOS_TIPO=tenant\nRESPALDOS_PLAN=basico\n' > "$RESPALDOS_DIR/repos/acme.conf"
  for n in respaldos-purgar docker; do
    cat > "$B/$n" <<'EOF'
#!/usr/bin/env bash
n=$(basename "$0")
i=$(find "$STUB_ARGV_DIR" -name "$n.*" | wc -l)
printf '%s\0' "$n" "$@" > "$STUB_ARGV_DIR/$n.$((i + 1))"
if [[ $n == docker ]]; then
  [[ ${STUB_DOCKER_RC:-0} == 0 ]] || exit "$STUB_DOCKER_RC"
  printf '%s\n' "${STUB_DOCKER_IDS:-}" | sed '/^$/d'
  exit 0
fi
echo "PURGADO repo=$1 backend=r2 snapshots=3"
exit "${STUB_PURGAR_RC:-0}"
EOF
  done
  chmod +x "$B"/*
  export PATH="$B:$PATH"
}

llamadas() { find "$STUB_ARGV_DIR" -name "$1.*" | wc -l; }
solicitar() { printf 'solicitada=2026-12-01T10:00:00-03:00\n' > "$ACC_PURGAS/$1"; chmod 600 "$ACC_PURGAS/$1"; }

@test "aprobar: con la solicitud de n8n y la confirmación exacta purga (argv exacto) y borra solo sus exportaciones" {
  solicitar acme
  mkdir -p "$ACC_EXPORTS/acme" "$ACC_EXPORTS/beta"
  touch "$ACC_EXPORTS/acme/export-20261001T000000Z.tar.zst.age" "$ACC_EXPORTS/acme/export-20261002T000000Z.tar.zst.age" \
    "$ACC_EXPORTS/beta/export-20261001T000000Z.tar.zst.age"
  run "$H" aprobar acme --confirmar-borrado=acme
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = '{"ok":true,"purged":"restic/acme/","exportaciones_borradas":2}' ]
  python3 -c '
import sys
a = open(sys.argv[1], "rb").read().split(b"\0")[:-1]
assert a == [b"respaldos-purgar", b"acme", b"--confirmar-borrado=acme"], a
' "$STUB_ARGV_DIR/respaldos-purgar.1"
  [ "$(llamadas respaldos-purgar)" -eq 1 ]
  [ ! -e "$ACC_EXPORTS/acme" ]
  [ -e "$ACC_EXPORTS/beta/export-20261001T000000Z.tar.zst.age" ]
  [ ! -e "$ACC_PURGAS/acme" ]
}

@test "aprobar: sin solicitud de n8n (o con una que es enlace) no purga nada" {
  run "$H" aprobar acme --confirmar-borrado=acme
  [ "$status" -eq 2 ]
  [ "$output" = '{"ok":false,"error":"sin_solicitud"}' ]
  printf 'x\n' > "$BATS_TEST_TMPDIR/otra"
  ln -s "$BATS_TEST_TMPDIR/otra" "$ACC_PURGAS/acme"
  run "$H" aprobar acme --confirmar-borrado=acme
  [ "$status" -eq 2 ]
  [ "$(llamadas respaldos-purgar)" -eq 0 ]
}

@test "aprobar: sin confirmación exacta, con id inválido, servidor o nfc → 2 sin tocar nada" {
  solicitar acme
  for args in 'aprobar acme' 'aprobar acme --confirmar-borrado=beta' 'aprobar acme --confirmar-borrado=' \
    'aprobar acme --si' 'aprobar Acme --confirmar-borrado=Acme' 'aprobar servidor --confirmar-borrado=servidor' \
    'aprobar nfc --confirmar-borrado=nfc' 'aprobar acme --confirmar-borrado=acme extra' 'borrar acme' ''; do
    # shellcheck disable=SC2086
    run "$H" $args
    [ "$status" -eq 2 ] || { echo "aceptó: [$args]"; return 1; }
  done
  [ "$(llamadas respaldos-purgar)" -eq 0 ]
  [ -f "$ACC_PURGAS/acme" ]
}

@test "aprobar: con el tenant corriendo, docker caído o la purga fallida, la solicitud y las exportaciones quedan" {
  solicitar acme
  mkdir -p "$ACC_EXPORTS/acme"
  touch "$ACC_EXPORTS/acme/export-20261001T000000Z.tar.zst.age"
  STUB_DOCKER_IDS=c0ffee000001 run "$H" aprobar acme --confirmar-borrado=acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"tenant_en_ejecucion"}' ]
  STUB_DOCKER_RC=1 run "$H" aprobar acme --confirmar-borrado=acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"docker_no_disponible"}' ]
  [ "$(llamadas respaldos-purgar)" -eq 0 ]
  STUB_PURGAR_RC=1 run "$H" aprobar acme --confirmar-borrado=acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"purga_fallida"}' ]
  [ -f "$ACC_PURGAS/acme" ]
  [ -e "$ACC_EXPORTS/acme/export-20261001T000000Z.tar.zst.age" ]
  rm "$RESPALDOS_DIR/backend-r2.env"
  run "$H" aprobar acme --confirmar-borrado=acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"respaldos_sin_backend"}' ]
}

@test "listar y rechazar: lista solo solicitudes regulares con id válido; rechazar borra sin purgar" {
  run "$H" listar
  [ "$status" -eq 0 ]
  [ "$output" = "sin solicitudes" ]
  solicitar acme
  solicitar beta
  printf 'x\n' > "$BATS_TEST_TMPDIR/otra"
  ln -s "$BATS_TEST_TMPDIR/otra" "$ACC_PURGAS/gamma"
  printf 'x\n' > "$ACC_PURGAS/Mal.nombre"
  run "$H" listar
  [ "$status" -eq 0 ]
  [ "${lines[0]}" = "acme solicitada=2026-12-01T10:00:00-03:00" ]
  [ "${lines[1]}" = "beta solicitada=2026-12-01T10:00:00-03:00" ]
  [ "${#lines[@]}" -eq 2 ]
  run "$H" rechazar beta
  [ "$status" -eq 0 ]
  [ "$output" = '{"ok":true,"rejected":"beta"}' ]
  [ ! -e "$ACC_PURGAS/beta" ]
  run "$H" rechazar beta
  [ "$status" -eq 2 ]
  [ "$output" = '{"ok":false,"error":"sin_solicitud"}' ]
  [ "$(llamadas respaldos-purgar)" -eq 0 ]
}

@test "rol: hefesto-purga se instala solo para root (0700) y el directorio de solicitudes es 0700" {
  run tarea "$T" "Instalar hefesto-purga (solo root, fuera de sudoers y de ops-dispatch)"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *'"dest": "/usr/local/sbin/hefesto-purga"'* && "$output" == *'"mode": "0700"'* ]]
  [[ "$output" == *'"owner": "root"'* && "$output" == *'"src": "hefesto-purga"'* ]]
  run tarea "$T" "Directorio de solicitudes de purga"
  [ "$status" -eq 0 ]
  [[ "$output" == *'"path": "/var/lib/hefesto/purgas"'* && "$output" == *'"mode": "0700"'* ]]
  [[ "$output" == *'"state": "directory"'* ]]
}

@test "n8n no alcanza la purga: ni sudoers (aun con backups-purge activa) ni ops-dispatch nombran hefesto-purga o respaldos-purgar" {
  renderizar "$R/templates/sudoers.j2" "$BATS_TEST_TMPDIR/sudoers" -e "@$R/defaults/main.yml" \
    -e '{"tenants_host_acciones_externas": ["backups-purge", "coolify"]}'
  grep -qF '/usr/local/lib/hefesto-ops/acciones/backups-purge' "$BATS_TEST_TMPDIR/sudoers"
  run ! grep -qE 'hefesto-purga|respaldos-purgar|/respaldo( |$)' "$BATS_TEST_TMPDIR/sudoers"
  run ! grep -q 'hefesto-purga' "$RAIZ/roles/tenants_host/files/ops-dispatch"
  run ! grep -qE 'respaldos-purgar|hefesto-purga' "$RAIZ/roles/tenants_host/files/acciones/backups-purge"
}

@test "Makefile: purgas-pendientes y purga-aprobar (con TENANT y CONFIRMAR), y shellcheck incluye hefesto-purga" {
  grep -qx 'purgas-pendientes:' Makefile
  grep -qx 'purga-aprobar:' Makefile
  grep -qF '$(validar_tenant)$(validar_confirmar)ansible $(SERVIDOR) -b -m ansible.builtin.command -a "/usr/local/sbin/hefesto-purga aprobar $(TENANT) --confirmar-borrado=$(CONFIRMAR)"' Makefile
  grep -qF '/usr/local/sbin/hefesto-purga listar' Makefile
  run make -n purga-aprobar TENANT=acme CONFIRMAR=beta
  [ "$status" -ne 0 ]
  run make -n purga-aprobar TENANT=acme CONFIRMAR=acme
  [ "$status" -eq 0 ]
  [[ "$output" == *'hefesto-purga aprobar acme --confirmar-borrado=acme'* ]]
  run make -s -n shellcheck
  [[ "$output" == *roles/tenants_host/files/hefesto-purga* ]]
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 3 --rojo '~/bin/carga-segura ic09-n8n-purga-humana-t3 -- env PATH=/usr/bin:$PATH bats tests/purga-humana.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 3 '~/bin/carga-segura ic09-n8n-purga-humana-t3 -- env PATH=/usr/bin:$PATH bats tests/purga-humana.bats && ~/bin/carga-segura ic09-n8n-purga-humana-t3b -- env PATH=/usr/bin:$PATH bats --filter "tareas:|acciones:" tests/tenants-host.bats'
```

Commit: `git commit --only -- roles/tenants_host/files/hefesto-purga roles/tenants_host/tasks/main.yml Makefile tests/purga-humana.bats`.

El test `sudoers: solo los scripts fijos…` de `tests/tenants-host.bats` ya falla en la base por el entorno (el `visudo`
del Xeon rechaza `log_input`): no está en el filtro y no se toca.

## Tarea 4: runbook (contrato con n8n, baja de un tenant, modelo de amenazas)

Archivos: `README.md` (solo las secciones que se nombran), `tests/purga-humana.bats` (un test más, al final).

### Implementación

En `README.md`:

- Tabla de acciones (`:1051`, fila `backups-purge <id>`): qué hace ahora (deja `/var/lib/hefesto/purgas/<id>` y la alerta
  `RESPALDO_PURGA_SOLICITADA`, **no borra**), respuesta `{"ok":true,"pending_approval":true,"id","requested_at"}` y errores
  `respaldos_sin_backend`, `repo_sin_conf`, `no_es_tenant`, `tenant_en_ejecucion`, `docker_no_disponible`,
  `solicitud_invalida`.
- `### Baja de un tenant` (`:895-909`): el paso pasa a ser `make purgas-pendientes VIA=vpn` y
  `make purga-aprobar TENANT=<id> CONFIRMAR=<id> VIA=vpn` (o en el servidor `sudo hefesto-purga aprobar <id>
  --confirmar-borrado=<id>`; `sudo hefesto-purga rechazar <id>` si la solicitud no corresponde). Agrega la frase literal:
  `Aprobar la purga antes de sacar el tenant de respaldos_tenants: sin su configuración, respaldos-purgar se niega (un id
  desconocido nunca se purga).` `sudo respaldos-purgar <id> --confirmar-borrado=<id>` queda como la vía manual de root.
- `### Modelo de amenazas` (`:1399-1408`): con `backups-purge` activa, un n8n comprometido solo puede **pedir** la purga
  (llega un correo al momento con IC-08); borrar exige a una persona con root. Agrega la frase literal:
  `hefesto-purga no está en sudoers de hefesto-ops ni en ops-dispatch: n8n no puede aprobar una purga.`
- `### Qué tiene que cambiar n8n` (`:1447`): el paso `backups.purge` del día 31 recibe `pending_approval: true`; no debe
  tratarlo como purgado ni reintentar en bucle (repetir es idempotente).
- Tabla de alertas de respaldos (`:705`): fila `RESPALDO_PURGA_SOLICITADA` (`id= origen=n8n`: n8n pidió purgar; una
  persona aprueba con `make purga-aprobar`) y la fila `RESPALDO_PURGADO` dice que llega tras `hefesto-purga aprobar`.

Test que se agrega al final de `tests/purga-humana.bats`:

```bash
@test "README: purga en dos pasos (n8n pide, una persona aprueba) y falla cerrada documentadas" {
  for s in 'pending_approval' 'RESPALDO_PURGA_SOLICITADA' 'make purgas-pendientes' \
    'make purga-aprobar TENANT=<id> CONFIRMAR=<id>' 'hefesto-purga rechazar' 'repo_sin_conf' 'solicitud_invalida' \
    'Aprobar la purga antes de sacar el tenant de respaldos_tenants' \
    'hefesto-purga no está en sudoers de hefesto-ops ni en ops-dispatch: n8n no puede aprobar una purga.'; do
    grep -qF -- "$s" README.md || { echo "falta en README: $s"; return 1; }
  done
  run ! grep -qF '"purged":"restic/<id>/","exportaciones_borradas":N}`; `tenant_en_ejecucion`' README.md
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 4 --rojo '~/bin/carga-segura ic09-n8n-purga-humana-t4 -- env PATH=/usr/bin:$PATH bats --filter "README: purga en dos pasos" tests/purga-humana.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 4 '~/bin/carga-segura ic09-n8n-purga-humana-t4 -- env PATH=/usr/bin:$PATH bats tests/purga-humana.bats && ~/bin/carga-segura ic09-n8n-purga-humana-t4b -- env PATH=/usr/bin:$PATH bats --filter "README" tests/tenants-host.bats'
```

Commit: `git commit --only -- README.md tests/purga-humana.bats`.

## Tarea 5: lint y suite del carril

Sin código nuevo: corrige lo que salga **dentro de los archivos de este plan**. Lo que falle fuera de ellos (p. ej.
tests del carril `respaldos-encender` todavía en construcción) no se arregla aquí: anótalo en el commit.

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana 5 '~/bin/carga-segura ic09-n8n-purga-humana-t5 -- shellcheck roles/respaldos/files/respaldo roles/tenants_host/files/hefesto-purga roles/tenants_host/files/acciones/backups-purge && ~/bin/carga-segura ic09-n8n-purga-humana-t5b -- yamllint -s roles/tenants_host/tasks/main.yml && ~/bin/carga-segura ic09-n8n-purga-humana-t5c -- env PATH=/usr/bin:$PATH bats tests/respaldos-purgar-cerrado.bats tests/purga-solicitud.bats tests/purga-humana.bats tests/acciones-respaldos.bats tests/ops-dispatch.bats && ~/bin/carga-segura ic09-n8n-purga-humana-t5d -- env PATH=/usr/bin:$PATH bats --filter "^purgar:" tests/respaldos.bats'
```

`make -s shellcheck` y `yamllint -s` del repo entero, y la suite completa, los comprueba el CI del PR (job Tests); en local solo los archivos de este plan.

### Verificación final

Comprobación liviana del alcance del diff (se conserva):

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana final 'git diff --stat 3287e19..HEAD -- . ":!.superpowers" && ! git diff --name-only 3287e19..HEAD | grep -vE "^(roles/respaldos/files/respaldo|roles/tenants_host/files/(hefesto-purga|acciones/backups-purge)|roles/tenants_host/tasks/main.yml|Makefile|README.md|tests/(respaldos-purgar-cerrado|purga-solicitud|purga-humana|acciones-respaldos)\.bats|\.superpowers/.*)$"'
```

Después, exactamente estos tres:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic09-n8n-purga-humana final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.

Commit (solo si hubo correcciones): `git commit --only -- <rutas corregidas>`.

## Fuera de alcance

- Agregar `backups-purge` a `tenants_host_acciones_externas` (por omisión o en algún servidor): decisión de César; tras
  este plan solo deja pedir.
- Cambiar el workflow de n8n (otro repo) para que entienda `pending_approval`.
- IC-05 (Bucket Lock, prune) e IC-01 (encender respaldos): carril `respaldos-encender`. Todo lo de ese carril salvo
  `cmd_purgar`.
- Clasificar `RESPALDO_PURGA_SOLICITADA` en `roles/alertas_envio`: lo hace IC-08 (`ic08-alertas-salen`). Sin IC-08, la
  alerta llega con el resumen diario (si el envío está encendido).
- Caducidad automática de solicitudes viejas, token de un solo uso, aprobación por chat (Hermes/Telegram).
- `coolify borrar-servicio`/`borrar-proyecto` y `tenant-host-remove` (borran datos vivos, no respaldos): siguen como
  están; el Modelo de amenazas ya lo documenta.
- Push, PR, rebase sobre la punta final de `feature/respaldos-encender`, `make apply`, `make check`, sops, `.env`,
  conexión a Contabo.

PLAN_LISTO
