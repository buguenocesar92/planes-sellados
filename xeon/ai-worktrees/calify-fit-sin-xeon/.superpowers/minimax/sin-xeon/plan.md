# Plan: sin-xeon (calify-fit): el CI corre en GitHub hospedado y suma el check «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/calify-fit`. El repo **no tiene `develop`**: rama
`ci/sin-xeon` desde `origin/main`, y el PR va a **main**. Worktree `/home/cesar/ai-worktrees/calify-fit-sin-xeon`.
Base `037698c52dd3a73ad113a9b106b13f4f327bafac`.
Directiva de Brain (4-dic): el Xeon se va; todo job que use `RUNNER_CI` pasa a GitHub hospedado; el despliegue
self-hosted no se toca (este repo no tiene ninguno); «CI listo» agrega todos los jobs de `ci.yml` y es el único check
que va a exigir el ruleset de la organización.

## Datos de cliente: no

## Diagnóstico (base 037698c5)

Inventario de `.github/workflows/*` (líneas con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):

- **CI**, 1 línea: `ci.yml:9` (job `build`),
  `runs-on: ${{ vars.RUNNER_CI == 'xeon' && (…) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`.
  Además `ci.yml:14`, el **nombre** del paso que corre la política: `Política de runners (nada al Xeon fuera de RUNNER_CI)`.
- **DESPLIEGUE hospedado**, 1 línea: `pages.yml:23` (job `deploy-cloudflare`, publica en Cloudflare Pages desde
  GitHub hospedado), con el mismo conmutador. No es un self-hosted de Contabo: si `RUNNER_CI=xeon` siguiera puesta, el
  despliegue quedaría en cola para siempre. Pasa a `ubuntu-24.04` y no cambia nada más (el test lo fija con una huella).
- **DESPLIEGUE self-hosted**: ninguno (no hay `desplegar.yml`, `migrar.yml` ni `[self-hosted, isla-*]`).
- **COMENTARIO**: ninguno en los workflows.

Fuera de los workflows, lo que exige el conmutador:

- `scripts/check-workflow-runners.sh:2-13` (cabecera), `:24-27` (variable `canonica`), `:115` (la acepta),
  `:118`, `:123` (mensajes) y `:134` (mensaje final). Lo corre `ci.yml:14-15` en cada push y PR.
- `scripts/check-workflow-runners.test.sh:42-43` exige que la expresión canónica PASE; los mensajes esperados
  `'fuera de vars.RUNNER_CI'` aparecen 11 veces (`:55,58,61,77,87,98,108,118,124,204,217`).
- No hay `.github/actionlint.yaml`, ni Makefile, ni hooks que nombren el Xeon.

Solo mencionan el Xeon (fuera de alcance): `docs/`, `README.md` si lo hiciera, `.superpowers/`.

Workflows de CI en `pull_request` que «CI listo» no cubre: **ninguno**. `ci.yml` corre en todo `push` y todo
`pull_request`; `pages.yml` solo en push a main, manual y `repository_dispatch`.

Token: `pages.yml` lee `secrets.CLOUDFLARE_API_TOKEN` en un paso; el cambio de runner no lo toca (huella del test).

actionlint en la base: `actionlint` (con shellcheck) sale 0; se usa sin desactivar shellcheck.

Framework de tests: el repo no tiene Pest; sus tests de shell son `scripts/*.test.sh` sin framework. El test nuevo va en
**bats** (`/usr/bin/bats`), con `python3 -I` y PyYAML 6 para leer el YAML. Ningún workflow corre bats: el test se corre
en la verificación local (incluirlo en CI cambiaría `ci.yml` más allá del runner; fuera de alcance).

## Patrones de diseño (Refactoring Guru)

No amerita: es configuración de CI y su candado.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`), push, PR, tags, merge, `gh`, `git stash`, `reset`, `rebase`, `checkout`
  de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`, saltar hooks
  (`--no-verify`), `core.hooksPath`, `composer install/update`, `npm install/ci`, `carga-segura`, leer `.env`.
- No editar la skill (`~/.claude/skills/minimax-con-arquitecto-claude/**`).
- Solo se tocan los archivos listados en cada tarea. Ningún otro.
- Un caso existente de `check-workflow-runners.test.sh` solo cambia lo indicado; no se borra ninguno y ningún
  `esperar 1` pasa a `esperar 0`.
- Mensajes de commit en español, con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: los workflows pasan a ubuntu-24.04 hospedado y se agrega «CI listo»

Archivos: `tests/ci/ci-sin-xeon.bats` (nuevo, con su carpeta), `.github/workflows/ci.yml`, `.github/workflows/pages.yml`.

