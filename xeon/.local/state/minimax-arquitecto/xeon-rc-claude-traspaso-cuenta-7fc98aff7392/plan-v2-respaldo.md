# Plan: traspaso automático de Remote Control al cambiar la cuenta de Claude Code

Decisión de César (22-nov): al cambiar de cuenta (cswap switch/auto) el traspaso es automático; las sesiones nuevas se abren con `cdev` dentro de tmux. Hecho verificado en el Xeon: con Remote Control activo, `/remote-control` abre un menú («Disconnect this session» / «Continue») y Escape lo cierra sin desconectar.

## Diagnóstico

- `src/xeon_rc/cli.py:94-97`: final de `_parser()`; ahí se agrega el subparser `vigilar-cuenta` antes de `return parser`.
- `src/xeon_rc/cli.py:183-190`: `_despachar`; se agrega la rama `vigilar-cuenta` antes del `raise ErrorCli` final.
- `src/xeon_rc/cli.py:109-115`: `main` arma `Fleet(settings, TmuxManager(settings))`; `vigilar-cuenta` usa `fleet.settings` y `fleet.manager`.
- `src/xeon_rc/cli.py:350-351`: `if __name__ == "__main__": entrypoint()` (la unidad usa `python -P -m xeon_rc.cli vigilar-cuenta`).
- `src/xeon_rc/tmux_manager.py:28` (`Runner`) y `:48-52` (`default_runner`, sin shell, timeout 20): runner inyectable para el servidor tmux por defecto.
- `src/xeon_rc/tmux_manager.py:147-152`: `_tmux` agrega `-L rc-fleet`. Los paneles interactivos viven en el servidor por defecto: para ellos NO se usa `TmuxManager`, sino el runner directo con `["tmux", ...]`.
- `src/xeon_rc/tmux_manager.py:255-275`: `pending_trust` captura pantalla (`capture-pane -p -J -t`). Las líneas 267-273 se extraen a un método público `capture(window_id) -> str | None` y `pending_trust` pasa a usarlo.
- `src/xeon_rc/tmux_manager.py:297-308`: `restart(window_id, *, resume=False)` valida la ruta antes de cerrar; se reutiliza con `resume=True`.
- `src/xeon_rc/tmux_manager.py:450-460`: `_candado` con `flock` sobre `state_dir/fleet.lock`; el mismo patrón con `LOCK_NB` y `traspaso.lock` sirve para el candado del traspaso.
- `src/xeon_rc/pane.py:1-170`: no expone señal de reposo (solo lanza `claude remote-control`, `exec` en 146-154). El reposo de una ventana de la flota se decide desde afuera: pantalla sin «esc to interrupt», sin diálogo de confianza y sin actividad reciente del proyecto.
- `src/xeon_rc/session_scanner.py:98`: `scan_recent(projects_dir, hours, roots, now)`; con `hours = 120/3600` da los proyectos activos en los últimos 2 minutos (ocupados).
- `src/xeon_rc/service.py:178-184`: `Fleet.restart` no pasa `resume`; se usa `manager.restart(..., resume=True)` directo.
- `src/xeon_rc/config.py:45-47`: token `SecretStr` y user/chat id permitidos; `:61-66` `allowed_chat_id`; `:50` `state_dir`.
- `src/xeon_rc/bot.py:422-427`: el token solo se abre con `get_secret_value()` al usarlo; `bot.py:983-986`: el error de token nunca se imprime. Misma regla en `enviar_telegram`.
- `install.sh:51-53`: enlace de la CLI en `~/bin` (se agrega `cdev`); `:65-72`: render de unidades con `sed "s|@REPO@|$REPO|g"`; `:75-78`: `daemon-reload` y `enable --now` del timer de CD.
- `deploy/xeon-rc-orchestrator-cd.service.in` y `deploy/xeon-rc-orchestrator-cd.timer`: plantilla de estilo.
- `tests/conftest.py:47-60`: fixture `settings` (`tmux_socket=None`, `tmux_session="rc-test"`, `state_dir=tmp/state`, `hostname="xeon-x99"`); `tests/helpers.py:8` `NOW`; `:30-...` `FakeRunner`.
- `tests/test_install.py:12-36`: fixture `env` con systemctl/uv/loginctl falsos; `tests/test_cd_units.py`: estilo de test de unidades.
- `pyproject.toml:26-34`: ruff (E,F,W,I,B,UP,S,SIM; line-length 110); en `tests/*` se ignoran S101/S108/S603/S607. Se corre con `uv run pytest` y `uv run ruff check .`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: solo hay dos variantes de «sesión a reconectar» (panel interactivo y ventana de la flota), sin tercer caso; bastan funciones e inyección de dependencias en una dataclass.

## Tarea 1: Cuenta activa, estado y candado

**Archivos:** crear `src/xeon_rc/cuenta.py`, `tests/test_cuenta.py`.

**Firmas y contratos:**
```python
EMAIL_MAX = 254
TOPE_CLAUDE_JSON = 64 * 1024 * 1024  # bytes; más grande -> None

def leer_email(claude_json: Path) -> str | None:
    """oauthAccount.emailAddress de ~/.claude.json. None si falta el archivo, pesa más que el tope,
    no es JSON, no es dict, o el email no es str / tiene control o espacios / no tiene exactamente una '@' / supera EMAIL_MAX.
    Nunca lee ~/.claude/.credentials.json. No imprime nada."""

def leer_ultimo(state_dir: Path) -> str | None:
    """Email de state_dir/cuenta.json ({"email": ...}); None si falta, está corrupto o es inválido."""

def guardar_email(state_dir: Path, email: str) -> None:
    """Crea state_dir (0700) y escribe cuenta.json atómico (tmp 0600 + os.replace). ValueError si el email es inválido."""

@contextmanager
def candado_traspaso(state_dir: Path) -> Iterator[bool]:
    """flock(LOCK_EX | LOCK_NB) sobre state_dir/traspaso.lock (0600). True si lo tomó, False si otro lo tiene."""
```
Validación del email: `re.fullmatch(r"[^@\s]+@[^@\s]+", email)`, `len <= 254` y ningún carácter con `ord < 32` ni 127.

