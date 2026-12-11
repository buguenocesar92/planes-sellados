# Plan: cerrar las 5 brechas de los daemons de ai-core y llevar el parche de Livewire a las ramas de integración

## Diagnóstico

Lo leí en el código del repo (rama main). Hay un límite: no leí nada fuera del repo, como `setup_xeon_daemons.sh`, los repos Laravel o la skill. Lo de esos archivos viene del objetivo y se comprueba con los comandos de cada tarea.

**(A) Orden del cron**
- `install_xeon.py:24` programa Ops a `"0 8 * * *"`, `:25` Muni Ops a `"30 8 * * *"` y `:27` el Digest a `"0 8 * * *"`.
- Tres fuentes dicen que el digest debe correr a las **09:15**: `XEON-DAEMONS.md:28`, `XEON-DAEMONS.md:47 y :137`, y el texto del correo omitido en `xeon_notifier.py:340` (`"correo consolidado a las 09:15"`). La línea `:27` es un error introducido después; la intención original era 09:15.
- Con la línea actual, el digest se lee antes de que existan los recibos de Ops (08:00, misma hora) y de Muni Ops (08:30).

**Por qué el digest entrega información irrelevante:**
- `daily_digest_verifier.py:18-26` (`esperados`) siempre espera `B2G_MercadoPublico` y `Outbound_Redesign` de lunes a viernes, y `Chaos_Restore` los domingos.
- Sus ejecutables (`mercado_publico_hunter.py`, `outbound_redesign_scanner.py`, `chaos_restore.py`) no existen: no aparecen en archivos.txt y leer `mercado_publico_hunter.py` da "File does not exist".
- `install_xeon.py:67-70` no agenda lo que no existe, así que el digest marca `MISSING` todos los días.
- Además, `daily_digest_verifier.py:98-102` y `formateador_daemons.py:403-426` solo muestran el estado de cada daemon. No muestran el `summary` que cada recibo sí guarda (`xeon_notifier.py:372`). El digest, por lo tanto, no consolida resultados.

**(B) Servicio de Telegram**
- `xeon-telegram-listener.service` está versionado en el repo, pero nada lo instala: `install_xeon.py` no tiene código de systemd.
- La unidad está mal planteada:
  - No tiene `User=` y usa `WantedBy=default.target`. Como unidad de sistema correría como root, con `Path.home()=/root`, y no encontraría la configuración.
  - Tiene `After=network-online.target`, que no tiene efecto en una unidad de usuario.
  - Su `ExecStart` usa `.venv/bin/python3`, mientras el instalador valida `.venv/bin/python` (`install_xeon.py:36-38`).
- `telegram_listener.py:657-680` sí soporta `--daemon`.

**(C) Livewire**
- `patch_fleet.py:176-206` (`auditar_repo`) lee composer.json y composer.lock del **working tree**, no de la rama de integración. Por eso pudo informar "parcheado" con locks locales sin commit.
- `patch_fleet.py:372-406`: con el modo por defecto `"auto"` (`:317`, `:478`, `:621`), si `composer update` falla, edita el lock a mano (`parchear_lockfile_directo`, `:280-308`). Esa edición usa `"shasum": ""` (`:57`), no actualiza dependencias ni `content-hash`, y produce un lock que composer nunca generó.
- El rango vulnerable `>=4.3.0,<4.4.8` está escrito a mano en `:103-126` y en `:65`; nunca se verificó contra Packagist.
- Las librerías mantienen `^4.0`, lo que permite resolver 4.4.7.

**(D) Documentación**
- `tech_radar.py:26` contiene `FUENTE = "lista curada estática..."`, pero eso solo aplica a `--catalogo`. El `main` normal (`tech_radar.py:200-217`) llama a `release_radar.ejecutar`, que integra `open_source_hunter` (`release_radar.py:101-112`).
- `patch_fleet.py` ejecuta `composer update` (`:373-383`) y la skill no lo menciona.

**Bug real encontrado (lo pongo junto a D):**
- `release_radar.py:104` usa `logging.getLogger(...)`, pero `logging` no está importado (imports en `:5-13`).
- Si `buscar_proyectos_nuevos` lanza una excepción, el `except` produce un `NameError` y el Tech Radar se cae entero.
- Ruff lo detecta como F821.

**(E) Seguimiento**
- El documento de seguimiento solo existe fuera del repo. En el repo solo está `.superpowers/minimax/db-backup/plan.md`.

**Tests**
- `tests/conftest.py:45-73` bloquea red, subprocess, SMTP y sockets.
- Los tests nuevos no deben usar nada de eso.

---

## Tarea 0: Preparación y línea base

**Archivos:** crear `.superpowers/minimax/cierre-gaps-daemons/verificacion.txt`.

Comandos (desde `/home/cesar/Dev/ai-core`):
```bash
cd /home/cesar/Dev/ai-core
git status --short            # debe estar limpio; si no, DETENTE y reporta
git checkout -b plan/cierre-gaps-daemons main
mkdir -p .superpowers/minimax/cierre-gaps-daemons
V=.superpowers/minimax/cierre-gaps-daemons/verificacion.txt
{ echo "== Tarea 0: línea base $(date -Is) =="; git rev-parse --short HEAD; .venv/bin/python -m pytest -q 2>&1 | tail -n 15; } 2>&1 | tee -a "$V"
```

Convención para todas las tareas siguientes:
- Toda verificación se agrega con `{ echo "== Tarea N: <título> $(date -Is) =="; <comandos>; } 2>&1 | tee -a "$V"`.
- Anota la cifra `X passed / Y failed` de la línea base. Los fallos de la línea base **no se arreglan**. El criterio en cada tarea es: ningún fallo nuevo y todos los tests nuevos en verde.

**Criterios de aceptación:**
- La rama `plan/cierre-gaps-daemons` existe.
- `verificacion.txt` contiene el resumen de pytest de la línea base.

---

## Tarea 1: El digest corre después de todo lo que consolida

**Archivos:** modificar `install_xeon.py` y `tests/test_xeon_daemons.py`.

**Cambio:** en `install_xeon.py:27`, reemplazar exactamente
```python
    ("0 8 * * *", "daily_digest_verifier.py", "Daily_Digest", "daily-digest"),
```
por
```python
    ("15 9 * * *", "daily_digest_verifier.py", "Daily_Digest", "daily-digest"),
```
No cambies ninguna otra línea de `JOBS` ni de `legadas` (`:46-52`).

