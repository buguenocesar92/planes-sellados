# Plan xrc-traspaso-seguro: el traspaso de cuenta no filtra datos ni toca otra entidad (XRC-1, XRC-2)

- Repo: `xeon-rc-orchestrator` (Hefesto; Python 3.12, pytest, ruff). Base `origin/develop` @ `c977a09`.
- Worktree: `/home/cesar/ai-worktrees/xrc-traspaso-seguro`, rama `bugfix/xrc-traspaso-seguro`.
- Informe: `~/Dev/reports/personal/auditoria-hefesto-xeon-rc-orchestrator-20261201.md` (XRC-1, XRC-2).
- Regla: a Telegram solo van estado y nombres, nunca emails, rutas ni datos. Las entidades (Hefesto, Graneros
  `~/Dev/muni`, muni-kit `~/Dev/muni-kit`) no se mezclan: el traspaso de la cuenta de Claude solo toca sesiones
  de Hefesto.

## Diagnóstico

### XRC-1: el aviso (y el reporte) llevan email y rutas absolutas

- `src/xeon_rc/traspaso.py:273-287` (`_mensaje`): línea 278 `Cuenta nueva: {email}`, línea 283
  `- {p.sesion}:{p.ventana} — {p.cwd} ({p.motivo})`, línea 286 `Reporte: {reporte}` (ruta absoluta).
- `src/xeon_rc/traspaso.py:239-270` (`_escribir_reporte`): línea 246 `- Cuenta nueva: {email}`, línea 254
  `` - `{p.sesion}:{p.ventana}` — {p.cwd} ({p.motivo}) ``. Se escribe en `~/Dev/reports/personal`
  (`traspaso.py:144`), carpeta de Hefesto, aunque el cwd sea de muni.
- Envío: `traspaso.py:323` → `enviar_telegram` (`traspaso.py:75-95`).
- `window_name` de tmux (`paneles.py:18`, campo `ventana`) es texto libre: con `automatic-rename` puede
  traer una ruta o un correo. Hoy va tal cual al aviso.
- Los tests lo fijan como esperado: `tests/test_traspaso.py:103-104` (`"nueva@ejemplo.cl" in msg`,
  `"/x/b" in msg`) y `tests/test_traspaso.py:109` (`"/x/b" in texto`).

### XRC-2: se teclea `/remote-control` en cualquier panel `claude` del host

- `src/xeon_rc/paneles.py:42-59` (`listar_paneles_claude`): devuelve todo panel cuyo comando es `claude`, sin
  mirar `cwd`.
- `src/xeon_rc/traspaso.py:200-207` (`_primera_pasada`) y `traspaso.py:210-227` (`_reintentar`) llaman a
  `_procesar_panel` (`traspaso.py:159-167`) → `reconectar_panel` → `send-keys` (`paneles.py:107-108`) sin
  validar `panel.cwd`.
- `ALLOWED_ROOTS` (`config.py:48`) incluye `~/Dev/muni` por omisión (la flota abre sesiones municipales), así
  que **no sirve** como filtro del traspaso: hace falta una lista propia, `TRASPASO_ROOTS`, por omisión
  `~/Dev/personal:~/ai-worktrees`.
- `~/ai-worktrees` también aloja worktrees de repos municipales. Un worktree tiene un archivo `.git` con
  `gitdir: <repo-real>/.git/worktrees/<n>`; la entidad la da la ruta real de ese `gitdir`, no la del worktree.
  Se lee el archivo directamente: **no se ejecuta `git`** (un repo ajeno podría traer `core.fsmonitor`).
- `validate_project_path` (`src/xeon_rc/paths.py:37-75`) ya hace lo necesario para la ruta del panel:
  rechaza relativas, `..`, NUL, `#` y controles, resuelve symlinks (realpath) y exige estar estrictamente
  dentro de una raíz y que exista como directorio.
- `tests/test_traspaso.py:76-145` usa cwd ficticios (`/x/a`, `/x/b`) que con el filtro quedan fuera: hay que
  reescribirlos con carpetas reales del fixture `base`.

### Contrato que cambia (se declara)

- Nuevo ajuste `traspaso_roots` (env `TRASPASO_ROOTS`, separado por `:`), por omisión
  `[~/Dev/personal, ~/ai-worktrees]`, normalizado con `expanduser().resolve()`. Vacío o solo espacios = valor
  por omisión (convención de `config.py:7-9`).