### Test primero

`tests/ci/ci-sin-xeon.bats`, con exactamente este contenido:
```bash
#!/usr/bin/env bats
# El CI del Xeon se apagó (4-dic-2026): todo job corre en GitHub hospedado, en
# ubuntu-24.04 fijo. pages.yml (despliegue a Cloudflare Pages) también usaba el
# conmutador RUNNER_CI y pasa a hospedado sin otro cambio. El ruleset de la
# organización exige un solo check, «CI listo», que agrega todos los jobs de ci.yml.

setup() {
    WF="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)/.github/workflows"
}

# Huella de un workflow sin runs-on ni el job ci-listo (PyYAML, JSON compacto).
huella() {
    python3 -I - "$WF/$1" <<'PY'
import hashlib, json, sys, yaml
d = yaml.safe_load(open(sys.argv[1], encoding='utf-8'))
d['jobs'].pop('ci-listo', None)
for j in d['jobs'].values():
    j.pop('runs-on', None)
print(hashlib.sha256(json.dumps(d, ensure_ascii=False, separators=(',', ':')).encode()).hexdigest())
PY
}

# Ejecuta el paso de «CI listo» extraído del YAML con RESULTADOS simulado.
# Sale 99 si el paso no existe: así un paso ausente nunca cuenta como 0 ni como 1.
correr_paso() {
    local paso r=0
    paso="$(mktemp)"
    if ! python3 -I - "$WF/ci.yml" >"$paso" <<'PY'
import sys, yaml
print(yaml.safe_load(open(sys.argv[1], encoding='utf-8'))['jobs']['ci-listo']['steps'][0]['run'])
PY
    then
        rm -f "$paso"
        return 99
    fi
    RESULTADOS="$1" bash --noprofile --norc -eo pipefail "$paso" || r=$?
    rm -f "$paso"
    return "$r"
}

@test "los workflows son exactamente ci.yml y pages.yml" {
    run bash -c 'cd "$1" && ls -1 | LC_ALL=C sort | tr "\n" " "' _ "$WF"
    [ "$status" -eq 0 ]
    [ "$output" = "ci.yml pages.yml " ]
}

@test "ningún workflow nombra RUNNER_CI, xeon-ci ni self-hosted" {
    run grep -nE 'RUNNER_CI|xeon-ci|self-hosted' "$WF/ci.yml" "$WF/pages.yml"
    [ "$status" -eq 1 ]
    [ -z "$output" ]
}

@test "todo job corre en ubuntu-24.04 hospedado" {
    run python3 -I - "$WF" <<'PY'
import sys, yaml
malos = []
for a in ('ci.yml', 'pages.yml'):
    for n, j in yaml.safe_load(open(f'{sys.argv[1]}/{a}', encoding='utf-8'))['jobs'].items():
        if j.get('runs-on') != 'ubuntu-24.04':
            malos.append(f'{a}/{n}: {j.get("runs-on")!r}')
print('\n'.join(malos))
sys.exit(1 if malos else 0)
PY
    [ "$status" -eq 0 ]
}

@test "ci.yml no cambia fuera de runs-on, del nombre del paso de política y de «CI listo»" {
    run huella ci.yml
    [ "$status" -eq 0 ]
    [ "$output" = "dee88ed99c75c019b110f25b7e05fb1b53a1854e138dbffbc5c9b4cf389a8093" ]
}

@test "pages.yml (despliegue) no cambia fuera de runs-on" {
    run huella pages.yml
    [ "$status" -eq 0 ]
    [ "$output" = "ad2d8ec31a911a7893d422d4b146cf9bc657444c11b23ce5b835b3d676180316" ]
}

@test "«CI listo» agrega todos los demás jobs de ci.yml y corre siempre" {
    run python3 -I - "$WF/ci.yml" <<'PY'
import sys, yaml
jobs = yaml.safe_load(open(sys.argv[1], encoding='utf-8'))['jobs']
l = jobs.get('ci-listo')
assert l is not None, 'falta el job ci-listo'
needs = l.get('needs')
needs = [needs] if isinstance(needs, str) else list(needs or [])
assert sorted(needs) == sorted(k for k in jobs if k != 'ci-listo'), f'needs {needs!r}'
assert l.get('name') == 'CI listo', l.get('name')
assert l.get('if') == 'always()', l.get('if')
assert l.get('runs-on') == 'ubuntu-24.04', l.get('runs-on')
assert l.get('permissions') == {}, l.get('permissions')
assert l.get('timeout-minutes') == 5, l.get('timeout-minutes')
assert 'continue-on-error' not in l, 'el job no puede absorber su propio fallo'
assert len(l.get('steps', [])) == 1, 'un solo paso'
assert l['steps'][0].get('name') == 'Todos los jobs de CI terminaron en success o skipped', l['steps'][0].get('name')
assert 'continue-on-error' not in l['steps'][0], 'el paso no puede absorber su fallo'
assert l['steps'][0].get('env', {}).get('RESULTADOS') == "${{ join(needs.*.result, ' ') }}", l['steps'][0].get('env')
PY
    echo "$output"
    [ "$status" -eq 0 ]
}

@test "el paso de «CI listo» pasa con success y skipped" {
    run correr_paso "success"
    [ "$status" -eq 0 ]
    run correr_paso "skipped"
    [ "$status" -eq 0 ]
    run correr_paso "success skipped"
    [ "$status" -eq 0 ]
}

@test "el paso de «CI listo» falla con failure o cancelled" {
    run correr_paso "failure"
    [ "$status" -eq 1 ]
    [[ "$output" == *"::error::un job de CI terminó en failure"* ]]
    run correr_paso "cancelled"
    [ "$status" -eq 1 ]
    run correr_paso "success failure"
    [ "$status" -eq 1 ]
    run correr_paso "skipped cancelled"
    [ "$status" -eq 1 ]
}
```