**Test (TDD).** Agrégalo al final de `tests/test_xeon_daemons.py` y córrelo antes del cambio: debe fallar.
```python
def _minuto_del_dia(horario: str) -> int:
    minuto, hora = horario.split()[:2]
    return int(hora) * 60 + int(minuto)


def test_digest_corre_despues_de_todos_los_daemons_que_consolida(tmp_path):
    from install_xeon import JOBS

    horarios = {nombre: horario for horario, _, nombre, _ in JOBS}
    assert horarios["Daily_Digest"] == "15 9 * * *"
    for nombre, horario in horarios.items():
        if nombre != "Daily_Digest":
            assert _minuto_del_dia(horario) < _minuto_del_dia(horarios["Daily_Digest"]), nombre
    core = tmp_path / "Dev" / "ai-core"
    (core / ".venv" / "bin").mkdir(parents=True)
    (core / ".venv" / "bin" / "python").touch()
    for _, script, _, _ in JOBS:
        (core / script).touch()
    cron, _ = construir_cron("", core)
    lineas = [ln for ln in cron.splitlines() if "daily_digest_verifier.py" in ln]
    assert len(lineas) == 1
    assert lineas[0].startswith("15 9 * * * ")
```

**Verificación:**
```bash
{ echo "== Tarea 1: orden cron $(date -Is) =="; .venv/bin/python -m pytest -q tests/test_xeon_daemons.py 2>&1 | tail -n 3; } 2>&1 | tee -a "$V"
```
Salida esperada: `N passed` y 0 failed en ese archivo.

**Commit:** `git commit -am "fix(cron): digest a las 09:15, después de CVE/Radar/Ops/Muni Ops"`

**Criterios de aceptación:**
- El test nuevo pasa.
- `test_cron_preserva_ajenos_idempotente_y_no_agenda_faltantes` sigue pasando.

---

## Tarea 2: El digest espera solo lo instalado y consolida los resúmenes

**Archivos:** modificar `daily_digest_verifier.py`, `formateador_daemons.py` y `tests/test_xeon_daemons.py`; crear `tests/test_formateador_digest.py`.

**Cambios en `daily_digest_verifier.py`:**

1. Imports: agregar `from install_xeon import JOBS` debajo de `from daemon_common import ...`. Debajo de `REQUIRED_CHANNELS`, agregar `CORE = Path(__file__).resolve().parent`.
2. Renombrar la función actual `esperados` (`:18-26`) a `_calendario(fecha: datetime, entidad: str) -> list[str]`, sin cambiar su cuerpo.
3. Agregar estas funciones, con estas firmas exactas:
```python
def programados(core: Path | None = None) -> set[str]:
    base = core or CORE
    return {nombre for _, script, nombre, _ in JOBS if (base / script).is_file()}


def esperados(fecha: datetime, entidad: str, core: Path | None = None) -> list[str]:
    activos = programados(core)
    return [n for n in _calendario(fecha, entidad) if n in activos]


def no_programados(fecha: datetime, entidad: str, core: Path | None = None) -> list[str]:
    activos = programados(core)
    return [n for n in _calendario(fecha, entidad) if n not in activos]
```
4. Cambiar la firma de `verificar` a `verificar(fecha: datetime, entidad: str, ruta: Path | None = None, core: Path | None = None)`.
   - Las dos llamadas internas pasan a `esperados(fecha, entidad, core)`: la de la línea `:47` y la de `:55`.
   - En cada fila agregar `"summary": str(recibo.get("summary", ""))[:300] if recibo else "",`.
   - En el dict de retorno agregar `"not_scheduled": no_programados(fecha, entidad, core),`.
5. En `main`, reemplazar el bucle `:98-102` por:
```python
        for fila in informe["rows"]:
            resumen = f" — {fila['summary']}" if fila["summary"] else ""
            lineas.append(
                f"{fila['daemon']}: {fila['status']}{resumen}; canales pendientes: "
                + (", ".join(fila["failed_channels"]) or "ninguno")
            )
        if informe["not_scheduled"]:
            lineas.append("Sin ejecutable instalado (no se esperan hoy): " + ", ".join(informe["not_scheduled"]))
```

**Cambios en `formateador_daemons.py`:** dentro de `elif daemon_name == "Daily_Digest":` (`:403-426`):
- En el bucle, justo después de `d_icon = ...`, agregar `d_sum = str(row.get("summary") or "")[:300]`.
- Después de `tg_lines.append(f"• {d_icon} <b>{d_name}</b>: {d_st}")`, agregar:
  ```python
  if d_sum:
      tg_lines.append(f"  {html.escape(d_sum)}")
  ```
- En `html_rows.append(...)`, agregar antes de `</tr>` una tercera celda: `<td style='padding: 8px; border-bottom: 1px solid #e2e8f0;'>{html.escape(d_sum)}</td>`. En el `<thead>` agregar `<th style='padding: 8px;'>Resumen</th>` después de la de Estado.
- `doc_sections.append(...)` pasa a ser `doc_sections.append(f"- {d_icon} **{d_name}**: {d_st}" + (f" — {d_sum}" if d_sum else ""))`.
- Después del bucle `for row in rows:` y antes de `html_sections.append(`, agregar:
```python
        no_prog = details.get("not_scheduled") or []
        if no_prog:
            tg_lines.append("ℹ️ Sin ejecutable instalado: " + html.escape(", ".join(no_prog)))
            doc_sections.append("Sin ejecutable instalado: " + ", ".join(no_prog))
```
- No toques las demás ramas del formateador. Los enlaces a Sheets y Docs ya se agregan en `:434-439` y `:444-449`.

