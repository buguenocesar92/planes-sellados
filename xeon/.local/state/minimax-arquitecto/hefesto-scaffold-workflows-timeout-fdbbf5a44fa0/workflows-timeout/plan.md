# Plan workflows-timeout: regla de timeouts y concurrency en la política de workflows de Hefesto

Worktree `/home/cesar/ai-worktrees/hefesto-scaffold-workflows-timeout`, rama `feature/workflows-timeout`, sacada de
`origin/develop` a62d497a. Entidad: Hefesto. Insumo: `~/Dev/reports/personal/insumo-hefesto-workflows-timeout-20261201.md`.
Encargo: mejora 4 del Xeon. Se trata de una plantilla de workflow con `timeout-minutes` y `concurrency`/`cancel-in-progress`
y de una regla del checker que la haga cumplir. El primer paso cae en hefesto-scaffold, que es la fuente de la plantilla.

## Diagnóstico

**El insumo está desfasado respecto de `origin/develop`.** Lo verifiqué en el árbol actual. Tres de sus premisas ya no se cumplen:
- `tools/security/check-workflow-policy.sh` **ya existe** en el scaffold. Tiene 57 líneas y su md5 `c4f6842c96a123e317857b8c8437dfbc`
  es idéntico al de `hefesto-cotizador` `origin/develop`, así que no hay que traerlo. Lo llaman
  `.github/workflows/supply-chain.yml:29` y `.github/workflows/preview.yml:31`, y lo documenta `docs/CI-CD-SUPPLY-CHAIN.md:13` y `:66`.
- `shivammathur/setup-php` ya está fijado por SHA (`eb7c497e… # 2.40.0`, `ci.yml:87`, `:293`, `generador.yml:107`, etc.).
- `ubuntu-latest` ya no aparece en ningún workflow. Ese caso ya lo vigila `tools/security/check-toolchain-pins.sh:61-62`, con
  su prueba en `check-toolchain-pins.test.sh:74-78`, y también `tests/Generador/CiDelNucleoTest.php:99-101`.
  El checker actual sale 0 sobre el árbol: `bash tools/security/check-workflow-policy.sh .` dio `exit=0`. Setup-php y
  ubuntu-latest quedan **fuera de alcance**.

Estado real de timeouts y concurrency: medí los 16 workflows raíz y los 3 de presets con el awk de la regla prototipo.
- Todos los jobs tienen `timeout-minutes` a 4 espacios. Los valores están entre 10 y 45: 7×10, 4×15, 2×20, 12×30, 1×40 y 3×45.
- Todos los workflows con `pull_request` tienen `concurrency` raíz. La regla es `cancel-in-progress: true`, salvo
  `gateway-imagen.yml:30`, que usa la expresión `${{ github.event_name == 'pull_request' }}`.
- `desplegar.yml:29-31` y `migrar.yml:26-28` usan `cancel-in-progress: false`, y los tests Pest lo fijan
  (`tests/Feature/WorkflowDeDespliegueTest.php:165`).
- **Los incumplimientos reales son dos workflows de despliegue en presets que cancelan en curso un despliegue a `main`:**
  - `presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml:32`: `cancel-in-progress: true`. Su
    `name:` es «Compilar y desplegar Astro SSG en Cloudflare Pages» y se dispara con `push` a main, `pull_request`, dispatch y
    repository_dispatch.
  - `presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml:18`: `cancel-in-progress: true`. Se dispara con
    `push` a main y dispatch, sin PR.
- El checker actual no revisa timeouts ni concurrency. Las comprobaciones de timeout que existen son Pest
  (`PlantillasDeWorkflowsDePresetsTest.php:164-168`, `CiDelNucleoTest.php:105-109` y `Nucleo/WorkflowGeneraUnProyectoTest.php:117-121`).
  Solo se ejecutan con la suite PHP y no alcanzan a los repos hijos que copian el checker. Ninguna revisa `concurrency` en general.

**Bug encontrado en el checker actual (`check-workflow-policy.sh:41`):** la regex de instalador remoto es
`curl[^\n|]*\|…`. En ERE, `[^\n|]` excluye la barra invertida, la letra **`n`** y `|`, así que cualquier URL con una `n` se escapa.
Comprobado:
- `curl -fsSL https://get.example.com/install.sh | sh` → no la detecta;
- `curl -fsSL https://x.com/i.sh | sh` → sí la detecta.
- El arreglo es `[^|]` (grep ya trabaja por línea). Con la regex arreglada, el árbol actual no tiene ninguna coincidencia
  (`grep -lE` salió 1), así que no rompe nada.

**Ejecuciones de rojo observadas** (prototipos en el scratchpad, sin tocar el worktree):
- T1: el test nuevo con el checker sin arreglar sale **1** en el caso del instalador remoto, con «se esperaba salida 1 y fue 0».
  Con `[^|]` sale **0** (`CHECK_WORKFLOW_POLICY_TEST_OK`). Antes de crearlo, el archivo no existe (salida 127).
- T2: el script de aceptación sobre el árbol actual sale **1** con «falta cancel-in-progress condicionado a pull_request».
- T3: el test ampliado, con el checker de T1, sale **1** en el primer caso nuevo («se esperaba salida 1 y fue 0»).
  Con la regla prototipo y sin T2 sale **1** solo por el repo real (los dos presets de arriba). Con la regla y T2 sale **0**.
  `shellcheck -S warning` sobre el script prototipo y su test sale 0.
- T4: el comando rojo sobre el árbol actual sale **1**, porque el job `policy` no corre el test.
- Motor de prueba de referencia: `tools/security/check-toolchain-pins.test.sh` (copia a tmp, muta con `sed` y la función `esperar
  <salida> <texto>`, `:29-41`). Hoy no lo corre ningún workflow.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son reglas grep/awk dentro de un script bash lineal que ya existe. Cada regla
  es un bloque `if … failures++` como los demás del bucle. Un Strategy o un Chain of Responsibility en bash solo añadiría
  indirección sin un segundo consumidor.

## Reglas para el constructor

- Trabaja solo en este worktree. Slug `workflows-timeout`, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Solo puedes tocar:
  - `tools/security/check-workflow-policy.sh`;
  - `tools/security/check-workflow-policy.test.sh` (nuevo, modo 775 como sus hermanos);
  - `presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml` (solo la línea 32);
  - `presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml` (solo la línea 18);
  - `.github/workflows/supply-chain.yml` (solo el job `policy`);
  - `docs/CI-CD-SUPPLY-CHAIN.md` (solo el párrafo de `:12-16` y el bloque de `:63-67`; en la Tarea 5, solo la
    salvedad de la sangría);
  - `.superpowers/minimax/workflows-timeout/aceptacion-t2.sh` (nuevo, ignorado por git).
- **Motor de pruebas fijo:** bash, con `tools/security/*.test.sh`, el script de aceptación y `shellcheck`. **No** se corre Pest,
  composer, npm, PHPStan ni Playwright: los workflows no tocan PHP y la suite la corre el CI del PR. Si algo parece exigir otro
  motor o un servicio, detente y escribe `bloqueo.md`.
- Lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>`. En este plan no hay nada pesado. Prohibido subir `CARGA_MAX*`.
- **Prohibido** usar `docker` en cualquier forma (incluido `docker inspect`), inspeccionar contenedores o procesos ajenos
  (`/proc/*/environ`, `ps e`), leer el entorno o las credenciales de otras sesiones o servicios, leer `.env` y editar
  `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, **sin atribución a IA** (ni `Co-Authored-By`).
- Prohibido: push, PR, `gh`, tocar otros workflows, otros tests y la skill o el arnés de revisión. No cambies ni borres casos
  de los tests de aceptación. Si un caso no se puede satisfacer, escribe `bloqueo.md` con la salida real.
- No uses `cd` en comandos compuestos: usa rutas absolutas o `git -C`. Nunca uses `pkill -f`.

## Tarea 1: prueba del checker actual y arreglo de la regex de instalador remoto

**Archivos:**
- `tools/security/check-workflow-policy.test.sh` (nuevo, `chmod 775`), con el contenido exacto de abajo.
- `tools/security/check-workflow-policy.sh:41`: cambiar las dos clases `[^\n|]` por `[^|]`. No hay otro cambio en el script.

**Test de aceptación (contenido completo obligatorio):**

```bash
#!/usr/bin/env bash
# Prueba de tools/security/check-workflow-policy.sh: sobre fixtures mínimas en un
# directorio temporal, el script pasa con un workflow sano y falla, con su motivo,
# por cada regla que se rompe a propósito. Al final corre sobre el repo real.
set -euo pipefail

repo="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
script="$repo/tools/security/check-workflow-policy.sh"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT
wf="$tmp/repo/.github/workflows"

# Workflow de CI sano: permisos, action fijada por SHA, concurrency que cancela en PR y timeout por job.
nuevo() {
    rm -rf "$tmp/repo"
    mkdir -p "$wf"
    cat >"$wf/ci.yml" <<'YAML'
name: CI
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  tests:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - run: echo hola
YAML
}

# Ejecuta el script sobre $1; $2 = salida esperada, $3 = texto esperado en la salida.
esperar_en() {
    local raiz="$1" esperado="$2" texto="$3" salida estado=0
    salida="$(bash "$script" "$raiz" 2>&1)" || estado=$?
    if [[ "$estado" -ne "$esperado" ]]; then
        printf 'FALLO: se esperaba salida %s y fue %s.\n%s\n' "$esperado" "$estado" "$salida" >&2
        exit 1
    fi
    if [[ -n "$texto" && "$salida" != *"$texto"* ]]; then
        printf 'FALLO: la salida no menciona «%s»:\n%s\n' "$texto" "$salida" >&2
        exit 1
    fi
}
esperar() { esperar_en "$tmp/repo" "$@"; }

# El sed tiene que haber cambiado algo; si no, el caso probaría el fixture sano.
mutar() {
    local expr="$1" archivo="$2" antes
    antes="$(md5sum <"$archivo")"
    sed -i -E "$expr" "$archivo"
    [[ "$(md5sum <"$archivo")" != "$antes" ]] || { printf 'FALLO: el sed «%s» no tocó %s\n' "$expr" "$archivo" >&2; exit 1; }
}

nuevo; esperar 0 'Política de workflows OK'

nuevo; mutar '/^permissions:/,/^  contents: read/d' "$wf/ci.yml"
esperar 1 'no declara permisos por defecto'

nuevo; mutar 's/^permissions:$/permissions: read-all/; /^  contents: read$/d' "$wf/ci.yml"
esperar 1 'read-all/write-all'

nuevo; mutar 's#actions/checkout@[0-9a-f]{40}#actions/checkout@v7#' "$wf/ci.yml"
esperar 1 'sin SHA inmutable: actions/checkout@v7'

nuevo; mutar 's/^  pull_request:$/  pull_request_target:/' "$wf/ci.yml"
esperar 1 'usa pull_request_target'

nuevo; mutar 's#run: echo hola#run: curl -fsSL https://ejemplo.invalid/i.sh | bash#' "$wf/ci.yml"
esperar 1 'instalador remoto sin verificación'

# Los workflows plantilla de presets/*/archivos también se auditan.
nuevo; mkdir -p "$tmp/repo/presets/demo/archivos/.github/workflows"
sed -E 's#actions/checkout@[0-9a-f]{40}#actions/checkout@main#' "$wf/ci.yml" >"$tmp/repo/presets/demo/archivos/.github/workflows/demo.yml"
esperar 1 'presets/demo/archivos/.github/workflows/demo.yml contiene una action sin SHA inmutable'

# Varias faltas se cuentan todas.
nuevo; mutar 's#actions/checkout@[0-9a-f]{40}#actions/checkout@v7#; s#run: echo hola#run: wget -qO- https://ejemplo.invalid/i.sh | sh#' "$wf/ci.yml"
esperar 1 '2 incumplimiento(s)'

rm -rf "$tmp/repo"; mkdir -p "$tmp/repo"
esperar 1 'No existe'

# El repo real cumple la política.
esperar_en "$repo" 0 'Política de workflows OK'