**Test de aceptación (`tests/test_cuenta.py`):**
```python
import json
import stat

import pytest

from xeon_rc.cuenta import candado_traspaso, guardar_email, leer_email, leer_ultimo


def _claude_json(tmp_path, data):
    p = tmp_path / ".claude.json"
    p.write_text(data if isinstance(data, str) else json.dumps(data))
    return p


def test_lee_email_de_oauth_account(tmp_path):
    p = _claude_json(tmp_path, {"oauthAccount": {"emailAddress": "nueva@ejemplo.cl", "accountUuid": "x"}, "otro": 1})
    assert leer_email(p) == "nueva@ejemplo.cl"


@pytest.mark.parametrize(
    "contenido",
    [
        "{no es json",
        json.dumps([]),
        json.dumps({}),
        json.dumps({"oauthAccount": None}),
        json.dumps({"oauthAccount": {"emailAddress": 5}}),
        json.dumps({"oauthAccount": {"emailAddress": "sin-arroba"}}),
        json.dumps({"oauthAccount": {"emailAddress": "a@b\nc"}}),
        json.dumps({"oauthAccount": {"emailAddress": "x" * 250 + "@b.cl"}}),
    ],
)
def test_email_invalido_es_none(tmp_path, contenido):
    assert leer_email(_claude_json(tmp_path, contenido)) is None


def test_archivo_ausente_es_none(tmp_path):
    assert leer_email(tmp_path / "no-existe.json") is None


def test_guardar_y_leer_ultimo(tmp_path):
    estado = tmp_path / "state"
    assert leer_ultimo(estado) is None
    guardar_email(estado, "a@b.cl")
    assert leer_ultimo(estado) == "a@b.cl"
    archivo = estado / "cuenta.json"
    assert stat.S_IMODE(archivo.stat().st_mode) == 0o600
    assert json.loads(archivo.read_text()) == {"email": "a@b.cl"}
    assert not list(estado.glob("*.tmp"))


def test_estado_corrupto_es_none(tmp_path):
    estado = tmp_path / "state"
    estado.mkdir()
    (estado / "cuenta.json").write_text("{roto")
    assert leer_ultimo(estado) is None


def test_candado_no_bloqueante(tmp_path):
    estado = tmp_path / "state"
    with candado_traspaso(estado) as primero:
        assert primero is True
        with candado_traspaso(estado) as segundo:
            assert segundo is False
    with candado_traspaso(estado) as otra_vez:
        assert otra_vez is True
```

**Verificación:** `uv run pytest -q tests/test_cuenta.py` → `13 passed`.

**Criterios:** ninguna referencia a `.credentials.json` en el módulo; ningún `print` ni log; `cuenta.json` 0600 en un directorio 0700.

## Tarea 2: Paneles interactivos de `claude` en tmux

**Archivos:** crear `src/xeon_rc/paneles.py`; ampliar `tests/helpers.py`; crear `tests/test_paneles.py`.

**Firmas y contratos:**
```python
FORMATO_PANEL = "#{pane_id}\t#{session_name}\t#{window_index}\t#{window_name}\t#{pane_current_command}\t#{pane_current_path}"
PANE_ID_RE = re.compile(r"%\d+")
TEXTO_RC = "/remote-control"
MARCA_OCUPADO = "esc to interrupt"
MARCA_MENU_ACTIVO = "Disconnect this session"
MARCA_ACTIVO = "/remote-control is active"
ESPERA_MENU = 5.0
ResultadoPanel = Literal["reconectado", "ya_activo", "ocupado", "fallo"]

@dataclass(frozen=True)
class PanelClaude:
    pane_id: str; sesion: str; indice: str; ventana: str; cwd: str

def listar_paneles_claude(runner: Runner, excluir_sesion: str | None = None) -> list[PanelClaude]:
    """runner(["tmux","list-panes","-a","-F",FORMATO_PANEL]) en el servidor POR DEFECTO (sin -L).
    rc != 0 -> []. Solo líneas de 6 campos, pane_current_command == "claude", pane_id que cumpla PANE_ID_RE
    y sesión distinta de excluir_sesion."""

def en_reposo(pantalla: str) -> bool:
    """False si contiene MARCA_OCUPADO. Toma la última línea que contiene '❯'; True solo si al quitarle
    espacios (incluido NBSP) y '│' queda exactamente '❯'. Sin línea de prompt, False."""

def reconectar_panel(panel: PanelClaude, runner: Runner, sleep: Callable[[float], None],
                     espera: float = ESPERA_MENU) -> ResultadoPanel:
    """1) capture ["tmux","capture-pane","-p","-J","-t",pane_id]; rc != 0 -> "fallo"; not en_reposo -> "ocupado" (sin teclas).
    2) ["tmux","send-keys","-t",pane_id,"-l",TEXTO_RC] y luego ["tmux","send-keys","-t",pane_id,"Enter"].
    3) sleep(espera); capture.
    4) MARCA_MENU_ACTIVO -> ["tmux","send-keys","-t",pane_id,"Escape"] -> "ya_activo" (NUNCA un segundo Enter).
       MARCA_ACTIVO -> "reconectado". Otra cosa -> "fallo" (no se teclea nada más)."""
```

**Agregar a `tests/helpers.py`:**
```python
REPOSO = "● Listo.\n\n────────\n❯ \n────────\n  ? for shortcuts\n"
OCUPADO = "✻ Pensando… (12s · esc to interrupt)\n────────\n❯ \n────────\n"
ESCRIBIENDO = "────────\n❯ arregla el test\n────────\n"
MENU = "Remote Control\n❯ 1. Continue\n  2. Disconnect this session\n"
ACTIVO = "❯ /remote-control\n  ⎿  /remote-control is active\n────────\n❯ \n"


class FakeTmuxInteractivo:
    """Simula el servidor tmux por defecto: list-panes, capture-pane y send-keys."""

    def __init__(self, paneles, pantallas, tras_enter=None, sin_servidor=False):
        self.paneles = list(paneles)
        self.pantallas = dict(pantallas)
        self.tras_enter = dict(tras_enter or {})
        self.sin_servidor = sin_servidor
        self.calls: list[list[str]] = []

    def __call__(self, argv):
        argv = list(argv)
        self.calls.append(argv)
        assert argv[0] == "tmux" and "-L" not in argv
        cmd = argv[1]
        if cmd == "list-panes":
            if self.sin_servidor:
                return subprocess.CompletedProcess(argv, 1, "", "no server running")
            out = "".join("\t".join(p) + "\n" for p in self.paneles)
            return subprocess.CompletedProcess(argv, 0, out, "")
        if cmd == "capture-pane":
            destino = argv[argv.index("-t") + 1]
            return subprocess.CompletedProcess(argv, 0, self.pantallas.get(destino, ""), "")
        if cmd == "send-keys":
            destino = argv[argv.index("-t") + 1]
            if argv[-1] == "Enter" and destino in self.tras_enter:
                self.pantallas[destino] = self.tras_enter[destino]
            if argv[-1] == "Escape":
                self.pantallas[destino] = REPOSO
            return subprocess.CompletedProcess(argv, 0, "", "")
        raise AssertionError(f"subcomando tmux inesperado: {argv}")
```