- Paneles cuyo cwd no pasa `panel_permitido` no se capturan ni reciben teclas: solo se cuentan
  (`fuera_de_alcance`). `~/Dev/muni` y `~/Dev/muni-kit` (relativos a `Path.home()`) se rechazan **siempre**,
  aunque alguien los liste en `TRASPASO_ROOTS`.
- `ResultadoTraspaso` gana el último campo `fuera_de_alcance: int = 0` (los constructores posicionales de
  `tests/test_cli_vigilar.py:21,35` siguen valiendo) y `a_dict()` la clave `"fuera_de_alcance"`.
- Aviso y reporte: sin email, sin cwd, sin rutas; pendientes como `sesion:ventana`, con nombres saneados.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un filtro (una función pura) y el cambio de texto de dos
  funciones; un arreglo de causa no es un patrón.

## Preparación (una vez)

```bash
cd /home/cesar/ai-worktrees/xrc-traspaso-seguro
~/bin/carga-segura xrc-sync -- uv sync --frozen
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
```

## Tarea 1: el aviso y el reporte no llevan email ni rutas (XRC-1)

Archivos: `src/xeon_rc/traspaso.py`, `tests/test_traspaso.py`.

### Contrato

1. En `traspaso.py`:

   ```python
   NOMBRE_SEGURO_RE = re.compile(r"[A-Za-z0-9._-]{1,32}", re.ASCII)


   def _nombre(texto: str) -> str:
       """Nombre de sesión o ventana apto para el aviso: si no es un nombre simple, ``?``."""
       return texto if NOMBRE_SEGURO_RE.fullmatch(texto) else "?"
   ```

2. `_mensaje(deps, acum, pendientes, reporte)` (**sin** `email`) devuelve estas líneas, en orden, unidas con
   `\n` y cortadas a `TOPE_MENSAJE` como hoy:

   ```
   Traspaso de cuenta en {hostname}
   Reconectadas: {reconectadas}
   Seguían activas: {ya_activas}
   Pendientes: {len(pendientes)}
   - {_nombre(sesion)}:{_nombre(ventana)} ({motivo})      ← una por pendiente
   Escribe /rc a mano en las pendientes.                   ← solo si hay pendientes
   Reporte: {reporte.name}
   ```

3. `_escribir_reporte(deps, ahora, acum, pendientes)` (**sin** `email`) escribe:

   ```
   # Traspaso de cuenta — {ahora:%Y-%m-%d %H:%M}

   - Host: {hostname}
   - Reconectadas: {reconectadas}
   - Seguían activas: {ya_activas}

   ## Pendientes (escribir /rc a mano)

   - `{_nombre(sesion)}:{_nombre(ventana)}` ({motivo})    ← una por pendiente, o «Ninguna.»
   ```

   Nombre de archivo, directorio, `O_EXCL` y modo `0o600` no cambian.
4. Actualizar las llamadas en `vigilar_cuenta` (`traspaso.py:322-323`). `ResultadoTraspaso.email`,
   `Pendiente.cwd` y `a_dict()` siguen (salida local de `rc-fleet vigilar-cuenta`, fuera de alcance).
5. Docstring del módulo: agregar «El aviso y el reporte solo llevan contadores y `sesion:ventana`: nunca el
   email de la cuenta ni rutas.»

### Tests (escribir primero)

En `tests/test_traspaso.py`:

(a) En `test_traspaso_reconecta_reinicia_y_avisa_pendientes` reemplazar las líneas 103-104 por:

```python
    assert "nueva@ejemplo.cl" not in msg and "Reconectadas: 2" in msg
    assert "dev:api" in msg and "/x/b" not in msg and "rc-test:b" in msg and "/rc" in msg
```

y la línea 109 por:

```python
    assert "dev:api" in texto and "rc-test:b" in texto and "/x/b" not in texto
    assert "nueva@ejemplo.cl" not in texto
```

(b) Agregar al final del archivo:

```python
def _escenario_pendientes(tmp_path, settings, base):
    """Dos paneles ocupados (uno con nombre de ventana que es una ruta con correo) y una ventana de la
    flota ocupada en la raíz municipal."""
    claude_json, _, _ = base
    secreto = settings.allowed_roots[0] / "proyecto-secreto"
    secreto.mkdir()
    flota_muni = settings.allowed_roots[1] / "muni-secreto"
    flota_muni.mkdir()
    runner = FakeTmuxInteractivo(
        [
            ("%2", "dev", "3", "api", "claude", str(secreto)),
            ("%5", "dev", "5", "/home/u/Dev/muni-kit/x@y.cl", "claude", str(secreto)),
        ],
        {"%2": OCUPADO, "%5": OCUPADO},
    )
    manager = ManagerFalso([FleetWindow("@2", "b", flota_muni, 222, False)], {"@2": "listo\n"})
    enviados, esperas = [], []
    r = vigilar_cuenta(
        _deps(
            settings, manager, runner, claude_json, tmp_path, enviados, esperas,
            activos={flota_muni.resolve()}, intentos=1,
        )
    )
    return r, enviados


def test_aviso_no_lleva_rutas_ni_email(tmp_path, settings, base):
    # XRC-1: a Telegram solo van estado y nombres.
    r, enviados = _escenario_pendientes(tmp_path, settings, base)
    assert len(enviados) == 1
    msg = enviados[0]
    assert "ejemplo.cl" not in msg and "@" not in msg
    assert str(tmp_path) not in msg
    assert "proyecto-secreto" not in msg and "muni" not in msg
    assert msg.replace("/rc", "").count("/") == 0
    assert "Pendientes: 3" in msg
    assert "- dev:api (ocupado)" in msg
    assert "- dev:? (ocupado)" in msg
    assert "- rc-test:b (ocupada)" in msg
    assert f"Reporte: {r.reporte.name}" in msg


def test_reporte_no_lleva_rutas_ni_email(tmp_path, settings, base):
    r, _ = _escenario_pendientes(tmp_path, settings, base)
    texto = r.reporte.read_text()
    assert "ejemplo.cl" not in texto
    assert str(tmp_path) not in texto
    assert "proyecto-secreto" not in texto and "muni-secreto" not in texto and "muni-kit" not in texto
    assert "- `dev:api` (ocupado)" in texto
    assert "- `dev:?` (ocupado)" in texto
    assert "- `rc-test:b` (ocupada)" in texto
```

### Verificación

```bash
bash $S/verificar.sh xrc-traspaso-seguro 1 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_traspaso.py -k no_lleva_rutas_ni_email'
bash $S/verificar.sh xrc-traspaso-seguro 1 'uv run pytest -q -p no:cacheprovider tests/test_traspaso.py tests/test_cli_vigilar.py'
```

Salida esperada: el rojo falla antes del código (exit de `verificar.sh` 0); el verde pasa entero, exit 0.

### Criterios de aceptación

- Ni el aviso ni el reporte contienen el email (ni la vieja ni la nueva), ningún `cwd` ni la ruta del reporte.
- Un nombre de sesión o ventana que no sea `[A-Za-z0-9._-]{1,32}` sale como `?`.
- Se conservan contadores, `sesion:ventana (motivo)` y la instrucción `/rc`.

Commit: `git commit --only -- src/xeon_rc/traspaso.py tests/test_traspaso.py -m "El aviso de traspaso no manda email ni rutas a Telegram" -m "<porqué: XRC-1, el bot personal llevaba el correo de la cuenta y rutas de otras entidades>"`.

## Tarea 2: el traspaso solo toca paneles de Hefesto dentro de `TRASPASO_ROOTS` (XRC-2)

Archivos: `src/xeon_rc/config.py`, `src/xeon_rc/paneles.py`, `src/xeon_rc/traspaso.py`, `tests/conftest.py`,
`tests/test_traspaso.py`, `tests/test_paneles_raices.py` (nuevo).

### Contrato

1. `config.py`: campo nuevo, junto a `allowed_roots`:

   ```python
   traspaso_roots: Annotated[list[Path], NoDecode] = [Path("~/Dev/personal"), Path("~/ai-worktrees")]
   ```

   Validador `mode="before"` propio: `str` vacío o de solo espacios (o lista vacía) → `None`-equivalente que
   deja el valor por omisión normalizado; si no, la misma normalización que `_normalize_roots`
   (`split(":")`, `strip`, `Path(p).expanduser().resolve()`; una parte vacía en medio → `ValueError`). El valor
   por omisión también queda normalizado (`validate_default=True` ya está en `model_config`).
