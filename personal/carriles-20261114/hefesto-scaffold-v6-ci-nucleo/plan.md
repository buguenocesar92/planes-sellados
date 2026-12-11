# Plan sellado — Carril CI `v6-ci-nucleo`: CI del núcleo V6 coherente y sin huecos

- **Repo:** `hefesto-scaffold` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-scaffold-antigravity-v6-ci-nucleo` · **Rama:** `feature/antigravity-v6-ci-nucleo` · **Base:** `origin/develop` (`07c9e94`).
- **Constructor:** Antigravity (Gemini). **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=codex,claude` (nunca Gemini ni Antigravity).
- **Tipo de cambio:** solo workflows de GitHub, dos scripts de shell, una prueba Pest y una página de documentación. No toca código de producción del núcleo.

## Diagnóstico

Todo comprobado el 2026-11-14 en el worktree, ejecutando cada comando (no de memoria).

1. **Inventario de cobertura hoy** (todos en `.github/workflows/`):

   | Componente | Workflow / job | Qué corre | Disparadores |
   |---|---|---|---|
   | Rust nativo | `core-rs.yml` / `rust` | `cargo fmt --check`, `clippy --workspace --all-targets --locked -D warnings`, `cargo test --workspace --locked` (solo debug) | `push` a `main`; PR a `main` y `develop`; `workflow_dispatch`; filtro `core-rs/**` |
   | Rust → Wasm | `core-wasm.yml` / `wasm` | clippy `wasm32`, `check-reproducible.sh`, `node --test` | igual que `core-rs.yml` |
   | Go | `gateway-go.yml` / `test` | `gofmt -l`, `go vet ./...`, `go test -race ./...`, `go build` (líneas 41-52) | `push` a `main`; PR; filtro `gateway-go/**` |
   | Python | `data-py.yml` / `calidad` | `uv sync --locked`, ruff, ruff format, mypy, bandit, pytest, `pip-audit` (líneas 44-65) | `push` a `main`; PR; filtro `data-py/**` |
   | Imágenes base | `base-images.yml` / `construir` | `tools/dev/base-images.sh all` (build + smoke + Trivy) | PR a `main`/`develop` con filtro `docker/base/**`; calendario mensual; `workflow_dispatch`. `publicar` solo si no es PR y la rama es `main` |
   | Política | `supply-chain.yml` / `policy` | `tools/security/check-workflow-policy.sh` | todo PR |

2. **Huecos reales encontrados:**
   - **a. Un merge a `develop` no dispara nada.** Los cinco workflows del núcleo tienen `push: branches: [main]` (`core-rs.yml:9-10`, `core-wasm.yml:7-8`, `gateway-go.yml:5-6`, `data-py.yml:5-6`) y `base-images.yml` no tiene `push`. Cada PR pasa por separado, pero dos PR verdes pueden romperse al juntarse (ya hay 12 PR del núcleo integrándose en `develop`) y nadie lo ve hasta el PR a `main`.
   - **b. `cargo test --release` no se corre.** Comprobado hoy: pasa (sin fallos, 24 s). El código desplegado es release (sin comprobación de desbordamiento).
   - **c. La interoperabilidad PHP↔Rust no se corre en ningún sitio.** `core-rs/crates/hefesto-crypto/tests/interop_php.sh` no lo referencia ningún workflow, test ni documento (grep sobre `*.yml`, `*.rs`, `*.md`, `*.php`, `*.sh`). Comprobado hoy con PHP 8.4.27: imprime `INTEROP_PHP_OK`.
   - **d. Sin auditoría de dependencias para Rust ni Go.** Python ya tiene `pip-audit` (`data-py.yml:64-65`). Comprobado hoy: `cargo audit` 0.23.0 sobre `core-rs/Cargo.lock` (93 crates) sale 0; `govulncheck` v1.9.0 sobre `gateway-go` dice `No vulnerabilities found`.
   - **e. Una auditoría solo por PR no ve avisos nuevos:** un aviso de RustSec/Go/PyPI nace sin que cambie ningún archivo del repo, y los filtros de rutas impiden que el job corra.
   - **f. `gofmt` y `go vet` SÍ se corren** (`gateway-go.yml:41-45`); no es hueco. `ruff`, `mypy`, `bandit`, `pytest` y `pip-audit` SÍ se corren; no es hueco.
3. **Runner:** los 9 workflows de GitHub-hosted usan `runs-on: ubuntu-latest` (16 apariciones en `base-images.yml`, `ci.yml`, `core-rs.yml`, `core-wasm.yml`, `data-py.yml`, `gateway-go.yml`, `generador.yml`, `preview.yml`, `supply-chain.yml`). `ubuntu-latest` pasó a 26.04 y rompió el CI de otro repo del ecosistema. Solo `desplegar.yml:55` y `migrar.yml:45` usan el runner propio `[self-hosted, isla-hefestoscaffold]` y quedan como están. El `actionlint` 1.7.7 instalado en el host solo conoce `ubuntu-24.04` como versión fija más reciente: es la etiqueta que se puede verificar localmente.
4. **Toolchains: coherencia comprobada hoy.**
   - Rust: `core-rs/rust-toolchain.toml:2` `1.100.0` = `docker/base/kernel-build/Dockerfile:3` `rust:1.100.0-bookworm` = `rustc` del host 1.100.0. Coherente.
   - Go: `gateway-go/go.mod:3` `go 1.27.4` = `kernel-build/Dockerfile:10` `golang:1.27.4-bookworm` = `gateway-go/Dockerfile:1` `golang:1.27.4`. Coherente (`gateway-go.yml` usa `go-version-file`).
   - Python: `data-py/pyproject.toml:9` `>=3.12,<3.13` = `data-runtime/Dockerfile:3` `python:3.12-slim-bookworm`. Coherente.
   - **uv: DESCOORDINADO.** `data-py.yml:32` instala `0.13.5`; la imagen de producción `docker/base/data-runtime/Dockerfile:9` trae `0.13.8`. Comprobado: `uv tool run uv@0.13.8 sync --locked` funciona con el `uv.lock` actual.
   - wasm-bindgen: `Cargo.toml` del crate `=0.2.130` = `core-wasm.yml` (`cargo install --locked --version 0.2.130`) = `build.sh:7`. Coherente.
   - **Defecto del paso de wasm-bindgen:** `core-wasm.yml` corre `cargo install … wasm-bindgen-cli` en la raíz del repo, donde NO rige `core-rs/rust-toolchain.toml`: compila con el Rust que traiga el runner por defecto y no con 1.100.0. Con `working-directory: core-rs` rige el toolchain fijado.
   - Node: `core-wasm.yml:51` y `generador.yml:151` `'26'` (= `node:26-alpine` del Dockerfile raíz); `ci.yml:284` `'24'` (job E2E, tiene su propio candado en `tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php`); `package.json` del paquete wasm declara `engines.node >=22`. No se toca: fuera del alcance del núcleo.
   - PHP: `ci.yml:82` y `generador.yml:107` `'8.5'`. El interop de esta tarea usa `'8.5'` con la misma acción ya fijada por SHA en `ci.yml:80`.