**Tests.** En `tests/test_xeon_daemons.py`, reemplaza el test completo `test_calendario_respeta_dias_y_no_oculta_error_de_canal` (`:182-202`) por:
```python
def test_calendario_respeta_dias_y_no_oculta_error_de_canal(tmp_path):
    from install_xeon import JOBS

    core = tmp_path / "core"
    core.mkdir()
    for _, script, _, _ in JOBS:
        (core / script).touch()
    lunes = datetime.fromisoformat("2026-10-26T09:15:00-03:00")
    domingo = datetime.fromisoformat("2026-10-25T09:15:00-03:00")
    assert "B2G_MercadoPublico" in digest.esperados(lunes, "personal", core)
    assert "Chaos_Restore" not in digest.esperados(lunes, "personal", core)
    assert "B2G_MercadoPublico" not in digest.esperados(domingo, "personal", core)
    assert "Chaos_Restore" in digest.esperados(domingo, "personal", core)
    ruta = tmp_path / "receipts.jsonl"
    rec = {
        "timestamp": lunes.isoformat(),
        "entity": "personal",
        "daemon": "CVE_Watcher",
        "status": "OK",
        "channels": {c: {"ok": c != "google_docs"} for c in digest.REQUIRED_CHANNELS},
    }
    rec["sha256"] = notifier.digest_receipt(rec)
    ruta.write_text(json.dumps(rec) + '\n{"truncado"\n')
    resultado = digest.verificar(lunes, "personal", ruta, core)
    assert resultado["status"] == "ALERT"
    assert resultado["rows"][0]["failed_channels"] == ["google_docs"]
    assert resultado["receipt_errors"]


def test_digest_ignora_daemons_sin_ejecutable_y_consolida_resumen(tmp_path):
    core = tmp_path / "core"
    core.mkdir()
    for script in ("cve_watcher.py", "tech_radar.py", "ops_automator.py", "muni_ops_watcher.py",
                   "daily_digest_verifier.py"):
        (core / script).touch()
    lunes = datetime.fromisoformat("2026-10-26T09:15:00-03:00")
    assert digest.esperados(lunes, "personal", core) == ["CVE_Watcher", "Tech_Radar", "Ops_Automator"]
    assert digest.no_programados(lunes, "personal", core) == ["B2G_MercadoPublico", "Outbound_Redesign"]
    assert digest.esperados(lunes, "muni", core) == ["CVE_Watcher", "Muni_Ops_Watcher"]
    ruta = tmp_path / "receipts.jsonl"
    rec = {
        "timestamp": lunes.replace(hour=6).isoformat(),
        "entity": "personal",
        "daemon": "CVE_Watcher",
        "status": "ALERT",
        "summary": "2 repos con hallazgos",
        "channels": {c: {"ok": True} for c in digest.REQUIRED_CHANNELS},
    }
    rec["sha256"] = notifier.digest_receipt(rec)
    ruta.write_text(json.dumps(rec) + "\n")
    res = digest.verificar(lunes, "personal", ruta, core)
    assert res["expected"] == 3
    assert res["rows"][0]["summary"] == "2 repos con hallazgos"
    assert res["rows"][1]["summary"] == ""
    assert res["not_scheduled"] == ["B2G_MercadoPublico", "Outbound_Redesign"]
```

Crear `tests/test_formateador_digest.py`:
```python
from __future__ import annotations

from formateador_daemons import formatear_para_canales


def test_digest_muestra_resumen_por_daemon_escapado_y_enlaces():
    detalles = {
        "rows": [
            {"daemon": "CVE_Watcher", "status": "ALERT", "summary": "2 repos <con> hallazgos"},
            {"daemon": "Ops_Automator", "status": "MISSING", "summary": ""},
        ],
        "not_scheduled": ["B2G_MercadoPublico"],
    }
    tg, email, doc, sheet = formatear_para_canales(
        "Daily_Digest",
        "ALERT",
        "resumen",
        detalles,
        "personal",
        "https://docs.google.com/spreadsheets/d/S/edit",
        "https://docs.google.com/document/d/D/edit",
    )
    assert "2 repos &lt;con&gt; hallazgos" in tg
    assert "<con>" not in tg
    assert "Sin ejecutable instalado: B2G_MercadoPublico" in tg
    assert "https://docs.google.com/spreadsheets/d/S/edit" in tg
    assert "https://docs.google.com/document/d/D/edit" in tg
    assert "**CVE_Watcher**: ALERT — 2 repos <con> hallazgos" in doc
    assert "2 repos &lt;con&gt; hallazgos" in email
    assert "CVE_Watcher:ALERT" in sheet
```

**Verificación:**
```bash
{ echo "== Tarea 2: digest $(date -Is) =="; .venv/bin/python -m pytest -q tests/test_xeon_daemons.py tests/test_formateador_digest.py 2>&1 | tail -n 3; .venv/bin/ruff check --select F daily_digest_verifier.py tests/test_formateador_digest.py; .venv/bin/python daily_digest_verifier.py --sin-notificar --entidad personal | head -n 12; } 2>&1 | tee -a "$V"
```
Salida esperada:
- 0 failed.
- Ruff: `All checks passed!`.
- La ejecución real imprime `Procesos con recibo: x/3` (lun-vie, mientras falten los ejecutables B2G/Outbound) y la línea `Sin ejecutable instalado (no se esperan hoy): B2G_MercadoPublico, Outbound_Redesign`. El exit code 1 es aceptable si hay alertas: eso es dato real, no un fallo de la tarea.

**Commit:** `git add -A daily_digest_verifier.py formateador_daemons.py tests/ && git commit -m "fix(digest): solo espera daemons instalados y consolida resúmenes"`

**Criterios de aceptación:**
- Los 3 tests (1 reescrito, 2 nuevos) pasan.
- El digest ya no marca `MISSING` para daemons sin ejecutable.

---

## Tarea 3: Tech Radar no se cae si falla el hunter

**Archivos:** modificar `release_radar.py` y `tests/test_xeon_daemons.py`.

**Cambio:** en `release_radar.py`, insertar `import logging` entre `import json` (`:5`) y `import os` (`:6`). Nada más.

**Test (TDD).** Agregar a `tests/test_xeon_daemons.py`; antes del cambio debe fallar con `NameError`.
```python
def test_radar_no_cae_si_el_hunter_falla(monkeypatch, aislado):
    import open_source_hunter

    monkeypatch.setattr(release_radar, "WATCHED_REPOS", {"App": "org/app"})
    monkeypatch.setattr(
        release_radar,
        "fetch_latest_release",
        lambda repo: {
            "tag": "v1",
            "published_at": "2026-10-24",
            "url": "https://github.com/org/app/releases/v1",
            "body": "nota",
            "source": "release",
        },
    )

    def roto(*_a, **_k):
        raise RuntimeError("fallo interno")

    monkeypatch.setattr(open_source_hunter, "buscar_proyectos_nuevos", roto)
    assert release_radar.ejecutar(sin_notificar=True) == 0
```

**Verificación:**
```bash
{ echo "== Tarea 3: radar logging $(date -Is) =="; .venv/bin/python -m pytest -q tests/test_xeon_daemons.py -k radar 2>&1 | tail -n 3; .venv/bin/ruff check --select F release_radar.py; } 2>&1 | tee -a "$V"
```
Salida esperada: `3 passed` y `All checks passed!`.

**Commit:** `git commit -am "fix(radar): importar logging; un fallo del hunter no tumba el radar"`

---

## Tarea 4: patch_fleet usa composer real por defecto

**Archivos:** modificar `patch_fleet.py` y `tests/test_patch_fleet.py`.

**Cambios:**
- Cambiar el default de `modo: str = "auto"` a `modo: str = "composer"` en `remediar_repo` (`:317`) y en `ejecutar_parche_flota` (`:478`).
- En argparse (`:621`), cambiar `default="auto"` a `default="composer"`. El help pasa a decir: `"Modo: 'composer' (por defecto, composer update real), 'auto' (composer y, si falla, edición directa del lock) o 'lock' (edición directa; solo con justificación explícita)"`.
- En el docstring del módulo, agregar al final: `Herramienta MANUAL: nunca se agenda en cron ni la invoca ningún daemon.`
- No elimines `METADATOS_PARCHES` ni el modo `lock`: los tests existentes lo usan explícitamente con `modo="lock"`.