**Test de aceptación (`tests/test_paneles.py`):**
```python
import pytest

from helpers import ACTIVO, ESCRIBIENDO, MENU, OCUPADO, REPOSO, FakeTmuxInteractivo
from xeon_rc.paneles import FORMATO_PANEL, PanelClaude, en_reposo, listar_paneles_claude, reconectar_panel

PANELES = [
    ("%1", "dev", "1", "app", "claude", "/x/a"),
    ("%2", "dev", "2", "shell", "zsh", "/x"),
    ("%3", "rc-test", "0", "flota", "claude", "/x/f"),
    ("linea-rota",),
]
PANEL = PanelClaude("%1", "dev", "1", "app", "/x/a")


def test_formato_panel():
    assert FORMATO_PANEL == (
        "#{pane_id}\t#{session_name}\t#{window_index}\t#{window_name}\t"
        "#{pane_current_command}\t#{pane_current_path}"
    )


def test_lista_solo_claude_y_excluye_la_flota():
    runner = FakeTmuxInteractivo(PANELES, {})
    assert listar_paneles_claude(runner, excluir_sesion="rc-test") == [PANEL]
    assert runner.calls[0] == ["tmux", "list-panes", "-a", "-F", FORMATO_PANEL]


def test_sin_servidor_tmux_es_lista_vacia():
    assert listar_paneles_claude(FakeTmuxInteractivo([], {}, sin_servidor=True)) == []


def test_pane_id_invalido_se_descarta():
    runner = FakeTmuxInteractivo([("1;rm", "dev", "1", "x", "claude", "/x")], {})
    assert listar_paneles_claude(runner) == []


@pytest.mark.parametrize(
    ("pantalla", "esperado"),
    [
        (REPOSO, True),
        (OCUPADO, False),
        (ESCRIBIENDO, False),
        (MENU, False),
        ("╭────╮\n│ ❯          │\n╰────╯\n", True),
        ("❯\xa0\n", True),
        ("", False),
    ],
)
def test_en_reposo(pantalla, esperado):
    assert en_reposo(pantalla) is esperado


def test_reconecta_panel_en_reposo():
    runner = FakeTmuxInteractivo([], {"%1": REPOSO}, tras_enter={"%1": ACTIVO})
    esperas = []
    assert reconectar_panel(PANEL, runner, esperas.append) == "reconectado"
    envios = [c for c in runner.calls if c[1] == "send-keys"]
    assert envios == [
        ["tmux", "send-keys", "-t", "%1", "-l", "/remote-control"],
        ["tmux", "send-keys", "-t", "%1", "Enter"],
    ]
    assert esperas == [5.0]


def test_menu_de_ya_activo_se_cierra_con_escape_nunca_enter():
    runner = FakeTmuxInteractivo([], {"%1": REPOSO}, tras_enter={"%1": MENU})
    assert reconectar_panel(PANEL, runner, lambda s: None) == "ya_activo"
    teclas = [c[4:] for c in runner.calls if c[1] == "send-keys"]
    assert teclas == [["-l", "/remote-control"], ["Enter"], ["Escape"]]


def test_panel_ocupado_no_recibe_teclas():
    runner = FakeTmuxInteractivo([], {"%1": OCUPADO})
    assert reconectar_panel(PANEL, runner, lambda s: None) == "ocupado"
    assert not [c for c in runner.calls if c[1] == "send-keys"]


def test_pantalla_desconocida_es_fallo_sin_escape():
    runner = FakeTmuxInteractivo([], {"%1": REPOSO}, tras_enter={"%1": "algo raro\n"})
    assert reconectar_panel(PANEL, runner, lambda s: None) == "fallo"
    assert ["Escape"] not in [c[4:] for c in runner.calls if c[1] == "send-keys"]
```

**Verificación:** `uv run pytest -q tests/test_paneles.py` → `15 passed`.

**Criterios:** el texto siempre va con `-l`; nunca `-L`; un panel ocupado no recibe teclas; tras el menú solo Escape.

## Tarea 3: Orquestación del traspaso, reporte y Telegram

**Archivos:** modificar `src/xeon_rc/tmux_manager.py` (nuevo `capture`; refactor de `pending_trust` 255-275); crear `src/xeon_rc/traspaso.py` y `tests/test_traspaso.py`.

**Firmas y contratos:**
```python
# tmux_manager.py
def capture(self, window_id: str) -> str | None:
    """Pantalla visible de la ventana de la flota; None si el id es inválido, la ventana no existe o está muerta,
    o capture-pane falla. pending_trust pasa a usarla (mismo comportamiento)."""

# traspaso.py
INTERVALO = 60.0; INTENTOS = 10; QUIETUD = 120.0; TOPE_MENSAJE = 3900

@dataclass(frozen=True)
class Pendiente:
    sesion: str; ventana: str; cwd: str; motivo: str   # "ocupado" | "fallo" | "ocupada" | "error-reinicio"

EstadoTraspaso = Literal["sin_email", "linea_base", "sin_cambio", "en_curso", "traspasado"]

@dataclass(frozen=True)
class ResultadoTraspaso:
    estado: EstadoTraspaso; email: str | None; reconectadas: int; ya_activas: int
    pendientes: list[Pendiente]; reporte: Path | None; avisado: bool
    def a_dict(self) -> dict: ...  # pendientes como lista de dicts; reporte como str | None

@dataclass
class Dependencias:
    settings: Settings
    manager: TmuxManager            # list_windows, capture, pending_trust, restart
    runner: Runner                  # tmux del servidor por defecto
    enviar: Callable[[str], bool]
    sleep: Callable[[float], None]
    ahora: Callable[[], datetime]
    claude_json: Path
    reportes_dir: Path
    actividad_reciente: Callable[[], set[Path]]   # rutas resueltas activas en los últimos QUIETUD s
    intervalo: float = INTERVALO
    intentos: int = INTENTOS
    espera_menu: float = ESPERA_MENU

    @classmethod
    def reales(cls, settings: Settings, manager: TmuxManager) -> Dependencias:
        """runner=default_runner; sleep=time.sleep; ahora=lambda: datetime.now().astimezone();
        claude_json=Path.home()/".claude.json"; reportes_dir=Path.home()/"Dev/reports/personal";
        actividad_reciente: {p.path.resolve() for p in scan_recent(settings.claude_projects_dir, QUIETUD/3600,
        settings.allowed_roots, now=datetime.now(UTC)).projects}; enviar: si hay token y allowed_chat_id,
        lambda t: enviar_telegram(settings.telegram_bot_token, settings.allowed_chat_id, t); si no, lambda t: False."""

def enviar_telegram(token: SecretStr, chat_id: int, texto: str, *, abrir=None, timeout: float = 15.0) -> bool:
    """POST https://api.telegram.org/bot<token>/sendMessage con urlencode({"chat_id", "text"}), sin parse_mode.
    abrir = abrir or urllib.request.urlopen (se resuelve al llamar). True si status == 200.
    Ante CUALQUIER excepción devuelve False sin imprimir nada (los mensajes pueden traer la URL con el token)."""

def vigilar_cuenta(deps: Dependencias) -> ResultadoTraspaso:
    """1) email = leer_email(claude_json); None -> "sin_email" (no toca nada).
    2) ultimo = leer_ultimo(state_dir); None -> guardar_email y "linea_base". Igual -> "sin_cambio". Ninguno toca tmux.
    3) candado_traspaso(state_dir): no tomado -> "en_curso". Dentro se relee el último email; si ya es igual -> "sin_cambio".
    4) Primera pasada:
       - paneles = listar_paneles_claude(runner, excluir_sesion=settings.tmux_session if settings.tmux_socket is None else None);
         reconectar_panel por cada uno: reconectado -> +1; ya_activo -> ya_activas +1; ocupado/fallo -> Pendiente(sesion, ventana, cwd, motivo).
       - Flota: por cada ventana de manager.list_windows(): reposo = not dead, path no None, not pending_trust,
         path.resolve() fuera de actividad_reciente(), capture no None y sin "esc to interrupt".
         En reposo -> manager.restart(id, resume=True): status "started" -> +1; excepción (ValueError/RuntimeError/OSError)
         o status distinto -> Pendiente(settings.tmux_session, name, str(path), "error-reinicio"). Si no -> Pendiente(..., "ocupada").
    5) Hasta `intentos` veces, mientras haya pendientes: sleep(intervalo) y se reprocesan solo los pendientes
       (paneles por pane_id releyendo la lista; flota por (window_id, pane_pid)). Los que desaparecen se descartan.
    6) Reporte: reportes_dir/traspaso-cuenta-<ahora():%Y%m%d-%H%M>.md (sufijo -2, -3... si existe), 0600.
    7) Mensaje (texto plano, recortado a TOPE_MENSAJE) y deps.enviar(mensaje).
    8) guardar_email(state_dir, email) y "traspasado".
    No imprime ni loguea nada."""
```