5. **Pruebas existentes que fijan workflows:** solo `tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php` (lee `ci.yml`), `tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php` (`ci.yml`), `tests/Feature/HigieneDeDespliegueTest.php` (`desplegar.yml`, `migrar.yml`) y `tests/Generador/PresetsDelNucleoPoliglotaTest.php` + `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php` (solo los NOMBRES de los workflows que viajan, con contenido de fixture). Ninguna fija `runs-on`, `branches` ni el contenido de `core-rs.yml`, `core-wasm.yml`, `gateway-go.yml`, `data-py.yml` ni `base-images.yml`. Con todos los cambios de este plan aplicados, esas suites siguen verdes (comprobado: 341 passed).
6. **Línea base (comprobado el 2026-11-14 con los comandos exactos del plan):** `cargo fmt --check` y `clippy -D warnings` limpios; `cargo test --workspace --locked` verde (debug) y con `--release` verde; `interop_php.sh` → `INTEROP_PHP_OK`; clippy `wasm32` limpio; `check-reproducible.sh` → `CORE_WASM_REPRODUCIBLE_OK 0a82bc7d…e778` y `node --test` → 39 pass / 0 fail (con `wasm-bindgen` 0.2.130 instalado en un directorio temporal); `gofmt`, `go vet`, `go test -race`, `go build` limpios; data-py: ruff, format, mypy, bandit, pytest (78 passed), `pip-audit` (solo avisa que `hefesto-data` no está en PyPI, sale 0). `actionlint` sobre los 11 workflows sale 1 **hoy** solo por 2 avisos de etiqueta desconocida `isla-hefestoscaffold` (`desplegar.yml:55`, `migrar.yml:45`); un `.github/actionlint.yaml` que declara la etiqueta lo deja en 0 (Tarea 1). `tools/security/check-workflow-policy.sh` → OK. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen 0 sobre el árbol limpio. Pest desde el worktree: `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh <nombre> <archivos>` funciona (21 passed en ImagenesBase + CiInstalaNode + PresetsDelNucleoPoliglota).
7. Los cambios de este plan se probaron antes de entregarlo sobre una copia desechable del repo: `actionlint` y `check-workflow-policy.sh` salen 0 con todos los workflows nuevos, el Pest nuevo, armado con los bloques `php` de este plan en orden, pasa (20 casos, 137 aserciones) y su rojo previo falla exactamente por los 4 workflows aún no migrados; el script de versiones y su prueba (con los bloques de las Tareas 1 y 2) salen 0.

## Decisiones de diseño

- **`ubuntu-24.04`, no `ubuntu-latest` ni `ubuntu-26.04`.** 24.04 es LTS y fue el `latest` hasta hace poco: el CI de este repo se escribió y probó contra ella; los toolchains (rustup, Go, PHP de `setup-php`, Node de `setup-node`, uv) los instalan las acciones y no dependen del sistema; y es la única versión fija reciente que el `actionlint` del host reconoce (26.04 daría falso positivo local). Subir de versión es un cambio explícito en su propio commit, no algo que pasa solo. Se aplica a los 9 workflows hospedados del repo raíz, no solo a los del núcleo: el motivo (que `latest` se mueva) es el mismo. Los 4 workflows de `presets/*/archivos/.github/` viajan a proyectos generados y quedan fuera de alcance (ver abajo).
- **Se dispara también en `push` a `develop`** en los cinco workflows del núcleo (con los filtros de rutas que ya tienen). Costo: una corrida por merge a `develop` que toque esas rutas (minutos de un runner de GitHub; los filtros de rutas evitan correr nada si el merge no toca el núcleo). Beneficio: detecta el choque entre dos PR verdes. `base-images.yml` agrega `push` **solo a `develop`**, nunca a `main`: su job `publicar` publica cuando `github.event_name != 'pull_request' && github.ref == 'refs/heads/main'`, y un `push` a `main` publicaría en cada cambio sin autorización.
- **Calendario semanal** (lunes) en `core-rs.yml`, `gateway-go.yml` y `data-py.yml`: son los tres con auditoría de dependencias, y un aviso nuevo no cambia ningún archivo. No se agrega a `core-wasm.yml` ni a `base-images.yml` (esta ya tiene su calendario mensual).
- **`cargo audit` (RustSec) y `govulncheck`, no `cargo deny`.** `cargo audit` no necesita archivo de configuración y sale 1 solo ante una vulnerabilidad (los avisos `unmaintained` solo se informan: no se pasa `--deny warnings`, para no romper el CI por crates sin mantenimiento que no tienen arreglo). Se instala con `cargo install --locked --version 0.23.0 cargo-audit` (código de crates.io por versión exacta; el mismo mecanismo que ya usa `core-wasm.yml` para `wasm-bindgen-cli`; no hay `curl | sh`). `govulncheck` se corre con `go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...` (el proxy de módulos verifica contra `sum.golang.org`). Python ya tenía `pip-audit`; no se agrega nada.
- **Los jobs NO corren dentro de las imágenes base (`container:`).** Decisión conservadora, por estas razones: (1) la imagen `hefesto-kernel-build` aún no está publicada (no hay autorización para publicar) y construirla en cada corrida cuesta más que el job que la usaría; (2) `kernel-build` corre como usuario `builder` (uid 1000) y no trae Node (`core-wasm.yml` lo necesita) ni PHP (el interop lo necesita), así que habría que partir el job o ensuciar la imagen; (3) el contenido que importa de la reproducibilidad (versión de rustc/Go/Python/uv/wasm-bindgen) ya queda fijado por `rust-toolchain.toml`, `go.mod`, `pyproject.toml`, `setup-uv` y el `--version` de `cargo install`; (4) lo que sí se corrige es el riesgo real —que una versión se separe de la de la imagen— con `tools/security/check-toolchain-pins.sh`, que falla si dos pines que deben coincidir se separan. Cuando la imagen esté publicada y firmada, migrar es una decisión aparte (queda anotado en `docs/IMAGENES-BASE.md`).
- **uv 0.13.8 en CI** (la versión de la imagen de producción), no se baja la imagen a 0.13.5: la imagen está fijada por digest y 0.13.8 es la más nueva; el CI debe probar con el uv que corre en producción.
- **Prueba de versiones en shell, no en Pest:** la imagen `hefesto-php-runtime:local` con la que se corre Pest en este equipo no trae `bash`, y el job `policy` de `supply-chain.yml` ya corre otro script de shell sobre cada PR. El Pest nuevo solo lee los YAML (como ya hacen `CiInstalaNodeParaGenerarConConsolaTest` y `PoliticaDeAuditoriaDeDependenciasTest`).
- **Todos los pasos nuevos en `core-rs.yml` conservan el patrón «¿hay núcleo?»** del workflow: este archivo viaja al proyecto generado con el preset `rust-wasm` (`presets/rust-wasm/Preset.php:22`), donde `core-rs/` existe completo (incluido `hefesto-crypto` y su `interop_php.sh`) pero el workflow no debe fallar si alguien lo recorta.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son archivos de configuración de CI, dos scripts lineales de comprobación y una prueba que lee YAML: no hay jerarquías de objetos, familias de algoritmos intercambiables ni tres casos concretos que justifiquen una abstracción.

## Reglas para el constructor (valen para todas las tareas)

