# Plan: prueba semanal de restauración por isla (`desplegar-restauracion`, spec desplegar §4.9)

Repo `infra-contabo`, worktree `/home/cesar/ai-worktrees/infra-contabo-desplegar-restauracion`, rama
`feature/desplegar-restauracion`. Solo Hefesto. Solo commits locales (`git commit --only -- <rutas>`): nada de push,
PR, CI, `make apply` ni `make check`. Ningún test toca restic, Docker, R2 ni el servidor reales.

Objetivo: un timer semanal por cada isla con `respaldo` declarado que restaura su último snapshot reutilizando
`respaldo restaurar-prueba` (sin reescribirlo), carga cada dump en un contenedor desechable con nombre propio que se
borra siempre, corre los conteos de `respaldo.conteos`, deja `RESTAURACION_OK` o el fallo en
`/var/lib/hefesto-estado/<slug>/restauracion.json` y alerta si falla. Respeta `respaldos_activo: false`: no hace nada y
lo registra. **No enciende `respaldos_activo`** (sigue en `false` en `roles/respaldos/defaults/main.yml:4`).

## Diagnóstico

Verificado en el worktree:

- `roles/respaldos/files/respaldo:426-470` (`cmd_restaurar_prueba`): restaura el último snapshot de cada grupo con
  `restic restore <id> --target "$RESTAURADO/$id" --verify` (`:447`), compara archivos y tamaños contra `restic ls`
  (`:450-458`), deja manifiesto sha256 (`:463-464`) e imprime `RESTAURACION_OK repo=… snapshots=N archivos=… bytes=…
  duracion_s=… manifiesto=…` (`:469`). Con `--conservar` no instala el `trap` de borrado (`:444`) e imprime
  `conservado en <dir>` (`:468`). El directorio sale de `RESPALDOS_SCRATCH` (`:26`), sobreescribible por entorno: el
  wrapper le da uno propio y lo borra siempre. Un fallo imprime `RESTAURACION_FALLO repo=… motivo=<m>[ rc=<n>]`
  (`:414`) y ya alerta `RESPALDO_FALLO … operacion=restaurar` (`:418`): el wrapper no repite esa alerta.
- **No restaura los dumps en un motor ni cuenta filas**: solo verifica bytes. Los dumps viajan como un archivo en la
  raíz del snapshot (`--stdin-filename "$nombre.$DUMP_EXT"`, `:217`; `DUMP_EXT=dump` para Postgres `:172`, `sql` para
  MariaDB/MySQL `:156`), así que tras `--conservar` quedan en `<dir>/<id>/<nombre>.<ext>`. Eso es lo que agrega este
  carril.
- `Makefile:183-184` (`respaldo-restaurar-prueba`) corre el mismo comando en el servidor: se mantiene igual.
- `roles/respaldos/tasks/main.yml:1-351`: todo lo que instala está bajo `when: respaldos_activo | bool` (`:5-7`) y con
  `respaldos_activo: false` borra `/etc/respaldos` (`:348-351`) y apaga los timers `respaldo@*`, `respaldo-forget@*`,
  `respaldo-check@*`, `respaldo-restaurar@*`, `respaldo-hetzner@*` (`:336-346`). Por eso la configuración nueva va en
  `/etc/hefesto-restauracion/` (no en `/etc/respaldos`) y las tareas nuevas se incluyen **fuera** de ese bloque: así el
  timer existe con los respaldos apagados y registra que se omitió. La unidad se llama `hefesto-restauracion@.timer`,
  fuera de esos comodines.
- `roles/respaldos/vars/main.yml:19-31` (`respaldos_repos_islas`): repo `isla-<slug>` por cada isla de `islas_lista`
  con `respaldo` definido, solo con `islas_activo`. El carril usa exactamente ese criterio para «isla con respaldo
  activo», y lee `islas_lista` tal como existe hoy (contrato del brief: funciona antes y después de `islas/*.yml`).
- `roles/respaldos/vars/main.yml:56-62`: ya existe `respaldo-restaurar@<repo>.timer` mensual detrás de
  `respaldos_restaurar_activo: false` (`defaults/main.yml:94`). No se toca: el semanal nuevo es por isla, agrega la
  carga en motor y los conteos, y escribe el estado del tablero. Si los dos coinciden, `--retry-lock` de restic los
  ordena (`respaldo:29`).
- `roles/respaldos/templates/respaldo.service.j2`: endurecimiento de referencia (`ProtectSystem=strict`,
  `PrivateTmp=yes`, `CapabilityBoundingSet=CAP_DAC_READ_SEARCH CAP_DAC_OVERRIDE`). La unidad nueva lo copia y agrega
  `StateDirectory=hefesto-estado` y `ExecStopPost` para la limpieza.
- `roles/alertas/files/alertas.sh:10-23`: `alerta TIPO campos…` y `valor`. `RESPALDO_FALLO` ya es inmediata
  (`roles/alertas_envio/defaults/main.yml:25`): se reutiliza con `operacion=restauracion_isla`, sin tocar
  `alertas_envio`.
- `roles/hefesto-portal/tasks/restaurar-drill.yml:59-123` hace a mano algo parecido para el portal (MariaDB efímera,
  `docker rm -f` al final, sin `always`). No se toca (fuera de alcance); el carril generaliza el patrón con limpieza
  garantizada.
- Calify (`group_vars/contabo/vars.yml:213-221`) usa Postgres con RLS y el rol `calify_admin`; si las políticas del dump
  nombran roles que no existen en un Postgres vacío, `pg_restore` falla. Por eso el contrato permite
  `roles_restauracion` por dump (se crean `NOLOGIN` antes de cargar). Qué roles y qué conteos declarar lo decide el
  dueño: este carril **no** declara conteos en `group_vars` ni en `docs/islas-calify-ejemplo.yml`
  (`tests/isla-calify.bats` sigue igual).
- Tests: patrón de `tests/respaldos.bats:1-65` (stubs por variable `*_BIN`, `STUB_LOG`, `lineas`, `sin_secretos`) y de
  `tests/respaldos-rol.bats:1-31,106-121,337-360` (`renderizar`, `tarea`, `validar` con `tests/render/tareas.yml`). El
  wrapper se prueba con el `respaldo` **real** + `tests/stubs/respaldos-restic` (restic simulado, ya existe) + un stub
  nuevo `tests/stubs/restauracion-docker` que simula docker y, por `docker exec`, a `psql`, `pg_restore`, `mariadb`,
  `mysql` y las esperas de arranque.
- **Entorno del Xeon (verificado hoy):** los venvs pipx de `ansible`, `ansible-lint` y `yamllint`
  (`~/.local/share/pipx/venvs/*`) apuntan a python3.12 y el sistema tiene 3.14: `~/.local/bin/ansible-playbook` falla
  con `ModuleNotFoundError: No module named 'ansible'`. Con eso `tests/respaldos-rol.bats` da 22 rojos **antes de
  cualquier cambio**; con `PATH=/usr/bin:$PATH` (ansible-core 2.20.1 del sistema) da 45/45 verdes. Por eso todo bats
  que renderiza va con `PATH=/usr/bin:$PATH`, y `yamllint`/`ansible-lint` van por `uvx --from yamllint yamllint` y
  `uvx --from ansible-lint ansible-lint` (probados: 1.38.0 y 26.11.1). No reparar los venvs de pipx: son estado
  global compartido con otras sesiones.

### Contrato `respaldo.conteos` (fijado; lo consumen `desplegar-comando` y el tablero)

En la entrada de la isla (hoy `islas_lista[]`, mañana `islas/<slug>.yml`), todo opcional:

```yaml
respaldo:
  dumps:
    - {nombre: calify, contenedor: calify-db, motor: postgres, base: sistema, usuario: calify_admin,
       variable_clave: POSTGRES_PASSWORD_FILE,
       imagen_restauracion: "postgres:17-alpine",   # opcional; por omisión respaldos_restauracion_imagenes[motor]
       roles_restauracion: [calify_app]}           # opcional; solo Postgres; roles NOLOGIN creados antes de cargar
  conteos:                                         # opcional; [] = igual se carga cada dump
    - {dump: calify, tabla: public.usuarios, minimo: 1}
    - {dump: calify, consulta: "SELECT count(*) FROM evaluaciones WHERE cerrada", minimo: 0}
```

- `dump`: obligatorio, nombre de un dump de esa isla.
- Exactamente uno de `tabla` (`^[A-Za-z_][A-Za-z0-9_]{0,62}(\.[A-Za-z_][A-Za-z0-9_]{0,62})?$`, se consulta
  `SELECT count(*) FROM <tabla>`) o `consulta` (`^[Ss][Ee][Ll][Ee][Cc][Tt]\s[^;]{1,1000}$`: una sola sentencia
  SELECT; debe imprimir un único entero).
- `minimo`: entero ≥ 0 (no string, no decimal). Falla si el conteo es menor.
- `imagen_restauracion`: `^[a-z0-9][a-z0-9._/-]{0,127}(:[A-Za-z0-9._-]{1,128})?(@sha256:[0-9a-f]{64})?$`.
- `roles_restauracion`: lista de `^[a-z_][a-z0-9_]{0,62}$`.
- `schemas/isla-v1.schema.json` (carril `desplegar-comando`) debe aceptar estos tres campos con esas mismas regex.

### Contrato `/etc/hefesto-restauracion/<slug>.json` (Ansible → `hefesto-restauracion`, root 0600)

```json
{"version": 1, "slug": "calify", "repo": "isla-calify", "respaldos_activo": false, "memoria": "2g", "espera_s": 180,
 "dumps": [{"nombre": "calify", "motor": "postgres", "imagen": "postgres:17-alpine", "roles": ["calify_app"]}],
 "conteos": [{"dump": "calify", "tabla": "public.usuarios", "minimo": 1}]}
```

Nunca lleva contenedor, usuario, base ni variable de clave de producción.

### Contrato de salida (para el tablero, `desplegar-tablero-costo`)

- CLI: `hefesto-restauracion probar <slug>` y `hefesto-restauracion limpiar <slug>` (slug `^[a-z][a-z0-9]{2,19}$`,
  el de `roles/islas/tasks/validar.yml:11`).
- Códigos de `probar`: `0` = `RESTAURACION_OK` u omitida; `1` = `RESTAURACION_FALLO`; `2` = uso o configuración
  inválida (con slug válido también escribe el estado). `limpiar` sale siempre `0`.
- Archivo `/var/lib/hefesto-estado/<slug>/restauracion.json` (dir 0755, archivo 0644, escritura atómica), claves en
  este orden: `{"fuente":"restauracion","slug":"<slug>","ok":<bool>,"detalle":"<texto>","medido_el":"<date -Is>"}`.
  `detalle` es exactamente una de:
  - `RESTAURACION_OK snapshots=<n> dumps=<n> conteos=<n> duracion_s=<n>` (`ok: true`)
  - `RESTAURACION_OMITIDA motivo=respaldos_inactivos` (`ok: false`, sin alerta)
  - `RESTAURACION_FALLO etapa=<config|restaurar|dump|contenedor|arranque|roles|carga|conteo> [dump=<n>] [conteo=<i>]
    [motivo=<m>] [rc=<n>]` (`ok: false`)
  Nunca conteos, consultas, nombres de tabla ni secretos.
- Alerta de fallo: `RESPALDO_FALLO repo=isla-<slug> backend=r2 operacion=restauracion_isla etapa=<e> …` (inmediata),
  salvo `etapa=restaurar`, cuya alerta ya la dio `respaldo` (`operacion=restaurar`).
- Contenedor: `hefesto-restauracion-<slug>-<dump>`, etiqueta `hefesto.restauracion=<slug>`, Docker de root,
  `--network none --memory <memoria> --cpus 1 --pids-limit 512 --security-opt no-new-privileges`, sin clave (`trust` /
  root sin clave: no hay red y se borra). Se borra al terminar cada dump, en el `trap` EXIT (también con `TERM`/`INT`)
  y en `ExecStopPost=… limpiar %i`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No.** Hay tres motores (postgres, mariadb, mysql) con cuatro operaciones cada uno
