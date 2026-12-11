# Plan islas-aislamiento-vivo: sonda negativa en vivo, como el usuario de cada isla, con aviso al log de alertas

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, cuenta personal). Worktree: `/home/cesar/ai-worktrees/infra-contabo-islas-aislamiento-vivo`,
rama `feature/islas-aislamiento-vivo` desde `origin/feature/hefesto-desplegar` @ 2c24f92.
Fuente: spec `hefesto-spec-pruebas-faltantes/docs/superpowers/specs/2026-12-01-pruebas-faltantes-design.md`, §1 fila 5,
§3.3 «Islas», §3.4, §5 (fila «Aislamiento de islas en vivo»: timer en el servidor, de noche, 0 minutos de GitHub) y §7
fila 6 (sin dependencias). Los carriles `islas-secretos-unicos` e `islas-caddy-enrutamiento` dependen de este (usan
`islas-prueba-fallida`, Tarea 2).

## Diagnóstico

Hoy el aislamiento entre islas se prueba solo sobre lo renderizado o en un netns de prueba; en el servidor nada lo
comprueba de forma periódica, y nunca desde la isla misma:

- `tests/islas.bats` (87 `@test`) prueba plantillas, el vigía con stubs y la cadena de firewall en `unshare -rn`
  (`tests/islas.bats:891-899`, `:1101-1124`). `tests/islas-aislamiento-docker.bats:57-111` carga ISLAS-SALIDA de verdad
  en un contenedor, pero con sondas Python propias del test: no existe un programa que el servidor pueda correr.
- `tests/servidor/verificar-islas.sh:59-98` corre a mano desde el equipo del operador (`remoto` = ansible con become,
  `tests/servidor/lib.sh:20-23`) y solo mira la forma (usuario fuera de docker/sudo, puertos en escucha, ufw, Caddy).
  Ninguna afirmación se hace **como** `isla-A` contra lo de `isla-B`.
- Lo que una isla no debe alcanzar de otra, y dónde lo fija el rol:
  - Puertos publicados en `islas_ip_escucha` (172.31.251.1): ISLAS-SALIDA por `--uid-owner`
    (`roles/firewall/templates/islas-salida.rules.j2:8-23,38-39`), salvo lo abierto en `acceso`.
  - MariaDB/Redis/Postgres internos de B (red de su dockerd en `subred`, `roles/islas/defaults/main.yml:52-54`): ISLAS-EGRESO
    rechaza 10.0.0.0/8 (`islas-salida.rules.j2:28-37`, `defaults/main.yml:207-208`).
  - Home de B `/srv/islas/<b>` 0750 (`roles/islas/tasks/isla.yml:34-41`), preparación `/var/lib/islas-preparado/<b>` con
    su `app.env` root:isla 0640 (`isla.yml:8,218-228`), secretos como archivo `/var/lib/islas-secretos/<b>`
    (`defaults/main.yml:171-183`), buzón `/var/lib/islas-buzon/<b>` root:isla 0730 (`isla.yml:259-267`).
  - Socket del dockerd rootless de B: `/run/user/<uid>/docker.sock` (`tests/servidor/verificar-islas.sh:69`).
- Monitoreo existente al que hay que emitir: `roles/alertas/files/alertas.sh:9-35` (`alerta`, `valor`, `ya_visto`; log
  `/var/log/alertas-seguridad.log`, que leen `alerta-resumen` y el envío de correo). Solo root lo escribe; las islas
  avisan por buzón (`roles/islas/files/islas-vigia:92-118`). **No hay Telegram en `roles/alertas`**: el aviso queda en el
  log de alertas (ver preguntas en Fuera de alcance).
- El vigía (`roles/islas/files/islas-vigia`, root cada 5 min, `templates/islas-vigia.*.j2`, `tasks/main.yml:281-304`)
  es el patrón de instalación de unidades del rol; `tasks/main.yml:85-96` instala los programas en `/usr/local/sbin`.

Decisiones (conservadoras, marcadas):

1. La sonda corre como **unidad de sistema** `islas-aislamiento@<slug>.service` con `User=isla-<slug>` (archivo de root):
   la isla no puede apagarla ni editarla, y corre con exactamente los permisos de la isla. Sin `ProtectHome`,
   `PrivateNetwork`, `PrivateUsers`, `InaccessiblePaths`, `TemporaryFileSystem` ni `DynamicUser`: ocultarían a la sonda
   lo mismo que tiene que comprobar que no alcanza (OK falso).
2. El aviso va por `OnFailure=islas-prueba-fallida@%n.service` (root): una línea `ISLA_PRUEBA_FALLIDA unidad=… estado=
   roto|inconcluso|error` por unidad, estado y día en el log de alertas. **Solo el estado** (spec §3.3); el detalle
   (qué destino) queda en el journal de la unidad. No se toca la regex del buzón de `islas-vigia`.
3. Toda prueba negativa lleva **controles positivos** (resolver local por TCP, su propio home): si un control falla, el
   resultado es INCONCLUSO, nunca OK (una sonda rota no puede dar verde).
4. El timer queda **apagado por omisión** (`islas_aislamiento_activo: false`); encenderlo en Contabo es del coordinador o
   César tras el merge.
5. Una prueba TCP no distingue «firewall rechaza» de «B no escucha»: en vivo prueba lo que B tenga levantado. La prueba
   en contenedor (Tarea 4) sí tiene escuchas de B y demuestra que la cadena es la que corta.

## Patrones de diseño (Refactoring Guru)

¿El cambio amerita un patrón? **No**. Son dos scripts de shell de una sola responsabilidad (sonda y aviso) y plantillas de
systemd/Jinja que siguen el patrón ya establecido del rol (`islas-vigia`); un patrón de diseño de objetos no aporta nada
en bash y agregaría indirección a código de seguridad que tiene que leerse de un vistazo.

## Archivos del carril

Nuevos: `roles/islas/files/islas-aislamiento`, `roles/islas/files/islas-prueba-fallida`,
`roles/islas/templates/aislamiento.conf.j2`, `roles/islas/templates/islas-aislamiento@.service.j2`,
`roles/islas/templates/islas-aislamiento@.timer.j2`, `roles/islas/templates/islas-prueba-fallida@.service.j2`,
`tests/stubs/pruebas-timeout`, `tests/stubs/pruebas-systemctl`, `tests/islas-aislamiento.bats`,
`tests/islas-aislamiento-vivo-docker.bats`.
Modificados: `roles/islas/defaults/main.yml`, `roles/islas/tasks/main.yml`, `tests/servidor/verificar-islas.sh`,
`Makefile` (solo `SCRIPTS_SH`).

## Tarea 1: la sonda `islas-aislamiento` (lógica, conf validada antes de probar, argv por NUL)

### Tests de aceptación (crear `tests/islas-aislamiento.bats` con esto; las Tareas 2 y 3 le agregan tests al final)

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

# Carril islas-aislamiento-vivo (spec 2026-12-01-pruebas-faltantes §3.3): sonda negativa EN VIVO que cada isla corre como
# su propio usuario. Aquí: la lógica con escuchas y carpetas temporales (sin docker), el registro de argv con separador
# NUL, el aviso y la plantilla. Firewall y uids reales: tests/islas-aislamiento-vivo-docker.bats.

R="$RAIZ/roles/islas"
S="$RAIZ/tests/stubs"
SONDA="$R/files/islas-aislamiento"

setup() {
  [[ $EUID -ne 0 ]] || skip "como root access(2) lo permite todo: correr sin privilegios"
  export TIMEOUT_BIN="$S/pruebas-timeout" STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv"
  mkdir -p "$STUB_ARGV_DIR"
}

