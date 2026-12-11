# Plan php-builder: hornear PHP 8.5 desde php-builder (GitHub) en vez del PPA ondrej

Worktree: `/home/cesar/ai-worktrees/ci-xeon-descargas-vm`. Rama: `feature/claude-descargas-vm-robustas` (PR #41).
Es un seguimiento de los planes `descargas-vm` y `root-curlrc`.

## Diagnóstico

- El bloque `php-ci-xeon` de `guest/provisionar.sh` (líneas 262-304, función `instalar_php`) hornea PHP con
  `timeout 600 add-apt-repository -y ppa:ondrej/php` (línea 282) y `apt-get install php8.5-*` (línea 289).
- 1-dic-2026, 19:10 UTC: `api.launchpad.net` y `ppa.launchpadcontent.net` (185.125.189.x) dieron timeout desde el
  host Xeon y desde la VM de prueba. GitHub, archive.ubuntu.com y keyserver.ubuntu.com respondían.
  `add-apt-repository` falló con `OSError: [Errno 101] Network is unreachable` y el horneado no ocurrió
  (`~/.cache/vm-prueba-descargas/resultado-t2.txt`). Hornear desde el PPA depende de Launchpad, que el CI hoy no usa.
- Lo que el CI usa hoy (medido el 1-dic, `resultado-setup-php-1.txt`): setup-php 2.40.0 corre
  `bash /tmp/install.sh self-hosted 8.5 release nts` (unix.sh:276). Ese script es el `scripts/install.sh` de
  `shivammathur/php-builder`. Baja `php_8.5+ubuntu24.04.tar.zst` de
  `https://github.com/shivammathur/php-builder/releases/download/8.5/` y lo extrae en `/` (extract_build). Así quedan
  `/usr/bin/php8.5` y `php-config8.5`, más las alternativas (switch_version).
- El tarball (20 MB, sha256 `41e53342ed01cd3c063b8e417023d95e0ae0221ff979ecef0e8f231058d53286`, igual al digest
  de GitHub) trae, entre otras, `pdo_mysql redis gd intl zip pcntl bcmath gmp` con sus `.ini` activados.
- `install.sh` en el commit `0e548420dd88525b3d10cf75c8094da9b5b014c9` tiene sha256
  `2e647b6f6e5b0423026b7decd1dfe1790639b4d2bd5ec656a888b05857fa1c1f`. Usa `get()` (`sudo curl -sL`) y vuelve a
  bajar el tarball aunque ya exista en `/tmp`, y lo deja ahí.
- El asset `8.5` se reemplaza en cada parche (el último, el 21-nov-2026). Con el sha fijo, cuando upstream publique,
  el horneado falla sin tumbar la provisión (marca PHP-HORNEADO-FALLO) y los jobs vuelven a bajar PHP con setup-php,
  acotado por `/root/.curlrc`, hasta que alguien suba el sha en el repo.
- Arreglo: `instalar_php` baja `install.sh` (commit fijo) y el tarball, verifica los dos sha256, corre `install.sh`,
  vuelve a verificar el tarball que `install.sh` bajó y, si no coincide, borra `/usr/bin/php8.5` y
  `/usr/bin/php-config8.5` para que setup-php no use un PHP sin verificar.
- El `/root/.curlrc` (línea 247) ya está escrito cuando corre este bloque: también acota el `sudo curl` de `install.sh`.

- Validado en la VM de prueba el 1-dic, 19:2x UTC (`~/.cache/vm-prueba-descargas/validar-t2b.sh`,
  `resultado-t2b.txt`), con los pasos 1-4 de la Tarea 1 a mano:
  - el horneado terminó rc=0 en 148 s, con PHP 8.5.13 y el sha del tarball OK antes y después;
  - estaban los 9 módulos;
  - setup-php real, con 80/443 en REJECT, dio «Found PHP 8.5.13», rc=0, en 27 s (antes, 239 s);
  - la traza no tiene ninguna descarga de install.sh ni del release.

- Corrección del arquitecto (ronda 1): el test de la primera versión del plan omitía `mktemp` en el PATH aislado.
  bats 1.13 lo llama dentro de `run --separate-stderr` (`lib/bats-core/test_functions.bash:359`), así que ese test no
  podía pasar tal como estaba escrito. El constructor lo agregó, con razón. El plan se corrige y se vuelve a sellar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es reemplazar el cuerpo de una función de shell por descarga verificada y una llamada.

## Reglas para el constructor

- Trabaja solo en el worktree indicado, con slug `php-builder` y `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Copia el test exacto.
- Commit con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- Prohibido: sudo, VMs, ejecutar provisionar.sh, red real, push y PR, tocar otros archivos, subir `CARGA_MAX*`.

## Tarea 1: `instalar_php` desde php-builder con sha256 fijos

**Archivos:**
- `guest/provisionar.sh`: reemplazar SOLO el contenido entre `# --- php-ci-xeon (inicio) ---` y
  `# --- php-ci-xeon (fin) ---`, ambas líneas incluidas y conservadas. Todo lo demás (la llamada
  `( instalar_php )`, las marcas) queda igual. El bloque nuevo debe:
  - Llevar un comentario que explique el porqué con los datos del diagnóstico: Launchpad caído el 1-dic, es el mismo
    tarball de setup-php, el asset se reemplaza en cada parche y entonces hay que subir el sha.
  - Definir exactamente estas líneas, cada una sola en su línea:
    - `PHP_CI_VERSION=8.5`
    - `PHP_BUILDER_COMMIT=0e548420dd88525b3d10cf75c8094da9b5b014c9`
    - `PHP_BUILDER_INSTALL_SHA256=2e647b6f6e5b0423026b7decd1dfe1790639b4d2bd5ec656a888b05857fa1c1f`
    - `PHP_CI_TARBALL="php_${PHP_CI_VERSION}+ubuntu24.04.tar.zst"`
    - `PHP_CI_TARBALL_SHA256=41e53342ed01cd3c063b8e417023d95e0ae0221ff979ecef0e8f231058d53286`
    - `PHP_CI_MODULOS=(pdo_mysql redis gd intl zip pcntl bcmath gmp "Zend OPcache")`
    - Se elimina `PHP_CI_PAQUETES`.
  - Definir `descargar_verificado <url> <destino> <sha256>`:
    - corre `curl -fsSL --retry 3 --retry-all-errors --speed-limit 1000 --speed-time 60 -m 600 -o <destino> <url>`;
    - después corre `sha256sum -c --status` con la línea `"<sha256>  <destino>"` por stdin;
    - si el sha no coincide: `log "PHP: sha256 distinto en <destino>"`, borra el destino y devuelve 1;
    - si curl falla, devuelve ≠ 0.
  - Reescribir `instalar_php`, conservando `set -euo pipefail` como primera línea y su comentario:
    1. `descargar_verificado "https://raw.githubusercontent.com/shivammathur/php-builder/${PHP_BUILDER_COMMIT}/scripts/install.sh" /tmp/php-builder-install.sh "$PHP_BUILDER_INSTALL_SHA256"`
    2. `descargar_verificado "https://github.com/shivammathur/php-builder/releases/download/${PHP_CI_VERSION}/${PHP_CI_TARBALL}" "/tmp/${PHP_CI_TARBALL}" "$PHP_CI_TARBALL_SHA256"`
    3. `timeout 900 bash /tmp/php-builder-install.sh self-hosted "$PHP_CI_VERSION" release nts`
    4. Volver a verificar `/tmp/${PHP_CI_TARBALL}` contra `PHP_CI_TARBALL_SHA256` (install.sh lo bajó de nuevo). Si
       no coincide: `log "PHP: el tarball cambió durante la instalación"`, luego
       `rm -f "/usr/bin/php${PHP_CI_VERSION}" "/usr/bin/php-config${PHP_CI_VERSION}"` y devolver 1. Para que el test
       pueda redirigir esas rutas, usar un prefijo `"${PHP_CI_BIN:-/usr/bin}"` en ese `rm`.
    5. Las mismas comprobaciones de hoy: `command -v php8.5`, `command -v php-config8.5` y módulos sin tubería, con
       sus mensajes `falta php…` y `falta el módulo …`.
    6. `log "PHP ${PHP_CI_VERSION} horneado"`.
- `tests/test-php-imagen.bats`: reemplazarlo por la copia exacta del test de abajo.
- `docs/imagen-dorada.md`: en `## Descargas robustas (1-dic-2026)`, cambiar la viñeta de PHP. Debe decir que PHP
  viene de php-builder (el mismo tarball de setup-php), con sha256 fijos, y cómo actualizar el sha cuando upstream
  publique un parche (`curl -fsSL <url> | sha256sum` o el `digest` de `gh api repos/shivammathur/php-builder/releases/tags/8.5`).
  Debe decir también qué pasa mientras no se actualice: marca PHP-HORNEADO-FALLO y setup-php baja PHP como antes.

**Test completo** (`tests/test-php-imagen.bats`):

```bash
#!/usr/bin/env bats
# guest/provisionar.sh: PHP 8.5 y las extensiones que piden los workflows vienen horneados en la
# imagen desde php-builder (el mismo tarball que baja setup-php), con install.sh y tarball fijados
# por sha256. setup-php los encuentra y no descarga nada. Si el horneado falla, la provisión sigue.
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
  export PHP_CI_BIN="$BATS_TEST_TMPDIR/usrbin"; mkdir -p "$PHP_CI_BIN"
  printf '%s\n' '[PHP Modules]' bcmath Core gd gmp intl pcntl pdo_mysql redis zip '' '[Zend Modules]' 'Zend OPcache' > "$STUB_MODULOS"
  # Contenidos falsos con sus sha256 reales: el bloque se prueba con sha256sum de verdad.
  export CONT_INSTALL="$BATS_TEST_TMPDIR/install.sh.fuente"; printf 'echo instalador\n' > "$CONT_INSTALL"
  export CONT_TAR="$BATS_TEST_TMPDIR/tar.fuente"; printf 'tarball-php\n' > "$CONT_TAR"
  SHA_INSTALL="$(sha256sum "$CONT_INSTALL" | cut -d' ' -f1)"
  SHA_TAR="$(sha256sum "$CONT_TAR" | cut -d' ' -f1)"
  sed -i -E "s/^PHP_BUILDER_INSTALL_SHA256=.*/PHP_BUILDER_INSTALL_SHA256=$SHA_INSTALL/; s/^PHP_CI_TARBALL_SHA256=.*/PHP_CI_TARBALL_SHA256=$SHA_TAR/" "$BLOQUE"
  # /tmp del bloque → directorio del test.
  export TMPD="$BATS_TEST_TMPDIR/tmp"; mkdir -p "$TMPD"
  sed -i "s#/tmp/#$TMPD/#g" "$BLOQUE"
  cat > "$BIN/curl" <<'STUB'
#!/usr/bin/env bash
printf 'curl %s\n' "$*" >> "$STUB_LOG"
[[ "${STUB_FALLA:-}" == curl ]] && exit 22
dest=""; url=""
while (( $# )); do case "$1" in -o) dest="$2"; shift 2 ;; -m|--retry|--speed-limit|--speed-time) shift 2 ;; -*) shift ;; *) url="$1"; shift ;; esac; done
case "$url" in
  *install.sh) cat "$CONT_INSTALL" > "$dest" ;;
  *.tar.zst) cat "$CONT_TAR" > "$dest"; [[ "${STUB_TAR_MALO:-}" == 1 ]] && echo alterado >> "$dest" ;;
esac
exit 0
STUB
  cat > "$BIN/timeout" <<'STUB'
#!/usr/bin/env bash
printf 'timeout %s\n' "$*" >> "$STUB_LOG"
[[ "${STUB_FALLA:-}" == install ]] && exit 1
# install.sh real vuelve a bajar el tarball a /tmp; aquí se simula que cambió entre medio.
[[ "${STUB_TAR_CAMBIA:-}" == 1 ]] && echo cambiado >> "$TMPD/php_8.5+ubuntu24.04.tar.zst"
printf '#!/bin/sh\nexit 0\n' > "$PHP_CI_BIN/php8.5"; printf '#!/bin/sh\nexit 0\n' > "$PHP_CI_BIN/php-config8.5"
exit 0
STUB
  cat > "$BIN/php8.5" <<'STUB'
#!/usr/bin/env bash
[[ "$1" == "-m" ]] && { cat "$STUB_MODULOS"; exit 0; }
[[ "$1" == "-r" ]] && { echo "8.5.13"; exit 0; }
exit 0
STUB
  printf '#!/bin/sh\nexit 0\n' > "$BIN/php-config8.5"
  chmod +x "$BIN/curl" "$BIN/timeout" "$BIN/php8.5" "$BIN/php-config8.5"
  # PATH solo con BIN: el php8.5, curl o php-config8.5 reales del host no deben colarse en el test.
  # mktemp también va: el `run --separate-stderr` de bats (1.13) lo usa para el archivo de stderr.
  for c in bash cat grep sed env rm sha256sum printf cut mktemp; do ln -sf "$(command -v "$c")" "$BIN/$c"; done
}

instalar() {
  PATH="$BIN" run --separate-stderr "$BIN/bash" -c '
    set -euo pipefail
    log() { printf "ci-xeon-provision: %s\n" "$*" >&2; }
    # shellcheck source=/dev/null
    source "$1"
    instalar_php
  ' _ "$BLOQUE"
}

instalar_como_extra() {
  PATH="$BIN" run --separate-stderr "$BIN/bash" -c '
    log() { printf "ci-xeon-provision: %s\n" "$*" >&2; }
    # shellcheck source=/dev/null
    source "$1"
    set +e
    ( instalar_php )
    rc=$?
    exit "$rc"
  ' _ "$BLOQUE"
}

@test "el bloque fija versión, commit de php-builder y los dos sha256" {
  bloque_real="$BATS_TEST_TMPDIR/real.sh"
  sed -n '/^# --- php-ci-xeon (inicio) ---$/,/^# --- php-ci-xeon (fin) ---$/p' "$SCRIPT" > "$bloque_real"
  [ "$(grep -cx 'PHP_CI_VERSION=8.5' "$bloque_real")" -eq 1 ]
  grep -qx 'PHP_BUILDER_COMMIT=0e548420dd88525b3d10cf75c8094da9b5b014c9' "$bloque_real"
  grep -qx 'PHP_BUILDER_INSTALL_SHA256=2e647b6f6e5b0423026b7decd1dfe1790639b4d2bd5ec656a888b05857fa1c1f' "$bloque_real"
  grep -qx 'PHP_CI_TARBALL_SHA256=41e53342ed01cd3c063b8e417023d95e0ae0221ff979ecef0e8f231058d53286' "$bloque_real"
  grep -qxF 'PHP_CI_TARBALL="php_${PHP_CI_VERSION}+ubuntu24.04.tar.zst"' "$bloque_real"
}

@test "ya no depende del PPA ni de Launchpad (los comentarios no cuentan)" {
  run bash -c "grep -vE '^[[:space:]]*#' '$SCRIPT' | grep -niE 'add-apt-repository|ondrej|launchpad|PHP_CI_PAQUETES'"
  [ "$status" -ne 0 ]
}

@test "baja install.sh por commit y el tarball del release, y corre install.sh self-hosted" {
  instalar
  [ "$status" -eq 0 ]
  run cat "$STUB_LOG"
  [[ "${lines[0]}" == curl*"--retry-all-errors"*"--speed-limit 1000"*"--speed-time 60"*"https://raw.githubusercontent.com/shivammathur/php-builder/0e548420dd88525b3d10cf75c8094da9b5b014c9/scripts/install.sh" ]]
  [[ "${lines[1]}" == curl*"https://github.com/shivammathur/php-builder/releases/download/8.5/php_8.5+ubuntu24.04.tar.zst" ]]
  [[ "${lines[2]}" == "timeout 900 bash $TMPD/php-builder-install.sh self-hosted 8.5 release nts" ]]
  [ "${#lines[@]}" -eq 3 ]
}

@test "falla sin instalar si el tarball no coincide con el sha256 fijo" {
  STUB_TAR_MALO=1 instalar
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"sha256 distinto"* ]]
  run grep -c '^timeout' "$STUB_LOG"
  [ "$output" = "0" ]
  [ ! -e "$TMPD/php_8.5+ubuntu24.04.tar.zst" ]
}

@test "falla sin instalar si install.sh no coincide con el sha256 fijo" {
  echo 'rm -rf /' >> "$CONT_INSTALL"
  instalar
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"sha256 distinto"* ]]
  run grep -c '^timeout' "$STUB_LOG"
  [ "$output" = "0" ]
}

@test "si el tarball cambia durante install.sh, falla y retira php8.5 y php-config8.5" {
  STUB_TAR_CAMBIA=1 instalar
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"el tarball cambió durante la instalación"* ]]
  [ ! -e "$PHP_CI_BIN/php8.5" ]
  [ ! -e "$PHP_CI_BIN/php-config8.5" ]
}

@test "falla si curl falla" {
  STUB_FALLA=curl instalar
  [ "$status" -ne 0 ]
}

@test "falla si install.sh falla" {
  STUB_FALLA=install instalar
  [ "$status" -ne 0 ]
}

@test "falla si falta un módulo y dice cuál" {
  sed -i '/^gmp$/d' "$STUB_MODULOS"
  instalar
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"falta el módulo gmp"* ]]
}

@test "falla si no queda php-config8.5" {
  rm "$BIN/php-config8.5"
  instalar
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"falta"*"php-config8.5"* ]]
}

@test "como extra (set +e en el llamador) un sha distinto igual hace fallar el subshell" {
  STUB_TAR_MALO=1 instalar_como_extra
  [ "$status" -ne 0 ]
  run grep -c '^timeout' "$STUB_LOG"
  [ "$output" = "0" ]
}

@test "como extra, un módulo faltante hace fallar el subshell (no lo tapa el último comando)" {
  sed -i '/^intl$/d' "$STUB_MODULOS"
  instalar_como_extra
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"falta el módulo intl"* ]]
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

@test "el .curlrc de root se escribe antes del horneado (acota el sudo curl de install.sh)" {
  root_linea="$(grep -nx 'escribir_curlrc /root/.curlrc' "$SCRIPT" | cut -d: -f1)"
  llamada="$(grep -nx '( instalar_php )' "$SCRIPT" | cut -d: -f1)"
  [ -n "$root_linea" ] && [ "$root_linea" -lt "$llamada" ]
}

@test "la documentación explica cómo subir el sha del tarball" {
  grep -q 'php-builder' "$REPO/docs/imagen-dorada.md"
  grep -q 'PHP_CI_TARBALL_SHA256' "$REPO/docs/imagen-dorada.md"
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh php-builder 1 --rojo 'bats tests/test-php-imagen.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh php-builder 1 'bats tests/test-php-imagen.bats && bats tests/test-root-curlrc.bats && bats tests/test-descargas-apt-curl.bats && shellcheck -S warning guest/provisionar.sh && bash -n guest/provisionar.sh'` sale 0.
- Final: `bash $S/verificar.sh php-builder final 'bats tests/'` sale 0.

**Criterios de aceptación:** los criterios de verificación de arriba, y un diff limitado a los tres archivos.

## Fuera de alcance

- Resolver el sha del tarball en línea (API de GitHub) en vez de fijarlo: lo pidió dev-ec fijo en el repo.
- El job semanal que avise cuando el sha quede viejo.
- Tocar el bloque del espejo de ffmpeg, apt o curlrc.

PLAN_LISTO
