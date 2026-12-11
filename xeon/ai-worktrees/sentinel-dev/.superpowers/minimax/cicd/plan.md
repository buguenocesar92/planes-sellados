# Plan: CI en las VMs del Xeon y CD por timer en el host (carril `cicd`, slug `cicd`)

Rama `feature/cicd` (desde `develop`, `fe3a2cc`), worktree `/home/cesar/Dev/worktrees/hhs-cicd`. Solo se
crean archivos en `.github/` y `scripts/` (raíz del repo). Nada en `services/`, `web/`, `deploy/`,
`config/` ni `docs/`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

**Qué existe.** El repo no tiene `.github/` ni `scripts/` (`ls` en la raíz: `config deploy docs services
web`). El código de los seis carriles ya está en `develop`. La sección «Contrato v2» de
`docs/contracts/contratos.md:114-170` no toca `.github/` ni `scripts/`: este carril no implementa ningún
punto del contrato, entrega la integración continua y el despliegue que pidió el arquitecto.

**Qué valida el CI (cada comando corrido en este Xeon el 22-nov sobre `fe3a2cc`, con
`UV_PROJECT_ENVIRONMENT` fuera del worktree):**

| Job | Directorio | Comandos | Resultado |
|---|---|---|---|
| core | `services/core` | `uv sync --extra dev --locked`, `ruff check .`, `ruff format --check .`, `mypy --strict src`, `pytest -q` | 364 tests, todo en verde |
| bot | `services/bot` | ídem, `mypy --strict src` | 207 tests, verde |
| voice | `services/voice` | ídem, `mypy --strict src tests` | 173 tests, verde |
| agent | `services/agent` | ídem, `mypy --strict src` | 154 tests, verde |
| deploy | `deploy` | ídem, `mypy --strict .` | 125 tests, verde |
| web | `web` | `node --test "tests/*.test.js"` (Node 22) | 107 tests, verde |

- El objetivo de mypy va explícito por servicio porque no es uniforme: `services/agent/pyproject.toml:72-75`
  y `deploy/pyproject.toml:36-38` no declaran `files`, así que `mypy --strict` a secas sale 2 («Missing
  target»); en agent `mypy --strict src tests` da 13 errores (los tests no están tipados en estricto:
  `services/agent/pyproject.toml:66-67` les quita `ANN`), `src` pasa. voice sí tipa sus tests
  (`services/voice/pyproject.toml:73-77`).
- `deploy/tests/test_compose.py:64-68` usa `docker compose ... config`: solo resuelve el YAML, no construye
  ni levanta nada. La imagen de las VMs trae `docker.io` y `docker-compose-v2`
  (`~/Dev/scripts/ci-xeon/guest/provisionar.sh:56`), además de `jq`, `python3`, `git` y `sudo` sin
  contraseña (`provisionar.sh:57-70`). No trae `uv`, `bats` ni `shellcheck`.
- `web/package.json` no tiene dependencias: no hay `npm install` ni caché de paquetes.

**Runner.** Variable de repositorio `RUNNER_CI=xeon` (comprobada con `gh api`); el repo ya está en
`CI_REPOS` de la instancia personal. Las VMs son de un solo job y no ven el host, la LAN ni Tailscale:
por eso el CD no puede vivir en el workflow. Referencia viva que se imita:
`/home/cesar/ai-quota-monitor/.github/workflows/ci.yml` (expresión de `runs-on`, permisos, concurrencia,
acciones por SHA) y `/home/cesar/ai-quota-monitor/scripts/cd_deploy.sh` (timer del host, CI verde por
commit, candado con `flock`, credencial solo en memoria, redacción).

**Acciones fijadas (SHA del commit al que resuelve el tag de la última release, `verified=true` según
`gh api repos/<acción>/commits/<tag>`, 22-nov):**

| Acción | Tag | SHA |
|---|---|---|
| `actions/checkout` | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| `astral-sh/setup-uv` | v10.4.0 | `1db35dd8eee11c5894872e0b383ae6c406cf738d` |
| `actions/setup-node` | v7.1.0 | `949feb2413d6458794dcd2491c4babbbce0c15c1` |

Entradas usadas, leídas del `action.yml` de cada SHA: `setup-uv` → `version`, `enable-cache`;
`setup-node` → `node-version`, `package-manager-cache`; `checkout` → `persist-credentials`. `uv` va en
`0.13.5` (la del Xeon, con la que se generaron los `uv.lock`).

**Herramientas del Xeon comprobadas:** `actionlint 1.7.7`, `shellcheck 0.9.0`, `bats 1.10.0`, `gh`,
`git`, `flock`, `docker compose v5.5.1` (`up` admite `--wait` y `--wait-timeout`), `python3`,
`red-team-fuzzer`, `universal-pattern-detector`. `gh run list` admite `--repo`, `--workflow`, `--branch`,
`--event`, `--commit`, `--limit` y `--json`; contra un repo real devuelve una lista con
`headSha`, `headBranch`, `event`, `status`, `conclusion`. `GH_TOKEN=<credencial> git -c credential.helper=
-c 'credential.helper=!gh auth git-credential' ls-remote https://github.com/buguenocesar92/hefesto-home-sentinel.git`
funcionó: la credencial no pasa por argv ni queda en el remoto.

**Por qué el CD no es una copia literal de la referencia.** `deploy/docker-compose.yml:49-52,80,106,152,211`
monta desde el checkout archivos que no se versionan (`config/.gitignore`, `deploy/.gitignore`,
`.gitignore:4`): `config/{cameras,relays,phrases,frigate}.yml`, `config/go2rtc.yaml`,
`deploy/mosquitto/passwd` y `secrets/voice_samples`. Si faltan, el motor crea directorios vacíos en su
lugar. Por eso el checkout de despliegue es persistente (un clon propio fuera de `~/Dev` que se deja
exactamente en el commit con `checkout --force --detach` + `clean -fd`, que respeta lo ignorado) y el
script no despliega mientras falte esa configuración del sitio. El `name: sentinel` de
`deploy/docker-compose.yml:13` queda tapado por `-p hefesto-home-sentinel`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son un workflow declarativo, un script lineal de una
  pasada y un instalador: no hay tres casos concretos ni acoplamiento probado que justifiquen un patrón.

## Tarea 1 — Workflow de CI

**Archivos:** `scripts/tests/ci_workflow.bats` (nuevo, primero) y `.github/workflows/ci.yml` (nuevo).

**Test (completo), `scripts/tests/ci_workflow.bats`:**

