# Plan descargas-vm: descargas robustas en las VM del CI (apt, curl, PHP horneado, espejo de ffmpeg)

Worktree: `/home/cesar/ai-worktrees/ci-xeon-descargas-vm`. Rama: `feature/claude-descargas-vm-robustas`.
Base: `origin/main` (`a2f6dec`).

Encargo de dev-ec, prioridad seguridad. Diagnóstico completo en `~/Dev/reports/muni/ci-xeon-descargas-colgadas-20261201.md`.

Crítica del plan (1-dic): Antigravity sin autenticar → crítico Opus independiente. Objeciones aplicadas: `set -euo pipefail` dentro de las funciones extra, test de curl con `--separate-stderr`, `.env` anotado solo con el espejo respondiendo, `/opt/ci-xeon` creado, límites contra congelamiento en el horneado, `retry-all-errors` fuera del `.curlrc` global, PATH aislado en el test de PHP, módulos sin tubería, notas de listas apt en docs.

## Diagnóstico

### Contexto general

- La VM usa la red de usuario de QEMU (`host/qemu-vm:88`, `-netdev user`). Esa red congela conexiones TCP
  sin cerrarlas (`guest/provisionar.sh:188-213`).
- Las defensas que hay hoy cubren solo:
  - git (`http.lowSpeed*`, `:197-198`);
  - los `curl` del usuario runner (`~runner/.curlrc`, `:198-205`);
  - el keepalive del kernel (`:206-213`), que solo actúa en sockets que lo piden.

### setup-php se cuelga (job 142736583650)

- **Dónde se cuelga.** setup-php 2.40.0 en un runner propio corre primero `self_hosted_helper >/dev/null 2>&1`
  (unix.sh:286 → linux.sh:24): `install_packages apt-transport-https ca-certificates curl file make jq unzip autoconf automake gcc g++ gnupg`.
  - Si `apt install` falla, hace `apt-get update` completo sin mostrar salida (linux.sh:39 → ppa.sh:45).
- **Por qué siempre hace ese update.** A la imagen le faltan `autoconf`, `automake` y `apt-transport-https`
  (lista en `guest/provisionar.sh:55-62`).
  - Además la provisión borra `/var/lib/apt/lists/*` (`:373`).
  - Resultado: cada job hace `apt-get update`, agrega el PPA ondrej/php y descarga PHP 8.5.
- **Tiempos medidos hoy.**
  - Job sano: 38–51 s en silencio, más 2–2,5 min instalando PHP.
  - Otros jobs (dev-8b): 13–33 min.
  - El job colgado nunca imprimió `==> Setup PHP`.
- **Por qué apt espera indefinidamente.** No tiene `Acquire::Retries` ni timeouts propios configurados, y
  ninguna de las defensas existentes le aplica.
- **Comprobado por el arquitecto el 1-dic.** En `ppa.launchpadcontent.net/ondrej/php/ubuntu/dists/noble`
  existen `php8.5-{cli,common,dev,mysql,redis,gd,intl,zip,bcmath,gmp}`.
  - **No existe** `php8.5-opcache`: en 8.5 OPcache viene integrado en el binario.
  - `pcntl` viene en `cli`.
  - Las extensiones que piden los workflows de seguridad-graneros son
    `pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, gmp, opcache`.
- **Cómo evitar la red.** Con `/usr/bin/php8.5` y `php-config8.5` presentes y la versión activa en 8.5,
  setup-php toma la rama «Found» y no descarga nada (linux.sh:285-313).
  - Las extensiones ya cargadas solo se habilitan.

### ffmpeg-static (job 142444665625)

- Error: `Failed to download ffmpeg b6.1.1`, `statusCode: 618`, devuelto por `release-assets.githubusercontent.com` en 14 s.
- El postinstall usa `@derhuerst/http-basic`, no curl.
- Acepta el mirror `FFMPEG_BINARIES_URL` (`node_modules/ffmpeg-static/package.json:13`) y sigue redirecciones
  (`install.js:100-108`, `followRedirects: true, maxRedirects: 3`).
- Descarga `<base>/<tag>/ffmpeg-linux-x64.gz`, `<base>/<tag>/linux-x64.README` y `<base>/<tag>/linux-x64.LICENSE`.
  - Un 404 en README o LICENSE solo genera un aviso.
  - Un 404 en el binario hace fallar el postinstall.
- Digests sha256 que da la API de GitHub para la release b6.1.1 (comprobados por el arquitecto):

  | Archivo | sha256 |
  |---|---|
  | `ffmpeg-linux-x64.gz` | `bfe8a8fc511530457b528c48d77b5737527b504a3797a9bc4866aeca69c2dffa` |
  | `linux-x64.README` | `72f4b1b06d419d22ace6e7cc75f06826f90737345aa0b1736158929f4aacc537` |
  | `linux-x64.LICENSE` | `8ceb4b9ee5adedde47b31e975c1d90c73ad27b6b165a1dcd80c7c545eb65b903` |

### gitleaks (job 142584456133)

- Falló con curl 22 en 0,9 s: HTTP ≥ 400 sin reintento.
- `curl --retry` no reintenta un 4xx. `retry-all-errors` sí.

### Cómo se hace un extra en la provisión

- **Un extra no puede tumbar la provisión.** El precedente es el AVD (`guest/provisionar.sh:350-362`):
  `trap - ERR; set +e; ( hornear_avd ); rc=$?; set -e`, más la `marca` del resultado.
  - Si el mantenimiento falla, se restaura la imagen anterior y el runner queda sin actualizar.
- **Archivos del guest.** `provisionar.sh` es el ÚNICO archivo del guest que llega a la VM junto con
  `ci-xeon-arranque` y `avd.conf`. La copia la hacen `actualizar-imagen.sh:132-135` y `instalar-host.sh:132,303-315`.
  - Por eso el servidor del espejo se escribe desde `provisionar.sh` con un heredoc.
- **Bloques entre marcas.** Precedente: `# --- yq-ci-xeon (inicio/fin) ---` y su test `tests/test-yq-imagen.bats`,
  que extrae el bloque y lo prueba con stubs.
- **Verificación.** No hay Makefile ni workflows. Se verifica con `bats` y `shellcheck -S warning` locales.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son funciones bash de provisión y un servidor HTTP de 40 líneas que siguen precedentes del mismo archivo (yq, AVD); no hay variación de algoritmo ni jerarquía de tipos.

## Reglas para el constructor (todas las tareas)

### Dónde y cómo trabajar

- Trabaja SOLO en `/home/cesar/ai-worktrees/ci-xeon-descargas-vm`, con slug `descargas-vm` y
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Orden por tarea:
  1. Copiar el test EXACTO del plan.
  2. `bash $S/verificar.sh descargas-vm <N> --rojo '<comando>'`.
  3. Implementar.
  4. `bash $S/verificar.sh descargas-vm <N> '<comando>'`.
  5. `git commit --only -- <rutas>`.
