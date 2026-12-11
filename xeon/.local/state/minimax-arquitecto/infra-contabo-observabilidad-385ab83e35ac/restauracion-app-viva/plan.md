# Plan: restauración fuera del nodo que carga la base y levanta la app (`restauracion-app-viva`)

Repo `infra-contabo` (Hefesto, cuenta GitHub personal). Worktree `/home/cesar/ai-worktrees/infra-contabo-observabilidad`,
rama `feature/observabilidad-encender`, base local `feature/respaldos-encender` @ `3287e19`. **Depende de que
`respaldos-encender` esté construido y aprobado** (su Tarea 3 sube `<dump>.conteos.tsv` y define `CONTEOS_SQL` en
`hefesto-restauracion`): la Tarea 1 empieza integrándolo y, si no está, sale por `bloqueo.md`. Se construye **después**
del plan `observabilidad-encender` del mismo worktree.

Fuente: `~/Dev/reports/personal/pu-observabilidad-propuesta-20261201.md` B6 (prueba «completa») y O1 (RTO medido).
Solo commits locales con `git commit --only -- <rutas>`. Nada de push, PR, CI, `make apply`, sops, `.env` ni conexión
a Contabo o a R2.

## Diagnóstico

- `roles/respaldos/files/hefesto-restauracion:1-13` restaura **en el mismo nodo** (Contabo) el último snapshot de cada
  isla, carga cada dump en un contenedor desechable `--network none` (`:150-152`) y cuenta filas (`:166-179`, contra
  `minimo`; con `respaldos-encender`, conteos exactos contra el manifiesto). **No levanta la app**, no corre fuera de
  Contabo y su resultado se pierde con el VPS (`/var/lib/hefesto-estado/<slug>/restauracion.json`, `:39-47`).
- `respaldo restaurar-prueba` (mensual, `roles/respaldos/defaults/main.yml:95`) solo compara archivos y tamaños.
- Los dumps viven en restic con `--stdin-filename "<nombre>.<ext>" --tag dump --tag "dump=<nombre>"`
  (`roles/respaldos/files/respaldo:217-218`; `ext` = `dump` para Postgres, `sql` para MariaDB, `:156,172`). El
  manifiesto de `respaldos-encender` va como `<nombre>.conteos.tsv` con `--tag conteos --tag dump=<nombre>`.
- La restauración con el servidor perdido está descrita a mano (`docs/dominio-hefesto-studio.md:410-414`: «desde otra
  máquina con la clave restic… y un token de R2 nuevo de solo lectura»), sin script ni prueba periódica.
- Islas candidatas: `islas/calify.yml:75-77` (Postgres, plan premium, datos de salud: Ley 21.719 sensibles),
  `islas/control.yml:36-40` (Postgres), `islas/portal.yml` (MariaDB, sin conteos exactos). Piloto: **calify**.

## Límites del constructor

Regla fija tras un incidente (coordinador, 2026-12-01). Incumplir cualquiera de estos puntos invalida la tarea:

- **(a) Nada de mirar contenedores ni procesos ajenos.** Prohibido `docker inspect`, `docker exec`, `docker logs`,
  `docker ps` sobre contenedores que no sean del carril, `podman`/`nerdctl` equivalentes, `ps`/`top`/`/proc/<pid>` de
  procesos ajenos y `systemctl status`/`journalctl` de unidades ajenas. Los **únicos** contenedores permitidos son los
  efímeros que crea este carril: nombre propio con el prefijo `hrv-` (restauración viva), claves solo por
  `--env-file` de un archivo 0600 creado por el propio script o test, puertos publicados solo en `127.0.0.1` (este
  plan no publica ninguno: la sonda va por la red interna), y borrados en `teardown`/`trap EXIT`. Los tests de este
  plan usan **solo stubs** de docker y restic: el constructor no levanta ningún contenedor real.
- **(b) Nada de leer entorno ni credenciales de otros.** Prohibido leer `.env`, `*.env` ajenos, `secretos.sops.yaml`
  descifrado, `~/.config/**` ajeno (incluido `~/.config/restauracion-viva/` real), `~/.ssh`, `~/.aws`, tokens de `gh`,
  `/proc/*/environ` y variables que no haya puesto el propio test. Los tests usan solo valores inventados.
- **(c) `verificacion.txt` no se edita a mano.** Solo lo escribe `verificar.sh`. Tampoco se tocan `base.txt`, el plan
  ni `~/.claude/skills/**`.
- **Motor de pruebas fijo:** `bats` de `/usr/bin/bats` (bats-core ≥ 1.5), siempre `PATH=/usr/bin:$PATH bats <archivos>`;
  Python solo como `python3 -I`; `shellcheck` y `yamllint -s` para el lint. Nada de instalar paquetes ni otra versión.
- **Salida por bloqueo:** si una tarea exige algo de esta lista o de «Reglas para el constructor», no lo hagas:
  escribe `.superpowers/minimax/restauracion-app-viva/bloqueo.md` (tarea, comando que haría falta, por qué, qué
  probaste), commitéalo con `git add -f` + `git commit --only -- .superpowers/minimax/restauracion-app-viva/bloqueo.md`
  y sigue con lo independiente.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es un script lineal de etapas (validar → bajar → motor → cargar → contar → app → sonda →
limpiar) con un `case` por motor, igual que `hefesto-restauracion`. Un Template Method o un Strategy por motor sería
indirección en bash para dos motores; las funciones por etapa bastan.

## Decisiones

1. **Dónde corre: el Xeon** (systemd `--user`, mensual, primer domingo 03:30, dentro de `~/bin/carga-segura` **en la
   unidad**, nunca en los tests), fuera de Contabo y sin abrir nada hacia Contabo: lee R2 directo. Alternativa si César
   no quiere datos de clientes en el Xeon: el mismo script en un VPS desechable de otro proveedor (S1 trimestral).
   **Pregunta para César**: usuario Unix propio en el Xeon (`hefesto-restaura`, con su dockerd rootless) para separar
   del trabajo municipal; mientras no exista, `RESTAURACION_VIVA_DOCKER_HOST` apunta al dockerd que César indique.
