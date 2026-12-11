# Plan rc-cicd — CI en las VMs del Xeon y CD por timer del host

Rama `feat/rc-cicd` desde `develop`, worktree `~/Dev/personal/wt-rc-cicd`. **No hacer push** (lo hace el arquitecto).
En paralelo puede correr otro carril sobre `src/`: este toca solo `.github/`, `scripts/`, `deploy/`, `install.sh`,
`tests/test_install.py`, tests nuevos y la sección «CI/CD» del `README.md`.

## Diagnóstico

- El repo ya está en GitHub: `buguenocesar92/xeon-rc-orchestrator` (privado), con `main`, `develop` y `v0.1.0`
  publicados, la variable de repo `RUNNER_CI=xeon` y el repo agregado a `CI_REPOS` de la instancia personal del CI
  del Xeon (`ci-xeon-despachador-personal`: VMs efímeras con etiqueta `xeon-ci`). Falta el workflow.
- Patrón vigente del ecosistema (`~/ai-quota-monitor/.github/workflows/ci.yml`, `~/xeon-monitor/scripts/cd-desplegar.sh`):
  - `runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}`
  - acciones fijadas por SHA: `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` y
    `actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0`; `permissions: contents: read`;
    `persist-credentials: false`.
  - las VMs no ven el host (nftables): **el despliegue no sale del job**, lo hace un timer `systemd --user` que trae
    `origin/main` y solo avanza si el CI de ese commit está verde (consulta `check-runs` con `gh`).
- Despliegue de este proyecto = la copia `~/Dev/personal/xeon-rc-orchestrator` en `main` + `./install.sh`
  (idempotente: `uv sync`, symlink `~/bin/rc-fleet`, unidad del bot; habilita/reinicia el bot solo si el `.env` tiene
  credencial y user id). El bot puede reiniciarse sin cortar sesiones (`KillMode=process`, tmux en scope propio).
- `tests/test_install.py::test_install_without_token_does_not_enable` hoy afirma `"enable" not in calls`: al instalar
  también el timer de CD esa aserción debe acotarse al servicio del bot.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un workflow y un script lineal copiados de un patrón ya probado.

## Tarea 1 — Workflow de CI

Archivo: `.github/workflows/ci.yml`. Disparadores: `workflow_dispatch`, `push` a `main`, `develop`, `feat/**`,
`pull_request` a `main` y `develop`. `permissions: contents: read`. `concurrency: group: ci-${{ github.ref }}`,
`cancel-in-progress: ${{ github.event_name == 'pull_request' }}`. Un job `pruebas` con el `runs-on` del diagnóstico
(literal), `timeout-minutes: 20` y pasos:
1. `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` con `persist-credentials: false`.
2. `actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0` con `python-version: '3.12'`.
3. «Herramientas»: `python -m pip install -q uv==0.13.5`; si hay `sudo -n true`, `sudo apt-get install -y -qq tmux shellcheck`
   (si no hay sudo, se sigue: los tests de tmux real se saltan solos y shellcheck se omite con un aviso `::warning::`).
4. «Dependencias»: `uv sync --frozen`.
5. «Pruebas»: `PYTHONDONTWRITEBYTECODE=1 uv run pytest -q -p no:cacheprovider`.
6. «Lint»: `uv run ruff check .`.
7. «Shell»: `bash -n install.sh scripts/*.sh termux/*.sh` y, si existe `shellcheck`, `shellcheck install.sh scripts/*.sh termux/*.sh`.
Comentario de cabecera en español explicando el interruptor `RUNNER_CI` y por qué el despliegue no está en el workflow.

Test completo (`tests/test_ci_workflow.py`), escrito primero:

```python
from pathlib import Path

WF = Path(__file__).resolve().parent.parent / ".github" / "workflows" / "ci.yml"
RUNS_ON = ("runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || "
           "github.event.pull_request.head.repo.full_name == github.repository) && "
           "fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}")


def test_workflow_uses_xeon_switch_and_least_privilege():
    text = WF.read_text()
    assert RUNS_ON in text
    assert "permissions:\n  contents: read" in text
    assert "persist-credentials: false" in text
    assert "actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1" in text
    assert "actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0" in text


def test_workflow_runs_the_full_gate():
    text = WF.read_text()
    for paso in ["uv sync --frozen", "uv run pytest -q -p no:cacheprovider", "uv run ruff check .",
                 "bash -n install.sh scripts/*.sh termux/*.sh"]:
        assert paso in text


def test_workflow_has_no_secrets_or_deploy():
    text = WF.read_text()
    assert "secrets." not in text
    assert "ssh " not in text and "systemctl" not in text
```

Verificación: `uv run pytest -q tests/test_ci_workflow.py` → verde.

## Tarea 2 — Script de CD

Archivo: `scripts/cd-desplegar.sh` (ejecutable, `set -euo pipefail`), adaptación de `~/xeon-monitor/scripts/cd-desplegar.sh`.
Variables (todas sobreescribibles): `CD_REPO` (raíz del repo, calculada solo con builtins como en `install.sh`),
`CD_ESTADO` (`$HOME/.local/state/xeon-rc-orchestrator-cd`), `CD_GH_REPO` (`buguenocesar92/xeon-rc-orchestrator`),
`CD_GH_CUENTA` (`buguenocesar92`), `CD_INSTALAR` (`$CD_REPO/install.sh`), `CD_SYSTEMCTL` (`systemctl`),
`CD_AVISAR` (`avisar-telegram`), `CD_GH` (`gh`), `CD_ESPERA_SALUD` (`5`).
Pasos, en orden (mismos códigos y textos que el original salvo lo indicado):
1. Candado con `mkdir "$CD_ESTADO/candado"`; ocupado → `echo ocupado`, salida 0.
2. `git fetch -q origin main`; falla → mensaje a stderr, salida 1 (sin aviso).
3. Si `$CD_ESTADO/desplegado` == `origin/main` → `echo "al día"`, salida 0.
4. Árbol con cambios en archivos versionados (`status --porcelain --untracked-files=no`) → `pospuesto: árbol con cambios`, 0.
   Rama ≠ `main` → `pospuesto: la copia no está en main`, 0.
5. `main` divergente → aviso una sola vez por commit (`divergente-<sha>`), salida 1.
6. Estado del CI: `tok=$("$CD_GH" auth token --user "$CD_GH_CUENTA")` y
   `GH_TOKEN="$tok" "$CD_GH" api "repos/$CD_GH_REPO/commits/<sha>/check-runs" --jq '<misma expresión del original>'`.
   `rojo` → aviso una vez (`rojo-<sha>`), salida 0. `pendiente`/otro → `esperando CI <corto>`, 0.
7. `verde`: `git merge --ff-only -q origin/main` si hace falta; luego `"$CD_INSTALAR"`; si falla →
   aviso `xeon-rc-orchestrator: despliegue <corto> falló (install.sh)`, salida 1.
8. Salud: si `"$CD_SYSTEMCTL" --user is-enabled -q xeon-rc-orchestrator.service` → `sleep "$CD_ESPERA_SALUD"` y
   `"$CD_SYSTEMCTL" --user is-active -q xeon-rc-orchestrator.service`; inactivo → aviso `… <corto> sin bot activo`, salida 1
   (no se marca). Si el bot no está habilitado (aún sin credencial), la salud es solo que `install.sh` terminó bien.
9. Marca `$CD_ESTADO/desplegado` con el sha y aviso `xeon-rc-orchestrator: desplegado <corto>`.
Los avisos llevan solo estado y SHA corto; nunca salida de `gh`, logs ni la credencial.

Test completo (`tests/test_cd.py`), escrito primero:

```python
import os
import subprocess
from pathlib import Path

import pytest

SCRIPT = Path(__file__).resolve().parent.parent / "scripts" / "cd-desplegar.sh"


def _git(cwd, *args):
    subprocess.run(["git", "-C", str(cwd), *args], check=True, capture_output=True, text=True)


def _fake(bin_dir, name, body):
    p = bin_dir / name
    p.write_text("#!/usr/bin/env bash\n" + body)
    p.chmod(0o755)


@pytest.fixture
def env(tmp_path):
    origin = tmp_path / "origin.git"
    subprocess.run(["git", "init", "-q", "--bare", "-b", "main", str(origin)], check=True)
    seed = tmp_path / "seed"
    subprocess.run(["git", "clone", "-q", str(origin), str(seed)], check=True)
    _git(seed, "config", "user.email", "t@t")
    _git(seed, "config", "user.name", "t")
    (seed / "a.txt").write_text("1\n")
    _git(seed, "add", "a.txt")
    _git(seed, "commit", "-qm", "c1")
    _git(seed, "push", "-q", "origin", "main")
    repo = tmp_path / "repo"
    subprocess.run(["git", "clone", "-q", str(origin), str(repo)], check=True)
    (seed / "a.txt").write_text("2\n")
    _git(seed, "commit", "-qam", "c2")
    _git(seed, "push", "-q", "origin", "main")
    bin_dir = tmp_path / "bin"
    bin_dir.mkdir()
    log = tmp_path / "log"
    _fake(bin_dir, "gh", f'if [[ "$1" == auth ]]; then echo tok; else cat "{tmp_path}/ci"; fi\n')
    _fake(bin_dir, "avisar", f'echo "AVISO $*" >> "{log}"\n')
    _fake(bin_dir, "instalar", f'echo "INSTALAR" >> "{log}"\n')
    _fake(bin_dir, "sctl", f'echo "SCTL $*" >> "{log}"; [[ "$*" == *is-enabled* ]] && exit "${{SCTL_ENABLED:-1}}"; exit 0\n')
    e = {**os.environ, "PATH": f"{bin_dir}:/usr/bin:/bin", "CD_REPO": str(repo), "CD_ESTADO": str(tmp_path / "st"),
         "CD_GH": str(bin_dir / "gh"), "CD_AVISAR": str(bin_dir / "avisar"), "CD_INSTALAR": str(bin_dir / "instalar"),
         "CD_SYSTEMCTL": str(bin_dir / "sctl"), "CD_ESPERA_SALUD": "0"}
    return tmp_path, repo, log, e


def _run(e):
    return subprocess.run(["bash", str(SCRIPT)], env=e, capture_output=True, text=True, check=False)


def _head(repo):
    return subprocess.run(["git", "-C", str(repo), "rev-parse", "HEAD"], capture_output=True, text=True).stdout.strip()


def test_waits_while_ci_pending(env):
    tmp, repo, log, e = env
    (tmp / "ci").write_text("pendiente\n")
    antes = _head(repo)
    r = _run(e)
    assert r.returncode == 0 and "esperando CI" in r.stdout and _head(repo) == antes and not log.exists()


def test_red_ci_warns_once(env):
    tmp, repo, log, e = env
    (tmp / "ci").write_text("rojo\n")
    _run(e)
    _run(e)
    assert log.read_text().count("CI en rojo") == 1


def test_green_deploys_and_marks(env):
    tmp, repo, log, e = env
    (tmp / "ci").write_text("verde\n")
    r = _run(e)
    assert r.returncode == 0, r.stderr
    assert (repo / "a.txt").read_text() == "2\n"
    texto = log.read_text()
    assert "INSTALAR" in texto and "AVISO xeon-rc-orchestrator: desplegado" in texto
    assert (tmp / "st" / "desplegado").read_text().strip() == _head(repo)
    r2 = _run(e)
    assert "al día" in r2.stdout and log.read_text().count("INSTALAR") == 1


def test_green_with_enabled_bot_checks_health(env):
    tmp, repo, log, e = env
    (tmp / "ci").write_text("verde\n")
    r = _run({**e, "SCTL_ENABLED": "0"})
    assert r.returncode == 0, r.stderr
    assert "is-active -q xeon-rc-orchestrator.service" in log.read_text()


def test_dirty_tree_postpones(env):
    tmp, repo, log, e = env
    (tmp / "ci").write_text("verde\n")
    (repo / "a.txt").write_text("local\n")
    r = _run(e)
    assert "pospuesto: árbol con cambios" in r.stdout and "INSTALAR" not in (log.read_text() if log.exists() else "")


def test_install_failure_does_not_mark(env):
    tmp, repo, log, e = env
    (tmp / "ci").write_text("verde\n")
    _fake(Path(e["CD_INSTALAR"]).parent, "instalar", "exit 3\n")
    r = _run(e)
    assert r.returncode == 1 and not (tmp / "st" / "desplegado").exists()
    assert "falló (install.sh)" in log.read_text()


def test_lock_held_exits_quietly(env):
    tmp, repo, log, e = env
    (tmp / "st" / "candado").mkdir(parents=True)
    r = _run(e)
    assert r.returncode == 0 and "ocupado" in r.stdout
```

