# Plan: sin-xeon (ytm-curator-d): el CI pasa a ubuntu-24.04 hospedado y se agrega «CI listo»

**Zona NO sensible por decisión de César (6-dic): los workflows de CI no son zona sensible.** Construye MiniMax. El
alcance queda limitado al runner del job de CI de `ci.yml`, a «CI listo», a su test de política y a la dependencia
de desarrollo que ese test necesita: nada de despliegue, código de `ytm_curator/`, Docker, secretos ni credenciales.

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/ytm-curator-d` (en el checkout
`/home/cesar/Dev/personal/ytm-curator-d` el remoto se llama `hefesto`, no `origin`). Carril «CI fuera del Xeon»
(directiva de Brain, 4-dic). El repo tiene `develop`: rama `bugfix/ci-sin-xeon` desde `hefesto/develop`, worktree
`/home/cesar/ai-worktrees/ytm-curator-d-sin-xeon`. Base de sellado `d4196ee6126a9d26b782fd08336ff3cc84f26744`. El PR va a `develop`. (`main` = `develop` +
el merge #2; `.github/` es idéntico en ambas.)

Roles: constructor **MiniMax** (`minimax-construye.sh`); revisor **MiniMax meticuloso** (`ARQUITECTO_CADENA=minimax`).

Entorno preparado por el arquitecto: `.venv/` (ignorado por git) con Python 3.12.15 (la versión del CI), creado con
`uv` desde `requirements.txt` + `requirements-dev.txt` + `PyYAML==6.0.4`. El `.venv` del checkout principal está roto
(apunta a un `python3.12` que ya no existe en `/usr/bin`). Con él la base sale verde: ruff «All checks passed», mypy
«no issues found in 18 source files», pytest 84 passed. El constructor no instala nada.

Nota del árbol: en este repo `.superpowers/` está versionado en parte (`.superpowers/minimax/nucleo/`), así que la
carpeta de este plan (`.superpowers/minimax/sin-xeon/`) aparece como no seguida. Ningún commit la incluye, y los
chequeos de árbol limpio la excluyen con `":(exclude).superpowers/minimax/sin-xeon"`.

## Crítica del plan: sin crítica

Codex no tiene cuota hasta el 10-dic, y gemini y agy están prohibidos en este carril: se sella con
`ARQ_CRITICA_PLAN=0`. Se compensa con un **ensayo completo** antes de sellar (ver «Ensayo»).

## Datos de cliente: no

## Diagnóstico (hefesto/develop d4196ee6)

El Xeon se va: el único job de CI que depende de `RUNNER_CI` pasa a GitHub hospedado, `ubuntu-24.04` fijo (ya era su
respaldo). Brain va a exigir solo el check «CI listo» en el ruleset de la org.

Clasificación de cada línea de `.github/workflows/*` con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on` (hay un solo
workflow, `ci.yml`):

| archivo:línea | contenido | clase |
|---|---|---|
| `ci.yml:17-18` | «Runner: las VMs efímeras del Xeon solo si RUNNER_CI=xeon; si no, el runner de GitHub. Una PR desde un fork no corre contra el runner propio.» | COMENTARIO |
| `ci.yml:22` | `runs-on: ${{ (vars.RUNNER_CI == 'xeon' \|\| github.actor == 'dependabot[bot]') && (…forks…) && fromJSON('["self-hosted","xeon-ci"]') \|\| 'ubuntu-24.04' }}` (job `suite`) | CI |

Total: 1 línea `runs-on` de CI y 0 de despliegue (no hay workflows de despliegue).

Fuera de los workflows no hay nada que imponga o pruebe la política del Xeon: ningún test, `tools/security/check-*`,
`.github/actionlint.yaml`, `Makefile` ni hook nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` (búsqueda en todo el
árbol). Por eso no hay Tarea 2. `README.md` y `docs/` no lo nombran.

Workflows de CI en `pull_request` que «CI listo» no cubre: **ninguno** (`ci.yml` es el único workflow).

Otros datos:
- El test nuevo usa PyYAML, que **no** está en `requirements*.txt` ni llega por dependencia transitiva: sin él, el
  `pytest` del CI caería con `ModuleNotFoundError`. Se suma `PyYAML==6.0.4` (la última publicada, comprobada con
  `uv pip compile`) a `requirements-dev.txt`, que el CI ya instala (`ci.yml:31-34`).
- PyYAML lee la clave `on:` como `True`; el test no la usa.
- ruff (`line-length = 100`) revisa `tests/`; mypy `--strict` solo `ytm_curator/`.
- El paso «compose» de `ci.yml:43-49` usa Docker solo si existe: no cambia.
- `actionlint` (con shellcheck) sale 0 en la base.
- El checkout principal tiene un marcador de `sesion` del 11-nov (rama `main`, «ronda 4 de corrección…») y cambios sin
  commitear en `.superpowers/minimax/nucleo/`: no se tocan; este carril trabaja solo en su worktree.

## Patrones de diseño (Refactoring Guru)

No amerita: es configuración de CI y un job agregador nativo de GitHub Actions (`needs` + `if: always()`).

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión de César (6-dic: los workflows de
  CI no son zona sensible).
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`, `pip`/`uv` install), push, PR, tags, merge, `git stash`, `reset`,
  `rebase`, `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`,
  `--no-verify` o saltar hooks, `core.hooksPath`, `composer install|update`, `npm install|ci`, `carga-segura`, leer
  `.env`, `credentials/` o `state/`.
- No editar la skill `minimax-con-arquitecto-claude` ni nada fuera del worktree. No tocar `.venv/`.
- Solo se tocan `.github/workflows/ci.yml`, `requirements-dev.txt` y `tests/test_ci_sin_xeon.py` (nuevo). Ningún otro
  archivo; ninguna aserción existente se borra ni se debilita. Nada de `.superpowers/` entra a un commit.
- Mensajes de commit en español, con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: el job suite pasa a ubuntu-24.04 hospedado y se suma «CI listo»

Archivos: `tests/test_ci_sin_xeon.py` (nuevo), `.github/workflows/ci.yml` y `requirements-dev.txt`.

Test primero, `tests/test_ci_sin_xeon.py`, con exactamente este contenido:
```python
"""CI fuera del Xeon (6-dic): el Xeon se apaga y el CI corre siempre en GitHub hospedado,
ubuntu-24.04 fijo. «CI listo» agrega todos los jobs de ci.yml: es el único check que exige
el ruleset de la organización. Este repo no tiene workflows de despliegue: ningún job queda
en un runner propio."""

from __future__ import annotations

import os
import subprocess
from pathlib import Path
from typing import Any

import pytest
import yaml

WORKFLOWS = Path(__file__).resolve().parent.parent / ".github" / "workflows"
CI = WORKFLOWS / "ci.yml"


def _workflows() -> list[Path]:
    return sorted([*WORKFLOWS.glob("*.yml"), *WORKFLOWS.glob("*.yaml")])


def _jobs(archivo: Path = CI) -> dict[str, Any]:
    jobs: dict[str, Any] = (yaml.safe_load(archivo.read_text(encoding="utf-8")) or {})["jobs"]
    return jobs


def _ci_listo() -> dict[str, Any]:
    jobs = _jobs()
    assert "ci-listo" in jobs, f"no hay job ci-listo: {list(jobs)}"
    listo: dict[str, Any] = jobs["ci-listo"]
    return listo


def _correr_paso(resultados: str) -> subprocess.CompletedProcess[str]:
    paso = _ci_listo()["steps"][0]["run"]
    return subprocess.run(
        ["bash", "-c", paso],
        env={**os.environ, "RESULTADOS": resultados},
        capture_output=True,
        text=True,
        check=False,
    )


def test_ningun_workflow_nombra_runner_ci_xeon_ni_self_hosted() -> None:
    assert _workflows()
    for archivo in _workflows():
        texto = archivo.read_text(encoding="utf-8")
        for prohibido in ("RUNNER_CI", "xeon-ci", "self-hosted"):
            assert prohibido not in texto, f"{archivo.name}: {prohibido}"


def test_todo_job_corre_en_ubuntu_24_04_hospedado() -> None:
    n = 0
    for archivo in _workflows():
        for nombre, job in _jobs(archivo).items():
            assert job.get("runs-on") == "ubuntu-24.04", f"{archivo.name}:{nombre}"
            n += 1
    assert n >= 2, f"solo {n} jobs"


def test_ningun_job_salta_las_pr_desde_forks() -> None:
    ifs = {nombre: job["if"] for nombre, job in _jobs().items() if "if" in job}
    assert ifs == {"ci-listo": "always()"}, ifs


def test_ci_listo_corre_siempre_y_espera_a_todos_los_demas_jobs() -> None:
    listo = _ci_listo()
    assert listo.get("name") == "CI listo"
    assert listo.get("if") == "always()"
    assert listo.get("runs-on") == "ubuntu-24.04"
    assert listo.get("timeout-minutes") == 5
    assert listo.get("permissions") == {}
    needs = listo.get("needs")
    needs = [needs] if isinstance(needs, str) else list(needs or [])
    otros = [nombre for nombre in _jobs() if nombre != "ci-listo"]
    assert sorted(needs) == sorted(otros), f"needs={needs} demás={otros}"
    assert len(listo["steps"]) == 1
    assert listo["steps"][0].get("env") == {"RESULTADOS": "${{ join(needs.*.result, ' ') }}"}


@pytest.mark.parametrize("resultados", ["success", "skipped", "success skipped"])
def test_el_paso_de_ci_listo_pasa_con_success_y_skipped(resultados: str) -> None:
    r = _correr_paso(resultados)
    assert r.returncode == 0, r.stdout + r.stderr


@pytest.mark.parametrize(
    ("resultados", "malo"), [("failure", "failure"), ("success cancelled", "cancelled")]
)
def test_el_paso_de_ci_listo_falla_con_failure_o_cancelled(resultados: str, malo: str) -> None:
    r = _correr_paso(resultados)
    assert r.returncode == 1
    assert f"::error::un job de CI terminó en {malo}" in r.stdout
```

Rojo (antes de tocar `ci.yml`): fallan los 9 casos por aserción (`RUNNER_CI` en `ci.yml`, la expresión en vez de
`ubuntu-24.04`, `ifs == {}`, y «AssertionError: no hay job ci-listo» en los 6 que necesitan el job), sin ningún
`passed` ni error de importación:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_ci_sin_xeon.py 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "^9 failed in " && test "$(printf "%s\n" "$o" | grep -c "^E  *AssertionError: no hay job ci-listo")" = 6 && ! printf "%s\n" "$o" | grep -qE "passed|ModuleNotFoundError|ImportError|KeyError"; test $? != 0'`

Implementación (los bloques llevan 2 espacios de más por la sangría de la lista markdown: en el archivo los jobs van a
2 espacios y sus claves a 4):
- `.github/workflows/ci.yml:17-18`. Antes:
  ```
  # Runner: las VMs efímeras del Xeon solo si RUNNER_CI=xeon; si no, el runner
  # de GitHub. Una PR desde un fork no corre contra el runner propio.
  ```
  Después:
  ```
  # Runner: GitHub hospedado, ubuntu-24.04 fijo. El Xeon se apagó (6-dic):
  # ninguna variable ni el actor eligen el runner.
  ```
- `.github/workflows/ci.yml:22` (job `suite`). Antes:
  ```
      runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  Después:
  ```
      runs-on: ubuntu-24.04
  ```
- Al final de `.github/workflows/ci.yml`, después del último paso del job `suite` (hoy `:49`), una línea en blanco y
  este bloque, literal:
  ```yaml
    # Agregador: el ruleset de la organización exige solo este check. needs lleva
    # TODOS los demás jobs de este workflow (lo prueba tests/test_ci_sin_xeon.py).
    ci-listo:
      name: CI listo
      if: always()
      needs: [suite]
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
- `requirements-dev.txt`: se agrega al final la línea `PyYAML==6.0.4` (el archivo queda con 4 líneas: `pytest==9.2.0`,
  `mypy==2.4.1`, `ruff==0.17.4`, `PyYAML==6.0.4`).

Nada más cambia: `on`, `permissions`, `concurrency` y los pasos del job `suite` quedan igual.

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 '.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_ci_sin_xeon.py && .venv/bin/python -m ruff check . && actionlint && test "$(tail -n 1 requirements-dev.txt)" = "PyYAML==6.0.4" && test "$(wc -l < requirements-dev.txt)" = 4 && test "$(git diff --name-only -- . | sort | tr "\n" " ")" = ".github/workflows/ci.yml requirements-dev.txt "'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: la suite corre en ubuntu-24.04 hospedado y se suma «CI listo»" "El Xeon se va (directiva del 4-dic): el conmutador RUNNER_CI ya no tiene a dónde mandar el job. Queda en ubuntu-24.04 fijo, que ya era su respaldo. «CI listo» agrega los jobs del workflow para que el ruleset de la org exija un solo check. PyYAML entra a requirements-dev porque el test de la política lee el workflow." >"$m" && git add -- tests/test_ci_sin_xeon.py && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml requirements-dev.txt tests/test_ci_sin_xeon.py; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count d4196ee6126a9d26b782fd08336ff3cc84f26744..HEAD)" = 1 && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml requirements-dev.txt tests/test_ci_sin_xeon.py " && test -z "$(git status --porcelain -- . ":(exclude).superpowers/minimax/sin-xeon")"'`

## Verificación final (la corre el ARQUITECTO principal, no el constructor)

De a una y en orden, cada `<cmd>` envuelto así, sin Docker:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && .venv/bin/python -c "import yaml, pytest, ruff, mypy" && test -x "$HOME/bin/carga-segura"`
2. `actionlint` (con shellcheck: la base sale 0 así).
3. `~/bin/carga-segura sin-xeon-ytm-suite -- bash -c '.venv/bin/python -m ruff check . && .venv/bin/python -m mypy --strict ytm_curator && .venv/bin/python -m pytest -q -p no:cacheprovider'` (lo mismo que el job `suite`, salvo el paso de Docker).
4. `~/bin/carga-segura sin-xeon-ytm-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sin-xeon-ytm-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="d4196ee6126a9d26b782fd08336ff3cc84f26744..HEAD" .` (el repo no tiene `.gitleaks.toml`).
7. `git merge-base --is-ancestor d4196ee6126a9d26b782fd08336ff3cc84f26744 HEAD && test "$(git rev-list --count d4196ee6126a9d26b782fd08336ff3cc84f26744..HEAD)" = 1 && test "$(git diff --name-only d4196ee6126a9d26b782fd08336ff3cc84f26744 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml requirements-dev.txt tests/test_ci_sin_xeon.py " && test -z "$(git status --porcelain -- . ":(exclude).superpowers/minimax/sin-xeon")" && test "$(git log --format=%B d4196ee6126a9d26b782fd08336ff3cc84f26744..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO tras empujar `bugfix/ci-sin-xeon` y abrir el PR a `develop` (prueba de ejecución
real: ruff, mypy, pytest con PyYAML instalado desde `requirements-dev.txt`, y «CI listo», en ubuntu-24.04). Salida
esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/ytm-curator-d --intervalo 120'`

(Ruta absoluta: `verificar.sh` corre el comando con `bash -c` y `S` no llega.) Como `ci-github.sh` da verde con
cualquier conjunto de checks verdes, una segunda línea exige que «CI listo» exista en la cabeza del PR y esté en
`pass`, y que esa cabeza sea el HEAD local:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; test "$(gh pr view bugfix/ci-sin-xeon -R Hefesto-spa/ytm-curator-d --json headRefOid --jq .headRefOid)" = "$(git rev-parse HEAD)" && gh pr checks bugfix/ci-sin-xeon -R Hefesto-spa/ytm-curator-d --json name,bucket,workflow | jq -e "[.[] | select(.name == \"CI listo\")] | length == 1 and all(.bucket == \"pass\")"'`

## Ensayo (6-dic, arquitecto, sobre la base d4196ee6, worktree desechable ya retirado)

Se aplicó el plan literal (test, bloques y comandos extraídos de este archivo) en `~/ai-worktrees/_ensayo-ytm-sin-xeon`,
detached en la base, con una copia del mismo `.venv/` y este plan en `.superpowers/minimax/sin-xeon/` (no seguido):
- Rojo: «9 failed», 6 «AssertionError: no hay job ci-listo», sin `passed` ni errores de importación → sale 1.
- Implementación + Verde: «9 passed», ruff «All checks passed!», `actionlint` 0, `requirements-dev.txt` con 4 líneas.
  Commit literal y Alcance: 0.
- Mutaciones: un job `extra` sin sumarlo a `needs` hace caer un test; aceptar `failure` en el `case` hace caer otro.
- Verificación final local 1-7: todo 0 (ruff, mypy, pytest 93 passed; red-team-fuzzer y universal-pattern-detector
  sin hallazgos; gitleaks «no leaks found»; alcance y sin atribución).
- No se ensayó el remoto (necesita push y PR).

## Fuera de alcance

- Despliegue (no hay), `Dockerfile`, `docker-compose.yml`, `.env.example` y cualquier secreto o credencial.
- `ytm_curator/`, los demás tests, `requirements.txt`, `pyproject.toml`.
- Los pasos, `on`, `permissions` y `concurrency` de `ci.yml`.
- `.superpowers/minimax/nucleo/` y lo que haya sin commitear en el checkout principal.
- Docs, README y CHANGELOG.
- El ruleset de la org (lo pone Brain) y cualquier otra cosa.

PLAN_LISTO