2. **Credenciales mínimas y revocables**: un token de R2 **de solo lectura** del bucket y una **clave restic aparte**
   por repo (`restic key add`, revocable sin tocar la del nodo). Ambas en `~/.config/restauracion-viva/` (0600; el
   script se niega con otro modo). Se leen como datos `CLAVE=valor`, nunca con `source`.
3. **Datos personales (Ley 21.719)**: el scratch va en `$XDG_RUNTIME_DIR` (tmpfs) y el motor con `--tmpfs` para su
   datadir: nada restaurado toca el disco del Xeon. Red Docker `--internal` (sin salida a Internet: la app restaurada
   no puede mandar correos ni llamar APIs reales). El estado y los avisos nunca llevan nombres de tabla, filas ni datos.
4. **APP_KEY desechable** por corrida: prueba que la app arranca, conecta a la base y su esquema calza; **no** prueba
   que las columnas cifradas descifren (para eso haría falta la APP_KEY real en el Xeon: pregunta para César).
5. **Evidencia**: `~/.local/state/restauracion-viva/<slug>.json` (`ok`, `medido_el`, `duracion_s`, `tablas`), que lee el
   plan `vigia-externo` (componente Respaldos, push a su Kuma) y que da el RTO medido de O1.

## Reglas para el constructor

- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Si `git` o `grep`
  fallan por PATH: `export PATH=$HOME/.local/bin:$HOME/bin:$PATH`.
- TDD por tarea con `verificar.sh … <N> --rojo '<cmd>'` y el mismo comando en verde; `git commit --only -- <rutas>`, en
  español, sin atribución a IA. Nunca `git add -A`, `reset`, push.
- Ya corres dentro de `~/bin/carga-segura`: no lo anides y no subas `CARGA_MAX_*`.
- **Stubs**: los nuevos guardan cada llamada en `STUB_ARGV_DIR/<nnnnnn>` con `printf '%s\0' "$@"` (sin argumentos,
  archivo vacío) y nunca reconstruyen argv desde `$*`; los tests lo leen con `python3 -I` (`split('\0')`).

## Tarea 1: integrar `respaldos-encender` y el núcleo de `restaurar-viva` (validar, bajar, cargar, contar)

Archivos: `scripts/restaurar-viva` (nuevo, 0755), `tests/stubs/viva-docker` y `tests/stubs/viva-restic` (nuevos),
`tests/restaurar-viva.bats` (nuevo), `Makefile` (`SCRIPTS_SH`: agregar `scripts/restaurar-viva`).

### Paso 0 (antes del rojo)

`git merge --no-edit feature/respaldos-encender` (merge local). Luego `grep -q '^CONTEOS_SQL=' roles/respaldos/files/hefesto-restauracion`:
si falla, `respaldos-encender` no está construido → `bloqueo.md` y para este plan.

### Implementación

`restaurar-viva probar <slug>` / `restaurar-viva limpiar <slug>`. Salidas: 0 `RESTAURACION_VIVA_OK`, 1
`RESTAURACION_VIVA_FALLO etapa=<e>`, 2 uso o configuración inválida.

1. Entorno (con valores por omisión): `RESTAURACION_VIVA_CONF` (`${XDG_CONFIG_HOME:-$HOME/.config}/restauracion-viva`),
   `RESTAURACION_VIVA_ESTADO` (`${XDG_STATE_HOME:-$HOME/.local/state}/restauracion-viva`),
   `RESTAURACION_VIVA_SCRATCH` (`${XDG_RUNTIME_DIR:-/run/user/$(id -u)}`), `DOCKER_BIN` (`docker`), `RESTIC_BIN`
   (`restic`), `RESTAURACION_VIVA_PAUSA` (2) y `RESTAURACION_VIVA_ESPERA_S` (180). `slug` calza `^[a-z][a-z0-9]{2,19}$`.
2. Archivos de `CONF` (todos deben ser del usuario y modo `600`, si no → 2 `permisos_<archivo>`):
   - `r2.env`: solo las claves `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `RESTIC_REPOSITORY_BASE` (esta última
     calza `^s3:https://[A-Za-z0-9.-]+/[A-Za-z0-9._/-]+$`). Otra clave o línea mal formada → 2.
   - `<slug>.pass`: la clave restic (no vacía).
   - `<slug>.conf` (`CLAVE=valor`, una por línea, `#` comentario): `MOTOR` (`postgres|mariadb`), `DUMP`
     (`^[a-z0-9][a-z0-9_-]{0,40}$`), `IMAGEN_MOTOR`, `IMAGEN_APP`, `IMAGEN_SONDA` (las tres **con** `@sha256:` de 64
     hex, regex de `hefesto-restauracion:28` con el digest obligatorio), `PUERTO_APP` (1–65535), `RUTA_SMOKE`
     (`^/[A-Za-z0-9._~/-]{0,100}$`), `CODIGO_SMOKE` (`^[1-5][0-9]{2}$`), `PALABRA_SMOKE` (`^[A-Za-z0-9._-]{1,40}$`),
     `ENV_APP` (ruta a un archivo **0600** con `CLAVE=valor` no secretos de la app), `COMANDO_ESQUEMA` (palabras
     `^[A-Za-z0-9:._/-]+$` separadas por espacio, p. ej. `php artisan migrate:status`), `MEMORIA` (`^[1-9][0-9]{0,4}[mg]$`),
     y cero o más `MINIMO=<tabla>:<n>` (solo con `mariadb`; tabla con la regex `REGEX_TABLA` de
     `hefesto-restauracion:30`). Falta o inválido → 2 `conf_<clave>`.
3. Trabajo: `TRABAJO=$(mktemp -d "$SCRATCH/hrv-<slug>.XXXXXX")` (0700) y `trap limpiar EXIT`. Nombres:
   `hrv-<slug>-red`, `hrv-<slug>-db`, `hrv-<slug>-app`, `hrv-<slug>-sonda` (fijos por slug, así `limpiar` los
   encuentra aunque la corrida haya muerto). `limpiar` hace `docker rm -f` de esos tres nombres **exactos**,
   `docker network rm hrv-<slug>-red` (ignorando que no existan) y `rm -rf -- "$TRABAJO"`. Nunca lista ni filtra
   otros contenedores.
