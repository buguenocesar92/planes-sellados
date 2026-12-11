# Plan: pins-presentes (portafolio-backend): check-toolchain-pins mira solo los componentes presentes

Entidad: **Hefesto** (org `Hefesto-spa`), repo `Hefesto-spa/portafolio-backend`.
- Rama: `fix/pins-presentes`, creada desde `origin/develop`.
- Worktree: `/home/cesar/ai-worktrees/portafolio-backend-pins-presentes`.
- Base de sellado: `6ea8958c031d3b5d875d25090aa12818bc96d78c`.
- Rama destino del PR: `develop`.
- Modelo: hefesto-scaffold `795572af` («fix(ci): el check de versiones fijadas mira solo los componentes
  presentes»). El script de `origin/develop` del scaffold es el blob `d0e81625f7410d4b1730f4059099ce496a06723e` (igual en `795572af` y en
  `origin/develop`; los commits posteriores `9f252689` y `89803bda` solo tocan el `.test.sh`).

## Datos de cliente: no

## Diagnóstico (origin/develop 6ea8958c)

`Supply chain / Política de workflows` (`.github/workflows/supply-chain.yml:33-34`, paso
`run: tools/security/check-toolchain-pins.sh`) falla en el push a `main` del 4-dic 10:00 (run `47311771032`) y en
todas las PR del día a `develop` (`supply-chain.yml` no corre en push a `develop`, solo en `pull_request` a
main/develop y push a `main`). Los 9 incumplimientos literales del log:
```
FALLO: rust: no se pudo leer la versión (core-rs/rust-toolchain.toml=«», docker/base/kernel-build/Dockerfile=«»).
FALLO: go: no se pudo leer la versión (gateway-go/go.mod=«», docker/base/kernel-build/Dockerfile=«»).
FALLO: go: no se pudo leer la versión (gateway-go/go.mod=«», gateway-go/Dockerfile=«»).
FALLO: python: no se pudo leer la versión (data-py/pyproject.toml=«», docker/base/data-runtime/Dockerfile=«»).
FALLO: uv: no se pudo leer la versión (.github/workflows/data-py.yml=«», docker/base/data-runtime/Dockerfile=«»).
FALLO: wasm-bindgen: no se pudo leer la versión (Cargo.toml=«», core-wasm.yml=«»).
FALLO: wasm-bindgen: no se pudo leer la versión (Cargo.toml=«», build.sh=«»).
FALLO: uv: no se pudo leer la versión (.github/workflows/data-py.yml=«», .github/workflows/integracion-nucleo.yml=«»).
FALLO: wasm-bindgen: no se pudo leer la versión (Cargo.toml=«», integracion-nucleo.yml=«»).
9 incumplimiento(s) de versiones fijadas.
```
(más líneas `sed: can't read …: No such file or directory` por cada archivo ausente).

Causa: `tools/security/check-toolchain-pins.sh` es la copia del scaffold **anterior** a `795572af` (idéntica byte a
byte a `795572af^`). Sus líneas 30-58 llaman `igual` (:18-27) sobre cada par sin mirar si el componente existe, e
`igual` falla con un valor vacío. El repo no tiene `core-rs/`, `gateway-go/`, `data-py/`, `docker/base/` ni
`.github/workflows/{core-wasm,data-py,integracion-nucleo}.yml`.

`tools/security/check-toolchain-pins.test.sh` (copia vieja del scaffold) también falla en la base: su `copia()`
(:23-27) hace `cp --parents` de los archivos del núcleo (:11-20), que no existen (`cp: fallo al obtener los permisos de
'data-py'`). Ese `.test.sh` no corre en ningún workflow (solo `supply-chain.yml:34` nombra el script). El
`.test.sh` del scaffold de `origin/develop` tampoco sirve aquí: copia los archivos reales del núcleo del scaffold
(`añadir_archivo`, `copia`). Por eso la app recibe un `.test.sh` propio con componentes de juguete, que conserva
todas las aserciones del viejo (rust, go, python, uv ×2, wasm-bindgen ×2 y ubuntu-latest) y agrega las de componentes
presentes/ausentes.

Línea base comprobada por el arquitecto sobre `6ea8958c`: `check-toolchain-pins.sh` sale 1 (los 9 de arriba);
su `.test.sh` sale 1; el script del scaffold (`d0e81625f7410d4b1730f4059099ce496a06723e`) sobre el mismo árbol sale 0 con
«0 comparaciones, 0 de un solo lado, 9 omitidas».

