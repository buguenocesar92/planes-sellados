# Plan: sin-xeon-r2 (infra-contabo): el CI pasa a ubuntu-24.04 hospedado y se agrega «CI listo»

**Zona NO sensible por decisión de César (6-dic): los workflows de CI no son zona sensible**, tampoco en
infra-contabo. La construyó Claude sonnet en la ronda `sin-xeon`; en r2 no construye nadie («MODO r2»). A cambio, el alcance queda limitado al runner de los jobs de CI de `ci.yml`,
a «CI listo» y a la política de runners que lo prueba (`tests/runners-ci.bats`): nada de despliegue, roles, playbooks,
inventario, `group_vars`, sops ni secretos.

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/infra-contabo`. Carril «CI fuera del Xeon» (directiva de
Brain, 4-dic). El repo **no tiene `develop`**: rama `bugfix/ci-sin-xeon` (prefijo que exigen los pre-push) desde
`origin/main`, worktree `/home/cesar/ai-worktrees/infra-contabo-sin-xeon`. Base de sellado
`bec4ed05e5eff6b393899af3b766e1c2b940afb7`. El PR va a `main`.

Roles (r2): el diff lo escribió **Claude sonnet** en la ronda `sin-xeon` (cabeza `1a7e9b3`). En r2 **nadie implementa**: el ARQUITECTO registra la evidencia («MODO r2») y revisa **Copilot cuenta 2** con `~/Dev/reports/personal/herramientas/copilot2.sh` directo (regla del coordinador dev-8e del 6-dic: quien construye no revisa). No se usa `ARQUITECTO_CADENA` ni `minimax-construye.sh`.

## Crítica del plan: sin crítica en esta ronda

Codex no tiene cuota hasta el 10-dic, y gemini y agy están prohibidos en este carril: se sella con
`ARQ_CRITICA_PLAN=0`. Se compensa con un **ensayo completo** antes de sellar: en una copia desechable desde la base se
aplicó el plan entero (test, Rojo, implementación, Verde, commit y Alcance de cada tarea) y se corrió la verificación
final local; ver «Ensayo». El borrador de este plan (sobre la base vieja `38a30d3`) sí tuvo una crítica de Codex el
4-dic (veredicto literal en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`); sus objeciones válidas siguen
incorporadas abajo. Entre `38a30d3` y la base nueva no cambia ninguno de los archivos que toca o lee este plan
(`git diff --stat 38a30d3 bec4ed0 -- .github tests/runners-ci.bats tests/ci-tests-reales.bats tests/ayudante.bash`
sale vacío), así que los números de línea son los mismos.

## Respuesta a la crítica de Codex (4-dic, sobre el borrador)

1. `ci.yml:30` no es el comentario de yq: **válida, corregida** (`ci.yml:31-32`).
2. «Los Rojo aceptan cualquier fallo»: **falsa**. `cond1 && cond2 && cond3; test $? != 0` sale 1 (rojo válido para
   `verificar.sh --rojo`) solo si TODAS las condiciones se cumplen; si falla cualquiera, `$?` ≠ 0, `test` sale 0 y
   `--rojo` rechaza el rojo. Es el comportamiento buscado.
3. `$S` no llega al `bash -c` de `verificar.sh`: **válida, incorporada** (ruta absoluta en el remoto).
4. `ci-github.sh` no exige el check «CI listo»: **válida, incorporada**. Segunda línea remota con `gh pr checks … --json name,bucket,workflow` y `jq` (ajuste del 6-dic).
5. El test de forks solo buscaba una cadena: **válida, incorporada**. Parsea el YAML: el workflow corre en
   `pull_request` y el único `if` de job es el de `ci-listo` (`always()`).
6. «CI listo» pasa con `RESULTADOS` vacío: **no aplica**. El bloque es el canónico del brief (solo se ajustan `needs` e
   indentación); `needs` nunca queda vacío porque el test exige que sea igual al conjunto de los demás jobs.
7. La política aceptaba cualquier `isla-*`, incluida una expresión: **válida, incorporada**. Etiqueta literal
   `isla-[a-z0-9][a-z0-9-]*` y un caso `isla-${{ vars.ISLA }}` en el fixture que debe rechazarse.