```bash
#!/usr/bin/env bats
# ci_workflow.bats: la forma de .github/workflows/ci.yml que no se puede romper
# sin que se note (permisos mínimos, acciones fijadas por SHA, sin secretos,
# tiempo acotado por job, el smoke de docker fuera del CI y el job gate).
bats_require_minimum_version 1.5.0

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  WF="$RAIZ/.github/workflows/ci.yml"
}

# Los nombres de los jobs: las claves con dos espacios de sangría bajo `jobs:`.
jobs_del_workflow() {
  awk '/^jobs:/{en=1; next} en && /^  [a-z_]+:[[:space:]]*$/{sub(/:.*/, "", $1); print $1}' "$WF"
}

@test "el workflow existe y es YAML válido" {
  [ -f "$WF" ]
  if command -v actionlint >/dev/null 2>&1; then
    run actionlint "$WF"
    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  else
    run python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1], encoding="utf-8"))' "$WF"
    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  fi
}

@test "permisos mínimos: solo contents: read y ningún write" {
  grep -qE '^permissions:[[:space:]]*$' "$WF"
  grep -qE '^  contents: read[[:space:]]*$' "$WF"
  run ! grep -qE ':[[:space:]]*write([[:space:]]|$)' "$WF"
  run ! grep -q 'write-all' "$WF"
}

@test "toda acción va fijada por SHA de 40 hex con su tag en comentario" {
  [ "$(grep -cE '^[[:space:]]*-?[[:space:]]*uses:' "$WF")" -ge 5 ]
  run grep -E '^[[:space:]]*-?[[:space:]]*uses:' "$WF"
  while IFS= read -r linea; do
    [[ "$linea" =~ uses:\ [A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+@[0-9a-f]{40}\ \#\ v[0-9]+\.[0-9]+\.[0-9]+$ ]] \
      || { echo "sin fijar por SHA: $linea"; return 1; }
  done <<<"$output"
}

@test "las acciones son las verificadas el 2026-11-22" {
  grep -q 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1' "$WF"
  grep -q 'astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0' "$WF"
  grep -q 'actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0' "$WF"
}

@test "no usa secretos ni deja el token en el checkout" {
  run ! grep -qE 'secrets\.|GITHUB_TOKEN|github\.token' "$WF"
  [ "$(grep -c 'actions/checkout@' "$WF")" -eq "$(grep -c 'persist-credentials: false' "$WF")" ]
}

@test "se dispara con push a develop, main y feature/** y con pull_request" {
  grep -qF "branches: [main, develop, 'feature/**']" "$WF"
  grep -qE '^  pull_request:' "$WF"
  run ! grep -q 'pull_request_target' "$WF"
}

@test "concurrencia por rama con cancel-in-progress" {
  grep -qF 'group: ci-${{ github.ref }}' "$WF"
  grep -qE '^  cancel-in-progress: true' "$WF"
}

@test "los jobs son servicios, deploy, web, scripts y gate" {
  run jobs_del_workflow
  [ "$output" = "servicios
deploy
web
scripts
gate" ] || { echo "$output"; return 1; }
}

@test "cada job tiene timeout-minutes y el runner sale de RUNNER_CI" {
  local n
  n="$(jobs_del_workflow | wc -l)"
  [ "$(grep -cE '^    timeout-minutes: [0-9]+[[:space:]]*$' "$WF")" -eq "$n" ]
  [ "$(grep -cE '^    runs-on: ' "$WF")" -eq "$n" ]
  [ "$(grep -cF "runs-on: \${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}" "$WF")" -eq "$n" ]
}

@test "la matriz cubre core, bot, voice y agent con uv, ruff, mypy --strict y pytest" {
  local s
  for s in core bot voice agent; do
    grep -qE "^          - servicio: $s[[:space:]]*$" "$WF"
  done
  grep -q 'fail-fast: false' "$WF"
  grep -q 'uv sync --extra dev --locked' "$WF"
  grep -q 'ruff check \.' "$WF"
  grep -q 'ruff format --check \.' "$WF"
  grep -q 'mypy --strict' "$WF"
  grep -q 'pytest -q' "$WF"
}

@test "web corre con node 22 y la suite de node --test" {
  grep -qE 'node-version: "22"' "$WF"
  grep -qF 'node --test "tests/*.test.js"' "$WF"
}

@test "el CI no construye ni levanta contenedores" {
  run ! grep -qE 'docker (compose )?(up|build|run|start)|docker-compose' "$WF"
}

@test "gate depende de todos los demás y falla si alguno no terminó en verde" {
  grep -qE '^    needs: \[servicios, deploy, web, scripts\][[:space:]]*$' "$WF"
  grep -qF "RESULTADOS: \${{ join(needs.*.result, ' ') }}" "$WF"
  grep -qF '[ "$r" = "success" ] || exit 1' "$WF"
  grep -qF 'if: ${{ !cancelled() }}' "$WF"
}
```

**Contenido exacto de `.github/workflows/ci.yml`** (validado con `actionlint`, salida 0):

```yaml
name: CI

on:
  workflow_dispatch:
  push:
    branches: [main, develop, 'feature/**']
  pull_request:

# Mínimo privilegio: el token del job solo lee el repositorio. Ningún paso
# escribe nada y el workflow no usa credenciales de ningún tipo.
permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

# Runner: VMs efímeras del Xeon (etiqueta xeon-ci) si la variable de repositorio
# RUNNER_CI vale `xeon`; si no, `ubuntu-latest`. Una PR desde un fork va SIEMPRE
# a GitHub: un fork no corre código en el runner propio.
#
# El despliegue NO está acá: las VMs no ven el host, la LAN ni Tailscale, y no
# deben levantar el stack. Lo hace scripts/cd_deploy.sh desde un timer de
# `systemd --user` en el host, y solo cuando este workflow terminó en verde
# para el commit de main.
#
# Las acciones van fijadas al commit (verificado), no al tag: el comentario al
# lado es el tag que resolvía a ese SHA el 2026-11-22.
jobs:
  servicios:
    name: ${{ matrix.servicio }}
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    timeout-minutes: 20
    strategy:
      fail-fast: false
      matrix:
        include:
          - servicio: core
            mypy: src
          - servicio: bot
            mypy: src
          - servicio: voice
            mypy: src tests
          - servicio: agent
            mypy: src
    defaults:
      run:
        working-directory: services/${{ matrix.servicio }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
        with:
          version: "0.13.5"
          enable-cache: false
      - name: Dependencias
        run: uv sync --extra dev --locked
      - name: ruff check
        run: uv run --no-sync ruff check .
      - name: ruff format
        run: uv run --no-sync ruff format --check .
      - name: mypy
        run: uv run --no-sync mypy --strict ${{ matrix.mypy }}
      - name: pytest
        run: uv run --no-sync pytest -q -p no:cacheprovider

  # Suite de contrato del despliegue. Usa `docker compose config`, que solo
  # resuelve el YAML: no construye ni levanta ningún contenedor.
  deploy:
    name: deploy
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    timeout-minutes: 15
    defaults:
      run:
        working-directory: deploy
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
        with:
          version: "0.13.5"
          enable-cache: false
      - name: Dependencias
        run: uv sync --extra dev --locked
      - name: ruff check
        run: uv run --no-sync ruff check .
      - name: ruff format
        run: uv run --no-sync ruff format --check .
      - name: mypy
        run: uv run --no-sync mypy --strict .
      - name: pytest
        run: uv run --no-sync pytest -q -p no:cacheprovider

  web:
    name: web
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    timeout-minutes: 10
    defaults:
      run:
        working-directory: web
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: "22"
          package-manager-cache: false
      - name: node --test
        run: node --test "tests/*.test.js"

  # Los scripts del CD y la forma de este mismo workflow. bats y shellcheck no
  # vienen en la imagen de las VMs: se instalan con apt (sudo sin contraseña,
  # igual que en ubuntu-latest).
  scripts:
    name: scripts
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: bats y shellcheck
        run: |
          if ! command -v bats >/dev/null 2>&1 || ! command -v shellcheck >/dev/null 2>&1; then
            sudo apt-get update -qq
            sudo apt-get install -y -qq --no-install-recommends bats shellcheck
          fi
      - name: shellcheck
        run: shellcheck scripts/*.sh
      - name: bats
        run: bats scripts/tests

  # El tren de merge mira este job: verde solo si todos los demás lo están.
  gate:
    name: gate
    if: ${{ !cancelled() }}
    needs: [servicios, deploy, web, scripts]
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    timeout-minutes: 5
    steps:
      - name: Todos los jobs en verde
        env:
          RESULTADOS: ${{ join(needs.*.result, ' ') }}
        run: |
          echo "resultados: $RESULTADOS"
          for r in $RESULTADOS; do
            [ "$r" = "success" ] || exit 1
          done
```