Diferencias con el scaffold (justificadas):
- `check-toolchain-pins.sh`: **ninguna**, byte a byte (`git hash-object` = `d0e81625f7410d4b1730f4059099ce496a06723e`). Incluye el modo
  `--scaffold` y la detección por marcas (`generador/Operaciones/Exclusiones.php`, `presets/esquema.json`,
  `tests/Generador/ElGeneradorNoViajaNiContaminaTest.php`); la app no tiene esas marcas, así que corre en modo app.
  Mantenerlo idéntico deja la próxima sincronización del scaffold sin diff.
- `check-toolchain-pins.test.sh`: propio (ver arriba). `tests/Generador/CheckToolchainPinsTest.php` del scaffold
  prueba el generador y no aplica (la app no tiene `generador/` ni `tests/Generador/`); no se trae Pest nuevo, el
  framework de este script en la app es el `.test.sh` de bash.
- El chequeo de `ubuntu-latest` (script del scaffold :147-154) queda tal cual; el test lo cubre con workflows de
  juguete, sin depender del `runs-on` real de ningún workflow.

**Cruce con el carril `sin-xeon`** (otro arquitecto, `~/ai-worktrees/portafolio-backend-sin-xeon`, su Tarea 2 cambia
`check-toolchain-pins.test.sh:75-77`): este plan reescribe el archivo entero, así que el segundo PR que llegue a
`develop` tendrá conflicto en ese archivo. Resolución: quedarse con la versión de `pins-presentes` completa; su caso
`ubuntu-latest` no usa `core-rs.yml` ni el conmutador `RUNNER_CI` y no contiene «RUNNER_CI» ni «xeon».

## Patrones de diseño (Refactoring Guru)

**No.** Se copia un script ya corregido y se reescribe su test de shell; no hay diseño que amerite un patrón.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`), push, PR, tags, merge, `gh`, `git stash`, `reset`, `rebase`,
  `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`,
  `--no-verify` o cualquier forma de saltar hooks, `core.hooksPath`, `composer install|update|require`,
  `npm install|ci`, `carga-segura`, editar la skill y leer archivos de entorno.
- Solo se tocan `tools/security/check-toolchain-pins.sh` y `tools/security/check-toolchain-pins.test.sh`. Ambos
  conservan el modo `100755`.
- La única lectura fuera del worktree permitida es `git -C /home/cesar/Dev/personal/hefesto-scaffold show d0e81625f7410d4b1730f4059099ce496a06723e`
  (objeto local, sin red). No se edita nada en el scaffold.
- Mensajes de commit en español con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`; nunca se edita, recorta ni renombra a mano.
- Todo comando de verificación lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la
  misma línea.
- Sin `## Docker permitido`: el constructor no usa Docker.

## Tarea 1: el check de versiones fijadas omite los componentes ausentes

Archivos: `tools/security/check-toolchain-pins.test.sh` (se reemplaza entero) y `tools/security/check-toolchain-pins.sh`
(se reemplaza entero por el del scaffold).

### Test primero

