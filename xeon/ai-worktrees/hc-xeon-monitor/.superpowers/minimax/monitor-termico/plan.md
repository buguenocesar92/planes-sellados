# Plan: monitor térmico y de rendimiento del Xeon (`~/xeon-monitor`)

Objetivo (César): dashboard web móvil en tiempo real (cada 2 s) con temperaturas de CPU por paquete y núcleo,
SMART de discos, CPU/frecuencias/carga/top procesos, RAM/swap/particiones, contenedores Docker y red, accesible
SOLO por Tailscale (`TAILSCALE_BIND_IP:8095`), con alertas a Telegram (aviso ≥ `TEMP_WARN_C`=78, crítica ≥
`TEMP_CRIT_C`=85, cooldown `ALERT_COOLDOWN_SEC`=300) y botón «Probar alerta Telegram».

## Diagnóstico

Hechos medidos en el host (`xeon-x99`, Ubuntu 24.04, kernel 7.0.0-38) el 2026-11-17:

- Ya estamos en el Xeon: el alias `ssh xeon` apunta a un placeholder `100.x.x.x` (no se usa).
- `lm-sensors`, `smartmontools`, `nvme-cli` y `sysstat` ya están instalados (`/usr/bin/sensors`, `/usr/sbin/smartctl`,
  `/usr/sbin/nvme`, `/usr/bin/sar`). Módulos `coretemp` y `nct6775` ya cargados. No hay `sudo` sin contraseña:
  nada de este plan puede requerir `sudo`.
- CPU: 2× Intel Xeon E5-2699 v3 (18 núcleos × 2 hilos por socket, 72 CPUs lógicas). `sensors` muestra DOS bloques
  `coretemp` (`/sys/class/hwmon/hwmon2` y `hwmon3`): `Package id 0` y `Package id 1`, cada uno con `Core 0..4,8..11,
  16..20,24..27` (los números de núcleo se repiten entre paquetes). `crit = +88.0°C` (= TjMax), `high = +70.0°C`.
  En psutil, `sensors_temperatures()["coretemp"]` es UNA lista con ambos paquetes concatenados, cada uno
  encabezado por su entrada `Package id N`.
- Ventiladores: `hwmon1` (`nct6779`) `fan1_input`=2689, `fan2_input`=2636, `fan3..5`=0. `amdgpu` (hwmon4) da
  `EBUSY` al leer fans: el código debe tolerar errores de lectura.
- Discos: `nvme0n1` WD Blue SN570 1TB (`/dev/nvme0`); `sda` es un lector USB de 0 B (SMART fallará: mostrar «sin datos»,
  no romper). Partición `/` ext4 916G (83 % usada), `/boot/efi` vfat.
- Tailscale: `tailscale0` = `100.88.136.51`, MagicDNS `xeon-x99.tail864b6d.ts.net`.
- Docker Compose v5.5.1 (soporta `env_file` con `path`/`required`). 55 contenedores corriendo (muchos de CI):
  las stats por contenedor deben pedirse en paralelo y en un hilo aparte, nunca en la ruta de cada request.
- Netdata: no está instalado (`systemctl is-active netdata` = inactive, sin contenedor). Fuera de alcance instalarlo.
- `~/vigilancia-ia` no existe. El bot de Telegram del Xeon vive en `~/.config/ci-xeon/telegram.env` (lo usa
  `~/.local/bin/avisar-telegram`, variables `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID`). Se reutiliza vía
  `env_file` de compose: el secreto NO se copia a este repo ni se imprime nunca.
- Puertos 8095 y 23750 libres. Imágenes `python:3.11-slim` y `tecnativa/docker-socket-proxy:0.3.0` ya descargadas.

Decisiones de seguridad (obligatorias):
- La app web NO recibe `/var/run/docker.sock`: el socket va solo a `dockerproxy` (tecnativa, `CONTAINERS=1`,
  `POST=0`), publicado en `127.0.0.1:23750`. Montar el socket en un servicio expuesto a la red = root del host.
- La app web corre como `65534:65534`, `cap_drop: [ALL]`, `read_only`, `no-new-privileges`. SMART (que necesita
  `CAP_SYS_ADMIN`/`CAP_SYS_RAWIO`) corre en un servicio aparte `smart`, con `network_mode: none`, que escribe
  `/shared/smart.json` en un volumen que `web` monta en solo lectura.
