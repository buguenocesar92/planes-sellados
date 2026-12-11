# Plan: dependabot-sin-xeon (hefesto-cotizador)

> Sellado con ARQ_CRITICA_PLAN=0: no es zona sensible (solo enrutamiento de runners de CI; sin auth, datos ni infra de producción).

Repositorio: `buguenocesar92/hefesto-cotizador` (cuenta personal, Hefesto). Worktree
`~/ai-worktrees/hefesto-cotizador-dependabot-sin-xeon`, rama `bugfix/claude-dependabot-sin-xeon`
desde `origin/develop` (`c854948`; el repo no tiene `main` remoto, `origin/HEAD` = `develop`). PR a `develop`.

## Objetivo

Regla de César (2-dic-2026): el CI/CD del Xeon está apagado; todo corre en GitHub Actions
hospedado. Los workflows aún mandan los PR de dependabot al runner del Xeon sin condición, porque
la expresión de `runs-on` es `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && …`.
Hay que dejar solo `vars.RUNNER_CI == 'xeon'`: dependabot (cuyas ejecuciones no reciben `vars`)
cae a `ubuntu-24.04`.

## Diagnóstico

Las 7 apariciones en la base (`origin/develop`, `c854948`), todas en una línea `runs-on:` con la
misma expresión:

- `.github/workflows/ci.yml:25`, `:154`, `:184`, `:376`
- `.github/workflows/preview.yml:18`
- `.github/workflows/supply-chain.yml:20`, `:36`

No hay comentarios que describan el atajo en este repo. Otros `runs-on` (no se tocan):
`supply-chain.yml:68,92` y `astro-cloudflare-pages.yml:37` en `ubuntu-24.04`;
`desplegar.yml:55` y `migrar.yml:45` en `[self-hosted, isla-hefestocotizador]` (runner de la isla
de despliegue, no el Xeon).

**No existe test de política de runners**: ningún test en `tests/`, `tools/` ni `.github/` revisa
`runs-on` contra el Xeon (`tests/Feature/WorkflowDeDespliegueTest.php:31-34` solo fija el runner de
isla de los workflows de despliegue). La política de workflows en shell ya cableada al CI es
`tools/security/check-workflow-policy.sh` (la corren `supply-chain.yml:27` y `preview.yml:28`); el
patrón de test de shell del repo es `tools/security/check-toolchain-pins.test.sh`. Se agrega un
guion de política de runners con su test, mismo estilo, y se cablea dentro de
`check-workflow-policy.sh`.

Comprobado antes de escribir el plan (prototipo fuera del repo): el guion de abajo da 7
incumplimientos en la base y «OK» tras el reemplazo; `actionlint` sobre los tres workflows tocados
sale 0 y `shellcheck` sin avisos. Ojo: `actionlint` sobre `desplegar.yml`/`migrar.yml` ya falla en
la base (etiqueta `isla-hefestocotizador` no declarada en `.github/actionlint.yaml`); no se tocan
y quedan fuera de la verificación.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? **No.** Es una simplificación de una expresión de enrutamiento repetida en YAML y
un guion de política de ~50 líneas con una regla lineal (permitido / prohibido por línea). Un
patrón (Strategy, Chain of Responsibility) agregaría indirección sin un segundo comportamiento que
intercambiar; la regla de conveniencia no se cumple. La duplicación de la expresión entre jobs es
de GitHub Actions (no hay anclas YAML ni plantillas de `runs-on`) y queda fijada por el propio test.


## Tarea 1: política de runners en shell y quitar el atajo de dependabot

Archivos: `tools/security/check-workflow-runners.sh` (nuevo, `chmod +x`),
`tools/security/check-workflow-runners.test.sh` (nuevo, `chmod +x`),
`tools/security/check-workflow-policy.sh`, y los workflows `ci.yml`, `preview.yml`, `supply-chain.yml`.

Pasos (TDD):

1. Crear `tools/security/check-workflow-runners.test.sh` con este contenido exacto (test de aceptación):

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

