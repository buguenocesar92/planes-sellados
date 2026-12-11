# Plan rc-app — servicio, CLI `rc-fleet` y bot de Telegram

Spec: `docs/superpowers/specs/2026-11-22-xeon-rc-orchestrator-design.md` (decisiones 2, 8, 9, 10, 11). Se construye en
el worktree de la rama `feat/rc-app`, sobre `main` con `rc-base`, `rc-scanner`, `rc-tmux` y `rc-deploy` integrados.
**No hacer push. No arrancar el bot real** (no hay token; los tests no tocan la red).

## Diagnóstico

Módulos disponibles (contratos exactos en sus planes, `.superpowers/minimax/rc-*/plan.md`):
- `xeon_rc.config`: `Settings`, `load_settings(env_file)`; `settings.allowed_chat_id`.
- `xeon_rc.paths`: `PathNotAllowed`, `validate_project_path`, `validate_new_folder_name`, `root_of`, `project_label`.
- `xeon_rc.session_scanner`: `scan_recent(projects_dir, hours, roots, now) -> ScanResult(projects, skipped)`.
- `xeon_rc.procinfo`: `mem_info(proc)`, `tree_rss_bytes(pid, proc)`, `process_start_epoch(pid, proc)`.
- `xeon_rc.tmux_manager`: `TmuxManager(settings, runner, caps, python)` con `list_windows`, `find_by_path`, `start`,
  `stop`, `restart`, `clean_dead`, `kill_all`; `StartResult(status, window)`; `FleetWindow`.
- `tests/helpers.py`: `NOW`, `write_jsonl`, `FakeRunner`.
- `pyproject.toml` ya declara `rc-fleet = "xeon_rc.cli:main"`; `deploy/xeon-rc-orchestrator.service.in` lanza
  `python -m xeon_rc.bot --env-file …`.
- `python-telegram-bot` 22.x está en `uv.lock`. Antes de escribir el bot, comprobar la API real instalada
  (`uv run python -c "import telegram, telegram.ext; print(telegram.__version__)"` y leer las firmas en `.venv`):
  `ApplicationHandlerStop`, `TypeHandler`, `CallbackQueryHandler`, `CommandHandler`, `MessageHandler`, `filters`,
  `InlineKeyboardButton`, `InlineKeyboardMarkup`, `Application.builder()`, `run_polling`. No inventar firmas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: `Fleet` es una fachada mínima sobre funciones ya existentes que
  CLI y bot comparten; no hay tres variantes ni acoplamiento probado que justifique formalizar un patrón.

## Tarea 1 — `xeon_rc.service.Fleet` y `xeon_rc.security_log`

Archivos: `src/xeon_rc/service.py`, `src/xeon_rc/security_log.py`.

```python
# service.py
class Fleet:
    def __init__(self, settings: Settings, manager: TmuxManager, proc: Path = Path("/proc"),
                 clock: Callable[[], datetime] = lambda: datetime.now(UTC)) -> None
    def memory(self) -> dict          # {"available_mb": int, "total_mb": int}  (bytes // 1048576)
    def recent(self, hours: float | None = None) -> dict
    def resume_recent(self, hours: float | None = None) -> dict
    def start(self, raw_path: str | Path, *, resume: bool = False, duplicate: bool = False) -> dict
    def create_and_start(self, root_index: int, name: str) -> dict
    def restart(self, window_id: str) -> dict
    def status(self) -> dict
    def stop(self, window_id: str) -> dict
    def clean(self) -> dict
    def stop_all(self) -> dict
    def list_projects(self, root_index: int) -> list[Path]
```

Formas JSON exactas (todo serializable con `json.dumps`; fechas ISO 8601 con zona):
- proyecto: `{"path": str, "label": str, "last_activity": str, "ago_minutes": int, "running": bool}`
  (`ago_minutes = int((clock() - last_activity).total_seconds() // 60)`; `running` = hay ventana viva en la ruta).
- `recent`: `{"hours": float, "projects": [proyecto…], "skipped": [{"source": str, "reason": str}…]}`.
- `resume_recent`: `{"hours", "started": [proyecto + {"window_id": str}], "already_running": [proyecto + {"window_id"}],
  "limit_reached": [proyecto], "skipped": [...], "memory": {...}}`. Recorre los recientes en orden; los que ya corren van a
  `already_running`; el resto `manager.start(path, resume=True)`. Cuando un `start` devuelve `limit_reached`, ese y todos
  los siguientes no corriendo van a `limit_reached` sin más llamadas.
- `start`: `{"status": "started"|"already_running"|"limit_reached", "path": str, "label": str, "window_id": str | None}`.
  Valida con `validate_project_path` (propaga `PathNotAllowed`).