4. Bajar de R2: exporta `AWS_*` y `RESTIC_REPOSITORY="$RESTIC_REPOSITORY_BASE/isla-<slug>"`,
   `RESTIC_PASSWORD_FILE=<slug>.pass`; `restic restore latest --tag "dump=$DUMP" --target "$TRABAJO/r"` (etapa
   `bajar`). Busca `"$DUMP.dump"` (postgres) o `"$DUMP.sql"` (mariadb) y, en postgres, `"$DUMP.conteos.tsv"` con
   `find "$TRABAJO/r" -type f -name …`. Sin dump → `etapa=sin_dump`. En postgres sin manifiesto → `etapa=sin_manifiesto`
   (la prueba completa exige conteos exactos). Guarda el id corto del snapshot (`restic snapshots latest --tag
   "dump=$DUMP" --json` → `.[0].short_id`) para el estado.
5. Motor: `docker network create --internal hrv-<slug>-red`; `docker run -d --name hrv-<slug>-db --network
   hrv-<slug>-red --memory "$MEMORIA" --cpus 1 --pids-limit 512 --security-opt no-new-privileges --tmpfs
   <datadir>:rw,size=<MEMORIA> --env-file "$TRABAJO/motor.env" "$IMAGEN_MOTOR"`, con `motor.env` 0600 escrito por el
   script (`POSTGRES_HOST_AUTH_METHOD=trust` + `POSTGRES_DB=restaurada`, o `MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1` +
   `MARIADB_DATABASE=restaurada`); datadir `/var/lib/postgresql/data` o `/var/lib/mysql`. Espera con `listo`
   (mismos comandos que `hefesto-restauracion:118-124`) hasta `ESPERA_S` (etapa `arranque_motor`).
6. Cargar por stdin (mismos comandos que `hefesto-restauracion:126-132`; etapa `carga`).
7. Conteos: postgres → `CONTEOS_SQL` **idéntica** a la de `hefesto-restauracion` (una línea; un test compara ambas) y
   comparación exacta contra el manifiesto: toda línea del manifiesto debe estar tal cual en la salida
   (`etapa=conteo motivo=difiere diferencias=<k>`; manifiesto mal formado → `motivo=manifiesto_invalido`). mariadb →
   cada `MINIMO` con `SELECT count(*) FROM <tabla>` ≥ n (`motivo=bajo_minimo`). `TABLAS` = líneas comparadas.
8. En esta tarea, después de los conteos el script imprime `RESTAURACION_VIVA_OK etapa_app=pendiente tablas=<n>` y
   sale 0 (la Tarea 2 agrega la app). Nada de la base va a stdout salvo esa línea.

### Stubs

`tests/stubs/viva-restic` (0755):

```bash
#!/usr/bin/env bash
# Stub de restic para tests/restaurar-viva.bats: argv SEPARADO POR NUL en STUB_ARGV_DIR/<nnnnnn> (prefijo r-) y el
# entorno de credenciales visto en STUB_DIR/restic-entorno (para probar que llega por entorno y no por argv).
#   restore … --target <dir>   copia el árbol de STUB_ARBOL a <dir> (rc STUB_RESTIC_RESTORE_RC)
#   snapshots … --json         imprime [{"short_id":"abcd1234"}]
set -u
d=${STUB_ARGV_DIR:?}
mkdir -p "$d"
f="$d/$(printf 'r-%06d' $(($(find "$d" -type f | wc -l) + 1)))"
if (($# > 0)); then printf '%s\0' "$@" > "$f"; else : > "$f"; fi
printf 'repo=%s pass=%s id=%s\n' "${RESTIC_REPOSITORY:-}" "${RESTIC_PASSWORD_FILE:-}" "${AWS_ACCESS_KEY_ID:-}" \
  > "${STUB_DIR:?}/restic-entorno"
case ${1:-} in
restore)
  rc=${STUB_RESTIC_RESTORE_RC:-0}
  ((rc == 0)) || exit "$rc"
  destino="" anterior=""
  for a in "$@"; do
    [[ $anterior == --target ]] && destino=$a
    anterior=$a
  done
  mkdir -p "$destino/srv"
  cp -R "${STUB_ARBOL:?}/." "$destino/srv/"
  ;;
snapshots) printf '[{"short_id":"abcd1234"}]\n' ;;
esac
exit 0
```

`tests/stubs/viva-docker` (0755):

```bash
#!/usr/bin/env bash
# Stub de docker para tests/restaurar-viva.bats: argv SEPARADO POR NUL en STUB_ARGV_DIR/<nnnnnn> (prefijo d-) y el
# stdin de cada `exec -i` en STUB_DIR/stdin.<n>. Respuestas:
#   run …            imprime un id; rc STUB_RUN_RC_<nombre con - → _> (p. ej. STUB_RUN_RC_hrv_calify_app)
#   exec … pg_isready|healthcheck.sh   rc STUB_LISTO_RC (0)
#   exec -i … pg_restore|mariadb (sin -e)   guarda stdin; rc STUB_CARGA_RC (0)
#   exec … psql … -c <sql> | mariadb … -e <sql>   imprime STUB_CONTEOS (archivo) si el SQL empieza con
#                    "SELECT format(" (conteos exactos), o STUB_COUNT (número) si es "SELECT count(*)"
#   exec … <COMANDO_ESQUEMA>   imprime STUB_ESQUEMA_SALIDA; rc STUB_ESQUEMA_RC (0)
#   rm, network …    rc 0 (los nombres quedan en el argv)
set -u
d=${STUB_ARGV_DIR:?}
mkdir -p "$d"
n=$(($(find "$d" -type f | wc -l) + 1))
f="$d/$(printf 'd-%06d' "$n")"
if (($# > 0)); then printf '%s\0' "$@" > "$f"; else : > "$f"; fi
case ${1:-} in
run)
  nombre="" anterior=""
  for a in "$@"; do
    [[ $anterior == --name ]] && nombre=$a
    anterior=$a
  done
  v="STUB_RUN_RC_${nombre//-/_}"
  rc=${!v:-0}
  ((rc == 0)) || exit "$rc"
  echo "id-$nombre"
  ;;
exec)
  todo=" $* "
  if [[ $todo == *" pg_isready "* || $todo == *" healthcheck.sh "* ]]; then exit "${STUB_LISTO_RC:-0}"; fi
  if [[ $todo == *" pg_restore "* ]] || { [[ $todo == *" mariadb "* ]] && [[ $todo != *" -e "* ]]; }; then
    cat > "${STUB_DIR:?}/stdin.$n"
    exit "${STUB_CARGA_RC:-0}"
  fi
  sql=""
  anterior=""
  for a in "$@"; do
    [[ $anterior == -c || $anterior == -e ]] && sql=$a
    anterior=$a
  done
  if [[ $sql == "SELECT format("* ]]; then cat "${STUB_CONTEOS:?}"; exit 0; fi
  if [[ $sql == "SELECT count(*)"* ]]; then echo "${STUB_COUNT:-0}"; exit 0; fi
  if [[ $todo == *" artisan "* ]]; then printf '%s\n' "${STUB_ESQUEMA_SALIDA:-}"; exit "${STUB_ESQUEMA_RC:-0}"; fi
  ;;
esac
exit 0
```

