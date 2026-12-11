# Plan: sin-xeon (patron-oportuno): el CI corre en GitHub hospedado y agrega el check «CI listo»

- Entidad: **Hefesto** (org `Hefesto-spa`), repo `Hefesto-spa/patron-oportuno`.
- Rama `ci/sin-xeon`, worktree `/home/cesar/ai-worktrees/patron-oportuno-sin-xeon`.
- Base de sellado `cae5b859a5d1fb19dcc2a0e637e632f9b1b70bf3` (`origin/develop`, 4-dic). El PR va a `develop`.
- Orden: directiva de Brain (4-dic). El Xeon se va: todo job de CI pasa a GitHub hospedado, y el workflow de CI
  agrega «CI listo», el único check que el ruleset de la organización va a exigir.
- Python de las pruebas: `PY=/home/cesar/Dev/personal/patron-oportuno/.venv/bin/python` (pytest y ruff del lock),
  siempre con `PYTHONPATH=src`, para que importe el `src/` de este worktree y no el del checkout principal.

## Crítica del plan: sin crítica (Codex sin cuota)

`codex exec -s read-only` salió con rc=1 el 4-dic: «You've hit your usage limit… try again at 3:49 PM». La salida
literal está en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`. Por orden del coordinador no se usa otro
crítico (gemini, agy y otro Claude están prohibidos), y el plan se sella con `ARQ_CRITICA_PLAN=0`. El ensayo completo
(Rojo, Verde, commits, Alcance y la verificación final local) se corrió en un worktree desechable sobre la base y salió
como se espera en cada paso.

## Datos de cliente: no

## Diagnóstico (base cae5b859)

Inventario de `.github/workflows/*` (el repo tiene un solo workflow, `ci.yml`):

| archivo:línea | contenido | clase |
|---|---|---|
| `.github/workflows/ci.yml:12` | `runs-on: ${{ vars.RUNNER_CI == 'xeon' && (…) && fromJSON('["self-hosted","xeon-ci"]') \|\| 'ubuntu-24.04' }}` (job `tests`) | CI |

- Líneas de CI: **1**. Líneas de despliegue: **0** (no hay `desplegar.yml`, `migrar.yml` ni runners `isla-*`).
- Workflows de CI en `pull_request` que «CI listo» no cubre: **ninguno** (`ci.yml` es el único workflow).
  Ojo: `ci.yml:3-4` corre en todo `push` y en todo `pull_request`, así que «CI listo» aparece en los dos eventos.
- `ci.yml` tiene un solo job, `tests` (Ruff y pytest).
- Fuera de los workflows, nada **exige** el Xeon:
  - `tests/test_ci.py:1` solo lo **menciona** en el docstring («self-hosted xeon-ci»). Sus aserciones (sin
    `--global`, identidad de git por entorno, `pip install` con hashes, exactamente 2 `pip install`, permisos y
    `PO_FACTOR_TIEMPO`) siguen valiendo con el job nuevo, que no instala nada;
  - no hay `tools/security/*`, `.github/actionlint.yaml`, `Makefile` ni hooks versionados que nombren el Xeon.

  Por eso no hay Tarea 2.
- **El venv del CI no tiene PyYAML.** Se instala solo `requirements-ci.txt` con `--require-hashes --no-deps`, y
  PyYAML no está en el lock (lo fija `tests/test_lock_ci.py`). Agregarlo exigiría regenerar el lock con red
  (`scripts/actualizar_lock.sh`). Por eso el test lee `ci.yml` por texto, con la sangría de dos espacios con la que
  está escrito. Si la estructura cambia, el test cae: no falla en falso verde.
- `.superpowers/` está versionado en este repo (planes anteriores). El plan de este carril no se commitea: los
  chequeos de árbol limpio excluyen `.superpowers`, y el de la verificación final exige que el rango no lo toque.
- `.pytest_cache` no está en `.gitignore`: pytest corre siempre con `-p no:cacheprovider`.
- `actionlint` (con shellcheck) sale 0 en la base: la verificación usa `actionlint` completo.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es configuración de CI y un archivo de prueba.

## Restricciones del constructor

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido:
  - Docker, red (`git fetch`/`pull`), push, PR, tags y merge;
  - `git stash`, `reset`, `rebase`, `checkout` de rama y `commit --amend`;
  - `pkill`, `CARGA_MAX_*`, `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `--no-verify` o cualquier otra forma de saltar
    hooks, y `core.hooksPath`;
  - `pip install`, `uv`, regenerar el lock, `composer install`/`update`, `npm install`/`ci` y `carga-segura`;
  - editar la skill o leer archivos de entorno.
- Solo se tocan estos archivos:
  - `.github/workflows/ci.yml`;
  - `tests/test_ci_sin_xeon.py` (nuevo).
- Mensajes de commit en español, con el porqué y sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
- pytest corre sobre archivos concretos, nunca la suite entera (la suite completa la corre el arquitecto y GitHub).

## Tarea 1: el CI corre en ubuntu-24.04 hospedado y agrega «CI listo»

Archivos: `tests/test_ci_sin_xeon.py` (nuevo) y `.github/workflows/ci.yml`.

Test primero, `tests/test_ci_sin_xeon.py`, con exactamente este contenido:
```python
"""El Xeon se apagó (4-dic): todo el CI corre en GitHub hospedado, en ubuntu-24.04 fijo.

Este repo no tiene workflows de despliegue, así que ningún workflow puede pedir un runner propio. «CI listo» es el
único check que exige el ruleset de la organización: espera a todos los demás jobs de ci.yml y falla si alguno no
terminó en success ni skipped. El venv del CI solo trae requirements-ci.txt (sin PyYAML), así que ci.yml se lee por
texto, con la sangría de dos espacios con la que está escrito.
"""

import os
import re
import subprocess
from pathlib import Path

import pytest

WORKFLOWS = Path(__file__).resolve().parents[1] / ".github" / "workflows"
CI = WORKFLOWS / "ci.yml"


def _jobs() -> dict[str, list[str]]:
    """Las líneas de cada job de ci.yml, sin su cabecera `  nombre:`."""
    jobs: dict[str, list[str]] = {}
    actual = None
    en_jobs = False
    for linea in CI.read_text(encoding="utf-8").splitlines():
        if re.match(r"^\S", linea):
            en_jobs = linea.rstrip() == "jobs:"
            actual = None
            continue
        cabecera = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", linea) if en_jobs else None
        if cabecera:
            actual = cabecera.group(1)
            jobs[actual] = []
        elif actual is not None:
            jobs[actual].append(linea)
    return jobs


def _clave(lineas: list[str], clave: str) -> str | None:
    """El valor de `    clave: valor` en el primer nivel del job."""
    for linea in lineas:
        encontrada = re.match(rf"^    {re.escape(clave)}:\s*(.*?)\s*$", linea)
        if encontrada:
            return encontrada.group(1)
    return None


def _ci_listo() -> list[str]:
    jobs = _jobs()
    assert "ci-listo" in jobs, "ci.yml no tiene el job ci-listo"
    return jobs["ci-listo"]


def test_ningun_workflow_nombra_runner_ci_xeon_ci_ni_self_hosted():
    archivos = sorted(WORKFLOWS.glob("*.yml")) + sorted(WORKFLOWS.glob("*.yaml"))
    assert archivos
    for archivo in archivos:
        texto = archivo.read_text(encoding="utf-8")
        for prohibido in ("RUNNER_CI", "xeon-ci", "self-hosted"):
            assert prohibido not in texto, f"{archivo.name} nombra {prohibido}"


def test_todo_job_de_ci_corre_en_ubuntu_24_04_hospedado():
    jobs = _jobs()
    assert jobs
    for nombre, lineas in jobs.items():
        assert _clave(lineas, "runs-on") == "ubuntu-24.04", f"job {nombre}"


def test_ci_listo_espera_exactamente_a_todos_los_demas_jobs_siempre():
    listo = _ci_listo()
    demas = set(_jobs()) - {"ci-listo"}
    needs = _clave(listo, "needs") or ""
    assert needs.startswith("[") and needs.endswith("]"), needs
    assert demas
    assert {n.strip() for n in needs[1:-1].split(",") if n.strip()} == demas
    assert _clave(listo, "name") == "CI listo"
    assert _clave(listo, "if") == "always()"
    assert _clave(listo, "permissions") == "{}"
    assert _clave(listo, "timeout-minutes") == "5"


def _run_de_ci_listo() -> str:
    lineas = _ci_listo()
    assert "          RESULTADOS: ${{ join(needs.*.result, ' ') }}" in lineas
    inicio = [n for n, linea in enumerate(lineas) if linea.strip() == "run: |"]
    assert len(inicio) == 1, "ci-listo debe tener un solo paso run"
    sangria = len(lineas[inicio[0]]) - len(lineas[inicio[0]].lstrip()) + 2
    cuerpo = []
    for linea in lineas[inicio[0] + 1:]:
        if linea.strip() and len(linea) - len(linea.lstrip()) < sangria:
            break
        cuerpo.append(linea[sangria:])
    return "\n".join(cuerpo) + "\n"


@pytest.mark.parametrize(
    ("resultados", "esperado"),
    [
        ("success success", 0),
        ("success skipped", 0),
        ("skipped skipped", 0),
        ("success failure", 1),
        ("cancelled success", 1),
    ],
)
def test_el_paso_de_ci_listo_pasa_o_falla_segun_los_resultados(resultados, esperado):
    proceso = subprocess.run(
        ["bash", "--noprofile", "--norc", "-eo", "pipefail", "-c", _run_de_ci_listo()],
        env={"RESULTADOS": resultados, "PATH": os.environ.get("PATH", "/usr/bin:/bin")},
        capture_output=True,
        text=True,
        check=False,
    )
    assert proceso.returncode == esperado, f"RESULTADOS={resultados}: {proceso.stdout}{proceso.stderr}"
```

Rojo (antes de tocar `ci.yml`; fallan los 8 casos por aserción, ninguno pasa):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(PYTHONPATH=src /home/cesar/Dev/personal/patron-oportuno/.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_ci_sin_xeon.py 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "^8 failed in " && ! printf "%s\n" "$o" | grep -qE "[0-9]+ passed" && printf "%s\n" "$o" | grep -qF "AssertionError: ci.yml no tiene el job ci-listo"; test $? != 0'`

Implementación en `.github/workflows/ci.yml` (los bloques van sin sangría extra: es el texto literal del archivo).

1. Se reemplaza la línea `:12`. Antes:
```yaml
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
```
Después:
```yaml
    runs-on: ubuntu-24.04
```
2. Al final del archivo, después del `env` del paso `Tests` (`:29-34`), van una línea en blanco y este job, tal cual:
```yaml
  ci-listo:
    name: CI listo
    if: always()
    needs: [tests]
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
3. Nada más cambia: `on`, `permissions`, `concurrency` y los pasos de `tests` quedan iguales.

Verde (código 0): el test nuevo, `tests/test_ci.py` y `tests/test_lock_ci.py` (29 casos), Ruff y actionlint.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(PYTHONPATH=src /home/cesar/Dev/personal/patron-oportuno/.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_ci_sin_xeon.py tests/test_ci.py tests/test_lock_ci.py 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && printf "%s\n" "$o" | grep -qE "^29 passed in " && /home/cesar/Dev/personal/patron-oportuno/.venv/bin/ruff check src tests scripts && actionlint && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y agrega el check CI listo" "El Xeon se apagó: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs. Queda ubuntu-24.04 fijo, no ubuntu-latest, para que la imagen no cambie sola. CI listo espera a todos los demás jobs de ci.yml y es el único check que va a exigir el ruleset de la organización." >"$m" && git add -- tests/test_ci_sin_xeon.py && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/test_ci_sin_xeon.py; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (1 commit, 2 archivos, árbol limpio):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count cae5b859a5d1fb19dcc2a0e637e632f9b1b70bf3..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y agrega el check CI listo" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/test_ci_sin_xeon.py " && test -z "$(git status --porcelain -- . ":!.superpowers")"'`

## Verificación final (la corre el arquitecto principal; nada usa Docker)

Cada `<cmd>`, de a uno y en orden:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0.
1. Precondición (si falla es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x "$HOME/bin/carga-segura" && test -x /home/cesar/Dev/personal/patron-oportuno/.venv/bin/python`
2. `actionlint && /home/cesar/Dev/personal/patron-oportuno/.venv/bin/ruff check src tests scripts`
3. `~/bin/carga-segura po-sinxeon-suite -- env PYTHONPATH=src PO_FACTOR_TIEMPO=3 GIT_AUTHOR_NAME=ci GIT_AUTHOR_EMAIL=ci@localhost GIT_COMMITTER_NAME=ci GIT_COMMITTER_EMAIL=ci@localhost /home/cesar/Dev/personal/patron-oportuno/.venv/bin/python -m pytest -q -p no:cacheprovider` (en el ensayo: 978 pasan)
4. `~/bin/carga-segura po-sinxeon-rtf -- red-team-fuzzer .`, y aparte, `~/bin/carga-segura po-sinxeon-upd -- universal-pattern-detector --with-semgrep .`
5. `gitleaks git --redact --log-opts="cae5b859a5d1fb19dcc2a0e637e632f9b1b70bf3..HEAD" .`
6. `git merge-base --is-ancestor cae5b859a5d1fb19dcc2a0e637e632f9b1b70bf3 HEAD && test "$(git rev-list --count cae5b859a5d1fb19dcc2a0e637e632f9b1b70bf3..HEAD)" = 1 && test -z "$(git diff --name-only cae5b859a5d1fb19dcc2a0e637e632f9b1b70bf3..HEAD -- .superpowers)" && test -z "$(git status --porcelain -- . ":!.superpowers")" && test "$(git log --format=%B cae5b859a5d1fb19dcc2a0e637e632f9b1b70bf3..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, tras empujar `ci/sin-xeon` y abrir el PR a `develop`:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/patron-oportuno'`

## Fuera de alcance

- Despliegue: el repo no tiene workflows de despliegue (`tests/test_cd_deploy.py` y `tests/test_install_cd.py` no
  nombran el Xeon).
- Docs, README, CHANGELOG y el docstring de `tests/test_ci.py`.
- Agregar PyYAML al lock.
- `.superpowers/` (incluido el plan viejo `ci-sin-xeon`).
- El ruleset de la organización, que lo configura Brain.
- Cualquier otra cosa.

PLAN_LISTO