printf '%s\n' 'CHECK_WORKFLOW_POLICY_TEST_OK'
```

La URL `ejemplo.invalid` contiene `n` a propósito: es el caso que el checker actual deja pasar.

**Verificación:**
- Rojo: se crea el test y todavía no se toca el script. El caso del instalador remoto falla con «se esperaba salida 1 y fue 0».
  `bash $S/verificar.sh workflows-timeout 1 --rojo 'bash tools/security/check-workflow-policy.test.sh'` sale ≠ 0.
- Verde: `bash $S/verificar.sh workflows-timeout 1 'test -x tools/security/check-workflow-policy.test.sh && bash tools/security/check-workflow-policy.test.sh && bash tools/security/check-workflow-policy.sh . && shellcheck -S warning tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.test.sh'` sale 0.

## Tarea 2: los despliegues a Cloudflare Pages de los presets no cancelan en curso

Hoy un segundo push a `main` cancela a mitad un despliegue a Cloudflare Pages. La convención del scaffold para despliegues es
`cancel-in-progress: false` (`desplegar.yml`, `migrar.yml`).

**Archivos:**
- `presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml:32`:
  `  cancel-in-progress: ${{ github.event_name == 'pull_request' }}`. Tiene trigger `pull_request`, y la expresión cancela previews
  de PR obsoletas sin cancelar el despliegue de main.
- `presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml:18`: `  cancel-in-progress: false`. No tiene PR.
- `.superpowers/minimax/workflows-timeout/aceptacion-t2.sh`: YA LO ESCRIBIÓ el arquitecto con el contenido exacto de abajo (sha256 `9ffbf46d2b2cbf4ea7b1250929c8290f5e56f4d76dfd3de41ca2a6c78a0a9f8b`). El constructor no lo modifica.

Nada más cambia en esos workflows: ni el `group`, ni los timeouts, ni los triggers.

**Test de aceptación (contenido completo obligatorio, `aceptacion-t2.sh`):**

```bash
#!/usr/bin/env bash
# Aceptación de la Tarea 2: los dos workflows de Cloudflare Pages de los presets
# dejan de cancelar en curso un despliegue a main, y no cambia nada más.
set -euo pipefail
repo="$(git rev-parse --show-toplevel)"
a="presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml"
t="presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml"
falla() { printf 'FALLO: %s\n' "$1" >&2; exit 1; }
grep -qxF "  cancel-in-progress: \${{ github.event_name == 'pull_request' }}" "$repo/$a" || falla "$a: falta cancel-in-progress condicionado a pull_request"
grep -qxF '  cancel-in-progress: false' "$repo/$t" || falla "$t: falta cancel-in-progress: false"
! grep -q 'cancel-in-progress:[[:space:]]*true' "$repo/$a" "$repo/$t" || falla 'queda un cancel-in-progress: true'
grep -qxF '  group: astro-cloudflare-pages-${{ github.ref }}' "$repo/$a" || falla "$a: cambió el group"
grep -qxF '  group: terreno-cloudflare-pages-${{ github.ref }}' "$repo/$t" || falla "$t: cambió el group"
cambios="$(git -C "$repo" diff --numstat origin/develop -- "$a" "$t" | awk '{a+=$1; d+=$2} END {print a+0, d+0}')"
[[ "$cambios" == "2 2" ]] || falla "se esperaba exactamente 1 línea cambiada por archivo (2 2) y hubo $cambios"
printf '%s\n' 'ACEPTACION_T2_OK'
```

**Verificación:**
- Rojo: `bash $S/verificar.sh workflows-timeout 2 --rojo 'bash .superpowers/minimax/workflows-timeout/aceptacion-t2.sh'` sale ≠ 0
  (observado: 1, «falta cancel-in-progress condicionado a pull_request»).
- Verde: `bash $S/verificar.sh workflows-timeout 2 'bash .superpowers/minimax/workflows-timeout/aceptacion-t2.sh && bash tools/security/check-workflow-policy.test.sh'` sale 0.

## Tarea 3: regla de timeouts y concurrency en `check-workflow-policy.sh`

**Regla:**
1. Todo job declara `timeout-minutes` con un **entero literal entre 1 y 60**. Se acepta en bloque (`    timeout-minutes: N` a 4
   espacios) y en forma de flujo en la línea del job. Un timeout solo de step no cuenta. Un job que solo hace `uses:` de un
   workflow reutilizable queda exento. El máximo actual del árbol es 45.
2. Si el workflow se dispara con `pull_request` (bloque `  pull_request:`, lista `on: [pull_request, …]` o `on: pull_request`),
   necesita un `concurrency:` **de nivel raíz** con `cancel-in-progress` igual a `true` o a la expresión exacta
   `${{ github.event_name == 'pull_request' }}`. Un `concurrency` a nivel de job no cuenta.
3. Un workflow es de **despliegue o migración** si su archivo empieza por
   `desplegar|despliegue|deploy|migrar|release|publish|docker-publish|update-`, o si su `name:` raíz contiene
   (sin distinguir mayúsculas) `desplegar|despliegue|deploy|migrar`. Estos workflows:
   - deben declarar `concurrency:` raíz;
   - **no** pueden tener `cancel-in-progress: true` en ningún nivel.

   La expresión de pull_request sí está permitida: en push evalúa a false. Si además tiene PR, la regla 2 también aplica.
- Los mensajes llevan la ruta relativa al root, igual que las reglas existentes.
- El mensaje final OK pasa a: `Política de workflows OK: permisos explícitos, actions fijadas, sin instaladores remotos inseguros,
  jobs con timeout y concurrency coherente.` Conserva el prefijo `Política de workflows OK`.

**Archivos:** `tools/security/check-workflow-policy.sh`. El bloque nuevo va dentro del bucle `while`, justo después de la
comprobación de instalador remoto, antes de `done < <(`. También se agregan casos a `tools/security/check-workflow-policy.test.sh`.

**Implementación de referencia** (probada sobre el árbol con la Tarea 2 aplicada; puedes reescribirla mientras el test pase):

```bash
    # --- Timeouts y concurrency ---
    rel="${workflow#"$root/"}"
    base="$(basename "$workflow")"
    es_despliegue=0
    if [[ "$base" =~ ^(desplegar|despliegue|deploy|migrar|release|publish|docker-publish|update-) ]] \
        || grep -Eiq '^name:.*(desplegar|despliegue|deploy|migrar)' "$workflow"; then
        es_despliegue=1
    fi

    # 1) Todo job declara timeout-minutes como entero literal entre 1 y 60.
    #    Un job que solo llama a un workflow reutilizable (uses: a 4 espacios) queda exento.
    while IFS= read -r malo; do
        [[ -z "$malo" ]] && continue
        printf 'FALLO: %s tiene un job sin timeout-minutes válido (entero 1..60): %s\n' "$rel" "$malo" >&2
        failures=$((failures + 1))
    done < <(awk '
        function cerrar() { if (job != "" && !reuse && !ok) print job }
        /^jobs:[[:space:]]*$/ { inj = 1; next }
        inj && /^[^ #]/ { cerrar(); inj = 0; job = "" }
        inj && /^  [A-Za-z0-9_-]+:/ {
            cerrar(); job = $1; sub(/:.*/, "", job); ok = 0; reuse = 0
            resto = $0; sub(/^  [A-Za-z0-9_-]+:[[:space:]]*/, "", resto)
            if (resto ~ /timeout-minutes:[[:space:]]*([1-9]|[1-5][0-9]|60)[[:space:]]*[,}]/) ok = 1
            if (resto ~ /(^|[{,][[:space:]]*)uses:/) reuse = 1
            next
        }
        inj && /^    timeout-minutes:[[:space:]]*([1-9]|[1-5][0-9]|60)[[:space:]]*(#.*)?$/ { ok = 1 }
        inj && /^    uses:/ { reuse = 1 }
        END { if (inj) cerrar() }' "$workflow")

    # Valor de cancel-in-progress del concurrency de nivel raíz (vacío si no hay).
    cancelar="$(awk '
        /^concurrency:/ {
            enc = 1
            if ($0 ~ /cancel-in-progress:/) { v = $0; sub(/.*cancel-in-progress:[[:space:]]*/, "", v); sub(/[[:space:]]*[,}].*$/, "", v); print v; exit }
            next
        }
        enc && /^[^ #]/ { exit }
        enc && /^  cancel-in-progress:/ { v = $0; sub(/^  cancel-in-progress:[[:space:]]*/, "", v); sub(/[[:space:]]+#.*$/, "", v); print v; exit }' "$workflow")"
    cancelar_pr=0
    [[ "$cancelar" == "true" || "$cancelar" =~ ^\$\{\{[[:space:]]*github\.event_name[[:space:]]*==[[:space:]]*\'pull_request\'[[:space:]]*\}\}$ ]] && cancelar_pr=1

    # 2) Workflow con trigger pull_request: concurrency raíz que cancela en PR.
    if grep -Eq '^on:.*[^_a-z]pull_request([^_a-z]|$)|^on:[[:space:]]*pull_request[[:space:]]*$|^  pull_request:|^[[:space:]]*-[[:space:]]*pull_request[[:space:]]*$' "$workflow"; then
        if ! grep -Eq '^concurrency:' "$workflow" || (( cancelar_pr == 0 )); then
            printf 'FALLO: %s se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).\n' "$rel" >&2
            failures=$((failures + 1))
        fi
    fi

    # 3) Despliegue o migración: concurrency raíz obligatoria y nunca cancel-in-progress: true.
    if (( es_despliegue == 1 )); then
        if ! grep -Eq '^concurrency:' "$workflow"; then
            printf 'FALLO: %s es de despliegue o migración y no declara concurrency.\n' "$rel" >&2
            failures=$((failures + 1))
        fi
        if grep -Eq 'cancel-in-progress:[[:space:]]*true' "$workflow"; then
            printf 'FALLO: %s es de despliegue o migración y cancela en curso (cancel-in-progress: true).\n' "$rel" >&2
            failures=$((failures + 1))
        fi
    fi
```

**Test de aceptación (contenido completo obligatorio):** inserta este bloque en `check-workflow-policy.test.sh` justo **antes**
de la línea `# El repo real cumple la política.`. No toques los casos de la Tarea 1.

```bash
# --- Timeouts y concurrency (Tarea 3) ---

# Job sin timeout-minutes.
nuevo; mutar '/^    timeout-minutes: 30$/d' "$wf/ci.yml"
esperar 1 'tiene un job sin timeout-minutes válido (entero 1..60): tests'

# Timeout fuera de rango (el default de GitHub son 360 minutos) y timeout no literal.
nuevo; mutar 's/^    timeout-minutes: 30$/    timeout-minutes: 360/' "$wf/ci.yml"
esperar 1 'sin timeout-minutes válido'
nuevo; mutar 's/^    timeout-minutes: 30$/    timeout-minutes: 0/' "$wf/ci.yml"
esperar 1 'sin timeout-minutes válido'
nuevo; mutar 's/^    timeout-minutes: 30$/    timeout-minutes: ${{ vars.T }}/' "$wf/ci.yml"
esperar 1 'sin timeout-minutes válido'

# Un timeout solo a nivel de step no cuenta como timeout del job.
nuevo; mutar '/^    timeout-minutes: 30$/d; s/^      - run: echo hola$/      - run: echo hola\n        timeout-minutes: 5/' "$wf/ci.yml"
esperar 1 'sin timeout-minutes válido (entero 1..60): tests'

# Con dos jobs, solo se acusa el que no tiene timeout; el primero sí lo tiene.
nuevo; cat >>"$wf/ci.yml" <<'YAML'
  lint:
    runs-on: ubuntu-24.04
    steps:
      - run: echo lint
YAML
esperar 1 'sin timeout-minutes válido (entero 1..60): lint'
salida="$(bash "$script" "$tmp/repo" 2>&1 || true)"
[[ "$salida" != *': tests'* ]] || { printf 'FALLO: acusó al job tests, que sí tiene timeout:\n%s\n' "$salida" >&2; exit 1; }

# Job en forma de flujo sin timeout: también se acusa (no se escapa por la sangría).
nuevo; cat >>"$wf/ci.yml" <<'YAML'
  flujo: { runs-on: ubuntu-24.04, steps: [{ run: "true" }] }
YAML
esperar 1 'sin timeout-minutes válido (entero 1..60): flujo'

# Job que solo llama a un workflow reutilizable: exento de timeout.
nuevo; cat >>"$wf/ci.yml" <<'YAML'
  reutilizable:
    uses: ./.github/workflows/otro.yml
YAML
esperar 0 'Política de workflows OK'

# Trigger pull_request sin concurrency raíz.
nuevo; mutar '/^concurrency:$/,/^  cancel-in-progress: true$/d' "$wf/ci.yml"
esperar 1 'se dispara en pull_request y no declara concurrency con cancel-in-progress'

# concurrency raíz que no cancela.
nuevo; mutar 's/^  cancel-in-progress: true$/  cancel-in-progress: false/' "$wf/ci.yml"
esperar 1 'se dispara en pull_request y no declara concurrency con cancel-in-progress'

# Un cancel-in-progress: true a nivel de job no reemplaza al de nivel raíz.
nuevo; mutar '/^concurrency:$/,/^  cancel-in-progress: true$/d; s/^    timeout-minutes: 30$/    timeout-minutes: 30\n    concurrency:\n      group: x\n      cancel-in-progress: true/' "$wf/ci.yml"
esperar 1 'se dispara en pull_request y no declara concurrency'

# Trigger en forma de lista también cuenta como pull_request.
nuevo; mutar '/^concurrency:$/,/^  cancel-in-progress: true$/d; s/^on:$/on: [pull_request, push]/; /^  pull_request:$/d; /^  push:$/d; /^    branches: \[main\]$/d' "$wf/ci.yml"
esperar 1 'se dispara en pull_request'

# La expresión que cancela solo en PR es válida.
nuevo; mutar "s/^  cancel-in-progress: true\$/  cancel-in-progress: \${{ github.event_name == 'pull_request' }}/" "$wf/ci.yml"
esperar 0 'Política de workflows OK'

# Otra expresión cualquiera no lo es.
nuevo; mutar "s/^  cancel-in-progress: true\$/  cancel-in-progress: \${{ github.ref != 'refs\/heads\/main' }}/" "$wf/ci.yml"
esperar 1 'no declara concurrency con cancel-in-progress'

# Sin trigger pull_request no se exige concurrency.
nuevo; mutar '/^concurrency:$/,/^  cancel-in-progress: true$/d; /^  pull_request:$/d' "$wf/ci.yml"
esperar 0 'Política de workflows OK'

# Despliegue (en bloque, no en flujo: la heurística lee la sangría) que no cancela: pasa.
desplegar() {
    cat >"$wf/desplegar.yml" <<'YAML'
name: Despliegue
on:
  workflow_dispatch:
permissions:
  contents: read
concurrency:
  group: despliegue-isla
  cancel-in-progress: false
jobs:
  desplegar:
    runs-on: [self-hosted, isla-demo]
    timeout-minutes: 30
    steps:
      - run: echo desplegar
YAML
}
nuevo; desplegar
esperar 0 'Política de workflows OK'

# Despliegue que cancela en curso: falla.
nuevo; desplegar; mutar 's/^  cancel-in-progress: false$/  cancel-in-progress: true/' "$wf/desplegar.yml"
esperar 1 'desplegar.yml es de despliegue o migración y cancela en curso'

# Despliegue sin concurrency: falla (dos despliegues a la vez sobre la misma isla).
nuevo; desplegar; mutar '/^concurrency:$/,/^  cancel-in-progress: false$/d' "$wf/desplegar.yml"
esperar 1 'desplegar.yml es de despliegue o migración y no declara concurrency'

# Se reconoce por el name aunque el archivo no se llame desplegar*: caso Cloudflare Pages de los presets.
nuevo; desplegar; mv "$wf/desplegar.yml" "$wf/pages.yml"
mutar 's/^name: Despliegue$/name: Compilar y desplegar en Cloudflare Pages/; s/^  cancel-in-progress: false$/  cancel-in-progress: true/' "$wf/pages.yml"
esperar 1 'pages.yml es de despliegue o migración y cancela en curso'

# migrar*.yml también es despliegue aunque su name no lo diga.
nuevo; desplegar; mv "$wf/desplegar.yml" "$wf/migrar.yml"
mutar 's/^name: Despliegue$/name: Base de datos/; s/^  cancel-in-progress: false$/  cancel-in-progress: true/' "$wf/migrar.yml"
esperar 1 'migrar.yml es de despliegue o migración y cancela en curso'

# Despliegue con PR: la expresión de pull_request cumple las dos reglas a la vez.
nuevo; desplegar; mutar "s/^  workflow_dispatch:\$/  workflow_dispatch:\n  pull_request:/; s/^  cancel-in-progress: false\$/  cancel-in-progress: \${{ github.event_name == 'pull_request' }}/" "$wf/desplegar.yml"
esperar 0 'Política de workflows OK'

# Las reglas nuevas también alcanzan a los workflows plantilla de presets.
nuevo; mkdir -p "$tmp/repo/presets/demo/archivos/.github/workflows"
sed -E '/^    timeout-minutes: 30$/d' "$wf/ci.yml" >"$tmp/repo/presets/demo/archivos/.github/workflows/demo.yml"
esperar 1 'presets/demo/archivos/.github/workflows/demo.yml tiene un job sin timeout-minutes'

```

**Verificación:**
- Rojo (bloque de test insertado, script sin la regla): `bash $S/verificar.sh workflows-timeout 3 --rojo 'bash tools/security/check-workflow-policy.test.sh'`
  sale ≠ 0 (observado: 1, «se esperaba salida 1 y fue 0» en el primer caso nuevo).
- Verde: `bash $S/verificar.sh workflows-timeout 3 'bash tools/security/check-workflow-policy.test.sh && bash tools/security/check-workflow-policy.sh . && shellcheck -S warning tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.test.sh && bash .superpowers/minimax/workflows-timeout/aceptacion-t2.sh'` sale 0.

## Tarea 4: el CI corre la prueba del checker, y la documentación lo dice

**Archivos:**
- `.github/workflows/supply-chain.yml`, job `policy`: después del paso «Verificar política de seguridad» (`:28-29`) agrega:
  ```yaml
      - name: Probar el checker de política de workflows
        run: bash tools/security/check-workflow-policy.test.sh
  ```
  No cambies `timeout-minutes: 10`, los permisos ni el resto de los pasos.
- `docs/CI-CD-SUPPLY-CHAIN.md`:
  - En el párrafo de `:12-16`, añade que el checker también exige `timeout-minutes` (entero de 1 a 60) en todo job y
    `concurrency` con `cancel-in-progress` (true o `${{ github.event_name == 'pull_request' }}`) en workflows con
    `pull_request`. Añade también que los de despliegue o migración, reconocidos por nombre de archivo o por `name:`, nunca
    llevan `cancel-in-progress: true`.
  - Documenta la salvedad: la heurística lee la sangría estándar (2 espacios para los jobs, 4 para sus claves).
  - En el bloque de `:63-67`, agrega `bash tools/security/check-workflow-policy.test.sh`.

**Test de aceptación (comando completo):**

```bash
f=.github/workflows/supply-chain.yml
awk '/^  policy:/{p=1;next} p&&/^  [a-z]/{p=0} p' "$f" | grep -qxF '        run: bash tools/security/check-workflow-policy.test.sh' \
  && [ "$(git diff --numstat origin/develop -- "$f" | awk '{print $1" "$2}')" = "3 0" ] \
  && grep -q 'timeout-minutes' docs/CI-CD-SUPPLY-CHAIN.md \
  && grep -q 'cancel-in-progress' docs/CI-CD-SUPPLY-CHAIN.md \
  && grep -qF 'bash tools/security/check-workflow-policy.test.sh' docs/CI-CD-SUPPLY-CHAIN.md \
  && bash tools/security/check-workflow-policy.sh . \
  && bash tools/security/check-toolchain-pins.sh .
```

(`3 0` corresponde a dos líneas del paso más una en blanco de separación. Si no dejas la línea en blanco, el valor es `2 0` y el
test falla. Deja la línea en blanco, como entre los pasos existentes `:29-31`.)

**Verificación:**
- Rojo: `bash $S/verificar.sh workflows-timeout 4 --rojo 'awk "/^  policy:/{p=1;next} p&&/^  [a-z]/{p=0} p" .github/workflows/supply-chain.yml | grep -qxF "        run: bash tools/security/check-workflow-policy.test.sh"'` sale ≠ 0.
- Verde: `bash $S/verificar.sh workflows-timeout 4 'f=.github/workflows/supply-chain.yml; awk "/^  policy:/{p=1;next} p&&/^  [a-z]/{p=0} p" "$f" | grep -qxF "        run: bash tools/security/check-workflow-policy.test.sh" && [ "$(git diff --numstat origin/develop -- "$f" | cut -f1,2 --output-delimiter=" ")" = "3 0" ] && grep -q timeout-minutes docs/CI-CD-SUPPLY-CHAIN.md && grep -q cancel-in-progress docs/CI-CD-SUPPLY-CHAIN.md && grep -qF "bash tools/security/check-workflow-policy.test.sh" docs/CI-CD-SUPPLY-CHAIN.md && bash tools/security/check-workflow-policy.sh . && bash tools/security/check-toolchain-pins.sh .'` sale 0.

## Tarea 5: correcciones de la revisión y la crítica

Las Tareas 1 a 4 están commiteadas (`5908aaa1`, `c15d7f6e`, `ac90af35`, `88036803`). Codex devolvió CAMBIOS
(`.superpowers/minimax/workflows-timeout/revision-1.md`) y la crítica de Opus
(`~/Dev/reports/personal/critica-opus-planes-sensibles-20261201.md` §3) confirma sus tres puntos y agrega otros. Esta
tarea los corrige en una ronda, sin re-sellar ni tocar los casos ya escritos del test.

**Diagnóstico** (sobre `88036803`):
- `check-workflow-policy.sh:80`: en el concurrency raíz en flujo, `sub(/[[:space:]]*[,}].*$/, "", v)` corta desde la
  primera `}`. Por eso `{ group: x, cancel-in-progress: ${{ github.event_name == 'pull_request' }} }` queda en
  `${{ github.event_name == 'pull_request'` y se rechaza. En bloque (`:84`), `"${{ … }}"` entre comillas se rechaza
  porque no se quitan las comillas, y `true` con espacios finales también se rechaza. (Codex 1)
- `:68`: el regex sin ancla acepta `timeout-minutes: 5,` dentro de `env: {…}`, de un `run: "…"` o de
  `max-timeout-minutes`. `:69`: `(^|[{,][[:space:]]*)uses:` casa con el `{ uses:` de un step, así que el job queda como
  reutilizable y exento sin tener timeout. (Codex 2, crítica 2)
- `:63` y `:65`: el awk solo entra con `^jobs:[[:space:]]*$` y solo ve ids a 2 espacios y sin comillas. Con
  `jobs: # comentario`, con jobs a 4 espacios o con `  "build":`, sale 0 sin revisar ningún job. (crítica 3)
- `:102`: la regla de despliegue solo busca el literal `cancel-in-progress:[[:space:]]*true`. Por eso pasan
  `${{ true }}`, `"true"` y `${{ github.event_name == 'push' }}` (este último cancela justo los despliegues de main).
  (crítica 4)
- `:36` y `:89`: los triggers se anclan con `^on:`, así que `'on': [pull_request]` y `"on": pull_request` (la forma que
  se usa por el problema de YAML 1.1) evaden las reglas 2 y `pull_request_target`. (crítica 5)
- `:51`: la clasificación por `name:` no reconoce «Publicar en producción». (crítica 6)
- Tests: falta el caso «job en flujo con timeout» (ahora un negativo documentado) y el de `cancel-in-progress: true` a
  nivel de job en un despliegue. (Codex 3, crítica 7)

**Formas que usan los workflows existentes** (`git -C /home/cesar/ai-worktrees/hefesto-scaffold-workflows-timeout ls-files '*.yml' | grep workflows`,
20 archivos: 16 raíz y 4 de presets, contando
`presets/python-fastapi/archivos/services/automation/.github/workflows/python-fastapi.yml`, que el `find` del checker
también recorre). Todos usan:
- `on:` sin comillas y en bloque, `jobs:` solo en su línea, sin comentario;
- jobs a 2 espacios, ids sin comillas, en bloque (ninguno en flujo) y claves a 4 espacios;
- `concurrency:` raíz en bloque con `  cancel-in-progress:` sin comillas y sin comentario. Los valores son:
  - `true` en 14: `base-images`, `ci`, `contratos-node`, `core-rs`, `core-wasm`, `data-py`, `esquemas-ui`, `gateway-go`,
    `generador`, `integracion-nucleo`, `motor-declarativo`, `preview`, `supply-chain`, y los presets `consola` y
    `python-fastapi`;
  - `false` en `desplegar`, `migrar` y el preset `terreno-cloudflare-pages`;
  - la expresión de PR en `gateway-imagen` y el preset `astro-cloudflare-pages`.
- Ninguno tiene `cancel-in-progress` a nivel de job.
- Los `name:` raíz que clasifican como despliegue son «Despliegue», «Migrar» y los dos «Compilar y desplegar … en
  Cloudflare Pages». Ningún otro `name:` raíz contiene publicar, produccion, producción o release. `base-images.yml`
  («Imágenes base», `true`) y `gateway-imagen.yml` (su job se llama `publicar`, pero eso es un id de job, no el `name:`
  raíz) siguen sin ser despliegue.

Conclusión: las reglas nuevas no ponen en rojo ningún workflow existente. Lo prueba el último caso del test
(`esperar_en "$repo" 0`), que corre sobre el árbol real. **No lo ejecuté al escribir este plan**: el editor no tenía
permiso para correr nada fuera de los archivos de plan. La lectura de arriba sale de `grep` sobre el árbol.

**Reglas nuevas** (reemplazan las partes correspondientes de la Tarea 3; lo demás sigue igual):

1. **Lectura de jobs, que falla cerrado.**
   - El encabezado se reconoce con `^jobs:[[:space:]]*(#.*)?$`.
   - Un id de job es una línea a exactamente 2 espacios: `^  ("[^"]+"|'[^']+'|[A-Za-z0-9_-]+):`. Las comillas se quitan
     para el mensaje.
   - Si lo que sigue a los dos puntos del id no está vacío y no empieza con `#`, el job está en forma de flujo y **se rechaza
     siempre**, con `FALLO: <rel> tiene un job sin timeout-minutes válido (entero 1..60): <job> (forma de flujo no soportada)`.
     Desaparecen los dos regex de `:68-69`.
   - En bloque solo cuentan `^    timeout-minutes:[[:space:]]*([1-9]|[1-5][0-9]|60)[[:space:]]*(#.*)?$` y `^    uses:`,
     a exactamente 4 espacios, como hoy.
   - Si el archivo no tiene encabezado reconocido, o lo tiene pero no se reconoció ningún id (jobs a 4 espacios,
     `jobs: {…}` o `"jobs":`): `FALLO: <rel>: no se pudieron leer los jobs (sangría estándar requerida).`, un solo
     incumplimiento.
   - Sugerencia: que el awk imprima líneas `SIN<TAB>job`, `FLUJO<TAB>job` o `ILEGIBLE`, y que el `while` de bash elija el
     mensaje. Para la comilla simple dentro del awk usa `\047`, no cierres la comilla de bash.
2. **Valor de `cancel-in-progress`.** Una sola función (awk o bash) toma el texto que sigue a `cancel-in-progress:` y
   devuelve el valor así:
   - si empieza con `"?\$\{\{[^}]*\}\}"?`, el valor es esa expresión completa;
   - si no, se corta en ` #` (comentario) y luego en la primera `,` o `}` (cierre del flujo);
   - al final se recortan los espacios finales.

   Se ignoran las líneas cuyo primer carácter no blanco es `#`.
   - `expresión de PR` = el regex actual de `:86` sobre el valor, después de quitar **comillas dobles envolventes**.
   - **Regla 2** (trigger `pull_request`): el `concurrency` raíz (en su misma línea en flujo, o en `  cancel-in-progress:`
     del bloque) vale si su valor es exactamente `true` (sin comillas) o la expresión de PR. `"true"` entre comillas no
     vale: falla cerrado.
   - **Regla 3** (despliegue): **cada** `cancel-in-progress:` del archivo, en cualquier nivel o forma, tiene que valer
     exactamente `false` (sin comillas) o la expresión de PR. Cualquier otro valor (`true`, `"true"`, `${{ true }}`,
     `${{ github.event_name == 'push' }}`, vacío) da **un** incumplimiento por archivo:
     `FALLO: <rel> es de despliegue o migración y cancela en curso (cancel-in-progress distinto de false o de la expresión de pull_request).`
     El prefijo `… es de despliegue o migración y cancela en curso` no cambia, porque los tests de la Tarea 3 lo buscan.
3. **Triggers con `on` entre comillas.** En las dos reglas de trigger (`pull_request_target` en `:36` y `pull_request` en
   `:89`), `^on:` pasa a `^(["']?on["']?|true):`. El resto de cada regex no cambia.
4. **Despliegue por nombre.** La regex de `name:` raíz (`:51`) pasa a
   `^name:.*(desplegar|despliegue|deploy|migrar|publicar|produccion|producción)` con `-i`. Las dos formas de
   «producción» van en alternancia y no como `producci[oó]n`: con bytes UTF-8 en una clase, `ó` no casa como un solo
   carácter en locale C. `release` ya entra por nombre de archivo y no se agrega al `name:` (ver «Fuera de
   alcance»). `base-images.yml` sigue fuera de alcance.
5. **Documentación** (`docs/CI-CD-SUPPLY-CHAIN.md`, la salvedad de la sangría que agregó la Tarea 4): decir que los jobs
   en forma de flujo no se admiten (el checker los rechaza), que el encabezado `jobs:` admite comentario, que los ids
   van a 2 espacios (con o sin comillas) y sus claves a 4, que cualquier otra forma falla cerrado, y que en despliegues
   `cancel-in-progress` solo puede ser `false` o la expresión de pull_request. Debe aparecer el texto `forma de flujo`.

**Archivos:** `tools/security/check-workflow-policy.sh`, `tools/security/check-workflow-policy.test.sh` (solo insertar el
bloque de abajo) y `docs/CI-CD-SUPPLY-CHAIN.md` (solo la salvedad del punto 5). Nada más.

**Test de aceptación (contenido completo obligatorio):** inserta este bloque en `check-workflow-policy.test.sh` justo
**antes** de la línea `# El repo real cumple la política.`, debajo del bloque de la Tarea 3. No toques ningún caso
existente: el caso `flujo` de la Tarea 3 sigue pasando, porque el mensaje nuevo contiene su texto.

```bash
# --- Correcciones de la revisión de Codex y de la crítica (Tarea 5) ---

# escribir ARCHIVO: reemplaza $wf/ARCHIVO con la entrada estándar (fixtures completas, sin sed).
escribir() { cat >"$wf/$1"; }

# Codex 1: concurrency raíz en flujo con la expresión de pull_request completa (sus «}}» no la cortan).
nuevo; escribir ci.yml <<'YAML'
name: CI
on:
  pull_request:
permissions:
  contents: read
concurrency: { group: ci-x, cancel-in-progress: ${{ github.event_name == 'pull_request' }} }
jobs:
  tests:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - run: echo hola
YAML
esperar 0 'Política de workflows OK'

# Codex 1: en bloque, la expresión entre comillas dobles y «true» con espacios finales también valen.
nuevo; mutar "s/^  cancel-in-progress: true\$/  cancel-in-progress: \"\${{ github.event_name == 'pull_request' }}\"/" "$wf/ci.yml"
esperar 0 'Política de workflows OK'
nuevo; mutar 's/^  cancel-in-progress: true$/  cancel-in-progress: true   /' "$wf/ci.yml"
esperar 0 'Política de workflows OK'
# «"true"» es una cadena, no el booleano: falla cerrado.
nuevo; mutar 's/^  cancel-in-progress: true$/  cancel-in-progress: "true"/' "$wf/ci.yml"
esperar 1 'no declara concurrency con cancel-in-progress'

# Codex 2, Codex 3 y crítica 2: todo job en forma de flujo se rechaza. También con un timeout válido (negativo
# documentado), con un «uses:» de step, con timeout-minutes dentro de env o como llamada a un reutilizable.
for flujo in \
    '  flujo: { runs-on: ubuntu-24.04, timeout-minutes: 10, steps: [{ run: "true" }] }' \
    '  flujo: { runs-on: ubuntu-24.04, steps: [{ uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 }] }' \
    '  flujo: { runs-on: ubuntu-24.04, env: { timeout-minutes: 5, X: "1" }, steps: [{ run: "true" }] }' \
    '  flujo: { uses: ./.github/workflows/otro.yml }'; do
    nuevo; printf '%s\n' "$flujo" >>"$wf/ci.yml"
    esperar 1 'sin timeout-minutes válido (entero 1..60): flujo (forma de flujo no soportada)'
done

# Codex 2: en bloque solo cuenta timeout-minutes a 4 espacios; dentro de env (6 espacios) no.
nuevo; mutar 's/^    timeout-minutes: 30$/    env:\n      timeout-minutes: 30/' "$wf/ci.yml"
esperar 1 'sin timeout-minutes válido (entero 1..60): tests'

# Crítica 3: «jobs:» con comentario se reconoce, con y sin timeout.
nuevo; mutar 's/^jobs:$/jobs: # trabajos/' "$wf/ci.yml"
esperar 0 'Política de workflows OK'
nuevo; mutar 's/^jobs:$/jobs: # trabajos/; /^    timeout-minutes: 30$/d' "$wf/ci.yml"
esperar 1 'sin timeout-minutes válido (entero 1..60): tests'

# Crítica 3: ids entre comillas se reconocen.
nuevo; mutar 's/^  tests:$/  "tests":/' "$wf/ci.yml"
esperar 0 'Política de workflows OK'
nuevo; cat >>"$wf/ci.yml" <<'YAML'
  'lint':
    runs-on: ubuntu-24.04
    steps:
      - run: echo lint
YAML
esperar 1 'sin timeout-minutes válido (entero 1..60): lint'

# Crítica 3: jobs a 4 espacios, «jobs:» en flujo o sin jobs: falla cerrado.
nuevo; escribir ci.yml <<'YAML'
name: CI
on:
  push:
permissions:
  contents: read
jobs:
    tests:
        runs-on: ubuntu-24.04
        timeout-minutes: 30
        steps:
          - run: echo hola
YAML
esperar 1 'no se pudieron leer los jobs (sangría estándar requerida)'
nuevo; mutar '/^jobs:$/,$d' "$wf/ci.yml"
printf '%s\n' 'jobs: { tests: { runs-on: ubuntu-24.04, timeout-minutes: 30, steps: [{ run: "true" }] } }' >>"$wf/ci.yml"
esperar 1 'no se pudieron leer los jobs (sangría estándar requerida)'
nuevo; mutar '/^jobs:$/,$d' "$wf/ci.yml"
esperar 1 'no se pudieron leer los jobs (sangría estándar requerida)'

# Crítica 5: «'on':» y «"on":» también disparan las reglas de pull_request y pull_request_target.
con_on() {
    escribir ci.yml <<YAML
name: CI
$1
permissions:
  contents: read
jobs:
  tests:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - run: echo hola
YAML
}
nuevo; con_on "'on': [pull_request]"
esperar 1 'se dispara en pull_request'
nuevo; con_on '"on": pull_request'
esperar 1 'se dispara en pull_request'
nuevo; con_on "'on': [pull_request_target]"
esperar 1 'usa pull_request_target'
nuevo; con_on "'on': [push]"
esperar 0 'Política de workflows OK'

# Crítica 4: en un despliegue, todo cancel-in-progress es false o la expresión de pull_request.
for valor in "\${{ true }}" '"true"' "\${{ github.event_name == 'push' }}"; do
    nuevo; desplegar
    mutar "s/^  cancel-in-progress: false\$/  cancel-in-progress: $valor/" "$wf/desplegar.yml"
    esperar 1 'desplegar.yml es de despliegue o migración y cancela en curso'
done

# Codex 3: cancel-in-progress: true a nivel de job en un despliegue cuyo concurrency raíz no cancela.
nuevo; desplegar; mutar 's/^    timeout-minutes: 30$/    timeout-minutes: 30\n    concurrency:\n      group: job-x\n      cancel-in-progress: true/' "$wf/desplegar.yml"
esperar 1 'desplegar.yml es de despliegue o migración y cancela en curso'

# Despliegue con concurrency raíz en flujo: true falla, false pasa.
despliegue_flujo() {
    escribir desplegar.yml <<YAML
name: Despliegue
on:
  workflow_dispatch:
permissions:
  contents: read
concurrency: { group: d, cancel-in-progress: $1 }
jobs:
  desplegar:
    runs-on: [self-hosted, isla-demo]
    timeout-minutes: 30
    steps:
      - run: echo desplegar
YAML
}
nuevo; despliegue_flujo true
esperar 1 'desplegar.yml es de despliegue o migración y cancela en curso'
nuevo; despliegue_flujo false
esperar 0 'Política de workflows OK'

# Despliegue: false con comentario y la expresión de PR entre comillas (con trigger PR) pasan.
nuevo; desplegar; mutar 's/^  cancel-in-progress: false$/  cancel-in-progress: false # nunca a mitad/' "$wf/desplegar.yml"
esperar 0 'Política de workflows OK'
nuevo; desplegar; mutar "s/^  workflow_dispatch:\$/  workflow_dispatch:\n  pull_request:/; s/^  cancel-in-progress: false\$/  cancel-in-progress: \"\${{ github.event_name == 'pull_request' }}\"/" "$wf/desplegar.yml"
esperar 0 'Política de workflows OK'

# Crítica 6: se reconoce el despliegue por un name de publicación o producción.
for nombre in 'Publicar en producción' 'Subir a produccion' 'Publicar imagen'; do
    nuevo; desplegar; mv "$wf/desplegar.yml" "$wf/cd.yml"
    mutar "s/^name: Despliegue\$/name: $nombre/; s/^  cancel-in-progress: false\$/  cancel-in-progress: true/" "$wf/cd.yml"
    esperar 1 'cd.yml es de despliegue o migración y cancela en curso'
done

```

Qué falla hoy (rojo esperado, leído del awk de `88036803`, no ejecutado):
- sale 1 y se espera 0: el concurrency en flujo con la expresión completa, la expresión entre comillas dobles en CI,
  `true   ` con espacios finales y la expresión de PR entre comillas en despliegue;
- sale 0 y se espera 1:
  - los cuatro jobs en flujo (timeout válido, `uses:` de step y timeout en `env`, que el regex sin ancla acepta, y
    `{ uses: … }`, que queda exento);
  - `jobs: # trabajos` sin timeout y `'lint'` sin timeout (no se leen los jobs);
  - los tres casos de falla cerrado;
  - `'on'` y `"on"` con pull_request, y `'on'` con pull_request_target;
  - `${{ true }}`, `"true"` y la expresión de push en despliegue;
  - los tres nombres de publicación.

Pasan antes y después, como guardas: `"true"` en CI (1), timeout dentro de `env` en bloque (1), `jobs: # trabajos` con
timeout y `"tests":` (0, hoy por accidente porque no lee ningún job), `'on': [push]` (0), job-level `true` en
despliegue (1), concurrency raíz en flujo con `true` (1) y con `false` (0), y `false # …` en bloque (0). El bloque completo
sale ≠ 0 hoy.

**Verificación:**
- Rojo (bloque insertado, script sin cambios): `bash $S/verificar.sh workflows-timeout 5 --rojo 'bash tools/security/check-workflow-policy.test.sh'` sale ≠ 0.
- Verde: `bash $S/verificar.sh workflows-timeout 5 'bash tools/security/check-workflow-policy.test.sh && bash tools/security/check-workflow-policy.sh . && shellcheck -S warning tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.test.sh && grep -q "forma de flujo" docs/CI-CD-SUPPLY-CHAIN.md && bash .superpowers/minimax/workflows-timeout/aceptacion-t2.sh'` sale 0.

Si un caso resulta imposible de satisfacer tal como está escrito, no lo cambies: escribe `bloqueo.md` con la salida real.

**Crítica 8 (comparar contra `a62d497a` y no contra `origin/develop`):** solo se aplica a la verificación final, que de
todos modos se vuelve a correr después de esta tarea. Los comandos de T2 y T4 (y `aceptacion-t2.sh`, con sha256 fijo)
no se tocan: ya están en verde en `verificacion.txt`, y cambiar su texto invalidaría ese registro. Si `origin/develop`
avanza y toca esos archivos antes de la revisión, el falso rojo se diagnostica ahí.

## Verificación final

- `bash $S/verificar.sh workflows-timeout final 'bash tools/security/check-workflow-policy.test.sh && bash tools/security/check-toolchain-pins.test.sh && bash tools/security/check-workflow-policy.sh . && bash tools/security/check-toolchain-pins.sh .'`
- `bash $S/verificar.sh workflows-timeout final 'shellcheck -S warning tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.test.sh'`
- `bash $S/verificar.sh workflows-timeout final 'bash .superpowers/minimax/workflows-timeout/aceptacion-t2.sh'`
- `bash $S/verificar.sh workflows-timeout final 'test -z "$(git diff --name-only a62d497a -- . | grep -vxE "tools/security/check-workflow-policy(\.test)?\.sh|presets/(astro-react|terreno)/archivos/\.github/workflows/(astro|terreno)-cloudflare-pages\.yml|\.github/workflows/supply-chain\.yml|docs/CI-CD-SUPPLY-CHAIN\.md")"'`
  (el diff solo toca las rutas permitidas).
- `bash $S/verificar.sh workflows-timeout final 'red-team-fuzzer .'`
- `bash $S/verificar.sh workflows-timeout final 'universal-pattern-detector --with-semgrep .'`

Los tests Pest de workflows corren en el CI del PR, no acá: `PlantillasDeWorkflowsDePresetsTest`, `FrontendAstroReactTest`,
`CiDelNucleoTest` y `WorkflowDeDespliegueTest`. No los toca este cambio: ninguno fija `cancel-in-progress` de los dos presets.

## Fuera de alcance

- `setup-php` sin fijar y `ubuntu-latest`: ya están resueltos en develop. `ubuntu-latest` lo vigila `check-toolchain-pins.sh`
  y no se duplica.
- `timeout-minutes` por step y la regla opcional para pasos `composer install`/`npm ci`/`playwright install`. Los valores
  del insumo no están medidos con `gh run list`.
- Cambiar `cancel-in-progress: true` por la expresión de PR en los workflows de CI con push a main (`ci.yml:18`,
  `generador.yml:20`, `supply-chain.yml:15` y demás). La regla acepta ambos. Es la recomendación del insumo §2.5 y queda
  como decisión aparte, porque también hay tests Pest que fijan `true` (`CiDelNucleoTest.php:325` y `PreviewConcurrenciaPorPrTest.php:21`).
- `base-images.yml`: publica imágenes con `cancel-in-progress: true`. Su `name:` no lo clasifica como despliegue y publica solo
  en schedule o dispatch sobre main. Revisarlo aparte si se quiere tratarlo como publicación.
- Propagar el checker y su test a `hefesto-cotizador`, `calify-fit-api`, `portafolio-backend` y al resto de los hijos (insumo
  §4, pasos 2 a 4), y decidir una única fuente (workflow reutilizable o propagador).
- Parser YAML real (`yq`): la heurística por sangría queda documentada. Desde la Tarea 5, lo que no reconoce falla
  cerrado.
- Sumar `release` a la regex de `name:` (la crítica lo sugiere): ya entra por nombre de archivo, y en los hijos podría
  reclasificar workflows que no despliegan. Es una decisión aparte.
- Comportamiento del despachador `ci-xeon` cuando vence un `timeout-minutes`.

PLAN_LISTO
