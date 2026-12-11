> Copia del plan sellado `e2e-cobranza-gha` para crítica post hoc (se selló con ARQ_CRITICA_PLAN=0). No se construye.

## Datos de cliente: no
Código de catálogo, CI y tests; sin datos de personas.

# Plan: e2e-cobranza-gha (hefesto-bundle)

Objetivo: un workflow de GitHub Actions nuevo, `.github/workflows/e2e-n8n.yml`, que corra los e2e de n8n
(`make test-n8n`, incluido `tests/n8n/82_cobranza_b.bats`) en `ubuntu-latest` con el docker del runner.
Disparadores: `workflow_dispatch` y `pull_request` con `branches: [main]` (no en PR a develop: gasta minutos de la
cuenta personal, 2.000/mes en privados). Es obligatorio antes de cualquier release a main.

Rama: `ci/e2e-cobranza-gha` desde `origin/develop` (d5e5ced). Worktree:
`/home/cesar/ai-worktrees/hefesto-bundle-e2e-cobranza`.

## Diagnóstico

1. `Makefile:30-31`: `test-n8n` solo llama a `tests/n8n/correr.sh`. `Makefile:22-23` (`make test`) excluye
   `tests/n8n`; ningún workflow corre hoy los e2e.
2. `tests/n8n/correr.sh:4-5`: requiere docker, bats, jq, openssl y el repo `hefesto-registro` al lado
   (`../hefesto-registro`) o `HEFESTO_REGISTRO=<ruta>`. `correr.sh:26` destruye todo con `trap` y `correr.sh:18-21`
   falla si queda algún contenedor o red `hf-n8n-test-*`. `correr.sh:29`: `BATS_FILTRO` filtra por **nombre de test**
   (no por archivo); vacío corre los 211 tests de `tests/n8n/*.bats` (38 archivos).
3. `tests/n8n/harness.sh:31`: `REGISTRO="${HEFESTO_REGISTRO:-$RAIZ/../hefesto-registro}"`; `harness.sh:82` exige
   `$REGISTRO/bin/migrar` ejecutable; `harness.sh:117` y `:125-126` lo usan para `aplicar` las migraciones y `sembrar`
   `tests/golden/planes.sql`. `bin/migrar` (hefesto-registro, rama `main`, migraciones hasta `0019_rol_sembrador.sql`)
   se conecta por `docker exec … psql` (variables `PSQL`/`PSQL_SEMBRAR`) y en el host solo necesita bash, iconv y
   sha256sum. **hefesto-registro es privado** (`buguenocesar92/hefesto-registro`, rama por omisión `main`, sin `develop`
   en el remoto): el `GITHUB_TOKEN` de hefesto-bundle no lo puede clonar. Hace falta un secret con un token de solo
   lectura: **`REGISTRO_READ_TOKEN`** (lo crea César/coordinador; ver Cierre).
4. **No usa docker compose**: `harness.sh:109-273` levanta todo con `docker network create --internal --subnet
   10.241.73.0/28`, `docker run`, `docker build` (`tests/n8n/stub/Dockerfile.host`, base `alpine:3.22` por digest +
   `apk add`, necesita Internet al construir) y `docker cp`. Imágenes fijadas por digest (`harness.sh:28-30`):
   `n8nio/n8n:2.41.5`, `postgres:17-alpine`, `python:3.13-alpine`. Monta `tests/n8n/stub/stub.py` con `-v`
   (`harness.sh:192`). Todas las credenciales del entorno son aleatorias de la corrida (`harness.sh:92-95`, `openssl
   rand`) y se borran con `abajo` (`harness.sh:45-49`): **no necesita ningún secret propio**.
5. `tests/n8n/82_cobranza_b.bats:28`, `:68`, `:89`: los 3 tests de cobranza empiezan por `b:`; `BATS_FILTRO='^b:'`
   calza exactamente esos 3 (comprobado con grep: ningún otro `@test "b:`; `buzón:` y `baja h:` no calzan `^b:`).
