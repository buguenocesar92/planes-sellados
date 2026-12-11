# Plan `ideploy` — despliegue alineado al contrato v2 (hefesto-home-sentinel)

Carril de integración. Worktree `/home/cesar/Dev/worktrees/hhs-ideploy`, rama `feature/ideploy`, base `6a339c7`.
Directorios del carril: `deploy/` y `config/`. Nada más se toca.

## Diagnóstico

El código de los cuatro servicios y el despliegue v1 ya están en `develop`. Este plan implementa el lado de
despliegue de «Contrato v2» (`docs/contracts/contratos.md:114-166`): puntos A (`:118-123`), B (`:125-135`),
D (`:150-154`) y E (`:156-158`), más la corrección del arquitecto a B que se describe abajo.

**A. El compose entrega nombres que los servicios no leen.** Los cuatro `Settings` usan `extra="ignore"`, así
que una clave mal nombrada no falla (por eso las rutas de los `config.py` se citan aquí sin el formato
`archivo:línea`: el freno de secretos de la crítica confunde sus campos con asignaciones): el servicio arranca con su valor por defecto o muere por una requerida.

| Servicio | El compose entrega (`deploy/docker-compose.yml`) | El `Settings` lee |
|---|---|---|
| core | `LIVE_LINK_SECRET` (`:133`), `DATA_DIR` (`:148`), `FRIGATE_URL` (`:144`), `AGENT_URL` (`:146`) | `sentinel_link_secret` requerido y `db_path` (`services/core/src/sentinel_core/config.py`, líneas 36 y 47); los otros dos no existen. core no arranca. |
| bot | `CONFIG_DIR` (`:179`); falta `PWA_HOST` | `pwa_host` requerido (`services/bot/src/sentinel_bot/config.py`, línea 24); no hay `config_dir`. bot no arranca. |
| voice | `CORE_URL` (`:200`) | no existe (`services/voice/src/sentinel_voice/config.py`, líneas 17 a 35). |
| agent | `CORE_URL`, `VOICE_URL`, `GO2RTC_RTSP_URL`, `CONFIG_DIR`, `DATA_DIR` (`:238-242`); volumen `agent_data:/data` (`:246`) | `voice_base_url`, `cameras_file`, `whisper_model_dir=/models` (`services/agent/src/sentinel_agent/config.py`, líneas 29, 38 y 39). El RTSP es una constante (`capture.py:16`). El modelo Whisper quedaría en la capa efímera del contenedor. |

El catálogo de nombres de cada servicio es su `services/<x>/.env.example` (core 37 líneas, bot 19, voice 20,
agent 21). No existe un test que compare el compose contra esos catálogos: por eso el desajuste pasó.

**B. La PWA comparte puerto con la API interna.** El compose publica `127.0.0.1:8080:8080` (`:130`) y
`deploy/tailscale-serve.sh:7` apunta ahí. El contrato v2 mueve la PWA al puerto `8443` (publicado en
`127.0.0.1`) y deja `8080` sin publicar. En este Xeon `127.0.0.1:8080` ya está ocupado por otro proyecto.

**Corrección del arquitecto a B (manda sobre el texto del contrato).** Separar puertos no basta: cualquier
contenedor de la red `sentinel` alcanza `core:8443` directo y puede falsificar `Tailscale-User-Login`. core
aceptará la cabecera solo con `PWA_TRUST_TAILSCALE_HEADER=true` **y** la IP del par dentro de
`PWA_TRUSTED_PEER_IPS` (vacía por defecto). Este carril: entrega las dos variables a core, fija la subred de la
red `sentinel` para que su gateway sea estable y lo documenta. Medido en este Xeon (Docker 29.8.1 con raíz,
contenedor de prueba en una red `10.213.88.0/24`): la conexión que entra por un puerto publicado en
`127.0.0.1` llega con la IP del gateway (`10.213.88.1`); la de otro contenedor de la red llega con la IP de
ese contenedor (`10.213.88.3`). Subred elegida: `10.213.87.0/24` (gateway `10.213.87.1`); no se solapa con
ninguna de las 31 redes docker ni con las rutas del equipo (`docker network inspect`, `ip -4 route`: en `10/8`
solo existen `10.8.0.0/24`, `10.77.0.1`, `10.99.37.0/24`, `10.210.255.240/28`, `10.250.77.0/24` y
`10.252.0.0/24`).

**D. ACL.** `config/mosquitto/acl:27-30` no deja a `agent` publicar `sentinel/agent/status`. core ya lo lee
por `topic read sentinel/#` (`acl:9`).

**E. Cámaras y zonas.** Ya cumplido y cubierto: `config/cameras.yml.example` y `config/frigate.yml.example`
usan cámaras `entrada`/`trasera` y zonas `porton`/`antejardin`/`patio`; lo exigen
`deploy/tests/test_config_contrato.py:110` y `deploy/tests/test_go2rtc_frigate.py:99`. Sin cambios.

**Humo.** No hay ninguna prueba que levante el compose. Hechos del código que la condicionan:
- bot llama a Telegram al arrancar (`services/bot/src/sentinel_bot/__main__.py:37-43`: `async with app`
  inicializa el cliente y consulta la identidad del bot). Con una credencial inerte falla y reinicia en bucle.
- agent carga Whisper al arrancar con `local_files_only=True` (`services/agent/src/sentinel_agent/ml.py:44-49`).
- voice tiene motor `fake` (`services/voice/src/sentinel_voice/main.py:28-29`) y su imagen se construye sin
  torch con `VOICE_EXTRAS=""` (`services/voice/Dockerfile:9-10`).
- core solo crea alertas en modo `armed_away`/`night` (`services/core/src/sentinel_core/alerts.py:22`) y
  arranca en `home` (línea 51 de su `config.py`).
- En esta rama core escucha solo en `8080` (`services/core/src/sentinel_core/main.py:27`): el `8443` lo trae
  el carril de core. Por eso el guion tiene `--sin-pwa`, que omite únicamente esa comprobación.

Todo lo de este plan se prototipó fuera del repo y se ejecutó en este Xeon: la suite queda en `170 passed`,
`deploy/smoke.sh --sin-pwa` termina en `SMOKE OK` (37 s con caché) y limpia todo; `deploy/smoke.sh` completo
falla hoy con «GET /pwa/state respondió 000» y también limpia. Herramientas presentes: `uv`, `docker`
(Compose v5.5.1, admite `!reset` y `!override`), `python3`, `curl`, `shellcheck`, `red-team-fuzzer`,
`universal-pattern-detector`. No se agregan dependencias: `deploy/pyproject.toml` y `deploy/uv.lock` no cambian.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es configuración declarativa (compose, ACL), un guion de
  shell lineal y tests que leen archivos: no hay variantes de comportamiento ni acoplamiento que un patrón
  resuelva, ni tres casos concretos que lo justifiquen.

## Reglas para todas las tareas

- TDD: primero el test (rojo registrado con `--rojo`), luego lo mínimo, luego verde. Comandos desde la raíz
  del worktree, tal cual están escritos.
- Los archivos y parches de este plan se copian **tal cual**: están ejecutados. Cada parche se guarda en un
  archivo temporal fuera del repo y se aplica con `git apply <archivo>`; si no aplica, se hace a mano el mismo
  cambio y el resultado debe ser idéntico. Si un test parece estar mal, no se edita: se deja `bloqueo.md`.
- Tests existentes: no se borra ni se debilita ninguno. Los únicos ajustes son los que este plan nombra, uno
  por uno, y todos cambian un valor que el contrato v2 cambió.
- Commit local por tarea, en español, sin ninguna atribución a IA (nada de `Co-Authored-By`):
  `git add -- <rutas> && git commit --only -m "<mensaje>" -- <rutas>`. Sin push.
- Nunca se escribe una credencial real. `deploy/smoke.sh` se commitea con bit de ejecución (`chmod +x`).
- No se toca `services/`, `web/`, `docs/`, el `README.md` ni la skill del arquitecto.

## Tarea 1 — Entorno del compose alineado a cada servicio, PWA en 8443 y red con subred fija

Archivos: `deploy/tests/test_v2_entorno.py` (nuevo), `deploy/docker-compose.yml`, `deploy/.env.example`,
`deploy/tests/test_compose.py` (tres valores).

