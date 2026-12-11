# Plan rc-tmux — gestor de tmux y lanzador de `claude remote-control`

Spec: `docs/superpowers/specs/2026-11-22-xeon-rc-orchestrator-design.md` (decisiones 4, 5, 6, 7, 9, 10). Se construye en
el worktree de la rama `feat/rc-tmux`, sobre `main` con `rc-base` integrado. **No hacer push.**

## Diagnóstico

- `rc-base` dejó `Settings` (`src/xeon_rc/config.py`), `xeon_rc.paths` y `tests/helpers.py` (`FakeRunner`, `HELP`).
  `FakeRunner` define cómo se ven las respuestas de tmux: **no modificarlo**; el gestor debe hablarle con los argv exactos
  descritos aquí.
- `claude remote-control --help` (CLI 2.1.330, verificado) anuncia `--name <name>`, `-c, --continue` (falla si no hay
  sesión registrada en ese directorio en ~4 h), `--permission-mode <mode>`.
- tmux 3.4: con varios argumentos después de `--`, `new-session`/`new-window` ejecutan el comando **sin shell**.
- Sesión tmux ajena `claude-rc` (`~/.local/bin/claude-rc:16`): nunca se toca; el gestor solo apunta a
  `settings.tmux_session` con el prefijo exacto `=`.
- Si el bot (servicio systemd) crea el servidor tmux, este queda en el cgroup del servicio y un restart lo mata:
  `new-session` va envuelto en `systemd-run --user --scope --collect --quiet` cuando `settings.tmux_scope` es verdadero.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: el `runner` inyectable es una simple dependencia por parámetro
  para tests; no hay tres variantes de backend ni acoplamiento probado.

## Tarea 1 — `xeon_rc.pane` (proceso que corre dentro de cada ventana)

Archivo: `src/xeon_rc/pane.py`. Se ejecuta como `python -m xeon_rc.pane [--resume-first] --claude <argv de claude...>`.

```python
FAST_FAIL_SECONDS = 20.0
def parse_argv(argv: list[str]) -> tuple[bool, list[str]]        # (resume_first, claude_argv); SystemExit(2) si falta --claude o argv vacío
def scrub_env(env: Mapping[str, str]) -> dict[str, str]          # quita claves que empiezan por "TELEGRAM_" o "RC_FLEET_"
def _run(argv: list[str], env: dict[str, str]) -> int            # subprocess.run(argv, env=env).returncode (sin shell)
def _exec(argv: list[str], env: dict[str, str]) -> NoReturn      # os.execvpe(argv[0], argv, env)
def run(resume_first: bool, claude_argv: list[str], env: Mapping[str, str]) -> int
def main() -> None                                               # parse_argv(sys.argv[1:]); sys.exit(run(..., env=os.environ))
```

`run`: `env = scrub_env(env)`. Sin `resume_first` → `_exec(claude_argv, env)`. Con `resume_first`:
`t0 = time.monotonic()`; `rc = _run(claude_argv + ["--continue"], env)`; si `rc != 0` y
`time.monotonic() - t0 < FAST_FAIL_SECONDS` → imprime `"Sin sesión previa en este directorio; arranco una nueva."` y
`_exec(claude_argv, env)`; si no, devuelve `rc`. `if __name__ == "__main__": main()`.

Test completo (`tests/test_pane.py`), escrito primero:

```python
import pytest

from xeon_rc import pane


def test_parse_argv():
    assert pane.parse_argv(["--resume-first", "--claude", "/opt/claude", "remote-control", "--name", "n"]) == (
        True, ["/opt/claude", "remote-control", "--name", "n"])
    assert pane.parse_argv(["--claude", "c", "remote-control"]) == (False, ["c", "remote-control"])


@pytest.mark.parametrize("argv", [["--resume-first"], ["--claude"], [], ["--otro", "--claude", "c"]])
def test_parse_argv_rejects(argv):
    with pytest.raises(SystemExit):
        pane.parse_argv(argv)


def test_scrub_env_removes_secrets():
    env = {"PATH": "/bin", "TELEGRAM_BOT_TOKEN": "x", "TELEGRAM_ALLOWED_USER_ID": "1", "RC_FLEET_FOO": "y", "HOME": "/h"}
    assert pane.scrub_env(env) == {"PATH": "/bin", "HOME": "/h"}


def test_run_resume_falls_back_when_continue_fails_fast(monkeypatch):
    calls, execs = [], []
    monkeypatch.setattr(pane, "_run", lambda argv, env: (calls.append((argv, env)), 1)[1])
    monkeypatch.setattr(pane, "_exec", lambda argv, env: execs.append((argv, env)))
    clock = iter([0.0, 3.0])
    monkeypatch.setattr(pane.time, "monotonic", lambda: next(clock))
    pane.run(True, ["c", "remote-control"], env={"TELEGRAM_BOT_TOKEN": "x", "PATH": "/bin"})
    assert calls == [(["c", "remote-control", "--continue"], {"PATH": "/bin"})]
    assert execs == [(["c", "remote-control"], {"PATH": "/bin"})]


def test_run_resume_long_session_exit_does_not_restart(monkeypatch):
    execs = []
    monkeypatch.setattr(pane, "_run", lambda argv, env: 1)
    monkeypatch.setattr(pane, "_exec", lambda argv, env: execs.append(argv))
    clock = iter([0.0, 3600.0])
    monkeypatch.setattr(pane.time, "monotonic", lambda: next(clock))
    assert pane.run(True, ["c", "remote-control"], env={}) == 1
    assert execs == []


def test_run_resume_success_returns_zero(monkeypatch):
    monkeypatch.setattr(pane, "_run", lambda argv, env: 0)
    monkeypatch.setattr(pane, "_exec", lambda argv, env: pytest.fail("no debe relanzar"))
    clock = iter([0.0, 1.0])
    monkeypatch.setattr(pane.time, "monotonic", lambda: next(clock))
    assert pane.run(True, ["c", "remote-control"], env={}) == 0


def test_run_without_resume_execs_scrubbed(monkeypatch):
    execs = []
    monkeypatch.setattr(pane, "_exec", lambda argv, env: execs.append((argv, env)))
    pane.run(False, ["c", "remote-control"], env={"RC_FLEET_X": "1", "HOME": "/h"})
    assert execs == [(["c", "remote-control"], {"HOME": "/h"})]
```

Verificación: `uv run pytest -q tests/test_pane.py` → todo verde.

## Tarea 2 — `xeon_rc.tmux_manager`

Archivo: `src/xeon_rc/tmux_manager.py`. Contrato exacto:

```python
Runner = Callable[[Sequence[str]], subprocess.CompletedProcess[str]]
def default_runner(argv: Sequence[str]) -> subprocess.CompletedProcess[str]
    # subprocess.run(list(argv), capture_output=True, text=True, timeout=20, check=False); nunca shell

@dataclass(frozen=True)
class ClaudeCaps:
    has_continue: bool
    has_name: bool
    has_permission_mode: bool

def detect_caps(claude_bin: str, runner: Runner) -> ClaudeCaps
    # runner([claude_bin, "remote-control", "--help"]); busca en stdout+stderr:
    #   continue: r"(?m)^\s*(-c,\s*)?--continue\b"   name: r"(?m)^\s*--name\b"   permission: r"(?m)^\s*--permission-mode\b"
    # returncode != 0 o cualquier excepción (OSError, TimeoutExpired) => ClaudeCaps(False, False, False)

@dataclass(frozen=True)
class FleetWindow:
    window_id: str            # "@N"
    name: str
    path: Path | None         # de la opción de ventana @rc_path; None si vacía
    pane_pid: int
    dead: bool

StartStatus = Literal["started", "already_running", "limit_reached"]
@dataclass(frozen=True)
class StartResult:
    status: StartStatus
    window: FleetWindow | None

def sanitize_name(raw: str, max_len: int = 30) -> str     # re.sub(r"[^A-Za-z0-9._-]", "_", raw)[:max_len] or "proyecto"

class TmuxManager:
    def __init__(self, settings: Settings, runner: Runner = default_runner, caps: ClaudeCaps | None = None,
                 python: str = sys.executable) -> None
    @property
    def caps(self) -> ClaudeCaps                        # detect_caps perezoso y cacheado
    def list_windows(self) -> list[FleetWindow]
    def find_by_path(self, path: Path) -> list[FleetWindow]          # solo vivas (dead=False)
    def build_pane_command(self, path: Path, resume: bool) -> list[str]
    def start(self, path: Path, *, resume: bool, allow_duplicate: bool = False) -> StartResult
    def stop(self, window_id: str) -> bool
    def restart(self, window_id: str, *, resume: bool = False) -> StartResult
    def clean_dead(self) -> list[str]
    def kill_all(self) -> bool
```