Verificación: `uv run pytest -q tests/test_cd.py` → verde; `shellcheck scripts/cd-desplegar.sh` limpio.

## Tarea 3 — Timer de CD e instalación

- `deploy/xeon-rc-orchestrator-cd.service.in`: `Type=oneshot`, `Environment=PATH=%h/.local/bin:%h/bin:/usr/local/bin:/usr/bin:/bin`,
  `ExecStart=@REPO@/scripts/cd-desplegar.sh`, `Nice=10`. `deploy/xeon-rc-orchestrator-cd.timer`: `OnBootSec=3min`,
  `OnUnitActiveSec=2min`, `WantedBy=timers.target`.
- `install.sh`: renderiza la unidad de CD igual que la del bot (mismo `sed` y misma guardia de caracteres), copia el
  timer y, tras `daemon-reload`, `"$SYSTEMCTL" --user enable --now xeon-rc-orchestrator-cd.timer` **siempre** (el CD no
  necesita la credencial del bot).
- `tests/test_install.py`: en `test_install_without_token_does_not_enable` reemplazar `"enable" not in calls` por
  `"enable --now xeon-rc-orchestrator.service" not in calls` y agregar
  `assert "enable --now xeon-rc-orchestrator-cd.timer" in calls`; y comprobar que existen
  `~/.config/systemd/user/xeon-rc-orchestrator-cd.service` (sin `@REPO@`) y `…-cd.timer`.

Test nuevo (`tests/test_cd_units.py`):

```python
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent


def test_cd_units():
    svc = (ROOT / "deploy" / "xeon-rc-orchestrator-cd.service.in").read_text()
    tim = (ROOT / "deploy" / "xeon-rc-orchestrator-cd.timer").read_text()
    assert "Type=oneshot" in svc and "ExecStart=@REPO@/scripts/cd-desplegar.sh" in svc
    assert "EnvironmentFile" not in svc and "TELEGRAM" not in svc
    assert "OnUnitActiveSec=2min" in tim and "WantedBy=timers.target" in tim
```

Verificación: `uv run pytest -q tests/test_install.py tests/test_cd_units.py` → verde; `shellcheck install.sh` limpio.

## Tarea 4 — README

Sección «CI/CD»: CI en VMs efímeras del Xeon con `RUNNER_CI=xeon` (volver a GitHub: `gh variable delete RUNNER_CI`);
el repo está en `CI_REPOS` de `ci-xeon-despachador-personal`; CD por `xeon-rc-orchestrator-cd.timer` cada 2 min, solo
con CI verde, avisa por Telegram solo estado y SHA; la copia desplegada es `~/Dev/personal/xeon-rc-orchestrator` en
`main` (no trabajar en ella: usar worktrees).

## Criterios de aceptación

- `uv run pytest -q` verde; `uv run ruff check .` limpio; `shellcheck install.sh scripts/*.sh termux/*.sh` limpio.
- Ningún test toca el `HOME`, systemd, git remoto o GitHub reales.
- Commit local por tarea con `git commit --only -- <rutas>` (`git add` antes para archivos nuevos), en español, sin
  atribución a IA. Sin push.
- `verificar.sh` para tareas 1–4 (`--rojo` antes del código) y `final`: suite, ruff, shellcheck,
  `red-team-fuzzer --base develop .` y `universal-pattern-detector --with-semgrep --base develop .`.

## Fuera de alcance

- `src/` (otro carril). Ejecutar el CD o `install.sh` reales. Push.

PLAN_LISTO