**Formato exacto del mensaje:**
```
Traspaso de cuenta en {hostname}
Cuenta nueva: {email}
Reconectadas: {reconectadas}
Seguían activas: {ya_activas}
Pendientes: {n}
- {sesion}:{ventana} — {cwd} ({motivo})
Escribe /rc a mano en las pendientes.      <- solo si n > 0
Reporte: {ruta}
```

**Formato del reporte:** `# Traspaso de cuenta — AAAA-MM-DD HH:MM`, viñetas Host, Cuenta nueva, Reconectadas, Seguían activas; luego `## Pendientes (escribir /rc a mano)` con `` - `sesion:ventana` — cwd (motivo) `` por pendiente, o «Ninguna.».

**Test de aceptación (`tests/test_traspaso.py`):**
```python
import json
from pathlib import Path
from unittest import mock

import pytest
from pydantic import SecretStr

from helpers import ACTIVO, MENU, NOW, OCUPADO, REPOSO, FakeRunner, FakeTmuxInteractivo
from xeon_rc.cuenta import candado_traspaso, guardar_email, leer_ultimo
from xeon_rc.tmux_manager import FleetWindow, StartResult, TmuxManager
from xeon_rc.traspaso import Dependencias, enviar_telegram, vigilar_cuenta


class ManagerFalso:
    def __init__(self, ventanas, pantallas):
        self.ventanas = list(ventanas)
        self.pantallas = dict(pantallas)
        self.reinicios = []

    def list_windows(self):
        return list(self.ventanas)

    def capture(self, window_id):
        return self.pantallas.get(window_id)

    def pending_trust(self, window_id):
        return False

    def restart(self, window_id, *, resume=False):
        self.reinicios.append((window_id, resume))
        vieja = next(v for v in self.ventanas if v.window_id == window_id)
        nueva = FleetWindow("@9" + window_id[1:], vieja.name, vieja.path, vieja.pane_pid + 100, False)
        self.ventanas = [v for v in self.ventanas if v.window_id != window_id] + [nueva]
        return StartResult("started", nueva)


@pytest.fixture
def base(tmp_path, settings, roots):
    claude_json = tmp_path / ".claude.json"
    claude_json.write_text(json.dumps({"oauthAccount": {"emailAddress": "nueva@ejemplo.cl"}}))
    guardar_email(settings.state_dir, "vieja@ejemplo.cl")
    a = roots[0] / "a"
    b = roots[0] / "b"
    a.mkdir()
    b.mkdir()
    return claude_json, a, b


def _deps(settings, manager, runner, claude_json, tmp_path, enviados, esperas, activos=(), sleep=None, **kw):
    return Dependencias(
        settings=settings,
        manager=manager,
        runner=runner,
        enviar=lambda texto: enviados.append(texto) is None,
        sleep=sleep or esperas.append,
        ahora=lambda: NOW,
        claude_json=claude_json,
        reportes_dir=tmp_path / "reports",
        actividad_reciente=lambda: {Path(p) for p in activos},
        **kw,
    )


def test_capture_de_la_flota(settings, roots):
    proyecto = roots[0] / "app"
    proyecto.mkdir()
    runner = FakeRunner()
    runner.default_screen = "hola\n"
    manager = TmuxManager(settings, runner=runner)
    ventana = manager.start(proyecto, resume=False).window
    assert manager.capture(ventana.window_id) == "hola\n"
    assert manager.capture("@99") is None
    assert manager.capture("malo") is None


def test_traspaso_reconecta_reinicia_y_avisa_pendientes(tmp_path, settings, base):
    claude_json, a, b = base
    runner = FakeTmuxInteractivo(
        [
            ("%1", "dev", "1", "app", "claude", "/x/a"),
            ("%2", "dev", "3", "api", "claude", "/x/b"),
            ("%3", "dev", "4", "zsh", "zsh", "/x"),
        ],
        {"%1": REPOSO, "%2": OCUPADO},
        tras_enter={"%1": ACTIVO},
    )
    manager = ManagerFalso(
        [FleetWindow("@1", "a", a, 111, False), FleetWindow("@2", "b", b, 222, False)],
        {"@1": "Remote Control listo\n", "@2": "Remote Control listo\n"},
    )
    enviados, esperas = [], []
    r = vigilar_cuenta(
        _deps(settings, manager, runner, claude_json, tmp_path, enviados, esperas, activos={b.resolve()})
    )
    assert r.estado == "traspasado" and r.email == "nueva@ejemplo.cl"
    assert r.reconectadas == 2 and r.ya_activas == 0
    assert manager.reinicios == [("@1", True)]
    assert sorted((p.sesion, p.ventana) for p in r.pendientes) == [("dev", "api"), ("rc-test", "b")]
    assert esperas.count(60.0) == 10
    assert not any(c[1] == "send-keys" and c[3] == "%2" for c in runner.calls)
    assert len(enviados) == 1
    msg = enviados[0]
    assert "nueva@ejemplo.cl" in msg and "Reconectadas: 2" in msg
    assert "dev:api" in msg and "/x/b" in msg and "rc-test:b" in msg and "/rc" in msg
    assert "vieja@ejemplo.cl" not in msg
    reporte = tmp_path / "reports" / "traspaso-cuenta-20261122-1200.md"
    assert r.reporte == reporte and reporte.is_file()
    texto = reporte.read_text()
    assert "dev:api" in texto and "rc-test:b" in texto and "/x/b" in texto
    assert leer_ultimo(settings.state_dir) == "nueva@ejemplo.cl"


def test_pendiente_que_se_libera_se_reconecta(tmp_path, settings, base):
    claude_json, _, _ = base
    runner = FakeTmuxInteractivo(
        [("%2", "dev", "3", "api", "claude", "/x/b")], {"%2": OCUPADO}, tras_enter={"%2": ACTIVO}
    )
    enviados, esperas = [], []

    def dormir(segundos):
        esperas.append(segundos)
        if segundos == 60.0:
            runner.pantallas["%2"] = REPOSO

    r = vigilar_cuenta(
        _deps(settings, ManagerFalso([], {}), runner, claude_json, tmp_path, enviados, esperas, sleep=dormir)
    )
    assert r.pendientes == [] and r.reconectadas == 1
    assert esperas.count(60.0) == 1
    assert "Pendientes: 0" in enviados[0]


def test_sesion_con_rc_ya_activo_se_cierra_con_escape(tmp_path, settings, base):
    claude_json, _, _ = base
    runner = FakeTmuxInteractivo(
        [("%1", "dev", "1", "app", "claude", "/x/a")], {"%1": REPOSO}, tras_enter={"%1": MENU}
    )
    enviados, esperas = [], []
    r = vigilar_cuenta(_deps(settings, ManagerFalso([], {}), runner, claude_json, tmp_path, enviados, esperas))
    assert r.reconectadas == 0 and r.ya_activas == 1 and r.pendientes == []
    teclas = [c[4:] for c in runner.calls if c[1] == "send-keys"]
    assert teclas == [["-l", "/remote-control"], ["Enter"], ["Escape"]]
    assert "Seguían activas: 1" in enviados[0]


def test_sin_cambio_no_toca_nada(tmp_path, settings, base):
    claude_json, _, _ = base
    guardar_email(settings.state_dir, "nueva@ejemplo.cl")
    runner = FakeTmuxInteractivo([], {})
    manager = mock.Mock()
    enviados, esperas = [], []
    r = vigilar_cuenta(_deps(settings, manager, runner, claude_json, tmp_path, enviados, esperas))
    assert r.estado == "sin_cambio"
    assert runner.calls == [] and manager.mock_calls == [] and enviados == [] and esperas == []
    assert not (tmp_path / "reports").exists()


def test_primera_vez_guarda_linea_base(tmp_path, settings, base):
    claude_json, _, _ = base
    (settings.state_dir / "cuenta.json").unlink()
    runner = FakeTmuxInteractivo([], {})
    manager = mock.Mock()
    enviados, esperas = [], []
    r = vigilar_cuenta(_deps(settings, manager, runner, claude_json, tmp_path, enviados, esperas))
    assert r.estado == "linea_base"
    assert leer_ultimo(settings.state_dir) == "nueva@ejemplo.cl"
    assert runner.calls == [] and manager.mock_calls == [] and enviados == []


def test_sin_email_no_hace_nada(tmp_path, settings, base):
    claude_json, _, _ = base
    claude_json.write_text("{}")
    runner = FakeTmuxInteractivo([], {})
    enviados, esperas = [], []
    r = vigilar_cuenta(_deps(settings, mock.Mock(), runner, claude_json, tmp_path, enviados, esperas))
    assert r.estado == "sin_email"
    assert leer_ultimo(settings.state_dir) == "vieja@ejemplo.cl"
    assert runner.calls == [] and enviados == []


def test_traspaso_en_curso_no_se_pisa(tmp_path, settings, base):
    claude_json, _, _ = base
    runner = FakeTmuxInteractivo([], {})
    enviados, esperas = [], []
    with candado_traspaso(settings.state_dir) as tomado:
        assert tomado
        r = vigilar_cuenta(_deps(settings, mock.Mock(), runner, claude_json, tmp_path, enviados, esperas))
    assert r.estado == "en_curso"
    assert runner.calls == [] and enviados == []
    assert leer_ultimo(settings.state_dir) == "vieja@ejemplo.cl"


def test_error_al_reiniciar_queda_pendiente_sin_filtrar_detalle(tmp_path, settings, base):
    claude_json, a, _ = base
    manager = ManagerFalso([FleetWindow("@1", "a", a, 111, False)], {"@1": "listo\n"})
    manager.restart = mock.Mock(side_effect=RuntimeError("tmux /ruta/interna"))
    enviados, esperas = [], []
    r = vigilar_cuenta(
        _deps(settings, manager, FakeTmuxInteractivo([], {}), claude_json, tmp_path, enviados, esperas, intentos=1)
    )
    assert [(p.ventana, p.motivo) for p in r.pendientes] == [("a", "error-reinicio")]
    assert "/ruta/interna" not in enviados[0]


def test_enviar_telegram_no_filtra_token(capsys):
    vistos = []

    def abrir(req, timeout):
        vistos.append((req.full_url, req.data, timeout))
        raise OSError(f"fallo conectando a {req.full_url}")

    assert enviar_telegram(SecretStr("123:SECRETO"), 42, "hola", abrir=abrir) is False
    salida = capsys.readouterr()
    assert "SECRETO" not in salida.out + salida.err
    assert vistos[0][0] == "https://api.telegram.org/bot123:SECRETO/sendMessage"
    assert b"chat_id=42" in vistos[0][1] and b"text=hola" in vistos[0][1]


class _Resp:
    status = 200

    def __enter__(self):
        return self

    def __exit__(self, *exc):
        return False

    def read(self):
        return b'{"ok":true}'


def test_enviar_telegram_ok():
    assert enviar_telegram(SecretStr("1:x"), 42, "hola", abrir=lambda req, timeout: _Resp()) is True


def test_reales_sin_token_no_envia(settings, monkeypatch):
    monkeypatch.setattr("urllib.request.urlopen", lambda *a, **k: pytest.fail("no debe haber red"))
    deps = Dependencias.reales(settings, mock.Mock())
    assert deps.enviar("hola") is False
    assert deps.claude_json == Path.home() / ".claude.json"
    assert deps.reportes_dir == Path.home() / "Dev" / "reports" / "personal"


def test_reales_con_token_usa_chat_permitido(settings, monkeypatch):
    vistos = []

    def abrir(req, timeout):
        vistos.append(req.data)
        return _Resp()

    monkeypatch.setattr("urllib.request.urlopen", abrir)
    con_token = settings.model_copy(
        update={"telegram_bot_token": SecretStr("1:x"), "telegram_allowed_user_id": 42}
    )
    assert Dependencias.reales(con_token, mock.Mock()).enviar("hola") is True
    assert b"chat_id=42" in vistos[0]
```