**Verificación:**

1. Rojo: `bash $S/verificar.sh cicd 1 --rojo 'bats scripts/tests/ci_workflow.bats'` → fallan los 13
   (no existe el workflow); `verificar.sh` sale 0.
2. Verde: `bash $S/verificar.sh cicd 1 'actionlint .github/workflows/ci.yml && bats scripts/tests/ci_workflow.bats'`
   → `actionlint` sin salida, `13 tests, 0 failures`; salida 0.

**Criterios de aceptación:** permisos `contents: read` y nada más; las tres acciones por SHA con su tag
en comentario; ningún secreto; `timeout-minutes` en los cinco jobs; el runner sale de `RUNNER_CI` y una PR
de fork va a `ubuntu-latest`; ningún paso construye ni levanta contenedores; `gate` depende de los otros
cuatro y falla si alguno no terminó en `success`. Commit: `git commit --only -- .github scripts/tests/ci_workflow.bats`.

## Tarea 2 — `scripts/cd_deploy.sh`

**Archivos:** `scripts/tests/cd_deploy.bats` (nuevo, primero) y `scripts/cd_deploy.sh` (nuevo, modo 755:
`chmod +x` y, si hace falta, `git update-index --chmod=+x`).

**Contrato.** Variables (todas con defecto, sobreescribibles por entorno): `HHS_REPO`
(`buguenocesar92/hefesto-home-sentinel`), `HHS_ORIGEN` (`https://github.com/$HHS_REPO.git`), `HHS_RAMA`
(`main`), `HHS_WORKFLOW` (`ci.yml`), `HHS_DIR` (`$HOME/.local/share/hefesto-home-sentinel/checkout`),
`HHS_ENV_FILE` (`$HOME/.config/hefesto-home-sentinel/deploy.env`), `HHS_ESTADO_DIR`
(`$HOME/.local/state/hefesto-home-sentinel`), `HHS_ESPERA_S` (`600`), `GH_USER` (`buguenocesar92`). El
nombre del proyecto compose es una constante `readonly`, no una variable de entorno.

Orden y salidas (los textos entre comillas son los que comprueban los tests):

| Paso | Condición | Efecto |
|---|---|---|
| 1 | variable inválida, ruta no absoluta o `HHS_DIR` bajo `$HOME/Dev/` | stderr «no puede vivir en ~/Dev» (u otro motivo), salida 2 |
| 2 | `flock -n` sobre `$HHS_ESTADO_DIR/cd.lock` ocupado | «otro despliegue está en curso», salida 0, sin llamar a nada |
| 3 | no existe `HHS_ENV_FILE` | «aviso: no existe <ruta> … no se despliega», salida 0, sin llamar a git, gh ni docker |
| 3 | `HHS_ENV_FILE` con permisos de grupo u otros | «permisos abiertos», salida 1 |
| 4 | falta un binario o `gh auth token --user "$GH_USER"` no da credencial | salida 1 |
| 5 | no hay `$HHS_DIR/.git` | `git clone --branch main` del origen |
| 5 | el remoto `origin` del checkout no es `HHS_ORIGEN` | «no es un checkout de», salida 1 |
| 5 | `fetch` de `origin/main` falla | salida 1 (stderr de git redactado) |
| 6 | `desplegado` == commit de origin | «no hay nada que hacer», salida 0, sin consultar el CI |
| 6 | `fallido` == commit de origin | «ya falló», salida 0 |
| 7 | falta alguna ruta de `REQUISITOS` | «aviso: falta configuración del sitio … (lista)», salida 0 |
| 8 | `gh run list` falla o no devuelve una lista JSON | salida 1 (stderr de gh redactado: `[REDACTED]`) |
| 8 | CI distinto de `success` | «no está en verde (<failure\|pendiente\|sin-corrida\|…>)», salida 0 |
| 9 | despliegue correcto | escribe `desplegado`, borra `fallido`, «desplegado <sha7>», aviso Telegram, salida 0 |
| 10 | falla y hay versión anterior que vuelve a levantar | escribe `fallido`, checkout en la anterior, salida 5 |
| 10 | falla y no hay versión anterior sana | escribe `fallido`, salida 6 |

Reglas de seguridad que no se negocian: la credencial vive solo en una variable del proceso (nunca en
argv, en la URL del remoto, en un archivo ni en un log); el archivo de entorno no se lee, no se imprime y
solo se pasa por ruta a `--env-file`; toda llamada a docker es `docker compose -p hefesto-home-sentinel
--env-file … -f <checkout>/deploy/docker-compose.yml up …` (ningún `down`, `rm`, `prune`); el estado son
dos archivos de texto con un SHA validado por `^[0-9a-f]{40}$`; `umask 077`; sin `eval`; nunca
`gh auth switch`.

**Test (completo), `scripts/tests/cd_deploy.bats`:**