- `create_and_start`: `root_index` fuera de rango → `PathNotAllowed`; `validate_new_folder_name(name)`; si
  `roots[i]/name` no existe, `mkdir(mode=0o755)` (sin `parents`); luego `start(..., resume=False)`; agrega `"created": bool`.
- `restart`: `manager.restart(window_id)` → misma forma que `start` (propaga `ValueError`).
- `status`: `{"session": str, "max_sessions": int, "windows": [{"window_id", "name", "path": str | None, "label": str | None,
  "pid": int, "dead": bool, "rss_mb": int, "uptime_minutes": int | None}], "memory": {...}}`. `rss_mb` =
  `tree_rss_bytes(pid, proc) // 1048576`; `uptime_minutes` con `process_start_epoch` y `clock()`; `None` si no se puede.
- `stop`: `{"stopped": bool, "window_id": str}` (propaga `ValueError`). `clean`: `{"killed": [str]}`.
  `stop_all`: `{"killed_session": bool}`.
- `list_projects(i)`: subdirectorios directos de `roots[i]` que no empiezan con `.`, ordenados por `name.lower()`;
  `i` fuera de rango → `PathNotAllowed`.

```python
# security_log.py
def log_denied(path: Path, *, user_id: int | None, chat_id: int | None, chat_type: str | None, kind: str) -> None
    # agrega una línea JSON {"ts": ISO UTC, "event": "denied", "user_id", "chat_id", "chat_type", "kind"}
    # crea el directorio padre con 0o700 y el archivo con 0o600 (os.open con O_APPEND|O_CREAT, mode 0o600). Nunca texto del mensaje.
```

Test completo (`tests/test_service.py`), escrito primero:

```python
import json
import stat

import pytest
from helpers import NOW, FakeRunner, write_jsonl

from xeon_rc.paths import PathNotAllowed
from xeon_rc.security_log import log_denied
from xeon_rc.service import Fleet
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


@pytest.fixture
def proc(tmp_path):
    p = tmp_path / "proc"
    p.mkdir()
    (p / "meminfo").write_text("MemTotal: 2097152 kB\nMemAvailable: 1048576 kB\n")
    (p / "stat").write_text("btime 1763800000\n")
    return p


@pytest.fixture
def fake():
    return FakeRunner()


@pytest.fixture
def fleet(settings, fake, proc):
    mgr = TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py")
    return Fleet(settings, mgr, proc=proc, clock=lambda: NOW)


def test_recent_lists_with_labels(settings, fleet, roots):
    a = roots[0] / "a"
    a.mkdir()
    write_jsonl(settings.claude_projects_dir / "pa" / "s.jsonl", [{"cwd": str(a)}], 1.5)
    out = fleet.recent()
    assert out["hours"] == 12.0
    assert out["projects"] == [{"path": str(a), "label": "personal/a", "last_activity": "2026-11-22T10:30:00+00:00",
                                "ago_minutes": 90, "running": False}]
    json.dumps(out)


def test_resume_recent_starts_missing_and_skips_running(settings, fleet, roots):
    a = roots[0] / "a"
    a.mkdir()
    b = roots[1] / "b"
    b.mkdir()
    write_jsonl(settings.claude_projects_dir / "pa" / "s.jsonl", [{"cwd": str(a)}], 1)
    write_jsonl(settings.claude_projects_dir / "pb" / "s.jsonl", [{"cwd": str(b)}], 2)
    fleet.start(b)
    out = fleet.resume_recent()
    assert [x["label"] for x in out["started"]] == ["personal/a"]
    assert [x["label"] for x in out["already_running"]] == ["muni/b"]
    assert out["started"][0]["ago_minutes"] == 60 and out["started"][0]["window_id"].startswith("@")
    assert out["memory"] == {"available_mb": 1024, "total_mb": 2048}
    json.dumps(out)


def test_resume_recent_uses_resume_flag(settings, fleet, fake, roots):
    a = roots[0] / "a"
    a.mkdir()
    write_jsonl(settings.claude_projects_dir / "pa" / "s.jsonl", [{"cwd": str(a)}], 1)
    fleet.resume_recent()
    new = next(c for c in fake.calls if c[:2] == ["tmux", "new-session"])
    assert "--resume-first" in new


def test_resume_recent_respects_limit(settings, fleet, roots):
    for i, n in enumerate("abcd"):
        (roots[0] / n).mkdir()
        write_jsonl(settings.claude_projects_dir / f"p{n}" / "s.jsonl", [{"cwd": str(roots[0] / n)}], i + 1)
    out = fleet.resume_recent()
    assert [x["label"] for x in out["started"]] == ["personal/a", "personal/b", "personal/c"]
    assert [x["label"] for x in out["limit_reached"]] == ["personal/d"]


def test_start_rejects_traversal(fleet, roots):
    (roots[1] / "b").mkdir()
    with pytest.raises(PathNotAllowed):
        fleet.start(f"{roots[0]}/../muni/b")


def test_create_and_start(fleet, roots):
    out = fleet.create_and_start(1, "nuevo-sistema")
    assert out["status"] == "started" and out["created"] is True and out["label"] == "muni/nuevo-sistema"
    assert (roots[1] / "nuevo-sistema").is_dir()
    assert fleet.create_and_start(1, "nuevo-sistema")["status"] == "already_running"
    for bad in [(1, "../x"), (1, "a b"), (5, "x"), (-1, "x")]:
        with pytest.raises(PathNotAllowed):
            fleet.create_and_start(*bad)


def test_status_and_stop(fleet, fake, roots, proc):
    a = roots[0] / "a"
    a.mkdir()
    wid = fleet.start(a)["window_id"]
    pid = fake.windows[0]["pid"]
    d = proc / str(pid)
    d.mkdir()
    (d / "status").write_text("Name:\tpython\nPPid:\t1\nVmRSS:\t204800 kB\n")
    fields = [str(pid), "(python)", "S"] + ["0"] * 18 + [str(int(1763800000 * 0) + 100 * 60)]
    (d / "stat").write_text(" ".join(fields) + " 0\n")
    st = fleet.status()
    [w] = st["windows"]
    assert w["window_id"] == wid and w["label"] == "personal/a" and w["rss_mb"] == 200 and w["dead"] is False
    assert isinstance(w["uptime_minutes"], int)
    assert st["session"] == "rc-test" and st["max_sessions"] == 3
    assert fleet.stop(wid) == {"stopped": True, "window_id": wid}
    with pytest.raises(ValueError):
        fleet.stop("@1; rm")


def test_clean_and_stop_all(fleet, fake, roots):
    for n in "ab":
        (roots[0] / n).mkdir()
        fleet.start(roots[0] / n)
    fake.windows[0]["dead"] = 1
    assert fleet.clean() == {"killed": ["@1"]}
    assert fleet.stop_all() == {"killed_session": True}


def test_list_projects(fleet, roots):
    for n in ["Zeta", "alfa", ".oculto"]:
        (roots[0] / n).mkdir()
    (roots[0] / "archivo.txt").write_text("x")
    assert [p.name for p in fleet.list_projects(0)] == ["alfa", "Zeta"]
    with pytest.raises(PathNotAllowed):
        fleet.list_projects(9)


def test_security_log_permissions_and_fields(tmp_path):
    f = tmp_path / "state" / "security.log"
    log_denied(f, user_id=666, chat_id=-100, chat_type="group", kind="message")
    log_denied(f, user_id=None, chat_id=None, chat_type=None, kind="callback_query")
    assert stat.S_IMODE(f.stat().st_mode) == 0o600
    assert stat.S_IMODE(f.parent.stat().st_mode) == 0o700
    lines = [json.loads(x) for x in f.read_text().splitlines()]
    assert lines[0]["user_id"] == 666 and lines[0]["event"] == "denied" and lines[0]["kind"] == "message"
    assert set(lines[0]) == {"ts", "event", "user_id", "chat_id", "chat_type", "kind"}
```

Verificación: `uv run pytest -q tests/test_service.py` → verde.

## Tarea 2 — CLI `rc-fleet` (`xeon_rc.cli`)

Archivo: `src/xeon_rc/cli.py`. `def main(argv: list[str] | None = None, *, fleet: Fleet | None = None) -> int`.
Si `fleet` es `None`: `settings = load_settings(Path("~/.config/xeon-rc-orchestrator/env").expanduser())`,
`Fleet(settings, TmuxManager(settings))`. El console script llama `sys.exit(main())`: el `[project.scripts]` apunta a
`xeon_rc.cli:main`, así que `main` debe aceptar ser llamado sin argumentos y su valor de retorno ser el código de salida
(definir `def entrypoint() -> None: sys.exit(main())` y apuntar el script a `xeon_rc.cli:entrypoint` en `pyproject.toml`).

Subcomandos (`argparse`, todos aceptan `--json`):
- `recent [--hours H]` · `resume-recent [--hours H]` · `status` · `clean`
- `start (PATH | --stdin) [--resume] [--duplicate]` — `--stdin` lee **una** línea (máx. 4096 caracteres, sin el `\n`).
- `stop WINDOW_ID` · `stop-all --yes` (sin `--yes` → error `confirmacion-requerida`).

