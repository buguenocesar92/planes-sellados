# Insumo: plantilla de workflows Hefesto con timeouts y concurrency

Fecha: 2026-12-01. Solo lectura sobre `~/Dev/personal` (no se tocó `~/Dev/muni`). Rutas relativas a `~/Dev/personal`.

## 1. Fuente de verdad

**No hay workflow reutilizable (`workflow_call`) en ningún repo personal.** Búsqueda en `hefesto-scaffold`: 0 coincidencias.
La plantilla es el propio árbol del scaffold, que se copia al proyecto generado:

- `hefesto-scaffold/.github/workflows/{ci,desplegar,migrar,generador}.yml` son los workflows del scaffold. El preset `completo` los hereda
  y solo reescribe la isla y el repo con `ReemplazarTexto` (`presets/completo/Preset.php:79` y `:83`). `generador.yml` se quita al generar.
- Los presets de frontend añaden workflows propios:
  `presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml` y `presets/inertia-react/archivos/.github/workflows/consola.yml`.
- **No existe `stubs/` ni repo central.** Cada repo generado queda con su copia y deriva por su cuenta.

**Checker de política: `tools/security/check-workflow-policy.sh`.**

- La copia más antigua que hay es `hefesto-cotizador/tools/security/check-workflow-policy.sh` (58 líneas).
- Copias idénticas (mismo md5 `c4f6842c...`) en `calify-fit-api` y `portafolio-backend`.
- **`hefesto-scaffold` NO lo tiene** (`tools/security/` no existe). Por eso no es canónico: es un parche propagado a mano desde cotizador.
- Lo invoca `hefesto-cotizador/.github/workflows/supply-chain.yml:27`; está documentado en `docs/CI-CD-SUPPLY-CHAIN.md:13`.
- Revisa: `permissions:` declarado, sin `read-all`/`write-all`, actions con SHA de 40 caracteres, sin `pull_request_target`, sin `curl|sh`.
  También recorre `presets/*/.github/workflows` (línea 46).
- **El checker NO verifica `ubuntu-latest`**, aunque el encargo lo da por hecho. Lo confirman las líneas 18 a 44 del script.
  Hoy `ubuntu-latest` sigue en scaffold, portal, recordatorios, laravel-ui, pos, signudoc, calify-fit-api y registro.
  Hay que añadir esa regla al mismo tiempo (ver sección 3).
- **No existe `check-workflow-policy.test.sh`.** El patrón de pruebas shell es el hermano
  `hefesto-cotizador/tools/security/check-toolchain-pins.test.sh`: copia el repo a un tmp, muta con `sed` y exige código y texto de salida.
  La propuesta lo sigue.
- **Desfase que bloquea el despliegue de la regla:** el `ci.yml` del scaffold usa `shivammathur/setup-php@v2` (línea 75) y `ubuntu-latest`.
  Cotizador ya tiene el SHA fijado (`eb7c497e... # 2.40.0`, línea 80) y `ubuntu-24.04`.
  Es decir, el scaffold está por detrás de sus hijos, y el checker actual fallaría sobre él.

Selección de runner en los repos con Xeon (`portafolio-backend/.github/workflows/ci.yml:27`):
`${{ vars.RUNNER_CI == 'xeon' && (<no es fork>) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`.
Los despliegues y migraciones usan `[self-hosted, isla-<slug>]`.

## 2. Relevamiento (13 repos, 46 workflows más 2 de presets)

Método: script Python sobre `.github/workflows/*.yml`. Se contó `concurrency:` de nivel raíz y `timeout-minutes:` a 4 espacios (job) y a 6 o más (step).
`Conc` es el valor de `cancel-in-progress`. `Timeout job` es jobs con timeout sobre jobs totales.
**Ningún workflow tiene `timeout-minutes` a nivel de step**: 0 de 48.