```bash
#!/usr/bin/env bats
# cd_deploy.bats: contrato del despliegue continuo de hefesto-home-sentinel.
#
# git es de verdad (un origen bare por test) detrás de un envoltorio que anota
# cada llamada; GitHub (gh), Docker y el aviso por Telegram son dobles en el
# PATH que anotan su llamada en $STUB_LOG. Nada sale de $BATS_TEST_TMPDIR.
bats_require_minimum_version 1.5.0

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  SCRIPT="$RAIZ/scripts/cd_deploy.sh"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export STUB_DOCKER_CONTEO="$BATS_TEST_TMPDIR/docker.cont"
  export STUB_GH_CRED="cred-falsa-de-prueba"
  export STUB_GH_RUNS='[]'
  unset STUB_GH_FALLA STUB_GH_SIN_SESION STUB_DOCKER_FALLA
  STUB_GIT_REAL="$(command -v git)"
  export STUB_GIT_REAL

  export HOME="$BATS_TEST_TMPDIR/home"
  export HHS_ORIGEN="$BATS_TEST_TMPDIR/origen.git"
  export HHS_DIR="$BATS_TEST_TMPDIR/despliegue/checkout"
  export HHS_ENV_FILE="$BATS_TEST_TMPDIR/sitio/deploy.env"
  export HHS_ESTADO_DIR="$BATS_TEST_TMPDIR/estado"
  export GH_USER="cuenta_de_prueba"
  export GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_SYSTEM=/dev/null
  mkdir -p "$HOME" "$BATS_TEST_TMPDIR/sitio"

  crear_dobles
  crear_origen
  : > "$STUB_LOG"
}

crear_dobles() {
  local b="$BATS_TEST_TMPDIR/bin"
  mkdir -p "$b"
  cat > "$b/git" <<'EOF'
#!/usr/bin/env bash
echo "git $*" >> "$STUB_LOG"
exec "$STUB_GIT_REAL" "$@"
EOF
  cat > "$b/gh" <<'EOF'
#!/usr/bin/env bash
echo "gh $*" >> "$STUB_LOG"
if [[ "$1 $2" == "auth token" ]]; then
  [[ -z "${STUB_GH_SIN_SESION:-}" ]] || exit 1
  printf '%s\n' "$STUB_GH_CRED"
  exit 0
fi
if [[ -n "${STUB_GH_FALLA:-}" ]]; then
  echo "HTTP 401: credencial rechazada ${GH_TOKEN-}" >&2
  exit 1
fi
printf '%s\n' "$STUB_GH_RUNS"
EOF
  cat > "$b/docker" <<'EOF'
#!/usr/bin/env bash
echo "docker $*" >> "$STUB_LOG"
n=$(( $(cat "$STUB_DOCKER_CONTEO" 2>/dev/null || echo 0) + 1 ))
echo "$n" > "$STUB_DOCKER_CONTEO"
case "${STUB_DOCKER_FALLA:-}" in
  todas) exit 1 ;;
  primera) [[ "$n" -ne 1 ]] || exit 1 ;;
esac
exit 0
EOF
  cat > "$b/avisar-telegram" <<'EOF'
#!/usr/bin/env bash
echo "avisar-telegram $*" >> "$STUB_LOG"
EOF
  chmod +x "$b"/*
  export PATH="$b:$PATH"
}

# Un origen bare con un commit en main y un clon de trabajo para avanzarlo.
crear_origen() {
  local t="$BATS_TEST_TMPDIR/trabajo"
  "$STUB_GIT_REAL" init --quiet --bare -b main "$HHS_ORIGEN"
  "$STUB_GIT_REAL" init --quiet -b main "$t"
  "$STUB_GIT_REAL" -C "$t" config user.email "cd@prueba.invalid"
  "$STUB_GIT_REAL" -C "$t" config user.name "cd de prueba"
  "$STUB_GIT_REAL" -C "$t" remote add origin "$HHS_ORIGEN"
  mkdir -p "$t/deploy" "$t/config"
  printf 'services: {}\n' > "$t/deploy/docker-compose.yml"
  printf 'cameras: {}\n' > "$t/config/cameras.yml.example"
  printf 'version 1\n' > "$t/version.txt"
  printf 'config/*.yml\nconfig/*.yaml\ndeploy/mosquitto/\nsecrets/\n' > "$t/.gitignore"
  "$STUB_GIT_REAL" -C "$t" add -A
  "$STUB_GIT_REAL" -C "$t" commit --quiet -m "primera versión"
  "$STUB_GIT_REAL" -C "$t" push --quiet origin main
}

sha_origen() { "$STUB_GIT_REAL" -C "$BATS_TEST_TMPDIR/trabajo" rev-parse HEAD; }

nuevo_commit() {
  local t="$BATS_TEST_TMPDIR/trabajo"
  printf 'version %s\n' "$RANDOM$RANDOM" > "$t/version.txt"
  "$STUB_GIT_REAL" -C "$t" commit --quiet -am "otra versión"
  "$STUB_GIT_REAL" -C "$t" push --quiet origin main
}

crear_env() {
  printf 'CLAVE_INERTE=valor-que-no-debe-salir\n' > "$HHS_ENV_FILE"
  chmod 600 "$HHS_ENV_FILE"
}

# El checkout de despliegue ya clonado y con la configuración del sitio.
sitio_configurado() {
  crear_env
  "$STUB_GIT_REAL" clone --quiet "$HHS_ORIGEN" "$HHS_DIR"
  mkdir -p "$HHS_DIR/deploy/mosquitto" "$HHS_DIR/secrets/voice_samples"
  local f
  for f in cameras.yml relays.yml phrases.yml go2rtc.yaml frigate.yml; do
    printf 'sitio: real\n' > "$HHS_DIR/config/$f"
  done
  printf 'usuario:hash\n' > "$HHS_DIR/deploy/mosquitto/passwd"
}

# ci SHA ESTADO CONCLUSIÓN [EVENTO]: la respuesta de `gh run list --json`.
ci() {
  local conclusion="\"$3\""
  [[ -n "$3" ]] || conclusion="null"
  STUB_GH_RUNS="[{\"headSha\":\"$1\",\"headBranch\":\"main\",\"event\":\"${4:-push}\",\"status\":\"$2\",\"conclusion\":$conclusion}]"
  export STUB_GH_RUNS
}

llamadas() { grep -c "^$1 " "$STUB_LOG" || true; }

@test "sin archivo de entorno no despliega: sale 0 con un aviso y no llama a nada" {
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"aviso: no existe $HHS_ENV_FILE"* ]]
  [[ "$output" == *"no se despliega"* ]]
  [ ! -s "$STUB_LOG" ]
  [ ! -e "$HHS_DIR" ]
}

@test "un archivo de entorno legible por otros se rechaza con salida 1" {
  crear_env
  chmod 644 "$HHS_ENV_FILE"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"permisos abiertos"* ]]
  [ "$(llamadas docker)" -eq 0 ]
}

@test "la primera corrida clona el checkout y, sin la configuración del sitio, no despliega" {
  crear_env
  ci "$(sha_origen)" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ -f "$HHS_DIR/deploy/docker-compose.yml" ]
  [[ "$output" == *"aviso: falta configuración del sitio"* ]]
  [[ "$output" == *"config/cameras.yml"* ]]
  [[ "$output" == *"deploy/mosquitto/passwd"* ]]
  [ "$(llamadas docker)" -eq 0 ]
  [ ! -e "$HHS_ESTADO_DIR/desplegado" ]
}

@test "con CI verde y commit nuevo despliega una vez, con el comando exacto" {
  sitio_configurado
  nuevo_commit
  local sha
  sha="$(sha_origen)"
  ci "$sha" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(llamadas docker)" -eq 1 ]
  grep -qxF "docker compose -p hefesto-home-sentinel --env-file $HHS_ENV_FILE -f $HHS_DIR/deploy/docker-compose.yml up -d --build --wait --wait-timeout 600" "$STUB_LOG"
  [ "$("$STUB_GIT_REAL" -C "$HHS_DIR" rev-parse HEAD)" = "$sha" ]
  [ "$(cat "$HHS_ESTADO_DIR/desplegado")" = "$sha" ]
  [[ "$output" == *"desplegado ${sha:0:7}"* ]]
  grep -qxF "avisar-telegram hefesto-home-sentinel: desplegado ${sha:0:7}" "$STUB_LOG"
}

@test "consulta el CI de ese commit con la cuenta personal y el repositorio explícito" {
  sitio_configurado
  local sha
  sha="$(sha_origen)"
  ci "$sha" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qxF "gh auth token --user cuenta_de_prueba" "$STUB_LOG"
  grep -qxF "gh run list --repo buguenocesar92/hefesto-home-sentinel --workflow ci.yml --branch main --event push --commit $sha --limit 10 --json headSha,headBranch,event,status,conclusion" "$STUB_LOG"
  run ! grep -q "auth switch" "$STUB_LOG"
}

@test "con CI rojo no despliega" {
  sitio_configurado
  ci "$(sha_origen)" completed failure
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"no está en verde (failure)"* ]]
  [ "$(llamadas docker)" -eq 0 ]
  [ ! -e "$HHS_ESTADO_DIR/desplegado" ]
}

@test "con CI en curso no despliega" {
  sitio_configurado
  ci "$(sha_origen)" in_progress ""
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"no está en verde (pendiente)"* ]]
  [ "$(llamadas docker)" -eq 0 ]
}

@test "una corrida verde que no es de push a main, o de otro commit, no habilita el despliegue" {
  sitio_configurado
  ci "$(sha_origen)" completed success pull_request
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"(sin-corrida)"* ]]
  ci "0000000000000000000000000000000000000000" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"(sin-corrida)"* ]]
  [ "$(llamadas docker)" -eq 0 ]
}

@test "si GitHub no responde o responde basura no despliega y sale 1" {
  sitio_configurado
  STUB_GH_FALLA=1 run "$SCRIPT"
  [ "$status" -eq 1 ]
  STUB_GH_RUNS='esto no es json' run "$SCRIPT"
  [ "$status" -eq 1 ]
  STUB_GH_SIN_SESION=1 run "$SCRIPT"
  [ "$status" -eq 1 ]
  [ "$(llamadas docker)" -eq 0 ]
}

@test "el mismo commit no se vuelve a desplegar ni se vuelve a consultar su CI" {
  sitio_configurado
  ci "$(sha_origen)" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  : > "$STUB_LOG"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"no hay nada que hacer"* ]]
  [ "$(llamadas docker)" -eq 0 ]
  run ! grep -q "^gh run list" "$STUB_LOG"
}

@test "un commit nuevo tras desplegar se despliega y el checkout queda limpio, con la configuración intacta" {
  sitio_configurado
  ci "$(sha_origen)" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  printf 'cambio local\n' > "$HHS_DIR/version.txt"
  printf 'basura\n' > "$HHS_DIR/sin-versionar.txt"
  nuevo_commit
  local sha
  sha="$(sha_origen)"
  ci "$sha" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(llamadas docker)" -eq 2 ]
  [ "$(cat "$HHS_ESTADO_DIR/desplegado")" = "$sha" ]
  [ -z "$("$STUB_GIT_REAL" -C "$HHS_DIR" status --porcelain)" ]
  [ ! -e "$HHS_DIR/sin-versionar.txt" ]
  [ "$(cat "$HHS_DIR/config/cameras.yml")" = "sitio: real" ]
  [ -f "$HHS_DIR/deploy/mosquitto/passwd" ]
  [ -d "$HHS_DIR/secrets/voice_samples" ]
}

@test "si el despliegue falla vuelve a la versión anterior, sale 5 y no reintenta ese commit" {
  sitio_configurado
  local anterior
  anterior="$(sha_origen)"
  ci "$anterior" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  nuevo_commit
  local sha
  sha="$(sha_origen)"
  ci "$sha" completed success
  rm -f "$STUB_DOCKER_CONTEO"
  : > "$STUB_LOG"
  STUB_DOCKER_FALLA=primera run "$SCRIPT"
  [ "$status" -eq 5 ] || { echo "$output"; return 1; }
  [ "$(llamadas docker)" -eq 2 ]
  [ "$(cat "$HHS_ESTADO_DIR/fallido")" = "$sha" ]
  [ "$(cat "$HHS_ESTADO_DIR/desplegado")" = "$anterior" ]
  [ "$("$STUB_GIT_REAL" -C "$HHS_DIR" rev-parse HEAD)" = "$anterior" ]
  : > "$STUB_LOG"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"ya falló"* ]]
  [ "$(llamadas docker)" -eq 0 ]
}

@test "si falla el primer despliegue y no hay versión anterior sale 6" {
  sitio_configurado
  ci "$(sha_origen)" completed success
  STUB_DOCKER_FALLA=todas run "$SCRIPT"
  [ "$status" -eq 6 ] || { echo "$output"; return 1; }
  [ "$(llamadas docker)" -eq 1 ]
  [ ! -e "$HHS_ESTADO_DIR/desplegado" ]
}

@test "con el candado tomado sale 0 sin hacer nada" {
  sitio_configurado
  ci "$(sha_origen)" completed success
  mkdir -p "$HHS_ESTADO_DIR"
  flock "$HHS_ESTADO_DIR/cd.lock" sleep 5 3>&- &
  local pid=$! i
  for i in $(seq 1 50); do
    flock -n "$HHS_ESTADO_DIR/cd.lock" true 2>/dev/null || break
    sleep 0.1
  done
  run "$SCRIPT"
  kill "$pid" 2>/dev/null || true
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"otro despliegue está en curso"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "nunca imprime la credencial de GitHub ni el contenido del archivo de entorno" {
  sitio_configurado
  ci "$(sha_origen)" completed success
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" != *"$STUB_GH_CRED"* ]]
  [[ "$output" != *"valor-que-no-debe-salir"* ]]
  nuevo_commit
  STUB_GH_FALLA=1 run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"[REDACTED]"* ]]
  [[ "$output" != *"$STUB_GH_CRED"* ]]
  run ! grep -q "$STUB_GH_CRED" "$STUB_LOG"
  run ! grep -rq "$STUB_GH_CRED" "$HHS_DIR/.git/config" "$HHS_ESTADO_DIR"
}

@test "toda llamada a docker es del proyecto compose propio" {
  sitio_configurado
  ci "$(sha_origen)" completed success
  run "$SCRIPT"
  nuevo_commit
  ci "$(sha_origen)" completed success
  rm -f "$STUB_DOCKER_CONTEO"
  STUB_DOCKER_FALLA=primera run "$SCRIPT"
  [ "$(llamadas docker)" -eq 3 ]
  run ! grep -vE "^docker compose -p hefesto-home-sentinel --env-file $HHS_ENV_FILE -f $HHS_DIR/deploy/docker-compose.yml up " <(grep '^docker ' "$STUB_LOG")
  run ! grep -qE "^docker .*(down|rm|prune|stop|kill)" "$STUB_LOG"
}

@test "rechaza un checkout de despliegue dentro de ~/Dev y uno que es de otro repositorio" {
  crear_env
  HHS_DIR="$HOME/Dev/personal/hefesto-home-sentinel" run "$SCRIPT"
  [ "$status" -eq 2 ]
  [[ "$output" == *"no puede vivir en ~/Dev"* ]]
  "$STUB_GIT_REAL" init --quiet -b main "$HHS_DIR"
  "$STUB_GIT_REAL" -C "$HHS_DIR" remote add origin "$BATS_TEST_TMPDIR/otro.git"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"no es un checkout de"* ]]
  [ "$(llamadas docker)" -eq 0 ]
}
```