Argv exactos (S = `settings.tmux_session`):
- listar: `["tmux", "list-windows", "-t", f"={S}", "-F", "#{window_id}\t#{window_name}\t#{@rc_path}\t#{pane_pid}\t#{pane_dead}"]`;
  `returncode != 0` → `[]`. Líneas mal formadas se ignoran.
- existe sesión: `["tmux", "has-session", "-t", f"={S}"]`.
- crear (sin sesión): `["tmux", "new-session", "-d", "-s", S, "-n", NAME, "-c", str(path), "-P", "-F", "#{window_id}", "--", *CMD]`;
  si `settings.tmux_scope`: el mismo argv precedido por `["systemd-run", "--user", "--scope", "--collect", "--quiet"]`;
  si esa llamada devuelve `returncode != 0` o lanza `OSError`, se reintenta una vez **sin** el prefijo.
- crear (con sesión): `["tmux", "new-window", "-d", "-t", f"={S}:", "-n", NAME, "-c", str(path), "-P", "-F", "#{window_id}", "--", *CMD]`.
- tras crear, con `wid = stdout.strip()`: `["tmux", "set-option", "-w", "-t", wid, "@rc_path", str(path)]` y
  `["tmux", "set-option", "-w", "-t", wid, "remain-on-exit", "on"]`. Si la creación falla → `RuntimeError` con stderr.
- `CMD = build_pane_command(path, resume)` =
  `[python, "-m", "xeon_rc.pane", *(["--resume-first"] if resume and caps.has_continue else []), "--claude", *CLAUDE]`,
  `CLAUDE = [settings.claude_bin, "remote-control"]` + `["--name", f"{settings.hostname}-{sanitize_name(path.name)}"]` si
  `caps.has_name` + `["--permission-mode", settings.permission_mode]` si `settings.permission_mode` y `caps.has_permission_mode`.
- `stop`: `window_id` debe cumplir `^@\d+$` y estar en `list_windows()`; si no → `ValueError`. Luego
  `["tmux", "kill-window", "-t", window_id]`; devuelve `returncode == 0`.
- `kill_all`: `["tmux", "kill-session", "-t", f"={S}"]`; devuelve `returncode == 0`.
- `clean_dead`: `stop` de cada ventana con `dead=True`; devuelve sus ids.
- `restart`: toma la ruta de la ventana (ValueError si id inválido o sin ruta), `stop`, y `start(path, resume=resume)`.

Reglas de `start`:
1. `path = validate_project_path(path, settings.allowed_roots)` (propaga `PathNotAllowed`).
2. vivas en la ruta y `not allow_duplicate` → `StartResult("already_running", primera)`.
3. vivas totales `>= settings.max_sessions` → `StartResult("limit_reached", None)`.
4. `NAME = sanitize_name(path.name)`; si ya existe una ventana (viva o muerta) con ese nombre, sufijo `-2`, `-3`, …
5. crear, fijar opciones y devolver `StartResult("started", FleetWindow(...))` con la ventana releída de `list_windows()`.