- Commits: mensaje en español, Conventional Commits, SIN `Co-Authored-By` ni atribución a IA.
- Los tests del plan se copian tal cual. Si un test te parece mal, escribe `bloqueo.md`; no lo cambies.
- Identificadores y comentarios en español, como el resto del repo. Cada cambio en `provisionar.sh` lleva un
  comentario con el porqué y la fecha (1-dic-2026), como los bloques vecinos.

### Prohibido

- `sudo`.
- Tocar `/var/lib/ci-xeon`, `/usr/local/lib/ci-xeon`, `/etc/ci-xeon`, unidades o timers de systemd del host.
- Arrancar VMs.
- Ejecutar `provisionar.sh`, `actualizar-imagen.sh`, `actualizar-cache.sh` o `instalar-host.sh`.
- Subir `CARGA_MAX_TRABAJOS`.
- Push o PR.
- `claude-arquitecto.sh revisar`.
- Tocar la skill o archivos fuera de los listados.

### Red

Ningún test sale a internet. Los servidores de prueba escuchan en 127.0.0.1 con puerto 0.

## Tarea 1: apt con reintentos y timeouts, prerrequisitos de setup-php y `.curlrc` que reintenta todo

**Archivos:**
- `guest/provisionar.sh` (modificar);
- `tests/test-descargas-apt-curl.bats` (nuevo, copia exacta).

**Contrato en `guest/provisionar.sh`:**

1. Bloque nuevo `# --- apt-ci-xeon (inicio) ---` … `# --- apt-ci-xeon (fin) ---`.
   - Va inmediatamente antes de la línea `log "paquetes base …"` (hoy `:52`).
   - Define `configurar_apt <dir>`, que escribe `<dir>/80-ci-xeon` (0644) con exactamente estas tres líneas
     más un comentario `//` de por qué:
     ```
     Acquire::Retries "3";
     Acquire::http::Timeout "30";
     Acquire::https::Timeout "30";
     ```
   - Es idempotente: sobrescribe el archivo, no lo extiende.
   - Justo después del bloque va la línea exacta `configurar_apt /etc/apt/apt.conf.d`, antes del primer `apt-get update`.
2. Agregar `autoconf automake apt-transport-https` a la lista de `apt-get -y -q install --no-install-recommends \` (`:55-62`).
3. La limpieza final (`:373`) pasa a `rm -rf /tmp/* /var/tmp/*`: ya no borra `/var/lib/apt/lists`.
   - `apt-get clean` se queda.
   - Comentario: setup-php instala sus prerrequisitos sin `apt-get update` solo si las listas están.
4. Bloque nuevo `# --- curlrc-ci-xeon (inicio) ---` … `(fin)` que define `escribir_curlrc <ruta>`.
   - Escribe (sobrescribe) exactamente estas líneas de opciones, más los comentarios `#` que quieras:
     ```
     speed-limit = 1000
     speed-time = 120
     retry = 3
     retry-delay = 5
     connect-timeout = 20
     show-error
     ```
   - **`retry-all-errors` queda FUERA a propósito**, y un comentario lo explica (crítica del 1-dic):
     - como opción global también reintentaría la conexión rechazada de los bucles `until curl -sf localhost…/health`, sumando unos 15 s por vuelta;
     - repetiría POST no idempotentes (Telegram, API de GitHub);
     - alargaría los 404 esperados.
   - Los 4xx transitorios de las descargas de GitHub (gitleaks) se arreglan en el `curl` de cada workflow con
     `--retry-all-errors`. Eso es un cambio de repo, fuera de este plan.
   - `retry` (que cubre 408/429/5xx y los timeouts) y `show-error` sí quedan globales.
   - Reemplaza el heredoc actual (`:198-204`). En su lugar quedan la línea exacta
     `escribir_curlrc /home/runner/.curlrc` y el `chown runner:runner /home/runner/.curlrc` que ya existe.
   - La línea `cat > /home/runner/.curlrc` desaparece del script.

**Test completo** (`tests/test-descargas-apt-curl.bats`):

```bash
#!/usr/bin/env bats
# guest/provisionar.sh: apt y curl de la imagen dorada sobreviven a conexiones congeladas (red de
# usuario de QEMU) y a rechazos transitorios de GitHub, y los prerrequisitos de setup-php ya
# vienen en la imagen (sin apt-get update en cada job). Diagnóstico del 1-dic-2026:
# ~/Dev/reports/muni/ci-xeon-descargas-colgadas-20261201.md
#   bats tests/test-descargas-apt-curl.bats
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/guest/provisionar.sh"
  APT_BLOQUE="$BATS_TEST_TMPDIR/apt.sh"
  CURL_BLOQUE="$BATS_TEST_TMPDIR/curl.sh"
  sed -n '/^# --- apt-ci-xeon (inicio) ---$/,/^# --- apt-ci-xeon (fin) ---$/p' "$SCRIPT" > "$APT_BLOQUE"
  sed -n '/^# --- curlrc-ci-xeon (inicio) ---$/,/^# --- curlrc-ci-xeon (fin) ---$/p' "$SCRIPT" > "$CURL_BLOQUE"
}

# cargar <bloque> <función> [args…]: corre la función con el bloque cargado como en provisionar.sh.
cargar() {
  run bash -c '
    set -euo pipefail
    log() { printf "ci-xeon-provision: %s\n" "$*" >&2; }
    # shellcheck source=/dev/null
    source "$1"; shift
    "$@"
  ' _ "$@"
}

@test "apt: el bloque escribe 80-ci-xeon con reintentos y timeouts que apt entiende" {
  [ -s "$APT_BLOQUE" ]
  mkdir -p "$BATS_TEST_TMPDIR/apt.conf.d"
  cargar "$APT_BLOQUE" configurar_apt "$BATS_TEST_TMPDIR/apt.conf.d"
  [ "$status" -eq 0 ]
  f="$BATS_TEST_TMPDIR/apt.conf.d/80-ci-xeon"
  [ -f "$f" ]
  run apt-config -c "$f" dump
  [ "$status" -eq 0 ]
  [[ "$output" == *'Acquire::Retries "3";'* ]]
  [[ "$output" == *'Acquire::http::Timeout "30";'* ]]
  [[ "$output" == *'Acquire::https::Timeout "30";'* ]]
}

@test "apt: configurar_apt es idempotente (dos corridas, mismo archivo)" {
  mkdir -p "$BATS_TEST_TMPDIR/apt.conf.d"
  cargar "$APT_BLOQUE" configurar_apt "$BATS_TEST_TMPDIR/apt.conf.d"
  primero="$(cat "$BATS_TEST_TMPDIR/apt.conf.d/80-ci-xeon")"
  cargar "$APT_BLOQUE" configurar_apt "$BATS_TEST_TMPDIR/apt.conf.d"
  [ "$status" -eq 0 ]
  [ "$(cat "$BATS_TEST_TMPDIR/apt.conf.d/80-ci-xeon")" = "$primero" ]
}

@test "apt: provisionar.sh llama a configurar_apt antes del primer apt-get update" {
  llamada="$(grep -n '^configurar_apt /etc/apt/apt.conf.d$' "$SCRIPT" | head -1 | cut -d: -f1)"
  update="$(grep -n '^apt-get update' "$SCRIPT" | head -1 | cut -d: -f1)"
  [ -n "$llamada" ]
  [ -n "$update" ]
  [ "$llamada" -lt "$update" ]
}

@test "apt: la lista base cubre los prerrequisitos de setup-php (self_hosted_helper)" {
  lista="$(sed -n '/^apt-get -y -q install --no-install-recommends \\$/,/[^\\]$/p' "$SCRIPT" \
    | tr -d '\\' | tr -s ' \t' '\n\n')"
  # gcc, g++ y make vienen en build-essential.
  for p in apt-transport-https ca-certificates curl file make jq unzip autoconf automake gnupg build-essential; do
    grep -qx "$p" <<<"$lista" || { echo "falta $p"; false; }
  done
}

@test "apt: la provisión ya no borra /var/lib/apt/lists" {
  run grep -nE '^[^#]*rm -rf[^#]*/var/lib/apt/lists' "$SCRIPT"
  [ "$status" -ne 0 ]
  grep -qx 'rm -rf /tmp/\* /var/tmp/\*' "$SCRIPT"
  grep -qx 'apt-get clean' "$SCRIPT"
}

