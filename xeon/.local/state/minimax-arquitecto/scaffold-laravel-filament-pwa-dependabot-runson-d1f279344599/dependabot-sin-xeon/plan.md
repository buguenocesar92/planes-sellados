# Plan: dependabot-sin-xeon (scaffold-laravel-filament-pwa)

Objetivo: el CI/CD del Xeon está APAGADO (orden de César, 2-dic-2026). Los workflows mandan los jobs de
Dependabot al runner self-hosted `xeon-ci` con `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')`.
Esos jobs quedan en cola para siempre y las PR de Dependabot no tienen checks. Dependabot debe seguir la misma
regla que el resto (`vars.RUNNER_CI`, hoy `github` → `ubuntu-latest`). Se añade una guardia que impide que vuelva.
Las PR desde forks siguen yendo SIEMPRE a GitHub (la condición `head.repo.full_name == github.repository` no se toca).

Base: `d6e1507d41c33143c07e1f25e4f89f63116925ae` (origin/develop al crear la rama `ci/claude-dependabot-sin-xeon-20261202`).

## Diagnóstico

`runs-on` que eligen runner según Dependabot (todas con la misma expresión
`${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}`):

- `.github/workflows/ci.yml:46`
- `.github/workflows/ci.yml:175`
- `.github/workflows/ci.yml:206`
- `.github/workflows/imagen-base.yml:40`
- `.github/workflows/generador.yml:59`
- `.github/workflows/secretos.yml:34`
- `presets/inertia-react/archivos/.github/workflows/consola.yml:72`

Comentarios que afirman que Dependabot va al Xeon (quedan falsos tras el cambio):

- `.github/workflows/ci.yml:39`
- `.github/workflows/imagen-base.yml:38`
- `.github/workflows/generador.yml:41`

Otras menciones de `dependabot` en los workflows (condiciones `if:` como
`github.event.workflow_run.actor.login != 'dependabot[bot]'`, comentarios sobre el token de las PR de Dependabot)
NO son `runs-on` y se dejan intactas.

No existe hoy ninguna guardia que impida reintroducir la condición.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en una expresión de YAML más un script de guardia de ~50 líneas; no hay 3 casos de acoplamiento que lo justifiquen.

## Tarea 1: guardia y su test (rojo esperado de la guardia)

Archivos nuevos (contenido EXACTO, copiar tal cual; `chmod +x` a los dos `.sh`):

### `.github/scripts/guardia-runs-on.sh`

```bash
#!/usr/bin/env bash
# Guardia de runners: ningún `runs-on` puede elegir runner según el actor
# Dependabot (ni `github.actor`, ni `triggering_actor`, ni otra variante).
#
# Por qué: hasta el 2-dic-2026 los workflows mandaban a Dependabot al runner
# self-hosted del Xeon con `|| github.actor == 'dependabot[bot]'`. Con el CI del
# Xeon apagado esos jobs quedaban en cola para siempre y las PR de Dependabot
# no tenían checks. Dependabot sigue la misma regla que el resto (RUNNER_CI).
#
# Uso: guardia-runs-on.sh [raiz] [directorio-extra...]
#   raiz              raíz del repo (por defecto «.»); se revisa raiz/.github/workflows
#   directorio-extra  más carpetas con workflows (p. ej. plantillas), relativas a raiz
# Sale 0 si todo está bien, 1 si hay un hallazgo o no encontró ningún workflow.
set -euo pipefail

raiz="${1:-.}"
[[ $# -gt 0 ]] && shift
dirs=("$raiz/.github/workflows")
for extra in "$@"; do dirs+=("$raiz/$extra"); done

fallo=0
revisados=0
while IFS= read -r -d '' archivo; do
  revisados=$((revisados + 1))
  # Junta cada `runs-on` con sus líneas de continuación (más indentadas) y
  # revisa el valor completo, así también cubre escalares de bloque y listas.
  awk -v archivo="$archivo" '
    function sangria(linea) { match(linea, /[^ ]/); return RSTART }
    function revisar() {
      if (valor == "") return
      if (tolower(valor) ~ /dependabot/) {
        printf "%s:%d: runs-on elige runner según Dependabot\n", archivo, inicio
        malo = 1
      }
      valor = ""
    }
    /^[ ]*runs-on:/ { revisar(); valor = $0; inicio = NR; nivel = sangria($0); next }
    valor != "" {
      if ($0 ~ /^[ ]*$/ || $0 ~ /^[ ]*#/ || sangria($0) > nivel) { if ($0 !~ /^[ ]*#/) valor = valor " " $0; next }
      revisar()
    }
    END { revisar(); exit malo }
  ' "$archivo" || fallo=1
done < <(find "${dirs[@]}" -type f \( -name '*.yml' -o -name '*.yaml' \) -print0 2>/dev/null)

if [[ $revisados -eq 0 ]]; then
  echo "guardia-runs-on: no encontré workflows en: ${dirs[*]}" >&2
  exit 1
fi
if [[ $fallo -ne 0 ]]; then
  echo "guardia-runs-on: Dependabot debe seguir la misma regla que el resto (vars.RUNNER_CI)." >&2
  exit 1
fi
echo "guardia-runs-on: ${revisados} workflows revisados, sin hallazgos."
```

