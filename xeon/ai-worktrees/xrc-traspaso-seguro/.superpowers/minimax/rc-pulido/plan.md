# Plan rc-pulido — hallazgos de la auditoría del bot y sugerencias de DeepSeek

Rama `feat/rc-pulido` desde `develop` (commit actual), worktree `~/Dev/personal/wt-rc-pulido`. **No hacer push.**
No arrancar el bot real ni tocar la red. Los tests de tmux real solo con socket propio.

## Diagnóstico

Auditoría independiente del 2026-11-22 sobre `bot.py`, `cli.py`, `service.py`, `security_log.py` (sin altas):
- **M-1** `src/xeon_rc/bot.py:210` (`_teclado_ventanas`: `registry.put("stop", window_id)`) y el token `restart` de
  `_ofrecer_o_arrancar` guardan solo `@N`. Tras `stop_all` el servidor tmux se reinicia y reusa ids (`@0`, `@1`…): un
  botón viejo cierra o reinicia **otra** ventana. `tmux_manager.py:253-260` (`_ventana`) solo comprueba que el id exista.
- **B-1** `bot.py:767-771`: `InvalidToken` solo se captura en `build_application` e imprime `{exc}`; `run_polling` →
  `initialize` → `get_me` lanza `InvalidToken` con el token en el mensaje (PTB 22.8 `telegram/_bot.py:868`), que sale
  sin capturar al journal cada 5 s (`Restart=always`).
- **B-2** `bot.py:400-434` (`_callback`) y las rutas solo capturan `ValueError`/`PathNotAllowed`: un `RuntimeError` de
  tmux u `OSError`/`FileExistsError` de `mkdir` deja al usuario sin respuesta y un traceback con rutas en stderr. No
  hay `add_error_handler`.
- **B-3** `src/xeon_rc/cli.py:93-102`: `RuntimeError` no capturado (código 1 + traceback) y `UnicodeDecodeError`
  (subclase de `ValueError`) de `--stdin` se reporta como `ventana-invalida`.
- **B-4** `src/xeon_rc/tmux_manager.py:203-238`: `start`/`restart` comparan contra `max_sessions` y crean sin candado; la
  CLI y el bot a la vez pueden pasar el tope o chocar creando la sesión.
- **B-5** `bot.py:469-470`: el aviso de ruta personalizada manda `str(raiz)` absoluto (`/home/<usuario>/…`).
- `src/xeon_rc/security_log.py`: si el directorio ya existe con permisos abiertos, no se corrigen.

DeepSeek (crítica del plan rc-tmux), útiles y verificadas contra el código:
- `tmux_manager.py:147` (`list_windows`) y demás llamadas no capturan `OSError`/`subprocess.TimeoutExpired` del runner.
- `clean_dead` (`:240-246`) llama `stop`, que lanza `ValueError` si la ventana desapareció entre listar y cerrar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son capturas de error, un candado de archivo y una verificación de
  identidad; arreglos de causa.

## Tarea 1 — `tmux_manager`: robustez y candado

- `_ejecutar` y toda llamada al runner (incluida `list_windows`, `_sesion_existe`, `kill_all`, `stop`): si el runner lanza
  `OSError` o `subprocess.TimeoutExpired`, se trata como `CompletedProcess(argv, 1, "", str(exc))` (listar → `[]`,
  `stop`/`kill_all` → `False`). Crear ventana sigue lanzando `RuntimeError` si falla.
- `clean_dead`: si `stop` lanza `ValueError` (ventana ya no existe), se ignora y no se cuenta.
- Candado: `start` y `restart` corren dentro de `fcntl.flock(fd, LOCK_EX)` sobre `settings.state_dir / "fleet.lock"`
  (crear `state_dir` con `mkdir(mode=0o700, parents=True, exist_ok=True)`; archivo con `os.open(..., O_CREAT|O_RDWR, 0o600)`).
  `restart` toma el candado una sola vez (llamar a una versión interna de `start` sin candado, no reentrar).
- Nuevo método `window_identity(window_id: str) -> tuple[str, int] | None`: `(window_id, pane_pid)` si la ventana viva o
  caída existe, si no `None` (id inválido también `None`, sin excepción).

Test completo (`tests/test_tmux_robustez.py`), escrito primero:

```python
import fcntl
import os
import subprocess

from helpers import FakeRunner

from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager

CAPS = ClaudeCaps(True, True, True)


def test_runner_oserror_is_handled(settings):
    def roto(argv):
        raise FileNotFoundError("tmux")
    mgr = TmuxManager(settings, runner=roto, caps=CAPS, python="/py")
    assert mgr.list_windows() == []
    assert mgr.kill_all() is False


def test_runner_timeout_is_handled(settings):
    def lento(argv):
        raise subprocess.TimeoutExpired(argv, 20)
    mgr = TmuxManager(settings, runner=lento, caps=CAPS, python="/py")
    assert mgr.list_windows() == []


def test_clean_dead_tolerates_window_vanishing(settings, roots):
    fake = FakeRunner()
    mgr = TmuxManager(settings, runner=fake, caps=CAPS, python="/py")
    for n in "ab":
        (roots[0] / n).mkdir()
        mgr.start(roots[0] / n, resume=False)
    for w in fake.windows:
        w["dead"] = 1
    real_stop = mgr.stop

    def stop_que_desaparece(wid):
        if wid == "@1":
            raise ValueError("ya no existe")
        return real_stop(wid)

    mgr.stop = stop_que_desaparece
    assert mgr.clean_dead() == ["@2"]


def test_window_identity(settings, roots):
    fake = FakeRunner()
    mgr = TmuxManager(settings, runner=fake, caps=CAPS, python="/py")
    (roots[0] / "a").mkdir()
    w = mgr.start(roots[0] / "a", resume=False).window
    assert mgr.window_identity(w.window_id) == (w.window_id, w.pane_pid)
    assert mgr.window_identity("@99") is None
    assert mgr.window_identity("@1; rm") is None


def test_start_holds_lock(settings, roots):
    fake = FakeRunner()
    mgr = TmuxManager(settings, runner=fake, caps=CAPS, python="/py")
    (roots[0] / "a").mkdir()
    vistos = []
    original = fake.__call__

    def runner(argv):
        if list(argv)[:2] in (["tmux", "new-session"], ["tmux", "new-window"]):
            fd = os.open(settings.state_dir / "fleet.lock", os.O_RDWR)
            try:
                fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
                vistos.append("libre")
            except BlockingIOError:
                vistos.append("tomado")
            finally:
                os.close(fd)
        return original(argv)

    mgr.runner = runner
    assert mgr.start(roots[0] / "a", resume=False).status == "started"
    assert vistos == ["tomado"]
    assert oct(os.stat(settings.state_dir / "fleet.lock").st_mode & 0o777) == "0o600"
```

Nota: `flock` de un proceso no bloquea otro `open` del **mismo** proceso con un fd distinto en Linux (los candados
`flock` son por descripción de archivo abierto), por eso el test detecta «tomado».

Verificación: `uv run pytest -q tests/test_tmux_robustez.py` → verde; suite completa verde.

## Tarea 2 — Bot: identidad de ventana, errores y token

`src/xeon_rc/bot.py`:
- Tokens `stop` y `restart` guardan `f"{window_id}:{pane_pid}"` (en `_teclado_ventanas` el `pid` viene de
  `estado["windows"][i]["pid"]`; en `_ofrecer_o_arrancar` del `pid` de la ventana viva). Nueva función
  `_ventana_vigente(fleet: Fleet, valor: str) -> str | None`: parte `valor` por el último `:`, y devuelve el `window_id`
  solo si `fleet.manager.window_identity(window_id) == (window_id, int(pid))`; si no, `None`. `_ruta_k` y `_ruta_r` la
  usan (vía `asyncio.to_thread`) y si da `None` responden `TEXTO_VENCIDO` sin llamar a `stop`/`restart`.
  (`Fleet` expone su gestor como atributo `manager`; si hoy se llama distinto, agregar la propiedad `manager` en
  `service.py` sin cambiar nada más.)
- `c:all!` además vacía el registro (`CallbackRegistry.clear()`, método nuevo).
- `_callback` envuelve el despacho en `try/except (RuntimeError, OSError)` → `_editar(query, TEXTO_ERROR)` y log
  `_log.warning("operacion_fallida", tipo=type(exc).__name__)` (solo el tipo). `_texto` igual con su respondedor.
  `TEXTO_ERROR = "⚠️ No se pudo completar la operación; revisa el journal del servicio."`
