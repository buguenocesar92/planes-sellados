# Plan rc-guard-test — test de regresión del registro del guard del bot

Mismo worktree y rama que `rc-pulido` (`feat/rc-pulido`). **No hacer push.** Solo se agrega un test; no se cambia código
de `src/` salvo que el test revele un fallo real (entonces el mínimo para pasarlo).

## Diagnóstico

- En `develop` (`git show develop:src/xeon_rc/bot.py`, línea 372) el guard se construía como
  `TypeHandler(Update, make_guard(...), group=-1)`: `TypeHandler` no acepta `group` en PTB 22.8, así que
  `build_application` lanzaba `TypeError` y el bot no arrancaba. `rc-pulido` (commit `ec413b6`) lo corrigió pasando
  `group=-1` a `application.add_handler`. Ningún test llama a `build_application`, por eso nadie lo vio.
- El guard es la única barrera de acceso (whitelist user+chat): su registro en el grupo -1 debe quedar fijado por test.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un test de regresión.

## Tarea 1 — `tests/test_bot_wiring.py`

```python
import asyncio
from types import SimpleNamespace

import pytest
from pydantic import SecretStr
from telegram.ext import ApplicationHandlerStop, CallbackQueryHandler, CommandHandler, MessageHandler, TypeHandler

from xeon_rc.bot import build_application
from xeon_rc.service import Fleet
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


def _app(settings):
    s = settings.model_copy(update={"telegram_allowed_user_id": 1, "telegram_bot_token": SecretStr("1" + ":" + "x")})
    return build_application(s, Fleet(s, TmuxManager(s, caps=ClaudeCaps(False, False, False))))


def test_build_application_does_not_raise_and_guard_is_first(settings):
    app = _app(settings)
    guards = app.handlers.get(-1, [])
    assert len(guards) == 1 and isinstance(guards[0], TypeHandler)
    assert "make_guard" in guards[0].callback.__qualname__
    intruso = SimpleNamespace(effective_user=SimpleNamespace(id=999), effective_chat=SimpleNamespace(id=999, type="private"),
                              callback_query=None, message=object())
    with pytest.raises(ApplicationHandlerStop):
        asyncio.run(guards[0].callback(intruso, None))
    tipos = {type(h) for h in app.handlers.get(0, [])}
    assert {CommandHandler, CallbackQueryHandler, MessageHandler} <= tipos
    assert min(app.handlers) == -1


def test_build_application_registers_error_handler(settings):
    assert len(_app(settings).error_handlers) >= 1
```

Evidencia del rojo (registrar con `verificar.sh rc-guard-test 1 --rojo '<cmd>'`): el mismo test contra el `bot.py` de
`develop` debe fallar. Comando:
`git worktree add -q /tmp/wt-guard-rojo develop && cp tests/test_bot_wiring.py /tmp/wt-guard-rojo/tests/ && uv run --directory /tmp/wt-guard-rojo pytest -q tests/test_bot_wiring.py > /tmp/guard-rojo.txt 2>&1; git worktree remove --force /tmp/wt-guard-rojo; grep -q "unexpected keyword argument 'group'" /tmp/guard-rojo.txt && exit 1 || exit 0`
(sale 1 —rojo válido— solo si el fallo es exactamente el `TypeError` por `group`; cualquier otra causa sale 0 y `--rojo` lo marca como rojo inválido).

Nota sobre la crítica de DeepSeek: las objeciones «fixture `settings` no declarada» y «`verificar.sh` no documentado» son
falsos positivos (la fixture está en `tests/conftest.py` desde `rc-base` y `verificar.sh` es
`~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`); las otras dos se aplicaron arriba.
Verde: `verificar.sh rc-guard-test 1 'uv run pytest -q tests/test_bot_wiring.py'`.

## Tarea 2 — Guard fail-closed y estado global de structlog en tests (replan tras `bloqueo.md`)