(entorno, espera, carga, consulta), pero en bash el equivalente idiomático de una Strategy es un `case` por operación,
que es exactamente lo que ya hace `respaldo` en `comando_dump` (`roles/respaldos/files/respaldo:150-193`). Introducir
una estructura de despacho propia agregaría indirección sin beneficio: los motores no se agregan en tiempo de
ejecución y cada `case` cabe en cuatro líneas. Se sigue el patrón del repo.

## Tarea 1: `hefesto-restauracion` y su stub de docker

Archivos (nuevos):
- `roles/respaldos/files/hefesto-restauracion` (0755)
- `tests/stubs/restauracion-docker` (0755)
- `tests/restauracion-isla.bats`

Contrato: el de «Contrato de salida» arriba. Variables de entorno (para los tests; en producción, los valores por
omisión): `ALERTAS_LIB` (`/usr/local/lib/alertas.sh`), `DOCKER_BIN` (`docker`), `RESPALDO_BIN`
(`/usr/local/sbin/respaldo`), `RESTAURACION_DIR` (`/etc/hefesto-restauracion`), `HEFESTO_ESTADO_DIR`
(`/var/lib/hefesto-estado`), `RESTAURACION_SCRATCH` (`/var/tmp/respaldos-prueba`), `RESTAURACION_PAUSA` (`2`
segundos entre intentos de arranque, `^[0-9]{1,3}$`).

Reglas de implementación (el código de abajo ya las cumple; si lo cambias, no rompas ninguna):
- Lee la configuración solo con `jq` y valida cada texto con regex ancladas de bash antes de usarlo.
- El SQL va como **un** argumento de `docker exec … -c|-e`, nunca por un shell; el dump entra por stdin
  (`docker exec -i … < archivo`), nunca por un montaje.
- Los bucles que llaman a docker leen de los descriptores 3 y 4 (`read -u 3`, `done 3< <(…)`): docker nunca hereda
  el stdin del bucle.
- `trap limpiar_todo EXIT` + `trap 'exit 143' TERM` + `trap 'exit 130' INT`: borra los contenedores creados y el
  directorio de trabajo pase lo que pase.
- La espera de arranque tiene tope: `espera_s / PAUSA` intentos (mínimo 1).
- Comparaciones numéricas en base 10 (`10#$n`) y con tope de 18 dígitos.

`tests/stubs/restauracion-docker`:

```bash
#!/usr/bin/env bash
# Stub de docker para tests/restauracion-isla.bats. Registra cada llamada en STUB_LOG como
#   docker <argumentos>
# y simula lo justo de la prueba de restauración (los motores psql, pg_restore, mariadb y mysql corren
# "dentro" del contenedor, así que también los simula este stub). Estado en STUB_DOCKER_DIR:
#   vivos/<nombre>       existe = contenedor creado y no borrado (lo crea run, lo borra rm -f)
#   carga.<nombre>       lo que recibió por stdin la carga del dump (exec -i)
# Respuestas configurables:
#   STUB_DOCKER_RC_RUN       código de `docker run` (0)
#   STUB_DOCKER_RC_LISTO     código de pg_isready / healthcheck.sh / mysqladmin ping (0)
#   STUB_DOCKER_RC_CARGA     código de la carga (pg_restore / mariadb / mysql con -i) (0)
#   STUB_DOCKER_RC_CONTEO    código de la consulta de conteo (0)
#   STUB_DOCKER_CONTEO       lo que imprime una consulta de conteo ("5")
#   STUB_DOCKER_PS           archivo con los ids que imprime `docker ps -aq` (vacío)
#   STUB_DOCKER_DORMIR_LISTO segundos que tarda la espera de arranque (simula un motor lento)
dir=${STUB_DOCKER_DIR:?}
mkdir -p "$dir/vivos"
echo "docker $*" >> "${STUB_LOG:?}"

case ${1:-} in
  run)
    rc=${STUB_DOCKER_RC_RUN:-0}
    ((rc != 0)) && exit "$rc"
    nombre=""
    args=("$@")
    for ((i = 0; i < ${#args[@]}; i++)); do
      [[ ${args[i]} == --name ]] && nombre=${args[i + 1]}
    done
    touch "$dir/vivos/${nombre:?}"
    echo "0123456789ab"
    ;;
  rm)
    for a in "$@"; do
      [[ $a == rm || $a == -* ]] && continue
      rm -f "$dir/vivos/$a"
    done
    ;;
  ps)
    [[ -n ${STUB_DOCKER_PS:-} ]] && cat "$STUB_DOCKER_PS"
    ;;
  exec)
    shift
    entrada=0
    [[ ${1:-} == -i ]] && { entrada=1; shift; }
    nombre=$1
    shift
    if ((entrada)); then
      cat > "$dir/carga.$nombre"
      exit "${STUB_DOCKER_RC_CARGA:-0}"
    fi
    case $1 in
      pg_isready | healthcheck.sh | mysqladmin)
        [[ -n ${STUB_DOCKER_DORMIR_LISTO:-} ]] && sleep "$STUB_DOCKER_DORMIR_LISTO"
        exit "${STUB_DOCKER_RC_LISTO:-0}"
        ;;
      psql | mariadb | mysql)
        # CREATE ROLE no imprime nada; el resto son conteos.
        if [[ " $* " == *" CREATE ROLE "* ]]; then exit 0; fi
        rc=${STUB_DOCKER_RC_CONTEO:-0}
        ((rc != 0)) && exit "$rc"
        printf '%s\n' "${STUB_DOCKER_CONTEO:-5}"
        ;;
    esac
    ;;
esac
exit 0
```

`roles/respaldos/files/hefesto-restauracion`:

```bash
#!/usr/bin/env bash
# hefesto-restauracion: prueba semanal de restauración de una isla (spec desplegar §4.9).
#
#   hefesto-restauracion probar <slug>    restaura el último snapshot de isla-<slug> con
#                                         `respaldo restaurar-prueba … --conservar`, carga cada dump en un
#                                         contenedor desechable sin red, corre los conteos declarados y deja
#                                         el resultado en /var/lib/hefesto-estado/<slug>/restauracion.json
#   hefesto-restauracion limpiar <slug>   borra los contenedores de prueba de esa isla que hayan quedado
#                                         (ExecStopPost de la unidad: corre aunque la prueba muera)
#
# Salidas de probar: 0 RESTAURACION_OK u omitida (respaldos_activo: false); 1 RESTAURACION_FALLO;
# 2 uso o configuración inválida. La configuración la escribe Ansible (rol respaldos) en
# /etc/hefesto-restauracion/<slug>.json. El estado y las alertas nunca llevan secretos, conteos ni consultas.
set -euo pipefail
export LC_ALL=C
# shellcheck source=roles/alertas/files/alertas.sh
source "${ALERTAS_LIB:-/usr/local/lib/alertas.sh}"
DOCKER="${DOCKER_BIN:-docker}"
RESPALDO="${RESPALDO_BIN:-/usr/local/sbin/respaldo}"
CONF_DIR="${RESTAURACION_DIR:-/etc/hefesto-restauracion}"
ESTADO_DIR="${HEFESTO_ESTADO_DIR:-/var/lib/hefesto-estado}"
SCRATCH_BASE="${RESTAURACION_SCRATCH:-/var/tmp/respaldos-prueba}"
PAUSA="${RESTAURACION_PAUSA:-2}"
[[ $PAUSA =~ ^[0-9]{1,3}$ ]] || PAUSA=2
REGEX_SLUG='^[a-z][a-z0-9]{2,19}$'
REGEX_DUMP='^[a-z0-9][a-z0-9_-]{0,40}$'
REGEX_IMAGEN='^[a-z0-9][a-z0-9._/-]{0,127}(:[A-Za-z0-9._-]{1,128})?(@sha256:[0-9a-f]{64})?$'
REGEX_ROL='^[a-z_][a-z0-9_]{0,62}$'
REGEX_TABLA='^[A-Za-z_][A-Za-z0-9_]{0,62}(\.[A-Za-z_][A-Za-z0-9_]{0,62})?$'
REGEX_CONSULTA='^[Ss][Ee][Ll][Ee][Cc][Tt][[:space:]][^;]{1,1000}$'
REGEX_MEMORIA='^[1-9][0-9]{0,4}[mg]$'
CONTENEDORES=()
TRABAJO=""

uso() {
  echo "uso: hefesto-restauracion probar|limpiar <slug>" >&2
  exit 2
}

# escribir_estado <ok: true|false> <detalle>: /var/lib/hefesto-estado/<slug>/restauracion.json, atómico, 0644.
escribir_estado() {
  local d="$ESTADO_DIR/$SLUG" tmp
  install -d -m 0755 "$ESTADO_DIR" "$d"
  tmp=$(mktemp "$d/.restauracion.json.XXXXXX")
  jq -n --arg slug "$SLUG" --argjson ok "$1" --arg detalle "$2" --arg medido "$(date -Is)" \
    '{fuente: "restauracion", slug: $slug, ok: $ok, detalle: $detalle, medido_el: $medido}' > "$tmp"
  chmod 0644 "$tmp"
  mv -f "$tmp" "$d/restauracion.json"
}

# fallar <código de salida> <alertar: si|no> <etapa> [campos clave=valor…]: estado, línea en stdout, alerta.
fallar() {
  local rc=$1 alertar=$2 etapa=$3 detalle
  shift 3
  detalle="RESTAURACION_FALLO etapa=$etapa${*:+ $*}"
  escribir_estado false "$detalle"
  echo "$detalle"
  # RESPALDO_FALLO está en alertas_envio_inmediatas: sale al momento por correo.
  [[ $alertar == si ]] &&
    alerta RESPALDO_FALLO "repo=isla-$SLUG backend=r2 operacion=restauracion_isla etapa=$(valor "$etapa")${*:+ $*}"
  exit "$rc"
}

borrar_contenedor() { "$DOCKER" rm -f -v "$1" > /dev/null 2>&1 || true; }

# Siempre, también si set -e corta o llega una señal: ningún contenedor ni archivo restaurado queda vivo.
limpiar_todo() {
  local c
  for c in "${CONTENEDORES[@]}"; do borrar_contenedor "$c"; done
  [[ -n $TRABAJO && -d $TRABAJO ]] && rm -rf -- "$TRABAJO"
  return 0
}

# --- configuración ---------------------------------------------------------------------------

# validar_config <archivo>: 0 si el JSON cumple el contrato (versión 1, slug y repo de esta isla, dumps y conteos
# con forma segura). Los textos se comprueban acá con regex ancladas; jq solo extrae.
validar_config() {
  local f=$1 n motor imagen rol dump tabla consulta minimo nombres
  jq -e --arg s "$SLUG" '.version == 1 and .slug == $s and .repo == ("isla-" + $s)
    and (.respaldos_activo | type) == "boolean" and (.dumps | type) == "array" and (.conteos | type) == "array"
    and (.espera_s | type) == "number" and .espera_s >= 1 and .espera_s <= 3600 and (.memoria | type) == "string"' \
    "$f" > /dev/null 2>&1 || return 1
  [[ $(jq -r .memoria "$f") =~ $REGEX_MEMORIA ]] || return 1
  nombres=" "
  while IFS=$'\t' read -r n motor imagen; do
    [[ $n =~ $REGEX_DUMP && $motor =~ ^(postgres|mariadb|mysql)$ && $imagen =~ $REGEX_IMAGEN ]] || return 1
    [[ $nombres != *" $n "* ]] || return 1
    nombres+="$n "
  done < <(jq -r '.dumps[] | [.nombre, .motor, .imagen] | map(tostring) | @tsv' "$f")
  while IFS= read -r rol; do
    [[ $rol =~ $REGEX_ROL ]] || return 1
  done < <(jq -r '.dumps[] | (.roles // [])[] | tostring' "$f")
  jq -e '[.conteos[] | ((has("tabla") != has("consulta")) and (.minimo | type) == "number"
    and .minimo >= 0 and .minimo == (.minimo | floor))] | all' "$f" > /dev/null || return 1
  while IFS=$'\t' read -r dump tabla consulta minimo; do
    [[ $nombres == *" $dump "* ]] || return 1
    [[ $tabla == - || $tabla =~ $REGEX_TABLA ]] || return 1
    [[ $consulta == - || $consulta =~ $REGEX_CONSULTA ]] || return 1
    [[ $minimo =~ ^[0-9]{1,12}$ ]] || return 1
  done < <(jq -r '.conteos[] | [.dump, (.tabla // "-"), (.consulta // "-"), .minimo] | map(tostring) | @tsv' "$f")
  return 0
}

# --- motores ---------------------------------------------------------------------------------

# Sin clave: el contenedor no tiene red (--network none) y se borra al terminar. Nada secreto en argv.
entorno_motor() {
  case $1 in
    postgres) ENV_MOTOR=(-e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=restaurada) ;;
    mariadb) ENV_MOTOR=(-e MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1 -e MARIADB_DATABASE=restaurada) ;;
    mysql) ENV_MOTOR=(-e MYSQL_ALLOW_EMPTY_PASSWORD=yes -e MYSQL_DATABASE=restaurada) ;;
  esac
}

# 127.0.0.1 y no el socket: el servidor temporal del entrypoint no escucha por TCP, así se espera al definitivo.
listo() { # listo <contenedor> <motor>
  case $2 in
    postgres) "$DOCKER" exec "$1" pg_isready -h 127.0.0.1 -U postgres -d restaurada ;;
    mariadb) "$DOCKER" exec "$1" healthcheck.sh --connect --innodb_initialized ;;
    mysql) "$DOCKER" exec "$1" mysqladmin ping -h 127.0.0.1 -uroot --silent ;;
  esac
}

cargar_dump() { # cargar_dump <contenedor> <motor> <archivo>: el dump entra por stdin, nunca por un montaje.
  case $2 in
    postgres) "$DOCKER" exec -i "$1" pg_restore -h 127.0.0.1 -U postgres -d restaurada --no-owner --no-privileges < "$3" ;;
    mariadb) "$DOCKER" exec -i "$1" mariadb -h 127.0.0.1 -uroot restaurada < "$3" ;;
    mysql) "$DOCKER" exec -i "$1" mysql -h 127.0.0.1 -uroot restaurada < "$3" ;;
  esac
}

consultar() { # consultar <contenedor> <motor> <sql>: el SQL va como un argumento, nunca por un shell.
  case $2 in
    postgres) "$DOCKER" exec "$1" psql -h 127.0.0.1 -U postgres -d restaurada -XAtq -v ON_ERROR_STOP=1 -c "$3" ;;
    mariadb) "$DOCKER" exec "$1" mariadb -h 127.0.0.1 -uroot -N -B restaurada -e "$3" ;;
    mysql) "$DOCKER" exec "$1" mysql -h 127.0.0.1 -uroot -N -B restaurada -e "$3" ;;
  esac
}

# probar_dump <nombre> <motor> <imagen> <directorio restaurado>: levanta, carga, cuenta y borra. Sale por fallar.
probar_dump() {
  local n=$1 motor=$2 imagen=$3 dir=$4 ext=sql archivo c maximo intentos=0 rc sql salida i=0 tabla consulta minimo rol
  [[ $motor == postgres ]] && ext=dump
  archivo=$(find "$dir" -mindepth 2 -maxdepth 2 -type f -name "$n.$ext" -print -quit)
  [[ -n $archivo ]] || fallar 1 si dump "dump=$n" motivo=sin_archivo
  c="hefesto-restauracion-$SLUG-$n"
  borrar_contenedor "$c"
  CONTENEDORES+=("$c")
  entorno_motor "$motor"
  "$DOCKER" run -d --name "$c" --label "hefesto.restauracion=$SLUG" --network none \
    --memory "$MEMORIA" --cpus 1 --pids-limit 512 --security-opt no-new-privileges "${ENV_MOTOR[@]}" "$imagen" > /dev/null ||
    fallar 1 si contenedor "dump=$n"
  # Un intento cada PAUSA segundos hasta espera_s (al menos uno).
  maximo=1
  ((PAUSA > 0)) && maximo=$((ESPERA_S / PAUSA))
  ((maximo >= 1)) || maximo=1
  until listo "$c" "$motor" > /dev/null 2>&1; do
    intentos=$((intentos + 1))
    ((intentos < maximo)) || fallar 1 si arranque "dump=$n"
    sleep "$PAUSA"
  done
  while IFS= read -r -u 4 rol; do
    [[ -n $rol ]] || continue
    consultar "$c" "$motor" "CREATE ROLE $rol NOLOGIN" > /dev/null 2>&1 || fallar 1 si roles "dump=$n"
  done 4< <(jq -r --arg n "$n" '.dumps[] | select(.nombre == $n) | (.roles // [])[]' "$CONF")
  rc=0
  cargar_dump "$c" "$motor" "$archivo" > /dev/null 2>&1 || rc=$?
  ((rc == 0)) || fallar 1 si carga "dump=$n" "rc=$rc"
  while IFS=$'\t' read -r -u 4 i tabla consulta minimo; do
    if [[ $tabla != - ]]; then sql="SELECT count(*) FROM $tabla"; else sql=$consulta; fi
    rc=0
    salida=$(consultar "$c" "$motor" "$sql" 2> /dev/null) || rc=$?
    ((rc == 0)) || fallar 1 si conteo "dump=$n" "conteo=$i" motivo=consulta "rc=$rc"
    salida=${salida//[[:space:]]/}
    [[ $salida =~ ^[0-9]{1,18}$ ]] || fallar 1 si conteo "dump=$n" "conteo=$i" motivo=no_numerico
    ((10#$salida >= 10#$minimo)) || fallar 1 si conteo "dump=$n" "conteo=$i" motivo=bajo_minimo
    CONTEOS=$((CONTEOS + 1))
  done 4< <(jq -r --arg n "$n" '.conteos | to_entries[] | select(.value.dump == $n)
    | [(.key + 1), (.value.tabla // "-"), (.value.consulta // "-"), .value.minimo] | map(tostring) | @tsv' "$CONF")
  borrar_contenedor "$c"
}

# --- subcomandos -----------------------------------------------------------------------------

cmd_probar() {
  local inicio salida rc=0 motivo dir snapshots n motor imagen dumps=0
  inicio=$(date +%s)
  CONF="$CONF_DIR/$SLUG.json"
  [[ -r $CONF ]] || fallar 2 si config motivo=sin_config
  validar_config "$CONF" || fallar 2 si config motivo=invalida
  if [[ $(jq -r .respaldos_activo "$CONF") != true ]]; then
    escribir_estado false "RESTAURACION_OMITIDA motivo=respaldos_inactivos"
    echo "RESTAURACION_OMITIDA isla=$SLUG motivo=respaldos_inactivos"
    return 0
  fi
  MEMORIA=$(jq -r .memoria "$CONF")
  ESPERA_S=$(jq -r .espera_s "$CONF")
  CONTEOS=0
  install -d -m 0700 "$SCRATCH_BASE"
  TRABAJO=$(mktemp -d "$SCRATCH_BASE/isla-$SLUG.XXXXXX")
  trap limpiar_todo EXIT
  trap 'exit 143' TERM
  trap 'exit 130' INT

  # La restauración y su verificación (restore --verify, archivos y tamaños) son las de siempre: respaldo
  # restaurar-prueba. Ya avisa RESPALDO_FALLO operacion=restaurar si falla: aquí no se repite la alerta.
  salida=$(RESPALDOS_SCRATCH="$TRABAJO" "$RESPALDO" restaurar-prueba "isla-$SLUG" --conservar 2> /dev/null) || rc=$?
  if ((rc != 0)); then
    motivo=$(sed -nE 's/^RESTAURACION_FALLO .*motivo=([a-z_]+).*$/\1/p' <<<"$salida" | tail -n 1)
    fallar 1 no restaurar "motivo=${motivo:-desconocido}" "rc=$rc"
  fi
  dir=$(sed -nE 's/^conservado en (.+)$/\1/p' <<<"$salida" | tail -n 1)
  [[ -n $dir && $dir == "$TRABAJO"/* && $dir != *..* && -d $dir ]] || fallar 1 si restaurar motivo=salida_inesperada
  snapshots=$(sed -nE 's/^RESTAURACION_OK .*snapshots=([0-9]+).*$/\1/p' <<<"$salida" | tail -n 1)

  while IFS=$'\t' read -r -u 3 n motor imagen; do
    probar_dump "$n" "$motor" "$imagen" "$dir"
    dumps=$((dumps + 1))
  done 3< <(jq -r '.dumps[] | [.nombre, .motor, .imagen] | @tsv' "$CONF")

  local detalle="RESTAURACION_OK snapshots=${snapshots:-0} dumps=$dumps conteos=$CONTEOS duracion_s=$(($(date +%s) - inicio))"
  escribir_estado true "$detalle"
  echo "$detalle"
}

cmd_limpiar() {
  local id
  while IFS= read -r id; do
    [[ $id =~ ^[0-9a-f]{12,64}$ ]] && borrar_contenedor "$id"
  done < <("$DOCKER" ps -aq --filter "label=hefesto.restauracion=$SLUG" 2> /dev/null || true)
  return 0
}

# --- principal -------------------------------------------------------------------------------

[[ $# -eq 2 ]] || uso
SLUG=$2
[[ $SLUG =~ $REGEX_SLUG ]] || { echo "isla inválida: $(valor "$SLUG")" >&2; exit 2; }
case $1 in
  probar) cmd_probar ;;
  limpiar) cmd_limpiar ;;
  *) uso ;;
esac
```

Test completo, `tests/restauracion-isla.bats`:

```bash
#!/usr/bin/env bats
# hefesto-restauracion (spec desplegar §4.9): prueba semanal de restauración por isla. Usa el respaldo REAL
# (roles/respaldos/files/respaldo restaurar-prueba) con restic simulado (tests/stubs/respaldos-restic) y docker
# simulado (tests/stubs/restauracion-docker, que también hace de psql, pg_restore y mariadb dentro del contenedor).
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/tests/stubs"
HR="$RAIZ/roles/respaldos/files/hefesto-restauracion"
CLAVE_AWS=AKIDPRUEBASECRETO0001
SECRETO_AWS=secretoawsdepruebaquenodebeaparecer00000000
CLAVE_REPO=clave-repo-de-prueba-que-no-debe-aparecer

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh"
  export LOGGER_BIN=true
  export RESTIC_BIN="$S/respaldos-restic"
  export DOCKER_BIN="$S/restauracion-docker"
  export RESPALDO_BIN="$RAIZ/roles/respaldos/files/respaldo"
  export STUB_RESTIC_DIR="$BATS_TEST_TMPDIR/restic"
  export STUB_DOCKER_DIR="$BATS_TEST_TMPDIR/docker"
  export RESPALDOS_DIR="$BATS_TEST_TMPDIR/etc-respaldos"
  export RESPALDOS_ESTADO="$BATS_TEST_TMPDIR/estado-respaldos"
  export RESTAURACION_DIR="$BATS_TEST_TMPDIR/etc-restauracion"
  export HEFESTO_ESTADO_DIR="$BATS_TEST_TMPDIR/hefesto-estado"
  export RESTAURACION_SCRATCH="$BATS_TEST_TMPDIR/scratch"
  export RESTAURACION_PAUSA=0
  mkdir -p "$ESTADO_ALERTAS" "$RESPALDOS_DIR/repos" "$RESPALDOS_ESTADO" "$RESTAURACION_DIR" "$STUB_RESTIC_DIR/repos"
  : > "$LOG_ALERTAS"
  : > "$STUB_LOG"
  cat > "$RESPALDOS_DIR/backend-r2.env" <<EOF
AWS_ACCESS_KEY_ID=$CLAVE_AWS
AWS_SECRET_ACCESS_KEY=$SECRETO_AWS
AWS_DEFAULT_REGION=auto
RESPALDOS_ENDPOINT=https://cuenta.r2.cloudflarestorage.com
RESPALDOS_BUCKET=respaldos-prueba
RESPALDOS_PREFIJO=restic
RESPALDOS_PROVEEDOR=Cloudflare
EOF
  : > "$RESPALDOS_DIR/general.env"
  printf 'RESPALDOS_TIPO=isla\nRESPALDOS_PLAN=premium\n' > "$RESPALDOS_DIR/repos/isla-calify.conf"
  printf '%s\n' "$CLAVE_REPO" > "$RESPALDOS_DIR/repos/isla-calify.pass"
  touch "$STUB_RESTIC_DIR/repos/isla-calify"
  # Un snapshot con el dump de Postgres de la isla (calify.dump, 11 bytes) en la raíz, como lo deja --stdin-filename.
  ARBOL="$BATS_TEST_TMPDIR/arbol"
  mkdir -p "$ARBOL"
  printf 'PGDMP-falso' > "$ARBOL/calify.dump"
  export STUB_RESTIC_ARBOL="$ARBOL"
  printf '[{"id":"id1aaaa","short_id":"id1","time":"%s"}]\n' "$(date -Is)" > "$BATS_TEST_TMPDIR/snaps"
  export STUB_RESTIC_SNAPSHOTS="$BATS_TEST_TMPDIR/snaps"
  printf '%s\n' '{"name":"calify.dump","type":"file","path":"/calify.dump","size":11,"struct_type":"node","message_type":"node"}' \
    > "$BATS_TEST_TMPDIR/ls"
  export STUB_RESTIC_LS="$BATS_TEST_TMPDIR/ls"
  printf 'isla-calify 11\n' > "$BATS_TEST_TMPDIR/stats"
  export STUB_RESTIC_STATS="$BATS_TEST_TMPDIR/stats"
  config true
}

# config <respaldos_activo> [conteos JSON]: escribe /etc/hefesto-restauracion/calify.json como lo deja Ansible.
config() {
  local conteos=${2:-'[{"dump": "calify", "tabla": "public.usuarios", "minimo": 1},
    {"dump": "calify", "consulta": "SELECT count(*) FROM evaluaciones WHERE cerrada", "minimo": 0}]'}
  cat > "$RESTAURACION_DIR/calify.json" <<EOF
{"version": 1, "slug": "calify", "repo": "isla-calify", "respaldos_activo": $1, "memoria": "2g", "espera_s": 4,
 "dumps": [{"nombre": "calify", "motor": "postgres", "imagen": "postgres:17-alpine", "roles": ["calify_app"]}],
 "conteos": $conteos}
EOF
}
estado() { cat "$HEFESTO_ESTADO_DIR/calify/restauracion.json"; }
lineas() { grep -E "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}[+-][0-9]{2}:[0-9]{2} $1( |$)" "$LOG_ALERTAS" | cut -d' ' -f2- || true; }
sin_rastros() {
  [ -z "$(ls -A "$STUB_DOCKER_DIR/vivos" 2> /dev/null)" ] || { echo "contenedor vivo"; return 1; }
  [ -z "$(ls -A "$RESTAURACION_SCRATCH" 2> /dev/null)" ] || { echo "quedó lo restaurado"; return 1; }
}
sin_secretos() {
  for s in "$CLAVE_AWS" "$SECRETO_AWS" "$CLAVE_REPO"; do
    ! grep -rqF -- "$s" "$STUB_LOG" "$LOG_ALERTAS" "$HEFESTO_ESTADO_DIR" || { echo "fuga: $s"; return 1; }
  done
}

# --- éxito -----------------------------------------------------------------------------------

@test "probar: reutiliza respaldo restaurar-prueba, carga el dump en un contenedor desechable sin red y corre los conteos" {
  run "$HR" probar calify
  [ "$status" -eq 0 ]
  [[ "${lines[-1]}" =~ ^RESTAURACION_OK\ snapshots=1\ dumps=1\ conteos=2\ duracion_s=[0-9]+$ ]]
  # La restauración y su verificación son las del comando existente (restore --verify), no una copia.
  grep -qE -- ' restore id1aaaa --target .*/id1aaaa --verify$' "$STUB_LOG"
  grep -qE '^docker run -d --name hefesto-restauracion-calify-calify --label hefesto\.restauracion=calify --network none --memory 2g --cpus 1 --pids-limit 512 --security-opt no-new-privileges -e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=restaurada postgres:17-alpine$' "$STUB_LOG"
  grep -qx 'docker exec hefesto-restauracion-calify-calify psql -h 127.0.0.1 -U postgres -d restaurada -XAtq -v ON_ERROR_STOP=1 -c CREATE ROLE calify_app NOLOGIN' "$STUB_LOG"
  grep -qx 'docker exec -i hefesto-restauracion-calify-calify pg_restore -h 127.0.0.1 -U postgres -d restaurada --no-owner --no-privileges' "$STUB_LOG"
  [ "$(cat "$STUB_DOCKER_DIR/carga.hefesto-restauracion-calify-calify")" = PGDMP-falso ]
  grep -qx 'docker exec hefesto-restauracion-calify-calify psql -h 127.0.0.1 -U postgres -d restaurada -XAtq -v ON_ERROR_STOP=1 -c SELECT count(\*) FROM public.usuarios' "$STUB_LOG"
  grep -qx 'docker exec hefesto-restauracion-calify-calify psql -h 127.0.0.1 -U postgres -d restaurada -XAtq -v ON_ERROR_STOP=1 -c SELECT count(\*) FROM evaluaciones WHERE cerrada' "$STUB_LOG"
  sin_rastros
  sin_secretos
}

@test "probar: deja el estado del tablero con el formato común, atómico y legible (0644), sin conteos ni consultas" {
  run "$HR" probar calify
  [ "$status" -eq 0 ]
  [ "$(jq -r 'keys_unsorted | join(",")' <<<"$(estado)")" = "fuente,slug,ok,detalle,medido_el" ]
  [ "$(jq -r '"\(.fuente) \(.slug) \(.ok)"' <<<"$(estado)")" = "restauracion calify true" ]
  [[ "$(jq -r .detalle <<<"$(estado)")" == "RESTAURACION_OK snapshots=1 dumps=1 conteos=2 duracion_s="* ]]
  date -d "$(jq -r .medido_el <<<"$(estado)")" +%s > /dev/null
  [ "$(stat -c %a "$HEFESTO_ESTADO_DIR/calify/restauracion.json")" = 644 ]
  [ -z "$(find "$HEFESTO_ESTADO_DIR/calify" -name '.restauracion.json.*')" ]
  run ! grep -qE 'usuarios|evaluaciones|SELECT' "$HEFESTO_ESTADO_DIR/calify/restauracion.json"
}

@test "probar: MariaDB y MySQL cargan el .sql por stdin y cuentan con su cliente" {
  printf 'SQL-falso' > "$ARBOL/portal.sql"
  printf '%s\n' '{"name":"portal.sql","type":"file","path":"/portal.sql","size":9,"struct_type":"node","message_type":"node"}' \
    > "$STUB_RESTIC_LS"
  rm "$ARBOL/calify.dump"
  printf 'isla-calify 9\n' > "$STUB_RESTIC_STATS"
  cat > "$RESTAURACION_DIR/calify.json" <<'EOF'
{"version": 1, "slug": "calify", "repo": "isla-calify", "respaldos_activo": true, "memoria": "1g", "espera_s": 4,
 "dumps": [{"nombre": "portal", "motor": "mariadb", "imagen": "mariadb:11.8", "roles": []}],
 "conteos": [{"dump": "portal", "tabla": "tenants", "minimo": 1}]}
EOF
  run "$HR" probar calify
  [ "$status" -eq 0 ]
  grep -qE '^docker run .* -e MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1 -e MARIADB_DATABASE=restaurada mariadb:11\.8$' "$STUB_LOG"
  grep -qx 'docker exec hefesto-restauracion-calify-portal healthcheck.sh --connect --innodb_initialized' "$STUB_LOG"
  grep -qx 'docker exec -i hefesto-restauracion-calify-portal mariadb -h 127.0.0.1 -uroot restaurada' "$STUB_LOG"
  grep -qx 'docker exec hefesto-restauracion-calify-portal mariadb -h 127.0.0.1 -uroot -N -B restaurada -e SELECT count(\*) FROM tenants' "$STUB_LOG"
  sed -i 's/"motor": "mariadb", "imagen": "mariadb:11.8"/"motor": "mysql", "imagen": "mysql:8.4"/' "$RESTAURACION_DIR/calify.json"
  : > "$STUB_LOG"
  run "$HR" probar calify
  [ "$status" -eq 0 ]
  grep -qE '^docker run .* -e MYSQL_ALLOW_EMPTY_PASSWORD=yes -e MYSQL_DATABASE=restaurada mysql:8\.4$' "$STUB_LOG"
  grep -qx 'docker exec -i hefesto-restauracion-calify-portal mysql -h 127.0.0.1 -uroot restaurada' "$STUB_LOG"
  sin_rastros
}

@test "probar: sin conteos declarados igual carga cada dump (un dump que no carga es un fallo)" {
  config true '[]'
  run "$HR" probar calify
  [ "$status" -eq 0 ]
  [[ "${lines[-1]}" == "RESTAURACION_OK snapshots=1 dumps=1 conteos=0 "* ]]
  grep -q 'pg_restore' "$STUB_LOG"
}

# --- respaldos_activo: false -----------------------------------------------------------------

@test "probar: con respaldos_activo false no restaura ni levanta nada, y lo registra (sin alertar)" {
  config false
  run "$HR" probar calify
  [ "$status" -eq 0 ]
  [ "${lines[-1]}" = "RESTAURACION_OMITIDA isla=calify motivo=respaldos_inactivos" ]
  [ "$(jq -r '"\(.ok) \(.detalle)"' <<<"$(estado)")" = "false RESTAURACION_OMITIDA motivo=respaldos_inactivos" ]
  run ! grep -qE '^(restic|docker) ' "$STUB_LOG"
  [ -z "$(lineas RESPALDO_FALLO)" ]
}

# --- fallos ----------------------------------------------------------------------------------

@test "probar: si restaurar-prueba falla registra la etapa y su motivo, sin repetir la alerta de respaldo" {
  STUB_RESTIC_RC_RESTORE=1 run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=restaurar motivo=restore rc=1" ]
  [ "$(jq -r '"\(.ok) \(.detalle)"' <<<"$(estado)")" = "false RESTAURACION_FALLO etapa=restaurar motivo=restore rc=1" ]
  # La alerta inmediata ya la dio respaldo (operacion=restaurar); esta no agrega otra.
  [ "$(lineas RESPALDO_FALLO)" = "RESPALDO_FALLO repo=isla-calify backend=r2 operacion=restaurar etapa=restore rc=1" ]
  run ! grep -q '^docker run' "$STUB_LOG"
  sin_rastros
}

@test "probar: un conteo bajo el mínimo falla, alerta y baja el contenedor" {
  STUB_DOCKER_CONTEO=0 run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=conteo dump=calify conteo=1 motivo=bajo_minimo" ]
  [ "$(jq -r .ok <<<"$(estado)")" = false ]
  [ "$(lineas RESPALDO_FALLO)" = "RESPALDO_FALLO repo=isla-calify backend=r2 operacion=restauracion_isla etapa=conteo dump=calify conteo=1 motivo=bajo_minimo" ]
  sin_rastros
  sin_secretos
}

@test "probar: una consulta que falla o no devuelve un número es un fallo" {
  STUB_DOCKER_RC_CONTEO=3 run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=conteo dump=calify conteo=1 motivo=consulta rc=3" ]
  STUB_DOCKER_CONTEO='ERROR: relation does not exist' run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=conteo dump=calify conteo=1 motivo=no_numerico" ]
  sin_rastros
}

@test "probar: si el contenedor no arranca, no queda listo o el dump no carga, falla y no deja nada vivo" {
  STUB_DOCKER_RC_RUN=125 run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=contenedor dump=calify" ]
  STUB_DOCKER_RC_LISTO=2 run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=arranque dump=calify" ]
  sin_rastros
  STUB_DOCKER_RC_CARGA=1 run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=carga dump=calify rc=1" ]
  grep -qx 'docker rm -f -v hefesto-restauracion-calify-calify' "$STUB_LOG"
  sin_rastros
}

@test "probar: si la unidad la detiene (SIGTERM) a mitad de camino no deja el contenedor ni lo restaurado" {
  STUB_DOCKER_DORMIR_LISTO=3 run timeout -s TERM 1 "$HR" probar calify
  [ "$status" -eq 124 ]
  grep -q '^docker run' "$STUB_LOG"
  sin_rastros
}

@test "probar: un dump declarado que no está en el snapshot es un fallo" {
  rm "$ARBOL/calify.dump"
  printf '%s\n' '{"name":"otro.dump","type":"file","path":"/otro.dump","size":3,"struct_type":"node","message_type":"node"}' \
    > "$STUB_RESTIC_LS"
  printf 'abc' > "$ARBOL/otro.dump"
  run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=dump dump=calify motivo=sin_archivo" ]
  sin_rastros
}

@test "probar: un contenedor que sobró de una prueba anterior se borra antes de crear el nuevo" {
  run "$HR" probar calify
  [ "$status" -eq 0 ]
  [ "$(grep -nE '^docker (rm -f -v|run) ' "$STUB_LOG" | head -n 2 | cut -d' ' -f2-3 | paste -sd,)" = "rm -f,run -d" ]
}

# --- configuración y uso ---------------------------------------------------------------------

@test "probar: sin configuración o con configuración inválida sale con 2, lo registra y alerta" {
  rm "$RESTAURACION_DIR/calify.json"
  run "$HR" probar calify
  [ "$status" -eq 2 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=config motivo=sin_config" ]
  [ "$(jq -r .ok <<<"$(estado)")" = false ]
  lineas RESPALDO_FALLO | grep -qx 'RESPALDO_FALLO repo=isla-calify backend=r2 operacion=restauracion_isla etapa=config motivo=sin_config'
  for malo in '[{"dump": "calify", "tabla": "x; DROP TABLE y", "minimo": 1}]' \
    '[{"dump": "calify", "consulta": "DELETE FROM usuarios", "minimo": 1}]' \
    '[{"dump": "calify", "consulta": "SELECT 1; DROP TABLE usuarios", "minimo": 1}]' \
    '[{"dump": "calify", "tabla": "usuarios", "consulta": "SELECT 1", "minimo": 1}]' \
    '[{"dump": "calify", "minimo": 1}]' \
    '[{"dump": "otro", "tabla": "usuarios", "minimo": 1}]' \
    '[{"dump": "calify", "tabla": "usuarios", "minimo": -1}]' \
    '[{"dump": "calify", "tabla": "usuarios", "minimo": 1.5}]' \
    '[{"dump": "calify", "tabla": "usuarios"}]'; do
    config true "$malo"
    run "$HR" probar calify
    [ "$status" -eq 2 ] || { echo "aceptó: $malo"; return 1; }
    [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=config motivo=invalida" ]
  done
  run ! grep -q '^docker run' "$STUB_LOG"
}

@test "probar: imagen, rol, memoria, slug o repo con forma rara invalidan la configuración" {
  for cambio in 's/"postgres:17-alpine"/"postgres:17 --privileged"/' 's/"calify_app"/"calify_app; DROP"/' \
    's/"memoria": "2g"/"memoria": "2g --privileged"/' 's/"repo": "isla-calify"/"repo": "isla-otra"/' \
    's/"slug": "calify"/"slug": "otra"/' 's/"version": 1/"version": 2/' 's/"motor": "postgres"/"motor": "mongo"/'; do
    config true
    sed -i "$cambio" "$RESTAURACION_DIR/calify.json"
    run "$HR" probar calify
    [ "$status" -eq 2 ] || { echo "aceptó: $cambio"; return 1; }
  done
}

@test "uso: slug inválido o subcomando desconocido salen con 2 sin escribir estado" {
  run "$HR" probar '../x'
  [ "$status" -eq 2 ]
  run "$HR" probar Calify
  [ "$status" -eq 2 ]
  run "$HR" borrar calify
  [ "$status" -eq 2 ]
  run "$HR" probar
  [ "$status" -eq 2 ]
  [ ! -e "$HEFESTO_ESTADO_DIR" ]
}

# --- limpiar ---------------------------------------------------------------------------------

@test "limpiar: borra solo los contenedores con la etiqueta de esa isla (lo usa ExecStopPost)" {
  printf '0123456789ab\nfedcba987654\n' > "$BATS_TEST_TMPDIR/ps"
  STUB_DOCKER_PS="$BATS_TEST_TMPDIR/ps" run "$HR" limpiar calify
  [ "$status" -eq 0 ]
  grep -qx 'docker ps -aq --filter label=hefesto.restauracion=calify' "$STUB_LOG"
  grep -qx 'docker rm -f -v 0123456789ab' "$STUB_LOG"
  grep -qx 'docker rm -f -v fedcba987654' "$STUB_LOG"
  printf 'no-es-un-id; rm -rf /\n' > "$BATS_TEST_TMPDIR/ps"
  : > "$STUB_LOG"
  STUB_DOCKER_PS="$BATS_TEST_TMPDIR/ps" run "$HR" limpiar calify
  [ "$status" -eq 0 ]
  run ! grep -q '^docker rm' "$STUB_LOG"
}
```

