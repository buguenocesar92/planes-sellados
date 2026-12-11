# Plan vm-yq: la imagen dorada del CI trae yq (mikefarah v4), fijado y verificado

Worktree: `/tmp/ai-worktrees/ci-xeon-personal-claude-vm-yq` · rama `feature/claude-vm-yq` · base `origin/main` (`ee97000`).

## Diagnóstico

- Los paquetes de la imagen dorada se definen en un solo lugar: `guest/provisionar.sh`, que corre como root DENTRO de la VM, tanto al crear la imagen (`instalar-host.sh:290`, cloud-init) como en cada mantenimiento (`actualizar-imagen.sh:132` copia `guest/provisionar.sh` al disco de parámetros y la VM lo ejecuta). La lista apt está en `guest/provisionar.sh:55-62`: trae `jq`, no `yq`.
- `infra-contabo` usa yq de **mikefarah v4**: `tests/islas.bats:1434` (`yq -o=json '.islas_lista[] | select(.slug == "portal")'`) y `tests/sops-estructura.bats:54` (`tag != "!!map"`). El paquete apt `yq` de Ubuntu 24.04 es OTRO programa (envoltorio Python de jq, de kislyuk): no entiende `-o=json` ni `tag`. Por eso NO sirve apt: hay que instalar el binario de mikefarah.
- Precedentes en el mismo archivo para binarios descargados y verificados: Node contra `SHASUMS256.txt` (`guest/provisionar.sh:78-89`) y commandlinetools con sha256 fijado en el script (`guest/provisionar.sh:172-173`, `:216-217`). Precedente de bloque delimitado por marcas: `# --- dns-ci-xeon (inicio) ---` / `(fin)` (`guest/provisionar.sh:41-49`).
- Precedente de «extra que no tumba la provisión»: el AVD (`guest/provisionar.sh:167-168`, `:284-296`). Un mantenimiento fallido restaura la imagen anterior y deja el runner de Actions sin actualizar; con >30 días GitHub deja de darle jobs y se para todo el CI, también el municipal. yq es un extra: su fallo NO puede tumbar la provisión.
- Versión y suma (comprobadas por el arquitecto el 2026-11-16 bajando el binario y contrastando con `checksums-bsd` de la release y con el `digest` de la API de GitHub): `v4.54.3`, `yq_linux_amd64`, sha256 `129534601871538efe0ba4c5e62a34fb1d5f469bcb975c4fddeb467d82974973`. URL: `https://github.com/mikefarah/yq/releases/download/v4.54.3/yq_linux_amd64`.
- `guest/provisionar.sh` hoy pasa `shellcheck -S warning` (salida 0). No hay Makefile ni workflows: la verificación es `bats` y `shellcheck` locales.
- `provisionar.sh` no se puede ejecutar entero fuera de la VM (hace `source /etc/ci-xeon/provision.env`, apt, systemctl). El test extrae el bloque entre marcas y prueba la función con un `curl` falso.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una función bash de descarga verificada dentro de un script de provisión, siguiendo dos precedentes del mismo archivo; no hay variación de algoritmo ni jerarquía que lo justifique.

## Reglas para el constructor (todas las tareas)

- Trabaja SOLO en `/tmp/ai-worktrees/ci-xeon-personal-claude-vm-yq`. Slug `vm-yq`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Orden por tarea: test → `bash $S/verificar.sh vm-yq <N> --rojo '<comando>'` → implementar → `bash $S/verificar.sh vm-yq <N> '<comando>'` → `git commit --only -- <rutas>` (mensaje en español, Conventional Commits, SIN `Co-Authored-By` ni atribución a IA).
- Identificadores y comentarios en español, como el resto del repo.
- PROHIBIDO: `sudo`, tocar `/var/lib/ci-xeon`, `/usr/local/lib/ci-xeon`, `/etc/ci-xeon`, unidades o timers de systemd, reconstruir la imagen, ejecutar `provisionar.sh`, `actualizar-imagen.sh` o `instalar-host.sh`. No hagas push ni PR. No corras `claude-arquitecto.sh revisar` (lo corre el orquestador). No toques la skill ni archivos fuera de los listados.

## Tarea 1: `instalar_yq` en `guest/provisionar.sh`, con test bats

**Archivos:** `guest/provisionar.sh` (modificar), `tests/test-yq-imagen.bats` (nuevo, copia EXACTA del test de abajo; no lo cambies).