@test "curlrc: el bloque escribe las opciones esperadas" {
  [ -s "$CURL_BLOQUE" ]
  cargar "$CURL_BLOQUE" escribir_curlrc "$BATS_TEST_TMPDIR/curlrc"
  [ "$status" -eq 0 ]
  for l in 'speed-limit = 1000' 'speed-time = 120' 'retry = 3' 'retry-delay = 5' \
           'connect-timeout = 20' 'show-error'; do
    grep -qx "$l" "$BATS_TEST_TMPDIR/curlrc" || { echo "falta: $l"; false; }
  done
  # Global no: reintentaría connection refused de bucles de salud y POST no idempotentes.
  run grep -E '^[[:space:]]*retry-all-errors' "$BATS_TEST_TMPDIR/curlrc"
  [ "$status" -ne 0 ]
}

@test "curlrc: curl lo acepta sin errores de sintaxis" {
  cargar "$CURL_BLOQUE" escribir_curlrc "$BATS_TEST_TMPDIR/curlrc"
  run curl -q -K "$BATS_TEST_TMPDIR/curlrc" -s -o /dev/null "file://$BATS_TEST_TMPDIR/curlrc"
  [ "$status" -eq 0 ]
}

@test "curlrc: un 503 transitorio se reintenta, la descarga termina bien y el error se ve en stderr" {
  cargar "$CURL_BLOQUE" escribir_curlrc "$BATS_TEST_TMPDIR/curlrc"
  cat > "$BATS_TEST_TMPDIR/srv.py" <<'PY'
import http.server, sys
cuenta = {"n": 0}
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        cuenta["n"] += 1
        with open(sys.argv[1], "a") as f:
            f.write("pedido\n")
        if cuenta["n"] <= 2:  # 1: el control sin .curlrc; 2: el primer intento con .curlrc
            self.send_response(503); self.send_header("Content-Length", "0"); self.end_headers(); return
        self.send_response(200); self.send_header("Content-Length", "2"); self.end_headers()
        self.wfile.write(b"ok")
    def log_message(self, *a):
        pass
s = http.server.HTTPServer(("127.0.0.1", 0), H)
print(s.server_address[1], flush=True)
s.serve_forever()
PY
  python3 -I "$BATS_TEST_TMPDIR/srv.py" "$BATS_TEST_TMPDIR/pedidos" > "$BATS_TEST_TMPDIR/puerto" 3>&- &
  pid=$!
  for _ in $(seq 50); do [ -s "$BATS_TEST_TMPDIR/puerto" ] && break; sleep 0.1; done
  puerto="$(head -1 "$BATS_TEST_TMPDIR/puerto")"
  # Sin el .curlrc, `curl -sf` no reintenta: un solo pedido y falla (control del test).
  run curl -q -sf "http://127.0.0.1:$puerto/x"
  [ "$status" -ne 0 ]
  : > "$BATS_TEST_TMPDIR/pedidos"
  run --separate-stderr curl -q -K "$BATS_TEST_TMPDIR/curlrc" --retry-delay 1 -sf "http://127.0.0.1:$puerto/x"
  kill "$pid" 2>/dev/null || true
  [ "$status" -eq 0 ]
  [ "$output" = "ok" ]
  # show-error: el intento fallido se ve aunque el workflow use -s.
  [[ "$stderr" == *"503"* ]]
  [ "$(wc -l < "$BATS_TEST_TMPDIR/pedidos")" -eq 2 ]
}

