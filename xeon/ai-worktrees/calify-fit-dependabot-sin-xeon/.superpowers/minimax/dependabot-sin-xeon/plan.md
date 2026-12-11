# Plan: dependabot-sin-xeon (calify-fit)

> Sellado con ARQ_CRITICA_PLAN=0: no es zona sensible (solo enrutamiento de runners de CI; sin auth, datos ni infra de producción).

Repositorio: `buguenocesar92/calify-fit` (cuenta personal, Hefesto; PWA Astro, tests con vitest).
Worktree `~/ai-worktrees/calify-fit-dependabot-sin-xeon`, rama `bugfix/claude-dependabot-sin-xeon`
**desde `origin/main` (`d2935c1`): el repo no tiene rama `develop`**, así que el PR va a `main`.

## Objetivo

Regla de César (2-dic-2026): el CI/CD del Xeon está apagado; todo corre en GitHub Actions
hospedado. Los workflows aún mandan los PR de dependabot al runner del Xeon sin condición, porque
la expresión de `runs-on` es `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && …`.
Hay que dejar solo `vars.RUNNER_CI == 'xeon'`: dependabot (cuyas ejecuciones no reciben `vars`)
cae a `ubuntu-24.04`.

## Diagnóstico

Las 2 apariciones en la base (`origin/main`, `d2935c1`), en una línea `runs-on:` con la misma expresión:

- `.github/workflows/ci.yml:9` (job `build`)
- `.github/workflows/pages.yml:23` (job `deploy-cloudflare`)

No hay otros `runs-on` ni comentarios sobre el atajo. **No existe test de política de workflows**:
nada en `tests/` (vitest, `*.test.ts`), `scripts/` ni `.github/` revisa `runs-on`. El repo no tiene
`tools/security/`; sus guiones viven en `scripts/` (p. ej. `scripts/vendor-core-wasm.sh`). Se
agrega un guion de shell (no depende de `node_modules`, que el worktree no tiene, ni de vitest) con
su test, y se cablea como paso del job `build` de `ci.yml`.

Comprobado antes de escribir el plan (prototipo fuera del repo): el guion de abajo da 2
incumplimientos en la base y «OK» tras el reemplazo; `actionlint` sobre los dos workflows sale 0 y
`shellcheck` sin avisos.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? **No.** Es una simplificación de una expresión de enrutamiento repetida en YAML y
un guion de política de ~50 líneas con una regla lineal (permitido / prohibido por línea). Un
patrón (Strategy, Chain of Responsibility) agregaría indirección sin un segundo comportamiento que
intercambiar; la regla de conveniencia no se cumple. La duplicación de la expresión entre jobs es
de GitHub Actions (no hay anclas YAML ni plantillas de `runs-on`) y queda fijada por el propio test.


## Tarea 1: política de runners en shell y quitar el atajo de dependabot

Archivos: `scripts/check-workflow-runners.sh` (nuevo, `chmod +x`),
`scripts/check-workflow-runners.test.sh` (nuevo, `chmod +x`), `.github/workflows/ci.yml`,
`.github/workflows/pages.yml`.

Pasos (TDD):

1. Crear `scripts/check-workflow-runners.test.sh` con este contenido exacto (test de aceptación):