Las huellas son SHA-256 del workflow parseado con PyYAML, sin `runs-on` ni `ci-listo`, en JSON compacto. La de
`pages.yml` es la de la base. La de `ci.yml` es la de la base con el nombre del paso de política ya cambiado a
`Política de runners (CI en GitHub hospedado)` (el texto viejo nombra `RUNNER_CI`); cualquier otro cambio la rompe.

### Rojo

Fallan exactamente 6 tests (2, 3, 4, 6, 7 y 8). El 1 (lista de workflows) y el 5 (huella de `pages.yml`) ya pasan en la
base y quedan como guardias. Los 7 y 8 fallan porque `correr_paso` sale 99 sin el job `ci-listo`, no por entorno:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(bats --tap tests/ci/ci-sin-xeon.bats 2>&1)"; printf "%s\n" "$o"; test "$(printf "%s\n" "$o" | grep -c "^not ok")" = 6 && printf "%s\n" "$o" | grep -q "^ok 1 " && printf "%s\n" "$o" | grep -q "^ok 5 "; test $? != 0'`

### Implementación

1. `ci.yml:9`, antes:
   ```yaml
       runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
   ```
   después (2 líneas):
   ```yaml
       # Runner: GitHub hospedado (ubuntu-24.04) siempre; el CI del Xeon se apagó (4-dic-2026).
       runs-on: ubuntu-24.04
   ```
2. `ci.yml:14`: `      - name: Política de runners (nada al Xeon fuera de RUNNER_CI)` →
   `      - name: Política de runners (CI en GitHub hospedado)`. Nada más cambia en el job `build`.
3. Al final de `ci.yml` (tras la línea 23, `      - run: npm run build`), una línea en blanco y este bloque exacto:
   ```yaml
     # CI listo: único check que exige el ruleset de la organización. Espera a todos
     # los demás jobs de este workflow y falla si alguno no terminó en success o skipped.
     ci-listo:
       name: CI listo
       if: always()
       needs: [build]
       runs-on: ubuntu-24.04
       timeout-minutes: 5
       permissions: {}
       steps:
         - name: Todos los jobs de CI terminaron en success o skipped
           env:
             RESULTADOS: ${{ join(needs.*.result, ' ') }}
           run: |
             for r in $RESULTADOS; do
               case "$r" in
                 success|skipped) ;;
                 *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
               esac
             done
   ```
4. `pages.yml:23`: la misma sustitución que el punto 1 (la línea del conmutador pasa a las mismas 2 líneas). Nada más
   cambia en `pages.yml` (ni el paso del token de Cloudflare, ni `if:`, ni `env:`, ni `concurrency`).

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'bats --tap tests/ci/ci-sin-xeon.bats && actionlint && bash scripts/check-workflow-runners.test.sh && bash scripts/check-workflow-runners.sh'`

### Commit

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el check «CI listo»" "El Xeon se apagó: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs, así que build y el despliegue a Cloudflare Pages quedan en ubuntu-24.04 fijo. «CI listo» agrega los jobs de ci.yml para que el ruleset de la organización exija un solo check. Nada más cambia en los workflows: el test lo fija con una huella de cada uno." >"$m" && git add -- tests/ci/ci-sin-xeon.bats && git -c core.fsmonitor=false commit --only -F "$m" -- tests/ci/ci-sin-xeon.bats .github/workflows/ci.yml .github/workflows/pages.yml; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit)

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'B=037698c52dd3a73ad113a9b106b13f4f327bafac; test "$(git rev-list --count $B..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el check «CI listo»" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/pages.yml tests/ci/ci-sin-xeon.bats " && test -z "$(git diff -U0 $B HEAD -- .github/workflows | grep "^-" | grep -v "^---" | grep -vE "^-[[:space:]]*(#|runs-on:|- name: Política de runners)")" && test -z "$(git status --porcelain)"'`