**Verificación:** `uv run pytest -q tests/test_traspaso.py tests/test_tmux_manager.py tests/test_trust_manager.py` → todos pasan (13 en `test_traspaso.py`, sin regresiones en `pending_trust`).

**Criterios:** sin `print` ni logs en `traspaso.py`; el token solo con `get_secret_value()` dentro de `enviar_telegram`; `urlopen` con `# noqa: S310` («URL https fija»); la flota solo se reinicia en reposo; el email se guarda al final.

## Tarea 4: Subcomando `vigilar-cuenta` y unidades systemd

**Archivos:** modificar `src/xeon_rc/cli.py` (imports 21-24, parser 94-97, despacho 183-190, nueva `_texto_vigilar`) e `install.sh` (tras la 72 y la 78); crear `deploy/xeon-rc-orchestrator-cuenta.service.in`, `.path`, `.timer` y `tests/test_cli_vigilar.py`; agregar un test a `tests/test_install.py`.

**Contratos:**
- `sub.add_parser("vigilar-cuenta", parents=[comun], help="traspasa Remote Control si cambió la cuenta de Claude")`.
- En `_despachar`: `datos = vigilar_cuenta(Dependencias.reales(fleet.settings, fleet.manager)).a_dict()`, `_emitir(args, datos, _texto_vigilar(datos))`, `return 0`.
- `_texto_vigilar`: sin_cambio → `Sin cambio de cuenta.`; linea_base → `Cuenta registrada como línea base.`; sin_email → `No se pudo leer la cuenta activa.`; en_curso → `Ya hay un traspaso en curso.`; traspasado → `Traspaso: {reconectadas} reconectadas, {len(pendientes)} pendientes.`
- `deploy/xeon-rc-orchestrator-cuenta.service.in`:
  ```
  [Unit]
  Description=xeon-rc-orchestrator: traspasa Remote Control cuando cambia la cuenta de Claude Code

  [Service]
  Type=oneshot
  ExecStart=@REPO@/.venv/bin/python -P -m xeon_rc.cli vigilar-cuenta
  WorkingDirectory=%h
  Environment=PYTHONUNBUFFERED=1
  Environment=PATH=%h/.local/bin:%h/bin:/usr/local/bin:/usr/bin:/bin
  TimeoutStartSec=20min
  Nice=10
  NoNewPrivileges=yes
  ```
