# Plan rc-trust — el diálogo «Trust …? [y/N]» de Remote Control se contesta desde el celular

Rama `feat/rc-trust` desde `develop`, worktree `~/Dev/personal/wt-rc-trust`. **No hacer push.** No arrancar el bot
real ni `claude` real en los tests. En paralelo corre `feat/rc-residuos` (solo `config.py`, `security_log.py` y sus
tests): no tocar esos archivos.

## Diagnóstico (prueba real en el Xeon, 2026-11-22 10:47)

`rc-fleet start ~/Dev/personal/xeon-rc-orchestrator --resume` levantó la ventana, pero `claude remote-control`
(2.1.330) quedó **bloqueado** en un diálogo interactivo dentro de tmux (texto capturado con `capture-pane`):

```
Remote Control starts Claude Code sessions in this folder, driven from your other devices:
  /home/cesar/Dev/personal/xeon-rc-orchestrator
Quick safety check: is this a project you created or one you trust? ...
  ⚠ Sessions started here launch, without asking, 3 MCP servers from .mcp.json files in this folder or above it: ...
Trust /home/cesar/Dev/personal/xeon-rc-orchestrator? [y/N]
```

Desde el celular nadie puede contestarlo, así que la sesión nunca aparece en la app. **No se debe confiar
automáticamente** (el diálogo protege de hooks y servidores MCP de repos ajenos): la respuesta la da César con un botón.
Claude recuerda la confianza por carpeta, así que el diálogo sale una sola vez por proyecto.

Código actual relevante: `src/xeon_rc/tmux_manager.py:233` (`stop`), `:272` (`window_identity`), `_candado`;
`src/xeon_rc/service.py:162` (`status`), `start`, `resume_recent`; `src/xeon_rc/bot.py` (funciones `_ofrecer_o_arrancar`,
`_ventana_vigente`, `_ruta_k`, `format_status`, `format_resume_report`); `src/xeon_rc/cli.py:219`
(`_texto_resume`); `termux/Nuevo-Claude.sh`, `termux/Reanudar-Claude.sh`; `tests/helpers.py` (`FakeRunner`).
Además, la auditoría dejó como deuda que `_ventana_vigente` + `stop` no son atómicos: se cierra aquí pasando el pid
esperado a `stop` dentro del candado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es leer la pantalla del pane y mandar una tecla; un arreglo de causa.

## Tarea 1 — Gestor: detectar y contestar el diálogo; `stop` con pid esperado

`tests/helpers.py` (`FakeRunner`), cambios exactos:
- `__init__`: `self.default_screen = ""`. En `new-session`/`new-window` la ventana nueva lleva `"screen": self.default_screen`.
- Antes del `raise` final, agregar:

```python
        if cmd == "capture-pane":
            target = argv[argv.index("-t") + 1]
            w = next((w for w in self.windows if w["id"] == target), None)
            return self._ok(argv, (w or {}).get("screen", ""))
        if cmd == "send-keys":
            target = argv[argv.index("-t") + 1]
            for w in self.windows:
                if w["id"] == target:
                    w["screen"] = "Remote Control activo\n" if argv[-2] == "y" else ""
            return self._ok(argv)
```
- Constante nueva: `TRUST_SCREEN = "Remote Control starts Claude Code sessions in this folder\n  /x/a\nTrust /x/a? [y/N] \n"`.

`src/xeon_rc/tmux_manager.py`:
- `TRUST_RE = re.compile(r"(?m)^Trust .+\? \[y/N\]\s*$")`.
- `pending_trust(window_id: str) -> bool`: id inválido o inexistente → `False`. Si no:
  `["tmux", …, "capture-pane", "-p", "-J", "-t", window_id, "-S", "-40"]` y `bool(TRUST_RE.search(stdout))`.
- `answer_trust(window_id: str, accept: bool, expected_pid: int | None = None) -> bool`: dentro de `_candado()`:
  ventana debe existir y no estar muerta; si `expected_pid` no es `None` y no coincide con `pane_pid` → `False`;
  si `not pending_trust(window_id)` → `False` (nunca teclear en una sesión que ya no pregunta). Si no,
  `["tmux", …, "send-keys", "-t", window_id, "y" if accept else "n", "Enter"]` y devuelve `returncode == 0`.