Test completo (`tests/test_tmux_manager.py`), escrito primero:

```python
import subprocess

import pytest
from helpers import FakeRunner

from xeon_rc.paths import PathNotAllowed
from xeon_rc.tmux_manager import ClaudeCaps, StartResult, TmuxManager, detect_caps, sanitize_name


@pytest.fixture
def fake():
    return FakeRunner()


@pytest.fixture
def mgr(settings, fake):
    return TmuxManager(settings, runner=fake, python="/py")


def _cmd(call):
    return call[call.index("--") + 1:]


def _creation(fake):
    return next(c for c in fake.calls if c[:2] in (["tmux", "new-session"], ["tmux", "new-window"]))


def test_detect_caps_parses_help(fake):
    assert detect_caps("/opt/claude", fake) == ClaudeCaps(True, True, True)


def test_detect_caps_old_cli():
    def r(argv):
        return subprocess.CompletedProcess(argv, 0, "OPTIONS\n  --verbose\n  see --continue in docs\n", "")
    assert detect_caps("/opt/claude", r) == ClaudeCaps(False, False, False)


@pytest.mark.parametrize("exc", [FileNotFoundError("claude"), subprocess.TimeoutExpired("claude", 20)])
def test_detect_caps_failure_is_all_false(exc):
    def r(argv):
        raise exc
    assert detect_caps("/opt/claude", r) == ClaudeCaps(False, False, False)


def test_detect_caps_nonzero_exit():
    def r(argv):
        return subprocess.CompletedProcess(argv, 1, "  --continue\n", "")
    assert detect_caps("/opt/claude", r) == ClaudeCaps(False, False, False)


def test_start_creates_session_with_argv_no_shell(mgr, fake, roots):
    proj = roots[0] / "hefesto-scaffold"
    proj.mkdir()
    res = mgr.start(proj, resume=True)
    assert res.status == "started" and res.window is not None and res.window.path == proj.resolve()
    new = _creation(fake)
    assert new[:2] == ["tmux", "new-session"]
    assert new[new.index("-s") + 1] == "rc-test" and new[new.index("-c") + 1] == str(proj.resolve())
    assert _cmd(new) == ["/py", "-m", "xeon_rc.pane", "--resume-first", "--claude",
                         "/opt/claude", "remote-control", "--name", "xeon-x99-hefesto-scaffold"]
    assert not any(c in ("sh", "bash", "-c", "-lc") for c in _cmd(new))
    wid = res.window.window_id
    assert ["tmux", "set-option", "-w", "-t", wid, "@rc_path", str(proj.resolve())] in fake.calls
    assert ["tmux", "set-option", "-w", "-t", wid, "remain-on-exit", "on"] in fake.calls


def test_start_without_continue_support(settings, roots):
    fake = FakeRunner()
    mgr = TmuxManager(settings, runner=fake, caps=ClaudeCaps(False, False, False), python="/py")
    proj = roots[1] / "rrhh-graneros"
    proj.mkdir()
    mgr.start(proj, resume=True)
    assert _cmd(_creation(fake)) == ["/py", "-m", "xeon_rc.pane", "--claude", "/opt/claude", "remote-control"]


def test_resume_false_never_adds_flag(mgr, fake, roots):
    proj = roots[0] / "a"
    proj.mkdir()
    mgr.start(proj, resume=False)
    assert "--resume-first" not in _cmd(_creation(fake))


def test_permission_mode_passed(settings, roots):
    fake = FakeRunner()
    mgr = TmuxManager(settings.model_copy(update={"permission_mode": "acceptEdits"}), runner=fake, python="/py")
    proj = roots[0] / "a"
    proj.mkdir()
    mgr.start(proj, resume=False)
    assert _cmd(_creation(fake))[-2:] == ["--permission-mode", "acceptEdits"]


def test_second_start_uses_new_window_and_is_idempotent(mgr, fake, roots):
    a = roots[0] / "a"
    a.mkdir()
    b = roots[0] / "b"
    b.mkdir()
    mgr.start(a, resume=False)
    r2 = mgr.start(b, resume=False)
    r3 = mgr.start(a, resume=False)
    nw = next(c for c in fake.calls if c[:2] == ["tmux", "new-window"])
    assert r2.status == "started" and nw[nw.index("-t") + 1] == "=rc-test:"
    assert r3.status == "already_running" and r3.window.path == a.resolve()
    assert len(mgr.list_windows()) == 2


def test_duplicate_allowed_gets_suffix(mgr, roots):
    a = roots[0] / "a"
    a.mkdir()
    mgr.start(a, resume=False)
    r = mgr.start(a, resume=False, allow_duplicate=True)
    assert r.status == "started" and r.window.name == "a-2"
    assert len(mgr.find_by_path(a)) == 2


def test_limit_reached(mgr, roots):
    for n in "abc":
        (roots[0] / n).mkdir()
        assert mgr.start(roots[0] / n, resume=False).status == "started"
    (roots[0] / "d").mkdir()
    assert mgr.start(roots[0] / "d", resume=False) == StartResult("limit_reached", None)


def test_dead_windows_do_not_count_and_are_cleaned(mgr, fake, roots):
    for n in "abc":
        (roots[0] / n).mkdir()
        mgr.start(roots[0] / n, resume=False)
    fake.windows[0]["dead"] = 1
    assert [w.window_id for w in mgr.list_windows() if w.dead] == ["@1"]
    assert mgr.find_by_path(roots[0] / "a") == []
    (roots[0] / "d").mkdir()
    assert mgr.start(roots[0] / "d", resume=False).status == "started"
    assert mgr.clean_dead() == ["@1"]
    assert all(not w.dead for w in mgr.list_windows())


def test_start_rejects_path_outside_roots(mgr, fake, tmp_path):
    other = tmp_path / "x"
    other.mkdir()
    with pytest.raises(PathNotAllowed):
        mgr.start(other, resume=False)
    assert not any(c[0] == "tmux" and c[1] in ("new-session", "new-window") for c in fake.calls)


def test_stop_validates_window_id(mgr, fake, roots):
    a = roots[0] / "a"
    a.mkdir()
    w = mgr.start(a, resume=False).window
    for bad in ["@1; rm -rf ~", "1", "@99", "=rc-test", "%3", ""]:
        with pytest.raises(ValueError):
            mgr.stop(bad)
    assert mgr.stop(w.window_id) is True
    assert ["tmux", "kill-window", "-t", w.window_id] in fake.calls


def test_restart_replaces_window(mgr, fake, roots):
    a = roots[0] / "a"
    a.mkdir()
    w = mgr.start(a, resume=False).window
    r = mgr.restart(w.window_id)
    assert r.status == "started" and r.window.window_id != w.window_id
    assert [x.path for x in mgr.list_windows()] == [a.resolve()]


def test_kill_all_only_targets_own_session(mgr, fake, roots):
    a = roots[0] / "a"
    a.mkdir()
    mgr.start(a, resume=False)
    assert mgr.kill_all() is True
    assert ["tmux", "kill-session", "-t", "=rc-test"] in fake.calls
    assert not any("claude-rc" in " ".join(c) for c in fake.calls)


def test_list_windows_without_session(mgr):
    assert mgr.list_windows() == []


def test_window_name_sanitized(mgr, roots):
    p = roots[0] / "Raro nombre;$(x)"
    p.mkdir()
    assert mgr.start(p, resume=False).window.name == "Raro_nombre___x_"
    assert sanitize_name("") == "proyecto"
    assert sanitize_name("a" * 50) == "a" * 30


def test_scope_wraps_new_session(settings, roots):
    fake = FakeRunner()
    seen = []

    def runner(argv):
        argv = list(argv)
        if argv[0] == "systemd-run":
            seen.append(argv)
            return fake(argv[argv.index("tmux"):])
        return fake(argv)

    mgr = TmuxManager(settings.model_copy(update={"tmux_scope": True}), runner=runner,
                      caps=ClaudeCaps(True, True, True), python="/py")
    a = roots[0] / "a"
    a.mkdir()
    assert mgr.start(a, resume=False).status == "started"
    assert seen and seen[0][:6] == ["systemd-run", "--user", "--scope", "--collect", "--quiet", "tmux"]


def test_scope_failure_falls_back_to_plain_tmux(settings, roots):
    fake = FakeRunner()

    def runner(argv):
        argv = list(argv)
        if argv[0] == "systemd-run":
            return subprocess.CompletedProcess(argv, 1, "", "Failed to connect to bus")
        return fake(argv)

    mgr = TmuxManager(settings.model_copy(update={"tmux_scope": True}), runner=runner,
                      caps=ClaudeCaps(True, True, True), python="/py")
    a = roots[0] / "a"
    a.mkdir()
    assert mgr.start(a, resume=False).status == "started"
    assert _creation(fake)[:2] == ["tmux", "new-session"]
```