2. `paneles.py`: `listar_paneles_claude` **no cambia**. Agregar:

   ```python
   #: Raíces de otras entidades, relativas al hogar: nunca se tocan, aunque se listen en TRASPASO_ROOTS.
   RAICES_VETADAS = ("Dev/muni", "Dev/muni-kit")


   def panel_permitido(cwd: str, raices: Sequence[Path]) -> bool:
       """True solo si el cwd real del panel es un proyecto de las raíces del traspaso y no de otra entidad."""
   ```

   Reglas, en orden (cualquier fallo → `False`; nunca lanza):
   - `validate_project_path(cwd, raices)` (realpath, sin `..`, estrictamente dentro, existe); `PathNotAllowed` → `False`.
   - La ruta resuelta dentro de `(Path.home() / v).resolve()` para algún `v` de `RAICES_VETADAS` (o igual a ella) → `False`.
   - Recorrer la ruta resuelta y sus ancestros hasta la raíz que la contiene (inclusive). En el primer
     directorio `d` donde exista `d / ".git"`:
     - si `.git` es un enlace simbólico → `False`;
     - si es directorio → permitido (repo normal, la ubicación ya se validó);
     - si es archivo: leer como mucho 4096 bytes; la primera línea debe empezar con `gitdir: `; el resto,
       si es relativo, se toma relativo a `d`; se resuelve (`resolve()`) y debe quedar estrictamente dentro de
       alguna de `raices` y fuera de las vetadas. Si no, o si la lectura falla (`OSError`,
       `UnicodeDecodeError`) → `False`.
     - Sin `.git` en ningún nivel → permitido.
   - **Prohibido** ejecutar `git` o cualquier subproceso en esta función.
3. `traspaso.py`:
   - `_Acumulado` gana `self.fuera: set[str] = set()` (pane_ids).
   - `_primera_pasada`: por cada panel de `listar_paneles_claude`, si
     `not panel_permitido(panel.cwd, deps.settings.traspaso_roots)` → `acum.fuera.add(panel.pane_id)` y no se
     llama a `_procesar_panel` (ni `capture-pane` ni `send-keys`).
   - `_reintentar`: si el pendiente sigue vigente pero su cwd ya no es permitido → se quita de `acum.paneles`,
     se suma a `acum.fuera` y no se teclea.
   - `ResultadoTraspaso.fuera_de_alcance: int = 0` (último campo), en `a_dict()` y devuelto por
     `vigilar_cuenta` con `len(acum.fuera)`.
   - `_mensaje` y `_escribir_reporte` agregan, tras la lista de pendientes del aviso y tras «Seguían activas»
     del reporte, la línea `Fuera de las raíces (no se tocan): {len(acum.fuera)}` (en el reporte con `- `
     delante).
   - Docstring del módulo: «Los paneles cuyo cwd no pasa `panel_permitido` contra `TRASPASO_ROOTS` no se tocan:
     solo se cuentan.»
4. `tests/conftest.py`: agregar `"TRASPASO_ROOTS"` a `VARIABLES_DEL_ORQUESTADOR` y
   `traspaso_roots=[roots[0]],` al fixture `settings`.
5. `.env.example`, `deploy/`, `install.sh`, `bot.py`, `cli.py`: no se tocan.

### Tests (escribir primero)

(a) `tests/test_paneles_raices.py` (nuevo, completo):