- `stop(window_id: str, expected_pid: int | None = None) -> bool`: ahora corre dentro de `_candado()`; si
  `expected_pid` no es `None` y no coincide → `ValueError` sin `kill-window`.

Test completo (`tests/test_trust_manager.py`), escrito primero:

```python
import pytest
from helpers import TRUST_SCREEN, FakeRunner

from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager

CAPS = ClaudeCaps(True, True, True)


@pytest.fixture
def fake():
    return FakeRunner()


@pytest.fixture
def mgr(settings, fake):
    return TmuxManager(settings, runner=fake, caps=CAPS, python="/py")


def _ventana(mgr, roots, nombre="a"):
    (roots[0] / nombre).mkdir()
    return mgr.start(roots[0] / nombre, resume=False).window


def _sent(fake):
    return [c for c in fake.calls if c[:2] == ["tmux", "send-keys"]]


def test_pending_trust_detects_prompt(mgr, fake, roots):
    w = _ventana(mgr, roots)
    assert mgr.pending_trust(w.window_id) is False
    fake.windows[0]["screen"] = TRUST_SCREEN
    assert mgr.pending_trust(w.window_id) is True
    cap = [c for c in fake.calls if c[:2] == ["tmux", "capture-pane"]][-1]
    assert "-p" in cap and "-J" in cap and cap[cap.index("-t") + 1] == w.window_id


@pytest.mark.parametrize("screen", ["hola\nTrust me? maybe\n", "Trust /x? [Y/n]\n", "texto Trust /x? [y/N]\n"])
def test_pending_trust_ignores_other_text(mgr, fake, roots, screen):
    w = _ventana(mgr, roots)
    fake.windows[0]["screen"] = screen
    assert mgr.pending_trust(w.window_id) is False


def test_pending_trust_invalid_window(mgr):
    assert mgr.pending_trust("@9; rm") is False
    assert mgr.pending_trust("@99") is False


def test_answer_trust_only_when_pending(mgr, fake, roots):
    w = _ventana(mgr, roots)
    assert mgr.answer_trust(w.window_id, True) is False
    assert _sent(fake) == []
    fake.windows[0]["screen"] = TRUST_SCREEN
    assert mgr.answer_trust(w.window_id, True) is True
    assert _sent(fake) == [["tmux", "send-keys", "-t", w.window_id, "y", "Enter"]]
    assert mgr.pending_trust(w.window_id) is False


def test_answer_trust_reject_sends_n(mgr, fake, roots):
    w = _ventana(mgr, roots)
    fake.windows[0]["screen"] = TRUST_SCREEN
    assert mgr.answer_trust(w.window_id, False) is True
    assert _sent(fake)[-1][-2:] == ["n", "Enter"]


def test_answer_trust_checks_pid(mgr, fake, roots):
    w = _ventana(mgr, roots)
    fake.windows[0]["screen"] = TRUST_SCREEN
    assert mgr.answer_trust(w.window_id, True, expected_pid=w.pane_pid + 1) is False
    assert _sent(fake) == []


def test_answer_trust_dead_window(mgr, fake, roots):
    w = _ventana(mgr, roots)
    fake.windows[0]["screen"] = TRUST_SCREEN
    fake.windows[0]["dead"] = 1
    assert mgr.answer_trust(w.window_id, True) is False


def test_stop_with_expected_pid(mgr, fake, roots):
    w = _ventana(mgr, roots)
    with pytest.raises(ValueError):
        mgr.stop(w.window_id, expected_pid=w.pane_pid + 1)
    assert not any(c[:2] == ["tmux", "kill-window"] for c in fake.calls)
    assert mgr.stop(w.window_id, expected_pid=w.pane_pid) is True
```

Verificación: `uv run pytest -q tests/test_trust_manager.py` → verde; suite completa verde.

## Tarea 2 — Servicio y CLI

`src/xeon_rc/service.py`:
- `Fleet.__init__(…, trust_wait: float = 0.0, sleep: Callable[[float], None] = time.sleep)`.
- `start` y `resume_recent`: si se arrancó al menos una ventana y `trust_wait > 0`, **una sola** llamada
  `sleep(trust_wait)` al final; luego cada entrada de `started` (y el resultado de `start` cuando `status == "started"`)
  lleva `"needs_trust": manager.pending_trust(window_id)`. Con `trust_wait == 0` no se duerme pero igual se calcula.
  Las entradas que no son `started` llevan `"needs_trust": False`.