**Contrato** (en `guest/provisionar.sh`, inmediatamente después de la línea `node --version`, hoy `:89`):

1. Un bloque delimitado EXACTAMENTE por estas dos líneas (al inicio de línea):
   `# --- yq-ci-xeon (inicio) ---` y `# --- yq-ci-xeon (fin) ---`.
   Dentro del bloque, y solo ahí:
   - un comentario que explique por qué mikefarah y no apt (ver Diagnóstico) y cómo se sube la versión (cambiar las dos constantes; la suma sale de `checksums-bsd` de la release);
   - `YQ_VERSION=4.54.3` y `YQ_SHA256=129534601871538efe0ba4c5e62a34fb1d5f469bcb975c4fddeb467d82974973` (una línea cada una, sin comillas, sin comentario en la misma línea);
   - la función `instalar_yq <version> <sha256> <destino>`. El bloque no ejecuta nada al cargarse (solo asigna las dos constantes y define la función) y no contiene la palabra `latest`.
2. Comportamiento de `instalar_yq` (usa `log` del script para los mensajes; no llama a `exit`):
   - valida `version` contra `^[0-9]+\.[0-9]+\.[0-9]+$` y `sha256` contra `^[0-9a-f]{64}$`; si no, mensaje y `return 1` sin descargar;
   - si `<destino>` ya es ejecutable y su sha256 es el pedido: `return 0` sin llamar a `curl` (idempotente: el mantenimiento semanal no vuelve a bajar);
   - si no: descarga a un directorio de `mktemp -d` con UNA llamada `curl -fsSL -m 300 -o <tmp>/yq "https://github.com/mikefarah/yq/releases/download/v${version}/yq_linux_amd64"`; verifica con `sha256sum -c`; solo si coincide lo deja en `<destino>` con modo 0755 (el destino anterior no se toca hasta tener el binario verificado);
   - descarga fallida → `return 1`; suma distinta → mensaje que contenga la palabra `sha256` y `return 1`. En ambos casos `<destino>` queda como estaba;
   - el directorio temporal se borra SIEMPRE (éxito y fallo) y no queda ningún archivo auxiliar junto a `<destino>`. No uses `trap` dentro de la función (pisaría el `trap … ERR` del script).
3. Llamada, fuera del bloque y después de su marca de fin, con esta línea EXACTA de apertura:
   `if instalar_yq "$YQ_VERSION" "$YQ_SHA256" /usr/local/bin/yq; then`
   - rama verdadera: `log` con la marca `YQ-OK` y la salida de `/usr/local/bin/yq --version` (que un fallo de ese comando no tumbe el script);
   - rama falsa: `log` con la marca `YQ-FALLO` explicando que la imagen queda sin yq (o con el anterior) y que la provisión sigue.
   Va en un `if` a propósito: con `set -e` y el `trap … ERR` del script, un fallo dentro de la condición de un `if` no mata la provisión.
4. No cambies nada más de `provisionar.sh` (ni la lista apt, ni el orden de lo existente).

**Test de aceptación completo** (`tests/test-yq-imagen.bats`):

```bash
#!/usr/bin/env bats
# guest/provisionar.sh: la imagen dorada trae yq (mikefarah v4) con versión y sha256 fijados.
#
# Por qué: el job bats de infra-contabo usa `yq -o=json '…'` (sintaxis de mikefarah/yq v4; el
# paquete apt `yq` de Ubuntu 24.04 es otro programa, el envoltorio Python de jq, y no la
# entiende). Sin yq en la imagen, ese job tuvo que quedarse en runners de GitHub.
#
# provisionar.sh corre como root DENTRO de la VM y no se puede ejecutar entero aquí: se extrae
# el bloque entre las marcas `# --- yq-ci-xeon (inicio/fin) ---` y se prueba la función
# instalar_yq con un curl falso. Nada sale a la red salvo el último test, que es opcional.
#   bats tests/test-yq-imagen.bats
#   CI_TEST_RED=1 bats tests/test-yq-imagen.bats     (además baja el binario real del pin)
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/guest/provisionar.sh"
  BLOQUE="$BATS_TEST_TMPDIR/bloque-yq.sh"
  sed -n '/^# --- yq-ci-xeon (inicio) ---$/,/^# --- yq-ci-xeon (fin) ---$/p' "$SCRIPT" > "$BLOQUE"
  DESTINO="$BATS_TEST_TMPDIR/destino/yq"
  mkdir -p "$BATS_TEST_TMPDIR/destino" "$BATS_TEST_TMPDIR/bin"
  export STUB_LOG="$BATS_TEST_TMPDIR/curl.log"; : > "$STUB_LOG"
  # Lo que el curl falso «descarga».
  export STUB_CURL_CONTENIDO="$BATS_TEST_TMPDIR/binario-falso"
  printf '#!/bin/sh\necho "yq falso"\n' > "$STUB_CURL_CONTENIDO"
  SHA_BUENO="$(sha256sum "$STUB_CURL_CONTENIDO" | cut -d' ' -f1)"
  SHA_OTRO="$(printf 'otro' | sha256sum | cut -d' ' -f1)"
  cat > "$BATS_TEST_TMPDIR/bin/curl" <<'STUB'
