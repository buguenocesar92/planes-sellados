# Plan: política de workflows en calify-fit

- Entidad: Hefesto
- Repo: Hefesto-spa/calify-fit
- Rama: `bugfix/politica-workflows`
- Worktree: `/home/cesar/ai-worktrees/calify-fit-politica`
- Base: `78f75d955ecf7386a081dc2431c39f827cc6f63b` (origin/main)
- Rama destino del PR: `main` (el repo NO tiene `develop`: `git ls-remote --heads origin` solo lista `main` y
  `bugfix/minimax-pwa-integrar-main`).
- Coordinación: el PR borrador #10 (`feature/claude-integracion-20261121`, de dev-2b) chocará en `ci.yml`; dev-2b lo
  resuelve tomando esta versión. Nada extra que hacer en este plan.

## Datos de cliente: no

## Diagnóstico

Checker canónico (`tools/security/check-workflow-policy.sh` de hefesto-scaffold@develop, blob `ed5936f9`, sha256
`dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003`) sobre la base: **3 FALLO**, salida 1.

1. `.github/workflows/ci.yml:8` — job `build` sin `timeout-minutes`.
2. `.github/workflows/ci.yml:2-4` — se dispara en `pull_request` y no declara `concurrency` raíz.
3. `.github/workflows/pages.yml:22` — job `deploy-cloudflare` sin `timeout-minutes`.

Además:
- El repo no tiene `tools/security/check-workflow-policy.sh` (ausente) ni ningún job que corra la política en CI.
- Todas las `uses:` ya están fijadas por SHA y verificadas contra el tag hoy (no cambian):
  `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1` = v7.0.1,
  `actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1` = v7.1.0,
  `cloudflare/wrangler-action@9acf94ace14e7dc412b076f2c5c20b8ce93c79cd` = v3.15.0.
- Sin Xeon ni self-hosted: los dos workflows corren en `ubuntu-24.04` hospedado.
- `pages.yml` ya es de despliegue (`name: Despliegue …`) con `concurrency: {group: pages, cancel-in-progress: false}`:
  se conserva tal cual (un despliegue nunca cancela otro).
- Duraciones reales (`gh run list`): `ci.yml` 2–4 min → `timeout-minutes: 20`; `pages.yml` ~1 min → `timeout-minutes: 15`.
- `tests/ci/ci-sin-xeon.bats` congela con huellas sha256 el contenido de `ci.yml` y `pages.yml` (líneas 70 y 76) y exige
  que `ci-listo.needs` sean todos los demás jobs (línea 79+). Los cambios de esta tarea mueven ambas huellas, así que
  se actualizan sus dos valores literales; nada más de ese archivo cambia.
- Framework de tests: vitest necesita `npm ci` (prohibido al constructor; no hay `node_modules` en el worktree). El
  repo ya prueba sus workflows con bats en `tests/ci/`, así que el test nuevo es bats en `tests/ci/`.

## Patrones de diseño (Refactoring Guru)

No amerita: cambio de configuración de CI y copia de un script.

## Restricciones del constructor

- El constructor es sonnet headless.
- Sin Docker, red, push, PR, merge, stash, reset, rebase, checkout ni amend.
- Nunca `pkill`: matar solo por PID propio.
- Sin `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`, saltar hooks, `core.hooksPath` ni instalar dependencias.
- Solo los archivos listados en el Alcance.
- Commits en español sin atribución a IA (ni `Co-Authored-By` ni menciones a Claude/IA).
- `verificacion.txt` solo lo anexa `verificar.sh`; no se edita a mano.

## Tarea 1: workflows conformes, checker canónico y job «Política de workflows» en CI

### Test primero (Rojo)

Crear `tests/ci/politica-workflows.bats` con este contenido exacto:

```bash
#!/usr/bin/env bats
# Política de workflows (carril Hefesto-spa, 6-dic-2026): el checker del repo es
# byte a byte el canónico de hefesto-scaffold@develop, los workflows lo cumplen y
# ci.yml lo corre en todo PR dentro de «CI listo».

setup() {
    RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
    CHECKER="$RAIZ/tools/security/check-workflow-policy.sh"
}

@test "el checker de política es idéntico al canónico de hefesto-scaffold@develop" {
    run sha256sum "$CHECKER"
    [ "$status" -eq 0 ]
    [ "${output%% *}" = "dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003" ]
}

@test "los workflows del repo cumplen la política (salida 0)" {
    run bash "$CHECKER" "$RAIZ"
    echo "$output"
    [ "$status" -eq 0 ]
    [[ "$output" == *"Política de workflows OK"* ]]
}

@test "ci.yml corre el checker en el job «Política de workflows» y «CI listo» lo espera" {
    run python3 -I - "$RAIZ/.github/workflows/ci.yml" <<'PY'
import sys, yaml
jobs = yaml.safe_load(open(sys.argv[1], encoding='utf-8'))['jobs']
p = jobs.get('politica')
assert p is not None, 'falta el job politica'
assert p.get('name') == 'Política de workflows', p.get('name')
assert p.get('runs-on') == 'ubuntu-24.04', p.get('runs-on')
assert p.get('timeout-minutes') == 5, p.get('timeout-minutes')
assert p.get('permissions') == {'contents': 'read'}, p.get('permissions')
pasos = p.get('steps', [])
assert pasos[0].get('uses') == 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1', pasos[0]
assert pasos[0].get('with', {}).get('persist-credentials') is False, pasos[0]
assert any(s.get('run') == 'bash tools/security/check-workflow-policy.sh' for s in pasos), pasos
needs = jobs['ci-listo'].get('needs')
needs = [needs] if isinstance(needs, str) else list(needs or [])
assert 'politica' in needs, needs
PY
    echo "$output"
    [ "$status" -eq 0 ]
}
```

Rojo (desde la raíz del worktree):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica 1 --rojo 'bats tests/ci/politica-workflows.bats'`

Salida esperada: 1, con los 3 tests `not ok` por aserción (`[ "$status" -eq 0 ]` del sha256sum y del checker, que
no existe aún, y `AssertionError: falta el job politica`).

### Implementación (archivo por archivo)

1. `tools/security/check-workflow-policy.sh` (nuevo, modo 100755): copia byte a byte del canónico.
   `cp /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/politica/checker-scaffold-develop.sh tools/security/check-workflow-policy.sh && chmod 755 tools/security/check-workflow-policy.sh`.
   Comprobar: `sha256sum` = `dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003`, `git hash-object` = `ed5936f9e576331c85d65bb20c555164dcbb2b49`.
   Si esa copia no existe, `git -C /home/cesar/Dev/personal/hefesto-scaffold show ed5936f9e576331c85d65bb20c555164dcbb2b49 > tools/security/check-workflow-policy.sh` (mismo blob).

2. `.github/workflows/ci.yml`:
   - Antes (líneas 5-7):
     ```yaml
     permissions:
       contents: read
     jobs:
     ```
     Después:
     ```yaml
     permissions:
       contents: read
     concurrency:
       group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
       cancel-in-progress: ${{ github.event_name == 'pull_request' }}
     jobs:
     ```
     (cancela solo en PR; los push a `main` nunca se cancelan entre sí).
   - Job `build`: insertar `    timeout-minutes: 20` justo después de `    runs-on: ubuntu-24.04` (línea 10), antes de `    steps:`.
   - Entre `      - run: npm run build` + línea vacía y el comentario `  # CI listo: …`, insertar el job nuevo
     (seguido de una línea vacía):
     ```yaml
       politica:
         name: Política de workflows
         runs-on: ubuntu-24.04
         timeout-minutes: 5
         permissions:
           contents: read
         steps:
           - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
             with:
               persist-credentials: false
           - name: Verificar la política de workflows
             run: bash tools/security/check-workflow-policy.sh
     ```
   - En `ci-listo`: `    needs: [build]` → `    needs: [build, politica]`. Nada más de `ci-listo` cambia.

3. `.github/workflows/pages.yml`: en el job `deploy-cloudflare`, insertar `    timeout-minutes: 15` justo después de
   `    runs-on: ubuntu-24.04` (línea 24), antes de `    steps:`. La `concurrency` (`group: pages`,
   `cancel-in-progress: false`) NO se toca.

4. `tests/ci/ci-sin-xeon.bats`: solo los dos valores literales de huella.
   - Línea 70: `dee88ed99c75c019b110f25b7e05fb1b53a1854e138dbffbc5c9b4cf389a8093` → `03155a32566ea774f2a814a7707e304b6e14fd835404f57783132b9ffafdc38a`.
   - Línea 76: `ad2d8ec31a911a7893d422d4b146cf9bc657444c11b23ce5b835b3d676180316` → `a2534a205c422d970d00ab2f1567d1511469fa90310a62bd3fb8b016794a3250`.
   Si con los YAML de arriba las huellas no dan esos valores, el YAML no quedó exactamente como dice el plan:
   corregir el YAML, no la huella.

### Verde

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica 1 'bats tests/ci/politica-workflows.bats tests/ci/ci-sin-xeon.bats'`

Salida esperada: 0, `1..11`, los 11 `ok`.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica 1 'bash tools/security/check-workflow-policy.sh . && bash scripts/check-workflow-runners.sh && actionlint .github/workflows/ci.yml .github/workflows/pages.yml'`

