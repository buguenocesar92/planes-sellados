## Diagnóstico

El checkout está en `ci/asterisk-endurecido-r2`, `HEAD=fa5b0814`, sin cambios sin confirmar.

- El workflow objetivo ya cumple el contrato: nombre y trigger en `.github/workflows/asterisk-imagen.yml:1-24`, un único job en `:26-30`, seis comprobaciones estrictas en `:57-88`, humo en `:92-107` y limpieza en `:109-115`.
- `infra/asterisk/tests/ci-imagen.bats:13-18` crea `WFA` eliminando comentarios antes de analizar el YAML. Por eso `c7` en `:183-211` acepta comentarios adicionales dentro de `env:`; la mutación de `ci-imagen-mutaciones.bats:163-168` actualmente pasa.
- La suite tiene 12 pruebas: `c11` y `c12` en `infra/asterisk/tests/ci-imagen.bats:271-307`, aunque el contrato exige exactamente 10. La ejecución actual produce `1..12`.
- Hay dos archivos añadidos fuera del alcance: `infra/asterisk/tests/ci-imagen-mutaciones.bats:1-174` y `infra/asterisk/tests/humo-tuberias.bats:1-178`.
- `infra/asterisk/tests/humo.sh` contiene cambios fuera del plan en `:115-146`, `:166-188`, `:227-244` y `:281`; `infra/asterisk/tests/humo-transcripcion.sh:136` también fue modificado. La revisión 5 exige restaurarlos al estado sellado `51046229`.
- La eliminación de valores personales ya está aplicada y cubierta: IP de ejemplo en `infra/asterisk/docker-compose.tailscale.yml:8-10`, `entrypoint.sh:41`, `scripts/validar-publicacion.sh:10`; hostname de ejemplo en `softphone/app.js:13-16` y `scripts/certificado-lab.sh:21-23`; pruebas en `infra/asterisk/tests/publicacion.bats:46-89`.
- `REGISTRO_SIP` conserva el valor vacío por defecto en `infra/asterisk/tests/humo.sh:236`.

## Patrones de diseño (Refactoring Guru)

**No**. La solución consiste en aserciones estáticas sobre un workflow YAML y pruebas de regresión; un patrón de diseño añadiría indirección sin mejorar el contrato.

## Cambios al plan

No cambian los criterios funcionales. Se incorporan explícitamente las correcciones de la revisión 5:

- comparar `env:` desde el archivo original, incluyendo comentarios;
- eliminar `c11` y `c12`;
- eliminar los dos archivos de pruebas añadidos fuera de alcance;
- restaurar exactamente `humo.sh` y `humo-transcripcion.sh` desde `51046229`.

## Tarea 1: Restaurar el perímetro sellado

### Archivos exactos

Eliminar:

- `infra/asterisk/tests/ci-imagen-mutaciones.bats`
- `infra/asterisk/tests/humo-tuberias.bats`

Restaurar desde `51046229`:

- `infra/asterisk/tests/humo.sh`
- `infra/asterisk/tests/humo-transcripcion.sh`

No modificar ningún otro archivo en esta tarea.

### Qué cambiar

Usar únicamente estos objetivos explícitos:

```bash
git rm -- infra/asterisk/tests/ci-imagen-mutaciones.bats \
          infra/asterisk/tests/humo-tuberias.bats

git restore --source=51046229 -- \
  infra/asterisk/tests/humo.sh \
  infra/asterisk/tests/humo-transcripcion.sh
```

No conservar endurecimientos de tuberías, CDR/CEL ni cambios de lógica de `humo.sh`; pertenecen a otro plan.

### Test completo TDD

Ejecutar:

```bash
set -euo pipefail

test ! -e infra/asterisk/tests/ci-imagen-mutaciones.bats
test ! -e infra/asterisk/tests/humo-tuberias.bats

git diff --quiet 51046229 -- \
  infra/asterisk/tests/humo.sh \
  infra/asterisk/tests/humo-transcripcion.sh
```

### Verificación y salida esperada

```bash
git diff --name-status 51046229 -- infra/asterisk/tests
```

Debe listar únicamente:

```text
M	infra/asterisk/tests/ci-imagen.bats
```

### Criterios de aceptación

- Los dos archivos añadidos desaparecen.
- Ambos scripts coinciden byte a byte con `51046229`.
- No se modifica `.github/workflows/asterisk-imagen.yml`.
- No se crea ningún test permanente nuevo.