### `.github/scripts/guardia-runs-on.test.sh` (test de aceptación)

```bash
#!/usr/bin/env bash
# Test de .github/scripts/guardia-runs-on.sh con workflows de ejemplo.
# Sale 0 si todos los casos dan el resultado esperado.
set -uo pipefail

guardia="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/guardia-runs-on.sh"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT
fallos=0

caso() { # caso <nombre> <salida-esperada> <contenido-del-workflow> [directorio-extra]
  local nombre="$1" esperado="$2" contenido="$3" extra="${4:-}" dir="$tmp/$1"
  mkdir -p "$dir/.github/workflows"
  if [[ -n "$extra" ]]; then
    mkdir -p "$dir/$extra"
    printf '%s\n' "$contenido" > "$dir/$extra/w.yml"
    printf 'jobs:\n  a:\n    runs-on: ubuntu-latest\n' > "$dir/.github/workflows/ok.yml"
    bash "$guardia" "$dir" "$extra" > /dev/null 2>&1; local real=$?
  else
    printf '%s\n' "$contenido" > "$dir/.github/workflows/w.yml"
    bash "$guardia" "$dir" > /dev/null 2>&1; local real=$?
  fi
  if [[ "$real" == "$esperado" ]]; then echo "ok   $nombre"; else echo "FALLA $nombre (esperado $esperado, salió $real)"; fallos=$((fallos + 1)); fi
}

FORK="(github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository)"

caso regla-actual 0 "jobs:
  a:
    runs-on: \${{ vars.RUNNER_CI == 'xeon' && $FORK && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}"

caso dependabot-en-una-linea 1 "jobs:
  a:
    runs-on: \${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && $FORK && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}"

caso dependabot-triggering-actor 1 "jobs:
  a:
    runs-on: \${{ github.triggering_actor == 'dependabot[bot]' && 'self-hosted' || 'ubuntu-latest' }}"

caso dependabot-en-bloque 1 "jobs:
  a:
    runs-on: >-
      \${{ (vars.RUNNER_CI == 'xeon' ||
      github.actor == 'dependabot[bot]') && $FORK && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}
    steps:
      - run: true"

caso dependabot-fuera-de-runs-on 0 "jobs:
  a:
    if: github.event.workflow_run.actor.login != 'dependabot[bot]'
    # comentario: las PR de Dependabot usan github.token
    runs-on: ubuntu-latest
    steps:
      - run: echo dependabot"

caso comentario-tras-runs-on 0 "jobs:
  a:
    runs-on: ubuntu-latest
    # Dependabot sigue la misma regla que el resto
    steps:
      - run: true"

caso plantilla-con-dependabot 1 "jobs:
  a:
    runs-on: \${{ github.actor == 'dependabot[bot]' && 'self-hosted' || 'ubuntu-latest' }}" plantillas/wf

mkdir -p "$tmp/vacio"
bash "$guardia" "$tmp/vacio" > /dev/null 2>&1
if [[ $? == 1 ]]; then echo "ok   sin-workflows"; else echo "FALLA sin-workflows"; fallos=$((fallos + 1)); fi

[[ $fallos -eq 0 ]] && echo "guardia-runs-on.test: todos los casos pasan" || echo "guardia-runs-on.test: $fallos casos fallan"
exit $(( fallos > 0 ))
```

### `.github/workflows/guardia-runner.yml`

```yaml
name: Guardia de runner

# Impide reintroducir un `runs-on` que elija runner según Dependabot (ver
# .github/scripts/guardia-runs-on.sh). Corre siempre en GitHub a propósito:
# es la guardia de la regla de runners y no puede depender de esa regla.
on:
  workflow_dispatch:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

permissions:
  contents: read

jobs:
  guardia:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
        with:
          persist-credentials: false
      - name: Test de la guardia
        run: bash .github/scripts/guardia-runs-on.test.sh
      - name: Ningún runs-on elige runner según Dependabot
        run: bash .github/scripts/guardia-runs-on.sh . presets
```

Verificación (registrar con `verificar.sh`, comando literal):

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 1 '~/bin/carga-segura guardia-test -- bash .github/scripts/guardia-runs-on.test.sh'`
   → sale 0 e imprime `todos los casos pasan`.
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 1 --rojo '~/bin/carga-segura guardia -- bash .github/scripts/guardia-runs-on.sh . presets'`
   → la guardia FALLA (aún hay `runs-on` con dependabot), así que `--rojo` sale 0.

