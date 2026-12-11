# Plan rc-traspaso-prueba: traspaso de cuenta probado contra tmux real, versión alineada y cierre de rc-tmux

## Diagnóstico

- El traspaso de Remote Control al cambiar la cuenta (`src/xeon_rc/traspaso.py:279-319`, `vigilar_cuenta`) solo
  tiene pruebas con dobles (`tests/test_traspaso.py`: `ManagerFalso`, `FakeTmuxInteractivo`). Nunca se probó contra
  un tmux real: ni que `listar_paneles_claude` (`src/xeon_rc/paneles.py:43-62`) vea el proceso `claude` por
  `pane_current_command`, ni que `reconectar_panel` (`src/xeon_rc/paneles.py:79-120`) teclee y lea de verdad, ni que
  `TmuxManager.restart` (`src/xeon_rc/tmux_manager.py:308-319`) reabra la ventana de la flota.
- Probarlo en el servidor tmux por defecto del Xeon está prohibido: hay decenas de sesiones de trabajo vivas y
  `paneles.py` les teclearía `/remote-control`. Los paneles interactivos se leen por el `runner` de `Dependencias`
  (`src/xeon_rc/traspaso.py:104`), que es inyectable: un runner que agrega `-L <socket propio>` a cada argv de tmux
  aísla la prueba. La flota ya acepta `tmux_socket` propio (`TmuxManager(..., tmux_socket=...)`, como en
  `tests/test_tmux_real.py:27`).
- La versión no coincide con lo publicado: `pyproject.toml:3` y `src/xeon_rc/__init__.py:1` dicen `0.1.0`, pero el
  tag `v0.2.0` ya existe. La próxima versión que sale con estos carriles es `0.3.0`.