Decisiones que el test fija:
- «Ninguna sobra»: toda clave de `environment` está en el `.env.example` del servicio, salvo `TZ` y las que
  el contrato v2 anuncia para core y su carril aún no catalogó (`PWA_TRUST_TAILSCALE_HEADER`,
  `PWA_TRUSTED_PEER_IPS`).
- «Ninguna requerida falta»: requerida es la que el `Settings` declara sin valor por defecto; se lee con
  `ast` del `config.py` del servicio, sin importarlo. Los ajustes con valor por defecto no se repiten en el
  compose: duplicarlos haría que el compose pisara en silencio un defecto que el servicio cambie.
- `PWA_TRUST_TAILSCALE_HEADER` vale `false` si nadie la define; `PWA_TRUSTED_PEER_IPS` y `PWA_ALLOWED_LOGINS`
  no traen valor por defecto (vacías = no se confía en nadie).
- core publica solo `127.0.0.1:8443:8443`; su healthcheck sigue en `8080`.
- La variable de `deploy/.env` pasa a llamarse `SENTINEL_LINK_SECRET`, igual que la del servicio.

### 1.1 Test primero: `deploy/tests/test_v2_entorno.py`

```python
"""Contrato v2, punto A: el `environment` del compose usa los nombres reales de cada servicio.

Por cada servicio propio se comparan las claves de `environment` del compose con las de
`services/<x>/.env.example` (el catálogo que fija el `Settings` del servicio):

- ninguna sobra: una clave que el servicio no conoce se ignora en silencio (`extra="ignore"`) y
  el servicio arranca con su valor por defecto, que es justo el error que este test evita;
- ninguna requerida falta: «requerida» es la que el `Settings` declara sin valor por defecto.

`TZ` es del sistema, no del `Settings`: se admite siempre.
"""

from __future__ import annotations

import ast
import ipaddress
import json
import os
import re
import subprocess
from pathlib import Path
from typing import Any

import pytest

from .conftest import DEPLOY, REPO, load_yaml

COMPOSE = DEPLOY / "docker-compose.yml"
SERVICES = ("core", "bot", "voice", "agent")
SIEMPRE_ADMITIDAS = {"TZ"}

# Claves que el contrato v2 nombra para un servicio. El compose ya las entrega aunque el
# `.env.example` del servicio todavía no las catalogue (su carril las agrega por separado).
ANUNCIADAS_V2: dict[str, set[str]] = {"core": {"PWA_TRUST_TAILSCALE_HEADER", "PWA_TRUSTED_PEER_IPS"}}

# Piso conocido de requeridas (config.py de cada servicio). Si el lector AST dejara de verlas,
# el test de abajo lo delata en vez de aprobar en falso.
REQUERIDAS_CONOCIDAS: dict[str, set[str]] = {
    "core": {"SENTINEL_INTERNAL_TOKEN", "SENTINEL_LINK_SECRET", "PWA_HOST", "MQTT_PASSWORD"},
    "bot": {
        "TELEGRAM_BOT_TOKEN",
        "TELEGRAM_ALLOWED_CHAT_IDS",
        "SENTINEL_INTERNAL_TOKEN",
        "MQTT_PASSWORD",
        "PWA_HOST",
    },
    "voice": {"SENTINEL_INTERNAL_TOKEN", "MQTT_PASSWORD"},
    "agent": {"SENTINEL_INTERNAL_TOKEN", "MQTT_PASSWORD"},
}

# Nombres del contrato v1 que ningún `Settings` lee: no pueden volver al compose.
NOMBRES_VIEJOS: dict[str, set[str]] = {
    "core": {"LIVE_LINK_SECRET", "DATA_DIR", "FRIGATE_URL", "AGENT_URL"},
    "bot": {"CONFIG_DIR"},
    "voice": {"CORE_URL"},
    "agent": {"VOICE_URL", "CORE_URL", "CONFIG_DIR", "DATA_DIR", "GO2RTC_RTSP_URL"},
}


def service_dir(name: str) -> Path:
    return REPO / "services" / name


def example_keys(name: str) -> set[str]:
    keys: set[str] = set()
    for raw in (service_dir(name) / ".env.example").read_text(encoding="utf-8").splitlines():
        line = raw.strip()
        if line and not line.startswith("#") and "=" in line:
            keys.add(line.partition("=")[0].strip())
    return keys


def compose_env(name: str) -> dict[str, Any]:
    env = load_yaml(COMPOSE)["services"][name]["environment"]
    assert isinstance(env, dict), name
    return env


def _is_settings(node: ast.ClassDef, known: set[str]) -> bool:
    bases = {base.id for base in node.bases if isinstance(base, ast.Name)}
    return "BaseSettings" in bases or bool(bases & known)


def _has_default(value: ast.expr | None) -> bool:
    if value is None:
        return False
    if isinstance(value, ast.Constant) and value.value is Ellipsis:
        return False
    if isinstance(value, ast.Call) and isinstance(value.func, ast.Name) and value.func.id == "Field":
        if value.args:
            first = value.args[0]
            return not (isinstance(first, ast.Constant) and first.value is Ellipsis)
        return any(kw.arg in {"default", "default_factory"} for kw in value.keywords)
    return True


def required_keys(name: str) -> set[str]:
    """Campos sin valor por defecto de las clases `BaseSettings` del `config.py` del servicio."""
    (config,) = sorted(service_dir(name).glob("src/*/config.py"))
    tree = ast.parse(config.read_text(encoding="utf-8"))
    settings_classes: set[str] = set()
    required: set[str] = set()
    for node in tree.body:
        if not isinstance(node, ast.ClassDef) or not _is_settings(node, settings_classes):
            continue
        settings_classes.add(node.name)
        for item in node.body:
            if not isinstance(item, ast.AnnAssign) or not isinstance(item.target, ast.Name):
                continue
            if item.target.id == "model_config" or _has_default(item.value):
                continue
            required.add(item.target.id.upper())
    assert settings_classes, f"{config} no declara ninguna clase BaseSettings"
    return required


@pytest.mark.parametrize("name", SERVICES)
def test_el_lector_ve_las_requeridas_conocidas(name: str) -> None:
    assert required_keys(name) >= REQUERIDAS_CONOCIDAS[name]


@pytest.mark.parametrize("name", SERVICES)
def test_toda_requerida_esta_catalogada_en_el_env_example_del_servicio(name: str) -> None:
    assert required_keys(name) <= example_keys(name)


@pytest.mark.parametrize("name", SERVICES)
def test_ninguna_clave_del_compose_sobra(name: str) -> None:
    admitidas = example_keys(name) | SIEMPRE_ADMITIDAS | ANUNCIADAS_V2.get(name, set())
    sobran = set(compose_env(name)) - admitidas
    assert not sobran, f"{name}: el servicio no lee {sorted(sobran)}"


@pytest.mark.parametrize("name", SERVICES)
def test_ninguna_requerida_falta_en_el_compose(name: str) -> None:
    faltan = required_keys(name) - set(compose_env(name))
    assert not faltan, f"{name}: el compose no entrega {sorted(faltan)}"


@pytest.mark.parametrize("name", SERVICES)
def test_lo_anunciado_por_el_contrato_v2_llega_al_servicio(name: str) -> None:
    assert ANUNCIADAS_V2.get(name, set()) <= set(compose_env(name))


@pytest.mark.parametrize("name", SERVICES)
def test_los_nombres_del_contrato_v1_no_vuelven(name: str) -> None:
    assert not NOMBRES_VIEJOS[name] & set(compose_env(name))


def test_nombres_que_fija_el_contrato_v2() -> None:
    core, agent, voice = compose_env("core"), compose_env("agent"), compose_env("voice")
    assert core["SENTINEL_LINK_SECRET"] == "${SENTINEL_LINK_SECRET:?definir SENTINEL_LINK_SECRET en deploy/.env}"
    assert core["DB_PATH"] == "/data/core.sqlite3"
    assert agent["VOICE_BASE_URL"] == "http://voice:8081"
    assert agent["CAMERAS_FILE"] == "/config/cameras.yml"
    assert agent["WHISPER_MODEL_DIR"] == "/models"
    assert {k for k in voice if k.startswith("VOICE_") and k.endswith("_DIR")} == {
        "VOICE_SAMPLES_DIR",
        "VOICE_DATA_DIR",
        "VOICE_MODELS_DIR",
        "VOICE_AUDIO_DIR",
        "VOICE_GO2RTC_AUDIO_DIR",
    }


def test_las_rutas_del_entorno_caen_en_un_volumen_montado() -> None:
    services = load_yaml(COMPOSE)["services"]
    casos = {
        ("core", "DB_PATH"): "/data",
        ("core", "CONFIG_DIR"): "/config",
        ("core", "WEB_DIR"): "/app/web",
        ("agent", "CAMERAS_FILE"): "/config",
        ("agent", "WHISPER_MODEL_DIR"): "/models",
        ("voice", "CONFIG_DIR"): "/config",
        ("voice", "VOICE_AUDIO_DIR"): "/audio",
        ("voice", "VOICE_DATA_DIR"): "/data",
        ("voice", "VOICE_MODELS_DIR"): "/models",
        ("voice", "VOICE_SAMPLES_DIR"): "/secrets/voice_samples",
    }
    for (name, key), mount in casos.items():
        targets = {
            (entry.split(":")[1] if isinstance(entry, str) else entry["target"]) for entry in services[name]["volumes"]
        }
        value = str(services[name]["environment"][key])
        assert mount in targets, (name, mount)
        assert value == mount or value.startswith(mount + "/"), (name, key)


def test_pwa_no_confia_en_la_cabecera_por_defecto() -> None:
    core = compose_env("core")
    assert core["PWA_TRUST_TAILSCALE_HEADER"] == "${PWA_TRUST_TAILSCALE_HEADER:-false}"
    # Sin valor por defecto: una IP de confianza solo existe si alguien la escribe en deploy/.env.
    assert core["PWA_TRUSTED_PEER_IPS"] == "${PWA_TRUSTED_PEER_IPS:-}"
    assert core["PWA_ALLOWED_LOGINS"] == "${PWA_ALLOWED_LOGINS:-}"
    example = (DEPLOY / ".env.example").read_text(encoding="utf-8").splitlines()
    assert "PWA_TRUST_TAILSCALE_HEADER=false" in example
    assert "PWA_TRUSTED_PEER_IPS=" in example
    assert not [ln for ln in example if ln.startswith("PWA_TRUSTED_PEER_IPS=") and ln != "PWA_TRUSTED_PEER_IPS="]


def test_sin_configurar_nada_la_cabecera_queda_apagada(tmp_path: Path) -> None:
    # Con lo mínimo obligatorio y sin las dos variables, lo que recibe core es false y lista vacía.
    obligatorias = sorted(set(re.findall(r"\$\{([A-Z0-9_]+):\?", COMPOSE.read_text(encoding="utf-8"))))
    env_file = tmp_path / "minimo.env"
    env_file.write_text("".join(f"{k}=192.0.2.1\n" for k in obligatorias), encoding="utf-8")
    result = subprocess.run(
        ["docker", "compose", "--env-file", str(env_file), "-f", str(COMPOSE), "config", "--format", "json"],
        cwd=REPO,
        env={"PATH": os.environ["PATH"], "HOME": os.environ.get("HOME", "/nonexistent")},
        capture_output=True,
        text=True,
        timeout=60,
        check=False,
    )
    assert result.returncode == 0, result.stderr
    core = json.loads(result.stdout)["services"]["core"]["environment"]
    assert core["PWA_TRUST_TAILSCALE_HEADER"] == "false"
    assert core["PWA_TRUSTED_PEER_IPS"] == ""
    assert core["PWA_ALLOWED_LOGINS"] == ""


def test_la_red_sentinel_tiene_subred_fija_y_el_gateway_esta_documentado() -> None:
    red = load_yaml(COMPOSE)["networks"]["sentinel"]
    (config,) = red["ipam"]["config"]
    subnet = ipaddress.ip_network(config["subnet"])
    gateway = ipaddress.ip_address(config["gateway"])
    assert subnet.is_private
    assert subnet.prefixlen == 24
    assert gateway == next(subnet.hosts())
    # El operador encuentra la IP a poner en PWA_TRUSTED_PEER_IPS junto a la variable y en el ejemplo.
    comentarios = [ln for ln in COMPOSE.read_text(encoding="utf-8").splitlines() if ln.lstrip().startswith("#")]
    assert any(str(gateway) in ln and "PWA_TRUSTED_PEER_IPS" in ln for ln in comentarios)
    assert str(gateway) in (DEPLOY / ".env.example").read_text(encoding="utf-8")
    # Ni la subred ni el gateway se interpolan: son estables entre despliegues.
    assert "$" not in config["subnet"] + config["gateway"]


def test_core_publica_solo_la_pwa_en_loopback() -> None:
    core = load_yaml(COMPOSE)["services"]["core"]
    assert core["ports"] == ["127.0.0.1:8443:8443"]
    assert "http://127.0.0.1:8080/health" in " ".join(core["healthcheck"]["test"])
```