## Tarea 2: Blindar estructuralmente `ci-imagen.bats`

### Archivos exactos

Modificar únicamente:

- `infra/asterisk/tests/ci-imagen.bats`

No modificar:

- `.github/workflows/asterisk-imagen.yml`
- ningún script de humo
- ningún otro archivo de `infra/asterisk`

### Qué cambiar

Conservar `WFA` para ignorar comentarios al localizar pasos, pero extraer `env:` desde `WF`, no desde `WFA`.

El bloque `setup()` debe conservar esta forma:

```bash
setup() {
  WF="${WF_OVERRIDE:-$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml}"
  WFA="$BATS_TEST_TMPDIR/activo.yml"
  grep -vE '^[[:space:]]*#' "$WF" > "$WFA" || true

  # Conservar sin cambios los seis cmd_* actuales:
  # cmd_asterisk, cmd_uid, cmd_modulos, cmd_ldd, cmd_cdr y cmd_headers.
}
```

Reemplazar íntegramente `_env_del_humo()` por:

```bash
_env_del_humo() {
  awk '
    /^        env:$/ {capturando=1; next}
    capturando && /^        run:/ {exit}
    capturando {print}
  ' "$WF" |
    sed -E 's/^[[:space:]]+//'
}
```

Esto debe conservar comentarios dentro del bloque y hacer fallar la comparación si aparece cualquier línea adicional.

Eliminar íntegramente las pruebas cuyos títulos comienzan por:

```text
@test "c11:
@test "c12:
```

Conservar `c1` a `c10`.

### Test completo TDD para `c7`

