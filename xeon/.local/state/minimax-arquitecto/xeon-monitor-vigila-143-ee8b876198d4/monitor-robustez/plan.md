# Plan: robustez y alertas completas del monitor (`monitor-robustez`)

Objetivo (César, 21-nov: «corrige todo, completa todas las funcionalidades y despliega»): cerrar los huecos que
encontró la autoauditoría del arquitecto sobre el monitor ya desplegado.

## Diagnóstico

Medido el 2026-11-21 sobre el despliegue vivo (`xeon-monitor-web-1`, `xeon-monitor-smart-1`, HEAD 5def02c):

1. **Arranque tras reinicio.** Tras el reinicio del Xeon del 20-nov, `web` registró 13 veces
   `ERROR: could not bind on any address out of [('100.88.136.51', 8095)]` entre 09:19:03 y 09:22:41 (UTC): Docker
   arranca antes de que `tailscale0` tenga IP, uvicorn muere y `restart: unless-stopped` lo relanza en bucle
   (~4 min caído, logs ruidosos). Código: `app/main.py:373-377` (`_validate_bind_ip()` y `uvicorn.run` directo).
2. **Falla silenciosa de sensores.** `app/main.py:245-276` (`_collect_fast`): si `psutil.sensors_temperatures()`
   deja de devolver `coretemp` (módulo descargado, hwmon renumerado), `temps = []`, `max_temp = None`,
   `AlertState.evaluate(None)` devuelve `None` (`app/alerts.py:58`) y nadie se entera: el monitor térmico queda
   ciego sin avisar.
3. **Discos sin alerta.** SMART se muestra (`/shared/smart.json`) pero ni `health == "FAILED"` ni una temperatura
   alta del NVMe (WD SN570: `high = 79.8 °C`, `crit = 84.8 °C` según `sensors`) generan aviso a Telegram.
4. **Sin aviso de normalización.** Tras una alerta de temperatura no se avisa cuando vuelve a niveles seguros.
5. **Fallo de envío invisible.** `_send_alert` (`app/main.py:240`) ignora el `False` de `send_telegram`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres vigilantes pequeños con estado (clases simples) y un
  bucle de espera; no hay variantes intercambiables ni acoplamiento que justifique un patrón.

## Tarea 1: vigilantes de salud en `app/alerts.py`

Archivos: `app/alerts.py`, `tests/test_robustez.py` (solo los tests de esta tarea; la tarea 2 agrega los suyos al
mismo archivo).

Contratos (agregar, sin romper los existentes):
- `AlertState.recovered(self, max_temp: float | None) -> bool` — `True` UNA sola vez cuando hubo un envío previo
  (`last_level` no es `None` y no se ha notificado la recuperación desde ese envío) y `max_temp < warn - 3`
  (histéresis 3 °C). `None` → `False`. Un nuevo envío de `evaluate` rearma la recuperación.
- `build_recovery_message(temp: float, where: str) -> str` — primera línea exacta
  `✅ NORMALIZADO Xeon: {temp:.1f} °C en {where}`.
- `class SensorWatch:` `__init__(self, timeout: float = 120.0)`; atributo `ok: bool` (inicia `True`);
  `update(self, has_temps: bool, now: float) -> str | None` — guarda el último instante con lecturas (el primer
  `update` inicializa ese instante a `now` aunque no haya lecturas); si `has_temps` es falso y pasaron
  `>= timeout` desde la última lectura y `ok` es `True` → `ok = False` y devuelve `"lost"`; si `has_temps` es
  verdadero y `ok` es `False` → `ok = True` y devuelve `"back"`; si no, `None`.
- `class DiskWatch:` `__init__(self, temp_crit: float = 70.0, cooldown: float = 300.0)`;
  `evaluate(self, disks: list[dict], now: float) -> list[tuple[str, str]]` — por disco (clave `device`):
  `("disk_failed", msg)` si `health == "FAILED"`; si no, `("disk_hot", msg)` si `temp` no es `None` y
  `temp >= temp_crit`. Cooldown independiente por `(device, tipo)`. `msg` en español, primera línea
  `💽 DISCO {device} ({model}): SMART FAILED` o `💽 DISCO {device} ({model}): {temp} °C (umbral {temp_crit:g} °C)`.
  Atributo `last: list[dict]` con los últimos avisos `{"device","kind","ts"}` (máx. 10).
  Robustez (la entrada viene de un archivo compartido): si `disks` no es lista → `[]`; ignorar elementos que no
  sean `dict`; `temp` no numérico (o `bool`) se trata como `None`; `device` y `model` pasan por `_limpio()` y se
  recortan a 80 caracteres; `model` ausente/`None` → `?`; elemento sin `device` se ignora.