Salidas: 0 ok; 2 error de validación con JSON `{"error": código, "detail": str}` (códigos `ruta-no-permitida`,
`ventana-invalida`, `confirmacion-requerida`, `argumentos`); 3 si `start` devuelve `limit_reached` o si
`resume-recent` tuvo algún `limit_reached`. Sin `--json`, texto humano en español: `resume-recent` imprime secciones
`Levantadas:`, `Ya corrían:`, `Tope alcanzado:` (solo si hay) y `RAM libre: N MB de M MB`; `status` una línea por
ventana `@id  label  pid  rss MB  min`; `start` `✅ <label>: <status>`. Errores en texto van a stderr.

Test completo (`tests/test_cli.py`), escrito primero:

```python
import io
import json

import pytest
from helpers import NOW, FakeRunner, write_jsonl

from xeon_rc import cli
from xeon_rc.service import Fleet
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


@pytest.fixture
def fleet(settings, tmp_path):
    proc = tmp_path / "proc"
    proc.mkdir()
    (proc / "meminfo").write_text("MemTotal: 2097152 kB\nMemAvailable: 1048576 kB\n")
    mgr = TmuxManager(settings, runner=FakeRunner(), caps=ClaudeCaps(True, True, True), python="/py")
    return Fleet(settings, mgr, proc=proc, clock=lambda: NOW)


def _json(capsys):
    return json.loads(capsys.readouterr().out)


def test_recent_json(settings, fleet, roots, capsys):
    a = roots[0] / "a"
    a.mkdir()
    write_jsonl(settings.claude_projects_dir / "pa" / "s.jsonl", [{"cwd": str(a)}], 1)
    assert cli.main(["recent", "--hours", "12", "--json"], fleet=fleet) == 0
    assert _json(capsys)["projects"][0]["label"] == "personal/a"


def test_resume_recent_human(settings, fleet, roots, capsys):
    a = roots[0] / "a"
    a.mkdir()
    write_jsonl(settings.claude_projects_dir / "pa" / "s.jsonl", [{"cwd": str(a)}], 1)
    assert cli.main(["resume-recent"], fleet=fleet) == 0
    out = capsys.readouterr().out
    assert "Levantadas:" in out and "personal/a" in out and "RAM libre: 1024 MB de 2048 MB" in out


def test_start_rejects_traversal(fleet, roots, capsys):
    (roots[1] / "b").mkdir()
    assert cli.main(["start", f"{roots[0]}/../muni/b", "--json"], fleet=fleet) == 2
    assert _json(capsys)["error"] == "ruta-no-permitida"


def test_start_stdin(fleet, roots, capsys, monkeypatch):
    a = roots[0] / "a"
    a.mkdir()
    monkeypatch.setattr("sys.stdin", io.StringIO(f"{a}\nbasura\n"))
    assert cli.main(["start", "--stdin", "--json"], fleet=fleet) == 0
    assert _json(capsys)["status"] == "started"


def test_start_stdin_too_long(fleet, capsys, monkeypatch):
    monkeypatch.setattr("sys.stdin", io.StringIO("/" + "a" * 5000 + "\n"))
    assert cli.main(["start", "--stdin", "--json"], fleet=fleet) == 2


def test_start_limit_exit_code(fleet, roots, capsys):
    for n in "abcd":
        (roots[0] / n).mkdir()
    for n in "abc":
        assert cli.main(["start", str(roots[0] / n), "--json"], fleet=fleet) == 0
    capsys.readouterr()
    assert cli.main(["start", str(roots[0] / "d"), "--json"], fleet=fleet) == 3
    assert _json(capsys)["status"] == "limit_reached"


def test_stop_invalid_window(fleet, capsys):
    assert cli.main(["stop", "@1;id", "--json"], fleet=fleet) == 2
    assert _json(capsys)["error"] == "ventana-invalida"


def test_stop_all_requires_yes(fleet, capsys):
    assert cli.main(["stop-all", "--json"], fleet=fleet) == 2
    assert _json(capsys)["error"] == "confirmacion-requerida"
    assert cli.main(["stop-all", "--yes", "--json"], fleet=fleet) == 0


def test_status_json(fleet, roots, capsys):
    a = roots[0] / "a"
    a.mkdir()
    cli.main(["start", str(a), "--json"], fleet=fleet)
    capsys.readouterr()
    assert cli.main(["status", "--json"], fleet=fleet) == 0
    assert _json(capsys)["windows"][0]["label"] == "personal/a"


def test_bad_args_exit_2(fleet):
    assert cli.main(["nada"], fleet=fleet) == 2
```

