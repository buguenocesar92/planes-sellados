# Plan rc-base — scaffold, configuración y validación de rutas

Spec: `docs/superpowers/specs/2026-11-22-xeon-rc-orchestrator-design.md` (leerla entera antes de empezar).
Repo nuevo y vacío: `~/Dev/personal/xeon-rc-orchestrator` (rama `main`, sin remoto; **no hacer push**).

## Diagnóstico

- El repo solo tiene `docs/superpowers/specs/2026-11-22-xeon-rc-orchestrator-design.md:1` y este plan.
- Python 3.12.3 (`/usr/bin/python3`), uv 0.13.5 (`~/.local/bin/uv`), ruff en `~/.local/bin/ruff`.
- Ya existe la sesión tmux `claude-rc` (`~/.local/bin/claude-rc:16`, `SESSION="${CLAUDE_RC_TMUX:-claude-rc}"`):
  el nombre `claude-rc` queda reservado y la config debe rechazarlo.
- Los carriles siguientes (`rc-scanner`, `rc-tmux`, `rc-deploy`, `rc-app`) importan `xeon_rc.config.Settings`,
  `xeon_rc.paths` y `tests/helpers.py` tal como se definen aquí: **los contratos de abajo son exactos**.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son una clase de configuración y funciones puras de
  validación; no hay tres variantes ni acoplamiento probado que justifique uno.

## Tarea 1 — Scaffold del paquete

Archivos: `pyproject.toml`, `.gitignore`, `src/xeon_rc/__init__.py`, `tests/__init__.py` **no** (sin paquete de tests).

- `pyproject.toml`: `name = "xeon-rc-orchestrator"`, `version = "0.1.0"`, `requires-python = ">=3.12"`,
  build backend `hatchling` con `packages = ["src/xeon_rc"]`.
  Dependencias con `uv add` (que fija versiones reales en `uv.lock`): `python-telegram-bot>=22,<23`,
  `pydantic-settings>=2.7`, `structlog`. Dev (`uv add --dev`): `pytest`, `ruff`.
  `[project.scripts] rc-fleet = "xeon_rc.cli:main"` (el módulo lo crea `rc-app`; el script puede quedar roto hasta entonces).
  `[tool.pytest.ini_options] pythonpath = ["src", "tests"]`, `testpaths = ["tests"]`.
  `[tool.ruff] line-length = 110`, `target-version = "py312"`, `[tool.ruff.lint] select = ["E","F","W","I","B","UP","S","SIM"]`,
  `per-file-ignores = {"tests/*" = ["S101","S108","S603","S607"]}`.
- `.gitignore`: `.venv/`, `__pycache__/`, `*.pyc`, `.pytest_cache/`, `.ruff_cache/`, `.env`, `env`, `dist/`.
- `src/xeon_rc/__init__.py`: `__version__ = "0.1.0"`.

Verificación: `uv sync && uv run python -c "import xeon_rc; print(xeon_rc.__version__)"` → imprime `0.1.0`.

## Tarea 2 — `xeon_rc.config.Settings`

Archivo: `src/xeon_rc/config.py`. Contrato exacto:

```python
from pathlib import Path
from typing import Annotated, Literal
from pydantic import SecretStr, field_validator, model_validator
from pydantic_settings import BaseSettings, NoDecode, SettingsConfigDict

PermissionMode = Literal["acceptEdits", "auto", "bypassPermissions", "default", "dontAsk", "plan"]
RESERVED_TMUX_SESSIONS = frozenset({"claude-rc"})

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=None, extra="ignore", frozen=True)

    telegram_bot_token: SecretStr | None = None
    telegram_allowed_user_id: int | None = None
    telegram_allowed_chat_id: int | None = None          # None => igual a telegram_allowed_user_id
    allowed_roots: Annotated[list[Path], NoDecode] = [Path("~/Dev/personal"), Path("~/Dev/muni")]
    claude_projects_dir: Path = Path("~/.claude/projects")
    state_dir: Path = Path("~/.local/state/xeon-rc-orchestrator")
    recent_hours: float = 12.0                            # > 0 y <= 168
    max_sessions: int = 12                                # 1..50
    tmux_session: str = "rc-fleet"                        # ^[A-Za-z0-9_-]{1,32}$ y no reservado
    tmux_scope: bool = True                               # envolver new-session con systemd-run --user --scope
    claude_bin: str = "claude"                            # se resuelve con shutil.which si no es absoluto
    permission_mode: PermissionMode | None = None
    hostname: str = <socket.gethostname().split(".")[0]>  # default_factory
    page_size: int = 8                                    # 1..20

    @property
    def allowed_chat_id(self) -> int | None: ...          # chat_id efectivo
```