Test (escribir primero; `tests/test_robustez.py`):
```python
import os
import time

os.environ["XM_DISABLE_COLLECTOR"] = "1"
os.environ.setdefault("TAILSCALE_BIND_IP", "100.88.136.51")

from app.alerts import AlertState, DiskWatch, SensorWatch, build_recovery_message  # noqa: E402


class Clock:
    def __init__(self):
        self.t = 1000.0

    def __call__(self):
        return self.t


def test_recuperacion_una_vez_con_histeresis():
    a = AlertState(78, 85, 300, clock=Clock())
    assert a.evaluate(80) == "warn"
    assert a.recovered(None) is False
    assert a.recovered(76) is False
    assert a.recovered(74.9) is True
    assert a.recovered(70) is False


def test_sin_alerta_previa_no_hay_recuperacion():
    assert AlertState(78, 85, 300, clock=Clock()).recovered(50) is False


def test_nuevo_envio_rearma_recuperacion():
    c = Clock()
    a = AlertState(78, 85, 300, clock=c)
    assert a.evaluate(86) == "crit"
    assert a.recovered(60) is True
    c.t += 301
    assert a.evaluate(80) == "warn"
    assert a.recovered(60) is True


def test_mensaje_recuperacion():
    m = build_recovery_message(74.0, "Package id 0 / Core 3")
    assert m.splitlines()[0] == "✅ NORMALIZADO Xeon: 74.0 °C en Package id 0 / Core 3"


def test_sensor_watch():
    w = SensorWatch(timeout=120)
    assert w.update(True, 0) is None
    assert w.update(False, 60) is None
    assert w.update(False, 121) == "lost" and w.ok is False
    assert w.update(False, 500) is None
    assert w.update(True, 501) == "back" and w.ok is True
    assert w.update(True, 502) is None


def test_sensor_watch_arranca_sin_lecturas():
    w = SensorWatch(timeout=120)
    assert w.update(False, 0) is None
    assert w.update(False, 119) is None
    assert w.update(False, 120) == "lost"


def test_disk_watch():
    w = DiskWatch(temp_crit=70, cooldown=300)
    ok = [{"device": "/dev/nvme0", "model": "WD", "temp": 45, "health": "PASSED"}]
    assert w.evaluate(ok, 0) == []
    hot = [{"device": "/dev/nvme0", "model": "WD", "temp": 72, "health": "PASSED"}]
    r = w.evaluate(hot, 10)
    assert [k for k, _ in r] == ["disk_hot"]
    assert r[0][1].splitlines()[0] == "💽 DISCO /dev/nvme0 (WD): 72 °C (umbral 70 °C)"
    assert w.evaluate(hot, 100) == []
    assert [k for k, _ in w.evaluate(hot, 311)] == ["disk_hot"]
    failed = [{"device": "/dev/nvme0", "model": "WD", "temp": 40, "health": "FAILED"}]
    r = w.evaluate(failed, 312)
    assert [k for k, _ in r] == ["disk_failed"] and "SMART FAILED" in r[0][1]
    assert w.evaluate([{"device": "/dev/sda", "temp": None, "health": "DESCONOCIDO"}], 400) == []
    assert w.last[-1]["device"] == "/dev/nvme0" and w.last[-1]["kind"] == "disk_failed"


def test_disk_watch_entrada_corrupta_y_saneo():
    w = DiskWatch(temp_crit=70, cooldown=300)
    assert w.evaluate("no-lista", 0) == []
    assert w.evaluate([None, 3, {"temp": 90}, {"device": "/dev/x", "temp": "caliente", "health": "PASSED"}], 0) == []
    r = w.evaluate([{"device": "/dev/n\nFALSO", "model": None, "temp": 75, "health": "PASSED"}], 0)
    assert r[0][1].splitlines()[0] == "💽 DISCO /dev/n FALSO (?): 75 °C (umbral 70 °C)"
    assert w.evaluate([{"device": "/dev/b", "temp": True, "health": "PASSED"}], 0) == []
    largo = "/dev/" + "x" * 200
    r = w.evaluate([{"device": largo, "model": "M", "temp": 75, "health": "PASSED"}], 0)
    assert w.last[-1]["device"] == largo[:80]
    for i in range(12):
        w.evaluate([{"device": f"/dev/d{i}", "model": "M", "temp": 75, "health": "PASSED"}], 0)
    assert len(w.last) == 10 and w.last[-1]["device"] == "/dev/d11"
```