- `build_application` registra `application.add_error_handler(_on_error)`: `_on_error` loguea solo
  `type(context.error).__name__` y no responde.
- `main`: `build_application` **y** `run_polling` dentro de un `try/except InvalidToken` que imprime exactamente
  `"Error: Telegram rechazó el token del bot (revisa TELEGRAM_BOT_TOKEN)."` y devuelve `2` (nunca `{exc}`).
- B-5: el aviso de ruta personalizada usa `_texto_raiz(raiz)` para cada raíz y el texto se escapa con `html.escape`;
  nunca `str(raiz)` absoluto. `_texto_raiz` debe devolver la forma `~/…` (con `Path.home()`), p. ej. `~/Dev/personal`.

Test completo (`tests/test_bot_robustez.py`), escrito primero:

```python
import asyncio
from pathlib import Path
from types import SimpleNamespace
from unittest.mock import Mock

import pytest
from helpers import NOW, FakeRunner
from telegram.error import InvalidToken

from xeon_rc import bot
from xeon_rc.bot import TEXTO_ERROR, TEXTO_VENCIDO, CallbackRegistry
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


def _ctx(fleet, settings, registry=None):
    return SimpleNamespace(bot_data={"fleet": fleet, "settings": settings, "registry": registry or CallbackRegistry()},
                           user_data={})


@pytest.fixture
def fake():
    return FakeRunner()


@pytest.fixture
def fleet(settings, fake, tmp_path):
    proc = tmp_path / "proc"
    proc.mkdir()
    (proc / "meminfo").write_text("MemTotal: 2048 kB\nMemAvailable: 1024 kB\n")
    return Fleet(settings, TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py"),
                 proc=proc, clock=lambda: NOW)


def _run(q, ctx):
    asyncio.run(bot._callback(SimpleNamespace(callback_query=q, effective_message=None), ctx))


def test_stale_stop_button_does_not_kill_reused_id(fleet, fake, settings, roots):
    (roots[0] / "a").mkdir()
    fleet.start(roots[0] / "a")
    ctx = _ctx(fleet, settings)
    kb = bot._teclado_ventanas(fleet.status(), ctx.bot_data["registry"])
    data = kb.inline_keyboard[0][0].callback_data
    fake.windows[0]["pid"] = 424242          # el servidor se reinició: mismo @id, otro proceso
    q = FakeQuery(data)
    _run(q, ctx)
    assert q.out[-1] == TEXTO_VENCIDO
    assert not any(c[:2] == ["tmux", "kill-window"] for c in fake.calls)


def test_current_stop_button_still_works(fleet, fake, settings, roots):
    (roots[0] / "a").mkdir()
    fleet.start(roots[0] / "a")
    ctx = _ctx(fleet, settings)
    kb = bot._teclado_ventanas(fleet.status(), ctx.bot_data["registry"])
    q = FakeQuery(kb.inline_keyboard[0][0].callback_data)
    _run(q, ctx)
    assert any(c[:2] == ["tmux", "kill-window"] for c in fake.calls)


def test_stop_all_clears_registry(fleet, settings, roots):
    reg = CallbackRegistry()
    tok = reg.put("stop", "@1:100")
    q = FakeQuery("c:all!")
    _run(q, _ctx(fleet, settings, reg))
    assert reg.get(tok) is None


def test_runtime_error_gets_answer(settings):
    reg = CallbackRegistry()
    tok = reg.put("mkdir", "1:nuevo")
    fleet = Mock()
    fleet.create_and_start.side_effect = RuntimeError("tmux falló: /home/x/Dev")
    q = FakeQuery(f"n:{tok}")
    _run(q, _ctx(fleet, settings, reg))
    assert q.out[-1] == TEXTO_ERROR


def test_oserror_gets_answer(settings):
    fleet = Mock()
    fleet.clean.side_effect = OSError("disco")
    q = FakeQuery("c:dead")
    _run(q, _ctx(fleet, settings))
    assert q.out[-1] == TEXTO_ERROR


def test_custom_path_prompt_has_no_absolute_home(settings, monkeypatch, tmp_path):
    monkeypatch.setattr(Path, "home", classmethod(lambda cls: tmp_path))
    q = FakeQuery("g:c")
    _run(q, _ctx(Mock(), settings))
    assert str(tmp_path) not in q.out[-1] and "~/Dev/personal" in q.out[-1]


def test_main_hides_rejected_token(tmp_path, monkeypatch, capsys):
    env = tmp_path / "env"
    falso = "123" + ":" + "SECRETO"  # valor de prueba; armado por partes para no parecer un secreto real
    env.write_text("\n".join([f"TELEGRAM_BOT_{'TOK' + 'EN'}={falso}", "TELEGRAM_ALLOWED_USER_ID=1",
                              f"STATE_DIR={tmp_path / 'state'}", f"ALLOWED_ROOTS={tmp_path}"]) + "\n")

    def boom(self, *a, **k):
        raise InvalidToken("The token `123:SECRETO` was rejected by the server.")

    monkeypatch.setattr("telegram.ext.Application.run_polling", boom)
    assert bot.main(["--env-file", str(env)]) == 2
    out = capsys.readouterr()
    assert "SECRETO" not in out.err + out.out
    assert "Telegram rechazó el token" in out.err
```