Rojo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 1 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_v2_entorno.py'
```

Salida esperada: pytest falla (sobran `LIVE_LINK_SECRET`, `CORE_URL`…; falta `PWA_HOST` en bot); `verificar.sh` sale 0.

### 1.2 `deploy/docker-compose.yml`

```diff
--- a/deploy/docker-compose.yml
+++ b/deploy/docker-compose.yml
@@ -10,3 +10,6 @@
 #
-# Únicos puertos publicados: core en 127.0.0.1:8080 y el WebRTC de go2rtc (8555 tcp/udp) en ${TAILSCALE_IP}.
+# Únicos puertos publicados: la PWA de core en 127.0.0.1:8443 (destino de `tailscale serve`) y el WebRTC de
+# go2rtc (8555 tcp/udp) en ${TAILSCALE_IP}. La API interna de core (8080) NO se publica: solo red `sentinel`.
+# Las claves de `environment` de core, bot, voice y agent son las de services/<x>/.env.example (contrato v2 A);
+# lo comprueba deploy/tests/test_v2_entorno.py. Prueba de humo opcional: deploy/smoke.sh.
 # Memoria: la suma de mem_limit es 11 648 MiB (tope del contrato de infraestructura: 12 GiB).
@@ -129,8 +132,18 @@ services:
     ports:
-      - "127.0.0.1:8080:8080"
+      - "127.0.0.1:8443:8443"   # PWA (/, /live/*, /pwa/*). La API interna (8080) no se publica.
     environment:
       SENTINEL_INTERNAL_TOKEN: ${SENTINEL_INTERNAL_TOKEN:?definir SENTINEL_INTERNAL_TOKEN en deploy/.env}
-      LIVE_LINK_SECRET: ${LIVE_LINK_SECRET:?definir LIVE_LINK_SECRET en deploy/.env}
+      SENTINEL_LINK_SECRET: ${SENTINEL_LINK_SECRET:?definir SENTINEL_LINK_SECRET en deploy/.env}
       PWA_HOST: ${PWA_HOST:?definir PWA_HOST en deploy/.env}
-      PWA_ALLOWED_LOGINS: ${PWA_ALLOWED_LOGINS:?definir PWA_ALLOWED_LOGINS en deploy/.env}
+      PWA_ALLOWED_LOGINS: ${PWA_ALLOWED_LOGINS:-}
+      # false (defecto): la PWA solo abre con la sesión de un enlace firmado.
+      # true: además acepta la cabecera Tailscale-User-Login, y solo si la conexión llega desde una IP de
+      # PWA_TRUSTED_PEER_IPS. Sin esa lista la cabecera no vale: cualquier contenedor de la red `sentinel`
+      # alcanza core:8443 directo y podría falsificarla.
+      PWA_TRUST_TAILSCALE_HEADER: ${PWA_TRUST_TAILSCALE_HEADER:-false}
+      # IP del par que core ve cuando la conexión entra por el puerto publicado 127.0.0.1:8443 (lo que usa
+      # `tailscale serve`): el gateway de la red `sentinel`, 10.213.87.1 (subred fija, abajo en `networks`).
+      # Sin valor por defecto a propósito: vacía = no se confía en ningún par. En Docker rootless el par
+      # puede ser otro: comprobarlo antes de activarla.
+      PWA_TRUSTED_PEER_IPS: ${PWA_TRUSTED_PEER_IPS:-}
       ALERT_LABELS: ${ALERT_LABELS:-person,car}
@@ -143,8 +156,6 @@ services:
       GO2RTC_URL: http://go2rtc:1984
-      FRIGATE_URL: http://frigate:5000
       VOICE_URL: http://voice:8081