`tools/security/check-toolchain-pins.test.sh` pasa a tener **exactamente** este contenido (su `git hash-object` debe dar
`ca31c54db001b28ae5573a8dce4815ebf899cb73`; si no da, el archivo no es el del plan):
```bash
#!/usr/bin/env bash
# Prueba de tools/security/check-toolchain-pins.sh en una app generada: el repo no
# trae el núcleo V6 (core-rs/, gateway-go/, data-py/, docker/base/ ni sus workflows),
# así que el chequeo omite lo ausente y sale 0; si un componente existe y no fija o
# separa su versión, falla. Los componentes se arman con archivos de juguete.
set -euo pipefail

repo="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
script="$repo/tools/security/check-toolchain-pins.sh"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT
ultima_salida=''

escribir() {
    local archivo="$1"
    shift
    mkdir -p "$(dirname "$tmp/repo/$archivo")"
    printf '%s\n' "$@" > "$tmp/repo/$archivo"
}

vacio() {
    rm -rf "$tmp/repo"
    mkdir -p "$tmp/repo"
}

# Las versiones de juguete coinciden entre sí; cada caso separa una a propósito.
nucleo_core_rs() {
    escribir core-rs/rust-toolchain.toml '[toolchain]' 'channel = "1.90.0"'
    escribir core-rs/crates/hefesto-wasm-bindings/Cargo.toml '[dependencies]' 'wasm-bindgen = "=0.2.100"'
    escribir core-rs/npm/core-wasm/scripts/build.sh '#!/usr/bin/env bash' 'WASM_BINDGEN_VERSION="0.2.100"'
}

nucleo_kernel_build() {
    escribir docker/base/kernel-build/Dockerfile \
        "FROM rust:${1:-1.90.0}-bookworm@sha256:0000000000000000000000000000000000000000000000000000000000000000" \
        'COPY --from=golang:1.25.1-bookworm@sha256:0000000000000000000000000000000000000000000000000000000000000000 /usr/local/go /usr/local/go'
}

nucleo_completo() {
    vacio
    nucleo_core_rs
    nucleo_kernel_build
    escribir gateway-go/go.mod 'module example.com/gateway' 'go 1.25.1'
    escribir gateway-go/Dockerfile 'FROM golang:1.25.1@sha256:0000000000000000000000000000000000000000000000000000000000000000 AS builder'
    escribir data-py/pyproject.toml '[project]' 'requires-python = ">=3.12,<3.13"'
    escribir docker/base/data-runtime/Dockerfile \
        'FROM python:3.12-slim-bookworm@sha256:0000000000000000000000000000000000000000000000000000000000000000' \
        'COPY --from=ghcr.io/astral-sh/uv:0.8.0@sha256:0000000000000000000000000000000000000000000000000000000000000000 /uv /bin/uv'
    escribir .github/workflows/data-py.yml 'jobs:' '  test:' '    runs-on: ubuntu-24.04' '    steps:' \
        '      - uses: astral-sh/setup-uv@0000000000000000000000000000000000000000' '        with:' '          version: "0.8.0"'
    escribir .github/workflows/core-wasm.yml 'jobs:' '  build:' '    runs-on: ubuntu-24.04' '    steps:' \
        '      - name: wasm-bindgen' '        run: cargo install --locked --version 0.2.100 wasm-bindgen-cli'
    escribir .github/workflows/integracion-nucleo.yml 'jobs:' '  e2e:' '    runs-on: ubuntu-24.04' '    steps:' \
        '      - uses: astral-sh/setup-uv@0000000000000000000000000000000000000000' '        with:' '          version: "0.8.0"' \
        '      - name: wasm-bindgen' '        run: cargo install --locked --version 0.2.100 wasm-bindgen-cli'
}

esperar_linea() {
    local texto="$1"
    if ! printf '%s\n' "$ultima_salida" | grep -qxF -- "$texto"; then
        printf 'FALLO: la salida no contiene la línea exacta «%s»:\n%s\n' "$texto" "$ultima_salida" >&2
        exit 1
    fi
}

# Ejecuta el script sobre $1 (directorio); $2 = salida esperada, $3 = texto esperado
# y el resto son opciones del script.
esperar_en() {
    local dir="$1" esperado="$2" texto="$3" salida estado=0
    shift 3
    salida="$(bash "$script" "$@" "$dir" 2>&1)" || estado=$?
    ultima_salida="$salida"
    if [[ "$estado" -ne "$esperado" ]]; then
        printf 'FALLO: se esperaba salida %s y fue %s.\n%s\n' "$esperado" "$estado" "$salida" >&2
        exit 1
    fi
    if [[ "$salida" == *'sed:'* || "$salida" == *'No such file'* ]]; then
        printf 'FALLO: la salida contiene ruido de archivo ausente:\n%s\n' "$salida" >&2
        exit 1
    fi
    if [[ -n "$texto" && "$salida" != *"$texto"* ]]; then
        printf 'FALLO: la salida no menciona «%s»:\n%s\n' "$texto" "$salida" >&2
        exit 1
    fi
}

esperar() {
    local esperado="$1" texto="$2"
    shift 2
    esperar_en "$tmp/repo" "$esperado" "$texto" "$@"
}

ausentes_todos='Componentes ausentes: .github/workflows/core-wasm.yml, .github/workflows/data-py.yml, .github/workflows/integracion-nucleo.yml, core-rs, data-py, docker/base/data-runtime, docker/base/kernel-build, gateway-go'

# 0. El script se ejecuta tal cual lo llama el CI (bit ejecutable).
[[ -x "$script" ]] || { printf 'FALLO: check-toolchain-pins.sh no es ejecutable en el repo\n' >&2; exit 1; }

# 1. La propia app, sin núcleo: sale 0 y omite los 9 pares.
esperar_en "$repo" 0 'Versiones fijadas coherentes'
esperar_linea 'Versiones fijadas coherentes: Rust, Go, Python, uv, wasm-bindgen y runner (0 comparaciones, 0 de un solo lado, 9 omitidas).'
esperar_linea "$ausentes_todos"

# 2. Invocación de producción, sin argumentos, desde la raíz del repo Git.
estado=0
salida="$(cd "$repo" && tools/security/check-toolchain-pins.sh 2>&1)" || estado=$?
[[ "$estado" -eq 0 && "$salida" == *'9 omitidas'* ]] || {
    printf 'FALLO: la invocación sin argumentos salió %s:\n%s\n' "$estado" "$salida" >&2
    exit 1
}

# 3. Un repo sin marcas del scaffold no entra en modo scaffold; con --scaffold sí exige el núcleo.
esperar_en "$repo" 1 'componente ausente en el scaffold: core-rs' --scaffold

# 4. Núcleo completo y coherente: compara los 9 pares y sale 0.
nucleo_completo
esperar 0 '9 comparaciones, 0 de un solo lado, 0 omitidas'
if [[ "$ultima_salida" == *'Componentes ausentes'* ]]; then
    printf 'FALLO: con el núcleo completo no debe listar ausentes:\n%s\n' "$ultima_salida" >&2
    exit 1
fi

# 5. Cada versión separada a propósito en el núcleo completo falla con su motivo.
nucleo_completo
sed -i -E 's/^channel = "[0-9.]+"/channel = "1.0.1"/' "$tmp/repo/core-rs/rust-toolchain.toml"
esperar 1 'FALLO: rust:'

nucleo_completo
sed -i -E 's/^go [0-9.]+$/go 1.0.1/' "$tmp/repo/gateway-go/go.mod"
esperar 1 'FALLO: go:'

nucleo_completo
sed -i -E 's/^FROM golang:[0-9.]+@/FROM golang:1.0.1@/' "$tmp/repo/gateway-go/Dockerfile"
esperar 1 'FALLO: go:'

nucleo_completo
sed -i -E 's/^requires-python = ">=3\.12/requires-python = ">=3.11/' "$tmp/repo/data-py/pyproject.toml"
esperar 1 'FALLO: python:'

nucleo_completo
sed -i -E 's/^( +version: ")[0-9.]+"/\10.0.1"/' "$tmp/repo/.github/workflows/data-py.yml"
esperar 1 'FALLO: uv:'

nucleo_completo
sed -i -E 's/^( +version: ")[0-9.]+"/\10.0.1"/' "$tmp/repo/.github/workflows/integracion-nucleo.yml"
esperar 1 'FALLO: uv:'

nucleo_completo
sed -i -E 's/^WASM_BINDGEN_VERSION="[0-9.]+"/WASM_BINDGEN_VERSION="0.0.1"/' "$tmp/repo/core-rs/npm/core-wasm/scripts/build.sh"
esperar 1 'FALLO: wasm-bindgen:'

nucleo_completo
sed -i -E 's/^( +run: cargo install --locked --version )[0-9.]+( wasm-bindgen-cli)$/\10.0.1\2/' "$tmp/repo/.github/workflows/core-wasm.yml"
esperar 1 'FALLO: wasm-bindgen:'

nucleo_completo
sed -i -E 's/^( +run: cargo install --locked --version )[0-9.]+( wasm-bindgen-cli)$/\10.0.1\2/' "$tmp/repo/.github/workflows/integracion-nucleo.yml"
esperar 1 'FALLO: wasm-bindgen:'

# 6. Repo con core-rs/ y su imagen kernel-build, y una versión de Rust que no coincide: falla.
vacio
nucleo_core_rs
nucleo_kernel_build 1.89.0
esperar 1 '1 incumplimiento(s) de versiones fijadas.'
esperar_linea 'FALLO: rust: core-rs/rust-toolchain.toml fija 1.90.0 pero docker/base/kernel-build/Dockerfile fija 1.89.0.'

# 6b. El mismo repo con la versión que coincide pasa (control del caso 6).
vacio
nucleo_core_rs
nucleo_kernel_build 1.90.0
esperar 0 'Versiones fijadas coherentes'

# 7. core-rs/ presente sin su pareja y sin versión legible: falla cerrado.
vacio
nucleo_core_rs
sed -i -E 's/^channel = .*/# sin versión/' "$tmp/repo/core-rs/rust-toolchain.toml"
esperar 1 'no fija versión'
esperar_linea 'FALLO: rust: core-rs/rust-toolchain.toml no fija versión (componente presente).'

vacio
mkdir -p "$tmp/repo/core-rs"
esperar 1 'FALLO: rust: core-rs/rust-toolchain.toml no fija versión (componente presente).'

# 8. ubuntu-latest sigue prohibido en cualquier workflow, fijo o al final de una expresión.
vacio
cp -a "$repo/.github" "$tmp/repo/.github"
escribir .github/workflows/zz-prueba.yml 'jobs:' '  j:' '    runs-on: ubuntu-latest'
esperar 1 'FALLO: .github/workflows/zz-prueba.yml usa ubuntu-latest; fija una versión (ubuntu-24.04).'

vacio
escribir .github/workflows/zz-prueba.yml 'jobs:' '  j:' "    runs-on: \${{ github.event_name == 'push' && 'ubuntu-24.04' || 'ubuntu-latest' }}"
esperar 1 'usa ubuntu-latest'

printf '%s\n' 'CHECK_TOOLCHAIN_PINS_TEST_OK'
```
Cómo escribirlo sin errores de transcripción: copiar el bloque de arriba tal cual (sin las líneas de las cercas) y
comprobar el hash antes del Rojo. Cubre: (a) la propia app sale 0 con «0 comparaciones, 0 de un solo lado, 9
omitidas», sin ruido `sed:`/`No such file`, también invocada sin argumentos como en el CI (casos 1-2); (b) un repo
temporal con `core-rs/` y `docker/base/kernel-build/` con Rust 1.90.0 frente a 1.89.0 falla con la línea exacta
(caso 6, con su control 6b); además el núcleo completo coherente pasa con 9 comparaciones (4), cada versión separada
falla (5, las 9 mutaciones del test viejo más `gateway-go/Dockerfile`), un componente presente sin versión falla
cerrado (7), `--scaffold` exige el núcleo (3), `ubuntu-latest` sigue prohibido (8) y el script es ejecutable (0).

