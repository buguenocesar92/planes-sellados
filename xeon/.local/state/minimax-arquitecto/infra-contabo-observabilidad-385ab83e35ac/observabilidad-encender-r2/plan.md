# Plan: encender la vigilancia que ya existe y sacarla de Contabo (`observabilidad-encender`)

> **r2 (2-dic):** mismo plan, resellado con la verificación remota (regla de César del 2-dic, 02:30), y la
> evidencia se arma desde cero en este slug `observabilidad-encender-r2`. La base es `65f0bbe44b0012ffdaa4134deba36e7ff441ad5c`, anterior al trabajo.
> - Las tareas YA implementadas en commits posteriores a la base no se reescriben. Para cada una:
>   1. rojo: deja en el árbol la versión de la base SOLO de los archivos de implementación de esa tarea
>      (`git checkout 65f0bbe44b00 -- <archivos de implementación>`), con los tests en HEAD;
>   2. corre el comando literal de la tarea con `--rojo`;
>   3. restaura con `git checkout HEAD -- <esos archivos>` y corre el verde con el mismo comando literal.
>   Nunca commitees el estado de la base. Al terminar cada tarea, `git status` limpio.
>   Si un test no da rojo así, anótalo en reporte.md con la causa.
> - Las tareas o correcciones de revisión que falten se construyen con TDD normal.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la
>   línea y PARA.


> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo `infra-contabo` (Hefesto, cuenta GitHub personal `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/infra-contabo-observabilidad`, rama `feature/observabilidad-encender`, base **local**
`feature/respaldos-encender` @ `3287e19` (no existe en origin; trae `hefesto-restauracion` y el plan de
`respaldos-encender`, del que depende el plan hermano `restauracion-app-viva`). Este plan **no** depende de código de
`respaldos-encender`: si ese carril se reescribe, este se rebasa sin conflicto salvo el bloque final de
`group_vars/contabo/vars.yml` (Tarea 4, se agrega al final a propósito).

Fuente: `~/Dev/reports/personal/pu-observabilidad-propuesta-20261201.md` §1, B3, B4, B5 y B9 (parte infra-contabo).
Solo commits locales con `git commit --only -- <rutas>`. Nada de push, PR, CI, `make apply`, `make check`, sops,
`.env` ni conexión a Contabo. **Encender en producción = César** (compuerta `make monitoreo-listo` y runbook).

## Qué cubren otros carriles (no se duplica)

- `respaldos-encender` (`~/ai-worktrees/infra-contabo-respaldos-encender`): restic a R2 encendido, `pg_dump` de
  Coolify/Supabase, conteos exactos por tabla, Bucket Lock, `respaldos_restaurar_activo: true` (la restauración de
  prueba **semanal en el nodo**, `hefesto-restauracion.timer`) y la compuerta `make respaldos-listo`.
- `ic08-alertas-salen` (`~/ai-worktrees/infra-contabo-ic08-alertas`, rama `bugfix/ic08-alertas-salen`): catálogo
  cerrado de alertas y piso de críticas por Resend, compuerta `make alertas-listo`. Deja **fuera de alcance**, y por eso
  entra aquí: «un receptor de latidos fuera de Contabo» y «encender Uptime Kuma o su latido».
- `islas-aislamiento-vivo`: sondas negativas por isla con timer apagado. Nada de eso se toca aquí.
- La restauración **fuera del nodo** que carga la base y levanta la app: plan hermano `restauracion-app-viva`.
- Copia de claves fuera de Contabo y procedimiento de pérdida total: plan hermano `recuperacion-llaves`.
- Sondeo principal y página de estado pública en un VPS de otro proveedor (O3): plan hermano `vigia-externo`.

## Diagnóstico

Verificado en el worktree (`3287e19`):

- `scripts/chequeo-externo.sh:7-8` y `:26-27` vigilan `https://app.kraftdo.cl/` (200) y `https://nfc-api.kraftdo.cl/up`
  (404), y `:139-142` solo chequea esos dos. KraftDo NFC salió de Contabo el 2026-10-10: `roles/borde/defaults/main.yml:67`
  `borde_zonas_prohibidas: [kraftdo.cl]` y `README.md:571-575` («Desfasado desde la salida de KraftDo NFC… el chequeo
  avisa una caída que no es tal»). No vigila ninguna isla de Hefesto: `islas/portal.yml:11` `hefesto-studio.cl`,
  `islas/calify.yml:17` `api-calify.hefesto-studio.cl` (entrada túnel), `islas/control.yml:17` `hooks.hefesto-studio.cl`.
- `tests/documentacion-desfasada.bats:27-38` **fija** los valores viejos («el script no cambió sus valores por
  omisión»). Este plan los reemplaza por pedido de César (sesión 2026-12-01: «cámbialos por los de Hefesto»).
- Apariciones de «kraftdo» (sin distinguir mayúsculas) en el chequeo externo: `scripts/chequeo-externo.sh:7,8,26,27`,
  `scripts/chequeo-externo-instalar.sh:36` (Description «KraftDo»), `tests/chequeo-externo.bats:100,130`,
  `tests/stubs/chequeo-curl:5,31,32`, `tests/documentacion-desfasada.bats:29,36,37`, `README.md:557,567,571`,
  `docs/runbook-v6-doctor-gw.md:62`. En todo el repo hay 425 líneas en 64 archivos; las que **no** son del chequeo son
  historia o identificadores vivos que este plan no toca (ver «Fuera de alcance»): 174 en `docs/docker-bench-*.txt`
  (capturas), `docs/borde-hefesto.md` (30), `README.md` (26), planes y specs viejos, el bucket `kraftdo-respaldos` en
  fixtures (`tests/respaldos-rol.bats`, `tests/respaldos.bats`), `respaldo-kraftdo.timer` que absorbe el rol respaldos
  (`roles/respaldos/defaults/main.yml:66,83`, `tasks/main.yml:326,335`), la zona vetada del borde
  (`roles/borde/defaults/main.yml:67`, `roles/islas/tasks/tablero-validar.yml:39`) y `roles/integridad/defaults/main.yml:58`.
- El chequeo corre cada 5 min (`scripts/chequeo-externo-instalar.sh:55`) sin prioridad baja y sin nadie que vigile al
  vigilante: si el Xeon muere, nadie avisa (`README.md:592-594`, «Límites»).
- `roles/monitoreo/defaults/main.yml:4` `monitoreo_activo: false` y `:36` `monitoreo_latido_activo: false`; `:9-11` el
  digest de Kuma está **NO VERIFICADO**. `group_vars/contabo/vars.yml` no menciona `monitoreo_*`. El latido
  (`roles/monitoreo/files/monitoreo-latido`) empuja al Kuma del **mismo** servidor (`:15`); `chequeo-externo.sh:110-137`
  ya sabe leer el status page de ese Kuma por la VPN (`CHEQUEO_KUMA_ARCHIVO`): es el receptor externo que falta, en
  modo *pull* (el Xeon pregunta; Contabo nunca abre conexión hacia el Xeon).
- No hay página de estado fuera de Contabo (propuesta B3): el Kuma de `roles/monitoreo` cae con el VPS.
- Guarda de deriva: `roles/tenants_host/tasks/main.yml:5-6` encierra **todo** el rol, incluida la guarda
  (`:422-443` conf y unidades, `:469-475` habilitar), en `when: tenants_host_activo`, y `roles/tenants_host/defaults/main.yml:5`
  `tenants_host_activo: false`: en Contabo la guarda no corre. `:172` `tenants_host_deriva_detener: true` y
  `roles/tenants_host/files/hefesto-deriva:41-43`: sin `deriva.conf` o con `DETENER` raro **detiene** (lo seguro para
  tenants, peligroso para los ~50 MVP de Coolify sin `cl.hefesto.client_id`, que serían `sin_client_id`).

## Límites del constructor

Regla fija tras un incidente (coordinador, 2026-12-01). Incumplir cualquiera de estos puntos invalida la tarea:

- **(a) Nada de mirar contenedores ni procesos ajenos.** Prohibido `docker inspect`, `docker exec`, `docker logs`,
  `docker ps` sobre contenedores que no sean del carril, `podman`/`nerdctl` equivalentes, `ps`/`top`/`/proc/<pid>` de
  procesos ajenos y `systemctl status`/`journalctl` de unidades ajenas. Los **únicos** contenedores permitidos son los
  efímeros que crea este carril: nombre propio con el prefijo ``obs-`` del plan, claves solo por `--env-file`
  de un archivo 0600 creado por el propio test en `$BATS_TEST_TMPDIR`, puertos publicados solo en `127.0.0.1` (nunca
  `0.0.0.0` ni `::`), y borrados en `teardown`/`trap EXIT`.
- **(b) Nada de leer entorno ni credenciales de otros.** Prohibido leer `.env`, `*.env`, `secretos.sops.yaml`
  descifrado, `~/.config/**` ajeno, `~/.ssh`, `~/.aws`, tokens de `gh`, `/proc/*/environ` y variables de entorno que
  no haya puesto el propio test. Los tests usan solo valores de prueba inventados.
- **(c) `verificacion.txt` no se edita a mano.** Solo lo escribe `verificar.sh`. Tampoco se tocan `base.txt`, el plan
  ni `~/.claude/skills/**`.
- **Motor de pruebas fijo:** `bats` de `/usr/bin/bats` (bats-core ≥ 1.5, con `bats_require_minimum_version 1.5.0`),
  siempre como `PATH=/usr/bin:$PATH bats <archivos>`; Python solo como `python3 -I` (con `yaml` y `json` de la
  biblioteca del sistema); `shellcheck` y `yamllint -s` para el lint. Nada de instalar paquetes, `pip`, `npm` ni otra
  versión de bats.
- **Salida por bloqueo:** si una tarea exige algo de esta lista (o de «Reglas para el constructor») para avanzar, no lo
  hagas: escribe `.superpowers/minimax/observabilidad-encender/bloqueo.md` con la tarea, el comando que haría falta, por qué lo exige y
  qué probaste; commitéalo con `git add -f` + `git commit --only -- .superpowers/minimax/observabilidad-encender/bloqueo.md` y sigue con
  las tareas independientes. No inventes un rodeo.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son scripts de shell que leen una lista declarativa (`chequeo-externo.objetivos`) y un
`include_tasks` con dos condiciones. Un Strategy por tipo de chequeo o un Observer para los canales agregaría
indirección en bash para tres funciones (`http`, `tls`, `kuma`) y dos canales que ya existen.

## Decisiones

0. **Decisiones de César (2026-12-01)**: O1–O9 tal como vienen en la propuesta (§3); volcados de base cada 6 h; la
   restauración a un punto en el tiempo no se menciona en ningún texto; Cloudflare se declara punto único de falla.
   Siguen siendo de César el Bucket Lock, sops y los runners de las islas. Cobertura de cada O:
   O1, O2, O5, O6, O8 → Tarea 6 (documento y plantillas); O3 → plan hermano `vigia-externo` (VPS mínimo de otro
   proveedor con Kuma y página pública); O4 → Tarea 6 documenta, la activación (cuenta, Object Lock) es de César, y el
   rol ya trae Hetzner plantillado; O7 → Tarea 2 (prioridad `urgent` solo para plataforma caída) y Tarea 6; O9 →
   Tarea 3 (volcados cada 6 h) y Tarea 6 (sin otra capacidad de recuperación); Cloudflare → Tarea 6.
1. **Dónde vive el sondeo: dos vistas fuera de Contabo.** La principal y la página pública, en un VPS mínimo de otro
   proveedor con Kuma (O3, plan `vigia-externo`). El Xeon queda como **segunda vista** (systemd `--user`, sin sudo,
   rootless), porque cuesta cero, ya corre 24/7, `chequeo-externo` ya está escrito para él y el modo *pull* por la VPN
   no abre nada hacia el Xeon (que también corre trabajo municipal: ningún dato ni credencial de Hefesto entra a
   procesos de Graneros; el chequeo solo guarda estados `up/down`). Prioridad: un curl por objetivo por minuto, con
   `Nice=19`, `CPUWeight=1`, `IOWeight=1` y `MemoryMax=256M`: no compite con el CI (seguridad → muni → Hefesto).
   Vigilante del vigilante: Healthchecks.io (plan gratis; la URL en un archivo 0600 fuera del repo, nunca en argv).
2. **Objetivos declarativos**: `scripts/chequeo-externo.objetivos` (versionado, sin secretos) reemplaza las variables
   `CHEQUEO_APP_URL`/`CHEQUEO_NFC_*`. Un test obliga a que cada isla con `dominio` en `islas/*.yml` tenga objetivo, y
   el script **rechaza** cualquier objetivo con «kraftdo» (sin distinguir mayúsculas).
3. **Kuma en Contabo se enciende en dos pasos**: `monitoreo_activo: true` en `group_vars/contabo/vars.yml` (Tarea 4),
   el latido después (necesita la push URL que solo existe con Kuma corriendo). `make monitoreo-listo` dice qué falta.
4. **Guarda de deriva solo-aviso, independiente del host de tenants** (`tenants_host_deriva_solo_aviso_activo`,
   apagado por omisión): instala solo `hefesto-deriva` con `DETENER=0` forzado. Encenderla en Contabo (y registrar
   antes los MVP como servicios para no recibir ~50 `sin_client_id`) es de César.

## Reglas para el constructor

- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Solo en este
  worktree. Si `git` o `grep` fallan por PATH: `export PATH=$HOME/.local/bin:$HOME/bin:$PATH`.
- TDD por tarea: crea el test, corre el rojo con `verificar.sh … <N> --rojo '<cmd>'` (el **mismo** comando literal que
  el verde), implementa, corre el verde, commitea con `git commit --only -- <rutas>`. Mensajes en español, sin
  atribución a IA ni `Co-Authored-By`. Nunca `git add -A`, `reset`, push.
- El constructor ya corre dentro de `~/bin/carga-segura`: **no** lo anides en los comandos de verificación y **no**
  subas `CARGA_MAX_*` (ni por entorno ni en archivos). Los bats van con `PATH=/usr/bin:$PATH` (pipx roto en el Xeon).
- **Stubs**: todo stub nuevo o reescrito guarda cada llamada en un archivo propio de `STUB_ARGV_DIR` con
  `printf '%s\0' "$@"` (NUL como separador; sin argumentos, archivo vacío) y nunca reconstruye argv desde `$*`. Los
  tests leen ese argv con Python (`split('\0')`). `STUB_LOG` con `$*` queda solo para lectura humana.
- Ningún test llama a curl, openssl, systemctl, docker ni ansible contra un host real; `ansible-playbook` solo en local
  (`renderizar` de `tests/ayudante.bash`). Ningún test instala nada fuera de `$BATS_TEST_TMPDIR`.
- No toques `group_vars/*/secretos.sops.yaml`, `.env`, `~/.claude/skills/**` ni este plan. En
  `group_vars/contabo/vars.yml` solo el bloque final de la Tarea 4.
- Si un comando de verificación no se puede ejecutar por el entorno (no por el código), regístralo igual con
  `verificar.sh` y explica la causa en el commit.

## Tarea 1: objetivos de Hefesto en el chequeo externo y veto de «kraftdo»

Archivos: `scripts/chequeo-externo.sh`, `scripts/chequeo-externo.objetivos` (nuevo), `scripts/chequeo-externo-instalar.sh`,
`tests/stubs/chequeo-curl` (reescrito), `tests/chequeo-externo.bats` (reescrito), `tests/documentacion-desfasada.bats`
(los dos tests del chequeo), `README.md` (sección «Chequeo externo desde el Xeon»), `docs/runbook-v6-doctor-gw.md` §5.

### Implementación

**`scripts/chequeo-externo.objetivos`** (exacto):

```
# Objetivos del chequeo externo de Hefesto (scripts/chequeo-externo.sh). Una línea por objetivo, campos separados por
# espacios: <nombre> <url https> <código HTTP esperado> <componente> [palabra que debe estar en el cuerpo]
# componente: sitio | ingreso | islas | central. La página de estado pública agrega por componente y NUNCA muestra el
# nombre (revelaría la cartera de clientes). Solo comentarios de línea completa.
# Códigos NO VERIFICADOS en vivo: la primera corrida en el Xeon los confirma (README, «Chequeo externo desde el Xeon»).
portal https://hefesto-studio.cl/up 200 sitio
calify https://api-calify.hefesto-studio.cl/up 200 islas
control https://hooks.hefesto-studio.cl/ 404 islas
# central https://central.hefesto-studio.cl/up 200 central   (cuando exista Central)
```

**`scripts/chequeo-externo.sh`**:

1. Se borran `APP_URL`, `NFC_URL`, `NFC_CODIGO` y sus validaciones. Nueva variable
   `OBJETIVOS="${CHEQUEO_OBJETIVOS:-${XDG_CONFIG_HOME:-$HOME/.config}/chequeo-externo/objetivos}"`.
2. `cargar_objetivos` corre **antes** de cualquier chequeo y de `mkdir`. Sale con 2 y un mensaje a stderr
   (`chequeo-externo: objetivos <motivo>`) si: el archivo no se puede leer (`ilegibles`); una línea no vacía y no
   comentario no tiene 4 o 5 campos (`linea_invalida`); `nombre` no calza `^[a-z][a-z0-9_]{1,30}$`, es `kuma` o se
   repite (`nombre_invalido`); la URL no calza la regex actual `^https://[A-Za-z0-9.-]+(:[0-9]+)?(/[A-Za-z0-9._~/-]*)?$`
   (`url_invalida`); el código no calza `^[1-5][0-9]{2}$` (`codigo_invalido`); el componente no es
   `sitio|ingreso|islas|central` (`componente_invalido`); la palabra no calza `^[A-Za-z0-9._-]{1,40}$`
   (`palabra_invalida`); la línea contiene `kraftdo` sin distinguir mayúsculas (`vetado_kraftdo`, se revisa primero);
   no queda ningún objetivo (`vacios`). Los objetivos quedan en arreglos paralelos `O_NOMBRE O_URL O_CODIGO O_PALABRA`.
3. `http <nombre> <url> <código> [palabra]`: sin palabra, igual que hoy (`-o /dev/null`). Con palabra, el cuerpo va a
   un temporal `mktemp "$ESTADO/.cuerpo.XXXXXX"` (borrado siempre), y si el código calza pero el cuerpo no contiene la
   palabra (`grep -qF -- "$palabra"`) es fallo con detalle `http=<código> palabra_ausente`.
4. El final queda: por cada objetivo `http "$nombre" "$url" "$codigo" "$palabra"` y `tls "tls_$nombre" "$url"`; después
   `[[ -z $KUMA_ARCHIVO ]] || kuma` y `exit 0`. La cabecera del script describe el archivo de objetivos (sin nombres de
   KraftDo).

**`scripts/chequeo-externo-instalar.sh`**: `Description=Chequeo externo de disponibilidad de Hefesto (segunda vía)`;
`instalar` también copia `scripts/chequeo-externo.objetivos` a `~/.config/chequeo-externo/objetivos` (0644, directorio
0700) y `comandos` dice que un cambio de objetivos se hace en el repo y se reinstala.

**`README.md`**, sección «Chequeo externo desde el Xeon»: «Qué mira» pasa a describir `chequeo-externo.objetivos`
(portal, calify, control; Central cuando exista; códigos NO VERIFICADOS hasta la primera corrida); se borra el punto
«Desfasado desde la salida de KraftDo NFC» y se agrega «Veto: un objetivo con `kraftdo` hace salir con 2». Ninguna
línea de la sección contiene «kraftdo». **`docs/runbook-v6-doctor-gw.md` §5**: el párrafo de `:62-65` pasa a «los
objetivos viven en `scripts/chequeo-externo.objetivos`; tras cambiarlos, `scripts/chequeo-externo-instalar.sh instalar`».

### Stub (reescribir `tests/stubs/chequeo-curl`, 0755, completo)

```bash
#!/usr/bin/env bash
# Stub de curl para tests/chequeo-externo.bats. Cada llamada deja su argv SEPARADO POR NUL
# en STUB_ARGV_DIR/<nnnnnn> (si está definido; sin argumentos, archivo vacío) y una línea "curl <args>" en STUB_LOG
# (solo lectura humana). Respuestas:
#   --config -                       vigilante: copia stdin a STUB_CURL_DIR/vigilante.<n>; rc STUB_VIGILANTE_RC
#   --config <ruta con "kuma">       imprime STUB_KUMA_CUERPO; rc STUB_KUMA_RC
#   --config <ruta con "notificar">  copia stdin a STUB_CURL_DIR/cuerpo.<n>; rc STUB_NOTIFICAR_RC
#   cualquier otra URL               busca la URL en STUB_HTTP_TABLA ("<url> <código> <rc> [cuerpo]", la última fila
#                                    gana); sin fila: 200, rc 0, cuerpo "ok". Con -o <archivo> escribe ahí el cuerpo.
set -u
if [[ -n ${STUB_ARGV_DIR:-} ]]; then
  mkdir -p "$STUB_ARGV_DIR"
  f="$STUB_ARGV_DIR/$(printf '%06d' $(($(find "$STUB_ARGV_DIR" -type f | wc -l) + 1)))"
  if (($# > 0)); then printf '%s\0' "$@" > "$f"; else : > "$f"; fi
fi
echo "curl $*" >> "${STUB_LOG:?}"
dir=${STUB_CURL_DIR:?}
mkdir -p "$dir"
cfg="" salida="" url="" anterior=""
for a in "$@"; do
  case $anterior in
  --config) cfg=$a ;;
  -o) salida=$a ;;
  esac
  [[ $a == https://* || $a == http://* ]] && url=$a
  anterior=$a
done
case $cfg in
-)
  n=$(($(find "$dir" -name 'vigilante.*' | wc -l) + 1))
  cat > "$dir/vigilante.$n"
  exit "${STUB_VIGILANTE_RC:-0}"
  ;;
*kuma*)
  rc=${STUB_KUMA_RC:-0}
  ((rc == 0)) && cat "${STUB_KUMA_CUERPO:?}"
  exit "$rc"
  ;;
*notificar*)
  n=$(($(find "$dir" -name 'cuerpo.*' | wc -l) + 1))
  cat > "$dir/cuerpo.$n"
  rc=${STUB_NOTIFICAR_RC:-0}
  ((rc != 0)) && exit "$rc"
  printf '200'
  exit 0
  ;;
esac
codigo=200 rc=0 cuerpo=ok
if [[ -n ${STUB_HTTP_TABLA:-} && -r ${STUB_HTTP_TABLA:-} ]]; then
  while read -r u c r b; do
    [[ $u == "$url" ]] && { codigo=$c; rc=$r; cuerpo=${b:-}; }
  done < "$STUB_HTTP_TABLA"
fi
if ((rc != 0)); then
  printf '000'
  exit "$rc"
fi
[[ -n $salida && $salida != /dev/null ]] && printf '%s\n' "$cuerpo" > "$salida"
printf '%s' "$codigo"
```

### Tests de aceptación (reemplazar `tests/chequeo-externo.bats` completo)

```bash
#!/usr/bin/env bats
# Chequeo externo desde el Xeon (scripts/chequeo-externo.sh): objetivos de Hefesto declarados en
# scripts/chequeo-externo.objetivos, veto de «kraftdo», antirrebote, canales sin secretos en argv y latido de Kuma.
# curl, openssl y notify-send simulados; argv del stub de curl leído con separador NUL.
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/tests/stubs"
C="$RAIZ/scripts/chequeo-externo.sh"
I="$RAIZ/scripts/chequeo-externo-instalar.sh"
OBJ_REPO="$RAIZ/scripts/chequeo-externo.objetivos"
P="https://hefesto-studio.cl/up"
K="https://api-calify.hefesto-studio.cl/up"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export STUB_CURL_DIR="$BATS_TEST_TMPDIR/curl"
  export STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv"
  export STUB_HTTP_TABLA="$BATS_TEST_TMPDIR/tabla"
  export CURL_BIN="$S/chequeo-curl"
  export OPENSSL_BIN="$S/chequeo-openssl"
  export NOTIFY_SEND_BIN="$S/chequeo-notify-send"
  export CHEQUEO_ESTADO="$BATS_TEST_TMPDIR/estado"
  export CHEQUEO_LOG="$BATS_TEST_TMPDIR/chequeo.log"
  export CHEQUEO_NOTIFICAR_ARCHIVO="$BATS_TEST_TMPDIR/notificar.curl"
  export CHEQUEO_OBJETIVOS="$BATS_TEST_TMPDIR/objetivos"
  printf 'url = "https://ntfy.invalid/tema-secreto"\n' > "$CHEQUEO_NOTIFICAR_ARCHIVO"
  printf '# prueba\n%s\n%s\n' "portal $P 200 sitio" "calify $K 200 islas" > "$CHEQUEO_OBJETIVOS"
  : > "$STUB_LOG"
  : > "$STUB_HTTP_TABLA"
}

avisos() { grep -c '^notify-send ' "$STUB_LOG" || true; }
ntfy() { find "$STUB_CURL_DIR" -name 'cuerpo.*' 2> /dev/null | wc -l; }
responde() { printf '%s %s %s %s\n' "$1" "$2" "${3:-0}" "${4:-}" > "$STUB_HTTP_TABLA"; }
sano() { : > "$STUB_HTTP_TABLA"; }
# argv_curl: una línea JSON por llamada a curl, con sus argumentos tal cual (separador NUL del stub).
argv_curl() {
  python3 -I - "$STUB_ARGV_DIR" <<'PY'
import json, os, sys
d = sys.argv[1]
for f in sorted(os.listdir(d)) if os.path.isdir(d) else []:
    datos = open(os.path.join(d, f), 'rb').read().decode()
    print(json.dumps(datos.split('\0')[:-1] if datos else []))
PY
}

@test "todo sano: ningun aviso y los estados de portal y calify quedan up" {
  run "$C"
  [ "$status" -eq 0 ]
  [ "$(avisos)" -eq 0 ]
  [ "$(ntfy)" -eq 0 ]
  [ "$(cat "$CHEQUEO_ESTADO/portal.estado")" = up ]
  [ "$(cat "$CHEQUEO_ESTADO/calify.estado")" = up ]
  [ "$(cat "$CHEQUEO_ESTADO/tls_portal.estado")" = up ]
}

@test "cada objetivo se pide con su propia URL como argumento separado" {
  "$C"
  run argv_curl
  [[ $output == *"\"$P\""* ]]
  [[ $output == *"\"$K\""* ]]
}

@test "un solo fallo no avisa (antirrebote)" {
  responde "$P" 502
  run "$C"
  [ "$status" -eq 0 ]
  [ "$(avisos)" -eq 0 ]
  [ "$(cat "$CHEQUEO_ESTADO/portal.fallos")" -eq 1 ]
  grep -q 'FALLO portal n=1 http=502' "$CHEQUEO_LOG"
}

@test "dos fallos seguidos: up a down avisa una vez por notify-send y ntfy" {
  responde "$P" 502
  "$C"
  "$C"
  [ "$(avisos)" -eq 1 ]
  [ "$(ntfy)" -eq 1 ]
  grep -q 'CAIDO portal' "$STUB_LOG"
  grep -q 'CAIDO portal' "$CHEQUEO_LOG"
  grep -q 'Title: CAIDO portal' "$STUB_LOG"
  [ "$(cat "$CHEQUEO_ESTADO/portal.estado")" = down ]
  [ "$(cat "$CHEQUEO_ESTADO/calify.estado")" = up ]
}

@test "sin tormenta: una caida larga no repite el aviso" {
  responde "$K" 000 7
  for _ in 1 2 3 4 5 6; do "$C"; done
  [ "$(avisos)" -eq 1 ]
  [ "$(ntfy)" -eq 1 ]
}

@test "down a up avisa la recuperacion una vez y reinicia la cuenta" {
  responde "$P" 502
  "$C"
  "$C"
  sano
  "$C"
  [ "$(avisos)" -eq 2 ]
  grep -q 'RECUPERADO portal' "$STUB_LOG"
  [ "$(cat "$CHEQUEO_ESTADO/portal.estado")" = up ]
  [ "$(cat "$CHEQUEO_ESTADO/portal.fallos")" -eq 0 ]
  "$C"
  [ "$(avisos)" -eq 2 ]
}

@test "un exito entre dos fallos reinicia la cuenta (no cuenta como seguidos)" {
  responde "$P" 502
  "$C"
  sano
  "$C"
  responde "$P" 502
  "$C"
  [ "$(avisos)" -eq 0 ]
}

@test "codigo esperado distinto de 200 (control 404) es sano; otro codigo es fallo" {
  printf '%s\n' "control https://hooks.hefesto-studio.cl/ 404 islas" > "$CHEQUEO_OBJETIVOS"
  responde "https://hooks.hefesto-studio.cl/" 404
  "$C"
  [ "$(cat "$CHEQUEO_ESTADO/control.estado")" = up ]
  responde "https://hooks.hefesto-studio.cl/" 500
  "$C"
  "$C"
  grep -q 'CAIDO control' "$CHEQUEO_LOG"
  grep -q 'esperado=404' "$CHEQUEO_LOG"
}

@test "palabra: 200 sin la palabra en el cuerpo es fallo palabra_ausente; con la palabra es sano" {
  printf '%s\n' "portal $P 200 sitio Application" > "$CHEQUEO_OBJETIVOS"
  responde "$P" 200 0 "pagina-de-error"
  "$C"
  grep -q 'FALLO portal n=1 http=200 palabra_ausente' "$CHEQUEO_LOG"
  responde "$P" 200 0 "Application-up"
  "$C"
  [ "$(cat "$CHEQUEO_ESTADO/portal.fallos")" -eq 0 ]
  [ -z "$(find "$CHEQUEO_ESTADO" -name '.cuerpo.*')" ]
}

@test "TLS: certificado que vence en menos de 14 dias avisa por objetivo con el plazo de 14 dias" {
  STUB_OPENSSL_X509_RC=1 "$C"
  STUB_OPENSSL_X509_RC=1 "$C"
  grep -q 'CAIDO tls_portal' "$CHEQUEO_LOG"
  grep -q 'CAIDO tls_calify' "$CHEQUEO_LOG"
  grep -q 'x509 -noout -checkend 1209600' "$STUB_LOG"
  grep -q 'vence_en_menos_de_14_dias' "$CHEQUEO_LOG"
}

@test "TLS: sin conexion al 443 cuenta como fallo y nombra el host de Hefesto" {
  STUB_OPENSSL_RC=1 "$C"
  STUB_OPENSSL_RC=1 "$C"
  grep -q 'CAIDO tls_portal' "$CHEQUEO_LOG"
  grep -q 'tls_sin_conexion host=hefesto-studio.cl' "$CHEQUEO_LOG"
}

@test "el token del canal ntfy no aparece en ningun argumento de curl ni en el log" {
  responde "$P" 502
  "$C"
  "$C"
  run argv_curl
  [[ $output == *'"--config"'* ]]
  [[ $output != *tema-secreto* ]]
  ! grep -q 'tema-secreto' "$CHEQUEO_LOG"
}

@test "si el canal ntfy falla, queda en el log y el script no se cae" {
  responde "$P" 502
  STUB_NOTIFICAR_RC=22 "$C"
  STUB_NOTIFICAR_RC=22 run "$C"
  [ "$status" -eq 0 ]
  grep -q 'NOTIFICACION_FALLO canal=ntfy' "$CHEQUEO_LOG"
  [ "$(avisos)" -eq 1 ]
}

@test "sin archivo de notificacion configurado solo usa log y notify-send" {
  unset CHEQUEO_NOTIFICAR_ARCHIVO
  responde "$P" 502
  "$C"
  "$C"
  [ "$(avisos)" -eq 1 ]
  [ "$(ntfy)" -eq 0 ]
}

@test "configuracion invalida: sale con 2, dice el motivo y no llama a curl" {
  local caso
  while IFS='|' read -r caso motivo; do
    printf '%s\n' "$caso" > "$CHEQUEO_OBJETIVOS"
    : > "$STUB_LOG"
    run "$C"
    [ "$status" -eq 2 ] || { echo "no salió con 2: $caso"; return 1; }
    [[ $output == *"$motivo"* ]] || { echo "sin motivo $motivo: $output"; return 1; }
    [ ! -s "$STUB_LOG" ]
  done <<'CASOS'
portal http://hefesto-studio.cl/up 200 sitio|url_invalida
portal https://x.cl/;rm 200 sitio|url_invalida
portal https://hefesto-studio.cl/up 20 sitio|codigo_invalido
portal https://hefesto-studio.cl/up 200 tienda|componente_invalido
Portal https://hefesto-studio.cl/up 200 sitio|nombre_invalido
kuma https://hefesto-studio.cl/up 200 sitio|nombre_invalido
portal https://hefesto-studio.cl/up 200 sitio uno dos|linea_invalida
portal https://hefesto-studio.cl/up|linea_invalida
portal https://hefesto-studio.cl/up 200 sitio a;b|palabra_invalida
CASOS
  printf '%s\n%s\n' "portal $P 200 sitio" "portal $K 200 islas" > "$CHEQUEO_OBJETIVOS"
  run "$C"
  [ "$status" -eq 2 ]
  [[ $output == *nombre_invalido* ]]
  printf '# solo comentarios\n\n' > "$CHEQUEO_OBJETIVOS"
  run "$C"
  [ "$status" -eq 2 ]
  [[ $output == *vacios* ]]
  CHEQUEO_OBJETIVOS="$BATS_TEST_TMPDIR/no-existe" run "$C"
  [ "$status" -eq 2 ]
  [[ $output == *ilegibles* ]]
  CHEQUEO_UMBRAL=0 run "$C"
  [ "$status" -eq 2 ]
}

@test "veto: un objetivo con kraftdo (cualquier mayuscula) hace salir con 2 sin chequear nada" {
  for u in https://app.kraftdo.cl/ https://nfc-api.KraftDo.cl/up https://KRAFTDO.example/; do
    printf '%s\n%s\n' "portal $P 200 sitio" "viejo $u 200 sitio" > "$CHEQUEO_OBJETIVOS"
    : > "$STUB_LOG"
    run "$C"
    [ "$status" -eq 2 ]
    [[ $output == *vetado_kraftdo* ]]
    [ ! -s "$STUB_LOG" ]
  done
}

@test "objetivos versionados: validos, sin kraftdo y con cada isla de islas/*.yml que tiene dominio" {
  CHEQUEO_OBJETIVOS="$OBJ_REPO" run "$C"
  [ "$status" -eq 0 ]
  run python3 -I - "$RAIZ" <<'PY'
import glob, os, re, sys, yaml
raiz = sys.argv[1]
hosts = set()
for linea in open(os.path.join(raiz, 'scripts/chequeo-externo.objetivos')):
    linea = linea.strip()
    if not linea or linea.startswith('#'):
        continue
    hosts.add(re.match(r'^\S+ https://([^/:]+)', linea).group(1))
faltan = []
for f in sorted(glob.glob(os.path.join(raiz, 'islas/*.yml'))):
    if os.path.basename(f).startswith('_'):
        continue
    isla = yaml.safe_load(open(f)) or {}
    if isla.get('dominio') and isla['dominio'] not in hosts:
        faltan.append(isla['slug'])
print(' '.join(faltan))
sys.exit(1 if faltan else 0)
PY
  [ "$status" -eq 0 ] || { echo "islas sin objetivo: $output"; return 1; }
}

@test "lo que vigila el chequeo no contiene kraftdo (script, instalador, objetivos, stub y sección del README)" {
  run grep -il kraftdo "$C" "$I" "$OBJ_REPO" "$S/chequeo-curl"
  [ "$status" -eq 1 ]
  seccion=$(awk '/^### Chequeo externo desde el Xeon/{s=1; next} s && /^### /{exit} s' "$RAIZ/README.md")
  [ -n "$seccion" ]
  [[ ${seccion,,} != *kraftdo* ]]
}

# --- latido de Kuma (opcional) ---
kuma_cuerpo() { # kuma_cuerpo <segundos de antigüedad> <status>
  local t
  t=$(date -u -d "-$1 seconds" '+%Y-%m-%d %H:%M:%S.000')
  printf '{"heartbeatList":{"1":[{"status":1,"time":"2000-01-01 00:00:00.000"},{"status":%s,"time":"%s"}]}}' "$2" "$t" > "$STUB_KUMA_CUERPO"
}

preparar_kuma() {
  export STUB_KUMA_CUERPO="$BATS_TEST_TMPDIR/kuma.json"
  export CHEQUEO_KUMA_ARCHIVO="$BATS_TEST_TMPDIR/kuma.curl"
  printf 'url = "http://10.77.0.1:3001/api/status-page/heartbeat/x"\n' > "$CHEQUEO_KUMA_ARCHIVO"
}

@test "kuma: latido fresco y up no avisa" {
  preparar_kuma
  kuma_cuerpo 60 1
  "$C"
  [ "$(avisos)" -eq 0 ]
  [ "$(cat "$CHEQUEO_ESTADO/kuma.estado")" = up ]
}

@test "kuma: latido viejo (mas de 10 min) avisa tras dos pasadas" {
  preparar_kuma
  kuma_cuerpo 1800 1
  "$C"
  "$C"
  grep -q 'CAIDO kuma' "$CHEQUEO_LOG"
  grep -q 'ultimo_latido_hace_mas_de_10_min' "$CHEQUEO_LOG"
}

@test "kuma: latido reciente pero status down avisa; sin respuesta tambien" {
  preparar_kuma
  kuma_cuerpo 30 0
  "$C"
  "$C"
  grep -q 'ultimo_latido_status=0' "$CHEQUEO_LOG"
  : > "$CHEQUEO_LOG"
  STUB_KUMA_RC=7 "$C"
  grep -q 'kuma_sin_respuesta' "$CHEQUEO_LOG"
}

@test "kuma: sin CHEQUEO_KUMA_ARCHIVO no se consulta" {
  "$C"
  ! grep -q 'status-page' "$STUB_LOG"
  [ ! -e "$CHEQUEO_ESTADO/kuma.estado" ]
}

# --- instalador ---
@test "instalador: escribe solo bajo HOME (binario, objetivos, unidades), Description de Hefesto, sin secretos" {
  export HOME="$BATS_TEST_TMPDIR/home"
  mkdir -p "$HOME"
  run "$I" instalar
  [ "$status" -eq 0 ]
  [ -x "$HOME/.local/bin/chequeo-externo" ]
  cmp "$HOME/.local/bin/chequeo-externo" "$C"
  cmp "$HOME/.config/chequeo-externo/objetivos" "$OBJ_REPO"
  [ "$(stat -c %a "$HOME/.config/chequeo-externo")" = 700 ]
  t="$HOME/.config/systemd/user/chequeo-externo.timer"
  s="$HOME/.config/systemd/user/chequeo-externo.service"
  grep -q "^ExecStart=$HOME/.local/bin/chequeo-externo" "$s"
  grep -q '^Type=oneshot' "$s"
  grep -q '^Description=Chequeo externo de disponibilidad de Hefesto' "$s"
  [ -f "$t" ]
  [[ $output == *"systemctl --user enable --now chequeo-externo.timer"* ]]
  run grep -rqiE 'token|bearer|password|ntfy.sh/[a-z]|kraftdo' "$HOME/.config/systemd/user"
  [ "$status" -ne 0 ]
  run find "$HOME" -type f
  [ "$(printf '%s\n' "$output" | grep -vc -e '/.local/bin/' -e '/.config/systemd/user/' -e '/.config/chequeo-externo/')" -eq 0 ]
}

@test "instalador: comandos solo imprime y no escribe nada; argumento invalido sale con 2" {
  export HOME="$BATS_TEST_TMPDIR/home2"
  mkdir -p "$HOME"
  run "$I" comandos
  [ "$status" -eq 0 ]
  [[ $output == *"loginctl enable-linger"* ]]
  [ -z "$(find "$HOME" -type f)" ]
  run "$I" otra
  [ "$status" -eq 2 ]
}

@test "make instalar-chequeo-xeon imprime los comandos y no instala nada" {
  export HOME="$BATS_TEST_TMPDIR/home3"
  mkdir -p "$HOME"
  run make -s -C "$RAIZ" instalar-chequeo-xeon
  [ "$status" -eq 0 ]
  [[ $output == *"chequeo-externo-instalar.sh instalar"* ]]
  [ -z "$(find "$HOME" -type f)" ]
}
```

**`tests/documentacion-desfasada.bats`**: reemplazar los dos tests «chequeo externo: …» (`:27-38`) por exactamente:

```bash
@test "chequeo externo: el README describe los objetivos de Hefesto y ya no dice que esta desfasado" {
  local seccion
  seccion=$(awk '/^### Chequeo externo desde el Xeon/{s=1; next} s && /^### /{exit} s' "$RAIZ/README.md")
  [[ "$seccion" == *"chequeo-externo.objetivos"* ]]
  [[ "$seccion" != *"Desfasado desde la salida"* ]]
}

@test "chequeo externo: el script ya no trae valores por omision de KraftDo y lee la lista de objetivos" {
  run grep -ci kraftdo "$RAIZ/scripts/chequeo-externo.sh"
  [ "$output" = 0 ]
  grep -qF 'CHEQUEO_OBJETIVOS' "$RAIZ/scripts/chequeo-externo.sh"
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 1 --rojo '~/bin/carga-segura observabilidad-encender-t1 -- env PATH=/usr/bin:$PATH bats tests/chequeo-externo.bats tests/documentacion-desfasada.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 1 '~/bin/carga-segura observabilidad-encender-t1 -- env PATH=/usr/bin:$PATH bats tests/chequeo-externo.bats tests/documentacion-desfasada.bats'
```

El rojo se corre con los tests y el stub nuevos y el script viejo. Commit:
`git commit --only -- scripts/chequeo-externo.sh scripts/chequeo-externo.objetivos scripts/chequeo-externo-instalar.sh tests/stubs/chequeo-curl tests/chequeo-externo.bats tests/documentacion-desfasada.bats README.md docs/runbook-v6-doctor-gw.md`.

## Tarea 2: vigilante del vigilante y prioridad baja en el Xeon

Archivos: `scripts/chequeo-externo.sh`, `scripts/chequeo-externo-instalar.sh`, `tests/chequeo-externo.bats` (tests
agregados al final), `README.md` (misma sección).

### Implementación

1. `chequeo-externo.sh`: `VIGILANTE_ARCHIVO="${CHEQUEO_VIGILANTE_ARCHIVO:-}"`. Antes del `exit 0` final, si no está
   vacío, `vigilante`:
   - ilegible → `log "VIGILANTE_FALLO motivo=archivo_ilegible"`;
   - toma la **primera** línea que calce `^url[[:space:]]*=[[:space:]]*"(https://[A-Za-z0-9.-]+(/[A-Za-z0-9._~-]+)+)"[[:space:]]*$`;
     si no hay → `log "VIGILANTE_FALLO motivo=archivo_invalido"`;
   - si hay: `printf 'url = "%s"\n' "$u" | "$CURL" -fsS -m 10 -o /dev/null --config -` (la URL viaja por stdin, nunca
     por argv); si falla → `log "VIGILANTE_FALLO motivo=curl"`. Nunca escribe la URL en el log.
   El ping es «el sondeo terminó una pasada completa»: con la configuración inválida (salida 2) no hay ping, y
   Healthchecks avisa al vencer su plazo. La salida sigue siendo 0.
2. `chequeo-externo-instalar.sh`, servicio: agregar bajo `[Service]` exactamente `Nice=19`, `CPUWeight=1`, `IOWeight=1`,
   `MemoryMax=256M`, `TimeoutStartSec=4min`. Timer: `OnUnitActiveSec=1min` (antes 5min) y `AccuracySec=10s`, así dos
   fallos seguidos avisan en menos de 3 minutos (propuesta B3, «Hecho cuando»). `comandos` agrega: crear un chequeo en
   Healthchecks.io con período 1 min y gracia 5 min, guardar su URL en `~/.config/chequeo-externo/vigilante.curl`
   (0600, `url = "https://hc-ping.com/<uuid>"`) y el drop-in `Environment=CHEQUEO_VIGILANTE_ARCHIVO=%h/.config/chequeo-externo/vigilante.curl`.
3. **O7, qué despierta de noche**: `cargar_objetivos` guarda también `O_COMPONENTE`. Nueva variable
   `URGENTE="${CHEQUEO_URGENTE:-sitio central}"` (lista de componentes; cada palabra debe ser uno de los cuatro
   componentes, si no → salida 2 `chequeo-externo: CHEQUEO_URGENTE invalido`). `notificar` recibe un tercer argumento
   `prioridad` (`urgent` o `default`) y lo manda como `-H "Priority: <prioridad>"` al canal ntfy (no es secreto: va en
   argv). Es `urgent` solo un `CAIDO` de un objetivo cuyo componente está en `URGENTE` o un `CAIDO kuma` (el nodo sin
   latido = plataforma caída). `CAIDO tls_*`, `CAIDO` de otros componentes y todo `RECUPERADO` van `default`. El riesgo
   de pérdida de datos (respaldo viejo, restauración fallida, disco) no pasa por este script: lo envía el nodo (carril
   `ic08-alertas-salen`) y la restauración fuera del nodo (plan `restauracion-app-viva`).
4. `README.md`: «Límites» dice que la caída del Xeon la avisa Healthchecks por correo, y documenta la prioridad baja y
   `CHEQUEO_URGENTE`.

### Tests de aceptación (agregar al final de `tests/chequeo-externo.bats`)

```bash
# --- O7: solo la plataforma caída despierta ---
@test "O7: caida del sitio o del nodo (kuma) va urgent; una isla, un TLS o una recuperacion van default" {
  responde "$P" 502
  "$C"
  "$C"
  grep -q 'Title: CAIDO portal.*Priority: urgent\|Priority: urgent.*Title: CAIDO portal' "$STUB_LOG"
  : > "$STUB_LOG"
  sano
  "$C"
  grep 'RECUPERADO portal' "$STUB_LOG" | grep -q 'Priority: default'
  : > "$STUB_LOG"
  responde "$K" 503
  "$C"
  "$C"
  grep 'CAIDO calify' "$STUB_LOG" | grep -q 'Priority: default'
  : > "$STUB_LOG"
  sano
  STUB_OPENSSL_X509_RC=1 "$C"
  STUB_OPENSSL_X509_RC=1 "$C"
  grep 'CAIDO tls_portal' "$STUB_LOG" | grep -q 'Priority: default'
  ! grep 'CAIDO tls_portal' "$STUB_LOG" | grep -q 'Priority: urgent'
}

@test "O7: CHEQUEO_URGENTE cambia que componentes despiertan y un valor raro sale con 2" {
  responde "$K" 503
  CHEQUEO_URGENTE="islas" "$C"
  CHEQUEO_URGENTE="islas" "$C"
  grep 'CAIDO calify' "$STUB_LOG" | grep -q 'Priority: urgent'
  CHEQUEO_URGENTE="todo" run "$C"
  [ "$status" -eq 2 ]
}
```

Nota: el stub registra la línea `curl $*` en `STUB_LOG`, así que `Title:` y `Priority:` de una misma notificación
quedan en la misma línea.

```bash
# --- vigilante del vigilante (Healthchecks) y prioridad ---
preparar_vigilante() {
  export CHEQUEO_VIGILANTE_ARCHIVO="$BATS_TEST_TMPDIR/vigilante.curl"
  printf '# ping de Healthchecks\nurl = "https://hc-ping.com/0f1e2d3c-uuid-secreto"\n' > "$CHEQUEO_VIGILANTE_ARCHIVO"
}

@test "vigilante: tras una pasada completa hace UN ping con la URL por stdin, nunca en argv ni en el log" {
  preparar_vigilante
  responde "$P" 502
  run "$C"
  [ "$status" -eq 0 ]
  [ "$(find "$STUB_CURL_DIR" -name 'vigilante.*' | wc -l)" -eq 1 ]
  grep -qx 'url = "https://hc-ping.com/0f1e2d3c-uuid-secreto"' "$STUB_CURL_DIR/vigilante.1"
  run argv_curl
  [[ $output == *'["-fsS", "-m", "10", "-o", "/dev/null", "--config", "-"]'* ]]
  [[ $output != *uuid-secreto* ]]
  ! grep -q 'uuid-secreto' "$CHEQUEO_LOG"
}

@test "vigilante: sin archivo configurado no hay ping" {
  "$C"
  [ "$(find "$STUB_CURL_DIR" -name 'vigilante.*' 2> /dev/null | wc -l)" -eq 0 ]
}

@test "vigilante: con la configuracion de objetivos invalida no hay ping (Healthchecks avisa por plazo vencido)" {
  preparar_vigilante
  printf '%s\n' "portal http://x 200 sitio" > "$CHEQUEO_OBJETIVOS"
  run "$C"
  [ "$status" -eq 2 ]
  [ "$(find "$STUB_CURL_DIR" -name 'vigilante.*' 2> /dev/null | wc -l)" -eq 0 ]
}

@test "vigilante: archivo ilegible, invalido o ping fallido quedan en el log sin la URL y la salida es 0" {
  export CHEQUEO_VIGILANTE_ARCHIVO="$BATS_TEST_TMPDIR/no-existe.curl"
  run "$C"
  [ "$status" -eq 0 ]
  grep -q 'VIGILANTE_FALLO motivo=archivo_ilegible' "$CHEQUEO_LOG"
  printf 'url = "http://hc-ping.com/x"\n' > "$BATS_TEST_TMPDIR/malo.curl"
  CHEQUEO_VIGILANTE_ARCHIVO="$BATS_TEST_TMPDIR/malo.curl" run "$C"
  [ "$status" -eq 0 ]
  grep -q 'VIGILANTE_FALLO motivo=archivo_invalido' "$CHEQUEO_LOG"
  preparar_vigilante
  STUB_VIGILANTE_RC=22 run "$C"
  [ "$status" -eq 0 ]
  grep -q 'VIGILANTE_FALLO motivo=curl' "$CHEQUEO_LOG"
  ! grep -q 'uuid-secreto' "$CHEQUEO_LOG"
}

@test "instalador: servicio con prioridad baja y tope de memoria; timer cada minuto" {
  export HOME="$BATS_TEST_TMPDIR/home4"
  mkdir -p "$HOME"
  "$I" instalar > /dev/null
  s="$HOME/.config/systemd/user/chequeo-externo.service"
  t="$HOME/.config/systemd/user/chequeo-externo.timer"
  for l in Nice=19 CPUWeight=1 IOWeight=1 MemoryMax=256M TimeoutStartSec=4min; do
    grep -qx "$l" "$s" || { echo "falta $l"; return 1; }
  done
  grep -qx 'OnUnitActiveSec=1min' "$t"
  ! grep -q 'OnUnitActiveSec=5min' "$t"
}

@test "instalador: comandos explica el vigilante de Healthchecks sin ninguna URL real" {
  run "$I" comandos
  [ "$status" -eq 0 ]
  [[ $output == *"CHEQUEO_VIGILANTE_ARCHIVO"* ]]
  [[ $output == *"vigilante.curl"* ]]
  [[ $output != *"hc-ping.com/"[0-9a-f]* ]]
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 2 --rojo '~/bin/carga-segura observabilidad-encender-t2 -- env PATH=/usr/bin:$PATH bats tests/chequeo-externo.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 2 '~/bin/carga-segura observabilidad-encender-t2 -- env PATH=/usr/bin:$PATH bats tests/chequeo-externo.bats'
```

Commit: `git commit --only -- scripts/chequeo-externo.sh scripts/chequeo-externo-instalar.sh tests/chequeo-externo.bats README.md`.

## Tarea 3: volcados cada 6 horas (decisión de César, O9) y aviso de respaldo viejo a las 7 h

Archivos: `roles/respaldos/defaults/main.yml`, `roles/respaldos/templates/general.env.j2`,
`roles/respaldos/files/respaldo`, `tests/respaldos-6h.bats` (nuevo), `README.md` (subsección de frecuencias).

**Orden con `respaldos-encender`**: su Tarea 2 toca `cmd_forget` y su Tarea 3 `cargar_backend`. Si ese carril ya
está construido cuando empieces esta tarea, primero `git merge --no-edit feature/respaldos-encender` (merge local,
sin push) y aplica estos cambios encima; si no, hazlos sobre la base y el que integre después resuelve un conflicto de
una línea en `cargar_backend`.

### Implementación

1. `defaults/main.yml`: `respaldos_calendario_backup: "*-*-* 00/6:30:00"` (00:30, 06:30, 12:30, 18:30) y
   `respaldos_aleatorio_backup: 30min`, con el comentario «Cada 6 h en todos los planes (decisión de César,
   2026-12-01): RPO de 6 h. respaldo-kraftdo.timer ya no existe en Contabo». Nueva `respaldos_max_horas: 7` (un
   respaldo de más de 7 h es `RESPALDO_ANTIGUO`; antes 26).
2. `general.env.j2`: línea `RESPALDOS_MAX_HORAS={{ respaldos_max_horas | int }}`. En `respaldo`, `cargar_backend`
   admite la clave `RESPALDOS_MAX_HORAS` (validada `^[0-9]{1,3}$`, si no se ignora) y `:331` sigue con 26 como valor por
   omisión cuando falta (los tests existentes escriben `general.env` sin ella).
3. `politica()` (`respaldo:257-261`): cada plan antepone `--keep-last 4` (las cuatro copias de las últimas 24 h). El
   techo de 35 diarios de la Ley 21.719 no cambia (`tests/respaldos.bats:362-376` sigue verde).
4. Ningún texto nuevo menciona restauración a un punto en el tiempo: el RPO declarado es 6 h.

### Tests de aceptación (crear `tests/respaldos-6h.bats`)

```bash
#!/usr/bin/env bats
# Volcados cada 6 h (decisión de César 2026-12-01, O9): calendario, aviso de respaldo viejo a las 7 h y retención que
# conserva las cuatro copias del día. Sin restic real: solo defaults, plantilla y la función politica.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/respaldos"

@test "calendario del respaldo: cada 6 horas con aleatorio de 30 min" {
  run python3 -I -c 'import sys, yaml; d = yaml.safe_load(open(sys.argv[1]));
print(d["respaldos_calendario_backup"], d["respaldos_aleatorio_backup"], d["respaldos_max_horas"])' "$R/defaults/main.yml"
  [ "$status" -eq 0 ]
  [ "$output" = "*-*-* 00/6:30:00 30min 7" ]
}

@test "systemd acepta el calendario y dispara cuatro veces por dia" {
  command -v systemd-analyze > /dev/null || skip "sin systemd-analyze"
  run systemd-analyze calendar --iterations=4 '*-*-* 00/6:30:00'
  [ "$status" -eq 0 ]
  [ "$(printf '%s\n' "$output" | grep -cE '(00|06|12|18):30:00')" -eq 4 ]
}

@test "general.env lleva RESPALDOS_MAX_HORAS del default" {
  renderizar "$R/templates/general.env.j2" "$BATS_TEST_TMPDIR/g" -e "@$R/defaults/main.yml"
  grep -qx 'RESPALDOS_MAX_HORAS=7' "$BATS_TEST_TMPDIR/g"
}

@test "respaldo lee RESPALDOS_MAX_HORAS y conserva 26 como valor por omision" {
  grep -q 'RESPALDOS_MAX_HORAS' "$R/files/respaldo"
  grep -qF 'max_horas=${RESPALDOS_MAX_HORAS:-26}' "$R/files/respaldo"
}

@test "politica: cada plan conserva las 4 ultimas copias ademas de sus diarios, semanales y mensuales" {
  run bash -c 'eval "$(sed -n "/^politica() {/,/^}/p" "$1")"; for p in basico intermedio premium; do PLAN=$p; politica "$p" > /dev/null 2>&1 || true; printf "%s|%s\n" "$p" "${POLITICA[*]}"; done' _ "$R/files/respaldo"
  [ "$status" -eq 0 ]
  [[ $output == *"basico|--keep-last 4 --keep-daily 7"* ]]
  [[ $output == *"intermedio|--keep-last 4 --keep-daily 7 --keep-weekly 4"* ]]
  [[ $output == *"premium|--keep-last 4 --keep-daily 7 --keep-weekly 4 --keep-monthly 3"* ]]
}
```

Nota: si `politica` lee el plan de otra variable que `$1`/`PLAN`, ajusta solo la invocación del test (no lo que
compara) y dilo en el commit.

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 3 --rojo '~/bin/carga-segura observabilidad-encender-t3 -- env PATH=/usr/bin:$PATH bats tests/respaldos-6h.bats tests/respaldos.bats tests/respaldos-rol.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 3 '~/bin/carga-segura observabilidad-encender-t3 -- env PATH=/usr/bin:$PATH bats tests/respaldos-6h.bats tests/respaldos.bats tests/respaldos-rol.bats'
```

Si un test existente fijaba `01:30:00` o `--keep-daily 7` como primer argumento, actualiza solo ese valor esperado.
Commit: `git commit --only -- roles/respaldos/defaults/main.yml roles/respaldos/templates/general.env.j2 roles/respaldos/files/respaldo tests/respaldos-6h.bats README.md` (más los tests existentes ajustados).

## Tarea 4: Uptime Kuma encendido en Contabo (paso 1) y compuerta `make monitoreo-listo`

Archivos: `group_vars/contabo/vars.yml` (bloque al final), `scripts/monitoreo-listo.sh` (nuevo, 0755), `Makefile`
(target `monitoreo-listo` y `.PHONY`), `tests/monitoreo-listo.bats` (nuevo), `README.md` («Monitoreo con Uptime Kuma»:
runbook de los dos pasos y del status page que lee el Xeon).

### Implementación

1. Al **final** de `group_vars/contabo/vars.yml`:

   ```yaml
   # --- Uptime Kuma (rol monitoreo; plan observabilidad-encender) ------------------------------------------------
   # Paso 1: Kuma por la VPN. El Xeon lee su status page (chequeo-externo, CHEQUEO_KUMA_ARCHIVO): si Contabo cae, el
   # Xeon avisa. Paso 2 (César): crear el push monitor, cargar monitoreo_push_url en sops y poner el latido en true.
   # Antes del apply: `docker buildx imagetools inspect` del digest (roles/monitoreo/defaults) y
   # monitoreo_digest_verificado: true. `make monitoreo-listo` dice qué falta.
   monitoreo_activo: true
   monitoreo_latido_activo: false
   monitoreo_digest_verificado: false
   ```

2. `scripts/monitoreo-listo.sh [servidor]` (por omisión `contabo`; raíz del repo por `MONITOREO_LISTO_RAIZ` o la del
   script). Servidor que no calza `^[a-z][a-z0-9_-]{0,30}$` o sin `group_vars/<s>/vars.yml` → salida 2. Lee vars con
   `python3 -I` y `yaml.safe_load`; de `secretos.sops.yaml` **solo los nombres de clave de primer nivel** (sin llamar a
   sops; descarta `sops`). Imprime una línea por falta y sale 1 si hay alguna, o `LISTO` y 0:
   - `FALTA monitoreo_activo` si no es `true`;
   - `FALTA monitoreo_digest_verificado` si no es `true`;
   - con `monitoreo_latido_activo: true`: `FALTA monitoreo_push_url (sops)` si la clave no está;
   - con `monitoreo_latido_activo` distinto de `true`: imprime `AVISO latido apagado (paso 2)` (no cuenta como falta).
   Nunca imprime un valor.
3. `Makefile`: `monitoreo-listo: ; @scripts/monitoreo-listo.sh $(SERVIDOR)` (con `SERVIDOR ?= contabo` si no existe ya)
   y el nombre en `.PHONY`.

### Tests de aceptación (crear `tests/monitoreo-listo.bats`)

```bash
#!/usr/bin/env bats
# Compuerta de Uptime Kuma (scripts/monitoreo-listo.sh): lee vars y SOLO los nombres de clave del sops; nunca valores.
bats_require_minimum_version 1.5.0
load ayudante

M="$RAIZ/scripts/monitoreo-listo.sh"

setup() {
  export MONITOREO_LISTO_RAIZ="$BATS_TEST_TMPDIR/repo"
  mkdir -p "$MONITOREO_LISTO_RAIZ/group_vars/prueba"
}

# servidor <activo> <verificado> <latido> [claves sops…]
servidor() {
  local d="$MONITOREO_LISTO_RAIZ/group_vars/prueba"
  printf 'monitoreo_activo: %s\nmonitoreo_digest_verificado: %s\nmonitoreo_latido_activo: %s\n' "$1" "$2" "$3" > "$d/vars.yml"
  shift 3
  {
    for k in "$@"; do printf '%s: ENC[AES256_GCM,data:VALOR-SECRETO-%s,type:str]\n' "$k" "$k"; done
    printf 'sops:\n  age: []\n'
  } > "$d/secretos.sops.yaml"
}

@test "todo listo con el latido apagado: LISTO, aviso del paso 2 y salida 0" {
  servidor true true false
  run "$M" prueba
  [ "$status" -eq 0 ]
  [[ $output == *LISTO* ]]
  [[ $output == *"AVISO latido apagado (paso 2)"* ]]
}

@test "kuma apagado o digest sin verificar: una linea FALTA por cada cosa y salida 1" {
  servidor false false false
  run "$M" prueba
  [ "$status" -eq 1 ]
  [[ $output == *"FALTA monitoreo_activo"* ]]
  [[ $output == *"FALTA monitoreo_digest_verificado"* ]]
  [[ $output != *LISTO* ]]
}

@test "latido encendido sin la push URL en sops: FALTA; con la clave: LISTO; nunca imprime valores" {
  servidor true true true otra_clave
  run "$M" prueba
  [ "$status" -eq 1 ]
  [[ $output == *"FALTA monitoreo_push_url (sops)"* ]]
  servidor true true true monitoreo_push_url
  run "$M" prueba
  [ "$status" -eq 0 ]
  [[ $output == *LISTO* ]]
  [[ $output != *VALOR-SECRETO* ]]
  [[ $output != *ENC\[* ]]
}

@test "servidor invalido o inexistente: salida 2" {
  run "$M" '../etc'
  [ "$status" -eq 2 ]
  run "$M" nadie
  [ "$status" -eq 2 ]
}

@test "contabo: Kuma encendido (paso 1), latido apagado y digest pendiente de verificar (decision de Cesar)" {
  run python3 -I -c 'import sys, yaml; v = yaml.safe_load(open(sys.argv[1]));
print(v.get("monitoreo_activo"), v.get("monitoreo_latido_activo"), v.get("monitoreo_digest_verificado"))' \
    "$RAIZ/group_vars/contabo/vars.yml"
  [ "$status" -eq 0 ]
  [ "$output" = "True False False" ]
}

@test "make monitoreo-listo usa el script y por omision mira contabo" {
  grep -qE '^monitoreo-listo:' "$RAIZ/Makefile"
  grep -qE 'scripts/monitoreo-listo\.sh' "$RAIZ/Makefile"
  grep -qE '^\.PHONY:.*monitoreo-listo|^[[:space:]].*monitoreo-listo' "$RAIZ/Makefile"
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 4 --rojo '~/bin/carga-segura observabilidad-encender-t4 -- env PATH=/usr/bin:$PATH bats tests/monitoreo-listo.bats tests/monitoreo.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 4 '~/bin/carga-segura observabilidad-encender-t4 -- env PATH=/usr/bin:$PATH bats tests/monitoreo-listo.bats tests/monitoreo.bats'
```

`tests/monitoreo.bats` va en el verde para comprobar que el rol acepta `monitoreo_activo: true` sin latido. Si
`tests/multi-servidor.bats` o la validación de vars marca la clave nueva `monitoreo_digest_verificado`, agrégala donde
ese test liste variables permitidas (no en secretos). Commit:
`git commit --only -- group_vars/contabo/vars.yml scripts/monitoreo-listo.sh Makefile tests/monitoreo-listo.bats README.md`.

## Tarea 5: guarda de deriva en modo solo-aviso, independiente del host de tenants

Archivos: `roles/tenants_host/tasks/deriva.yml` (nuevo), `roles/tenants_host/tasks/main.yml`,
`roles/tenants_host/defaults/main.yml`, `roles/tenants_host/templates/deriva.conf.j2`, `tests/deriva-solo-aviso.bats`
(nuevo), `README.md` («Guarda de deriva»: modo solo-aviso y cómo encenderlo).

### Implementación

1. Defaults: `tenants_host_deriva_solo_aviso_activo: false`, con el comentario: «Instala SOLO la guarda de deriva con
   DETENER=0 aunque tenants_host_activo sea false (Contabo). Antes de encenderlo, registrar los MVP de Coolify como
   servicios (tenants_host_deriva_servicios) o se recibe un CONTENEDOR_RIESGOSO sin_client_id por cada uno.
   Encenderlo es decisión de César.»
2. `deriva.conf.j2`: `DETENER={{ 1 if (tenants_host_deriva_detener | bool and tenants_host_activo | bool) else 0 }}`.
   En el modo completo no cambia nada; en el independiente siempre 0.
3. `tasks/deriva.yml`: **mueve** sin cambiar sus nombres las tareas «Instalar la configuración de la guarda de
   deriva», «Instalar las unidades de la guarda de deriva» y «Habilitar la guarda de deriva» (hoy en `main.yml:425-443`
   y `:469-475`), precedidas por «Instalar el script de la guarda de deriva» (copia de `hefesto-deriva` a
   `/usr/local/sbin/hefesto-deriva`, root 0755), «Crear los directorios de la guarda de deriva» (`/etc/hefesto` 0755,
   `/var/lib/hefesto/tenants` y `/var/lib/hefesto/servicios` 0700, root) y un `meta: flush_handlers` entre unidades y
   habilitación. En el modo completo esas copias son idempotentes con las de `main.yml` (mismo destino, contenido y modo).
4. `main.yml`: dentro del bloque de `tenants_host_activo`, en el lugar donde estaban, `include_tasks: deriva.yml`
   (nombre «Guarda de deriva (modo completo)»). Fuera de él, justo después, un bloque «Guarda de deriva solo-aviso
   (sin host de tenants)» con `when: (not (tenants_host_activo | bool)) and (tenants_host_deriva_solo_aviso_activo | bool)`
   que primero comprueba `/usr/local/lib/alertas.sh` (assert con el mismo mensaje que el bloque completo), crea
   `/run/hefesto` (tmpfiles y ahora, como `:177-190`), instala `/etc/hefesto/subdirectorios.conf` desde su plantilla y
   hace `include_tasks: deriva.yml`. Y un bloque «Retirar la guarda de deriva (apagada)» con
   `when: (not (tenants_host_activo | bool)) and (not (tenants_host_deriva_solo_aviso_activo | bool))` que detiene y
   deshabilita `hefesto-deriva.service` y `hefesto-deriva-barrido.timer` con `failed_when: false` (pueden no existir).
5. `group_vars/contabo/vars.yml` **no** cambia en esta tarea.

### Tests de aceptación (crear `tests/deriva-solo-aviso.bats`)

```bash
#!/usr/bin/env bats
# Guarda de deriva independiente del host de tenants: en modo solo-aviso nunca detiene (DETENER=0), se instala sin
# tenants_host_activo y queda apagada por omisión. Solo render local y estructura de tareas: nada contra un host.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/tenants_host"

# tareas_json <archivo>: lista plana (con bloques) de {name, when, include} en JSON, una por línea.
tareas_json() {
  python3 -I - "$1" <<'PY'
import json, sys, yaml
def plano(ts, padre_when=None):
    for t in ts or []:
        w = t.get('when')
        yield {'name': t.get('name'), 'when': w if w is not None else padre_when,
               'include': t.get('ansible.builtin.include_tasks') or t.get('include_tasks')}
        for k in ('block', 'rescue', 'always'):
            yield from plano(t.get(k), w if w is not None else padre_when)
for t in plano(yaml.safe_load(open(sys.argv[1]))):
    print(json.dumps(t, ensure_ascii=False))
PY
}

@test "por omision la guarda independiente esta apagada y contabo no la enciende" {
  run python3 -I -c 'import sys, yaml; print(yaml.safe_load(open(sys.argv[1]))["tenants_host_deriva_solo_aviso_activo"])' "$R/defaults/main.yml"
  [ "$output" = False ]
  ! grep -q 'tenants_host_deriva_solo_aviso_activo' "$RAIZ/group_vars/contabo/vars.yml"
}

@test "deriva.conf: sin host de tenants DETENER=0 aunque detener sea true; con host de tenants, 1" {
  renderizar "$R/templates/deriva.conf.j2" "$BATS_TEST_TMPDIR/a" -e "@$R/defaults/main.yml" \
    -e tenants_host_activo=false -e tenants_host_deriva_detener=true
  grep -qx 'DETENER=0' "$BATS_TEST_TMPDIR/a"
  renderizar "$R/templates/deriva.conf.j2" "$BATS_TEST_TMPDIR/b" -e "@$R/defaults/main.yml" \
    -e tenants_host_activo=true -e tenants_host_deriva_detener=true
  grep -qx 'DETENER=1' "$BATS_TEST_TMPDIR/b"
  renderizar "$R/templates/deriva.conf.j2" "$BATS_TEST_TMPDIR/c" -e "@$R/defaults/main.yml" \
    -e tenants_host_activo=true -e tenants_host_deriva_detener=false
  grep -qx 'DETENER=0' "$BATS_TEST_TMPDIR/c"
}

@test "deriva.yml instala script, directorios, conf y unidades, y habilita guarda y barrido" {
  run tareas_json "$R/tasks/deriva.yml"
  [ "$status" -eq 0 ]
  for n in 'Instalar el script de la guarda de deriva' 'Crear los directorios de la guarda de deriva' \
    'Instalar la configuración de la guarda de deriva' 'Instalar las unidades de la guarda de deriva' \
    'Habilitar la guarda de deriva'; do
    [[ $output == *"\"name\": \"$n\""* ]] || { echo "falta: $n"; return 1; }
  done
  grep -q 'hefesto-deriva-barrido.timer' "$R/tasks/deriva.yml"
  grep -q '/var/lib/hefesto/servicios' "$R/tasks/deriva.yml"
}

@test "main.yml incluye deriva.yml en el modo completo y en el solo-aviso, con condiciones excluyentes" {
  run tareas_json "$R/tasks/main.yml"
  [ "$status" -eq 0 ]
  completo=$(printf '%s\n' "$output" | grep '"include": "deriva.yml"' | grep -c '"when": "tenants_host_activo | bool"' || true)
  [ "$completo" -eq 1 ]
  solo=$(printf '%s\n' "$output" | grep '"include": "deriva.yml"' | grep 'not (tenants_host_activo | bool)' | grep -c 'tenants_host_deriva_solo_aviso_activo' || true)
  [ "$solo" -eq 1 ]
  [ "$(printf '%s\n' "$output" | grep -c '"include": "deriva.yml"')" -eq 2 ]
}

@test "las tareas de la guarda ya no estan duplicadas a mano en main.yml" {
  [ "$(grep -c 'name: Instalar la configuración de la guarda de deriva' "$R/tasks/main.yml")" -eq 0 ]
  [ "$(grep -c 'name: Habilitar la guarda de deriva' "$R/tasks/main.yml")" -eq 0 ]
}

@test "apagada del todo: un bloque retira guarda y barrido sin fallar si no existen" {
  run tareas_json "$R/tasks/main.yml"
  linea=$(printf '%s\n' "$output" | grep '"name": "Retirar la guarda de deriva (apagada)"')
  [[ $linea == *'not (tenants_host_activo | bool)'* ]]
  [[ $linea == *'not (tenants_host_deriva_solo_aviso_activo | bool)'* ]]
  python3 -I - "$R/tasks/main.yml" <<'PY'
import sys, yaml
def buscar(ts):
    for t in ts or []:
        if t.get('name') == 'Retirar la guarda de deriva (apagada)':
            return t
        for k in ('block', 'rescue', 'always'):
            r = buscar(t.get(k))
            if r:
                return r
t = buscar(yaml.safe_load(open(sys.argv[1])))
texto = yaml.safe_dump(t)
assert 'hefesto-deriva.service' in texto and 'hefesto-deriva-barrido.timer' in texto, texto
assert 'failed_when: false' in texto, texto
PY
}

@test "el modo solo-aviso exige la biblioteca de alertas y /run/hefesto antes de incluir deriva.yml" {
  python3 -I - "$R/tasks/main.yml" <<'PY'
import sys, yaml
ts = yaml.safe_load(open(sys.argv[1]))
b = next(t for t in ts if t.get('name') == 'Guarda de deriva solo-aviso (sin host de tenants)')
nombres = [x.get('name', '') for x in b['block']]
texto = yaml.safe_dump(b)
assert '/usr/local/lib/alertas.sh' in texto, texto
assert '/run/hefesto' in texto, texto
assert 'subdirectorios.conf' in texto, texto
inc = [i for i, x in enumerate(b['block']) if (x.get('ansible.builtin.include_tasks') or x.get('include_tasks')) == 'deriva.yml']
assert inc and inc[0] == len(b['block']) - 1, nombres
PY
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 5 --rojo '~/bin/carga-segura observabilidad-encender-t5 -- env PATH=/usr/bin:$PATH bats tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 5 '~/bin/carga-segura observabilidad-encender-t5 -- env PATH=/usr/bin:$PATH bats tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats'
```

`tests/tenants-host.bats` y `tests/deriva.bats` van completos en el verde: si alguno buscaba las tareas movidas en
`main.yml`, apúntalo a `deriva.yml` sin cambiar lo que comprueba. Commit:
`git commit --only -- roles/tenants_host/tasks/deriva.yml roles/tenants_host/tasks/main.yml roles/tenants_host/defaults/main.yml roles/tenants_host/templates/deriva.conf.j2 tests/deriva-solo-aviso.bats README.md` (más los tests existentes que hubo que reapuntar).

## Tarea 6: documento de operación y continuidad (O1, O2, O4–O9) y Cloudflare como punto único de falla

Archivos: `docs/operacion-continuidad.md` (nuevo), `docs/plantillas/posmortem.md` (nuevo),
`docs/plantillas/aviso-brecha.md` (nuevo), `tests/operacion-continuidad.bats` (nuevo), `README.md` (un enlace en el
índice de documentos).

Decisiones de César (2026-12-01): O1–O9 se hacen tal como vienen en la propuesta
(`~/Dev/reports/personal/pu-observabilidad-propuesta-20261201.md` §3); volcados cada 6 h; la restauración a un punto en
el tiempo **no se menciona** en ningún texto; Cloudflare se declara punto único de falla.

### Implementación

`docs/operacion-continuidad.md` con estas secciones (encabezados exactos), en español y sin datos de clientes:

1. `## Objetivos por plan (O1)`: tabla Básico / Intermedio / Premium con disponibilidad 99,5 % mensual en todo plan;
   RPO **6 h** en los tres (volcados cada 6 h, Tarea 3, decisión de César);
   RTO 1 día hábil / 8 h hábiles / 4 h hábiles **sin publicar** hasta tener cobertura. Medición: disponibilidad con el
   sondeo externo de 1 minuto (plan `vigia-externo`), RPO = ahora − último respaldo, RTO = duración de la última
   restauración completa (plan `restauracion-app-viva`).
2. `## Sin SLA con créditos (O2)`: solo objetivos publicados; sin créditos.
3. `## Dónde viven el sondeo y la página pública (O3)`: VPS mínimo de otro proveedor con Uptime Kuma (plan
   `vigia-externo`); el Xeon queda como segunda vista (`chequeo-externo`).
4. `## Segunda copia inmutable (O4)`: Hetzner Object Storage en modo COMPLIANCE, en **otra cuenta**, antes de la
   primera venta (a más tardar, antes del primer Premium). Activarla, el Bucket Lock de R2 y las credenciales: César.
5. `## Simulacros (O5)`: S1 pérdida del VPS (semestral), S2 llave fuera de línea (anual), con guion, cronómetro y acta en
   `~/Dev/reports/personal/`; fechas fijas: primer S1 y S2 antes de la primera venta.
6. `## Aviso de brecha al Dueño (O6)`: 24 h el aviso y 48 h el informe, con revisión de abogado; plantilla
   `docs/plantillas/aviso-brecha.md`; arts. 14 sexies y 15 bis de la Ley 21.719.
7. `## Qué despierta de noche (O7)`: solo plataforma caída (sitio, Central, nodo sin latido) o riesgo de pérdida de
   datos (respaldo de más de 7 h, restauración fallida, disco lleno en menos de 48 h); lo demás va al resumen diario.
   Se implementa con la prioridad `urgent` del canal (Tarea 2, `CHEQUEO_URGENTE`).
8. `## Posmortems (O8)`: se publican los que tuvieron impacto en clientes, sin datos de clientes; plantilla
   `docs/plantillas/posmortem.md` (sin culpables: línea de tiempo, impacto, causa, qué funcionó, acciones con dueño).
9. `## Volcados y punto de recuperación (O9)`: volcado cada 6 h; el punto de recuperación más reciente posible es el
   último volcado. No se ofrece ninguna otra capacidad de recuperación.
10. `## Cloudflare, punto único de falla`: declara que en una sola cuenta de Cloudflare viven el DNS de
    `hefesto-studio.cl`, el proxy y WAF, el túnel de `calify` (`islas/calify.yml:8` `entrada: tunel`), el certificado de
    origen y los respaldos en R2. Si la cuenta se suspende o Cloudflare cae: los sitios y el panel dejan de responder
    aunque Contabo esté sano, el túnel corta `calify`, y los respaldos de R2 quedan inaccesibles (no perdidos) mientras
    dure. Qué queda: la segunda copia en Hetzner (O4), el sondeo externo (avisa) y el procedimiento de mover el DNS a
    otro proveedor (S4 en papel, anual). Mientras no exista la segunda copia, una suspensión de la cuenta deja sin
    respaldo accesible.

`docs/plantillas/posmortem.md` y `docs/plantillas/aviso-brecha.md`: esqueletos con los campos de los puntos 6 y 8 y la
advertencia «sin datos de clientes ni de personas».

### Tests de aceptación (crear `tests/operacion-continuidad.bats`)

```bash
#!/usr/bin/env bats
# Operación y continuidad: O1–O9 como los decidió César (2026-12-01), Cloudflare declarado punto único de falla y
# ninguna promesa de restauración a un punto en el tiempo en los textos del repo.
bats_require_minimum_version 1.5.0
load ayudante

D="$RAIZ/docs/operacion-continuidad.md"

seccion() { awk -v t="$1" 'index($0, t) == 1 {s=1; next} s && /^## /{exit} s' "$D"; }

@test "existen las diez secciones con sus encabezados exactos" {
  for t in '## Objetivos por plan (O1)' '## Sin SLA con créditos (O2)' \
    '## Dónde viven el sondeo y la página pública (O3)' '## Segunda copia inmutable (O4)' '## Simulacros (O5)' \
    '## Aviso de brecha al Dueño (O6)' '## Qué despierta de noche (O7)' '## Posmortems (O8)' \
    '## Volcados y punto de recuperación (O9)' '## Cloudflare, punto único de falla'; do
    grep -qxF "$t" "$D" || { echo "falta: $t"; return 1; }
  done
}

@test "O1: 99,5 %, RPO de 6 h en los tres planes y el RTO de Premium sin publicar" {
  s=$(seccion '## Objetivos por plan (O1)')
  [[ $s == *"99,5"* ]]
  [ "$(printf '%s\n' "$s" | grep -c '6 h')" -ge 1 ]
  [[ $s != *"24 h"* ]]
  [[ $s == *"sin publicar"* ]]
}

@test "O4 y O6: otra cuenta en COMPLIANCE; aviso de brecha en 24 h e informe en 48 h con su plantilla" {
  s=$(seccion '## Segunda copia inmutable (O4)')
  [[ $s == *COMPLIANCE* ]]
  [[ $s == *"otra cuenta"* ]]
  s=$(seccion '## Aviso de brecha al Dueño (O6)')
  [[ $s == *"24 h"* && $s == *"48 h"* ]]
  [ -f "$RAIZ/docs/plantillas/aviso-brecha.md" ]
  [ -f "$RAIZ/docs/plantillas/posmortem.md" ]
}

@test "O7: solo plataforma caida o riesgo de perdida de datos despiertan, con la prioridad urgent" {
  s=$(seccion '## Qué despierta de noche (O7)')
  [[ $s == *"plataforma caída"* ]]
  [[ $s == *"pérdida de datos"* ]]
  [[ $s == *CHEQUEO_URGENTE* ]]
}

@test "Cloudflare: declara DNS, WAF, tunel y R2 en una sola cuenta y que pasa si cae" {
  s=$(seccion '## Cloudflare, punto único de falla')
  for x in DNS WAF túnel R2 'segunda copia' 'suspende'; do
    [[ $s == *"$x"* ]] || { echo "falta: $x"; return 1; }
  done
}

@test "ningun texto del repo promete restauracion a un punto en el tiempo" {
  run git -C "$RAIZ" grep -n -i -I -E 'PITR|point[- ]in[- ]time|punto en el tiempo' -- . ':!.superpowers' ':!tests/operacion-continuidad.bats'
  [ "$status" -eq 1 ] || { echo "$output"; return 1; }
}

@test "las plantillas advierten que no llevan datos de clientes" {
  grep -q 'sin datos de clientes' "$RAIZ/docs/plantillas/posmortem.md"
  grep -q 'sin datos de clientes' "$RAIZ/docs/plantillas/aviso-brecha.md"
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 6 --rojo '~/bin/carga-segura observabilidad-encender-t6 -- env PATH=/usr/bin:$PATH bats tests/operacion-continuidad.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 6 '~/bin/carga-segura observabilidad-encender-t6 -- env PATH=/usr/bin:$PATH bats tests/operacion-continuidad.bats'
```

`git grep` solo ve archivos versionados: el verde se corre con los documentos ya agregados al índice por el commit
anterior de esta misma tarea o con `git add -N` de los nuevos (sin commitear otras rutas). Commit:
`git commit --only -- docs/operacion-continuidad.md docs/plantillas/posmortem.md docs/plantillas/aviso-brecha.md tests/operacion-continuidad.bats README.md`.

## Tarea 7: lint y suite del carril

Sin código nuevo: corre lint y la suite de lo que toca el carril y corrige lo que salga **dentro de los archivos de
este plan**. Si algo falla fuera de ellos (p. ej. `tests/multi-servidor.bats`, cuya línea base mueve
`respaldos-encender`), no lo arregles: anótalo en el commit.

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 7 '~/bin/carga-segura observabilidad-encender-t7 -- shellcheck scripts/chequeo-externo.sh scripts/chequeo-externo-instalar.sh scripts/monitoreo-listo.sh tests/stubs/chequeo-curl && ~/bin/carga-segura observabilidad-encender-t7b -- yamllint -s group_vars/contabo/vars.yml roles/tenants_host roles/respaldos/defaults && ~/bin/carga-segura observabilidad-encender-t7c -- env PATH=/usr/bin:$PATH bats tests/chequeo-externo.bats tests/respaldos-6h.bats tests/operacion-continuidad.bats tests/monitoreo-listo.bats tests/monitoreo.bats tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats tests/documentacion-desfasada.bats'
```

### Verificación final

Comprobación liviana del alcance del diff (se conserva):

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 final '! git diff --name-only 3287e19...HEAD | grep -E "secretos\.sops\.yaml|^\.env|CARGA_MAX" && ! git grep -n "CARGA_MAX" 3287e19..HEAD -- . ":!.superpowers"; git diff --stat 3287e19...HEAD -- . ":!.superpowers"'
```

Después, exactamente estos tres:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- La suite completa de bats y los linters del repo entero los corre el CI del PR (job Tests); en local solo los archivos de este plan.


Commit (solo si hubo correcciones): `git commit --only -- <rutas corregidas>`.

## Tarea 8: el instalador termina y no se llama a sí mismo (incidente de la ronda 1)

Pedido del coordinador (2-dic). En la ronda 1, comillas invertidas dentro del heredoc sin comillas de `comandos()` se
ejecutaron como sustitución de comando y `scripts/chequeo-externo-instalar.sh` se llamó a sí mismo sin fin (carga ~53).

Agregar al final de `tests/chequeo-externo.bats` (usa la `$I` ya definida en la línea 10) exactamente esto:

```bash
# Sonda: copia el instalador como real.sh junto a un envoltorio con su nombre que cuenta llamadas; cualquier
# autollamada (relativa desde la raíz o por $AQUI) pasa por el envoltorio. timeout 30 corta una recursión.
sonda_instalador() { # <script a probar> <subcomando>
  local d="$BATS_TEST_TMPDIR/sonda"
  rm -rf "$d"; mkdir -p "$d/scripts" "$BATS_TEST_TMPDIR/home"; : >"$BATS_TEST_TMPDIR/llamadas"
  cp "$RAIZ/scripts/chequeo-externo.sh" "$RAIZ/scripts/chequeo-externo.objetivos" "$d/scripts/"
  cp "$1" "$d/scripts/real.sh"
  printf '#!/usr/bin/env bash\necho x >>"%s/llamadas"\nexec "%s/scripts/real.sh" "$@"\n' \
    "$BATS_TEST_TMPDIR" "$d" >"$d/scripts/chequeo-externo-instalar.sh"
  chmod +x "$d/scripts/"*.sh
  (cd "$d" && HOME="$BATS_TEST_TMPDIR/home" timeout 30 "$d/scripts/chequeo-externo-instalar.sh" "$2" >/dev/null)
}

@test "instalador: comandos e instalar terminan en 30 s y no se llaman a sí mismos" {
  local a
  for a in comandos instalar; do
    run sonda_instalador "$I" "$a"
    [ "$status" -eq 0 ] || { echo "$a: status=$status"; false; }
    [ "$(wc -l <"$BATS_TEST_TMPDIR/llamadas")" -eq 1 ] || { echo "$a: $(wc -l <"$BATS_TEST_TMPDIR/llamadas") llamadas"; false; }
  done
  # Sin comillas invertidas en el instalador: el texto de los heredocs va con <<'EOF' o sin `.
  run grep -n '`' "$I"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
}

@test "instalador: la sonda detecta un instalador que se llama a sí mismo" {
  run sonda_instalador "$RAIZ/tests/fixtures/chequeo-externo/instalar-recursivo.sh" comandos
  [ "$(wc -l <"$BATS_TEST_TMPDIR/llamadas")" -gt 1 ]
}
```

Y crear `tests/fixtures/chequeo-externo/instalar-recursivo.sh` (0755), que reproduce el fallo acotado a 3 niveles:

```bash
#!/usr/bin/env bash
# Reproduce el fallo de la ronda 1 de observabilidad-encender (el instalador se llama a sí mismo), acotado a 3
# niveles para no repetir la bomba de procesos. Solo lo usa tests/chequeo-externo.bats.
n=${RECURSION_NIVEL:-0}
if ((n < 3)); then
  RECURSION_NIVEL=$((n + 1)) "$(dirname "${BASH_SOURCE[0]}")/chequeo-externo-instalar.sh" "$@"
fi
exit 0
```

Comando literal (mismo para rojo y verde):
`~/bin/carga-segura observabilidad-encender-r2-t8 -- env PATH=/usr/bin:$PATH bats -f 'instalador: ' tests/chequeo-externo.bats`
1. Agrega los tests SIN el fixture y corre `bash $S/verificar.sh observabilidad-encender-r2 8 --rojo '<literal>'`: el segundo
   test falla (falta el fixture). Debe salir distinto de 0.
2. Crea el fixture y corre `bash $S/verificar.sh observabilidad-encender-r2 8 '<literal>'`: sale 0. Si el primer test falla,
   arregla el instalador (nunca el test). Commit con `git commit --only`.

## Fuera de alcance
- PROHIBIDO pkill, killall y kill por patrón; heredocs con texto que no debe expandirse van con <<'EOF'.

- `make apply`, `make check`, sops, `.env`, push, PR y cualquier conexión a Contabo. Instalar el chequeo en el Xeon
  (`scripts/chequeo-externo-instalar.sh instalar`, `loginctl enable-linger`), crear el chequeo de Healthchecks y el
  status page de Kuma, cargar `monitoreo_push_url` y poner el latido en `true`: César (runbook).
- La página de estado pública y el sondeo principal (O3): plan hermano `vigia-externo`.
- Bucket Lock de R2, Object Lock de la segunda copia, sops y los runners de las islas: César.
- Encender `alertas_envio_activo` (carril `ic08-alertas-salen`) y los respaldos (carril `respaldos-encender`).
- Encender la guarda solo-aviso en Contabo y registrar los MVP de Coolify como servicios: César.
- La deriva de **configuración** (`make check --diff` semanal con una persona, `config_sha256` en el informe del
  agente, IC-14 de AIDE): propuesta B9, otro carril.
- Renombrar «kraftdo» fuera del chequeo externo: capturas `docs/docker-bench-*.txt`, historia (`RELEASE-NOTES`, planes
  y specs viejos), `docs/borde-hefesto.md`, el bucket `kraftdo-respaldos` de los fixtures, `respaldo-kraftdo.timer` que
  absorbe el rol respaldos y la zona vetada `kraftdo.cl` del borde (ese veto **debe** seguir nombrándola).
- Eliminar Cloudflare como punto único de falla (DNS en otro proveedor, segunda cuenta): se declara y documenta
  (Tarea 6); la mitigación la decide César.

PLAN_LISTO