**Tests.** Agregar a `tests/test_patch_fleet.py`:
```python
def test_modo_por_defecto_es_composer_real(monkeypatch: pytest.MonkeyPatch) -> None:
    import inspect

    assert inspect.signature(remediar_repo).parameters["modo"].default == "composer"
    assert inspect.signature(ejecutar_parche_flota).parameters["modo"].default == "composer"
    capturado: dict = {}

    def fake(**kw):
        capturado.update(kw)
        return {
            "paquete_objetivo": "p", "version_objetivo": "v", "entidad_filtro": "todas",
            "dry_run": True, "modo": kw["modo"], "repos_escaneados": 0,
            "repos_vulnerables_detectados": 0, "repos_parchados_exito": 0,
            "repos_con_fallo": 0, "resultados": [],
        }

    monkeypatch.setattr(patch_fleet, "ejecutar_parche_flota", fake)
    monkeypatch.setattr("sys.argv", ["patch_fleet.py", "--dry-run"])
    assert patch_fleet.main() == 0
    assert capturado["modo"] == "composer"
```

**Verificación:**
```bash
{ echo "== Tarea 4: patch_fleet default $(date -Is) =="; .venv/bin/python -m pytest -q tests/test_patch_fleet.py 2>&1 | tail -n 3; .venv/bin/ruff check --select F patch_fleet.py tests/test_patch_fleet.py; } 2>&1 | tee -a "$V"
```
Salida esperada: `9 passed` y `All checks passed!`.

**Commit:** `git commit -am "fix(patch_fleet): modo composer por defecto; edición manual del lock solo explícita"`

---

## Tarea 5: Unidad systemd de usuario del listener, instalada por el instalador

**Archivos:** reescribir `xeon-telegram-listener.service`; modificar `install_xeon.py` y `tests/test_xeon_daemons.py`.

**Nuevo contenido exacto de `xeon-telegram-listener.service`** (ahora es una plantilla; `@CORE@` se sustituye al instalar):
```ini
[Unit]
Description=Listener interactivo de Telegram de Xeon (@XeonCbmellaBot)
Documentation=file://@CORE@/XEON-DAEMONS.md
StartLimitIntervalSec=600
StartLimitBurst=5

[Service]
Type=simple
WorkingDirectory=@CORE@
ExecStart=@CORE@/.venv/bin/python @CORE@/telegram_listener.py --daemon
Environment=PYTHONUNBUFFERED=1
Restart=on-failure
RestartSec=30
NoNewPrivileges=yes
MemoryMax=300M
UMask=0077

[Install]
WantedBy=default.target
```

**`install_xeon.py`:**
1. Agregar `import getpass` a los imports y la constante `SERVICIO_TELEGRAM = "xeon-telegram-listener.service"` debajo de `JOBS`.
2. Agregar estas dos funciones (después de `construir_cron`):
```python
def render_unidad_telegram(core: Path) -> str:
    plantilla = (core / SERVICIO_TELEGRAM).read_text(encoding="utf-8")
    if "@CORE@" not in plantilla:
        raise ValueError("plantilla de servicio sin marcador @CORE@")
    return plantilla.replace("@CORE@", str(core))


def instalar_unidad_telegram(core: Path, destino_dir: Path) -> bool:
    """Escribe la unidad systemd de usuario; True si cambió."""
    from daemon_common import escribir_atomico

    contenido = render_unidad_telegram(core)
    destino = destino_dir / SERVICIO_TELEGRAM
    if destino.is_file() and destino.read_text(encoding="utf-8") == contenido:
        return False
    escribir_atomico(destino, contenido)
    destino.chmod(0o644)
    return True
```
3. En `main`, después de `if verificado != cron: raise ...` y antes de `guardar_json(`, insertar:
```python
    servicio = "sin plantilla"
    if (core / SERVICIO_TELEGRAM).is_file():
        instalar_unidad_telegram(core, Path.home() / ".config" / "systemd" / "user")
        pasos = (
            ["systemctl", "--user", "daemon-reload"],
            ["systemctl", "--user", "enable", SERVICIO_TELEGRAM],
            ["systemctl", "--user", "restart", SERVICIO_TELEGRAM],
        )
        if all(subprocess.run(p, check=False).returncode == 0 for p in pasos):
            servicio = "activo"
        else:
            servicio = "error systemctl --user"
            faltantes.append(SERVICIO_TELEGRAM)
        linger = subprocess.run(
            ["loginctl", "show-user", getpass.getuser(), "--property=Linger", "--value"],
            capture_output=True, text=True, check=False,
        )
        if linger.stdout.strip() != "yes":
            faltantes.append("linger")
            print(f"PENDIENTE: sudo loginctl enable-linger {getpass.getuser()} (arranque sin sesión)")
    print(f"Servicio Telegram: {servicio}")
```
   En el dict de `guardar_json`, agregar `"telegram_service": servicio,`. El modo `--seco` sale antes (`:113-114`), así que no instala nada. Esto debe seguir así.

**Test.** Agregar a `tests/test_xeon_daemons.py`:
```python
def test_unidad_telegram_es_de_usuario_usa_venv_e_idempotente(tmp_path):
    from pathlib import Path

    from install_xeon import SERVICIO_TELEGRAM, instalar_unidad_telegram, render_unidad_telegram

    repo = Path(__file__).resolve().parent.parent
    core = tmp_path / "Dev" / "ai-core"
    core.mkdir(parents=True)
    (core / SERVICIO_TELEGRAM).write_text((repo / SERVICIO_TELEGRAM).read_text(encoding="utf-8"), encoding="utf-8")
    unidad = render_unidad_telegram(core)
    assert "@CORE@" not in unidad
    assert f"ExecStart={core}/.venv/bin/python {core}/telegram_listener.py --daemon" in unidad
    assert f"WorkingDirectory={core}" in unidad
    assert "WantedBy=default.target" in unidad
    assert "Restart=on-failure" in unidad
    assert "User=" not in unidad
    assert "network-online.target" not in unidad
    destino = tmp_path / "systemd-user"
    assert instalar_unidad_telegram(core, destino) is True
    assert instalar_unidad_telegram(core, destino) is False
    assert (destino / SERVICIO_TELEGRAM).read_text(encoding="utf-8") == unidad
```

**Verificación:**
```bash
{ echo "== Tarea 5: unidad telegram $(date -Is) =="; .venv/bin/python -m pytest -q 2>&1 | tail -n 3; .venv/bin/ruff check --select F install_xeon.py tests/test_xeon_daemons.py; } 2>&1 | tee -a "$V"
```
Salida esperada:
- Suite completa: (passed de la línea base + 7) passed, con los mismos fallos de la línea base y ninguno nuevo.
- Ruff: `All checks passed!`.