- `deploy/xeon-rc-orchestrator-cuenta.path`:
  ```
  [Unit]
  Description=xeon-rc-orchestrator: vigila el cambio de cuenta de Claude Code

  [Path]
  PathChanged=%h/.claude/.credentials.json
  PathChanged=%h/.claude.json
  Unit=xeon-rc-orchestrator-cuenta.service

  [Install]
  WantedBy=default.target
  ```
- `deploy/xeon-rc-orchestrator-cuenta.timer`:
  ```
  [Unit]
  Description=xeon-rc-orchestrator: respaldo del vigilante de cuenta, cada 5 minutos

  [Timer]
  OnBootSec=2min
  OnUnitActiveSec=5min
  Unit=xeon-rc-orchestrator-cuenta.service

  [Install]
  WantedBy=timers.target
  ```
- `install.sh`, después de la línea 72:
  ```bash
  # El vigilante de cuenta: la unidad se renderiza; el .path y el .timer se copian tal cual.
  sed "s|@REPO@|$REPO|g" "$REPO/deploy/xeon-rc-orchestrator-cuenta.service.in" \
      > "$HOME/.config/systemd/user/xeon-rc-orchestrator-cuenta.service"
  install -m 644 "$REPO/deploy/xeon-rc-orchestrator-cuenta.path" "$REPO/deploy/xeon-rc-orchestrator-cuenta.timer" \
      "$HOME/.config/systemd/user/"
  ```
  Después de la línea 78 (siempre; sin token solo no avisa):
  ```bash
  "$SYSTEMCTL" --user enable --now xeon-rc-orchestrator-cuenta.path
  "$SYSTEMCTL" --user enable --now xeon-rc-orchestrator-cuenta.timer
  ```

**Test de aceptación (`tests/test_cli_vigilar.py`):**
```python
import json
from pathlib import Path
from unittest import mock

from xeon_rc import cli
from xeon_rc.traspaso import Pendiente, ResultadoTraspaso

ROOT = Path(__file__).resolve().parent.parent


def _fleet(settings):
    fleet = mock.Mock()
    fleet.settings = settings
    return fleet


def test_vigilar_cuenta_json(settings, capsys, monkeypatch):
    visto = {}

    def falso(deps):
        visto["deps"] = deps
        return ResultadoTraspaso("sin_cambio", "a@b.cl", 0, 0, [], None, False)

    reales = mock.Mock(return_value="DEPS")
    monkeypatch.setattr(cli, "vigilar_cuenta", falso)
    monkeypatch.setattr(cli.Dependencias, "reales", reales)
    fleet = _fleet(settings)
    assert cli.main(["vigilar-cuenta", "--json"], fleet=fleet) == 0
    assert json.loads(capsys.readouterr().out)["estado"] == "sin_cambio"
    assert visto["deps"] == "DEPS"
    reales.assert_called_once_with(settings, fleet.manager)


def test_vigilar_cuenta_texto(settings, capsys, monkeypatch):
    resultado = ResultadoTraspaso(
        "traspasado", "a@b.cl", 2, 0, [Pendiente("dev", "api", "/x/b", "ocupado")], None, True
    )
    monkeypatch.setattr(cli, "vigilar_cuenta", lambda deps: resultado)
    monkeypatch.setattr(cli.Dependencias, "reales", mock.Mock(return_value="DEPS"))
    assert cli.main(["vigilar-cuenta"], fleet=_fleet(settings)) == 0
    assert capsys.readouterr().out.strip() == "Traspaso: 2 reconectadas, 1 pendientes."


def test_unidades_del_vigilante():
    svc = (ROOT / "deploy" / "xeon-rc-orchestrator-cuenta.service.in").read_text()
    ruta = (ROOT / "deploy" / "xeon-rc-orchestrator-cuenta.path").read_text()
    tim = (ROOT / "deploy" / "xeon-rc-orchestrator-cuenta.timer").read_text()
    assert "Type=oneshot" in svc
    assert "ExecStart=@REPO@/.venv/bin/python -P -m xeon_rc.cli vigilar-cuenta" in svc
    assert "TimeoutStartSec=20min" in svc and "TELEGRAM" not in svc and "credentials" not in svc
    assert "PathChanged=%h/.claude/.credentials.json" in ruta and "PathChanged=%h/.claude.json" in ruta
    assert "Unit=xeon-rc-orchestrator-cuenta.service" in ruta and "WantedBy=default.target" in ruta
    assert "OnUnitActiveSec=5min" in tim and "Unit=xeon-rc-orchestrator-cuenta.service" in tim
    assert "WantedBy=timers.target" in tim
```