### Tests de aceptación (crear `tests/restaurar-viva.bats`)

```bash
#!/usr/bin/env bats
# Restauración fuera del nodo (scripts/restaurar-viva): baja de R2 con credenciales de solo lectura, carga el dump en
# un motor efímero sin salida a Internet y compara conteos exactos. docker y restic simulados; argv por NUL.
bats_require_minimum_version 1.5.0
load ayudante

V="$RAIZ/scripts/restaurar-viva"
DIG=sha256:1111111111111111111111111111111111111111111111111111111111111111

setup() {
  export STUB_DIR="$BATS_TEST_TMPDIR/stub"
  export STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv"
  export STUB_ARBOL="$BATS_TEST_TMPDIR/arbol"
  export STUB_CONTEOS="$BATS_TEST_TMPDIR/conteos-salida"
  export DOCKER_BIN="$RAIZ/tests/stubs/viva-docker"
  export RESTIC_BIN="$RAIZ/tests/stubs/viva-restic"
  export RESTAURACION_VIVA_CONF="$BATS_TEST_TMPDIR/conf"
  export RESTAURACION_VIVA_ESTADO="$BATS_TEST_TMPDIR/estado"
  export RESTAURACION_VIVA_SCRATCH="$BATS_TEST_TMPDIR/scratch"
  export RESTAURACION_VIVA_PAUSA=0
  mkdir -p "$STUB_DIR" "$STUB_ARBOL" "$RESTAURACION_VIVA_CONF" "$RESTAURACION_VIVA_SCRATCH"
  chmod 700 "$RESTAURACION_VIVA_CONF"
  conf_postgres
  printf 'PGDMP-falso\n' > "$STUB_ARBOL/calify.dump"
  printf 'public.citas\t12\npublic.pacientes\t3\n' > "$STUB_ARBOL/calify.conteos.tsv"
  printf 'public.citas\t12\npublic.pacientes\t3\npublic.extra\t0\n' > "$STUB_CONTEOS"
}

conf_postgres() {
  local c=$RESTAURACION_VIVA_CONF
  printf 'AWS_ACCESS_KEY_ID=id-de-prueba\nAWS_SECRET_ACCESS_KEY=secreto-de-prueba\nRESTIC_REPOSITORY_BASE=s3:https://r2.invalid/bucket/restic\n' > "$c/r2.env"
  printf 'clave-restic-de-prueba\n' > "$c/calify.pass"
  printf 'APP_ENV=production\nDB_CONNECTION=pgsql\n' > "$c/calify.app.env"
  cat > "$c/calify.conf" <<CONF
# prueba
MOTOR=postgres
DUMP=calify
IMAGEN_MOTOR=postgres:17@$DIG
IMAGEN_APP=ghcr.io/x/calify:1.0@$DIG
IMAGEN_SONDA=curlimages/curl:8.11.1@$DIG
PUERTO_APP=8080
RUTA_SMOKE=/up
CODIGO_SMOKE=200
PALABRA_SMOKE=up
ENV_APP=$c/calify.app.env
COMANDO_ESQUEMA=php artisan migrate:status
MEMORIA=2g
CONF
  chmod 600 "$c"/*
}

# llamadas <prefijo>: una línea JSON por llamada del stub (d- docker, r- restic), con argv tal cual.
llamadas() {
  python3 -I - "$STUB_ARGV_DIR" "$1" <<'PY'
import json, os, sys
d, p = sys.argv[1], sys.argv[2]
for f in sorted(os.listdir(d)) if os.path.isdir(d) else []:
    if f.startswith(p):
        datos = open(os.path.join(d, f), 'rb').read().decode()
        print(json.dumps(datos.split('\0')[:-1] if datos else []))
PY
}

@test "camino feliz: baja el dump, motor efimero en red interna con tmpfs, carga por stdin, conteos exactos" {
  run "$V" probar calify
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ $output == *"RESTAURACION_VIVA_OK"*"tablas=2"* ]]
  run llamadas d-
  [[ $output == *'["network", "create", "--internal", "hrv-calify-red"]'* ]]
  linea=$(printf '%s\n' "$output" | grep '"--name", "hrv-calify-db"')
  [[ $linea == *'"--network", "hrv-calify-red"'* ]]
  [[ $linea == *'"--tmpfs", "/var/lib/postgresql/data:rw,size=2g"'* ]]
  [[ $linea == *'"--env-file"'* ]]
  [[ $linea == *"\"postgres:17@$DIG\""* ]]
  [[ $linea != *'"-p"'* && $linea != *'"--publish"'* ]]
  grep -qx 'PGDMP-falso' "$STUB_DIR"/stdin.*
}

@test "las credenciales viajan por entorno y archivo, nunca en argv de restic ni de docker" {
  "$V" probar calify
  grep -q 'repo=s3:https://r2.invalid/bucket/restic/isla-calify ' "$STUB_DIR/restic-entorno"
  grep -q "pass=$RESTAURACION_VIVA_CONF/calify.pass" "$STUB_DIR/restic-entorno"
  grep -q 'id=id-de-prueba' "$STUB_DIR/restic-entorno"
  run llamadas ''
  [[ $output != *secreto-de-prueba* ]]
  [[ $output != *clave-restic-de-prueba* ]]
  [[ $output != *id-de-prueba* ]]
  run llamadas r-
  [[ $output == *'["restore", "latest", "--tag", "dump=calify", "--target", '* ]]
}

@test "conteo distinto, tabla ausente o manifiesto mal formado fallan en etapa conteo sin nombrar tablas" {
  printf 'public.citas\t11\npublic.pacientes\t3\n' > "$STUB_CONTEOS"
  run "$V" probar calify
  [ "$status" -eq 1 ]
  [[ $output == *"RESTAURACION_VIVA_FALLO etapa=conteo motivo=difiere diferencias=1"* ]]
  [[ $output != *citas* ]]
  printf 'public.pacientes\t3\n' > "$STUB_CONTEOS"
  run "$V" probar calify
  [[ $output == *"diferencias=1"* ]]
  printf 'basura sin tabulador\n' > "$STUB_ARBOL/calify.conteos.tsv"
  run "$V" probar calify
  [ "$status" -eq 1 ]
  [[ $output == *"motivo=manifiesto_invalido"* ]]
}

@test "postgres sin manifiesto o sin dump falla: la prueba completa exige conteos exactos" {
  rm "$STUB_ARBOL/calify.conteos.tsv"
  run "$V" probar calify
  [ "$status" -eq 1 ]
  [[ $output == *"etapa=sin_manifiesto"* ]]
  rm "$STUB_ARBOL/calify.dump"
  run "$V" probar calify
  [[ $output == *"etapa=sin_dump"* ]]
}

@test "mariadb: minimos declarados, sin manifiesto, datadir en tmpfs" {
  local c=$RESTAURACION_VIVA_CONF
  sed -i -e 's/^MOTOR=.*/MOTOR=mariadb/' -e 's/^DUMP=.*/DUMP=portal/' "$c/calify.conf"
  printf 'MINIMO=sistema.users:5\n' >> "$c/calify.conf"
  rm "$STUB_ARBOL"/calify.*
  printf -- '-- dump\n' > "$STUB_ARBOL/portal.sql"
  STUB_COUNT=7 run "$V" probar calify
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run llamadas d-
  [[ $output == *'"--tmpfs", "/var/lib/mysql:rw,size=2g"'* ]]
  STUB_COUNT=2 run "$V" probar calify
  [ "$status" -eq 1 ]
  [[ $output == *"motivo=bajo_minimo"* ]]
}

@test "archivos de credenciales o conf con permisos abiertos: salida 2 sin llamar a restic ni docker" {
  for f in r2.env calify.pass calify.conf calify.app.env; do
    conf_postgres
    chmod 644 "$RESTAURACION_VIVA_CONF/$f"
    rm -rf "$STUB_ARGV_DIR"
    run "$V" probar calify
    [ "$status" -eq 2 ] || { echo "no rechazó $f"; return 1; }
    [[ $output == *permisos_* ]]
    [ ! -d "$STUB_ARGV_DIR" ]
  done
}

@test "conf invalida: imagen sin digest, clave extra en r2.env, slug raro o motor desconocido salen con 2" {
  sed -i "s|^IMAGEN_APP=.*|IMAGEN_APP=ghcr.io/x/calify:latest|" "$RESTAURACION_VIVA_CONF/calify.conf"
  run "$V" probar calify
  [ "$status" -eq 2 ]
  [[ $output == *conf_IMAGEN_APP* ]]
  conf_postgres
  printf 'OTRA=1\n' >> "$RESTAURACION_VIVA_CONF/r2.env"
  run "$V" probar calify
  [ "$status" -eq 2 ]
  conf_postgres
  sed -i 's/^MOTOR=.*/MOTOR=mongo/' "$RESTAURACION_VIVA_CONF/calify.conf"
  run "$V" probar calify
  [ "$status" -eq 2 ]
  run "$V" probar '../x'
  [ "$status" -eq 2 ]
  run "$V" otra calify
  [ "$status" -eq 2 ]
}

@test "r2.env y la conf se leen como datos: una linea con comando no se ejecuta" {
  printf 'AWS_ACCESS_KEY_ID=$(touch %s/pwned)\n' "$BATS_TEST_TMPDIR" > "$RESTAURACION_VIVA_CONF/r2.env"
  chmod 600 "$RESTAURACION_VIVA_CONF/r2.env"
  run "$V" probar calify
  [ ! -e "$BATS_TEST_TMPDIR/pwned" ]
}

@test "limpieza siempre: tras exito y tras fallo borra los nombres exactos, la red y el scratch" {
  "$V" probar calify
  STUB_CARGA_RC=1 run "$V" probar calify
  [ "$status" -eq 1 ]
  [[ $output == *"etapa=carga"* ]]
  run llamadas d-
  [ "$(printf '%s\n' "$output" | grep -c '"rm", "-f", "hrv-calify-db", "hrv-calify-app", "hrv-calify-sonda"')" -ge 2 ]
  [ "$(printf '%s\n' "$output" | grep -c '"network", "rm", "hrv-calify-red"')" -ge 2 ]
  [[ $output != *'"ps"'* && $output != *'"inspect"'* && $output != *'"logs"'* ]]
  [ -z "$(find "$RESTAURACION_VIVA_SCRATCH" -mindepth 1)" ]
}

@test "limpiar <slug> borra solo los contenedores de ese slug" {
  run "$V" limpiar calify
  [ "$status" -eq 0 ]
  run llamadas d-
  [[ $output == *'"rm", "-f", "hrv-calify-db", "hrv-calify-app", "hrv-calify-sonda"'* ]]
  [[ $output != *hrv-portal* ]]
}

@test "CONTEOS_SQL es identica a la de hefesto-restauracion (misma consulta en el nodo y fuera)" {
  a=$(grep -m1 '^CONTEOS_SQL=' "$RAIZ/roles/respaldos/files/hefesto-restauracion")
  b=$(grep -m1 '^CONTEOS_SQL=' "$V")
  [ -n "$a" ]
  [ "$a" = "$b" ]
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh restauracion-app-viva 1 --rojo 'PATH=/usr/bin:$PATH bats tests/restaurar-viva.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh restauracion-app-viva 1 'PATH=/usr/bin:$PATH bats tests/restaurar-viva.bats && shellcheck scripts/restaurar-viva tests/stubs/viva-docker tests/stubs/viva-restic'
```