`argparse` llama `sys.exit(2)` ante argumentos inválidos: `main` captura `SystemExit` de `parse_args` y devuelve su
código (2). Verificación: `uv run pytest -q tests/test_cli.py` → verde; `uv run rc-fleet --help` → sale 0.

## Tarea 3 — Bot de Telegram (`xeon_rc.bot`)

Archivo: `src/xeon_rc/bot.py`. Partes puras (testeadas) y cableado PTB.

```python
def is_authorized(settings: Settings, *, user_id: int | None, chat_id: int | None, chat_type: str | None) -> bool
    # True solo si settings.telegram_allowed_user_id no es None, user_id == ese valor, chat_id == settings.allowed_chat_id
    # y chat_type == "private".

class CallbackRegistry:
    def __init__(self, max_entries: int = 512) -> None
    def put(self, action: str, value: str | Path) -> str     # token = secrets.token_urlsafe(6) (8 caracteres); FIFO: expulsa el más antiguo
    def get(self, token: str) -> tuple[str, str | Path] | None

def parse_callback(data: str | None) -> tuple[str, list[str]] | None
    # None si vacío o > 64 bytes; si no, (prefijo, resto partido por ":")  ej. "g:0:2" -> ("g", ["0", "2"])

def main_menu_keyboard() -> InlineKeyboardMarkup
    # 5 botones, callback_data: "m:resume" (🔄 Reanudar recientes), "m:new" (➕ Nuevo Claude en Xeon),
    # "m:status" (📊 Estado activo), "m:stop" (🛑 Cerrar sesión), "m:clean" (🧹 Limpiar / cerrar todo)

def groups_keyboard(roots: Sequence[Path]) -> InlineKeyboardMarkup
    # un botón por raíz "g:<i>:0" con "🏠 Personal" si root.name == "personal", "🏛️ Muni" si "muni", si no "📁 <name>";
    # más "📂 Ruta personalizada" -> "g:c" y "⬅ Menú" -> "m:menu"

def projects_keyboard(projects: Sequence[Path], *, root_index: int, page: int, page_size: int,
                      registry: CallbackRegistry) -> InlineKeyboardMarkup
    # botones "📁 <nombre>" con callback "s:<token>" (registry.put("start", path)); fila de navegación con
    # "◀" -> "g:<i>:<page-1>" si page > 0 y "▶" -> "g:<i>:<page+1>" si hay más; y "⬅ Grupos" -> "m:new"

def interpret_custom_input(text: str, roots: Sequence[Path]) -> tuple[str, Path | str]
    # texto con "/" o que empieza con "~" -> ("path", validate_project_path(text, roots));
    # si no -> ("name", validate_new_folder_name(text.strip())). Propaga PathNotAllowed.

def format_resume_report(result: dict, hostname: str) -> str        # HTML; escapa todo con html.escape
def format_status(result: dict) -> str                              # HTML
def format_start(result: dict, hostname: str) -> str                # HTML
def make_guard(settings: Settings, security_log: Path) -> Callable[[Update, Any], Awaitable[None]]
    # async: si no autorizado -> log_denied(..., kind=<"message"|"callback_query"|"other">) y raise ApplicationHandlerStop
def build_application(settings: Settings, fleet: Fleet) -> Application
def main(argv: list[str] | None = None) -> int     # --env-file; sin token o sin user id -> mensaje a stderr y return 2
```

Textos exactos:
- `format_start` con status `started`: `✅ Sesión lista en <code>{hostname}</code> para <b>{label}</b>. Abre la app de
  Claude → Remote Control.`; `already_running`: `♻️ <b>{label}</b> ya estaba corriendo ({window_id}).`;
  `limit_reached`: `⛔ Tope de sesiones alcanzado; cierra una antes.`
- `format_resume_report`: encabezado `<b>🔄 Recientes (últimas {hours:g} h) en {hostname}</b>`, secciones
  `Levantadas ahora:`, `Ya corrían:`, `Tope alcanzado:` (solo si no vacía), cada ítem `• <b>{label}</b> — hace
  {ago}` (`ago` = `N min` si < 60, si no `H h M min`), y al final `RAM libre: {available_mb} MB de {total_mb} MB`.
  Si no hubo recientes: `No hay proyectos con actividad en las últimas {hours:g} h.` más la línea de RAM.
  **No** incluye rutas absolutas ni los descartes (`skipped`) con su ruta: solo su cantidad (`Descartados: N`).
- `format_status`: `<b>📊 Sesiones en {session}</b> ({vivas}/{max_sessions})`, una línea por ventana
  `• <b>{label o name}</b> {window_id} · PID {pid} · {rss_mb} MB · {uptime} min` (`💀` delante si `dead`), RAM al final.