- TDD: primero la prueba (rojo con `verificar.sh <slug> <N> --rojo '<cmd>'`), después el cambio mínimo, después el verde con `verificar.sh <slug> <N> '<cmd>'`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Un commit local por tarea con `git commit --only -- <rutas>`; mensaje en español con el porqué, Conventional Commits. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`. Si el hook de pre-commit rechaza, se corrige la causa.
- No tocar nada fuera de los archivos listados por la tarea. No tocar `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md`), `~/.claude`, `~/.config-claude` ni el arnés de revisión. No `push`, PR ni merge. No instalar toolchains. No tocar contenedores en marcha ni los del stack `scaffold-laravel-filament-pwa-app-*` (son de otra entidad).
- **Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/v6-ci-nucleo/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.**
- Toda acción de `uses:` va fijada por SHA de 40 caracteres con su versión en comentario; `permissions:` explícito; nada de `curl … | sh` / `wget … | sh`; ninguna acción nueva fuera de las que ya están fijadas en estos workflows (la única acción nueva en `core-rs.yml` es `shivammathur/setup-php`, con el mismo SHA que ya usa `ci.yml`).
- **Todos los comandos de verificación se corren desde la raíz del worktree.** Los comandos de este plan usan `cd` solo dentro de su propio `bash -c`/subcomando indicado; si el hook del entorno rechaza un comando compuesto largo, se parte en comandos simples.
- Pest desde el worktree: `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh <nombre[a-z0-9_]> <args>` (db y redis del stack `hefesto-scaffold` ya están arriba; esa imagen no trae bash, git ni node). Nunca `make test`. Si falta `vendor/`: `composer install --no-interaction`. Pint en el host: `./vendor/bin/pint --test <archivo>`.
- `actionlint` se corre desde la raíz del worktree, sin argumentos: toma `.github/actionlint.yaml` (lo crea la Tarea 1). Antes de la Tarea 1 sale 1 por las dos etiquetas del runner propio; eso es la línea base.
- Las pruebas del plan son el contrato: se les puede pasar el formateador (Pint) y hacer el ajuste mínimo que exija el linter, pero **no se cambian, quitan ni debilitan casos ni aserciones**. Si un caso parece equivocado: `bloqueo.md` con la evidencia.
- Los bloques de código de este plan son la fuente exacta: se pegan tal cual (conservando comentarios y comillas).

## Tarea 1

**Versiones fijadas coherentes: script de comprobación, su prueba, el `.github/actionlint.yaml` y la alineación de uv.**

Archivos:
- `tools/security/check-toolchain-pins.sh` (nuevo, ejecutable).
- `tools/security/check-toolchain-pins.test.sh` (nuevo, ejecutable).
- `.github/actionlint.yaml` (nuevo).
- `.github/workflows/data-py.yml` (editar: uv `0.13.5` → `0.13.8`).
- `.github/workflows/supply-chain.yml` (editar: un paso nuevo en el job `policy`).

**1. Prueba primero** — `tools/security/check-toolchain-pins.test.sh` (`chmod +x`):

```bash
#!/usr/bin/env bash
# Prueba de tools/security/check-toolchain-pins.sh: sobre una copia del repo, el
# script pasa; y por cada versión que se separa a propósito, falla con su motivo.
set -euo pipefail

repo="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
script="$repo/tools/security/check-toolchain-pins.sh"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT

archivos=(
    core-rs/rust-toolchain.toml
    core-rs/crates/hefesto-wasm-bindings/Cargo.toml
    core-rs/npm/core-wasm/scripts/build.sh
    gateway-go/go.mod
    gateway-go/Dockerfile
    data-py/pyproject.toml
    docker/base/kernel-build/Dockerfile
    docker/base/data-runtime/Dockerfile
)
mapfile -t workflows < <(cd "$repo" && find .github/workflows -maxdepth 1 -type f -name '*.yml' | sort)

copia() {
    rm -rf "$tmp/repo"
    mkdir -p "$tmp/repo"
    (cd "$repo" && cp --parents "${archivos[@]}" "${workflows[@]}" "$tmp/repo/")
}

# Ejecuta el script sobre la copia; $1 = salida esperada, $2 = texto esperado en la salida.
esperar() {
    local esperado="$1" texto="$2" salida estado=0
    salida="$(bash "$script" "$tmp/repo" 2>&1)" || estado=$?
    if [[ "$estado" -ne "$esperado" ]]; then
        printf 'FALLO: se esperaba salida %s y fue %s.\n%s\n' "$esperado" "$estado" "$salida" >&2
        exit 1
    fi
    if [[ -n "$texto" && "$salida" != *"$texto"* ]]; then
        printf 'FALLO: la salida no menciona «%s»:\n%s\n' "$texto" "$salida" >&2
        exit 1
    fi
}

copia
esperar 0 'Versiones fijadas coherentes'

copia
sed -i -E 's/^channel = "[0-9.]+"/channel = "1.0.1"/' "$tmp/repo/core-rs/rust-toolchain.toml"
esperar 1 'rust:'

copia
sed -i -E 's/^go [0-9.]+$/go 1.0.1/' "$tmp/repo/gateway-go/go.mod"
esperar 1 'go:'

copia
sed -i -E 's/^requires-python = ">=3\.12/requires-python = ">=3.11/' "$tmp/repo/data-py/pyproject.toml"
esperar 1 'python:'

copia
sed -i -E 's/^( +version: ")[0-9.]+"/\10.0.1"/' "$tmp/repo/.github/workflows/data-py.yml"
esperar 1 'uv:'

copia
sed -i -E 's/^WASM_BINDGEN_VERSION="[0-9.]+"/WASM_BINDGEN_VERSION="0.0.1"/' "$tmp/repo/core-rs/npm/core-wasm/scripts/build.sh"
esperar 1 'wasm-bindgen:'

printf '%s\n' 'CHECK_TOOLCHAIN_PINS_TEST_OK'
```

**2. Script** — `tools/security/check-toolchain-pins.sh` (`chmod +x`). Contrato: `check-toolchain-pins.sh [raíz]`; sale 0 si todo coincide, 1 con un mensaje `FALLO: <nombre>: <origen A> fija X pero <origen B> fija Y.` por cada discrepancia.

```bash
#!/usr/bin/env bash
# Las versiones del núcleo V6 se fijan en varios sitios (rust-toolchain.toml,
# go.mod, pyproject, workflows, imágenes base). Este script falla si dos sitios
# que deben coincidir se separan.
set -euo pipefail

root="${1:-$(git rev-parse --show-toplevel)}"
failures=0