La prueba debe quedar exactamente así:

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
  grep -Fxq '          bash infra/asterisk/tests/humo.sh' "$WFA"
  [[ "$humo" != *'ASTERISK_TAILNET'* ]]
  [[ "$humo" != *'TRANSCRIBIR_LAB'* ]]

  limpieza="$(_paso 'if: always()')"
  grep -Fqx \
    '          docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true' \
    <(printf '%s\n' "$limpieza")
  grep -Fqx \
    '          rm -f infra/asterisk/.env' \
    <(printf '%s\n' "$limpieza")
}
```

### Test completo TDD para `c8`

Debe comprobar los seis comandos completos, cada uno en su propio paso, con `set -euo pipefail`, y entre el build y el humo:

```bash
@test "c8: las seis comprobaciones son comandos completos, estrictos y ordenados" {
  [ -f "$WF" ]

  comandos=(
    "$cmd_asterisk"
    "$cmd_uid"
    "$cmd_modulos"
    "$cmd_ldd"
    "$cmd_cdr"
    "$cmd_headers"
  )

  build="$(_inicio 'docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk')"
  humo="$(_inicio 'bash infra/asterisk/tests/humo.sh')"
  [ -n "$build" ]
  [ -n "$humo" ]

  lineas=()
  for comando in "${comandos[@]}"; do
    ejecucion="$(_run_del_paso "$comando")"
    grep -Fxq 'set -euo pipefail' <<< "$ejecucion"
    grep -Fxq -- "$comando" <<< "$ejecucion"

    linea="$(_inicio "$comando")"
    [ "$linea" -gt "$build" ]
    [ "$linea" -lt "$humo" ]
    lineas+=("$linea")
  done

  [ "${#lineas[@]}" -eq 6 ]
  [ "$(printf '%s\n' "${lineas[@]}" | sort -n | uniq | wc -l)" -eq 6 ]

  run grep -niE \
    -- 'carga-segura|CARGA_MAX|MAKE_JOBS|--build-arg|ASTERISK_TAILNET|TRANSCRIBIR_LAB|docker/build-push-action|docker login' \
    "$WFA"
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

### Mutaciones obligatorias

La primera mutación debe añadir un comentario dentro de `env:` sin eliminar ninguna variable:

```bash
tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT
cp .github/workflows/asterisk-imagen.yml "$tmp"
sed -i \
  's/^          LAB_CERT_SIN_TAILSCALE: 1$/          LAB_CERT_SIN_TAILSCALE: 1\
          # comentario no permitido/' \
  "$tmp"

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

La segunda mutación debe comentar el comando CDR/CEL:

```bash
tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT
cp .github/workflows/asterisk-imagen.yml "$tmp"
sed -i \
  '/^          ! docker run.*grep -qE/s/^          /          # /' \
  "$tmp"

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

### Verificación

```bash
command -v actionlint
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

`actionlint` no debe imprimir nada y debe terminar con código `0`.

### Criterios de aceptación

- La suite produce exactamente `1..10`.
- `c7` rechaza cualquier comentario adicional dentro de `env:`.
- `c7` compara exactamente los 11 pares esperados.
- `c8` exige los seis comandos completos y `set -euo pipefail` en seis pasos distintos.
- `c9` conserva un único job llamado `imagen`.
- `c10` conserva la comprobación de `actionlint`.
- No aparecen `docker login`, `docker push`, `--build-arg`, `docker/build-push-action`, `ASTERISK_TAILNET` ni `TRANSCRIBIR_LAB`.
- El único archivo modificado por esta tarea es `infra/asterisk/tests/ci-imagen.bats`.

## Tarea 3: Conservar la eliminación de la IP personal

### Archivos exactos

No crear ni modificar archivos. Conservar:

- `infra/asterisk/docker-compose.tailscale.yml`
- `infra/asterisk/entrypoint.sh`
- `infra/asterisk/scripts/validar-publicacion.sh`
- `infra/asterisk/tests/publicacion.bats`
- `infra/asterisk/tests/infra.bats`
- `infra/asterisk/tests/humo.sh`

### Test completo TDD

La prueba debe conservar estos casos:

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
  ip="100.{1,2}88"
  ip="${ip}.{1,2}136.{1,2}51"
  run git -C "$BATS_TEST_DIRNAME" grep -l -E "$ip" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

### Verificación

```bash
bats infra/asterisk/tests/publicacion.bats
```

Salida esperada:

```text
1..9
ok 1 ...
ok 2 ...
ok 3 ...
ok 4 ...
ok 5 ...
ok 6 ...
ok 7 ...
ok 8 ...
ok 9 ...
```

### Criterios de aceptación

- La IP personal no aparece en archivos versionados.
- `100.64.0.10` permanece únicamente como valor de ejemplo permitido.
- `REGISTRO_SIP="${REGISTRO_SIP:-}"` permanece con valor vacío por defecto.
- No se tocan certificados, llaves, dialplan ni `.env`.

## Tarea 4: Conservar la eliminación del hostname y rutas personales

### Archivos exactos

No crear ni modificar archivos. Conservar:

- `infra/asterisk/softphone/app.js`
- `infra/asterisk/softphone/index.html`
- `infra/asterisk/scripts/certificado-lab.sh`
- `infra/asterisk/tests/softphone-configuracion.cjs`
- `infra/asterisk/tests/publicacion.bats`
- `infra/asterisk/tests/softphone.bats`
- `infra/asterisk/tests/webrtc.bats`

### Test completo TDD

Conservar estas pruebas:

```bash
@test "p-host: ningún archivo versionado contiene el id de la tailnet del Xeon" {
  id="tail86"
  id="${id}4b6d"
  run git -C "$BATS_TEST_DIRNAME" grep -l -F "$id" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "p-home: ningún archivo de infra/asterisk contiene una ruta de un directorio personal" {
  h="/ho"
  h="${h}me/"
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
ok 3 ...
ok 4 ...
ok 5 ...
ok 6 ...
ok 7 ...
ok 8 ...
ok 9 ...
UA creado
```

Ambos `git grep` deben no imprimir nada y terminar con código `1`.

### Criterios de aceptación

- No queda el identificador real de la tailnet.
- No queda ninguna ruta `/home/` dentro de `infra/asterisk`.
- El hostname de ejemplo permanece en la configuración del softphone.
- No se modifica `docs/CI-RUNNERS-XEON.md`.

## Fuera de alcance

- No leer, imprimir, copiar ni resumir contraseñas, tokens, API keys, certificados, llaves, `.env`, archivos sops ni archivos de credenciales.
- No modificar `.github/workflows/asterisk-imagen.yml`.
- No modificar `infra/asterisk/Dockerfile`, `build/`, `templates/`, `local/`, extensiones ni dialplan.
- No ejecutar Docker, `docker compose`, el build de Asterisk ni `humo.sh` localmente.
- No instalar dependencias.
- No crear tests auxiliares permanentes.
- No tocar otros worktrees, el laboratorio vivo, imágenes, registros, `docker login` ni `docker push`.
- No modificar documentación fuera de los archivos expresamente indicados.
- El resultado debe limitarse a la restauración del perímetro y a `infra/asterisk/tests/ci-imagen.bats`; mantener el diff por debajo de 20 KB.

PLAN_LISTO
## Diagnóstico

El checkout está en `ci/asterisk-endurecido-r2`, `HEAD=fa5b0814`, sin cambios sin confirmar.

- El workflow objetivo ya cumple el contrato: nombre y trigger en `.github/workflows/asterisk-imagen.yml:1-24`, un único job en `:26-30`, seis comprobaciones estrictas en `:57-88`, humo en `:92-107` y limpieza en `:109-115`.
- `infra/asterisk/tests/ci-imagen.bats:13-18` crea `WFA` eliminando comentarios antes de analizar el YAML. Por eso `c7` en `:183-211` acepta comentarios adicionales dentro de `env:`; la mutación de `ci-imagen-mutaciones.bats:163-168` actualmente pasa.
- La suite tiene 12 pruebas: `c11` y `c12` en `infra/asterisk/tests/ci-imagen.bats:271-307`, aunque el contrato exige exactamente 10. La ejecución actual produce `1..12`.
- Hay dos archivos añadidos fuera del alcance: `infra/asterisk/tests/ci-imagen-mutaciones.bats:1-174` y `infra/asterisk/tests/humo-tuberias.bats:1-178`.
- `infra/asterisk/tests/humo.sh` contiene cambios fuera del plan en `:115-146`, `:166-188`, `:227-244` y `:281`; `infra/asterisk/tests/humo-transcripcion.sh:136` también fue modificado. La revisión 5 exige restaurarlos al estado sellado `51046229`.
- La eliminación de valores personales ya está aplicada y cubierta: IP de ejemplo en `infra/asterisk/docker-compose.tailscale.yml:8-10`, `entrypoint.sh:41`, `scripts/validar-publicacion.sh:10`; hostname de ejemplo en `softphone/app.js:13-16` y `scripts/certificado-lab.sh:21-23`; pruebas en `infra/asterisk/tests/publicacion.bats:46-89`.
- `REGISTRO_SIP` conserva el valor vacío por defecto en `infra/asterisk/tests/humo.sh:236`.

## Patrones de diseño (Refactoring Guru)

**No**. La solución consiste en aserciones estáticas sobre un workflow YAML y pruebas de regresión; un patrón de diseño añadiría indirección sin mejorar el contrato.

## Cambios al plan

No cambian los criterios funcionales. Se incorporan explícitamente las correcciones de la revisión 5:

- comparar `env:` desde el archivo original, incluyendo comentarios;
- eliminar `c11` y `c12`;
- eliminar los dos archivos de pruebas añadidos fuera de alcance;
- restaurar exactamente `humo.sh` y `humo-transcripcion.sh` desde `51046229`.

## Tarea 1: Restaurar el perímetro sellado

### Archivos exactos

Eliminar:

- `infra/asterisk/tests/ci-imagen-mutaciones.bats`
- `infra/asterisk/tests/humo-tuberias.bats`

Restaurar desde `51046229`:

- `infra/asterisk/tests/humo.sh`
- `infra/asterisk/tests/humo-transcripcion.sh`

No modificar ningún otro archivo en esta tarea.

### Qué cambiar

Usar únicamente estos objetivos explícitos:

```bash
git rm -- infra/asterisk/tests/ci-imagen-mutaciones.bats \
          infra/asterisk/tests/humo-tuberias.bats

git restore --source=51046229 -- \
  infra/asterisk/tests/humo.sh \
  infra/asterisk/tests/humo-transcripcion.sh
```

No conservar endurecimientos de tuberías, CDR/CEL ni cambios de lógica de `humo.sh`; pertenecen a otro plan.

### Test completo TDD

Ejecutar:

```bash
set -euo pipefail

test ! -e infra/asterisk/tests/ci-imagen-mutaciones.bats
test ! -e infra/asterisk/tests/humo-tuberias.bats

git diff --quiet 51046229 -- \
  infra/asterisk/tests/humo.sh \
  infra/asterisk/tests/humo-transcripcion.sh
```

### Verificación y salida esperada

```bash
git diff --name-status 51046229 -- infra/asterisk/tests
```

Debe listar únicamente:

```text
M	infra/asterisk/tests/ci-imagen.bats
```

### Criterios de aceptación

- Los dos archivos añadidos desaparecen.
- Ambos scripts coinciden byte a byte con `51046229`.
- No se modifica `.github/workflows/asterisk-imagen.yml`.
- No se crea ningún test permanente nuevo.

## Tarea 2: Blindar estructuralmente `ci-imagen.bats`

### Archivos exactos

Modificar únicamente:

- `infra/asterisk/tests/ci-imagen.bats`

No modificar:

- `.github/workflows/asterisk-imagen.yml`
- ningún script de humo
- ningún otro archivo de `infra/asterisk`

### Qué cambiar

Conservar `WFA` para ignorar comentarios al localizar pasos, pero extraer `env:` desde `WF`, no desde `WFA`.

El bloque `setup()` debe conservar esta forma:

```bash
setup() {
  WF="${WF_OVERRIDE:-$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml}"
  WFA="$BATS_TEST_TMPDIR/activo.yml"
  grep -vE '^[[:space:]]*#' "$WF" > "$WFA" || true

  # Conservar sin cambios los seis cmd_* actuales:
  # cmd_asterisk, cmd_uid, cmd_modulos, cmd_ldd, cmd_cdr y cmd_headers.
}
```

Reemplazar íntegramente `_env_del_humo()` por:

```bash
_env_del_humo() {
  awk '
    /^        env:$/ {capturando=1; next}
    capturando && /^        run:/ {exit}
    capturando {print}
  ' "$WF" |
    sed -E 's/^[[:space:]]+//'
}
```

Esto debe conservar comentarios dentro del bloque y hacer fallar la comparación si aparece cualquier línea adicional.

Eliminar íntegramente las pruebas cuyos títulos comienzan por:

```text
@test "c11:
@test "c12:
```

Conservar `c1` a `c10`.

### Test completo TDD para `c7`

La prueba debe quedar exactamente así:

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
  grep -Fxq '          bash infra/asterisk/tests/humo.sh' "$WFA"
  [[ "$humo" != *'ASTERISK_TAILNET'* ]]
  [[ "$humo" != *'TRANSCRIBIR_LAB'* ]]

  limpieza="$(_paso 'if: always()')"
  grep -Fqx \
    '          docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true' \
    <(printf '%s\n' "$limpieza")
  grep -Fqx \
    '          rm -f infra/asterisk/.env' \
    <(printf '%s\n' "$limpieza")
}
```

### Test completo TDD para `c8`

Debe comprobar los seis comandos completos, cada uno en su propio paso, con `set -euo pipefail`, y entre el build y el humo:

```bash
@test "c8: las seis comprobaciones son comandos completos, estrictos y ordenados" {
  [ -f "$WF" ]

  comandos=(
    "$cmd_asterisk"
    "$cmd_uid"
    "$cmd_modulos"
    "$cmd_ldd"
    "$cmd_cdr"
    "$cmd_headers"
  )

  build="$(_inicio 'docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk')"
  humo="$(_inicio 'bash infra/asterisk/tests/humo.sh')"
  [ -n "$build" ]
  [ -n "$humo" ]

  lineas=()
  for comando in "${comandos[@]}"; do
    ejecucion="$(_run_del_paso "$comando")"
    grep -Fxq 'set -euo pipefail' <<< "$ejecucion"
    grep -Fxq -- "$comando" <<< "$ejecucion"

    linea="$(_inicio "$comando")"
    [ "$linea" -gt "$build" ]
    [ "$linea" -lt "$humo" ]
    lineas+=("$linea")
  done

  [ "${#lineas[@]}" -eq 6 ]
  [ "$(printf '%s\n' "${lineas[@]}" | sort -n | uniq | wc -l)" -eq 6 ]

  run grep -niE \
    -- 'carga-segura|CARGA_MAX|MAKE_JOBS|--build-arg|ASTERISK_TAILNET|TRANSCRIBIR_LAB|docker/build-push-action|docker login' \
    "$WFA"
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

### Mutaciones obligatorias

La primera mutación debe añadir un comentario dentro de `env:` sin eliminar ninguna variable:

```bash
tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT
cp .github/workflows/asterisk-imagen.yml "$tmp"
sed -i \
  's/^          LAB_CERT_SIN_TAILSCALE: 1$/          LAB_CERT_SIN_TAILSCALE: 1\
          # comentario no permitido/' \
  "$tmp"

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

La segunda mutación debe comentar el comando CDR/CEL:

```bash
tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT
cp .github/workflows/asterisk-imagen.yml "$tmp"
sed -i \
  '/^          ! docker run.*grep -qE/s/^          /          # /' \
  "$tmp"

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

### Verificación

```bash
command -v actionlint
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

`actionlint` no debe imprimir nada y debe terminar con código `0`.

### Criterios de aceptación

- La suite produce exactamente `1..10`.
- `c7` rechaza cualquier comentario adicional dentro de `env:`.
- `c7` compara exactamente los 11 pares esperados.
- `c8` exige los seis comandos completos y `set -euo pipefail` en seis pasos distintos.
- `c9` conserva un único job llamado `imagen`.
- `c10` conserva la comprobación de `actionlint`.
- No aparecen `docker login`, `docker push`, `--build-arg`, `docker/build-push-action`, `ASTERISK_TAILNET` ni `TRANSCRIBIR_LAB`.
- El único archivo modificado por esta tarea es `infra/asterisk/tests/ci-imagen.bats`.

## Tarea 3: Conservar la eliminación de la IP personal

### Archivos exactos

No crear ni modificar archivos. Conservar:

- `infra/asterisk/docker-compose.tailscale.yml`
- `infra/asterisk/entrypoint.sh`
- `infra/asterisk/scripts/validar-publicacion.sh`
- `infra/asterisk/tests/publicacion.bats`
- `infra/asterisk/tests/infra.bats`
- `infra/asterisk/tests/humo.sh`

### Test completo TDD

La prueba debe conservar estos casos:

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
  ip="100.{1,2}88"
  ip="${ip}.{1,2}136.{1,2}51"
  run git -C "$BATS_TEST_DIRNAME" grep -l -E "$ip" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

### Verificación

```bash
bats infra/asterisk/tests/publicacion.bats
```

Salida esperada:

```text
1..9
ok 1 ...
ok 2 ...
ok 3 ...
ok 4 ...
ok 5 ...
ok 6 ...
ok 7 ...
ok 8 ...
ok 9 ...
```

### Criterios de aceptación

- La IP personal no aparece en archivos versionados.
- `100.64.0.10` permanece únicamente como valor de ejemplo permitido.
- `REGISTRO_SIP="${REGISTRO_SIP:-}"` permanece con valor vacío por defecto.
- No se tocan certificados, llaves, dialplan ni `.env`.

## Tarea 4: Conservar la eliminación del hostname y rutas personales

### Archivos exactos

No crear ni modificar archivos. Conservar:

- `infra/asterisk/softphone/app.js`
- `infra/asterisk/softphone/index.html`
- `infra/asterisk/scripts/certificado-lab.sh`
- `infra/asterisk/tests/softphone-configuracion.cjs`
- `infra/asterisk/tests/publicacion.bats`
- `infra/asterisk/tests/softphone.bats`
- `infra/asterisk/tests/webrtc.bats`

### Test completo TDD

Conservar estas pruebas:

```bash
@test "p-host: ningún archivo versionado contiene el id de la tailnet del Xeon" {
  id="tail86"
  id="${id}4b6d"
  run git -C "$BATS_TEST_DIRNAME" grep -l -F "$id" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "p-home: ningún archivo de infra/asterisk contiene una ruta de un directorio personal" {
  h="/ho"
  h="${h}me/"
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
ok 3 ...
ok 4 ...
ok 5 ...
ok 6 ...
ok 7 ...
ok 8 ...
ok 9 ...
UA creado
```

Ambos `git grep` deben no imprimir nada y terminar con código `1`.

### Criterios de aceptación

- No queda el identificador real de la tailnet.
- No queda ninguna ruta `/home/` dentro de `infra/asterisk`.
- El hostname de ejemplo permanece en la configuración del softphone.
- No se modifica `docs/CI-RUNNERS-XEON.md`.

## Fuera de alcance

- No leer, imprimir, copiar ni resumir contraseñas, tokens, API keys, certificados, llaves, `.env`, archivos sops ni archivos de credenciales.
- No modificar `.github/workflows/asterisk-imagen.yml`.
- No modificar `infra/asterisk/Dockerfile`, `build/`, `templates/`, `local/`, extensiones ni dialplan.
- No ejecutar Docker, `docker compose`, el build de Asterisk ni `humo.sh` localmente.
- No instalar dependencias.
- No crear tests auxiliares permanentes.
- No tocar otros worktrees, el laboratorio vivo, imágenes, registros, `docker login` ni `docker push`.
- No modificar documentación fuera de los archivos expresamente indicados.
- El resultado debe limitarse a la restauración del perímetro y a `infra/asterisk/tests/ci-imagen.bats`; mantener el diff por debajo de 20 KB.

PLAN_LISTO