| Workflow | Triggers | Conc | Timeout job | Pasos largos |
|---|---|---|---|---|
| scaffold `ci.yml` | PR, push, dispatch | true | 4/4 (30) | setup-php, composer install, npm ci x2, playwright install, Pest, PHPStan, E2E |
| scaffold `generador.yml` | PR, push | true | 1/1 | setup-php, composer, npm ci, Pest, PHPStan |
| scaffold deploy | push, dispatch | false | 1/1 | (self-hosted isla) |
| scaffold `migrar.yml` | dispatch | false | 1/1 | (self-hosted isla) |
| preset `consola.yml` | PR, push | true | **0/1** | npm ci, build |
| preset `astro-cloudflare-pages.yml` | push, repo_dispatch | true | 1/1 | build Astro |
| cotizador `ci.yml` | PR, push | true | 4/4 (30) | los mismos que scaffold |
| cotizador `supply-chain.yml` | PR, push | true | 4/4 | escáneres |
| cotizador `preview.yml` | PR | true | 1/1 | build preview |
| cotizador `astro-cloudflare-pages.yml` | PR, push, dispatch | true | 1/1 | npm ci, build |
| cotizador deploy y migrar | push, dispatch | false | 1/1 c/u | (isla) |
| portal `ci.yml` | PR, push | true | 4/4 | igual que scaffold |
| portal `consola.yml` | PR, push | true | **0/1** | npm ci |
| portal deploy y migrar | push, dispatch | false | 1/1 c/u | (isla) |
| laravel-ui `ci.yml` | PR, push | **N** | **0/1** | setup-php, composer, npm ci, Pest, PHPStan |
| recordatorios `ci.yml` | PR, push | true | 4/4 | igual que scaffold |
| recordatorios deploy | push, dispatch | false | 2/2 | docker build |
| pos `ci.yml` | PR, push | **N** | **0/1** | (sin pasos largos detectados) |
| pos `docker-publish.yml` | push | **N** | **0/1** | docker build y push |
| signudoc `ci.yml` | PR, push | true | **0/2** | npm ci, playwright |
| signudoc `codeql`, `dependency-audit`, `scorecard` | PR, push, schedule | **N** | **0/4** | CodeQL, npm ci |
| signudoc `release-artifacts.yml` | release, dispatch | N | **0/1** | npm ci, build |
| signudoc `update-signudoc.yml` | release, schedule | false | 1/1 | |
| calify-fit-api `ci.yml` y `supply-chain.yml` | PR, push | true | 4/4 c/u | igual que scaffold |
| calify-fit-api `preview.yml` | PR | true | 1/1 | |
| calify-fit-api deploy y migrar | push, dispatch | false | 1/1 c/u | (isla) |
| portafolio-backend `ci.yml` | PR, push | true | 4/4 | igual, runner Xeon o ubuntu-24.04 |
| portafolio-backend `motor-declarativo.yml` | PR, push | true | 2/2 | setup-php, composer, npm ci, cargo y go |
| portafolio-backend `esquemas-ui`, `preview`, `supply-chain` | PR, push | true | 1/1, 1/1, 4/4 | npm ci |
| portafolio-backend deploy y migrar | push, dispatch | false | 1/1 c/u | (isla) |
| registro `ci.yml` | PR, push | **N** | **0/1** | |
| registro deploy | sin `on:` detectado | false | 1/1 | (isla) |
| lead-finder deploy y migrar | dispatch | false | 1/1 c/u | (isla) |
| infra-contabo `ci.yml` | PR, push | true | 3/3 | |

(La lista omite 8 workflows de wt-* y repos menores; el patrón es el mismo.)

Hallazgos:

1. **Los jobs de CI nacidos del scaffold ya tienen `timeout-minutes: 30`** (cotizador, calify-fit-api, portafolio-backend, portal, recordatorios).
   Es un valor único y grueso. Sirve de tope, pero no corta un `npm ci` colgado antes de 30 minutos.
2. **Cero timeouts por step.** Un `setup-php` o un `playwright install` colgado consume los 30 minutos completos del slot del Xeon.
3. **Sin `concurrency` ni timeout en:** laravel-ui, pos (CI y docker-publish), signudoc (codeql, audit, scorecard, release), registro `ci`.
   Sin timeout solamente: `consola.yml` del preset `inertia-react` y de portal.
   El default de GitHub es 360 minutos, así que son los de peor riesgo.