Criterios: los tres archivos existen con el contenido exacto; commit local de la tarea:
`git -c core.fsmonitor= commit --only -m "ci: guardia que impide elegir runner según Dependabot" -- .github/scripts/guardia-runs-on.sh .github/scripts/guardia-runs-on.test.sh .github/workflows/guardia-runner.yml`
(antes `git -c core.fsmonitor= add` de esos tres archivos nuevos).

## Tarea 2: Dependabot sigue la regla de RUNNER_CI

En cada línea del diagnóstico reemplazar EXACTAMENTE
`(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')` por `vars.RUNNER_CI == 'xeon'`
(sin paréntesis; el resto de la expresión idéntico, incluida la guardia de forks). Con la precedencia de
expresiones de Actions (`&&` antes que `||`) el resultado es: `xeon-ci` solo si `RUNNER_CI == 'xeon'` y la PR no
viene de un fork; en cualquier otro caso `ubuntu-latest`.

Reescribir cada comentario del diagnóstico para que diga la verdad: Dependabot sigue la misma regla que el resto
(variable RUNNER_CI) y ya no se manda al Xeon (desde 2-dic-2026, CI del Xeon apagado). Mantener el resto del
comentario (forks a GitHub, cómo volver a GitHub). Ningún comentario puede seguir diciendo que Dependabot va al Xeon.

Si el repo tiene `CHANGELOG.md` con una sección superior sin publicar (`## [Unreleased]`, `## Sin publicar` o
equivalente), añadir ahí una línea en el estilo del archivo; si no la tiene, no crear nada.

Archivos: `.github/workflows/ci.yml`, `.github/workflows/generador.yml`, `.github/workflows/imagen-base.yml`, `.github/workflows/secretos.yml`, `presets/inertia-react/archivos/.github/workflows/consola.yml`, `CHANGELOG.md` (si aplica).

Verificación (registrar con `verificar.sh`, comandos literales, todos deben salir 0):

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 '~/bin/carga-segura guardia -- bash .github/scripts/guardia-runs-on.sh . presets'`
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 '~/bin/carga-segura guardia-test -- bash .github/scripts/guardia-runs-on.test.sh'`
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 'test "$(git -c core.fsmonitor= grep -o head.repo.full_name.==.github.repository d6e1507d41c33143c07e1f25e4f89f63116925ae -- .github/workflows presets | wc -l)" -eq "$(grep -ro head.repo.full_name.==.github.repository .github/workflows presets | wc -l)"'` (la guardia de forks se conserva: mismo número de apariciones que en la base)
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 "! grep -rniE 'dependabot.{0,40}(también|tambien) va' .github/workflows presets/inertia-react/archivos/.github/workflows"`
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 "python3 -c 'import sys,yaml;[yaml.safe_load(open(f)) for f in sys.argv[1:]]' .github/workflows/*.yml presets/inertia-react/archivos/.github/workflows/consola.yml"`
6. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 'actionlint -shellcheck= -pyflakes= -ignore despliegue .github/workflows/*.yml'`

Commit local: `git -c core.fsmonitor= commit --only -m "ci: Dependabot usa la misma regla de runner que el resto" -- <archivos tocados>`.

## Tarea final: escáneres

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon final '~/bin/carga-segura rtf -- red-team-fuzzer .'`
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon final '~/bin/carga-segura upd -- universal-pattern-detector --with-semgrep .'`

Salida 1 = hallazgo alto en el diff: corregirlo. La evidencia del CI del PR la añade el arquitecto después del push.

## Reglas para el constructor (obligatorias)

- Prohibido Docker en cualquier forma (no hay `## Docker permitido` en este plan).
- Prohibido exportar o subir `CARGA_MAX_*` u otra variable de `carga-segura`; todo comando pesado pasa por `~/bin/carga-segura` tal cual.
- `verificacion.txt` es de solo anexar: prohibido editar o borrar líneas; solo `verificar.sh` escribe en él.
- Prohibido tocar, leer o nombrar `.githooks/`, `.env*` y cualquier archivo de secretos. Prohibido tocar `.superpowers/` salvo lo que escriben los scripts.
- Nada de suites completas, E2E, builds, `composer install` ni `npm`: solo los comandos de este plan.
- `git` siempre con `-c core.fsmonitor=`; commits con `git commit --only -- <rutas>`, mensajes en español, SIN ninguna atribución a IA (nada de `Co-Authored-By`).
- Prohibido push, PR, merge, tag y `--no-verify`. 
- Prohibido matar procesos por patrón.

## Fuera de alcance

- Cambiar la variable `RUNNER_CI` del repo o el valor por defecto de la expresión.
- Las condiciones `if:` que excluyen a Dependabot de desplegar/publicar (no son `runs-on`).
- Otros workflows, jobs o runners (`[self-hosted, despliegue]`, etc.), versiones de acciones, la configuración de Dependabot.
- Repos distintos de `scaffold-laravel-filament-pwa`.

PLAN_LISTO