- `rc-tmux` quedó en CAMBIOS (revision-1, archivada en
  `~/Dev/reports/personal/xeon-rc-orchestrator-artefactos/rc-tmux/revision-1.md`) por un único punto: faltaba
  registrar `tmux ls 2>&1 | grep -c rc-test || true` con salida `0` (el servidor por defecto sin sesiones `rc-test`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son un test de integración, un cambio de número de versión y un registro de verificación; un arreglo de causa no es un patrón.

## Tarea 1: versión alineada con lo publicado

Archivos: `pyproject.toml`, `src/xeon_rc/__init__.py`, `uv.lock`, `tests/test_version.py` (nuevo).

Contrato: `version = "0.3.0"` en `pyproject.toml`, `__version__ = "0.3.0"` en `src/xeon_rc/__init__.py`, y
`uv.lock` regenerado con `uv lock` (solo debe cambiar la versión del paquete `xeon-rc-orchestrator`; si cambia
cualquier otra dependencia, deshacer y usar `uv lock --upgrade-package xeon-rc-orchestrator`).

Test primero. Crear `tests/test_version.py` con este contenido exacto:

```python
import re
import tomllib
from pathlib import Path

import xeon_rc

ROOT = Path(__file__).resolve().parent.parent


def _pyproject() -> str:
    return tomllib.loads((ROOT / "pyproject.toml").read_text())["project"]["version"]


def test_version_publicada():
    # v0.2.0 ya está publicado: la siguiente versión es 0.3.0.
    assert _pyproject() == "0.3.0"


def test_version_del_paquete_coincide():
    assert xeon_rc.__version__ == _pyproject()


def test_lock_coincide():
    lock = (ROOT / "uv.lock").read_text()
    m = re.search(r'\[\[package\]\]\nname = "xeon-rc-orchestrator"\nversion = "([^"]+)"', lock)
    assert m is not None and m.group(1) == _pyproject()
```

Verificación:

```bash
bash $S/verificar.sh rc-traspaso-prueba 1 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_version.py'
bash $S/verificar.sh rc-traspaso-prueba 1 'uv lock --check && uv run pytest -q -p no:cacheprovider tests/test_version.py'
bash $S/verificar.sh rc-traspaso-prueba 1 'git diff HEAD~1 -- uv.lock | grep -E "^[-+]version" | sort | uniq -c'
```

Salida esperada: en rojo fallan `test_version_publicada` y `test_lock_coincide` (y `test_version_del_paquete_coincide`
pasa, ambos en 0.1.0); en verde los 3 pasan y `uv lock --check` sale 0; el último comando muestra solo la línea
`-version = "0.1.0"` y `+version = "0.3.0"`.

Criterios de aceptación: tests en verde; `uv.lock` sin cambios de otras dependencias.

## Tarea 2: prueba de traspaso contra tmux real, aislada

Archivos: `tests/test_traspaso_real.py` (nuevo). **No se modifica código de `src/`.** Si el test revela un defecto
real del traspaso, escribir `bloqueo.md` con la evidencia y no arreglarlo en esta tarea.

Reglas de aislamiento (obligatorias): ningún argv de tmux puede llegar al servidor por defecto. El runner de los
paneles agrega `-L <socket A>`; la flota usa `tmux_socket=<socket B>`; los dos sockets llevan un sufijo aleatorio y se
matan en el teardown. `HOME`, `claude_json`, `state_dir` y `reportes_dir` son de `tmp_path`. El `claude` es un script
falso: nunca se ejecuta el Claude real, nunca se lee ni cambia la cuenta real.

Test primero (es en sí la prueba: debe pasar sin tocar `src/`; el «rojo» de esta tarea es la variante de control que
se describe abajo). Crear `tests/test_traspaso_real.py` con este contenido exacto:

```python
"""Traspaso de cuenta de punta a punta contra un tmux real, en sockets propios.

Nada toca el servidor tmux por defecto ni la cuenta real de Claude: el runner de los paneles agrega
``-L`` a cada llamada y el ``claude`` es un script falso que imita el prompt y ``/remote-control``.
"""

import json
import shutil
import subprocess
import time
import uuid

import pytest

from xeon_rc.cuenta import guardar_email, leer_ultimo
from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager, default_runner
from xeon_rc.traspaso import Dependencias, vigilar_cuenta

pytestmark = pytest.mark.skipif(shutil.which("tmux") is None, reason="sin tmux")

CLAUDE_FALSO = """#!/usr/bin/env bash
# Imita el panel interactivo: prompt vacío y, tras /remote-control + Enter, la marca de activo.
printf '● Listo.\\n\\n────────\\n❯ \\n────────\\n'
while IFS= read -r linea; do
    if [[ "$linea" == "/remote-control" ]]; then
        printf '  ⎿  /remote-control is active\\n────────\\n❯ \\n'
    fi
done
"""


@pytest.fixture
def sockets():
    a = f"rcfleet-traspaso-a-{uuid.uuid4().hex[:8]}"
    b = f"rcfleet-traspaso-b-{uuid.uuid4().hex[:8]}"
    yield a, b
    for s in (a, b):
        subprocess.run(["tmux", "-L", s, "kill-server"], capture_output=True, check=False)


def _runner_aislado(socket, llamadas):
    def runner(argv):
        argv = list(argv)
        assert argv[0] == "tmux" and "-L" not in argv
        aislado = ["tmux", "-L", socket, *argv[1:]]
        llamadas.append(aislado)
        return default_runner(aislado)

    return runner


def _esperar(condicion, tope=10.0):
    fin = time.monotonic() + tope
    while time.monotonic() < fin:
        if condicion():
            return True
        time.sleep(0.2)
    return False


def _como_claude(script):
    """argv que corre el script con argv[0] = «claude» (tmux toma el nombre de /proc/<pid>/cmdline)."""
    return ["bash", "-c", 'exec -a claude /bin/bash "$0"', str(script)]


def _pantalla(socket, destino):
    r = subprocess.run(["tmux", "-L", socket, "capture-pane", "-p", "-J", "-t", destino],
                       capture_output=True, text=True, check=False)
    return r.stdout


def test_traspaso_real_reconecta_panel_y_reinicia_flota(settings, roots, sockets, tmp_path):
    sock_paneles, sock_flota = sockets
    bin_dir = tmp_path / "bin"
    bin_dir.mkdir()
    claude = bin_dir / "claude"
    claude.write_text(CLAUDE_FALSO)
    claude.chmod(0o755)
    proyecto_panel = roots[0] / "panel"
    proyecto_flota = roots[0] / "flota"
    proyecto_panel.mkdir()
    proyecto_flota.mkdir()

    # Panel interactivo «de César»: en el socket A, con el claude falso como proceso del pane.
    subprocess.run(["tmux", "-L", sock_paneles, "new-session", "-d", "-s", "dev", "-c", str(proyecto_panel),
                    *_como_claude(claude)], check=True)
    assert _esperar(lambda: "❯" in _pantalla(sock_paneles, "=dev:"))

    # Ventana de la flota: en el socket B, con un claude que solo espera.
    durmiente = bin_dir / "claude-flota"
    durmiente.write_text("#!/bin/sh\nexec sleep 60\n")
    durmiente.chmod(0o755)
    s = settings.model_copy(update={"claude_bin": str(durmiente), "tmux_socket": sock_flota})
    mgr = TmuxManager(s, caps=ClaudeCaps(False, True, False), tmux_socket=sock_flota)
    assert mgr.start(proyecto_flota, resume=False).status == "started"
    assert _esperar(lambda: len(mgr.list_windows()) == 1)
    [antes] = mgr.list_windows()

    # Cambio de cuenta simulado en archivos propios.
    claude_json = tmp_path / ".claude.json"
    claude_json.write_text(json.dumps({"oauthAccount": {"emailAddress": "nueva@ejemplo.cl"}}))
    guardar_email(s.state_dir, "vieja@ejemplo.cl")

    llamadas = []
    enviados = []
    deps = Dependencias(
        settings=s,
        manager=mgr,
        runner=_runner_aislado(sock_paneles, llamadas),
        enviar=lambda texto: enviados.append(texto) is None,
        sleep=time.sleep,
        ahora=lambda: __import__("datetime").datetime(2026, 11, 29, 15, 0),
        claude_json=claude_json,
        reportes_dir=tmp_path / "reports",
        actividad_reciente=lambda: set(),
        intervalo=0.5,
        intentos=3,
        espera_menu=1.5,
    )
    resultado = vigilar_cuenta(deps)

    assert resultado.estado == "traspasado", resultado
    assert resultado.pendientes == [], resultado.pendientes
    assert resultado.reconectadas == 2
    assert "/remote-control is active" in _pantalla(sock_paneles, "=dev:")
    [despues] = mgr.list_windows()
    assert despues.path == proyecto_flota.resolve()
    assert (despues.window_id, despues.pane_pid) != (antes.window_id, antes.pane_pid)
    assert leer_ultimo(s.state_dir) == "nueva@ejemplo.cl"
    assert resultado.reporte is not None and resultado.reporte.is_file()
    assert len(enviados) == 1 and "Reconectadas: 2" in enviados[0]
    # Aislamiento: todas las llamadas de los paneles fueron al socket propio.
    assert llamadas and all(c[:3] == ["tmux", "-L", sock_paneles] for c in llamadas)


def test_traspaso_real_respeta_panel_ocupado(settings, roots, sockets, tmp_path):
    sock_paneles, sock_flota = sockets
    bin_dir = tmp_path / "bin"
    bin_dir.mkdir()
    claude = bin_dir / "claude"
    claude.write_text("#!/usr/bin/env bash\nprintf '✻ Pensando… (12s · esc to interrupt)\\n❯ \\n'\n"
                      "while IFS= read -r linea; do printf 'NO DEBIA LLEGAR %s\\n' \"$linea\"; done\n")
    claude.chmod(0o755)
    proyecto = roots[0] / "ocupado"
    proyecto.mkdir()
    subprocess.run(["tmux", "-L", sock_paneles, "new-session", "-d", "-s", "dev", "-c", str(proyecto),
                    *_como_claude(claude)], check=True)
    assert _esperar(lambda: "esc to interrupt" in _pantalla(sock_paneles, "=dev:"))
    s = settings.model_copy(update={"tmux_socket": sock_flota})
    mgr = TmuxManager(s, caps=ClaudeCaps(False, True, False), tmux_socket=sock_flota)
    claude_json = tmp_path / ".claude.json"
    claude_json.write_text(json.dumps({"oauthAccount": {"emailAddress": "nueva@ejemplo.cl"}}))
    guardar_email(s.state_dir, "vieja@ejemplo.cl")
    enviados = []
    deps = Dependencias(
        settings=s, manager=mgr, runner=_runner_aislado(sock_paneles, []),
        enviar=lambda texto: enviados.append(texto) is None, sleep=time.sleep,
        ahora=lambda: __import__("datetime").datetime(2026, 11, 29, 15, 0),
        claude_json=claude_json, reportes_dir=tmp_path / "reports",
        actividad_reciente=lambda: set(), intervalo=0.2, intentos=2, espera_menu=0.5,
    )
    resultado = vigilar_cuenta(deps)
    assert resultado.estado == "traspasado"
    assert [p.motivo for p in resultado.pendientes] == ["ocupado"]
    assert "NO DEBIA LLEGAR" not in _pantalla(sock_paneles, "=dev:")
    assert "Pendientes: 1" in enviados[0]


def test_servidor_por_defecto_sin_rastros():
    r = subprocess.run(["tmux", "list-sessions", "-F", "#{session_name}"], capture_output=True, text=True,
                       check=False)
    assert not any(n.startswith(("rcfleet-traspaso", "rc-test")) for n in r.stdout.split())
```

Notas para el constructor (decidir dentro del alcance, sin tocar `src/`):
- Verificado por el arquitecto en el Xeon (tmux 3.4): un script con shebang aparece como `bash` en
  `pane_current_command`; con `exec -a claude` (helper `_como_claude`) aparece como `claude`. El destino de
  `capture-pane` para una sesión es `=dev:` (con `=dev` tmux responde «can't find pane»).
- Si los tiempos son justos en el Xeon cargado, se permite subir `espera_menu`/`intentos` del test, nunca bajar
  aserciones.
- Si `ruff` objeta algo del test (por ejemplo `__import__`), se permite reescribir esa línea con un import normal de
  `datetime` sin cambiar el comportamiento.

Control (el «rojo» de esta tarea): demostrar que el test detecta un traspaso que no llega a activarse, alterando el
claude falso en el momento y restaurándolo:

```bash
bash $S/verificar.sh rc-traspaso-prueba 2 --rojo 'sed -i "s|/remote-control is active|/remote-control NO activo|" tests/test_traspaso_real.py && uv run pytest -q -p no:cacheprovider tests/test_traspaso_real.py::test_traspaso_real_reconecta_panel_y_reinicia_flota; rc=$?; git checkout -- tests/test_traspaso_real.py; exit $rc'
```

(el claude falso deja de imprimir la marca, `reconectar_panel` devuelve `fallo` y el test debe fallar). Debe correr
**después** de commitear el test, para que el `git checkout` lo restaure.

Verificación:

```bash
bash $S/verificar.sh rc-traspaso-prueba 2 'uv run pytest -q -p no:cacheprovider tests/test_traspaso_real.py -v'
bash $S/verificar.sh rc-traspaso-prueba 2 'git status --porcelain tests/'
bash $S/verificar.sh rc-traspaso-prueba 2 'tmux ls 2>&1 | grep -c -E "rcfleet-traspaso|rc-test" || true'
```

Salida esperada: los 3 tests pasan (no se saltan: en el Xeon hay tmux); `git status` sin salida; el conteo imprime `0`.

Criterios de aceptación: tests en verde sin cambios en `src/`; el control falla; servidor por defecto sin rastros.

## Tarea 3: cierre formal de rc-tmux

Archivos: ninguno de código. Solo registrar en `verificacion.txt` la verificación que faltó en rc-tmux:

```bash
bash $S/verificar.sh rc-traspaso-prueba 3 'uv run pytest -q -p no:cacheprovider tests/test_tmux_real.py && test "$(tmux ls 2>&1 | grep -c rc-test || true)" = 0 && echo "rc-tmux: servidor por defecto sin sesiones rc-test"'
```

Salida esperada: tests verdes y la línea final `rc-tmux: servidor por defecto sin sesiones rc-test`, exit 0.

Criterios de aceptación: la entrada de la tarea 3 en verde.

## Verificación final

```bash
bash $S/verificar.sh rc-traspaso-prueba final 'PYTHONDONTWRITEBYTECODE=1 uv run pytest -q -p no:cacheprovider'
bash $S/verificar.sh rc-traspaso-prueba final 'uv run ruff check .'
bash $S/verificar.sh rc-traspaso-prueba final 'for f in install.sh scripts/*.sh termux/*.sh; do bash -n "$f" || exit 1; done; shellcheck install.sh scripts/*.sh termux/*.sh'
bash $S/verificar.sh rc-traspaso-prueba final 'red-team-fuzzer .'
bash $S/verificar.sh rc-traspaso-prueba final 'universal-pattern-detector --with-semgrep .'
```

Un commit local por tarea (`git commit --only -- <rutas>`), mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Cambiar la cuenta real de Claude del Xeon o teclear en sesiones tmux reales: la prueba con la cuenta real la hace
  César (pendiente suyo).
- Modificar `src/` (traspaso, paneles, tmux_manager). Un defecto encontrado va a `bloqueo.md`.
- Crear el tag `v0.3.0`: se crea en el release develop→main.
- Venv/Python y vigilancia del CD: carriles `rc-venv-python` y `rc-cd-vigila-bot`.

PLAN_LISTO