**Agregar al final de `tests/test_install.py`:**
```python
def test_install_instala_vigilante_de_cuenta(env):
    home, log, e = env
    r = _run(e)
    assert r.returncode == 0, r.stderr
    unidades = home / ".config/systemd/user"
    svc = (unidades / "xeon-rc-orchestrator-cuenta.service").read_text()
    assert "@REPO@" not in svc
    assert f"ExecStart={ROOT.resolve()}/.venv/bin/python -P -m xeon_rc.cli vigilar-cuenta" in svc
    assert (unidades / "xeon-rc-orchestrator-cuenta.path").is_file()
    assert (unidades / "xeon-rc-orchestrator-cuenta.timer").is_file()
    calls = log.read_text()
    assert "enable --now xeon-rc-orchestrator-cuenta.path" in calls
    assert "enable --now xeon-rc-orchestrator-cuenta.timer" in calls
```

**Verificación:** `uv run pytest -q tests/test_cli_vigilar.py tests/test_install.py tests/test_cli.py` y `systemd-analyze --user verify deploy/xeon-rc-orchestrator-cuenta.path deploy/xeon-rc-orchestrator-cuenta.timer` → todos pasan; systemd-analyze sin errores de sintaxis (aviso por la .service no instalada es aceptable).

**Criterios:** salida 0 en todos los estados normales; las unidades sin `EnvironmentFile` ni datos de cuenta; el `.path` vigila el mtime de `.credentials.json` sin que el código lo lea.

## Tarea 5: `cdev [ruta]`

**Archivos:** crear `scripts/cdev` (0755) y `tests/test_cdev.py`; modificar `install.sh` junto a la línea 53 (`ln -sfn "$REPO/scripts/cdev" "$HOME/bin/cdev"`); agregar un test a `tests/test_install.py`; sección breve en `README.md`.

**Contrato: `scripts/cdev` completo:**
```bash
#!/usr/bin/env bash
# cdev [ruta]: abre `claude` interactivo en una ventana nueva de la sesión tmux «dev».
# La ventana se llama como el repo (git toplevel) y arranca en la ruta (por defecto el cwd).
# Dentro de tmux hace switch-client; fuera, attach. Así toda sesión queda alcanzable por rc-fleet vigilar-cuenta.
set -euo pipefail

TMUX_BIN="${TMUX_BIN:-tmux}"
CLAUDE_CMD="${CDEV_CLAUDE:-claude}"

destino="${1:-$PWD}"
if [[ ! -d "$destino" ]]; then
    printf 'cdev: no es un directorio: %s\n' "$destino" >&2
    exit 2
fi
destino="$(cd "$destino" && pwd -P)"
raiz="$(git -C "$destino" rev-parse --show-toplevel 2>/dev/null || printf '%s' "$destino")"
nombre="$(basename "$raiz")"
nombre="${nombre//[^A-Za-z0-9._-]/_}"
nombre="${nombre:0:30}"
# tmux expande formatos en -c: un '#' literal se escribe '##' (evita #(cmd)).
cwd_tmux="${destino//#/##}"

if "$TMUX_BIN" has-session -t '=dev' 2>/dev/null; then
    ventana="$("$TMUX_BIN" new-window -d -t '=dev:' -n "$nombre" -c "$cwd_tmux" -P -F '#{window_id}' -- "$CLAUDE_CMD")"
else
    ventana="$("$TMUX_BIN" new-session -d -s dev -n "$nombre" -c "$cwd_tmux" -P -F '#{window_id}' -- "$CLAUDE_CMD")"
fi

if [[ -n "${TMUX:-}" ]]; then
    exec "$TMUX_BIN" switch-client -t "$ventana"
fi
exec "$TMUX_BIN" attach-session -t "$ventana"
```