```python
"""XRC-2: solo se tocan paneles cuyo cwd real está en las raíces del traspaso, nunca en otra entidad."""

import pytest

from xeon_rc.config import Settings
from xeon_rc.paneles import panel_permitido


@pytest.fixture
def hogar(tmp_path, monkeypatch):
    home = tmp_path / "home"
    for d in ("Dev/personal/app", "Dev/muni/secreto", "Dev/muni-kit/kit", "ai-worktrees", "fuera/proy"):
        (home / d).mkdir(parents=True)
    monkeypatch.setenv("HOME", str(home))
    return home.resolve()


def _raices(hogar):
    return [hogar / "Dev" / "personal", hogar / "ai-worktrees"]


def _worktree(hogar, nombre, gitdir):
    wt = hogar / "ai-worktrees" / nombre
    (wt / "src").mkdir(parents=True)
    (wt / ".git").write_text(f"gitdir: {gitdir}\n")
    return wt


def _settings(**kw):
    return Settings(_env_file=None, claude_bin="/opt/claude", **kw)


def test_traspaso_roots_por_omision(hogar):
    assert _settings().traspaso_roots == _raices(hogar)


def test_traspaso_roots_desde_entorno(hogar, monkeypatch):
    monkeypatch.setenv("TRASPASO_ROOTS", f"{hogar}/Dev/personal")
    assert _settings().traspaso_roots == [hogar / "Dev" / "personal"]


@pytest.mark.parametrize("vacio", ["", "   "])
def test_traspaso_roots_vacio_es_el_valor_por_omision(hogar, vacio):
    assert _settings(traspaso_roots=vacio).traspaso_roots == _raices(hogar)


def test_permitido_en_personal(hogar):
    assert panel_permitido(str(hogar / "Dev/personal/app"), _raices(hogar)) is True


@pytest.mark.parametrize(
    "rel",
    [
        "Dev/muni/secreto",
        "Dev/muni-kit/kit",
        "fuera/proy",
        "Dev/personal",
        "ai-worktrees",
        "Dev/personal/no-existe",
    ],
)
def test_rechaza_fuera_de_raices_raiz_exacta_o_inexistente(hogar, rel):
    assert panel_permitido(str(hogar / rel), _raices(hogar)) is False


def test_rechaza_relativa_puntos_y_caracteres_raros(hogar):
    raices = _raices(hogar)
    assert panel_permitido("Dev/personal/app", raices) is False
    assert panel_permitido(f"{hogar}/Dev/personal/app/../../muni/secreto", raices) is False
    assert panel_permitido(f"{hogar}/Dev/personal/app/../app", raices) is False
    assert panel_permitido(f"{hogar}/Dev/personal/#(id)", raices) is False
    assert panel_permitido("", raices) is False


def test_symlink_que_escapa_a_muni_se_rechaza(hogar):
    enlace = hogar / "Dev/personal/atajo"
    enlace.symlink_to(hogar / "Dev/muni/secreto")
    assert panel_permitido(str(enlace), _raices(hogar)) is False


def test_symlink_que_escapa_fuera_se_rechaza(hogar):
    enlace = hogar / "ai-worktrees/atajo"
    enlace.symlink_to(hogar / "fuera/proy")
    assert panel_permitido(str(enlace), _raices(hogar)) is False


def test_symlink_dentro_de_personal_se_permite(hogar):
    enlace = hogar / "Dev/personal/atajo"
    enlace.symlink_to(hogar / "Dev/personal/app")
    assert panel_permitido(str(enlace), _raices(hogar)) is True


def test_muni_vetado_aunque_se_configure(hogar):
    assert panel_permitido(str(hogar / "Dev/muni/secreto"), [hogar / "Dev"]) is False
    assert panel_permitido(str(hogar / "Dev/muni-kit/kit"), [hogar / "Dev"]) is False
    assert panel_permitido(str(hogar / "Dev/muni/secreto"), [hogar / "Dev" / "muni"]) is False
    assert panel_permitido(str(hogar / "Dev/personal/app"), [hogar / "Dev"]) is True


def test_worktree_de_hefesto_se_permite(hogar):
    gitdir = hogar / "Dev/personal/app/.git/worktrees/wt"
    gitdir.mkdir(parents=True)
    wt = _worktree(hogar, "wt-hefesto", gitdir)
    assert panel_permitido(str(wt), _raices(hogar)) is True
    assert panel_permitido(str(wt / "src"), _raices(hogar)) is True


def test_worktree_de_muni_se_rechaza(hogar):
    gitdir = hogar / "Dev/muni/secreto/.git/worktrees/wt"
    gitdir.mkdir(parents=True)
    wt = _worktree(hogar, "wt-muni", gitdir)
    assert panel_permitido(str(wt), _raices(hogar)) is False
    assert panel_permitido(str(wt / "src"), _raices(hogar)) is False


def test_worktree_con_gitdir_relativo_que_escapa_se_rechaza(hogar):
    (hogar / "Dev/muni/secreto/.git/worktrees/wt").mkdir(parents=True)
    wt = _worktree(hogar, "wt-rel", "../../Dev/muni/secreto/.git/worktrees/wt")
    assert panel_permitido(str(wt / "src"), _raices(hogar)) is False


def test_worktree_de_raiz_no_listada_se_rechaza(hogar):
    gitdir = hogar / "fuera/proy/.git/worktrees/wt"
    gitdir.mkdir(parents=True)
    wt = _worktree(hogar, "wt-fuera", gitdir)
    assert panel_permitido(str(wt), _raices(hogar)) is False


def test_git_ilegible_o_enlace_se_rechaza(hogar):
    roto = hogar / "ai-worktrees/wt-roto"
    roto.mkdir()
    (roto / ".git").write_text("basura\n")
    assert panel_permitido(str(roto), _raices(hogar)) is False
    binario = hogar / "ai-worktrees/wt-bin"
    binario.mkdir()
    (binario / ".git").write_bytes(b"\xff\xfe\x00gitdir")
    assert panel_permitido(str(binario), _raices(hogar)) is False
    enlazado = hogar / "ai-worktrees/wt-enlace"
    enlazado.mkdir()
    (enlazado / ".git").symlink_to(hogar / "Dev/muni/secreto")
    assert panel_permitido(str(enlazado), _raices(hogar)) is False


def test_repo_normal_en_personal_se_permite(hogar):
    (hogar / "Dev/personal/app/.git").mkdir()
    (hogar / "Dev/personal/app/sub").mkdir()
    assert panel_permitido(str(hogar / "Dev/personal/app/sub"), _raices(hogar)) is True


def test_no_ejecuta_subprocesos(hogar, monkeypatch):
    import subprocess

    def prohibido(*a, **k):
        raise AssertionError("panel_permitido no puede ejecutar procesos")

    monkeypatch.setattr(subprocess, "run", prohibido)
    monkeypatch.setattr(subprocess, "Popen", prohibido)
    gitdir = hogar / "Dev/personal/app/.git/worktrees/wt"
    gitdir.mkdir(parents=True)
    wt = _worktree(hogar, "wt-sin-git", gitdir)
    assert panel_permitido(str(wt / "src"), _raices(hogar)) is True
```