### Rojo (con el test nuevo y el script todavía viejo; falla por la aserción del caso 1)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" pins-presentes 1 --rojo 'test "$(git hash-object tools/security/check-toolchain-pins.test.sh)" = ca31c54db001b28ae5573a8dce4815ebf899cb73 || exit 0; o="$(bash tools/security/check-toolchain-pins.test.sh 2>&1)"; r=$?; printf "%s\n" "$o"; test "$r" -eq 0 || ! printf "%s" "$o" | grep -qF "FALLO: se esperaba salida 0 y fue 1."'`

(El comando sale 1 solo si el test es el del plan y falló por la aserción «se esperaba salida 0 y fue 1»; con
`--rojo`, verificar.sh lo registra como rojo válido. Ensayado por el arquitecto: así falla sobre la base.)

### Implementación

`tools/security/check-toolchain-pins.sh` se reemplaza entero por el del scaffold, sin tocar una línea:

`git -C /home/cesar/Dev/personal/hefesto-scaffold show d0e81625f7410d4b1730f4059099ce496a06723e > tools/security/check-toolchain-pins.sh`

Cambios resultantes respecto de la base (solo como referencia; manda el blob): `igual` (:18-27 viejo) se mantiene y
se agregan `presente`, `no_fija_version` y `comparar`; las llamadas `igual …` de :30-58 pasan a `comparar …` con el
componente de cada lado; `valor` devuelve vacío sin llamar a `sed` si el archivo no existe; el bucle de
`ubuntu-latest` (:60-65 viejo) queda igual dentro de un `if [[ -d "$root/.github/workflows" ]]`; el resumen final
informa comparaciones, de un solo lado y omitidas, y lista los componentes ausentes.

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" pins-presentes 1 'test "$(git hash-object tools/security/check-toolchain-pins.sh)" = d0e81625f7410d4b1730f4059099ce496a06723e && test "$(git hash-object tools/security/check-toolchain-pins.test.sh)" = ca31c54db001b28ae5573a8dce4815ebf899cb73 && test -x tools/security/check-toolchain-pins.sh && test -x tools/security/check-toolchain-pins.test.sh && bash tools/security/check-toolchain-pins.test.sh && tools/security/check-toolchain-pins.sh && shellcheck tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh'`

