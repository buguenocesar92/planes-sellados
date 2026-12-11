## Diagnóstico

- Rama `ci/asterisk-endurecido-r2`, árbol limpio, `HEAD=51046229`. Las tareas funcionales ya están aplicadas en los commits `8ce2cc14`, `ac3dd228`, `3469ee52`, `a6b2c8d4`, `c097d8c5`, `255c9e7e` y `51046229`.
- La IP personal fue reemplazada por `100.64.0.10`: `infra/asterisk/docker-compose.tailscale.yml:8-10`, `entrypoint.sh:41`, `scripts/validar-publicacion.sh:10`, protegida por `tests/publicacion.bats:64-72`; `tests/humo.sh:169-180` usa el valor de ejemplo.
- El hostname fue reemplazado por `laboratorio.tailnet.example`: `softphone/app.js:13-16`, `scripts/certificado-lab.sh:21-23`, `tests/softphone-configuracion.cjs:20-30`; las prohibiciones están en `tests/publicacion.bats:74-90`. `REGISTRO_SIP` tiene valor vacío por defecto en `tests/humo.sh:225-230`.
- El workflow existente cumple el contrato en `.github/workflows/asterisk-imagen.yml`: nombre `:1`, trigger y rama `:12-15`, permisos `:18-19`, concurrencia `:22-24`, job único `:26-30`, seis comprobaciones `:57-88`, humo `:92-107` y limpieza `:110-115`.
- El test del workflow ya fue endurecido en `infra/asterisk/tests/ci-imagen.bats`: `WF_OVERRIDE` y helpers `:13-65`, entorno exacto `:129-157`, seis comandos completos `:159-228`, job único y `actionlint` `:230-243`.
- Verificado: `bats infra/asterisk/tests/ci-imagen.bats` produce `1..10`; las dos mutaciones temporales fallan con código 1; `actionlint` termina con código 0; `bats infra/asterisk/tests/publicacion.bats` produce `1..9`; el test Node termina con `UA creado`.

## Patrones de diseño (Refactoring Guru)

**No**. Son aserciones estáticas sobre un único YAML y pruebas de regresión; introducir un patrón añadiría indirección sin mejorar el contrato.

## Cambios al plan

No cambian los criterios funcionales.

- Los ítems `[REPETIDO]` se especifican mediante extracción exacta del bloque `env:` y del contenido `run:`, no mediante búsquedas globales.
- El bloque real de humo contiene exactamente 11 pares obligatorios, no 12.
- La suite final contiene 10 pruebas, incluyendo `c9` para el job único y `c10` para `actionlint`.
- La verificación de `/home/` queda limitada a `infra/asterisk`; una búsqueda global sería falsa porque existen rutas documentales fuera de ese árbol.
- `node infra/asterisk/tests/softphone-configuracion.cjs` imprime `UA creado`; el criterio correcto es salida exitosa, no salida vacía.

## Tarea 1: Conservar la eliminación de la IP personal

### Archivos

No crear ni modificar archivos. Conservar exactamente:

- `infra/asterisk/CUTOVER_GTD.md`
- `infra/asterisk/README.md`
- `infra/asterisk/docker-compose.tailscale.yml`
- `infra/asterisk/entrypoint.sh`
- `infra/asterisk/scripts/certificado-lab.sh`
- `infra/asterisk/scripts/llamada-wss-prueba.py`
- `infra/asterisk/scripts/registro-wss-prueba.py`
- `infra/asterisk/scripts/validar-publicacion.sh`
- `infra/asterisk/softphone/index.html`
- `infra/asterisk/tests/hook.bats`
- `infra/asterisk/tests/humo.sh`
- `infra/asterisk/tests/infra.bats`
- `infra/asterisk/tests/publicacion.bats`
- `infra/asterisk/tests/softphone.bats`
- `infra/asterisk/tests/webrtc.bats`

No cambiar el ejemplo `100.64.0.10`.

### Test completo TDD

Conservar estos tests en `infra/asterisk/tests/publicacion.bats`:

```bash
@test "p5: pasa con 127.0.0.1 y con 100.64.0.10" {
  _render 127.0.0.1 8089 tcp
  run bash "$VALIDAR" "$BATS_TEST_TMPDIR/render.json"
  [ "$status" -eq 0 ]
  _render 100.64.0.10 5060 udp
  run bash "$VALIDAR" "$BATS_TEST_TMPDIR/render.json"
  [ "$status" -eq 0 ]
}

@test "p-ip: ningún archivo versionado contiene la IP de tailnet del Xeon" {
  ip="100.{1,2}88"; ip="${ip}.{1,2}136.{1,2}51"
  run git -C "$BATS_TEST_DIRNAME" grep -l -E "$ip" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

### Verificación

```bash
bats infra/asterisk/tests/publicacion.bats
set +e
git grep -lE '100.{1,2}88.{1,2}136.{1,2}51' -- ':(top)'
rc=$?
set -e
test "$rc" -eq 1
```

Salida esperada:

```text
1..9
ok 1 ...
ok 2 ...
ok 9 ...
```

El `git grep` no imprime nada y termina con código 1.

### Criterios de aceptación

- No aparece la IP personal en archivos versionados.
- `100.64.0.10` permanece como ejemplo y en sus pruebas.
- No se modifican Dockerfile, dialplan, certificados, llaves ni archivos fuera de la lista.

## Tarea 2: Blindar estructuralmente el test del workflow

### Archivos

Modificar únicamente:

- `infra/asterisk/tests/ci-imagen.bats`

No modificar:

- `.github/workflows/asterisk-imagen.yml`
- ningún otro archivo de `infra/asterisk`

Si el contenido de `ci-imagen.bats` coincide con `HEAD=51046229`, conservarlo y ejecutar las verificaciones; no duplicar helpers ni pruebas.

### TDD: pruebas rojas de mutación

Usar una copia temporal del workflow, nunca modificar el archivo versionado.

Mutación del entorno:

```bash
tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT
cp .github/workflows/asterisk-imagen.yml "$tmp"
sed -i '/^[[:space:]]*LAB_CERT_MONTADO:/s/^/# /' "$tmp"
set +e
WF_OVERRIDE="$tmp" bats --filter 'c7:' infra/asterisk/tests/ci-imagen.bats
rc=$?
set -e
test "$rc" -ne 0
```

Salida esperada:

```text
1..1
not ok 1 c7: el paso de humo tiene exactamente el entorno requerido
```

Mutación de comando comentado:

```bash
tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT
cp .github/workflows/asterisk-imagen.yml "$tmp"
sed -i '/! docker run.*grep -qE/s/^/          # /' "$tmp"
set +e
WF_OVERRIDE="$tmp" bats --filter 'c8:' infra/asterisk/tests/ci-imagen.bats
rc=$?
set -e
test "$rc" -ne 0
```

Salida esperada:

```text
1..1
not ok 1 c8: las seis comprobaciones son comandos completos, estrictos y ordenados
```

### Helpers exactos

`setup()` debe ser exactamente:

```bash
setup() {
  WF="${WF_OVERRIDE:-$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml}"
}
```

Añadir una sola vez:

```bash
_run_del_paso() {
  _paso "$1" |
    awk '
      /^        run: \|$/ {capturando=1; next}
      capturando && /^        [^ ]/ {exit}
      capturando {print}
    ' |
    sed -E 's/^[[:space:]]+//'
}

_env_del_humo() {
  _paso 'bash infra/asterisk/tests/humo.sh' |
    awk '
      /^        env:$/ {capturando=1; next}
      capturando && /^        run:/ {exit}
      capturando {print}
    ' |
    sed -E 's/^[[:space:]]+//'
}