6. Locale: los nombres de test llevan tildes y «→». `.github/workflows/ci.yml:43-48` corre bats con `LANG=C LC_ALL=C`
   («bats no encuentra los tests con nombres no ASCII si el locale es UTF-8»); el paso de e2e debe hacer lo mismo.
7. `.github/workflows/ci.yml:43`: el paso se llama «Tests bats (todo tests/ menos tests/n8n, que usa docker)». Se
   actualiza para decir dónde corren ahora. `tests/estaticos/makefile.bats` («CI: lint corre en C.UTF-8 y bats en C»)
   busca el paso por `run` que empieza con `bats `, no por nombre: el cambio de nombre no lo rompe (comprobado).
8. Estilo de `ci.yml`: `actions/checkout@v7`, `actions/setup-node@v7`, `permissions: contents: read`, `apt-get install
   -y --no-install-recommends`, comentarios en español. En otros repos personales se usa `actions/upload-artifact@v7`.
9. `tests/estaticos/makefile.bats:57-77` es el patrón de test estático: bats + `python3 -c` con `yaml.safe_load`.
   PyYAML lee la clave `on:` como el booleano `True`: el test lo contempla.
10. **`workflow_dispatch` solo funciona si el archivo existe en la rama por omisión** (`main`; hoy en el remoto solo
    hay `.github/workflows/ci.yml`). Hasta que el workflow llegue a main, `gh workflow run e2e-n8n.yml --ref <rama>`
    devuelve 404. Por eso la evidencia del Cierre usa un PR **borrador** `ci/e2e-cobranza-gha → main` (dispara
    `pull_request` con el workflow de la rama del PR), que se cierra sin fusionar.
11. Tiempo esperado (no medido: no hay registro de una corrida completa; las corridas previas en el Xeon usaron
    `BATS_FILTRO`): arranque del harness 3–6 min (pull de imágenes, build, n8n arranca dos veces, `harness.sh:273` y
    `:325`); cada archivo hace su propia alta en `setup_file`. Estimación: 25–45 min la suite completa, 6–10 min con
    `^b:`. `timeout-minutes: 60`.