### Commit (una sola invocación de shell, literal)

`m="$(mktemp)" && printf '%s\n\n%s\n' "fix(ci): el check de versiones fijadas mira solo los componentes presentes" "La app no trae el núcleo V6 (core-rs, gateway-go, data-py, docker/base ni sus workflows) y la copia vieja del script exigía sus versiones: Supply chain fallaba con 9 incumplimientos. Se trae el script corregido de hefesto-scaffold (795572af) sin cambios, y el test pasa a usar componentes de juguete porque el del scaffold copia los archivos reales del núcleo." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit, código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" pins-presentes 1 'test "$(git rev-list --count 6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "fix(ci): el check de versiones fijadas mira solo los componentes presentes" && test "$(git diff --name-only 6ea8958c031d3b5d875d25090aa12818bc96d78c HEAD | sort | tr "\n" " ")" = "tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh " && test "$(git ls-tree HEAD tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh | cut -d" " -f1 | sort -u)" = 100755 && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el arquitecto principal, no el constructor; ningún comando usa Docker)

Cada `<cmd>` envuelto así, de a uno y en orden:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" pins-presentes final '<cmd>'` → código 0.
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `bash tools/security/check-toolchain-pins.test.sh && tools/security/check-toolchain-pins.sh`
3. `shellcheck tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh`
4. `~/bin/carga-segura portafolio-pins-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura portafolio-pins-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD" .`
7. `git merge-base --is-ancestor 6ea8958c031d3b5d875d25090aa12818bc96d78c HEAD && test "$(git rev-list --count 6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD)" = 1 && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD | grep -ciE "co-authored|claude|anthropic|generated with|no-verify")" = 0`