Commit: `git commit --only -- scripts/restaurar-viva tests/stubs/viva-docker tests/stubs/viva-restic tests/restaurar-viva.bats Makefile`.

## Tarea 2: levantar la app contra la base restaurada, smoke HTTP, esquema y evidencia

Archivos: `scripts/restaurar-viva`, `tests/restaurar-viva.bats` (tests agregados al final; el primer test de la
Tarea 1 cambia su expectativa `etapa_app=pendiente` por la línea final de esta tarea).

### Implementación

1. Tras los conteos: `app.env` 0600 en `$TRABAJO` = las líneas de `ENV_APP` (validadas `^[A-Z][A-Z0-9_]{0,63}=[^\n]*$`;
   se descartan `APP_KEY`, `DB_*`, `MAIL_*`, `*_PASSWORD`, `*_SECRET`, `*_TOKEN` si vinieran) + `DB_HOST=hrv-<slug>-db`,
   `DB_DATABASE=restaurada`, `DB_USERNAME` (`postgres` o `root`), `DB_PASSWORD=` vacío, `MAIL_MAILER=log`,
   `QUEUE_CONNECTION=sync` y `APP_KEY=base64:<32 bytes aleatorios de /dev/urandom>` (nunca en argv ni en log).
2. `docker run -d --name hrv-<slug>-app --network hrv-<slug>-red --memory "$MEMORIA" --cpus 2 --pids-limit 1024
   --security-opt no-new-privileges --read-only --tmpfs /tmp --env-file "$TRABAJO/app.env" "$IMAGEN_APP"` (etapa
   `arranque_app`). Sin `-p`.