#!/usr/bin/env bash
# curl falso: registra los argumentos y copia STUB_CURL_CONTENIDO a lo que siga a -o.
printf 'curl %s\n' "$*" >> "$STUB_LOG"
[[ "${STUB_CURL_RC:-0}" == 0 ]] || exit "$STUB_CURL_RC"
salida=""
while [[ $# -gt 0 ]]; do
  case "$1" in
    -o) salida="$2"; shift 2 ;;
    *) shift ;;
  esac
done
[[ -n "$salida" ]] || exit 2
cp "$STUB_CURL_CONTENIDO" "$salida"
STUB
  chmod +x "$BATS_TEST_TMPDIR/bin/curl"
}

# Corre instalar_yq <args> con el bloque cargado como lo carga provisionar.sh (set -euo
# pipefail y un `log` a stderr) y el curl falso por delante en el PATH.
instalar() {
  PATH="$BATS_TEST_TMPDIR/bin:$PATH" run bash -c '
    set -euo pipefail
    log() { printf "ci-xeon-provision: %s\n" "$*" >&2; }
    # shellcheck source=/dev/null
    source "$1"; shift
    instalar_yq "$@"
  ' _ "$BLOQUE" "$@"
}

@test "el bloque yq existe y fija UNA versión y UN sha256 con forma válida" {
  [ -s "$BLOQUE" ]
  [ "$(grep -cE '^YQ_VERSION=[0-9]+\.[0-9]+\.[0-9]+$' "$BLOQUE")" -eq 1 ]
  [ "$(grep -cE '^YQ_SHA256=[0-9a-f]{64}$' "$BLOQUE")" -eq 1 ]
  # Nada de «latest»: la imagen tiene que ser reproducible.
  run ! grep -q 'latest' "$BLOQUE"
}

@test "descarga el binario de mikefarah de la versión pedida, lo verifica y lo deja 0755" {
  instalar 9.8.7 "$SHA_BUENO" "$DESTINO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(wc -l < "$STUB_LOG")" -eq 1 ]
  grep -q 'https://github.com/mikefarah/yq/releases/download/v9\.8\.7/yq_linux_amd64' "$STUB_LOG"
  cmp "$STUB_CURL_CONTENIDO" "$DESTINO"
  [ "$(stat -c %a "$DESTINO")" = 755 ]
}

@test "si el sha256 no coincide NO instala, falla y dice por qué" {
  instalar 9.8.7 "$SHA_OTRO" "$DESTINO"
  [ "$status" -eq 1 ]
  [[ "$output" == *"sha256"* ]]
  [ ! -e "$DESTINO" ]
}

@test "si el sha256 no coincide, el yq que ya había queda intacto" {
  printf 'yq anterior\n' > "$DESTINO"; chmod 0755 "$DESTINO"
  instalar 9.8.7 "$SHA_OTRO" "$DESTINO"
  [ "$status" -eq 1 ]
  [ "$(cat "$DESTINO")" = "yq anterior" ]
}

@test "si la descarga falla NO instala, falla, y el yq anterior queda intacto" {
  printf 'yq anterior\n' > "$DESTINO"; chmod 0755 "$DESTINO"
  STUB_CURL_RC=22 instalar 9.8.7 "$SHA_BUENO" "$DESTINO"
  [ "$status" -eq 1 ]
  [ "$(cat "$DESTINO")" = "yq anterior" ]
}

@test "si ya está instalado con ese sha256 no vuelve a descargar (mantenimiento semanal)" {
  cp "$STUB_CURL_CONTENIDO" "$DESTINO"; chmod 0755 "$DESTINO"
  instalar 9.8.7 "$SHA_BUENO" "$DESTINO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ ! -s "$STUB_LOG" ]
}