Verificación (`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh monitor-robustez 1`, con `--rojo` antes del código):
```
docker run --rm -v "$PWD":/srv -w /srv python:3.11-slim sh -c "pip install -q --root-user-action=ignore -r requirements.txt -r requirements-dev.txt && PYTHONDONTWRITEBYTECODE=1 python -m pytest -q -p no:cacheprovider tests/test_robustez.py"
```
Salida esperada: `8 passed`.

## Tarea 2: integración en `app/main.py`, arranque paciente y aviso en el dashboard

Archivos: `app/main.py`, `app/templates/dashboard.html`, `tests/test_robustez.py` (agregar), `tests/test_main.py`
(solo el doble `_AlertaSimulada`), `.env.example`.

`tests/test_main.py`: (a) agregar a `_AlertaSimulada` el método
```python
    def recovered(self, max_temp):
        return False
```
(b) en `test_hora_de_ultima_alerta_es_epoch_unix`, reemplazar el `monkeypatch` de `main._send_alert` por:
`monkeypatch.setattr(main, "TELEGRAM_BOT_TOKEN", "t")`, `monkeypatch.setattr(main, "TELEGRAM_CHAT_ID", "c")`,
`monkeypatch.setattr(main, "send_telegram", lambda *a, **k: True)` y
`monkeypatch.setattr(main, "_notificar", main._enviar)` (envío síncrono); sus asserts no cambian. (Si ese test
no usa el fixture `monkeypatch`, agregarlo a su firma.) Ningún otro test de ese archivo cambia.

`app/main.py`:
- Config nueva: `DISK_TEMP_CRIT_C = float(os.getenv("DISK_TEMP_CRIT_C", "70"))`,
  `SENSOR_TIMEOUT_SEC = float(os.getenv("SENSOR_TIMEOUT_SEC", "120"))`; agregar `DISK_TEMP_CRIT_C=70` a
  `.env.example` debajo de `TEMP_CRIT_C`.
- Instancias de módulo `_sensor_watch = SensorWatch(SENSOR_TIMEOUT_SEC)` y
  `_disk_watch = DiskWatch(DISK_TEMP_CRIT_C, ALERT_COOLDOWN_SEC)`.
- `_enviar(texto: str) -> None`: si Telegram no está configurado (`not (TELEGRAM_BOT_TOKEN and TELEGRAM_CHAT_ID)`)
  no hace nada; si no, llama a `send_telegram(TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID, texto)` (usar el nombre
  `send_telegram` importado en el módulo `main`, para que sea parcheable): si devuelve `True` fija
  `_last_alert_sent_epoch = time.time()` (la hora de «último envío» solo refleja entregas reales); si devuelve
  `False`, `LOG.warning("envío a Telegram fallido")` (nunca el token ni el texto).
- `_notificar(texto: str) -> None`: lanza `_enviar(texto)` en un hilo daemon. TODO envío (térmico, recuperación,
  sensores, discos) pasa por `_notificar`. `_collect_fast` deja de fijar `_last_alert_sent_epoch` y de crear el hilo
  de `_send_alert`: llama `_send_alert(...)` directamente, y `_send_alert` arma el mensaje y llama a `_notificar`.
- SMART: reemplazar `_read_smart()` por `_read_shared(SMART_FILE, 180)` (frescura, igual que docker/discos); si el
  resultado trae `"error"`, para la UI se usa `{"disks": [], "updated": None, "error": ...}` y NO se evalúa
  `DiskWatch` (datos caducados no generan alertas). Eliminar `_read_smart` si queda sin uso. Normalizar SIEMPRE
  `smart["disks"]` antes del snapshot: si no es lista → `[]`; conservar solo elementos `dict` (el dashboard asume
  lista de objetos).