## Tarea 2: la política de runners deja de aceptar el conmutador del Xeon

Archivos: `scripts/check-workflow-runners.test.sh`, `scripts/check-workflow-runners.sh`.

### Test primero

En `scripts/check-workflow-runners.test.sh`:

1. `:42-43`, antes:
   ```bash
   caso canonica "\${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
   esperar 0 'OK' "$tmp/canonica"
   ```
   después:
   ```bash
   # El conmutador del Xeon ya no está permitido: el CI del Xeon se apagó (4-dic-2026).
   caso canonica "\${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
   esperar 1 'fuera de la lista permitida' "$tmp/canonica"
   ```
2. Las 11 apariciones de `'fuera de vars.RUNNER_CI'` (`:55,58,61,77,87,98,108,118,124,204,217`) pasan a
   `'fuera de la lista permitida'`. Ningún caso se borra; ningún `esperar 1` pasa a `esperar 0`.

### Rojo

Falla en el caso `canonica` («se esperaba salida 1 y fue 0»), la aserción nueva:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 --rojo 'o="$(bash scripts/check-workflow-runners.test.sh 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qF "canonica: se esperaba salida 1 y fue 0"; test $? != 0'`

### Implementación (`scripts/check-workflow-runners.sh`)

1. `:2-10`, antes:
   ```bash
   # Política de runners (César, 2-dic-2026): el CI/CD del Xeon está apagado y todo
   # corre en GitHub Actions hospedado. Un job solo puede pedir un runner propio del
   # Xeon con la expresión canónica, gobernada por vars.RUNNER_CI == 'xeon'. Ningún
   # actor (dependabot incluido) tiene atajo al Xeon: las ejecuciones de dependabot
   # no reciben vars y caen a ubuntu-24.04. Los runners [self-hosted, isla-*] de
   # despliegue no son el Xeon y quedan permitidos.
   #
   # Lista blanca: solo se admiten la expresión canónica, una etiqueta de runner
   # hospedado (ubuntu-*, macos-*, windows-*) y [self-hosted, isla-*]. Todo lo demás
   ```
   después (las líneas 11-13 siguen igual):
   ```bash
   # Política de runners (4-dic-2026): el CI del Xeon se apagó y todo corre en GitHub
   # Actions hospedado. El antiguo conmutador vars.RUNNER_CI ya no se admite. Los
   # runners [self-hosted, isla-*] de despliegue no son el Xeon y quedan permitidos.
   #
   # Lista blanca: solo se admiten una etiqueta de runner hospedado (ubuntu-*,
   # macos-*, windows-*) y [self-hosted, isla-*]. Todo lo demás
   ```
2. Se borran `:24-27` (la variable `canonica` y su heredoc `EXPR`).
3. `:115`: `        elif [[ "$valor" == "$canonica" || "$valor" =~ $isla ]]; then` → `        elif [[ "$valor" =~ $isla ]]; then`
4. `:118` → `            printf 'FALLO: %s:%s runs-on fuera de la lista permitida: apunta a un runner propio que no es la isla de despliegue: %s\n' "$rel" "$n" "$valor" >&2`
5. `:123` → `            printf 'FALLO: %s:%s runs-on fuera de la lista permitida: solo se admiten una etiqueta de runner hospedado o [self-hosted, isla-*]: %s\n' "$rel" "$n" "$valor" >&2`
6. `:134` → `printf 'Política de runners OK: CI en GitHub hospedado y runners propios solo [self-hosted, isla-*].\n'`
   (el test busca `Política de runners OK`).

No cambia nada más del script (el `awk` de `candidatas`, la regla de dependabot ni la de `hospedado`).

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'bash scripts/check-workflow-runners.test.sh && bash scripts/check-workflow-runners.sh && shellcheck scripts/check-workflow-runners.sh scripts/check-workflow-runners.test.sh && actionlint && bats --tap tests/ci/ci-sin-xeon.bats && test -z "$(git grep -n "canonica=" -- scripts/check-workflow-runners.sh)"'`