- `status`: cada ventana lleva `"needs_trust"` (`False` si está muerta, si no `pending_trust`).
- `trust(window_id: str, accept: bool, expected_pid: int | None = None) -> dict` →
  `{"answered": bool, "accepted": accept, "window_id": window_id}` (propaga `ValueError` si el id es inválido).
- `stop(window_id, expected_pid=None)` pasa el pid al gestor.

`src/xeon_rc/cli.py`:
- La `Fleet` por defecto (sin `fleet=` inyectada) se crea con `trust_wait=6.0`.
- Subcomando `trust (WINDOW_ID | --stdin) (--accept | --reject) [--json]`; sin `--accept`/`--reject` → error
  `argumentos` (2); id con formato inválido → `ventana-invalida` (2). Texto humano: `✅ Confianza confirmada en @N` /
  `Rechazada en @N` / `No había confirmación pendiente en @N`.
- Texto humano de `start` y `resume-recent`: por cada ventana con `needs_trust`, una línea
  `⚠ {label}: Claude pide confirmar que confías en la carpeta → rc-fleet trust {window_id} --accept`.

Test completo (`tests/test_trust_service_cli.py`), escrito primero:

```python
import io
import json

import pytest
from helpers import NOW, TRUST_SCREEN, FakeRunner, write_jsonl

from xeon_rc import cli
from xeon_rc.service import Fleet
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager


@pytest.fixture
def fake():
    f = FakeRunner()
    f.default_screen = TRUST_SCREEN
    return f


def _fleet(settings, fake, tmp_path, sleeps, wait=6.0):
    proc = tmp_path / "proc"
    proc.mkdir(exist_ok=True)
    (proc / "meminfo").write_text("MemTotal: 2048 kB\nMemAvailable: 1024 kB\n")
    mgr = TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py")
    return Fleet(settings, mgr, proc=proc, clock=lambda: NOW, trust_wait=wait, sleep=sleeps.append)


def test_start_reports_needs_trust_after_one_wait(settings, fake, roots, tmp_path):
    sleeps = []
    (roots[0] / "a").mkdir()
    out = _fleet(settings, fake, tmp_path, sleeps).start(roots[0] / "a")
    assert out["needs_trust"] is True and sleeps == [6.0]


def test_start_already_running_does_not_wait(settings, fake, roots, tmp_path):
    sleeps = []
    (roots[0] / "a").mkdir()
    fleet = _fleet(settings, fake, tmp_path, sleeps)
    fleet.start(roots[0] / "a")
    sleeps.clear()
    out = fleet.start(roots[0] / "a")
    assert out["status"] == "already_running" and out["needs_trust"] is False and sleeps == []


def test_resume_recent_single_wait_and_flags(settings, fake, roots, tmp_path):
    sleeps = []
    for n in "ab":
        (roots[0] / n).mkdir()
        write_jsonl(settings.claude_projects_dir / f"p{n}" / "s.jsonl", [{"cwd": str(roots[0] / n)}], 1)
    out = _fleet(settings, fake, tmp_path, sleeps).resume_recent()
    assert sleeps == [6.0] and [x["needs_trust"] for x in out["started"]] == [True, True]


def test_status_and_trust(settings, fake, roots, tmp_path):
    sleeps = []
    (roots[0] / "a").mkdir()
    fleet = _fleet(settings, fake, tmp_path, sleeps, wait=0)
    wid = fleet.start(roots[0] / "a")["window_id"]
    assert fleet.status()["windows"][0]["needs_trust"] is True
    assert fleet.trust(wid, True) == {"answered": True, "accepted": True, "window_id": wid}
    assert fleet.status()["windows"][0]["needs_trust"] is False
    assert fleet.trust(wid, True)["answered"] is False


def test_cli_trust_flows(settings, fake, roots, tmp_path, capsys, monkeypatch):
    fleet = _fleet(settings, fake, tmp_path, [], wait=0)
    (roots[0] / "a").mkdir()
    wid = fleet.start(roots[0] / "a")["window_id"]
    assert cli.main(["trust", wid, "--json"], fleet=fleet) == 2
    assert cli.main(["trust", "@1;x", "--accept", "--json"], fleet=fleet) == 2
    capsys.readouterr()
    monkeypatch.setattr("sys.stdin", io.StringIO(f"{wid}\n"))
    assert cli.main(["trust", "--stdin", "--accept", "--json"], fleet=fleet) == 0
    assert json.loads(capsys.readouterr().out)["answered"] is True


def test_cli_start_human_mentions_trust(settings, fake, roots, tmp_path, capsys):
    fleet = _fleet(settings, fake, tmp_path, [], wait=0)
    (roots[0] / "a").mkdir()
    assert cli.main(["start", str(roots[0] / "a")], fleet=fleet) == 0
    out = capsys.readouterr().out
    assert "rc-fleet trust @1 --accept" in out and "personal/a" in out
```

