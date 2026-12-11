# Plan: política de workflows (hefesto-registro)

- Entidad: Hefesto (org Hefesto-spa).
- Repo: Hefesto-spa/hefesto-registro.
- Rama: `bugfix/politica-workflows`.
- Worktree: `/home/cesar/ai-worktrees/hefesto-registro-politica`.
- Base: `d9332736e34cc9a63f8159379b6bdab3317a4e31` (origin/develop al 2026-12-06).
- Rama destino del PR: `develop` (la rama por defecto del remoto es `main`; el PR va a `develop`, gitflow).
- El checkout principal `~/Dev/personal/hefesto-registro` tiene marcador de sesión ajeno
  (`bugfix/minimax-deploy-key-isla`): no se toca; se trabaja solo en el worktree.

## Datos de cliente: no

Solo se tocan workflows, el checker y un test bats estático. No hay datos de clientes, secretos ni `.env`.

## Diagnóstico

Checker canónico: `tools/security/check-workflow-policy.sh` de hefesto-scaffold@develop
(`3fb00346d7b43901d8a75e169a1af217bb42b667`, blob `ed5936f9e576331c85d65bb20c555164dcbb2b49`,
sha256 `dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003`). Sobre la base da 3 FALLO, todos en
`.github/workflows/ci.yml`:

1. `ci.yml:17`: `uses: actions/checkout@v7` sin SHA. `v7` resuelve hoy a
   `3d3c42e5aac5ba805825da76410c181273ba90b1` (tag `v7.0.1`; `gh api repos/actions/checkout/commits/v7`).
2. `ci.yml:12`: job `pruebas` sin `timeout-minutes`. Las últimas 10 corridas duran 4,5-6 min → `timeout-minutes: 20`.
3. `ci.yml:3-6`: se dispara en `pull_request` y no declara `concurrency`. Se usa
   `cancel-in-progress: ${{ github.event_name == 'pull_request' }}`: cancela en PR; en main no corta una corrida en
   curso (GitHub sí descarta una corrida pendiente si llega otra al mismo grupo, que es aceptable para CI).

`desplegar.yml` ya cumple (concurrency `cancel-in-progress: false`, permisos, timeout 20, sin `uses:`), no se toca.
Su runner `[self-hosted, isla-control]` es de despliegue y se conserva. `ci.yml` corre en `ubuntu-latest` (hospedado,
no Xeon): no se cambia.

Checker del repo: **ausente** (no existe `tools/security/`). Se agrega el canónico byte a byte.

Job de política en CI: no existe. Se agrega el job `politica` a `ci.yml` (corre en todo PR). `ci.yml` no tiene job
«CI listo», así que no hay `needs` que tocar.

`actionlint` sobre la base avisa `label "isla-control" is unknown` en `desplegar.yml:48`. Se agrega
`.github/actionlint.yaml` con esa etiqueta de self-hosted (mismo formato que hefesto-cotizador).

Test: el repo prueba con bats (`tests/*.bats`, los corre `tests/correr.sh` en CI con Postgres; `tests/isla/*.bats` son
estáticos). El test nuevo es `tests/politica-workflows.bats`, autocontenido (no hace `load helpers`, no usa Postgres),
así que corre igual con `bats` suelto y dentro de `tests/correr.sh` en CI.

## Patrones de diseño (Refactoring Guru)

No. Razón: no amerita; es configuración de CI y un test estático, sin lógica que se beneficie de un patrón.

## Restricciones del constructor

- El constructor es sonnet headless.
- Sin Docker, red, push, PR, merge, stash, reset, rebase, checkout ni amend.
- Nunca `pkill`: matar solo por PID propio.
- Sin `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`, saltar hooks, `core.hooksPath` ni instalar dependencias.
- Solo los archivos listados en el Alcance.
- Commits en español, sin atribución a IA (ni `Co-Authored-By` ni menciones a Claude/Anthropic).
- `verificacion.txt` solo lo anexa `verificar.sh`; nunca se edita a mano.
- No correr `make test` ni `tests/correr.sh` (levantan Docker). Solo `bats tests/politica-workflows.bats`.

## Tarea 1: checker canónico, CI conforme y job «Política de workflows»

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`

Todos los comandos de esta tarea corren desde la raíz del worktree:

```
cd /home/cesar/ai-worktrees/hefesto-registro-politica
test "$(git rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/hefesto-registro-politica
```

### 1.1 Test primero

Crear `tests/politica-workflows.bats` con este contenido exacto:

```bash
#!/usr/bin/env bats
# Política de workflows: el checker del repo es copia exacta del canónico de
# hefesto-scaffold@develop y pasa sobre .github/workflows. No usa Postgres ni
# helpers: corre igual dentro de tests/correr.sh y con `bats` suelto.

RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
CHECKER="$RAIZ/tools/security/check-workflow-policy.sh"
CANONICO='dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003'

@test "politica: el checker es el canónico de hefesto-scaffold@develop" {
  [ -f "$CHECKER" ]
  run sha256sum "$CHECKER"
  [ "$status" -eq 0 ]
  [ "${output%% *}" = "$CANONICO" ]
  [ -x "$CHECKER" ]
}

@test "politica: todos los workflows cumplen el checker" {
  [ -f "$CHECKER" ]
  run bash "$CHECKER" "$RAIZ"
  echo "$output"
  [ "$status" -eq 0 ]
}

@test "politica: el CI corre el checker en el job Política de workflows" {
  # Nombre y run dentro del bloque del job `politica`, no en cualquier job.
  run awk '/^  politica:[[:space:]]*$/{j=1;next} j&&/^  [A-Za-z0-9_-]+:/{j=0} j&&/^    name: Política de workflows$/{n=1} j&&/^        run: bash tools\/security\/check-workflow-policy\.sh$/{r=1} END{exit !(n&&r)}' "$RAIZ/.github/workflows/ci.yml"
  [ "$status" -eq 0 ]
}
```

Ninguna aserción usa `! cmd` (en bats no falla si no es la última línea): todas son `[ … ]` o `run` + `$status`.

### 1.2 Rojo (los tres tests fallan por aserción: falta el checker y falta el job)

El comando imprime la salida de bats (queda en `verificacion.txt`) y sale 1 (rojo válido) solo si fallan exactamente
los tres tests y ninguno pasa; si bats no está o el archivo no parsea, sale 0 y el rojo no cuenta.

```
bash "$S/verificar.sh" politica 1 --rojo 'out="$(bats tests/politica-workflows.bats 2>&1)"; printf "%s\n" "$out"; if [ "$(grep -c "^not ok" <<<"$out")" -eq 3 ] && [ "$(grep -c "^ok" <<<"$out")" -eq 0 ]; then exit 1; fi; exit 0'
```

### 1.3 Implementación, archivo por archivo

**a) `tools/security/check-workflow-policy.sh`** (nuevo, modo 755):

```
mkdir -p tools/security
git -C /home/cesar/Dev/personal/hefesto-scaffold cat-file blob ed5936f9e576331c85d65bb20c555164dcbb2b49 > .superpowers/minimax/politica/checker.sh \
  || git -C /home/cesar/Dev/personal/hefesto-scaffold show 3fb00346d7b43901d8a75e169a1af217bb42b667:tools/security/check-workflow-policy.sh > .superpowers/minimax/politica/checker.sh \
  || cp /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/politica/checker-scaffold-develop.sh .superpowers/minimax/politica/checker.sh
echo 'dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003  .superpowers/minimax/politica/checker.sh' | sha256sum -c - \
  && install -m 755 .superpowers/minimax/politica/checker.sh tools/security/check-workflow-policy.sh \
  || { echo "sha del checker no coincide" > .superpowers/minimax/politica/bloqueo.md; exit 1; }
```

Si `sha256sum -c` falla, escribir `.superpowers/minimax/politica/bloqueo.md` con el motivo y parar (no se escribe el
checker) y no se intenta obtenerlo por red. `.superpowers/` está excluido de git.

**b) `.github/workflows/ci.yml`**. Antes (líneas 8-17):

```yaml
permissions:
  contents: read

jobs:
  pruebas:
    name: Migraciones y tests bats contra Postgres 17
    runs-on: ubuntu-latest
    steps:
      - name: Clonar el registro
        uses: actions/checkout@v7
```

Después:

```yaml
permissions:
  contents: read

# En PR, un push nuevo cancela la corrida anterior; en main no se corta una corrida en curso.
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  politica:
    name: Política de workflows
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions:
      contents: read
    steps:
      - name: Clonar el registro
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Verificar la política de workflows
        run: bash tools/security/check-workflow-policy.sh

  pruebas:
    name: Migraciones y tests bats contra Postgres 17
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - name: Clonar el registro
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

El resto de `ci.yml` (desde «Instalar bats y shellcheck») queda igual.

**c) `.github/actionlint.yaml`** (nuevo):

```yaml
# Etiqueta del runner propio de la isla control (desplegar.yml).
self-hosted-runner:
  labels:
    - isla-control
```

### 1.4 Verde

```
bash "$S/verificar.sh" politica 1 'bats tests/politica-workflows.bats'
```

Debe salir 0 con `ok 1`, `ok 2` y `ok 3`.