_exige_comando_estricto() {
  local ancla="$1"
  local comando="$2"
  local ejecucion
  ejecucion="$(_run_del_paso "$ancla")"
  grep -Fxq 'set -euo pipefail' <<< "$ejecucion"
  grep -Fxq -- "$comando" <<< "$ejecucion"
}
```

### Test completo para `c7`

Reemplazar íntegramente la prueba `c7`:

```bash
@test "c7: el paso de humo tiene exactamente el entorno requerido" {
  [ -f "$WF" ]

  esperado="$(printf '%s\n' \
    'ASTERISK_IMAGEN: seguridad-graneros/asterisk-1511:endurecido' \
    'ASTERISK_CONTENEDOR: asterisk-endurecido' \
    'COMPOSE_PROJECT_NAME: asterisk-endurecido' \
    'LAB_SUBNET: 172.29.17.0/24' \
    'ASTERISK_LAB_IP: 172.29.17.2' \
    'ASTERISK_PUERTO_SIP: 25060' \
    'ASTERISK_PUERTO_RTP: 13000-13050' \
    'ASTERISK_PUERTO_WSS: 28089' \
    'LAB_CERT_DIR: ${{ runner.temp }}/asterisk-certs' \
    'LAB_CERT_MONTADO: ${{ runner.temp }}/asterisk-certs/montado' \
    'LAB_CERT_SIN_TAILSCALE: 1')"

  [ "$(_env_del_humo)" = "$esperado" ]

  humo="$(_paso 'bash infra/asterisk/tests/humo.sh')"
  grep -Fxq '          bash infra/asterisk/tests/humo.sh' "$WF"
  [[ "$humo" != *'ASTERISK_TAILNET'* ]]
  [[ "$humo" != *'TRANSCRIBIR_LAB'* ]]

  limpieza="$(_paso 'if: always()')"
  grep -Fqx '          docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true' \
    <(printf '%s\n' "$limpieza")
  grep -Fqx '          rm -f infra/asterisk/.env' \
    <(printf '%s\n' "$limpieza")
}
```

### Test completo para `c8`

Reemplazar íntegramente la prueba `c8`:

```bash
@test "c8: las seis comprobaciones son comandos completos, estrictos y ordenados" {
  [ -f "$WF" ]

  for literal in \
    'bats infra/asterisk/tests/' \
    'docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk' \
    'bash infra/asterisk/tests/humo.sh' \
    "'^Asterisk 20\.22\.0'" \
    '"100:101"' \
    'Error loading shared library' \
    '(cdr|cel)_' \
    'test ! -e /usr/include' \
    'rm -f infra/asterisk/.env' \
    'timeout-minutes: 120' \
    'cancel-in-progress: true' \
    'persist-credentials: false' \
    'python3-websocket' \
    '-gt 50'; do
    grep -qF -- "$literal" "$WF"
  done

  run grep -niE \
    -- 'carga-segura|CARGA_MAX|MAKE_JOBS|--build-arg|ASTERISK_TAILNET|TRANSCRIBIR_LAB|docker/build-push-action|docker login' \
    "$WF"
  [ "$status" -eq 1 ]
  [ -z "$output" ]

  cmd_asterisk="$(cat <<'EOF'
docker run --rm --entrypoint asterisk seguridad-graneros/asterisk-1511:endurecido -V | grep -q '^Asterisk 20\.22\.0'
EOF
)"
  cmd_uid="$(cat <<'EOF'
test "$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -u asterisk):$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -g asterisk)" = "100:101"
EOF
)"
  cmd_modulos="$(cat <<'EOF'
test "$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/*.so | wc -l')" -gt 50
EOF
)"
  cmd_ldd="$(cat <<'EOF'
salida="$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'command -v ldd >/dev/null || { echo SIN_LDD; exit 0; }; for f in /usr/lib/asterisk/modules/*.so /usr/sbin/asterisk; do ldd $f 2>&1 | grep -q "Error loading shared library" && echo $f; done; true')"; test -z "$salida"
EOF
)"
  cmd_cdr="$(cat <<'EOF'
! docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/ | grep -qE "^(cdr|cel)_"'
EOF
)"
  cmd_headers="$(cat <<'EOF'
docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'test ! -e /usr/include'
EOF
)"

  comandos=("$cmd_asterisk" "$cmd_uid" "$cmd_modulos" "$cmd_ldd" "$cmd_cdr" "$cmd_headers")
  build="$(grep -nF 'docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk' "$WF" | head -1 | cut -d: -f1)"
  humo="$(grep -nF 'bash infra/asterisk/tests/humo.sh' "$WF" | head -1 | cut -d: -f1)"
  [ -n "$build" ]
  [ -n "$humo" ]

  lineas=()
  for comando in "${comandos[@]}"; do
    _exige_comando_estricto "$comando" "$comando"
    linea="$(_inicio "$comando")"
    [ "$linea" -gt "$build" ]
    [ "$linea" -lt "$humo" ]
    lineas+=("$linea")
  done

  [ "${#lineas[@]}" -eq 6 ]
  [ "$(printf '%s\n' "${lineas[@]}" | sort -n | uniq | wc -l)" -eq 6 ]
}
```

Conservar además las pruebas `c1`–`c6`, `c9` y `c10`, incluyendo permisos exactos, rama única, nombre, concurrencia, job único, acciones fijadas por SHA, limpieza y `actionlint`.

### Verificación

```bash
bats infra/asterisk/tests/ci-imagen.bats
actionlint .github/workflows/asterisk-imagen.yml
```

Salida esperada:

```text
1..10
ok 1 ...
ok 2 ...
ok 3 ...
ok 4 ...
ok 5 ...
ok 6 ...
ok 7 ...
ok 8 ...
ok 9 ...
ok 10 ...
```

`actionlint` no imprime nada y termina con código 0.

### Criterios de aceptación

- El bloque `env:` coincide exactamente con los 11 pares esperados.
- Cada comprobación contiene su comando completo y `set -euo pipefail` en su propio paso.
- Las seis comprobaciones están entre `docker build` y el humo.
- La limpieza contiene exactamente `down -v --remove-orphans || true` y `rm -f infra/asterisk/.env` dentro de `if: always()`.
- Existe un único job llamado `imagen`.
- No aparecen `docker login`, `docker push`, `--build-arg`, `docker/build-push-action`, `ASTERISK_TAILNET` ni `TRANSCRIBIR_LAB`.
- El diff de esta tarea se limita a `infra/asterisk/tests/ci-imagen.bats` y queda por debajo de 20 KB.

## Tarea 3: Conservar la eliminación del hostname y de rutas personales

### Archivos

No crear ni modificar archivos. Conservar exactamente:

- `infra/asterisk/README.md`
- `infra/asterisk/scripts/certificado-lab.sh`
- `infra/asterisk/scripts/llamada-wss-prueba.py`
- `infra/asterisk/scripts/registro-wss-prueba.py`
- `infra/asterisk/softphone/app.js`
- `infra/asterisk/softphone/index.html`
- `infra/asterisk/tests/humo.sh`
- `infra/asterisk/tests/publicacion.bats`
- `infra/asterisk/tests/softphone-configuracion.cjs`
- `infra/asterisk/tests/softphone.bats`
- `infra/asterisk/tests/webrtc.bats`

No tocar `docs/CI-RUNNERS-XEON.md`.

### Test completo TDD

Conservar en `infra/asterisk/tests/publicacion.bats`:

```bash
@test "p-host: ningún archivo versionado contiene el id de la tailnet del Xeon" {
  id="tail86"; id="${id}4b6d"
  run git -C "$BATS_TEST_DIRNAME" grep -l -F "$id" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "p-home: ningún archivo de infra/asterisk contiene una ruta de un directorio personal" {
  h="/ho"; h="${h}me/"
  run git -C "$BATS_TEST_DIRNAME" grep -l -F "$h" -- ':(top)infra/asterisk'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

### Verificación

```bash
bats infra/asterisk/tests/publicacion.bats
node infra/asterisk/tests/softphone-configuracion.cjs
set +e
git grep -lE 'tail.?86.?[4]b6d|xeon-x99.{1,2}tail' -- ':(top)'
rc_host=$?
git grep -nE '/home/' -- infra/asterisk
rc_home=$?
set -e
test "$rc_host" -eq 1
test "$rc_home" -eq 1
```

Salida esperada:

```text
1..9
ok 1 ...
ok 2 ...
ok 9 ...
UA creado
```

Ambos `git grep` no imprimen nada y terminan con código 1.

### Criterios de aceptación

- No queda el identificador de la tailnet personal en archivos versionados.
- No queda ninguna ruta `/home/` dentro de `infra/asterisk`.
- `REGISTRO_SIP="${REGISTRO_SIP:-}"` permanece en `infra/asterisk/tests/humo.sh:226`.
- No se modifican certificados, llaves, `.env`, dialplan ni documentación fuera de `infra/asterisk`.

## Fuera de alcance

- No leer, imprimir, copiar ni resumir secretos, contraseñas, tokens, API keys, certificados, llaves, `.env` ni archivos sops.
- No ejecutar Docker, `docker compose`, el build de Asterisk ni `humo.sh` localmente.
- No modificar `.github/workflows/asterisk-imagen.yml`.
- No modificar `infra/asterisk/Dockerfile`, `build/`, `templates/`, `local/`, extensiones ni dialplan.
- No rehacer la copia de `infra/asterisk`.
- No tocar el laboratorio vivo, `asterisk-1511`, imágenes `:lab` ni otros worktrees.
- No instalar dependencias nuevas.
- No crear PR ni fusionar ramas.
- No publicar imágenes ni ejecutar `docker login` o `docker push`.

PLAN_LISTO
## Diagnóstico

- Rama `ci/asterisk-endurecido-r2`, árbol limpio, `HEAD=51046229`. Las tareas funcionales ya están aplicadas en los commits `8ce2cc14`, `ac3dd228`, `3469ee52`, `a6b2c8d4`, `c097d8c5`, `255c9e7e` y `51046229`.
- La IP personal fue reemplazada por `100.64.0.10`: `infra/asterisk/docker-compose.tailscale.yml:8-10`, `entrypoint.sh:41`, `scripts/validar-publicacion.sh:10`, protegida por `tests/publicacion.bats:64-72`; `tests/humo.sh:169-180` usa el valor de ejemplo.
- El hostname fue reemplazado por `laboratorio.tailnet.example`: `softphone/app.js:13-16`, `scripts/certificado-lab.sh:21-23`, `tests/softphone-configuracion.cjs:20-30`; las prohibiciones están en `tests/publicacion.bats:74-90`. `REGISTRO_SIP` tiene valor vacío por defecto en `tests/humo.sh:225-230`.
- El workflow existente cumple el contrato en `.github/workflows/asterisk-imagen.yml`: nombre `:1`, trigger y rama `:12-15`, permisos `:18-19`, concurrencia `:22-24`, job único `:26-30`, seis comprobaciones `:57-88`, humo `:92-107` y limpieza `:110-115`.
- El test del workflow ya fue endurecido en `infra/asterisk/tests/ci-imagen.bats`: `WF_OVERRIDE` y helpers `:13-65`, entorno exacto `:129-157`, seis comandos completos `:159-228`, job único y `actionlint` `:230-243`.
- Verificado: `bats infra/asterisk/tests/ci-imagen.bats` produce `1..10`; las dos mutaciones temporales fallan con código 1; `actionlint` termina con código 0; `bats infra/asterisk/tests/publicacion.bats` produce `1..9`; el test Node termina con `UA creado`.

## Patrones de diseño (Refactoring Guru)

**No**. Son aserciones estáticas sobre un único YAML y pruebas de regresión; introducir un patrón añadiría indirección sin mejorar el contrato.

## Cambios al plan

No cambian los criterios funcionales.

- Los ítems `[REPETIDO]` se especifican mediante extracción exacta del bloque `env:` y del contenido `run:`, no mediante búsquedas globales.
- El bloque real de humo contiene exactamente 11 pares obligatorios, no 12.
- La suite final contiene 10 pruebas, incluyendo `c9` para el job único y `c10` para `actionlint`.
- La verificación de `/home/` queda limitada a `infra/asterisk`; una búsqueda global sería falsa porque existen rutas documentales fuera de ese árbol.
- `node infra/asterisk/tests/softphone-configuracion.cjs` imprime `UA creado`; el criterio correcto es salida exitosa, no salida vacía.

## Tarea 1: Conservar la eliminación de la IP personal

### Archivos

No crear ni modificar archivos. Conservar exactamente:

- `infra/asterisk/CUTOVER_GTD.md`
- `infra/asterisk/README.md`
- `infra/asterisk/docker-compose.tailscale.yml`
- `infra/asterisk/entrypoint.sh`
- `infra/asterisk/scripts/certificado-lab.sh`
- `infra/asterisk/scripts/llamada-wss-prueba.py`
- `infra/asterisk/scripts/registro-wss-prueba.py`
- `infra/asterisk/scripts/validar-publicacion.sh`
- `infra/asterisk/softphone/index.html`
- `infra/asterisk/tests/hook.bats`
- `infra/asterisk/tests/humo.sh`
- `infra/asterisk/tests/infra.bats`
- `infra/asterisk/tests/publicacion.bats`
- `infra/asterisk/tests/softphone.bats`
- `infra/asterisk/tests/webrtc.bats`

No cambiar el ejemplo `100.64.0.10`.

### Test completo TDD

Conservar estos tests en `infra/asterisk/tests/publicacion.bats`:

```bash
@test "p5: pasa con 127.0.0.1 y con 100.64.0.10" {
  _render 127.0.0.1 8089 tcp
  run bash "$VALIDAR" "$BATS_TEST_TMPDIR/render.json"
  [ "$status" -eq 0 ]
  _render 100.64.0.10 5060 udp
  run bash "$VALIDAR" "$BATS_TEST_TMPDIR/render.json"
  [ "$status" -eq 0 ]
}

@test "p-ip: ningún archivo versionado contiene la IP de tailnet del Xeon" {
  ip="100.{1,2}88"; ip="${ip}.{1,2}136.{1,2}51"
  run git -C "$BATS_TEST_DIRNAME" grep -l -E "$ip" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

### Verificación

```bash
bats infra/asterisk/tests/publicacion.bats
set +e
git grep -lE '100.{1,2}88.{1,2}136.{1,2}51' -- ':(top)'
rc=$?
set -e
test "$rc" -eq 1
```

Salida esperada:

```text
1..9
ok 1 ...
ok 2 ...
ok 9 ...
```

El `git grep` no imprime nada y termina con código 1.

### Criterios de aceptación

- No aparece la IP personal en archivos versionados.
- `100.64.0.10` permanece como ejemplo y en sus pruebas.
- No se modifican Dockerfile, dialplan, certificados, llaves ni archivos fuera de la lista.

## Tarea 2: Blindar estructuralmente el test del workflow

### Archivos

Modificar únicamente:

- `infra/asterisk/tests/ci-imagen.bats`

No modificar:

- `.github/workflows/asterisk-imagen.yml`
- ningún otro archivo de `infra/asterisk`

Si el contenido de `ci-imagen.bats` coincide con `HEAD=51046229`, conservarlo y ejecutar las verificaciones; no duplicar helpers ni pruebas.

### TDD: pruebas rojas de mutación

Usar una copia temporal del workflow, nunca modificar el archivo versionado.

Mutación del entorno:

```bash
tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT
cp .github/workflows/asterisk-imagen.yml "$tmp"
sed -i '/^[[:space:]]*LAB_CERT_MONTADO:/s/^/# /' "$tmp"
set +e
WF_OVERRIDE="$tmp" bats --filter 'c7:' infra/asterisk/tests/ci-imagen.bats
rc=$?
set -e
test "$rc" -ne 0
```

Salida esperada:

```text
1..1
not ok 1 c7: el paso de humo tiene exactamente el entorno requerido
```

Mutación de comando comentado:

```bash
tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT
cp .github/workflows/asterisk-imagen.yml "$tmp"
sed -i '/! docker run.*grep -qE/s/^/          # /' "$tmp"
set +e
WF_OVERRIDE="$tmp" bats --filter 'c8:' infra/asterisk/tests/ci-imagen.bats
rc=$?
set -e
test "$rc" -ne 0
```

Salida esperada:

```text
1..1
not ok 1 c8: las seis comprobaciones son comandos completos, estrictos y ordenados
```

### Helpers exactos

`setup()` debe ser exactamente:

```bash
setup() {
  WF="${WF_OVERRIDE:-$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml}"
}
```

Añadir una sola vez:

```bash
_run_del_paso() {
  _paso "$1" |
    awk '
      /^        run: \|$/ {capturando=1; next}
      capturando && /^        [^ ]/ {exit}
      capturando {print}
    ' |
    sed -E 's/^[[:space:]]+//'
}

_env_del_humo() {
  _paso 'bash infra/asterisk/tests/humo.sh' |
    awk '
      /^        env:$/ {capturando=1; next}
      capturando && /^        run:/ {exit}
      capturando {print}
    ' |
    sed -E 's/^[[:space:]]+//'
}

_exige_comando_estricto() {
  local ancla="$1"
  local comando="$2"
  local ejecucion
  ejecucion="$(_run_del_paso "$ancla")"
  grep -Fxq 'set -euo pipefail' <<< "$ejecucion"
  grep -Fxq -- "$comando" <<< "$ejecucion"
}
```

### Test completo para `c7`

Reemplazar íntegramente la prueba `c7`:

```bash
@test "c7: el paso de humo tiene exactamente el entorno requerido" {
  [ -f "$WF" ]

  esperado="$(printf '%s\n' \
    'ASTERISK_IMAGEN: seguridad-graneros/asterisk-1511:endurecido' \
    'ASTERISK_CONTENEDOR: asterisk-endurecido' \
    'COMPOSE_PROJECT_NAME: asterisk-endurecido' \
    'LAB_SUBNET: 172.29.17.0/24' \
    'ASTERISK_LAB_IP: 172.29.17.2' \
    'ASTERISK_PUERTO_SIP: 25060' \
    'ASTERISK_PUERTO_RTP: 13000-13050' \
    'ASTERISK_PUERTO_WSS: 28089' \
    'LAB_CERT_DIR: ${{ runner.temp }}/asterisk-certs' \
    'LAB_CERT_MONTADO: ${{ runner.temp }}/asterisk-certs/montado' \
    'LAB_CERT_SIN_TAILSCALE: 1')"

  [ "$(_env_del_humo)" = "$esperado" ]

  humo="$(_paso 'bash infra/asterisk/tests/humo.sh')"
  grep -Fxq '          bash infra/asterisk/tests/humo.sh' "$WF"
  [[ "$humo" != *'ASTERISK_TAILNET'* ]]
  [[ "$humo" != *'TRANSCRIBIR_LAB'* ]]

  limpieza="$(_paso 'if: always()')"
  grep -Fqx '          docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true' \
    <(printf '%s\n' "$limpieza")
  grep -Fqx '          rm -f infra/asterisk/.env' \
    <(printf '%s\n' "$limpieza")
}
```

### Test completo para `c8`

Reemplazar íntegramente la prueba `c8`:

```bash
@test "c8: las seis comprobaciones son comandos completos, estrictos y ordenados" {
  [ -f "$WF" ]

  for literal in \
    'bats infra/asterisk/tests/' \
    'docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk' \
    'bash infra/asterisk/tests/humo.sh' \
    "'^Asterisk 20\.22\.0'" \
    '"100:101"' \
    'Error loading shared library' \
    '(cdr|cel)_' \
    'test ! -e /usr/include' \
    'rm -f infra/asterisk/.env' \
    'timeout-minutes: 120' \
    'cancel-in-progress: true' \
    'persist-credentials: false' \
    'python3-websocket' \
    '-gt 50'; do
    grep -qF -- "$literal" "$WF"
  done

  run grep -niE \
    -- 'carga-segura|CARGA_MAX|MAKE_JOBS|--build-arg|ASTERISK_TAILNET|TRANSCRIBIR_LAB|docker/build-push-action|docker login' \
    "$WF"
  [ "$status" -eq 1 ]
  [ -z "$output" ]

  cmd_asterisk="$(cat <<'EOF'
docker run --rm --entrypoint asterisk seguridad-graneros/asterisk-1511:endurecido -V | grep -q '^Asterisk 20\.22\.0'
EOF
)"
  cmd_uid="$(cat <<'EOF'
test "$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -u asterisk):$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -g asterisk)" = "100:101"
EOF
)"
  cmd_modulos="$(cat <<'EOF'
test "$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/*.so | wc -l')" -gt 50
EOF
)"
  cmd_ldd="$(cat <<'EOF'