Verificación: `uv run pytest -q tests/test_tmux_manager.py` → todo verde.

## Tarea 3 — Prueba real contra tmux (integración, sin Claude)

Archivo: `tests/test_tmux_real.py`. Usa el tmux real con un socket propio para no tocar el servidor de César: el gestor
debe aceptar `tmux_socket: str | None = None` en `TmuxManager.__init__`; si viene, **todo** argv de tmux lleva
`["tmux", "-L", tmux_socket, ...]` (también dentro del prefijo `systemd-run`). Ajustar `_cmd`/`FakeRunner` **no** hace
falta: en los tests con `FakeRunner` el socket es `None`.

```python
import shutil
import subprocess
import time
import uuid

import pytest

from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager

pytestmark = pytest.mark.skipif(shutil.which("tmux") is None, reason="sin tmux")


@pytest.fixture
def sock():
    name = f"rcfleet-test-{uuid.uuid4().hex[:8]}"
    yield name
    subprocess.run(["tmux", "-L", name, "kill-server"], capture_output=True, check=False)


def test_real_tmux_start_list_stop(settings, roots, sock, tmp_path):
    fake_claude = tmp_path / "claude"
    fake_claude.write_text("#!/bin/sh\nexec sleep 30\n")
    fake_claude.chmod(0o755)
    s = settings.model_copy(update={"claude_bin": str(fake_claude)})
    mgr = TmuxManager(s, caps=ClaudeCaps(False, True, False), tmux_socket=sock)
    proj = roots[0] / "proyecto con espacio"
    proj.mkdir()
    res = mgr.start(proj, resume=False)
    assert res.status == "started"
    time.sleep(0.5)
    [w] = mgr.list_windows()
    assert w.path == proj.resolve() and not w.dead and w.pane_pid > 0
    assert mgr.start(proj, resume=False).status == "already_running"
    assert mgr.stop(w.window_id) is True
    assert mgr.list_windows() == []
```

Verificación: `uv run pytest -q tests/test_tmux_real.py` → verde; y `tmux ls` después no muestra ninguna sesión
`rc-test` en el servidor por defecto (registrar `tmux ls 2>&1 | grep -c rc-test || true` → `0`).

## Criterios de aceptación

- `uv run pytest -q` (suite completa) verde; `uv run ruff check .` limpio.
- `grep -rn "shell=True\|os.system\|os.popen" src/` sin resultados.
- Ningún argv toca la sesión `claude-rc` ni usa un target sin `=` salvo los `@N` validados.
- Commit local por tarea con `git commit --only -- <rutas>`, mensajes en español, sin atribución a IA. Sin push.
- `verificar.sh` para tareas 1, 2, 3 y `final` (suite + ruff + escáneres si existen; si no, registrar que no están).

## Fuera de alcance

- session_scanner, procinfo, service, CLI, bot, despliegue. No modificar `config.py`, `paths.py` ni `tests/helpers.py`.

PLAN_LISTO