Reglas:
- `allowed_roots` acepta lista o string separado por `:` (env `ALLOWED_ROOTS=~/Dev/personal:~/Dev/muni`);
  cada raíz pasa por `expanduser().resolve()`; vacía => error. `claude_projects_dir` y `state_dir`: `expanduser()`.
- `claude_bin`: si no es absoluto, `shutil.which(...)`; si `which` devuelve `None`, se deja tal cual.
- Función `load_settings(env_file: Path | None) -> Settings`: `Settings(_env_file=env_file)` si existe el archivo;
  si no, `Settings()` (solo entorno).

Test completo (`tests/test_config.py`), escrito primero:

```python
from pathlib import Path

import pytest
from pydantic import ValidationError

from xeon_rc.config import Settings, load_settings


def test_defaults_expand_home(monkeypatch, tmp_path):
    monkeypatch.setenv("HOME", str(tmp_path))
    (tmp_path / "Dev" / "personal").mkdir(parents=True)
    (tmp_path / "Dev" / "muni").mkdir(parents=True)
    s = Settings(_env_file=None)
    assert s.allowed_roots == [(tmp_path / "Dev/personal").resolve(), (tmp_path / "Dev/muni").resolve()]
    assert s.claude_projects_dir == tmp_path / ".claude" / "projects"
    assert s.tmux_session == "rc-fleet"
    assert s.max_sessions == 12 and s.recent_hours == 12.0
    assert s.telegram_bot_token is None and s.allowed_chat_id is None


def test_roots_from_env_colon_separated(monkeypatch, tmp_path):
    a, b = tmp_path / "a", tmp_path / "b"
    a.mkdir(); b.mkdir()
    monkeypatch.setenv("ALLOWED_ROOTS", f"{a}:{b}")
    assert Settings(_env_file=None).allowed_roots == [a.resolve(), b.resolve()]


def test_env_file_is_read_and_token_secret(tmp_path):
    env = tmp_path / "env"
    env.write_text("TELEGRAM_BOT_TOKEN=123:abc\nTELEGRAM_ALLOWED_USER_ID=42\nMAX_SESSIONS=5\n")
    s = load_settings(env)
    assert s.telegram_bot_token is not None and s.telegram_bot_token.get_secret_value() == "123:abc"
    assert "123:abc" not in repr(s)
    assert s.telegram_allowed_user_id == 42 and s.allowed_chat_id == 42 and s.max_sessions == 5


def test_load_settings_missing_file_uses_env(monkeypatch, tmp_path):
    monkeypatch.setenv("MAX_SESSIONS", "7")
    assert load_settings(tmp_path / "no-existe").max_sessions == 7


def test_explicit_chat_id_wins():
    s = Settings(_env_file=None, telegram_allowed_user_id=1, telegram_allowed_chat_id=2, allowed_roots=["/tmp"])
    assert s.allowed_chat_id == 2


@pytest.mark.parametrize("name", ["claude-rc", "", "a b", "x;y", "a" * 33])
def test_rejects_bad_or_reserved_tmux_session(name):
    with pytest.raises(ValidationError):
        Settings(_env_file=None, tmux_session=name, allowed_roots=["/tmp"])


@pytest.mark.parametrize("field,value", [("max_sessions", 0), ("max_sessions", 51), ("recent_hours", 0),
                                         ("recent_hours", 169), ("page_size", 0), ("permission_mode", "yolo")])
def test_rejects_out_of_range(field, value):
    with pytest.raises(ValidationError):
        Settings(_env_file=None, allowed_roots=["/tmp"], **{field: value})


def test_rejects_empty_roots():
    with pytest.raises(ValidationError):
        Settings(_env_file=None, allowed_roots="")


def test_claude_bin_absolute_kept():
    assert Settings(_env_file=None, allowed_roots=["/tmp"], claude_bin="/opt/claude").claude_bin == "/opt/claude"


def test_settings_frozen():
    s = Settings(_env_file=None, allowed_roots=["/tmp"])
    with pytest.raises(ValidationError):
        s.max_sessions = 3  # type: ignore[misc]
    assert s.model_copy(update={"max_sessions": 3}).max_sessions == 3
```