salida="$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'command -v ldd >/dev/null || { echo SIN_LDD; exit 0; }; for f in /usr/lib/asterisk/modules/*.so /usr/sbin/asterisk; do ldd $f 2>&1 | grep -q "Error loading shared library" && echo $f; done; true')"; test -z "$salida"
EOF
)"
  cmd_cdr="$(cat <<'EOF'
! docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/ | grep -qE "^(cdr|cel)_"'
EOF
)"
  cmd_headers="$(cat <<'EOF'
docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'test ! -e /usr/include'
EOF
)"

  comandos=("$cmd_asterisk" "$cmd_uid" "$cmd_modulos" "$cmd_ldd" "$cmd_cdr" "$cmd_headers")
  build="$(grep -nF 'docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk' "$WF" | head -1 | cut -d: -f1)"
  humo="$(grep -nF 'bash infra/asterisk/tests/humo.sh' "$WF" | head -1 | cut -d: -f1)"
  [ -n "$build" ]
  [ -n "$humo" ]

  lineas=()
  for comando in "${comandos[@]}"; do
    _exige_comando_estricto "$comando" "$comando"
    linea="$(_inicio "$comando")"
    [ "$linea" -gt "$build" ]
    [ "$linea" -lt "$humo" ]
    lineas+=("$linea")
  done

  [ "${#lineas[@]}" -eq 6 ]
  [ "$(printf '%s\n' "${lineas[@]}" | sort -n | uniq | wc -l)" -eq 6 ]
}
```

Conservar además las pruebas `c1`–`c6`, `c9` y `c10`, incluyendo permisos exactos, rama única, nombre, concurrencia, job único, acciones fijadas por SHA, limpieza y `actionlint`.

### Verificación

```bash
bats infra/asterisk/tests/ci-imagen.bats
actionlint .github/workflows/asterisk-imagen.yml
```

Salida esperada:

```text
1..10
ok 1 ...
ok 2 ...
ok 3 ...
ok 4 ...
ok 5 ...
ok 6 ...
ok 7 ...
ok 8 ...
ok 9 ...
ok 10 ...
```

`actionlint` no imprime nada y termina con código 0.

### Criterios de aceptación

- El bloque `env:` coincide exactamente con los 11 pares esperados.
- Cada comprobación contiene su comando completo y `set -euo pipefail` en su propio paso.
- Las seis comprobaciones están entre `docker build` y el humo.
- La limpieza contiene exactamente `down -v --remove-orphans || true` y `rm -f infra/asterisk/.env` dentro de `if: always()`.
- Existe un único job llamado `imagen`.
- No aparecen `docker login`, `docker push`, `--build-arg`, `docker/build-push-action`, `ASTERISK_TAILNET` ni `TRANSCRIBIR_LAB`.
- El diff de esta tarea se limita a `infra/asterisk/tests/ci-imagen.bats` y queda por debajo de 20 KB.

## Tarea 3: Conservar la eliminación del hostname y de rutas personales

### Archivos

No crear ni modificar archivos. Conservar exactamente:

- `infra/asterisk/README.md`
- `infra/asterisk/scripts/certificado-lab.sh`
- `infra/asterisk/scripts/llamada-wss-prueba.py`
- `infra/asterisk/scripts/registro-wss-prueba.py`
- `infra/asterisk/softphone/app.js`
- `infra/asterisk/softphone/index.html`
- `infra/asterisk/tests/humo.sh`
- `infra/asterisk/tests/publicacion.bats`
- `infra/asterisk/tests/softphone-configuracion.cjs`
- `infra/asterisk/tests/softphone.bats`
- `infra/asterisk/tests/webrtc.bats`

No tocar `docs/CI-RUNNERS-XEON.md`.

### Test completo TDD

Conservar en `infra/asterisk/tests/publicacion.bats`:

```bash
@test "p-host: ningún archivo versionado contiene el id de la tailnet del Xeon" {
  id="tail86"; id="${id}4b6d"
  run git -C "$BATS_TEST_DIRNAME" grep -l -F "$id" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "p-home: ningún archivo de infra/asterisk contiene una ruta de un directorio personal" {
  h="/ho"; h="${h}me/"
  run git -C "$BATS_TEST_DIRNAME" grep -l -F "$h" -- ':(top)infra/asterisk'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

### Verificación

```bash
bats infra/asterisk/tests/publicacion.bats
node infra/asterisk/tests/softphone-configuracion.cjs
set +e
git grep -lE 'tail.?86.?[4]b6d|xeon-x99.{1,2}tail' -- ':(top)'
rc_host=$?
git grep -nE '/home/' -- infra/asterisk
rc_home=$?
set -e
test "$rc_host" -eq 1
test "$rc_home" -eq 1
```

Salida esperada:

```text
1..9
ok 1 ...
ok 2 ...
ok 9 ...
UA creado
```

Ambos `git grep` no imprimen nada y terminan con código 1.

### Criterios de aceptación

- No queda el identificador de la tailnet personal en archivos versionados.
- No queda ninguna ruta `/home/` dentro de `infra/asterisk`.
- `REGISTRO_SIP="${REGISTRO_SIP:-}"` permanece en `infra/asterisk/tests/humo.sh:226`.
- No se modifican certificados, llaves, `.env`, dialplan ni documentación fuera de `infra/asterisk`.

## Fuera de alcance

- No leer, imprimir, copiar ni resumir secretos, contraseñas, tokens, API keys, certificados, llaves, `.env` ni archivos sops.
- No ejecutar Docker, `docker compose`, el build de Asterisk ni `humo.sh` localmente.
- No modificar `.github/workflows/asterisk-imagen.yml`.
- No modificar `infra/asterisk/Dockerfile`, `build/`, `templates/`, `local/`, extensiones ni dialplan.
- No rehacer la copia de `infra/asterisk`.
- No tocar el laboratorio vivo, `asterisk-1511`, imágenes `:lab` ni otros worktrees.
- No instalar dependencias nuevas.
- No crear PR ni fusionar ramas.
- No publicar imágenes ni ejecutar `docker login` o `docker push`.

PLAN_LISTO