3. Smoke por la red interna: `docker run --rm --name hrv-<slug>-sonda --network hrv-<slug>-red --security-opt
   no-new-privileges "$IMAGEN_SONDA" -sS -m 10 -o /dev/stdout -w '\n%{http_code}' "http://hrv-<slug>-app:$PUERTO_APP$RUTA_SMOKE"`,
   reintentando cada `PAUSA` hasta `ESPERA_S`; pasa si la última línea es `CODIGO_SMOKE` y el cuerpo contiene
   `PALABRA_SMOKE` (etapa `smoke`, `motivo=codigo|palabra|timeout`).
4. Esquema: `docker exec hrv-<slug>-app <COMANDO_ESQUEMA>` (palabras como argumentos separados); falla si rc ≠ 0
   (`etapa=esquema motivo=rc`) o la salida contiene `Pending` (`motivo=pendientes`).
5. Evidencia, también ante fallo: `$ESTADO/<slug>.json` atómico 0644 con
   `{"fuente":"restauracion-viva","slug","ok","detalle","snapshot","tablas","duracion_s","medido_el"}` (sin tablas ni
   filas). Línea final de éxito: `RESTAURACION_VIVA_OK slug=<s> snapshot=<id> tablas=<n> duracion_s=<d>`.
6. Avisos (opcionales, archivos 0600 de config de curl): `RESTAURACION_VIVA_PUSH_ARCHIVO` (push monitor del Kuma de
   `vigia-externo`): `printf 'url = "%s?status=%s&msg=%s"\n' …` por stdin a `curl -fsS -m 10 -o /dev/null --config -`
   (`up` con `OK`, `down` con la etapa); `RESTAURACION_VIVA_NOTIFICAR_ARCHIVO` (ntfy): solo ante fallo, `-H "Priority:
   urgent"` (O7: riesgo de pérdida de datos) y `-H "Title: RESTAURACION_VIVA_FALLO <slug>"`, cuerpo = la línea de
   fallo. `CURL_BIN` para los tests (usa `tests/stubs/chequeo-curl` del plan `observabilidad-encender`). Un fallo del
   aviso no cambia la salida.

### Tests de aceptación (agregar al final de `tests/restaurar-viva.bats`)