Cableado (`build_application`): `Application.builder().token(<secreto>).build()`; `bot_data["fleet"]`,
`bot_data["settings"]`, `bot_data["registry"] = CallbackRegistry()`; `TypeHandler(Update, guard)` en `group=-1`;
`CommandHandler(["start", "rc"], …)` muestra el menú; `CallbackQueryHandler` único que despacha por prefijo; un
`MessageHandler(filters.TEXT & ~filters.COMMAND, …)` que solo actúa si `context.user_data.get("awaiting") == "custom"`.
Toda llamada a `Fleet` va con `await asyncio.to_thread(...)`. Responder cada callback con `query.answer()`.
Flujos:
- `m:resume` → `resume_recent()` → `format_resume_report` + botón `⬅ Menú`.
- `m:new` → `groups_keyboard`. `g:<i>:<p>` → `projects_keyboard(list_projects(i), …)`. `g:c` → fija
  `user_data["awaiting"]="custom"` y pide “Escribe el nombre de una carpeta nueva o una ruta absoluta bajo ~/Dev/personal o
  ~/Dev/muni.”
- `s:<token>` → si `find_by_path` tiene ventanas vivas: botones `♻️ Reiniciar` (`r:<token de window_id>`), `➕ Abrir 2da
  instancia` (`d:<token de path>`), `⬅ Menú`; si no, `start(path)` y `format_start`.
- `r:` → `restart(window_id)`; `d:` → `start(path, duplicate=True)`.
- texto custom: `interpret_custom_input`; `("path", p)` → como `s:`; `("name", n)` → botones por raíz `x:<i>` con
  `user_data["pending_name"]=n`; `x:<i>` → si `roots[i]/n` existe, `start`; si no, botón `🆕 Crear y abrir` →
  `n:<token>` (registry `("mkdir", f"{i}:{n}")`) → `create_and_start(i, n)`. `PathNotAllowed` → `🚫 Ruta no permitida.`
  (sin repetir la ruta) y se borra `awaiting`.
- `m:status` → `format_status(status())`. `m:stop` → un botón por ventana `🛑 {label}` → `k:<token>`
  (registry `("stop", window_id)`) → `stop`.
- `m:clean` → botones `🧹 Limpiar inactivas` (`c:dead`) y `⚠️ Cerrar todo` (`c:all`); `c:all` pide confirmar con
  `✅ Sí, cerrar todas` (`c:all!`); `c:dead` → `clean()`; `c:all!` → `stop_all()`.
- token desconocido o vencido → `⌛ Botón vencido; abre /rc de nuevo.`
- `main`: `run_polling(allowed_updates=["message", "callback_query"], drop_pending_updates=True)`; log con `structlog`
  a stderr (journald) sin el token. `if __name__ == "__main__": raise SystemExit(main())`.

Test completo (`tests/test_bot.py`), escrito primero:

```python
import asyncio
import json
from pathlib import Path
from types import SimpleNamespace

import pytest
from telegram.ext import ApplicationHandlerStop

from xeon_rc.bot import (CallbackRegistry, format_resume_report, format_start, format_status, groups_keyboard,
                         interpret_custom_input, is_authorized, main, main_menu_keyboard, make_guard, parse_callback,
                         projects_keyboard)
from xeon_rc.paths import PathNotAllowed


@pytest.fixture
def auth(settings):
    return settings.model_copy(update={"telegram_allowed_user_id": 111, "telegram_allowed_chat_id": 111})


def test_is_authorized(auth):
    assert is_authorized(auth, user_id=111, chat_id=111, chat_type="private")
    assert not is_authorized(auth, user_id=222, chat_id=111, chat_type="private")
    assert not is_authorized(auth, user_id=111, chat_id=-100, chat_type="group")
    assert not is_authorized(auth, user_id=111, chat_id=111, chat_type="group")
    assert not is_authorized(auth, user_id=None, chat_id=111, chat_type="private")


def test_unconfigured_denies_all(settings):
    assert not is_authorized(settings, user_id=111, chat_id=111, chat_type="private")


def _update(user_id, chat_id, chat_type, callback=False):
    return SimpleNamespace(effective_user=SimpleNamespace(id=user_id) if user_id else None,
                           effective_chat=SimpleNamespace(id=chat_id, type=chat_type) if chat_id else None,
                           callback_query=object() if callback else None, message=None if callback else object())


def test_guard_blocks_and_logs(auth, tmp_path):
    log = tmp_path / "sec.log"
    guard = make_guard(auth, log)
    with pytest.raises(ApplicationHandlerStop):
        asyncio.run(guard(_update(999, 999, "private", callback=True), None))
    entry = json.loads(log.read_text())
    assert entry["user_id"] == 999 and entry["kind"] == "callback_query"
    assert asyncio.run(guard(_update(111, 111, "private"), None)) is None
    assert len(log.read_text().splitlines()) == 1


def test_registry_tokens_short_and_resolvable():
    r = CallbackRegistry(max_entries=3)
    t = r.put("start", Path("/x/a"))
    assert len(t) <= 12 and r.get(t) == ("start", Path("/x/a"))
    assert r.get("nope") is None


def test_registry_evicts_oldest():
    r = CallbackRegistry(max_entries=3)
    toks = [r.put("start", f"/x/{i}") for i in range(4)]
    assert r.get(toks[0]) is None and r.get(toks[3]) == ("start", "/x/3")


def test_parse_callback():
    assert parse_callback("g:0:2") == ("g", ["0", "2"])
    assert parse_callback("m:resume") == ("m", ["resume"])
    assert parse_callback("x" * 70) is None
    assert parse_callback("") is None and parse_callback(None) is None


def _buttons(kb):
    return [b for row in kb.inline_keyboard for b in row]


def test_main_menu_has_five_actions():
    assert {b.callback_data for b in _buttons(main_menu_keyboard())} == {
        "m:resume", "m:new", "m:status", "m:stop", "m:clean"}


def test_groups_keyboard(roots):
    btns = _buttons(groups_keyboard(roots))
    assert [b.callback_data for b in btns] == ["g:0:0", "g:1:0", "g:c", "m:menu"]
    assert btns[0].text.startswith("🏠") and btns[1].text.startswith("🏛")


def test_projects_keyboard_callback_data_under_64_bytes_and_paginated(roots):
    projects = [roots[0] / ("p" * 60 + str(i)) for i in range(20)]
    r = CallbackRegistry()
    kb = projects_keyboard(projects, root_index=0, page=0, page_size=8, registry=r)
    btns = _buttons(kb)
    assert all(len(b.callback_data.encode()) <= 64 for b in btns)
    assert sum(b.text.startswith("📁") for b in btns) == 8
    assert any(b.callback_data == "g:0:1" for b in btns) and not any(b.text == "◀" for b in btns)
    first = next(b for b in btns if b.text.startswith("📁"))
    assert r.get(first.callback_data.split(":", 1)[1]) == ("start", projects[0])


def test_projects_keyboard_last_page(roots):
    projects = [roots[0] / f"p{i}" for i in range(20)]
    btns = _buttons(projects_keyboard(projects, root_index=1, page=2, page_size=8, registry=CallbackRegistry()))
    assert sum(b.text.startswith("📁") for b in btns) == 4
    assert any(b.callback_data == "g:1:1" for b in btns) and not any(b.text == "▶" for b in btns)


def test_interpret_custom_input(roots, monkeypatch, tmp_path):
    (roots[0] / "calify").mkdir()
    assert interpret_custom_input(f"{roots[0]}/calify", roots) == ("path", (roots[0] / "calify").resolve())
    assert interpret_custom_input("  nuevo-repo ", roots) == ("name", "nuevo-repo")
    for bad in ["../x", f"{roots[0]}/../muni", "/etc", "a b", "x;rm"]:
        with pytest.raises(PathNotAllowed):
            interpret_custom_input(bad, roots)


def _resume(**kw):
    base = {"hours": 12.0, "started": [], "already_running": [], "limit_reached": [], "skipped": [],
            "memory": {"available_mb": 1024, "total_mb": 2048}}
    base.update(kw)
    return base


def test_format_resume_report_escapes_and_sections():
    item = {"path": "/h/Dev/personal/<b>x", "label": "personal/<b>x", "last_activity": "", "ago_minutes": 135,
            "running": False, "window_id": "@1"}
    txt = format_resume_report(_resume(started=[item], already_running=[{**item, "ago_minutes": 5}],
                                       skipped=[{"source": "/secreto/ruta", "reason": "fuera-de-raiz"}]), "xeon-x99")
    assert "&lt;b&gt;x" in txt and "<b>x" not in txt.replace("<b>personal/&lt;b&gt;x</b>", "")
    assert "Levantadas ahora:" in txt and "Ya corrían:" in txt and "Tope alcanzado:" not in txt
    assert "hace 2 h 15 min" in txt and "hace 5 min" in txt
    assert "RAM libre: 1024 MB de 2048 MB" in txt and "Descartados: 1" in txt
    assert "/secreto/ruta" not in txt and "/h/Dev" not in txt


def test_format_resume_report_empty():
    txt = format_resume_report(_resume(hours=6.0), "xeon-x99")
    assert "No hay proyectos con actividad en las últimas 6 h." in txt and "RAM libre" in txt


def test_format_start():
    ok = format_start({"status": "started", "label": "muni/rrhh", "path": "/p", "window_id": "@3"}, "xeon-x99")
    assert ok == ("✅ Sesión lista en <code>xeon-x99</code> para <b>muni/rrhh</b>. "
                  "Abre la app de Claude → Remote Control.")
    assert "ya estaba corriendo" in format_start({"status": "already_running", "label": "a", "path": "/p",
                                                  "window_id": "@1"}, "h")
    assert "Tope" in format_start({"status": "limit_reached", "label": "a", "path": "/p", "window_id": None}, "h")


def test_format_status():
    st = {"session": "rc-fleet", "max_sessions": 12, "memory": {"available_mb": 10, "total_mb": 20},
          "windows": [{"window_id": "@1", "name": "a", "path": "/p/a", "label": "personal/a", "pid": 42, "dead": False,
                       "rss_mb": 300, "uptime_minutes": 7},
                      {"window_id": "@2", "name": "b", "path": None, "label": None, "pid": 43, "dead": True,
                       "rss_mb": 0, "uptime_minutes": None}]}
    txt = format_status(st)
    assert "(1/12)" in txt and "personal/a" in txt and "PID 42" in txt and "300 MB" in txt and "💀" in txt


def test_main_without_token_exits_2(tmp_path, capsys):
    env = tmp_path / "env"
    env.write_text("TELEGRAM_ALLOWED_USER_ID=1\n")
    assert main(["--env-file", str(env)]) == 2
    assert "TELEGRAM_BOT_TOKEN" in capsys.readouterr().err
```