- En `_collect_fast`, después de la alerta de temperatura:
  - si `_alert_state.recovered(max_temp)` → `_notificar(build_recovery_message(max_temp, where))`;
  - `estado = _sensor_watch.update(max_temp is not None, now)` (NO `bool(temps)`: paquetes con lecturas `None`
    cuentan como ciego): `"lost"` →
    `_notificar("🛑 SIN SENSORES Xeon: no hay lecturas de temperatura de CPU. El monitor térmico está ciego.")`;
    `"back"` → `_notificar("✅ SENSORES Xeon: lecturas de temperatura restablecidas.")`;
  - si SMART está fresco: por cada `(kind, msg)` de `_disk_watch.evaluate(smart.get("disks", []), now)` →
    `_notificar(msg)`.
- El snapshot (`alerts`) agrega `"sensores_ok": _sensor_watch.ok` y `"discos": list(_disk_watch.last)`; también el
  `SNAPSHOT` inicial (`"sensores_ok": True, "discos": []`).
- `_wait_for_bind_ip(ip: str, port: int, timeout: float = 900.0, interval: float = 5.0) -> bool`: en bucle crea un
  socket `AF_INET/SOCK_STREAM`, `setsockopt(SOL_SOCKET, SO_REUSEADDR, 1)`, `bind((ip, port))` y lo cierra →
  `True`. Ante `OSError` con `errno == errno.EADDRNOTAVAIL` (la IP aún no existe): la PRIMERA vez
  `LOG.warning("esperando la IP de Tailscale para escuchar")` (una sola línea en toda la espera), duerme
  `interval` y reintenta hasta `timeout` → `False`. Cualquier otro `OSError` (p. ej. `EADDRINUSE`) → `True` de
  inmediato (que uvicorn reporte el error real; no confundirlo con esperar a Tailscale).
- `serve(run=None, wait=None) -> int`: `_validate_bind_ip()`; `wait = wait or _wait_for_bind_ip`; si
  `wait(TAILSCALE_BIND_IP, PORT)` es `False` → devuelve `1` SIN llamar a `run`; si no, `run = run or uvicorn.run`
  (import dentro de la función) y `run(app, host=TAILSCALE_BIND_IP, port=PORT, log_level="warning")`, devuelve `0`.
- `__main__`: `logging.basicConfig(level=logging.WARNING)` y `raise SystemExit(serve())`.

`app/templates/dashboard.html`: un elemento `<div id="banner-sensores" role="alert" hidden>` ubicado ANTES de la
sección del termómetro, con el texto exacto `Sin lecturas de temperatura: el monitor térmico está ciego.` y un
prefijo textual («⚠ Atención:» o similar; el color no es el único portador). El JS lo muestra
(`hidden = false`) cuando `alerts.sensores_ok === false` y lo oculta en otro caso. Contraste AA en claro y oscuro.