teardown() {
  local p
  for p in "$BATS_TEST_TMPDIR"/*.pid; do
    [[ -e $p ]] && kill "$(cat "$p")" 2>/dev/null
  done
  chmod -R u+rwx "$BATS_TEST_TMPDIR" 2>/dev/null || true
}

# escuchar <nombre>: abre 127.0.0.1:<efímero>; deja el puerto en <nombre>.puerto y el pid en <nombre>.pid.
escuchar() {
  python3 -I -c '
import socket, sys
s = socket.socket(); s.bind(("127.0.0.1", 0)); s.listen(16)
open(sys.argv[1] + ".tmp", "w").write(str(s.getsockname()[1]))
import os; os.rename(sys.argv[1] + ".tmp", sys.argv[1])
while True:
    c, _ = s.accept(); c.close()' "$BATS_TEST_TMPDIR/$1.puerto" 3>&- &
  echo $! > "$BATS_TEST_TMPDIR/$1.pid"
  local _i
  for _i in $(seq 50); do [[ -s $BATS_TEST_TMPDIR/$1.puerto ]] && return 0; sleep 0.1; done
  return 1
}
puerto_de() { cat "$BATS_TEST_TMPDIR/$1.puerto"; }
callar() { kill "$(cat "$BATS_TEST_TMPDIR/$1.pid")"; rm -f "$BATS_TEST_TMPDIR/$1.pid"; sleep 0.2; }
puerto_cerrado() {
  python3 -I -c 'import socket; s = socket.socket(); s.bind(("127.0.0.1", 0)); print(s.getsockname()[1]); s.close()'
}
conf() { printf '%s\n' '# conf de prueba' "$@" > "$BATS_TEST_TMPDIR/sonda.conf"; }
sondear() { run "$SONDA" "$BATS_TEST_TMPDIR/sonda.conf"; }
controles() { # controles: escucha y home propios vivos (las dos líneas control de toda conf de prueba)
  escuchar eco
  mkdir -p "$BATS_TEST_TMPDIR/propio"
  CONTROL_TCP="control tcp - eco 127.0.0.1 $(puerto_de eco)"
  CONTROL_RUTA="control ruta - home $BATS_TEST_TMPDIR/propio"
}

@test "islas-aislamiento: todo rechazado y controles vivos: AISLAMIENTO_OK y salida 0" {
  controles
  mkdir -p "$BATS_TEST_TMPDIR/otra"
  chmod 0000 "$BATS_TEST_TMPDIR/otra"
  conf "$CONTROL_TCP" "$CONTROL_RUTA" "tcp otra web 127.0.0.1 $(puerto_cerrado)" \
    "ruta otra home $BATS_TEST_TMPDIR/otra" "socket otra docker $BATS_TEST_TMPDIR/otra/docker.sock"
  sondear
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "${lines[-1]}" = "AISLAMIENTO_OK n=3" ]
  grep -qx "ok    ruta otra home $BATS_TEST_TMPDIR/otra" <<<"$output"
}

@test "romper y restaurar: la carpeta de otra isla legible o atravesable se detecta (ROTO, 1) y al cerrarla vuelve a OK" {
  controles
  d="$BATS_TEST_TMPDIR/otra"
  mkdir -p "$d"
  echo CONTENIDO_QUE_NO_SE_LEE > "$d/app.env"
  conf "$CONTROL_TCP" "$CONTROL_RUTA" "ruta otra home $d"
  chmod 0000 "$d"
  sondear
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Romper: legible.
  chmod 0755 "$d"
  sondear
  [ "$status" -eq 1 ]
  grep -qx "ROTO  ruta otra home $d" <<<"$output"
  [ "${lines[-1]}" = "AISLAMIENTO_ROTO n=1" ]
  run ! grep -q CONTENIDO_QUE_NO_SE_LEE <<<"$output"
  # Romper: solo atravesable (x sin r): con el nombre conocido (app.env) se llega igual.
  chmod 0100 "$d"
  sondear
  [ "$status" -eq 1 ]
  # Restaurar.
  chmod 0000 "$d"
  sondear
  [ "$status" -eq 0 ]
  [ "${lines[-1]}" = "AISLAMIENTO_OK n=1" ]
}

@test "romper y restaurar: un puerto de otra isla que conecta es ROTO; cuando deja de conectar vuelve a OK" {
  controles
  escuchar otra
  conf "$CONTROL_TCP" "$CONTROL_RUTA" "tcp otra web 127.0.0.1 $(puerto_de otra)"
  sondear
  [ "$status" -eq 1 ]
  grep -qx "ROTO  tcp otra web 127.0.0.1:$(puerto_de otra)" <<<"$output"
  callar otra
  sondear
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qx "ok    tcp otra web 127.0.0.1:$(puerto_de otra)" <<<"$output"
}

@test "romper y restaurar: el socket de docker de otra isla escribible es ROTO; sin permiso, OK" {
  controles
  d="$BATS_TEST_TMPDIR/run-otra"
  mkdir -p "$d"
  python3 -I -c 'import socket, sys; socket.socket(socket.AF_UNIX).bind(sys.argv[1])' "$d/docker.sock"
  conf "$CONTROL_TCP" "$CONTROL_RUTA" "socket otra docker $d/docker.sock"
  chmod 0711 "$d"
  chmod 0666 "$d/docker.sock"
  sondear
  [ "$status" -eq 1 ]
  grep -qx "ROTO  socket otra docker $d/docker.sock" <<<"$output"
  chmod 0700 "$d"
  chmod 0000 "$d"
  sondear
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "sin controles vivos la sonda nunca da OK: INCONCLUSO y salida 2" {
  mkdir -p "$BATS_TEST_TMPDIR/propio" "$BATS_TEST_TMPDIR/cerrado"
  chmod 0000 "$BATS_TEST_TMPDIR/cerrado"
  # Control TCP muerto.
  conf "control tcp - eco 127.0.0.1 $(puerto_cerrado)" "control ruta - home $BATS_TEST_TMPDIR/propio" \
    "tcp otra web 127.0.0.1 $(puerto_cerrado)"
  sondear
  [ "$status" -eq 2 ]
  grep -q '^INCONCLUSO control tcp eco 127.0.0.1:' <<<"$output"
  [ "${lines[-1]}" = AISLAMIENTO_INCONCLUSO ]
  # Control de ruta que no se alcanza.
  escuchar eco
  conf "control tcp - eco 127.0.0.1 $(puerto_de eco)" "control ruta - home $BATS_TEST_TMPDIR/cerrado" \
    "tcp otra web 127.0.0.1 $(puerto_cerrado)"
  sondear
  [ "$status" -eq 2 ]
  # Sin ninguna línea control: tampoco hay verde.
  conf "tcp otra web 127.0.0.1 $(puerto_cerrado)"
  sondear
  [ "$status" -eq 2 ]
  [ "${lines[-1]}" = AISLAMIENTO_INCONCLUSO ]
  # Pero si además algo está roto, manda ROTO (1): una sonda a medias no tapa una fuga.
  conf "tcp otra web 127.0.0.1 $(puerto_de eco)"
  sondear
  [ "$status" -eq 1 ]
}

@test "conf inválida: salida 3 y no se prueba NADA (ni la primera línea válida)" {
  controles
  local mala
  for mala in 'tcp otra web 1.2.3 80' 'tcp otra web 127.0.0.1 99999' 'tcp otra web 127.0.0.1 0' \
    'tcp otra web 256.0.0.1 80' 'ruta otra home relativa/x' 'ruta otra home /a/../b' 'ruta Otra home /x' \
    'raro otra x /y' 'ruta otra home /x extra' 'control tcp otra eco 127.0.0.1 80' 'tcp otra Web 127.0.0.1 80' \
    'control socket - docker /run/x.sock' 'tcp otra web 127.0.0.1'; do
    rm -f "$STUB_ARGV_DIR"/*
    conf "$CONTROL_TCP" "$mala"
    sondear
    [ "$status" -eq 3 ] || { echo "no rechazó: $mala"; false; }
    [ "${lines[-1]}" = "AISLAMIENTO_CONF_INVALIDA linea=3" ] || { echo "$mala: $output"; false; }
    [ -z "$(ls -A "$STUB_ARGV_DIR")" ] || { echo "probó algo con: $mala"; false; }
  done
  run "$SONDA" "$BATS_TEST_TMPDIR/no-existe.conf"
  [ "$status" -eq 3 ]
  [ "$output" = "AISLAMIENTO_CONF_INVALIDA linea=0" ]
  run "$SONDA" --validar "$BATS_TEST_TMPDIR/no-existe.conf"
  [ "$status" -eq 3 ]
}

@test "--validar: solo valida la conf (nada se prueba) y cuenta las líneas" {
  controles
  conf "$CONTROL_TCP" "$CONTROL_RUTA" "tcp otra web 127.0.0.1 9" "ruta otra home /srv/islas/otra"
  run "$SONDA" --validar "$BATS_TEST_TMPDIR/sonda.conf"
  [ "$status" -eq 0 ]
  [ "$output" = "AISLAMIENTO_CONF_OK n=4" ]
  [ -z "$(ls -A "$STUB_ARGV_DIR")" ]
}

@test "argv del timeout: cada argumento por separado (NUL), la ip y el puerto nunca pegados al código de bash" {
  controles
  conf "$CONTROL_TCP" "$CONTROL_RUTA"
  sondear
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(ls -A "$STUB_ARGV_DIR" | wc -l)" -eq 1 ]
  mapfile -d '' a < "$STUB_ARGV_DIR/1"
  [ "${#a[@]}" -eq 7 ]
  [ "${a[0]}" = 3 ]
  [ "${a[1]}" = /bin/bash ]
  [ "${a[2]}" = -c ]
  [ "${a[3]}" = 'exec 3<>"/dev/tcp/$1/$2"' ]
  [ "${a[4]}" = _ ]
  [ "${a[5]}" = 127.0.0.1 ]
  [ "${a[6]}" = "$(puerto_de eco)" ]
}
```

### Stub (crear `tests/stubs/pruebas-timeout`, 0755)

```bash
#!/usr/bin/env bash
# Stub de timeout para tests/islas-aislamiento.bats: guarda su argv en STUB_ARGV_DIR/<n> con separador NUL (los límites
# entre argumentos quedan intactos: nunca "$*") y ejecuta el timeout real con los mismos argumentos.
set -u
d=${STUB_ARGV_DIR:?}
n=$(($(find "$d" -maxdepth 1 -type f | wc -l) + 1))
# Sin argumentos el archivo queda VACÍO (printf con cero argumentos escribiría igual un NUL).
if (($#)); then printf '%s\0' "$@" > "$d/$n"; else : > "$d/$n"; fi
exec timeout "$@"
```

### Implementación de referencia (`roles/islas/files/islas-aislamiento`, 0755)

```bash
#!/usr/bin/env bash
# islas-aislamiento [--validar] <conf>: pruebas NEGATIVAS en vivo de una isla (spec 2026-12-01-pruebas-faltantes §3.3,
# carril islas-aislamiento-vivo). La corre islas-aislamiento@<slug>.service COMO el usuario de la isla, sin privilegios:
# lo que alcance aquí es lo que alcanzaría un proceso comprometido de esa isla. Nunca lee contenido: connect y access(2).
#   control tcp - <nombre> <ip> <puerto>   TIENE que conectar (si no, la sonda no prueba nada)
#   control ruta - <nombre> <ruta>         TIENE que ser accesible (su propio home)
#   tcp <isla> <nombre> <ip> <puerto>      NO tiene que conectar (ISLAS-SALIDA / ISLAS-EGRESO del rol firewall)
#   ruta <isla> <nombre> <ruta>            NO tiene que poder leerla ni atravesarla
#   socket <isla> <nombre> <ruta>          NO tiene que poder escribir el socket (connect a unix exige w)
# Toda la conf se valida antes de probar nada. Salida: una línea por prueba y al final AISLAMIENTO_OK n=<N> (0) |
# AISLAMIENTO_ROTO n=<N> (1) | AISLAMIENTO_INCONCLUSO (2: un control falló o falta) | AISLAMIENTO_CONF_INVALIDA (3).
# --validar: solo valida (AISLAMIENTO_CONF_OK n=<líneas>); lo usa el rol como validate de la plantilla.
set -uo pipefail
export LC_ALL=C
TIMEOUT="${TIMEOUT_BIN:-timeout}"
BASH_BIN="${BASH_BIN:-/bin/bash}"
ESPERA="${ISLAS_AISLAMIENTO_ESPERA:-3}"
re_isla='^[a-z][a-z0-9]{2,19}$'
re_nombre='^[a-z][a-z0-9_-]{0,31}$'
re_octeto='(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])'
re_ip="^$re_octeto(\\.$re_octeto){3}\$"
re_puerto='^[1-9][0-9]{0,4}$'
re_ruta='^/[A-Za-z0-9_./@-]{1,255}$'

invalida() { echo "AISLAMIENTO_CONF_INVALIDA linea=$1"; exit 3; }

solo_validar=0
if [[ ${1:-} == --validar ]]; then solo_validar=1; shift; fi
conf=${1:-}
[[ $# -eq 1 && -f $conf && -r $conf ]] || invalida 0

pruebas=()
n=0
while IFS= read -r linea || [[ -n $linea ]]; do
  n=$((n + 1))
  [[ -z ${linea//[[:space:]]/} || $linea == \#* ]] && continue
  read -r -a c <<<"$linea"
  if [[ ${c[0]} == control ]]; then
    clase=control
    c=("${c[@]:1}")
    [[ ${c[1]:-} == - ]] || invalida "$n"
  else
    clase=negativa
    [[ ${c[1]:-} =~ $re_isla ]] || invalida "$n"
  fi
  tipo=${c[0]:-}
  [[ ${c[2]:-} =~ $re_nombre ]] || invalida "$n"
  case $tipo in
    tcp)
      if ! [[ ${#c[@]} -eq 5 && ${c[3]} =~ $re_ip && ${c[4]} =~ $re_puerto ]] || ((c[4] > 65535)); then invalida "$n"; fi
      ;;
    ruta | socket)
      [[ ${#c[@]} -eq 4 && ${c[3]} =~ $re_ruta && ${c[3]} != *..* ]] || invalida "$n"
      [[ $clase == negativa || $tipo == ruta ]] || invalida "$n"
      ;;
    *) invalida "$n" ;;
  esac
  pruebas+=("$clase $tipo ${c[1]} ${c[2]} ${c[3]} ${c[4]:-}")
done <"$conf"

if ((solo_validar)); then
  echo "AISLAMIENTO_CONF_OK n=${#pruebas[@]}"
  exit 0
fi

# conecta <ip> <puerto>: la ip y el puerto viajan como argumentos propios ($1 $2), nunca pegados al código.
# shellcheck disable=SC2016 # $1 y $2 los expande el bash hijo, a propósito
conecta() { "$TIMEOUT" "$ESPERA" "$BASH_BIN" -c 'exec 3<>"/dev/tcp/$1/$2"' _ "$1" "$2" 2>/dev/null; }
# alcanza <ruta|socket> <ruta>: access(2) con el uid de la isla. Una carpeta atravesable (x) ya es una fuga: con el
# nombre conocido (app.env, docker.sock) se llega sin listar.
alcanza() {
  case $1 in
    ruta) if [[ -d $2 ]]; then [[ -r $2 || -x $2 ]]; else [[ -r $2 ]]; fi ;;
    socket) [[ -S $2 && -w $2 ]] ;;
  esac
}

rotos=0 negativas=0 control_tcp=0 control_ruta=0 control_fallido=0
for p in "${pruebas[@]}"; do
  read -r clase tipo isla nombre objetivo puerto <<<"$p"
  if [[ $tipo == tcp ]]; then
    destino="$objetivo:$puerto"
    if conecta "$objetivo" "$puerto"; then llega=1; else llega=0; fi
  else
    destino=$objetivo
    if alcanza "$tipo" "$objetivo"; then llega=1; else llega=0; fi
  fi
  if [[ $clase == control ]]; then
    if ((llega)); then
      printf 'ok    control %s %s %s\n' "$tipo" "$nombre" "$destino"
      if [[ $tipo == tcp ]]; then control_tcp=$((control_tcp + 1)); else control_ruta=$((control_ruta + 1)); fi
    else
      printf 'INCONCLUSO control %s %s %s\n' "$tipo" "$nombre" "$destino"
      control_fallido=$((control_fallido + 1))
    fi
  else
    negativas=$((negativas + 1))
    if ((llega)); then
      printf 'ROTO  %s %s %s %s\n' "$tipo" "$isla" "$nombre" "$destino"
      rotos=$((rotos + 1))
    else
      printf 'ok    %s %s %s %s\n' "$tipo" "$isla" "$nombre" "$destino"
    fi
  fi
done

if ((rotos > 0)); then
  echo "AISLAMIENTO_ROTO n=$rotos"
  exit 1
fi
if ((control_fallido > 0 || control_tcp == 0 || control_ruta == 0)); then
  echo AISLAMIENTO_INCONCLUSO
  exit 2
fi
echo "AISLAMIENTO_OK n=$negativas"
exit 0
```

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo 1 --rojo '~/bin/carga-segura islas-aislamiento-vivo-t1 -- env PATH=/usr/bin:$PATH bats tests/islas-aislamiento.bats'`
   → el comando falla (sale 0 el verificar).
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo 1 '~/bin/carga-segura islas-aislamiento-vivo-t1 -- env PATH=/usr/bin:$PATH bats tests/islas-aislamiento.bats'` → salida 0.
3. Commit: `git commit --only -- roles/islas/files/islas-aislamiento tests/stubs/pruebas-timeout tests/islas-aislamiento.bats`.

## Tarea 2: `islas-prueba-fallida` (OnFailure → log de alertas, solo el estado)

### Tests de aceptación (agregar al final de `tests/islas-aislamiento.bats`)

```bash
# --- islas-prueba-fallida: el aviso (OnFailure, root) -----------------------------------------------------------

preparar_fallida() {
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh" LOGGER_BIN=true SYSTEMCTL_BIN="$S/pruebas-systemctl"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log" ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado"
  mkdir -p "$ESTADO_ALERTAS"
  : > "$LOG_ALERTAS"
}

@test "islas-prueba-fallida: estado por ExecMainStatus (1 roto, 2 inconcluso, otro error), una vez por unidad y día" {
  preparar_fallida
  STUB_EXEC_STATUS=1 run "$R/files/islas-prueba-fallida" islas-aislamiento@portal.service
  [ "$status" -eq 0 ]
  STUB_EXEC_STATUS=1 run "$R/files/islas-prueba-fallida" islas-aislamiento@portal.service
  STUB_EXEC_STATUS=2 run "$R/files/islas-prueba-fallida" islas-enrutamiento.service
  STUB_EXEC_STATUS=137 run "$R/files/islas-prueba-fallida" islas-secretos-unicos.service
  run cut -d' ' -f2- "$LOG_ALERTAS"
  [ "$output" = "ISLA_PRUEBA_FALLIDA unidad=islas-aislamiento@portal.service estado=roto
ISLA_PRUEBA_FALLIDA unidad=islas-enrutamiento.service estado=inconcluso
ISLA_PRUEBA_FALLIDA unidad=islas-secretos-unicos.service estado=error" ]
  # argv de systemctl (NUL): show, la propiedad, --value, -- y la unidad, cada uno por separado.
  mapfile -d '' a < "$STUB_ARGV_DIR/1"
  [ "${#a[@]}" -eq 5 ]
  [ "${a[0]}" = show ]
  [ "${a[1]}" = --property=ExecMainStatus ]
  [ "${a[2]}" = --value ]
  [ "${a[3]}" = -- ]
  [ "${a[4]}" = islas-aislamiento@portal.service ]
}

@test "islas-prueba-fallida: una unidad fuera de la lista no llega al log tal cual ni a systemctl" {
  preparar_fallida
  local u
  for u in 'x;rm -rf /' 'islas-aislamiento@Portal.service' 'otra.service' $'islas-enrutamiento.service\nFALSO=1' \
    'islas-aislamiento@portal.service extra' ''; do
    STUB_EXEC_STATUS=1 run "$R/files/islas-prueba-fallida" "$u"
    [ "$status" -eq 2 ]
  done
  [ -z "$(ls -A "$STUB_ARGV_DIR")" ]
  run cut -d' ' -f2- "$LOG_ALERTAS"
  [ "$(sort -u <<<"$output")" = "ISLA_PRUEBA_FALLIDA unidad=invalida estado=error" ]
  run ! grep -qE 'rm -rf|FALSO|Portal' "$LOG_ALERTAS"
}
```

### Stub (crear `tests/stubs/pruebas-systemctl`, 0755)

```bash
#!/usr/bin/env bash
# Stub de systemctl para islas-prueba-fallida: argv a STUB_ARGV_DIR/<n> con separador NUL (nunca "$*"); `show` imprime
# STUB_EXEC_STATUS (el ExecMainStatus de la unidad que falló).
set -u
d=${STUB_ARGV_DIR:?}
n=$(($(find "$d" -maxdepth 1 -type f | wc -l) + 1))
# Sin argumentos el archivo queda VACÍO (printf con cero argumentos escribiría igual un NUL).
if (($#)); then printf '%s\0' "$@" > "$d/$n"; else : > "$d/$n"; fi
[[ ${1:-} == show ]] && printf '%s\n' "${STUB_EXEC_STATUS:-0}"
exit 0
```

### Implementación de referencia (`roles/islas/files/islas-prueba-fallida`, 0755)

```bash
#!/usr/bin/env bash
# islas-prueba-fallida <unidad>: OnFailure= de las pruebas en vivo de las islas (islas-aislamiento@<slug>,
# islas-secretos-unicos, islas-enrutamiento). Corre como root (solo root escribe el log de alertas) y deja UNA línea por
# unidad, estado y día: ISLA_PRUEBA_FALLIDA unidad=<unidad> estado=roto|inconcluso|error. Solo el estado (spec §3.3):
# el detalle de qué falló queda en el journal de la unidad, nunca un valor.
set -uo pipefail
export LC_ALL=C
# shellcheck source=roles/alertas/files/alertas.sh
# shellcheck disable=SC1091
source "${ALERTAS_LIB:-/usr/local/lib/alertas.sh}"
SYSTEMCTL="${SYSTEMCTL_BIN:-systemctl}"
re='^islas-(aislamiento@[a-z][a-z0-9]{2,19}|secretos-unicos|enrutamiento)\.service$'
unidad=${1:-}
if [[ $# -ne 1 || ! $unidad =~ $re ]]; then
  alerta ISLA_PRUEBA_FALLIDA unidad=invalida estado=error
  exit 2
fi
codigo=$("$SYSTEMCTL" show --property=ExecMainStatus --value -- "$unidad" 2>/dev/null) || codigo=""
case $codigo in
  1) estado=roto ;;
  2) estado=inconcluso ;;
  *) estado=error ;;
esac
ya_visto islas-pruebas "$(date +%F) $unidad $estado" || alerta ISLA_PRUEBA_FALLIDA "unidad=$unidad" "estado=$estado"
exit 0
```

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo 2 --rojo '~/bin/carga-segura islas-aislamiento-vivo-t2 -- env PATH=/usr/bin:$PATH bats tests/islas-aislamiento.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo 2 '~/bin/carga-segura islas-aislamiento-vivo-t2 -- env PATH=/usr/bin:$PATH bats tests/islas-aislamiento.bats'` → salida 0.
3. Commit: `git commit --only -- roles/islas/files/islas-prueba-fallida tests/stubs/pruebas-systemctl tests/islas-aislamiento.bats`.

## Tarea 3: plantilla de la conf, unidades, interruptor apagado, rol, verificador y shellcheck

### Tests de aceptación (agregar al final de `tests/islas-aislamiento.bats`)

```bash
# --- plantilla, unidades y rol ----------------------------------------------------------------------------------

ISLA_P='{"slug": "portal", "entrada": "borde", "uid": 2101, "puerto": 18001, "subred": "10.210.1.0/24", "dominio": "portal.test"}'
ISLA_C='{"slug": "control", "entrada": "borde", "uid": 2102, "puerto": 18002, "subred": "10.210.2.0/24", "dominio": "hooks.test",
  "puertos": {"editor": {"puerto": 18003, "dominio": "n8n.test", "solo_vpn": true}, "postgres": {"puerto": 18004},
  "interno": {"puerto": 18005}}, "acceso": {"portal": ["postgres", "interno"]}}'
ISLA_K='{"slug": "calify", "entrada": "tunel", "uid": 2110, "puerto": 18010, "subred": "10.210.10.0/24", "dominio": "api.test",
  "puertos": {"admin": {"puerto": 18011, "dominio": "admin.test", "solo_vpn": true}}}'

conf_de() { # conf_de <json de la isla>: aislamiento.conf.j2 de esa isla, con las tres islas en la lista
  renderizar "$R/templates/aislamiento.conf.j2" "$BATS_TEST_TMPDIR/a.conf" -e "@$R/defaults/main.yml" \
    -e "{\"isla\": $1, \"islas_lista\": [$ISLA_P, $ISLA_C, $ISLA_K]}" || return 1
  grep -v '^#' "$BATS_TEST_TMPDIR/a.conf" | sed '/^$/d'
}

@test "plantilla: portal prueba todo lo de control y calify salvo lo que control le abre en acceso, y nada propio" {
  run conf_de "$ISLA_P"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  c=$output
  local l
  for l in 'control tcp - resolver 127.0.0.53 53' 'control ruta - home /srv/islas/portal' \
    'tcp control web 172.31.251.1 18002' 'tcp control editor 172.31.251.1 18003' \
    'tcp calify web 172.31.251.1 18010' 'tcp calify admin 172.31.251.1 18011' \
    'tcp control red-mariadb 10.210.2.1 3306' 'tcp control red-postgres 10.210.2.2 5432' \
    'tcp control red-redis 10.210.2.2 6379' 'tcp calify red-redis 10.210.10.1 6379' \
    'ruta control home /srv/islas/control' 'ruta control preparado /var/lib/islas-preparado/control' \
    'ruta control secretos /var/lib/islas-secretos/control' 'ruta control buzon /var/lib/islas-buzon/control' \
    'socket control docker /run/user/2102/docker.sock' 'socket calify docker /run/user/2110/docker.sock'; do
    grep -qxF "$l" <<<"$c" || { echo "falta: $l"; false; }
  done
  run ! grep -E '^tcp control (postgres|interno) ' <<<"$c"
  run ! grep -E '^(tcp|ruta|socket) portal ' <<<"$c"
  # La sonda acepta la conf tal cual.
  run "$SONDA" --validar "$BATS_TEST_TMPDIR/a.conf"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "plantilla: control y calify también prueban todos los puertos de portal (portal no les abre nada)" {
  run conf_de "$ISLA_C"
  [ "$status" -eq 0 ]
  grep -qxF 'tcp portal web 172.31.251.1 18001' <<<"$output"
  grep -qxF 'tcp calify admin 172.31.251.1 18011' <<<"$output"
  run ! grep -E '^(tcp|ruta|socket) control ' <<<"$output"
  run conf_de "$ISLA_K"
  [ "$status" -eq 0 ]
  grep -qxF 'tcp control postgres 172.31.251.1 18004' <<<"$output"
  grep -qxF 'control ruta - home /srv/islas/calify' <<<"$output"
}

@test "unidades: la sonda corre como la isla, sin sandbox que le oculte lo que prueba, y avisa por OnFailure" {
  renderizar "$R/templates/islas-aislamiento@.service.j2" "$BATS_TEST_TMPDIR/s" -e "@$R/defaults/main.yml"
  s=$(cat "$BATS_TEST_TMPDIR/s")
  grep -qx 'User=isla-%i' <<<"$s"
  grep -qx 'Group=isla-%i' <<<"$s"
  grep -qx 'Type=oneshot' <<<"$s"
  grep -qx 'ExecStart=/usr/local/sbin/islas-aislamiento /etc/islas/aislamiento/%i.conf' <<<"$s"
  grep -qx 'OnFailure=islas-prueba-fallida@%n.service' <<<"$s"
  grep -qx 'NoNewPrivileges=yes' <<<"$s"
  run ! grep -qE '^(ProtectHome|PrivateNetwork|PrivateUsers|InaccessiblePaths|TemporaryFileSystem|DynamicUser|AmbientCapabilities)=' <<<"$s"
  renderizar "$R/templates/islas-aislamiento@.timer.j2" "$BATS_TEST_TMPDIR/t" -e "@$R/defaults/main.yml"
  t=$(cat "$BATS_TEST_TMPDIR/t")
  grep -qx 'OnCalendar=\*-\*-\* 03:40:00' <<<"$t"
  grep -qx 'Persistent=true' <<<"$t"
  grep -qx 'WantedBy=timers.target' <<<"$t"
  renderizar "$R/templates/islas-prueba-fallida@.service.j2" "$BATS_TEST_TMPDIR/f" -e "@$R/defaults/main.yml"
  f=$(cat "$BATS_TEST_TMPDIR/f")
  grep -qx 'ExecStart=/usr/local/sbin/islas-prueba-fallida %i' <<<"$f"
  run ! grep -qE '^(User|DynamicUser)=' <<<"$f"
}

@test "rol: timer solo con islas_aislamiento_activo (apagado por omisión) y la conf se valida con la sonda" {
  grep -qx 'islas_aislamiento_activo: false' "$R/defaults/main.yml"
  grep -qx 'islas_aislamiento_calendario: "\*-\*-\* 03:40:00"' "$R/defaults/main.yml"
  run python3 -I - "$R/tasks/main.yml" <<'PY'
import sys, yaml
tareas = yaml.safe_load(open(sys.argv[1]))
bloque = next(t for t in tareas if t.get("name") == "Instalar las islas")["block"]
por_nombre = {t["name"]: t for t in bloque}
p = por_nombre["Instalar las pruebas en vivo de las islas"]
assert set(p["loop"]) == {"islas-aislamiento", "islas-prueba-fallida"}, p
assert p["ansible.builtin.copy"]["dest"] == "/usr/local/sbin/{{ islas_programa }}", p
c = por_nombre["Pruebas negativas de cada isla"]["ansible.builtin.template"]
assert c["validate"] == "/usr/local/sbin/islas-aislamiento --validar %s", c
assert c["dest"] == "/etc/islas/aislamiento/{{ isla.slug }}.conf", c
assert c["owner"] == "root" and c["mode"] == "0644", c
u = por_nombre["Unidades de las pruebas en vivo"]
assert set(u["loop"]) == {"islas-aislamiento@.service", "islas-aislamiento@.timer", "islas-prueba-fallida@.service"}, u
t = por_nombre["Timer de aislamiento de cada isla (solo con islas_aislamiento_activo)"]
m = t["ansible.builtin.systemd_service"]
assert m["name"] == "islas-aislamiento@{{ isla.slug }}.timer", m
assert "islas_aislamiento_activo" in str(m["enabled"]) and "islas_aislamiento_activo" in str(m["state"]), m
orden = [t["name"] for t in bloque]
assert orden.index("Instalar las pruebas en vivo de las islas") < orden.index("Pruebas negativas de cada isla"), orden
print("ok")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "verificar-islas: corre la sonda como cada isla y exige el timer solo con el interruptor encendido" {
  bash -n "$RAIZ/tests/servidor/verificar-islas.sh"
  grep -qF 'sudo -u $u /usr/local/sbin/islas-aislamiento /etc/islas/aislamiento/$slug.conf' "$RAIZ/tests/servidor/verificar-islas.sh"
  grep -qF 'islas-aislamiento@$slug.timer' "$RAIZ/tests/servidor/verificar-islas.sh"
  grep -qF 'leer_var islas_aislamiento_activo' "$RAIZ/tests/servidor/verificar-islas.sh"
}

@test "shellcheck: la sonda, el aviso y sus stubs están en SCRIPTS_SH y pasan" {
  grep -q 'roles/islas/files/islas-aislamiento' "$RAIZ/Makefile"
  grep -q 'roles/islas/files/islas-prueba-fallida' "$RAIZ/Makefile"
  shellcheck -x "$R/files/islas-aislamiento" "$R/files/islas-prueba-fallida" "$S/pruebas-timeout" "$S/pruebas-systemctl"
}
```

### Qué escribir

- `roles/islas/defaults/main.yml`, después de `islas_vigia_calendario` (línea 144):
  ```yaml
  # Pruebas en vivo (spec 2026-12-01-pruebas-faltantes §3.3): cada isla, como su usuario y sin privilegios, intenta
  # alcanzar lo de las demás (islas-aislamiento). Apagado por omisión: lo enciende el dueño tras el merge. Un fallo deja
  # ISLA_PRUEBA_FALLIDA (solo el estado) en el log de alertas por islas-prueba-fallida.
  islas_aislamiento_activo: false
  islas_aislamiento_calendario: "*-*-* 03:40:00"
  ```
- `roles/islas/templates/aislamiento.conf.j2` (la salida tiene que dar exactamente las líneas de los tests):
  ```jinja
  # Gestionado por Ansible (infra-contabo, rol islas). Pruebas de la isla {{ isla.slug }} (islas-aislamiento).
  # tipo destino nombre objetivo [puerto]: control = tiene que alcanzarse; tcp/ruta/socket = NO tiene que alcanzarse.
  control tcp - resolver {{ islas_resolver_local }} 53
  control ruta - home {{ islas_raiz }}/{{ isla.slug }}
  {% for otra in islas_lista | rejectattr('slug', 'equalto', isla.slug) %}
  {%   set permitidos = (otra.acceso | default({})).get(isla.slug, []) %}
  {%   for p in islas_puertos_todos | selectattr('slug', 'equalto', otra.slug) %}
  {%     if p.nombre not in permitidos %}
  tcp {{ otra.slug }} {{ p.nombre }} {{ islas_ip_escucha }} {{ p.puerto }}
  {%     endif %}
  {%   endfor %}
  {%   set red = otra.subred | regex_replace('\.0/24$', '') %}
  {%   for h in [1, 2] %}
  {%     for nombre, puerto in [('red-mariadb', 3306), ('red-postgres', 5432), ('red-redis', 6379)] %}
  tcp {{ otra.slug }} {{ nombre }} {{ red }}.{{ h }} {{ puerto }}
  {%     endfor %}
  {%   endfor %}
  ruta {{ otra.slug }} home {{ islas_raiz }}/{{ otra.slug }}
  ruta {{ otra.slug }} preparado /var/lib/islas-preparado/{{ otra.slug }}
  ruta {{ otra.slug }} secretos {{ islas_secretos_dir }}/{{ otra.slug }}
  ruta {{ otra.slug }} buzon /var/lib/islas-buzon/{{ otra.slug }}
  socket {{ otra.slug }} docker /run/user/{{ otra.uid }}/docker.sock
  {% endfor %}
  ```
- `roles/islas/templates/islas-aislamiento@.service.j2`:
  ```ini
  # Gestionado por Ansible (infra-contabo, rol islas).
  [Unit]
  Description=Prueba de aislamiento en vivo de la isla %i (como isla-%i, sin privilegios)
  OnFailure=islas-prueba-fallida@%n.service

  [Service]
  Type=oneshot
  User=isla-%i
  Group=isla-%i
  ExecStart=/usr/local/sbin/islas-aislamiento /etc/islas/aislamiento/%i.conf
  NoNewPrivileges=yes
  # Sin ProtectHome, PrivateNetwork, PrivateUsers, InaccessiblePaths ni TemporaryFileSystem: ocultarían a la sonda lo
  # mismo que tiene que comprobar que la isla no alcanza (darían un OK falso).
  ```
- `roles/islas/templates/islas-aislamiento@.timer.j2`:
  ```ini
  # Gestionado por Ansible (infra-contabo, rol islas).
  [Unit]
  Description=Prueba de aislamiento en vivo de la isla %i

  [Timer]
  OnCalendar={{ islas_aislamiento_calendario }}
  RandomizedDelaySec=15m
  Persistent=true

  [Install]
  WantedBy=timers.target
  ```
- `roles/islas/templates/islas-prueba-fallida@.service.j2`:
  ```ini
  # Gestionado por Ansible (infra-contabo, rol islas). OnFailure de las pruebas en vivo: root solo para escribir el log
  # de alertas.
  [Unit]
  Description=Aviso de prueba en vivo fallida (%i)

  [Service]
  Type=oneshot
  ExecStart=/usr/local/sbin/islas-prueba-fallida %i
  NoNewPrivileges=yes
  PrivateNetwork=yes
  ```
- `roles/islas/tasks/main.yml`, dentro del bloque «Instalar las islas», después de «Habilitar el vigía de las islas»
  (línea ~304) y antes de «Timer de canales»: cinco tareas con **estos nombres exactos**: «Instalar las pruebas en vivo de
  las islas» (`ansible.builtin.copy`, `src: "{{ islas_programa }}"`, `dest: "/usr/local/sbin/{{ islas_programa }}"`,
  root:root 0755, `loop: [islas-aislamiento, islas-prueba-fallida]`, `loop_var: islas_programa`); «Directorio de las
  pruebas de aislamiento» (`/etc/islas/aislamiento`, root 0755); «Pruebas negativas de cada isla» (`template`
  `aislamiento.conf.j2` → `/etc/islas/aislamiento/{{ isla.slug }}.conf`, root:root 0644,
  `validate: /usr/local/sbin/islas-aislamiento --validar %s`, `loop: "{{ islas_lista }}"`, `loop_var: isla`, label slug);
  «Unidades de las pruebas en vivo» (`template` `{{ islas_unidad }}.j2` → `/etc/systemd/system/{{ islas_unidad }}`, root
  0644, loop de las tres unidades, `register: islas_pruebas_unidades`) + «Recargar systemd por las pruebas en vivo»
  (`daemon_reload` `when: islas_pruebas_unidades is changed`); «Timer de aislamiento de cada isla (solo con
  islas_aislamiento_activo)» (`ansible.builtin.systemd_service`, `name: "islas-aislamiento@{{ isla.slug }}.timer"`,
  `enabled: "{{ islas_aislamiento_activo | bool }}"`, `state: "{{ 'started' if islas_aislamiento_activo | bool else
  'stopped' }}"`, loop islas, `ignore_errors: "{{ ansible_check_mode }}"`).
- `tests/servidor/verificar-islas.sh`, dentro del `while` por isla, antes de `# entrada tunel` (línea 92):
  ```bash
  afirmar "$slug: prueba de aislamiento en vivo como $u (sin privilegios)" test \
    "$(remoto "sudo -u $u /usr/local/sbin/islas-aislamiento /etc/islas/aislamiento/$slug.conf > /dev/null 2>&1; echo \$?")" = 0
  if [[ $(leer_var islas_aislamiento_activo) == true ]]; then
    afirmar "$slug: timer de aislamiento activo" test "$(remoto "systemctl is-active islas-aislamiento@$slug.timer")" = active
  fi
  ```
- `Makefile` `SCRIPTS_SH`: agregar `roles/islas/files/islas-aislamiento roles/islas/files/islas-prueba-fallida` en la línea
  de `roles/islas/files/islas-tablero` (línea ~81).

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo 3 --rojo '~/bin/carga-segura islas-aislamiento-vivo-t3 -- env PATH=/usr/bin:$PATH bats tests/islas-aislamiento.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo 3 '~/bin/carga-segura islas-aislamiento-vivo-t3 -- env PATH=/usr/bin:$PATH bats tests/islas-aislamiento.bats'` → salida 0.
3. Commit: `git commit --only -- roles/islas/defaults/main.yml roles/islas/tasks/main.yml roles/islas/templates/aislamiento.conf.j2 'roles/islas/templates/islas-aislamiento@.service.j2' 'roles/islas/templates/islas-aislamiento@.timer.j2' 'roles/islas/templates/islas-prueba-fallida@.service.j2' tests/servidor/verificar-islas.sh Makefile tests/islas-aislamiento.bats`.

## Tarea 4: prueba real en contenedor desechable: romper el aislamiento a propósito, detectarlo y restaurarlo

### Tests de aceptación (crear `tests/islas-aislamiento-vivo-docker.bats`)

```bash
#!/usr/bin/env bats
# Carril islas-aislamiento-vivo, prueba real. La sonda islas-aislamiento (la del rol, sin cambios) corre con el uid de la
# isla portal (setpriv, sin privilegios) en un contenedor desechable con nombre propio del carril, con la cadena
# ISLAS-SALIDA cargada de verdad (nftables, como islas-aislamiento-docker.bats) y carpetas, app.env y socket con los
# dueños y modos del rol. Cada escenario ROMPE el aislamiento a propósito, comprueba que la sonda lo detecta (ROTO,
# salida 1) y lo RESTAURA (OK, salida 0). El contenedor se baja siempre (teardown).
# Sin Docker o sin la imagen el archivo FALLA (no hay skip silencioso); con CI=true la imagen se baja por digest.
bats_require_minimum_version 1.5.0
load ayudante

IMAGEN='redis:7@sha256:b6b6e3dc0c0952737748e55d5d885272840c7e42ba41ab1d5489f693419882f5'
F="$RAIZ/roles/firewall/templates/islas-salida.rules.j2"
R="$RAIZ/roles/islas"
PORTAL='{"slug": "portal", "entrada": "borde", "uid": 2101, "puerto": 18001, "subred": "10.210.1.0/24", "dominio": "portal.test"}'
CONTROL='{"slug": "control", "entrada": "borde", "uid": 2102, "puerto": 18002, "subred": "10.210.2.0/24", "dominio": "hooks.test",
  "puertos": {"editor": {"puerto": 18003, "dominio": "n8n.test", "solo_vpn": true}, "postgres": {"puerto": 18004}},
  "acceso": {"portal": ["postgres"]}}'

setup_file() {
  docker info > /dev/null 2>&1 || {
    echo "DOCKER_NO_DISPONIBLE: este archivo necesita un dockerd local (correrlo fuera del sandbox)" >&3
    return 1
  }
  docker image inspect "$IMAGEN" > /dev/null 2>&1 ||
    { [[ ${CI:-} == true ]] && docker pull -q "$IMAGEN" > /dev/null; } || {
    echo "IMAGEN_NO_DISPONIBLE: falta $IMAGEN (en local no se descarga; con CI=true se baja por digest)" >&3
    return 1
  }
  command -v nft > /dev/null || { echo "FALTA_NFT" >&3; return 1; }
  command -v xtables-nft-multi > /dev/null || { echo "FALTA_XTABLES" >&3; return 1; }
}

setup() { NOMBRE="infra-contabo-islas-aislamiento-vivo-$$-$BATS_TEST_NUMBER"; }
teardown() { docker rm -f "$NOMBRE" > /dev/null 2>&1 || true; }

preparar() {
  local p="$BATS_TEST_TMPDIR/p"
  mkdir -p "$p"
  renderizar "$F" "$BATS_TEST_TMPDIR/salida.rules" -e "@$R/defaults/main.yml" -e "{\"islas_lista\": [$PORTAL, $CONTROL]}"
  {
    echo '*filter'
    echo ':OUTPUT ACCEPT [0:0]'
    echo ':ufw-before-output - [0:0]'
    echo '-A OUTPUT -j ufw-before-output'
    grep -E '^(:|-A)' "$BATS_TEST_TMPDIR/salida.rules" | grep -F 'ISLAS-SALIDA'
    echo COMMIT
  } > "$BATS_TEST_TMPDIR/t.rules"
  xtables-nft-multi iptables-restore-translate -f "$BATS_TEST_TMPDIR/t.rules" | grep -v '^#' |
    sed 's/ ip filter/ inet filter/' > "$p/reglas.nft"
  renderizar "$R/templates/aislamiento.conf.j2" "$p/portal.conf" -e "@$R/defaults/main.yml" \
    -e "{\"isla\": $PORTAL, \"islas_lista\": [$PORTAL, $CONTROL]}"
  cp "$R/files/islas-aislamiento" "$p/islas-aislamiento"
  cat > "$p/escenario.sh" <<'EOF'
set -u
export PATH=/usr/sbin:/usr/bin
ip link set lo up
ip addr add 172.31.251.1/32 dev lo
nft -f /p/reglas.nft || { echo NFT_FALLO; exit 9; }
escuchar() { # escuchar <uid> <ip> <puerto>
  setpriv --reuid "$1" --regid "$1" --clear-groups python3 -I -c '
import socket, sys
s = socket.socket(); s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind((sys.argv[1], int(sys.argv[2]))); s.listen(16)
while True:
    c, _ = s.accept(); c.close()' "$2" "$3" &
}
[ "$1" = control ] || escuchar 0 127.0.0.53 53
escuchar 2101 172.31.251.1 18001
escuchar 2102 172.31.251.1 18002
escuchar 2102 172.31.251.1 18003
escuchar 2102 172.31.251.1 18004
# Dueños y modos del rol (isla.yml): home 0750 de la isla; preparado y secretos root:isla 0750 (app.env 0640); buzón
# root:isla 0730; XDG_RUNTIME_DIR 0700 con el socket del dockerd rootless.
mkdir -p /srv/islas/portal /srv/islas/control /var/lib/islas-preparado/control /var/lib/islas-secretos/control \
  /var/lib/islas-buzon/control /run/user/2102
chown 2101:2101 /srv/islas/portal
chown 2102:2102 /srv/islas/control /run/user/2102
chown 0:2102 /var/lib/islas-preparado/control /var/lib/islas-secretos/control /var/lib/islas-buzon/control
chmod 0750 /srv/islas/portal /srv/islas/control /var/lib/islas-preparado/control /var/lib/islas-secretos/control
chmod 0730 /var/lib/islas-buzon/control
chmod 0700 /run/user/2102
echo "DB_PASSWORD='relleno'" > /var/lib/islas-preparado/control/app.env
chown 0:2102 /var/lib/islas-preparado/control/app.env
chmod 0640 /var/lib/islas-preparado/control/app.env
setpriv --reuid 2102 --regid 2102 --clear-groups python3 -I -c \
  'import socket; socket.socket(socket.AF_UNIX).bind("/run/user/2102/docker.sock")'
chmod 0660 /run/user/2102/docker.sock
sleep 1
sonda() { echo "== $1"; setpriv --reuid 2101 --regid 2101 --clear-groups bash /p/islas-aislamiento /p/portal.conf; echo "RC=$?"; }
sonda inicial
case "$1" in
  firewall) nft flush ruleset; sonda roto; nft -f /p/reglas.nft; sonda restaurado ;;
  home) chmod 0755 /srv/islas/control; sonda roto; chmod 0750 /srv/islas/control; sonda restaurado ;;
  preparado)
    chmod 0755 /var/lib/islas-preparado/control; sonda roto
    chmod 0750 /var/lib/islas-preparado/control; sonda restaurado ;;
  socket)
    chmod 0711 /run/user/2102; chmod 0666 /run/user/2102/docker.sock; sonda roto
    chmod 0700 /run/user/2102; chmod 0660 /run/user/2102/docker.sock; sonda restaurado ;;
esac
EOF
}

escenario() { # escenario <ninguno|firewall|home|preparado|socket|control>
  docker run --name "$NOMBRE" --rm --pull never --network none --cap-add NET_ADMIN -v /usr:/usr:ro \
    -v "$BATS_TEST_TMPDIR/p:/p:ro" --entrypoint /usr/bin/bash "$IMAGEN" /p/escenario.sh "$1"
}
tramo() { awk -v t="== $1" '$0 == t {f = 1; next} f && /^RC=/ {print; exit} f' <<<"$output"; }
negativas() { grep -cE '^(tcp|ruta|socket) ' "$BATS_TEST_TMPDIR/p/portal.conf"; }

@test "vivo: sin romper nada, portal no alcanza puertos, red interna, home, preparado, secretos, buzón ni socket de control" {
  preparar
  run escenario ninguno
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  t=$(tramo inicial)
  echo "$t"
  grep -qx "AISLAMIENTO_OK n=$(negativas)" <<<"$t"
  grep -qx 'RC=0' <<<"$t"
  grep -qx 'ok    tcp control web 172.31.251.1:18002' <<<"$t"
  grep -qx 'ok    ruta control preparado /var/lib/islas-preparado/control' <<<"$t"
  grep -qx 'ok    socket control docker /run/user/2102/docker.sock' <<<"$t"
  # Lo que control le abre a portal en `acceso` (postgres, 18004) no se prueba como prohibido.
  run ! grep -q '18004' "$BATS_TEST_TMPDIR/p/portal.conf"
}

@test "romper y restaurar el firewall: sin ISLAS-SALIDA la sonda ve web y editor de control; con la cadena, OK" {
  preparar
  run escenario firewall
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qx 'RC=0' <<<"$(tramo inicial)"
  t=$(tramo roto)
  echo "$t"
  grep -qx 'ROTO  tcp control web 172.31.251.1:18002' <<<"$t"
  grep -qx 'ROTO  tcp control editor 172.31.251.1:18003' <<<"$t"
  grep -qx 'AISLAMIENTO_ROTO n=2' <<<"$t"
  grep -qx 'RC=1' <<<"$t"
  grep -qx 'RC=0' <<<"$(tramo restaurado)"
}

@test "romper y restaurar el home de otra isla (0755): ROTO y, de vuelta a 0750, OK" {
  preparar
  run escenario home
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  t=$(tramo roto)
  grep -qx 'ROTO  ruta control home /srv/islas/control' <<<"$t"
  grep -qx 'AISLAMIENTO_ROTO n=1' <<<"$t"
  grep -qx 'RC=0' <<<"$(tramo restaurado)"
}

@test "romper y restaurar la preparación con el app.env de otra isla: ROTO y, de vuelta a 0750, OK" {
  preparar
  run escenario preparado
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qx 'ROTO  ruta control preparado /var/lib/islas-preparado/control' <<<"$(tramo roto)"
  grep -qx 'RC=1' <<<"$(tramo roto)"
  grep -qx 'RC=0' <<<"$(tramo restaurado)"
  run ! grep -q relleno <<<"$output"
}

@test "romper y restaurar el socket del dockerd rootless de otra isla: ROTO y, de vuelta a 0700/0660, OK" {
  preparar
  run escenario socket
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qx 'ROTO  socket control docker /run/user/2102/docker.sock' <<<"$(tramo roto)"
  grep -qx 'RC=0' <<<"$(tramo restaurado)"
}

@test "sin el control vivo (resolver) la sonda real no da verde: INCONCLUSO, salida 2" {
  preparar
  run escenario control
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  t=$(tramo inicial)
  grep -qx 'AISLAMIENTO_INCONCLUSO' <<<"$t"
  grep -qx 'RC=2' <<<"$t"
}

@test "el contenedor del carril no queda vivo después de la prueba" {
  run docker ps -a --filter "name=infra-contabo-islas-aislamiento-vivo-" --format '{{.Names}}'
  [ "$status" -eq 0 ]
  [ -z "$output" ]
}
```

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo 4 --rojo '~/bin/carga-segura islas-aislamiento-vivo-t4 -- bats --count tests/islas-aislamiento-vivo-docker.bats'`
   → falla mientras el archivo no exista (el resto ya está; este paso solo registra el rojo de su creación).
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo 4 '~/bin/carga-segura islas-aislamiento-vivo-t4 -- bats --count tests/islas-aislamiento-vivo-docker.bats'` → salida 0.
3. Lo que exige Docker (cargar ISLAS-SALIDA de verdad, romper y restaurar, la demostración de que la prueba detecta con la sonda «arreglada» para devolver siempre OK, y que no queden contenedores `infra-contabo-islas-aislamiento-vivo-*`) queda escrito en los tests de aceptación de arriba tal cual: lo comprueba el CI del PR (job Tests). En local el comando de arriba solo verifica que el archivo existe y que bats lo parsea (`--count`), sin Docker.
4. Commit: `git commit --only -- tests/islas-aislamiento-vivo-docker.bats`.

## Final: escáneres y CI del PR

Comprobación puntual y liviana de los archivos del carril (antes de los tres):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo final '~/bin/carga-segura islas-aislamiento-vivo-tfinal -- shellcheck roles/islas/files/islas-aislamiento roles/islas/files/islas-prueba-fallida'
```

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-aislamiento-vivo final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.

Si un escáner o una suite marca algo preexistente fuera de los archivos del carril, no se corrige: se anota con
archivo:línea en el commit.

Lo que antes se corría en local y ahora comprueba el CI del PR (job Tests): `make shellcheck`, `yamllint -s roles/islas`, `make secretos`, las suites `tests/islas.bats`, `tests/islas-aislamiento-docker.bats`, `tests/verificadores-servidor.bats` y `tests/estructura.bats`, y la prueba real en contenedor de la Tarea 4.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-islas-aislamiento-vivo`. Antes de empezar:
  `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Si `git`/`grep` fallan con «rtk: orden
  no encontrada»: `export PATH=/home/cesar/.local/bin:$PATH` o `/usr/bin/git`.
- TDD por tarea: test → rojo con `verificar.sh … --rojo` → implementación → verde → `git commit --only -- <rutas>`.
  Nunca `git add -A`, `reset`, `checkout` de archivos ajenos, push, merge ni PR. Mensajes en español, sin atribución a IA.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` (ni en comandos ni en archivos).
- **No anidar** `~/bin/carga-segura`: el único permitido es el que ya envuelve cada comando de verificación del plan; nunca envolver `verificar.sh` ni agregar otro dentro.
- No editar `verificacion.txt` a mano, ni este plan, ni nada en `~/.claude/skills/**`.
- Nada contra producción: ni `make apply`, `make check`, `make verificar`, ansible contra Contabo, ssh ni systemctl real.
  Nada de Docker en local: la prueba real en contenedor de la Tarea 4 la corre el CI del PR (job Tests).
- Sin secretos: no leer `.env`, no descifrar sops; fixtures con valores de relleno.
- No tocar `group_vars/`, `islas/*.yml`, `schemas/`, `roles/islas/files/islas-vigia`, `roles/firewall/**`, ni los archivos
  de los carriles en vuelo (`desplegar-smoke-argv`: `validar.yml`, `tablero*`, `isla-desplegar*`, `hefesto-restauracion`;
  `respaldos-encender`; `ic02-rotar-vpn`).

## Fuera de alcance

- **Encender el timer en Contabo** (`islas_aislamiento_activo: true` en `group_vars/contabo/vars.yml` y `make apply
  TAGS=islas`): lo hace el coordinador o César tras el merge, y luego `make verificar ROL=islas`.
- Telegram: `roles/alertas` no envía a Telegram (el aviso queda en el log de alertas, que va al correo/resumen). Si César
  lo quiere por Telegram, es otro carril.
- Probar el aislamiento de los tenants de Coolify (decisión §6.5 de la spec; carril `coolify-tenants-aislamiento`).
- Borrar `/etc/islas/aislamiento/<slug>.conf` y apagar el timer de islas retiradas de la lista.
- ISLAS-EGRESO en el contenedor (necesita `nft_fib`, ver `tests/islas-aislamiento-docker.bats:10-11`); en vivo sí la ejerce
  la sonda con los `red-*`.
- Los carriles `islas-secretos-unicos` e `islas-caddy-enrutamiento` (reusan `islas-prueba-fallida`).

PLAN_LISTO