**Commit:** `git commit -am "feat(install): unidad systemd de usuario para el listener de Telegram"`

---

## Tarea 6: Documentación fiel a la realidad sin debilitar las reglas

**Archivos:** modificar `XEON-DAEMONS.md` (repo) y `/home/cesar/.claude/skills/operaciones-autonomas/SKILL.md` (fuera del repo).

**`XEON-DAEMONS.md`:**
- Reemplazar la línea 28 completa (`Horarios: CVE 06:00, releases 07:00, Ops 08:00 y digest 09:15 diarios. Cuando existan los módulos:`) por:
  `Horarios: CVE 06:00, Tech Radar (releases + proyectos open source nuevos) 07:00, Ops 08:00, Muni Ops 08:30 y digest 09:15 diarios. El digest corre siempre después de todo lo que consolida, solo espera procesos cuyo ejecutable existe (los demás los lista como "sin ejecutable instalado") e incluye el resumen de cada recibo. Cuando existan los módulos:`
- Al final del archivo, agregar:
```markdown
## Listener de Telegram (servicio de usuario)

`setup_xeon_daemons.sh` instala `~/.config/systemd/user/xeon-telegram-listener.service`
desde la plantilla del repo y lo habilita con `systemctl --user`. Para que arranque sin
sesión abierta hace falta `sudo loginctl enable-linger cesar` (el instalador lo informa como
PENDIENTE si falta). Estado: `systemctl --user status xeon-telegram-listener`; logs:
`journalctl --user -u xeon-telegram-listener`. Solo responde a los chats autorizados;
/status, /cve y /radar son lectura; /reiniciar solo acepta contenedores existentes.

## patch_fleet.py (herramienta manual)

No es un daemon y nunca se agenda. Se ejecuta en una sesión interactiva. Su modo por defecto
es `composer` (composer update real); `--modo lock` edita el lockfile a mano y requiere
justificación explícita. Los daemons nunca tocan repos, commits ni dependencias.
```

**`SKILL.md`** (está fuera del repo; procede exactamente así):
```bash
S=/home/cesar/.claude/skills/operaciones-autonomas/SKILL.md
readlink -f "$S"
git -C "$(dirname "$(readlink -f "$S")")" rev-parse --show-toplevel 2>/dev/null || echo "sin git"
grep -n -i "tech_radar: lista curada est" "$S"
grep -n "cve_watcher: SOLO composer audit" "$S"
```
- Si alguno de los dos `grep` no devuelve **exactamente 1** línea, DETENTE y repórtalo. No improvises.
- Si `readlink -f` apunta a otro archivo, edita ese archivo de destino.
- Conserva el prefijo de viñeta que use el archivo (`- ` o `* `).

1. Reemplaza la línea completa de `tech_radar: lista curada est...` por:
   `- tech_radar: releases oficiales del stack (WATCHED_REPOS en release_radar.py, API GitHub) + descubrimiento de proyectos open source nuevos (open_source_hunter.py, búsqueda GitHub deduplicada en ~/.local/state/ai-core/personal/seen_opensource_repos.json). Solo lectura: nunca clona, instala ni agrega dependencias. "tech_radar.py --catalogo" conserva la lista curada estática.`
2. **No modifiques** la línea de `cve_watcher: SOLO ...`. Inmediatamente debajo, inserta estas tres líneas:
   - `- patch_fleet.py NO es un daemon: herramienta MANUAL de remediación (composer update/require). Nunca se agenda en cron ni la invoca un daemon; solo en sesión interactiva, rama por repo, composer audit --locked antes y después y commits revisados. Modo por defecto "composer"; "--modo lock" (edición directa del lock) prohibido salvo justificación explícita del usuario.`
   - `- telegram_listener.py: servicio systemd de usuario xeon-telegram-listener.service (lo instala setup_xeon_daemons.sh). Solo chats autorizados; /status, /cve, /radar son lectura; /reiniciar es la única acción, a pedido explícito y limitada a contenedores existentes. Nunca toca repos ni dependencias.`
   - `- Orden diario: CVE 06:00 → Tech Radar 07:00 → Ops 08:00 → Muni Ops 08:30 → Digest 09:15 (siempre después de todo lo que consolida).`
3. Si el archivo está bajo git: haz un commit local `docs(skill): reflejar radar con hunter, patch_fleet manual y listener` **sin push**.

**Verificación:**
```bash
{ echo "== Tarea 6: docs $(date -Is) =="; grep -n "09:15" XEON-DAEMONS.md | head; grep -c "patch_fleet.py NO es un daemon" "$S"; grep -c "cve_watcher: SOLO composer audit" "$S"; grep -c -i "lista curada est.tica (lo dice" "$S"; } 2>&1 | tee -a "$V"
```
Salida esperada: los conteos son `1`, `1` y `0`.

**Commit (ai-core):** `git commit -am "docs: horarios reales, listener como servicio y patch_fleet manual"`

---

## Tarea 7: Instalación real del cron y del servicio

**Archivos:** ninguno nuevo. Ejecuta el instalador.

```bash
pgrep -af "telegram_listener.py" || echo "ninguna instancia previa"
```
Si aparece alguna instancia previa (lanzada a mano o con nohup), **no la mates**: DETENTE y reporta su PID y su línea de comando. Dos instancias se pisan con HTTP 409.

```bash
bash /home/cesar/Dev/setup_xeon_daemons.sh --seco | grep -E "daily_digest|ops_automator|muni_ops" 
```
Debe mostrar el digest con `15 9 * * *`. Si no, DETENTE.

```bash
bash /home/cesar/Dev/setup_xeon_daemons.sh
sleep 90
{ echo "== Tarea 7: instalación $(date -Is) ==";
  crontab -l | grep -E "cve_watcher|tech_radar|ops_automator|muni_ops_watcher|daily_digest_verifier" | cut -c1-60;
  systemctl --user is-enabled xeon-telegram-listener.service;
  systemctl --user is-active xeon-telegram-listener.service;
  systemctl --user show -p MainPID --value xeon-telegram-listener.service;
  pgrep -f "telegram_listener.py --daemon";
  loginctl show-user "$USER" --property=Linger;
  journalctl --user -u xeon-telegram-listener.service --since "-3min" --no-pager | grep -E "Bot listener iniciado|409|Traceback|ERROR" | cut -c1-200;
} 2>&1 | tee -a "$V"
```