```bash
#!/usr/bin/env bash
# Prueba de check-workflow-runners.sh: los workflows reales del repo pasan y
# cada forma prohibida de runs-on falla con su motivo.
set -euo pipefail

dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
repo="$(git -C "$dir" rev-parse --show-toplevel)"
script="$dir/check-workflow-runners.sh"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT

# $1 = salida esperada, $2 = texto esperado en la salida, $3 = raíz a revisar.
esperar() {
    local esperado="$1" texto="$2" raiz="$3" salida estado=0
    salida="$(bash "$script" "$raiz" 2>&1)" || estado=$?
    if [[ "$estado" -ne "$esperado" ]]; then
        printf 'FALLO: %s: se esperaba salida %s y fue %s.\n%s\n' "$raiz" "$esperado" "$estado" "$salida" >&2
        exit 1
    fi
    if [[ -n "$texto" && "$salida" != *"$texto"* ]]; then
        printf 'FALLO: %s: la salida no menciona «%s»:\n%s\n' "$raiz" "$texto" "$salida" >&2
        exit 1
    fi
}

# Escribe en $tmp/<caso> un workflow mínimo con el runs-on dado.
caso() {
    mkdir -p "$tmp/$1/.github/workflows"
    printf 'on: push\npermissions:\n  contents: read\njobs:\n  j:\n    runs-on: %s\n    steps:\n      - run: "true"\n' "$2" \
        > "$tmp/$1/.github/workflows/w.yml"
}

# Los workflows reales del repositorio cumplen la política.
esperar 0 'Política de runners OK' "$repo"

caso canonica "\${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
esperar 0 'OK' "$tmp/canonica"

caso hospedado 'ubuntu-24.04'
esperar 0 'OK' "$tmp/hospedado"

caso isla '[self-hosted, isla-calify]'
esperar 0 'OK' "$tmp/isla"

caso dependabot "\${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
esperar 1 'dependabot' "$tmp/dependabot"

caso otro_atajo "\${{ (vars.RUNNER_CI == 'xeon' || github.ref == 'refs/heads/main') && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/otro_atajo"

caso xeon_fijo '[self-hosted, xeon-ci]'
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/xeon_fijo"

caso self_hosted 'self-hosted'
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/self_hosted"

caso multilinea ''
esperar 1 'varias líneas' "$tmp/multilinea"

printf 'check-workflow-runners.test.sh: OK\n'
```

2. Crear `scripts/check-workflow-runners.sh` con este contenido exacto:

```bash
#!/usr/bin/env bash
# Política de runners (César, 2-dic-2026): el CI/CD del Xeon está apagado y todo
# corre en GitHub Actions hospedado. Un job solo puede pedir un runner propio del
# Xeon con la expresión canónica, gobernada por vars.RUNNER_CI == 'xeon'. Ningún
# actor (dependabot incluido) tiene atajo al Xeon: las ejecuciones de dependabot
# no reciben vars y caen a ubuntu-24.04. Los runners [self-hosted, isla-*] de
# despliegue no son el Xeon y quedan permitidos.
set -euo pipefail

root="${1:-$(git rev-parse --show-toplevel)}"
workflow_dir="$root/.github/workflows"

if [[ ! -d "$workflow_dir" ]]; then
    printf 'No existe %s\n' "$workflow_dir" >&2
    exit 1
fi

canonica=$(cat <<'EXPR'
${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
EXPR
)
isla='^\[self-hosted, isla-[a-z0-9-]+\]$'
fallos=0

while IFS= read -r workflow; do
    rel="${workflow#"$root/"}"
    while IFS=: read -r n linea; do
        valor="${linea#*runs-on:}"
        valor="${valor#"${valor%%[![:space:]]*}"}"
        valor="${valor%"${valor##*[![:space:]]}"}"
        if [[ -z "$valor" ]]; then
            printf 'FALLO: %s:%s runs-on en varias líneas; la política exige una sola línea.\n' "$rel" "$n" >&2
            fallos=$((fallos + 1))
        elif [[ "$valor" == *"dependabot[bot]"* ]]; then
            printf 'FALLO: %s:%s runs-on manda a dependabot a un runner propio.\n' "$rel" "$n" >&2
            fallos=$((fallos + 1))
        elif [[ "${valor,,}" == *self-hosted* || "${valor,,}" == *xeon* ]]; then
            if [[ "$valor" != "$canonica" && ! "$valor" =~ $isla ]]; then
                printf "FALLO: %s:%s runs-on apunta a un runner propio fuera de vars.RUNNER_CI == 'xeon': %s\n" "$rel" "$n" "$valor" >&2
                fallos=$((fallos + 1))
            fi
        fi
    done < <(grep -n -E '^[[:space:]]*runs-on:' "$workflow" || true)
done < <(find "$workflow_dir" -maxdepth 1 -type f \( -name '*.yml' -o -name '*.yaml' \) | sort)

if (( fallos > 0 )); then
    printf '%d incumplimiento(s) de la política de runners.\n' "$fallos" >&2
    exit 1
fi

printf 'Política de runners OK: sin atajo de dependabot al Xeon y sin runners propios fuera de RUNNER_CI.\n'
```

