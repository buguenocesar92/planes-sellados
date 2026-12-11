# Plan auditoria-entidad: el traspaso de cuenta no mezcla entidades (XRC-1, XRC-2)

- Repo: `xeon-rc-orchestrator` (Python 3.12, pytest, ruff; `pyproject.toml` versión `0.3.0`).
- Rama: `fix/auditoria-entidad`.
- Base: `origin/develop` @ `c977a09` (Merge pull request #6).
- Worktree: `/home/cesar/ai-worktrees/xeon-rc-orchestrator-auditoria-entidad`.
- Hallazgos que cubre (informe `~/Dev/reports/personal/auditoria-hefesto-xeon-rc-orchestrator-20261201.md`):
  **XRC-1** y **XRC-2**. XRC-3, XRC-4 y XRC-5 quedan fuera.
- Regla de negocio: las entidades (municipal, Hefesto, muni-kit) no se mezclan; a Telegram solo van estado y
  nombres, nunca correos, rutas ni datos.

## Diagnóstico

Ambos hallazgos se reverificaron sobre `c977a09`; los dos se confirman.

### XRC-2 (confirmado): se teclea `/remote-control` en paneles fuera de `ALLOWED_ROOTS`

- `src/xeon_rc/paneles.py:42-59` (`listar_paneles_claude`): devuelve todos los paneles del servidor tmux por
  defecto cuyo comando es `claude`, sin mirar `cwd`.
- `src/xeon_rc/traspaso.py:200-207` (`_primera_pasada`) y `src/xeon_rc/traspaso.py:210-218` (`_reintentar`):
  llaman a `_procesar_panel` (`traspaso.py:159-167`) para cada panel, sin validar `panel.cwd`.
- `src/xeon_rc/paneles.py:107-108`: `send-keys -l /remote-control` + `Enter`.
- La flota sí valida: `TmuxManager` arranca solo rutas que pasan `validate_project_path`
  (`src/xeon_rc/paths.py:37-75`, lanza `PathNotAllowed`, `paths.py:20`).
- `scripts/cdev` abre `claude` en cualquier directorio, así que hay paneles en `~/Dev/muni-kit/...` u otras
  carpetas fuera de las raíces. Al cambiar de cuenta quedan enganchados a Remote Control de la cuenta nueva.
- `tests/test_traspaso.py:76-110` fija el comportamiento: reconecta `%1` con cwd `/x/a`, fuera de las raíces
  del fixture `roots` (`tests/conftest.py:46-52`: `tmp_path/Dev/personal` y `tmp_path/Dev/muni`).

### XRC-1 (confirmado): el aviso y el reporte llevan email y rutas absolutas

- `src/xeon_rc/traspaso.py:273-287` (`_mensaje`): `Cuenta nueva: {email}` (línea 278),
  `- {p.sesion}:{p.ventana} — {p.cwd} ({p.motivo})` (línea 283) y `Reporte: {reporte}` (línea 286, ruta absoluta
  `/home/cesar/Dev/reports/personal/...`).
- `src/xeon_rc/traspaso.py:239-270` (`_escribir_reporte`): `- Cuenta nueva: {email}` (línea 246) y
  `` - `{p.sesion}:{p.ventana}` — {p.cwd} ({p.motivo}) `` (línea 254). Se escribe en
  `~/Dev/reports/personal` (`traspaso.py:144`), un repo git, aunque la ruta sea de muni o muni-kit.
- `cwd` de los pendientes: paneles (`traspaso.py:231`, de `pane_current_path`) y flota
  (`traspaso.py:234`, `str(v.path)`).
- Envío: `traspaso.py:323` → `enviar_telegram` (`traspaso.py:75-95`) con el bot personal.
- Los tests lo fijan: `tests/test_traspaso.py:103-104` exige `"nueva@ejemplo.cl" in msg` y `"/x/b" in msg`;
  `tests/test_traspaso.py:109` exige `"/x/b" in texto` en el reporte.
- `bot.py:8-9` ya declara la regla («en los mensajes solo van nombres de carpeta, estado y RAM»). El traspaso
  no la cumple.

### Lo que no cambia

- `ResultadoTraspaso.email` y `Pendiente.cwd` (`traspaso.py:42-72`) siguen existiendo. Los usa
  `rc-fleet vigilar-cuenta --json` (`cli.py:195-198`), que solo escribe en stdout y el journal local, sin ir a
  Telegram. Eso queda fuera de alcance.
- `tests/test_traspaso_real.py` usa cwd dentro de `roots[0]` (`tests/test_traspaso_real.py:136-137,207`) y
  solo comprueba `Reconectadas: 2` y `Pendientes: 1`. No hace falta tocarlo.

### Contrato que cambia (se declara)

- Los paneles interactivos con cwd fuera de `ALLOWED_ROOTS` dejan de reconectarse al cambiar de cuenta. Solo
  se cuentan («Fuera de las raíces (no se tocan): N»). Esto incluye paneles abiertos con `cdev` fuera de las
  raíces y la raíz misma (`validate_project_path` rechaza la raíz exacta, igual que la flota).
- El aviso de Telegram y el reporte ya no llevan email ni rutas. Los pendientes se identifican con
  `sesion:ventana` y el reporte, por su nombre de archivo.
- `ResultadoTraspaso` gana el campo `fuera_de_alcance: int = 0`, el último y con valor por defecto, así que los
  constructores posicionales existentes (`tests/test_cli_vigilar.py:21,35`) siguen valiendo. `a_dict()` gana la
  clave `"fuera_de_alcance"`.
- Se documenta en README y CHANGELOG (Tarea 3). No hace falta subir la versión: la `0.3.0` aún no está liberada.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un filtro con una función ya existente
  (`validate_project_path`) y un cambio del texto de dos funciones; un arreglo de causa no es un patrón.

## Preparación (una vez, antes de la Tarea 1)

El worktree no tiene `.venv`. Hay que instalar las dependencias congeladas, igual que el CI
(`.github/workflows/ci.yml:64`):

```bash
cd /home/cesar/ai-worktrees/xeon-rc-orchestrator-auditoria-entidad
~/bin/carga-segura entidad-sync -- uv sync --frozen
```

Variables usadas abajo: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Tarea 1: el traspaso solo toca paneles dentro de `ALLOWED_ROOTS` (XRC-2)

Archivos: `src/xeon_rc/traspaso.py`, `tests/test_traspaso.py`.

### Contrato

1. En `traspaso.py`, importar `from xeon_rc.paths import PathNotAllowed, validate_project_path` y agregar:

   ```python
   def _en_raices(deps: Dependencias, panel: PanelClaude) -> bool:
       """True si el cwd del panel es un proyecto dentro de ALLOWED_ROOTS (misma regla que la flota)."""
       try:
           validate_project_path(panel.cwd, deps.settings.allowed_roots)
       except PathNotAllowed:
           return False
       return True
   ```

2. `_Acumulado` gana `self.fuera: set[str] = set()` (pane_ids fuera de las raíces; un set para no contar dos
   veces el mismo panel).
3. `_primera_pasada`: por cada panel de `listar_paneles_claude`, si `not _en_raices(deps, panel)`, agregar
   `panel.pane_id` a `acum.fuera` y **no** llamar a `_procesar_panel` (ni capture-pane ni send-keys).
4. `_reintentar`: por cada `pane_id` pendiente:
   - si ya no está en `vigentes`, se borra, como hoy;
   - si está pero `not _en_raices(deps, vigentes[pane_id])` (el panel cambió de directorio), se borra de
     `acum.paneles` y se agrega a `acum.fuera`, sin teclear;
   - si no, `_procesar_panel`, como hoy.
5. `ResultadoTraspaso` gana el último campo `fuera_de_alcance: int = 0` y `a_dict()` agrega
   `"fuera_de_alcance": self.fuera_de_alcance`. `vigilar_cuenta` lo devuelve con `len(acum.fuera)`.
6. El docstring del módulo agrega: «Los paneles cuyo cwd no pasa `validate_project_path` contra
   `ALLOWED_ROOTS` no se tocan: solo se cuentan.»
7. No se toca `paneles.py`: `listar_paneles_claude` no recibe `Settings`, y el filtro va donde está la política.

### Tests (escribir primero)

En `tests/test_traspaso.py`:

**(a) Reemplazar** las tres pruebas existentes que usan cwd ficticios fuera de las raíces por estas versiones,
que usan las carpetas `a`/`b` del fixture `base` (están dentro de `roots[0]`). Ya no exigen email ni rutas en el
aviso; la Tarea 2 agrega las pruebas negativas.

```python
def test_traspaso_reconecta_reinicia_y_avisa_pendientes(tmp_path, settings, base):
    claude_json, a, b = base
    runner = FakeTmuxInteractivo(
        [
            ("%1", "dev", "1", "app", "claude", str(a)),
            ("%2", "dev", "3", "api", "claude", str(b)),
            ("%3", "dev", "4", "zsh", "zsh", str(a)),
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
    assert r.reconectadas == 2 and r.ya_activas == 0 and r.fuera_de_alcance == 0
    assert manager.reinicios == [("@1", True)]
    assert sorted((p.sesion, p.ventana) for p in r.pendientes) == [("dev", "api"), ("rc-test", "b")]
    assert esperas.count(60.0) == 10
    assert not any(c[1] == "send-keys" and c[3] == "%2" for c in runner.calls)
    assert len(enviados) == 1
    msg = enviados[0]
    assert "Reconectadas: 2" in msg
    assert "dev:api" in msg and "rc-test:b" in msg and "/rc" in msg
    assert "vieja@ejemplo.cl" not in msg
    reporte = tmp_path / "reports" / "traspaso-cuenta-20261122-1200.md"
    assert r.reporte == reporte and reporte.is_file()
    texto = reporte.read_text()
    assert "dev:api" in texto and "rc-test:b" in texto
    assert leer_ultimo(settings.state_dir) == "nueva@ejemplo.cl"


def test_pendiente_que_se_libera_se_reconecta(tmp_path, settings, base):
    claude_json, _, b = base
    runner = FakeTmuxInteractivo(
        [("%2", "dev", "3", "api", "claude", str(b))], {"%2": OCUPADO}, tras_enter={"%2": ACTIVO}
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
    claude_json, a, _ = base
    runner = FakeTmuxInteractivo(
        [("%1", "dev", "1", "app", "claude", str(a))], {"%1": REPOSO}, tras_enter={"%1": MENU}
    )
    enviados, esperas = [], []
    r = vigilar_cuenta(
        _deps(settings, ManagerFalso([], {}), runner, claude_json, tmp_path, enviados, esperas)
    )
    assert r.reconectadas == 0 and r.ya_activas == 1 and r.pendientes == []
    teclas = [c[4:] for c in runner.calls if c[1] == "send-keys"]
    assert teclas == [["-l", "/remote-control"], ["Enter"], ["Escape"]]
    assert "Seguían activas: 1" in enviados[0]
```

**(b) Agregar** al final del archivo (son los tests rojos de esta tarea):

```python
def _destinos(runner):
    """Paneles a los que se les hizo capture-pane o send-keys."""
    return {c[c.index("-t") + 1] for c in runner.calls if "-t" in c}


def test_no_reconecta_paneles_fuera_de_las_raices(tmp_path, settings, base):
    # XRC-2: un panel de otra entidad (o fuera de ALLOWED_ROOTS) no se engancha a la cuenta nueva.
    claude_json, a, _ = base
    fuera = tmp_path / "fuera" / "muni-kit"
    fuera.mkdir(parents=True)
    enlace = a / "enlace-afuera"
    enlace.symlink_to(fuera)
    raiz_muni = settings.allowed_roots[1]
    runner = FakeTmuxInteractivo(
        [
            ("%1", "dev", "1", "kit", "claude", str(fuera)),
            ("%2", "dev", "2", "enlace", "claude", str(enlace)),
            ("%3", "dev", "3", "raiz", "claude", str(raiz_muni)),
            ("%4", "dev", "4", "app", "claude", str(a)),
        ],
        {"%1": REPOSO, "%2": REPOSO, "%3": REPOSO, "%4": REPOSO},
        tras_enter={"%1": ACTIVO, "%2": ACTIVO, "%3": ACTIVO, "%4": ACTIVO},
    )
    enviados, esperas = [], []
    r = vigilar_cuenta(
        _deps(settings, ManagerFalso([], {}), runner, claude_json, tmp_path, enviados, esperas)
    )
    assert _destinos(runner) == {"%4"}
    assert r.reconectadas == 1 and r.pendientes == []
    assert r.fuera_de_alcance == 3
    assert r.a_dict()["fuera_de_alcance"] == 3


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

Rojo (antes del código; deben fallar las pruebas nuevas):

```bash
bash $S/verificar.sh auditoria-entidad 1 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_traspaso.py -k "fuera_de_las_raices or sale_de_las_raices or sin_trabajo_no_cuenta"'
```

Verde (después del código):

```bash
bash $S/verificar.sh auditoria-entidad 1 'uv run pytest -q -p no:cacheprovider tests/test_traspaso.py tests/test_paneles.py tests/test_cli_vigilar.py'
```

Salida esperada: todos pasan, exit 0.

### Criterios de aceptación

- Un panel con cwd fuera de las raíces, un symlink que resuelve afuera o la raíz exacta no recibe ni
  `capture-pane` ni `send-keys`.
- Un panel pendiente que se va fuera de las raíces entre reintentos sale de pendientes y se cuenta como fuera,
  sin teclear.
- `fuera_de_alcance` está en el resultado y en `a_dict()`.

Commit:

```bash
git commit --only -- src/xeon_rc/traspaso.py tests/test_traspaso.py -m "El traspaso de cuenta no toca paneles fuera de ALLOWED_ROOTS

Al cambiar de cuenta se tecleaba /remote-control en todo panel claude del servidor tmux, incluidos
repos de otra entidad o fuera de las raíces, que quedaban manejables desde la cuenta nueva (XRC-2).
Ahora se aplica la misma validación que a la flota y los paneles de afuera solo se cuentan."
```

## Tarea 2: el aviso y el reporte no llevan email ni rutas (XRC-1)

Archivos: `src/xeon_rc/traspaso.py`, `tests/test_traspaso.py`.

### Contrato

1. `_mensaje(deps, acum, pendientes, reporte)` (sin `email`) devuelve exactamente estas líneas, en orden,
   unidas con `\n` y cortadas a `TOPE_MENSAJE` como hoy:

   ```
   Traspaso de cuenta en {hostname}
   Reconectadas: {reconectadas}
   Seguían activas: {ya_activas}
   Pendientes: {len(pendientes)}
   - {sesion}:{ventana} ({motivo})          ← una por pendiente
   Fuera de las raíces (no se tocan): {len(acum.fuera)}
   Escribe /rc a mano en las pendientes.   ← solo si hay pendientes
   Reporte: {reporte.name}
   ```

   No incluye email, `p.cwd` ni la ruta del reporte (solo `reporte.name`).
2. `_escribir_reporte(deps, ahora, acum, pendientes)` (sin `email`) escribe:

   ```
   # Traspaso de cuenta — {ahora:%Y-%m-%d %H:%M}

   - Host: {hostname}
   - Reconectadas: {reconectadas}
   - Seguían activas: {ya_activas}
   - Fuera de las raíces (no se tocan): {len(acum.fuera)}

   ## Pendientes (escribir /rc a mano)

   - `{sesion}:{ventana}` ({motivo})        ← una por pendiente, o «Ninguna.»
   ```

   El nombre de archivo, el directorio, `O_EXCL` y el modo `0o600` no cambian.
3. Actualizar las llamadas en `vigilar_cuenta` (`traspaso.py:322-323`). `ResultadoTraspaso.email`, `Pendiente.cwd`
   y `a_dict()` no cambian (salida local de la CLI, fuera de alcance).
4. El docstring del módulo agrega: «El aviso y el reporte solo llevan contadores y `sesion:ventana`: nunca el
   email de la cuenta ni rutas.»

### Tests (escribir primero)

Agregar al final de `tests/test_traspaso.py`:

```python
def _escenario_entidades(tmp_path, settings, base):
    """Un pendiente en la raíz muni, uno de la flota y un panel de otra entidad fuera de las raíces."""
    claude_json, _, b = base
    secreto = settings.allowed_roots[1] / "proyecto-secreto"
    secreto.mkdir()
    fuera = tmp_path / "muni-kit" / "codelco"
    fuera.mkdir(parents=True)
    runner = FakeTmuxInteractivo(
        [
            ("%2", "dev", "3", "api", "claude", str(secreto)),
            ("%5", "dev", "5", "kit", "claude", str(fuera)),
        ],
        {"%2": OCUPADO, "%5": REPOSO},
    )
    manager = ManagerFalso([FleetWindow("@2", "b", b, 222, False)], {"@2": "listo\n"})
    enviados, esperas = [], []
    r = vigilar_cuenta(
        _deps(
            settings, manager, runner, claude_json, tmp_path, enviados, esperas,
            activos={b.resolve()}, intentos=1,
        )
    )
    return r, enviados


def test_aviso_no_lleva_rutas_ni_email(tmp_path, settings, base):
    # XRC-1: a Telegram solo van estado y nombres.
    r, enviados = _escenario_entidades(tmp_path, settings, base)
    assert len(enviados) == 1
    msg = enviados[0]
    assert "ejemplo.cl" not in msg
    assert str(tmp_path) not in msg
    assert "proyecto-secreto" not in msg and "muni-kit" not in msg and "codelco" not in msg
    assert msg.replace("/rc", "").count("/") == 0
    assert "Pendientes: 2" in msg
    assert "- dev:api (ocupado)" in msg and "- rc-test:b (ocupada)" in msg
    assert "Fuera de las raíces (no se tocan): 1" in msg
    assert f"Reporte: {r.reporte.name}" in msg


def test_reporte_no_lleva_rutas_ni_email(tmp_path, settings, base):
    r, _ = _escenario_entidades(tmp_path, settings, base)
    texto = r.reporte.read_text()
    assert "ejemplo.cl" not in texto
    assert str(tmp_path) not in texto
    assert "proyecto-secreto" not in texto and "codelco" not in texto
    assert "- `dev:api` (ocupado)" in texto and "- `rc-test:b` (ocupada)" in texto
    assert "- Fuera de las raíces (no se tocan): 1" in texto
```

### Verificación

```bash
bash $S/verificar.sh auditoria-entidad 2 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_traspaso.py -k "no_lleva_rutas_ni_email"'
bash $S/verificar.sh auditoria-entidad 2 'uv run pytest -q -p no:cacheprovider tests/test_traspaso.py tests/test_cli_vigilar.py'
```

Salida esperada: el rojo falla antes del código; el verde pasa completo, exit 0.

### Criterios de aceptación

- Ni el aviso ni el reporte contienen el email, `p.cwd` ni la ruta absoluta del reporte.
- El aviso conserva los contadores, los `sesion:ventana` con motivo y la instrucción `/rc`.

Commit:

```bash
git commit --only -- src/xeon_rc/traspaso.py tests/test_traspaso.py -m "El aviso de traspaso no manda email ni rutas a Telegram

El aviso y el reporte llevaban el email de la cuenta y la ruta absoluta de cada sesión pendiente,
incluidas las de Graneros y muni-kit, por el bot personal (XRC-1). Ahora solo van contadores,
sesion:ventana y el nombre del reporte."
```

## Tarea 3: documentar el cambio de contrato

Archivos: `README.md` (sección «Traspaso al cambiar de cuenta de Claude Code», líneas 241-252) y
`CHANGELOG.md` (sección «Sin liberar (en `develop`)»).

### Contrato

- README: después de la frase que termina en «…y en el aviso por Telegram (si hay token).», agregar un párrafo
  que diga literalmente, como mínimo, lo siguiente:
  «Solo se reconectan los paneles cuyo directorio está dentro de `ALLOWED_ROOTS` (la misma validación que la
  flota); los demás no se tocan y solo se cuentan como «fuera de las raíces». El aviso y el reporte llevan
  contadores y `sesion:ventana`, nunca el email de la cuenta ni rutas.»
- CHANGELOG: en «Sin liberar (en `develop`)», agregar el ítem:
  «- Traspaso de cuenta: no toca paneles fuera de `ALLOWED_ROOTS` (solo los cuenta) y el aviso y el reporte ya
  no llevan email ni rutas (auditoría 2026-12-01, XRC-1 y XRC-2).»
  Además, en el primer ítem, corregir «reporte y aviso por Telegram sin filtrar el email» por «reporte y aviso
  por Telegram».

### Verificación

```bash
bash $S/verificar.sh auditoria-entidad 3 'grep -q "fuera de las raíces" README.md && grep -q "nunca el email de la cuenta ni rutas" README.md && grep -q "XRC-1 y XRC-2" CHANGELOG.md && ! grep -q "sin filtrar el email" CHANGELOG.md && echo docs-ok'
```

Salida esperada: `docs-ok`, exit 0.

Commit:

```bash
git commit --only -- README.md CHANGELOG.md -m "Documenta que el traspaso respeta ALLOWED_ROOTS y no manda email ni rutas

Cambia el contrato del vigilante: los paneles fuera de las raíces ya no se reconectan."
```

## Reglas para el constructor

- TDD por tarea: primero los tests del plan tal cual (rojo, registrado con `verificar.sh … --rojo`), después el
  mínimo código, después el verde. No editar el plan ni los tests de aceptación para hacerlos pasar. Si un test
  del plan es imposible de cumplir, escribir `bloqueo.md` y parar esa tarea.
- Lo pesado (instalar dependencias, la suite completa) va por `~/bin/carga-segura <nombre> -- <comando>`, de a
  un trabajo. No exportar variables `CARGA_*` ni subir cupos.
- **Prohibido tocar tmux real y servicios**: nada de `tmux` sin `-L` propio, `systemctl`, `rc-fleet`, `cdev`,
  `install.sh` ni `scripts/cd-desplegar.sh` fuera de los tests. El servicio está desplegado en este mismo equipo.
  No reiniciar nada.
- No leer `~/.config/xeon-rc-orchestrator/env` ni ningún `.env`. No tocar `.githooks`, `deploy/`, `install.sh`,
  `paneles.py`, `cli.py` ni `bot.py`.
- No push, merge, rebase ni cambio de rama. Commits locales con `git commit --only -- <rutas>`, en español y
  sin atribución a IA. No commitear `.superpowers/` salvo `verificacion.txt`, como en los carriles anteriores.
- Nada de credenciales, emails reales ni rutas de César en código, tests o logs (los tests usan `ejemplo.cl` y
  `tmp_path`).

## Verificación final

`tests/test_tmux_real.py` y `tests/test_traspaso_real.py` levantan servidores tmux (en sockets propios). Para
no tocar tmux en el equipo donde corre el servicio, se excluyen de la corrida local y los cubre el CI en las VMs
del Xeon (`.github/workflows/ci.yml:67`).

```bash
bash $S/verificar.sh auditoria-entidad final '~/bin/carga-segura entidad-suite -- env PYTHONDONTWRITEBYTECODE=1 uv run pytest -q -p no:cacheprovider --ignore=tests/test_tmux_real.py --ignore=tests/test_traspaso_real.py'
bash $S/verificar.sh auditoria-entidad final 'uv run ruff check .'
bash $S/verificar.sh auditoria-entidad final 'red-team-fuzzer .'
bash $S/verificar.sh auditoria-entidad final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh auditoria-entidad final 'git diff --name-only c977a09..HEAD -- src tests README.md CHANGELOG.md'
```

Salida esperada: suite y ruff en verde; escáneres con salida 0; el último lista solo `CHANGELOG.md`,
`README.md`, `src/xeon_rc/traspaso.py` y `tests/test_traspaso.py`.

## Fuera de alcance

- XRC-3, XRC-4 y XRC-5 del mismo informe.
- Asociar cada cuenta de Claude a una entidad (p. ej. que la cuenta personal solo reconecte `~/Dev/personal`).
  Con `ALLOWED_ROOTS=~/Dev/personal:~/Dev/muni`, un panel en `~/Dev/muni/...` sigue reconectándose a la cuenta
  nueva, sea cual sea. Separar eso es una decisión de César: qué email corresponde a qué entidad y si el
  traspaso se limita por cuenta. Va como pendiente suyo, no en este plan.
- La salida local de `rc-fleet vigilar-cuenta --json` (email y `cwd` en el journal del equipo).
- Mover o borrar reportes `traspaso-cuenta-*.md` ya escritos en `~/Dev/reports/personal`.
- Reiniciar o redesplegar el servicio: lo hace el CD tras el merge a `main`.
- Subir la versión o crear tags.

PLAN_LISTO