Salida esperada:
- Líneas de cron que empiezan con `0 6`, `0 7`, `0 8`, `30 8` y `15 9`. **No** aparece `0 8 ... daily_digest`.
- `enabled`, `active`, y un único PID igual a `MainPID`.
- `Linger=yes`. Si sale `Linger=no`, anótalo como PENDIENTE del usuario (`sudo loginctl enable-linger cesar`). No uses sudo.
- Exactamente una línea `Bot listener iniciado` y ninguna con `409`, `Traceback` o `ERROR`.

**Criterios de aceptación:**
- Todo lo anterior está en `verificacion.txt`.
- La prueba final queda como pendiente del usuario: enviar `/status` al bot desde Telegram.

---

## Tarea 8: Verificar el aviso de Livewire y hacer el inventario por rama de integración

**Archivos (en ai-core, no son daemons):** crear `.superpowers/minimax/cierre-gaps-daemons/aviso_livewire.json` y `.superpowers/minimax/cierre-gaps-daemons/inventario_livewire.py`.

**Paso 1: confirmar el aviso real.**
```bash
D=.superpowers/minimax/cierre-gaps-daemons
curl -fsS 'https://packagist.org/api/security-advisories/?packages[]=livewire/livewire' \
 | python3 -c 'import json,sys; a=[x for x in json.load(sys.stdin)["advisories"].get("livewire/livewire",[]) if x.get("advisoryId")=="PKSA-xhv3-nr94-h8db"]; print(json.dumps(a,indent=2)); sys.exit(0 if len(a)==1 else 1)' > $D/aviso_livewire.json
{ echo "== Tarea 8a: aviso $(date -Is) =="; python3 -c 'import json; a=json.load(open("'$D'/aviso_livewire.json"))[0]; print(a["advisoryId"], a.get("cve"), a["affectedVersions"], a.get("title"))'; } 2>&1 | tee -a "$V"
```
- Si el comando falla o `affectedVersions` **no contiene** `<4.4.8` en un tramo que incluya 4.4.7, DETENTE y reporta: 4.4.8 no está confirmada.

**Paso 2: actualizar refs** (solo fetch; nunca toca working trees). Excluye `muni/seguridad-graneros-mfa`.
```bash
for r in ~/Dev/personal/*/ ~/Dev/muni/*/; do r=${r%/}; [[ "$r" == */muni/seguridad-graneros-mfa ]] && continue; [[ -e "$r/.git" ]] || continue; git -C "$r" remote get-url origin >/dev/null 2>&1 && git -C "$r" fetch -q origin --prune || true; done
```

**Paso 3: inventario.** Contenido completo de `inventario_livewire.py`:
```python
#!/usr/bin/env python3
"""Inventario de livewire/livewire en la rama de integración (git show; nunca toca working trees)."""
from __future__ import annotations

import json
import re
import subprocess
import sys
from pathlib import Path

AI_CORE = Path.home() / "Dev" / "ai-core"
sys.path.insert(0, str(AI_CORE))
from entidades import es_excluido, raices_por_entidad  # noqa: E402

PAQUETE = "livewire/livewire"
OBJETIVO = (4, 4, 8)
OMITIR = {"muni/seguridad-graneros-mfa"}
RE_CARET = re.compile(r"^\^4\.(\d+)(?:\.(\d+))?$")
AVISO = json.loads((Path(__file__).parent / "aviso_livewire.json").read_text())[0]["affectedVersions"]


def tupla(v: str) -> tuple[int, ...]:
    partes = re.findall(r"\d+", v.lstrip("v").split("-")[0])[:3]
    return tuple(int(p) for p in partes) + (0,) * (3 - len(partes))


def afectada(version: str | None) -> bool:
    if not version or not re.match(r"^v?\d", version):
        return False
    v = tupla(version)
    ops = {">=": lambda a, b: a >= b, ">": lambda a, b: a > b, "<=": lambda a, b: a <= b,
           "<": lambda a, b: a < b, "=": lambda a, b: a == b}
    for tramo in AVISO.split("|"):
        ok = True
        for cond in filter(None, (c.strip() for c in tramo.split(","))):
            m = re.match(r"(>=|<=|>|<|=)?\s*(.+)", cond)
            if not ops[m.group(1) or "="](v, tupla(m.group(2))):
                ok = False
        if ok:
            return True
    return False


def git(repo: Path, *args: str) -> tuple[int, str]:
    r = subprocess.run(["git", "-C", str(repo), *args], capture_output=True, text=True, check=False)
    return r.returncode, r.stdout


def primera_ref(repo: Path, refs: tuple[str, ...]) -> str | None:
    return next((r for r in refs if git(repo, "rev-parse", "--verify", "-q", r)[0] == 0), None)


def leer(repo: Path, ref: str, archivo: str) -> dict | None:
    rc, out = git(repo, "show", f"{ref}:{archivo}")
    try:
        return json.loads(out) if rc == 0 else None
    except json.JSONDecodeError:
        return None


def version_lock(lock: dict | None) -> str | None:
    for sec in ("packages", "packages-dev"):
        for p in (lock or {}).get(sec, []):
            if p.get("name") == PAQUETE:
                return p.get("version")
    return None


def clasificar(versionado: bool, version: str | None, req: str | None) -> str:
    if versionado:
        if version is None:
            return "NO_AFECTADO"
        return "APP_A_PARCHEAR" if afectada(version) else "APP_OK"
    if req is None:
        return "NO_AFECTADO"
    m = RE_CARET.match(req)
    if not m:
        return "REVISAR_MANUAL"
    return "LIB_A_ELEVAR" if (4, int(m.group(1)), int(m.group(2) or 0)) < OBJETIVO else "LIB_OK"


def main() -> int:
    filas = []
    for entidad, raiz in raices_por_entidad().items():
        for repo in sorted(p for p in raiz.iterdir() if p.is_dir() and not es_excluido(p.name)):
            rel = f"{entidad}/{repo.name}"
            if rel in OMITIR:
                filas.append({"repo": rel, "clase": "OMITIDO_SESION_ACTIVA"})
                continue
            if not (repo / ".git").exists():
                continue
            ref = primera_ref(repo, ("origin/develop", "develop", "origin/main", "main", "origin/master", "master"))
            if ref is None:
                filas.append({"repo": rel, "clase": "SIN_RAMA_INTEGRACION"})
                continue
            cj = leer(repo, ref, "composer.json")
            if cj is None:
                continue
            versionado = git(repo, "ls-tree", "--name-only", ref, "composer.lock")[1].strip() == "composer.lock"
            version = version_lock(leer(repo, ref, "composer.lock")) if versionado else None
            req = (cj.get("require") or {}).get(PAQUETE) or (cj.get("require-dev") or {}).get(PAQUETE)
            prod = primera_ref(repo, ("origin/main", "origin/master"))
            filas.append({
                "repo": rel, "ref": ref, "lock_versionado": versionado, "restriccion": req,
                "version_lock": version, "clase": clasificar(versionado, version, req),
                "ref_prod": prod, "version_prod": version_lock(leer(repo, prod, "composer.lock")) if prod else None,
                "working_tree_composer": git(repo, "status", "--porcelain", "--", "composer.json",
                                             "composer.lock", "composer.lock.bak-patchfleet")[1].strip(),
            })
    print(json.dumps(filas, indent=2, ensure_ascii=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

```bash
python3 $D/inventario_livewire.py > $D/inventario_livewire.json
{ echo "== Tarea 8b: inventario $(date -Is) =="; python3 -c 'import json; [print(f["repo"], f["clase"], f.get("ref"), f.get("restriccion"), f.get("version_lock"), "prod:", f.get("version_prod")) for f in json.load(open("'$D'/inventario_livewire.json"))]'; } 2>&1 | tee -a "$V"
```

Salida esperada (según el diagnóstico del objetivo):
- `personal/hefesto-laravel-acceso LIB_A_ELEVAR … ^4.0`
- `muni/laravel-muni-mfa LIB_A_ELEVAR … ^4.0`
- `personal/hefesto-portal APP_A_PARCHEAR origin/develop … v4.4.7`
- `personal/hefesto-scaffold APP_A_PARCHEAR origin/develop … v4.4.7`
- `muni/seguridad-graneros-mfa OMITIDO_SESION_ACTIVA`

Si la realidad difiere, manda el inventario, no el objetivo. Las filas `REVISAR_MANUAL` **no se tocan**: se reportan.

---

## Tarea 9: Aplicar el bump de Livewire con composer real, repo por repo

**Archivos:** crear `.superpowers/minimax/cierre-gaps-daemons/parchear_repo.sh`. El script trabaja en un worktree hermano por repo. **Nunca** toca el working tree original: esto protege los cambios ajenos de `hefesto-portal` y la rama local de `hefesto-scaffold`.

Contenido completo:
```bash
#!/usr/bin/env bash
# Uso: parchear_repo.sh <entidad/repo> <ref-integracion> <APP_A_PARCHEAR|LIB_A_ELEVAR>
set -euo pipefail
REL="$1"; REF="$2"; CLASE="$3"; OBJ="4.4.8"; RAMA="fix/livewire-pksa-xhv3"
REPO="$HOME/Dev/$REL"; ENT="${REL%%/*}"; NOMBRE="${REL##*/}"
WT="$HOME/Dev/$ENT/.wt-livewire-$NOMBRE"   # hermano: los repos path "../x" siguen resolviendo
[[ "$REL" == "muni/seguridad-graneros-mfa" ]] && { echo "OMITIDO: sesión activa"; exit 0; }
git -C "$REPO" rev-parse --verify -q "refs/heads/$RAMA" >/dev/null && { echo "ABORTA: existe $RAMA en $REL"; exit 3; }
[[ -e "$WT" ]] && { echo "ABORTA: existe $WT"; exit 3; }
git -C "$REPO" worktree add -q -b "$RAMA" "$WT" "$REF"
cd "$WT"
case "$CLASE" in APP_A_PARCHEAR) VAL="--no-check-publish";; LIB_A_ELEVAR) VAL="--no-check-publish --no-check-lock";; *) echo "clase inválida"; exit 2;; esac
set +e; composer validate $VAL >/dev/null 2>&1; BASE_VAL=$?; set -e
MIN=""; composer --version 2>/dev/null | grep -qE 'Composer version 2\.([7-9]|[1-9][0-9])\.' && MIN="--minimal-changes"
if [[ "$CLASE" == APP_A_PARCHEAR ]]; then
  if python3 -c 'import json,sys; sys.exit(0 if "livewire/livewire" in (json.load(open("composer.json")).get("require") or {}) else 1)'; then
    composer require "livewire/livewire:^$OBJ" --no-install --no-scripts --no-interaction --update-with-dependencies
  else
    composer update livewire/livewire --with-dependencies --no-install --no-scripts --no-interaction $MIN
  fi