@test "un yq de otra versión (otro sha256) se reemplaza por el fijado" {
  printf 'yq anterior\n' > "$DESTINO"; chmod 0755 "$DESTINO"
  instalar 9.8.7 "$SHA_BUENO" "$DESTINO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  cmp "$STUB_CURL_CONTENIDO" "$DESTINO"
}

@test "versión o sha256 con forma inválida se rechazan sin descargar nada" {
  instalar 'latest' "$SHA_BUENO" "$DESTINO"
  [ "$status" -eq 1 ]
  instalar '9.8.7/../x' "$SHA_BUENO" "$DESTINO"
  [ "$status" -eq 1 ]
  instalar 9.8.7 'abc' "$DESTINO"
  [ "$status" -eq 1 ]
  [ ! -s "$STUB_LOG" ]
  [ ! -e "$DESTINO" ]
}

@test "no deja temporales: el directorio de trabajo se borra con éxito y con fallo" {
  export TMPDIR="$BATS_TEST_TMPDIR/tmp"; mkdir -p "$TMPDIR"
  instalar 9.8.7 "$SHA_BUENO" "$DESTINO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  instalar 9.8.7 "$SHA_OTRO" "$BATS_TEST_TMPDIR/destino/otro"
  [ "$status" -eq 1 ]
  [ -z "$(ls -A "$TMPDIR")" ]
  # Ni restos junto al destino.
  [ "$(ls -A "$BATS_TEST_TMPDIR/destino")" = "yq" ]
}

@test "provisionar.sh instala yq en /usr/local/bin SIN tumbar la provisión si falla" {
  # Un mantenimiento fallido deja el runner de Actions sin actualizar y el CI (también el
  # municipal) se para: yq es un extra, como el AVD. Por eso la llamada va en un `if`.
  grep -Fqx 'if instalar_yq "$YQ_VERSION" "$YQ_SHA256" /usr/local/bin/yq; then' "$SCRIPT"
  grep -q 'YQ-OK' "$SCRIPT"
  grep -q 'YQ-FALLO' "$SCRIPT"
  # La llamada va después del bloque que define la función.
  fin="$(grep -n '^# --- yq-ci-xeon (fin) ---$' "$SCRIPT" | cut -d: -f1)"
  llamada="$(grep -nF 'if instalar_yq "$YQ_VERSION"' "$SCRIPT" | cut -d: -f1)"
  [ "$llamada" -gt "$fin" ]
  # Y antes de limpiar /tmp y de dar la provisión por buena.
  ok="$(grep -n 'log "PROVISION-OK"' "$SCRIPT" | cut -d: -f1)"
  [ "$llamada" -lt "$ok" ]
}

@test "provisionar.sh sigue siendo bash válido" {
  bash -n "$SCRIPT"
}

@test "con CI_TEST_RED=1: el pin real baja de GitHub, verifica y ejecuta la sintaxis de infra-contabo" {
  [[ "${CI_TEST_RED:-0}" == 1 ]] || skip "sin red por defecto (CI_TEST_RED=1 para probar el pin real)"
  run bash -c '
    set -euo pipefail
    log() { printf "%s\n" "$*" >&2; }
    source "$1"
    instalar_yq "$YQ_VERSION" "$YQ_SHA256" "$2"
    "$2" --version
    printf "islas_lista:\n  - slug: portal\n" | "$2" -o=json ".islas_lista[] | select(.slug == \"portal\")"
  ' _ "$BLOQUE" "$DESTINO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"mikefarah/yq"* ]]
  [[ "$output" == *'"slug": "portal"'* ]]
}
```

**Verificación:**

- Rojo (antes de implementar): `bash $S/verificar.sh vm-yq 1 --rojo 'bats tests/test-yq-imagen.bats'` → bats sale ≠ 0 (10 `not ok`: 1 a 10; el 11 pasa y el 12 se salta).
- Verde: `bash $S/verificar.sh vm-yq 1 'bats tests/test-yq-imagen.bats && shellcheck -S warning guest/provisionar.sh && bash -n guest/provisionar.sh'` → salida 0; bats imprime `1..12`, 11 `ok` y el 12 `ok … # skip`; shellcheck sin salida.

**Criterios de aceptación:** los 12 tests (el 12 pasa de verdad con `CI_TEST_RED=1`); `shellcheck -S warning guest/provisionar.sh` sigue en 0; el diff de `provisionar.sh` solo AGREGA líneas.