Ensayados por el arquitecto sobre la base con los dos archivos ya cambiados (worktree de ensayo): 1-6 en 0.

Remoto, literal, tras empujar `fix/pins-presentes` y abrir el PR a `develop` (lo hace quien tenga esa autorización,
no el constructor):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" pins-presentes final 'bash $S/ci-github.sh --repo Hefesto-spa/portafolio-backend'`

Salida esperada: `Supply chain / Política de workflows` en verde. Si sale distinta de 0, se acepta solo si los únicos
jobs rojos son los que ya fallan en la base por otra causa (`CI / Pint + Pest` en «composer audit» y `CI / Trivy` por
CVE-2026-142610 en `laravel/framework` 13.42.0, que arregla `chore/deps-laravel-13-45`) y ninguno nuevo.

## Fuera de alcance

- `.github/workflows/*` (incluido el `runs-on` y el conmutador `RUNNER_CI` de `supply-chain.yml`): es el carril
  `sin-xeon`. Nada de «CI listo» ni cambios de runner en este plan.
- `tools/security/check-workflow-policy.sh` y cualquier otro script de `tools/`.
- Traer `tests/Generador/CheckToolchainPinsTest.php` del scaffold o crear Pest nuevo.
- Los fallos de `composer audit` y Trivy (CVE-2026-142610).
- hefesto-cotizador: ya corregido en su `develop` por su PR #20 (commits `dfab912`, `0ff2f9b`, `9c4ef7e`).
- Documentación (`docs/`, `README*`), `CHANGELOG.md`, `.githooks/`, `.superpowers/`.
- Cualquier otra cosa.

## Respuesta a la crítica de Codex

Sin crítica: Codex sin cuota (rc=1, «You've hit your usage limit … try again at 3:49 PM», literal en
`critica-codex-20261204.md`). Por regla del carril no se usa otra casa. Compensación: el arquitecto ensayó en un
worktree desacoplado sobre la base el Rojo (sale 1 por la aserción), la implementación, el Verde, el commit literal,
el Alcance y la verificación final 1-7 (todos en 0).

PLAN_LISTO