-      AGENT_URL: http://agent:8082
       CONFIG_DIR: /config
-      DATA_DIR: /data
       WEB_DIR: /app/web
+      DB_PATH: /data/core.sqlite3
       TZ: ${TZ:-America/Santiago}
@@ -175,2 +186,3 @@ services:
       MQTT_PASSWORD: ${MQTT_PASSWORD_BOT:?definir MQTT_PASSWORD_BOT en deploy/.env}
+      PWA_HOST: ${PWA_HOST:?definir PWA_HOST en deploy/.env}
       CORE_URL: http://core:8080
@@ -178,3 +190,2 @@ services:
       FRIGATE_URL: http://frigate:5000
-      CONFIG_DIR: /config
       TZ: ${TZ:-America/Santiago}
@@ -199,3 +210,2 @@ services:
       MQTT_PASSWORD: ${MQTT_PASSWORD_VOICE:?definir MQTT_PASSWORD_VOICE en deploy/.env}
-      CORE_URL: http://core:8080
       GO2RTC_URL: http://go2rtc:1984
@@ -237,7 +247,5 @@ services:
       MQTT_PASSWORD: ${MQTT_PASSWORD_AGENT:?definir MQTT_PASSWORD_AGENT en deploy/.env}
-      CORE_URL: http://core:8080
-      VOICE_URL: http://voice:8081
-      GO2RTC_RTSP_URL: rtsp://go2rtc:8554
-      CONFIG_DIR: /config
-      DATA_DIR: /data
+      VOICE_BASE_URL: http://voice:8081
+      CAMERAS_FILE: /config/cameras.yml
+      WHISPER_MODEL_DIR: /models       # se llena una vez, a mano, con sentinel-agent-fetch-models
       TZ: ${TZ:-America/Santiago}
@@ -245,3 +253,3 @@ services:
       - ../config:/config:ro
-      - agent_data:/data
+      - agent_models:/models
     depends_on:
@@ -260,2 +268,8 @@ networks:
     driver: bridge
+    # Subred fija: su gateway (10.213.87.1) es la IP que se pone en PWA_TRUSTED_PEER_IPS. Si choca con una
+    # red del equipo, cambiar aquí la subred y el gateway juntos, y ese valor en deploy/.env.
+    ipam:
+      config:
+        - subnet: 10.213.87.0/24
+          gateway: 10.213.87.1
 
@@ -269,2 +283,2 @@ volumes:
   voice_models:
-  agent_data:
+  agent_models:
```

### 1.3 `deploy/.env.example`

```diff
--- a/deploy/.env.example
+++ b/deploy/.env.example
@@ -7,2 +7,9 @@ TAILSCALE_IP=100.64.0.1
 PWA_HOST=equipo.ejemplo.ts.net
+# La PWA abre con la sesión de un enlace firmado (los manda el bot). Con `true` acepta además la cabecera
+# Tailscale-User-Login de `tailscale serve`, solo desde las IP de PWA_TRUSTED_PEER_IPS y para los logins de
+# PWA_ALLOWED_LOGINS. Con cualquiera de las dos vacía, la cabecera no abre nada.
+PWA_TRUST_TAILSCALE_HEADER=false
+# IP desde la que core ve llegar a `tailscale serve`: el gateway de la red docker `sentinel` (10.213.87.1 con
+# la subred del compose). Vacía por defecto: no se confía en ningún par.
+PWA_TRUSTED_PEER_IPS=
 # Logins de Tailscale autorizados en la PWA, separados por coma.
@@ -19,3 +26,3 @@ SENTINEL_INTERNAL_TOKEN=changeme
 # Llave HMAC de los enlaces en vivo de un solo uso (32 caracteres o más).
-LIVE_LINK_SECRET=changeme
+SENTINEL_LINK_SECRET=changeme
 
```

### 1.4 Ajuste de `deploy/tests/test_compose.py` (tres valores que el contrato v2 cambió)

- `inert_env` y `test_solo_bot_recibe_el_token_de_telegram`: el nombre `LIVE_LINK_SECRET` pasa a
  `SENTINEL_LINK_SECRET` (punto A). La aserción sigue exigiendo que solo core la reciba.
- `test_puertos_publicados_solo_los_del_contrato`: core publica `8443`, no `8080` (punto B). El conjunto
  sigue siendo exacto: un puerto de más hace fallar el test.

```diff
--- a/deploy/tests/test_compose.py
+++ b/deploy/tests/test_compose.py
@@ -51,3 +51,3 @@ def inert_env() -> dict[str, str]:
     }
-    for name in ("SENTINEL_INTERNAL_TOKEN", "LIVE_LINK_SECRET", "TELEGRAM_BOT_TOKEN"):
+    for name in ("SENTINEL_INTERNAL_TOKEN", "SENTINEL_LINK_SECRET", "TELEGRAM_BOT_TOKEN"):
         env[name] = "inerte-" + "0" * 32