# primera coincidencia del grupo 1 de una expresión regular extendida en un archivo
valor() {
    local archivo="$1" patron="$2" encontrado
    encontrado="$(sed -nE "s#${patron}#\1#p" "$root/$archivo" | head -n 1)"
    printf '%s' "$encontrado"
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

rust_toolchain="$(valor core-rs/rust-toolchain.toml '^channel = "([0-9.]+)"$')"
rust_imagen="$(valor docker/base/kernel-build/Dockerfile '^FROM rust:([0-9.]+)-bookworm@.*$')"
igual rust "$rust_toolchain" core-rs/rust-toolchain.toml "$rust_imagen" docker/base/kernel-build/Dockerfile

go_mod="$(valor gateway-go/go.mod '^go ([0-9.]+)$')"
go_imagen="$(valor docker/base/kernel-build/Dockerfile '^COPY --from=golang:([0-9.]+)-bookworm@.*$')"
go_gateway="$(valor gateway-go/Dockerfile '^FROM golang:([0-9.]+)@.* AS builder$')"
igual go "$go_mod" gateway-go/go.mod "$go_imagen" docker/base/kernel-build/Dockerfile
igual go "$go_mod" gateway-go/go.mod "$go_gateway" gateway-go/Dockerfile

py_proyecto="$(valor data-py/pyproject.toml '^requires-python = ">=([0-9]+\.[0-9]+),<.*"$')"
py_imagen="$(valor docker/base/data-runtime/Dockerfile '^FROM python:([0-9]+\.[0-9]+)-slim-bookworm@.*$')"
igual python "$py_proyecto" data-py/pyproject.toml "$py_imagen" docker/base/data-runtime/Dockerfile

uv_workflow="$(valor .github/workflows/data-py.yml '^ +version: "([0-9.]+)"$')"
uv_imagen="$(valor docker/base/data-runtime/Dockerfile '^COPY --from=ghcr\.io/astral-sh/uv:([0-9.]+)@.*$')"
igual uv "$uv_workflow" .github/workflows/data-py.yml "$uv_imagen" docker/base/data-runtime/Dockerfile

wb_crate="$(valor core-rs/crates/hefesto-wasm-bindings/Cargo.toml '^wasm-bindgen = "=([0-9.]+)"$')"
wb_workflow="$(valor .github/workflows/core-wasm.yml '^ +run: cargo install --locked --version ([0-9.]+) wasm-bindgen-cli$')"
wb_build="$(valor core-rs/npm/core-wasm/scripts/build.sh '^WASM_BINDGEN_VERSION="([0-9.]+)"$')"
igual wasm-bindgen "$wb_crate" Cargo.toml "$wb_workflow" core-wasm.yml
igual wasm-bindgen "$wb_crate" Cargo.toml "$wb_build" build.sh

if ((failures > 0)); then
    printf '%d incumplimiento(s) de versiones fijadas.\n' "$failures" >&2
    exit 1
fi

printf 'Versiones fijadas coherentes: Rust, Go, Python, uv y wasm-bindgen.\n'
```

(La Tarea 2 agrega a este script la comprobación del runner y su caso de prueba; el mensaje final cambiará entonces a «…, wasm-bindgen y runner.» pero la prueba solo exige el prefijo `Versiones fijadas coherentes`.)

**3. `.github/actionlint.yaml`** (declara la etiqueta del runner propio; `actionlint` la toma solo desde la raíz del repo):

```yaml
# Etiquetas de los runners propios de la isla (desplegar.yml y migrar.yml).
self-hosted-runner:
  labels:
    - isla-hefestoscaffold
```

**4. `.github/workflows/data-py.yml`** — reemplazar exactamente:

```yaml
      - name: Instalar uv
        uses: astral-sh/setup-uv@1c37ad07a6a961277cf70c0d37d6f313000f5884 # v10.3.0
        with:
          version: "0.13.5"
```

por:

```yaml
      # Misma versión que la imagen docker/base/data-runtime: el CI prueba con
      # el uv que corre en producción. tools/security/check-toolchain-pins.sh
      # falla si las dos se separan.
      - name: Instalar uv
        uses: astral-sh/setup-uv@1c37ad07a6a961277cf70c0d37d6f313000f5884 # v10.3.0
        with:
          version: "0.13.8"
```

**5. `.github/workflows/supply-chain.yml`** — en el job `policy`, reemplazar exactamente:

```yaml
        run: tools/security/check-workflow-policy.sh

  sbom:
```

por:

```yaml
        run: tools/security/check-workflow-policy.sh

      # Rust, Go, Python, uv y wasm-bindgen se fijan en varios archivos; si dos
      # que deben coincidir se separan, el job falla acá.
      - name: Verificar versiones fijadas del núcleo
        run: tools/security/check-toolchain-pins.sh

  sbom:
```

Verificación:
- Rojo (solo la prueba escrita; el script no existe): `bash $S/verificar.sh v6-ci-nucleo 1 --rojo 'bash tools/security/check-toolchain-pins.test.sh'` → sale 1 con `FALLO: se esperaba salida 0 y fue 127`.
- Verde: `bash $S/verificar.sh v6-ci-nucleo 1 'bash tools/security/check-toolchain-pins.test.sh && bash tools/security/check-toolchain-pins.sh && actionlint && bash tools/security/check-workflow-policy.sh'`
- Salida esperada: `CHECK_TOOLCHAIN_PINS_TEST_OK`, `Versiones fijadas coherentes…`, `actionlint` sin salida (sale 0) y `Política de workflows OK…`. Comprobado el 2026-11-14 con estos mismos archivos.

Criterios de aceptación: los dos scripts son ejecutables (`git ls-files -s` los marca `100755`); `actionlint` sale 0 sobre los 11 workflows; antes de tocar `data-py.yml` el script de versiones fallaba con `uv: .github/workflows/data-py.yml fija 0.13.5 pero docker/base/data-runtime/Dockerfile fija 0.13.8` (así se confirmó el defecto).

## Tarea 2

**Runner fijado a `ubuntu-24.04` en los 9 workflows hospedados, con su candado Pest y su comprobación en el script de versiones.**

Archivos:
- `tests/Feature/CiDelNucleoTest.php` (nuevo).
- `tools/security/check-toolchain-pins.sh` y `tools/security/check-toolchain-pins.test.sh` (editar: comprobación y caso del runner).
- `.github/workflows/base-images.yml`, `ci.yml`, `core-rs.yml`, `core-wasm.yml`, `data-py.yml`, `gateway-go.yml`, `generador.yml`, `preview.yml`, `supply-chain.yml` (editar: `runs-on`).

**1. Prueba primero** — `tests/Feature/CiDelNucleoTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * Candado del CI del núcleo políglota V6 (core-rs, gateway-go, data-py,
 * imágenes base). Lee los workflows y falla si alguien quita una comprobación,
 * un disparador o la versión fija del runner. Que los jobs pasen de verdad es
 * trabajo del CI; esto solo impide que el CI se vacíe en silencio.
 */
const WORKFLOWS_HOSPEDADOS = ['base-images', 'ci', 'core-rs', 'core-wasm', 'data-py', 'gateway-go', 'generador', 'preview', 'supply-chain'];

/** @return array<mixed> */
function workflowDeCi(string $nombre): array
{
    $ruta = base_path(".github/workflows/{$nombre}.yml");
    expect(is_file($ruta))->toBeTrue("falta {$ruta}");
    $workflow = Yaml::parseFile($ruta);
    expect($workflow)->toBeArray()->toHaveKey('jobs');

    return $workflow;
}

/**
 * @param  array<mixed>  $workflow
 * @return array<mixed>
 */
function disparadoresDe(array $workflow): array
{
    // Según el analizador, `on:` llega como la cadena «on» o como booleano true.
    $on = $workflow['on'] ?? $workflow[1] ?? $workflow[true] ?? null;
    expect($on)->toBeArray('el workflow no declara disparadores');

    return $on;
}

/**
 * @param  array<mixed>  $workflow
 * @return list<array<mixed>>
 */
function pasosDe(array $workflow, string $job): array
{
    expect(array_key_exists($job, $workflow['jobs']))->toBeTrue("falta el job «{$job}»");

    return array_values($workflow['jobs'][$job]['steps'] ?? []);
}

/** @param list<array<mixed>> $pasos */
function ordenesDe(array $pasos): string
{
    return implode("\n", array_map(fn (array $p): string => (string) ($p['run'] ?? ''), $pasos));
}

it('todo job hospedado usa una versión fija de Ubuntu y no ubuntu-latest', function (string $nombre): void {
    foreach (workflowDeCi($nombre)['jobs'] as $job => $definicion) {
        expect($definicion['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$nombre}.yml, job {$job}: runs-on debe ser ubuntu-24.04");
    }
})->with(WORKFLOWS_HOSPEDADOS);

it('todo job del núcleo declara un tope de minutos', function (string $nombre): void {
    foreach (workflowDeCi($nombre)['jobs'] as $job => $definicion) {
        expect($definicion['timeout-minutes'] ?? null)->toBeInt("{$nombre}.yml, job {$job}: sin timeout-minutes");
    }
})->with(['core-rs', 'core-wasm', 'gateway-go', 'data-py', 'base-images']);
```

Se agrega a `tools/security/check-toolchain-pins.test.sh`, justo antes de la línea final `printf '%s\n' 'CHECK_TOOLCHAIN_PINS_TEST_OK'`:

```bash
copia
sed -i -E 's/^( +runs-on: )ubuntu-24\.04$/\1ubuntu-latest/' "$tmp/repo/.github/workflows/core-rs.yml"
esperar 1 'ubuntu-latest'

```

**2. Cambio de los workflows:** en los nueve archivos, cada línea `    runs-on: ubuntu-latest` pasa a `    runs-on: ubuntu-24.04` (16 apariciones en total). Comando exacto, desde la raíz del worktree:

```bash
sed -i 's/runs-on: ubuntu-latest/runs-on: ubuntu-24.04/' .github/workflows/base-images.yml .github/workflows/ci.yml .github/workflows/core-rs.yml .github/workflows/core-wasm.yml .github/workflows/data-py.yml .github/workflows/gateway-go.yml .github/workflows/generador.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml
```

No se tocan `desplegar.yml` ni `migrar.yml` (runner propio). El comentario de `ci.yml:90` menciona «ubuntu-latest» como historia y se deja.

**3. Script:** en `tools/security/check-toolchain-pins.sh`, insertar justo antes de `if ((failures > 0)); then`:

```bash
while IFS= read -r workflow; do
    if grep -Eq 'runs-on:.*ubuntu-latest' "$workflow"; then
        printf 'FALLO: %s usa ubuntu-latest; fija una versión (ubuntu-24.04).\n' "${workflow#"$root/"}" >&2
        failures=$((failures + 1))
    fi
done < <(find "$root/.github/workflows" -maxdepth 1 -type f \( -name '*.yml' -o -name '*.yaml' \) | sort)

```

y cambiar el `printf` final del script por `printf 'Versiones fijadas coherentes: Rust, Go, Python, uv, wasm-bindgen y runner.\n'`.

Verificación:
- Rojo (después de escribir el Pest y el caso del script, antes del `sed`): `bash $S/verificar.sh v6-ci-nucleo 2 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo tests/Feature/CiDelNucleoTest.php'` → falla los 9 casos de `runs-on` con `runs-on debe ser ubuntu-24.04` (el caso de timeouts pasa: ya estaba bien).
- Verde: `bash $S/verificar.sh v6-ci-nucleo 2 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo tests/Feature/CiDelNucleoTest.php && bash tools/security/check-toolchain-pins.test.sh && bash tools/security/check-toolchain-pins.sh && actionlint && bash tools/security/check-workflow-policy.sh && ./vendor/bin/pint --test tests/Feature/CiDelNucleoTest.php'`
- Salida esperada: Pest `14 passed` o más (al menos 14: 9 de runner + 5 de timeouts), `CHECK_TOOLCHAIN_PINS_TEST_OK`, `Versiones fijadas coherentes…`, `actionlint` limpio, `Política de workflows OK…`, Pint `passed`.

Criterios de aceptación: `grep -rnE 'runs-on:[[:space:]]*ubuntu-latest' .github/workflows` no imprime nada (se comprobó que hoy los únicos «ubuntu-latest» fuera de `runs-on:` son un comentario en `ci.yml:90`, que no coincide con ese patrón); las suites `tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php` y `tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php` siguen verdes.

## Tarea 3

**`core-rs.yml`: `cargo test --release`, interoperabilidad PHP↔Rust, auditoría de `Cargo.lock`, disparo en `develop` y calendario semanal.**

Archivos:
- `.github/workflows/core-rs.yml` (reemplazo completo).
- `tests/Feature/CiDelNucleoTest.php` (agregar al final).

**1. Prueba primero** — agregar al final de `tests/Feature/CiDelNucleoTest.php`:

```php
it('core-rs corre al integrar en develop y por calendario, en debug y en release', function (): void {
    $workflow = workflowDeCi('core-rs');
    $on = disparadoresDe($workflow);

    expect($on['pull_request']['branches'])->toContain('develop')->toContain('main');
    expect($on['push']['branches'])->toContain('develop');
    expect($on)->toHaveKey('workflow_dispatch');
    expect($on['schedule'][0]['cron'] ?? '')->toMatch('/^\d+ \d+ \* \* 1$/');

    $rust = ordenesDe(pasosDe($workflow, 'rust'));
    expect($rust)->toContain('cargo test --workspace --locked')
        ->toContain('cargo test --workspace --locked --release');
});

it('core-rs prueba la interoperabilidad con PHP y audita Cargo.lock', function (): void {
    $workflow = workflowDeCi('core-rs');
    $rust = ordenesDe(pasosDe($workflow, 'rust'));

    expect($rust)->toContain('crates/hefesto-crypto/tests/interop_php.sh');

    $usos = implode("\n", array_map(fn (array $p): string => (string) ($p['uses'] ?? ''), pasosDe($workflow, 'rust')));
    expect($usos)->toContain('shivammathur/setup-php@');

    $auditoria = ordenesDe(pasosDe($workflow, 'auditoria'));
    expect($auditoria)->toContain('cargo install --locked --version 0.23.0 cargo-audit')
        ->toContain('cargo audit');
});
```

**2. `.github/workflows/core-rs.yml`** — reemplazar TODO el contenido por (ya validado con `actionlint` y `check-workflow-policy.sh`):

```yaml
name: Core RS

on:
  # El núcleo Rust es una parte del scaffold, no del sistema generado: el CI
  # corre sólo cuando el workspace o este workflow cambian. Es el mismo
  # criterio del CI general, con el filtro de rutas que hace que un cambio en
  # PHP no gaste minutos compilando Rust.
  workflow_dispatch:
  # Semanal: un aviso de RustSec nace sin que cambie ningún archivo del repo, y
  # con sólo filtros de rutas el job de auditoría nunca lo vería.
  schedule:
    - cron: '23 5 * * 1'
  # También en develop: cada PR pasa solo, pero dos PR verdes por separado
  # pueden romperse al juntarse, y sin este disparador nadie lo ve hasta main.
  push:
    branches: [main, develop]
    paths:
      - 'core-rs/**'
      - '.github/workflows/core-rs.yml'
  pull_request:
    branches: [main, develop]
    paths:
      - 'core-rs/**'
      - '.github/workflows/core-rs.yml'

permissions:
  contents: read

concurrency:
  group: core-rs-${{ github.ref }}
  cancel-in-progress: true

# Sólo lectura: ningún paso escribe en el repo con el GITHUB_TOKEN.

jobs:
  rust:
    name: fmt + clippy + test
    runs-on: ubuntu-24.04
    timeout-minutes: 30

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      # Este workflow llega a un proyecto generado solo con el preset rust-wasm;
      # la comprobación se conserva por si alguien borra core-rs/ sin borrar el
      # workflow.
      - name: ¿Hay núcleo Rust en este checkout?
        id: nucleo
        run: |
          if [ -f core-rs/Cargo.toml ]; then
            echo "presente=true" >> "$GITHUB_OUTPUT"
          else
            echo "presente=false" >> "$GITHUB_OUTPUT"
            echo "::notice::No hay core-rs/ en este checkout: se omite la verificación de Rust."
          fi
          if [ -f core-rs/crates/hefesto-crypto/tests/interop_php.sh ]; then
            echo "interop=true" >> "$GITHUB_OUTPUT"
          else
            echo "interop=false" >> "$GITHUB_OUTPUT"
          fi

      # La versión del compilador no se decide acá: la fija
      # core-rs/rust-toolchain.toml, y el rustup del runner la instala con sus
      # componentes (clippy, rustfmt).
      #
      # No se descarga ningún instalador: la política de workflows del repo
      # rechaza los instaladores remotos sin verificación, y un runner que no
      # traiga rustup es un runner que no puede compilar Rust. Ahí el job
      # falla con un mensaje claro en vez de instalar algo desde la red.
      - name: Toolchain de Rust (según core-rs/rust-toolchain.toml)
        if: steps.nucleo.outputs.presente == 'true'
        working-directory: core-rs
        run: |
          set -euo pipefail
          if ! command -v rustup >/dev/null 2>&1; then
            echo "::error::Este runner no trae rustup y la política del repo prohíbe instalar el toolchain desde la red. Usar un runner con Rust preinstalado."
            exit 1
          fi
          rustup show
          rustup toolchain install --profile minimal --component clippy,rustfmt --no-self-update
          cargo --version
          cargo clippy --version
          cargo fmt --version

      - name: Verificar formato (cargo fmt)
        if: steps.nucleo.outputs.presente == 'true'
        working-directory: core-rs
        run: cargo fmt --all -- --check

      - name: Análisis estático (clippy)
        if: steps.nucleo.outputs.presente == 'true'
        working-directory: core-rs
        run: cargo clippy --workspace --all-targets --locked -- -D warnings

      - name: Tests (cargo test)
        if: steps.nucleo.outputs.presente == 'true'
        working-directory: core-rs
        run: cargo test --workspace --locked

      # Debug y release no son el mismo programa: en release se quitan las
      # comprobaciones de desbordamiento y el optimizador reordena. El código
      # que se despliega es el de release.
      - name: Tests (cargo test --release)
        if: steps.nucleo.outputs.presente == 'true'
        working-directory: core-rs
        run: cargo test --workspace --locked --release

      # Interoperabilidad con Laravel: un hash Argon2id del crate lo acepta
      # password_verify y viceversa. Sin esto, migrar un usuario entre Laravel
      # y el núcleo se descubriría en producción. PHP sin extensiones: Argon2id
      # viene en el núcleo de PHP.
      - name: PHP para la prueba de interoperabilidad
        if: steps.nucleo.outputs.presente == 'true' && steps.nucleo.outputs.interop == 'true'
        uses: shivammathur/setup-php@f3e473d116dcccaddc5834248c87452386958240 # 2.37.2
        with:
          php-version: '8.5'
          extensions: none
          coverage: none

      - name: Interoperabilidad PHP y Rust (Argon2id)
        if: steps.nucleo.outputs.presente == 'true' && steps.nucleo.outputs.interop == 'true'
        working-directory: core-rs
        run: bash crates/hefesto-crypto/tests/interop_php.sh

  # Los avisos de seguridad de las dependencias de Cargo.lock. Job aparte: la
  # instalación de la herramienta tarda y no debe frenar a fmt/clippy/test.
  auditoria:
    name: cargo audit (RustSec)
    runs-on: ubuntu-24.04
    timeout-minutes: 30

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: ¿Hay Cargo.lock en este checkout?
        id: nucleo
        run: |
          if [ -f core-rs/Cargo.lock ]; then
            echo "presente=true" >> "$GITHUB_OUTPUT"
          else
            echo "presente=false" >> "$GITHUB_OUTPUT"
            echo "::notice::No hay core-rs/Cargo.lock en este checkout: se omite la auditoría de Rust."
          fi

      - name: Toolchain de Rust (según core-rs/rust-toolchain.toml)
        if: steps.nucleo.outputs.presente == 'true'
        working-directory: core-rs
        run: |
          set -euo pipefail
          if ! command -v rustup >/dev/null 2>&1; then
            echo "::error::Este runner no trae rustup y la política del repo prohíbe instalar el toolchain desde la red. Usar un runner con Rust preinstalado."
            exit 1
          fi
          rustup toolchain install --profile minimal --no-self-update
          cargo --version

      # Versión exacta y --locked: el binario sale del código publicado en
      # crates.io, nunca de un instalador remoto. Sale con 1 si hay una
      # vulnerabilidad; los avisos «unmaintained» solo se informan.
      - name: Instalar cargo-audit 0.23.0
        if: steps.nucleo.outputs.presente == 'true'
        working-directory: core-rs
        run: cargo install --locked --version 0.23.0 cargo-audit

      - name: Auditar Cargo.lock
        if: steps.nucleo.outputs.presente == 'true'
        working-directory: core-rs
        run: cargo audit
```

Verificación:
- Rojo (Pest escrito, workflow aún sin cambiar): `bash $S/verificar.sh v6-ci-nucleo 3 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo tests/Feature/CiDelNucleoTest.php'` → fallan los dos casos nuevos (falta `develop` en `push`, falta el calendario, falta el job `auditoria`).
- Verde: `bash $S/verificar.sh v6-ci-nucleo 3 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo tests/Feature/CiDelNucleoTest.php && actionlint && bash tools/security/check-workflow-policy.sh && bash tools/security/check-toolchain-pins.sh && ./vendor/bin/pint --test tests/Feature/CiDelNucleoTest.php'`
- Además, los comandos que el job corre, ya verificados el 2026-11-14 y que el constructor reejecuta: `bash $S/verificar.sh v6-ci-nucleo 3 'cargo test --manifest-path core-rs/Cargo.toml --workspace --locked --release'` (sale 0; `cargo` y `clippy` están en el host) y `bash $S/verificar.sh v6-ci-nucleo 3 'cd core-rs && bash crates/hefesto-crypto/tests/interop_php.sh'` (imprime `INTEROP_PHP_OK`). `cargo audit` no está instalado en el host y no se instala: el redactor lo verificó con 0.23.0 en un directorio temporal (93 crates, sale 0); el constructor no lo ejecuta.

Criterios de aceptación: el Pest pasa; `actionlint`, la política y el script de versiones salen 0; `core-rs.yml` conserva los cuatro pasos originales (fmt, clippy, test debug, toolchain) sin cambio de comportamiento.

## Tarea 4

**`core-wasm.yml`: disparo en `develop` y `wasm-bindgen-cli` con el toolchain fijado de `core-rs`.**

Archivos: `.github/workflows/core-wasm.yml` (editar), `tests/Feature/CiDelNucleoTest.php` (agregar al final).

**1. Prueba primero** — agregar al final de `tests/Feature/CiDelNucleoTest.php`:

```php
it('core-wasm corre al integrar en develop y instala wasm-bindgen-cli con el toolchain fijado de core-rs', function (): void {
    $workflow = workflowDeCi('core-wasm');
    $on = disparadoresDe($workflow);

    expect($on['pull_request']['branches'])->toContain('develop')->toContain('main');
    expect($on['push']['branches'])->toContain('develop');
    expect($on)->toHaveKey('workflow_dispatch');

    $pasos = array_values(array_filter(
        pasosDe($workflow, 'wasm'),
        fn (array $p): bool => str_contains((string) ($p['run'] ?? ''), 'cargo install --locked --version 0.2.130 wasm-bindgen-cli'),
    ));

    expect($pasos)->toHaveCount(1);
    expect($pasos[0]['working-directory'] ?? null)->toBe('core-rs');
});
```

**2. Cambios en `.github/workflows/core-wasm.yml`:**

(a) En `on: push:`, reemplazar la línea `    branches: [main]` (la que está bajo `push:`, línea 8) por `    branches: [main, develop]`. No tocar la de `pull_request:`.

(b) Reemplazar exactamente:

```yaml
      - name: wasm-bindgen-cli 0.2.130
        if: steps.paquete.outputs.presente == 'true'
        run: cargo install --locked --version 0.2.130 wasm-bindgen-cli
```

por:

```yaml
      # working-directory: core-rs, para que cargo use el toolchain que fija
      # core-rs/rust-toolchain.toml y no el que el runner traiga por defecto.
      - name: wasm-bindgen-cli 0.2.130
        if: steps.paquete.outputs.presente == 'true'
        working-directory: core-rs
        run: cargo install --locked --version 0.2.130 wasm-bindgen-cli
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-ci-nucleo 4 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo tests/Feature/CiDelNucleoTest.php'` → falla el caso nuevo de `core-wasm`.
- Verde: `bash $S/verificar.sh v6-ci-nucleo 4 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo tests/Feature/CiDelNucleoTest.php && actionlint && bash tools/security/check-workflow-policy.sh && bash tools/security/check-toolchain-pins.sh && ./vendor/bin/pint --test tests/Feature/CiDelNucleoTest.php'`
- No se puede ejecutar `check-reproducible.sh` en el host del constructor (no hay `wasm-bindgen` instalado y no se instala); el redactor lo corrió con 0.2.130 en un directorio temporal: `CORE_WASM_REPRODUCIBLE_OK`, 39 pass de `node --test`. El cambio de esta tarea no altera esos pasos.

Criterios de aceptación: Pest, `actionlint`, política y script de versiones salen 0 (el script sigue leyendo `cargo install --locked --version 0.2.130 wasm-bindgen-cli` del `run:`, que no cambia).

## Tarea 5

**`gateway-go.yml` (govulncheck), `data-py.yml` (calendario) y `base-images.yml` (disparo en `develop`).**

Archivos: `.github/workflows/gateway-go.yml`, `.github/workflows/data-py.yml`, `.github/workflows/base-images.yml` (editar), `tests/Feature/CiDelNucleoTest.php` (agregar al final).

**1. Prueba primero** — agregar al final de `tests/Feature/CiDelNucleoTest.php`:

```php
it('gateway-go corre al integrar en develop y por calendario, con gofmt, go vet, carrera de datos y govulncheck de versión fija', function (): void {
    $workflow = workflowDeCi('gateway-go');
    $on = disparadoresDe($workflow);

    expect($on['pull_request']['branches'])->toContain('develop')->toContain('main');
    expect($on['push']['branches'])->toContain('develop');
    expect($on)->toHaveKey('workflow_dispatch');
    expect($on['schedule'][0]['cron'] ?? '')->toMatch('/^\d+ \d+ \* \* 1$/');

    $ordenes = ordenesDe(pasosDe($workflow, 'test'));
    expect($ordenes)->toContain('gofmt -l')
        ->toContain('go vet ./...')
        ->toContain('go test -race ./...')
        ->toContain('go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...');
});

it('data-py corre al integrar en develop y por calendario, con uv de la imagen base y pip-audit', function (): void {
    $workflow = workflowDeCi('data-py');
    $on = disparadoresDe($workflow);

    expect($on['pull_request']['branches'])->toContain('develop')->toContain('main');
    expect($on['push']['branches'])->toContain('develop');
    expect($on)->toHaveKey('workflow_dispatch');
    expect($on['schedule'][0]['cron'] ?? '')->toMatch('/^\d+ \d+ \* \* 1$/');

    $pasos = pasosDe($workflow, 'calidad');
    expect(ordenesDe($pasos))->toContain('uv sync --locked')
        ->toContain('uv run mypy')
        ->toContain('uv run pip-audit');

    $uv = array_values(array_filter($pasos, fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'astral-sh/setup-uv@')));
    expect($uv)->toHaveCount(1);
    expect((string) $uv[0]['with']['version'])->toBe('0.13.8');
});

it('base-images corre en PR y en push a develop, y nunca en push a main (publicaría en cada cambio)', function (): void {
    $on = disparadoresDe(workflowDeCi('base-images'));

    expect($on['pull_request']['branches'])->toContain('develop')->toContain('main');
    expect($on['push']['branches'])->toBe(['develop']);
    expect($on)->toHaveKey('workflow_dispatch')->toHaveKey('schedule');
});
```

**2. Cambios:**

(a) `.github/workflows/gateway-go.yml`:
 - Reemplazar exactamente `  workflow_dispatch:\n  push:` por:

```yaml
  workflow_dispatch:
  # Semanal: un aviso de govulncheck nace sin que cambie el código.
  schedule:
    - cron: '41 5 * * 1'
  push:
```

 - En `push:` (línea 6) cambiar `    branches: [main]` por `    branches: [main, develop]`.
 - Reemplazar exactamente:

```yaml
      - name: Compilar binario hefesto-gw
        run: go build ./cmd/hefesto-gw
```

por:

```yaml
      - name: Compilar binario hefesto-gw
        run: go build ./cmd/hefesto-gw

      # Vulnerabilidades conocidas en las dependencias Y en la biblioteca
      # estándar de la versión de Go de go.mod, solo las que el código alcanza.
      # `go run paquete@versión` baja el código fuente de esa versión exacta del
      # proxy de módulos (verificado contra sum.golang.org); no hay instalador.
      - name: Vulnerabilidades (govulncheck)
        run: go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...
```

(b) `.github/workflows/data-py.yml`:
 - Reemplazar exactamente `  workflow_dispatch:\n  push:` por:

```yaml
  workflow_dispatch:
  # Semanal: pip-audit consulta avisos que aparecen sin que cambie uv.lock.
  schedule:
    - cron: '53 5 * * 1'
  push:
```

 - En `push:` (línea 6) cambiar `    branches: [main]` por `    branches: [main, develop]`.

(c) `.github/workflows/base-images.yml`: reemplazar exactamente `  workflow_dispatch:\n  pull_request:` por:

```yaml
  workflow_dispatch:
  # Solo develop, nunca main: el job `publicar` publica cuando el evento no es
  # un PR y la rama es main, así que un push a main publicaría en cada cambio.
  # En develop solo corre `construir`, que no escribe nada.
  push:
    branches: [develop]
    paths:
      - 'docker/base/**'
      - '.github/workflows/base-images.yml'
      - 'tools/dev/base-images.sh'
  pull_request:
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-ci-nucleo 5 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo tests/Feature/CiDelNucleoTest.php'` → fallan los tres casos nuevos.
- Verde: `bash $S/verificar.sh v6-ci-nucleo 5 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo tests/Feature/CiDelNucleoTest.php tests/Generador/ImagenesBaseTest.php && actionlint && bash tools/security/check-workflow-policy.sh && bash tools/security/check-toolchain-pins.sh && ./vendor/bin/pint --test tests/Feature/CiDelNucleoTest.php'`
- Comandos que el job corre, ya verificados y que el constructor reejecuta: `bash $S/verificar.sh v6-ci-nucleo 5 'cd gateway-go && go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...'` → `No vulnerabilities found.` (necesita red); `bash $S/verificar.sh v6-ci-nucleo 5 'cd data-py && uv tool run uv@0.13.8 sync --locked --no-install-project'` → sale 0 (el lock es compatible con uv 0.13.8).
- Salida esperada del Pest: al menos 20 passed en el archivo nuevo.

Criterios de aceptación: Pest, `actionlint`, política, versiones y `ImagenesBaseTest` salen 0; `base-images.yml` conserva `schedule`, `workflow_dispatch`, `pull_request` y el job `publicar` sin cambios.

## Tarea 6

**Documentar las decisiones en `docs/IMAGENES-BASE.md`.**

Archivos: `docs/IMAGENES-BASE.md` (editar).

En la sección `## Pendiente (carriles posteriores)`, reemplazar exactamente el párrafo:

```markdown
Tras la primera publicación: el `Dockerfile` raíz y los `docker-compose*.yml` pasan a usar
`hefesto-php-runtime`, y los workflows `core-rs.yml`, `gateway-go.yml` y `data-py.yml` pasan a correr
dentro de `hefesto-kernel-build` / `hefesto-data-runtime`. Hasta entonces, `docker/base/` y el workflow no
viajan a los proyectos generados (`generador/Operaciones/Exclusiones.php`).
```

por:

```markdown
Tras la primera publicación: el `Dockerfile` raíz y los `docker-compose*.yml` pasan a usar
`hefesto-php-runtime`. Hasta entonces, `docker/base/` y el workflow no viajan a los proyectos generados
(`generador/Operaciones/Exclusiones.php`).

## Los workflows del núcleo no corren dentro de estas imágenes (decisión del 2026-11-14)

`core-rs.yml`, `core-wasm.yml`, `gateway-go.yml` y `data-py.yml` corren directamente en `ubuntu-24.04`, sin
`container:`. Motivos: la imagen `hefesto-kernel-build` aún no está publicada y construirla en cada corrida
cuesta más que el job; corre como usuario `builder` y no trae Node (lo necesita `core-wasm.yml`) ni PHP (lo
necesita la prueba de interoperabilidad de `core-rs.yml`); y lo que importa de la reproducibilidad, la
versión de rustc, Go, Python, uv y wasm-bindgen, ya queda fijado por `core-rs/rust-toolchain.toml`,
`gateway-go/go.mod`, `data-py/pyproject.toml`, `setup-uv` y el `--version` de `cargo install`.

Lo que se vigila es que esos pines no se separen de los de las imágenes:
`tools/security/check-toolchain-pins.sh` (corre en el job `policy` de `supply-chain.yml`, en cada PR) falla si
Rust, Go, Python, uv o wasm-bindgen difieren entre el workflow, el manifiesto del proyecto y la imagen base, o
si algún workflow hospedado vuelve a `ubuntu-latest`. Su prueba es `tools/security/check-toolchain-pins.test.sh`.
Cuando la imagen esté publicada, firmada y verificada, mover los jobs a `container:` es una decisión aparte, con
su propio PR.

## Versión del runner

Todos los workflows hospedados usan `ubuntu-24.04` y no `ubuntu-latest`: la etiqueta `latest` se movió a 26.04
y rompió el CI de otro repo del ecosistema. Subir de versión es un cambio explícito y en su propio commit.
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-ci-nucleo 6 --rojo 'grep -q "## Los workflows del núcleo no corren dentro de estas imágenes" docs/IMAGENES-BASE.md'` → sale 1.
- Verde: `bash $S/verificar.sh v6-ci-nucleo 6 'grep -q "## Los workflows del núcleo no corren dentro de estas imágenes" docs/IMAGENES-BASE.md && grep -q "## Versión del runner" docs/IMAGENES-BASE.md && git diff --stat -- docs/IMAGENES-BASE.md'`

Criterios de aceptación: el párrafo viejo ya no está (se comprueba mirando el diff: las únicas líneas eliminadas son las cuatro del párrafo original); ningún test PHP lee este archivo (`grep -rn IMAGENES-BASE tests` no imprime nada).

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh v6-ci-nucleo final 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh ci_nucleo_final tests/Feature/CiDelNucleoTest.php tests/Generador/ImagenesBaseTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/Nucleo'
bash $S/verificar.sh v6-ci-nucleo final 'actionlint && bash tools/security/check-workflow-policy.sh && bash tools/security/check-toolchain-pins.test.sh && bash tools/security/check-toolchain-pins.sh && ./vendor/bin/pint --test tests/Feature/CiDelNucleoTest.php'
bash $S/verificar.sh v6-ci-nucleo final 'cargo fmt --manifest-path core-rs/Cargo.toml --all -- --check && cargo test --manifest-path core-rs/Cargo.toml --workspace --locked --release'
bash $S/verificar.sh v6-ci-nucleo final 'red-team-fuzzer .'
bash $S/verificar.sh v6-ci-nucleo final 'universal-pattern-detector --with-semgrep .'
```

Los cinco tienen que salir 0 (el primero: unos 340 passed, al menos; comprobado el 2026-11-14 con todos los cambios aplicados: 341 passed). `git status --short` limpio salvo lo commiteado; `git diff origin/develop --stat` solo debe listar los archivos de este plan.

## Fuera de alcance

- Publicar imágenes a un registro, firmar con Cosign, correr los jobs dentro de `container:` (decidido arriba: no).
- Los cuatro workflows de `presets/*/archivos/.github/workflows/` (`consola.yml`, `terreno-cloudflare-pages.yml`, `python-fastapi.yml`, `astro-cloudflare-pages.yml`) también usan `ubuntu-latest`: viajan a proyectos generados y los cubren otras pruebas de presets; se corrigen en un carril aparte.
- `ci.yml`: su `push` solo a `main`, su Node `'24'` en el job E2E y cualquier otro cambio que no sea `runs-on`. `desplegar.yml`, `migrar.yml` y `preview.yml` (salvo `runs-on`).
- Cachés de dependencias (`actions/cache`) para `cargo install`: se acepta el costo de compilar `cargo-audit` y `wasm-bindgen-cli` en cada corrida hasta que exista la imagen publicada.
- Cambiar versiones de Rust, Go, Python, Node, wasm-bindgen o de cualquier dependencia; tocar código del núcleo (`core-rs/crates`, `gateway-go/internal`, `data-py/src`); `cargo deny`, `cargo vet`, `cargo mutants`, cobertura.
- `--deny warnings` en `cargo audit` (los avisos `unmaintained` solo se informan).
- Subir `ubuntu-24.04` a otra versión.

PLAN_LISTO
