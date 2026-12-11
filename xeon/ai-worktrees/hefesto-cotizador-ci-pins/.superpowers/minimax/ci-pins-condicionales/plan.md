# Plan: ci-pins-condicionales (hefesto-cotizador)

Repositorio `buguenocesar92/hefesto-cotizador` (Hefesto, cuenta personal). Worktree
`~/ai-worktrees/hefesto-cotizador-ci-pins`, rama `bugfix/claude-ci-pins-condicionales` desde
`origin/develop` (`c854948`). PR hacia `develop`.

> No es zona sensible por ruta: solo se tocan `tools/security/check-toolchain-pins.sh` y su test.
> No se toca ningún workflow.
> Justificación para la revisión de aislamiento: el diff contiene la palabra `docker` solo como
> ruta de archivo vigilado (`docker/base/kernel-build/Dockerfile`, `docker/base/data-runtime/Dockerfile`,
> pieza `docker-base`). Es texto que el script lee con `sed`; el constructor no ejecuta `docker`.

## Objetivo

El job «Política de workflows», paso «Verificar versiones fijadas del núcleo»
(`.github/workflows/supply-chain.yml:31-32`), falla en todos los PR (el último CI de `develop`,
run 45000245434 del 22-nov, también) porque `tools/security/check-toolchain-pins.sh` compara
versiones de piezas del núcleo V6 que este repo no tiene. Cada comparación debe hacerse solo si
están todas sus piezas; si falta una, se omite con un `AVISO` y no falla. Si la pieza está y la
versión es ilegible, sigue fallando. La regla de `ubuntu-latest` se exige siempre.

## Diagnóstico