Salida esperada: 0 (`Política de workflows OK…`, `Política de runners OK…`, actionlint sin salida).

### Commit

Mensaje en `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/msg-calify-fit.txt`:

```
ci: los workflows cumplen la política canónica de Hefesto y el CI la verifica

Timeouts por job, concurrency que cancela solo en PR y el checker
canónico de hefesto-scaffold@develop corriendo en el job «Política de
workflows», que «CI listo» espera. Las huellas de ci-sin-xeon.bats se
actualizan por esos cambios.
```

Los dos archivos nuevos deben estar en el índice para que `--only` los acepte:

```
git add -- tools/security/check-workflow-policy.sh tests/ci/politica-workflows.bats
git -c core.fsmonitor=false commit --only -F /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/msg-calify-fit.txt -- .github/workflows/ci.yml .github/workflows/pages.yml tools/security/check-workflow-policy.sh tests/ci/politica-workflows.bats tests/ci/ci-sin-xeon.bats
```

### Alcance

Exactamente estos 5 archivos: `.github/workflows/ci.yml`, `.github/workflows/pages.yml`,
`tools/security/check-workflow-policy.sh` (nuevo, 100755), `tests/ci/politica-workflows.bats` (nuevo),
`tests/ci/ci-sin-xeon.bats` (solo dos huellas). Diff esperado ≈ 232 inserciones, 3 borrados.

## Verificación final

La corre el arquitecto, desde la raíz del worktree:

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'command -v bats actionlint gitleaks red-team-fuzzer universal-pattern-detector sha256sum python3 && python3 -I -c "import yaml" && test -x /home/cesar/bin/carga-segura'`
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'actionlint .github/workflows/ci.yml .github/workflows/pages.yml'`
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'bash tools/security/check-workflow-policy.sh . && test "$(sha256sum tools/security/check-workflow-policy.sh | cut -d" " -f1)" = dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003 && git ls-files -s tools/security/check-workflow-policy.sh | grep -q "^100755 ed5936f9e576331c85d65bb20c555164dcbb2b49 "'`
4. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '/home/cesar/bin/carga-segura calify-fit-politica-test -- bats tests/ci/politica-workflows.bats tests/ci/ci-sin-xeon.bats'`
5. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '/home/cesar/bin/carga-segura calify-fit-politica-rtf -- red-team-fuzzer .'`
6. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '/home/cesar/bin/carga-segura calify-fit-politica-upd -- universal-pattern-detector --with-semgrep .'`
7. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'gitleaks git --redact --log-opts="78f75d955ecf7386a081dc2431c39f827cc6f63b..HEAD" .'`
8. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'B=78f75d955ecf7386a081dc2431c39f827cc6f63b; ! git diff --name-only "$B"..HEAD | grep -vxE "\.github/workflows/(ci|pages)\.yml|tools/security/check-workflow-policy\.sh|tests/ci/(politica-workflows|ci-sin-xeon)\.bats" && ! git log --format=%B "$B"..HEAD | grep -iE "co-authored-by|claude|anthropic|generated with" && test -z "$(git status --porcelain)"'`

Remoto (tras publicar la rama, lo corre el arquitecto):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/calify-fit --intervalo 120'`

## Fuera de alcance

- Código de la app (`src/`, `scripts/`, `backend-kit/`, `public/`, `e2e/`, `tests/*.test.ts`), Dockerfile, `compose.yaml`,
  `nginx.conf`, `package.json`/`package-lock.json` y cualquier archivo fuera de `.github/`, del checker y de los dos bats
  de `tests/ci/` listados.
- Subir versiones de actions (todas ya están fijadas por SHA verificado).
- `scripts/check-workflow-runners.sh` y su test (otra política; no se toca).
- Cambiar la `concurrency` de `pages.yml` o su trigger.
- Resolver el conflicto con el PR #10 (lo hace dev-2b).

## Estado del ensayo

Rojo (3 not ok por aserción), Verde (11 ok), checker 0, `check-workflow-runners.sh` 0, actionlint 0 y commit literal:
hechos. Sin ensayar: test vía `carga-segura`, red-team-fuzzer, universal-pattern-detector, gitleaks y alcance (cortados
por la pausa).
## Sellado sin crítica

Sellado con `ARQ_CRITICA_PLAN=0` por orden de César (PAUSA del coordinador, 6-dic-2026): no se esperó a la crítica de
copilot/opus. El ensayo quedó incompleto (ver «Estado del ensayo»); lo omitido debe correr en la verificación final.

PLAN_LISTO