**Test de aceptación (`tests/test_cdev.py`):**
```python
import subprocess
from pathlib import Path

import pytest

SCRIPT = Path(__file__).resolve().parent.parent / "scripts" / "cdev"


@pytest.fixture
def tmux_falso(tmp_path):
    log = tmp_path / "tmux.log"
    marca = tmp_path / "hay-sesion-dev"
    bin_dir = tmp_path / "bin"
    bin_dir.mkdir()
    falso = bin_dir / "tmux"
    falso.write_text(
        "#!/usr/bin/env bash\n"
        f'printf "%s\\n" "$*" >> "{log}"\n'
        'case "$1" in\n'
        f'  has-session) [[ -f "{marca}" ]] ;;\n'
        f'  new-session) : > "{marca}"; echo "@7" ;;\n'
        '  new-window) echo "@8" ;;\n'
        "  *) exit 0 ;;\n"
        "esac\n"
    )
    falso.chmod(0o755)
    return falso, log, marca


def _cdev(tmux, cwd, *args, dentro_de_tmux=False):
    env = {"PATH": "/usr/bin:/bin", "HOME": str(cwd), "TMUX_BIN": str(tmux)}
    if dentro_de_tmux:
        env["TMUX"] = "/tmp/tmux-1000/default,1,0"
    return subprocess.run(
        ["bash", str(SCRIPT), *args], cwd=cwd, env=env, capture_output=True, text=True, check=False
    )


def test_crea_sesion_dev_y_hace_attach(tmp_path, tmux_falso):
    tmux, log, _ = tmux_falso
    proyecto = tmp_path / "mi-proyecto"
    proyecto.mkdir()
    r = _cdev(tmux, proyecto)
    assert r.returncode == 0, r.stderr
    ruta = str(proyecto.resolve())
    assert log.read_text().splitlines() == [
        "has-session -t =dev",
        f"new-session -d -s dev -n mi-proyecto -c {ruta} -P -F #{{window_id}} -- claude",
        "attach-session -t @7",
    ]


def test_sesion_existente_dentro_de_tmux_hace_switch_y_usa_nombre_del_repo(tmp_path, tmux_falso):
    tmux, log, marca = tmux_falso
    marca.touch()
    repo = tmp_path / "repo-x"
    sub = repo / "src" / "mod"
    sub.mkdir(parents=True)
    subprocess.run(["git", "init", "-q", str(repo)], check=True)
    r = _cdev(tmux, tmp_path, str(sub), dentro_de_tmux=True)
    assert r.returncode == 0, r.stderr
    lineas = log.read_text().splitlines()
    assert lineas[1] == f"new-window -d -t =dev: -n repo-x -c {sub.resolve()} -P -F #{{window_id}} -- claude"
    assert lineas[2] == "switch-client -t @8"


def test_ruta_inexistente_falla_sin_tocar_tmux(tmp_path, tmux_falso):
    tmux, log, _ = tmux_falso
    r = _cdev(tmux, tmp_path, str(tmp_path / "no-existe"))
    assert r.returncode == 2
    assert "no es un directorio" in r.stderr
    assert not log.exists()


def test_nombre_y_ruta_se_sanean(tmp_path, tmux_falso):
    tmux, log, _ = tmux_falso
    raro = tmp_path / "a b#c"
    raro.mkdir()
    r = _cdev(tmux, tmp_path, str(raro))
    assert r.returncode == 0, r.stderr
    linea = log.read_text().splitlines()[1]
    assert "-n a_b_c " in linea
    assert f"-c {tmp_path.resolve()}/a b##c " in linea
```

**Agregar a `tests/test_install.py`:**
```python
def test_install_enlaza_cdev(env):
    home, _, e = env
    r = _run(e)
    assert r.returncode == 0, r.stderr
    cdev = home / "bin/cdev"
    assert cdev.is_symlink() and os.readlink(cdev) == str(ROOT.resolve() / "scripts/cdev")
```

**Verificación:** `bash -n scripts/cdev && uv run pytest -q tests/test_cdev.py tests/test_install.py` → sin errores; `4 passed` en `test_cdev.py` y todo `test_install.py` en verde.

**Criterios:** no se toca `~/.claude/settings.json`; nombre saneado; `#` escapado; ruta inválida sale 2 sin llamar a tmux.

## Tarea 6: Verificación final

1. `uv run pytest -q` → 0 failed, 0 errors.
2. `uv run ruff check .` → `All checks passed!`.
3. `bash -n scripts/cdev install.sh` → sin salida.
4. `red-team-fuzzer .` → sin hallazgos críticos ni altos nuevos en `cuenta.py`, `paneles.py`, `traspaso.py`, `scripts/cdev`.
5. `universal-pattern-detector --with-semgrep .` → sin hallazgos nuevos de severidad alta.
6. `grep -rn "credentials" src/` → 0 coincidencias; `get_secret_value` en `traspaso.py` solo dentro de `enviar_telegram`.

Todas registradas con `verificar.sh traspaso-cuenta final '<comando>'`.

## Tarea 7: La cuenta activa vive en `~/.claude/.config.json` (corrección del diagnóstico)

**Diagnóstico nuevo (verificado en el Xeon, 22-nov 19:40):** la CLI 2.1.330 usa `~/.claude/.config.json` (`oauthAccount.emailAddress` = cuenta actual, mtime de hoy); `~/.claude.json` quedó viejo (septiembre, otra cuenta). La CLI lo avisa: «Two Claude Code config files exist: this run uses /home/cesar/.claude/.config.json, not /home/cesar/.claude.json». Con lo construido en Tareas 1-4 el vigilante lee el archivo viejo y nunca detecta el cambio.

**Archivos:** `src/xeon_rc/cuenta.py`, `src/xeon_rc/traspaso.py:143`, `deploy/xeon-rc-orchestrator-cuenta.path`, `tests/test_cuenta.py`, `tests/test_traspaso.py`, `tests/test_cli_vigilar.py`.

**Contratos:**
```python
# cuenta.py
def archivo_cuenta(home: Path) -> Path:
    """home/.claude/.config.json si existe como archivo regular; si no, home/.claude.json."""
```
- `Dependencias.reales`: `claude_json=archivo_cuenta(Path.home())`.
- `.path`: agregar `PathChanged=%h/.claude/.config.json` (se conservan las otras dos líneas).

**Tests de aceptación (agregar):**
```python
# tests/test_cuenta.py
from xeon_rc.cuenta import archivo_cuenta


def test_archivo_cuenta_prefiere_config_json(tmp_path):
    (tmp_path / ".claude").mkdir()
    nuevo = tmp_path / ".claude" / ".config.json"
    viejo = tmp_path / ".claude.json"
    viejo.write_text("{}")
    assert archivo_cuenta(tmp_path) == viejo
    nuevo.write_text("{}")
    assert archivo_cuenta(tmp_path) == nuevo


def test_archivo_cuenta_ignora_directorio(tmp_path):
    (tmp_path / ".claude" / ".config.json").mkdir(parents=True)
    assert archivo_cuenta(tmp_path) == tmp_path / ".claude.json"
```
```python
# tests/test_traspaso.py (reemplaza la aserción de claude_json en test_reales_sin_token_no_envia)
    from xeon_rc.cuenta import archivo_cuenta
    assert deps.claude_json == archivo_cuenta(Path.home())
```
```python
# tests/test_cli_vigilar.py, dentro de test_unidades_del_vigilante
    assert "PathChanged=%h/.claude/.config.json" in ruta
```

**Verificación:** `uv run pytest -q tests/test_cuenta.py tests/test_traspaso.py tests/test_cli_vigilar.py` → todo en verde; luego repetir la verificación final completa de la Tarea 6.

## Fuera de alcance

- No tocar `cswap` ni su lógica de rotación.
- No leer ni modificar `~/.claude/.credentials.json` (solo su mtime, vía la unidad `.path`).
- No modificar `~/.claude/settings.json` ni `~/.claude.json` (solo se lee `oauthAccount.emailAddress`).
- No tocar sesiones de Claude fuera de tmux.
- No enviar teclas a paneles ocupados ni reiniciar ventanas de la flota ocupadas.
- No enviar Enter sobre el menú de «/remote-control» ya activo; solo Escape.
- No cambiar el bot de Telegram ni agregarle comandos.
- No ejecutar `install.sh` en el host durante la construcción (eso se hace tras la aprobación).

PLAN_LISTO
