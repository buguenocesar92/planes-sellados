# Plan del carril `bot` — sentinel-bot (Telegram «🏠 Mi Casa»)

Slug: `bot` · Rama: `feature/bot` · Directorio del carril: `services/bot/` (paquete `src/sentinel_bot`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos corren desde la raíz del worktree.

## Diagnóstico

Repo nuevo: solo existen `README.md`, `.gitignore`, `docs/contracts/contratos.md` y
`docs/superpowers/specs/2026-11-22-home-sentinel-design.md`. `services/bot/` no existe. Este carril crea el
servicio completo y **no toca nada fuera de `services/bot/`** (ni `docs/`, ni `deploy/`, ni `config/`).

Qué contrato implementa (lado del bot), con su origen:

- Autorización: solo los `chat_id` de `TELEGRAM_ALLOWED_CHAT_IDS`; lo demás se ignora sin responder
  (`docs/superpowers/specs/2026-11-22-home-sentinel-design.md:78`; anti-objetivo «que un tercero que escriba al
  bot pueda operar algo», mismo archivo, sección «Objetivos / no objetivos / anti-objetivos»).
- Ids válidos por regex (`docs/contracts/contratos.md:19`): cámara y relé `^[a-z0-9_]{1,32}$`, evento Frigate
  `^[0-9]+\.[0-9]+-[a-z0-9]+$`, alerta `^[0-9a-f]{32}$`.
- HTTP interno con `Authorization: Bearer ${SENTINEL_INTERNAL_TOKEN}` (≥ 32) hacia core y voice
  (`docs/contracts/contratos.md:25`). Frigate es «API interna sin auth» (`docs/contracts/contratos.md:13`): al
  host de Frigate **no** se le manda el token interno.
- MQTT, usuario `bot` (`docs/contracts/contratos.md:27`), broker `mosquitto:1883`
  (`docs/contracts/contratos.md:14`). El bot solo **se suscribe** a `sentinel/alerts/new`
  (`contratos.md:59`, payload `Alert` en `contratos.md:66`), `sentinel/alerts/update` (`contratos.md:60`) y
  `sentinel/agent/transcript` (`contratos.md:63`). No publica nada.
- HTTP de core que consume: `GET /api/state` (`contratos.md:76`), `PUT /api/mode` (`:77`),
  `POST /api/alerts/{alert_id}/action` (`:78`), `POST /api/relays/{relay_id}` (`:79`),
  `POST /api/audio/floor/acquire` (`:80`), `POST /api/audio/floor/release` (`:81`), `POST /api/live-links` (`:82`).
- HTTP de voice que consume: `POST /speak` con `holder:"owner_tts"` (`contratos.md:100`).
- Alerta en < 3 s con botones (`2026-11-22-home-sentinel-design.md:9`), SSRF con hosts fijos
  (`…design.md:84`), minimización «sin clip si el modo es En casa» (`…design.md:71`), transcripciones que no se
  guardan en disco (`…design.md:90`).

Librería de Telegram elegida: **python-telegram-bot 22.8** (no aiogram). Razón: su transporte HTTP es un punto
de extensión documentado (`telegram.request.BaseRequest.do_request`), así que el doble de la API de Telegram se
enchufa con `ApplicationBuilder().request(doble)` sin parchear nada; y ya depende de `httpx`, que es el cliente
del resto del servicio. aiogram 3.33 traería `aiohttp` como segundo cliente HTTP.

Versiones verificadas el 22-nov-2026 en `https://pypi.org/pypi/<paquete>/json` (no de memoria):
python-telegram-bot 22.8 (pide `httpx>=0.27,<0.29`), httpx 0.28.1, aiomqtt 2.5.1 (sobre paho-mqtt ≥ 2.1),
pydantic 2.14.4, pydantic-settings 2.16.3, tzdata 2026.6, pytest 9.2.0, pytest-asyncio 1.5.0, respx 0.23.1,
ruff 0.17.6, mypy 2.4.1, hatchling 1.33.0. Imágenes: `python:3.12.15-slim` (existe en Docker Hub) y
`ghcr.io/astral-sh/uv:0.13.5` (existe; es la versión de `uv` del Xeon). Herramientas presentes en el Xeon:
`uv 0.13.5`, `docker`, `red-team-fuzzer`, `universal-pattern-detector`.

APIs externas verificadas contra fuente oficial:

- Telegram Bot API, `https://core.telegram.org/bots/api`: `callback_data` 1-64 bytes; caption 0-1024; texto
  1-4096; fotos hasta 10 MB y otros archivos hasta 50 MB por subida (de ahí el tope de clip de 45 MB);
  `ReplyKeyboardMarkup.is_persistent` existe.
- python-telegram-bot 22.8 (código instalado del paquete, `telegram/request/_baserequest.py` y
  `telegram/ext/_application.py`; doc `https://docs.python-telegram-bot.org/en/v22.8/`): `BaseRequest` exige
  `read_timeout` (propiedad), `initialize`, `shutdown` y `do_request(url, method, request_data, …) ->
  tuple[int, bytes]`; `ApplicationHandlerStop` lanzada en un handler corta todos los grupos siguientes;
  `RequestData.parameters`, `.contains_files` y `.multipart_data` exponen lo enviado.
- Frigate, `https://docs.frigate.video/integrations/api/event-snapshot-events-event-id-snapshot-jpg-get` y
  `https://docs.frigate.video/integrations/api/event-clip-events-event-id-clip-mp-4-get`: existen
  `GET /api/events/{event_id}/snapshot.jpg` y `GET /api/events/{event_id}/clip.mp4`. El parámetro `bbox` de
  snapshot está en el modelo `MediaEventsSnapshotQueryParams` del código de Frigate
  (`https://github.com/blakeblackshear/frigate/blob/dev/frigate/api/defs/query/media_query_parameters.py`:
  `bbox: int | None`); si el evento no existe responde 404 con JSON.
- aiomqtt 2.5.1 (código instalado, `aiomqtt/client.py`; doc `https://aiomqtt.bo3hm.com/`):
  `Client(hostname, port=1883, username=…, password=…, identifier=…)` como `async with`,
  `await client.subscribe(topic, qos=…)`, `async for message in client.messages` con `message.topic` y
  `message.payload`; los cortes lanzan `aiomqtt.MqttError`.

**Prototipo previo.** El arquitecto escribió fuera del repo una implementación de referencia y corrió contra ella
los tests de este plan: 202 tests en verde, `ruff check`, `ruff format --check` y `mypy --strict` limpios, e
imagen Docker construida (`id -u` = 10001). Los tests del plan son, por tanto, satisfacibles tal cual y
**no se editan**: si uno falla, el defecto está en el código nuevo.

Hallazgos del prototipo que el constructor debe respetar (ya cubiertos por tests):

1. `httpx` registra en INFO la URL completa de cada petición: la de Telegram lleva el token del bot. Y
   python-telegram-bot registra en DEBUG los parámetros de cada llamada (texto de transcripciones, captions).
   `setup_logging()` deja `httpx`, `httpcore` y `telegram` en WARNING.
2. El `ValidationError` de pydantic imprime el valor de entrada: un `SENTINEL_INTERNAL_TOKEN` corto saldría en
   claro en el log de arranque. `Settings` usa `hide_input_in_errors=True`.
3. `CommandHandler` solo reconoce un comando si el mensaje trae la entidad `bot_command` (el doble la agrega).
4. Editar un mensaje con el mismo contenido da `BadRequest: message is not modified`: se ignora, no es un error.
5. `reply_to_message_id=` en `send_video`/`send_message` viaja a la API como `reply_parameters.message_id`.

Decisiones de diseño del carril:

- **callback_data compacto** (≤ 64 bytes): el `alert_id` (32 hex) se empaqueta en base64url sin relleno
  (22 caracteres). Formato exacto en la Tarea 1. Se decodifica con regex estricta y **después** se re-valida
  contra `GET /api/state` (cámara, relé, frase, tipo de relé) en el momento de la pulsación; la existencia de la
  alerta la valida core (404).
- **El id de frase no tiene regex en el contrato**: se asume `^[a-z0-9_]{1,32}$` (igual que cámara y relé).
- **Frases rápidas desde el menú**: cámara + frase no caben en 64 bytes (dos ids de 32). La cámara elegida se
  guarda en `context.chat_data["phrase_camera"]` y el botón de frase solo lleva el id de la frase. Con una sola
  cámara se salta la elección.
- **Hablar fuera de una alerta** (secuencia pedida): `POST core /api/audio/floor/acquire
  {holder:"owner",camera,ttl_s:30}` → `POST voice /speak {holder:"owner_tts",generation,…}` →
  `POST core /api/audio/floor/release {holder:"owner",generation}` (el release va en `finally`; si falla solo se
  registra, porque el piso expira solo a los 30 s).
- **Enlaces en vivo**: la URL que devuelve core se manda como botón URL solo si empieza por
  `https://${PWA_HOST}/live/` (para `live-links`, además `<camera>?t=`). `PWA_HOST` es una variable nueva del bot.
- **Alerta rápida**: plazo total del snapshot ≤ 2,5 s (por defecto 2 s) con `asyncio.timeout`, y cada mensaje MQTT
  se procesa en su propia tarea para que un clip lento no frene la alerta siguiente.
- **Sin estado en disco**: el bot recuerda en memoria las últimas 200 alertas (para responder con el clip al
  mensaje de la alerta). Tras un reinicio, un `update` de una alerta desconocida se descarta.
- **Sin puerto**: el bot no escucha HTTP. El `HEALTHCHECK` lee un latido en `/tmp/sentinel-bot.heartbeat` que solo
  se refresca si MQTT está conectado y el polling de Telegram corre.
- Telegram por **polling** (solo tráfico saliente) con `allowed_updates=["message","callback_query"]` y
  `drop_pending_updates=True` (tras una caída no se re-ejecutan pulsaciones viejas de relés o modo).
- Todo texto a Telegram va **sin `parse_mode`**: lo que dice un visitante no puede inyectar formato.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un servicio nuevo y pequeño con un único transporte por
  dependencia (un cliente HTTP, un broker, una API de Telegram); no hay tres casos concretos ni acoplamiento
  probado que justifiquen un patrón con nombre. Los dobles de prueba entran por inyección simple de constructor
  (`request=`, `client_factory=`), que es paso de parámetros, no un patrón introducido.

## Tarea 1 — Andamiaje, configuración, contratos y callback_data

**Archivos (todos nuevos):** `services/bot/pyproject.toml`, `services/bot/uv.lock` (generado con `uv lock`),
`services/bot/.env.example`, `services/bot/.dockerignore`, `services/bot/src/sentinel_bot/__init__.py` (vacío),
`services/bot/src/sentinel_bot/config.py`, `services/bot/src/sentinel_bot/contracts.py`,
`services/bot/src/sentinel_bot/callbacks.py`, `services/bot/src/sentinel_bot/logging_setup.py`,
`services/bot/tests/__init__.py` (vacío), `services/bot/tests/conftest.py`, `services/bot/tests/test_config.py`,
`services/bot/tests/test_contracts.py`.

**Orden:** crear `pyproject.toml`, los dos `__init__.py` vacíos y los tres archivos de `tests/`; correr `uv lock`
dentro de `services/bot`; registrar el rojo; escribir el código; registrar el verde; commit.

`services/bot/pyproject.toml`:

````toml
[project]
name = "sentinel-bot"
version = "0.1.0"
description = "Bot de Telegram «Mi Casa» de hefesto-home-sentinel"
requires-python = ">=3.12,<3.13"
dependencies = [
    "python-telegram-bot>=22.8,<23",
    "httpx>=0.28.1,<0.29",
    "aiomqtt>=2.5.1,<3",
    "pydantic>=2.14,<3",
    "pydantic-settings>=2.16,<3",
    "tzdata>=2026.6",
]

[project.optional-dependencies]
dev = [
    "pytest>=9.2,<10",
    "pytest-asyncio>=1.5,<2",
    "respx>=0.23.1,<0.24",
    "ruff>=0.17.6,<0.18",
    "mypy>=2.4.1,<3",
]

[project.scripts]
sentinel-bot = "sentinel_bot.__main__:main"

[build-system]
requires = ["hatchling>=1.33,<2"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/sentinel_bot"]

[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"

[tool.ruff]
line-length = 100
target-version = "py312"
src = ["src", "tests"]

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.mypy]
strict = true
python_version = "3.12"
files = ["src"]
````

`services/bot/.env.example`:

````bash
# sentinel-bot: solo nombres y valores inertes. Los valores reales van en el .env del despliegue.
# TELEGRAM_ALLOWED_CHAT_IDS: ids de chats PRIVADOS separados por coma (autoriza el chat completo).
TELEGRAM_BOT_TOKEN=changeme
TELEGRAM_ALLOWED_CHAT_IDS=0
SENTINEL_INTERNAL_TOKEN=changeme
MQTT_PASSWORD=changeme
PWA_HOST=cambiar.example.ts.net
CORE_URL=http://core:8080
VOICE_URL=http://voice:8081
FRIGATE_URL=http://frigate:5000
MQTT_HOST=mosquitto
MQTT_PORT=1883
MQTT_USERNAME=bot
HTTP_TIMEOUT_S=5
SNAPSHOT_TIMEOUT_S=2
CLIP_TIMEOUT_S=60
SNAPSHOT_MAX_BYTES=5000000
CLIP_MAX_BYTES=45000000
HEARTBEAT_PATH=/tmp/sentinel-bot.heartbeat
````

`services/bot/.dockerignore`:

````text
.git
.env
.env.*
.venv
tests
__pycache__
.mypy_cache
.pytest_cache
.ruff_cache
````

Fragmentos críticos exactos (config y contrato; copiar tal cual):

`services/bot/src/sentinel_bot/config.py`:

````python
"""Configuración por entorno. Los secretos solo llegan por variables de entorno."""

from __future__ import annotations

from functools import lru_cache
from typing import Annotated
from urllib.parse import urlsplit

from pydantic import Field, field_validator
from pydantic import SecretStr as Secret
from pydantic_settings import BaseSettings, NoDecode, SettingsConfigDict

MAX_CLIP_BYTES = 45_000_000
MAX_SNAPSHOT_BYTES = 10_000_000


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=None, extra="ignore", hide_input_in_errors=True)

    telegram_bot_token: Secret
    telegram_allowed_chat_ids: Annotated[frozenset[int], NoDecode]
    sentinel_internal_token: Secret
    mqtt_password: Secret
    pwa_host: str = Field(pattern=r"^[a-z0-9]([a-z0-9.-]{0,251}[a-z0-9])?$")

    core_url: str = "http://core:8080"
    voice_url: str = "http://voice:8081"
    frigate_url: str = "http://frigate:5000"
    mqtt_host: str = "mosquitto"
    mqtt_port: int = Field(default=1883, ge=1, le=65535)
    mqtt_username: str = "bot"

    http_timeout_s: float = Field(default=5.0, gt=0, le=30)
    snapshot_timeout_s: float = Field(default=2.0, gt=0, le=2.5)
    clip_timeout_s: float = Field(default=60.0, gt=0, le=300)
    snapshot_max_bytes: int = Field(default=5_000_000, gt=0, le=MAX_SNAPSHOT_BYTES)
    clip_max_bytes: int = Field(default=MAX_CLIP_BYTES, gt=0, le=MAX_CLIP_BYTES)
    heartbeat_path: str = "/tmp/sentinel-bot.heartbeat"

    @field_validator("telegram_allowed_chat_ids", mode="before")
    @classmethod
    def _parse_chat_ids(cls, value: object) -> object:
        if isinstance(value, str):
            parts = [p.strip() for p in value.split(",") if p.strip()]
            return frozenset(int(p) for p in parts)
        return value

    @field_validator("telegram_allowed_chat_ids")
    @classmethod
    def _chat_ids_not_empty(cls, value: frozenset[int]) -> frozenset[int]:
        if not value:
            raise ValueError("TELEGRAM_ALLOWED_CHAT_IDS no puede quedar vacío")
        return value

    @field_validator("sentinel_internal_token")
    @classmethod
    def _token_length(cls, value: Secret) -> Secret:
        if len(value.get_secret_value()) < 32:
            raise ValueError("SENTINEL_INTERNAL_TOKEN debe tener al menos 32 caracteres")
        return value

    @field_validator("telegram_bot_token", "mqtt_password")
    @classmethod
    def _secret_not_empty(cls, value: Secret) -> Secret:
        if not value.get_secret_value():
            raise ValueError("el secreto no puede quedar vacío")
        return value

    @field_validator("core_url", "voice_url", "frigate_url")
    @classmethod
    def _base_url(cls, value: str) -> str:
        parts = urlsplit(value)
        if (
            parts.scheme not in {"http", "https"}
            or not parts.hostname
            or parts.username is not None
            or parts.password is not None
            or parts.path not in {"", "/"}
            or parts.query
            or parts.fragment
        ):
            raise ValueError("URL base inválida: solo esquema, host y puerto")
        return value.rstrip("/")


@lru_cache
def get_settings() -> Settings:
    return Settings()  # type: ignore[call-arg]
````

`services/bot/src/sentinel_bot/contracts.py`:

````python
"""Modelos y validadores de docs/contracts/contratos.md (lado del bot)."""

from __future__ import annotations

import re
from datetime import datetime
from typing import Annotated, Literal

from pydantic import BaseModel, ConfigDict, Field, StringConstraints

CAMERA_PATTERN = r"^[a-z0-9_]{1,32}$"
RELAY_PATTERN = r"^[a-z0-9_]{1,32}$"
PHRASE_PATTERN = r"^[a-z0-9_]{1,32}$"
EVENT_PATTERN = r"^[0-9]+\.[0-9]+-[a-z0-9]+$"
ALERT_PATTERN = r"^[0-9a-f]{32}$"

CAMERA_RE = re.compile(CAMERA_PATTERN)
RELAY_RE = re.compile(RELAY_PATTERN)
PHRASE_RE = re.compile(PHRASE_PATTERN)
EVENT_RE = re.compile(EVENT_PATTERN)
ALERT_RE = re.compile(ALERT_PATTERN)

MAX_SPEECH_CHARS = 200
MAX_MQTT_PAYLOAD_BYTES = 16_384

Mode = Literal["armed_away", "night", "home"]
MODES: tuple[Mode, ...] = ("armed_away", "night", "home")

CameraId = Annotated[str, StringConstraints(pattern=CAMERA_PATTERN)]
RelayId = Annotated[str, StringConstraints(pattern=RELAY_PATTERN)]
PhraseId = Annotated[str, StringConstraints(pattern=PHRASE_PATTERN)]
EventId = Annotated[str, StringConstraints(pattern=EVENT_PATTERN, max_length=64)]
AlertId = Annotated[str, StringConstraints(pattern=ALERT_PATTERN)]
ShortText = Annotated[str, StringConstraints(min_length=1, max_length=64)]


class _Model(BaseModel):
    model_config = ConfigDict(extra="ignore", frozen=True)


class Alert(_Model):
    alert_id: AlertId
    event_id: EventId
    camera: CameraId
    label: ShortText
    zones: list[ShortText] = Field(max_length=16)
    score: float = Field(ge=0.0, le=1.0)
    mode: Mode
    created_at: datetime
    has_snapshot: bool


class AlertUpdate(_Model):
    alert_id: AlertId
    status: Literal["open", "dismissed", "handled"]
    clip_ready: bool


class Transcript(_Model):
    camera: CameraId
    speaker: Literal["visitor", "bot"]
    text: Annotated[str, StringConstraints(min_length=1, max_length=2000)]
    intent: str | None = None
    at: datetime


class Floor(_Model):
    holder: Literal["idle", "bot", "owner"]
    generation: int = Field(ge=0)
    camera: CameraId | None = None
    expires_at: datetime | None = None


class Camera(_Model):
    id: CameraId
    name: ShortText


class Relay(_Model):
    id: RelayId
    name: ShortText
    kind: Literal["toggle", "pulse"]


class Phrase(_Model):
    id: PhraseId
    text: Annotated[str, StringConstraints(min_length=1, max_length=MAX_SPEECH_CHARS)]


class State(_Model):
    mode: Mode
    floor: Floor
    cameras: list[Camera] = Field(max_length=32)
    relays: list[Relay] = Field(max_length=32)
    phrases: list[Phrase] = Field(max_length=32)

    def camera(self, camera_id: str) -> Camera | None:
        return next((c for c in self.cameras if c.id == camera_id), None)

    def relay(self, relay_id: str) -> Relay | None:
        return next((r for r in self.relays if r.id == relay_id), None)

    def phrase(self, phrase_id: str) -> Phrase | None:
        return next((p for p in self.phrases if p.id == phrase_id), None)


class SpeakResult(_Model):
    utterance_id: str
    cached: bool
    synth_ms: int = Field(ge=0)
````

`services/bot/src/sentinel_bot/logging_setup.py`:

````python
"""Logging sin secretos ni datos de terceros."""

from __future__ import annotations

import logging

# httpx registra la URL completa (la de Telegram lleva el token del bot) y
# python-telegram-bot registra en DEBUG los parámetros de cada llamada (textos, captions).
NOISY_LOGGERS = ("httpx", "httpcore", "telegram")


def setup_logging() -> None:
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s %(message)s")
    for name in NOISY_LOGGERS:
        logging.getLogger(name).setLevel(logging.WARNING)
````

**`callbacks.py` — formato exacto de `callback_data`** (ASCII, separador `:`, máximo 64 bytes):

| Ámbito | Forma | Operaciones (`op` → argumento) |
|---|---|---|
| menú | `m:<op>[:<arg>[:<arg2>]]` | `home`, `st`, `md`, `cm`, `rl`, `ph` → sin argumento · `ms` → modo (`armed_away`\|`night`\|`home`) · `cl`, `pc`, `pp` → id `[a-z0-9_]{1,32}` · `rs` → `<id>:<on\|off\|pulse>` |
| alerta | `a:<b64>:<op>[:<arg>]` | `b`, `P`, `t`, `R`, `d`, `B` → sin argumento · `p`, `r` → id `[a-z0-9_]{1,32}` |

`<b64>` = `base64.urlsafe_b64encode(bytes.fromhex(alert_id))` sin los `=` finales: exactamente 22 caracteres de
`[A-Za-z0-9_-]`. Al decodificar se exige que re-empaquetar el resultado dé el mismo texto (rechaza
codificaciones no canónicas como `…AAB`).

Firmas:

```python
MAX_CALLBACK_BYTES = 64

@dataclass(frozen=True)
class Callback:
    scope: Literal["menu", "alert"]
    op: str
    alert_id: str | None = None
    arg: str | None = None
    arg2: str | None = None

def encode_menu(op: str, arg: str | None = None, arg2: str | None = None) -> str: ...
def encode_alert(alert_id: str, op: str, arg: str | None = None) -> str: ...
def decode(data: str) -> Callback | None: ...
```

`encode_*` lanzan `ValueError` si el resultado no decodifica o pasa de 64 bytes. `decode` devuelve `None` ante
cualquier cosa que no sea exactamente el formato (operación desconocida, argumento de más o de menos, id que no
cumple la regex, salto de línea, no ASCII, más de 64 bytes); nunca lanza.

**Tests (escribir primero, completos):**

`services/bot/tests/conftest.py`:

````python
from __future__ import annotations

from collections.abc import Iterator

import pytest

from sentinel_bot.config import Settings, get_settings

ENV = {
    "TELEGRAM_BOT_TOKEN": "111111:TEST-token-inerte",
    "TELEGRAM_ALLOWED_CHAT_IDS": "1001, 1002",
    "SENTINEL_INTERNAL_TOKEN": "t" * 40,
    "MQTT_PASSWORD": "clave-mqtt-de-prueba",
    "PWA_HOST": "casa.tailnet.ts.net",
}


@pytest.fixture(autouse=True)
def env(
    monkeypatch: pytest.MonkeyPatch, tmp_path_factory: pytest.TempPathFactory
) -> Iterator[None]:
    for name in (
        "CORE_URL", "VOICE_URL", "FRIGATE_URL", "MQTT_HOST", "MQTT_PORT", "MQTT_USERNAME",
        "HTTP_TIMEOUT_S", "SNAPSHOT_TIMEOUT_S", "CLIP_TIMEOUT_S", "SNAPSHOT_MAX_BYTES",
        "CLIP_MAX_BYTES", "HTTP_PROXY", "HTTPS_PROXY", "ALL_PROXY",
    ):  # fmt: skip
        monkeypatch.delenv(name, raising=False)
    for name, value in ENV.items():
        monkeypatch.setenv(name, value)
    heartbeat = tmp_path_factory.mktemp("hb") / "heartbeat"
    monkeypatch.setenv("HEARTBEAT_PATH", str(heartbeat))
    get_settings.cache_clear()
    yield
    get_settings.cache_clear()


@pytest.fixture
def settings(env: None) -> Settings:
    return get_settings()
````

`services/bot/tests/test_config.py`:

````python
from __future__ import annotations

import pytest
from pydantic import ValidationError

from sentinel_bot.config import Settings, get_settings

# Armada por partes para que los escáneres de secretos no la tomen por una credencial real.
URL_CON_CREDENCIALES = "http://" + "usuario" + ":" + "CLAVEURL" + "@frigate:5000"


def test_valores_por_defecto_son_los_hosts_del_contrato(settings: Settings) -> None:
    assert settings.core_url == "http://core:8080"
    assert settings.voice_url == "http://voice:8081"
    assert settings.frigate_url == "http://frigate:5000"
    assert (settings.mqtt_host, settings.mqtt_port, settings.mqtt_username) == (
        "mosquitto",
        1883,
        "bot",
    )
    assert settings.clip_max_bytes == 45_000_000
    assert settings.snapshot_timeout_s <= 2.5


def test_chat_ids_se_leen_como_lista_separada_por_comas(settings: Settings) -> None:
    assert settings.telegram_allowed_chat_ids == frozenset({1001, 1002})


@pytest.mark.parametrize("valor", ["", " , ", "abc", "1001;1002"])
def test_chat_ids_vacios_o_invalidos_impiden_arrancar(
    monkeypatch: pytest.MonkeyPatch, valor: str
) -> None:
    monkeypatch.setenv("TELEGRAM_ALLOWED_CHAT_IDS", valor)
    get_settings.cache_clear()
    with pytest.raises(ValidationError):
        get_settings()


def test_token_interno_corto_impide_arrancar(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("SENTINEL_INTERNAL_TOKEN", "x" * 31)
    get_settings.cache_clear()
    with pytest.raises(ValidationError):
        get_settings()


@pytest.mark.parametrize(
    "nombre", ["TELEGRAM_BOT_TOKEN", "SENTINEL_INTERNAL_TOKEN", "MQTT_PASSWORD", "PWA_HOST"]
)
def test_sin_un_secreto_obligatorio_no_arranca(
    monkeypatch: pytest.MonkeyPatch, nombre: str
) -> None:
    monkeypatch.delenv(nombre)
    get_settings.cache_clear()
    with pytest.raises(ValidationError):
        get_settings()


def test_un_secreto_invalido_no_aparece_en_el_error_de_arranque(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    monkeypatch.setenv("SENTINEL_INTERNAL_TOKEN", "cortoSECRETO")
    monkeypatch.setenv("FRIGATE_URL", URL_CON_CREDENCIALES)
    get_settings.cache_clear()
    with pytest.raises(ValidationError) as info:
        get_settings()
    assert "sentinel_internal_token" in str(info.value)
    assert "cortoSECRETO" not in str(info.value)
    assert "CLAVEURL" not in str(info.value)


def test_los_secretos_no_aparecen_en_repr(settings: Settings) -> None:
    texto = repr(settings) + str(settings)
    assert "TEST-token-inerte" not in texto
    assert "t" * 40 not in texto
    assert "clave-mqtt-de-prueba" not in texto


@pytest.mark.parametrize(
    "url",
    [
        "ftp://frigate:5000",
        URL_CON_CREDENCIALES,
        "http://frigate:5000/api",
        "http://frigate:5000?x=1",
        "frigate:5000",
    ],
)
def test_url_base_con_ruta_credenciales_o_esquema_raro_se_rechaza(
    monkeypatch: pytest.MonkeyPatch, url: str
) -> None:
    monkeypatch.setenv("FRIGATE_URL", url)
    get_settings.cache_clear()
    with pytest.raises(ValidationError):
        get_settings()


def test_tope_de_clip_no_puede_subir_de_45_mb(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("CLIP_MAX_BYTES", "45000001")
    get_settings.cache_clear()
    with pytest.raises(ValidationError):
        get_settings()


def test_no_lee_archivo_env(tmp_path, monkeypatch: pytest.MonkeyPatch) -> None:  # type: ignore[no-untyped-def]
    (tmp_path / ".env").write_text("CORE_URL=http://malo:1\n", encoding="utf-8")
    monkeypatch.chdir(tmp_path)
    get_settings.cache_clear()
    assert get_settings().core_url == "http://core:8080"


def test_logging_calla_a_las_librerias_que_filtran_secretos() -> None:
    import logging

    from sentinel_bot.logging_setup import setup_logging

    for nombre in ("httpx", "httpcore", "telegram"):
        logging.getLogger(nombre).setLevel(logging.NOTSET)
    setup_logging()
    # httpx escribe la URL de Telegram (con el token) en INFO; telegram, los textos en DEBUG.
    for nombre in ("httpx", "httpcore", "telegram"):
        assert logging.getLogger(nombre).getEffectiveLevel() >= logging.WARNING
````

`services/bot/tests/test_contracts.py`:

````python
from __future__ import annotations

import pytest
from pydantic import ValidationError

from sentinel_bot.callbacks import Callback, decode, encode_alert, encode_menu
from sentinel_bot.contracts import Alert, AlertUpdate, State, Transcript

ALERT_ID = "0123456789abcdef0123456789abcdef"
ALERT = {
    "alert_id": ALERT_ID,
    "event_id": "1763781000.123456-abc123",
    "camera": "porton",
    "label": "person",
    "zones": ["porton"],
    "score": 0.87,
    "mode": "night",
    "created_at": "2026-11-22T03:10:00Z",
    "has_snapshot": True,
}


def test_alerta_del_contrato_es_valida() -> None:
    alert = Alert.model_validate(ALERT)
    assert alert.event_id == "1763781000.123456-abc123"
    assert alert.created_at.utcoffset() is not None


@pytest.mark.parametrize(
    ("campo", "valor"),
    [
        ("alert_id", "0123"),
        ("alert_id", "0123456789ABCDEF0123456789ABCDEF"),
        ("event_id", "../../config"),
        ("event_id", "1763781000.123456-abc123/../../x"),
        ("event_id", "1763781000.123456-abc123?x=1"),
        ("event_id", "1763781000-abc"),
        ("camera", "Porton"),
        ("camera", "porton/../x"),
        ("camera", "a" * 33),
        ("mode", "apagado"),
        ("score", 1.5),
        ("zones", ["z"] * 17),
    ],
)
def test_alerta_fuera_de_contrato_se_rechaza(campo: str, valor: object) -> None:
    with pytest.raises(ValidationError):
        Alert.model_validate({**ALERT, campo: valor})


def test_update_y_transcripcion_validan_enumerados() -> None:
    assert AlertUpdate.model_validate(
        {"alert_id": ALERT_ID, "status": "open", "clip_ready": True}
    ).clip_ready
    with pytest.raises(ValidationError):
        AlertUpdate.model_validate({"alert_id": ALERT_ID, "status": "x", "clip_ready": True})
    with pytest.raises(ValidationError):
        Transcript.model_validate(
            {"camera": "porton", "speaker": "owner", "text": "hola", "at": "2026-11-22T03:10:00Z"}
        )


def test_estado_de_core_expone_busquedas_por_id() -> None:
    state = State.model_validate(
        {
            "mode": "home",
            "floor": {"holder": "idle", "generation": 0, "camera": None, "expires_at": None},
            "cameras": [{"id": "porton", "name": "Portón"}],
            "relays": [{"id": "sirena", "name": "Sirena", "kind": "pulse"}],
            "phrases": [{"id": "paquete", "text": "Hola"}],
        }
    )
    assert state.camera("porton") is not None and state.camera("otra") is None
    assert state.relay("sirena") is not None and state.relay("otra") is None
    assert state.phrase("paquete") is not None and state.phrase("otra") is None


def test_callback_de_alerta_va_y_vuelve_y_cabe_en_64_bytes() -> None:
    data = encode_alert(ALERT_ID, "r", "r" * 32)
    assert len(data.encode()) <= 64
    assert decode(data) == Callback("alert", "r", alert_id=ALERT_ID, arg="r" * 32)
    assert decode(encode_alert(ALERT_ID, "d")) == Callback("alert", "d", alert_id=ALERT_ID)


def test_callback_de_menu_va_y_vuelve_y_cabe_en_64_bytes() -> None:
    data = encode_menu("rs", "r" * 32, "pulse")
    assert len(data.encode()) <= 64
    assert decode(data) == Callback("menu", "rs", arg="r" * 32, arg2="pulse")
    assert decode(encode_menu("ms", "armed_away")) == Callback("menu", "ms", arg="armed_away")
    assert decode(encode_menu("pp", "p" * 32)) == Callback("menu", "pp", arg="p" * 32)


@pytest.mark.parametrize(
    "data",
    [
        "",
        "x",
        "m",
        "m:",
        "m:borrar",
        "m:st:extra",
        "m:ms:apagado",
        "m:ms",
        "m:cl:../../etc",
        "m:cl:Porton",
        "m:cl:" + "a" * 33,
        "m:rs:sirena",
        "m:rs:sirena:explotar",
        "m:rs:sirena:on:extra",
        "a:AAAAAAAAAAAAAAAAAAAAAA",
        "a:corto:d",
        "a:AAAAAAAAAAAAAAAAAAAAA=:d",
        "a:AAAAAAAAAAAAAAAAAAAAAB:d",
        "a:AAAAAAAAAAAAAAAAAAAAAA:x",
        "a:AAAAAAAAAAAAAAAAAAAAAA:d:extra",
        "a:AAAAAAAAAAAAAAAAAAAAAA:r",
        "a:AAAAAAAAAAAAAAAAAAAAAA:r:../x",
        "a:AAAAAAAAAAAAAAAAAAAAAA:p:FRASE",
        "m:st\n",
        "m:cl:" + "ñ" * 30,
        "m:" + "a" * 70,
    ],
)
def test_callback_manipulado_no_decodifica(data: str) -> None:
    assert decode(data) is None


def test_no_se_puede_codificar_fuera_de_contrato() -> None:
    with pytest.raises(ValueError):
        encode_alert("no-es-hex", "d")
    with pytest.raises(ValueError):
        encode_alert(ALERT_ID, "zz")
    with pytest.raises(ValueError):
        encode_menu("cl", "Porton")
````

**Verificación:**

```bash
bash $S/verificar.sh bot 1 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_config.py tests/test_contracts.py'
# esperado (antes del código): errores de importación de sentinel_bot.config / .callbacks → el comando falla → verificar.sh sale 0
bash $S/verificar.sh bot 1 'cd services/bot && uv run --extra dev pytest -q tests/test_config.py tests/test_contracts.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
# esperado: "65 passed", "All checks passed!", "N files already formatted", "Success: no issues found"
```

(El aviso `VIRTUAL_ENV=… does not match the project environment path` de `uv` es inofensivo.)

**Criterios de aceptación:** los 65 tests pasan; sin `TELEGRAM_ALLOWED_CHAT_IDS` válido el servicio no arranca;
ningún secreto sale en `repr` ni en el error de validación; `.env` no se lee nunca (`env_file=None`);
`uv.lock` queda versionado; ningún `# type: ignore` nuevo fuera de los que ya traen los tests.

**Commit:** `git add services/bot && git commit --only -m "bot: andamiaje, configuración y contratos con callback_data compacto" -- services/bot`

## Tarea 2 — Clientes HTTP de core, voice y Frigate

**Archivos:** `services/bot/src/sentinel_bot/clients.py` (nuevo), `services/bot/tests/test_clients.py` (nuevo).

Firmas y reglas (`clients.py`):

```python
MAX_JSON_BYTES = 65_536
AlertAction = Literal["bot", "phrase", "takeover", "relay", "dismiss"]

class UpstreamError(Exception):
    service: str            # "core" | "voice" | "frigate"
    status: int | None      # None = no hubo respuesta (conexión, timeout)
    def __init__(self, service: str, status: int | None) -> None: ...

class TooLargeError(Exception): ...   # la respuesta supera el tope de bytes

def build_http_client(settings: Settings) -> httpx.AsyncClient: ...
    # httpx.Timeout(settings.http_timeout_s, connect=2.0), trust_env=False, follow_redirects=False

class CoreClient:
    last_state: State | None      # último estado válido recibido (caché para el caption de alertas)
    def __init__(self, http: httpx.AsyncClient, settings: Settings) -> None: ...
    async def state(self) -> State: ...                                    # GET /api/state
    async def set_mode(self, mode: Mode) -> None: ...                      # PUT /api/mode {"mode","by":"telegram"}
    async def alert_action(self, alert_id: str, action: AlertAction, *,
                           phrase_id: str | None = None, relay_id: str | None = None) -> str | None: ...
        # POST /api/alerts/{alert_id}/action; devuelve live_url validada o None
    async def relay(self, relay_id: str, state: Literal["on", "off"] | None) -> None: ...
        # POST /api/relays/{relay_id}; cuerpo {"state":…} o {} si state es None (pulse)
    async def acquire_floor(self, camera: str, ttl_s: int = 30) -> Floor: ...
        # POST /api/audio/floor/acquire {"holder":"owner","camera","ttl_s"}; ttl_s 1..600
    async def release_floor(self, generation: int) -> None: ...
        # POST /api/audio/floor/release {"holder":"owner","generation"}
    async def live_link(self, camera: str) -> str: ...                     # POST /api/live-links {"camera"}

class VoiceClient:
    def __init__(self, http: httpx.AsyncClient, settings: Settings) -> None: ...
    async def speak(self, camera: str, generation: int, *, text: str | None = None,
                    phrase_id: str | None = None) -> SpeakResult: ...
        # POST /speak {"camera","holder":"owner_tts","generation", "text" | "phrase_id"}

class FrigateClient:
    def __init__(self, http: httpx.AsyncClient, settings: Settings) -> None: ...
    async def snapshot(self, event_id: str) -> bytes: ...   # GET {frigate_url}/api/events/<id>/snapshot.jpg?bbox=1
    async def clip(self, event_id: str) -> bytes: ...       # GET {frigate_url}/api/events/<id>/clip.mp4

@dataclass(frozen=True)
class Services:
    core: CoreClient
    voice: VoiceClient
    frigate: FrigateClient

def build_services(settings: Settings, http: httpx.AsyncClient) -> Services: ...
```

Reglas obligatorias:

- La URL se arma siempre como `settings.<servicio>_url + ruta fija`; el único trozo variable es un id que **antes**
  pasó `fullmatch` de su regex de `contracts.py`. Un id inválido lanza `ValueError` **sin** salir a la red.
- core y voice: cabecera `Authorization: Bearer <SENTINEL_INTERNAL_TOKEN>`. Frigate: **sin** `Authorization`.
- Respuesta no 2xx → `UpstreamError(servicio, status)`. `httpx.HTTPError` → `UpstreamError(servicio, None)`.
  JSON inválido, cuerpo > `MAX_JSON_BYTES` o cuerpo que no valida contra su modelo → `UpstreamError`.
- `speak`: exactamente uno de `text` / `phrase_id`; `text` de 1 a 200 caracteres; si no, `ValueError` sin red.
- `live_url` / `url`: `str`, ≤ 512, sin espacios, y debe empezar por `https://{settings.pwa_host}/live/`
  (en `live_link`, por `https://{settings.pwa_host}/live/{camera}?t=`); si no, `UpstreamError("core", 200)`.
- Frigate: descarga con `http.stream("GET", …)` dentro de `asyncio.timeout(<plazo total>)`
  (`snapshot_timeout_s` / `clip_timeout_s`); estado ≠ 200 o `content-type` que no empiece por `image/jpeg`
  (snapshot) o `video/mp4` (clip) → `UpstreamError`; `Content-Length` declarado mayor que el tope → `TooLargeError`
  sin leer el cuerpo; si no hay `Content-Length`, cortar con `TooLargeError` en cuanto lo leído pase el tope
  (`snapshot_max_bytes` / `clip_max_bytes`); cuerpo vacío → `UpstreamError`; `TimeoutError` → `UpstreamError`.
- Nada de este módulo registra URLs con token, cuerpos ni el token interno.

**Test (escribir primero, completo):**

`services/bot/tests/test_clients.py`:

````python
from __future__ import annotations

import asyncio
import json
from collections.abc import AsyncIterator

import httpx
import pytest
import respx

from sentinel_bot.clients import (
    Services,
    TooLargeError,
    UpstreamError,
    build_http_client,
    build_services,
)
from sentinel_bot.config import Settings, get_settings

ALERT_ID = "0123456789abcdef0123456789abcdef"
EVENT_ID = "1763781000.123456-abc123"
BEARER = "Bearer " + "t" * 40
STATE = {
    "mode": "night",
    "floor": {"holder": "idle", "generation": 4, "camera": None, "expires_at": None},
    "cameras": [{"id": "porton", "name": "Portón"}],
    "relays": [{"id": "sirena", "name": "Sirena", "kind": "pulse"}],
    "phrases": [{"id": "paquete", "text": "Hola"}],
}
FLOOR = {
    "holder": "owner",
    "generation": 7,
    "camera": "porton",
    "expires_at": "2026-11-22T03:10:30Z",
}


@pytest.fixture
def router() -> AsyncIterator[respx.MockRouter]:  # type: ignore[misc]
    with respx.mock(assert_all_called=False, assert_all_mocked=True) as mock:
        yield mock


@pytest.fixture
async def services(settings: Settings, router: respx.MockRouter) -> AsyncIterator[Services]:
    async with build_http_client(settings) as http:
        yield build_services(settings, http)


def body(route: respx.Route) -> object:
    return json.loads(route.calls.last.request.content)


def test_cliente_http_ignora_proxy_y_no_sigue_redirecciones(settings: Settings) -> None:
    http = build_http_client(settings)
    assert http.trust_env is False
    assert http.follow_redirects is False
    assert http.timeout.read == settings.http_timeout_s


async def test_state_manda_bearer_y_valida_el_cuerpo(
    services: Services, router: respx.MockRouter
) -> None:
    route = router.get("http://core:8080/api/state").respond(200, json=STATE)
    state = await services.core.state()
    assert state.mode == "night"
    assert route.calls.last.request.headers["authorization"] == BEARER
    assert services.core.last_state == state


async def test_state_fuera_de_contrato_es_error_de_core(
    services: Services, router: respx.MockRouter
) -> None:
    router.get("http://core:8080/api/state").respond(200, json={**STATE, "mode": "raro"})
    with pytest.raises(UpstreamError):
        await services.core.state()


@pytest.mark.parametrize("status", [401, 404, 409, 422, 500])
async def test_estado_http_no_2xx_se_propaga_con_su_codigo(
    services: Services, router: respx.MockRouter, status: int
) -> None:
    router.put("http://core:8080/api/mode").respond(status, json={"detail": "x"})
    with pytest.raises(UpstreamError) as info:
        await services.core.set_mode("home")
    assert info.value.status == status


async def test_core_caido_es_error_sin_codigo(services: Services, router: respx.MockRouter) -> None:
    router.get("http://core:8080/api/state").mock(side_effect=httpx.ConnectError("x"))
    with pytest.raises(UpstreamError) as info:
        await services.core.state()
    assert info.value.status is None


async def test_set_mode_firma_como_telegram(services: Services, router: respx.MockRouter) -> None:
    route = router.put("http://core:8080/api/mode").respond(200, json={"mode": "home"})
    await services.core.set_mode("home")
    assert body(route) == {"mode": "home", "by": "telegram"}


async def test_alert_action_arma_el_cuerpo_del_contrato(
    services: Services, router: respx.MockRouter
) -> None:
    route = router.post(f"http://core:8080/api/alerts/{ALERT_ID}/action").respond(
        200, json={"ok": True}
    )
    assert await services.core.alert_action(ALERT_ID, "phrase", phrase_id="paquete") is None
    assert body(route) == {"action": "phrase", "phrase_id": "paquete"}
    assert await services.core.alert_action(ALERT_ID, "relay", relay_id="sirena") is None
    assert body(route) == {"action": "relay", "relay_id": "sirena"}
    assert await services.core.alert_action(ALERT_ID, "dismiss") is None
    assert body(route) == {"action": "dismiss"}


async def test_takeover_devuelve_live_url_solo_si_es_de_la_pwa(
    services: Services, router: respx.MockRouter
) -> None:
    route = router.post(f"http://core:8080/api/alerts/{ALERT_ID}/action")
    route.respond(
        200, json={"ok": True, "live_url": "https://casa.tailnet.ts.net/live/porton?t=abc"}
    )
    url = await services.core.alert_action(ALERT_ID, "takeover")
    assert url == "https://casa.tailnet.ts.net/live/porton?t=abc"
    for malo in (
        "https://evil.example/live/porton?t=abc",
        "http://casa.tailnet.ts.net/live/porton?t=abc",
        "https://casa.tailnet.ts.net.evil.example/live/porton?t=abc",
        "https://casa.tailnet.ts.net/live/porton?t=a b",
        123,
    ):
        route.respond(200, json={"ok": True, "live_url": malo})
        with pytest.raises(UpstreamError):
            await services.core.alert_action(ALERT_ID, "takeover")


@pytest.mark.parametrize("alert_id", ["../state", "0123", ALERT_ID.upper(), ALERT_ID + "/x"])
async def test_alert_id_invalido_no_sale_a_la_red(
    services: Services, router: respx.MockRouter, alert_id: str
) -> None:
    with pytest.raises(ValueError):
        await services.core.alert_action(alert_id, "dismiss")
    assert len(router.calls) == 0


async def test_relay_toggle_y_pulse(services: Services, router: respx.MockRouter) -> None:
    route = router.post("http://core:8080/api/relays/luz_patio").respond(200, json={})
    await services.core.relay("luz_patio", "on")
    assert body(route) == {"state": "on"}
    await services.core.relay("luz_patio", None)
    assert body(route) == {}
    with pytest.raises(ValueError):
        await services.core.relay("../mode", "on")


async def test_piso_de_audio_acquire_y_release(
    services: Services, router: respx.MockRouter
) -> None:
    acquire = router.post("http://core:8080/api/audio/floor/acquire").respond(200, json=FLOOR)
    release = router.post("http://core:8080/api/audio/floor/release").respond(200, json=FLOOR)
    floor = await services.core.acquire_floor("porton")
    assert floor.generation == 7
    assert body(acquire) == {"holder": "owner", "camera": "porton", "ttl_s": 30}
    await services.core.release_floor(7)
    assert body(release) == {"holder": "owner", "generation": 7}
    with pytest.raises(ValueError):
        await services.core.acquire_floor("porton", ttl_s=601)


async def test_live_link_valida_host_y_camara(services: Services, router: respx.MockRouter) -> None:
    route = router.post("http://core:8080/api/live-links")
    route.respond(
        200, json={"url": "https://casa.tailnet.ts.net/live/porton?t=tok", "expires_at": "x"}
    )
    assert (
        await services.core.live_link("porton") == "https://casa.tailnet.ts.net/live/porton?t=tok"
    )
    assert body(route) == {"camera": "porton"}
    route.respond(200, json={"url": "https://casa.tailnet.ts.net/live/patio?t=tok"})
    with pytest.raises(UpstreamError):
        await services.core.live_link("porton")
    with pytest.raises(ValueError):
        await services.core.live_link("Porton")


async def test_speak_manda_owner_tts_con_generacion(
    services: Services, router: respx.MockRouter
) -> None:
    route = router.post("http://voice:8081/speak").respond(
        202, json={"utterance_id": "u1", "cached": True, "synth_ms": 12}
    )
    result = await services.voice.speak("porton", 7, phrase_id="paquete")
    assert (result.cached, result.synth_ms) == (True, 12)
    assert body(route) == {
        "camera": "porton",
        "holder": "owner_tts",
        "generation": 7,
        "phrase_id": "paquete",
    }
    assert route.calls.last.request.headers["authorization"] == BEARER
    await services.voice.speak("porton", 7, text="hola")
    assert body(route) == {
        "camera": "porton",
        "holder": "owner_tts",
        "generation": 7,
        "text": "hola",
    }


async def test_speak_rechaza_texto_largo_o_ambiguo_sin_salir_a_la_red(
    services: Services, router: respx.MockRouter
) -> None:
    for kwargs in (
        {"text": "x" * 201},
        {"text": ""},
        {},
        {"text": "hola", "phrase_id": "paquete"},
        {"phrase_id": "../x"},
    ):
        with pytest.raises(ValueError):
            await services.voice.speak("porton", 7, **kwargs)  # type: ignore[arg-type]
    assert len(router.calls) == 0


async def test_snapshot_va_al_host_fijo_con_bbox_y_sin_token(
    services: Services, router: respx.MockRouter
) -> None:
    route = router.get(f"http://frigate:5000/api/events/{EVENT_ID}/snapshot.jpg").respond(
        200, content=b"\xff\xd8jpeg", headers={"content-type": "image/jpeg"}
    )
    assert await services.frigate.snapshot(EVENT_ID) == b"\xff\xd8jpeg"
    request = route.calls.last.request
    assert request.url.params["bbox"] == "1"
    assert "authorization" not in request.headers


@pytest.mark.parametrize(
    "event_id",
    ["../../config", f"{EVENT_ID}/../x", f"{EVENT_ID}?a=1", "1.2-ABC", "@evil.example/x", ""],
)
async def test_event_id_invalido_no_sale_a_la_red(
    services: Services, router: respx.MockRouter, event_id: str
) -> None:
    with pytest.raises(ValueError):
        await services.frigate.snapshot(event_id)
    with pytest.raises(ValueError):
        await services.frigate.clip(event_id)
    assert len(router.calls) == 0


async def test_snapshot_con_404_o_tipo_inesperado_es_error(
    services: Services, router: respx.MockRouter
) -> None:
    route = router.get(f"http://frigate:5000/api/events/{EVENT_ID}/snapshot.jpg")
    route.respond(404, json={"success": False})
    with pytest.raises(UpstreamError):
        await services.frigate.snapshot(EVENT_ID)
    route.respond(200, content=b"<html>", headers={"content-type": "text/html"})
    with pytest.raises(UpstreamError):
        await services.frigate.snapshot(EVENT_ID)
    route.respond(200, content=b"", headers={"content-type": "image/jpeg"})
    with pytest.raises(UpstreamError):
        await services.frigate.snapshot(EVENT_ID)


async def test_snapshot_respeta_el_tope_de_bytes(
    monkeypatch: pytest.MonkeyPatch, router: respx.MockRouter
) -> None:
    monkeypatch.setenv("SNAPSHOT_MAX_BYTES", "10")
    get_settings.cache_clear()
    settings = get_settings()
    route = router.get(f"http://frigate:5000/api/events/{EVENT_ID}/snapshot.jpg")
    async with build_http_client(settings) as http:
        frigate = build_services(settings, http).frigate
        route.respond(200, content=b"x" * 11, headers={"content-type": "image/jpeg"})
        with pytest.raises(TooLargeError):
            await frigate.snapshot(EVENT_ID)

        async def gotas() -> AsyncIterator[bytes]:
            for _ in range(11):
                yield b"x"

        # Sin Content-Length: el tope se aplica mientras se lee.
        route.mock(
            return_value=httpx.Response(
                200, content=gotas(), headers={"content-type": "image/jpeg"}
            )
        )
        with pytest.raises(TooLargeError):
            await frigate.snapshot(EVENT_ID)


async def test_snapshot_lento_corta_por_plazo_total(
    monkeypatch: pytest.MonkeyPatch, router: respx.MockRouter
) -> None:
    monkeypatch.setenv("SNAPSHOT_TIMEOUT_S", "0.05")
    get_settings.cache_clear()
    settings = get_settings()

    async def lento(request: httpx.Request) -> httpx.Response:
        await asyncio.sleep(5)
        return httpx.Response(200, content=b"x", headers={"content-type": "image/jpeg"})

    router.get(f"http://frigate:5000/api/events/{EVENT_ID}/snapshot.jpg").mock(side_effect=lento)
    async with build_http_client(settings) as http:
        frigate = build_services(settings, http).frigate
        inicio = asyncio.get_running_loop().time()
        with pytest.raises(UpstreamError):
            await frigate.snapshot(EVENT_ID)
        assert asyncio.get_running_loop().time() - inicio < 1.0


async def test_clip_descarga_mp4_y_respeta_el_tope(
    monkeypatch: pytest.MonkeyPatch, router: respx.MockRouter
) -> None:
    monkeypatch.setenv("CLIP_MAX_BYTES", "8")
    get_settings.cache_clear()
    settings = get_settings()
    route = router.get(f"http://frigate:5000/api/events/{EVENT_ID}/clip.mp4")
    async with build_http_client(settings) as http:
        frigate = build_services(settings, http).frigate
        route.respond(200, content=b"12345678", headers={"content-type": "video/mp4"})
        assert await frigate.clip(EVENT_ID) == b"12345678"
        route.respond(200, content=b"123456789", headers={"content-type": "video/mp4"})
        with pytest.raises(TooLargeError):
            await frigate.clip(EVENT_ID)
````

**Verificación:**

```bash
bash $S/verificar.sh bot 2 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_clients.py'
# esperado: ImportError de sentinel_bot.clients → verificar.sh sale 0
bash $S/verificar.sh bot 2 'cd services/bot && uv run --extra dev pytest -q tests/test_config.py tests/test_contracts.py tests/test_clients.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
# esperado: "97 passed", "All checks passed!", "Success: no issues found"
```

**Criterios de aceptación:** 32 tests de `test_clients.py` en verde; ningún id inválido produce tráfico; el token
interno nunca viaja a Frigate; topes y plazo total probados.

**Commit:** `git add services/bot && git commit --only -m "bot: clientes de core, voice y Frigate con hosts fijos, topes y plazos" -- services/bot`

## Tarea 3 — Aplicación de Telegram: guardia de autorización y menú «🏠 Mi Casa»

**Archivos:** `services/bot/src/sentinel_bot/ui.py` (nuevo), `services/bot/src/sentinel_bot/bot.py` (nuevo),
`services/bot/tests/fakes.py` (nuevo, versión definitiva: no se vuelve a tocar), `services/bot/tests/test_menu.py` (nuevo).

`ui.py` — constantes exactas y constructores de teclado (sin `parse_mode` en ningún lado):

```python
TZ = ZoneInfo("America/Santiago")
HOME_BUTTON = "🏠 Mi Casa"
MODE_LABELS: dict[Mode, str] = {
    "armed_away": "🛡️ Armado (Fuera)",
    "night": "🌙 Noche",
    "home": "🏠 En Casa (Desarmado)",
}  # este orden es el orden de los botones
BTN_BOT = "🤖 Activar Bot (Mi Voz Clonada)"
BTN_PHRASE = "🗣️ Mensaje Rápido (Voz Clonada)"
BTN_TAKEOVER = "🎙️ TOMAR CONTROL (Hablar en Vivo)"
BTN_RELAY = "🚨 Encender Luz / Sirena (MQTT)"
BTN_DISMISS = "✅ Falsa Alarma / Ignorar"

def persistent_keyboard() -> ReplyKeyboardMarkup: ...
    # ReplyKeyboardMarkup([[HOME_BUTTON]], resize_keyboard=True, is_persistent=True)
def main_menu() -> InlineKeyboardMarkup: ...
    # un botón por fila: m:st (estado), m:md (cambiar modo), m:cm (cámaras), m:rl (relés), m:ph (frases rápidas)
def modes_menu() -> InlineKeyboardMarkup: ...          # 3 filas m:ms:<modo> en el orden de MODE_LABELS + «volver» (m:home)
def cameras_menu(state: State, op: str) -> InlineKeyboardMarkup: ...   # una fila por cámara m:<op>:<id> + volver
def relays_menu(state: State) -> InlineKeyboardMarkup: ...
    # toggle: fila con dos botones m:rs:<id>:on y m:rs:<id>:off · pulse: un botón m:rs:<id>:pulse · + volver
def phrases_menu(state: State) -> InlineKeyboardMarkup: ...    # una fila por frase (texto recortado a 60) m:pp:<id> + volver
def url_button(text: str, url: str) -> InlineKeyboardMarkup: ...
def state_text(state: State) -> str: ...
    # incluye MODE_LABELS[mode] y el piso: "libre" si idle; "César (<camera>)" si owner; "bot (<camera>)" si bot
```

`bot.py`:

```python
ALLOWED_UPDATES = ["message", "callback_query"]
App = Application[Any, Any, Any, Any, Any, Any]

def build_application(settings: Settings, services: Services, *,
                      request: BaseRequest | None = None) -> App: ...
```

- `build_application`: `ApplicationBuilder().token(<token>)`; si llega `request` (doble de pruebas) se usa
  `.request(request).updater(None)`; en producción, sin `request`, queda el `Updater` por defecto.
- **Guardia** (lo primero que se registra): `app.add_handler(TypeHandler(Update, guard), group=-1)`. `guard` lanza
  `ApplicationHandlerStop` si `update.effective_chat is None` o su `id` no está en
  `settings.telegram_allowed_chat_ids`. No responde, no hace `answerCallbackQuery`, no registra el contenido.
  Se autoriza el **chat**, no la persona: César escribiendo desde otro chat también se ignora.
- Handlers (grupo 0): `CommandHandler(["start", "casa"], home)`, `MessageHandler(filters.Text([HOME_BUTTON]), home)`,
  `CallbackQueryHandler(callback)`. `home` manda dos mensajes al chat: uno con `persistent_keyboard()` y otro con
  el título «🏠 Mi Casa» y `main_menu()`; **no** llama a core.
- `callback`: `decode(query.data)`; si es `None` → `query.answer("Opción no válida.")` y nada más (ni core).
  Operaciones de menú de esta tarea:
  - `home` → edita el mensaje al menú principal. `md` → edita a `modes_menu()` (sin llamar a core).
  - `ms:<modo>` → `core.set_mode(modo)`, luego `core.state()` y edita el mensaje a `state_text` + `main_menu()`.
  - `st` → `core.state()` y edita a `state_text` + `main_menu()`.
  - `cm` → `core.state()` y edita a `cameras_menu(state, "cl")`.
  - `cl:<id>` → `core.state()`; si la cámara no está en el estado → `answer("Opción no válida.")` sin más llamadas;
    si está → `core.live_link(id)` y **mensaje nuevo** cuyo único botón es de tipo URL con ese enlace (el token
    `?t=` nunca va en el texto).
  - `rl` → `core.state()` y edita a `relays_menu(state)`.
  - `rs:<id>:<on|off|pulse>` → `core.state()`; el relé debe existir **y** la orden debe corresponder a su `kind`
    (`on`/`off` solo para `toggle`, `pulse` solo para `pulse`); si no → «Opción no válida.» sin llamar a
    `/api/relays`. Si sí → `core.relay(id, "on"|"off")` o `core.relay(id, None)`.
  - cualquier operación aún no implementada (frases y alertas llegan en las tareas 4 y 5) → «Opción no válida.».
- Toda rama termina con **exactamente un** `query.answer(...)`. `UpstreamError` → `query.answer(<aviso>,
  show_alert=True)` y no se edita ni se manda nada más.
- Al editar, `BadRequest` cuyo mensaje contiene `not modified` se ignora (no es fallo: `answer` normal).
- `app.add_error_handler(...)`: registra solo `type(error).__name__` (nunca el mensaje de la excepción).

**Tests (escribir primero, completos).** `tests/fakes.py` es el doble de la API de Telegram
(`FakeTelegram(BaseRequest)`), el arnés (`harness`) con `respx` para core/voice/Frigate y el broker MQTT en
memoria (`FakeMqtt`, que usan las tareas 5 y 6):

`services/bot/tests/fakes.py`:

````python
"""Dobles compartidos: API de Telegram en memoria y constructores de updates."""

from __future__ import annotations

import asyncio
import itertools
import json
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from dataclasses import dataclass, field
from typing import Any

import httpx
import respx
from telegram import Update
from telegram.request import BaseRequest, RequestData

from sentinel_bot.bot import build_application
from sentinel_bot.clients import Services, build_http_client, build_services
from sentinel_bot.config import Settings

OWNER = 1001
STRANGER = 6660
ALERT_ID = "0123456789abcdef0123456789abcdef"
EVENT_ID = "1763781000.123456-abc123"
STATE: dict[str, Any] = {
    "mode": "night",
    "floor": {"holder": "idle", "generation": 4, "camera": None, "expires_at": None},
    "cameras": [{"id": "porton", "name": "Portón"}, {"id": "patio", "name": "Patio"}],
    "relays": [
        {"id": "luz_patio", "name": "Luz patio", "kind": "toggle"},
        {"id": "sirena", "name": "Sirena", "kind": "pulse"},
    ],
    "phrases": [
        {"id": "paquete", "text": "Hola, deja el paquete en la reja, gracias."},
        {"id": "retirese", "text": "Propiedad monitoreada, por favor retírese."},
    ],
}
FLOOR = {
    "holder": "owner",
    "generation": 7,
    "camera": "porton",
    "expires_at": "2026-11-22T03:10:30Z",
}
ALERT: dict[str, Any] = {
    "alert_id": ALERT_ID,
    "event_id": EVENT_ID,
    "camera": "porton",
    "label": "person",
    "zones": ["porton", "antejardin"],
    "score": 0.87,
    "mode": "night",
    "created_at": "2026-11-22T03:10:00Z",
    "has_snapshot": True,
}
_ids = itertools.count(1)


@dataclass
class Call:
    method: str
    params: dict[str, Any]
    files: dict[str, bytes] = field(default_factory=dict)
    result: Any = None

    @property
    def chat_id(self) -> int:
        return int(self.params["chat_id"])

    @property
    def buttons(self) -> list[dict[str, Any]]:
        markup = self.params.get("reply_markup") or {}
        return [b for row in markup.get("inline_keyboard", []) for b in row]

    @property
    def button_texts(self) -> list[str]:
        return [b["text"] for b in self.buttons]


class FakeTelegram(BaseRequest):
    """Sustituye el transporte HTTP de python-telegram-bot: nada sale a la red."""

    def __init__(self) -> None:
        self.calls: list[Call] = []
        self.failures: dict[str, tuple[int, str]] = {}

    @property
    def read_timeout(self) -> float | None:
        return 1.0

    async def initialize(self) -> None:
        return None

    async def shutdown(self) -> None:
        return None

    def fail(self, method: str, description: str = "Bad Request: fallo simulado") -> None:
        self.failures[method] = (400, description)

    def sent(self, *methods: str) -> list[Call]:
        return [c for c in self.calls if c.method in methods]

    async def do_request(  # type: ignore[override]
        self, url: str, method: str, request_data: RequestData | None = None, **_: Any
    ) -> tuple[int, bytes]:
        api_method = url.rsplit("/", 1)[1]
        params: dict[str, Any] = dict(request_data.parameters) if request_data else {}
        files: dict[str, bytes] = {}
        if request_data is not None and request_data.contains_files:
            for name, (_fname, content, _mime) in request_data.multipart_data.items():
                files[name] = content if isinstance(content, bytes) else content.read()
        if api_method == "getMe":
            result: Any = {"id": 42, "is_bot": True, "first_name": "Casa", "username": "casa_bot"}
        else:
            call = Call(api_method, params, files)
            self.calls.append(call)
            if api_method in self.failures:
                status, description = self.failures[api_method]
                error = {"ok": False, "error_code": status, "description": description}
                return status, json.dumps(error).encode()
            if api_method in {"sendMessage", "sendPhoto", "sendVideo", "editMessageText"}:
                result = {
                    "message_id": next(_ids),
                    "date": 1763781000,
                    "chat": {"id": int(params["chat_id"]), "type": "private"},
                }
            else:
                result = True
            call.result = result
        return 200, json.dumps({"ok": True, "result": result}).encode()


@dataclass
class Harness:
    tg: FakeTelegram
    app: Any
    services: Services
    router: respx.MockRouter
    settings: Settings

    async def message(self, text: str, chat_id: int = OWNER) -> None:
        data: dict[str, Any] = {
            "message_id": next(_ids),
            "date": 1763781000,
            "chat": {"id": chat_id, "type": "private"},
            "from": {"id": chat_id, "is_bot": False, "first_name": "X"},
            "text": text,
        }
        if text.startswith("/"):
            length = len(text.split()[0])
            data["entities"] = [{"type": "bot_command", "offset": 0, "length": length}]
        await self._process({"update_id": next(_ids), "message": data})

    async def press(self, data: str, chat_id: int = OWNER, message_id: int = 500) -> None:
        await self._process(
            {
                "update_id": next(_ids),
                "callback_query": {
                    "id": str(next(_ids)),
                    "chat_instance": "ci",
                    "from": {"id": chat_id, "is_bot": False, "first_name": "X"},
                    "data": data,
                    "message": {
                        "message_id": message_id,
                        "date": 1763781000,
                        "chat": {"id": chat_id, "type": "private"},
                        "text": "previo",
                    },
                },
            }
        )

    async def raw(self, update: dict[str, Any]) -> None:
        await self._process({"update_id": next(_ids), **update})

    async def _process(self, payload: dict[str, Any]) -> None:
        update = Update.de_json(payload, self.app.bot)
        assert update is not None
        await self.app.process_update(update)

    def json_of(self, route: respx.Route, index: int = -1) -> Any:
        return json.loads(route.calls[index].request.content)

    def answers(self) -> list[Call]:
        return self.tg.sent("answerCallbackQuery")

    def http_paths(self) -> list[str]:
        return [f"{c.request.method} {c.request.url.path}" for c in self.router.calls]


@asynccontextmanager
async def harness(settings: Settings):  # type: ignore[no-untyped-def]
    with respx.mock(assert_all_called=False, assert_all_mocked=True) as router:
        async with build_http_client(settings) as http:
            services = build_services(settings, http)
            tg = FakeTelegram()
            app = build_application(settings, services, request=tg)
            await app.initialize()
            try:
                yield Harness(tg, app, services, router, settings)
            finally:
                await app.shutdown()


def mock_state(router: respx.MockRouter, **overrides: Any) -> respx.Route:
    return router.get("http://core:8080/api/state").respond(200, json={**STATE, **overrides})


def down(route: respx.Route) -> None:
    route.mock(side_effect=httpx.ConnectError("caído"))


class FakeMqtt:
    """Broker en memoria: lo publicado sale por `messages()` en orden."""

    def __init__(self) -> None:
        self._queue: asyncio.Queue[tuple[str, bytes] | None] = asyncio.Queue()

    def publish(self, topic: str, payload: Any) -> None:
        raw = payload if isinstance(payload, bytes) else json.dumps(payload).encode()
        self._queue.put_nowait((topic, raw))

    def close(self) -> None:
        self._queue.put_nowait(None)

    async def messages(self) -> AsyncIterator[tuple[str, bytes]]:
        while (item := await self._queue.get()) is not None:
            yield item
````

`services/bot/tests/test_menu.py`:

````python
from __future__ import annotations

from collections.abc import AsyncIterator

import pytest

from sentinel_bot.callbacks import encode_menu
from sentinel_bot.config import Settings
from tests.fakes import OWNER, STRANGER, Harness, down, harness, mock_state


@pytest.fixture
async def h(settings: Settings) -> AsyncIterator[Harness]:
    async with harness(settings) as built:
        yield built


# --- autorización: silencio total para cualquier chat fuera de la lista ---------


@pytest.mark.parametrize("texto", ["/start", "/casa", "🏠 Mi Casa", "/decir porton hola", "hola"])
async def test_chat_no_autorizado_se_ignora_sin_responder(h: Harness, texto: str) -> None:
    await h.message(texto, chat_id=STRANGER)
    assert h.tg.calls == []
    assert len(h.router.calls) == 0


@pytest.mark.parametrize(
    "data", [encode_menu("st"), encode_menu("ms", "home"), encode_menu("rs", "sirena", "pulse")]
)
async def test_callback_de_chat_no_autorizado_no_se_contesta_ni_ejecuta(
    h: Harness, data: str
) -> None:
    await h.press(data, chat_id=STRANGER)
    assert h.tg.calls == []
    assert len(h.router.calls) == 0


async def test_update_sin_chat_se_ignora(h: Harness) -> None:
    await h.raw(
        {
            "inline_query": {
                "id": "1",
                "from": {"id": OWNER, "is_bot": False, "first_name": "X"},
                "query": "x",
                "offset": "",
            }
        }
    )
    assert h.tg.calls == []


async def test_usuario_autorizado_en_un_grupo_ajeno_se_ignora(h: Harness) -> None:
    # Autoriza el chat, no la persona: César escribiendo desde otro chat no opera nada.
    await h.raw(
        {
            "message": {
                "message_id": 1,
                "date": 1763781000,
                "chat": {"id": -100777, "type": "supergroup", "title": "otro"},
                "from": {"id": OWNER, "is_bot": False, "first_name": "César"},
                "text": "/casa",
                "entities": [{"type": "bot_command", "offset": 0, "length": 5}],
            }
        }
    )
    assert h.tg.calls == []


# --- menú -------------------------------------------------------------------


@pytest.mark.parametrize("texto", ["/start", "/casa", "🏠 Mi Casa"])
async def test_mi_casa_muestra_boton_persistente_y_menu(h: Harness, texto: str) -> None:
    await h.message(texto)
    enviados = h.tg.sent("sendMessage")
    assert [c.chat_id for c in enviados] == [OWNER, OWNER]
    teclado = enviados[0].params["reply_markup"]
    assert teclado["keyboard"] == [[{"text": "🏠 Mi Casa"}]]
    assert teclado["is_persistent"] is True and teclado["resize_keyboard"] is True
    datos = {b["callback_data"] for b in enviados[1].buttons}
    assert {encode_menu(op) for op in ("st", "md", "cm", "rl", "ph")} <= datos
    assert len(h.router.calls) == 0


async def test_estado_muestra_modo_y_piso_desde_core(h: Harness) -> None:
    mock_state(
        h.router,
        mode="armed_away",
        floor={"holder": "owner", "generation": 9, "camera": "porton", "expires_at": None},
    )
    await h.press(encode_menu("st"))
    (edit,) = h.tg.sent("editMessageText")
    assert "🛡️ Armado (Fuera)" in edit.params["text"]
    assert "César (porton)" in edit.params["text"]
    assert len(h.answers()) == 1


async def test_estado_con_piso_libre(h: Harness) -> None:
    mock_state(h.router)
    await h.press(encode_menu("st"))
    (edit,) = h.tg.sent("editMessageText")
    assert "🌙 Noche" in edit.params["text"] and "libre" in edit.params["text"]


async def test_submenu_de_modos_trae_las_tres_etiquetas(h: Harness) -> None:
    await h.press(encode_menu("md"))
    (edit,) = h.tg.sent("editMessageText")
    assert edit.button_texts[:3] == ["🛡️ Armado (Fuera)", "🌙 Noche", "🏠 En Casa (Desarmado)"]
    assert [b["callback_data"] for b in edit.buttons[:3]] == [
        encode_menu("ms", "armed_away"),
        encode_menu("ms", "night"),
        encode_menu("ms", "home"),
    ]


async def test_cambiar_modo_llama_a_core_como_telegram(h: Harness) -> None:
    ruta = h.router.put("http://core:8080/api/mode").respond(200, json={"mode": "home"})
    mock_state(h.router, mode="home")
    await h.press(encode_menu("ms", "home"))
    assert h.json_of(ruta) == {"mode": "home", "by": "telegram"}
    (edit,) = h.tg.sent("editMessageText")
    assert "🏠 En Casa (Desarmado)" in edit.params["text"]


async def test_camaras_lista_las_de_core_y_manda_el_enlace_como_boton_url(h: Harness) -> None:
    mock_state(h.router)
    enlace = h.router.post("http://core:8080/api/live-links").respond(
        200, json={"url": "https://casa.tailnet.ts.net/live/patio?t=tok", "expires_at": "x"}
    )
    await h.press(encode_menu("cm"))
    (edit,) = h.tg.sent("editMessageText")
    assert [b["callback_data"] for b in edit.buttons[:2]] == [
        encode_menu("cl", "porton"),
        encode_menu("cl", "patio"),
    ]
    await h.press(encode_menu("cl", "patio"))
    assert h.json_of(enlace) == {"camera": "patio"}
    (msg,) = h.tg.sent("sendMessage")
    assert msg.chat_id == OWNER
    assert msg.buttons == [
        {"text": msg.buttons[0]["text"], "url": "https://casa.tailnet.ts.net/live/patio?t=tok"}
    ]
    # El token de un solo uso viaja solo en el botón, nunca en el texto.
    assert "tok" not in msg.params["text"]


async def test_enlace_que_no_es_de_la_pwa_no_se_manda(h: Harness) -> None:
    mock_state(h.router)
    h.router.post("http://core:8080/api/live-links").respond(
        200, json={"url": "https://evil.example/live/patio?t=tok"}
    )
    await h.press(encode_menu("cl", "patio"))
    assert h.tg.sent("sendMessage") == []
    assert h.answers()[0].params.get("show_alert") is True


async def test_reles_toggle_ofrece_encender_y_apagar_y_pulse_un_boton(h: Harness) -> None:
    mock_state(h.router)
    await h.press(encode_menu("rl"))
    (edit,) = h.tg.sent("editMessageText")
    datos = [b["callback_data"] for b in edit.buttons]
    assert encode_menu("rs", "luz_patio", "on") in datos
    assert encode_menu("rs", "luz_patio", "off") in datos
    assert encode_menu("rs", "sirena", "pulse") in datos
    assert encode_menu("rs", "sirena", "on") not in datos


async def test_rele_toggle_y_pulse_llaman_a_core(h: Harness) -> None:
    mock_state(h.router)
    luz = h.router.post("http://core:8080/api/relays/luz_patio").respond(200, json={})
    sirena = h.router.post("http://core:8080/api/relays/sirena").respond(200, json={})
    await h.press(encode_menu("rs", "luz_patio", "off"))
    assert h.json_of(luz) == {"state": "off"}
    await h.press(encode_menu("rs", "sirena", "pulse"))
    assert h.json_of(sirena) == {}
    assert len(h.answers()) == 2


# --- callback_data manipulado ------------------------------------------------


@pytest.mark.parametrize(
    "data",
    [
        "m:ms:apagado",
        "m:cl:../../etc",
        "m:rs:sirena:explotar",
        "cualquier cosa",
        "m:st:extra",
        "a:AAAAAAAAAAAAAAAAAAAAAA:x",
    ],
)
async def test_callback_mal_formado_se_rechaza_sin_tocar_core(h: Harness, data: str) -> None:
    await h.press(data)
    assert len(h.router.calls) == 0
    assert [c.method for c in h.tg.calls] == ["answerCallbackQuery"]


@pytest.mark.parametrize(
    "data",
    [
        encode_menu("cl", "garage"),  # cámara bien formada pero ausente en core
        encode_menu("rs", "porton_auto", "on"),  # relé inexistente
        encode_menu("rs", "sirena", "on"),  # relé pulse tratado como toggle
        encode_menu("rs", "luz_patio", "pulse"),  # relé toggle tratado como pulse
    ],
)
async def test_callback_bien_formado_pero_ajeno_al_estado_de_core_no_ejecuta(
    h: Harness, data: str
) -> None:
    mock_state(h.router)
    await h.press(data)
    assert h.http_paths() == ["GET /api/state"]
    assert [c.method for c in h.tg.calls] == ["answerCallbackQuery"]


# --- fallos ------------------------------------------------------------------


async def test_core_caido_se_avisa_y_no_revienta(h: Harness) -> None:
    down(h.router.get("http://core:8080/api/state"))
    await h.press(encode_menu("st"))
    (respuesta,) = h.answers()
    assert respuesta.params.get("show_alert") is True
    assert h.tg.sent("editMessageText") == []


async def test_editar_sin_cambios_no_es_un_error(h: Harness) -> None:
    mock_state(h.router)
    h.tg.fail("editMessageText", "Bad Request: message is not modified")
    await h.press(encode_menu("st"))
    (respuesta,) = h.answers()
    assert respuesta.params.get("show_alert") is None
````

**Verificación:**

```bash
bash $S/verificar.sh bot 3 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_menu.py'
# esperado: ImportError de sentinel_bot.bot → verificar.sh sale 0
bash $S/verificar.sh bot 3 'cd services/bot && uv run --extra dev pytest -q tests/test_config.py tests/test_contracts.py tests/test_clients.py tests/test_menu.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
# esperado: "130 passed", "All checks passed!", "Success: no issues found"
```

**Criterios de aceptación:** 33 tests de `test_menu.py` en verde; un chat fuera de la lista no provoca **ninguna**
llamada a Telegram ni a core (ni a `/start`, ni a un callback); callback manipulado no llega a core o, si está
bien formado pero no corresponde al estado de core, solo provoca el `GET /api/state` de re-validación.

**Commit:** `git add services/bot && git commit --only -m "bot: menú Mi Casa con guardia por chat_id y callbacks re-validados contra core" -- services/bot`

## Tarea 4 — Voz fuera de una alerta: frases rápidas y `/decir`

**Archivos:** `services/bot/src/sentinel_bot/speech.py` (nuevo), `services/bot/src/sentinel_bot/bot.py`
(modificar), `services/bot/tests/test_speech.py` (nuevo).

```python
# speech.py
OWNER_TTL_S = 30

async def owner_say(services: Services, camera: str, *, text: str | None = None,
                    phrase_id: str | None = None) -> SpeakResult: ...
```

`owner_say`: `floor = await core.acquire_floor(camera, 30)`; `try: return await voice.speak(camera,
floor.generation, text=…, phrase_id=…)`; `finally:` `core.release_floor(floor.generation)`. Si el `acquire` falla
no se llama a voice ni a release. Si el `release` lanza `UpstreamError` se registra (solo `status`) y **no** tapa
ni el resultado ni la excepción de `/speak`.

`bot.py`:

- `CommandHandler("decir", decir)`. Sintaxis `/decir <cámara> <texto>`. Se parte el texto del mensaje con
  `split(maxsplit=2)`; el texto se normaliza con `" ".join(texto.split())`.
  - Faltan partes, cámara que no cumple `CAMERA_RE` o texto vacío → responde el uso
    (`"Uso: /decir <cámara> <texto> (máximo 200 caracteres)."`) sin llamar a nadie.
  - Más de 200 caracteres → responde un rechazo que incluye el largo recibido y `200`, **sin llamar a nadie**.
  - Si no: `core.state()`; cámara ausente del estado → «Cámara desconocida.» y fin; presente → `owner_say(…,
    text=texto)` y responde un mensaje que incluye `synth_ms` (latencia real) y si salió de caché.
  - `UpstreamError` → un mensaje de aviso; si `status == 409`, el aviso contiene la palabra `ocupado`.
- Callbacks de menú nuevos:
  - `ph` → `core.state()`; con una sola cámara guarda su id en `context.chat_data["phrase_camera"]` y edita a
    `phrases_menu(state)`; con varias edita a `cameras_menu(state, "pc")`.
  - `pc:<id>` → `core.state()`; cámara ausente → «Opción no válida.»; presente → la guarda en `chat_data` y edita a
    `phrases_menu(state)`.
  - `pp:<id>` → `core.state()`; se exige que la cámara guardada **siga** en el estado y que la frase exista; si no →
    «Opción no válida.» sin pedir el piso; si sí → `owner_say(…, phrase_id=id)` y `answer` con la latencia.

**Test (escribir primero, completo):**

`services/bot/tests/test_speech.py`:

````python
from __future__ import annotations

from collections.abc import AsyncIterator

import pytest
import respx

from sentinel_bot.callbacks import encode_menu
from sentinel_bot.config import Settings
from tests.fakes import FLOOR, STATE, Harness, down, harness, mock_state

SPOKEN = {"utterance_id": "u1", "cached": False, "synth_ms": 1840}


@pytest.fixture
async def h(settings: Settings) -> AsyncIterator[Harness]:
    async with harness(settings) as built:
        yield built


def mock_voz(h: Harness) -> tuple[respx.Route, respx.Route, respx.Route]:
    acquire = h.router.post("http://core:8080/api/audio/floor/acquire").respond(200, json=FLOOR)
    speak = h.router.post("http://voice:8081/speak").respond(202, json=SPOKEN)
    release = h.router.post("http://core:8080/api/audio/floor/release").respond(200, json=FLOOR)
    return acquire, speak, release


SECUENCIA = [
    "GET /api/state",
    "POST /api/audio/floor/acquire",
    "POST /speak",
    "POST /api/audio/floor/release",
]


async def test_decir_sigue_la_secuencia_acquire_speak_release(h: Harness) -> None:
    mock_state(h.router)
    acquire, speak, release = mock_voz(h)
    await h.message("/decir porton   Ya voy   saliendo")
    assert h.http_paths() == SECUENCIA
    assert h.json_of(acquire) == {"holder": "owner", "camera": "porton", "ttl_s": 30}
    assert h.json_of(speak) == {
        "camera": "porton",
        "holder": "owner_tts",
        "generation": 7,
        "text": "Ya voy saliendo",
    }
    assert h.json_of(release) == {"holder": "owner", "generation": 7}
    (respuesta,) = h.tg.sent("sendMessage")
    # Texto libre: se informa la latencia real de síntesis.
    assert "1840" in respuesta.params["text"]


async def test_decir_con_200_caracteres_exactos_pasa(h: Harness) -> None:
    mock_state(h.router)
    _, speak, _ = mock_voz(h)
    await h.message("/decir porton " + "a" * 200)
    assert h.json_of(speak)["text"] == "a" * 200


async def test_decir_con_mas_de_200_caracteres_se_rechaza_sin_llamar_a_nadie(h: Harness) -> None:
    mock_voz(h)
    await h.message("/decir porton " + "a" * 201)
    assert len(h.router.calls) == 0
    (respuesta,) = h.tg.sent("sendMessage")
    assert "200" in respuesta.params["text"] and "201" in respuesta.params["text"]


@pytest.mark.parametrize(
    "texto", ["/decir", "/decir porton", "/decir porton    ", "/decir POR/TON hola"]
)
async def test_decir_mal_formado_muestra_el_uso_sin_llamar_a_nadie(h: Harness, texto: str) -> None:
    await h.message(texto)
    assert len(h.router.calls) == 0
    (respuesta,) = h.tg.sent("sendMessage")
    assert "/decir" in respuesta.params["text"]


async def test_decir_a_camara_que_core_no_conoce_no_pide_el_piso(h: Harness) -> None:
    mock_state(h.router)
    mock_voz(h)
    await h.message("/decir garage hola")
    assert h.http_paths() == ["GET /api/state"]
    assert len(h.tg.sent("sendMessage")) == 1


async def test_si_voice_falla_el_piso_se_suelta_igual(h: Harness) -> None:
    mock_state(h.router)
    _, speak, release = mock_voz(h)
    speak.respond(409, json={"detail": "generación vieja"})
    await h.message("/decir porton hola")
    assert h.http_paths() == SECUENCIA
    assert h.json_of(release) == {"holder": "owner", "generation": 7}
    (respuesta,) = h.tg.sent("sendMessage")
    assert "ocupado" in respuesta.params["text"]


async def test_si_no_hay_piso_no_se_habla_ni_se_suelta(h: Harness) -> None:
    mock_state(h.router)
    acquire, _, _ = mock_voz(h)
    down(acquire)
    await h.message("/decir porton hola")
    assert h.http_paths() == ["GET /api/state", "POST /api/audio/floor/acquire"]
    assert len(h.tg.sent("sendMessage")) == 1


async def test_release_caido_no_tapa_el_exito(h: Harness) -> None:
    mock_state(h.router)
    _, _, release = mock_voz(h)
    down(release)
    await h.message("/decir porton hola")
    (respuesta,) = h.tg.sent("sendMessage")
    assert "1840" in respuesta.params["text"]


# --- frases rápidas desde el menú ------------------------------------------------


async def test_frases_con_varias_camaras_pide_camara_y_luego_frase(h: Harness) -> None:
    mock_state(h.router)
    acquire, speak, release = mock_voz(h)
    await h.press(encode_menu("ph"))
    camaras = h.tg.sent("editMessageText")[-1]
    assert [b["callback_data"] for b in camaras.buttons[:2]] == [
        encode_menu("pc", "porton"),
        encode_menu("pc", "patio"),
    ]
    await h.press(encode_menu("pc", "patio"))
    frases = h.tg.sent("editMessageText")[-1]
    assert [b["callback_data"] for b in frases.buttons[:2]] == [
        encode_menu("pp", "paquete"),
        encode_menu("pp", "retirese"),
    ]
    assert frases.button_texts[0].startswith("Hola, deja el paquete")
    await h.press(encode_menu("pp", "retirese"))
    assert h.json_of(acquire) == {"holder": "owner", "camera": "patio", "ttl_s": 30}
    assert h.json_of(speak) == {
        "camera": "patio",
        "holder": "owner_tts",
        "generation": 7,
        "phrase_id": "retirese",
    }
    assert h.json_of(release) == {"holder": "owner", "generation": 7}
    assert h.http_paths()[-3:] == SECUENCIA[1:]


async def test_frases_con_una_sola_camara_salta_la_eleccion(h: Harness) -> None:
    mock_state(h.router, cameras=[STATE["cameras"][0]])
    acquire, _, _ = mock_voz(h)
    await h.press(encode_menu("ph"))
    frases = h.tg.sent("editMessageText")[-1]
    assert frases.buttons[0]["callback_data"] == encode_menu("pp", "paquete")
    await h.press(encode_menu("pp", "paquete"))
    assert h.json_of(acquire)["camera"] == "porton"


async def test_frase_sin_camara_elegida_no_habla(h: Harness) -> None:
    mock_state(h.router)
    mock_voz(h)
    await h.press(encode_menu("pp", "paquete"))
    assert h.http_paths() == ["GET /api/state"]


@pytest.mark.parametrize("data", [encode_menu("pp", "inventada"), encode_menu("pc", "garage")])
async def test_frase_o_camara_ajena_al_estado_de_core_no_habla(h: Harness, data: str) -> None:
    mock_state(h.router)
    mock_voz(h)
    await h.press(encode_menu("pc", "porton"))
    await h.press(data)
    assert set(h.http_paths()) == {"GET /api/state"}


async def test_camara_elegida_que_desaparece_de_core_no_habla(h: Harness) -> None:
    ruta = mock_state(h.router)
    mock_voz(h)
    await h.press(encode_menu("pc", "patio"))
    ruta.respond(200, json={**STATE, "cameras": [STATE["cameras"][0]]})
    await h.press(encode_menu("pp", "paquete"))
    assert set(h.http_paths()) == {"GET /api/state"}
````

**Verificación:**

```bash
bash $S/verificar.sh bot 4 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_speech.py'
# esperado: fallos (no existe /decir ni las operaciones ph/pc/pp) → verificar.sh sale 0
bash $S/verificar.sh bot 4 'cd services/bot && uv run --extra dev pytest -q tests/test_config.py tests/test_contracts.py tests/test_clients.py tests/test_menu.py tests/test_speech.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
# esperado: "147 passed", "All checks passed!", "Success: no issues found"
```

**Criterios de aceptación:** 17 tests de `test_speech.py` en verde; la secuencia HTTP observada es exactamente
`GET /api/state → POST /api/audio/floor/acquire → POST /speak → POST /api/audio/floor/release`; texto de 201
caracteres no genera tráfico; el piso se suelta aunque voice falle.

**Commit:** `git add services/bot && git commit --only -m "bot: frases rápidas y /decir con la secuencia acquire, speak y release" -- services/bot`

## Tarea 5 — Alertas, clip, transcripciones y botones de la alerta

**Archivos:** `services/bot/src/sentinel_bot/alerts.py` (nuevo), `services/bot/src/sentinel_bot/mqtt.py` (nuevo,
solo `consume`), `services/bot/src/sentinel_bot/ui.py` y `services/bot/src/sentinel_bot/bot.py` (modificar),
`services/bot/tests/test_alerts.py` (nuevo).

```python
# ui.py (añadir)
def alert_keyboard(alert_id: str) -> InlineKeyboardMarkup: ...
    # cinco filas, en este orden: BTN_BOT→a:<b64>:b · BTN_PHRASE→:P · BTN_TAKEOVER→:t · BTN_RELAY→:R · BTN_DISMISS→:d
def alert_phrases(alert_id: str, state: State) -> InlineKeyboardMarkup: ...   # una fila por frase a:<b64>:p:<id> + volver (a:<b64>:B)
def alert_relays(alert_id: str, state: State) -> InlineKeyboardMarkup: ...    # una fila por relé a:<b64>:r:<id> + volver (a:<b64>:B)
def alert_caption(alert: Alert, state: State | None) -> str: ...
    # nombre de la cámara si `state` la trae, si no su id; etiqueta; score en % entero (0.87 → "87");
    # zonas unidas por ", "; hora `created_at.astimezone(TZ).strftime("%d-%m-%Y %H:%M:%S")` seguida de
    # "(America/Santiago)"; MODE_LABELS[alert.mode]; recortado a 1024 caracteres
def transcript_text(t: Transcript) -> str: ...
    # "👤 Visitante: <texto>" si speaker == "visitor"; "🤖 Bot: <texto>" si "bot";
    # texto normalizado con " ".join(text.split()) y recortado a 1000 caracteres

# alerts.py
TOPICS = ("sentinel/alerts/new", "sentinel/alerts/update", "sentinel/agent/transcript")
MAX_TRACKED_ALERTS = 200

class AlertNotifier:
    def __init__(self, bot: Bot, settings: Settings, services: Services) -> None: ...
    async def handle(self, topic: str, payload: bytes) -> None: ...   # nunca lanza

# mqtt.py
Handler = Callable[[str, bytes], Coroutine[Any, Any, None]]
async def consume(messages: AsyncIterator[tuple[str, bytes]], handler: Handler, *,
                  max_concurrency: int = 16) -> None: ...
```

Reglas de `AlertNotifier.handle`:

- Payload > 16 384 bytes, JSON inválido, o que no valida contra `Alert` / `AlertUpdate` / `Transcript` → se
  descarta registrando solo el topic y el tamaño (**nunca** el contenido). Topic desconocido → se ignora. Ninguna
  excepción sale de `handle`.
- `sentinel/alerts/new`:
  1. Si el `alert_id` ya está en memoria, no hace nada. Si no, lo registra **antes del primer `await`** (para que
     un `update` concurrente lo encuentre) en una estructura acotada a 200 entradas (se expulsa la más vieja).
  2. Si `has_snapshot`: `frigate.snapshot(event_id)`; `UpstreamError` o `TooLargeError` → sin foto.
  3. A **cada** chat de `telegram_allowed_chat_ids` (en orden ascendente): con foto, `bot.send_photo(chat_id,
     foto, caption=alert_caption(alert, core.last_state), reply_markup=alert_keyboard(id))`; si no hay foto **o** si
     `send_photo` lanza `TelegramError`, `bot.send_message(chat_id, <mismo caption>, reply_markup=<mismos
     botones>)`. Se guarda el `message_id` por chat.
  4. La alerta **no** llama a core (el nombre de la cámara sale de `core.last_state`): nada puede retrasarla salvo
     el plazo del snapshot.
- `sentinel/alerts/update`: alerta desconocida → nada. `status == "dismissed"` → quita el teclado de cada mensaje
  guardado (`edit_message_reply_markup(..., reply_markup=None)`, ignorando `TelegramError`). `clip_ready` y clip
  aún no pedido para esa alerta → marcarlo como pedido y:
  1. esperar (máx. 10 s) a que la alerta original haya terminado de enviarse;
  2. `core.state()`: si `mode == "home"` no se manda el clip (minimización, spec línea 71); si core no responde,
     se sigue (la alerta nació con la casa armada);
  3. `frigate.clip(event_id)` (máximo 2 descargas simultáneas en el proceso);
  4. por chat: `bot.send_video(chat_id, clip, filename="clip.mp4", caption=…, reply_to_message_id=<mensaje de la
     alerta>, allow_sending_without_reply=True)`. `TooLargeError` → mensaje de texto que contiene `45 MB`.
     `UpstreamError` o `TelegramError` al mandar el video → mensaje de texto de aviso.
- `sentinel/agent/transcript` → `bot.send_message(chat_id, transcript_text(t))` a cada chat, sin `parse_mode`.

`consume`: crea una tarea por mensaje (así un clip lento no frena la alerta siguiente), con semáforo de
`max_concurrency`; una tarea que lanza se registra (solo el tipo) y no detiene el bucle; cuando `messages` se agota
espera a las tareas en curso; si lo cancelan, cancela las tareas.

`bot.py` — callbacks de alerta (`scope == "alert"`), todos con un único `query.answer(...)`:

- `b` → `core.alert_action(id, "bot")`. `d` → `core.alert_action(id, "dismiss")` y quita el teclado del mensaje.
- `t` → `core.alert_action(id, "takeover")`; con la `live_url` devuelta manda un **mensaje nuevo** cuyo único botón
  es de tipo URL (el token no va en el texto). Si core no devuelve `live_url`, aviso con `show_alert=True`.
- `P` → `core.state()` y reemplaza el teclado por `alert_phrases`. `R` → `core.state()` y `alert_relays`.
  `B` → restaura `alert_keyboard(id)` sin llamar a core.
- `p:<frase>` / `r:<relé>` → `core.state()`; si el id **no está en el estado** → «Opción no válida.» sin llamar a
  la acción; si está → `core.alert_action(id, "phrase", phrase_id=…)` / `(id, "relay", relay_id=…)` y restaura
  `alert_keyboard(id)`.
- Los mensajes de alerta son fotos: se edita solo el teclado (`edit_message_reply_markup`), nunca el texto.
- `UpstreamError` con `status == 404` en una acción de alerta → `answer("Esa alerta ya no existe.",
  show_alert=True)`.

**Test (escribir primero, completo):**

`services/bot/tests/test_alerts.py`:

````python
from __future__ import annotations

import asyncio
import json
import logging
from collections.abc import AsyncIterator
from typing import Any

import httpx
import pytest
import respx

from sentinel_bot.alerts import AlertNotifier
from sentinel_bot.callbacks import Callback, decode, encode_alert
from sentinel_bot.config import Settings, get_settings
from sentinel_bot.logging_setup import setup_logging
from sentinel_bot.mqtt import consume
from tests.fakes import (
    ALERT,
    ALERT_ID,
    EVENT_ID,
    STRANGER,
    FakeMqtt,
    Harness,
    harness,
    mock_state,
)

NEW = "sentinel/alerts/new"
UPDATE = "sentinel/alerts/update"
TRANSCRIPT = "sentinel/agent/transcript"
SNAPSHOT_URL = f"http://frigate:5000/api/events/{EVENT_ID}/snapshot.jpg"
CLIP_URL = f"http://frigate:5000/api/events/{EVENT_ID}/clip.mp4"
ACTION_URL = f"http://core:8080/api/alerts/{ALERT_ID}/action"
JPEG = b"\xff\xd8\xff\xe0foto"
MP4 = b"\x00\x00\x00\x18ftypmp42clip"
BOTONES = [
    "🤖 Activar Bot (Mi Voz Clonada)",
    "🗣️ Mensaje Rápido (Voz Clonada)",
    "🎙️ TOMAR CONTROL (Hablar en Vivo)",
    "🚨 Encender Luz / Sirena (MQTT)",
    "✅ Falsa Alarma / Ignorar",
]


@pytest.fixture
async def h(settings: Settings) -> AsyncIterator[Harness]:
    async with harness(settings) as built:
        yield built


@pytest.fixture
def notifier(h: Harness) -> AlertNotifier:
    return AlertNotifier(h.app.bot, h.settings, h.services)


def mock_snapshot(h: Harness) -> respx.Route:
    return h.router.get(SNAPSHOT_URL).respond(
        200, content=JPEG, headers={"content-type": "image/jpeg"}
    )


def mock_clip(h: Harness, content: bytes = MP4) -> respx.Route:
    return h.router.get(CLIP_URL).respond(
        200, content=content, headers={"content-type": "video/mp4"}
    )


def raw(data: Any) -> bytes:
    return json.dumps(data).encode()


def assert_cinco_botones(call: Any) -> None:
    assert call.button_texts == BOTONES
    ops = [decode(b["callback_data"]) for b in call.buttons]
    assert ops == [Callback("alert", op, alert_id=ALERT_ID) for op in ("b", "P", "t", "R", "d")]
    assert all(len(b["callback_data"].encode()) <= 64 for b in call.buttons)


# --- alerta nueva ---------------------------------------------------------------


async def test_alerta_manda_foto_con_caption_y_cinco_botones_a_cada_chat(
    h: Harness, notifier: AlertNotifier
) -> None:
    foto = mock_snapshot(h)
    await notifier.handle(NEW, raw(ALERT))
    assert foto.calls.last.request.url.params["bbox"] == "1"
    fotos = h.tg.sent("sendPhoto")
    assert [c.chat_id for c in fotos] == [1001, 1002]
    for call in fotos:
        assert call.files["photo"] == JPEG
        caption = call.params["caption"]
        for trozo in ("porton", "person", "87", "porton, antejardin", "🌙 Noche"):
            assert trozo in caption
        assert "parse_mode" not in call.params
        assert_cinco_botones(call)
    assert h.tg.sent("sendMessage") == []


async def test_caption_trae_la_hora_en_america_santiago(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_snapshot(h)
    # 03:10:00Z del 22-nov-2026 es 00:10:00 en Chile (UTC-3, horario de verano).
    await notifier.handle(NEW, raw(ALERT))
    caption = h.tg.sent("sendPhoto")[0].params["caption"]
    assert "22-11-2026 00:10:00" in caption
    assert "America/Santiago" in caption


async def test_caption_usa_el_nombre_de_la_camara_si_core_ya_lo_dio(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_snapshot(h)
    mock_state(h.router)
    await h.services.core.state()
    await notifier.handle(NEW, raw(ALERT))
    assert "Portón" in h.tg.sent("sendPhoto")[0].params["caption"]
    # La alerta no llama a core: el nombre sale de la caché del último estado.
    assert h.http_paths().count("GET /api/state") == 1


@pytest.mark.parametrize("fallo", ["500", "404", "html", "caido", "grande"])
async def test_si_la_foto_falla_manda_el_texto_con_los_botones_igual(
    h: Harness, notifier: AlertNotifier, fallo: str
) -> None:
    ruta = h.router.get(SNAPSHOT_URL)
    if fallo == "caido":
        ruta.mock(side_effect=httpx.ConnectError("x"))
    elif fallo == "html":
        ruta.respond(200, content=b"<html>", headers={"content-type": "text/html"})
    elif fallo == "grande":
        ruta.respond(200, content=b"x" * 5_000_001, headers={"content-type": "image/jpeg"})
    else:
        ruta.respond(int(fallo), json={"success": False})
    await notifier.handle(NEW, raw(ALERT))
    assert h.tg.sent("sendPhoto") == []
    textos = h.tg.sent("sendMessage")
    assert [c.chat_id for c in textos] == [1001, 1002]
    for call in textos:
        assert "person" in call.params["text"] and "00:10:00" in call.params["text"]
        assert_cinco_botones(call)


async def test_si_telegram_rechaza_la_foto_manda_el_texto_con_botones(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_snapshot(h)
    h.tg.fail("sendPhoto", "Bad Request: IMAGE_PROCESS_FAILED")
    await notifier.handle(NEW, raw(ALERT))
    textos = h.tg.sent("sendMessage")
    assert [c.chat_id for c in textos] == [1001, 1002]
    assert_cinco_botones(textos[0])


async def test_snapshot_colgado_no_retrasa_la_alerta(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    monkeypatch.setenv("SNAPSHOT_TIMEOUT_S", "0.05")
    get_settings.cache_clear()

    async def colgado(request: httpx.Request) -> httpx.Response:
        await asyncio.sleep(30)
        return httpx.Response(200, content=JPEG, headers={"content-type": "image/jpeg"})

    async with harness(get_settings()) as h:
        h.router.get(SNAPSHOT_URL).mock(side_effect=colgado)
        notifier = AlertNotifier(h.app.bot, h.settings, h.services)
        inicio = asyncio.get_running_loop().time()
        await notifier.handle(NEW, raw(ALERT))
        assert asyncio.get_running_loop().time() - inicio < 1.0
        assert len(h.tg.sent("sendMessage")) == 2


async def test_alerta_sin_snapshot_no_consulta_frigate(h: Harness, notifier: AlertNotifier) -> None:
    await notifier.handle(NEW, raw({**ALERT, "has_snapshot": False}))
    assert len(h.router.calls) == 0
    assert_cinco_botones(h.tg.sent("sendMessage")[0])


async def test_alerta_repetida_se_manda_una_sola_vez(h: Harness, notifier: AlertNotifier) -> None:
    mock_snapshot(h)
    await notifier.handle(NEW, raw(ALERT))
    await notifier.handle(NEW, raw(ALERT))
    assert len(h.tg.sent("sendPhoto")) == 2  # una por chat autorizado


@pytest.mark.parametrize(
    "payload",
    [
        b"no es json",
        b"[]",
        raw({**ALERT, "event_id": "../../../config/config.yml"}),
        raw({**ALERT, "event_id": f"{EVENT_ID}/../../x"}),
        raw({**ALERT, "alert_id": "corto"}),
        raw({**ALERT, "camera": "Porton; rm -rf"}),
        raw({**ALERT, "relleno": "x" * 20_000}),
        b"\xff\xfe",
    ],
)
async def test_alerta_fuera_de_contrato_se_descarta_sin_efectos(
    h: Harness, notifier: AlertNotifier, payload: bytes
) -> None:
    await notifier.handle(NEW, payload)
    assert h.tg.calls == []
    assert len(h.router.calls) == 0


async def test_topic_desconocido_se_ignora(h: Harness, notifier: AlertNotifier) -> None:
    await notifier.handle("sentinel/otro", raw(ALERT))
    assert h.tg.calls == []


# --- clip -------------------------------------------------------------------------


async def test_clip_listo_se_manda_como_respuesta_a_la_alerta(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_state(h.router)
    mock_snapshot(h)
    clip = mock_clip(h)
    await notifier.handle(NEW, raw(ALERT))
    alertas = {c.chat_id: c.result["message_id"] for c in h.tg.sent("sendPhoto")}
    await notifier.handle(UPDATE, raw({"alert_id": ALERT_ID, "status": "open", "clip_ready": True}))
    assert clip.call_count == 1
    assert "authorization" not in clip.calls.last.request.headers
    videos = h.tg.sent("sendVideo")
    assert [c.chat_id for c in videos] == [1001, 1002]
    for call in videos:
        assert call.files["video"] == MP4
        assert call.params["reply_parameters"]["message_id"] == alertas[call.chat_id]


async def test_clip_no_se_reenvia_si_llega_otro_update(h: Harness, notifier: AlertNotifier) -> None:
    mock_state(h.router)
    mock_snapshot(h)
    clip = mock_clip(h)
    await notifier.handle(NEW, raw(ALERT))
    update = raw({"alert_id": ALERT_ID, "status": "handled", "clip_ready": True})
    await notifier.handle(UPDATE, update)
    await notifier.handle(UPDATE, update)
    assert clip.call_count == 1
    assert len(h.tg.sent("sendVideo")) == 2


async def test_clip_que_excede_el_tope_avisa_en_vez_de_mandarlo(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    monkeypatch.setenv("CLIP_MAX_BYTES", "16")
    get_settings.cache_clear()
    async with harness(get_settings()) as h:
        mock_state(h.router)
        mock_snapshot(h)
        mock_clip(h, b"x" * 17)
        notifier = AlertNotifier(h.app.bot, h.settings, h.services)
        await notifier.handle(NEW, raw(ALERT))
        await notifier.handle(
            UPDATE, raw({"alert_id": ALERT_ID, "status": "open", "clip_ready": True})
        )
        assert h.tg.sent("sendVideo") == []
        avisos = h.tg.sent("sendMessage")
        assert [c.chat_id for c in avisos] == [1001, 1002]
        assert "45 MB" in avisos[0].params["text"]


async def test_clip_caido_avisa_sin_reventar(h: Harness, notifier: AlertNotifier) -> None:
    mock_state(h.router)
    mock_snapshot(h)
    h.router.get(CLIP_URL).respond(404, json={"success": False})
    await notifier.handle(NEW, raw(ALERT))
    await notifier.handle(UPDATE, raw({"alert_id": ALERT_ID, "status": "open", "clip_ready": True}))
    assert h.tg.sent("sendVideo") == []
    assert len(h.tg.sent("sendMessage")) == 2


async def test_con_la_casa_en_modo_home_el_clip_no_sale_a_telegram(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_state(h.router, mode="home")
    mock_snapshot(h)
    clip = mock_clip(h)
    await notifier.handle(NEW, raw(ALERT))
    antes = len(h.tg.calls)
    await notifier.handle(UPDATE, raw({"alert_id": ALERT_ID, "status": "open", "clip_ready": True}))
    assert clip.call_count == 0
    assert len(h.tg.calls) == antes


async def test_si_core_no_responde_el_clip_se_manda_igual(
    h: Harness, notifier: AlertNotifier
) -> None:
    h.router.get("http://core:8080/api/state").mock(side_effect=httpx.ConnectError("x"))
    mock_snapshot(h)
    mock_clip(h)
    await notifier.handle(NEW, raw(ALERT))
    await notifier.handle(UPDATE, raw({"alert_id": ALERT_ID, "status": "open", "clip_ready": True}))
    assert len(h.tg.sent("sendVideo")) == 2


async def test_update_de_alerta_desconocida_o_sin_clip_no_hace_nada(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_state(h.router)
    mock_snapshot(h)
    clip = mock_clip(h)
    await notifier.handle(UPDATE, raw({"alert_id": ALERT_ID, "status": "open", "clip_ready": True}))
    assert h.tg.calls == [] and clip.call_count == 0
    await notifier.handle(NEW, raw(ALERT))
    antes = len(h.tg.calls)
    await notifier.handle(
        UPDATE, raw({"alert_id": ALERT_ID, "status": "open", "clip_ready": False})
    )
    assert len(h.tg.calls) == antes and clip.call_count == 0


async def test_alerta_descartada_en_otro_lado_pierde_sus_botones(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_snapshot(h)
    await notifier.handle(NEW, raw(ALERT))
    await notifier.handle(
        UPDATE, raw({"alert_id": ALERT_ID, "status": "dismissed", "clip_ready": False})
    )
    ediciones = h.tg.sent("editMessageReplyMarkup")
    assert [c.chat_id for c in ediciones] == [1001, 1002]
    assert all(not c.buttons for c in ediciones)


async def test_la_alerta_sale_sin_esperar_a_un_clip_en_curso(h: Harness) -> None:
    otro_id = "f" * 32
    otro_evento = "1763781099.000001-zzz999"
    liberar = asyncio.Event()

    async def clip_lento(request: httpx.Request) -> httpx.Response:
        await liberar.wait()
        return httpx.Response(200, content=MP4, headers={"content-type": "video/mp4"})

    mock_state(h.router)
    mock_snapshot(h)
    h.router.get(CLIP_URL).mock(side_effect=clip_lento)
    h.router.get(f"http://frigate:5000/api/events/{otro_evento}/snapshot.jpg").respond(
        200, content=JPEG, headers={"content-type": "image/jpeg"}
    )
    notifier = AlertNotifier(h.app.bot, h.settings, h.services)
    mqtt = FakeMqtt()
    tarea = asyncio.create_task(consume(mqtt.messages(), notifier.handle))
    mqtt.publish(NEW, ALERT)
    mqtt.publish(UPDATE, {"alert_id": ALERT_ID, "status": "open", "clip_ready": True})
    mqtt.publish(NEW, {**ALERT, "alert_id": otro_id, "event_id": otro_evento, "camera": "patio"})
    async with asyncio.timeout(3):
        while len(h.tg.sent("sendPhoto")) < 4:
            await asyncio.sleep(0.01)
    # Las dos alertas (2 chats cada una) ya salieron y el clip sigue descargándose.
    assert h.tg.sent("sendVideo") == []
    liberar.set()
    mqtt.close()
    await asyncio.wait_for(tarea, 3)
    assert len(h.tg.sent("sendVideo")) == 2


# --- transcripciones ----------------------------------------------------------------


async def test_transcripciones_se_rotulan_visitante_y_bot(
    h: Harness, notifier: AlertNotifier
) -> None:
    base = {"camera": "porton", "intent": None, "at": "2026-11-22T03:10:05Z"}
    await notifier.handle(
        TRANSCRIPT, raw({**base, "speaker": "visitor", "text": "traigo  un\npaquete"})
    )
    await notifier.handle(TRANSCRIPT, raw({**base, "speaker": "bot", "text": "Déjelo en la reja"}))
    textos = [c.params["text"] for c in h.tg.sent("sendMessage")]
    assert textos == [
        "👤 Visitante: traigo un paquete",
        "👤 Visitante: traigo un paquete",
        "🤖 Bot: Déjelo en la reja",
        "🤖 Bot: Déjelo en la reja",
    ]
    assert all("parse_mode" not in c.params for c in h.tg.sent("sendMessage"))


async def test_transcripcion_con_hablante_desconocido_se_descarta(
    h: Harness, notifier: AlertNotifier
) -> None:
    await notifier.handle(
        TRANSCRIPT,
        raw({"camera": "porton", "speaker": "owner", "text": "x", "at": "2026-11-22T03:10:05Z"}),
    )
    assert h.tg.calls == []


async def test_lo_que_dice_el_visitante_no_queda_en_los_logs(
    h: Harness, notifier: AlertNotifier, caplog: pytest.LogCaptureFixture
) -> None:
    setup_logging()
    caplog.set_level(logging.DEBUG)
    mock_snapshot(h)
    await notifier.handle(NEW, raw(ALERT))
    await notifier.handle(
        TRANSCRIPT,
        raw(
            {
                "camera": "porton",
                "speaker": "visitor",
                "text": "soy Juan Soto del 9 1234 5678",
                "at": "2026-11-22T03:10:05Z",
            }
        ),
    )
    await notifier.handle(NEW, b"secreto-en-payload-invalido")
    assert "Juan Soto" not in caplog.text
    assert "secreto-en-payload-invalido" not in caplog.text
    assert "111111:TEST-token-inerte" not in caplog.text


# --- botones de la alerta -------------------------------------------------------------


async def test_activar_bot_pide_la_accion_bot_a_core(h: Harness) -> None:
    accion = h.router.post(ACTION_URL).respond(200, json={"ok": True})
    await h.press(encode_alert(ALERT_ID, "b"))
    assert h.json_of(accion) == {"action": "bot"}
    assert len(h.answers()) == 1


async def test_mensaje_rapido_abre_las_frases_y_manda_la_accion_phrase(h: Harness) -> None:
    mock_state(h.router)
    accion = h.router.post(ACTION_URL).respond(200, json={"ok": True})
    await h.press(encode_alert(ALERT_ID, "P"))
    submenu = h.tg.sent("editMessageReplyMarkup")[-1]
    assert [b["callback_data"] for b in submenu.buttons] == [
        encode_alert(ALERT_ID, "p", "paquete"),
        encode_alert(ALERT_ID, "p", "retirese"),
        encode_alert(ALERT_ID, "B"),
    ]
    assert accion.call_count == 0
    await h.press(encode_alert(ALERT_ID, "p", "retirese"))
    assert h.json_of(accion) == {"action": "phrase", "phrase_id": "retirese"}
    assert h.tg.sent("editMessageReplyMarkup")[-1].button_texts == BOTONES


async def test_tomar_control_manda_live_url_como_boton_url(h: Harness) -> None:
    accion = h.router.post(ACTION_URL).respond(
        200, json={"ok": True, "live_url": "https://casa.tailnet.ts.net/live/porton?t=tok"}
    )
    await h.press(encode_alert(ALERT_ID, "t"))
    assert h.json_of(accion) == {"action": "takeover"}
    (msg,) = h.tg.sent("sendMessage")
    assert msg.buttons[0]["url"] == "https://casa.tailnet.ts.net/live/porton?t=tok"
    assert "tok" not in msg.params["text"]


async def test_tomar_control_con_url_ajena_a_la_pwa_no_manda_enlace(h: Harness) -> None:
    h.router.post(ACTION_URL).respond(
        200, json={"ok": True, "live_url": "https://evil.example/live/porton?t=tok"}
    )
    await h.press(encode_alert(ALERT_ID, "t"))
    assert h.tg.sent("sendMessage") == []
    assert h.answers()[0].params.get("show_alert") is True


async def test_luz_sirena_abre_los_reles_y_manda_la_accion_relay(h: Harness) -> None:
    mock_state(h.router)
    accion = h.router.post(ACTION_URL).respond(200, json={"ok": True})
    await h.press(encode_alert(ALERT_ID, "R"))
    submenu = h.tg.sent("editMessageReplyMarkup")[-1]
    assert [b["callback_data"] for b in submenu.buttons] == [
        encode_alert(ALERT_ID, "r", "luz_patio"),
        encode_alert(ALERT_ID, "r", "sirena"),
        encode_alert(ALERT_ID, "B"),
    ]
    await h.press(encode_alert(ALERT_ID, "r", "sirena"))
    assert h.json_of(accion) == {"action": "relay", "relay_id": "sirena"}


async def test_falsa_alarma_descarta_y_quita_los_botones(h: Harness) -> None:
    accion = h.router.post(ACTION_URL).respond(200, json={"ok": True})
    await h.press(encode_alert(ALERT_ID, "d"))
    assert h.json_of(accion) == {"action": "dismiss"}
    (edicion,) = h.tg.sent("editMessageReplyMarkup")
    assert edicion.buttons == []


async def test_volver_restaura_los_cinco_botones_sin_tocar_core(h: Harness) -> None:
    await h.press(encode_alert(ALERT_ID, "B"))
    assert h.tg.sent("editMessageReplyMarkup")[-1].button_texts == BOTONES
    assert len(h.router.calls) == 0


@pytest.mark.parametrize(
    "data",
    [encode_alert(ALERT_ID, "p", "inventada"), encode_alert(ALERT_ID, "r", "porton_auto")],
)
async def test_frase_o_rele_manipulado_no_llega_a_la_accion(h: Harness, data: str) -> None:
    mock_state(h.router)
    accion = h.router.post(ACTION_URL).respond(200, json={"ok": True})
    await h.press(data)
    assert accion.call_count == 0
    assert h.http_paths() == ["GET /api/state"]
    assert [c.method for c in h.tg.calls] == ["answerCallbackQuery"]


async def test_alerta_que_core_no_conoce_se_informa(h: Harness) -> None:
    h.router.post(ACTION_URL).respond(404, json={"detail": "no existe"})
    await h.press(encode_alert(ALERT_ID, "b"))
    (respuesta,) = h.answers()
    assert "ya no existe" in respuesta.params["text"]
    assert respuesta.params.get("show_alert") is True


@pytest.mark.parametrize("op", ["b", "t", "d"])
async def test_boton_de_alerta_desde_chat_no_autorizado_se_ignora(h: Harness, op: str) -> None:
    accion = h.router.post(ACTION_URL).respond(200, json={"ok": True})
    await h.press(encode_alert(ALERT_ID, op), chat_id=STRANGER)
    assert h.tg.calls == [] and accion.call_count == 0
````

**Verificación:**

```bash
bash $S/verificar.sh bot 5 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_alerts.py'
# esperado: ImportError de sentinel_bot.alerts → verificar.sh sale 0
bash $S/verificar.sh bot 5 'cd services/bot && uv run --extra dev pytest -q tests/test_config.py tests/test_contracts.py tests/test_clients.py tests/test_menu.py tests/test_speech.py tests/test_alerts.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
# esperado: "193 passed", "All checks passed!", "Success: no issues found"
```

**Criterios de aceptación:** 46 tests de `test_alerts.py` en verde; con la foto caída (500, 404, tipo inesperado,
conexión, tope o plazo) el texto con los cinco botones sale igual; la alerta siguiente sale mientras un clip sigue
descargándose; un `event_id` con `../` nunca llega a Frigate; lo dicho por el visitante no aparece en los logs.

**Commit:** `git add services/bot && git commit --only -m "bot: alertas con foto y cinco botones, clip con tope y transcripciones" -- services/bot`

## Tarea 6 — Fuente MQTT real, latido, punto de entrada y Dockerfile

**Archivos:** `services/bot/src/sentinel_bot/health.py` (nuevo), `services/bot/src/sentinel_bot/__main__.py`
(nuevo), `services/bot/src/sentinel_bot/mqtt.py` (modificar: añadir `mqtt_source`), `services/bot/Dockerfile`
(nuevo), `services/bot/tests/test_runtime.py` (nuevo).

```python
# health.py
@dataclass
class Health:
    mqtt_connected: bool = False

async def heartbeat_loop(path: str, healthy: Callable[[], bool], interval_s: float = 15.0) -> None: ...
    # para siempre: si healthy() → Path(path).touch(); luego asyncio.sleep(interval_s)
def is_alive(path: str, max_age_s: float = 60.0) -> bool: ...   # mtime reciente; False si el archivo no existe
def main() -> None: ...   # sys.exit(0 si is_alive(os.environ.get("HEARTBEAT_PATH", "/tmp/sentinel-bot.heartbeat")) si no 1)
# `python -m sentinel_bot.health` debe ejecutar main()

# mqtt.py (añadir)
CLIENT_ID = "sentinel-bot"
async def mqtt_source(settings: Settings, health: Health, *,
                      client_factory: Callable[..., Any] = aiomqtt.Client,
                      reconnect_delay_s: float = 5.0) -> AsyncIterator[tuple[str, bytes]]: ...

# __main__.py
async def serve(settings: Settings, services: Services, app: App,
                messages: AsyncIterator[tuple[str, bytes]], health: Health) -> None: ...
async def run(settings: Settings) -> None: ...
def main() -> None: ...   # setup_logging(); asyncio.run(run(get_settings()))
```

- `mqtt_source` (generador asíncrono infinito): en bucle, `async with client_factory(hostname=settings.mqtt_host,
  port=settings.mqtt_port, username=settings.mqtt_username, password=<mqtt_password en claro>,
  identifier=CLIENT_ID) as client:` (exactamente esos cinco argumentos por nombre) → `await client.subscribe(topic,
  qos=1)` para cada uno de `TOPICS` en su orden → `health.mqtt_connected = True` → `async for message in
  client.messages:` entrega `(str(message.topic), bytes(message.payload))` solo si el payload es `bytes` o
  `bytearray`. Ante `aiomqtt.MqttError` (al conectar o al leer): `health.mqtt_connected = False`, registrar solo el
  tipo, `asyncio.sleep(reconnect_delay_s)` y reintentar. Al cerrarse el generador `mqtt_connected` queda en `False`.
  La clave MQTT no se registra nunca.
- `serve`: crea `AlertNotifier(app.bot, settings, services)`; `async with app:` → `await app.start()`; si
  `app.updater` no es `None`: `await app.updater.start_polling(allowed_updates=ALLOWED_UPDATES,
  drop_pending_updates=True)`; lanza `heartbeat_loop(settings.heartbeat_path, healthy)` con `healthy = MQTT
  conectado y (sin updater o updater.running)`; `await consume(messages, notifier.handle)`; en `finally` cancela el
  latido, detiene el updater si corre y hace `await app.stop()`. Retorna cuando `messages` se agota.
- `run`: instala manejadores de `SIGTERM`/`SIGINT` que cancelan la tarea principal; `async with
  build_http_client(settings) as http:` → `build_services` → `build_application(settings, services)` →
  `serve(…, mqtt_source(settings, health), health)`.

`services/bot/Dockerfile`:

````dockerfile
FROM python:3.12.15-slim AS build
COPY --from=ghcr.io/astral-sh/uv:0.13.5 /uv /bin/uv
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project
COPY src ./src
RUN uv sync --frozen --no-dev --no-editable

FROM python:3.12.15-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PATH="/app/.venv/bin:$PATH"
RUN groupadd --gid 10001 sentinel \
    && useradd --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin sentinel
WORKDIR /app
COPY --from=build --chown=root:root /app/.venv /app/.venv
USER 10001:10001
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
    CMD ["python", "-m", "sentinel_bot.health"]
CMD ["python", "-m", "sentinel_bot"]
````

Notas del Dockerfile: instala exactamente lo del `uv.lock` (`--frozen --no-dev`); corre como uid/gid 10001; no
publica puertos; es compatible con `read_only: true` + `tmpfs: /tmp` (el latido vive en `/tmp`). El compose es del
carril `infra`: aquí no se crea.

**Test (escribir primero, completo):**

`services/bot/tests/test_runtime.py`:

````python
from __future__ import annotations

import asyncio
import os
import re
import time
from pathlib import Path
from typing import Any

import aiomqtt

from sentinel_bot.__main__ import serve
from sentinel_bot.config import Settings
from sentinel_bot.health import Health, heartbeat_loop, is_alive
from sentinel_bot.mqtt import consume, mqtt_source
from tests.fakes import ALERT, EVENT_ID, FakeMqtt, harness

ROOT = Path(__file__).resolve().parents[1]


async def _lista(*items: tuple[str, bytes]):  # type: ignore[no-untyped-def]
    for item in items:
        yield item


# --- consume -----------------------------------------------------------------


async def test_consume_sigue_tras_un_handler_que_falla() -> None:
    vistos: list[str] = []

    async def handler(topic: str, payload: bytes) -> None:
        if topic == "malo":
            raise RuntimeError("boom")
        vistos.append(topic)

    await consume(_lista(("a", b""), ("malo", b""), ("b", b"")), handler)
    assert vistos == ["a", "b"]


async def test_consume_limita_la_concurrencia() -> None:
    activos = 0
    maximo = 0

    async def handler(topic: str, payload: bytes) -> None:
        nonlocal activos, maximo
        activos += 1
        maximo = max(maximo, activos)
        await asyncio.sleep(0.01)
        activos -= 1

    await consume(_lista(*[("t", b"")] * 12), handler, max_concurrency=3)
    assert maximo == 3


# --- fuente MQTT real, con cliente doble ----------------------------------------


class _Mensaje:
    def __init__(self, topic: str, payload: Any) -> None:
        self.topic = aiomqtt.Topic(topic)
        self.payload = payload


class _Cliente:
    def __init__(self, registro: dict[str, Any], mensajes: list[_Mensaje], falla: bool) -> None:
        self._registro = registro
        self._mensajes = mensajes
        self._falla = falla

    async def __aenter__(self) -> _Cliente:
        if self._falla:
            raise aiomqtt.MqttError("sin broker")
        return self

    async def __aexit__(self, *exc: object) -> None:
        return None

    async def subscribe(self, topic: str, qos: int = 0) -> None:
        self._registro.setdefault("subs", []).append((topic, qos))

    @property
    def messages(self):  # type: ignore[no-untyped-def]
        async def gen():  # type: ignore[no-untyped-def]
            for mensaje in self._mensajes:
                yield mensaje
            self._registro["conectado_al_leer"] = self._registro["health"].mqtt_connected
            raise aiomqtt.MqttError("se cayó")

        return gen()


async def test_fuente_mqtt_se_suscribe_reconecta_y_marca_salud(settings: Settings) -> None:
    health = Health()
    registro: dict[str, Any] = {"health": health, "kwargs": []}
    intentos = iter(
        [
            ([], True),  # primer intento: broker caído
            ([_Mensaje("sentinel/alerts/new", b"{}"), _Mensaje("x", "no-bytes")], False),
            ([_Mensaje("sentinel/agent/transcript", bytearray(b"[]"))], False),
        ]
    )

    def fabrica(**kwargs: Any) -> _Cliente:
        registro["kwargs"].append(kwargs)
        mensajes, falla = next(intentos)
        return _Cliente(registro, mensajes, falla)

    fuente = mqtt_source(settings, health, client_factory=fabrica, reconnect_delay_s=0.0)
    recibidos = [await anext(fuente), await anext(fuente)]
    await fuente.aclose()
    assert recibidos == [("sentinel/alerts/new", b"{}"), ("sentinel/agent/transcript", b"[]")]
    assert registro["kwargs"][0] == {
        "hostname": "mosquitto",
        "port": 1883,
        "username": "bot",
        "password": "clave-mqtt-de-prueba",
        "identifier": "sentinel-bot",
    }
    assert len(registro["kwargs"]) == 3
    assert registro["subs"][:3] == [
        ("sentinel/alerts/new", 1),
        ("sentinel/alerts/update", 1),
        ("sentinel/agent/transcript", 1),
    ]
    assert registro["conectado_al_leer"] is True
    assert health.mqtt_connected is False


# --- latido ---------------------------------------------------------------------


async def test_latido_solo_se_escribe_si_esta_sano(tmp_path: Path) -> None:
    ruta = tmp_path / "hb"
    sano = False
    tarea = asyncio.create_task(heartbeat_loop(str(ruta), lambda: sano, interval_s=0.01))
    await asyncio.sleep(0.05)
    assert not ruta.exists() and not is_alive(str(ruta))
    sano = True
    await asyncio.sleep(0.05)
    tarea.cancel()
    assert is_alive(str(ruta))
    viejo = time.time() - 600
    os.utime(ruta, (viejo, viejo))
    assert not is_alive(str(ruta))


# --- de punta a punta: MQTT en memoria → Telegram doble ---------------------------


async def test_serve_lleva_una_alerta_de_mqtt_a_telegram(settings: Settings) -> None:
    async with harness(settings) as h:
        h.router.get(f"http://frigate:5000/api/events/{EVENT_ID}/snapshot.jpg").respond(
            200, content=b"\xff\xd8foto", headers={"content-type": "image/jpeg"}
        )
        await h.app.shutdown()  # serve() hace su propio initialize/shutdown
        mqtt = FakeMqtt()
        health = Health(mqtt_connected=True)
        mqtt.publish("sentinel/alerts/new", ALERT)
        mqtt.close()
        await asyncio.wait_for(serve(settings, h.services, h.app, mqtt.messages(), health), 5)
        assert [c.chat_id for c in h.tg.sent("sendPhoto")] == [1001, 1002]
        assert is_alive(settings.heartbeat_path)
        await h.app.initialize()  # el harness la cierra al salir


# --- candados de empaquetado -------------------------------------------------------


def test_dockerfile_fija_versiones_y_corre_como_10001() -> None:
    texto = (ROOT / "Dockerfile").read_text(encoding="utf-8")
    froms = re.findall(r"^FROM\s+(\S+)", texto, flags=re.MULTILINE)
    assert froms and all(re.fullmatch(r"python:3\.12\.\d+-slim", f) for f in froms)
    assert re.search(r"ghcr\.io/astral-sh/uv:\d+\.\d+\.\d+", texto)
    assert "latest" not in texto
    assert re.search(r"^USER 10001(:10001)?$", texto, flags=re.MULTILINE)
    assert "--frozen" in texto and "--no-dev" in texto
    assert re.search(r"^HEALTHCHECK .*\n?.*sentinel_bot\.health", texto, flags=re.MULTILINE)
    assert "EXPOSE" not in texto  # el bot no escucha en ningún puerto
    assert not re.search(r"^(ENV|ARG).*(TOKEN|PASSWORD)", texto, flags=re.MULTILINE)


def test_dockerignore_deja_fuera_secretos_y_entornos() -> None:
    lineas = (ROOT / ".dockerignore").read_text(encoding="utf-8").split()
    assert {".env", ".env.*", ".venv", "tests", ".git"} <= set(lineas)


def test_env_example_lista_todas_las_variables_con_valores_inertes() -> None:
    pares = dict(
        linea.split("=", 1)
        for linea in (ROOT / ".env.example").read_text(encoding="utf-8").splitlines()
        if linea and not linea.startswith("#")
    )
    assert set(pares) == {nombre.upper() for nombre in Settings.model_fields}
    assert pares["TELEGRAM_BOT_TOKEN"] == "changeme"
    assert pares["SENTINEL_INTERNAL_TOKEN"] == "changeme"
    assert pares["MQTT_PASSWORD"] == "changeme"
    assert not re.search(r"\d{6,}:[A-Za-z0-9_-]{30,}", "\n".join(pares.values()))


def test_uv_lock_esta_versionado_junto_al_pyproject() -> None:
    assert (ROOT / "uv.lock").is_file()
    assert "python-telegram-bot" in (ROOT / "uv.lock").read_text(encoding="utf-8")
````

**Verificación:**

```bash
bash $S/verificar.sh bot 6 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_runtime.py'
# esperado: ImportError de sentinel_bot.__main__ / .health → verificar.sh sale 0
bash $S/verificar.sh bot 6 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
# esperado: "202 passed", "All checks passed!", "Success: no issues found"
```

**Criterios de aceptación:** 9 tests de `test_runtime.py` en verde y la suite completa en 202; una alerta
publicada en el broker en memoria llega como foto al doble de Telegram pasando por `serve`; el latido solo se
escribe con MQTT conectado; el Dockerfile fija versiones, corre como 10001 y no expone puertos.

**Commit:** `git add services/bot && git commit --only -m "bot: fuente MQTT con reconexión, latido de salud, entrada y Dockerfile uid 10001" -- services/bot`

## Verificación final

```bash
bash $S/verificar.sh bot final 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
# esperado: "202 passed", "All checks passed!", "Success: no issues found"
bash $S/verificar.sh bot final 'docker build -q -t sentinel-bot:verificacion services/bot && test "$(docker run --rm sentinel-bot:verificacion id -u)" = 10001 && docker run --rm --read-only --cap-drop ALL --security-opt no-new-privileges sentinel-bot:verificacion python -c "import sentinel_bot.__main__" && docker rmi sentinel-bot:verificacion'
# esperado: salida 0 (la imagen construye, corre como 10001 y el paquete importa sin privilegios)
bash $S/verificar.sh bot final 'red-team-fuzzer .'
# esperado: salida 0 (sin hallazgos altos; si sale 1, corregir el hallazgo y volver a correr)
bash $S/verificar.sh bot final 'universal-pattern-detector --with-semgrep .'
# esperado: salida 0 (ídem)
bash $S/verificar.sh bot final 'git status --porcelain -- . ":(exclude)services/bot" ":(exclude).superpowers" | wc -l | grep -qx 0'
# esperado: salida 0 (nada tocado fuera de services/bot)
```

Reglas del constructor: commits en español, sin ninguna atribución a IA (`Co-Authored-By` prohibido),
`git commit --only -- services/bot`, sin `push`. No editar los tests de este plan, ni la skill, ni `docs/`.

## Fuera de alcance

- `deploy/`, `config/`, compose, ACL de Mosquitto, `tailscale serve` (carril `infra`). El bot solo declara qué
  necesita: variables de `.env.example`, sin puertos, `read_only` + `tmpfs /tmp`, usuario MQTT `bot` con lectura de
  `sentinel/alerts/new`, `sentinel/alerts/update` y `sentinel/agent/transcript`.
- core, voice, agent y la PWA: se prueban solo como dobles del contrato.
- Cambios a `docs/contracts/contratos.md` o al spec (los defectos vistos van en el informe del arquitecto).
- Persistencia en disco de alertas o transcripciones; webhook de Telegram; multiusuario con permisos distintos;
  grabación o envío de audio por Telegram; integración con cámaras reales; `push`, PR o despliegue.
- Reintentos automáticos de acciones con efecto (relés, modo, voz): un fallo se informa y César decide.

PLAN_LISTO
