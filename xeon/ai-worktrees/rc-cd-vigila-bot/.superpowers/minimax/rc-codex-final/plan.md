# Plan rc-codex-final — tres defectos de la revisión final de Codex

Rama `feat/rc-codex-final` desde `develop`, worktree `~/Dev/personal/wt-rc-codex-final`. **No hacer push.** No arrancar
el bot real ni usar la red.

## Diagnóstico (revisión de Codex sobre `develop`, 2026-11-22)

1. **Media** — `src/xeon_rc/bot.py`, `_ruta_c`: el botón de confirmación `c:all!` es estático (no pasa por
   `CallbackRegistry`). Un mensaje viejo con «✅ Sí, cerrar todas» sigue ejecutando `fleet.stop_all()` aunque después se
   hayan abierto sesiones nuevas.
2. **Baja** — `src/xeon_rc/tmux_manager.py`, `restart`: hace `self.stop(window_id)` **antes** de validar la ruta; si el
   proyecto se borró, movió o su symlink ahora escapa de `ALLOWED_ROOTS`, `_start_sin_candado` lanza `PathNotAllowed` y
   la ventana queda cerrada sin reemplazo.
3. **Baja** — `src/xeon_rc/cli.py:53,56` (`--hours type=float`) y `src/xeon_rc/service.py` (`_horas`): aceptan `inf`,
   `nan`, `0` y negativos; `--hours 1e309` lanza `OverflowError` en `timedelta` sin capturar (traceback).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son validaciones y un token de un solo uso.

## Tarea 1 — Confirmación de «cerrar todo» de un solo uso y ligada al estado

- `CallbackRegistry.pop(token) -> tuple[str, str | Path] | None` (devuelve y elimina).
- `c:all`: lee `fleet.status()`, arma la huella `",".join(sorted(f"{w['window_id']}:{w['pid']}" for w in windows))`, guarda
  `registry.put("stop_all", huella)` y el botón «✅ Sí, cerrar todas» lleva `callback_data=f"z:{token}"`.
- Nuevo prefijo `z` en `_callback` → `_ruta_z`: `entrada = registry.pop(token)`; si es `None` o la acción no es
  `stop_all` → `TEXTO_VENCIDO`. Recalcula la huella con `fleet.status()`; si difiere → `TEXTO_VENCIDO` sin cerrar nada.
  Si coincide → `stop_all()`, `registry.clear()` y el mismo texto de hoy.
- `c:all!` deja de existir: cae en la rama `else` → `TEXTO_VENCIDO`.

Test completo (`tests/test_bot_stop_all.py`), escrito primero:

```python
import asyncio
from types import SimpleNamespace

import pytest
from helpers import NOW, FakeRunner

from xeon_rc import bot
from xeon_rc.bot import TEXTO_VENCIDO, CallbackRegistry
from xeon_rc.service import Fleet
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


class FakeQuery:
    def __init__(self, data):
        self.data = data
        self.out = []
        self.markups = []

    async def answer(self, *a, **k):
        return None

    async def edit_message_text(self, text, reply_markup=None, **k):
        self.out.append(text)
        self.markups.append(reply_markup)


@pytest.fixture
def env(settings, tmp_path, roots):
    proc = tmp_path / "proc"
    proc.mkdir()
    (proc / "meminfo").write_text("MemTotal: 2048 kB\nMemAvailable: 1024 kB\n")
    fake = FakeRunner()
    fleet = Fleet(settings, TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py"),
                  proc=proc, clock=lambda: NOW)
    ctx = SimpleNamespace(bot_data={"fleet": fleet, "settings": settings, "registry": CallbackRegistry()},
                          user_data={})
    return fake, fleet, ctx


def _run(q, ctx):
    asyncio.run(bot._callback(SimpleNamespace(callback_query=q, effective_message=None), ctx))


def _confirm_button(ctx):
    q = FakeQuery("c:all")
    _run(q, ctx)
    botones = [b for row in q.markups[-1].inline_keyboard for b in row]
    return next(b.callback_data for b in botones if b.callback_data.startswith("z:"))


def _killed(fake):
    return any(c[:2] == ["tmux", "kill-session"] for c in fake.calls)


def test_static_confirm_is_rejected(env):
    fake, fleet, ctx = env
    q = FakeQuery("c:all!")
    _run(q, ctx)
    assert q.out[-1] == TEXTO_VENCIDO and not _killed(fake)


def test_confirm_works_once(env, roots):
    fake, fleet, ctx = env
    (roots[0] / "a").mkdir()
    fleet.start(roots[0] / "a")
    data = _confirm_button(ctx)
    _run(FakeQuery(data), ctx)
    assert _killed(fake)
    fake.calls.clear()
    q = FakeQuery(data)
    _run(q, ctx)
    assert q.out[-1] == TEXTO_VENCIDO and not _killed(fake)


def test_confirm_expires_if_fleet_changed(env, roots):
    fake, fleet, ctx = env
    (roots[0] / "a").mkdir()
    (roots[0] / "b").mkdir()
    fleet.start(roots[0] / "a")
    data = _confirm_button(ctx)
    fleet.start(roots[0] / "b")          # se abrió otra sesión después de pedir confirmación
    q = FakeQuery(data)
    _run(q, ctx)
    assert q.out[-1] == TEXTO_VENCIDO and not _killed(fake)


def test_registry_pop():
    r = CallbackRegistry()
    t = r.put("stop_all", "x")
    assert r.pop(t) == ("stop_all", "x") and r.pop(t) is None and r.get(t) is None
```