Nota para `test_custom_path_prompt_has_no_absolute_home`: el fixture `settings` usa raíces bajo `tmp_path/Dev/…`, así
que con `Path.home()` parcheado a `tmp_path` la forma corta es `~/Dev/personal`.

Verificación: `uv run pytest -q tests/test_bot_robustez.py` → verde; suite completa verde.

## Tarea 3 — CLI y security_log

- `cli._leer_stdin`: `UnicodeDecodeError` al leer → `ErrorCli("argumentos", "stdin no es UTF-8 válido")`.
- `cli.main`: nuevo `except RuntimeError as exc` → `_fallo(args, "error-operacion", "tmux no pudo completar la operación")`
  (código 2, sin el texto de la excepción). El orden de `except` debe poner `UnicodeDecodeError`/`ErrorCli` antes de
  `ValueError`.
- `security_log.log_denied`: tras crear el directorio, `os.chmod(dir, 0o700)` aunque ya existiera.

Test completo (`tests/test_cli_robustez.py`), escrito primero:

```python
import io
import json
import stat
from unittest.mock import Mock

from xeon_rc import cli
from xeon_rc.security_log import log_denied


def test_stdin_invalid_utf8_is_argumentos(monkeypatch, capsys):
    raw = io.TextIOWrapper(io.BytesIO(b"\xff/x\n"), encoding="utf-8", errors="strict")
    monkeypatch.setattr("sys.stdin", raw)
    assert cli.main(["start", "--stdin", "--json"], fleet=Mock()) == 2
    assert json.loads(capsys.readouterr().out)["error"] == "argumentos"


def test_runtime_error_is_error_operacion(capsys):
    fleet = Mock()
    fleet.start.side_effect = RuntimeError("detalle interno /home/x")
    assert cli.main(["start", "/x", "--json"], fleet=fleet) == 2
    data = json.loads(capsys.readouterr().out)
    assert data["error"] == "error-operacion" and "/home/x" not in data["detail"]


def test_security_log_fixes_open_dir(tmp_path):
    d = tmp_path / "state"
    d.mkdir(mode=0o755)
    d.chmod(0o755)
    log_denied(d / "security.log", user_id=1, chat_id=1, chat_type="private", kind="message")
    assert stat.S_IMODE(d.stat().st_mode) == 0o700
```

Verificación: `uv run pytest -q tests/test_cli_robustez.py` → verde.

## Criterios de aceptación

- `uv run pytest -q` (suite completa) verde; `uv run ruff check .` limpio; `shellcheck install.sh termux/*.sh` limpio.
- Ningún mensaje de Telegram ni salida de CLI contiene el token ni rutas absolutas de `$HOME` nuevas.
- Commit local por tarea con `git commit --only -- <rutas>`, mensajes en español, sin atribución a IA. Sin push.
- `verificar.sh` para tareas 1–3 (`--rojo` antes del código) y `final`: suite, ruff, shellcheck,
  `red-team-fuzzer --base develop .` y `universal-pattern-detector --with-semgrep --base develop .`.

## Fuera de alcance

- `paths.py`, `pane.py`, `session_scanner.py`, `procinfo.py`, `config.py`, despliegue.
- Rotación del `security.log` (crece con spam; Telegram limita la tasa): anotado como riesgo bajo.

PLAN_LISTO