Tests (agregar a `tests/test_robustez.py`):
```python
import logging  # noqa: E402

import psutil  # noqa: E402
import pytest  # noqa: E402
from types import SimpleNamespace as T  # noqa: E402

from app import main  # noqa: E402


@pytest.fixture
def capturar(monkeypatch):
    enviados = []
    monkeypatch.setattr(main, "_notificar", enviados.append)
    monkeypatch.setattr(main, "_read_shared", lambda path, max_age: {"error": "sin datos"})
    return enviados


def _coretemp(temp):
    return {"coretemp": [T(label="Package id 0", current=temp, high=70.0, critical=88.0),
                         T(label="Core 0", current=temp, high=70.0, critical=88.0)]}


def test_wait_for_bind_ip_y_un_solo_aviso(caplog):
    assert main._wait_for_bind_ip("127.0.0.1", 0, timeout=1, interval=0.1) is True
    caplog.set_level(logging.WARNING)
    t = time.monotonic()
    assert main._wait_for_bind_ip("192.0.2.123", 0, timeout=1, interval=0.2) is False
    assert time.monotonic() - t < 3
    avisos = [r for r in caplog.records if "esperando la IP de Tailscale" in r.getMessage()]
    assert len(avisos) == 1


def test_serve_no_arranca_sin_ip():
    llamado = []
    assert main.serve(run=lambda *a, **k: llamado.append(1), wait=lambda ip, port: False) == 1
    assert llamado == []
    assert main.serve(run=lambda *a, **k: llamado.append(k["host"]), wait=lambda ip, port: True) == 0
    assert llamado == [main.TAILSCALE_BIND_IP]


def test_collect_fast_detecta_sensores_perdidos_y_restablecidos(monkeypatch, capturar):
    monkeypatch.setattr(main, "_sensor_watch", SensorWatch(timeout=0))
    monkeypatch.setattr(psutil, "sensors_temperatures", lambda: {})
    main._collect_fast()
    assert any(m.startswith("🛑 SIN SENSORES Xeon") for m in capturar)
    assert main._snapshot_copy()["alerts"]["sensores_ok"] is False
    monkeypatch.setattr(psutil, "sensors_temperatures", lambda: _coretemp(None))
    main._collect_fast()
    assert sum(m.startswith("🛑") for m in capturar) == 1
    monkeypatch.setattr(psutil, "sensors_temperatures", lambda: _coretemp(50.0))
    main._collect_fast()
    assert any(m.startswith("✅ SENSORES Xeon") for m in capturar)
    assert main._snapshot_copy()["alerts"]["sensores_ok"] is True


def test_collect_fast_recuperacion(monkeypatch, capturar):
    a = AlertState(78, 85, 300)
    assert a.evaluate(80) == "warn"
    monkeypatch.setattr(main, "_alert_state", a)
    monkeypatch.setattr(psutil, "sensors_temperatures", lambda: _coretemp(50.0))
    main._collect_fast()
    assert any(m.startswith("✅ NORMALIZADO Xeon: 50.0 °C") for m in capturar)


def test_collect_fast_alerta_disco_solo_con_smart_fresco(monkeypatch, capturar):
    monkeypatch.setattr(main, "_disk_watch", DiskWatch(70, 300))
    monkeypatch.setattr(psutil, "sensors_temperatures", lambda: _coretemp(50.0))
    malo = {"updated": time.time(), "disks": [{"device": "/dev/nvme0", "model": "WD", "temp": 40, "health": "FAILED"}]}
    monkeypatch.setattr(main, "_read_shared", lambda path, max_age: malo if path == main.SMART_FILE else {"error": "sin datos"})
    main._collect_fast()
    assert any(m.startswith("💽 DISCO /dev/nvme0 (WD): SMART FAILED") for m in capturar)
    assert main._snapshot_copy()["alerts"]["discos"][-1]["kind"] == "disk_failed"
    capturar.clear()
    monkeypatch.setattr(main, "_disk_watch", DiskWatch(70, 300))
    monkeypatch.setattr(main, "_read_shared", lambda path, max_age: {**malo, "error": "dato desactualizado"})
    main._collect_fast()
    assert not any(m.startswith("💽") for m in capturar)


def test_enviar_hora_solo_si_entrega_y_aviso_si_falla(monkeypatch, caplog):
    monkeypatch.setattr(main, "TELEGRAM_BOT_TOKEN", "t")
    monkeypatch.setattr(main, "TELEGRAM_CHAT_ID", "c")
    monkeypatch.setattr(main, "_last_alert_sent_epoch", None)
    monkeypatch.setattr(main, "send_telegram", lambda *a, **k: False)
    caplog.set_level(logging.WARNING)
    main._enviar("x")
    assert main._last_alert_sent_epoch is None
    assert [r for r in caplog.records if r.getMessage() == "envío a Telegram fallido"]
    monkeypatch.setattr(main, "send_telegram", lambda *a, **k: True)
    antes = time.time()
    main._enviar("x")
    assert main._last_alert_sent_epoch >= antes


def test_enviar_sin_telegram_no_avisa(monkeypatch, caplog):
    monkeypatch.setattr(main, "TELEGRAM_BOT_TOKEN", None)
    caplog.set_level(logging.WARNING)
    main._enviar("x")
    assert not [r for r in caplog.records if "Telegram" in r.getMessage()]


def test_snapshot_normaliza_smart_corrupto(monkeypatch, capturar):
    monkeypatch.setattr(psutil, "sensors_temperatures", lambda: _coretemp(50.0))
    monkeypatch.setattr(main, "_read_shared", lambda path, max_age: {"updated": time.time(), "disks": "x"} if path == main.SMART_FILE else {"error": "sin datos"})
    main._collect_fast()
    assert main._snapshot_copy()["smart"]["disks"] == []
    monkeypatch.setattr(main, "_read_shared", lambda path, max_age: {"updated": time.time(), "disks": [None, {"device": "/dev/a", "health": "PASSED", "temp": 40}]} if path == main.SMART_FILE else {"error": "sin datos"})
    main._collect_fast()
    assert main._snapshot_copy()["smart"]["disks"] == [{"device": "/dev/a", "health": "PASSED", "temp": 40}]


def test_dashboard_banner_sensores():
    from fastapi.testclient import TestClient

    html = TestClient(main.app).get("/").text
    m = re.search(r'<div[^>]*id="banner-sensores"[^>]*>', html)
    assert m and 'role="alert"' in m.group(0) and "hidden" in m.group(0)
    assert "Sin lecturas de temperatura: el monitor térmico está ciego." in html
    assert "sensores_ok === false" in html
    assert html.index('id="banner-sensores"') < html.index('id="tit-temperaturas"')
```
(agregar `import re` junto a los imports de arriba del archivo). El último assert exige que el banner esté antes
del encabezado `<h2 id="tit-temperaturas">` (sección de temperaturas de CPU, `dashboard.html:172`).