Verificación (desde la raíz del worktree):
1. Rojo, antes de crear el script (con el stub y el test ya escritos):
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 1 --rojo 'bats tests/restauracion-isla.bats'`
   → falla: los 16 tests en `not ok` (no existe `roles/respaldos/files/hefesto-restauracion`; probado).
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 1 'bats tests/restauracion-isla.bats'`
   → `1..16`, 16 `ok`, salida 0 (~30 s; el test de SIGTERM tarda 3 s).
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 1 'shellcheck roles/alertas/files/alertas.sh roles/respaldos/files/hefesto-restauracion tests/stubs/restauracion-docker'`
   → salida 0, sin avisos.
4. Sin regresión del comando reutilizado: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 1 'bats tests/respaldos.bats'`
   → `1..48`, salida 0.

Criterios de aceptación:
- `roles/respaldos/files/respaldo` no cambia (`git diff --quiet -- roles/respaldos/files/respaldo`).
- 16/16 verdes; shellcheck limpio.
- Commit: `git commit --only -- roles/respaldos/files/hefesto-restauracion tests/stubs/restauracion-docker tests/restauracion-isla.bats -m "respaldos: prueba de restauración por isla en contenedor desechable con conteos (spec desplegar 4.9)"`

## Tarea 2: variables, plantillas y validación de `respaldo.conteos`

Archivos:
- `roles/respaldos/defaults/main.yml` (agregar al final)
- `roles/respaldos/vars/main.yml` (insertar antes de la línea 33, `# Servicios del Docker de root que no son tenants ni islas…`)
- `roles/respaldos/templates/hefesto-restauracion.json.j2` (nuevo)
- `roles/respaldos/templates/hefesto-restauracion.service.j2` (nuevo)
- `roles/respaldos/templates/hefesto-restauracion.timer.j2` (nuevo)
- `roles/respaldos/tasks/restauracion-validar.yml` (nuevo)
- `tests/restauracion-isla-rol.bats` (nuevo; esta tarea escribe su primera parte)

Agregar al final de `roles/respaldos/defaults/main.yml` (deja `respaldos_activo: false` como está):

```yaml
# --- prueba semanal de restauración de las islas (spec desplegar §4.9) -----------------------
# Cada isla con `respaldo` declarado tiene hefesto-restauracion@<slug>.timer: restaura su último snapshot con
# `respaldo restaurar-prueba isla-<slug> --conservar`, carga cada dump en un contenedor desechable sin red
# (hefesto-restauracion-<slug>-<dump>, Docker de root, --network none), corre los conteos de `respaldo.conteos`
# y deja el resultado en /var/lib/hefesto-estado/<slug>/restauracion.json (lo lee el tablero). Un fallo deja
# RESPALDO_FALLO operacion=restauracion_isla (inmediata). Con respaldos_activo: false se instala igual, no
# restaura nada y lo registra (RESTAURACION_OMITIDA): no enciende los respaldos.
respaldos_calendario_restauracion_isla: "Sat *-*-* 05:30:00"
respaldos_aleatorio_restauracion_isla: 2h
# Imagen del motor por omisión (cada dump puede fijar la suya con imagen_restauracion, idealmente por digest).
# Debe poder leer el dump de producción: pg_restore no lee un dump de un pg_dump más nuevo.
respaldos_restauracion_imagenes:
  postgres: "postgres:17-alpine"
  mariadb: "mariadb:11.8"
  mysql: "mysql:8.4"
respaldos_restauracion_memoria: 2g
# Segundos que se espera a que el motor quede listo antes de dar la prueba por fallida.
respaldos_restauracion_espera_s: 180
```

Insertar en `roles/respaldos/vars/main.yml`, justo antes de `# Servicios del Docker de root que no son tenants ni islas`:

```yaml
# Prueba semanal de restauración (tasks/restauracion.yml): una entrada por isla con respaldo declarado, con la forma
# exacta de /etc/hefesto-restauracion/<slug>.json (contrato de hefesto-restauracion, version 1).
respaldos_restauracion_islas: >-
  {%- set r = [] -%}
  {%- if islas_activo | default(false) | bool -%}
  {%- for i in islas_lista | default([]) if i.respaldo is defined -%}
  {%- set dumps = [] -%}
  {%- for d in i.respaldo.dumps | default([]) -%}
  {%- set _ = dumps.append({'nombre': d.nombre, 'motor': d.motor,
      'imagen': d.imagen_restauracion | default(respaldos_restauracion_imagenes.get(d.motor, '')),
      'roles': d.roles_restauracion | default([])}) -%}
  {%- endfor -%}
  {%- set _ = r.append({'version': 1, 'slug': i.slug, 'repo': 'isla-' ~ i.slug,
      'respaldos_activo': respaldos_activo | bool, 'memoria': respaldos_restauracion_memoria,
      'espera_s': respaldos_restauracion_espera_s | int, 'dumps': dumps,
      'conteos': i.respaldo.conteos | default([])}) -%}
  {%- endfor -%}
  {%- endif -%}
  {{ r }}
```

`roles/respaldos/templates/hefesto-restauracion.json.j2`:

```jinja
{{ restauracion_isla | to_nice_json(indent=2) }}
```

`roles/respaldos/templates/hefesto-restauracion.service.j2`:

```ini
# Gestionado por Ansible (infra-contabo, rol respaldos). No editar a mano.
# Instancia = slug de la isla. Prueba semanal de restauración (spec desplegar §4.9): root por necesidad (leer
# /etc/respaldos y hablar con el Docker de root para el contenedor desechable), endurecida como respaldo@.
[Unit]
Description=Prueba de restauración de la isla %i (snapshot restic en un contenedor desechable)
Wants=network-online.target
After=network-online.target docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/hefesto-restauracion probar %i
# Corre también si la prueba falla, se corta por TimeoutStartSec o muere: ningún contenedor de prueba queda vivo.
ExecStopPost=/usr/local/sbin/hefesto-restauracion limpiar %i
Nice=10
IOSchedulingClass=idle
TimeoutStartSec=4h
UMask=0077
NoNewPrivileges=yes
CapabilityBoundingSet=CAP_DAC_READ_SEARCH CAP_DAC_OVERRIDE
AmbientCapabilities=
ProtectSystem=strict
ProtectHome=read-only
ReadWritePaths=/var/lib/respaldos /var/lib/alertas -/var/log/alertas-seguridad.log
# /var/lib/hefesto-estado/<slug>/restauracion.json: lo lee el tablero.
StateDirectory=hefesto-estado
StateDirectoryMode=0755
CacheDirectory=restic
CacheDirectoryMode=0700
# Lo restaurado va al /var/tmp privado de la unidad y desaparece con ella.
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
RestrictNamespaces=yes
RestrictRealtime=yes
RestrictSUIDSGID=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
SystemCallArchitectures=native
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
```

`roles/respaldos/templates/hefesto-restauracion.timer.j2`:

```ini
# Gestionado por Ansible (infra-contabo, rol respaldos). No editar a mano.
[Unit]
Description=Frecuencia de la prueba de restauración de la isla %i

[Timer]
OnCalendar={{ respaldos_calendario_restauracion_isla }}
RandomizedDelaySec={{ respaldos_aleatorio_restauracion_isla }}
AccuracySec=1min
Persistent=true

[Install]
WantedBy=timers.target
```

`roles/respaldos/tasks/restauracion-validar.yml`:

```yaml
# Contrato de respaldo.conteos (spec desplegar §4.9). Lo vuelve a comprobar hefesto-restauracion al correr.
- name: Validar dumps y conteos de la restauración de cada isla
  ansible.builtin.assert:
    that:
      - restauracion_isla.conteos is sequence and restauracion_isla.conteos is not string
      - restauracion_isla.conteos | reject('mapping') | list | length == 0
      - restauracion_isla.conteos | rejectattr('dump', 'defined') | list | length == 0
      - >-
        restauracion_isla.conteos | map(attribute='dump')
        | reject('in', restauracion_isla.dumps | map(attribute='nombre') | list) | list | length == 0
      - >-
        restauracion_isla.conteos | selectattr('tabla', 'defined') | selectattr('consulta', 'defined')
        | list | length == 0
      - >-
        restauracion_isla.conteos | rejectattr('tabla', 'defined') | rejectattr('consulta', 'defined')
        | list | length == 0
      - >-
        restauracion_isla.conteos | selectattr('tabla', 'defined') | map(attribute='tabla') | map('string')
        | reject('match', restauracion_regex_tabla) | list | length == 0
      - >-
        restauracion_isla.conteos | selectattr('consulta', 'defined') | map(attribute='consulta') | map('string')
        | reject('match', restauracion_regex_consulta) | list | length == 0
      - restauracion_isla.conteos | rejectattr('minimo', 'defined') | list | length == 0
      - restauracion_isla.conteos | map(attribute='minimo') | reject('integer') | list | length == 0
      - restauracion_isla.conteos | map(attribute='minimo') | select('lt', 0) | list | length == 0
      - >-
        restauracion_isla.dumps | map(attribute='motor') | reject('in', ['postgres', 'mariadb', 'mysql'])
        | list | length == 0
      - >-
        restauracion_isla.dumps | map(attribute='imagen') | map('string')
        | reject('match', restauracion_regex_imagen) | list | length == 0
      - >-
        restauracion_isla.dumps | map(attribute='roles') | flatten | map('string')
        | reject('match', restauracion_regex_rol) | list | length == 0
      - respaldos_restauracion_memoria is match('^[1-9][0-9]{0,4}[mg]$')
      - (respaldos_restauracion_espera_s | int) >= 1 and (respaldos_restauracion_espera_s | int) <= 3600
    fail_msg: >-
      Isla {{ restauracion_isla.slug }}: respaldo.conteos inválido. Cada conteo es {dump: <un dump de la isla>,
      tabla: <tabla o esquema.tabla> | consulta: "SELECT … (una sola sentencia, sin ;)", minimo: <entero ≥ 0>};
      cada dump puede fijar imagen_restauracion (imagen[:tag][@sha256:…]) y roles_restauracion (roles de Postgres).
    quiet: true
  loop: "{{ respaldos_restauracion_islas }}"
  loop_control:
    loop_var: restauracion_isla
    label: "{{ restauracion_isla.slug }}"
  vars:
    restauracion_regex_tabla: '^[A-Za-z_][A-Za-z0-9_]{0,62}(\.[A-Za-z_][A-Za-z0-9_]{0,62})?$'
    restauracion_regex_consulta: '^[Ss][Ee][Ll][Ee][Cc][Tt]\s[^;]{1,1000}$'
    restauracion_regex_imagen: '^[a-z0-9][a-z0-9._/-]{0,127}(:[A-Za-z0-9._-]{1,128})?(@sha256:[0-9a-f]{64})?$'
    restauracion_regex_rol: '^[a-z_][a-z0-9_]{0,62}$'
```

Test, `tests/restauracion-isla-rol.bats` (primera parte; las tareas 3 y 4 le agregan tests al final):

```bash
#!/usr/bin/env bats
# Rol respaldos, prueba semanal de restauración de las islas (spec desplegar §4.9): variables derivadas,
# plantillas, validación de respaldo.conteos y tareas. Todo en local: nada contra el servidor.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/respaldos"
ISLAS='{"islas_activo": true, "islas_lista": [
  {"slug": "calify", "uid": 2003, "respaldo": {"plan": "premium",
    "dumps": [{"nombre": "calify", "contenedor": "calify-db", "motor": "postgres", "base": "sistema",
               "usuario": "calify_admin", "variable_clave": "POSTGRES_PASSWORD_FILE",
               "imagen_restauracion": "postgres:17.11-alpine3.24", "roles_restauracion": ["calify_app"]}],
    "conteos": [{"dump": "calify", "tabla": "public.usuarios", "minimo": 1},
                {"dump": "calify", "consulta": "SELECT count(*) FROM evaluaciones", "minimo": 0}]}},
  {"slug": "portal", "uid": 2001, "respaldo": {"plan": "intermedio",
    "dumps": [{"nombre": "portal", "contenedor": "portal-db", "motor": "mariadb", "base": "sistema", "usuario": "root",
               "variable_clave": "MARIADB_ROOT_PASSWORD"}]}},
  {"slug": "control", "uid": 2002}]}'

# islas_restauracion <-e…>: imprime respaldos_restauracion_islas como JSON.
islas_restauracion() {
  printf '{{ respaldos_restauracion_islas | to_json }}' > "$BATS_TEST_TMPDIR/i.j2"
  renderizar "$BATS_TEST_TMPDIR/i.j2" "$BATS_TEST_TMPDIR/i.json" -e "@$R/defaults/main.yml" \
    -e "@$R/vars/main.yml" "$@"
  cat "$BATS_TEST_TMPDIR/i.json"
}
# validar <-e…>: corre tasks/restauracion-validar.yml en local con los defaults del rol.
validar() {
  ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/restauracion-validar.yml" \
    -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" "$@" </dev/null 2>&1
}
# con_conteos <JSON de conteos>: la isla calify con esos conteos.
con_conteos() {
  jq -c --argjson c "$1" '.islas_lista[0].respaldo.conteos = $c' <<<"$ISLAS"
}

@test "defaults: semanal (sábado 05:30 + 2 h), imágenes por motor, memoria y espera; respaldos siguen apagados" {
  grep -qx 'respaldos_activo: false' "$R/defaults/main.yml"
  grep -qx 'respaldos_calendario_restauracion_isla: "Sat \*-\*-\* 05:30:00"' "$R/defaults/main.yml"
  grep -qx 'respaldos_aleatorio_restauracion_isla: 2h' "$R/defaults/main.yml"
  run python3 -c 'import sys, yaml; d = yaml.safe_load(open(sys.argv[1])); print(d["respaldos_restauracion_imagenes"]); print(d["respaldos_restauracion_memoria"], d["respaldos_restauracion_espera_s"])' "$R/defaults/main.yml"
  [ "${lines[0]}" = "{'postgres': 'postgres:17-alpine', 'mariadb': 'mariadb:11.8', 'mysql': 'mysql:8.4'}" ]
  [ "${lines[1]}" = "2g 180" ]
}

@test "vars: una entrada por isla con respaldo, con el contrato de hefesto-restauracion (version 1)" {
  run islas_restauracion -e "$ISLAS"
  [ "$status" -eq 0 ]
  [ "$(jq -r '[.[].slug] | join(",")' <<<"$output")" = "calify,portal" ]
  [ "$(jq -c '.[0]' <<<"$output")" = '{"version":1,"slug":"calify","repo":"isla-calify","respaldos_activo":false,"memoria":"2g","espera_s":180,"dumps":[{"nombre":"calify","motor":"postgres","imagen":"postgres:17.11-alpine3.24","roles":["calify_app"]}],"conteos":[{"dump":"calify","tabla":"public.usuarios","minimo":1},{"dump":"calify","consulta":"SELECT count(*) FROM evaluaciones","minimo":0}]}' ]
  # Sin conteos ni imagen propia: la imagen por omisión del motor y conteos vacíos (igual se carga el dump).
  [ "$(jq -c '.[1] | [.dumps, .conteos]' <<<"$output")" = '[[{"nombre":"portal","motor":"mariadb","imagen":"mariadb:11.8","roles":[]}],[]]' ]
  # Nunca viajan el contenedor, el usuario ni la variable de la clave de producción.
  run ! grep -qE 'calify-db|calify_admin|POSTGRES_PASSWORD_FILE|MARIADB_ROOT_PASSWORD' <<<"$output"
}

@test "vars: respaldos_activo viaja tal cual (el timer lo respeta); sin islas_activo no hay restauración" {
  run islas_restauracion -e "$ISLAS" -e respaldos_activo=true
  [ "$(jq -r '[.[].respaldos_activo] | unique | join(",")' <<<"$output")" = "true" ]
  run islas_restauracion -e "$(jq -c '.islas_activo = false' <<<"$ISLAS")"
  [ "$output" = "[]" ]
}

@test "validar: acepta tabla o consulta SELECT con mínimo entero ≥ 0 sobre un dump de la isla" {
  run validar -e "$ISLAS"
  [ "$status" -eq 0 ]
}

@test "validar: rechaza conteos que no cumplen el contrato" {
  for malo in '[{"dump": "calify", "tabla": "x; DROP TABLE y", "minimo": 1}]' \
    '[{"dump": "calify", "consulta": "DELETE FROM usuarios", "minimo": 1}]' \
    '[{"dump": "calify", "consulta": "SELECT 1; DROP TABLE usuarios", "minimo": 1}]' \
    '[{"dump": "calify", "tabla": "usuarios", "consulta": "SELECT 1", "minimo": 1}]' \
    '[{"dump": "calify", "minimo": 1}]' \
    '[{"tabla": "usuarios", "minimo": 1}]' \
    '[{"dump": "otro", "tabla": "usuarios", "minimo": 1}]' \
    '[{"dump": "calify", "tabla": "usuarios", "minimo": -1}]' \
    '[{"dump": "calify", "tabla": "usuarios", "minimo": "1"}]' \
    '[{"dump": "calify", "tabla": "usuarios"}]' \
    '"public.usuarios"'; do
    run validar -e "$(con_conteos "$malo")"
    [ "$status" -ne 0 ] || { echo "aceptó: $malo"; return 1; }
    [[ "$output" == *"respaldo.conteos inválido"* ]] || { echo "sin mensaje: $malo"; return 1; }
  done
}

@test "validar: rechaza imagen o rol de restauración con forma rara" {
  run validar -e "$(jq -c '.islas_lista[0].respaldo.dumps[0].imagen_restauracion = "postgres:17 --privileged"' <<<"$ISLAS")"
  [ "$status" -ne 0 ]
  [[ "$output" == *"respaldo.conteos inválido"* ]]
  run validar -e "$(jq -c '.islas_lista[0].respaldo.dumps[0].roles_restauracion = ["app; DROP"]' <<<"$ISLAS")"
  [ "$status" -ne 0 ]
  [[ "$output" == *"respaldo.conteos inválido"* ]]
}

@test "plantillas: la configuración de la isla es el JSON del contrato" {
  renderizar "$R/templates/hefesto-restauracion.json.j2" "$BATS_TEST_TMPDIR/c.json" \
    -e '{"restauracion_isla": {"version": 1, "slug": "calify", "repo": "isla-calify", "respaldos_activo": false, "memoria": "2g", "espera_s": 180, "dumps": [], "conteos": []}}'
  # to_nice_json ordena las claves: se compara el contenido, no el orden.
  [ "$(jq -cS . "$BATS_TEST_TMPDIR/c.json")" = '{"conteos":[],"dumps":[],"espera_s":180,"memoria":"2g","repo":"isla-calify","respaldos_activo":false,"slug":"calify","version":1}' ]
}

@test "plantillas: la unidad prueba y limpia siempre (ExecStopPost), endurecida, con StateDirectory; el timer es semanal" {
  renderizar "$R/templates/hefesto-restauracion.service.j2" "$BATS_TEST_TMPDIR/s" -e "@$R/defaults/main.yml"
  s="$BATS_TEST_TMPDIR/s"
  for d in 'Type=oneshot' 'ExecStart=/usr/local/sbin/hefesto-restauracion probar %i' \
    'ExecStopPost=/usr/local/sbin/hefesto-restauracion limpiar %i' 'NoNewPrivileges=yes' 'ProtectSystem=strict' \
    'ProtectHome=read-only' 'PrivateTmp=yes' 'StateDirectory=hefesto-estado' 'StateDirectoryMode=0755' \
    'ReadWritePaths=/var/lib/respaldos /var/lib/alertas -/var/log/alertas-seguridad.log' 'CacheDirectory=restic' \
    'CapabilityBoundingSet=CAP_DAC_READ_SEARCH CAP_DAC_OVERRIDE' 'RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6' \
    'SystemCallFilter=@system-service' 'UMask=0077'; do
    grep -qxF "$d" "$s" || { echo "falta: $d"; return 1; }
  done
  run ! grep -qE '^Environment' "$s"
  renderizar "$R/templates/hefesto-restauracion.timer.j2" "$BATS_TEST_TMPDIR/t" -e "@$R/defaults/main.yml"
  grep -qx 'OnCalendar=Sat \*-\*-\* 05:30:00' "$BATS_TEST_TMPDIR/t"
  grep -qx 'RandomizedDelaySec=2h' "$BATS_TEST_TMPDIR/t"
  grep -qx 'Persistent=true' "$BATS_TEST_TMPDIR/t"
}
```