Verificación: `uv run pytest -q tests/test_bot_stop_all.py` → verde.

## Tarea 2 — `restart` valida antes de cerrar

`TmuxManager.restart`: dentro del candado, tras obtener `ruta`, llamar `validate_project_path(ruta, settings.allowed_roots)`
**antes** de `self.stop(...)`; si lanza `PathNotAllowed`, se propaga sin cerrar la ventana.

Test completo (`tests/test_restart_seguro.py`), escrito primero:

```python
import shutil

import pytest
from helpers import FakeRunner

from xeon_rc.paths import PathNotAllowed
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


def test_restart_keeps_window_when_project_vanished(settings, roots):
    fake = FakeRunner()
    mgr = TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py")
    (roots[0] / "a").mkdir()
    w = mgr.start(roots[0] / "a", resume=False).window
    shutil.rmtree(roots[0] / "a")
    with pytest.raises(PathNotAllowed):
        mgr.restart(w.window_id)
    assert not any(c[:2] == ["tmux", "kill-window"] for c in fake.calls)
    assert [x.window_id for x in mgr.list_windows()] == [w.window_id]


def test_restart_keeps_window_when_symlink_now_escapes(settings, roots, tmp_path):
    fake = FakeRunner()
    mgr = TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py")
    real = roots[0] / "real"
    real.mkdir()
    link = roots[0] / "link"
    link.symlink_to(real)
    w = mgr.start(link, resume=False).window
    fuera = tmp_path / "fuera"
    fuera.mkdir()
    shutil.rmtree(real)
    real.symlink_to(fuera)   # la ruta guardada ahora resuelve fuera de las raíces
    with pytest.raises(PathNotAllowed):
        mgr.restart(w.window_id)
    assert not any(c[:2] == ["tmux", "kill-window"] for c in fake.calls)
```

Nota: `start(link)` guarda en `@rc_path` la ruta **resuelta** (`real`); el segundo test cambia `real` por un symlink
que apunta fuera, así que al revalidar resuelve fuera de las raíces.

Verificación: `uv run pytest -q tests/test_restart_seguro.py` → verde.

## Tarea 3 — `--hours` finito y en rango

- `service.Fleet._horas(hours)`: si `hours` no es `None` y no cumple `math.isfinite(hours) and 0 < hours <= 168` →
  `ValueError("horas fuera de rango: debe ser > 0 y <= 168")`.
- `cli`: `--hours` usa un `type` propio `_horas_validas(texto) -> float` que lanza `argparse.ArgumentTypeError` con el
  mismo criterio (así `argparse` sale con 2).

Test completo (`tests/test_hours.py`), escrito primero:

```python
import json
from unittest.mock import Mock

import pytest

from xeon_rc import cli
from xeon_rc.service import Fleet
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


@pytest.mark.parametrize("valor", ["1e309", "inf", "nan", "0", "-3", "169"])
def test_cli_rejects_bad_hours(valor, capsys):
    fleet = Mock()
    assert cli.main(["resume-recent", "--hours", valor, "--json"], fleet=fleet) == 2
    assert cli.main(["recent", "--hours", valor, "--json"], fleet=fleet) == 2
    fleet.resume_recent.assert_not_called()
    fleet.recent.assert_not_called()


@pytest.mark.parametrize("valor", [float("inf"), float("nan"), 0.0, -1.0, 200.0])
def test_service_rejects_bad_hours(settings, valor):
    fleet = Fleet(settings, TmuxManager(settings, caps=ClaudeCaps(False, False, False)))
    with pytest.raises(ValueError):
        fleet.recent(valor)
    with pytest.raises(ValueError):
        fleet.resume_recent(valor)


def test_cli_accepts_valid_hours(capsys):
    fleet = Mock()
    fleet.recent.return_value = {"hours": 6.0, "projects": [], "skipped": []}
    assert cli.main(["recent", "--hours", "6", "--json"], fleet=fleet) == 0
    assert json.loads(capsys.readouterr().out)["hours"] == 6.0
```

Verificación: `uv run pytest -q tests/test_hours.py` → verde.

## Criterios de aceptación

- `uv run pytest -q` (suite completa) verde; `uv run ruff check .` limpio.
- Commit local por tarea con `git commit --only -- <rutas>` (`git add` antes para archivos nuevos), en español, sin
  atribución a IA. Sin push.
- `verificar.sh` para tareas 1–3 (`--rojo` antes del código) y `final`: suite, ruff,
  `red-team-fuzzer --base develop .` y `universal-pattern-detector --with-semgrep --base develop .`.

Nota sobre la crítica de DeepSeek: «`get`/`clear` no existen» es falso positivo (`CallbackRegistry.get` y
`.clear` ya están en `src/xeon_rc/bot.py`); se aplicó su sugerencia de quitar la rama muerta de `OverflowError`.

## Fuera de alcance

- Todo lo demás. No tocar `paths.py`, `pane.py`, `session_scanner.py`, despliegue.

PLAN_LISTO