Comportamiento del banner en el navegador (no comprobable con pytest): verificarlo con Playwright contra la app
levantada (o un HTML local alimentado con un snapshot `alerts.sensores_ok=false`): captura con el banner visible y
otra con `sensores_ok=true` sin banner, guardadas en `.superpowers/minimax/monitor-robustez/` y anotadas en
`verificacion.txt`.

Verificación (`verificar.sh monitor-robustez 2`): comando de la tarea 1 sobre `tests` completo. Salida esperada:
`48 passed` (31 casos actuales —27 funciones, una parametrizada ×5— + 8 de la tarea 1 + 9 de esta).

## Tarea 3: redespliegue y prueba viva

Archivos: ninguno (no tocar `.env`; `DISK_TEMP_CRIT_C` usa su valor por defecto 70).

Verificación (cada una con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh monitor-robustez 3 '<cmd>'`).
Los asserts de 2 paquetes y contenedores son a propósito: este despliegue es solo para este Xeon dual-socket.
1. `docker compose up -d --build && sleep 20 && docker compose ps --format '{{.Service}} {{.State}}'` → `smart running`, `web running`.
2. `curl -sf --max-time 5 http://100.88.136.51:8095/api/metrics | python3 -c 'import json,sys;j=json.load(sys.stdin);a=j["alerts"];assert a["sensores_ok"] is True and isinstance(a["discos"],list);assert len(j["cpu_temps"])==2;assert j["docker"].get("containers");assert "error" not in j["smart"],j["smart"];print("salud-ok")'` → `salud-ok`.
3. `docker compose restart web && sleep 10 && curl -sf -o /dev/null -w '%{http_code}' --max-time 5 http://100.88.136.51:8095/` → `200`.
4. `docker compose logs --no-color --since 2m web | python3 -c 'import re,sys;n=len(re.findall(r"(?i)traceback|could not bind|bot[0-9]+:",sys.stdin.read()));print(n);sys.exit(1 if n else 0)'` → `0`.
5. `ss -Hltn | python3 -c 'import sys;l=[x.split()[3] for x in sys.stdin if x.split()[3].endswith(":8095")];print(l);sys.exit(0 if l==["100.88.136.51:8095"] else 1)'` → `['100.88.136.51:8095']`.

## Final

`verificar.sh monitor-robustez final`: suite completa, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Cambiar umbrales de CPU (78/85) o del semáforo (75/85).
- Instalar paquetes del host, Netdata o tocar Tailscale/systemd.
- Enviar alertas reales de prueba (el arquitecto envía una al final).
- Push (repo sin remoto).

PLAN_LISTO