2. Crear `tools/security/check-workflow-runners.sh` con este contenido exacto:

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

3. **Rojo** (los workflows aún tienen el atajo; debe salir distinto de 0 con 7 «FALLO … dependabot»):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 1 --rojo 'bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh'
```

4. En `ci.yml`, `preview.yml` y `supply-chain.yml`, reemplazar literalmente en cada `runs-on:`
   `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')` por `vars.RUNNER_CI == 'xeon'`
   (sin paréntesis; el resto de la expresión queda igual). No tocar ninguna otra línea.

5. Cablear la política al CI: en `tools/security/check-workflow-policy.sh`, justo antes de
   `if (( failures > 0 )); then` (línea 52), insertar:

```bash
# Política de runners (César, 2-dic-2026): nada va al Xeon fuera de RUNNER_CI.
if ! bash "$(dirname "${BASH_SOURCE[0]}")/check-workflow-runners.sh" "$root"; then
    failures=$((failures + 1))
fi

```

6. **Verde** (mismo comando literal):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 1 'bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh'
```

7. Commit: `git commit --only -- tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh tools/security/check-workflow-policy.sh .github/workflows/ci.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml`
   con mensaje `ci: dependabot deja de ir al Xeon; política de runners en el CI` y cuerpo con el porqué.

## Verificación final

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon final 'bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh'`
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon final 'actionlint .github/workflows/ci.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml && shellcheck tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh'`
3. **Último, lo corre el orquestador tras push y PR a `develop`** (sustituir `19`; esperar a que
   haya checks registrados: «no checks reported» no vale como rojo ni como verde):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon final 'gh pr checks 19 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 19 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 19 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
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


## Tarea 2: traer develop y portar el detector endurecido de calify-fit-api (enmienda del arquitecto, 2-dic)

**Contexto.** El PR #19 quedó en rojo solo por fallas que ya traía develop, y esas se arreglaron en el PR integrado #20
(fusionado en `c28596e4`). Además, la revisión del mismo cambio en calify-fit-api (#53, fusionado en `97b8276b`, tres
rondas) endureció el detector: lista permitida incondicional y fallo cerrado ante YAML multilínea o comillas sin cerrar.
La base de este carril pasa a ser `origin/develop` = `c28596e4`.

1. `git merge --no-edit origin/develop`: **merge, nunca rebase**, porque la rama ya está publicada. Si hay conflicto en
   `.github/workflows/*.yml`, conserva lo de develop (el paso de instalación con `COMPOSER_GH_TOKEN`) y quita el atajo
   de dependabot en `runs-on`. El commit de merge va solo, sin cambios propios.
2. **Rojo.** Copia a `tools/security/check-workflow-runners.test.sh` los casos del test de origen
   (`/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.test.sh`, solo
   lectura) y adapta la expresión canónica a la de este repo. Tienen que quedar los casos de `ubuntu-22.04`,
   `ubuntu-24.04-arm`, valor arbitrario, YAML multilínea (`>`, `|`, valor vacío), comilla sin cerrar y el atajo de
   dependabot. Commit del test solo y rojo con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 --rojo 'bash tools/security/check-workflow-runners.test.sh'`.
3. **Verde.** Porta la lógica de `check-workflow-runners.sh` del origen. Acepta solo tres valores de `runs-on`: la
   expresión canónica de este repo, `ubuntu-24.04` exacto y `[self-hosted, isla-*]`. Cualquier otro valor es FALLO.
   Verifica con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 'bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh && shellcheck tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh'`.
   Commit con `git commit --only -- tools/security/check-workflow-runners.sh` y mensaje en español con el porqué.
4. Después vuelve a correr los pasos 1 y 2 de «Verificación final». El paso 3 (evidencia remota de `gh pr checks 19`) lo
   corre el orquestador.

Fuera de alcance de la Tarea 2: cualquier cambio a workflows que no sea quitar el atajo de dependabot, y tocar el
repositorio calify-fit-api.

PLAN_LISTO