8. gitleaks sin la configuración del repo: **incorporada en parte**. Se agrega `--config .gitleaks.toml`; el rango
   `<base>..HEAD` se mantiene a propósito (la verificación es del cambio; el árbol y el historial completos los escanea
   el job `secretos` en GitHub, que corre en el remoto).
9. Python y PyYAML no estaban en la precondición: **válida, incorporada**. En GitHub, el job `bats` instala `pyyaml`
   en su venv y lo pone primero en el PATH (`ci.yml:112-118`), así que `python3 -I` lo ve.

## Datos de cliente: no

## Diagnóstico (origin/main bec4ed05)

El Xeon se va: los 3 jobs de CI que dependen de `RUNNER_CI` pasan a GitHub hospedado, `ubuntu-24.04` fijo (ya era su
respaldo, y es la versión de Contabo: `ci.yml:46-48`). Brain va a exigir solo el check «CI listo» en el ruleset de la
org.

Clasificación de cada línea de `.github/workflows/*` con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on` (hay un solo
workflow, `ci.yml`):

| archivo:línea | contenido | clase |
|---|---|---|
| `ci.yml:31-32` | «yq … porque la imagen de la VM del Xeon no lo trae» | COMENTARIO (no se toca) |
| `ci.yml:40-42` | «Runner de bats, lint y secretos: política de tests/runners-ci.bats (RUNNER_CI=xeon → VM efímera del Xeon…» | COMENTARIO |
| `ci.yml:46-48` | «Siempre Ubuntu 24.04 (noble)… en el Xeon una VM noble…» del job `bats` | COMENTARIO |
| `ci.yml:49-52` | `runs-on: >-` con `vars.RUNNER_CI == 'xeon' … fromJSON('["self-hosted","xeon-ci"]') \|\| 'ubuntu-24.04'` (job `bats`) | CI |
| `ci.yml:161-162` | «Runner: RUNNER_CI=xeon lleva el job a una VM efímera del Xeon…» del job `lint` | COMENTARIO |
| `ci.yml:163-166` | `runs-on: >-` con la misma expresión (job `lint`) | CI |
| `ci.yml:194` | «Runner: misma regla que el job lint (RUNNER_CI=xeon → …)» del job `secretos` | COMENTARIO |
| `ci.yml:195-198` | `runs-on: >-` con la misma expresión (job `secretos`) | CI |

Total: 3 `runs-on` de CI (de 4 líneas cada uno) y 0 de despliegue: este repo no tiene workflows de despliegue (los
runners `[self-hosted, isla-<slug>]` que instala el rol `islas` viven en los repos de cada app).

Fuera de los workflows, lo que impone o prueba la política del Xeon:
- `tests/runners-ci.bats` (todo el archivo): `:13-38` (`politica`) exige la expresión de `RUNNER_CI` en todo job no
  self-hosted; `:64-68` exige que `bats`, `lint` y `secretos` lleven `xeon-ci`; `:91-101` prueba que ningún runs-on
  depende del actor (sigue valiendo; solo cambia su título, que nombra `RUNNER_CI`). `:70-89` (yq fijado y
  `timeout-minutes` entre 60 y 85) no depende del runner y no cambia. Tras la Tarea 1 caen `:40` y `:64`: se actualiza
  en la Tarea 2.
- `tests/ci-tests-reales.bats` lee `ci.yml` (`env.CI_IMAGEN_*`, el paso `if: runner.environment == 'github-hosted'` y
  `TESTS_REALES`): no depende del runs-on y no se toca (corre en el Verde).
- No hay `.github/actionlint.yaml`, `tools/security/check-*` ni hooks que nombren el Xeon. El `Makefile` solo tiene
  `instalar-chequeo-xeon` (`Makefile:50,253`), una herramienta del host, no del CI: fuera de alcance.
- Solo mencionan el Xeon o `self-hosted` (fuera de alcance): `README.md`, `RELEASE-NOTES-2026-10-15.md`,
  `docs/**`, `roles/islas/defaults/main.yml:21` (etiquetas del runner de las islas, despliegue).

Workflows de CI en `pull_request` que «CI listo» no cubre: **ninguno** (`ci.yml` es el único workflow).

Otros datos:
- `actionlint` sale 0 en la base **con** shellcheck: la verificación usa `actionlint` a secas. `yamllint -s .` también
  sale 0 (`.yamllint`: `line-length` 120, `braces` con 1 espacio como máximo).
- El paso «Preparar imágenes…» (`if: runner.environment == 'github-hosted'`) y `TESTS_REALES` quedan siempre activos al
  correr en GitHub: es lo buscado y no se tocan.
- La condición de forks solo estaba dentro de la expresión del runner (`ci.yml:51,165,197`): al quitarla, las PR desde
  forks corren en GitHub hospedado, igual que hoy (el CI no usa secretos: `ci.yml:3-4`).
- `tests/runners-ci.bats:91-101` y la rama `bugfix/ci-dependabot-sin-xeon` (worktree `infra-contabo-ci-dependabot`) ya
  están en main (`b916a46` es ancestro de la base): no hay trabajo pendiente que choque.

## Patrones de diseño (Refactoring Guru)

No amerita: es configuración de CI y un job agregador nativo de GitHub Actions (`needs` + `if: always()`).

## Restricciones del constructor (obligatorias)

- Constructor: **ninguno en r2** (se construyó en la ronda `sin-xeon`; nunca `minimax-construye.sh`). Estas restricciones eran del constructor de la ronda `sin-xeon`. En r2 todo lo hace el ARQUITECTO, que sí usa red (`gh`), `carga-segura` y `git switch` exactamente en los pasos de «MODO r2» y «Verificación final», y en ningún otro lugar. Zona no sensible por decisión de César (6-dic: los workflows
  de CI no son zona sensible).
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout`
  de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `--no-verify` o saltar
  hooks, `core.hooksPath`, `composer install|update`, `npm install|ci`, `carga-segura`, `sops -d` o cualquier
  descifrado, leer `.env`, claves age o `*.sops.yaml`, y correr playbooks, `ansible-playbook` o `make` contra un
  servidor.
- No editar la skill `minimax-con-arquitecto-claude` ni nada fuera del worktree.
- Solo se tocan estos archivos:
  - `.github/workflows/ci.yml` y `tests/ci-sin-xeon.bats` (nuevo), en la Tarea 1;
  - `tests/runners-ci.bats`, en la Tarea 2, solo en lo indicado.

  Ningún otro archivo: ni roles, ni playbooks, ni inventario, ni `group_vars`, ni scripts, ni otros tests. Ninguna otra
  aserción se borra ni se debilita.
- Mensajes de commit en español, con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

> **r2:** esta tarea ya está construida; ver «MODO r2» al final. No ejecutar sus pasos.

## Tarea 1: los jobs de ci.yml pasan a ubuntu-24.04 hospedado y se suma «CI listo»

Archivos: `tests/ci-sin-xeon.bats` (nuevo) y `.github/workflows/ci.yml`.

Test primero, `tests/ci-sin-xeon.bats`, con exactamente este contenido:
```bash
#!/usr/bin/env bats
# CI fuera del Xeon (4-dic): el Xeon se apaga y bats, lint y secretos corren en GitHub hospedado, ubuntu-24.04 fijo
# (la versión de Contabo). «CI listo» agrega todos los jobs de ci.yml: es el único check que exige el ruleset de la
# organización. Este repo no tiene workflows de despliegue: ningún job queda en un runner propio.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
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
assert n >= 4, f"solo {n} jobs"
PY
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "ningún job salta las PR desde forks: el único if de job es el de ci-listo" {
  run python3 -I - "$WF" <<'PY'
import sys, yaml
w = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
on = w.get(True, w.get("on")) or {}
assert "pull_request" in on, f"sin pull_request: {on}"
ifs = {k: j.get("if") for k, j in w["jobs"].items() if "if" in j}
assert ifs == {"ci-listo": "always()"}, ifs
PY
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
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
  run env RESULTADOS='success success success' bash -c "$paso"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run env RESULTADOS='success skipped skipped' bash -c "$paso"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run env RESULTADOS='success failure success' bash -c "$paso"
  [ "$status" -eq 1 ]
  [[ "$output" == *"::error::un job de CI terminó en failure"* ]]
  run env RESULTADOS='cancelled success success' bash -c "$paso"
  [ "$status" -eq 1 ]
  [[ "$output" == *"::error::un job de CI terminó en cancelled"* ]]
}
```

Rojo (antes de tocar `ci.yml`): fallan los 5 tests, por aserción (`RUNNER_CI` y `xeon-ci` en `ci.yml`, la expresión
en vez de `ubuntu-24.04`, `ci-listo` ausente en el test de los `if` y en los dos de «CI listo»):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 --rojo 'o="$(bats tests/ci-sin-xeon.bats 2>&1)"; printf "%s\n" "$o"; test "$(printf "%s\n" "$o" | grep -c "^not ok")" = 5 && test "$(printf "%s\n" "$o" | grep -c "^ok")" = 0 && printf "%s\n" "$o" | grep -qF "no hay job ci-listo"; test $? != 0'`

Implementación (solo esto cambia en `.github/workflows/ci.yml`). Los bloques de abajo llevan 2 espacios de más por la
sangría de la lista markdown: en el archivo, los jobs van a 2 espacios y sus claves a 4.
- `:40-42`. Antes:
  ```
  # Runner de bats, lint y secretos: política de tests/runners-ci.bats (RUNNER_CI=xeon → VM efímera del Xeon;
  # sin la variable, ubuntu-24.04 de GitHub; las PR desde forks y las de dependabot siguen la misma regla: desde el
  # 2-dic el CI del Xeon está apagado y RUNNER_CI no vale xeon en ningún repo).
  ```
  Después:
  ```
  # Runner de bats, lint y secretos: ubuntu-24.04 hospedado fijo, política de tests/runners-ci.bats. El Xeon se
  # apagó (4-dic): ninguna variable ni el actor eligen el runner.
  ```
- `:46-52` (job `bats`). Antes:
  ```
      # Siempre Ubuntu 24.04 (noble), la versión de Contabo: en GitHub `ubuntu-24.04` y en el Xeon una VM noble
      # (el job instala yq v4 él mismo). En 26.04 visudo, sshd -T y openssl cambian y dan falsos
      # fallos.
      runs-on: >-
        ${{ vars.RUNNER_CI == 'xeon'
        && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository)
        && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  Después:
  ```
      # Siempre Ubuntu 24.04 (noble), la versión de Contabo: en 26.04 visudo, sshd -T y openssl cambian y dan
      # falsos fallos.
      runs-on: ubuntu-24.04
  ```
- `:161-166` (job `lint`): se borran las 2 líneas de comentario (`    # Runner: RUNNER_CI=xeon lleva el job…` y
  `    # variable sigue en GitHub. Las PR desde forks…`) y las 4 líneas del `runs-on: >-` quedan `    runs-on: ubuntu-24.04`.
- `:194-198` (job `secretos`): se borra la línea `    # Runner: misma regla que el job lint (RUNNER_CI=xeon → VM
  efímera del Xeon; forks siempre en GitHub).` y las 4 líneas del `runs-on: >-` quedan `    runs-on: ubuntu-24.04`.
- Al final del archivo, después del último paso del job `secretos` (hoy `:221`), una línea en blanco y este bloque,
  literal:
  ```yaml
    # Agregador: el ruleset de la organización exige solo este check. needs lleva TODOS los demás jobs de este
    # workflow (lo prueba tests/ci-sin-xeon.bats).
    ci-listo:
      name: CI listo
      if: always()
      needs: [bats, lint, secretos]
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

Nada más cambia: `env`, `on`, `permissions`, `concurrency`, los pasos y `timeout-minutes` de los tres jobs quedan igual.

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 'bats tests/ci-sin-xeon.bats tests/ci-tests-reales.bats && actionlint && yamllint -s .github && test "$(git diff --name-only -- . | sort | tr "\n" " ")" = ".github/workflows/ci.yml "'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: bats, lint y secretos corren en ubuntu-24.04 hospedado y se suma «CI listo»" "El Xeon se va (directiva del 4-dic): el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs. Quedan en ubuntu-24.04 fijo, que ya era su respaldo y es la versión de Contabo. «CI listo» agrega los tres jobs para que el ruleset de la org exija un solo check. Nada de despliegue ni secretos cambia." >"$m" && git add -- tests/ci-sin-xeon.bats && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/ci-sin-xeon.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 'test "$(git rev-list --count bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD)" = 1 && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/ci-sin-xeon.bats " && test -z "$(git status --porcelain)"'`

> **r2:** esta tarea ya está construida; ver «MODO r2» al final. No ejecutar sus pasos.

## Tarea 2: la política de runners pasa de «RUNNER_CI» a ubuntu-24.04 fijo

Archivo: `tests/runners-ci.bats`.

Rojo (después del commit de la Tarea 1 y antes de tocar el archivo): caen exactamente 2 tests por aserción, `:40` (la
política exige la expresión) y `:64` (exige `xeon-ci` en bats, lint y secretos):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 2 --rojo 'o="$(bats tests/runners-ci.bats 2>&1)"; printf "%s\n" "$o"; test "$(printf "%s\n" "$o" | grep -c "^not ok")" = 2 && printf "%s\n" "$o" | grep -q "^not ok 1 " && printf "%s\n" "$o" | grep -q "^not ok 3 "; test $? != 0'`

Implementación: `:1-68` de `tests/runners-ci.bats` (cabecera, `EXCEPCIONES`, `politica` y los tests 1 a 3) se
reemplazan por exactamente esto:
```bash
#!/usr/bin/env bats
# Política de runners de .github/workflows (4-dic; reemplaza la del 2026-11-16 con el conmutador del Xeon). El Xeon se
# apagó: todo job de CI corre en GitHub hospedado, ubuntu-24.04 fijo (la versión de Contabo: en 26.04 visudo, sshd -T y
# openssl dan falsos fallos), sin expresiones que elijan el runner. Lo único que puede ir en un runner propio es un
# despliegue en una isla literal, [self-hosted, isla-<slug>]; nunca la etiqueta del Xeon ni una isla elegida por expresión.
bats_require_minimum_version 1.5.0
load ayudante

politica() { # <directorio de workflows>
  DIR="$1" python3 - <<'PY'
import glob, os, re, yaml
d = os.environ["DIR"]
archivos = sorted(glob.glob(f"{d}/*.yml") + glob.glob(f"{d}/*.yaml"))
assert archivos, f"sin workflows en {d}"
malos = []
for f in archivos:
    jobs = (yaml.safe_load(open(f)) or {}).get("jobs") or {}
    for nombre, job in jobs.items():
        r = job.get("runs-on")
        clave = f"{os.path.basename(f)}:{nombre}"
        if r == "ubuntu-24.04":
            continue
        # Solo una etiqueta de isla literal: nada de expresiones que elijan el runner propio.
        if isinstance(r, list) and len(r) == 2 and r[0] == "self-hosted" and re.fullmatch(r"isla-[a-z0-9][a-z0-9-]*", str(r[1])):
            continue
        malos.append(f"{clave}: {r!r}")
print("\n".join(malos))
PY
}

@test "todo job de .github/workflows corre en ubuntu-24.04 hospedado o en una isla de despliegue" {
  run politica .github/workflows
  [ "$status" -eq 0 ]
  [ -z "$output" ]
}

@test "la política rechaza ubuntu-latest, el conmutador del Xeon, su etiqueta y una isla dinámica, y deja pasar ubuntu-24.04 y la isla literal" {
  d="$BATS_TEST_TMPDIR/wf"
  mkdir -p "$d"
  cat > "$d/x.yml" <<'YAML'
on: push
jobs:
  fijo:
    runs-on: ubuntu-latest
    steps: [{run: "true"}]
  conmutador:
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    steps: [{run: "true"}]
  xeon:
    runs-on: [self-hosted, xeon-ci]
    steps: [{run: "true"}]
  hospedado:
    runs-on: ubuntu-24.04
    steps: [{run: "true"}]
  isla:
    runs-on: [self-hosted, isla-calify]
    steps: [{run: "true"}]
  dinamica:
    runs-on:
      - self-hosted
      - isla-${{ vars.ISLA }}
    steps: [{run: "true"}]
YAML
  run politica "$d"
  [ "$status" -eq 0 ]
  [ "$(printf '%s\n' "$output" | cut -d: -f1-2)" = "x.yml:fijo
x.yml:conmutador
x.yml:xeon
x.yml:dinamica" ] || { echo "$output"; false; }
}

@test "ci.yml: bats, lint, secretos y ci-listo corren en ubuntu-24.04 (sin excepción)" {
  run python3 -c 'import yaml; j=yaml.safe_load(open(".github/workflows/ci.yml"))["jobs"]; r=[j[k]["runs-on"] for k in ("bats","lint","secretos","ci-listo")]; assert r==["ubuntu-24.04"]*4, r'
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
El test de yq (`:70-89`) no cambia. Del último test (`:91-101`) solo cambia el título, que queda
`@test "ningún runs-on depende del actor (dependabot, github.actor, triggering_actor)" {`; su cuerpo no cambia.

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 2 'o="$(bats tests/runners-ci.bats tests/ci-sin-xeon.bats tests/ci-tests-reales.bats 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^not ok")" = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok")" -ge 15 && ! printf "%s\n" "$o" | grep -q "# skip" && test -z "$(git grep -nE "RUNNER_CI|xeon-ci" -- .github)"'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "tests: la política de runners exige ubuntu-24.04 fijo en vez del conmutador RUNNER_CI" "Sin el Xeon, runners-ci.bats exigía la expresión de RUNNER_CI y la etiqueta xeon-ci en bats, lint y secretos. Ahora todo job va en ubuntu-24.04 o, si es un despliegue, en [self-hosted, isla-<slug>], y la política rechaza ubuntu-latest, el conmutador y la etiqueta del Xeon." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/runners-ci.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 2 'test "$(git rev-list --count bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD)" = 2 && test "$(git diff --name-only HEAD~1 HEAD)" = "tests/runners-ci.bats" && test "$(git diff --name-only bec4ed05e5eff6b393899af3b766e1c2b940afb7 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/ci-sin-xeon.bats tests/runners-ci.bats " && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO principal, no el constructor)

De a una y en orden, cada `<cmd>` envuelto así, sin Docker:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v bats && command -v yamllint && command -v yq && python3 -I -c "import yaml" && test -x "$HOME/bin/carga-segura"`
2. `actionlint && yamllint -s .` (con shellcheck: la base sale 0 así).
3. `~/bin/carga-segura sin-xeon-infra-bats -- bats tests/runners-ci.bats tests/ci-sin-xeon.bats tests/ci-tests-reales.bats` (los tests que leen `ci.yml`; la suite completa, `make test`, tarda ~40 min y usa `docker compose`: corre en GitHub).
4. `~/bin/carga-segura sin-xeon-infra-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sin-xeon-infra-upd -- universal-pattern-detector --with-semgrep .` (obligatorio por el flujo; en este repo analiza 0 archivos porque no hay `.php/.ts/.js/.py` fuera de `tests/`: no es evidencia sobre `ci.yml` ni los `.bats`)
6. `gitleaks git --redact --config .gitleaks.toml --log-opts="bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD" .`
7. `git merge-base --is-ancestor bec4ed05e5eff6b393899af3b766e1c2b940afb7 HEAD && test "$(git rev-list --count bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD)" = 2 && test "$(git diff --name-only bec4ed05e5eff6b393899af3b766e1c2b940afb7 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/ci-sin-xeon.bats tests/runners-ci.bats " && test -z "$(git status --porcelain)" && test "$(git log --format=%B bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO con el PR #94 ya abierto. Es la prueba de ejecución
real (`make test` completo con TESTS_REALES, lint y gitleaks, y «CI listo», en ubuntu-24.04). Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/infra-contabo --intervalo 120'`

(Ruta absoluta dentro del comando: `verificar.sh` lo corre con `bash -c` y `S` no llega.) Como `ci-github.sh` da verde
con cualquier conjunto de checks verdes, una segunda línea exige que el check «CI listo» exista en la cabeza del PR y
esté en `pass` (y que la cabeza del PR sea el HEAD local):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; test "$(gh pr view bugfix/ci-sin-xeon -R Hefesto-spa/infra-contabo --json headRefOid --jq .headRefOid)" = "$(git rev-parse HEAD)" && gh pr checks bugfix/ci-sin-xeon -R Hefesto-spa/infra-contabo --json name,bucket,workflow | jq -e "[.[] | select(.name == \"CI listo\")] | length == 1 and all(.bucket == \"pass\")"'`

## Ensayo (6-dic, arquitecto, sobre la base bec4ed05, worktree desechable ya retirado)

Se aplicó el plan literal en `~/ai-worktrees/_ensayo-ic-sin-xeon` (detached en la base):
- Tarea 1 Rojo: 5 `not ok`, 0 `ok`, y aparece «no hay job ci-listo» → el comando sale 1 (rojo válido). Las causas son
  aserciones (`RUNNER_CI` en `ci.yml:40-198`, la expresión en vez de `ubuntu-24.04`, `ifs == {}`, `ci-listo`
  ausente; el 5.º cae por `KeyError: 'ci-listo'` al extraer el `run`, la misma causa).
- Tarea 1 implementación + Verde: 10/10 `ok` (ci-sin-xeon + ci-tests-reales), `actionlint` y `yamllint -s .github`
  salen 0. Commit literal y Alcance: 0.
- Tarea 2 Rojo: `not ok 1` y `not ok 3`, exactamente 2 → sale 1. Implementación + Verde: 15/15 `ok`, sin
  `RUNNER_CI`/`xeon-ci` en `.github`. Commit literal y Alcance: 0.
- Verificación final local 1-7: precondición 0; `actionlint && yamllint -s .` 0; bats por `carga-segura` 0;
  red-team-fuzzer 0 ALTO / 0 MEDIO; universal-pattern-detector 0 hallazgos; gitleaks «no leaks found»; ascendencia,
  alcance y sin atribución 0.
- No se ensayó el remoto (necesita push y PR).

## MODO r2 (manda sobre las secciones «Tarea» de arriba)

Las tareas ya están implementadas y commiteadas en `bugfix/ci-sin-xeon` (`1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4`); el PR #94 (a `main`) ya existe.
Las secciones «Tarea» son **referencia** de lo construido: en r2 **no** se ejecutan su «Test primero», su «Rojo», su
implementación ni su «Commit».

0. ARQUITECTO, antes de nada: `git -C /home/cesar/ai-worktrees/infra-contabo-sin-xeon switch bugfix/ci-sin-xeon && test "$(git -C /home/cesar/ai-worktrees/infra-contabo-sin-xeon rev-parse HEAD)" = 1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4`; si falla, PARA. Durante `sellar` el worktree queda en
   detached sobre la base a propósito, porque `sellar` fija como base el HEAD; vuelve a la rama al terminar.
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 'test "$(git branch --show-current)" = bugfix/ci-sin-xeon && test "$(git rev-parse HEAD)" = 1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4 && test -z "$(git status --porcelain)"'` (si no sale 0, `bloqueo.md` y PARA)
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 'bats tests/ci-sin-xeon.bats tests/ci-tests-reales.bats && actionlint && yamllint -s .github'`
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 'test "$(git rev-list --count bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD~1)" = 1 && test "$(git diff --name-only bec4ed05e5eff6b393899af3b766e1c2b940afb7 HEAD~1 | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/ci-sin-xeon.bats " && test -z "$(git status --porcelain)"'`
4. el **Verde** de la Tarea 2, tal cual (sección «Tarea 2»)
5. el **Alcance** de la Tarea 2, tal cual

Después, las finales locales de «Verificación final» en orden. Las finales con `carga-segura` (pueden esperar cola más de una hora) y el remoto los corre el ARQUITECTO en segundo
plano (`run_in_background`), nunca en un Bash con tiempo límite. **No se empuja nada**: el PR ya existe y su cabeza es
`1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4`. Si la cabeza del PR no coincide con HEAD, PARA y se reporta al coordinador (no se abre otro PR).

Revisión (ARQUITECTO, después de las finales y del remoto): `bash ~/Dev/reports/personal/herramientas/revisar-copilot2.sh /home/cesar/ai-worktrees/infra-contabo-sin-xeon sin-xeon-r2`.
Llama a Copilot cuenta 2 directo, con el plan y `verificacion.txt` como rutas extra, y escribe
`revision-copilot2-N.md` en el directorio de estado del slug. Se aprueba si la última línea es `VEREDICTO: APROBADO`.
Con `VEREDICTO: CAMBIOS`, se corrige en un slug nuevo (r3) con plan propio; aquí no se edita nada.


El Rojo no se puede reproducir sobre código ya cambiado. Su evidencia está en
`.superpowers/minimax/sin-xeon/verificacion.txt` (`tarea=1 rojo=1 exit=1` y `tarea=2 rojo=1 exit=1`), que es de solo lectura: no se edita, no se borra y no
se copia. La compuerta de entrega no exige rojo, solo el último verde de cada comando y de cada tarea. El bloque
abierto del slug `sin-xeon` es la razón de este r2 y se deja tal cual.

## Respuesta a la crítica del r2 (6-dic)

1. Slug equivocado: **corregido** (todas las llamadas usan `sin-xeon-r2`).
2. HEAD detached: **falso positivo de momento**. El crítico corrió mientras el sellado tenía el worktree en `bec4ed05`,
   para fijar la base. Al terminar volvió a `bugfix/ci-sin-xeon` (`1a7e9b3`). La sección «Retomar» lo comprueba antes
   de empezar.
3. `ci-sin-xeon.bats` contra la política de islas: hoy infra-contabo no tiene ningún workflow de despliegue
   self-hosted. El día que se agregue uno, ese PR ajusta `ci-sin-xeon.bats`. Queda en «Fuera de alcance».
4. Skips contados como verdes: **incorporada**. El Verde de la Tarea 2 exige además que no haya ningún `# skip`. En la
   ronda anterior hubo 15 `ok` y 0 skip.
5. Timeouts: **incorporada** en «MODO r2».
6. `verificacion.txt` viejo: **incorporada** en «MODO r2».

## Respuesta a la crítica, ronda 3 (6-dic)

Reestructurado como «MODO r2». Las tareas son referencia y no se re-ejecutan. El Verde y el Alcance tienen su forma r2
(sin `git diff` del árbol ni `HEAD~1` de la ronda 1). Hay un paso 0 del arquitecto para volver a la rama, el SHA completo
en la comprobación, los roles reales (autor sonnet, revisión con copilot2.sh) y el PR existente sin abrir otro. El
remoto lo corre el arquitecto en segundo plano. Se corrigieron la ruta de la crítica de Codex y la evidencia de rojo citada.

## Respuesta a la crítica, ronda 4 (6-dic)

Corregidos: las referencias a «Retomar» (ahora «MODO r2»); las menciones a MiniMax como constructor; la revisión con
comando, salida y criterio; las finales lentas en segundo plano; el paso 0 que comprueba el SHA; y que no se empuja
nada. `universal-pattern-detector` queda anotado como no evidencia para YAML y bats. Se quitó el texto de arcop.

## Respuesta a la crítica de otra casa, ronda 4 (Copilot 2, 9-dic; `critica-otra-casa.md`)

1. `if` a nivel de paso en PR de forks: no aplica. `Hefesto-spa/infra-contabo` es **privado y con `allow_forking: false`**
   (API, 9-dic), así que no existen PR desde forks. El único `if` de paso de `ci.yml` (`:135`,
   `runner.environment == 'github-hosted'`) no depende del origen del PR. Endurecer el test para `if` de paso queda como
   deuda en «Fuera de alcance»: es código ya construido y r2 no reconstruye.
2. Regex de `isla-<slug>` más laxa que `roles/islas` (`^[a-z][a-z0-9]{2,19}$`): es cierto, pero hoy no hay ningún job
   de despliegue self-hosted en este repo, así que no hay nada que la regex deje pasar. Alinearla queda como deuda en
   «Fuera de alcance», para el PR que agregue el primer despliegue.

## Respuesta a la crítica de otra casa, ronda 5 (Copilot 2, 9-dic)

1. Reglas contra pasos de r2: **corregido**. Las prohibiciones eran del constructor; en r2 el arquitecto usa `gh`, `carga-segura` y `git switch` solo en los pasos donde el plan los pide.
2. `all(.bucket == "pass")`: **falso positivo**. El `jq` aplica `all` al arreglo ya filtrado por `select(.name == "CI listo")`, no a todos los checks del PR.

## Fuera de alcance

- Deuda (crítica de Copilot 2, 9-dic): que `ci-sin-xeon.bats` revise también los `if` de paso, y alinear la regex `isla-…` de `runners-ci.bats` con `^[a-z][a-z0-9]{2,19}$` de `roles/islas`.

- Un workflow de despliegue self-hosted (isla de Contabo) en este repo: hoy no existe; el PR que lo agregue ajusta `tests/ci-sin-xeon.bats` a la política de islas.

- Todo lo de despliegue y producción: roles (incluido el runner de las islas, `roles/islas/**`), playbooks,
  inventario, `group_vars`, `wireguard/`, scripts, `*.sops.yaml` y cualquier secreto.
- Los pasos, `env`, `on`, `permissions`, `concurrency` y `timeout-minutes` de `ci.yml`; el comentario de yq (`:31-32`) y el
  paso «Preparar imágenes…».
- El test de yq de `runners-ci.bats` y el cuerpo del test del actor.
- Docs, README, RELEASE-NOTES, CHANGELOG y `docs/**`.
- El `Makefile` (incluido `instalar-chequeo-xeon`).
- El ruleset de la org (lo pone Brain) y cualquier otra cosa.

PLAN_LISTO