### 1.5 Commit

Mensaje en `.superpowers/minimax/politica/commit-1.txt`:

```
Alinea los workflows con la política canónica de Hefesto

El CI usaba una action sin SHA, no tenía timeout ni concurrency y no
corría el checker de política. Ahora lo corre en un job propio.
```

```
git add -- tools/security/check-workflow-policy.sh tests/politica-workflows.bats .github/actionlint.yaml
git -c core.fsmonitor=false commit --only -F .superpowers/minimax/politica/commit-1.txt -- .github/workflows/ci.yml .github/actionlint.yaml tools/security/check-workflow-policy.sh tests/politica-workflows.bats
```

(El repo bloquea commits en HEAD separado; el worktree ya está en la rama `bugfix/politica-workflows`.)

### 1.6 Alcance

Exactamente estos cuatro archivos:

- `.github/workflows/ci.yml`
- `.github/actionlint.yaml` (nuevo)
- `tools/security/check-workflow-policy.sh` (nuevo, canónico, modo 100755)
- `tests/politica-workflows.bats` (nuevo)

## Verificación final

La corre el arquitecto, cada comando con
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '<cmd>'`:

1. `command -v actionlint gitleaks red-team-fuzzer universal-pattern-detector bats sha256sum /home/cesar/bin/carga-segura`
2. `actionlint`
3. `bash tools/security/check-workflow-policy.sh`
4. `~/bin/carga-segura reg-politica-test -- bats tests/politica-workflows.bats`
5. `~/bin/carga-segura reg-politica-rtf -- red-team-fuzzer .`
6. `~/bin/carga-segura reg-politica-upd -- universal-pattern-detector --with-semgrep .`
7. `gitleaks git --redact --log-opts="d9332736e34cc9a63f8159379b6bdab3317a4e31..HEAD" .`
8. `test -z "$(git diff --name-only d9332736e34cc9a63f8159379b6bdab3317a4e31..HEAD | grep -vxE "\.github/workflows/ci\.yml|\.github/actionlint\.yaml|tools/security/check-workflow-policy\.sh|tests/politica-workflows\.bats")" && ! git log --format=%B d9332736e34cc9a63f8159379b6bdab3317a4e31..HEAD | grep -iqE "co-authored-by|claude|anthropic|generated with" && test -z "$(git status --porcelain)" && test "$(git ls-files -s tools/security/check-workflow-policy.sh | cut -d' ' -f1)" = 100755`

Remoto (tras el push, que no hace el constructor):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-registro --intervalo 120'`

## Respuesta a la crítica

Ronda 1 (opus, en el plan del cotizador, aplicada aquí por igual): bit ejecutable exigido en el test y en el criterio
final 8; rojo que exige la falla esperada; el checker se obtiene a un archivo intermedio, se comprueba con
`sha256sum -c` y recién entonces se instala con `install -m 755`.

Ronda 2 (opus), punto por punto:

1. Rojo sin evidencia y sin contar los tres: aceptado, con el comando propuesto (imprime la salida y exige 3 `not ok`
   y 0 `ok`). Comprobado en el ensayo: sale 1 sobre la base y 0 con el cambio aplicado.
2. Test 3 no ligado al job: aceptado; el test usa `awk` acotado al bloque `politica:` y exige `name` y `run` ahí.
3. Fuente intermedia del checker: aceptado (`git show 3fb00346…`); sin red si ninguna fuente da el sha.
4. Check requerido: queda fuera de alcance, explícito abajo.

Ronda 3 (opus), punto por punto:

1. `install` aunque falle el sha: aceptado; 1.3 a encadena `sha256sum -c && install || { bloqueo.md; exit 1; }`.
2. «En main nunca se cancela» inexacto: aceptado, opción (a): el comentario dice «en main no se corta una corrida en
   curso».
3. Criterio final 8 con `ls-files` vacío: aceptado; ahora `test "$(git ls-files -s … | cut -d' ' -f1)" = 100755`.

## Fuera de alcance

- Código de la app, migraciones, `bin/`, `isla-control/`, Dockerfiles y cualquier cosa fuera de `.github/`, el checker
  y su test.
- `desplegar.yml` (ya cumple) y su runner self-hosted de despliegue.
- `Makefile` (no se agrega el checker a `lint`).
- Cambiar `runs-on: ubuntu-latest` del job `pruebas`. El job nuevo usa `ubuntu-24.04` a propósito: imagen fija,
  igual que el job de política del scaffold.
- Marcar «Política de workflows» como check requerido en la protección de `develop`/`main`: lo hace el arquitecto o
  César tras el merge.

PLAN_LISTO