Verificación: `uv run pytest -q tests/test_trust_service_cli.py` → verde; suite completa verde (ajustar solo
expectativas exactas de tests existentes que comparen el dict completo de `start`/`status`, agregando `needs_trust`).

## Tarea 3 — Bot: botones de confianza

`src/xeon_rc/bot.py`:
- `main` crea `Fleet(settings, TmuxManager(settings), trust_wait=6.0)`.
- Texto `TEXTO_CONFIANZA = "🔐 Claude pide confirmar que confías en <b>{label}</b>: sus hooks y servidores MCP se aplican sin preguntar."`
  (con `label` escapado). Teclado de confianza para una ventana: `✅ Confiar en {label}` → `t:<clave>` y
  `❌ No confiar (cerrar)` → `u:<clave>`, con `registry.put("trust", f"{window_id}:{pid}")` (el pid sale de `status()`).
- `_ofrecer_o_arrancar`: si `resultado.get("needs_trust")`, manda `format_start(...)` + `TEXTO_CONFIANZA` con el teclado
  de confianza (más `⬅ Menú`).
- `m:resume`: tras el reporte, por cada `started` con `needs_trust`, un renglón `TEXTO_CONFIANZA` y su par de botones en
  el mismo teclado.
- Prefijo `t`: `_ventana_vigente`; si es `None` → `TEXTO_VENCIDO`. Si no, `fleet.trust(wid, True, expected_pid=pid)`;
  `answered` → `✅ Confianza confirmada; la sesión ya aparece en la app de Claude → Remote Control.`; si no →
  `Ya no hay confirmación pendiente.`
- Prefijo `u`: igual pero `trust(…, False, …)` y luego `stop(wid, expected_pid=pid)` → `Cerrada sin confiar.`
- `_ruta_k` (cerrar): usa `stop(wid, expected_pid=pid)`; `ValueError` → `TEXTO_VENCIDO`.
- `format_status`: ventana con `needs_trust` muestra `⏳ espera confianza` en su línea.

Test completo (`tests/test_trust_bot.py`), escrito primero:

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
def env(settings, tmp_path):
    proc = tmp_path / "proc"
    proc.mkdir()
    (proc / "meminfo").write_text("MemTotal: 2048 kB\nMemAvailable: 1024 kB\n")
    fake = FakeRunner()
    fake.default_screen = TRUST_SCREEN
    fleet = Fleet(settings, TmuxManager(settings, runner=fake, caps=ClaudeCaps(True, True, True), python="/py"),
                  proc=proc, clock=lambda: NOW, trust_wait=0)
    ctx = SimpleNamespace(bot_data={"fleet": fleet, "settings": settings, "registry": CallbackRegistry()},
                          user_data={})
    return fake, fleet, ctx


def _run(q, ctx):
    asyncio.run(bot._callback(SimpleNamespace(callback_query=q, effective_message=None), ctx))


def _arrancar(ctx, ruta):
    enviados = []

    async def enviar(texto, teclado):
        enviados.append((texto, teclado))

    asyncio.run(bot._ofrecer_o_arrancar(enviar, ctx, ruta))
    return enviados[-1]


def _botones(teclado):
    return {b.text: b.callback_data for row in teclado.inline_keyboard for b in row}


def _sent(fake):
    return [c for c in fake.calls if c[:2] == ["tmux", "send-keys"]]