Nota para `test_main_without_token_exits_2`: el entorno del proceso de test no debe traer `TELEGRAM_BOT_TOKEN`; si el
`conftest.py` no lo garantiza, agregar en `tests/conftest.py` un fixture `autouse` que haga
`monkeypatch.delenv` de `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USER_ID` y `TELEGRAM_ALLOWED_CHAT_ID` (`raising=False`).

Verificación: `uv run pytest -q tests/test_bot.py` → verde; `uv run python -c "from xeon_rc.bot import build_application"`
→ sale 0.

## Tarea 4 — Humo de punta a punta sin Telegram

`tests/test_e2e_cli.py`: ejecuta la CLI real como subproceso con un tmux de socket propio no es posible sin cambiar la
CLI, así que el humo es: `subprocess.run([sys.executable, "-m", "xeon_rc.cli", "--help"])` sale 0, y
`[sys.executable, "-m", "xeon_rc.cli", "recent", "--json"]` con `HOME` temporal (sin `~/.claude/projects`) y
`ALLOWED_ROOTS` a dos carpetas temporales devuelve JSON con `"projects": []` y sale 0. Para eso `cli.py` necesita
`if __name__ == "__main__": entrypoint()`.

```python
import json
import os
import subprocess
import sys


def test_cli_help():
    assert subprocess.run([sys.executable, "-m", "xeon_rc.cli", "--help"], capture_output=True).returncode == 0


def test_cli_recent_real_process(tmp_path):
    a, b = tmp_path / "p", tmp_path / "m"
    a.mkdir()
    b.mkdir()
    env = {**os.environ, "HOME": str(tmp_path), "ALLOWED_ROOTS": f"{a}:{b}"}
    env.pop("TELEGRAM_BOT_TOKEN", None)
    r = subprocess.run([sys.executable, "-m", "xeon_rc.cli", "recent", "--json"], env=env,
                       capture_output=True, text=True)
    assert r.returncode == 0, r.stderr
    assert json.loads(r.stdout)["projects"] == []
```

Verificación: `uv run pytest -q` (suite completa) verde.

## Criterios de aceptación

- `uv run pytest -q` verde; `uv run ruff check .` limpio; `grep -rn "shell=True\|os.system\|os.popen" src/` vacío.
- Ningún mensaje de Telegram ni salida de CLI imprime el token; el bot no manda rutas de `skipped`.
- Commit local por tarea con `git commit --only -- <rutas>`, mensajes en español, sin atribución a IA. Sin push.
- `verificar.sh` para tareas 1–4 y `final` (suite + ruff + escáneres si existen; si no, registrarlo).

## Fuera de alcance

- Cambiar `config.py`, `paths.py`, `session_scanner.py`, `procinfo.py`, `tmux_manager.py`, `pane.py` (si hace falta,
  escribir `bloqueo.md` con el motivo y no tocarlos). Despliegue real, token real, push.

PLAN_LISTO