- Log de referencia (`gh run view -R buguenocesar92/hefesto-cotizador --job 143252961740 --log-failed`,
  PR #19): 9 líneas `FALLO: <rust|go|python|uv|wasm-bindgen>: no se pudo leer la versión (...=«», ...=«»)`
  y salida 1.
- `tools/security/check-toolchain-pins.sh:28-58` (en `origin/develop`) lee sin condición
  `core-rs/rust-toolchain.toml`, `core-rs/crates/hefesto-wasm-bindings/Cargo.toml`,
  `core-rs/npm/core-wasm/scripts/build.sh`, `gateway-go/go.mod`, `gateway-go/Dockerfile`,
  `data-py/pyproject.toml`, `docker/base/kernel-build/Dockerfile`, `docker/base/data-runtime/Dockerfile`,
  `.github/workflows/data-py.yml`, `.github/workflows/core-wasm.yml` y
  `.github/workflows/integracion-nucleo.yml`. Ninguno existe en el cotizador.
- `tools/security/check-toolchain-pins.sh:19-21` (`igual`): un valor vacío es `FALLO` siempre.
  Hay que distinguir «pieza ausente» (omitir) de «pieza presente con pin ilegible» (fallar).
- `tools/security/check-toolchain-pins.test.sh:11-27` copia esos archivos del checkout con
  `cp --parents`: en este repo el propio test falla antes de probar nada. Hay que reescribirlo con
  repos de juguete.
- **Origen: hefesto-scaffold.** `tools/security/check-toolchain-pins.sh` es idéntico byte a byte al
  de `hefesto-scaffold` `origin/develop` (el test difiere solo en las líneas 75-77 del scaffold). El
  generador excluye las piezas en `generador/Operaciones/Exclusiones.php:109-111` (`/core-rs`,
  `/gateway-go`, `/data-py`), `:122-128` (workflows del núcleo e `integracion-nucleo.yml`) y `:144`
  (`/docker/base`), pero **no** excluye `tools/security/check-toolchain-pins.sh` ni el paso
  `.github/workflows/supply-chain.yml:31-34` del scaffold que lo invoca. Todo proyecto generado sin
  los tres presets del núcleo nace con este check en rojo. El arreglo de fondo va en el scaffold
  (fuera de este plan).
- Piezas y comparaciones (el script nuevo):

  | Comparación | Piezas que exige |
  |---|---|
  | rust: rust-toolchain.toml / kernel-build | core-rs, docker-base |
  | go: go.mod / kernel-build | gateway-go, docker-base |
  | go: go.mod / gateway-go/Dockerfile | gateway-go |
  | python: pyproject / data-runtime | data-py, docker-base |
  | uv: data-py.yml / data-runtime | data-py, docker-base |
  | wasm-bindgen: Cargo.toml / core-wasm.yml | core-rs |
  | wasm-bindgen: Cargo.toml / build.sh | core-rs |
  | uv: data-py.yml / integracion-nucleo.yml | data-py, integracion-nucleo |
  | wasm-bindgen: Cargo.toml / integracion-nucleo.yml | core-rs, integracion-nucleo |

  Presencia: `core-rs/`, `gateway-go/`, `data-py/`, `docker/base/` (directorios) y
  `.github/workflows/integracion-nucleo.yml` (archivo). Un workflow que viaja con su preset
  (`core-wasm.yml`, `data-py.yml`) cuenta como parte de la pieza: si la pieza está y el workflow
  falta, la versión es ilegible y falla.
- Comprobado antes de escribir el plan (prototipo fuera del repo, comandos livianos): el test de
  abajo sale 1 con el script actual (`la salida no menciona «9 comparación(es) hecha(s), 0 omitida(s)»`)
  y `CHECK_TOOLCHAIN_PINS_TEST_OK` con el script nuevo; el script nuevo sobre los workflows de
  `origin/develop` sale 0 con 9 `AVISO`; sobre los archivos reales del núcleo de hefesto-scaffold
  `origin/develop` sale 0 con «9 comparación(es) hecha(s), 0 omitida(s)»; `shellcheck` limpio.

**Trabajo previo que el coordinador debe conocer (no lo decide el constructor):** el PR #12
(`bugfix/toolchain-pins-sin-nucleo`, 23-nov, abierto) ya hace esto mismo, y el PR #18
(`feature/dev45-quitar-toolchain-pins`, 1-dic, abierto) borra el script y su paso. Este plan los
duplica; si se elige uno de esos, este carril se cierra sin construir.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Razón: es un arreglo de causa en un guion de
  ~130 líneas: una guarda `requiere <piezas>` delante de cada comparación existente. No hay un
  segundo comportamiento intercambiable ni acoplamiento probado; un Strategy o un Chain of
  Responsibility por comparación sería indirección sin beneficio (patternitis).

## Tarea 1: comparaciones condicionadas a las piezas presentes

Archivos: `tools/security/check-toolchain-pins.test.sh` (reemplazo completo) y
`tools/security/check-toolchain-pins.sh` (reemplazo completo). Ningún otro archivo.

Pasos (TDD):

1. Reemplazar `tools/security/check-toolchain-pins.test.sh` con este contenido exacto (test de
   aceptación):

```bash
#!/usr/bin/env bash
# Prueba de tools/security/check-toolchain-pins.sh sobre repositorios de juguete
# (el cotizador no trae core-rs/, gateway-go/, data-py/ ni docker/base/):
# - núcleo completo y coherente: pasa; cada versión separada a propósito: falla;
# - sin núcleo: pasa con AVISO (las comparaciones se omiten), y ubuntu-latest
#   sigue fallando;
# - una sola pieza: se compara lo que se puede; si la pieza está y su versión es
#   ilegible, falla.
set -euo pipefail

repo="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
script="$repo/tools/security/check-toolchain-pins.sh"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT
r="$tmp/repo"

# $1 = ruta relativa dentro del repo de juguete; el resto, las líneas.
escribir() {
    local archivo="$r/$1"
    shift
    mkdir -p "$(dirname "$archivo")"
    printf '%s\n' "$@" > "$archivo"
}

base() {
    rm -rf "$r"
    escribir .github/workflows/ci.yml 'on: push' 'jobs:' '  t:' '    runs-on: ubuntu-24.04' '    steps:' '      - run: "true"'
}
pieza_core_rs() {
    escribir core-rs/rust-toolchain.toml '[toolchain]' 'channel = "1.90.0"'
    escribir core-rs/crates/hefesto-wasm-bindings/Cargo.toml '[dependencies]' 'wasm-bindgen = "=0.2.100"'
    escribir core-rs/npm/core-wasm/scripts/build.sh '#!/usr/bin/env bash' 'WASM_BINDGEN_VERSION="0.2.100"'
    escribir .github/workflows/core-wasm.yml 'jobs:' '  w:' '    runs-on: ubuntu-24.04' '    steps:' '      - name: wasm-bindgen' '        run: cargo install --locked --version 0.2.100 wasm-bindgen-cli'
}
pieza_gateway_go() {
    escribir gateway-go/go.mod 'module example.com/gw' '' 'go 1.25.1'
    escribir gateway-go/Dockerfile 'FROM golang:1.25.1@sha256:0000 AS builder' 'FROM scratch'
}
pieza_data_py() {
    escribir data-py/pyproject.toml '[project]' 'requires-python = ">=3.12,<3.13"'
    escribir .github/workflows/data-py.yml 'jobs:' '  d:' '    runs-on: ubuntu-24.04' '    steps:' '      - uses: astral-sh/setup-uv@0000000000000000000000000000000000000000' '        with:' '          version: "0.13.8"'
}
pieza_docker_base() {
    escribir docker/base/kernel-build/Dockerfile 'FROM rust:1.90.0-bookworm@sha256:1111' 'COPY --from=golang:1.25.1-bookworm@sha256:2222 /usr/local/go /usr/local/go'
    escribir docker/base/data-runtime/Dockerfile 'FROM python:3.12-slim-bookworm@sha256:3333' 'COPY --from=ghcr.io/astral-sh/uv:0.13.8@sha256:4444 /uv /bin/uv'
}
pieza_integracion() {
    escribir .github/workflows/integracion-nucleo.yml 'jobs:' '  e:' '    runs-on: ubuntu-24.04' '    steps:' '      - uses: astral-sh/setup-uv@0000000000000000000000000000000000000000' '        with:' '          version: "0.13.8"' '      - name: wasm-bindgen' '        run: cargo install --locked --version 0.2.100 wasm-bindgen-cli'
}
nucleo_completo() {
    base
    pieza_core_rs
    pieza_gateway_go
    pieza_data_py
    pieza_docker_base
    pieza_integracion
}

# $1 = salida esperada, $2 = texto que debe aparecer, $3 (opcional) = texto que
# NO debe aparecer, $4 (opcional) = raíz a revisar (por omisión, el repo de juguete).
esperar() {
    local esperado="$1" texto="$2" prohibido="${3:-}" raiz="${4:-$r}" salida estado=0
    salida="$(bash "$script" "$raiz" 2>&1)" || estado=$?
    if [[ "$estado" -ne "$esperado" ]]; then
        printf 'FALLO: se esperaba salida %s y fue %s.\n%s\n' "$esperado" "$estado" "$salida" >&2
        exit 1
    fi
    if [[ -n "$texto" && "$salida" != *"$texto"* ]]; then
        printf 'FALLO: la salida no menciona «%s»:\n%s\n' "$texto" "$salida" >&2
        exit 1
    fi
    if [[ -n "$prohibido" && "$salida" == *"$prohibido"* ]]; then
        printf 'FALLO: la salida no debía mencionar «%s»:\n%s\n' "$prohibido" "$salida" >&2
        exit 1
    fi
}

# Núcleo completo y coherente: se hacen las 9 comparaciones, ninguna se omite.
nucleo_completo
esperar 0 '9 comparación(es) hecha(s), 0 omitida(s)' 'AVISO'

# Cada versión separada a propósito falla con su motivo.
nucleo_completo
sed -i -E 's/^channel = "[0-9.]+"/channel = "1.0.1"/' "$r/core-rs/rust-toolchain.toml"
esperar 1 'FALLO: rust:'

nucleo_completo
sed -i -E 's/^go [0-9.]+$/go 1.0.1/' "$r/gateway-go/go.mod"
esperar 1 'FALLO: go:'

nucleo_completo
sed -i -E 's/^requires-python = ">=3\.12/requires-python = ">=3.11/' "$r/data-py/pyproject.toml"
esperar 1 'FALLO: python:'

nucleo_completo
sed -i -E 's/^( +version: ")[0-9.]+"/\10.0.1"/' "$r/.github/workflows/data-py.yml"
esperar 1 'FALLO: uv:'

nucleo_completo
sed -i -E 's/^WASM_BINDGEN_VERSION="[0-9.]+"/WASM_BINDGEN_VERSION="0.0.1"/' "$r/core-rs/npm/core-wasm/scripts/build.sh"
esperar 1 'FALLO: wasm-bindgen:'

nucleo_completo
sed -i -E 's/^( +version: ")[0-9.]+"/\10.0.1"/' "$r/.github/workflows/integracion-nucleo.yml"
esperar 1 'FALLO: uv:'

nucleo_completo
sed -i -E 's/^( +run: cargo install --locked --version )[0-9.]+( wasm-bindgen-cli)$/\10.0.1\2/' "$r/.github/workflows/integracion-nucleo.yml"
esperar 1 'FALLO: wasm-bindgen:'

nucleo_completo
sed -i -E 's/^( +runs-on: )ubuntu-24\.04$/\1ubuntu-latest/' "$r/.github/workflows/core-wasm.yml"
esperar 1 'ubuntu-latest'

# Sin núcleo (el caso del cotizador): todo se omite con AVISO y sale 0.
base
esperar 0 'AVISO: el repositorio no tiene piezas del núcleo V6' 'FALLO'

# Sin núcleo, el runner fijado se sigue exigiendo.
base
sed -i -E 's/^( +runs-on: )ubuntu-24\.04$/\1ubuntu-latest/' "$r/.github/workflows/ci.yml"
esperar 1 'ubuntu-latest'

# Núcleo de un proyecto generado con los tres presets (sin docker/base ni la
# prueba de punta a punta, que nunca viajan): se compara lo que hay.
base
pieza_core_rs
pieza_gateway_go
pieza_data_py
esperar 0 '3 comparación(es) hecha(s), 6 omitida(s)' 'FALLO'

# Solo gateway-go, coherente: pasa y avisa lo omitido.
base
pieza_gateway_go
esperar 0 'AVISO: rust (rust-toolchain.toml / kernel-build): se omite, el repositorio no tiene core-rs docker-base.' 'FALLO'

# Solo gateway-go con el pin del Dockerfile separado: falla.
base
pieza_gateway_go
sed -i -E 's/^FROM golang:[0-9.]+@/FROM golang:1.0.1@/' "$r/gateway-go/Dockerfile"
esperar 1 'FALLO: go: gateway-go/go.mod fija 1.25.1 pero gateway-go/Dockerfile fija 1.0.1.'

# La pieza está pero le falta un archivo: la versión es ilegible y falla.
base
pieza_gateway_go
rm "$r/gateway-go/Dockerfile"
esperar 1 'FALLO: go: no se pudo leer la versión'

# La pieza está pero la línea del pin cambió de forma: ilegible, falla.
base
pieza_core_rs
sed -i -E 's/^WASM_BINDGEN_VERSION=.*/# sin versión/' "$r/core-rs/npm/core-wasm/scripts/build.sh"
esperar 1 'FALLO: wasm-bindgen: no se pudo leer la versión'

# El repositorio real (sin núcleo) pasa.
esperar 0 'AVISO' 'FALLO' "$repo"

printf '%s\n' 'CHECK_TOOLCHAIN_PINS_TEST_OK'
```

2. **Rojo** (script viejo; debe salir distinto de 0):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-pins-condicionales 1 --rojo 'bash tools/security/check-toolchain-pins.test.sh'
```

3. Reemplazar `tools/security/check-toolchain-pins.sh` con este contenido exacto (conserva el
   modo ejecutable `100755`):

```bash
#!/usr/bin/env bash
# Las versiones del núcleo V6 se fijan en varios sitios (rust-toolchain.toml,
# go.mod, pyproject, workflows, imágenes base). Este script falla si dos sitios
# que deben coincidir se separan.
#
# Un proyecto generado desde hefesto-scaffold lleva solo las piezas de los
# presets que eligió (core-rs/, gateway-go/, data-py/) y nunca docker/base/ ni
# integracion-nucleo.yml (generador/Operaciones/Exclusiones.php del scaffold).
# Cada comparación se hace solo si están TODAS sus piezas; si falta una, se
# omite con un AVISO. Si las piezas están y una versión no se puede leer, sigue
# siendo FALLO: eso es un pin roto, no una pieza ausente.
set -euo pipefail

root="${1:-$(git rev-parse --show-toplevel)}"
failures=0
comparadas=0
omitidas=0

# La pieza está en el repositorio.
presente() {
    case "$1" in
        core-rs) [[ -d "$root/core-rs" ]] ;;
        gateway-go) [[ -d "$root/gateway-go" ]] ;;
        data-py) [[ -d "$root/data-py" ]] ;;
        docker-base) [[ -d "$root/docker/base" ]] ;;
        integracion-nucleo) [[ -f "$root/.github/workflows/integracion-nucleo.yml" ]] ;;
        *)
            printf 'FALLO: pieza desconocida «%s».\n' "$1" >&2
            exit 2
            ;;
    esac
}

