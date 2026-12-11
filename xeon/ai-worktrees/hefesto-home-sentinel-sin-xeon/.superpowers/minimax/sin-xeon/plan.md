# Plan: sin-xeon (hefesto-home-sentinel): el CI sale del Xeon a ubuntu-24.04 hospedado y se agrega «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-home-sentinel` (el remoto local aún apunta a
`buguenocesar92/hefesto-home-sentinel`, que GitHub redirige). Carril «CI fuera del Xeon» (directiva de Brain, 4-dic).
Rama `ci/sin-xeon` desde `origin/develop` (develop va 48 commits por delante de main y 0 por detrás), worktree
`/home/cesar/ai-worktrees/hefesto-home-sentinel-sin-xeon`. Base de sellado `6a2dd00aa9f7ebd722ff94273c18bc11bc5496f5`.
El PR va a `develop`.

`.superpowers/` está versionado en este repo; `/.superpowers/minimax/sin-xeon/` está en `info/exclude` (local, no se
versiona) para que el plan y la evidencia no ensucien el árbol ni entren en los commits.

## Crítica del plan: Codex (gpt-5.6-luna, `codex exec -s read-only`, 4-dic), una pasada, `CRITICA: OBJECIONES` (6).
Veredicto literal en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`. Se sella con `ARQ_CRITICA_PLAN=0`
porque la crítica de otra casa ya se hizo a mano por orden del coordinador del carril (brief del 4-dic) y sus objeciones
válidas están incorporadas abajo.

## Respuesta a la crítica de Codex

1. PyYAML no garantizado en el job `scripts`: **válida, incorporada**. El paso de instalación suma `python3-yaml` y la
   condición `python3 -c 'import yaml'`; un test nuevo lo exige.
2. `$S` no llega al `bash -c` de `verificar.sh`: **válida, incorporada** (ruta absoluta en el remoto).
3. El test de forks solo buscaba una cadena: **válida, incorporada**. Ahora parsea el YAML: el workflow corre en
   `pull_request` y los únicos `if` de job son `gate` (`${{ !cancelled() }}`) y `ci-listo` (`always()`).
4. El awk de `jobs_del_workflow` excluía dígitos: **válida, incorporada** (`[a-z0-9_-]+`).
5. «CI listo» pasa con `RESULTADOS` vacío: **no aplica**. El bloque es el canónico del brief (solo se ajustan `needs`
   e indentación); `needs` nunca queda vacío porque el test exige que sea igual al conjunto de los demás jobs, y
   `join(needs.*.result, ' ')` sobre 5 jobs no puede dar vacío.
6. Referencias: **válida, corregida**. `ci_workflow.bats:50-53`, el comentario de las VMs está en `ci.yml:123-124` (y
   ahora se actualiza), y lo de `docker compose config` del job `deploy` sale de su comentario (`ci.yml:69-70`) y de
   `deploy/tests/test_v2_smoke.py:3`.

Además, el remoto suma una comprobación de que el check «CI listo» existe y es `success` en el HEAD empujado.

## Datos de cliente: no

## Diagnóstico (origin/develop 6a2dd00a)

El Xeon se va: todo job de CI pasa a GitHub hospedado, `ubuntu-24.04` fijo. Brain va a exigir solo el check «CI listo»
en el ruleset de la org. En este repo **los 5 jobs** de `ci.yml` (no 2) están fijos en `[self-hosted, xeon-ci]`, sin
respaldo en GitHub: hoy no corre ningún CI.

Clasificación de cada línea de `.github/workflows/*` con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on` (hay un solo
workflow, `ci.yml`):

| archivo:línea | contenido | clase |
|---|---|---|
| `ci.yml:18-20` | «Runner: solo las VMs efímeras del Xeon (etiqueta xeon-ci). Nunca runners de GitHub. Una PR desde un fork no corre…» | COMENTARIO |
| `ci.yml:33` | `runs-on: [self-hosted, xeon-ci]` (job `servicios`, matriz de 4) | CI |
| `ci.yml:74` | `runs-on: [self-hosted, xeon-ci]` (job `deploy`: suite de contrato del despliegue, pytest) | CI |
| `ci.yml:107` | `runs-on: [self-hosted, xeon-ci]` (job `web`) | CI |
| `ci.yml:128` | `runs-on: [self-hosted, xeon-ci]` (job `scripts`) | CI |
| `ci.yml:150` | `runs-on: [self-hosted, xeon-ci]` (job `gate`) | CI |

Total: 5 líneas `runs-on` de CI y 0 de despliegue. No hay workflows de despliegue: el CD es `scripts/cd_deploy.sh`
desde un timer de `systemd --user` en el host (`ci.yml:22-25`) y no se toca. El job llamado `deploy` es CI (tests de
contrato: según `ci.yml:69-70` y `deploy/tests/test_v2_smoke.py:3`, usan `docker compose config`, que solo interpola),
no despliegue.

Ligado al runner propio (y que se ajusta en este plan):
- `ci.yml:32,73,106,127`: `if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository`
  en `servicios`, `deploy`, `web` y `scripts`, y `ci.yml:149` en `gate`. Existían para que el código de un fork no
  entrara al runner propio (`ci.yml:19-20`). En GitHub hospedado ese motivo desaparece (el CI no usa secretos:
  `ci_workflow.bats:50-53`), y con «CI listo» aceptando `skipped`, una PR desde un fork daría «CI listo» en verde sin
  haber corrido nada. Se quitan; `gate` queda con `if: ${{ !cancelled() }}`.
- `.github/actionlint.yaml:1-5`: solo declara la etiqueta `xeon-ci`. Sin runners propios sobra: se borra.
- `ci.yml:123-124` y `:134-139` (job `scripts`): el paso «bats y shellcheck» instala con apt solo si faltan, «porque no
  vienen en la imagen de las VMs». Los tests nuevos leen el YAML con `python3 -I` + PyYAML del sistema, que el job no
  garantiza (crítica de Codex, punto 1): el paso suma `python3-yaml` y la condición `python3 -c 'import yaml'`, y el
  comentario deja de nombrar las VMs.

Tests y herramientas que imponen la política del Xeon:
- `scripts/tests/ci_workflow.bats:76-84` («cada job tiene timeout-minutes, corre solo en el Xeon y salta las PR de
  forks») exige `runs-on: [self-hosted, xeon-ci]` y la condición de forks en cada job.
- `scripts/tests/ci_workflow.bats:108-113` («gate depende de todos los demás…») fija el `if` de `gate` con la condición
  de forks.
- `scripts/tests/ci_workflow.bats:13-15` (`jobs_del_workflow`): el awk solo reconoce claves `[a-z_]+`, así que no ve un
  job `ci-listo` y el conteo de `timeout-minutes` de `:79` dejaría de cuadrar. `:67-74` lista los jobs exactos.
- Solo mencionan el Xeon y no se rompen (fuera de alcance): `scripts/cd_deploy.sh:29` (comentario),
  `services/core/tests/*` (`xeon-x99.tail1234.ts.net` es el host de la PWA, no CI), `docs/superpowers/**`,
  `.superpowers/**`, y nada más.

Workflows de CI en `pull_request` que «CI listo» no cubre: **ninguno** (`ci.yml` es el único workflow).

Otros datos:
- `actionlint` sale 0 en la base **con** shellcheck: la verificación usa `actionlint` a secas.
- El job `gate` exige `success` en todo (un `skipped` lo pone rojo); se mantiene tal cual salvo `runs-on` e `if`, y
  «CI listo» lo incluye en su `needs`.

## Patrones de diseño (Refactoring Guru)

No amerita: es configuración de CI y un job agregador nativo de GitHub Actions (`needs` + `if: always()`).

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`), zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`, `uv sync`), push, PR, tags, merge, `git stash`, `reset`, `rebase`,
  `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`,
  `--no-verify` o saltar hooks, `core.hooksPath`, `composer install|update`, `npm install|ci`, `carga-segura` y leer
  `.env`.
- No editar la skill `minimax-con-arquitecto-claude` ni nada fuera del worktree.
- Solo se tocan estos archivos:
  - `.github/workflows/ci.yml`, `.github/actionlint.yaml` (se borra) y `scripts/tests/ci_sin_xeon.bats` (nuevo), en la
    Tarea 1;
  - `scripts/tests/ci_workflow.bats`, en la Tarea 2, solo en lo indicado.

  Ninguna otra aserción de `ci_workflow.bats` se borra ni se debilita.
- Mensajes de commit en español, con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: ci.yml corre en ubuntu-24.04 hospedado y suma «CI listo»

Archivos: `scripts/tests/ci_sin_xeon.bats` (nuevo), `.github/workflows/ci.yml`, `.github/actionlint.yaml` (se borra).

Test primero, `scripts/tests/ci_sin_xeon.bats`, con exactamente este contenido:
```bash
#!/usr/bin/env bats
# ci_sin_xeon.bats: el Xeon se apaga (4-dic) y el CI corre en GitHub hospedado, ubuntu-24.04 fijo. «CI listo» agrega
# todos los jobs de ci.yml: es el único check que exige el ruleset de la organización. Este repo no tiene workflows de
# despliegue (el CD es scripts/cd_deploy.sh desde un timer del host), así que ningún job queda en un runner propio.
bats_require_minimum_version 1.5.0

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  WF="$RAIZ/.github/workflows/ci.yml"
}

# El run del único paso de «CI listo», tal cual está en el YAML.
ci_listo_run() {
  python3 -I -c 'import sys, yaml; print(yaml.safe_load(open(sys.argv[1], encoding="utf-8"))["jobs"]["ci-listo"]["steps"][0]["run"], end="")' "$WF"
}

@test "nada en .github nombra RUNNER_CI, xeon-ci ni self-hosted" {
  run grep -rnE 'RUNNER_CI|xeon-ci|self-hosted' "$RAIZ/.github"
  [ "$status" -eq 1 ] || { echo "$output"; return 1; }
}

@test "todo job de todo workflow corre en ubuntu-24.04 hospedado" {
  run python3 -I - "$RAIZ/.github/workflows" <<'PY'
import glob, sys, yaml
n = 0
for f in sorted(glob.glob(sys.argv[1] + "/*.y*ml")):
    for nombre, job in ((yaml.safe_load(open(f, encoding="utf-8")) or {}).get("jobs") or {}).items():
        assert job.get("runs-on") == "ubuntu-24.04", f"{f}:{nombre}: {job.get('runs-on')!r}"
        n += 1
assert n >= 6, f"solo {n} jobs"
PY
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "ningún job salta las PR desde forks: solo gate y ci-listo llevan if" {
  run python3 -I - "$WF" <<'PY'
import sys, yaml
w = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
on = w.get(True, w.get("on")) or {}
assert "pull_request" in on, f"sin pull_request: {on}"
ifs = {k: j.get("if") for k, j in w["jobs"].items() if "if" in j}
assert ifs == {"gate": "${{ !cancelled() }}", "ci-listo": "always()"}, ifs
PY
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "el job scripts garantiza PyYAML para los bats que leen el YAML" {
  bloque="$(sed -n '/^  scripts:$/,/^  [a-z][a-z0-9_-]*:$/p' "$WF")"
  grep -qF -- '--no-install-recommends bats shellcheck python3-yaml' <<<"$bloque"
  grep -qF "python3 -c 'import yaml'" <<<"$bloque"
}

@test "«CI listo» corre siempre y espera exactamente a todos los demás jobs de ci.yml" {
  run python3 -I - "$WF" <<'PY'
import sys, yaml
jobs = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))["jobs"]
assert "ci-listo" in jobs, f"no hay job ci-listo: {list(jobs)}"
listo = jobs["ci-listo"]
assert listo.get("name") == "CI listo", listo.get("name")
assert listo.get("if") == "always()", listo.get("if")
assert listo.get("runs-on") == "ubuntu-24.04", listo.get("runs-on")
assert listo.get("timeout-minutes") == 5, listo.get("timeout-minutes")
assert listo.get("permissions") == {}, listo.get("permissions")
needs = listo.get("needs")
needs = [needs] if isinstance(needs, str) else list(needs or [])
otros = [k for k in jobs if k != "ci-listo"]
assert sorted(needs) == sorted(otros), f"needs={needs} demás={otros}"
assert len(listo["steps"]) == 1, listo["steps"]
assert listo["steps"][0].get("env") == {"RESULTADOS": "${{ join(needs.*.result, ' ') }}"}, listo["steps"][0].get("env")
PY
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "el paso de «CI listo» pasa con success y skipped, y falla con failure o cancelled" {
  local paso
  paso="$(ci_listo_run)"
  [ -n "$paso" ]
  run env RESULTADOS='success success success success success' bash -c "$paso"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run env RESULTADOS='success skipped success skipped success' bash -c "$paso"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run env RESULTADOS='success failure success success success' bash -c "$paso"
  [ "$status" -eq 1 ]
  [[ "$output" == *"::error::un job de CI terminó en failure"* ]]
  run env RESULTADOS='success success cancelled success success' bash -c "$paso"
  [ "$status" -eq 1 ]
  [[ "$output" == *"::error::un job de CI terminó en cancelled"* ]]
}
```

Rojo (antes de tocar `ci.yml`): fallan los 6 tests, por aserción (`xeon-ci` en `.github`, `runs-on` con el Xeon, los
`if` de forks, `ci-listo` ausente y `python3-yaml` sin instalar en `scripts`):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(bats scripts/tests/ci_sin_xeon.bats 2>&1)"; printf "%s\n" "$o"; test "$(printf "%s\n" "$o" | grep -c "^not ok")" = 6 && test "$(printf "%s\n" "$o" | grep -c "^ok")" = 0 && printf "%s\n" "$o" | grep -qF "no hay job ci-listo"; test $? != 0'`

Implementación:
- `.github/workflows/ci.yml:18-20`. Antes:
  ```
  # Runner: solo las VMs efímeras del Xeon (etiqueta xeon-ci). Nunca runners de
  # GitHub. Una PR desde un fork no corre: el código ajeno no entra al runner
  # propio.
  ```
  Después:
  ```
  # Runner: GitHub hospedado, ubuntu-24.04 fijo (el Xeon se apagó, 4-dic). El CI
  # no usa secretos, así que las PR desde forks también corren.
  ```
  El resto del bloque de comentario (`:21-28`, despliegue y acciones fijadas) no cambia.
- `.github/workflows/ci.yml:32,73,106,127` (jobs `servicios`, `deploy`, `web`, `scripts`): se borra la línea
  `    if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository`.
- `.github/workflows/ci.yml:149` (job `gate`). Antes:
  `    if: ${{ !cancelled() && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) }}`
  Después: `    if: ${{ !cancelled() }}`
- `.github/workflows/ci.yml:33,74,107,128,150`: cada `    runs-on: [self-hosted, xeon-ci]` queda
  `    runs-on: ubuntu-24.04`.
- Al final de `.github/workflows/ci.yml`, después del último paso del job `gate` (hoy `:160`), una línea en blanco y
  este bloque, literal:
  ```yaml
    # Agregador: el ruleset de la organización exige solo este check. needs lleva
    # TODOS los demás jobs de este workflow (lo prueba scripts/tests/ci_sin_xeon.bats).
    ci-listo:
      name: CI listo
      if: always()
      needs: [servicios, deploy, web, scripts, gate]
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
- `.github/workflows/ci.yml:123-124`. Antes:
  ```
    # Los scripts del CD y la forma de este mismo workflow. bats y shellcheck no
    # vienen en la imagen de las VMs: se instalan con apt (sudo sin contraseña).
  ```
  Después:
  ```
    # Los scripts del CD y la forma de este mismo workflow. bats, shellcheck y
    # PyYAML (los bats leen el YAML) se instalan con apt si la imagen no los trae.
  ```
- `.github/workflows/ci.yml:134-139` (paso del job `scripts`). Antes:
  ```
        - name: bats y shellcheck
          run: |
            if ! command -v bats >/dev/null 2>&1 || ! command -v shellcheck >/dev/null 2>&1; then
              sudo apt-get update -qq
              sudo apt-get install -y -qq --no-install-recommends bats shellcheck
            fi
  ```
  Después:
  ```
        - name: bats, shellcheck y PyYAML
          run: |
            if ! command -v bats >/dev/null 2>&1 || ! command -v shellcheck >/dev/null 2>&1 \
              || ! python3 -c 'import yaml' >/dev/null 2>&1; then
              sudo apt-get update -qq
              sudo apt-get install -y -qq --no-install-recommends bats shellcheck python3-yaml
            fi
  ```
- `git rm .github/actionlint.yaml` (solo declaraba la etiqueta `xeon-ci`).

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'bats scripts/tests/ci_sin_xeon.bats && actionlint && test ! -e .github/actionlint.yaml'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma «CI listo»" "El Xeon se va (directiva del 4-dic) y los 5 jobs estaban fijos en sus VMs, sin respaldo: el CI no corría. Pasan a ubuntu-24.04 de GitHub. Sin runner propio, saltar las PR desde forks ya no protege nada y dejaría «CI listo» en verde sin correr: se quita. «CI listo» agrega todos los jobs para que el ruleset de la org exija un solo check. El job scripts instala PyYAML para los bats que leen el YAML. actionlint.yaml solo declaraba la etiqueta xeon-ci." >"$m" && git add -- scripts/tests/ci_sin_xeon.bats && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml .github/actionlint.yaml scripts/tests/ci_sin_xeon.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 6a2dd00aa9f7ebd722ff94273c18bc11bc5496f5..HEAD)" = 1 && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/actionlint.yaml .github/workflows/ci.yml scripts/tests/ci_sin_xeon.bats " && test -z "$(git status --porcelain)"'`

## Tarea 2: ci_workflow.bats pasa de «solo en el Xeon» a ubuntu-24.04 hospedado

Archivo: `scripts/tests/ci_workflow.bats`.

Rojo (después del commit de la Tarea 1 y antes de tocar el archivo): caen exactamente 2 tests por aserción, el de
`:76` (runs-on del Xeon y condición de forks) y el de `:108` (el `if` viejo de `gate`):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 --rojo 'o="$(bats scripts/tests/ci_workflow.bats 2>&1)"; printf "%s\n" "$o"; test "$(printf "%s\n" "$o" | grep -c "^not ok")" = 2 && printf "%s\n" "$o" | grep -q "^not ok .* corre solo en el Xeon" && printf "%s\n" "$o" | grep -q "^not ok .* gate depende de todos"; test $? != 0'`

Implementación (solo esto cambia en `scripts/tests/ci_workflow.bats`):
- `:2-4`, el comentario de cabecera, queda:
  ```
  # ci_workflow.bats: la forma de .github/workflows/ci.yml que no se puede romper
  # sin que se note (permisos mínimos, acciones fijadas por SHA, sin secretos,
  # tiempo acotado por job, el smoke de docker fuera del CI y los jobs gate y ci-listo).
  ```
- `:12-15`, `jobs_del_workflow`: el comentario dice «las claves con dos espacios de sangría bajo `jobs:` (con guion,
  como ci-listo)» y el patrón del awk `/^  [a-z_]+:[[:space:]]*$/` pasa a `/^  [a-z0-9_-]+:[[:space:]]*$/`.
- `:67-74` queda:
  ```
  @test "los jobs son servicios, deploy, web, scripts, gate y ci-listo" {
    run jobs_del_workflow
    [ "$output" = "servicios
  deploy
  web
  scripts
  gate
  ci-listo" ] || { echo "$output"; return 1; }
  }
  ```
- `:76-84` queda:
  ```
  @test "cada job tiene timeout-minutes y corre en ubuntu-24.04 hospedado" {
    local n
    n="$(jobs_del_workflow | wc -l)"
    [ "$n" -eq 6 ]
    [ "$(grep -cE '^    timeout-minutes: [0-9]+' "$WF")" -eq "$n" ]
    [ "$(grep -cxF '    runs-on: ubuntu-24.04' "$WF")" -eq "$n" ]
    run ! grep -q 'ubuntu-latest' "$WF"
    run ! grep -q 'RUNNER_CI' "$WF"
    run ! grep -q 'xeon-ci' "$WF"
    run ! grep -q 'self-hosted' "$WF"
  }
  ```
- `:108-113`: el título y las tres primeras aserciones no cambian; la línea
  `grep -qF "if: \${{ !cancelled() && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) }}" "$WF"`
  pasa a `grep -qxF "    if: \${{ !cancelled() }}" "$WF"`.

Verde (código 0): el archivo completo de `scripts/tests` en verde (52 tests en la base + los 6 nuevos):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'o="$(bats scripts/tests 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^not ok")" = 0 && printf "%s\n" "$o" | grep -qx "1\.\.58"'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "test(ci): ci_workflow.bats exige ubuntu-24.04 hospedado en vez del Xeon" "Tras sacar el CI del Xeon, ci_workflow.bats seguía exigiendo [self-hosted, xeon-ci] y la condición de forks en cada job. Ahora exige ubuntu-24.04 en los 6 jobs, reconoce ci-listo (el awk no aceptaba guiones) y fija el if nuevo de gate." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- scripts/tests/ci_workflow.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'test "$(git rev-list --count 6a2dd00aa9f7ebd722ff94273c18bc11bc5496f5..HEAD)" = 2 && test "$(git diff --name-only HEAD~1 HEAD)" = "scripts/tests/ci_workflow.bats" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO principal, no el constructor)

De a una y en orden, cada `<cmd>` envuelto así, sin Docker:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v bats && command -v node && python3 -I -c "import yaml" && test -x "$HOME/bin/carga-segura"`
2. `actionlint` (con shellcheck: la base sale 0 así).
3. `~/bin/carga-segura sin-xeon-sentinel-bats -- bats scripts/tests && ~/bin/carga-segura sin-xeon-sentinel-web -- node --test "web/tests/*.test.js"` (las suites Python de `services/*` y `deploy` necesitan `uv sync` con red: corren en GitHub).
4. `~/bin/carga-segura sin-xeon-sentinel-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sin-xeon-sentinel-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="6a2dd00aa9f7ebd722ff94273c18bc11bc5496f5..HEAD" .`
7. `git merge-base --is-ancestor 6a2dd00aa9f7ebd722ff94273c18bc11bc5496f5 HEAD && test "$(git rev-list --count 6a2dd00aa9f7ebd722ff94273c18bc11bc5496f5..HEAD)" = 2 && test -z "$(git status --porcelain)" && test "$(git log --format=%B 6a2dd00aa9f7ebd722ff94273c18bc11bc5496f5..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop`. Es la prueba de ejecución
real (matriz Python con uv, ruff, mypy y pytest, contrato de deploy, web, scripts, gate y «CI listo» en ubuntu-24.04).
Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-home-sentinel'`

(Ruta absoluta dentro del comando: `verificar.sh` lo corre con `bash -c` y `S` no se exporta.) Y como `ci-github.sh` da
verde con cualquier conjunto de checks verdes, una segunda línea exige que el check «CI listo» exista y sea `success`
en el HEAD empujado:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api "repos/Hefesto-spa/hefesto-home-sentinel/commits/$(git rev-parse HEAD)/check-runs?check_name=CI%20listo" --jq "[.check_runs[].conclusion] | (length > 0 and all(. == \"success\"))" | grep -qx true'`

## Fuera de alcance

- El CD (`scripts/cd_deploy.sh`, el timer del host y `scripts/install_cd.sh`): sigue mirando la conclusión de `ci.yml`
  en push a main, sin cambios.
- Docs, README, CHANGELOG, `docs/superpowers/**`, `.superpowers/**` versionado.
- Los demás pasos de los jobs (fuera del paso de instalación de `scripts`), `gate` más allá de `runs-on` e
  `if`, y el ruleset de la org (lo pone Brain).
- Cualquier otra cosa.

PLAN_LISTO