def test_start_offers_trust_buttons(env, roots):
    fake, fleet, ctx = env
    (roots[0] / "a").mkdir()
    texto, teclado = _arrancar(ctx, roots[0] / "a")
    assert "confías en <b>personal/a</b>" in texto
    datos = list(_botones(teclado).values())
    assert any(d.startswith("t:") for d in datos) and any(d.startswith("u:") for d in datos)


def test_trust_button_accepts(env, roots):
    fake, fleet, ctx = env
    (roots[0] / "a").mkdir()
    _, teclado = _arrancar(ctx, roots[0] / "a")
    data = next(d for d in _botones(teclado).values() if d.startswith("t:"))
    q = FakeQuery(data)
    _run(q, ctx)
    assert _sent(fake)[-1][-2:] == ["y", "Enter"] and q.out[-1].startswith("✅ Confianza confirmada")


def test_trust_button_stale_pid(env, roots):
    fake, fleet, ctx = env
    (roots[0] / "a").mkdir()
    _, teclado = _arrancar(ctx, roots[0] / "a")
    data = next(d for d in _botones(teclado).values() if d.startswith("t:"))
    fake.windows[0]["pid"] = 777777
    q = FakeQuery(data)
    _run(q, ctx)
    assert q.out[-1] == TEXTO_VENCIDO and _sent(fake) == []


def test_reject_button_answers_n_and_closes(env, roots):
    fake, fleet, ctx = env
    (roots[0] / "a").mkdir()
    _, teclado = _arrancar(ctx, roots[0] / "a")
    data = next(d for d in _botones(teclado).values() if d.startswith("u:"))
    q = FakeQuery(data)
    _run(q, ctx)
    assert _sent(fake)[-1][-2:] == ["n", "Enter"]
    assert any(c[:2] == ["tmux", "kill-window"] for c in fake.calls) and q.out[-1] == "Cerrada sin confiar."


def test_status_marks_waiting():
    st = {"session": "rc-fleet", "max_sessions": 12, "memory": {"available_mb": 1, "total_mb": 2},
          "windows": [{"window_id": "@1", "name": "a", "path": "/p/a", "label": "personal/a", "pid": 4,
                       "dead": False, "rss_mb": 1, "uptime_minutes": 1, "needs_trust": True}]}
    assert "⏳ espera confianza" in bot.format_status(st)
```

Verificación: `uv run pytest -q tests/test_trust_bot.py` → verde; suite completa verde.

## Tarea 4 — Atajos de Termux

- `Nuevo-Claude.sh`: guarda la salida del `ssh … start --stdin` (y la muestra). Si contiene una línea con
  `rc-fleet trust @<n> --accept`, extrae el id con `grep -oE 'rc-fleet trust @[0-9]+' | head -1 | grep -oE '@[0-9]+'`,
  pregunta `¿Confías en la carpeta? Sus hooks y servidores MCP se aplicarán sin preguntar [y/N] ` y, solo con `y`/`Y`,
  manda el id **por stdin**: `printf '%s\n' "$wid" | ssh … '~/bin/rc-fleet trust --stdin --accept'`; con otra respuesta,
  lo mismo con `--reject`. El id se valida con `^@[0-9]+$` antes de enviarlo.
- `Reanudar-Claude.sh`: igual, pero recorre **todas** las líneas `rc-fleet trust @<n>` de la salida, una pregunta por
  ventana (mostrando la línea `⚠ …` completa antes de preguntar).
- Ninguno interpola el id en el comando remoto.
- Toda llamada a `ssh` que no manda datos (p. ej. `resume-recent`) lleva `< /dev/null`: si no, `ssh` se come la entrada
  estándar del script y con ella las respuestas `y`/`n` que César escribe después.

Test completo (`tests/test_termux_trust.py`), escrito primero:

```python
import subprocess
from pathlib import Path

import pytest

ROOT = Path(__file__).resolve().parent.parent / "termux"