(b) En `tests/test_traspaso.py`, en las tres pruebas que usan cwd ficticios, cambiar los cwd por carpetas reales
del fixture `base` (dentro de `roots[0]`, que es `traspaso_roots` en el `settings` de `conftest.py`):
- `test_traspaso_reconecta_reinicia_y_avisa_pendientes`: `"/x/a"` → `str(a)`, `"/x/b"` → `str(b)` y el panel
  `zsh` `"/x"` → `str(a)`; agregar `and r.fuera_de_alcance == 0` a la línea de `r.reconectadas`; las
  aserciones `"/x/b" not in ...` de la Tarea 1 pasan a `str(b) not in ...`.
- `test_pendiente_que_se_libera_se_reconecta`: `claude_json, _, b = base` y `"/x/b"` → `str(b)`.
- `test_sesion_con_rc_ya_activo_se_cierra_con_escape`: `claude_json, a, _ = base` y `"/x/a"` → `str(a)`.

Ninguna otra aserción de esas pruebas cambia.

(c) Agregar al final de `tests/test_traspaso.py`:

```python
def _destinos(runner):
    """Paneles a los que se les hizo capture-pane o send-keys."""
    return {c[c.index("-t") + 1] for c in runner.calls if "-t" in c}


def test_no_reconecta_paneles_fuera_de_las_raices(tmp_path, settings, base):
    # XRC-2: un panel de otra entidad o fuera de TRASPASO_ROOTS no se engancha a la cuenta nueva.
    claude_json, a, _ = base
    fuera = tmp_path / "fuera" / "muni-kit"
    fuera.mkdir(parents=True)
    enlace = a / "enlace-afuera"
    enlace.symlink_to(fuera)
    proyecto_muni = settings.allowed_roots[1] / "proy"
    proyecto_muni.mkdir()
    runner = FakeTmuxInteractivo(
        [
            ("%1", "dev", "1", "kit", "claude", str(fuera)),
            ("%2", "dev", "2", "enlace", "claude", str(enlace)),
            ("%3", "dev", "3", "raiz", "claude", str(settings.traspaso_roots[0])),
            ("%4", "dev", "4", "muni", "claude", str(proyecto_muni)),
            ("%5", "dev", "5", "puntos", "claude", f"{a}/../../muni/proy"),
            ("%6", "dev", "6", "app", "claude", str(a)),
        ],
        {f"%{i}": REPOSO for i in range(1, 7)},
        tras_enter={f"%{i}": ACTIVO for i in range(1, 7)},
    )
    enviados, esperas = [], []
    r = vigilar_cuenta(
        _deps(settings, ManagerFalso([], {}), runner, claude_json, tmp_path, enviados, esperas)
    )
    assert _destinos(runner) == {"%6"}
    assert r.reconectadas == 1 and r.pendientes == []
    assert r.fuera_de_alcance == 5
    assert r.a_dict()["fuera_de_alcance"] == 5
    assert "Fuera de las raíces (no se tocan): 5" in enviados[0]
    assert "- Fuera de las raíces (no se tocan): 5" in r.reporte.read_text()


def test_panel_que_sale_de_las_raices_no_se_reintenta(tmp_path, settings, base):
    claude_json, _, b = base
    fuera = tmp_path / "fuera"
    fuera.mkdir()
    runner = FakeTmuxInteractivo(
        [("%2", "dev", "3", "api", "claude", str(b))], {"%2": OCUPADO}, tras_enter={"%2": ACTIVO}
    )
    enviados, esperas = [], []

    def dormir(segundos):
        esperas.append(segundos)
        if segundos == 60.0:
            runner.paneles = [("%2", "dev", "3", "api", "claude", str(fuera))]
            runner.pantallas["%2"] = REPOSO

    r = vigilar_cuenta(
        _deps(settings, ManagerFalso([], {}), runner, claude_json, tmp_path, enviados, esperas, sleep=dormir)
    )
    assert not any(c[1] == "send-keys" for c in runner.calls)
    assert r.reconectadas == 0 and r.pendientes == [] and r.fuera_de_alcance == 1
    assert esperas.count(60.0) == 1


def test_resultado_sin_trabajo_no_cuenta_fuera_de_alcance(tmp_path, settings, base):
    claude_json, _, _ = base
    guardar_email(settings.state_dir, "nueva@ejemplo.cl")
    r = vigilar_cuenta(
        _deps(settings, mock.Mock(), FakeTmuxInteractivo([], {}), claude_json, tmp_path, [], [])
    )
    assert r.estado == "sin_cambio" and r.fuera_de_alcance == 0
    assert r.a_dict()["fuera_de_alcance"] == 0
```