else
  python3 - "$OBJ" <<'PY'
import re, sys
obj = sys.argv[1]
txt = open("composer.json", encoding="utf-8").read()
nuevo, n = re.subn(r'("livewire/livewire"\s*:\s*")\^4\.\d+(?:\.\d+)?(")', r"\g<1>^" + obj + r"\g<2>", txt)
if n != 1:
    sys.exit(f"ABORTA: se esperaba 1 restricción livewire, hay {n}")
open("composer.json", "w", encoding="utf-8").write(nuevo)
PY
fi
for f in $(git diff --name-only); do [[ "$f" == composer.json || "$f" == composer.lock ]] || { echo "ABORTA: cambio inesperado en $f"; exit 4; }; done
set +e; composer validate $VAL; POST_VAL=$?; set -e
[[ $POST_VAL -ne 0 && $BASE_VAL -eq 0 ]] && { echo "ABORTA: composer validate empeoró"; exit 6; }
if [[ "$CLASE" == APP_A_PARCHEAR ]]; then
  python3 -c 'import json,re,sys; l=json.load(open("composer.lock")); v=[p["version"] for s in ("packages","packages-dev") for p in l.get(s,[]) if p["name"]=="livewire/livewire"][0]; t=tuple(int(x) for x in re.findall(r"\d+",v)[:3]); print("livewire en lock:",v); sys.exit(0 if t>=(4,4,8) else 5)'
  AUD=$(mktemp); composer audit --locked --format=json > "$AUD" || true
  python3 -c 'import json,sys; a=json.load(open(sys.argv[1])).get("advisories",{}); a=a if isinstance(a,dict) else {}; print("audit livewire:", "CON AVISOS" if "livewire/livewire" in a else "sin avisos"); sys.exit(7 if "livewire/livewire" in a else 0)' "$AUD"
  rm -f "$AUD"