3. **Rojo** (los workflows aún tienen el atajo; debe salir distinto de 0 con 2 «FALLO … dependabot»):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 1 --rojo 'bash scripts/check-workflow-runners.test.sh'
```

4. En `ci.yml:9` y `pages.yml:23`, reemplazar literalmente
   `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')` por `vars.RUNNER_CI == 'xeon'`
   (sin paréntesis; el resto de la expresión queda igual).

5. Cablear la política al CI: en `.github/workflows/ci.yml`, job `build`, insertar como paso
   inmediatamente después del paso `actions/checkout` (después de su `with: persist-credentials: false`)
   y antes de `actions/setup-node`:

```yaml
      - name: Política de runners (nada al Xeon fuera de RUNNER_CI)
        run: bash scripts/check-workflow-runners.sh
```

6. **Verde** (mismo comando literal):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 1 'bash scripts/check-workflow-runners.test.sh'
```

7. Commit: `git commit --only -- scripts/check-workflow-runners.sh scripts/check-workflow-runners.test.sh .github/workflows/ci.yml .github/workflows/pages.yml`
   con mensaje `ci: dependabot deja de ir al Xeon; política de runners en el CI` y cuerpo con el porqué.

## Verificación final

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon final 'bash scripts/check-workflow-runners.test.sh'`
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon final 'actionlint .github/workflows/ci.yml .github/workflows/pages.yml && shellcheck scripts/check-workflow-runners.sh scripts/check-workflow-runners.test.sh'`
3. **Último, lo corre el orquestador tras push y PR a `main`** (sustituir `__PR__`; esperar a que
   haya checks registrados: «no checks reported» no vale como rojo ni como verde):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon final 'gh pr checks __PR__ -R buguenocesar92/calify-fit --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/calify-fit --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/calify-fit --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

## Fuera de alcance

- Cualquier otro cambio en los workflows: ni permisos, ni pasos, ni versiones de actions, ni los
  `runs-on: [self-hosted, isla-*]` de `desplegar.yml`/`migrar.yml` (son el runner de la isla de
  despliegue, no el Xeon) ni los `runs-on: ubuntu-24.04` fijos que ya existan.
- Quitar la rama `vars.RUNNER_CI == 'xeon'` de la expresión: se conserva (hoy la variable vale
  `github` en el repositorio, comprobado con `gh variable list` el 2-dic; César decide si se borra).
- `.github/dependabot.yml`, secretos de Dependabot, la variable `RUNNER_CI` y cualquier ajuste del
  lado del Xeon (`ci-xeon`, despachador, runners).
- Push, PR, merge, release o tag: los hace el orquestador.

## Aislamiento del constructor

- **Prohibido Docker** (no hay `## Docker permitido` en este plan): nada de `docker`, `docker
  compose`, `podman` ni contenedores ajenos.
- Prohibido leer `.env*`, `~/.config/gh`, tokens, `auth.json`, credenciales o configuración de
  otros repos o de otras entidades. No hace falta red para este plan.
- `verificacion.txt` es de solo anexar y lo escribe únicamente `verificar.sh`: no editarlo, no
  borrarlo, no reescribirlo. No tocar el arnés de la skill (`~/.claude/skills/**`) ni `base.txt`.
- No instalar nada (`composer install`, `npm ci`, `apt`): el plan solo usa `bash`, `grep`, `php
  -l` y `actionlint`, ya presentes en el host. No subir `CARGA_MAX_*` ni rodear `carga-segura`.
- **Nada de push, PR, merge ni tag**, ni `git reset`/`checkout` de otras ramas. Commit local por
  tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No editar este plan ni re-sellarlo.

PLAN_LISTO