@@ -154,3 +154,3 @@ def test_puertos_publicados_solo_los_del_contrato(resolved: dict[str, Any]) -> N
     assert published == {
-        ("core", "127.0.0.1", "8080", 8080, "tcp"),
+        ("core", "127.0.0.1", "8443", 8443, "tcp"),
         ("go2rtc", TEST_TAILSCALE_IP, "8555", 8555, "tcp"),
@@ -383,3 +383,3 @@ def test_solo_bot_recibe_el_token_de_telegram(services: dict[str, dict[str, Any]
         assert ("TELEGRAM_BOT_TOKEN" in refs) is (name == "bot"), name
-        assert ("LIVE_LINK_SECRET" in refs) is (name == "core"), name
+        assert ("SENTINEL_LINK_SECRET" in refs) is (name == "core"), name
         assert ("SENTINEL_INTERNAL_TOKEN" in refs) is (name in APP_SERVICES), name
```

### 1.5 Verificación

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 1 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 1 'docker compose --env-file deploy/.env.example -f deploy/docker-compose.yml config -q'
```

Salida esperada: `155 passed`, linters limpios, `config -q` sin salida.

Criterios de aceptación: los 30 tests nuevos en verde; ningún otro test cambia; el compose no nombra
`LIVE_LINK_SECRET`, `DATA_DIR`, `AGENT_URL`, `GO2RTC_RTSP_URL` ni `agent_data`.

Commit: `Compose: entorno con los nombres reales de cada servicio y PWA en 8443`.

## Tarea 2 — `tailscale serve` hacia 8443 y ACL de `sentinel/agent/status`

Archivos: `deploy/tailscale-serve.sh`, `config/mosquitto/acl`, `deploy/tests/test_tailscale_serve.py`,
`deploy/tests/test_mosquitto.py`.

### 2.1 Tests primero (ajustes a tests existentes)

- `test_publica_solo_core_en_loopback_y_solo_en_la_tailnet`: el destino pasa a `http://127.0.0.1:8443`
  (punto B). Sigue exigiendo un único destino.
- `test_no_menciona_otros_puertos_del_contrato`: se **agrega** `8080` a los puertos prohibidos (más estricto).
- `test_mosquitto.py`: se **agrega** `sentinel/agent/status` a `PUBLISHERS` (solo `agent`) y a `READERS`
  (solo `core`); los tests paramétricos existentes lo comprueban (punto D).

```diff
--- a/deploy/tests/test_tailscale_serve.py
+++ b/deploy/tests/test_tailscale_serve.py
@@ -44,3 +44,3 @@ def test_publica_solo_core_en_loopback_y_solo_en_la_tailnet(tmp_path: Path) -> N
     cmds = commands(result.stdout)
-    assert "tailscale serve --bg --https=443 http://127.0.0.1:8080" in cmds
+    assert "tailscale serve --bg --https=443 http://127.0.0.1:8443" in cmds
     assert "tailscale serve status" in cmds
@@ -50,3 +50,3 @@ def test_publica_solo_core_en_loopback_y_solo_en_la_tailnet(tmp_path: Path) -> N
     targets = [part for cmd in cmds for part in cmd.split() if "://" in part]
-    assert targets == ["http://127.0.0.1:8080"]
+    assert targets == ["http://127.0.0.1:8443"]
 
@@ -55,3 +55,3 @@ def test_no_menciona_otros_puertos_del_contrato(tmp_path: Path) -> None:
     result, _marker = run_with_fake_tailscale(tmp_path)
-    for port in ("1984", "8554", "8555", "5000", "1883", "8081", "8082"):
+    for port in ("8080", "1984", "8554", "8555", "5000", "1883", "8081", "8082"):
         assert port not in "\n".join(commands(result.stdout))
```

```diff
--- a/deploy/tests/test_mosquitto.py
+++ b/deploy/tests/test_mosquitto.py
@@ -22,2 +22,3 @@ PUBLISHERS: dict[str, str] = {
     "sentinel/agent/transcript": "agent",
+    "sentinel/agent/status": "agent",
     "casa/relay/luz_patio/set": "core",
@@ -35,2 +36,3 @@ READERS: dict[str, set[str]] = {
     "sentinel/agent/transcript": {"core", "bot"},
+    "sentinel/agent/status": {"core"},
     "casa/relay/luz_patio/set": {"relays"},
```

Rojo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 2 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_tailscale_serve.py tests/test_mosquitto.py'
```

Salida esperada: pytest falla (4 tests); `verificar.sh` sale 0.

### 2.2 `deploy/tailscale-serve.sh`

```diff
--- a/deploy/tailscale-serve.sh
+++ b/deploy/tailscale-serve.sh
@@ -2,7 +2,8 @@
 # Imprime (NO ejecuta) los comandos para publicar la PWA de core solo dentro de la tailnet.
-# core escucha en 127.0.0.1:8080; `tailscale serve` le pone HTTPS de la tailnet y agrega la
-# cabecera Tailscale-User-Login. Nunca usar `tailscale funnel`: eso publica a internet.
+# La PWA de core escucha en 127.0.0.1:8443 (la API interna, 8080, no se publica); `tailscale serve`
+# le pone HTTPS de la tailnet y agrega la cabecera Tailscale-User-Login, que core solo considera si
+# PWA_TRUST_TAILSCALE_HEADER=true. Nunca usar `tailscale funnel`: eso publica a internet.
 set -euo pipefail
 
-target="http://127.0.0.1:8080"
+target="http://127.0.0.1:8443"
 
@@ -11,3 +12,3 @@ cat <<TXT
 
-# 1. Publicar core por HTTPS (puerto 443) solo en la tailnet, en segundo plano:
+# 1. Publicar la PWA de core por HTTPS (puerto 443) solo en la tailnet, en segundo plano:
 tailscale serve --bg --https=443 ${target}
```

### 2.3 `config/mosquitto/acl`

```diff
--- a/config/mosquitto/acl
+++ b/config/mosquitto/acl
@@ -30,2 +30,3 @@ topic read sentinel/audio/floor
 topic write sentinel/agent/transcript
+topic write sentinel/agent/status
 
```

### 2.4 Verificación

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 2 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests && shellcheck mqtt-passwd.sh tailscale-serve.sh'
```

Salida esperada: `157 passed`, linters y shellcheck limpios.

Criterios de aceptación: el guion solo imprime, con destino único `http://127.0.0.1:8443`; `agent` es el
único que publica `sentinel/agent/status` y `core` el único que lo lee; ninguna otra regla de la ACL cambia.

Commit: `Tailscale serve apunta a la PWA en 8443 y la ACL deja a agent publicar su estado`.

## Tarea 3 — Prueba de humo de integración (`deploy/smoke.sh`)

Archivos nuevos: `deploy/tests/test_v2_smoke.py`, `deploy/docker-compose.smoke.yml`, `deploy/smoke.sh`.

Decisiones (documentadas también en la cabecera del guion):
- Proyecto compose `hhs-smoke`: contenedores, red `hhs-smoke_sentinel` (subred `10.213.88.0/24`, distinta de
  la del despliegue para poder convivir), volúmenes e imágenes propios. `trap` con `down -v` siempre. Si ya
  hay contenedores de ese proyecto, sale 3 sin tocar nada.
- Usa el compose real más una superposición mínima. La configuración sale de `config/*.example`; el `.env` y
  el passwd son efímeros (`mktemp -d`); nunca se leen ni escriben `deploy/.env`, `deploy/mosquitto/` ni
  `config/*.yml`. La ACL y el `mosquitto.conf` son los versionados: quedan probados contra el broker real.
- Cámara simulada: se usa `config/go2rtc.yaml.example` sin cambios y las variables `CAM_*_RTSP_URL` llevan una
  fuente `exec:ffmpeg` con `testsrc` y un tono (go2rtc trae ffmpeg). Sin cámara real.
- **bot: no se levanta.** Se construye su imagen y se comprueba que su `Settings` carga con el entorno del
  compose. Levantarlo haría una llamada real a Telegram con una credencial inerte (falla cerrado y reinicia en
  bucle). El paso MQTT se comprueba suscribiéndose con el usuario `bot`, que es lo que el bot consumiría.
- **agent: no se levanta** (exige el modelo Whisper). Se construye y se valida su `Settings` y que lee
  `cameras.yml`. **Frigate no se levanta**: el evento se publica a mano con su usuario MQTT.
- voice corre con `VOICE_ENGINE=fake` e imagen sin torch.
- docker corre con el entorno limpio (`env -i`): ninguna variable del shell de quien ejecuta llega al compose.
- Las claves MQTT del humo viajan por argumento a `mosquitto_pub`/`mosquitto_sub` dentro del contenedor del
  broker: son aleatorias, de una sola corrida, y mueren con el `down -v`.
- `--sin-pwa` omite solo la comprobación del 401 en el puerto 8443 y lo dice en la salida. Existe porque el
  8443 lo implementa el carril de core; tras la integración se corre sin la opción.
- `SMOKE_PWA_PORT` (defecto `8443`) permite otro puerto de loopback si el 8443 está ocupado.

Comprobaciones del guion, en orden: construcción de las cuatro imágenes; `Settings` de bot y agent; `up
--wait` de mosquitto, go2rtc, core y voice; `/health` y `/ready` de core desde otro contenedor por
`core:8080`; core publica exactamente `8443 -> 127.0.0.1` y no el 8080; 401 en `/pwa/state` sin sesión; go2rtc
entrega video de la cámara simulada; `agent` publica `sentinel/agent/status` y `core` lo recibe; modo `night`
por `PUT /api/mode` con Bearer; `frigate/events` falso produce `sentinel/alerts/new` con el `event_id`, la
cámara y la zona esperados.

### 3.1 Test primero: `deploy/tests/test_v2_smoke.py`

Sin contenedores: `docker compose config` y un `docker` falso que registra cada llamada.

```python
"""deploy/smoke.sh y su superposición: aislados en el proyecto `hhs-smoke` y siempre limpian.

Ningún test levanta contenedores: se usa `docker compose config` (solo interpola) y un `docker`
falso que registra cada llamada del guion.
"""

from __future__ import annotations

import ipaddress
import json
import os
import subprocess
from pathlib import Path
from typing import Any

import pytest

from .conftest import DEPLOY, REPO, load_yaml

SMOKE = DEPLOY / "smoke.sh"
OVERLAY = DEPLOY / "docker-compose.smoke.yml"
COMPOSE = DEPLOY / "docker-compose.yml"
PROJECT = "hhs-smoke"


def example_env(extra: dict[str, str]) -> str:
    return (DEPLOY / ".env.example").read_text(encoding="utf-8") + "".join(f"{k}={v}\n" for k, v in extra.items())


@pytest.fixture(scope="module")
def merged(tmp_path_factory: pytest.TempPathFactory) -> dict[str, Any]:
    tmp = tmp_path_factory.mktemp("smoke")
    env_file = tmp / "smoke.env"
    env_file.write_text(example_env({"SMOKE_DIR": str(tmp / "efimero")}), encoding="utf-8")
    cmd = ["docker", "compose", "-p", PROJECT, "--env-file", str(env_file)]
    cmd += ["-f", str(COMPOSE), "-f", str(OVERLAY), "config", "--format", "json"]
    env = {"PATH": os.environ["PATH"], "HOME": os.environ.get("HOME", "/nonexistent")}
    result = subprocess.run(cmd, cwd=REPO, env=env, capture_output=True, text=True, timeout=60, check=False)
    assert result.returncode == 0, result.stderr
    data: dict[str, Any] = json.loads(result.stdout)
    data["_efimero"] = str(tmp / "efimero")
    return data


def test_la_superposicion_exige_smoke_dir(tmp_path: Path) -> None:
    env_file = tmp_path / "sin.env"
    env_file.write_text(example_env({}), encoding="utf-8")
    cmd = ["docker", "compose", "-p", PROJECT, "--env-file", str(env_file)]
    cmd += ["-f", str(COMPOSE), "-f", str(OVERLAY), "config", "-q"]
    env = {"PATH": os.environ["PATH"], "HOME": os.environ.get("HOME", "/nonexistent")}
    result = subprocess.run(cmd, cwd=REPO, env=env, capture_output=True, text=True, timeout=60, check=False)
    assert result.returncode != 0
    assert "SMOKE_DIR" in result.stderr


def test_proyecto_y_red_propios(merged: dict[str, Any]) -> None:
    assert merged["name"] == PROJECT
    assert merged["networks"]["sentinel"]["name"] == "hhs-smoke_sentinel"
    for name, service in merged["services"].items():
        assert "container_name" not in service, name
    for volume in merged["volumes"].values():
        assert volume["name"].startswith("hhs-smoke_"), volume


def test_la_subred_del_humo_no_se_solapa_con_la_del_despliegue(merged: dict[str, Any]) -> None:
    real = load_yaml(COMPOSE)["networks"]["sentinel"]["ipam"]["config"]
    humo = merged["networks"]["sentinel"]["ipam"]["config"]
    assert len(real) == 1
    assert len(humo) == 1
    assert not ipaddress.ip_network(real[0]["subnet"]).overlaps(ipaddress.ip_network(humo[0]["subnet"]))


def test_solo_publica_la_pwa_en_loopback(merged: dict[str, Any]) -> None:
    published = {
        (name, port["host_ip"], str(port["published"]), port["target"])
        for name, service in merged["services"].items()
        for port in service.get("ports", [])
    }
    assert published == {("core", "127.0.0.1", "8443", 8443)}


def test_no_monta_nada_real_del_despliegue(merged: dict[str, Any]) -> None:
    efimero = merged["_efimero"]
    del_repo = {
        str(REPO / "config" / "mosquitto" / "mosquitto.conf"),
        str(REPO / "config" / "mosquitto" / "acl"),
        str(REPO / "web"),
    }
    for name in ("mosquitto", "go2rtc", "core", "bot", "voice", "agent"):
        for mount in merged["services"][name].get("volumes", []):
            if mount["type"] == "bind":
                assert mount["source"].startswith(efimero + "/") or mount["source"] in del_repo, (name, mount["source"])
                assert mount.get("read_only") is True, (name, mount["source"])


def test_voz_con_motor_falso_y_sin_torch(merged: dict[str, Any]) -> None:
    voice = merged["services"]["voice"]
    assert voice["environment"]["VOICE_ENGINE"] == "fake"
    assert voice["build"]["args"] == {"VOICE_EXTRAS": ""}


# --- el guion, con un docker falso -----------------------------------------------------------


def fake_docker(tmp_path: Path, *, build_falla: bool = True, hay_corrida: bool = False) -> tuple[Path, Path, Path]:
    log = tmp_path / "llamadas.log"
    entorno = tmp_path / "entorno.log"
    bin_dir = tmp_path / "bin"
    bin_dir.mkdir()
    lines = [
        "#!/bin/sh",
        f"printf '%s\\n' \"$*\" >> '{log}'",
        f"env >> '{entorno}'",
        'case "$*" in',
        f'  "ps -aq"*) {"echo abc123" if hay_corrida else ":"} ;;',
        f'  *" build "*) exit {1 if build_falla else 0} ;;',
        "esac",
        "exit 0",
    ]
    script = bin_dir / "docker"
    script.write_text("\n".join(lines) + "\n", encoding="utf-8")
    script.chmod(0o755)
    return bin_dir, log, entorno


def run_smoke(tmp_path: Path, bin_dir: Path, *args: str) -> subprocess.CompletedProcess[str]:
    work = tmp_path / "tmp"
    work.mkdir()
    env = {
        "PATH": f"{bin_dir}:{os.environ['PATH']}",
        "HOME": str(tmp_path),
        "TMPDIR": str(work),
        "TELEGRAM_BOT_TOKEN": "canario-del-shell",
        "SENTINEL_INTERNAL_TOKEN": "canario-del-shell",
    }
    return subprocess.run([str(SMOKE), *args], env=env, capture_output=True, text=True, timeout=120, check=False)


def calls(log: Path) -> list[str]:
    return log.read_text(encoding="utf-8").splitlines() if log.exists() else []


def test_es_ejecutable_y_pasa_shellcheck() -> None:
    assert os.access(SMOKE, os.X_OK)
    result = subprocess.run(["shellcheck", str(SMOKE)], capture_output=True, text=True, timeout=60, check=False)
    assert result.returncode == 0, result.stdout


def test_argumento_desconocido_no_llama_a_docker(tmp_path: Path) -> None:
    bin_dir, log, _ = fake_docker(tmp_path)
    result = run_smoke(tmp_path, bin_dir, "--otra-cosa")
    assert result.returncode == 2
    assert calls(log) == []


def test_si_ya_hay_una_corrida_no_toca_nada(tmp_path: Path) -> None:
    bin_dir, log, _ = fake_docker(tmp_path, hay_corrida=True)
    result = run_smoke(tmp_path, bin_dir)
    assert result.returncode == 3
    assert calls(log) == [f"ps -aq --filter label=com.docker.compose.project={PROJECT}"]
    assert list((tmp_path / "tmp").iterdir()) == []


def test_si_falla_baja_todo_y_borra_lo_efimero(tmp_path: Path) -> None:
    bin_dir, log, _ = fake_docker(tmp_path, build_falla=True)
    result = run_smoke(tmp_path, bin_dir)
    assert result.returncode == 1
    made = calls(log)
    compose = [c for c in made if c.startswith("compose ")]
    assert compose, made
    assert any(" build core bot voice agent" in c for c in compose)
    assert " down -v --remove-orphans" in compose[-1]
    assert not any(" up " in c for c in compose)
    assert list((tmp_path / "tmp").iterdir()) == []


def test_toda_llamada_a_docker_es_del_proyecto_del_humo(tmp_path: Path) -> None:
    bin_dir, log, _ = fake_docker(tmp_path, build_falla=True)
    run_smoke(tmp_path, bin_dir)
    overlay = f"-f {DEPLOY}/docker-compose.yml -f {DEPLOY}/docker-compose.smoke.yml"
    for call in calls(log):
        if call.startswith("compose "):
            assert call.startswith(f"compose -p {PROJECT} --env-file "), call
            assert overlay in call, call
        else:
            assert call.startswith(("ps -aq --filter label=com.docker.compose.project=", "port ")), call
        for prohibida in (" prune", "network rm", "volume rm", "system ", "rm -f", "kill "):
            assert prohibida not in call, call


def test_el_entorno_del_shell_no_llega_a_docker(tmp_path: Path) -> None:
    bin_dir, _, entorno = fake_docker(tmp_path, build_falla=True)
    run_smoke(tmp_path, bin_dir)
    visto = entorno.read_text(encoding="utf-8")
    assert "canario-del-shell" not in visto
    assert "TELEGRAM_BOT_TOKEN" not in visto


def test_no_escribe_en_el_despliegue_real(tmp_path: Path) -> None:
    def foto() -> dict[str, int]:
        vigilados = [DEPLOY, DEPLOY / "mosquitto", REPO / "config"]
        return {str(p): p.stat().st_mtime_ns for d in vigilados if d.is_dir() for p in [d, *d.iterdir()]}

    antes = foto()
    bin_dir, _, _ = fake_docker(tmp_path, build_falla=True)
    run_smoke(tmp_path, bin_dir)
    assert foto() == antes
```

Rojo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 3 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_v2_smoke.py'
```

Salida esperada: pytest falla (no existen el guion ni la superposición); `verificar.sh` sale 0.

### 3.2 `deploy/docker-compose.smoke.yml`

```yaml
# Superposición SOLO para deploy/smoke.sh (proyecto compose `hhs-smoke`). No es un despliegue.
# Cambia lo mínimo para no tocar nada ajeno: red y volúmenes propios, configuración y passwd
# efímeros en ${SMOKE_DIR}, subred distinta de la del despliegue, sin WebRTC publicado y voz con el
# motor falso (imagen sin torch).
services:
  mosquitto:
    volumes:
      - type: bind
        source: ${SMOKE_DIR:?lo define deploy/smoke.sh}/mosquitto/passwd
        target: /mosquitto/config/passwd
        read_only: true

  go2rtc:
    ports: !reset []
    volumes:
      - ${SMOKE_DIR:?lo define deploy/smoke.sh}/config/go2rtc.yaml:/config/go2rtc.yaml:ro

  core:
    ports: !override
      - "127.0.0.1:${SMOKE_PWA_PORT:-8443}:8443"
    volumes:
      - ${SMOKE_DIR:?lo define deploy/smoke.sh}/config:/config:ro

  bot:
    volumes:
      - ${SMOKE_DIR:?lo define deploy/smoke.sh}/config:/config:ro

  voice:
    build:
      args:
        VOICE_EXTRAS: ""
    environment:
      VOICE_ENGINE: fake
    volumes:
      - ${SMOKE_DIR:?lo define deploy/smoke.sh}/config:/config:ro
      - ${SMOKE_DIR:?lo define deploy/smoke.sh}/voice_samples:/secrets/voice_samples:ro

  agent:
    volumes:
      - ${SMOKE_DIR:?lo define deploy/smoke.sh}/config:/config:ro

networks:
  sentinel:
    name: hhs-smoke_sentinel
    ipam: !override
      config:
        - subnet: 10.213.88.0/24
          gateway: 10.213.88.1
```

### 3.3 `deploy/smoke.sh` (modo 755)

```bash
#!/usr/bin/env bash
# Prueba de humo de integración (opcional): construye las cuatro imágenes propias y levanta el
# compose real con un .env inerte y una cámara simulada. No usa cámara, Telegram ni modelos.
#
#   deploy/smoke.sh             corrida completa
#   deploy/smoke.sh --sin-pwa   omite solo la comprobación del puerto 8443 de la PWA
#
# Aislamiento: proyecto compose `hhs-smoke` (contenedores, red `hhs-smoke_sentinel`, volúmenes e
# imágenes propios). Al salir, pase lo que pase, baja todo con `down -v`. Nunca toca otros
# contenedores ni redes, ni deploy/.env, ni deploy/mosquitto/, ni config/*.yml reales.
#
# Decisiones:
# - bot y agent se construyen y se valida que su `Settings` carga con el entorno del compose,
#   pero NO se levantan: bot llamaría a Telegram al arrancar (con un token inerte falla cerrado
#   y reinicia en bucle) y agent exige el modelo Whisper en /models.
# - voice corre con VOICE_ENGINE=fake y la imagen sin el extra xtts (sin torch).
# - Frigate no se levanta: el evento `frigate/events` se publica a mano con su usuario MQTT.
# - Los secretos se generan al azar en cada corrida y docker corre con el entorno limpio: nada
#   del shell de quien lo ejecuta llega a la interpolación del compose.
set -euo pipefail

PROJECT="hhs-smoke"
dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
repo="$(dirname "$dir")"
check_pwa=1

case "${1:-}" in
  "") ;;
  --sin-pwa) check_pwa=0 ;;
  *) echo "uso: deploy/smoke.sh [--sin-pwa]" >&2; exit 2 ;;