```bash
# --- app viva ---
preparar_app() {
  export CURL_BIN="$RAIZ/tests/stubs/chequeo-curl"
  export STUB_LOG="$BATS_TEST_TMPDIR/curl.log"
  export STUB_CURL_DIR="$BATS_TEST_TMPDIR/curl"
  : > "$STUB_LOG"
  export STUB_ESQUEMA_SALIDA="Migration name .... Batch / Status
2026_01_01_000000_crear_citas .... [1] Ran"
}

@test "app viva: corre en la red interna sin puertos, con env-file 0600, APP_KEY desechable y sin correo real" {
  preparar_app
  run "$V" probar calify
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ $output == *"RESTAURACION_VIVA_OK slug=calify snapshot=abcd1234 tablas=2 duracion_s="* ]]
  run llamadas d-
  linea=$(printf '%s\n' "$output" | grep '"--name", "hrv-calify-app"')
  [[ $linea == *'"--network", "hrv-calify-red"'* ]]
  [[ $linea == *'"--read-only"'* ]]
  [[ $linea == *'"--env-file"'* ]]
  [[ $linea != *'"-p"'* && $linea != *'"--publish"'* && $linea != *APP_KEY* ]]
  sonda=$(printf '%s\n' "$output" | grep '"--name", "hrv-calify-sonda"')
  [[ $sonda == *'"http://hrv-calify-app:8080/up"'* ]]
  [[ $sonda == *"\"curlimages/curl:8.11.1@$DIG\""* ]]
}

@test "app viva: el esquema con migraciones pendientes o rc distinto de 0 falla en etapa esquema" {
  preparar_app
  STUB_ESQUEMA_SALIDA="2026_02_01_000000_x .... Pending" run "$V" probar calify
  [ "$status" -eq 1 ]
  [[ $output == *"etapa=esquema motivo=pendientes"* ]]
  STUB_ESQUEMA_RC=1 run "$V" probar calify
  [[ $output == *"etapa=esquema motivo=rc"* ]]
  run llamadas d-
  [[ $output == *'["exec", "hrv-calify-app", "php", "artisan", "migrate:status"]'* ]]
}

@test "app que no arranca falla en arranque_app y limpia igual" {
  preparar_app
  STUB_RUN_RC_hrv_calify_app=125 run "$V" probar calify
  [ "$status" -eq 1 ]
  [[ $output == *"etapa=arranque_app"* ]]
  run llamadas d-
  [[ $output == *'"rm", "-f", "hrv-calify-db", "hrv-calify-app", "hrv-calify-sonda"'* ]]
}

@test "evidencia: json atomico sin tablas ni filas, ok true con duracion; ante fallo ok false con la etapa" {
  preparar_app
  "$V" probar calify
  j="$RESTAURACION_VIVA_ESTADO/calify.json"
  [ "$(jq -r '.ok' "$j")" = true ]
  [ "$(jq -r '.fuente' "$j")" = restauracion-viva ]
  [ "$(jq -r '.snapshot' "$j")" = abcd1234 ]
  [ "$(jq -r '.tablas' "$j")" = 2 ]
  jq -e '.duracion_s | numbers' "$j" > /dev/null
  ! grep -q 'citas\|pacientes' "$j"
  STUB_CARGA_RC=1 "$V" probar calify || true
  [ "$(jq -r '.ok' "$j")" = false ]
  [[ $(jq -r '.detalle' "$j") == *"etapa=carga"* ]]
  [ -z "$(find "$RESTAURACION_VIVA_ESTADO" -name '.*')" ]
}

@test "avisos: push up/down por stdin sin URL en argv; ntfy urgent solo ante fallo" {
  preparar_app
  export RESTAURACION_VIVA_PUSH_ARCHIVO="$BATS_TEST_TMPDIR/push.curl"
  export RESTAURACION_VIVA_NOTIFICAR_ARCHIVO="$BATS_TEST_TMPDIR/notificar.curl"
  printf 'url = "https://kuma.invalid/api/push/token-secreto"\n' > "$RESTAURACION_VIVA_PUSH_ARCHIVO"
  printf 'url = "https://ntfy.invalid/tema-secreto"\n' > "$RESTAURACION_VIVA_NOTIFICAR_ARCHIVO"
  chmod 600 "$RESTAURACION_VIVA_PUSH_ARCHIVO" "$RESTAURACION_VIVA_NOTIFICAR_ARCHIVO"
  "$V" probar calify
  grep -q 'status=up' "$STUB_CURL_DIR/vigilante.1"
  [ "$(find "$STUB_CURL_DIR" -name 'cuerpo.*' | wc -l)" -eq 0 ]
  STUB_CARGA_RC=1 "$V" probar calify || true
  grep -q 'status=down' "$STUB_CURL_DIR/vigilante.2"
  grep -q 'Priority: urgent' "$STUB_LOG"
  grep -q 'Title: RESTAURACION_VIVA_FALLO calify' "$STUB_LOG"
  ! grep -q 'token-secreto\|tema-secreto' "$STUB_LOG"
}
```

Nota para el constructor: el stub `viva-docker` debe responder a la sonda (`run --rm … hrv-<slug>-sonda`) con el
cuerpo y el código: agrega en su rama `run`, si el nombre termina en `-sonda`, `printf 'up\n%s' "${STUB_SONDA_CODIGO:-200}"`
y `exit "${STUB_SONDA_RC:-0}"` (argv sigue por NUL). Es la única rama nueva del stub en esta tarea; agrega también un
test `smoke: código distinto o sin la palabra falla en etapa smoke` con `STUB_SONDA_CODIGO=500`.

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh restauracion-app-viva 2 --rojo 'PATH=/usr/bin:$PATH bats tests/restaurar-viva.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh restauracion-app-viva 2 'PATH=/usr/bin:$PATH bats tests/restaurar-viva.bats && shellcheck scripts/restaurar-viva tests/stubs/viva-docker'
```

Commit: `git commit --only -- scripts/restaurar-viva tests/stubs/viva-docker tests/restaurar-viva.bats`.

## Tarea 3: unidades mensuales en el Xeon, conf del piloto y runbook

Archivos: `scripts/restaurar-viva-instalar.sh` (nuevo), `docs/restauracion-viva/calify.conf.ejemplo` (nuevo, sin
secretos), `docs/restauracion-viva/calify.app.env.ejemplo` (nuevo), `tests/restaurar-viva-instalar.bats` (nuevo),
`README.md` (subsección «Restauración con la app viva, fuera del nodo»), `Makefile` (`instalar-restauracion-viva-xeon`
que solo imprime los comandos).

### Implementación

1. `restaurar-viva-instalar.sh instalar|comandos` (patrón de `chequeo-externo-instalar.sh`): escribe solo
   `~/.local/bin/restaurar-viva` y `~/.config/systemd/user/restaurar-viva@.{service,timer}`; nunca llama a systemctl
   ni crea credenciales. Servicio: `Type=oneshot`, `ExecStart=%h/bin/carga-segura restaurar-viva-%i -- %h/.local/bin/restaurar-viva probar %i`,
   `ExecStopPost=%h/.local/bin/restaurar-viva limpiar %i`, `Nice=19`, `CPUWeight=1`, `MemoryMax=8G`,
   `RuntimeMaxSec=2h`, `NoNewPrivileges=yes`, `PrivateTmp=yes`. Timer: `OnCalendar=Sun *-*-01..07 03:30:00`,
   `RandomizedDelaySec=20min`, `Persistent=true`. `comandos` explica: crear el token R2 de solo lectura y la clave
   restic aparte (`restic key add` en el nodo, la hace César), los archivos 0600, `loginctl enable-linger`,
   `systemctl --user enable --now restaurar-viva@calify.timer`, y que la conf vive en
   `~/.config/restauracion-viva/` (copia de los `.ejemplo` con los digests reales).
2. Los `.ejemplo` usan digests `sha256:` de ceros con el comentario «NO VERIFICADO: poner el digest real» y ningún
   secreto. `calify.app.env.ejemplo` solo lleva claves no secretas (`APP_ENV`, `DB_CONNECTION`, `LOG_CHANNEL=stderr`).
3. README: qué prueba (carga, conteos exactos, app arriba, esquema, smoke), qué **no** prueba (descifrado con la
   APP_KEY real), dónde queda la evidencia y que es mensual en el Xeon con prioridad baja.

### Tests de aceptación (crear `tests/restaurar-viva-instalar.bats`)

```bash
#!/usr/bin/env bats
# Instalador de la restauración viva en el Xeon: solo escribe bajo HOME, unidades con prioridad baja y carga-segura en
# la unidad (no en los tests), sin credenciales. Ejemplos de conf sin secretos.
bats_require_minimum_version 1.5.0
load ayudante