Verificación:
1. Rojo (test escrito, sin los cambios del rol): `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 2 --rojo 'PATH=/usr/bin:$PATH bats tests/restauracion-isla-rol.bats'`
   → falla: 8 `not ok` (probado sobre una copia del worktree sin los cambios del rol).
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 2 'PATH=/usr/bin:$PATH bats tests/restauracion-isla-rol.bats'`
   → `1..8`, salida 0 (~2 min: renderiza con ansible-playbook).
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 2 'uvx --from yamllint yamllint -s roles/respaldos'`
   → salida 0 (líneas ≤ 120).

Criterios de aceptación:
- `grep -qx 'respaldos_activo: false' roles/respaldos/defaults/main.yml` sigue verdadero.
- La validación rechaza todos los conteos inválidos del test con el mensaje `respaldo.conteos inválido`.
- Commit: `git commit --only -- roles/respaldos/defaults/main.yml roles/respaldos/vars/main.yml roles/respaldos/templates/hefesto-restauracion.json.j2 roles/respaldos/templates/hefesto-restauracion.service.j2 roles/respaldos/templates/hefesto-restauracion.timer.j2 roles/respaldos/tasks/restauracion-validar.yml tests/restauracion-isla-rol.bats -m "respaldos: contrato respaldo.conteos, configuración y unidades de la restauración semanal"`

## Tarea 3: tareas de instalación y retiro, fuera de `respaldos_activo`

Archivos:
- `roles/respaldos/tasks/restauracion.yml` (nuevo)
- `roles/respaldos/tasks/main.yml` (agregar al final, después de la línea 351)
- `tests/restauracion-isla-rol.bats` (agregar al final)

`roles/respaldos/tasks/restauracion.yml`:

```yaml
# Prueba semanal de restauración de las islas (spec desplegar §4.9). Fuera del bloque de respaldos_activo a
# propósito: con los respaldos apagados el timer corre igual y deja RESTAURACION_OMITIDA en el estado del
# tablero. Encender los respaldos sigue siendo decisión del dueño (respaldos_activo).
- name: Validar la restauración de las islas
  ansible.builtin.include_tasks: restauracion-validar.yml
  when: respaldos_restauracion_islas | length > 0

- name: Instalar la prueba de restauración de las islas
  when: respaldos_restauracion_islas | length > 0
  block:
    - name: Directorio de configuración de la restauración (solo root)
      ansible.builtin.file:
        path: /etc/hefesto-restauracion
        state: directory
        owner: root
        group: root
        mode: "0700"

    - name: Directorio de estado que lee el tablero
      ansible.builtin.file:
        path: /var/lib/hefesto-estado
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Instalar hefesto-restauracion
      ansible.builtin.copy:
        src: hefesto-restauracion
        dest: /usr/local/sbin/hefesto-restauracion
        owner: root
        group: root
        mode: "0755"

    - name: Instalar la configuración de restauración de cada isla
      ansible.builtin.template:
        src: hefesto-restauracion.json.j2
        dest: "/etc/hefesto-restauracion/{{ restauracion_isla.slug }}.json"
        owner: root
        group: root
        mode: "0600"
      loop: "{{ respaldos_restauracion_islas }}"
      loop_control:
        loop_var: restauracion_isla
        label: "{{ restauracion_isla.slug }}"

    - name: Instalar las unidades de la restauración semanal
      ansible.builtin.template:
        src: "hefesto-restauracion.{{ restauracion_tipo }}.j2"
        dest: "/etc/systemd/system/hefesto-restauracion@.{{ restauracion_tipo }}"
        owner: root
        group: root
        mode: "0644"
      loop: [service, timer]
      loop_control:
        loop_var: restauracion_tipo
      notify: Recargar systemd para los respaldos

- name: Aplicar la recarga de systemd antes de habilitar la restauración semanal
  ansible.builtin.meta: flush_handlers

- name: Habilitar la restauración semanal de cada isla
  ansible.builtin.systemd_service:
    name: "hefesto-restauracion@{{ restauracion_isla.slug }}.timer"
    enabled: true
    state: started
  loop: "{{ respaldos_restauracion_islas }}"
  loop_control:
    loop_var: restauracion_isla
    label: "hefesto-restauracion@{{ restauracion_isla.slug }}.timer"
  ignore_errors: "{{ ansible_check_mode }}"

# Una isla que deja de tener respaldo (o se retira) pierde su timer, su configuración y su estado en el tablero.
- name: Buscar configuraciones de restauración instaladas
  ansible.builtin.find:
    paths: /etc/hefesto-restauracion
    patterns: "*.json"
  register: respaldos_restauracion_instaladas

- name: Calcular las islas que ya no tienen restauración
  ansible.builtin.set_fact:
    respaldos_restauracion_retiradas: >-
      {{ respaldos_restauracion_instaladas.files | map(attribute='path') | map('basename')
         | map('regex_replace', '\.json$', '') | select('match', '^[a-z][a-z0-9]{2,19}$')
         | difference(respaldos_restauracion_islas | map(attribute='slug')) }}

- name: Detener la restauración semanal de las islas retiradas
  ansible.builtin.systemd_service:
    name: "hefesto-restauracion@{{ restauracion_slug }}.timer"
    enabled: false
    state: stopped
  loop: "{{ respaldos_restauracion_retiradas }}"
  loop_control:
    loop_var: restauracion_slug
  failed_when: false

- name: Borrar la configuración y el estado de restauración de las islas retiradas
  ansible.builtin.file:
    path: "{{ restauracion_par[1] | replace('SLUG', restauracion_par[0]) }}"
    state: absent
  loop: >-
    {{ respaldos_restauracion_retiradas
       | product(['/etc/hefesto-restauracion/SLUG.json', '/var/lib/hefesto-estado/SLUG/restauracion.json']) | list }}
  loop_control:
    loop_var: restauracion_par
```

Agregar al final de `roles/respaldos/tasks/main.yml` (nivel raíz, **sin** `when`):

```yaml
# Fuera de respaldos_activo: corre siempre (con los respaldos apagados el timer solo registra que se omitió).
- name: Prueba semanal de restauración de las islas
  ansible.builtin.include_tasks: restauracion.yml
```

Agregar al final de `tests/restauracion-isla-rol.bats`:

```bash
@test "tareas: se incluyen fuera del bloque de respaldos_activo y no lo encienden" {
  run tarea roles/respaldos/tasks/main.yml "Prueba semanal de restauración de las islas"
  [[ "$output" == *'"ansible.builtin.include_tasks": "restauracion.yml"'* ]]
  [[ "$output" != *'"when"'* ]]
  run ! grep -qE 'respaldos_activo[[:space:]]*[:=]' "$R/tasks/restauracion.yml" "$R/tasks/restauracion-validar.yml"
}

@test "tareas: configuración 0600 en /etc/hefesto-restauracion (0700), programa 0755, estado 0755" {
  run tarea roles/respaldos/tasks/restauracion.yml "Directorio de configuración de la restauración (solo root)"
  [[ "$output" == *'"mode": "0700"'* ]]
  run tarea roles/respaldos/tasks/restauracion.yml "Instalar la configuración de restauración de cada isla"
  [[ "$output" == *'"mode": "0600"'* ]]
  [[ "$output" == *'/etc/hefesto-restauracion/{{ restauracion_isla.slug }}.json'* ]]
  run tarea roles/respaldos/tasks/restauracion.yml "Instalar hefesto-restauracion"
  [[ "$output" == *'"dest": "/usr/local/sbin/hefesto-restauracion"'* && "$output" == *'"mode": "0755"'* ]]
  run tarea roles/respaldos/tasks/restauracion.yml "Directorio de estado que lee el tablero"
  [[ "$output" == *'"path": "/var/lib/hefesto-estado"'* && "$output" == *'"mode": "0755"'* ]]
  run tarea roles/respaldos/tasks/restauracion.yml "Habilitar la restauración semanal de cada isla"
  [[ "$output" == *'hefesto-restauracion@{{ restauracion_isla.slug }}.timer'* ]]
}

@test "tareas: una isla que pierde el respaldo pierde su timer, su configuración y su estado (nunca los datos de R2)" {
  run tarea roles/respaldos/tasks/restauracion.yml "Detener la restauración semanal de las islas retiradas"
  [[ "$output" == *'"enabled": false'* && "$output" == *'restauracion_retiradas'* ]]
  run tarea roles/respaldos/tasks/restauracion.yml "Borrar la configuración y el estado de restauración de las islas retiradas"
  [[ "$output" == *'/var/lib/hefesto-estado/SLUG/restauracion.json'* && "$output" == *'"state": "absent"'* ]]
  run ! grep -qE 'rclone|forget|purgar' "$R/tasks/restauracion.yml"
}

@test "tareas: el nombre de la unidad no cae en los comodines que apagan los respaldos (respaldo@*, respaldo-restaurar@*)" {
  run bash -c "grep -hoE \"'respaldo[a-z-]*@\\*'\" '$R/tasks/main.yml' | sort -u"
  [ -n "$output" ]
  for patron in $output; do
    [[ hefesto-restauracion@calify.timer != ${patron//\'/} ]] || { echo "lo alcanza $patron"; return 1; }
  done
}

@test "contrato: la configuración que escribe Ansible la acepta hefesto-restauracion (y respeta respaldos_activo)" {
  printf '{{ respaldos_restauracion_islas[0] | to_json }}' > "$BATS_TEST_TMPDIR/u.j2"
  renderizar "$BATS_TEST_TMPDIR/u.j2" "$BATS_TEST_TMPDIR/u.json" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" -e "$ISLAS"
  mkdir -p "$BATS_TEST_TMPDIR/conf"
  renderizar "$R/templates/hefesto-restauracion.json.j2" "$BATS_TEST_TMPDIR/conf/calify.json" \
    -e "{\"restauracion_isla\": $(cat "$BATS_TEST_TMPDIR/u.json")}"
  : > "$BATS_TEST_TMPDIR/alertas.log"
  RESTAURACION_DIR="$BATS_TEST_TMPDIR/conf" HEFESTO_ESTADO_DIR="$BATS_TEST_TMPDIR/estado" \
    ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh" LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log" LOGGER_BIN=true \
    DOCKER_BIN=false RESPALDO_BIN=false run "$R/files/hefesto-restauracion" probar calify
  [ "$status" -eq 0 ]
  [ "$output" = "RESTAURACION_OMITIDA isla=calify motivo=respaldos_inactivos" ]
}
```