**Implementación de referencia.** El arquitecto prototipó este script fuera del repo para comprobar que
los 17 tests son alcanzables (pasan los 17 y `shellcheck` sale 0). Se entrega como especificación
ejecutable: transcríbela; cualquier cambio tiene que conservar el contrato de arriba y los tests.

```bash
#!/usr/bin/env bash
# cd_deploy.sh: despliega hefesto-home-sentinel en el host cuando el CI está verde.
#
# Las VMs del CI no ven el host (ni la LAN ni Tailscale), así que el despliegue
# no puede salir de GitHub Actions: lo hace este script desde el timer
# hefesto-home-sentinel-cd.timer (systemd --user), cada 5 minutos.
#
# Reglas:
# - sin el archivo de entorno del despliegue no hace NADA (sale 0 con un aviso);
# - solo despliega un commit de origin/main cuya corrida de push del CI terminó
#   en verde (una pull_request, un workflow_dispatch o una corrida en curso no);
# - el checkout es propio (fuera de ~/Dev) y queda exactamente en ese commit;
# - el mismo commit no se despliega dos veces, y uno que falló no se reintenta;
# - solo toca el proyecto compose `hefesto-home-sentinel`;
# - nunca imprime la credencial de GitHub ni el contenido del archivo de entorno.
#
# Salida: 0 nada que hacer, falta configuración del sitio o despliegue hecho
#         1 error de entorno o de GitHub · 2 configuración inválida
#         5 el despliegue falló y se volvió a la versión anterior
#         6 el despliegue falló y no hay versión anterior sana
set -euo pipefail
umask 077

# Sin bus de sesión gh busca el llavero del escritorio y se cuelga: con el bus
# apuntando a la nada falla al instante y usa su archivo (como ci-xeon/config.sh).
export DBUS_SESSION_BUS_ADDRESS="${DBUS_SESSION_BUS_ADDRESS:-unix:path=/nonexistent}"
# Ningún git de este script pide credenciales por teclado.
export GIT_TERMINAL_PROMPT=0

readonly PROYECTO="hefesto-home-sentinel"
HHS_REPO="${HHS_REPO:-buguenocesar92/hefesto-home-sentinel}"
HHS_ORIGEN="${HHS_ORIGEN:-https://github.com/$HHS_REPO.git}"
HHS_RAMA="${HHS_RAMA:-main}"
HHS_WORKFLOW="${HHS_WORKFLOW:-ci.yml}"
HHS_DIR="${HHS_DIR:-$HOME/.local/share/$PROYECTO/checkout}"
HHS_ENV_FILE="${HHS_ENV_FILE:-$HOME/.config/$PROYECTO/deploy.env}"
HHS_ESTADO_DIR="${HHS_ESTADO_DIR:-$HOME/.local/state/$PROYECTO}"
HHS_ESPERA_S="${HHS_ESPERA_S:-600}"
GH_USER="${GH_USER:-buguenocesar92}"

# Lo que el compose monta desde el checkout y no está versionado: si falta, el
# motor crearía directorios vacíos en su lugar. Rutas relativas al checkout.
REQUISITOS=(
  config/cameras.yml config/relays.yml config/phrases.yml
  config/go2rtc.yaml config/frigate.yml
  deploy/mosquitto/passwd secrets/voice_samples
)

CRED_GH=""

log() { printf '%s %s\n' "$(date '+%F %T')" "$*"; }
error() { printf 'cd_deploy: %s\n' "$*" >&2; }
corta() { printf '%s' "${1:0:7}"; }

# redactar TEXTO: quita credenciales de un texto ajeno (stderr de gh o de git).
redactar() {
  local texto="$1"
  texto="$(printf '%s' "$texto" | sed -E \
    -e 's#(://)[^/@[:space:]]+@#\1[REDACTED]@#g' \
    -e 's/github_pat_[A-Za-z0-9_]+/[REDACTED]/g' \
    -e 's/gh[pousr]_[A-Za-z0-9_]+/[REDACTED]/g')"
  if [[ -n "$CRED_GH" ]]; then
    texto="${texto//"$CRED_GH"/[REDACTED]}"
  fi
  printf '%s' "$texto"
}

# avisar MENSAJE: aviso opcional por Telegram (solo estado y nombres). Nunca
# cambia la salida del script.
avisar() {
  command -v avisar-telegram >/dev/null 2>&1 || return 0
  avisar-telegram "$1" >/dev/null 2>&1 || error "no se pudo avisar por Telegram"
}

# git con la credencial de la cuenta personal solo en el entorno del proceso:
# nunca en argv, ni en la URL del remoto, ni en la configuración del checkout.
git_gh() {
  GH_TOKEN="$CRED_GH" git -c credential.helper= \
    -c 'credential.helper=!gh auth git-credential' "$@"
}

compose() {
  docker compose -p "$PROYECTO" --env-file "$HHS_ENV_FILE" \
    -f "$HHS_DIR/deploy/docker-compose.yml" "$@"
}

levantar() { compose up -d --build --wait --wait-timeout "$HHS_ESPERA_S"; }

# dejar_en SHA: el checkout queda exactamente en ese commit. Lo ignorado por
# git (la configuración del sitio, el passwd de MQTT, secrets/) se conserva.
dejar_en() {
  git -C "$HHS_DIR" checkout --quiet --force --detach "$1" \
    && git -C "$HHS_DIR" clean -fdq \
    && [[ "$(git -C "$HHS_DIR" rev-parse HEAD)" == "$1" ]]
}

# estado_ci SHA: imprime `success`, `pendiente`, `sin-corrida` o la conclusión
# de la corrida de push más reciente de ese commit en la rama.
estado_ci() {
  local sha="$1" corridas
  if ! corridas="$(GH_TOKEN="$CRED_GH" gh run list --repo "$HHS_REPO" \
    --workflow "$HHS_WORKFLOW" --branch "$HHS_RAMA" --event push --commit "$sha" \
    --limit 10 --json headSha,headBranch,event,status,conclusion 2>"$TMP_DIR/gh.err")"; then
    error "no se pudo consultar el CI en GitHub: $(redactar "$(head -c 400 "$TMP_DIR/gh.err")")"
    return 1
  fi
  printf '%s' "$corridas" | python3 -I -c '
import json, sys
sha, rama = sys.argv[1], sys.argv[2]
try:
    corridas = json.load(sys.stdin)
except ValueError:
    sys.exit(1)
if not isinstance(corridas, list):
    sys.exit(1)
propias = [c for c in corridas if isinstance(c, dict) and c.get("event") == "push"
           and c.get("headBranch") == rama and c.get("headSha") == sha]
if not propias:
    print("sin-corrida")
elif propias[0].get("status") != "completed":
    print("pendiente")
else:
    print(propias[0].get("conclusion") or "pendiente")
' "$sha" "$HHS_RAMA" || { error "la respuesta del CI no es un JSON válido"; return 1; }
}

# --- 1. Configuración válida -------------------------------------------------
[[ "$HHS_REPO" =~ ^[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+$ ]] || { error "HHS_REPO inválido"; exit 2; }
[[ "$HHS_RAMA" =~ ^[A-Za-z0-9._/-]+$ ]] || { error "HHS_RAMA inválida"; exit 2; }
[[ "$HHS_WORKFLOW" =~ ^[A-Za-z0-9._-]+$ ]] || { error "HHS_WORKFLOW inválido"; exit 2; }
[[ "$HHS_ESPERA_S" =~ ^[0-9]+$ ]] || { error "HHS_ESPERA_S tiene que ser un entero"; exit 2; }
[[ "$HHS_DIR" == /* && "$HHS_ESTADO_DIR" == /* && "$HHS_ENV_FILE" == /* ]] \
  || { error "HHS_DIR, HHS_ESTADO_DIR y HHS_ENV_FILE tienen que ser rutas absolutas"; exit 2; }
case "$HHS_DIR/" in
  "$HOME/Dev/"*) error "el checkout de despliegue no puede vivir en ~/Dev"; exit 2 ;;
esac

# --- 2. Candado: un despliegue a la vez --------------------------------------
# flock sobre un archivo de un directorio propio (0700): lo suelta el sistema
# cuando el proceso muere, también con SIGKILL.
mkdir -p "$HHS_ESTADO_DIR"
exec 9>>"$HHS_ESTADO_DIR/cd.lock"
if ! flock -n 9; then
  log "otro despliegue está en curso: se sale sin hacer nada"
  exit 0
fi

# --- 3. Sin archivo de entorno no se despliega -------------------------------
if [[ ! -f "$HHS_ENV_FILE" ]]; then
  log "aviso: no existe $HHS_ENV_FILE (cámaras y secretos sin configurar): no se despliega"
  exit 0
fi
if (( (8#$(stat -Lc %a "$HHS_ENV_FILE") & 8#077) != 0 )); then
  error "$HHS_ENV_FILE tiene permisos abiertos (chmod 600): no se despliega"
  exit 1
fi

TMP_DIR="$(mktemp -d "${TMPDIR:-/tmp}/hhs-cd.XXXXXX")"
trap 'rm -rf "$TMP_DIR"' EXIT

# --- 4. Credencial de la cuenta personal, solo en memoria --------------------
for bin in git gh docker python3; do
  command -v "$bin" >/dev/null 2>&1 || { error "falta $bin en el PATH"; exit 1; }
done
CRED_GH="$(gh auth token --user "$GH_USER" 2>/dev/null || true)"
if [[ -z "$CRED_GH" ]]; then
  error "gh no tiene sesión de la cuenta '$GH_USER': no se despliega"
  exit 1
fi

# --- 5. Checkout propio y lo último de origin --------------------------------
if [[ ! -d "$HHS_DIR/.git" ]]; then
  mkdir -p "$(dirname "$HHS_DIR")"
  if ! git_gh clone --quiet --branch "$HHS_RAMA" "$HHS_ORIGEN" "$HHS_DIR" 2>"$TMP_DIR/git.err"; then
    error "no se pudo clonar el repositorio: $(redactar "$(head -c 400 "$TMP_DIR/git.err")")"
    exit 1
  fi
  log "checkout de despliegue creado en $HHS_DIR"
fi
if [[ "$(git -C "$HHS_DIR" remote get-url origin 2>/dev/null || true)" != "$HHS_ORIGEN" ]]; then
  error "$HHS_DIR no es un checkout de $HHS_REPO: no se toca nada"
  exit 1
fi
if ! git_gh -C "$HHS_DIR" fetch --quiet origin \
  "+refs/heads/$HHS_RAMA:refs/remotes/origin/$HHS_RAMA" 2>"$TMP_DIR/git.err"; then
  error "no se pudo traer origin/$HHS_RAMA: $(redactar "$(head -c 400 "$TMP_DIR/git.err")")"
  exit 1
fi
nuevo="$(git -C "$HHS_DIR" rev-parse "refs/remotes/origin/$HHS_RAMA")"
[[ "$nuevo" =~ ^[0-9a-f]{40}$ ]] || { error "origin/$HHS_RAMA no resolvió a un commit"; exit 1; }

desplegado="$(cat "$HHS_ESTADO_DIR/desplegado" 2>/dev/null || true)"
fallido="$(cat "$HHS_ESTADO_DIR/fallido" 2>/dev/null || true)"
[[ "$desplegado" =~ ^[0-9a-f]{40}$ ]] || desplegado=""

# --- 6. Nada nuevo -----------------------------------------------------------
if [[ "$desplegado" == "$nuevo" ]]; then
  log "ya está desplegado $(corta "$nuevo"): no hay nada que hacer"
  exit 0
fi
if [[ "$fallido" == "$nuevo" ]]; then
  log "$(corta "$nuevo") ya falló: se espera un commit nuevo"
  exit 0
fi

# --- 7. La configuración del sitio tiene que estar ---------------------------
faltan=()
for ruta in "${REQUISITOS[@]}"; do
  [[ -e "$HHS_DIR/$ruta" ]] || faltan+=("$ruta")
done
if (( ${#faltan[@]} > 0 )); then
  log "aviso: falta configuración del sitio en $HHS_DIR (${faltan[*]}): no se despliega"
  exit 0
fi

# --- 8. El CI de ese commit tiene que estar verde ----------------------------
ci="$(estado_ci "$nuevo")" || exit 1
if [[ "$ci" != "success" ]]; then
  log "el CI de $(corta "$nuevo") no está en verde ($ci): no se despliega"
  exit 0
fi

# --- 9. Desplegar ------------------------------------------------------------
if ! dejar_en "$nuevo"; then
  error "no se pudo dejar el checkout en $(corta "$nuevo")"
  exit 1
fi
if levantar; then
  printf '%s\n' "$nuevo" > "$HHS_ESTADO_DIR/desplegado"
  rm -f "$HHS_ESTADO_DIR/fallido"
  log "desplegado $(corta "$nuevo")"
  avisar "$PROYECTO: desplegado $(corta "$nuevo")"
  exit 0
fi

# --- 10. Falló: no se reintenta y se vuelve a la versión anterior ------------
printf '%s\n' "$nuevo" > "$HHS_ESTADO_DIR/fallido"
error "el despliegue de $(corta "$nuevo") falló"
if [[ -n "$desplegado" ]] && dejar_en "$desplegado" && levantar; then
  log "revertido a $(corta "$desplegado")"
  avisar "$PROYECTO: falló el despliegue de $(corta "$nuevo"), revertido a $(corta "$desplegado")"
  exit 5
fi
avisar "$PROYECTO: falló el despliegue de $(corta "$nuevo") y no hay versión anterior sana"
exit 6
```