### Verificación

```bash
bash $S/verificar.sh xrc-traspaso-seguro 2 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_paneles_raices.py'
bash $S/verificar.sh xrc-traspaso-seguro 2 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_traspaso.py -k "fuera_de_las_raices or sale_de_las_raices or sin_trabajo_no_cuenta"'
bash $S/verificar.sh xrc-traspaso-seguro 2 'uv run pytest -q -p no:cacheprovider tests/test_paneles_raices.py tests/test_traspaso.py tests/test_paneles.py tests/test_cli_vigilar.py tests/test_config.py'
```

Salida esperada: los dos rojos fallan antes del código; el verde pasa entero, exit 0.

### Criterios de aceptación

- Un panel con cwd fuera de `TRASPASO_ROOTS`, en `~/Dev/muni` o `~/Dev/muni-kit` (aunque se configuren), en la
  raíz exacta, con `..`, por symlink que escapa o en un worktree cuyo `gitdir` real está fuera de las raíces no
  recibe ni `capture-pane` ni `send-keys`, y se cuenta en `fuera_de_alcance`.
- Un pendiente que se va fuera de las raíces entre reintentos sale de pendientes, se cuenta y no se teclea.
- `panel_permitido` no ejecuta procesos.

Commit: `git commit --only -- src/xeon_rc/config.py src/xeon_rc/paneles.py src/xeon_rc/traspaso.py tests/conftest.py tests/test_traspaso.py tests/test_paneles_raices.py -m "El traspaso de cuenta solo toca paneles de Hefesto" -m "<porqué: XRC-2, se tecleaba /remote-control en paneles de cualquier entidad>"`.

## Tarea 3: documentar el cambio

Archivos: `README.md` (sección «Traspaso al cambiar de cuenta de Claude Code», ~línea 241) y `CHANGELOG.md`
(sección «Sin liberar (en `develop`)»).