4. **Las reglas de `concurrency` ya están bien aplicadas en deploy, migrar y release.** Los deploy usan `cancel-in-progress: false`
   (lo vi en scaffold, cotizador, portal, calify-fit-api, portafolio-backend, registro, update-signudoc).
   Esto confirma que la excepción para deploy ya es convención; la regla nueva debe codificarla, no inventarla.
5. **Matiz:** el grupo es `ci-${{ github.ref }}` con `cancel-in-progress: true` también en `push`.
   Un segundo push a `main` cancela el CI del anterior, y eso no es lo que pide la auditoría (solo PR).
   Propuesta: `cancel-in-progress: ${{ github.event_name == 'pull_request' }}`.

## 3. Propuesta

### 3.1 Plantilla de workflow de PR/CI

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main, develop]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}   # nunca cancelar un push a main

jobs:
  tests:
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@<sha> # vX
      - name: Setup PHP
        uses: shivammathur/setup-php@<sha> # 2.40.0
        timeout-minutes: 5
      - name: Instalar dependencias PHP
        timeout-minutes: 10
        run: composer install --no-interaction --prefer-dist --no-progress
      - name: Instalar dependencias JS
        timeout-minutes: 10
        run: npm ci
      - name: PHPStan
        timeout-minutes: 10
        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
      - name: Pest
        timeout-minutes: 20
        run: php -d memory_limit=1G ./vendor/bin/pest
```

Plantilla de deploy, migrar y release:

```yaml
concurrency:
  group: desplegar-${{ github.repository }}   # un solo despliegue a la vez
  cancel-in-progress: false                   # NUNCA true aquí
jobs:
  job:
    timeout-minutes: 20