# $1 = nombre de la comparación; el resto, las piezas que necesita. Devuelve 0
# si están todas; si falta alguna, imprime el AVISO y devuelve 1.
requiere() {
    local nombre="$1" pieza
    local -a faltan=()
    shift
    for pieza in "$@"; do
        presente "$pieza" || faltan+=("$pieza")
    done
    if ((${#faltan[@]} > 0)); then
        printf 'AVISO: %s: se omite, el repositorio no tiene %s.\n' "$nombre" "${faltan[*]}"
        omitidas=$((omitidas + 1))
        return 1
    fi
    comparadas=$((comparadas + 1))
}

# primera coincidencia del grupo 1 de una expresión regular extendida en un
# archivo; vacío si el archivo no existe (lo reporta igual() como FALLO).
valor() {
    local archivo="$1" patron="$2"
    [[ -f "$root/$archivo" ]] || return 0
    sed -nE "s#${patron}#\1#p" "$root/$archivo" | head -n 1
}

igual() {
    local nombre="$1" a="$2" origen_a="$3" b="$4" origen_b="$5"
    if [[ -z "$a" || -z "$b" ]]; then
        printf 'FALLO: %s: no se pudo leer la versión (%s=«%s», %s=«%s»).\n' "$nombre" "$origen_a" "$a" "$origen_b" "$b" >&2
        failures=$((failures + 1))
    elif [[ "$a" != "$b" ]]; then
        printf 'FALLO: %s: %s fija %s pero %s fija %s.\n' "$nombre" "$origen_a" "$a" "$origen_b" "$b" >&2
        failures=$((failures + 1))
    fi
}

rust_toolchain() { valor core-rs/rust-toolchain.toml '^channel = "([0-9.]+)"$'; }
rust_imagen() { valor docker/base/kernel-build/Dockerfile '^FROM rust:([0-9.]+)-bookworm@.*$'; }
go_mod() { valor gateway-go/go.mod '^go ([0-9.]+)$'; }
go_imagen() { valor docker/base/kernel-build/Dockerfile '^COPY --from=golang:([0-9.]+)-bookworm@.*$'; }
go_gateway() { valor gateway-go/Dockerfile '^FROM golang:([0-9.]+)@.* AS builder$'; }
py_proyecto() { valor data-py/pyproject.toml '^requires-python = ">=([0-9]+\.[0-9]+),<.*"$'; }
py_imagen() { valor docker/base/data-runtime/Dockerfile '^FROM python:([0-9]+\.[0-9]+)-slim-bookworm@.*$'; }
uv_workflow() { valor .github/workflows/data-py.yml '^ +version: "([0-9.]+)"$'; }
uv_imagen() { valor docker/base/data-runtime/Dockerfile '^COPY --from=ghcr\.io/astral-sh/uv:([0-9.]+)@.*$'; }
uv_integracion() { valor .github/workflows/integracion-nucleo.yml '^ +version: "([0-9.]+)"$'; }
wb_crate() { valor core-rs/crates/hefesto-wasm-bindings/Cargo.toml '^wasm-bindgen = "=([0-9.]+)"$'; }
wb_workflow() { valor .github/workflows/core-wasm.yml '^ +run: cargo install --locked --version ([0-9.]+) wasm-bindgen-cli$'; }
wb_build() { valor core-rs/npm/core-wasm/scripts/build.sh '^WASM_BINDGEN_VERSION="([0-9.]+)"$'; }
wb_integracion() { valor .github/workflows/integracion-nucleo.yml '^ +run: cargo install --locked --version ([0-9.]+) wasm-bindgen-cli$'; }

if requiere 'rust (rust-toolchain.toml / kernel-build)' core-rs docker-base; then
    igual rust "$(rust_toolchain)" core-rs/rust-toolchain.toml "$(rust_imagen)" docker/base/kernel-build/Dockerfile
fi
if requiere 'go (go.mod / kernel-build)' gateway-go docker-base; then
    igual go "$(go_mod)" gateway-go/go.mod "$(go_imagen)" docker/base/kernel-build/Dockerfile
fi
if requiere 'go (go.mod / gateway-go/Dockerfile)' gateway-go; then
    igual go "$(go_mod)" gateway-go/go.mod "$(go_gateway)" gateway-go/Dockerfile
fi
if requiere 'python (pyproject / data-runtime)' data-py docker-base; then
    igual python "$(py_proyecto)" data-py/pyproject.toml "$(py_imagen)" docker/base/data-runtime/Dockerfile
fi
if requiere 'uv (data-py.yml / data-runtime)' data-py docker-base; then
    igual uv "$(uv_workflow)" .github/workflows/data-py.yml "$(uv_imagen)" docker/base/data-runtime/Dockerfile
fi
if requiere 'wasm-bindgen (Cargo.toml / core-wasm.yml)' core-rs; then
    igual wasm-bindgen "$(wb_crate)" Cargo.toml "$(wb_workflow)" core-wasm.yml
fi
if requiere 'wasm-bindgen (Cargo.toml / build.sh)' core-rs; then
    igual wasm-bindgen "$(wb_crate)" Cargo.toml "$(wb_build)" build.sh
fi
# La prueba de punta a punta repite las versiones de data-py.yml y core-wasm.yml:
# si una se mueve, el CI de la integración se separa del de la pieza.
if requiere 'uv (data-py.yml / integracion-nucleo.yml)' data-py integracion-nucleo; then
    igual uv "$(uv_workflow)" .github/workflows/data-py.yml "$(uv_integracion)" .github/workflows/integracion-nucleo.yml
fi
if requiere 'wasm-bindgen (Cargo.toml / integracion-nucleo.yml)' core-rs integracion-nucleo; then
    igual wasm-bindgen "$(wb_crate)" Cargo.toml "$(wb_integracion)" integracion-nucleo.yml
fi

# El runner fijado se exige siempre, haya o no núcleo.
if [[ -d "$root/.github/workflows" ]]; then
    while IFS= read -r workflow; do
        if grep -Eq 'runs-on:.*ubuntu-latest' "$workflow"; then
            printf 'FALLO: %s usa ubuntu-latest; fija una versión (ubuntu-24.04).\n' "${workflow#"$root/"}" >&2
            failures=$((failures + 1))
        fi
    done < <(find "$root/.github/workflows" -maxdepth 1 -type f \( -name '*.yml' -o -name '*.yaml' \) | sort)
fi

if ((failures > 0)); then
    printf '%d incumplimiento(s) de versiones fijadas.\n' "$failures" >&2
    exit 1
fi

if ((comparadas == 0)); then
    printf 'AVISO: el repositorio no tiene piezas del núcleo V6: se omitieron las %d comparaciones; runner fijado.\n' "$omitidas"
    exit 0
fi

printf 'Versiones fijadas coherentes: %d comparación(es) hecha(s), %d omitida(s); runner fijado.\n' "$comparadas" "$omitidas"
```

4. **Verde**:

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-pins-condicionales 1 'bash tools/security/check-toolchain-pins.test.sh && bash tools/security/check-toolchain-pins.sh && shellcheck tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh'
```

   Salida esperada: `CHECK_TOOLCHAIN_PINS_TEST_OK`, luego 9 líneas `AVISO: ...: se omite, ...`, la
   línea `AVISO: el repositorio no tiene piezas del núcleo V6: se omitieron las 9 comparaciones; runner fijado.`
   y salida 0, sin avisos de `shellcheck`.

5. Escáneres sobre el diff:

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-pins-condicionales 1 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

6. Commit local: `git commit --only -- tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh`
   con mensaje en español (p. ej. «ci: check-toolchain-pins omite las piezas del núcleo que el repo
   no tiene»). Sin atribución a IA.

Criterios de aceptación:
- Pieza ausente → `AVISO: <comparación>: se omite, el repositorio no tiene <piezas>.` y no cuenta
  como fallo; sin ninguna pieza, sale 0.
- Pieza presente con archivo faltante o línea de pin ilegible → `FALLO: <nombre>: no se pudo leer la versión` y salida 1.
- Pines separados → `FALLO: <nombre>: <a> fija X pero <b> fija Y.` y salida 1, igual que antes.
- `ubuntu-latest` en un `runs-on` falla siempre, haya o no núcleo.
- Mensajes de `FALLO` a stderr; `AVISO` y la línea final a stdout.

## Tarea 2: publicación y evidencia remota (CI de GitHub hospedado)

Regla del Xeon: en local solo comandos livianos; el CI corre en GitHub hospedado. No correr Pest,
Playwright, docker ni builds en local.

1. `git push -u origin bugfix/claude-ci-pins-condicionales` y abrir el PR a `develop`
   (`gh pr create -R buguenocesar92/hefesto-cotizador --base develop`, cuerpo en español, sin
   atribución a IA). Anotar el número del PR y usarlo en lugar de `__PR__`.
2. Esperar a que aparezcan los checks («no checks reported» no vale como rojo ni como verde).
3. Evidencia final, comando literal:

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-pins-condicionales final 'gh pr checks __PR__ -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

4. Si el único rojo restante es ajeno a este plan (ver «Fuera de alcance»: «Pint + Pest» y
   «Playwright E2E» por el paquete privado o por `composer audit`), escribir `bloqueo.md` con el
   nombre del job, el paso y el error literal del log (`gh run view --job <id> --log-failed`), y no
   tocar nada más. El check «Política de workflows» sí tiene que quedar en `pass`.

## Fuera de alcance

- Cualquier workflow (`supply-chain.yml` incluido) y `check-workflow-policy.sh`: los tocan los PR
  #19 y #18; tocarlos aquí solo crea conflictos.
- El arreglo de fondo en hefesto-scaffold (`generador/Operaciones/Exclusiones.php` o el mismo
  condicional en su script): lo decide el coordinador en un plan del scaffold.
- El problema (2), paquete privado `hefesto-laravel-candados` sin credenciales en los PR: es el plan
  `ci-paquete-privado`.
- `composer audit` en rojo por avisos de symfony (`symfony/routing`, `http-kernel`,
  `html-sanitizer` 8.1.11 y `mailer` 8.1.10 < 8.1.12) y `league/csv` 9.28.0: aparece en cuanto la
  instalación funciona (log del PR #8, job 142908164780). Es otro arreglo de dependencias.
- Cerrar o fusionar los PR #12 y #18.
- Correr la suite PHP/E2E en local.

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.


**Enmienda del arquitecto (PR integrado #20, 2-dic).** Este carril no puede quedar verde solo: cada arreglo de CI de
cotizador (paquete privado, pins, dependencias, MFA y seeder) deja rojo lo que corrigen los otros. Por eso sus commits
se integraron con `git cherry-pick` en `bugfix/claude-ci-salud` (PR #20, hacia develop), y la evidencia remota de la
Tarea 2 y del final es ese PR. El comando exige: todos los checks en pass o skipping, que la cabeza del PR sea
`origin/bugfix/claude-ci-salud` y que cada commit de este carril tenga su equivalente (mismo patch-id) en esa rama:

`bash $S/verificar.sh ci-pins-condicionales 2 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse origin/bugfix/claude-ci-salud)" && test -z "$(git cherry origin/bugfix/claude-ci-salud HEAD origin/develop | grep "^+")" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` (y el mismo literal con `final`).


**Enmienda del arquitecto (PR integrado #20, 2-dic).** Este carril no puede quedar verde solo: cada arreglo de CI de
cotizador (paquete privado, pins, dependencias, MFA y seeder) deja rojo lo que corrigen los otros. Por eso sus commits
se integraron con `git cherry-pick` en `bugfix/claude-ci-salud` (PR #20, hacia develop), y la evidencia remota de la
Tarea 2 y del final es ese PR. El comando exige: todos los checks en pass o skipping, que la cabeza del PR sea
`origin/bugfix/claude-ci-salud` y que cada commit de este carril tenga su equivalente (mismo patch-id) en esa rama:

`bash $S/verificar.sh ci-pins-condicionales 2 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse origin/bugfix/claude-ci-salud)" && test -z "$(git cherry origin/bugfix/claude-ci-salud HEAD origin/develop | grep "^+")" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` (y el mismo literal con `final`).

PLAN_LISTO