@test "curlrc: provisionar.sh lo escribe con la función y no con el heredoc viejo" {
  grep -qx 'escribir_curlrc /home/runner/.curlrc' "$SCRIPT"
  grep -qx 'chown runner:runner /home/runner/.curlrc' "$SCRIPT"
  run grep -n 'cat > /home/runner/.curlrc' "$SCRIPT"
  [ "$status" -ne 0 ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh descargas-vm 1 --rojo 'bats tests/test-descargas-apt-curl.bats'`.
  - Sale ≠ 0. Fallan al menos los tests 1, 2, 3, 4, 5, 6, 7, 8 y 9.
- Verde: `bash $S/verificar.sh descargas-vm 1 'bats tests/test-descargas-apt-curl.bats && shellcheck -S warning guest/provisionar.sh && bash -n guest/provisionar.sh'`.
  - Sale 0, con `1..9` y 9 `ok`.
- Regresión: `bash $S/verificar.sh descargas-vm 1 'bats tests/test-yq-imagen.bats'`. Sale 0.

**Criterios de aceptación:**
- Los tres criterios de verificación de arriba.
- `git diff` de `provisionar.sh` limitado a los cuatro puntos del contrato.

## Tarea 2: PHP 8.5 y sus extensiones horneados en la imagen (extra que no tumba la provisión)

**Archivos:**
- `guest/provisionar.sh` (modificar);
- `tests/test-php-imagen.bats` (nuevo, copia exacta).

**Contrato:**

1. Bloque nuevo `# --- php-ci-xeon (inicio) ---` … `# --- php-ci-xeon (fin) ---`. Va después del bloque de
   red y keepalive (después de `sysctl -q --system …`, hoy `:214`) y antes de las imágenes de servicios precargadas.
   - Contiene exactamente una línea `PHP_CI_VERSION=8.5`.
   - Contiene `PHP_CI_PAQUETES=(cli dev mysql redis gd intl zip bcmath gmp)`.
   - Contiene `PHP_CI_MODULOS=(pdo_mysql redis gd intl zip pcntl bcmath gmp "Zend OPcache")`.
   - Define `instalar_php`. Su **primera línea es `set -euo pipefail`**.
     - Motivo: la llamada no fatal hereda `set +e`. Sin esa línea, un paso que falla no detiene la función y
       el subshell devuelve el código del último comando. El AVD funciona porque `hornear_avd` hace lo mismo (`:247`).
     - Pasos, en este orden:
     1. corre `timeout 600 add-apt-repository -y ppa:ondrej/php`;
     2. corre `apt-get update`;
     3. corre `apt-get -y -q install --no-install-recommends` con `php${PHP_CI_VERSION}-<p>` por cada paquete, en el orden del array;
     4. exige `command -v "php${PHP_CI_VERSION}"` y `command -v "php-config${PHP_CI_VERSION}"`; si falta uno, hace `log "PHP: falta …"` y `return 1`;
     5. guarda la lista de módulos con `mods="$("php${PHP_CI_VERSION}" -m)"` y exige que cada módulo de
        `PHP_CI_MODULOS` aparezca como línea exacta, con `grep -qxF -- "$m" <<<"$mods"`. Sin tubería, para evitar
        SIGPIPE con pipefail. Si falta uno, hace `log "PHP: falta el módulo <m>"` y `return 1`;
     6. termina con `log "PHP ${PHP_CI_VERSION} horneado"`.
   - Cualquier comando que falle hace fallar la función (el bloque corre bajo `set -euo pipefail` del llamador o
     en un subshell; no uses `||` que tape errores).
2. Inmediatamente después del bloque va la llamada no fatal, con el mismo patrón que el AVD:
   ```bash
   trap - ERR
   set +e
   ( instalar_php )
   rc_php=$?
   set -e
   trap 'log "FALLÓ: ${BASH_COMMAND} (rc=$?)"' ERR
   if (( rc_php != 0 )); then
     marca "PHP-HORNEADO-FALLO (rc=${rc_php}): los jobs instalan PHP con setup-php como antes"
   else
     marca "PHP-HORNEADO-OK ($(php${PHP_CI_VERSION} -r 'echo PHP_VERSION;'))"
   fi
   ```
   - `marca` hoy está definida en `:244`, después de este punto. Muévela, sin cambiarla, arriba del bloque PHP
     para que exista. Comprueba que el AVD la sigue viendo.
   - Comentario: setup-php encuentra la versión instalada y no descarga nada (rama «Found»). El
     `apt upgrade` semanal del mantenimiento la mantiene parchada. Si los jobs piden otra versión de PHP,
     setup-php la instala como antes.

**Test completo** (`tests/test-php-imagen.bats`):

```bash
#!/usr/bin/env bats
# guest/provisionar.sh: PHP 8.5 y las extensiones que piden los workflows vienen horneados en la
# imagen (setup-php los encuentra y no descarga nada). Si el horneado falla, la provisión sigue.
#   bats tests/test-php-imagen.bats
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/guest/provisionar.sh"
  BLOQUE="$BATS_TEST_TMPDIR/php.sh"
  sed -n '/^# --- php-ci-xeon (inicio) ---$/,/^# --- php-ci-xeon (fin) ---$/p' "$SCRIPT" > "$BLOQUE"
  BIN="$BATS_TEST_TMPDIR/bin"; mkdir -p "$BIN"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
  export STUB_MODULOS="$BATS_TEST_TMPDIR/modulos"
  printf '%s\n' '[PHP Modules]' bcmath Core gd gmp intl pcntl pdo_mysql redis zip '' '[Zend Modules]' 'Zend OPcache' > "$STUB_MODULOS"
  for c in add-apt-repository apt-get; do
    cat > "$BIN/$c" <<STUB
#!/usr/bin/env bash
printf '%s %s\n' "$c" "\$*" >> "\$STUB_LOG"
[[ "\${STUB_FALLA:-}" == "$c" ]] && exit 100
exit 0
STUB
    chmod +x "$BIN/$c"
  done
  cat > "$BIN/php8.5" <<'STUB'
#!/usr/bin/env bash
[[ "$1" == "-m" ]] && { cat "$STUB_MODULOS"; exit 0; }
[[ "$1" == "-r" ]] && { echo "8.5.13"; exit 0; }
exit 0
STUB
  printf '#!/bin/sh\nexit 0\n' > "$BIN/php-config8.5"
  chmod +x "$BIN/php8.5" "$BIN/php-config8.5"
  # PATH solo con BIN: el php8.5 o php-config8.5 reales del host no deben colarse en el test.
  for c in bash cat grep sed timeout env; do ln -sf "$(command -v "$c")" "$BIN/$c"; done
}

# instalar: llamador con set -e (como provisionar.sh fuera de los extras).
instalar() {
  PATH="$BIN" run "$BIN/bash" -c '
    set -euo pipefail
    log() { printf "ci-xeon-provision: %s\n" "$*" >&2; }
    # shellcheck source=/dev/null
    source "$1"
    instalar_php
  ' _ "$BLOQUE"
}

# instalar_como_extra: igual que la llamada real, con set +e en el llamador y en un subshell.
instalar_como_extra() {
  PATH="$BIN" run "$BIN/bash" -c '
    log() { printf "ci-xeon-provision: %s\n" "$*" >&2; }
    # shellcheck source=/dev/null
    source "$1"
    set +e
    ( instalar_php )
    rc=$?
    exit "$rc"
  ' _ "$BLOQUE"
}

@test "el bloque existe y fija UNA versión de PHP" {
  [ -s "$BLOQUE" ]
  [ "$(grep -cx 'PHP_CI_VERSION=8.5' "$BLOQUE")" -eq 1 ]
}

@test "instala desde ondrej/php los paquetes esperados, en orden" {
  instalar
  [ "$status" -eq 0 ]
  run cat "$STUB_LOG"
  [ "${lines[0]}" = "add-apt-repository -y ppa:ondrej/php" ]
  grep -q 'timeout 600 add-apt-repository -y ppa:ondrej/php' "$BLOQUE"
  [ "${lines[1]}" = "apt-get update" ]
  [ "${lines[2]}" = "apt-get -y -q install --no-install-recommends php8.5-cli php8.5-dev php8.5-mysql php8.5-redis php8.5-gd php8.5-intl php8.5-zip php8.5-bcmath php8.5-gmp" ]
  [ "${#lines[@]}" -eq 3 ]
}

@test "no pide php8.5-opcache (no existe en el PPA: OPcache viene integrado en 8.5)" {
  instalar
  run grep -c 'php8.5-opcache' "$STUB_LOG"
  [ "$output" = "0" ]
}

@test "falla si falta un módulo y dice cuál" {
  sed -i '/^gmp$/d' "$STUB_MODULOS"
  instalar
  [ "$status" -ne 0 ]
  [[ "$output" == *"falta el módulo gmp"* ]]
}

@test "falla si falta OPcache" {
  sed -i '/^Zend OPcache$/d' "$STUB_MODULOS"
  instalar
  [ "$status" -ne 0 ]
  [[ "$output" == *"falta el módulo Zend OPcache"* ]]
}

@test "falla si apt-get falla" {
  STUB_FALLA=apt-get instalar
  [ "$status" -ne 0 ]
}

@test "falla si no queda php-config8.5" {
  rm "$BIN/php-config8.5"
  instalar
  [ "$status" -ne 0 ]
  [[ "$output" == *"falta"*"php-config8.5"* ]]
}

@test "como extra (set +e en el llamador) un apt-get que falla igual hace fallar el subshell" {
  STUB_FALLA=apt-get instalar_como_extra
  [ "$status" -ne 0 ]
  run grep -c '^apt-get -y -q install' "$STUB_LOG"
  [ "$output" = "0" ]
}

@test "como extra, un módulo faltante hace fallar el subshell (no lo tapa el último comando)" {
  sed -i '/^intl$/d' "$STUB_MODULOS"
  instalar_como_extra
  [ "$status" -ne 0 ]
  [[ "$output" == *"falta el módulo intl"* ]]
}

@test "los módulos cubren las extensiones de setup-php de los workflows" {
  # shellcheck source=/dev/null
  source "$BLOQUE"
  pedidas="pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, gmp, opcache"
  IFS=', ' read -r -a exts <<<"$pedidas"
  for e in "${exts[@]}"; do
    [[ -z "$e" ]] && continue
    m="$e"; [[ "$e" == opcache ]] && m="Zend OPcache"
    printf '%s\n' "${PHP_CI_MODULOS[@]}" | grep -qxF "$m" || { echo "falta $m"; false; }
  done
}

@test "provisionar.sh lo llama en un subshell que no tumba la provisión, con marca OK/FALLO" {
  grep -qx '( instalar_php )' "$SCRIPT"
  grep -qx 'rc_php=$?' "$SCRIPT"
  grep -q 'PHP-HORNEADO-FALLO' "$SCRIPT"
  grep -q 'PHP-HORNEADO-OK' "$SCRIPT"
  llamada="$(grep -nx '( instalar_php )' "$SCRIPT" | cut -d: -f1)"
  setmas="$(sed -n "1,${llamada}p" "$SCRIPT" | grep -nx 'set +e' | tail -1 | cut -d: -f1)"
  [ -n "$setmas" ]
  [ $(( llamada - setmas )) -le 2 ]
  marca="$(grep -n '^marca() {' "$SCRIPT" | cut -d: -f1)"
  [ "$marca" -lt "$llamada" ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh descargas-vm 2 --rojo 'bats tests/test-php-imagen.bats'`. Sale ≠ 0.
- Verde: `bash $S/verificar.sh descargas-vm 2 'bats tests/test-php-imagen.bats && bats tests/test-descargas-apt-curl.bats && bats tests/test-yq-imagen.bats && shellcheck -S warning guest/provisionar.sh && bash -n guest/provisionar.sh'`.
  - Sale 0, con `1..11` y 11 `ok` en el test nuevo.

**Criterios de aceptación:**
- Los dos criterios de verificación de arriba.
- `marca` movida sin cambios.
- El AVD sigue llamando a `marca`.

## Tarea 3: espejo local de ffmpeg-static en la VM (loopback, solo lectura, con redirección a GitHub)

**Archivos:**
- `guest/provisionar.sh` (modificar);
- `tests/test-espejo-ffmpeg.bats` (nuevo, copia exacta).

**Contrato:** bloque nuevo `# --- espejo-ci-xeon (inicio) ---` … `(fin)`. Va después del bloque PHP y de su
llamada. Define lo siguiente.

**Variables:**
- `FFMPEG_ESPEJO_TAG=b6.1.1`
- `FFMPEG_ESPEJO_PUERTO=8765`
- `ESPEJO_URL_BASE=https://github.com/eugeneware/ffmpeg-static/releases/download`
- `declare -gA FFMPEG_ESPEJO_SHA256=( [ffmpeg-linux-x64.gz]=… [linux-x64.README]=… [linux-x64.LICENSE]=… )`,
  con los tres digests del diagnóstico, literales.

**`escribir_espejo_py <destino>`** escribe con heredoc `<<'PY'` un servidor Python 3 (solo biblioteca estándar):
- Uso: `python3 -I <destino> --raiz <dir> --puerto <n>`. El puerto 0 significa que el sistema elige uno.
- Escucha SOLO en `127.0.0.1`, con `ThreadingHTTPServer`.
- Al empezar a escuchar imprime `ESCUCHANDO <puerto>` y hace flush.
- Solo GET y HEAD. Otros métodos reciben la respuesta por defecto de `BaseHTTPRequestHandler` (501).
- Ruta, sin la query: si contiene `%` o `..`, responde 404.
- Si no, aplica `^/ffmpeg-static/(b[0-9]+(?:\.[0-9]+)*)/([A-Za-z0-9][A-Za-z0-9._-]*)$`:
  - Si el archivo `<raiz>/ffmpeg-static/<tag>/<nombre>` existe, es regular y su `realpath` queda dentro de
    `realpath(raiz)`: 200 con `Content-Type: application/octet-stream`, `Content-Length` y el cuerpo (en HEAD, sin cuerpo).
  - Si no: 302 con `Location: https://github.com/eugeneware/ffmpeg-static/releases/download/<tag>/<nombre>`
    y `Content-Length: 0`.
- Cualquier otra ruta recibe 404.
- `log_message` silenciado.

**`hornear_espejo_ffmpeg <raiz>`**. Su primera línea es `set -euo pipefail`, por el mismo motivo que `instalar_php`.
- Para cada archivo del array:
  1. Descarga con
     `curl -fsSL --retry 3 --retry-all-errors --connect-timeout 20 --speed-limit 1000 --speed-time 60 -m 600 -o <tmp> "${ESPEJO_URL_BASE}/${FFMPEG_ESPEJO_TAG}/<archivo>"`,
     con `<tmp>` dentro de un `mktemp -d`.
     - Aquí sí va `--retry-all-errors`: es una descarga idempotente de un asset fijo.
     - Los límites de velocidad y tiempo evitan que una conexión congelada cuelgue el mantenimiento.
  2. Verifica `sha256sum`. Si no coincide, hace `log "espejo: sha256 distinto en <archivo>"` y `return 1`.
- Solo cuando los tres están bien, los mueve a `<raiz>/ffmpeg-static/<tag>/` (archivos 0644, directorios 0755).
- Si falla, no deja nada en `<raiz>`.
- **No toca ningún `.env`.**

**`activar_espejo <archivo_env> [puerto]`**. Primera línea `set -euo pipefail`. El puerto por defecto es
`FFMPEG_ESPEJO_PUERTO`.
- Hace hasta `${ESPEJO_INTENTOS:-10}` intentos, con 1 s de pausa, de
  `curl -q -fsI --max-time 5 "http://127.0.0.1:${puerto}/ffmpeg-static/${FFMPEG_ESPEJO_TAG}/ffmpeg-linux-x64.gz"`.
- **Si un intento responde 200:** agrega `FFMPEG_BINARIES_URL=http://127.0.0.1:${puerto}/ffmpeg-static` al
  `<archivo_env>`, solo si la línea exacta no está (idempotente).
- **Si ninguno responde:** borra cualquier línea `^FFMPEG_BINARIES_URL=` del `<archivo_env>`, hace
  `log "espejo: no responde en 127.0.0.1:<puerto>"` y `return 1`.
- Razón: el `.env` del runner nunca debe apuntar a un espejo muerto, porque cada `npm ci` fallaría con
  ECONNREFUSED y quedaría peor que hoy.

**`instalar_servicio_espejo <dir_unidades> <ruta_py> <raiz>`** escribe `<dir_unidades>/ci-xeon-espejo.service` con:

```
[Unit]
Description=ci-xeon: espejo local de binarios (ffmpeg-static) en 127.0.0.1
[Service]
ExecStart=/usr/bin/python3 -I <ruta_py> --raiz <raiz> --puerto 8765
DynamicUser=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
NoNewPrivileges=yes
Restart=on-failure
[Install]
WantedBy=multi-user.target
```

El puerto se toma de `FFMPEG_ESPEJO_PUERTO`.

**Llamada en `provisionar.sh`:** va después del bloque y después de que existe `/opt/actions-runner/.env`.
Es no fatal, con el mismo patrón `trap - ERR; set +e; ( … ); rc=$?; set -e; trap …` que el PHP. El subshell
empieza con `set -euo pipefail` y sigue, en este orden:
1. `install -d -m 0755 /opt/ci-xeon`;
2. `escribir_espejo_py /opt/ci-xeon/espejo-binarios.py`;
3. `hornear_espejo_ffmpeg /opt/ci-xeon/espejo`;
4. `instalar_servicio_espejo /etc/systemd/system /opt/ci-xeon/espejo-binarios.py /opt/ci-xeon/espejo`;
5. `systemctl daemon-reload`;
6. `systemctl enable --now ci-xeon-espejo.service`;
7. `activar_espejo /opt/actions-runner/.env`, siempre como ÚLTIMO paso.

Después del subshell:
- Si `rc≠0`, además se hace `sed -i '/^FFMPEG_BINARIES_URL=/d' /opt/actions-runner/.env` como cinturón y tirantes,
  y luego `marca "ESPEJO-FFMPEG-FALLO (rc=…): npm baja ffmpeg de GitHub como antes"`.
- Si no, `marca "ESPEJO-FFMPEG-OK"`.

El comentario explica:
- el error 618 del 1-dic;
- que ffmpeg-static sigue redirecciones, así que una versión no espejada sale igual a GitHub;
- que solo escucha en loopback y sirve archivos verificados por sha256.

**Test completo** (`tests/test-espejo-ffmpeg.bats`):

```bash
#!/usr/bin/env bats
# guest/provisionar.sh: espejo local de ffmpeg-static dentro de la VM. Sirve en 127.0.0.1 los
# binarios horneados y verificados por sha256; lo que no tiene lo redirige a GitHub; nada fuera
# de su raíz. El 1-dic-2026 el postinstall de ffmpeg-static falló con statusCode 618 de GitHub.
#   bats tests/test-espejo-ffmpeg.bats
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/guest/provisionar.sh"
  BLOQUE="$BATS_TEST_TMPDIR/espejo.sh"
  sed -n '/^# --- espejo-ci-xeon (inicio) ---$/,/^# --- espejo-ci-xeon (fin) ---$/p' "$SCRIPT" > "$BLOQUE"
  RAIZ="$BATS_TEST_TMPDIR/raiz"
  PY="$BATS_TEST_TMPDIR/espejo.py"
}

teardown() {
  [[ -n "${PID_ESPEJO:-}" ]] && kill "$PID_ESPEJO" 2>/dev/null || true
}

con_bloque() { # código bash que corre con el bloque cargado
  run bash -c '
    set -euo pipefail
    log() { printf "ci-xeon-provision: %s\n" "$*" >&2; }
    # shellcheck source=/dev/null
    source "$1"; shift
    eval "$1"
  ' _ "$BLOQUE" "$1"
}

arrancar() {
  con_bloque "escribir_espejo_py '$PY'"
  [ "$status" -eq 0 ]
  python3 -I "$PY" --raiz "$RAIZ" --puerto 0 > "$BATS_TEST_TMPDIR/salida" 2>&1 3>&- &
  PID_ESPEJO=$!
  for _ in $(seq 50); do grep -q '^ESCUCHANDO ' "$BATS_TEST_TMPDIR/salida" 2>/dev/null && break; sleep 0.1; done
  PUERTO="$(sed -n 's/^ESCUCHANDO //p' "$BATS_TEST_TMPDIR/salida" | head -1)"
  [ -n "$PUERTO" ]
}

codigo() { curl -q --path-as-is -s -o /dev/null -w '%{http_code}' "$@"; }

@test "el bloque fija el tag b6.1.1 y los tres sha256 de la release (API de GitHub, 1-dic-2026)" {
  [ -s "$BLOQUE" ]
  grep -qx 'FFMPEG_ESPEJO_TAG=b6.1.1' "$BLOQUE"
  grep -q 'bfe8a8fc511530457b528c48d77b5737527b504a3797a9bc4866aeca69c2dffa' "$BLOQUE"
  grep -q '72f4b1b06d419d22ace6e7cc75f06826f90737345aa0b1736158929f4aacc537' "$BLOQUE"
  grep -q '8ceb4b9ee5adedde47b31e975c1d90c73ad27b6b165a1dcd80c7c545eb65b903' "$BLOQUE"
}

@test "espejo: sirve un archivo horneado con 200 (GET y HEAD)" {
  mkdir -p "$RAIZ/ffmpeg-static/b6.1.1"
  printf 'binario' > "$RAIZ/ffmpeg-static/b6.1.1/ffmpeg-linux-x64.gz"
  arrancar
  run curl -q -sf "http://127.0.0.1:$PUERTO/ffmpeg-static/b6.1.1/ffmpeg-linux-x64.gz"
  [ "$status" -eq 0 ]
  [ "$output" = "binario" ]
  [ "$(codigo -I "http://127.0.0.1:$PUERTO/ffmpeg-static/b6.1.1/ffmpeg-linux-x64.gz")" = "200" ]
}

@test "espejo: lo que no tiene lo redirige a la release de GitHub" {
  mkdir -p "$RAIZ"
  arrancar
  run curl -q -s -o /dev/null -w '%{http_code} %{redirect_url}' "http://127.0.0.1:$PUERTO/ffmpeg-static/b9.9/ffmpeg-linux-x64.gz"
  [ "$output" = "302 https://github.com/eugeneware/ffmpeg-static/releases/download/b9.9/ffmpeg-linux-x64.gz" ]
}

@test "espejo: nada fuera de su raíz ni rutas raras" {
  mkdir -p "$RAIZ/ffmpeg-static/b6.1.1"
  printf 'secreto' > "$BATS_TEST_TMPDIR/fuera"
  ln -s "$BATS_TEST_TMPDIR/fuera" "$RAIZ/ffmpeg-static/b6.1.1/enlace"
  arrancar
  [ "$(codigo "http://127.0.0.1:$PUERTO/ffmpeg-static/b6.1.1/..%2f..%2f..%2ffuera")" = "404" ]
  [ "$(codigo "http://127.0.0.1:$PUERTO/ffmpeg-static/../../fuera")" = "404" ]
  [ "$(codigo "http://127.0.0.1:$PUERTO/ffmpeg-static/b6.1.1/.oculto")" = "404" ]
  [ "$(codigo "http://127.0.0.1:$PUERTO/otra-cosa/b6.1.1/x")" = "404" ]
  [ "$(codigo "http://127.0.0.1:$PUERTO/ffmpeg-static/latest/x")" = "404" ]
  # El symlink que sale de la raíz no se sirve (se redirige a GitHub, nunca 200 con «secreto»).
  run curl -q -s "http://127.0.0.1:$PUERTO/ffmpeg-static/b6.1.1/enlace"
  [[ "$output" != *secreto* ]]
  [ "$(codigo -X POST "http://127.0.0.1:$PUERTO/ffmpeg-static/b6.1.1/x")" != "200" ]
}

@test "espejo: escucha solo en 127.0.0.1" {
  con_bloque "escribir_espejo_py '$PY'"
  grep -q '"127.0.0.1"' "$PY"
  run grep -nE '"0\.0\.0\.0"|""\s*,\s*' "$PY"
  [ "$status" -ne 0 ]
}

# curl falso para hornear: copia el contenido de STUB_DIR/<basename de la URL> a -o.
curl_falso() {
  mkdir -p "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/fuente"
  export STUB_DIR="$BATS_TEST_TMPDIR/fuente" STUB_LOG="$BATS_TEST_TMPDIR/curl.log"; : > "$STUB_LOG"
  for f in ffmpeg-linux-x64.gz linux-x64.README linux-x64.LICENSE; do printf 'contenido %s' "$f" > "$STUB_DIR/$f"; done
  cat > "$BATS_TEST_TMPDIR/bin/curl" <<'STUB'
#!/usr/bin/env bash
printf 'curl %s\n' "$*" >> "$STUB_LOG"
[[ "${STUB_CURL_RC:-0}" == 0 ]] || exit "$STUB_CURL_RC"
salida=""; url=""
while [[ $# -gt 0 ]]; do case "$1" in -o) salida="$2"; shift 2 ;; http*) url="$1"; shift ;; *) shift ;; esac; done
cp "$STUB_DIR/${url##*/}" "$salida"
STUB
  chmod +x "$BATS_TEST_TMPDIR/bin/curl"
}

# hornear con los sha256 de los archivos falsos (o uno roto si ROMPER=1).
hornear() {
  local sha_gz sha_rd sha_lc
  sha_gz="$(sha256sum "$STUB_DIR/ffmpeg-linux-x64.gz" | cut -d' ' -f1)"
  sha_rd="$(sha256sum "$STUB_DIR/linux-x64.README" | cut -d' ' -f1)"
  sha_lc="$(sha256sum "$STUB_DIR/linux-x64.LICENSE" | cut -d' ' -f1)"
  [[ "${ROMPER:-0}" == 1 ]] && sha_lc="$(printf otro | sha256sum | cut -d' ' -f1)"
  PATH="$BATS_TEST_TMPDIR/bin:$PATH" con_bloque "
    FFMPEG_ESPEJO_SHA256=([ffmpeg-linux-x64.gz]=$sha_gz [linux-x64.README]=$sha_rd [linux-x64.LICENSE]=$sha_lc)
    hornear_espejo_ffmpeg '$RAIZ'"
}

@test "hornear: baja los tres archivos de la release fijada, con límites contra conexiones congeladas" {
  curl_falso
  hornear
  [ "$status" -eq 0 ]
  for f in ffmpeg-linux-x64.gz linux-x64.README linux-x64.LICENSE; do
    [ -f "$RAIZ/ffmpeg-static/b6.1.1/$f" ]
    grep -q "https://github.com/eugeneware/ffmpeg-static/releases/download/b6.1.1/$f" "$STUB_LOG"
  done
  for o in --retry-all-errors '--speed-limit 1000' '--speed-time 60' '-m 600'; do
    grep -q -- "$o" "$STUB_LOG" || { echo "falta $o"; false; }
  done
}

@test "hornear: un sha256 distinto no deja nada" {
  curl_falso
  ROMPER=1 hornear
  [ "$status" -ne 0 ]
  [[ "$output" == *"sha256 distinto"* ]]
  [ ! -e "$RAIZ/ffmpeg-static/b6.1.1/ffmpeg-linux-x64.gz" ]
}

@test "hornear: si la descarga falla no deja nada" {
  curl_falso
  STUB_CURL_RC=22 hornear
  [ "$status" -ne 0 ]
  [ ! -e "$RAIZ/ffmpeg-static/b6.1.1/ffmpeg-linux-x64.gz" ]
}

@test "hornear: con set +e en el llamador (como la llamada real) un sha256 distinto igual falla" {
  curl_falso
  sha="$(sha256sum "$STUB_DIR/ffmpeg-linux-x64.gz" | cut -d' ' -f1)"
  PATH="$BATS_TEST_TMPDIR/bin:$PATH" run bash -c '
    log() { printf "ci-xeon-provision: %s\n" "$*" >&2; }
    source "$1"
    FFMPEG_ESPEJO_SHA256=([ffmpeg-linux-x64.gz]=$2 [linux-x64.README]=malo [linux-x64.LICENSE]=malo)
    set +e
    ( hornear_espejo_ffmpeg "$3" )
    exit $?
  ' _ "$BLOQUE" "$sha" "$RAIZ"
  [ "$status" -ne 0 ]
  [ ! -e "$RAIZ/ffmpeg-static/b6.1.1/ffmpeg-linux-x64.gz" ]
}

@test "activar: con el espejo respondiendo anota FFMPEG_BINARIES_URL una sola vez" {
  mkdir -p "$RAIZ/ffmpeg-static/b6.1.1"
  printf 'binario' > "$RAIZ/ffmpeg-static/b6.1.1/ffmpeg-linux-x64.gz"
  arrancar
  printf 'runner=self-hosted\n' > "$BATS_TEST_TMPDIR/runner.env"
  con_bloque "activar_espejo '$BATS_TEST_TMPDIR/runner.env' $PUERTO"
  [ "$status" -eq 0 ]
  con_bloque "activar_espejo '$BATS_TEST_TMPDIR/runner.env' $PUERTO"
  [ "$status" -eq 0 ]
  [ "$(grep -cx "FFMPEG_BINARIES_URL=http://127.0.0.1:$PUERTO/ffmpeg-static" "$BATS_TEST_TMPDIR/runner.env")" -eq 1 ]
  grep -qx 'runner=self-hosted' "$BATS_TEST_TMPDIR/runner.env"
}

@test "activar: con el espejo muerto falla y QUITA una FFMPEG_BINARIES_URL previa" {
  # Puerto libre: se abre y se cierra un socket para obtener uno sin nadie escuchando.
  libre="$(python3 -I -c 'import socket; s=socket.socket(); s.bind(("127.0.0.1",0)); print(s.getsockname()[1]); s.close()')"
  printf 'runner=self-hosted\nFFMPEG_BINARIES_URL=http://127.0.0.1:%s/ffmpeg-static\n' "$libre" > "$BATS_TEST_TMPDIR/runner.env"
  ESPEJO_INTENTOS=2 con_bloque "activar_espejo '$BATS_TEST_TMPDIR/runner.env' $libre"
  [ "$status" -ne 0 ]
  [[ "$output" == *"no responde"* ]]
  [ "$(cat "$BATS_TEST_TMPDIR/runner.env")" = "runner=self-hosted" ]
}

@test "servicio: unidad endurecida en loopback con el puerto fijado" {
  mkdir -p "$BATS_TEST_TMPDIR/unidades"
  con_bloque "instalar_servicio_espejo '$BATS_TEST_TMPDIR/unidades' /opt/ci-xeon/espejo-binarios.py /opt/ci-xeon/espejo"
  [ "$status" -eq 0 ]
  u="$BATS_TEST_TMPDIR/unidades/ci-xeon-espejo.service"
  grep -qx 'ExecStart=/usr/bin/python3 -I /opt/ci-xeon/espejo-binarios.py --raiz /opt/ci-xeon/espejo --puerto 8765' "$u"
  for l in DynamicUser=yes ProtectSystem=strict ProtectHome=yes PrivateTmp=yes NoNewPrivileges=yes WantedBy=multi-user.target; do
    grep -qx "$l" "$u" || { echo "falta $l"; false; }
  done
}

@test "provisionar.sh lo llama sin tumbar la provisión y después de escribir el .env del runner" {
  grep -q 'ESPEJO-FFMPEG-OK' "$SCRIPT"
  grep -q 'ESPEJO-FFMPEG-FALLO' "$SCRIPT"
  env_linea="$(grep -n "^cat > /opt/actions-runner/.env <<'ENV'" "$SCRIPT" | cut -d: -f1)"
  dir_linea="$(grep -n 'install -d -m 0755 /opt/ci-xeon$' "$SCRIPT" | head -1 | cut -d: -f1)"
  hornear_linea="$(grep -n 'hornear_espejo_ffmpeg /opt/ci-xeon/espejo$' "$SCRIPT" | cut -d: -f1)"
  servicio_linea="$(grep -n 'systemctl enable --now ci-xeon-espejo.service' "$SCRIPT" | cut -d: -f1)"
  activar_linea="$(grep -n 'activar_espejo /opt/actions-runner/.env' "$SCRIPT" | cut -d: -f1)"
  [ -n "$env_linea" ] && [ -n "$dir_linea" ] && [ -n "$hornear_linea" ] && [ -n "$servicio_linea" ] && [ -n "$activar_linea" ]
  [ "$env_linea" -lt "$dir_linea" ]
  [ "$dir_linea" -lt "$hornear_linea" ]
  [ "$hornear_linea" -lt "$servicio_linea" ]
  # El .env se anota solo al final, con el servicio ya arriba.
  [ "$servicio_linea" -lt "$activar_linea" ]
  grep -q "sed -i '/^FFMPEG_BINARIES_URL=/d' /opt/actions-runner/.env" "$SCRIPT"
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh descargas-vm 3 --rojo 'bats tests/test-espejo-ffmpeg.bats'`. Sale ≠ 0.
- Verde: `bash $S/verificar.sh descargas-vm 3 'bats tests/test-espejo-ffmpeg.bats && bats tests/test-php-imagen.bats && bats tests/test-descargas-apt-curl.bats && bats tests/test-yq-imagen.bats && shellcheck -S warning guest/provisionar.sh && bash -n guest/provisionar.sh'`.
  - Sale 0, con `1..13` y 13 `ok` en el test nuevo.

**Criterios de aceptación:**
- Los dos criterios de verificación de arriba.
- El Python del heredoc pasa `python3 -m py_compile` (inclúyelo en tu comprobación manual).

## Tarea 4: documentación y paso de César

**Archivo:** `docs/imagen-dorada.md` (modificar). Agrega una sección `## Descargas robustas (1-dic-2026)` que diga:

1. Qué trae la imagen ahora y por qué:
   - apt con `Acquire::Retries` y timeouts;
   - las listas de apt se conservan;
   - autoconf, automake y apt-transport-https;
   - `.curlrc` con `retry-all-errors` y `show-error`;
   - PHP 8.5 con extensiones desde ondrej/php;
   - espejo de ffmpeg-static en `127.0.0.1:8765` con la variable `FFMPEG_BINARIES_URL` en el `.env` del runner.
2. Las marcas que se buscan en `/var/lib/ci-xeon/logs/dorada.log`: `PHP-HORNEADO-(OK|FALLO)`,
   `ESPEJO-FFMPEG-(OK|FALLO)` y `MANTENIMIENTO-OK`.
3. El paso de César con sudo, igual que la sección de yq:
   `sudo ~/Dev/scripts/ci-xeon/actualizar-imagen.sh` desde un checkout con el cambio en main.
   - Va también `sudo ~/Dev/scripts/ci-xeon/instalar-host.sh`, para que el timer semanal use el `provisionar.sh` nuevo.
   - Nota: **no instalar hasta que dev-ec lo autorice** (hay releases de seguridad-graneros en curso).
4. Cómo subir el tag o los sha256 de ffmpeg: se toman del `digest` de la API de GitHub de la release.
5. Límite conocido: un job que corre `npm ci` dentro de un `container:` no ve el loopback de la VM y falla al
   conectar. En ese caso hay que quitar `FFMPEG_BINARIES_URL` en el job.
6. Listas de apt conservadas:
   - Las listas pueden tener días de antigüedad: antes de instalar un paquete extra en un workflow hay que
     correr `apt-get update`. setup-php ya lo hace solo cuando le falta algo.
   - Con ondrej/php agregado, cada `apt-get update` consulta también Launchpad.
7. Por qué `retry-all-errors` no está en el `.curlrc` global:
   - las descargas de releases de GitHub deben usarlo en su propio `curl`;
   - queda recomendado para el paso de gitleaks del scaffold y para seguridad-graneros.

**Verificación:** `bash $S/verificar.sh descargas-vm 4 'grep -q "## Descargas robustas (1-dic-2026)" docs/imagen-dorada.md && grep -q "PHP-HORNEADO" docs/imagen-dorada.md && grep -q "ESPEJO-FFMPEG" docs/imagen-dorada.md && grep -q "FFMPEG_BINARIES_URL" docs/imagen-dorada.md && grep -Fq "sudo ~/Dev/scripts/ci-xeon/actualizar-imagen.sh" docs/imagen-dorada.md'` sale 0.

## Verificación final

`bash $S/verificar.sh descargas-vm final 'for t in tests/*.bats; do bats "$t" || exit 1; done && shellcheck -S warning guest/provisionar.sh && bash -n guest/provisionar.sh'`
sale 0. Es la suite bats completa del repo, que es liviana.

## Fuera de alcance

- Instalar la imagen, `sudo` y arrancar VMs. La validación en una VM de prueba la hace el arquitecto aparte.
- gitleaks horneado: el workflow del scaffold lo baja igual. Lo cubre `retry-all-errors`; saltar la descarga
  si ya está es un cambio de ese repo.
- composer (`tools: composer:v2` de setup-php): lo baja con curl y ya le aplica `.curlrc`.
- `timeout-minutes` por paso en los workflows: es propuesta aparte para seguridad-graneros y la aplica dev-8b.
- `actualizar-cache.sh` y `construir-cache.sh`.
- `despachador.sh`, `config.sh`, `host/`, `instalar-host.sh` y `actualizar-imagen.sh`.

PLAN_LISTO