Verificación:
1. Rojo (tests agregados, sin `restauracion.yml` ni el include): `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 3 --rojo 'PATH=/usr/bin:$PATH bats -f "^(tareas|contrato):" tests/restauracion-isla-rol.bats'`
   → falla: 3 `not ok` (los de «tareas» de instalación y retiro); «comodines» y «contrato» ya pasan porque son
   guardas que no dependen de esta tarea.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 3 'PATH=/usr/bin:$PATH bats tests/restauracion-isla-rol.bats'`
   → `1..13`, salida 0.
3. Sin regresión del rol: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 3 'PATH=/usr/bin:$PATH bats tests/respaldos-rol.bats'`
   → `1..45`, salida 0 (~4 min).
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 3 'uvx --from yamllint yamllint -s roles/respaldos'` → salida 0.

Criterios de aceptación:
- El include está en el nivel raíz de `tasks/main.yml`, sin `when`, después de «Retirar los respaldos desactivados».
- Ninguna tarea nueva asigna ni condiciona `respaldos_activo` (lo comprueba el test).
- Commit: `git commit --only -- roles/respaldos/tasks/restauracion.yml roles/respaldos/tasks/main.yml tests/restauracion-isla-rol.bats -m "respaldos: instala la restauración semanal de las islas también con los respaldos apagados"`

## Tarea 4: README, shellcheck del Makefile y test de documentación

Archivos:
- `README.md` (insertar la sección justo antes de `### Respaldos de un servidor dedicado`, hoy línea 748)
- `Makefile` (línea 75: agregar `roles/respaldos/files/hefesto-restauracion` a `SCRIPTS_SH`)
- `tests/restauracion-isla-rol.bats` (agregar al final)

`Makefile:75` queda:

```make
	roles/respaldos/files/respaldo roles/respaldos/files/respaldos-purgar roles/respaldos/files/hefesto-restauracion \
```

Sección del README (texto exacto):

````markdown
### Prueba semanal de restauración de las islas (`hefesto-restauracion`)

Cada isla con `respaldo` declarado tiene `hefesto-restauracion@<slug>.timer` (sábado ~05:30 +2 h,
`respaldos_calendario_restauracion_isla`). Se instala **aunque `respaldos_activo` sea `false`**: en ese caso no
restaura nada y deja `RESTAURACION_OMITIDA motivo=respaldos_inactivos` (encender los respaldos sigue siendo
decisión del dueño). Con los respaldos activos, `hefesto-restauracion probar <slug>`:

1. Corre `respaldo restaurar-prueba isla-<slug> --conservar` (la misma restauración verificada de arriba) en el
   `/var/tmp` privado de la unidad.
2. Por cada dump de la isla levanta `hefesto-restauracion-<slug>-<dump>` en el Docker de root: `--network none`,
   etiqueta `hefesto.restauracion=<slug>`, `--memory` (`respaldos_restauracion_memoria`), `--cpus 1`, sin clave (el contenedor
   no tiene red y se borra). Imagen: `imagen_restauracion` del dump o `respaldos_restauracion_imagenes[<motor>]`;
   tiene que poder leer el dump de producción (pg_restore no lee un dump de un pg_dump más nuevo).
3. Carga el dump por stdin (`pg_restore --no-owner --no-privileges`, o el cliente de MariaDB/MySQL), antes crea los
   `roles_restauracion` del dump (Postgres, `NOLOGIN`), y corre los conteos de `respaldo.conteos`.
4. Borra el contenedor y lo restaurado siempre: al terminar, si algo falla y, si la unidad muere,
   `ExecStopPost=hefesto-restauracion limpiar <slug>` (borra los contenedores con su etiqueta).
5. Escribe `/var/lib/hefesto-estado/<slug>/restauracion.json` (lo lee el tablero):
   `{"fuente":"restauracion","slug","ok","detalle","medido_el"}`, con `detalle` = `RESTAURACION_OK snapshots= dumps=
   conteos= duracion_s=`, `RESTAURACION_FALLO etapa=<config|restaurar|dump|contenedor|arranque|roles|carga|conteo> …`
   o `RESTAURACION_OMITIDA motivo=respaldos_inactivos`. Nunca lleva conteos, consultas, tablas ni secretos.

Un fallo deja `RESPALDO_FALLO repo=isla-<slug> backend=r2 operacion=restauracion_isla etapa=…` (inmediata); si el
que falla es `restaurar-prueba`, la alerta es la suya (`operacion=restaurar`) y no se repite.

Conteos (opcionales; sin ellos igual se carga cada dump):

```yaml
respaldo:
  dumps:
    - {nombre: calify, contenedor: calify-db, motor: postgres, base: sistema, usuario: calify_admin,
       variable_clave: POSTGRES_PASSWORD_FILE,
       imagen_restauracion: "postgres:17-alpine",   # opcional; mejor por digest
       roles_restauracion: [calify_app]}           # opcional; roles que nombran las políticas del dump
  conteos:
    - {dump: calify, tabla: public.usuarios, minimo: 1}
    - {dump: calify, consulta: "SELECT count(*) FROM evaluaciones WHERE cerrada", minimo: 0}
```

Cada conteo nombra un dump de la isla y lleva **o** `tabla` (`tabla` o `esquema.tabla`) **o** `consulta` (una sola
sentencia `SELECT`, sin `;`), y `minimo` (entero ≥ 0). La consulta debe devolver un solo número. A mano:
`sudo systemctl start hefesto-restauracion@<slug>.service` y `cat /var/lib/hefesto-estado/<slug>/restauracion.json`.
````

Agregar al final de `tests/restauracion-isla-rol.bats`:

```bash
@test "documentación: el README describe el timer, el contrato de respaldo.conteos y el estado del tablero" {
  local seccion
  seccion=$(awk '/^### Prueba semanal de restauración de las islas/{s=1; next} s && /^### /{exit} s' "$RAIZ/README.md")
  for t in 'hefesto-restauracion@<slug>.timer' 'RESTAURACION_OMITIDA motivo=respaldos_inactivos' \
    '/var/lib/hefesto-estado/<slug>/restauracion.json' '{dump: calify, tabla: public.usuarios, minimo: 1}' \
    'operacion=restauracion_isla' '--network none' 'ExecStopPost=hefesto-restauracion limpiar <slug>' \
    'respaldo restaurar-prueba isla-<slug> --conservar'; do
    [[ "$seccion" == *"$t"* ]] || { echo "falta en el README: $t"; return 1; }
  done
  grep -qF 'roles/respaldos/files/hefesto-restauracion' "$RAIZ/Makefile"
}
```

Verificación:
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 4 --rojo 'PATH=/usr/bin:$PATH bats -f "^documentación:" tests/restauracion-isla-rol.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 4 'PATH=/usr/bin:$PATH bats -f "^documentación:" tests/restauracion-isla-rol.bats && bats tests/documentacion-desfasada.bats'` → salida 0.
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion 4 'make shellcheck'` → salida 0.

Criterios de aceptación:
- `make shellcheck` incluye el script nuevo y sale 0.
- Commit: `git commit --only -- README.md Makefile tests/restauracion-isla-rol.bats -m "respaldos: documenta la restauración semanal por isla y el contrato de respaldo.conteos"`

## Tarea 5: lint, escáneres y suite del carril

Sin archivos nuevos; corrige lo que salga (solo en archivos de este carril).

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion final 'uvx --from yamllint yamllint -s .'` → salida 0.
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion final 'uvx --from ansible-lint ansible-lint roles/respaldos'` → salida 0 (perfil del repo, `.ansible-lint`).
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion final 'make shellcheck'` → salida 0.
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion final 'make secretos'` → `no leaks found`, salida 0.
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion final 'PATH=/usr/bin:$PATH bats tests/restauracion-isla.bats tests/restauracion-isla-rol.bats tests/respaldos.bats tests/respaldos-rol.bats tests/isla-calify.bats'` → salida 0.
6. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion final 'red-team-fuzzer .'` → salida 0 (salida 1 = hallazgo alto: corregir).
7. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-restauracion final 'universal-pattern-detector --with-semgrep .'` → salida 0 (salida 1 = hallazgo alto: corregir).

Criterios de aceptación: los siete en verde en `verificacion.txt`. Si un escáner marca algo preexistente fuera de los
archivos del carril, no se corrige: se anota en el commit o en el informe con archivo:línea.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-restauracion`. Antes de empezar:
  `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`.
- TDD por tarea: escribe el test, corre el rojo con `verificar.sh … --rojo`, implementa, corre el verde, commitea con
  `git commit --only -- <rutas>`. Nunca `git add -A`, `reset`, `checkout` de archivos ajenos ni push.
- No modifiques `roles/respaldos/files/respaldo`, `Makefile:183-184`, `roles/alertas*`, `group_vars/`, `docs/`, ni
  `respaldos_activo` / `respaldos_restaurar_activo`. No declares conteos de islas reales.
- No toques el arnés de revisión (`~/.claude/skills/**`) ni edites este plan.
- Ningún test llama a restic, docker, psql, mariadb, systemctl ni ansible contra un host real: solo los stubs de
  `tests/stubs/` y `ansible-playbook` en local (`tests/render/`).
- Los bats que renderizan van con `PATH=/usr/bin:$PATH` (pipx roto, ver Diagnóstico). `yamllint` y `ansible-lint`
  por `uvx`. No reinstales pipx.
- El constructor ya corre dentro de `~/bin/carga-segura`: no lo anides en los comandos de verificación.
- Si un comando de verificación no se puede ejecutar por el entorno (no por el código), regístralo igual con
  `verificar.sh` y explica la causa en el commit; no lo saltes en silencio.
- Mensajes de commit en español, sin atribución a IA.

## Fuera de alcance

- Encender `respaldos_activo` o `respaldos_restaurar_activo` (decisión del dueño).
- Declarar `respaldo.conteos` o `roles_restauracion` de portal, control o calify (lo hace el dueño con sus tablas).
- `schemas/isla-v1.schema.json` y la migración a `islas/*.yml` (carril `desplegar-comando`; debe aceptar los campos
  del contrato de arriba).
- El tablero que lee `restauracion.json` (carril `desplegar-tablero-costo`).
- Fijar por digest las imágenes de restauración por omisión (no se inventan digests; queda como recomendación al dueño).
- Reescribir `respaldo restaurar-prueba`, el drill de `roles/hefesto-portal/tasks/restaurar-drill.yml` o el timer
  mensual `respaldo-restaurar@`.
- `make apply`, `make check` o cualquier ejecución contra Contabo.

PLAN_LISTO