```

Valores sugeridos (supuestos razonables; los reales deben salir de duraciones medidas en `gh run list`, que no medí):

| Tipo de paso | Timeout |
|---|---|
| setup-php, setup-node, checkout | 5 |
| `composer install`, `npm ci` | 10 |
| `playwright install --with-deps` | 10 |
| PHPStan, Pint, tsc | 10 |
| Pest y Playwright E2E (suite de accesibilidad) | 20 |
| Trivy, gitleaks, CodeQL | 10 a 20 |
| `docker build` y push | 25 |
| Job entero de CI | 30 (se mantiene) |
| Deploy y migrar | 20 (ajustar a lo que ya tienen) |

Regla de coherencia: la suma de los timeouts de step puede superar el del job (no hace falta que coincida).
Cada step debe ser ≤ al job.
En el Xeon, un `timeout-minutes` que vence mata el job y libera el slot; no probé el comportamiento del despachador `ci-xeon`, así que conviene
una corrida de prueba antes de generalizar.

### 3.2 Regla nueva para `check-workflow-policy.sh`

Se añade dentro del bucle `while`, tras la comprobación de `curl|sh` (línea 44):

```bash
    rel="${workflow#"$root/"}"; base="$(basename "$workflow")"
    es_despliegue=0
    [[ "$base" =~ ^(desplegar|migrar|release|publish|docker-publish|update-) ]] && es_despliegue=1

    # 1) todo job declara timeout-minutes (los jobs que solo hacen `uses:` de un workflow reutilizable quedan exentos)
    sin_timeout="$(awk '
        /^jobs:/ {inj=1; next}
        inj && /^[^ #]/ {inj=0}
        inj && /^  [A-Za-z0-9_-]+:[[:space:]]*$/ { if (job != "" && !ok && !reuse) print job; job=$1; ok=0; reuse=0 }
        inj && /^    timeout-minutes:/ {ok=1}
        inj && /^    uses:/ {reuse=1}
        END { if (job != "" && !ok && !reuse) print job }' "$workflow")"
    if [[ -n "$sin_timeout" ]]; then
        printf 'FALLO: %s tiene jobs sin timeout-minutes: %s\n' "$rel" "$(tr '\n' ' ' <<<"$sin_timeout")" >&2
        failures=$((failures + 1))
    fi

    # 2) workflow con trigger pull_request: concurrency con cancel-in-progress (true o expresión de pull_request)
    if (( es_despliegue == 0 )) && grep -Eq '^on:.*pull_request|^[[:space:]]+pull_request:|^[[:space:]]*-[[:space:]]*pull_request' "$workflow"; then
        if ! grep -Eq '^concurrency:' "$workflow" \
           || ! grep -Eq 'cancel-in-progress:[[:space:]]*(true|\$\{\{[^}]*pull_request[^}]*\}\})' "$workflow"; then
            printf 'FALLO: %s se dispara en pull_request y no declara concurrency con cancel-in-progress.\n' "$rel" >&2
            failures=$((failures + 1))
        fi
    fi

    # 3) inversa: un workflow de despliegue no puede cancelarse en curso
    if (( es_despliegue == 1 )) && grep -Eq 'cancel-in-progress:[[:space:]]*true' "$workflow"; then
        printf 'FALLO: %s es de despliegue o release y cancela en curso.\n' "$rel" >&2
        failures=$((failures + 1))
    fi

    # 4) pendiente que el encargo da por hecho
    if grep -Eq 'runs-on:.*ubuntu-latest' "$workflow"; then
        printf 'FALLO: %s usa ubuntu-latest; fijar ubuntu-24.04.\n' "$rel" >&2
        failures=$((failures + 1))
    fi
```

Salvedades honestas:

- La exención va por **nombre de archivo** (prefijo) y por **trigger**: un workflow sin `pull_request` no necesita concurrency.
  Nombrar un archivo `deploy-x.yml` en vez de `desplegar-x.yml` lo saltaría; documentarlo.
- El `awk` supone la sangría estándar de 2 y 4 espacios (la usan los 48 workflows revisados). No entiende YAML de verdad.
  Si algún repo usa 4 espacios para los jobs, falla en falso. Alternativa robusta: `yq`, si es dependencia aceptada.
- No probé el script nuevo; solo lo diseñé contra el patrón existente. Debe pasar la prueba de 3.3 antes de usarse.
- Regla opcional para endurecer: exigir `timeout-minutes` en steps cuyo `run:` contenga `composer install`, `npm ci`, `playwright install`.

### 3.3 Pruebas: `tools/security/check-workflow-policy.test.sh`

Sigue a `check-toolchain-pins.test.sh` (copia a tmp, mutar con `sed`, `esperar <salida> <texto>`). Falta una fixture base con SHA reales.

```bash
#!/usr/bin/env bash
set -euo pipefail
repo="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
script="$repo/tools/security/check-workflow-policy.sh"
tmp="$(mktemp -d)"; trap 'rm -rf "$tmp"' EXIT
sha=eb7c497e18156a6bbabfef1d3a82760b9eda3962

esperar() { local e="$1" t="$2" s est=0
    s="$(bash "$script" "$tmp/repo" 2>&1)" || est=$?
    [[ "$est" -eq "$e" ]] || { printf 'FALLO: salida %s != %s\n%s\n' "$est" "$e" "$s" >&2; exit 1; }
    [[ -z "$t" || "$s" == *"$t"* ]] || { printf 'FALLO: falta «%s»:\n%s\n' "$t" "$s" >&2; exit 1; }
}
base_ci() { # CI válido: PR, concurrency, timeout por job
    mkdir -p "$tmp/repo/.github/workflows"
    cat >"$tmp/repo/.github/workflows/ci.yml" <<EOF
name: CI
on:
  pull_request:
permissions:
  contents: read
concurrency:
  group: \${{ github.workflow }}-\${{ github.ref }}
  cancel-in-progress: true
jobs:
  tests:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: shivammathur/setup-php@$sha # 2.40.0
EOF
}
nuevo() { rm -rf "$tmp/repo"; base_ci; }

nuevo; esperar 0 'Política de workflows OK'
nuevo; sed -i '/timeout-minutes/d' "$tmp/repo/.github/workflows/ci.yml";            esperar 1 'sin timeout-minutes'
nuevo; sed -i '/^concurrency:/,/cancel-in-progress/d' "$tmp/repo/.github/workflows/ci.yml"; esperar 1 'concurrency con cancel-in-progress'
nuevo; sed -i 's/cancel-in-progress: true/cancel-in-progress: false/' "$tmp/repo/.github/workflows/ci.yml"; esperar 1 'cancel-in-progress'
nuevo; sed -i 's/ubuntu-24.04/ubuntu-latest/' "$tmp/repo/.github/workflows/ci.yml"; esperar 1 'ubuntu-latest'
# expresión válida: cancelar solo en PR
nuevo; sed -i 's/cancel-in-progress: true/cancel-in-progress: ${{ github.event_name == '"'"'pull_request'"'"' }}/' "$tmp/repo/.github/workflows/ci.yml"; esperar 0 ''
# despliegue sin concurrency ni PR: exento de la regla 2, pero exige timeout
nuevo; cat >"$tmp/repo/.github/workflows/desplegar.yml" <<EOF
name: Desplegar
on: { workflow_dispatch: {} }
permissions: { contents: read }
concurrency: { group: d, cancel-in-progress: false }
jobs:
  d: { runs-on: ubuntu-24.04, timeout-minutes: 20, steps: [{ run: "true" }] }
EOF
esperar 0 ''
# despliegue que cancela en curso: debe fallar
sed -i 's/cancel-in-progress: false/cancel-in-progress: true/' "$tmp/repo/.github/workflows/desplegar.yml"; esperar 1 'cancela en curso'
printf 'OK: check-workflow-policy\n'
```

Nota: el `d: { ... }` en línea de flujo YAML rompe el `awk` (espera `  d:` solo). Para la prueba de despliegue conviene escribirlo en forma de bloque.
Dejar esa fixture en bloque al implementarla. Esto es un riesgo real de la heurística y confirma la salvedad de `yq`.

## 4. Orden de despliegue

1. **Scaffold primero**, porque los repos generados lo heredan:
   - Fijar SHA de actions y `ubuntu-24.04` en `.github/workflows/{ci,generador}.yml`, sin lo cual el checker fallaría.
   - Traer `tools/security/check-workflow-policy.sh` y su `.test.sh` (hoy ausentes) y llamarlo desde el CI.
   - Añadir timeouts de step y `cancel-in-progress` condicional a `ci.yml`.
   - Añadir `timeout-minutes` a `presets/inertia-react/.../consola.yml` y revisar `presets/astro-react/...`.
   - Verificar `ContratosDePresetsTest` y `WorkflowGeneraUnProyectoTest` (en `tests/`), que tocan los workflows generados.
2. **Cotizador** como copia canónica del checker (tiene el script más completo): subir la regla y su test. Luego **calify-fit-api** y **portafolio-backend**
   (copia idéntica del script; cambiar con una sola diff y `md5sum`).
   `portafolio-backend` es el que usa Xeon: prueba del timeout allí primero.
3. **Hijos con CI heredado:** portal, recordatorios, calify-fit, registro.
4. **Repos sin nada (los más riesgosos):** laravel-ui, pos, signudoc (cinco workflows), registro `ci`.
   Aquí hay que añadir también `permissions` y fijar SHA, porque probablemente fallan el checker actual.
5. A mediano plazo: dejar una sola copia del checker. Opciones: publicar un workflow reutilizable en un repo central, o que el scaffold sea la
   fuente y un script de `propagador` la sincronice. Hoy hay 3 copias manuales que ya divergen del scaffold.

## 5. Incertidumbres

- No ejecuté ningún workflow ni el checker; el relevamiento es textual. Un trigger en formato flujo (`on: [push]`) puede subcontarse.
- No medí duraciones reales de runs: los timeouts por paso son valores de partida.
- Se descartaron los `wt-*` (worktrees) por ser copias.