### Commit

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; m="$(mktemp)" && printf '%s\n\n%s\n' "ci: la política de runners deja de aceptar el conmutador del Xeon" "Con el CI del Xeon apagado, la expresión vars.RUNNER_CI ya no es un runner válido: check-workflow-runners solo admite runners hospedados y la isla de despliegue. Así nadie puede volver a mandar un job al Xeon sin que el CI lo frene." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- scripts/check-workflow-runners.test.sh scripts/check-workflow-runners.sh; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit)

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'test "$(git rev-list --count 037698c52dd3a73ad113a9b106b13f4f327bafac..HEAD)" = 2 && test "$(git log -1 --format=%s)" = "ci: la política de runners deja de aceptar el conmutador del Xeon" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "scripts/check-workflow-runners.sh scripts/check-workflow-runners.test.sh " && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el arquitecto principal, no el constructor; ningún comando necesita Docker)

De a uno y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla es bloqueo, nunca verde): `command -v actionlint && command -v shellcheck && command -v bats && command -v gitleaks && command -v red-team-fuzzer && command -v universal-pattern-detector && command -v gh && command -v jq && test -x "$HOME/bin/carga-segura" && python3 -I -c "import yaml; assert yaml.__version__.startswith(\"6.\")"`
2. `actionlint` (con shellcheck: la base sale 0).
3. `~/bin/carga-segura sx-fit-suite -- bash -c 'bats --tap tests/ci/ci-sin-xeon.bats && bash scripts/check-workflow-runners.test.sh && bash scripts/check-workflow-runners.sh'`
   (vitest, `astro check` y el build necesitan `node_modules`, que no está en el worktree: corren en GitHub).
4. `~/bin/carga-segura sx-fit-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sx-fit-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="037698c52dd3a73ad113a9b106b13f4f327bafac..HEAD" .`
7. `git merge-base --is-ancestor 037698c52dd3a73ad113a9b106b13f4f327bafac HEAD && test "$(git rev-list --count 037698c52dd3a73ad113a9b106b13f4f327bafac..HEAD)" = 2 && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 037698c52dd3a73ad113a9b106b13f4f327bafac..HEAD | grep -ciE "co-authored|claude|anthropic|generated with")" = 0`

Remoto, tras empujar `ci/sin-xeon` y abrir el PR a **main** (lo hace el arquitecto principal, no el constructor):
`build` (check, vitest, build) y «CI listo» en GitHub. Salida esperada 0:
`export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/calify-fit'`
(`export`: `verificar.sh` corre el comando en un `bash -c` nuevo y sin él `$S` llega vacío.)

## Fuera de alcance

- Cualquier cambio en `pages.yml` fuera del runner (token de Cloudflare, disparadores, `concurrency`, pasos).
- Correr bats en CI, docs, README, CHANGELOG.
- La regla de `hospedado` del script (sigue admitiendo `ubuntu-*`, `macos-*`, `windows-*`), la de dependabot y el `awk`.
- La variable de repositorio `RUNNER_CI` en GitHub y el ruleset de la organización (los gestiona Brain).
- Cualquier otro archivo.

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 7 puntos; veredicto literal en `critica-codex-20261204.md`)

1. Tests 1 y 5 pasan en la base: es a propósito (guardias de la lista de workflows y de la huella de `pages.yml`); el
   Rojo exige justo 6 fallos y que esos dos pasen. Los demás fallan con los `runs-on` originales. Sin cambio.
2. «CI listo» parcialmente especificado: VÁLIDA. El test comprueba además `timeout-minutes: 5`, el nombre del paso y
   que ni el job ni el paso tengan `continue-on-error`. Rojo (6 fallos) y Verde reensayados.
3. El remoto no prueba los nombres de los checks ni el ruleset: el ruleset lo configura Brain después (fuera de
   alcance); el nombre y la forma de «CI listo» los fija el test local. Sin cambio.
4. `$S` vacío en el remoto: VÁLIDA. El comando del brief queda literal con `export S=…` delante.
5. La política corre después de elegir runner: cierto, pero en este repo ya no queda ningún self-hosted y el script es un
   candado de revisión, no una barrera de ejecución; la barrera real (ruleset/CODEOWNERS de workflows) es de Brain.
   Se avisa; sin cambio en el plan.
6. Islas permitidas en cualquier workflow: regla previa del script (fuera de alcance). Se corrige el mensaje OK, que ya
   no promete «solo para el despliegue». En CI el test exige `ubuntu-24.04` en todos los jobs.
7. Commits sin `S=`: VÁLIDA. Los dos comandos de commit llevan `S=…;` delante.

PLAN_LISTO