**Verificación:**

1. Rojo: `bash $S/verificar.sh cicd 2 --rojo 'bats scripts/tests/cd_deploy.bats'` → fallan (no existe el
   script); `verificar.sh` sale 0.
2. Verde: `bash $S/verificar.sh cicd 2 'shellcheck scripts/cd_deploy.sh && bats scripts/tests/cd_deploy.bats scripts/tests/ci_workflow.bats'`
   → `30 tests, 0 failures`; salida 0.

**Criterios de aceptación:** los 17 tests en verde; `shellcheck` limpio; el script es ejecutable en git
(`git ls-files -s scripts/cd_deploy.sh` empieza por `100755`). Commit:
`git commit --only -- scripts/cd_deploy.sh scripts/tests/cd_deploy.bats`.

## Tarea 3 — Instalador y unidades systemd (sin activar)

**Archivos:** `scripts/tests/install_cd.bats` (nuevo, primero), `scripts/install_cd.sh` (nuevo, modo 755),
`scripts/systemd/hefesto-home-sentinel-cd.service` y `scripts/systemd/hefesto-home-sentinel-cd.timer`
(nuevos). Las unidades viven en `scripts/systemd/` porque `deploy/` es de otro carril.

**Decisión:** el timer no ejecuta nada desde `~/Dev` ni desde el checkout que el propio script mueve: el
instalador copia `cd_deploy.sh` a `~/.local/lib/hefesto-home-sentinel/`. Actualizar el CD es volver a
correr el instalador. El instalador **no** hace `enable` ni `start`: solo `daemon-reload` e imprime el
comando de activación.