Verificación: `uv run pytest -q tests/test_config.py` → todo verde.

## Tarea 3 — `xeon_rc.paths`

Archivo: `src/xeon_rc/paths.py`. Contrato exacto:

```python
class PathNotAllowed(ValueError): ...
def validate_project_path(raw: str | Path, roots: Sequence[Path], *, must_exist: bool = True) -> Path
def validate_new_folder_name(name: str) -> str
def root_of(path: Path, roots: Sequence[Path]) -> Path          # raíz resuelta que contiene path; PathNotAllowed si ninguna
def project_label(path: Path, roots: Sequence[Path]) -> str     # "<nombre-raíz>/<ruta relativa>", ej. "muni/seguridad-graneros"
```

Reglas de `validate_project_path` (en este orden):
1. `str(raw)`; vacío o solo espacios, o contiene `\x00` → `PathNotAllowed`.
2. `Path(raw).expanduser()`; si no es absoluta → `PathNotAllowed`.
3. si algún componente de `Path(raw).expanduser().parts` es `..` → `PathNotAllowed` (antes de resolver).
4. `resolved = p.resolve(strict=must_exist)` (capturar `OSError`/`RuntimeError` → `PathNotAllowed`).
5. debe existir una raíz `r = root.resolve()` con `resolved.is_relative_to(r)` y `resolved != r`; si no → `PathNotAllowed`.
6. si `must_exist` y `not resolved.is_dir()` → `PathNotAllowed`.
7. devuelve `resolved`.

`validate_new_folder_name`: `re.fullmatch(r"[A-Za-z0-9][A-Za-z0-9._-]{0,63}", name, flags=re.ASCII)`; además `..` en el
nombre → rechazo. Devuelve el nombre.

Test completo (`tests/test_paths.py`) y fixtures compartidas (`tests/conftest.py`), escritos primero:

```python
# tests/conftest.py
from pathlib import Path

import pytest

from xeon_rc.config import Settings


@pytest.fixture
def roots(tmp_path: Path) -> list[Path]:
    personal = tmp_path / "Dev" / "personal"
    muni = tmp_path / "Dev" / "muni"
    personal.mkdir(parents=True)
    muni.mkdir(parents=True)
    return [personal.resolve(), muni.resolve()]


@pytest.fixture
def settings(tmp_path: Path, roots: list[Path]) -> Settings:
    return Settings(
        _env_file=None,
        allowed_roots=roots,
        claude_projects_dir=tmp_path / "projects",
        state_dir=tmp_path / "state",
        tmux_session="rc-test",
        claude_bin="/opt/claude",
        max_sessions=3,
        tmux_scope=False,
        hostname="xeon-x99",
    )
```