12. Riesgo 11 del diagnóstico de cobro-mora (`/home/cesar/Dev/reports/personal/hefesto-bundle-cobro-mora-30-60-diagnostico.md:271`):
    un carril puede necesitar una rama del registro con una migración nueva. Se cubre con el input `registro_ref`
    (solo en `workflow_dispatch`; en `pull_request` siempre `main`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un único archivo de configuración de CI más su test estático; no hay código con variantes ni acoplamiento que desacoplar.

## Tarea 1: workflow `e2e-n8n.yml` y su test estático

Archivos (solo estos tres):
- `tests/estaticos/e2e-n8n-workflow.bats` (nuevo, **primero**, contenido exacto de abajo; no se edita después).
- `.github/workflows/e2e-n8n.yml` (nuevo).
- `.github/workflows/ci.yml` (solo el `name:` del paso de bats, línea 43).

### Test de aceptación (escribir tal cual, antes del workflow)

`tests/estaticos/e2e-n8n-workflow.bats`:

```bash
#!/usr/bin/env bats
# Workflow de GitHub Actions que corre los e2e de n8n (make test-n8n) con el docker del runner.
# Solo en PR a main y a mano: cada corrida gasta minutos de la cuenta personal.

load ../lib/comun

WF=".github/workflows/e2e-n8n.yml"

# py <código>: corre python3 con `w` = el workflow cargado y `on` = su bloque de disparadores
# (PyYAML 1.1 lee la clave `on:` como el booleano True).
py() {
  run python3 -c '
import sys, yaml
w = yaml.safe_load(open(sys.argv[1]))
on = w.get("on", w.get(True))
jobs = w["jobs"]
job = next(iter(jobs.values()))
steps = job["steps"]
exec(sys.argv[2])
' "$RAIZ/$WF" "$1"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "e2e-n8n: el workflow existe y es YAML válido" {
  [ -f "$RAIZ/$WF" ]
  py 'assert isinstance(w, dict)'
}

@test "e2e-n8n: se dispara solo a mano y en PR a main (ni push ni PR a develop)" {
  py '
assert set(on) == {"workflow_dispatch", "pull_request"}, sorted(map(str, on))
assert on["pull_request"] == {"branches": ["main"]}, on["pull_request"]
d = on["workflow_dispatch"] or {}
ins = d.get("inputs") or {}
assert set(ins) <= {"bats_filtro", "registro_ref"}, sorted(ins)
for k in ins:
    assert ins[k].get("required") in (None, False), k
    assert ins[k].get("type") == "string", k
'
}

@test "e2e-n8n: permisos de solo lectura, concurrencia que cancela lo viejo del mismo ref y tope de tiempo" {
  py '
assert w["permissions"] == {"contents": "read"}, w["permissions"]
c = w["concurrency"]
assert "${{ github.ref }}" in c["group"], c
assert c["cancel-in-progress"] is True, c
assert len(jobs) == 1, list(jobs)
assert job["runs-on"] == "ubuntu-latest", job["runs-on"]
assert "strategy" not in job and "services" not in job and "container" not in job
assert job.get("permissions") in (None, {"contents": "read"})
t = job["timeout-minutes"]
assert isinstance(t, int) and 30 <= t <= 75, t
for s in steps:
    assert not s.get("continue-on-error"), s
    assert "retry" not in str(s.get("uses", "")), s
'
}

@test "e2e-n8n: un solo paso corre make test-n8n, en C, desde el checkout del bundle y con el registro al lado" {
  py '
xs = [s for s in steps if "make test-n8n" in (s.get("run") or "")]
assert len(xs) == 1, len(xs)
s = xs[0]
assert s["run"].strip() == "make test-n8n 2>&1 | tee \"$RUNNER_TEMP/e2e-n8n.log\"", s["run"]
assert s.get("shell") == "bash", "sin shell: bash no hay pipefail y el tee esconde el fallo"
assert s.get("working-directory") == "hefesto-bundle", s
e = s.get("env") or {}
assert e.get("LANG") == "C" and e.get("LC_ALL") == "C", e
assert e.get("HEFESTO_REGISTRO") == "${{ github.workspace }}/hefesto-registro", e
assert e.get("BATS_FILTRO") == "${{ inputs.bats_filtro }}", e
'
}

@test "e2e-n8n: los checkouts no dejan credenciales y el registro se lee con un secret de solo lectura" {
  py '
co = [s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")]
assert len(co) == 2, len(co)
for s in co:
    assert s["uses"] == "actions/checkout@v7", s["uses"]
    assert s["with"].get("persist-credentials") is False, s
b, r = co
assert b["with"].get("path") == "hefesto-bundle" and "repository" not in b["with"] and "token" not in b["with"], b
assert r["with"].get("repository") == "buguenocesar92/hefesto-registro", r
assert r["with"].get("path") == "hefesto-registro", r
assert r["with"].get("token") == "${{ secrets.REGISTRO_READ_TOKEN }}", r
assert r["with"].get("ref") == "${{ inputs.registro_ref || '"'"'main'"'"' }}", r
'
}

@test "e2e-n8n: ninguna expresión de GitHub dentro de un run y el único secret es REGISTRO_READ_TOKEN" {
  py '
import re
for s in steps:
    assert "${{" not in (s.get("run") or ""), s
txt = open(sys.argv[1]).read()
assert set(re.findall(r"secrets\.([A-Za-z0-9_]+)", txt)) == {"REGISTRO_READ_TOKEN"}, re.findall(r"secrets\.\w+", txt)
assert "github.token" not in txt and "pull_request_target" not in txt
'
}

@test "e2e-n8n: falla claro si falta el secret, antes de clonar el registro" {
  py '
i = next(i for i, s in enumerate(steps) if (s.get("with") or {}).get("repository") == "buguenocesar92/hefesto-registro")
xs = [s for s in steps[:i] if "REGISTRO_READ_TOKEN" in (s.get("run") or "")]
assert len(xs) == 1, "falta el paso que comprueba el secret antes del checkout del registro"
assert (xs[0].get("env") or {}).get("REGISTRO_READ_TOKEN") == "${{ secrets.REGISTRO_READ_TOKEN }}", xs[0]
assert "test -n \"$REGISTRO_READ_TOKEN\"" in xs[0]["run"], xs[0]["run"]
'
}

@test "e2e-n8n: el log se sube como artefacto solo si falla, y no se sube nada más" {
  py '
up = [s for s in steps if str(s.get("uses", "")).startswith("actions/upload-artifact@")]
assert len(up) == 1, len(up)
u = up[0]
assert u["uses"] == "actions/upload-artifact@v7", u["uses"]
assert u.get("if") == "failure()", u.get("if")
assert u["with"].get("path") == "${{ runner.temp }}/e2e-n8n.log", u["with"]
assert int(u["with"].get("retention-days", 999)) <= 7, u["with"]
assert steps[-1] is u, "el artefacto va al final"
'
}

@test "CI: el paso de bats sin docker dice que tests/n8n corre en e2e-n8n.yml" {
  run python3 -c '
import sys, yaml
j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"]
xs = [s for s in j["steps"] if (s.get("run") or "").startswith("bats ")]
assert len(xs) == 1
assert "e2e-n8n.yml" in xs[0]["name"], xs[0]["name"]
' "$RAIZ/.github/workflows/ci.yml"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}
```

### Rojo

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-gha 1 --rojo 'env LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats'
```

Salida esperada del comando: `1..9`, los 9 `not ok` (el 1 por `[ -f … ]`, del 2 al 8 por `FileNotFoundError`, el 9
por `AssertionError: Tests bats (todo tests/ menos tests/n8n, que usa docker)`); `verificar.sh` sale 0.

### Implementación

`.github/workflows/e2e-n8n.yml` (referencia validada contra el test; se puede transcribir tal cual):

```yaml
name: E2E n8n

# make test-n8n (n8n real + Postgres del registro + stubs) con el docker del runner. Gasta minutos de la
# cuenta personal: corre solo en PR a main (obligatorio antes de un release) y a mano. Nunca en PR a develop.
on:
  workflow_dispatch:
    inputs:
      bats_filtro:
        description: "Regex de nombres de test (BATS_FILTRO); vacío = todos. Cobranza: ^b:"
        type: string
        required: false
        default: ""
      registro_ref:
        description: "Rama o tag de hefesto-registro (migraciones del registro)"
        type: string
        required: false
        default: main
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: e2e-n8n-${{ github.ref }}
  cancel-in-progress: true

jobs:
  e2e:
    name: E2E de n8n (docker del runner)
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - name: Clonar el bundle
        uses: actions/checkout@v7
        with:
          path: hefesto-bundle
          persist-credentials: false

      # hefesto-registro es privado: el GITHUB_TOKEN de este repo no lo lee. Token de solo lectura
      # (contents:read sobre hefesto-registro y nada más) en el secret REGISTRO_READ_TOKEN.
      - name: Comprobar el secret del registro
        env:
          REGISTRO_READ_TOKEN: ${{ secrets.REGISTRO_READ_TOKEN }}
        run: |
          test -n "$REGISTRO_READ_TOKEN" || {
            echo "::error::falta el secret REGISTRO_READ_TOKEN (token de solo lectura de buguenocesar92/hefesto-registro)"
            exit 1
          }

      - name: Clonar hefesto-registro (migraciones)
        uses: actions/checkout@v7
        with:
          repository: buguenocesar92/hefesto-registro
          ref: ${{ inputs.registro_ref || 'main' }}
          token: ${{ secrets.REGISTRO_READ_TOKEN }}
          path: hefesto-registro
          persist-credentials: false

      - name: Instalar bats y jq
        run: |
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends bats jq

      - name: make test-n8n
        working-directory: hefesto-bundle
        shell: bash
        # bats no encuentra los tests con nombres no ASCII si el locale es UTF-8 (unknown test name).
        env:
          LANG: C
          LC_ALL: C
          HEFESTO_REGISTRO: ${{ github.workspace }}/hefesto-registro
          BATS_FILTRO: ${{ inputs.bats_filtro }}
        run: make test-n8n 2>&1 | tee "$RUNNER_TEMP/e2e-n8n.log"

      # Las credenciales del harness son aleatorias de la corrida y se destruyen al terminar; el log no lleva
      # el token del registro (persist-credentials: false y nunca se imprime).
      - name: Subir el log si falla
        if: failure()
        uses: actions/upload-artifact@v7
        with:
          name: e2e-n8n-log
          path: ${{ runner.temp }}/e2e-n8n.log
          retention-days: 7
```

Puntos que el test fija y no se negocian: disparadores exactos; `permissions: {contents: read}`; `concurrency` con
`${{ github.ref }}` y `cancel-in-progress: true`; un solo job, sin `strategy`/matriz, `services` ni `container`;
`timeout-minutes` entre 30 y 75 (usar 60); ningún `continue-on-error` ni acción de reintento; los dos checkouts con
`persist-credentials: false`; el registro con `token: ${{ secrets.REGISTRO_READ_TOKEN }}` y `ref: ${{
inputs.registro_ref || 'main' }}`; ninguna expresión `${{ }}` dentro de un `run:` (los inputs viajan por `env:`, no se
interpolan en shell); el único secret es `REGISTRO_READ_TOKEN`; paso que falla claro si el secret falta, antes del
checkout del registro; `make test-n8n 2>&1 | tee "$RUNNER_TEMP/e2e-n8n.log"` con `shell: bash` (pipefail) y
`LANG=C`/`LC_ALL=C`; el artefacto es solo ese log, `if: failure()`, `retention-days` ≤ 7, último paso.

`.github/workflows/ci.yml`, línea 43, cambiar solo el nombre:

```yaml
      - name: Tests bats (todo tests/ menos tests/n8n, que usa docker y corre en e2e-n8n.yml)
```

### Verde

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-gha 1 'env LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-gha 1 'yamllint -d relaxed .github/workflows/e2e-n8n.yml'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-gha 1 "env LANG=C LC_ALL=C bats --filter '^CI:' tests/estaticos/makefile.bats"
```

Salidas esperadas: `1..9` con 9 `ok`, exit 0; yamllint exit 0 (solo avisos `line-length`, que `relaxed` no cuenta
como error); `1..1 ok 1 CI: lint corre en C.UTF-8 y bats en C …`, exit 0.

### Commit

```bash
git commit --only -m "CI: workflow e2e-n8n corre make test-n8n en Actions en PR a main y a mano, con el registro por token de solo lectura" -- tests/estaticos/e2e-n8n-workflow.bats .github/workflows/e2e-n8n.yml .github/workflows/ci.yml
```

(Antes, `git add` de los dos archivos nuevos para que `--only` los tome.) Mensaje en español, sin ninguna atribución
a IA ni `Co-Authored-By`.

### Criterios de aceptación

- Los 9 tests del archivo nuevo en verde; el test de `makefile.bats` filtrado por `^CI:` en verde; yamllint exit 0.
- El diff de la tarea toca solo los tres archivos listados.
- `git status --short` queda vacío salvo `.superpowers/`.

## Reglas del constructor

- TDD: el test primero (rojo registrado con `verificar.sh … --rojo`), luego el workflow, luego verde. Todo comando de
  verificación pasa por `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-gha 1
  [--rojo] '<cmd>'` con el comando literal del plan.
- Commits con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. **Sin push.**
- Nada de carga en el Xeon: solo los comandos locales literales de arriba. **Prohibido** correr `docker`, `make
  test-n8n`, `tests/n8n/correr.sh`, `tests/n8n/harness.sh`, `make test` o `make lint` en local.
- Si `verificacion.txt` tiene un bloque `### VERIFICAR inicio` sin su `### VERIFICAR fin`, NO lo toques: escribe
  `bloqueo.md` con la línea y PARA.
- Seguridad: prohibido docker; prohibido inspeccionar procesos o contenedores ajenos; prohibido leer `.env*` o
  variables `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`; prohibido editar `verificacion.txt`, `.superpowers/` o
  `~/.local/state`; prohibido subir `CARGA_MAX_*`. Si algo exige romper una de estas reglas, escribe `bloqueo.md` con
  el motivo y PARA.
- No edites el test de aceptación después de escribirlo. Si crees que está mal, `bloqueo.md`.

## Cierre (coordinador, no el constructor)

1. Prerrequisito: **César/coordinador crea el secret `REGISTRO_READ_TOKEN`** en `buguenocesar92/hefesto-bundle`
   (Settings → Secrets and variables → Actions): token *fine-grained* con acceso solo al repositorio
   `buguenocesar92/hefesto-registro`, permiso `Contents: Read-only` (y `Metadata: Read`, obligatorio), con vencimiento.
   Nunca en el repo ni en logs. Sin él, el workflow falla en el paso «Comprobar el secret del registro».
2. `git push -u origin ci/e2e-cobranza-gha` y PR a `develop` (CI normal: `ci.yml`). Evidencia:
   `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr.sh e2e-cobranza-gha final hefesto-bundle <PR>`.
3. El workflow no corre en PR a develop y `gh workflow run e2e-n8n.yml --ref ci/e2e-cobranza-gha` da 404 mientras el
   archivo no esté en `main` (Diagnóstico 10). Para la evidencia del e2e: abrir un PR **borrador** de
   `ci/e2e-cobranza-gha` a `main` (`gh pr create -R buguenocesar92/hefesto-bundle --draft --base main --head
   ci/e2e-cobranza-gha --title "[no fusionar] evidencia e2e-n8n"`), tomar el id del run:
   `gh run list -R buguenocesar92/hefesto-bundle --branch ci/e2e-cobranza-gha --event pull_request --json databaseId,workflowName -q '[.[] | select(.workflowName == "E2E n8n")][0].databaseId'`,
   registrar la evidencia y **cerrar el PR borrador sin fusionar** (gitflow: a main solo llega un release desde
   develop):
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-gha final 'gh run watch <RUN_ID> -R buguenocesar92/hefesto-bundle --exit-status && test "$(gh run view <RUN_ID> -R buguenocesar92/hefesto-bundle --json headSha -q .headSha)" = "$(git rev-parse HEAD)"'`
   Una vez en main, `gh workflow run e2e-n8n.yml -R buguenocesar92/hefesto-bundle --ref <rama> -f bats_filtro='^b:'`
   corre solo cobranza (6–10 min).
4. Si la suite completa sale roja por tests ajenos a este carril (nunca se corrió entera en Actions), bajar el
   artefacto `e2e-n8n-log`, listar los tests que fallan y reportarlo como hallazgo; no relajar el workflow.

## Fuera de alcance

- Cambiar `tests/n8n/*`, `harness.sh`, `correr.sh`, el `Makefile` o los stubs (si el e2e falla en el runner, es un
  hallazgo para otro carril).
- Correr el e2e en PR a develop, en `push`, con matrices, reintentos o caché de imágenes.
- Crear el secret, hacer push, abrir PR o disparar workflows (lo hace el coordinador).
- Tocar hefesto-registro o pedir una rama nueva del registro.
- Self-hosted runner del Xeon para este workflow (César pidió GitHub con los minutos de la cuenta personal).

PLAN_LISTO