- README: tras la frase que termina en «…y en el aviso por Telegram (si hay token).», un párrafo que diga como
  mínimo: «Solo se reconectan los paneles cuyo directorio real está dentro de `TRASPASO_ROOTS` (por omisión
  `~/Dev/personal:~/ai-worktrees`; un worktree cuenta por la ubicación real de su repo). `~/Dev/muni` y
  `~/Dev/muni-kit` nunca se tocan. Los demás paneles solo se cuentan como «fuera de las raíces». El aviso y el
  reporte llevan contadores y `sesion:ventana`, nunca el email de la cuenta ni rutas.»
- CHANGELOG: ítem «- Traspaso de cuenta: solo toca paneles de `TRASPASO_ROOTS` (nunca `~/Dev/muni` ni
  `~/Dev/muni-kit`) y el aviso y el reporte ya no llevan email ni rutas (auditoría 2026-12-01, XRC-1 y XRC-2).»
  y en el primer ítem cambiar «reporte y aviso por Telegram sin filtrar el email» por «reporte y aviso por
  Telegram».

### Verificación

```bash
bash $S/verificar.sh xrc-traspaso-seguro 3 'grep -q "TRASPASO_ROOTS" README.md && grep -q "nunca el email de la cuenta ni rutas" README.md && grep -q "XRC-1 y XRC-2" CHANGELOG.md && ! grep -q "sin filtrar el email" CHANGELOG.md && echo docs-ok'
```

Salida esperada: `docs-ok`, exit 0.

Commit: `git commit --only -- README.md CHANGELOG.md -m "Documenta TRASPASO_ROOTS y el aviso sin email ni rutas"`.

## Verificación final

```bash
bash $S/verificar.sh xrc-traspaso-seguro final '~/bin/carga-segura xrc-suite -- env PYTHONDONTWRITEBYTECODE=1 uv run pytest -q -p no:cacheprovider'
bash $S/verificar.sh xrc-traspaso-seguro final 'uv run ruff check .'
bash $S/verificar.sh xrc-traspaso-seguro final 'red-team-fuzzer .'
bash $S/verificar.sh xrc-traspaso-seguro final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: suite y ruff en verde; escáneres con salida 0. `tests/test_traspaso_real.py` y
`tests/test_tmux_real.py` usan sockets propios (`-L`) y comprueban que el servidor por defecto no gane sesiones;
no tocan paneles reales.

## Reglas para el constructor

- TDD por tarea: primero los tests del plan tal cual (rojo con `verificar.sh … --rojo`), después el mínimo
  código, después el verde. No editar el plan ni los tests de aceptación para hacerlos pasar; si uno es
  imposible, `bloqueo.md` y parar esa tarea.
- Lo pesado por `~/bin/carga-segura <nombre> -- <comando>`. Prohibido exportar `CARGA_*` o subir cupos.
- Prohibido tocar tmux real y servicios: nada de `tmux` sin `-L` propio fuera de los tests existentes,
  `systemctl`, `rc-fleet`, `cdev`, `install.sh`, `scripts/cd-desplegar.sh`. Los tests nuevos mockean tmux con
  `FakeTmuxInteractivo`.
- Prohibido leer o tocar `.env`, `~/.config/xeon-rc-orchestrator/env` y `.githooks`; nada de `--no-verify` ni
  `HUMAN_OVERRIDE`. No tocar `~/.claude/skills/`.
- Sin push, merge, rebase ni cambio de rama. Commits locales con `git commit --only -- <rutas>`, mensajes en
  español, **sin `Co-Authored-By` ni atribución a IA**.
- Nada de credenciales, correos reales ni rutas de César en código, tests o logs (tests con `ejemplo.cl` y
  `tmp_path`).

## Fuera de alcance

- XRC-3, XRC-4 y XRC-5 del informe.
- Las ventanas de la **flota** (`rc-fleet`, `TmuxManager`) siguen reiniciándose con `--resume` en cualquier
  raíz de `ALLOWED_ROOTS`, incluida `~/Dev/muni`, al cambiar de cuenta: asociar cuenta ↔ entidad es decisión de
  César.
- Un clon completo (con `.git` directorio) de un repo municipal dentro de `~/ai-worktrees` pasa el filtro por
  ubicación: no se lee `origin` ni la configuración de git.
- La salida local de `rc-fleet vigilar-cuenta` (`--json` con email y `cwd`, journal del equipo).
- Reportes `traspaso-cuenta-*.md` ya escritos; `.env.example`, `deploy/` e `install.sh`.
- Reiniciar o redesplegar el servicio; versión y tags.

PLAN_LISTO
