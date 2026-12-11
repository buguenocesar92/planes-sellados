# Plan rc-confianza-fix — hallazgos de la auditoría del diálogo de confianza (H1–H6)

Rama `feat/rc-confianza-fix` desde `develop`, worktree `~/Dev/personal/wt-rc-confianza-fix`. **No hacer push.**
En paralelo corre `feat/rc-cicd` (toca `.github/`, `scripts/`, `deploy/`, `install.sh`, `tests/test_install.py`,
README «CI/CD»): no tocar esos archivos.

## Diagnóstico (auditoría independiente del delta `v0.1.0..develop`, 2026-11-22)

- **H1 (media)** `src/xeon_rc/tmux_manager.py:265`: `pending_trust` captura con `-S -40` (40 líneas de historial) y
  `TRUST_RE` (`:44`) acepta el diálogo en cualquier línea. Si el diálogo no se borra al contestar, sigue «pendiente» y una
  segunda respuesta (doble toque, ✅ y luego ❌) teclea `y`/`n` + Enter dentro de la sesión ya arrancada. Reproducido con un
  pane que no muestra lo tecleado. Además el botón no caduca al usarse: `src/xeon_rc/bot.py:709` usa `_entrada` →
  `registry.get`, y ✅/❌ comparten la misma clave del registro (`bot.py:260`).
- **H2 (media)** `src/xeon_rc/config.py:73`: `tmux_socket` está en `_empty_is_unset`, así que `TMUX_SOCKET=` vacío deja
  `None` y la flota pasa al servidor tmux **por defecto** (el de `claude-rc`). Antes fallaba cerrado. Error del plan
  `rc-residuos`.
- **H3 (baja)** `src/xeon_rc/service.py:215-229` (`Fleet.trust`): con `accept=False` la ventana sigue viva; con
  `--resume-first` el pane relanza `claude` con el mismo pid y el diálogo vuelve, de modo que un ✅ viejo seguiría valiendo.
- **H4 (baja)** `src/xeon_rc/paths.py:23-25` (`_caracteres_peligrosos`): pasan los caracteres de formato/dirección
  (U+202E, U+2066–2069, U+200B), los C1 (U+0080–009F) y U+2028/2029; una subcarpeta con esos caracteres se mostraría
  como otro proyecto en el botón «Confiar en …».
- **H5 (baja)** `src/xeon_rc/cli.py:278-281`: el renglón humano recomienda `rc-fleet trust @N --accept` sin `--pid`.
- **H6 (baja)** `src/xeon_rc/security_log.py:38`: una sola copia `.1`; quien escriba miles de mensajes borra el rastro.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son validaciones y ajustes puntuales.

## Tarea 1 — Gestor: solo la pantalla visible y el diálogo como última línea

`tmux_manager.py`:
- `pending_trust`: `["tmux", …, "capture-pane", "-p", "-J", "-t", window_id]` (**sin** `-S`). El diálogo cuenta solo si
  la **última línea no vacía** de la captura cumple `^Trust .+\? \[y/N\]\s*$`.
- `answer_trust` sigue revalidando `pending_trust` dentro del candado justo antes de `send-keys`.

Test completo (`tests/test_confianza_fix_manager.py`), escrito primero:

```python
import pytest
from helpers import TRUST_SCREEN, FakeRunner

from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


@pytest.fixture
def setup(settings, roots):
    fake = FakeRunner()
    mgr = TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py")
    (roots[0] / "a").mkdir()
    w = mgr.start(roots[0] / "a", resume=False).window
    return fake, mgr, w


def test_capture_is_visible_screen_only(setup):
    fake, mgr, w = setup
    fake.windows[0]["screen"] = TRUST_SCREEN
    assert mgr.pending_trust(w.window_id) is True
    cap = [c for c in fake.calls if c[:2] == ["tmux", "capture-pane"]][-1]
    assert "-S" not in cap


@pytest.mark.parametrize("screen", [
    "Trust /x/a? [y/N] y\nrespuesta\n",
    "Trust /x/a? [y/N] \nRemote Control activo\n",
    "Trust /x/a? [y/N] \n\nalgo más\n\n",
])
def test_prompt_must_be_last_non_empty_line(setup, screen):
    fake, mgr, w = setup
    fake.windows[0]["screen"] = screen
    assert mgr.pending_trust(w.window_id) is False
    assert mgr.answer_trust(w.window_id, True) is False
    assert not any(c[:2] == ["tmux", "send-keys"] for c in fake.calls)


def test_prompt_last_line_with_trailing_blank_lines(setup):
    fake, mgr, w = setup
    fake.windows[0]["screen"] = "intro\nTrust /x/a? [y/N] \n\n\n"
    assert mgr.pending_trust(w.window_id) is True
```