- `web` usa `network_mode: host` (contadores de red reales del host y bind a la IP de Tailscale) y `pid: host`
  (procesos del host). Uvicorn escucha SOLO en `TAILSCALE_BIND_IP`; jamás `0.0.0.0`.
- Defensa DNS-rebinding: `TrustedHostMiddleware` con `ALLOWED_HOSTS`.
- CSRF del botón de prueba: `POST /api/test-alert` exige la cabecera `X-Requested-With: xeon-monitor` (fuerza
  preflight CORS, que no se habilita) y limita a 1 envío cada 30 s (429).
- Telegram: el token nunca aparece en logs, respuestas ni excepciones (capturar errores y loguear solo el tipo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un servicio pequeño de recolección + presentación con un
  solo origen por métrica; funciones puras de parseo y un estado de alertas bastan. No hay 3 variantes concretas ni
  acoplamiento probado que justifiquen Strategy/Observer.

## Tarea 1: funciones puras de recolección (`app/collect.py`)

Archivos: `app/__init__.py` (vacío), `app/collect.py`, `tests/__init__.py` (vacío), `tests/test_collect.py`,
`requirements.txt`, `requirements-dev.txt`.

`requirements.txt` exacto:
```
fastapi==0.115.6
uvicorn==0.34.0
psutil==6.1.1
```
`requirements-dev.txt` exacto:
```
pytest==8.3.4
httpx==0.28.1
```

Contratos (firmas exactas):
- `level_for(temp: float | None, warn: float = 75.0, crit: float = 85.0) -> str` → `"ok"` si `temp < warn`,
  `"warn"` si `warn <= temp < crit`, `"crit"` si `temp >= crit`, `"na"` si `temp is None`. (Semáforo visual:
  verde < 75, amarillo 75–84, rojo ≥ 85.)
- `parse_coretemp(entries: list, warn: float = 75.0, crit: float = 85.0) -> list[dict]` — recibe la lista de
  `psutil.sensors_temperatures().get("coretemp", [])` (objetos con `.label .current .high .critical`). Cada entrada
  cuyo label empiece por `"Package id"` abre un grupo nuevo. Devuelve por paquete:
  `{"package": str, "temp": float, "tjmax": float|None, "margin": float|None, "level": str, "cores": [{"label": str, "temp": float, "level": str}], "max_core": float|None}`.
  `tjmax` = `.critical` del paquete (o `None`); `margin = round(tjmax - temp, 1)`. Entradas de núcleo antes de
  cualquier paquete se agrupan en un paquete `"Package ?"` con `temp` = máximo de sus núcleos.
- `parse_smart(j: dict) -> dict` — recibe la salida de `smartctl -j -a <dev>`. Devuelve
  `{"device", "model", "temp", "health", "wear_pct", "life_left_pct", "error"}`:
  - `device` = `j["device"]["name"]` (o `None`), `model` = `j.get("model_name")`.
  - `temp` = `j["temperature"]["current"]` o `None`.
  - `health` = `"PASSED"` si `smart_status.passed` es True, `"FAILED"` si es False, `"DESCONOCIDO"` si falta.
  - `wear_pct`: NVMe → `nvme_smart_health_information_log.percentage_used`; ATA → del atributo de
    `ata_smart_attributes.table` con id 177, 231 o 233 (en ese orden de preferencia): para 231/233 el `value`
    normalizado es vida restante → `wear_pct = 100 - value`; para 177 igual (`100 - value`). Si nada, `None`.
  - `life_left_pct` = `100 - wear_pct` (acotado a 0..100) o `None`.
  - `error` = primer `smartctl.messages[].string` cuando `smartctl.exit_status & 0b11` != 0, si no `None`.
- `docker_cpu_pct(stats: dict) -> float` — fórmula estándar de `docker stats`:
  `cpu_delta = cpu_stats.cpu_usage.total_usage - precpu_stats.cpu_usage.total_usage`,
  `sys_delta = cpu_stats.system_cpu_usage - precpu_stats.system_cpu_usage`,
  `online = cpu_stats.online_cpus or len(cpu_stats.cpu_usage.percpu_usage or []) or 1`;
  si `sys_delta > 0 and cpu_delta > 0` → `round(cpu_delta / sys_delta * online * 100, 1)`; si no `0.0`. Claves
  faltantes → `0.0` (nunca excepción).
- `docker_mem(stats: dict) -> tuple[int, int]` — `(usado, limite)` con `usado = memory_stats.usage - stats.inactive_file`
  (si existe `inactive_file`; si no, `- stats.cache`; si no, usage); faltantes → `(0, 0)`.
- `net_rates(prev: dict, cur: dict, dt: float) -> dict` — `prev`/`cur` son `{nic: (bytes_sent, bytes_recv)}`;
  devuelve `{nic: {"up_bps": float, "down_bps": float}}` solo para NICs presentes en ambos, `dt <= 0` → `{}`.
  Contadores que bajan (reinicio) → 0.0 en vez de negativo.
- `is_relevant_nic(name: str) -> bool` — True para `tailscale0` y para interfaces físicas (`en*`, `eth*`, `wl*`);
  False para `lo`, `docker*`, `br-*`, `veth*`, `virbr*`, `tap*`, `vnet*`.

Test completo, escribir primero (`tests/test_collect.py`):
```python
from types import SimpleNamespace as T

from app.collect import (
    docker_cpu_pct, docker_mem, is_relevant_nic, level_for, net_rates, parse_coretemp, parse_smart,
)


def t(label, current, high=70.0, critical=88.0):
    return T(label=label, current=current, high=high, critical=critical)


def test_level_for_semaforo():
    assert level_for(None) == "na"
    assert level_for(74.9) == "ok"
    assert level_for(75.0) == "warn"
    assert level_for(84.9) == "warn"
    assert level_for(85.0) == "crit"


def test_parse_coretemp_dos_paquetes_con_nucleos_repetidos():
    entries = [
        t("Package id 0", 65.0), t("Core 0", 60.0), t("Core 1", 79.0),
        t("Package id 1", 62.0), t("Core 0", 59.0), t("Core 1", 86.0),
    ]
    pk = parse_coretemp(entries)
    assert [p["package"] for p in pk] == ["Package id 0", "Package id 1"]
    assert pk[0]["tjmax"] == 88.0 and pk[0]["margin"] == 23.0
    assert [c["label"] for c in pk[1]["cores"]] == ["Core 0", "Core 1"]
    assert pk[0]["cores"][1]["level"] == "warn"
    assert pk[1]["cores"][1]["level"] == "crit"
    assert pk[1]["max_core"] == 86.0


def test_parse_coretemp_nucleos_sin_paquete_y_sin_tjmax():
    pk = parse_coretemp([t("Core 0", 50.0, critical=None), t("Core 1", 55.0, critical=None)])
    assert pk[0]["package"] == "Package ?"
    assert pk[0]["temp"] == 55.0 and pk[0]["tjmax"] is None and pk[0]["margin"] is None


def test_parse_smart_nvme():
    j = {
        "device": {"name": "/dev/nvme0"}, "model_name": "WD Blue SN570 1TB",
        "smart_status": {"passed": True}, "temperature": {"current": 43},
        "nvme_smart_health_information_log": {"percentage_used": 7},
        "smartctl": {"exit_status": 0},
    }
    r = parse_smart(j)
    assert r == {"device": "/dev/nvme0", "model": "WD Blue SN570 1TB", "temp": 43, "health": "PASSED",
                 "wear_pct": 7, "life_left_pct": 93, "error": None}


def test_parse_smart_ata_atributo_231_y_failed():
    j = {
        "device": {"name": "/dev/sdb"}, "model_name": "SSD X", "smart_status": {"passed": False},
        "temperature": {"current": 38},
        "ata_smart_attributes": {"table": [{"id": 177, "value": 90}, {"id": 231, "value": 95}]},
        "smartctl": {"exit_status": 0},
    }
    r = parse_smart(j)
    assert r["health"] == "FAILED" and r["wear_pct"] == 5 and r["life_left_pct"] == 95


def test_parse_smart_dispositivo_sin_datos():
    j = {"device": {"name": "/dev/sda"}, "smartctl": {"exit_status": 2,
         "messages": [{"string": "Unable to detect device type"}]}}
    r = parse_smart(j)
    assert r["health"] == "DESCONOCIDO" and r["temp"] is None and r["wear_pct"] is None
    assert r["error"] == "Unable to detect device type"


def test_docker_cpu_pct_y_faltantes():
    s = {"cpu_stats": {"cpu_usage": {"total_usage": 2_000}, "system_cpu_usage": 20_000, "online_cpus": 4},
         "precpu_stats": {"cpu_usage": {"total_usage": 1_000}, "system_cpu_usage": 10_000}}
    assert docker_cpu_pct(s) == 40.0
    assert docker_cpu_pct({}) == 0.0


def test_docker_mem_descuenta_inactive_file():
    assert docker_mem({"memory_stats": {"usage": 1000, "limit": 4000, "stats": {"inactive_file": 200}}}) == (800, 4000)
    assert docker_mem({}) == (0, 0)


def test_net_rates():
    r = net_rates({"eno1": (1000, 2000), "x": (0, 0)}, {"eno1": (3000, 6000), "tailscale0": (1, 1)}, 2.0)
    assert r == {"eno1": {"up_bps": 1000.0, "down_bps": 2000.0}}
    assert net_rates({"a": (10, 10)}, {"a": (5, 20)}, 1.0) == {"a": {"up_bps": 0.0, "down_bps": 10.0}}
    assert net_rates({}, {}, 0) == {}


def test_is_relevant_nic():
    assert is_relevant_nic("tailscale0") and is_relevant_nic("eno1") and is_relevant_nic("enp3s0")
    assert not any(is_relevant_nic(n) for n in ["lo", "docker0", "br-abc", "veth1", "virbr0", "tap3", "vnet2"])
```

Verificación (con `verificar.sh`, `--rojo` antes de implementar):
```
docker run --rm -v "$PWD":/srv -w /srv python:3.11-slim sh -c "pip install -q -r requirements.txt -r requirements-dev.txt && python -m pytest -q -p no:cacheprovider tests/test_collect.py"
```
Salida esperada: `10 passed`.

Criterios: todos los tests pasan; ninguna función hace E/S (son puras).

## Tarea 2: estado y mensajes de alerta (`app/alerts.py`)

Archivos: `app/alerts.py`, `tests/test_alerts.py`.

Contratos:
- `class AlertState:` `__init__(self, warn: float, crit: float, cooldown: float, clock=time.monotonic)`;
  `evaluate(self, max_temp: float | None) -> str | None` — devuelve `"crit"` si `max_temp >= crit` y pasó el
  cooldown del nivel crit; si no, `"warn"` si `max_temp >= warn` y pasó el cooldown del nivel warn; si no `None`.
  Cooldowns independientes por nivel; un envío crit también marca warn (no se manda warn inmediatamente después de
  un crit). `None` en `max_temp` → `None`. Al devolver un nivel, registra el instante.
- `build_message(level: str, temp: float, where: str, top_procs: list[dict], top_containers: list[dict], fans: list[dict], warn: float, crit: float) -> str`
  — texto plano en español. Primera línea: `🔥 CRÍTICO Xeon: 86.0 °C en Package id 1 / Core 1` para crit,
  `⚠️ AVISO Xeon: 79.0 °C en ...` para warn, `🧪 PRUEBA Xeon: ...` para `"test"`. Luego umbrales
  (`umbral aviso 78 °C · crítico 85 °C`), `Top procesos:` (máx. 3, `nombre (pid) 123.4 % CPU · 1.2 GB`),
  `Top contenedores:` (máx. 3, `nombre 45.0 % CPU · 512 MB`), `Ventiladores:` (`fan1 2689 RPM`, o `sin lectura`).
  Total ≤ 4000 caracteres (límite de Telegram 4096).
- `send_telegram(token: str | None, chat_id: str | None, text: str, timeout: float = 10.0) -> bool` — con
  `urllib.request` (sin dependencias nuevas), POST form a `https://api.telegram.org/bot<token>/sendMessage`.
  Host fijo (nunca configurable). Sin token o chat → `False` sin red. Cualquier excepción → `False`, y el log
  solo registra `type(e).__name__` (nunca la URL, que contiene el token).

Test completo (`tests/test_alerts.py`):
```python
from app.alerts import AlertState, build_message, send_telegram


class Clock:
    def __init__(self):
        self.t = 1000.0

    def __call__(self):
        return self.t


def test_cooldown_por_nivel():
    c = Clock()
    a = AlertState(78, 85, 300, clock=c)
    assert a.evaluate(None) is None
    assert a.evaluate(70) is None
    assert a.evaluate(79) == "warn"
    assert a.evaluate(80) is None
    assert a.evaluate(86) == "crit"
    c.t += 100
    assert a.evaluate(86) is None
    assert a.evaluate(79) is None
    c.t += 301
    assert a.evaluate(86) == "crit"


def test_crit_silencia_warn_inmediato():
    c = Clock()
    a = AlertState(78, 85, 300, clock=c)
    assert a.evaluate(90) == "crit"
    assert a.evaluate(80) is None
    c.t += 301
    assert a.evaluate(80) == "warn"


def test_build_message():
    m = build_message("crit", 86.0, "Package id 1 / Core 1",
                      [{"name": "php", "pid": 7, "cpu": 350.5, "rss": 1_288_490_188}] * 5,
                      [{"name": "ci-1", "cpu": 45.0, "mem": 536_870_912}],
                      [{"label": "fan1", "rpm": 2689}], 78, 85)
    lineas = m.splitlines()
    assert lineas[0] == "🔥 CRÍTICO Xeon: 86.0 °C en Package id 1 / Core 1"
    assert "umbral aviso 78 °C · crítico 85 °C" in m
    assert m.count("php (7)") == 3
    assert "ci-1 45.0 % CPU" in m and "fan1 2689 RPM" in m
    assert len(m) <= 4000
    assert build_message("warn", 79.0, "x", [], [], [], 78, 85).startswith("⚠️ AVISO Xeon: 79.0 °C en x")
    assert "sin lectura" in build_message("test", 60.0, "x", [], [], [], 78, 85)


def test_send_telegram_sin_credenciales_no_toca_red():
    assert send_telegram(None, "1", "x") is False
    assert send_telegram("tok", "", "x") is False
```

Verificación: igual que la tarea 1 con `tests/test_alerts.py`. Salida esperada: `4 passed`.

## Tarea 3: app FastAPI, servicio SMART y dashboard

Archivos: `app/main.py`, `app/smart.py`, `app/templates/dashboard.html`, `tests/test_main.py`.

`app/smart.py` (servicio `smart`, corre como root sin red): bucle infinito cada `SMART_INTERVAL_SEC` (60):
`smartctl --scan -j` → para cada `devices[].name` corre `smartctl -j -a <name>` (timeout 20 s, `subprocess.run`
con lista de argumentos, nunca `shell=True`), aplica `collect.parse_smart`, y escribe
`{"updated": <epoch>, "disks": [...]}` de forma atómica en `SMART_FILE` (escribir `.tmp` + `os.replace`). Si el
scan no lista un `/dev/nvme*` presente, agregarlo. Errores por disco → entrada con `error`, nunca muere el bucle.

`app/main.py`:
- Config desde entorno: `TAILSCALE_BIND_IP` (obligatoria para arrancar el servidor), `PORT` (8095),
  `TEMP_WARN_C` (78), `TEMP_CRIT_C` (85), `ALERT_COOLDOWN_SEC` (300), `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`,
  `DOCKER_API` (`http://127.0.0.1:23750`), `SMART_FILE` (`/shared/smart.json`), `HOST_ROOT` (`/host/root`),
  `DISK_PATHS` (`/,/boot/efi`: rutas del host; se miden como `HOST_ROOT + ruta`), `ALLOWED_HOSTS`
  (por defecto `"{TAILSCALE_BIND_IP},xeon-x99,xeon-x99.tail864b6d.ts.net,localhost,testserver"`, separado por comas;
  `TrustedHostMiddleware` compara sin puerto).
- `XM_DISABLE_COLLECTOR=1` → no arranca hilos (tests). Sin eso, en `lifespan` arrancan hilos daemon:
  - rápido cada 2 s: temperaturas (`parse_coretemp` sobre `psutil.sensors_temperatures()`), ventiladores
    (`psutil.sensors_fans()`, tolerando excepciones), `cpu_percent(percpu=True)`, `cpu_freq(percpu=True)`
    (actual/mín/máx; marcar `throttling_sospecha=True` si uso total > 80 % y frecuencia media < 70 % de la máxima),
    `getloadavg`, `virtual_memory` (usado, libre, disponible, caché/buffers), `swap_memory`, `disk_usage` de cada
    `DISK_PATHS`, red (`net_io_counters(pernic=True)` filtrada con `is_relevant_nic`, tasas con `net_rates`),
    top 8 procesos por CPU y top 8 por RAM (reutilizar objetos `psutil.Process` entre ciclos en un dict por pid
    para que `cpu_percent` tenga base; ignorar `NoSuchProcess/AccessDenied/ZombieProcess`), y evaluación de alertas
    con `AlertState` sobre el máximo de todos los núcleos y paquetes; si dispara, `build_message` +
    `send_telegram` en otro hilo (nunca bloquear el ciclo).
  - docker cada 10 s: `GET {DOCKER_API}/containers/json` y, en `ThreadPoolExecutor(max_workers=16)`,
    `GET /containers/{id}/stats?stream=false` (timeout 8 s c/u) → `{"name","state","status","cpu","mem","mem_limit"}`
    ordenados por CPU desc. Si el proxy falla: `docker = {"error": "..."}` sin romper el resto.
  - smart: leer `SMART_FILE` en cada ciclo rápido (si no existe → `{"disks": [], "updated": null}`).
  - El snapshot se guarda en una variable protegida por `threading.Lock`; `/api/metrics` y SSE solo leen el último.
- Rutas:
  - `GET /` → `dashboard.html` (`FileResponse` o lectura en arranque), `Content-Security-Policy:
    default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; connect-src 'self'; img-src 'self' data:; frame-ancestors 'none'`,
    `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`.
  - `GET /api/metrics` → JSON del snapshot: `{"ts", "thresholds": {"warn","crit","ui_warn": 75, "ui_crit": 85},
    "cpu_temps": [...], "fans": [...], "cpu": {"total","per_core","freq","load","throttling_sospecha","model"},
    "procs": {"by_cpu","by_mem"}, "mem": {...}, "swap": {...}, "disks_usage": [...], "smart": {...},
    "docker": {...}, "net": {...}, "alerts": {"last_level","last_sent_ts","telegram_configurado": bool}}`.
    Nunca incluye el token ni el chat_id.
  - `GET /api/stream` → `text/event-stream`, un evento `data: <json>\n\n` cada 2 s con el mismo payload.
  - `POST /api/test-alert` → 403 si falta `X-Requested-With: xeon-monitor`; 429 si hubo otra prueba hace < 30 s;
    503 `{"ok": false, "detail": "Telegram no configurado"}` si faltan credenciales; si no, envía
    `build_message("test", ...)` y responde `{"ok": <bool>}`.
- `if __name__ == "__main__":` `uvicorn.run(app, host=TAILSCALE_BIND_IP, port=PORT, log_level="warning")`;
  si `TAILSCALE_BIND_IP` vacío o `0.0.0.0`/`::` → salir con código 2 y mensaje (no exponer a todas las interfaces).

`dashboard.html` (archivo único, JS/CSS inline, sin CDNs, español):
- Móvil primero (columna única < 640 px, grilla en escritorio), modo claro y oscuro por `prefers-color-scheme`,
  `prefers-reduced-motion` respetado, contraste ≥ 4.5:1.
- Termómetro principal: por paquete, temperatura grande + estado en TEXTO («OK», «ALTA», «CRÍTICA») además del
  color (verde/amarillo/rojo: el color nunca es el único portador), margen hasta TjMax («23 °C hasta TjMax 88 °C»),
  y grilla de núcleos con su temperatura y estado.
- Secciones: Discos (temp, SMART, vida restante %, error si hay), CPU (total, barras por núcleo de las 72 CPUs en
  grilla compacta, frecuencia media/mín/máx en MHz, aviso de posible throttling, load 1/5/15), top procesos
  (CPU y RAM), Memoria/Swap/Particiones, Contenedores (tabla con nombre, estado, % CPU, RAM; ordenable no requerido),
  Red (subida/bajada por interfaz con unidades KB/s o MB/s).
- Actualización: `EventSource('/api/stream')`; si falla, polling `fetch('/api/metrics')` cada 2 s. Indicador
  «actualizado hace N s» y «sin conexión» en texto.
- Botón «Probar alerta Telegram» (`<button type="button">`, ≥ 44×44 px, foco visible): `fetch('/api/test-alert',
  {method:'POST', headers:{'X-Requested-With':'xeon-monitor'}})`; resultado en una región `aria-live="polite"`.
- Todo texto que venga de la API (nombres de procesos/contenedores) se inserta con `textContent`, nunca `innerHTML`
  (un nombre de contenedor es dato no confiable).

Test completo (`tests/test_main.py`):
```python
import os

os.environ["XM_DISABLE_COLLECTOR"] = "1"
os.environ["TAILSCALE_BIND_IP"] = "100.88.136.51"
os.environ.pop("TELEGRAM_BOT_TOKEN", None)
os.environ.pop("TELEGRAM_CHAT_ID", None)

from fastapi.testclient import TestClient  # noqa: E402

from app import main  # noqa: E402

client = TestClient(main.app)


def test_dashboard_y_cabeceras():
    r = client.get("/")
    assert r.status_code == 200
    assert "Probar alerta Telegram" in r.text
    assert "frame-ancestors 'none'" in r.headers["content-security-policy"]
    assert r.headers["x-content-type-options"] == "nosniff"


def test_metrics_no_filtra_secretos():
    main.TELEGRAM_BOT_TOKEN = "123:SECRETO"
    try:
        r = client.get("/api/metrics")
        assert r.status_code == 200
        assert "SECRETO" not in r.text
        j = r.json()
        assert j["thresholds"]["warn"] == 78 and j["thresholds"]["crit"] == 85
        assert "alerts" in j
    finally:
        main.TELEGRAM_BOT_TOKEN = None


def test_host_no_permitido_rechazado():
    r = client.get("/api/metrics", headers={"host": "evil.example"})
    assert r.status_code == 400


def test_test_alert_exige_cabecera_y_limita():
    assert client.post("/api/test-alert").status_code == 403
    r = client.post("/api/test-alert", headers={"X-Requested-With": "xeon-monitor"})
    assert r.status_code == 503 and r.json()["ok"] is False
    r2 = client.post("/api/test-alert", headers={"X-Requested-With": "xeon-monitor"})
    assert r2.status_code == 429
```

Verificación: igual que la tarea 1 con `tests/` completo. Salida esperada: `18 passed`.

Criterios: tests verdes; el dashboard no carga recursos externos (`grep -E "https?://" app/templates/dashboard.html`
no devuelve nada); ningún `innerHTML` con datos de la API (`grep -n innerHTML app/templates/dashboard.html`
solo puede aparecer para limpiar contenedores con `''`).

## Tarea 4: contenedores, configuración y despliegue

Archivos: `Dockerfile`, `docker-compose.yml`, `.env.example`, `scripts/generar-env.sh`, `README.md`, y `.env`
(generado por el script, NO versionado: ya está en `.gitignore`).

`Dockerfile` exacto:
```dockerfile
FROM python:3.11-slim
RUN apt-get update && apt-get install -y --no-install-recommends smartmontools \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /srv
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
```

`docker-compose.yml` exacto:
```yaml
name: xeon-monitor

x-common: &common
  build: .
  image: xeon-monitor:local
  restart: unless-stopped
  read_only: true
  security_opt: [no-new-privileges:true]
  logging:
    driver: json-file
    options: { max-size: "5m", max-file: "2" }

services:
  web:
    <<: *common
    command: ["python", "-m", "app.main"]
    network_mode: host
    pid: host
    user: "65534:65534"
    cap_drop: [ALL]
    env_file:
      - path: ${TELEGRAM_ENV_FILE:-/home/cesar/.config/ci-xeon/telegram.env}
        required: false
      - path: ./.env
        required: true
    environment:
      DOCKER_API: http://127.0.0.1:23750
      SMART_FILE: /shared/smart.json
      HOST_ROOT: /host/root
    volumes:
      - /sys:/sys:ro
      - /proc:/host/proc:ro
      - /:/host/root:ro,rslave
      - smart:/shared:ro
    tmpfs: [/tmp]
    depends_on: [dockerproxy, smart]

  smart:
    <<: *common
    command: ["python", "-m", "app.smart"]
    network_mode: none
    cap_drop: [ALL]
    cap_add: [SYS_ADMIN, SYS_RAWIO]
    devices:
      - /dev/nvme0:/dev/nvme0
      - /dev/nvme0n1:/dev/nvme0n1
    environment:
      SMART_FILE: /shared/smart.json
      SMART_INTERVAL_SEC: "60"
    volumes:
      - smart:/shared
    tmpfs: [/tmp]

  dockerproxy:
    image: tecnativa/docker-socket-proxy:0.3.0
    restart: unless-stopped
    environment:
      CONTAINERS: "1"
      POST: "0"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    ports:
      - "127.0.0.1:23750:2375"

volumes:
  smart:
```
Nota: el volumen `smart` debe ser escribible por root en `smart` y legible por 65534 en `web`: `smart.py` escribe
el archivo con permisos `0644`. Si el arranque falla porque `/sys` de solo lectura choca con el sysfs del
contenedor, quitar SOLO la línea `/sys:/sys:ro` (el `/sys` por defecto del contenedor ya expone `class/hwmon`) y
documentarlo en `verificacion.txt`. Si los TELEGRAM_* de `.env` vacíos pisaran a los de `telegram.env`, `.env`
NO debe contener esas claves sin comentar (ver abajo).

`.env.example` exacto (versionado):
```
# IP de tailscale0 del Xeon (scripts/generar-env.sh la detecta). Nunca 0.0.0.0.
TAILSCALE_BIND_IP=
PORT=8095
TEMP_WARN_C=78
TEMP_CRIT_C=85
ALERT_COOLDOWN_SEC=300
DISK_PATHS=/,/boot/efi
# Telegram: por defecto se leen de ~/.config/ci-xeon/telegram.env (TELEGRAM_ENV_FILE).
# Descomentar solo para usar otro bot (este archivo se carga después y manda).
# TELEGRAM_BOT_TOKEN=
# TELEGRAM_CHAT_ID=
```

`scripts/generar-env.sh` (bash, `set -euo pipefail`): obtiene la IP con
`ip -4 -o addr show tailscale0 | awk '{print $4}' | cut -d/ -f1`; si está vacía, sale 1 con mensaje; copia
`.env.example` a `.env` reemplazando `TAILSCALE_BIND_IP=` por la IP detectada; si `.env` ya existe solo actualiza
esa línea; `chmod 600 .env`. Nunca lee ni imprime el archivo de Telegram.

`README.md`: qué es, URL, cómo regenerar `.env`, cómo levantar, arquitectura de seguridad (los 3 servicios y por qué
el socket no entra a `web`), umbrales, y que TjMax del E5-2699 v3 es 88 °C (el crítico de 85 queda 3 °C debajo).

Verificación (cada una con `verificar.sh 4 '<cmd>'`):
1. `bash scripts/generar-env.sh && grep -c '^TAILSCALE_BIND_IP=100\.' .env` → `1`.
2. `docker compose config -q && echo compose-ok` → `compose-ok`.
3. `docker compose up -d --build && sleep 15 && docker compose ps --format '{{.Service}} {{.State}}'` → los tres
   servicios `running`.
4. `ss -ltn | grep ':8095 '` → solo `100.88.136.51:8095` (nunca `0.0.0.0:8095` ni `*:8095`).
5. `curl -s -o /dev/null -w '%{http_code}' --max-time 3 http://127.0.0.1:8095/ || true` → `000`.
6. `sleep 70; curl -s --max-time 5 http://100.88.136.51:8095/api/metrics | python3 -c 'import json,sys;j=json.load(sys.stdin);assert len(j["cpu_temps"])==2,j["cpu_temps"];assert all(p["cores"] for p in j["cpu_temps"]);assert any(d.get("temp") for d in j["smart"]["disks"]),j["smart"];assert isinstance(j["docker"].get("containers"),list) and j["docker"]["containers"],j["docker"];assert j["net"];assert "SECRETO" not in json.dumps(j);print("metrics-ok")'`
   → `metrics-ok`. (El payload de docker es `{"containers": [...]}` o `{"error": "..."}`.)
7. `curl -s --max-time 3 -X POST http://100.88.136.51:8095/api/test-alert -o /dev/null -w '%{http_code}'` → `403`
   (sin cabecera). NO enviar la alerta de prueba real en la verificación; la envía el arquitecto al final.
8. `docker compose logs --no-color | grep -ciE 'bot[0-9]+:|traceback' || true` → `0`.

Criterios: los tres servicios arriba con `restart: unless-stopped`; puerto solo en Tailscale; métricas reales de
2 paquetes, discos y contenedores; ningún secreto en logs ni respuestas.

## Final

`verificar.sh final` con: la suite completa (comando de la tarea 3), `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Instalar paquetes con `apt`/`sudo`, correr `sensors-detect` o cargar módulos (ya están; no hay sudo).
- Instalar Netdata.
- Exponer el puerto fuera de Tailscale, proxy inverso, TLS o autenticación de usuarios (la red privada es el control).
- Copiar el token de Telegram a este repo o imprimirlo.
- Push a ningún remoto (repo local sin remoto).
- Historial persistente de métricas / base de datos.

PLAN_LISTO