Diagnóstico (verificado por el constructor y por el arquitecto):
- `tests/test_bot_robustez.py::test_main_hides_rejected_token` llama a `bot.main` → `_configurar_log()`
  (`src/xeon_rc/bot.py:835-845`) configura structlog **global** con `PrintLoggerFactory(file=sys.stderr)` y
  `cache_logger_on_first_use=True` usando el stderr capturado de ese test, que luego se cierra. El test siguiente que
  pasa por `_log.warning` revienta con `ValueError: I/O operation on closed file`.
- **Eso destapa un fallo de seguridad**: en `make_guard` (`bot.py`, función `guard`), `log_denied(...)` y `_log.warning(...)`
  corren **antes** de `raise ApplicationHandlerStop`. Si cualquiera lanza (disco lleno, permisos de `security.log`,
  stderr cerrado), sale otra excepción y PTB 22.8 (`telegram/ext/_application.py:1324-1327`) la manda a
  `process_error` y **sigue con los grupos siguientes**: el update no autorizado llega a los handlers. Falla abierto.

Cambios:
- `make_guard.guard`: si no está autorizado, el registro va en `try: … except Exception: pass` y el
  `raise ApplicationHandlerStop` va fuera (o en `finally`) de modo que **siempre** se lanza. El cálculo de
  `is_authorized` tampoco puede dejar pasar por excepción: si `is_authorized` lanza, se trata como no autorizado.
- `tests/conftest.py`: fixture `autouse` que tras cada test llama a `structlog.reset_defaults()`.

Test nuevo en `tests/test_bot_wiring.py`:

```python
def test_guard_fails_closed_when_logging_breaks(settings, monkeypatch):
    from xeon_rc import bot

    s = settings.model_copy(update={"telegram_allowed_user_id": 1})
    guard = bot.make_guard(s, s.state_dir / "security.log")

    def roto(*a, **k):
        raise OSError("disco lleno")

    monkeypatch.setattr(bot, "log_denied", roto)
    monkeypatch.setattr(bot._log, "warning", roto, raising=False)
    intruso = SimpleNamespace(effective_user=SimpleNamespace(id=999), effective_chat=SimpleNamespace(id=999, type="private"),
                              callback_query=None, message=object())
    with pytest.raises(ApplicationHandlerStop):
        asyncio.run(guard(intruso, None))


def test_guard_fails_closed_when_authorization_raises(settings, monkeypatch):
    from xeon_rc import bot

    s = settings.model_copy(update={"telegram_allowed_user_id": 1})
    monkeypatch.setattr(bot, "is_authorized", lambda *a, **k: (_ for _ in ()).throw(RuntimeError("x")))
    guard = bot.make_guard(s, s.state_dir / "security.log")
    intruso = SimpleNamespace(effective_user=SimpleNamespace(id=1), effective_chat=SimpleNamespace(id=1, type="private"),
                              callback_query=None, message=object())
    with pytest.raises(ApplicationHandlerStop):
        asyncio.run(guard(intruso, None))
```

Si `bot._log` es un proxy de structlog sin atributo `warning` parcheable, parchear en su lugar `bot._log` entero con un
objeto cuyo `warning` lance (`monkeypatch.setattr(bot, "_log", SimpleNamespace(warning=roto, info=roto))`).

Verificación: rojo de los dos tests nuevos antes del cambio (`--rojo`), luego `uv run pytest -q` (suite completa, sin
`--deselect`) → verde.

## Criterios de aceptación

- `uv run pytest -q` verde, `uv run ruff check .` limpio. Commit con `git commit --only -- tests/test_bot_wiring.py`
  (antes `git add -- tests/test_bot_wiring.py`), en español, sin atribución a IA. `verificar.sh` tarea 1 y `final`
  (suite + ruff).

## Fuera de alcance

- Cualquier otro cambio fuera de `make_guard`, `tests/conftest.py` y `tests/test_bot_wiring.py`.

PLAN_LISTO