esac
[ "$#" -le 1 ] || { echo "uso: deploy/smoke.sh [--sin-pwa]" >&2; exit 2; }

pwa_port="${SMOKE_PWA_PORT:-8443}"
case "$pwa_port" in
  *[!0-9]* | "") echo "smoke: SMOKE_PWA_PORT debe ser un número de puerto" >&2; exit 2 ;;
esac

SMOKE_DIR=""

docker_clean() {
  env -i PATH="$PATH" HOME="${HOME:-/nonexistent}" \
    ${DOCKER_HOST:+DOCKER_HOST="$DOCKER_HOST"} \
    ${DOCKER_CONFIG:+DOCKER_CONFIG="$DOCKER_CONFIG"} \
    ${XDG_RUNTIME_DIR:+XDG_RUNTIME_DIR="$XDG_RUNTIME_DIR"} \
    docker "$@"
}

dc() {
  docker_clean compose -p "$PROJECT" --env-file "$SMOKE_DIR/.env" \
    -f "$dir/docker-compose.yml" -f "$dir/docker-compose.smoke.yml" "$@"
}

paso() { printf '\n== %s\n' "$*"; }
falla() { echo "smoke: FALLA: $*" >&2; exit 1; }

limpiar() {
  local status=$?
  trap - EXIT INT TERM
  if [ -n "$SMOKE_DIR" ] && [ -f "$SMOKE_DIR/.env" ]; then
    if [ "$status" -ne 0 ]; then
      paso "registros (la corrida falló con salida $status)"
      dc logs --no-color --tail 60 || true
    fi
    paso "limpieza: down -v del proyecto $PROJECT"
    dc down -v --remove-orphans --rmi local --timeout 10 || true
  fi
  [ -z "$SMOKE_DIR" ] || rm -rf -- "$SMOKE_DIR"
  exit "$status"
}