@pytest.fixture
def fake_ssh(tmp_path):
    bin_dir = tmp_path / "bin"
    bin_dir.mkdir()
    log = tmp_path / "calls"
    script = f"""#!/usr/bin/env bash
entrada=$(cat)
printf 'ARGS:%s|STDIN:%s\\n' "${{@: -1}}" "$entrada" >> "{log}"
case "${{@: -1}}" in
  *"start --stdin"*) echo "⚠ personal/a: Claude pide confirmar que confías en la carpeta → rc-fleet trust @3 --accept" ;;
  *"resume-recent"*) printf '%s\\n' "⚠ personal/a: … → rc-fleet trust @1 --accept" "⚠ muni/b: … → rc-fleet trust @2 --accept" ;;
  *) echo ok ;;
esac
"""
    (bin_dir / "ssh").write_text(script)
    (bin_dir / "ssh").chmod(0o755)
    return {"PATH": f"{bin_dir}:/usr/bin:/bin", "HOME": str(tmp_path), "RC_NO_PAUSE": "1"}, log


def _run(script, env, *args, stdin=""):
    return subprocess.run(["bash", str(ROOT / script), *args], env=env, input=stdin,
                          capture_output=True, text=True, check=False)


def test_nuevo_accepts_trust_via_stdin(fake_ssh):
    env, log = fake_ssh
    r = _run("Nuevo-Claude.sh", env, "personal", "a", stdin="y\n")
    assert r.returncode == 0, r.stderr
    calls = log.read_text().splitlines()
    assert calls[-1] == "ARGS:~/bin/rc-fleet trust --stdin --accept|STDIN:@3"


def test_nuevo_rejects_by_default(fake_ssh):
    env, log = fake_ssh
    r = _run("Nuevo-Claude.sh", env, "personal", "a", stdin="\n")
    assert r.returncode == 0
    assert log.read_text().splitlines()[-1] == "ARGS:~/bin/rc-fleet trust --stdin --reject|STDIN:@3"


def test_reanudar_asks_per_window(fake_ssh):
    env, log = fake_ssh
    r = _run("Reanudar-Claude.sh", env, stdin="y\nn\n")
    assert r.returncode == 0, r.stderr
    calls = log.read_text().splitlines()
    assert calls[-2:] == ["ARGS:~/bin/rc-fleet trust --stdin --accept|STDIN:@1",
                          "ARGS:~/bin/rc-fleet trust --stdin --reject|STDIN:@2"]
```

Nota: la respuesta a cada pregunta se lee de la terminal; en Termux es la entrada estándar del script, así que leer con
`read -r` desde stdin es correcto. Ojo: en `Reanudar-Claude.sh` el bucle sobre las líneas **no** debe consumir stdin
(usar un arreglo con `mapfile -t` a partir de la salida guardada, no `while read … <<< …` que comparta stdin con `read`
de la respuesta). Los tests existentes de `tests/test_termux.py` deben seguir verdes (su ssh falso no imprime líneas de
confianza, así que no se pregunta nada).

Verificación: `uv run pytest -q tests/test_termux_trust.py tests/test_termux.py` → verde;
`shellcheck termux/*.sh` limpio.

## Criterios de aceptación

- `uv run pytest -q` (suite completa) verde; `uv run ruff check .` limpio; `shellcheck install.sh termux/*.sh` limpio.
- Nunca se manda `y` sin que el diálogo esté en pantalla en ese momento y sin acción explícita de César.
- README: sección «Primera vez en un proyecto» explicando el diálogo de confianza, los botones y `rc-fleet trust`.
- Commit local por tarea con `git commit --only -- <rutas>` (`git add` antes para archivos nuevos), en español, sin
  atribución a IA. Sin push.
- `verificar.sh` para tareas 1–4 (`--rojo` antes del código) y `final`: suite, ruff, shellcheck,
  `red-team-fuzzer --base develop .` y `universal-pattern-detector --with-semgrep --base develop .`.

Nota sobre la crítica de DeepSeek: su objeción «el plan usa `&lt;b&gt;`» es un falso positivo del transporte (el plan
trae `<b>` literal y el bot usa `parse_mode="HTML"`); `_ventana_vigente` ya compara id **y** pid. La TOCTOU entre
`pending_trust` y `send-keys` queda acotada porque ambas corren dentro del mismo candado de la flota.

## Fuera de alcance

- Confiar automáticamente o editar `~/.claude.json`. `config.py` y `security_log.py` (carril `rc-residuos`).

PLAN_LISTO