```python
# tests/test_paths.py
import pytest

from xeon_rc.paths import PathNotAllowed, project_label, root_of, validate_new_folder_name, validate_project_path


def test_accepts_project_inside_root(roots):
    proj = roots[0] / "hefesto-scaffold"
    proj.mkdir()
    assert validate_project_path(str(proj), roots) == proj.resolve()


def test_rejects_root_itself(roots):
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(roots[0]), roots)


@pytest.mark.parametrize("suffix", ["../muni/x", "a/../../muni", "..", "a/.."])
def test_rejects_dotdot_components(roots, suffix):
    (roots[0] / "a").mkdir()
    (roots[1] / "x").mkdir()
    with pytest.raises(PathNotAllowed):
        validate_project_path(f"{roots[0]}/{suffix}", roots)


def test_rejects_outside_roots(tmp_path, roots):
    other = tmp_path / "otro"
    other.mkdir()
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(other), roots)


def test_rejects_sibling_prefix_trick(tmp_path, roots):
    evil = tmp_path / "Dev" / "personal-evil"
    evil.mkdir()
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(evil), roots)


def test_rejects_symlink_escaping_root(tmp_path, roots):
    target = tmp_path / "secreto"
    target.mkdir()
    link = roots[0] / "atajo"
    link.symlink_to(target)
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(link), roots)


@pytest.mark.parametrize("raw", ["", "   ", "relativo/x", "a\x00b"])
def test_rejects_relative_empty_nul(roots, raw):
    with pytest.raises(PathNotAllowed):
        validate_project_path(raw if not raw.startswith("a\x00") else f"{roots[0]}/{raw}", roots)


def test_rejects_missing_and_files(roots):
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(roots[0] / "no-existe"), roots)
    f = roots[0] / "archivo.txt"
    f.write_text("x")
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(f), roots)


def test_must_exist_false_allows_new_child(roots):
    assert validate_project_path(str(roots[1] / "nuevo"), roots, must_exist=False) == roots[1] / "nuevo"


def test_expands_tilde(monkeypatch, tmp_path, roots):
    monkeypatch.setenv("HOME", str(tmp_path))
    proj = roots[0] / "calify"
    proj.mkdir()
    assert validate_project_path("~/Dev/personal/calify", roots) == proj.resolve()


@pytest.mark.parametrize("name", ["calify", "hefesto-scaffold", "a.b_c-1", "A9"])
def test_valid_folder_names(name):
    assert validate_new_folder_name(name) == name


@pytest.mark.parametrize("name", ["", ".", "..", ".oculto", "a/b", "a b", "-x", "x;rm", "a" * 65, "ñandú", "a..b"])
def test_invalid_folder_names(name):
    with pytest.raises(PathNotAllowed):
        validate_new_folder_name(name)


def test_label_and_root(roots):
    proj = roots[1] / "seguridad-graneros"
    proj.mkdir()
    assert root_of(proj, roots) == roots[1]
    assert project_label(proj, roots) == "muni/seguridad-graneros"
    with pytest.raises(PathNotAllowed):
        root_of(roots[0].parent, roots)
```

Verificación: `uv run pytest -q tests/test_paths.py` → todo verde.

## Tarea 4 — Utilidades de test compartidas (`tests/helpers.py`)

Las usan los carriles `rc-scanner`, `rc-tmux` y `rc-app`. Copiar **exactamente**:

```python
# tests/helpers.py
import json
import os
import subprocess
from collections.abc import Sequence
from datetime import UTC, datetime, timedelta
from pathlib import Path

NOW = datetime(2026, 11, 22, 12, 0, tzinfo=UTC)

HELP = (
    "USAGE\n  claude remote-control [options]\nOPTIONS\n"
    "  --name <name>                    Name\n"
    "  -c, --continue                   Reattach\n"
    "  --permission-mode <mode>         Permission mode\n"
)


def write_jsonl(path: Path, lines: list, age_hours: float) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text("\n".join(x if isinstance(x, str) else json.dumps(x) for x in lines) + "\n")
    ts = (NOW - timedelta(hours=age_hours)).timestamp()
    os.utime(path, (ts, ts))


class FakeRunner:
    """Simula tmux y `claude remote-control --help`. Registra cada argv en self.calls."""

    def __init__(self, claude_bin: str = "/opt/claude") -> None:
        self.claude_bin = claude_bin
        self.calls: list[list[str]] = []
        self.windows: list[dict] = []
        self.next_id = 1
        self.session = False

    def _ok(self, argv: list[str], out: str = "") -> subprocess.CompletedProcess[str]:
        return subprocess.CompletedProcess(argv, 0, out, "")

    def __call__(self, argv: Sequence[str]) -> subprocess.CompletedProcess[str]:
        argv = list(argv)
        self.calls.append(argv)
        if argv[:2] == [self.claude_bin, "remote-control"]:
            return self._ok(argv, HELP)
        if argv[0] != "tmux":
            raise AssertionError(f"comando inesperado: {argv}")
        cmd = argv[1]
        if cmd == "has-session":
            return subprocess.CompletedProcess(argv, 0 if self.session else 1, "", "")
        if cmd == "list-windows":
            if not self.session:
                return subprocess.CompletedProcess(argv, 1, "", "no server running")
            out = "".join(f"{w['id']}\t{w['name']}\t{w['path']}\t{w['pid']}\t{w['dead']}\n" for w in self.windows)
            return self._ok(argv, out)
        if cmd in ("new-session", "new-window"):
            self.session = True
            wid = f"@{self.next_id}"
            self.next_id += 1
            name = argv[argv.index("-n") + 1]
            self.windows.append({"id": wid, "name": name, "path": "", "pid": 1000 + self.next_id, "dead": 0})
            return self._ok(argv, wid + "\n")
        if cmd == "set-option":
            target = argv[argv.index("-t") + 1]
            if argv[-2] == "@rc_path":
                for w in self.windows:
                    if w["id"] == target:
                        w["path"] = argv[-1]
            return self._ok(argv)
        if cmd == "kill-window":
            target = argv[argv.index("-t") + 1]
            self.windows = [w for w in self.windows if w["id"] != target]
            return self._ok(argv)
        if cmd == "kill-session":
            self.session = False
            self.windows = []
            return self._ok(argv)
        raise AssertionError(f"subcomando tmux inesperado: {argv}")
```

Test de humo (`tests/test_helpers.py`):

```python
from helpers import NOW, FakeRunner, write_jsonl


def test_write_jsonl_sets_mtime(tmp_path):
    f = tmp_path / "p" / "s.jsonl"
    write_jsonl(f, [{"cwd": "/x"}, "{roto"], 2)
    assert f.read_text().splitlines() == ['{"cwd": "/x"}', "{roto"]
    assert f.stat().st_mtime == (NOW.timestamp() - 7200)


def test_fake_runner_basic_flow():
    r = FakeRunner()
    assert r(["tmux", "has-session", "-t", "=s"]).returncode == 1
    wid = r(["tmux", "new-session", "-d", "-s", "s", "-n", "a", "-P", "-F", "#{window_id}"]).stdout.strip()
    r(["tmux", "set-option", "-w", "-t", wid, "@rc_path", "/x/a"])
    assert r(["tmux", "list-windows", "-t", "=s"]).stdout.startswith(f"{wid}\ta\t/x/a\t")
```

Verificación: `uv run pytest -q` (suite completa) → todo verde; `uv run ruff check .` → `All checks passed!`.

## Criterios de aceptación (todas las tareas)

- Ningún `shell=True`, `os.system` ni `eval` en `src/`.
- `uv run pytest -q` verde y `uv run ruff check .` limpio.
- Commit local por tarea con `git commit --only -- <rutas>`; mensajes en español; **sin** líneas `Co-Authored-By`
  ni atribución a IA. Sin push.
- Registrar cada verificación con `verificar.sh` (tareas 1–4 y `final`), y en `final` además
  `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` si existen en el PATH (si no existen,
  registrar `command -v red-team-fuzzer || echo "red-team-fuzzer no instalado"` como evidencia).

## Fuera de alcance

- `session_scanner`, `tmux_manager`, `pane`, `procinfo`, `service`, `cli`, `bot`, despliegue y Termux (otros carriles).
- Remoto en GitHub, push, publicación.

PLAN_LISTO