aleatorio() { head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n'; }

command -v docker >/dev/null || falla "falta docker"
command -v python3 >/dev/null || falla "falta python3"
command -v curl >/dev/null || falla "falta curl"

if [ -n "$(docker_clean ps -aq --filter "label=com.docker.compose.project=$PROJECT")" ]; then
  echo "smoke: ya hay contenedores del proyecto $PROJECT (¿otra corrida?). No se toca nada." >&2
  exit 3
fi

SMOKE_DIR="$(mktemp -d "${TMPDIR:-/tmp}/hhs-smoke.XXXXXXXX")"
trap limpiar EXIT
trap 'exit 130' INT TERM

paso "configuración efímera en $SMOKE_DIR"
chmod 755 "$SMOKE_DIR"
mkdir -p "$SMOKE_DIR/config" "$SMOKE_DIR/voice_samples"
for name in cameras.yml relays.yml phrases.yml go2rtc.yaml; do
  cp "$repo/config/$name.example" "$SMOKE_DIR/config/$name"
done
chmod -R a+rX "$SMOKE_DIR/config" "$SMOKE_DIR/voice_samples"

# Cámara simulada: go2rtc lanza ffmpeg con una fuente de prueba (video + tono), sin cámara real.
camara='exec:ffmpeg -hide_banner -loglevel error -re -f lavfi -i testsrc=size=320x240:rate=5 -f lavfi -i sine=frequency=440:sample_rate=8000 -c:v libx264 -preset ultrafast -tune zerolatency -pix_fmt yuv420p -g 10 -c:a pcm_alaw -ar 8000 -ac 1 -rtsp_transport tcp -f rtsp {output}'

token="$(aleatorio)"
pw_frigate="$(aleatorio)"
pw_bot="$(aleatorio)"
pw_core="$(aleatorio)"
pw_agent="$(aleatorio)"
(
  umask 077
  cat >"$SMOKE_DIR/.env" <<ENV
SMOKE_DIR=$SMOKE_DIR
SMOKE_PWA_PORT=$pwa_port
TAILSCALE_IP=127.0.0.1
PWA_HOST=smoke.ejemplo.ts.net
TZ=America/Santiago
CAM_ENTRADA_RTSP_URL=$camara
CAM_TRASERA_RTSP_URL=$camara
SENTINEL_INTERNAL_TOKEN=$token
SENTINEL_LINK_SECRET=$(aleatorio)
TELEGRAM_BOT_TOKEN=changeme
TELEGRAM_ALLOWED_CHAT_IDS=0
MQTT_PASSWORD_CORE=$pw_core
MQTT_PASSWORD_BOT=$pw_bot
MQTT_PASSWORD_VOICE=$(aleatorio)
MQTT_PASSWORD_AGENT=$pw_agent
MQTT_PASSWORD_FRIGATE=$pw_frigate
MQTT_PASSWORD_RELAYS=$(aleatorio)
ENV
)
env -i PATH="$PATH" "$dir/mqtt-passwd.sh" --env-file "$SMOKE_DIR/.env" --out "$SMOKE_DIR/mosquitto/passwd"

paso "docker compose build (core, bot, voice, agent)"
dc build core bot voice agent

paso "bot y agent: su Settings carga con el entorno del compose (no se levantan)"
dc run --rm --no-deps -T bot python -c \
  'from sentinel_bot.config import get_settings; s = get_settings(); print("bot: Settings ok", s.core_url)'
dc run --rm --no-deps -T agent python -c \
  'from sentinel_agent.cameras import load_camera_ids; from sentinel_agent.config import get_settings; s = get_settings(); print("agent: Settings ok", s.voice_base_url, sorted(load_camera_ids(s.cameras_file)))'

paso "docker compose up (mosquitto, go2rtc, core, voice)"
dc up -d --wait --wait-timeout 300 mosquitto go2rtc core voice

desde_la_red() {
  # GET desde el contenedor de voice: prueba la API interna de core por la red `sentinel`.
  dc exec -T voice python -c '
import sys, urllib.request
with urllib.request.urlopen(sys.argv[1], timeout=5) as r:
    print(r.status, r.read().decode())
' "$1"
}

paso "core /health y /ready por la red interna (core:8080)"
desde_la_red http://core:8080/health | grep -q '^200 .*"ok"' || falla "/health no respondió 200 ok"
desde_la_red http://core:8080/ready | grep -q '^200 .*"ready"' || falla "/ready no respondió 200 ready"

paso "el 8080 de core no está publicado en el host"
publicados="$(docker_clean port "$(dc ps -q core)")"
echo "$publicados"
if echo "$publicados" | grep -q '^8080/'; then falla "core publica el 8080"; fi
echo "$publicados" | grep -q "^8443/tcp -> 127.0.0.1:$pwa_port\$" || falla "core no publica la PWA en 127.0.0.1:$pwa_port"
[ "$(echo "$publicados" | wc -l)" -eq 1 ] || falla "core publica más de un puerto"

if [ "$check_pwa" -eq 1 ]; then
  paso "la PWA responde 401 sin sesión en 127.0.0.1:$pwa_port"
  codigo="$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 "http://127.0.0.1:$pwa_port/pwa/state" || true)"
  [ "$codigo" = "401" ] || falla "GET /pwa/state respondió $codigo, se esperaba 401"
else
  paso "PWA en 8443: OMITIDA (--sin-pwa)"
fi

paso "cámara simulada: go2rtc entrega video de la fuente de prueba"
dc exec -T go2rtc ffmpeg -hide_banner -loglevel error -rtsp_transport tcp \
  -i rtsp://127.0.0.1:8554/entrada -frames:v 1 -f null - || falla "go2rtc no entregó video de la cámara simulada"

escuchar() { # usuario clave tema archivo
  dc exec -T mosquitto mosquitto_sub -h 127.0.0.1 -u "$1" -P "$2" -t "$3" -q 1 -C 1 -W 25 >"$4"
}
publicar() { # usuario clave tema mensaje
  dc exec -T mosquitto mosquitto_pub -h 127.0.0.1 -u "$1" -P "$2" -t "$3" -q 1 -m "$4"
}

paso "ACL v2: agent publica sentinel/agent/status y core lo lee"
escuchar core "$pw_core" sentinel/agent/status "$SMOKE_DIR/status.json" &
oyente=$!
sleep 2
publicar agent "$pw_agent" sentinel/agent/status '{"camera":"entrada","state":"ended","reason":"timeout","generation":0}'
wait "$oyente" || falla "core no recibió sentinel/agent/status"
grep -q '"state":"ended"' "$SMOKE_DIR/status.json" || falla "sentinel/agent/status llegó alterado"

paso "modo night por la API interna (Bearer) para que el evento califique"
dc exec -T voice python -c '
import json, os, urllib.request
req = urllib.request.Request(
    "http://core:8080/api/mode",
    data=json.dumps({"mode": "night", "by": "api"}).encode(),
    method="PUT",
    headers={"Authorization": "Bearer " + os.environ["SENTINEL_INTERNAL_TOKEN"], "Content-Type": "application/json"},
)
with urllib.request.urlopen(req, timeout=5) as r:
    print(r.status, r.read().decode())
' | grep -q '^200 ' || falla "PUT /api/mode no respondió 200"

paso "frigate/events falso -> sentinel/alerts/new (lo lee el usuario bot)"
evento="$(date +%s).000001-smoke"
escuchar bot "$pw_bot" sentinel/alerts/new "$SMOKE_DIR/alerta.json" &
oyente=$!
sleep 2
publicar frigate "$pw_frigate" frigate/events \
  "{\"type\":\"new\",\"before\":null,\"after\":{\"id\":\"$evento\",\"camera\":\"entrada\",\"label\":\"person\",\"score\":0.91,\"false_positive\":false,\"current_zones\":[\"porton\"],\"has_snapshot\":false,\"has_clip\":false}}"
wait "$oyente" || falla "no llegó sentinel/alerts/new"
python3 -I - "$SMOKE_DIR/alerta.json" "$evento" <<'PY' || falla "la alerta no cumple el contrato"
import json, re, sys

alerta = json.loads(open(sys.argv[1], encoding="utf-8").read())
assert alerta["event_id"] == sys.argv[2], alerta
assert alerta["camera"] == "entrada" and alerta["label"] == "person", alerta
assert alerta["zones"] == ["porton"] and alerta["mode"] == "night", alerta
assert re.fullmatch(r"[0-9a-f]{32}", alerta["alert_id"]), alerta
print("alerta:", alerta["alert_id"], alerta["camera"], alerta["zones"])
PY

paso "SMOKE OK"
```

### 3.4 Verificación

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 3 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests && shellcheck smoke.sh mqtt-passwd.sh tailscale-serve.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 3 'deploy/smoke.sh --sin-pwa'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy 3 'test -z "$(docker ps -aq --filter label=com.docker.compose.project=hhs-smoke)" && ! docker network ls --format "{{.Name}}" | grep -qx hhs-smoke_sentinel'
```

Salida esperada: `170 passed`, linters y shellcheck limpios; el guion termina con `== SMOKE OK` seguido de la
limpieza y sale 0 (la primera construcción tarda varios minutos; con caché, menos de un minuto); el tercer
comando sale 0 (no queda ningún contenedor ni la red del humo).

Criterios de aceptación: los 13 tests nuevos en verde; el guion nunca llama a docker fuera del proyecto
`hhs-smoke`; tras cualquier salida no quedan contenedores, red, volúmenes ni el directorio efímero.

Commit: `Prueba de humo de integración con proyecto compose propio`.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy final 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests && shellcheck smoke.sh mqtt-passwd.sh tailscale-serve.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy final 'docker compose --env-file deploy/.env.example -f deploy/docker-compose.yml config -q'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy final 'deploy/smoke.sh --sin-pwa'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ideploy final 'git status --porcelain -- deploy config'
```

Salida esperada: `170 passed` y linters limpios; `config -q` sin salida; los dos escáneres con salida 0 (una
salida 1 es un hallazgo alto: se corrige, no se silencia); `SMOKE OK`; `git status` sin salida.

Comprobación extra del constructor al cerrar: `git diff --name-only 6a339c7..HEAD` solo lista rutas bajo
`deploy/` y `config/`.

Después de integrar el carril de core (lo corre el orquestador en `develop`, no este carril):
`deploy/smoke.sh` sin opciones. Hoy falla, como se espera, en «GET /pwa/state respondió 000».

## Fuera de alcance

- El código de `services/` y `web/`: que core escuche en `8443`, lea `PWA_TRUST_TAILSCALE_HEADER` y
  `PWA_TRUSTED_PEER_IPS`, el piso de audio (punto C), el QoS 1 y los campos nuevos de `alerts/update`.
- Agregar `PWA_TRUST_TAILSCALE_HEADER` y `PWA_TRUSTED_PEER_IPS` a `services/core/.env.example`: lo hace el
  carril de core; el test ya las admite en el compose y dejará de necesitar la excepción cuando lleguen.
- Cablear el LLM del agente (`LLM_BASE_URL`, `LLM_MODEL`, `LLM_API_KEY`): no hay un LLM desplegado; agent
  responde por reglas sin esas variables.
- Quitar el montaje de `/config` del bot (no lo lee): no es parte del contrato v2.
- Levantar Frigate, el bot contra Telegram, el motor XTTS o Whisper en el humo; probar con cámaras reales.
- Ejecutar `tailscale serve`, crear `deploy/.env` o el passwd real: lo hace César al desplegar.
- Docker rootless: la IP del par por el puerto publicado puede no ser el gateway; se documenta, no se prueba.
- Editar `docs/`, el `README.md` o el `.gitignore` de la raíz. Push, PR y merge.

PLAN_LISTO