fi
git add -- $(git diff --name-only)
git commit -q -m "fix(deps): livewire/livewire >= $OBJ (PKSA-xhv3-nr94-h8db)" -m "Verificado con composer audit --locked contra el aviso de Packagist."
git log -1 --stat | cat
if [[ "$ENT" == personal && "$REF" == origin/* ]]; then
  DEST="${REF#origin/}"
  git push -u origin "$RAMA"
  if git push origin "$RAMA:$DEST"; then echo "PUBLICADO en origin/$DEST"
  else echo "RECHAZADO (no fast-forward o rama protegida): abriendo PR"
       gh pr create --base "$DEST" --head "$RAMA" --title "fix(deps): livewire >= $OBJ (PKSA-xhv3-nr94-h8db)" --body "Parche de seguridad PKSA-xhv3-nr94-h8db; composer audit --locked sin avisos para livewire/livewire." || echo "PR NO CREADO: reportar"
  fi
else
  echo "SIN PUBLICAR: commit local en $RAMA ($REL)"
fi
cd "$HOME"; git -C "$REPO" worktree remove "$WT"
```

**Ejecución.**
- Orden: primero todas las `LIB_A_ELEVAR`, después todas las `APP_A_PARCHEAR`.
- Toma los valores de `repo`, `ref` y `clase` del inventario.
- Corre **un repo por llamada**:
```bash
{ echo "== Tarea 9: $REL $(date -Is) =="; bash $D/parchear_repo.sh "$REL" "$REF" "$CLASE"; } 2>&1 | tee -a "$V"
```

Reglas:
- Si el script sale con un código ≠ 0, **no reintentes con `patch_fleet --modo lock` ni edites el lock a mano**. Anota el repo como FALLIDO con el mensaje `ABORTA` y sigue con el siguiente.
- Si un worktree queda a medias tras un fallo, elimínalo con `git -C ~/Dev/<rel> worktree remove --force <WT>` y luego `git -C ~/Dev/<rel> branch -D fix/livewire-pksa-xhv3`. Solo esa rama y ese worktree.
- **Nunca uses `--force` en un push.**

**Verificación final:**
```bash
git -C ~/Dev/personal/hefesto-portal fetch -q origin
python3 $D/inventario_livewire.py > $D/inventario_livewire_final.json
{ echo "== Tarea 9 final $(date -Is) =="; python3 -c 'import json; [print(f["repo"], f["clase"], f.get("version_lock"), f.get("restriccion")) for f in json.load(open("'$D'/inventario_livewire_final.json"))]'; } 2>&1 | tee -a "$V"
```
(Antes de volver a correr el inventario, repite el fetch del paso 2 de la Tarea 8 para todos los repos.)

Salida esperada:
- Los repos `personal/*` publicados quedan `APP_OK` o `LIB_OK`.
- Los `muni/*` siguen apareciendo como `APP_A_PARCHEAR` o `LIB_A_ELEVAR` en la ref de origin. Es correcto: su commit es local en `fix/livewire-pksa-xhv3` y no se publica.
- Si un PR quedó sin mergear, el repo sigue marcado `APP_A_PARCHEAR` y se reporta la URL del PR.

**Criterios de aceptación:**
- Cada repo afectado está en uno de estos estados: PUBLICADO, PR abierto, commit local (muni), FALLIDO u OMITIDO, y cada uno con su evidencia.
- Ningún commit toca archivos distintos de `composer.json` o `composer.lock`.

---

## Tarea 10: Seguimiento verídico dentro del repo y cierre

**Archivos:** crear `.superpowers/minimax/cierre-gaps-daemons/seguimiento.md`; editar al principio `/home/cesar/.gemini/antigravity-cli/brain/97537173-c335-4b24-80ff-4a96fdd285d5/ecosistema_mejoras_seguimiento.md`.

**`seguimiento.md`** debe tener:
- Una tabla con columnas `Brecha | Estado | Evidencia (sección de verificacion.txt)`, con las filas A, B, C (una subfila por repo según el resultado de la Tarea 9), D y E.
- Los estados posibles son solo `HECHO`, `PENDIENTE (usuario)`, `FALLIDO` u `OMITIDO`. No pongas porcentajes.
- Los pendientes del usuario que correspondan:
  - linger;
  - probar `/status` en Telegram;
  - PRs por mergear;
  - publicar los commits locales muni;
  - si las librerías se consumen por tag: crear una nueva etiqueta (esta sesión no crea tags);
  - versión en `origin/main` (`version_prod`), si sigue siendo vulnerable;
  - local `develop` de `hefesto-scaffold` desactualizado (no se tocó);
  - working trees con `composer.lock` sin commit, según `working_tree_composer`;
  - fallos de la línea base de pytest.

**Banner en el documento de Gemini.** Antepón exactamente estas líneas, sin cambiar el resto del archivo:
```
> **OBSOLETO (2026-10-27):** este documento afirmaba "100% implementado y verificado"; la inspección directa lo refutó.
> Estado real y evidencia: /home/cesar/Dev/ai-core/.superpowers/minimax/cierre-gaps-daemons/seguimiento.md

```
Si el archivo no es escribible, no fuerces permisos: anótalo en `seguimiento.md`.

**Cierre en ai-core:**
```bash
{ echo "== Tarea 10 $(date -Is) =="; .venv/bin/python -m pytest -q 2>&1 | tail -n 3; git status --short; } 2>&1 | tee -a "$V"
git add .superpowers/minimax/cierre-gaps-daemons/
git commit -m "docs: seguimiento verídico y evidencias del cierre de brechas"
git checkout main && git merge --ff-only plan/cierre-gaps-daemons
git log --oneline -8 | cat
```
Antes del commit, comprueba con `git diff --cached --name-only` que no se agregan `daemons.env`, `*.json` de credenciales ni `.env`. ai-core **no se publica** (no está bajo `personal/`).

**Criterios de aceptación:**
- `main` contiene los commits de las Tareas 1–10.
- La suite tiene los mismos fallos de la línea base y ninguno nuevo.
- `seguimiento.md` existe y no afirma nada que no tenga evidencia en `verificacion.txt`.

---

## Fuera de alcance

- Sin efectos de red en los tests: ni red, ni subprocess, ni SMTP reales. No se modifica `tests/conftest.py`.
- `daemons.env`, `smtp.env`, `~/.config/ai-core/*.env`, los JSON de cuenta de servicio y `~/.config/composer/auth.json`: no se leen, no se imprimen, no se versionan.
- `muni/seguridad-graneros-mfa`: no se ejecuta en él ni `git fetch` ni ningún otro comando.
- El working tree y la rama actual de `personal/hefesto-portal`, y la rama local `develop` de `hefesto-scaffold`: solo se usan worktrees hermanos.
- Push, tags o PRs en repos `muni/*`. Crear tags o releases en librerías personales. Desplegar a producción o hacer merge a `main`/`master` en los repos Laravel.
- `patch_fleet.py --modo lock`/`auto` y cualquier edición a mano de un `composer.lock`.
- Correr las suites PHP o `composer install` de los repos Laravel. Cambios de UI o de código Laravel fuera de la restricción o del lock de Livewire.
- Rediseñar `ops_automator.py`, `muni_ops_watcher.py`, `cve_watcher.py`, `open_source_hunter.py` o los handlers de `telegram_listener.py`. Tocar `run_telegram_listener.sh`.
- Crear unidades systemd de sistema, usar `sudo`, o matar procesos que esta sesión no lanzó.
- Arreglar los fallos de pytest o de ruff que ya existían en la línea base (por ejemplo, las líneas largas de `formateador_daemons.py`).
- Emitir documentos tributarios. Prospectar a la Municipalidad de Graneros.

PLAN_LISTO