Verificación: `uv run pytest -q tests/test_confianza_fix_manager.py` → verde; suite completa verde.

## Tarea 2 — Bot y servicio: respuesta de un solo uso; rechazar cierra

- `bot.py`: las rutas `t:` y `u:` toman la entrada con `registry.pop(...)` (no `get`); como ✅ y ❌ comparten la misma
  clave, usar uno anula el otro. Si la clave no está (ya usada o vencida) → `TEXTO_VENCIDO` sin tocar tmux.
- `service.py` (`Fleet.trust`): con `accept=False`, tras contestar (haya o no diálogo) cierra la ventana con
  `stop(window_id, expected_pid=…)` y el resultado agrega `"closed": bool`. Con `accept=True` agrega `"closed": False`.
  La ruta `u:` del bot deja de llamar a `stop` por su cuenta (lo hace el servicio) y mantiene el texto `Cerrada sin confiar.`

Test completo (`tests/test_confianza_fix_bot.py`), escrito primero:

```python
import asyncio
from types import SimpleNamespace

import pytest
from helpers import NOW, TRUST_SCREEN, FakeRunner

from xeon_rc import bot
from xeon_rc.bot import TEXTO_VENCIDO, CallbackRegistry
from xeon_rc.service import Fleet
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


class FakeQuery:
    def __init__(self, data):
        self.data = data
        self.out = []

    async def answer(self, *a, **k):
        return None

    async def edit_message_text(self, text, reply_markup=None, **k):
        self.out.append(text)


@pytest.fixture
def env(settings, tmp_path, roots):
    proc = tmp_path / "proc"
    proc.mkdir()
    (proc / "meminfo").write_text("MemTotal: 2048 kB\nMemAvailable: 1024 kB\n")
    fake = FakeRunner()
    fake.default_screen = TRUST_SCREEN
    fleet = Fleet(settings, TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py"),
                  proc=proc, clock=lambda: NOW, trust_wait=0)
    ctx = SimpleNamespace(bot_data={"fleet": fleet, "settings": settings, "registry": CallbackRegistry()},
                          user_data={})
    (roots[0] / "a").mkdir()
    enviados = []

    async def enviar(texto, teclado):
        enviados.append((texto, teclado))

    asyncio.run(bot._ofrecer_o_arrancar(enviar, ctx, roots[0] / "a"))
    botones = {b.callback_data[0]: b.callback_data for row in enviados[-1][1].inline_keyboard for b in row}
    return fake, fleet, ctx, botones


def _run(q, ctx):
    asyncio.run(bot._callback(SimpleNamespace(callback_query=q, effective_message=None), ctx))


def _sent(fake):
    return [c for c in fake.calls if c[:2] == ["tmux", "send-keys"]]


def test_accept_twice_types_once(env):
    fake, fleet, ctx, b = env
    _run(FakeQuery(b["t"]), ctx)
    fake.windows[0]["screen"] = TRUST_SCREEN          # el diálogo sigue en pantalla (peor caso)
    q = FakeQuery(b["t"])
    _run(q, ctx)
    assert q.out[-1] == TEXTO_VENCIDO and len(_sent(fake)) == 1


def test_reject_after_accept_is_stale(env):
    fake, fleet, ctx, b = env
    _run(FakeQuery(b["t"]), ctx)
    q = FakeQuery(b["u"])
    _run(q, ctx)
    assert q.out[-1] == TEXTO_VENCIDO and len(_sent(fake)) == 1
    assert not any(c[:2] == ["tmux", "kill-window"] for c in fake.calls)


def test_service_reject_closes_window(env):
    fake, fleet, ctx, b = env
    w = fleet.status()["windows"][0]
    out = fleet.trust(w["window_id"], False, expected_pid=w["pid"])
    assert out["closed"] is True and out["answered"] is True
    assert any(c[:2] == ["tmux", "kill-window"] for c in fake.calls)


def test_service_accept_does_not_close(env):
    fake, fleet, ctx, b = env
    w = fleet.status()["windows"][0]
    out = fleet.trust(w["window_id"], True, expected_pid=w["pid"])
    assert out["closed"] is False
```

Verificación: `uv run pytest -q tests/test_confianza_fix_bot.py` → verde; suite completa verde (ajustar solo las
expectativas exactas de tests existentes de `trust` que comparen el dict completo, agregando `closed`).

## Tarea 3 — Config, rutas, CLI y registro