**Test (completo), `scripts/tests/install_cd.bats`:**

```bash
#!/usr/bin/env bats
# install_cd.bats: el instalador deja el CD listo pero SIN activar, fuera del
# repo, y se puede correr dos veces. systemctl es un doble que anota su llamada.
bats_require_minimum_version 1.5.0

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  export HOME="$BATS_TEST_TMPDIR/home"
  unset XDG_CONFIG_HOME
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  : > "$STUB_LOG"
  mkdir -p "$HOME" "$BATS_TEST_TMPDIR/bin"
  cat > "$BATS_TEST_TMPDIR/bin/systemctl" <<'EOF'
#!/usr/bin/env bash
echo "systemctl $*" >> "$STUB_LOG"
EOF
  chmod +x "$BATS_TEST_TMPDIR/bin/systemctl"
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  UNIDADES="$HOME/.config/systemd/user"
  INSTALADO="$HOME/.local/lib/hefesto-home-sentinel/cd_deploy.sh"
}

@test "instala el script fuera del repo y las dos unidades" {
  run "$RAIZ/scripts/install_cd.sh"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ -x "$INSTALADO" ]
  cmp -s "$INSTALADO" "$RAIZ/scripts/cd_deploy.sh"
  cmp -s "$UNIDADES/hefesto-home-sentinel-cd.service" "$RAIZ/scripts/systemd/hefesto-home-sentinel-cd.service"
  cmp -s "$UNIDADES/hefesto-home-sentinel-cd.timer" "$RAIZ/scripts/systemd/hefesto-home-sentinel-cd.timer"
  [ "$(stat -c %a "$UNIDADES/hefesto-home-sentinel-cd.timer")" = "644" ]
  [ "$(stat -c %a "$INSTALADO")" = "755" ]
}

@test "no activa nada: solo recarga systemd y deja impreso el comando de activación" {
  run "$RAIZ/scripts/install_cd.sh"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(cat "$STUB_LOG")" = "systemctl --user daemon-reload" ]
  [[ "$output" == *"NO quedó activado"* ]]
  [[ "$output" == *"systemctl --user enable --now hefesto-home-sentinel-cd.timer"* ]]
  [[ "$output" == *"$HOME/.config/hefesto-home-sentinel/deploy.env"* ]]
}

@test "es idempotente" {
  run "$RAIZ/scripts/install_cd.sh"
  [ "$status" -eq 0 ]
  run "$RAIZ/scripts/install_cd.sh"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(grep -c . "$STUB_LOG")" -eq 2 ]
  run ! grep -qE "enable|start" "$STUB_LOG"
  [ "$(find "$UNIDADES" -type f | wc -l)" -eq 2 ]
}

@test "el servicio ejecuta la copia instalada, no el repo, y con tiempo acotado" {
  local s="$RAIZ/scripts/systemd/hefesto-home-sentinel-cd.service"
  grep -qxF 'ExecStart=%h/.local/lib/hefesto-home-sentinel/cd_deploy.sh' "$s"
  grep -qxF 'Type=oneshot' "$s"
  grep -qE '^TimeoutStartSec=[0-9]+min$' "$s"
  grep -qE '^Environment=PATH=%h/\.local/bin:' "$s"
  run ! grep -qE '/Dev/|Restart=' "$s"
}

@test "el timer corre cada 5 minutos y se engancha a timers.target" {
  local t="$RAIZ/scripts/systemd/hefesto-home-sentinel-cd.timer"
  grep -qxF 'OnUnitActiveSec=5min' "$t"
  grep -qE '^OnBootSec=' "$t"
  grep -qxF 'WantedBy=timers.target' "$t"
}
```