I="$RAIZ/scripts/restaurar-viva-instalar.sh"

@test "instalar escribe solo bajo HOME, binario identico y unidades plantilla por slug" {
  export HOME="$BATS_TEST_TMPDIR/home"
  mkdir -p "$HOME"
  run "$I" instalar
  [ "$status" -eq 0 ]
  cmp "$HOME/.local/bin/restaurar-viva" "$RAIZ/scripts/restaurar-viva"
  s="$HOME/.config/systemd/user/restaurar-viva@.service"
  t="$HOME/.config/systemd/user/restaurar-viva@.timer"
  grep -qx 'ExecStart=%h/bin/carga-segura restaurar-viva-%i -- %h/.local/bin/restaurar-viva probar %i' "$s"
  grep -qx 'ExecStopPost=%h/.local/bin/restaurar-viva limpiar %i' "$s"
  for l in Type=oneshot Nice=19 CPUWeight=1 MemoryMax=8G RuntimeMaxSec=2h NoNewPrivileges=yes; do
    grep -qx "$l" "$s" || { echo "falta $l"; return 1; }
  done
  grep -qx 'OnCalendar=Sun \*-\*-01..07 03:30:00' "$t"
  grep -qx 'Persistent=true' "$t"
  run find "$HOME" -type f
  [ "$(printf '%s\n' "$output" | grep -vc -e '/.local/bin/' -e '/.config/systemd/user/')" -eq 0 ]
  ! grep -rqiE 'AWS_SECRET|password|token' "$HOME/.config/systemd/user"
}

@test "comandos solo imprime: token de solo lectura, clave restic aparte y enable del timer de calify" {
  export HOME="$BATS_TEST_TMPDIR/home2"
  mkdir -p "$HOME"
  run "$I" comandos
  [ "$status" -eq 0 ]
  [[ $output == *"solo lectura"* ]]
  [[ $output == *"restic key add"* ]]
  [[ $output == *"systemctl --user enable --now restaurar-viva@calify.timer"* ]]
  [ -z "$(find "$HOME" -type f)" ]
  run "$I" otra
  [ "$status" -eq 2 ]
}

@test "ejemplos de conf: pasan la validacion de forma, digests marcados NO VERIFICADO y sin secretos" {
  c="$RAIZ/docs/restauracion-viva/calify.conf.ejemplo"
  e="$RAIZ/docs/restauracion-viva/calify.app.env.ejemplo"
  grep -q 'NO VERIFICADO' "$c"
  grep -qE '^IMAGEN_APP=.+@sha256:0{64}$' "$c"
  grep -qx 'MOTOR=postgres' "$c"
  ! grep -qiE 'APP_KEY|PASSWORD|SECRET|TOKEN|AWS_' "$c" "$e"
}

@test "carga-segura no aparece en scripts ni tests del carril (solo en la unidad) y nadie sube CARGA_MAX" {
  ! grep -q 'carga-segura' "$RAIZ/scripts/restaurar-viva"
  ! grep -rq 'carga-segura' "$RAIZ/tests/restaurar-viva.bats"
  ! grep -rqE 'CARGA_MAX' "$RAIZ/scripts/restaurar-viva" "$I" "$RAIZ/tests/restaurar-viva.bats"
}

@test "make instalar-restauracion-viva-xeon imprime los comandos y no instala nada" {
  export HOME="$BATS_TEST_TMPDIR/home3"
  mkdir -p "$HOME"
  run make -s -C "$RAIZ" instalar-restauracion-viva-xeon
  [ "$status" -eq 0 ]
  [[ $output == *"restaurar-viva-instalar.sh instalar"* ]]
  [ -z "$(find "$HOME" -type f)" ]
}
```

Nota: el test de `carga-segura` busca el texto en archivos, no lo ejecuta.

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh restauracion-app-viva 3 --rojo 'PATH=/usr/bin:$PATH bats tests/restaurar-viva-instalar.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh restauracion-app-viva 3 'PATH=/usr/bin:$PATH bats tests/restaurar-viva-instalar.bats tests/restaurar-viva.bats && shellcheck scripts/restaurar-viva-instalar.sh'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh restauracion-app-viva final '! git diff --name-only 3287e19...HEAD | grep -E "secretos\.sops\.yaml|(^|/)\.env$" && git diff --stat 3287e19...HEAD -- scripts/restaurar-viva scripts/restaurar-viva-instalar.sh tests docs/restauracion-viva'
```

Commit: `git commit --only -- scripts/restaurar-viva-instalar.sh docs/restauracion-viva/calify.conf.ejemplo docs/restauracion-viva/calify.app.env.ejemplo tests/restaurar-viva-instalar.bats README.md Makefile`.

## Fuera de alcance

- Crear el token R2 de solo lectura, la clave restic aparte, el usuario `hefesto-restaura` y su dockerd rootless,
  instalar en el Xeon y habilitar el timer: César.
- Probar con la APP_KEY real (descifrado de columnas cifradas): pregunta para César (exige la clave en el Xeon).
- Restaurar `portal` (MariaDB, sin conteos exactos) y `control`: misma herramienta, conf propia, después del piloto.
- Simulacro S1 en un VPS desechable de otro proveedor: misma herramienta; gasto y fechas son O5 (César).
- Publicar la evidencia en Central (propuesta B6.3): otro repo.
- Push, PR, `make apply`, sops, `.env`, conexión a Contabo o a R2.

PLAN_LISTO