Commit: `feat(imagen): agrega yq (mikefarah) fijado y verificado a la imagen dorada`.

## Tarea 2: documentar el comando que César debe correr

**Archivos:** `docs/imagen-dorada.md` (nuevo) y el comentario de cabecera de `actualizar-imagen.sh` NO se toca.

Contenido de `docs/imagen-dorada.md` (español, corto, sin emojis), con estas secciones:

1. `# Imagen dorada: qué trae y cómo se actualiza` — dos líneas: los paquetes y binarios se definen en `guest/provisionar.sh`; llegan a la imagen al crearla (`instalar-host.sh`) y en cada mantenimiento (`actualizar-imagen.sh`).
2. `## yq` — es el de mikefarah (v4), no el paquete apt (otro programa); versión y sha256 fijados en el bloque `yq-ci-xeon` de `guest/provisionar.sh`; lo pide el job bats de `infra-contabo`; si la descarga o la suma fallan la provisión sigue y el log dice `YQ-FALLO`.
3. `## Subir la versión de yq` — cambiar `YQ_VERSION` y `YQ_SHA256`; la suma se obtiene así (bloque de código literal):
   ```bash
   v=4.54.3
   curl -fsSL "https://github.com/mikefarah/yq/releases/download/v${v}/checksums-bsd" | grep -a '^SHA256 (yq_linux_amd64) '
   CI_TEST_RED=1 bats tests/test-yq-imagen.bats
   ```
4. `## Llevar el cambio a la imagen real (lo corre César, con sudo)` — texto: ningún agente lo ejecuta; pausa el despachador, espera a que terminen las VMs en curso (afecta al CI municipal mientras dura, ~6 min más la espera), trabaja sobre una copia y si falla restaura la imagen anterior. Bloque de código literal:
   ```bash
   git -C ~/Dev/scripts/ci-xeon pull --ff-only          # con el cambio ya fusionado en main
   sudo ~/Dev/scripts/ci-xeon/actualizar-imagen.sh      # usa guest/provisionar.sh del checkout, sin instalar nada
   sudo grep -a -E 'YQ-(OK|FALLO)|MANTENIMIENTO-OK' /var/lib/ci-xeon/logs/dorada.log | tail -3
   ```
   Y una nota: el timer semanal usa la copia de `/usr/local/lib/ci-xeon/guest/provisionar.sh`, que no conocerá yq hasta la próxima vez que se corra `sudo ~/Dev/scripts/ci-xeon/instalar-host.sh`; no hace falta para que yq quede (el mantenimiento no lo borra), solo para futuras subidas de versión. Después, el job `bats` de `infra-contabo` puede volver a `runs-on: [self-hosted, xeon]` (cambio en ese repo, fuera de este plan).

**Verificación:**

- `bash $S/verificar.sh vm-yq 2 'grep -Fq "sudo ~/Dev/scripts/ci-xeon/actualizar-imagen.sh" docs/imagen-dorada.md && grep -q "YQ-FALLO" docs/imagen-dorada.md && grep -q "mikefarah" docs/imagen-dorada.md && grep -Fq "checksums-bsd" docs/imagen-dorada.md'` → salida 0, sin salida.

Commit: `docs(imagen): documenta yq y el comando para actualizar la imagen dorada`.

## Verificación final

- `bash $S/verificar.sh vm-yq final 'bats tests/test-yq-imagen.bats tests/test-instalar-host.bats && shellcheck -S warning guest/provisionar.sh'` → salida 0.
- `bash $S/verificar.sh vm-yq final 'red-team-fuzzer .'` y `bash $S/verificar.sh vm-yq final 'universal-pattern-detector --with-semgrep .'` → salida 0 cada uno.
- `git status --short` sin cambios fuera de `.superpowers/`.

## Fuera de alcance

- Reconstruir o tocar la imagen real, `/var/lib/ci-xeon`, `/usr/local/lib/ci-xeon`, systemd, sudo.
- `instalar-host.sh`, `actualizar-imagen.sh`, `config.sh`, `host/`, `despachador.sh` y el resto de `guest/`.
- El workflow de `infra-contabo` (volver el job bats al Xeon es otro cambio, en otro repo).
- `tests/test-aislamiento.bats` (su inestabilidad se trata en el slug `aislamiento-inestable`).
- Verificación de firma (cosign/`checksums.bundle`) de la release de yq: el sha256 fijado en el repo ya ata el binario a lo revisado.

PLAN_LISTO