**`scripts/systemd/hefesto-home-sentinel-cd.service`:**

```ini
[Unit]
Description=Despliegue continuo de hefesto-home-sentinel (solo con CI verde en main)

[Service]
Type=oneshot
ExecStart=%h/.local/lib/hefesto-home-sentinel/cd_deploy.sh
# gh y avisar-telegram viven en ~/.local/bin; git, docker y python3 en /usr/bin.
Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
# La primera construcción de las imágenes tarda mucho más que los 90 s por
# defecto de systemd: sin esto mataría el despliegue a la mitad.
TimeoutStartSec=45min
Nice=10
```

**`scripts/systemd/hefesto-home-sentinel-cd.timer`:**

```ini
[Unit]
Description=Revisa cada 5 minutos si main de hefesto-home-sentinel tiene una versión nueva con CI verde

[Timer]
# Tres minutos después de encender: da tiempo a que la red y Docker estén.
OnBootSec=3min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
```

**`scripts/install_cd.sh` (referencia verificada, mismas condiciones que la Tarea 2):**

```bash
#!/usr/bin/env bash
# install_cd.sh: instala el despliegue continuo de hefesto-home-sentinel en el
# host SIN activarlo. Copia cd_deploy.sh fuera del repo (el timer no ejecuta
# nada desde ~/Dev) y las dos unidades de systemd --user. Es idempotente.
# Activarlo es una decisión aparte: el comando queda impreso al final.
set -euo pipefail

raiz="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
proyecto="hefesto-home-sentinel"
unit_dir="${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user"
lib_dir="$HOME/.local/lib/$proyecto"
service="$proyecto-cd.service"
timer="$proyecto-cd.timer"

install -d -m 0755 "$unit_dir"
install -d -m 0700 "$lib_dir"
install -m 0755 "$raiz/scripts/cd_deploy.sh" "$lib_dir/cd_deploy.sh"
install -m 0644 "$raiz/scripts/systemd/$service" "$unit_dir/$service"
install -m 0644 "$raiz/scripts/systemd/$timer" "$unit_dir/$timer"

systemctl --user daemon-reload

echo "instalado: $lib_dir/cd_deploy.sh"
echo "instalado: $unit_dir/$service"
echo "instalado: $unit_dir/$timer"
echo
echo "El timer NO quedó activado. Antes de activarlo:"
echo "  1. crear $HOME/.config/$proyecto/deploy.env (chmod 600) a partir de deploy/.env.example"
echo "  2. correr una vez $lib_dir/cd_deploy.sh y completar la configuración del sitio que pida"
echo "Para activarlo:"
echo "  systemctl --user enable --now $timer"
```

**Verificación:**

1. Rojo: `bash $S/verificar.sh cicd 3 --rojo 'bats scripts/tests/install_cd.bats'` → fallan;
   `verificar.sh` sale 0.
2. Verde: `bash $S/verificar.sh cicd 3 'shellcheck scripts/*.sh && bats scripts/tests'` →
   `35 tests, 0 failures`; salida 0.

**Criterios de aceptación:** los 5 tests en verde; el instalador no se ejecuta contra el `$HOME` real
durante la construcción (los tests usan un `HOME` temporal y un `systemctl` doble); ninguna unidad queda
instalada ni activada en el Xeon por este carril. Commit:
`git commit --only -- scripts/install_cd.sh scripts/systemd scripts/tests/install_cd.bats`.

## Verificación final

Desde la raíz del worktree, con `verificar.sh cicd final`:

- `bash $S/verificar.sh cicd final 'actionlint .github/workflows/ci.yml && shellcheck scripts/*.sh && bats scripts/tests'`
  → `35 tests, 0 failures`; salida 0.
- `bash $S/verificar.sh cicd final 'test "$(git ls-files -s scripts/cd_deploy.sh scripts/install_cd.sh | grep -c "^100755")" -eq 2 && test -z "$(git status --porcelain -- services web deploy config docs)"'`
  → salida 0 (los dos scripts son ejecutables y no se tocó nada fuera del carril).
- `bash $S/verificar.sh cicd final 'red-team-fuzzer .'` → `0 ALTO`; salida 0.
- `bash $S/verificar.sh cicd final 'universal-pattern-detector --with-semgrep .'` → `0 ALTO`; salida 0.

Commits del constructor: en español, con el porqué, sin ninguna atribución a IA, siempre con
`git commit --only -- <rutas>`. Nada de push.

## Fuera de alcance

- Activar el timer, correr `install_cd.sh` contra el `$HOME` real, crear el archivo de entorno del
  despliegue o la configuración del sitio: lo decide César cuando tenga cámaras y secretos.
- Cualquier cambio en `services/`, `web/`, `deploy/`, `config/` o `docs/`, incluido alinear los
  comentarios de `deploy/docker-compose.yml:4-9` con la ruta nueva del archivo de entorno.
- Construir o levantar contenedores en el CI, publicar imágenes, y el smoke del stack (lo cubre el
  `--wait` del CD en el host).
- Push, PR, ramas protegidas y la configuración del tren de merge.
- Aviso horario de errores repetidos y comprobación de salud por URL de la referencia: aquí la salud la
  dan los `healthcheck` del compose con `up --wait`.

PLAN_LISTO