- `config.py`: sacar `tmux_socket` de `_empty_is_unset`; un `TMUX_SOCKET` vacío o de espacios vuelve a `"rc-fleet"`
  (igual que `claude_bin` vuelve a su defecto). `None` explícito por código sigue permitido (lo usan los tests).
- `paths.py` (`_caracteres_peligrosos`): además de lo actual, rechazar todo carácter con `unicodedata.category(c)` en
  `{"Cc", "Cf", "Zl", "Zp", "Co", "Cs"}`.
- `cli.py`: el renglón humano termina en `rc-fleet trust {ventana} --accept --pid {pid}` cuando hay pid (si no, como hoy).
  La línea de máquina (`^rc-fleet trust @N --accept --pid P$`) no cambia; los atajos de Termux no se tocan.
- `security_log.py`: conservar hasta **3** copias (`.1` la más nueva, `.3` la más vieja; al rotar, `.2`→`.3`, `.1`→`.2`,
  actual→`.1`). Cada copia conserva sus permisos.

Test completo (`tests/test_confianza_fix_varios.py`), escrito primero:

```python
import io

import pytest
from helpers import NOW, TRUST_SCREEN, FakeRunner

from xeon_rc import cli
from xeon_rc.config import Settings, load_settings
from xeon_rc.paths import PathNotAllowed, validate_project_path
from xeon_rc.security_log import log_denied
from xeon_rc.service import Fleet
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


def test_empty_tmux_socket_keeps_own_server(tmp_path):
    env = tmp_path / "env"
    env.write_text(f"ALLOWED_ROOTS={tmp_path}\nTMUX_SOCKET=\n")
    assert load_settings(env).tmux_socket == "rc-fleet"
    env.write_text(f"ALLOWED_ROOTS={tmp_path}\nTMUX_SOCKET=   \n")
    assert load_settings(env).tmux_socket == "rc-fleet"
    assert Settings(_env_file=None, allowed_roots=[str(tmp_path)], tmux_socket=None).tmux_socket is None


@pytest.mark.parametrize("ch", ["‮", "⁦", "​", "\u0085", " ", " ", "﻿"])
def test_rejects_unicode_format_and_separators(roots, ch):
    d = roots[0] / f"a{ch}b"
    d.mkdir()
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(d), roots)


def test_accented_names_still_allowed(roots):
    d = roots[0] / "señales-año"
    d.mkdir()
    assert validate_project_path(str(d), roots) == d.resolve()


def test_human_line_has_pid(settings, roots, tmp_path, capsys):
    proc = tmp_path / "proc"
    proc.mkdir()
    (proc / "meminfo").write_text("MemTotal: 2048 kB\nMemAvailable: 1024 kB\n")
    fake = FakeRunner()
    fake.default_screen = TRUST_SCREEN
    fleet = Fleet(settings, TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py"),
                  proc=proc, clock=lambda: NOW, trust_wait=0)
    (roots[0] / "a").mkdir()
    assert cli.main(["start", str(roots[0] / "a")], fleet=fleet) == 0
    humanas = [ln for ln in capsys.readouterr().out.splitlines() if ln.startswith("⚠")]
    assert humanas and all("--pid" in ln for ln in humanas)


def test_security_log_keeps_three_backups(tmp_path):
    f = tmp_path / "state" / "security.log"
    for _ in range(80):
        log_denied(f, user_id=9, chat_id=9, chat_type="private", kind="message", max_bytes=200)
    nombres = sorted(p.name for p in f.parent.iterdir())
    assert nombres == ["security.log", "security.log.1", "security.log.2", "security.log.3"]
```

Verificación: `uv run pytest -q tests/test_confianza_fix_varios.py` → verde; suite completa verde (los tests de
`rc-residuos` que afirman una sola copia `.1` o `TMUX_SOCKET=` vacío → `None` se ajustan a este plan: es el cambio
pedido, y el ajuste se documenta en el commit).

## Criterios de aceptación

- `uv run pytest -q` verde; `uv run ruff check .` limpio; `shellcheck termux/*.sh` limpio.
- README: en «Primera vez en un proyecto», que cada botón sirve una sola vez y que rechazar cierra la ventana.
- Commit local por tarea con `git commit --only -- <rutas>` (`git add` antes para archivos nuevos), en español, sin
  atribución a IA. Sin push.
- `verificar.sh` para tareas 1–3 (`--rojo` antes del código) y `final`: suite, ruff,
  `red-team-fuzzer --base develop .` y `universal-pattern-detector --with-semgrep --base develop .`.

## Fuera de alcance

- `.github/`, `scripts/`, `deploy/`, `install.sh` (carril `rc-cicd`). Termux.

PLAN_LISTO
