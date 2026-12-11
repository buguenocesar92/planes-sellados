# Plan — carril `voice`: sentinel-voice (TTS con voz clonada, caché de frases, reproducción en go2rtc, respeto del piso)

Slug: `voice` · Rama: `feature/voice` · Directorio del carril: `services/voice/` (paquete `src/sentinel_voice`).
Entidad: Hefesto/personal (casa de César). Nada de este carril cruza a otra entidad.

## Diagnóstico

**Qué existe.** Repo nuevo: solo `README.md`, `.gitignore`, el diseño y los contratos (commit `87b36c2`).
`services/voice/` no existe; se crea entero en este plan.

**Contrato que se implementa** (manda `docs/contracts/contratos.md`):

- `docs/contracts/contratos.md:98-104` — HTTP de sentinel-voice en `voice:8081` con Bearer:
  `POST /speak` → 202 `{"utterance_id","cached","synth_ms"}` · 409 si la generación no coincide con el
  piso vigente · 422; `POST /stop` `{"camera"}` → 200; suscripción a `sentinel/audio/floor` y corte al
  cambiar la generación.
- `docs/contracts/contratos.md:61` — payload retenido del piso:
  `{"holder":"idle"|"bot"|"owner","generation":int,"camera":str|null,"expires_at":ISO8601Z|null}`.
- `docs/contracts/contratos.md:19` — id de cámara `^[a-z0-9_]{1,32}$` y presente en `config/cameras.yml`.
- `docs/contracts/contratos.md:25-27` — `Authorization: Bearer ${SENTINEL_INTERNAL_TOKEN}` (≥ 32, tiempo
  constante), `/health` sin token; MQTT con usuario `voice` y clave por env.
- `docs/contracts/contratos.md:31-38` y `:45-51` — `cameras.yml` (`audio_sink` = stream go2rtc que recibe
  audio) y `phrases.yml`, montados solo lectura en `/config` (`:29`).
- `docs/contracts/contratos.md:10` y `:16` — hosts fijos `go2rtc:1984` y `voice:8081` (no publicado).
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:30-33` — < 2 s solo para frases
  pre-generadas; texto libre al vuelo informando la latencia real; XTTS-v2 es licencia no comercial.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:37-40` — el destino de audio es
  configuración (`audio_sink`), nunca código ni dato del cliente.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:66-68` — voice corta en < 200 ms al ver una
  generación que no es la suya.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:92` — muestras en `secrets/voice_samples/`,
  montadas solo lectura.

**APIs externas verificadas el 2026-11-22 (no de memoria).**

- go2rtc v1.9.15 (última release), «Stream to camera»:
  https://github.com/AlexxIT/go2rtc/blob/v1.9.15/internal/streams/README.md#stream-to-camera —
  `POST /api/streams?dst=<stream>&src=ffmpeg:<entrada>#audio=pcma#input=file`. El mismo README dice
  literalmente «you can stop active playback by calling the API with the empty `src` parameter», y el
  código lo confirma: `internal/streams/play.go` (`Stream.Play`) primero detiene los productores
  internos del stream y, si `src` es vacío, retorna; por eso **una reproducción nueva reemplaza a la
  anterior** y **detener es el mismo POST con `src=` vacío**. `internal/streams/api.go` responde 404 si
  `dst` no es un stream y 400 si `Validate` rechaza la fuente (espacios o esquemas `exec`/`echo`/`expr`;
  `ffmpeg:` se acepta). Plantilla `file` de ffmpeg = `-re -i {input}` (tiempo real):
  https://github.com/AlexxIT/go2rtc/blob/v1.9.15/internal/ffmpeg/README.md
- coqui-tts 0.28.0 (PyPI, fork vivo `idiap/coqui-ai-TTS`, MPL-2.0, Python `>=3.10,<3.15`). API de XTTS-v2
  en https://coqui-tts.readthedocs.io/en/latest/models/xtts.html : `XttsConfig().load_json(...)`,
  `Xtts(config)`, `model.load_checkpoint(config, checkpoint_dir=..., use_deepspeed=False)`,
  `model.get_conditioning_latents(audio_path=[...]) -> (gpt_cond_latent, speaker_embedding)` («You can
  cache for faster inference with same speaker») y `model.inference(text, language, gpt_cond_latent,
  speaker_embedding) -> {"wav": ...}` a 24 kHz. `torch`/`torchaudio` no son dependencias base de
  coqui-tts (solo de sus extras `cpu`/`cuda`): por eso el extra `xtts` de este servicio los declara.
  **Comprobado construyendo la imagen real:** con torch ≥ 2.9, `import TTS` falla con «the torchcodec
  library is required for audio IO» si falta `torchcodec`; por eso el extra pide `coqui-tts[codec]` y
  `torchcodec` 0.17, y la imagen instala `ffmpeg` de Debian (torchcodec carga las bibliotecas de
  FFmpeg del sistema). El `torchcodec` de PyPI enlaza contra CUDA (`libnvrtc.so.13`) y no carga en una
  imagen CPU: `torch`, `torchaudio` **y `torchcodec`** se fijan al índice
  `https://download.pytorch.org/whl/cpu` en `[tool.uv.sources]` (quedan `+cpu` en `uv.lock`).
  Además coqui-tts 0.28.0 importa `six` sin declararlo (`TTS/tts/utils/text/punctuation.py:5`): el
  extra lo añade (six 1.17.0). Con eso, dentro de la imagen real (2,4 GB, sin red, solo lectura)
  importan `torch 2.15.0+cpu`, `torchaudio 2.11.1+cpu`, `torchcodec 0.17.0+cpu` y
  `TTS.tts.models.xtts`, `load_audio()` lee un WAV, y las firmas instaladas son
  `load_checkpoint(config, checkpoint_dir=None, ..., use_deepspeed=False, ...)`,
  `get_conditioning_latents(audio_path, ...)` e `inference(text, language, gpt_cond_latent,
  speaker_embedding, ...)`, las que usa el adaptador.
- aiomqtt 2.5.1: `aiomqtt.Client(hostname, port, username, password, identifier, timeout)` como
  `async with`, `client.subscribe(topic, qos=1)`, `client.messages` (iterador asíncrono) y
  `aiomqtt.MqttError`. Comprobado contra el paquete instalado.

**Versiones verificadas en PyPI el 2026-11-22** (`curl -s https://pypi.org/pypi/<pkg>/json`): fastapi
0.165.0, uvicorn 0.54.0, pydantic 2.14.4, pydantic-settings 2.16.3, httpx 0.28.1, aiomqtt 2.5.1, PyYAML
6.0.4, pytest 9.2.0, pytest-asyncio 1.5.0, ruff 0.17.6, mypy 2.4.1, types-PyYAML 6.0.12.x, hatchling
1.33.0, coqui-tts 0.28.0, torch 2.15.0 (`+cpu` en https://download.pytorch.org/whl/cpu), torchaudio
2.11.1, torchcodec 0.17.0. Imágenes: `python:3.12.16-slim-bookworm` (Docker Hub) y `ghcr.io/astral-sh/uv:0.13.5`
(manifiesto comprobado). Herramientas presentes en el Xeon: `uv` 0.13.5, `python3.12`, `docker`,
`red-team-fuzzer`, `universal-pattern-detector`.

**Prototipo.** El arquitecto ejecutó este plan completo en un directorio temporal fuera del repo:
`uv lock` resuelve 124 paquetes; los 173 tests de abajo pasan con el código de referencia; `ruff
check`, `ruff format --check` y `mypy --strict` salen limpios; `scripts/smoke-docker.sh` imprime
`SMOKE_OK uid=10001 frases=1`; los dos escáneres salen 0. El código de referencia de cada tarea es ese
prototipo: el constructor puede mejorarlo, pero **firmas, nombres de módulo y comportamiento los fijan
los tests**, que no se modifican.

**Decisiones de diseño (del arquitecto).**

1. *Volumen de audio compartido.* voice escribe los WAV en `VOICE_AUDIO_DIR` (defecto `/audio`,
   lectura-escritura) y go2rtc los lee en `VOICE_GO2RTC_AUDIO_DIR` (defecto `/audio`, solo lectura). La
   ruta que viaja a go2rtc es `ffmpeg:/audio/<phrases|free>/<sha256>.wav#audio=<codec>#input=file`: el
   nombre de archivo es un hash hexadecimal calculado por voice; ni el texto ni el cliente la deciden.
2. *Caché.* Clave `sha256(engine_id \0 huella_voz \0 texto)`. Frases en `phrases/` (se podan las que ya
   no corresponden en cada arranque), texto libre en `free/` con tope de archivos
   (`VOICE_FREE_CACHE_MAX`, se borran los más viejos). `cached=true` ⇒ `synth_ms=0`.
3. *Latentes.* `voice_fingerprint()` = sha256 de nombre+contenido de cada `*.wav` regular de las
   muestras. `LatentStore` guarda bytes opacos en `/data/latents/<huella>.bin` (0600, escritura
   atómica) y borra los de huellas anteriores; el adaptador XTTS serializa con `torch.save` y lee con
   `torch.load(..., weights_only=True)`.
4. *Piso (falla cerrado).* `/speak` exige piso conocido, `generation` igual, `camera` igual a la del
   piso, no vencido (`expires_at`), y titular `bot` para `holder=bot` u `owner` para
   `holder=owner_tts`. Sin piso (MQTT caído, payload inválido, aún no llegó el retenido) todo es 409 y
   se corta lo que suene. El piso se vuelve a comprobar tras sintetizar y tras el POST a go2rtc (si
   cambió mientras tanto, se corta y 409).
5. *Barge-in < 200 ms.* Al cambiar la generación se manda en paralelo el POST de corte a cada sink con
   reproducción registrada, con plazo **total** de 150 ms (`asyncio.timeout`; el timeout de httpx es por
   lectura y `httpx.MockTransport` no lo aplica).
6. *Códigos que el contrato no enumera* (se anotan como hueco del contrato en el informe): 401 sin
   Bearer válido, 404 cámara ausente de `cameras.yml` o sin `audio_sink` y frase desconocida, 411/413
   tope de cuerpo (4 KiB), 429 rate limit por cámara, 502 si go2rtc rechaza o no responde.
7. *Logs.* JSON por línea; del texto solo `text_len` y `text_sha256` (16 hex). El 422 no devuelve el
   valor recibido (FastAPI por defecto lo devuelve en `input`).
8. *Funciones de ≤ 50 líneas* (el detector de olores marca las más largas): por eso `api.py` registra
   manejadores en `_install_handlers`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Hay solo dos motores TTS (XTTS y el falso) y la
  regla de conveniencia de Strategy (`claude-arquitecto.sh patron strategy`) pide 3 o más ramas: con dos
  basta el `Protocol` `TtsEngine` que exige el encargo y un `if` en `build_engine`. El resto son
  funciones y clases pequeñas sin acoplamiento probado; no se introduce ningún patrón.

## Reglas para el constructor (valen en todas las tareas)

- Solo se toca `services/voice/**`. Nada en `docs/`, `deploy/`, `config/` ni en la raíz.
- TDD por tarea: escribir los tests **tal cual** están aquí, correr el rojo con `verificar.sh --rojo`,
  escribir el código, correr el verde, commit local.
- Commit por tarea, mensaje en español, **sin ninguna atribución a IA** (`Co-Authored-By` prohibido):
  `git add services/voice && git commit --only -m "<mensaje>" -- services/voice`. Nada de push.
- `uv.lock` se versiona. No se commitea `.venv/`, `__pycache__/`, `.pytest_cache/`, `.mypy_cache/` ni
  `.ruff_cache/`: la Tarea 1 crea `services/voice/.gitignore` con esas cinco líneas (las tres últimas no
  están en el `.gitignore` raíz).
- Sin red ni modelos en la suite: no instalar el extra `xtts` para los tests (`uv sync --extra dev`).
  `torch` y `TTS` solo se importan **dentro** de `XttsEngine.__init__`; `aiomqtt` solo dentro de
  `aiomqtt_factory`.
- Los tests no se editan. Si uno parece equivocado, detenerse y reportarlo (replanifica el arquitecto).
- No tocar la skill del arquitecto ni sus scripts.

## Tarea 1 — Esqueleto del servicio: empaquetado, configuración, catálogo y motor falso

**Archivos (todos nuevos):** `services/voice/pyproject.toml`, `services/voice/uv.lock` (generado con
`cd services/voice && uv lock --python 3.12`), `services/voice/.gitignore`, `services/voice/.env.example`,
`services/voice/src/sentinel_voice/__init__.py`, `config.py`, `catalog.py`, `engine.py`;
`services/voice/tests/conftest.py`, `test_config.py`, `test_catalog.py`, `test_engine.py`.

**Contratos.**

- `Settings` (`pydantic-settings`, `env_file=None`): secretos como `SecretStr`; el token interno de menos
  de 32 caracteres se rechaza; `GO2RTC_URL` solo `http(s)://host[:puerto]` sin credenciales, ruta, query
  ni fragmento (el host de go2rtc es configuración del despliegue, jamás dato de una petición).
- `load_catalog(config_dir) -> Catalog(sinks: dict[camara, audio_sink], phrases: dict[id, texto])` con
  `yaml.safe_load`, tope de 256 KiB por archivo, ids y `audio_sink` contra `^[a-z0-9_]{1,32}$`, frases
  de 1..200 caracteres sin caracteres de control. Una cámara sin `audio_sink` no entra en `sinks`.
- `TtsEngine` (`Protocol`): propiedad `engine_id: str` y `synthesize(text: str) -> Synthesis(wav: bytes,
  sample_rate: int)`, donde `wav` es WAV PCM16 mono. `FakeEngine` determinista (tono que depende del
  sha256 del texto, 24 kHz, contador `calls`). `pcm16_wav()` y `assert_pcm16_mono()` con la stdlib.

`services/voice/.gitignore`:

```text
.venv/
__pycache__/
.pytest_cache/
.mypy_cache/
.ruff_cache/
```

**`services/voice/pyproject.toml`**

````toml
[project]
name = "sentinel-voice"
version = "0.1.0"
description = "TTS con voz clonada y reproduccion en go2rtc para hefesto-home-sentinel"
requires-python = ">=3.12,<3.13"
dependencies = [
    "fastapi>=0.165,<0.166",
    "uvicorn>=0.54,<0.55",
    "pydantic>=2.14,<3",
    "pydantic-settings>=2.16,<3",
    "httpx>=0.28,<0.29",
    "aiomqtt>=2.5,<3",
    "pyyaml>=6.0.4,<7",
]

[project.optional-dependencies]
dev = [
    "pytest>=9.2,<10",
    "pytest-asyncio>=1.5,<2",
    "ruff>=0.17,<0.18",
    "mypy>=2.4,<3",
    "types-PyYAML>=6.0.12,<7",
]
xtts = [
    "coqui-tts[codec]>=0.28,<0.29",
    "torch>=2.15,<3",
    "torchaudio>=2.11,<3",
    "torchcodec>=0.17,<0.18",
    # coqui-tts 0.28.0 importa `six` (TTS/tts/utils/text/punctuation.py) sin declararlo.
    "six>=1.17,<2",
]

[project.scripts]
sentinel-voice = "sentinel_voice.main:run"

[build-system]
requires = ["hatchling>=1.33,<2"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/sentinel_voice"]

[tool.uv]
environments = ["sys_platform == 'linux' and platform_machine == 'x86_64'"]

[[tool.uv.index]]
name = "pytorch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true

[tool.uv.sources]
torch = [{ index = "pytorch-cpu" }]
torchaudio = [{ index = "pytorch-cpu" }]
torchcodec = [{ index = "pytorch-cpu" }]

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["tests"]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"

[tool.ruff]
line-length = 100
target-version = "py312"
src = ["src", "tests"]

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM", "ANN", "S"]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101", "S105", "S106", "ANN401"]

[tool.mypy]
python_version = "3.12"
strict = true
files = ["src", "tests"]
mypy_path = "src:tests"

[[tool.mypy.overrides]]
module = ["TTS.*", "torch", "torch.*"]
ignore_missing_imports = true
````

**`services/voice/.env.example`**

````text
# sentinel-voice: nombres de variables y valores inertes. Los reales los inyecta compose.
SENTINEL_INTERNAL_TOKEN=cambiar-por-un-valor-aleatorio-de-32-o-mas
MQTT_HOST=mosquitto
MQTT_PORT=1883
MQTT_USERNAME=voice
MQTT_PASSWORD=cambiar
GO2RTC_URL=http://go2rtc:1984
CONFIG_DIR=/config
VOICE_ENGINE=xtts
VOICE_LANGUAGE=es
VOICE_SAMPLES_DIR=/secrets/voice_samples
VOICE_DATA_DIR=/data
VOICE_MODELS_DIR=/models/xtts_v2
VOICE_AUDIO_DIR=/audio
VOICE_GO2RTC_AUDIO_DIR=/audio
VOICE_AUDIO_CODEC=pcma
VOICE_RATE_MAX=10
VOICE_RATE_WINDOW_S=60
VOICE_FREE_CACHE_MAX=100
VOICE_PORT=8081
````

**Tests (escribir primero):**

**`services/voice/tests/conftest.py`**

````python
from __future__ import annotations

from pathlib import Path

import pytest

from sentinel_voice.engine import FakeEngine

TOKEN = "t" * 40

CAMERAS_YML = """\
cameras:
  porton:
    name: "Portón"
    audio_sink: porton_out
    alert_zones: [porton, antejardin]
  patio:
    name: "Patio"
    audio_sink: patio_out
  muda:
    name: "Sin parlante"
"""

PHRASES_YML = """\
phrases:
  paquete: "Hola, deja el paquete en la reja, gracias."
  retirese: "Propiedad monitoreada, por favor retírese."
"""


@pytest.fixture
def config_dir(tmp_path: Path) -> Path:
    path = tmp_path / "config"
    path.mkdir()
    (path / "cameras.yml").write_text(CAMERAS_YML, encoding="utf-8")
    (path / "phrases.yml").write_text(PHRASES_YML, encoding="utf-8")
    return path


@pytest.fixture
def samples_dir(tmp_path: Path) -> Path:
    path = tmp_path / "voice_samples"
    path.mkdir()
    (path / "a.wav").write_bytes(FakeEngine().synthesize("muestra a").wav)
    (path / "b.wav").write_bytes(FakeEngine().synthesize("muestra b").wav)
    return path


@pytest.fixture
def base_env(
    monkeypatch: pytest.MonkeyPatch, tmp_path: Path, config_dir: Path, samples_dir: Path
) -> dict[str, str]:
    env = {
        "SENTINEL_INTERNAL_TOKEN": TOKEN,
        "MQTT_PASSWORD": "inerte",
        "CONFIG_DIR": str(config_dir),
        "VOICE_ENGINE": "fake",
        "VOICE_SAMPLES_DIR": str(samples_dir),
        "VOICE_DATA_DIR": str(tmp_path / "data"),
        "VOICE_AUDIO_DIR": str(tmp_path / "audio"),
    }
    for name, value in env.items():
        monkeypatch.setenv(name, value)
    return env
````

**`services/voice/tests/test_config.py`**

````python
from __future__ import annotations

import re
from pathlib import Path

import pytest
from pydantic import ValidationError

from sentinel_voice.config import Settings

ENV_EXAMPLE = Path(__file__).resolve().parents[1] / ".env.example"
# Armada por partes: los escaneres de secretos marcan las URL con credenciales pegadas.
CRED_URL = "http://" + "usuario:clave" + "@go2rtc:1984"


def _settings() -> Settings:
    return Settings()  # type: ignore[call-arg]


def test_defaults_del_contrato(base_env: dict[str, str]) -> None:
    settings = _settings()
    assert settings.go2rtc_url == "http://go2rtc:1984"
    assert settings.mqtt_host == "mosquitto"
    assert settings.mqtt_port == 1883
    assert settings.mqtt_username == "voice"
    assert settings.voice_port == 8081
    assert settings.voice_audio_codec == "pcma"
    assert settings.voice_go2rtc_audio_dir == "/audio"


def test_token_corto_se_rechaza(base_env: dict[str, str], monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("SENTINEL_INTERNAL_TOKEN", "x" * 31)
    with pytest.raises(ValidationError):
        _settings()


def test_token_ausente_se_rechaza(
    base_env: dict[str, str], monkeypatch: pytest.MonkeyPatch
) -> None:
    monkeypatch.delenv("SENTINEL_INTERNAL_TOKEN")
    with pytest.raises(ValidationError):
        _settings()


def test_secretos_no_salen_en_repr(base_env: dict[str, str]) -> None:
    text = repr(_settings())
    assert base_env["SENTINEL_INTERNAL_TOKEN"] not in text
    assert "inerte" not in text


@pytest.mark.parametrize(
    "url",
    [
        "ftp://go2rtc:1984",
        CRED_URL,
        "http://go2rtc:1984/api?x=1",
        "http://go2rtc:1984/otra",
        "go2rtc:1984",
    ],
)
def test_go2rtc_url_invalida(
    base_env: dict[str, str], monkeypatch: pytest.MonkeyPatch, url: str
) -> None:
    monkeypatch.setenv("GO2RTC_URL", url)
    with pytest.raises(ValidationError):
        _settings()


def test_no_lee_archivo_env(
    base_env: dict[str, str], monkeypatch: pytest.MonkeyPatch, tmp_path: Path
) -> None:
    (tmp_path / ".env").write_text("VOICE_PORT=9999\n", encoding="utf-8")
    monkeypatch.chdir(tmp_path)
    assert _settings().voice_port == 8081


def test_env_example_cubre_todos_los_campos_y_es_inerte() -> None:
    lines = [
        line
        for line in ENV_EXAMPLE.read_text(encoding="utf-8").splitlines()
        if line and not line.startswith("#")
    ]
    names = {line.split("=", 1)[0] for line in lines}
    assert names == {name.upper() for name in Settings.model_fields}
    values = dict(line.split("=", 1) for line in lines)
    assert values["SENTINEL_INTERNAL_TOKEN"].startswith("cambiar-")
    assert values["MQTT_PASSWORD"] == "cambiar"
    assert not re.search(r"[A-Za-z0-9+/]{40,}", ENV_EXAMPLE.read_text(encoding="utf-8"))
````

**`services/voice/tests/test_catalog.py`**

````python
from __future__ import annotations

from pathlib import Path

import pytest

from sentinel_voice.catalog import CatalogError, load_catalog


def test_carga_sinks_y_frases(config_dir: Path) -> None:
    catalog = load_catalog(config_dir)
    assert catalog.sinks == {"porton": "porton_out", "patio": "patio_out"}
    assert catalog.phrases["paquete"] == "Hola, deja el paquete en la reja, gracias."
    assert set(catalog.phrases) == {"paquete", "retirese"}


@pytest.mark.parametrize(
    "cameras",
    [
        "cameras:\n  Porton:\n    audio_sink: x\n",
        "cameras:\n  porton:\n    audio_sink: 'rtsp://evil/x'\n",
        "cameras:\n  porton:\n    audio_sink: 'a b'\n",
        "cameras: [porton]\n",
        "otra: {}\n",
    ],
)
def test_cameras_invalido(config_dir: Path, cameras: str) -> None:
    (config_dir / "cameras.yml").write_text(cameras, encoding="utf-8")
    with pytest.raises(CatalogError):
        load_catalog(config_dir)


@pytest.mark.parametrize(
    "phrases",
    [
        "phrases:\n  hola: ''\n",
        "phrases:\n  hola: '" + "a" * 201 + "'\n",
        'phrases:\n  hola: "con\\u0007campana"\n',
        "phrases:\n  Hola: 'x'\n",
        "phrases:\n  hola: 5\n",
    ],
)
def test_phrases_invalido(config_dir: Path, phrases: str) -> None:
    (config_dir / "phrases.yml").write_text(phrases, encoding="utf-8")
    with pytest.raises(CatalogError):
        load_catalog(config_dir)


def test_falta_archivo(config_dir: Path) -> None:
    (config_dir / "phrases.yml").unlink()
    with pytest.raises(CatalogError):
        load_catalog(config_dir)


def test_yaml_no_ejecuta_objetos(config_dir: Path) -> None:
    (config_dir / "phrases.yml").write_text(
        "phrases: !!python/object/apply:os.system ['true']\n", encoding="utf-8"
    )
    with pytest.raises(Exception):  # noqa: B017, PT011 - yaml.safe_load lo rechaza
        load_catalog(config_dir)
````

**`services/voice/tests/test_engine.py`**

````python
from __future__ import annotations

import io
import wave
from array import array

import pytest

from sentinel_voice.engine import FakeEngine, TtsEngine, assert_pcm16_mono, pcm16_wav


def test_fake_es_determinista_y_distingue_textos() -> None:
    first = FakeEngine().synthesize("hola")
    again = FakeEngine().synthesize("hola")
    other = FakeEngine().synthesize("chao")
    assert first.wav == again.wav
    assert first.wav != other.wav


def test_fake_entrega_wav_pcm16_mono() -> None:
    engine: TtsEngine = FakeEngine()
    result = engine.synthesize("hola")
    with wave.open(io.BytesIO(result.wav), "rb") as wav:
        assert wav.getnchannels() == 1
        assert wav.getsampwidth() == 2
        assert wav.getframerate() == result.sample_rate == 24000
        assert wav.getnframes() > 0
    rate, duration = assert_pcm16_mono(result.wav)
    assert rate == 24000
    assert duration > 0.1


def test_fake_cuenta_llamadas() -> None:
    engine = FakeEngine()
    engine.synthesize("a")
    engine.synthesize("b")
    assert engine.calls == 2
    assert engine.engine_id == "fake-1"


def _wav(channels: int, width: int) -> bytes:
    buffer = io.BytesIO()
    with wave.open(buffer, "wb") as out:
        out.setnchannels(channels)
        out.setsampwidth(width)
        out.setframerate(8000)
        out.writeframes(b"\x00" * channels * width * 10)
    return buffer.getvalue()


@pytest.mark.parametrize("bad", [b"", b"no es wav", _wav(2, 2), _wav(1, 1)])
def test_assert_pcm16_mono_rechaza(bad: bytes) -> None:
    with pytest.raises(ValueError):  # noqa: PT011
        assert_pcm16_mono(bad)


def test_pcm16_wav_exige_int16() -> None:
    with pytest.raises(ValueError):  # noqa: PT011
        pcm16_wav(array("b", [1, 2]), 8000)
    assert assert_pcm16_mono(pcm16_wav(array("h", [0, 1, -1]), 8000))[0] == 8000
````

**Código de referencia:**

**`services/voice/src/sentinel_voice/__init__.py`**

````python
"""sentinel-voice: TTS con voz clonada y reproduccion en go2rtc."""
````

**`services/voice/src/sentinel_voice/config.py`**

````python
from __future__ import annotations

from functools import lru_cache
from pathlib import Path
from typing import Literal
from urllib.parse import urlsplit

from pydantic import Field, SecretStr, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict

AudioCodec = Literal["pcma", "pcmu", "pcma/16000", "pcmu/16000", "opus", "aac"]


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=None, extra="ignore")

    sentinel_internal_token: SecretStr
    mqtt_host: str = "mosquitto"
    mqtt_port: int = Field(default=1883, ge=1, le=65535)
    mqtt_username: str = "voice"
    mqtt_password: SecretStr
    go2rtc_url: str = "http://go2rtc:1984"
    config_dir: Path = Path("/config")
    voice_engine: Literal["xtts", "fake"] = "xtts"
    voice_language: str = Field(default="es", pattern=r"^[a-z]{2}(-[a-z]{2})?$")
    voice_samples_dir: Path = Path("/secrets/voice_samples")
    voice_data_dir: Path = Path("/data")
    voice_models_dir: Path = Path("/models/xtts_v2")
    voice_audio_dir: Path = Path("/audio")
    voice_go2rtc_audio_dir: str = Field(default="/audio", pattern=r"^/[A-Za-z0-9_./-]{0,200}$")
    voice_audio_codec: AudioCodec = "pcma"
    voice_rate_max: int = Field(default=10, ge=1, le=1000)
    voice_rate_window_s: float = Field(default=60.0, gt=0, le=3600)
    voice_free_cache_max: int = Field(default=100, ge=1, le=10000)
    voice_port: int = Field(default=8081, ge=1, le=65535)

    @field_validator("sentinel_internal_token")
    @classmethod
    def _token_largo(cls, value: SecretStr) -> SecretStr:
        if len(value.get_secret_value()) < 32:
            raise ValueError("SENTINEL_INTERNAL_TOKEN debe tener al menos 32 caracteres")
        return value

    @field_validator("go2rtc_url")
    @classmethod
    def _url_fija(cls, value: str) -> str:
        parts = urlsplit(value)
        if parts.scheme not in ("http", "https") or not parts.hostname:
            raise ValueError("GO2RTC_URL debe ser http(s)://host[:puerto]")
        if parts.username or parts.password or parts.query or parts.fragment:
            raise ValueError("GO2RTC_URL no admite credenciales, query ni fragmento")
        if parts.path not in ("", "/"):
            raise ValueError("GO2RTC_URL no admite ruta")
        return value.rstrip("/")


@lru_cache
def get_settings() -> Settings:
    return Settings()  # type: ignore[call-arg]
````

**`services/voice/src/sentinel_voice/catalog.py`**

````python
from __future__ import annotations

import re
from dataclasses import dataclass
from pathlib import Path
from typing import Any

import yaml

ID_PATTERN = r"^[a-z0-9_]{1,32}$"
_ID_RE = re.compile(ID_PATTERN)
MAX_CONFIG_BYTES = 256 * 1024
MAX_TEXT_CHARS = 200


class CatalogError(ValueError):
    """Configuracion compartida invalida."""


@dataclass(frozen=True)
class Catalog:
    sinks: dict[str, str]
    phrases: dict[str, str]


def has_control_chars(text: str) -> bool:
    import unicodedata

    return any(unicodedata.category(ch).startswith("C") for ch in text)


def _load_mapping(path: Path, root: str) -> dict[str, Any]:
    if not path.is_file():
        raise CatalogError(f"falta {path.name}")
    if path.stat().st_size > MAX_CONFIG_BYTES:
        raise CatalogError(f"{path.name} supera {MAX_CONFIG_BYTES} bytes")
    data = yaml.safe_load(path.read_text(encoding="utf-8"))
    if not isinstance(data, dict) or not isinstance(data.get(root), dict):
        raise CatalogError(f"{path.name}: se esperaba la clave '{root}' con un mapa")
    section: dict[str, Any] = data[root]
    return section


def _valid_id(value: object) -> bool:
    return isinstance(value, str) and _ID_RE.fullmatch(value) is not None


def load_catalog(config_dir: Path) -> Catalog:
    sinks: dict[str, str] = {}
    for camera, spec in _load_mapping(config_dir / "cameras.yml", "cameras").items():
        if not _valid_id(camera):
            raise CatalogError("cameras.yml: id de camara invalido")
        sink = spec.get("audio_sink") if isinstance(spec, dict) else None
        if sink is None:
            continue
        if not _valid_id(sink):
            raise CatalogError(f"cameras.yml: audio_sink invalido en {camera}")
        sinks[camera] = sink
    phrases: dict[str, str] = {}
    for phrase_id, text in _load_mapping(config_dir / "phrases.yml", "phrases").items():
        if not _valid_id(phrase_id):
            raise CatalogError("phrases.yml: id de frase invalido")
        if (
            not isinstance(text, str)
            or not 1 <= len(text) <= MAX_TEXT_CHARS
            or not text.strip()
            or has_control_chars(text)
        ):
            raise CatalogError(f"phrases.yml: texto invalido en {phrase_id}")
        phrases[phrase_id] = text
    return Catalog(sinks=sinks, phrases=phrases)
````

**`services/voice/src/sentinel_voice/engine.py`**

````python
from __future__ import annotations

import hashlib
import io
import math
import wave
from array import array
from dataclasses import dataclass
from typing import Protocol


@dataclass(frozen=True)
class Synthesis:
    wav: bytes
    sample_rate: int


class TtsEngine(Protocol):
    @property
    def engine_id(self) -> str: ...

    def synthesize(self, text: str) -> Synthesis: ...


def pcm16_wav(samples: array[int], sample_rate: int) -> bytes:
    """Empaqueta muestras PCM16 mono en un WAV."""
    if samples.typecode != "h":
        raise ValueError("se esperan muestras int16 (typecode 'h')")
    buffer = io.BytesIO()
    with wave.open(buffer, "wb") as out:
        out.setnchannels(1)
        out.setsampwidth(2)
        out.setframerate(sample_rate)
        out.writeframes(samples.tobytes())
    return buffer.getvalue()


def assert_pcm16_mono(wav: bytes) -> tuple[int, float]:
    """Valida WAV PCM16 mono; devuelve (sample_rate, duracion_s)."""
    try:
        with wave.open(io.BytesIO(wav), "rb") as src:
            if src.getnchannels() != 1 or src.getsampwidth() != 2 or src.getcomptype() != "NONE":
                raise ValueError("el motor debe entregar WAV PCM16 mono")
            rate = src.getframerate()
            frames = src.getnframes()
    except (wave.Error, EOFError) as exc:
        raise ValueError("el motor no entrego un WAV valido") from exc
    if rate <= 0 or frames <= 0:
        raise ValueError("WAV vacio")
    return rate, frames / rate


class FakeEngine:
    """Motor determinista para tests y humo: un tono que depende del texto."""

    SAMPLE_RATE = 24000

    def __init__(self) -> None:
        self.calls = 0

    @property
    def engine_id(self) -> str:
        return "fake-1"

    def synthesize(self, text: str) -> Synthesis:
        self.calls += 1
        digest = hashlib.sha256(text.encode("utf-8")).digest()
        freq = 200 + digest[0]
        frames = self.SAMPLE_RATE // 10 + len(text) * 240
        step = 2 * math.pi * freq / self.SAMPLE_RATE
        samples = array("h", (int(12000 * math.sin(step * i)) for i in range(frames)))
        return Synthesis(wav=pcm16_wav(samples, self.SAMPLE_RATE), sample_rate=self.SAMPLE_RATE)
````

**Verificación** (desde la raíz del worktree, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):

1. Rojo, con los tests ya escritos y **antes** de escribir el código de esta tarea (falla por `ModuleNotFoundError`/`FileNotFoundError`; `verificar.sh --rojo` sale 0):

```bash
bash $S/verificar.sh voice 1 --rojo 'cd services/voice && uv run --extra dev pytest -q tests/test_config.py tests/test_catalog.py tests/test_engine.py'
```

2. Verde, con el código escrito (sale 0; pytest termina en `N passed`, ruff en `All checks passed!`, mypy en `Success: no issues found`):

```bash
bash $S/verificar.sh voice 1 'cd services/voice && uv sync --extra dev -q && uv run --extra dev pytest -q tests/test_config.py tests/test_catalog.py tests/test_engine.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
```

Para el rojo de esta tarea deben existir ya `pyproject.toml`, `uv.lock`, `.env.example` y los tests
(así el fallo es por los módulos que faltan y no por el empaquetado).

**Criterios de aceptación.** 32 tests en verde; `uv lock --check` sale 0; el `.env.example` lista
exactamente los campos de `Settings` con valores inertes; ningún secreto aparece en `repr(Settings())`.

## Tarea 2 — Huella de voz, latentes cacheados y caché de síntesis

**Archivos (nuevos):** `services/voice/src/sentinel_voice/voiceprint.py`, `cache.py`;
`services/voice/tests/test_voiceprint.py`, `test_cache.py`.

**Contratos.**

- `list_samples(dir) -> list[Path]`: solo `*.wav` regulares (ni enlaces simbólicos ni otros archivos),
  ordenados; topes `MAX_SAMPLES = 20` y `MAX_SAMPLE_BYTES = 50 MiB` (`VoiceSamplesError`).
- `voice_fingerprint(dir) -> str` (64 hex): cambia si cambia el contenido, el nombre o el conjunto.
- `LatentStore(data_dir).load_or_compute(fingerprint, compute) -> bytes`: llama a `compute` solo si no
  existe `latents/<fingerprint>.bin`; escribe atómico con modo 0600 y borra los `.bin` de otras huellas.
- `SynthCache(audio_dir, engine, voice_fp, free_max)`: `key(text)`, `get_or_synthesize(text, kind) ->
  CacheResult(relative, cached, synth_ms)` con `kind` en `"phrases" | "free"`, escritura atómica, WAV
  validado antes de guardar (un motor que no entrega PCM16 mono no deja archivos), `prune_phrases(texts)`
  y tope de archivos en `free/`.

**Tests (escribir primero):**

**`services/voice/tests/test_voiceprint.py`**

````python
from __future__ import annotations

import stat
from pathlib import Path

import pytest

from sentinel_voice import voiceprint
from sentinel_voice.voiceprint import (
    LatentStore,
    VoiceSamplesError,
    list_samples,
    voice_fingerprint,
)


def test_huella_estable_y_sensible_al_contenido(samples_dir: Path) -> None:
    before = voice_fingerprint(samples_dir)
    assert before == voice_fingerprint(samples_dir)
    assert len(before) == 64
    (samples_dir / "a.wav").write_bytes(b"otra grabacion")
    assert voice_fingerprint(samples_dir) != before


def test_huella_cambia_al_agregar_o_renombrar(samples_dir: Path) -> None:
    before = voice_fingerprint(samples_dir)
    (samples_dir / "c.wav").write_bytes(b"nueva")
    added = voice_fingerprint(samples_dir)
    assert added != before
    (samples_dir / "c.wav").rename(samples_dir / "d.wav")
    assert voice_fingerprint(samples_dir) not in {before, added}


def test_ignora_lo_que_no_es_wav_regular(samples_dir: Path, tmp_path: Path) -> None:
    before = voice_fingerprint(samples_dir)
    (samples_dir / "notas.txt").write_text("x", encoding="utf-8")
    outside = tmp_path / "fuera.wav"
    outside.write_bytes(b"fuera")
    (samples_dir / "enlace.wav").symlink_to(outside)
    assert voice_fingerprint(samples_dir) == before
    assert [p.name for p in list_samples(samples_dir)] == ["a.wav", "b.wav"]


def test_directorio_ausente_no_revienta(tmp_path: Path) -> None:
    assert list_samples(tmp_path / "no_existe") == []
    assert len(voice_fingerprint(tmp_path / "no_existe")) == 64


def test_topes_de_muestras(samples_dir: Path, monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setattr(voiceprint, "MAX_SAMPLE_BYTES", 10)
    with pytest.raises(VoiceSamplesError):
        list_samples(samples_dir)
    monkeypatch.setattr(voiceprint, "MAX_SAMPLE_BYTES", 10**9)
    monkeypatch.setattr(voiceprint, "MAX_SAMPLES", 1)
    with pytest.raises(VoiceSamplesError):
        list_samples(samples_dir)


def test_latentes_se_calculan_una_vez(tmp_path: Path, samples_dir: Path) -> None:
    calls: list[int] = []

    def compute() -> bytes:
        calls.append(1)
        return b"latentes-v1"

    fingerprint = voice_fingerprint(samples_dir)
    assert LatentStore(tmp_path / "data").load_or_compute(fingerprint, compute) == b"latentes-v1"
    assert LatentStore(tmp_path / "data").load_or_compute(fingerprint, compute) == b"latentes-v1"
    assert len(calls) == 1
    stored = LatentStore(tmp_path / "data").path_for(fingerprint)
    assert stored == tmp_path / "data" / "latents" / f"{fingerprint}.bin"
    assert stat.S_IMODE(stored.stat().st_mode) == 0o600


def test_latentes_se_recalculan_si_cambian_las_muestras(tmp_path: Path, samples_dir: Path) -> None:
    store = LatentStore(tmp_path / "data")
    old = voice_fingerprint(samples_dir)
    store.load_or_compute(old, lambda: b"viejos")
    (samples_dir / "a.wav").write_bytes(b"voz regrabada")
    new = voice_fingerprint(samples_dir)
    calls: list[int] = []

    def compute() -> bytes:
        calls.append(1)
        return b"nuevos"

    assert store.load_or_compute(new, compute) == b"nuevos"
    assert len(calls) == 1
    assert not store.path_for(old).exists()
    assert sorted(p.name for p in (tmp_path / "data" / "latents").iterdir()) == [f"{new}.bin"]
````

**`services/voice/tests/test_cache.py`**

````python
from __future__ import annotations

import os
from pathlib import Path

import pytest

from sentinel_voice.cache import SynthCache
from sentinel_voice.engine import FakeEngine, Synthesis, assert_pcm16_mono
from sentinel_voice.voiceprint import voice_fingerprint


def _cache(audio: Path, engine: FakeEngine, fingerprint: str, free_max: int = 100) -> SynthCache:
    return SynthCache(audio, engine, fingerprint, free_max)


def test_miss_y_luego_hit(tmp_path: Path) -> None:
    engine = FakeEngine()
    cache = _cache(tmp_path, engine, "f" * 64)
    first = cache.get_or_synthesize("hola", "phrases")
    assert first.cached is False
    assert first.synth_ms >= 0
    assert first.relative == f"phrases/{cache.key('hola')}.wav"
    assert_pcm16_mono((tmp_path / first.relative).read_bytes())
    second = cache.get_or_synthesize("hola", "phrases")
    assert second.cached is True
    assert second.synth_ms == 0
    assert second.relative == first.relative
    assert engine.calls == 1


def test_hit_sobrevive_a_un_reinicio(tmp_path: Path) -> None:
    _cache(tmp_path, FakeEngine(), "f" * 64).get_or_synthesize("hola", "phrases")
    engine = FakeEngine()
    assert _cache(tmp_path, engine, "f" * 64).get_or_synthesize("hola", "phrases").cached is True
    assert engine.calls == 0


def test_la_clave_depende_de_texto_voz_y_motor(tmp_path: Path) -> None:
    class OtroMotor(FakeEngine):
        @property
        def engine_id(self) -> str:
            return "otro-1"

    base = _cache(tmp_path, FakeEngine(), "a" * 64)
    assert len(base.key("hola")) == 64
    assert base.key("hola") != base.key("hola ")
    assert base.key("hola") != _cache(tmp_path, FakeEngine(), "b" * 64).key("hola")
    assert base.key("hola") != _cache(tmp_path, OtroMotor(), "a" * 64).key("hola")
    assert "hola" not in base.key("hola")


def test_cambiar_las_muestras_invalida_la_cache(tmp_path: Path, samples_dir: Path) -> None:
    audio = tmp_path / "audio"
    engine = FakeEngine()
    old = _cache(audio, engine, voice_fingerprint(samples_dir))
    stale = old.get_or_synthesize("hola", "phrases")
    (samples_dir / "a.wav").write_bytes(b"voz regrabada")
    new = _cache(audio, engine, voice_fingerprint(samples_dir))
    fresh = new.get_or_synthesize("hola", "phrases")
    assert fresh.cached is False
    assert fresh.relative != stale.relative
    assert engine.calls == 2
    assert new.prune_phrases(["hola"]) == 1
    assert not (audio / stale.relative).exists()
    assert (audio / fresh.relative).exists()


def test_prune_borra_frases_que_ya_no_estan(tmp_path: Path) -> None:
    cache = _cache(tmp_path, FakeEngine(), "f" * 64)
    keep = cache.get_or_synthesize("se queda", "phrases")
    gone = cache.get_or_synthesize("se va", "phrases")
    free = cache.get_or_synthesize("libre", "free")
    assert cache.prune_phrases(["se queda"]) == 1
    assert (tmp_path / keep.relative).exists()
    assert not (tmp_path / gone.relative).exists()
    assert (tmp_path / free.relative).exists()


def test_texto_libre_tiene_tope_de_archivos(tmp_path: Path) -> None:
    cache = _cache(tmp_path, FakeEngine(), "f" * 64, free_max=2)
    results = []
    for index, text in enumerate(["uno", "dos", "tres"]):
        result = cache.get_or_synthesize(text, "free")
        os.utime(tmp_path / result.relative, ns=(index * 10**9, index * 10**9))
        results.append(result)
    cache.get_or_synthesize("cuatro", "free")
    names = {p.name for p in (tmp_path / "free").glob("*.wav")}
    assert len(names) == 2
    assert Path(results[0].relative).name not in names
    assert Path(results[1].relative).name not in names


def test_rechaza_audio_que_no_es_pcm16_mono(tmp_path: Path) -> None:
    class MotorRoto(FakeEngine):
        def synthesize(self, text: str) -> Synthesis:
            return Synthesis(wav=b"basura", sample_rate=24000)

    cache = _cache(tmp_path, MotorRoto(), "f" * 64)
    with pytest.raises(ValueError):  # noqa: PT011
        cache.get_or_synthesize("hola", "phrases")
    assert list(tmp_path.rglob("*.wav")) == []
    assert list(tmp_path.rglob("*.tmp")) == []
````

**Código de referencia:**

**`services/voice/src/sentinel_voice/voiceprint.py`**

````python
from __future__ import annotations

import hashlib
import os
from collections.abc import Callable
from pathlib import Path

MAX_SAMPLE_BYTES = 50 * 1024 * 1024
MAX_SAMPLES = 20


class VoiceSamplesError(ValueError):
    """Muestras de voz ausentes o fuera de tope."""


def list_samples(samples_dir: Path) -> list[Path]:
    if not samples_dir.is_dir():
        return []
    found = sorted(
        p
        for p in samples_dir.iterdir()
        if p.suffix == ".wav" and p.is_file() and not p.is_symlink()
    )
    if len(found) > MAX_SAMPLES:
        raise VoiceSamplesError(f"mas de {MAX_SAMPLES} muestras de voz")
    for path in found:
        if path.stat().st_size > MAX_SAMPLE_BYTES:
            raise VoiceSamplesError("una muestra de voz supera el tope de tamano")
    return found


def voice_fingerprint(samples_dir: Path) -> str:
    """Huella sha256 de nombres y contenido de las muestras (cambia si cambia cualquiera)."""
    outer = hashlib.sha256()
    for path in list_samples(samples_dir):
        inner = hashlib.sha256()
        with path.open("rb") as handle:
            for chunk in iter(lambda: handle.read(1 << 20), b""):
                inner.update(chunk)
        outer.update(path.name.encode("utf-8") + b"\0" + inner.digest())
    return outer.hexdigest()


class LatentStore:
    """Guarda los latentes de voz (bytes opacos) por huella de las muestras."""

    def __init__(self, data_dir: Path) -> None:
        self._dir = data_dir / "latents"

    def path_for(self, fingerprint: str) -> Path:
        return self._dir / f"{fingerprint}.bin"

    def load_or_compute(self, fingerprint: str, compute: Callable[[], bytes]) -> bytes:
        target = self.path_for(fingerprint)
        if target.is_file():
            return target.read_bytes()
        blob = compute()
        self._dir.mkdir(parents=True, exist_ok=True)
        tmp = target.with_suffix(".tmp")
        fd = os.open(tmp, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
        with os.fdopen(fd, "wb") as handle:
            handle.write(blob)
        os.replace(tmp, target)
        for other in self._dir.glob("*.bin"):
            if other != target:
                other.unlink(missing_ok=True)
        return blob
````

**`services/voice/src/sentinel_voice/cache.py`**

````python
from __future__ import annotations

import hashlib
import os
import time
from dataclasses import dataclass
from pathlib import Path
from typing import Literal

from sentinel_voice.engine import TtsEngine, assert_pcm16_mono

Kind = Literal["phrases", "free"]


@dataclass(frozen=True)
class CacheResult:
    relative: str
    cached: bool
    synth_ms: int


class SynthCache:
    """Cache de WAV por sha256(motor, huella de voz, texto) en el volumen de audio."""

    def __init__(self, audio_dir: Path, engine: TtsEngine, voice_fp: str, free_max: int) -> None:
        self._dir = audio_dir
        self._engine = engine
        self._voice_fp = voice_fp
        self._free_max = free_max

    def key(self, text: str) -> str:
        material = "\0".join((self._engine.engine_id, self._voice_fp, text))
        return hashlib.sha256(material.encode("utf-8")).hexdigest()

    def get_or_synthesize(self, text: str, kind: Kind) -> CacheResult:
        relative = f"{kind}/{self.key(text)}.wav"
        target = self._dir / relative
        if target.is_file():
            if kind == "free":
                os.utime(target)
            return CacheResult(relative, True, 0)
        started = time.perf_counter()
        result = self._engine.synthesize(text)
        synth_ms = int((time.perf_counter() - started) * 1000)
        assert_pcm16_mono(result.wav)
        target.parent.mkdir(parents=True, exist_ok=True)
        tmp = target.with_suffix(".tmp")
        tmp.write_bytes(result.wav)
        os.chmod(tmp, 0o644)
        os.replace(tmp, target)
        if kind == "free":
            self._evict_free()
        return CacheResult(relative, False, synth_ms)

    def prune_phrases(self, texts: list[str]) -> int:
        """Borra los WAV de frases que ya no corresponden (otra voz, motor o texto)."""
        keep = {f"{self.key(text)}.wav" for text in texts}
        removed = 0
        for path in (self._dir / "phrases").glob("*.wav"):
            if path.name not in keep:
                path.unlink(missing_ok=True)
                removed += 1
        return removed

    def _evict_free(self) -> None:
        files = sorted((self._dir / "free").glob("*.wav"), key=lambda p: p.stat().st_mtime_ns)
        for path in files[: max(0, len(files) - self._free_max)]:
            path.unlink(missing_ok=True)
````

**Verificación** (desde la raíz del worktree, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):

1. Rojo, con los tests ya escritos y **antes** de escribir el código de esta tarea (falla por `ModuleNotFoundError`/`FileNotFoundError`; `verificar.sh --rojo` sale 0):

```bash
bash $S/verificar.sh voice 2 --rojo 'cd services/voice && uv run --extra dev pytest -q tests/test_voiceprint.py tests/test_cache.py'
```

2. Verde, con el código escrito (sale 0; pytest termina en `N passed`, ruff en `All checks passed!`, mypy en `Success: no issues found`):

```bash
bash $S/verificar.sh voice 2 'cd services/voice && uv sync --extra dev -q && uv run --extra dev pytest -q tests/test_voiceprint.py tests/test_cache.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
```

**Criterios de aceptación.** 14 tests en verde: acierto de caché (`cached=True`, `synth_ms=0`, el motor
no se vuelve a llamar, también tras «reiniciar»), invalidación al cambiar las muestras (clave nueva y
poda del WAV viejo), latentes calculados una sola vez y recalculados al cambiar las muestras.

## Tarea 3 — Piso de audio, rate limit y reproductor go2rtc

**Archivos (nuevos):** `services/voice/src/sentinel_voice/floor.py`, `ratelimit.py`, `player.py`;
`services/voice/tests/test_floor.py`, `test_ratelimit.py`, `test_player.py`.

**Contratos.**

- `parse_floor(payload: bytes) -> Floor` (pydantic, inmutable): `generation` entero estricto ≥ 0,
  `holder` en `idle|bot|owner`, `camera` con el regex de ids o `null`, `expires_at` con zona horaria o
  `null`; tope de 1024 bytes; lo inválido lanza `ValueError` (`pydantic.ValidationError` lo es).
- `RateLimiter(max_events, window_s, clock).allow(key) -> bool`: ventana deslizante por clave; los
  rechazos no consumen cupo.
- `Go2rtcPlayer(client, go2rtc_audio_dir, codec)`: `play(sink, relative)` → `POST /api/streams` con
  `params={"dst": sink, "src": "ffmpeg:<dir>/<relative>#audio=<codec>#input=file"}` (httpx codifica el
  `#` como `%23`); `stop(sink)` → mismo POST con `src=""`. Cualquier estado ≠ 200, error de red o plazo
  vencido es `PlaybackError` (el mensaje no lleva la URL). Plazo total 3 s para `play` y **0,15 s** para
  `stop`, con `asyncio.timeout`. `make_go2rtc_client(base_url, transport=None)`: `trust_env=False`,
  `follow_redirects=False`.

**Tests (escribir primero):**

**`services/voice/tests/test_floor.py`**

````python
from __future__ import annotations

import json
from datetime import UTC, datetime

import pytest

from sentinel_voice.floor import FLOOR_TOPIC, parse_floor


def _payload(**overrides: object) -> bytes:
    data: dict[str, object] = {
        "holder": "bot",
        "generation": 7,
        "camera": "porton",
        "expires_at": "2026-11-22T03:10:00Z",
    }
    data.update(overrides)
    return json.dumps(data).encode("utf-8")


def test_tema_del_contrato() -> None:
    assert FLOOR_TOPIC == "sentinel/audio/floor"


def test_parsea_el_piso_del_contrato() -> None:
    floor = parse_floor(_payload())
    assert floor.holder == "bot"
    assert floor.generation == 7
    assert floor.camera == "porton"
    assert floor.expires_at == datetime(2026, 11, 22, 3, 10, tzinfo=UTC)


def test_piso_idle() -> None:
    floor = parse_floor(_payload(holder="idle", camera=None, expires_at=None))
    assert floor.holder == "idle"
    assert floor.camera is None
    assert floor.expires_at is None


@pytest.mark.parametrize(
    "payload",
    [
        b"",
        b"no json",
        b"[]",
        _payload(holder="intruso"),
        _payload(generation=-1),
        _payload(generation="7"),
        _payload(camera="../x"),
        _payload(expires_at="2026-11-22T03:10:00"),
        b"{" + b" " * 2000 + b"}",
    ],
)
def test_payload_invalido(payload: bytes) -> None:
    with pytest.raises(ValueError):  # noqa: PT011
        parse_floor(payload)
````

**`services/voice/tests/test_ratelimit.py`**

````python
from __future__ import annotations

from sentinel_voice.ratelimit import RateLimiter


def test_tope_por_clave_y_ventana_deslizante() -> None:
    now = [100.0]
    limiter = RateLimiter(2, 10.0, lambda: now[0])
    assert limiter.allow("porton")
    assert limiter.allow("porton")
    assert not limiter.allow("porton")
    assert limiter.allow("patio")
    now[0] = 109.9
    assert not limiter.allow("porton")
    now[0] = 110.0
    assert limiter.allow("porton")
    assert limiter.allow("porton")
    assert not limiter.allow("porton")


def test_los_rechazos_no_consumen_cupo() -> None:
    now = [0.0]
    limiter = RateLimiter(1, 10.0, lambda: now[0])
    assert limiter.allow("porton")
    for _ in range(50):
        now[0] += 0.1
        assert not limiter.allow("porton")
    now[0] = 10.0
    assert limiter.allow("porton")
````

**`services/voice/tests/test_player.py`**

````python
from __future__ import annotations

import asyncio
import time

import httpx
import pytest

from sentinel_voice.player import Go2rtcPlayer, PlaybackError, make_go2rtc_client


def _player(handler: httpx.MockTransport) -> Go2rtcPlayer:
    client = make_go2rtc_client("http://go2rtc:1984", handler)
    return Go2rtcPlayer(client, "/audio", "pcma")


async def test_play_usa_la_api_stream_to_camera() -> None:
    seen: list[httpx.Request] = []

    def handler(request: httpx.Request) -> httpx.Response:
        seen.append(request)
        return httpx.Response(200, json={})

    await _player(httpx.MockTransport(handler)).play("porton_out", "phrases/abc.wav")
    (request,) = seen
    assert request.method == "POST"
    assert request.url.scheme == "http"
    assert request.url.host == "go2rtc"
    assert request.url.port == 1984
    assert request.url.path == "/api/streams"
    assert dict(request.url.params) == {
        "dst": "porton_out",
        "src": "ffmpeg:/audio/phrases/abc.wav#audio=pcma#input=file",
    }
    assert "#" not in str(request.url)
    assert request.content == b""


async def test_stop_manda_src_vacio() -> None:
    seen: list[httpx.Request] = []

    def handler(request: httpx.Request) -> httpx.Response:
        seen.append(request)
        return httpx.Response(200, json={})

    await _player(httpx.MockTransport(handler)).stop("porton_out")
    (request,) = seen
    assert request.method == "POST"
    assert request.url.path == "/api/streams"
    assert request.url.query == b"dst=porton_out&src="


@pytest.mark.parametrize("status", [302, 400, 404, 500])
async def test_estado_no_200_es_error(status: int) -> None:
    def handler(request: httpx.Request) -> httpx.Response:
        return httpx.Response(status, headers={"location": "http://evil.example/"})

    player = _player(httpx.MockTransport(handler))
    with pytest.raises(PlaybackError) as info:
        await player.play("porton_out", "phrases/abc.wav")
    assert str(status) in str(info.value)


async def test_error_de_red_es_playback_error() -> None:
    def handler(request: httpx.Request) -> httpx.Response:
        raise httpx.ConnectError("sin ruta")

    with pytest.raises(PlaybackError):
        await _player(httpx.MockTransport(handler)).play("porton_out", "phrases/abc.wav")


async def test_stop_no_cuelga_si_go2rtc_no_responde() -> None:
    async def handler(request: httpx.Request) -> httpx.Response:
        await asyncio.sleep(5)
        return httpx.Response(200)

    player = _player(httpx.MockTransport(handler))
    started = time.perf_counter()
    with pytest.raises(PlaybackError):
        await asyncio.wait_for(player.stop("porton_out"), timeout=1.0)
    assert time.perf_counter() - started < 0.2


def test_cliente_sin_proxy_ni_redirecciones() -> None:
    client = make_go2rtc_client("http://go2rtc:1984")
    assert client.trust_env is False
    assert client.follow_redirects is False
    assert str(client.base_url) == "http://go2rtc:1984"
````

**Código de referencia:**

**`services/voice/src/sentinel_voice/floor.py`**

````python
from __future__ import annotations

from datetime import datetime
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field

from sentinel_voice.catalog import ID_PATTERN

FLOOR_TOPIC = "sentinel/audio/floor"
MAX_FLOOR_BYTES = 1024


class Floor(BaseModel):
    model_config = ConfigDict(frozen=True, extra="ignore")

    holder: Literal["idle", "bot", "owner"]
    generation: int = Field(ge=0, strict=True)
    camera: str | None = Field(default=None, pattern=ID_PATTERN)
    expires_at: datetime | None = None


def parse_floor(payload: bytes) -> Floor:
    """Valida el payload retenido de sentinel/audio/floor. Lanza ValueError si no sirve."""
    if len(payload) > MAX_FLOOR_BYTES:
        raise ValueError("payload de piso demasiado grande")
    floor = Floor.model_validate_json(payload)
    if floor.expires_at is not None and floor.expires_at.tzinfo is None:
        raise ValueError("expires_at sin zona horaria")
    return floor
````

**`services/voice/src/sentinel_voice/ratelimit.py`**

````python
from __future__ import annotations

from collections import deque
from collections.abc import Callable


class RateLimiter:
    """Ventana deslizante por clave (camara)."""

    def __init__(self, max_events: int, window_s: float, clock: Callable[[], float]) -> None:
        self._max = max_events
        self._window = window_s
        self._clock = clock
        self._events: dict[str, deque[float]] = {}

    def allow(self, key: str) -> bool:
        now = self._clock()
        events = self._events.setdefault(key, deque())
        while events and now - events[0] >= self._window:
            events.popleft()
        if len(events) >= self._max:
            return False
        events.append(now)
        return True
````

**`services/voice/src/sentinel_voice/player.py`**

````python
from __future__ import annotations

import asyncio
from typing import Protocol

import httpx

PLAY_DEADLINE_S = 3.0
STOP_DEADLINE_S = 0.15


class PlaybackError(RuntimeError):
    """go2rtc rechazo o no respondio."""


class Player(Protocol):
    async def play(self, sink: str, relative: str) -> None: ...

    async def stop(self, sink: str) -> None: ...


def make_go2rtc_client(
    base_url: str, transport: httpx.AsyncBaseTransport | None = None
) -> httpx.AsyncClient:
    return httpx.AsyncClient(
        base_url=base_url, transport=transport, trust_env=False, follow_redirects=False
    )


class Go2rtcPlayer:
    """Reproduce por la API oficial de go2rtc «stream to camera».

    POST /api/streams?dst=<sink>&src=ffmpeg:<ruta>#audio=<codec>#input=file reproduce (y
    reemplaza lo que sonaba en ese stream); el mismo POST con src vacio detiene.
    https://github.com/AlexxIT/go2rtc/blob/v1.9.15/internal/streams/README.md#stream-to-camera
    """

    def __init__(self, client: httpx.AsyncClient, go2rtc_audio_dir: str, codec: str) -> None:
        self._client = client
        self._audio_dir = go2rtc_audio_dir.rstrip("/")
        self._codec = codec

    def source_for(self, relative: str) -> str:
        return f"ffmpeg:{self._audio_dir}/{relative}#audio={self._codec}#input=file"

    async def play(self, sink: str, relative: str) -> None:
        await self._post(sink, self.source_for(relative), PLAY_DEADLINE_S)

    async def stop(self, sink: str) -> None:
        await self._post(sink, "", STOP_DEADLINE_S)

    async def _post(self, sink: str, src: str, deadline_s: float) -> None:
        """El plazo es total (asyncio.timeout), no por lectura como el de httpx."""
        try:
            async with asyncio.timeout(deadline_s):
                response = await self._client.post(
                    "/api/streams",
                    params={"dst": sink, "src": src},
                    timeout=httpx.Timeout(deadline_s),
                )
        except (httpx.HTTPError, TimeoutError) as exc:
            raise PlaybackError(f"go2rtc no respondio ({type(exc).__name__})") from exc
        if response.status_code != 200:
            raise PlaybackError(f"go2rtc respondio {response.status_code}")
````

**Verificación** (desde la raíz del worktree, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):

1. Rojo, con los tests ya escritos y **antes** de escribir el código de esta tarea (falla por `ModuleNotFoundError`/`FileNotFoundError`; `verificar.sh --rojo` sale 0):

```bash
bash $S/verificar.sh voice 3 --rojo 'cd services/voice && uv run --extra dev pytest -q tests/test_floor.py tests/test_ratelimit.py tests/test_player.py'
```

2. Verde, con el código escrito (sale 0; pytest termina en `N passed`, ruff en `All checks passed!`, mypy en `Success: no issues found`):

```bash
bash $S/verificar.sh voice 3 'cd services/voice && uv sync --extra dev -q && uv run --extra dev pytest -q tests/test_floor.py tests/test_ratelimit.py tests/test_player.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
```

**Criterios de aceptación.** 23 tests en verde; el POST va siempre a `go2rtc:1984/api/streams`; un
go2rtc colgado no retiene el corte más de 200 ms; las redirecciones no se siguen.

## Tarea 4 — Servicio de voz y API HTTP (`/speak`, `/stop`, `/health`)

**Archivos (nuevos):** `services/voice/src/sentinel_voice/service.py`, `api.py`;
`services/voice/tests/voice_fakes.py`, `test_service.py`, `test_api.py`.

**Contratos.**

- `VoiceService(*, catalog, cache, player, limiter, now=utcnow)`:
  - `await speak(*, camera, holder, generation, text, phrase_id) -> SpeakResult(utterance_id, cached,
    synth_ms)`. Orden exacto: cámara → `UnknownCamera`; frase → `UnknownPhrase`; piso → `FloorMismatch`;
    rate limit → `RateLimited` (una generación vieja **no** consume cupo); síntesis en hilo
    (`asyncio.to_thread`, una a la vez); bajo el candado de la cámara: piso otra vez → `play` → piso otra
    vez (si cambió: corte y `FloorMismatch`) → registrar la reproducción.
  - `await stop(camera)`: olvida la reproducción y manda el corte a go2rtc **siempre** (idempotente;
    sirve tras un reinicio de voice).
  - `await on_floor(floor | None)`: guarda el piso y corta en paralelo toda reproducción cuya generación
    no sea la nueva (o todas si es `None`); un fallo de go2rtc al cortar se registra y no propaga.
  - `await presynthesize()`: poda y sintetiza las frases; `ready=True` solo si terminó sin error.
  - `floor_known: bool`, `ready: bool`, `playing(camera) -> utterance_id | None`.
- `create_app(service, token) -> FastAPI` sin `/docs`, `/redoc` ni `/openapi.json`. Bearer con
  `hmac.compare_digest`. `SpeakRequest`/`StopRequest` con `extra="forbid"` y `strict=True`: `camera` y
  `phrase_id` por regex, `text` 1..200 sin caracteres de categoría Unicode `C*` ni solo espacios,
  exactamente uno de `text`/`phrase_id`, `holder` en `bot|owner_tts`, `generation` entero ≥ 0. Un campo
  extra (`audio_sink`, `dst`, …) es 422: el cliente no puede nombrar el destino.

**Tests (escribir primero):**

**`services/voice/tests/voice_fakes.py`**

````python
from __future__ import annotations

import asyncio
import time
from datetime import UTC, datetime, timedelta
from pathlib import Path

from sentinel_voice.cache import SynthCache
from sentinel_voice.catalog import load_catalog
from sentinel_voice.engine import FakeEngine, Synthesis
from sentinel_voice.floor import Floor
from sentinel_voice.player import PlaybackError
from sentinel_voice.ratelimit import RateLimiter
from sentinel_voice.service import VoiceService

NOW = datetime(2026, 11, 22, 3, 0, tzinfo=UTC)


def floor(
    holder: str = "bot",
    generation: int = 7,
    camera: str | None = "porton",
    expires_in_s: float | None = 60.0,
) -> Floor:
    expires = None if expires_in_s is None else NOW + timedelta(seconds=expires_in_s)
    return Floor.model_validate(
        {"holder": holder, "generation": generation, "camera": camera, "expires_at": expires}
    )


class FakePlayer:
    """Doble de go2rtc: registra (accion, sink, ruta, instante)."""

    def __init__(self) -> None:
        self.calls: list[tuple[str, str, str, float]] = []
        self.fail_play = False
        self.fail_stop = False
        self.on_play: asyncio.Event | None = None
        self.release_play: asyncio.Event | None = None

    async def play(self, sink: str, relative: str) -> None:
        self.calls.append(("play", sink, relative, time.perf_counter()))
        if self.on_play is not None:
            self.on_play.set()
        if self.release_play is not None:
            await self.release_play.wait()
        if self.fail_play:
            raise PlaybackError("go2rtc respondio 500")

    async def stop(self, sink: str) -> None:
        self.calls.append(("stop", sink, "", time.perf_counter()))
        if self.fail_stop:
            raise PlaybackError("go2rtc no respondio")

    def actions(self) -> list[tuple[str, str]]:
        return [(action, sink) for action, sink, _, _ in self.calls]


class SlowEngine(FakeEngine):
    """Motor que tarda: permite cambiar el piso en plena sintesis."""

    def __init__(self, delay_s: float) -> None:
        super().__init__()
        self._delay_s = delay_s

    def synthesize(self, text: str) -> Synthesis:
        time.sleep(self._delay_s)
        return super().synthesize(text)


class Harness:
    def __init__(
        self,
        config_dir: Path,
        audio_dir: Path,
        *,
        engine: FakeEngine | None = None,
        rate_max: int = 100,
    ) -> None:
        self.engine = engine or FakeEngine()
        self.player = FakePlayer()
        self.clock = [0.0]
        self.now = [NOW]
        self.audio_dir = audio_dir
        self.service = VoiceService(
            catalog=load_catalog(config_dir),
            cache=SynthCache(audio_dir, self.engine, "f" * 64, 100),
            player=self.player,
            limiter=RateLimiter(rate_max, 60.0, lambda: self.clock[0]),
            now=lambda: self.now[0],
        )
````

**`services/voice/tests/test_service.py`**

````python
from __future__ import annotations

import asyncio
import logging
import time
from datetime import timedelta
from pathlib import Path

import pytest

from sentinel_voice.floor import Floor
from sentinel_voice.player import PlaybackError
from sentinel_voice.service import (
    FloorMismatch,
    RateLimited,
    SpeakResult,
    UnknownCamera,
    UnknownPhrase,
)
from voice_fakes import NOW, Harness, SlowEngine, floor

FRASE = "Hola, deja el paquete en la reja, gracias."


@pytest.fixture
def h(config_dir: Path, tmp_path: Path) -> Harness:
    return Harness(config_dir, tmp_path / "audio")


async def _speak(
    h: Harness,
    *,
    camera: str = "porton",
    holder: str = "bot",
    generation: int = 7,
    text: str | None = None,
    phrase_id: str | None = "paquete",
) -> SpeakResult:
    return await h.service.speak(
        camera=camera,
        holder=holder,  # type: ignore[arg-type]
        generation=generation,
        text=text,
        phrase_id=phrase_id,
    )


async def test_sin_piso_conocido_se_rechaza(h: Harness) -> None:
    assert h.service.floor_known is False
    with pytest.raises(FloorMismatch):
        await _speak(h)
    assert h.player.calls == []
    assert h.engine.calls == 0


async def test_frase_presintetizada_suena_en_el_sink_de_la_config(h: Harness) -> None:
    await h.service.presynthesize()
    assert h.service.ready is True
    assert h.engine.calls == 2
    await h.service.on_floor(floor())
    result = await _speak(h)
    assert result.cached is True
    assert result.synth_ms == 0
    assert len(result.utterance_id) == 32
    (call,) = h.player.calls
    assert call[0:2] == ("play", "porton_out")
    assert call[2].startswith("phrases/")
    assert (h.audio_dir / call[2]).is_file()
    assert h.engine.calls == 2
    assert h.service.playing("porton") == result.utterance_id


async def test_texto_libre_se_sintetiza_al_vuelo_y_mide(h: Harness) -> None:
    await h.service.on_floor(floor())
    first = await _speak(h, text="Ya voy saliendo", phrase_id=None)
    assert first.cached is False
    assert isinstance(first.synth_ms, int)
    assert first.synth_ms >= 0
    assert h.player.calls[0][2].startswith("free/")
    second = await _speak(h, text="Ya voy saliendo", phrase_id=None)
    assert second.cached is True
    assert h.engine.calls == 1


async def test_synth_ms_refleja_la_latencia_real(config_dir: Path, tmp_path: Path) -> None:
    h = Harness(config_dir, tmp_path / "audio", engine=SlowEngine(0.05))
    await h.service.on_floor(floor())
    result = await _speak(h, text="lento", phrase_id=None)
    assert 50 <= result.synth_ms < 2000


@pytest.mark.parametrize(
    ("current", "holder", "generation", "camera"),
    [
        (floor(generation=8), "bot", 7, "porton"),
        (floor(generation=6), "bot", 7, "porton"),
        (floor(holder="owner"), "bot", 7, "porton"),
        (floor(holder="idle", camera=None, expires_in_s=None), "bot", 7, "porton"),
        (floor(holder="bot"), "owner_tts", 7, "porton"),
        (floor(holder="bot", camera="patio"), "bot", 7, "porton"),
        (floor(expires_in_s=-1.0), "bot", 7, "porton"),
        (floor(expires_in_s=0.0), "bot", 7, "porton"),
    ],
)
async def test_piso_que_no_coincide_da_floor_mismatch(
    h: Harness, current: Floor, holder: str, generation: int, camera: str
) -> None:
    await h.service.on_floor(current)
    with pytest.raises(FloorMismatch):
        await _speak(h, camera=camera, holder=holder, generation=generation)
    assert h.player.calls == []
    assert h.engine.calls == 0


async def test_owner_tts_solo_con_piso_owner(h: Harness) -> None:
    await h.service.on_floor(floor(holder="owner", generation=9))
    await _speak(h, holder="owner_tts", generation=9)
    assert h.player.actions() == [("play", "porton_out")]


async def test_piso_sin_vencimiento_es_valido(h: Harness) -> None:
    await h.service.on_floor(floor(expires_in_s=None))
    await _speak(h)
    assert h.player.actions() == [("play", "porton_out")]


async def test_piso_vence_con_el_reloj(h: Harness) -> None:
    await h.service.on_floor(floor(expires_in_s=30.0))
    await _speak(h)
    h.now[0] = NOW + timedelta(seconds=31)
    with pytest.raises(FloorMismatch):
        await _speak(h)


async def test_camara_desconocida_o_sin_sink(h: Harness) -> None:
    await h.service.on_floor(floor(camera="fantasma"))
    with pytest.raises(UnknownCamera):
        await _speak(h, camera="fantasma")
    await h.service.on_floor(floor(camera="muda"))
    with pytest.raises(UnknownCamera):
        await _speak(h, camera="muda")
    with pytest.raises(UnknownCamera):
        await h.service.stop("fantasma")
    assert h.player.calls == []


async def test_frase_desconocida(h: Harness) -> None:
    await h.service.on_floor(floor())
    with pytest.raises(UnknownPhrase):
        await _speak(h, phrase_id="no_existe")
    assert h.player.calls == []


async def test_una_reproduccion_por_camara_reemplaza(h: Harness) -> None:
    await h.service.on_floor(floor())
    first = await _speak(h, text="uno", phrase_id=None)
    second = await _speak(h, text="dos", phrase_id=None)
    assert first.utterance_id != second.utterance_id
    assert h.service.playing("porton") == second.utterance_id
    assert h.player.actions() == [("play", "porton_out"), ("play", "porton_out")]
    assert h.player.calls[0][2] != h.player.calls[1][2]


async def test_barge_in_corta_en_menos_de_200_ms(h: Harness) -> None:
    await h.service.on_floor(floor(holder="bot", generation=7))
    await _speak(h)
    started = time.perf_counter()
    await h.service.on_floor(floor(holder="owner", generation=8))
    elapsed = time.perf_counter() - started
    assert h.player.actions() == [("play", "porton_out"), ("stop", "porton_out")]
    assert h.player.calls[1][3] - started < 0.2
    assert elapsed < 0.2
    assert h.service.playing("porton") is None
    with pytest.raises(FloorMismatch):
        await _speak(h)


async def test_misma_generacion_no_corta(h: Harness) -> None:
    await h.service.on_floor(floor(generation=7, expires_in_s=60.0))
    await _speak(h)
    await h.service.on_floor(floor(generation=7, expires_in_s=120.0))
    assert h.player.actions() == [("play", "porton_out")]
    assert h.service.playing("porton") is not None


async def test_piso_perdido_corta_todo_y_cierra(h: Harness) -> None:
    await h.service.on_floor(floor())
    await _speak(h)
    await h.service.on_floor(None)
    assert h.player.actions()[-1] == ("stop", "porton_out")
    assert h.service.floor_known is False
    with pytest.raises(FloorMismatch):
        await _speak(h)


async def test_barge_in_aunque_go2rtc_falle_al_cortar(h: Harness) -> None:
    await h.service.on_floor(floor())
    await _speak(h)
    h.player.fail_stop = True
    await h.service.on_floor(floor(holder="owner", generation=8))
    assert h.service.playing("porton") is None


async def test_piso_cambia_durante_la_sintesis_no_reproduce(
    config_dir: Path, tmp_path: Path
) -> None:
    h = Harness(config_dir, tmp_path / "audio", engine=SlowEngine(0.15))
    await h.service.on_floor(floor(generation=7))
    task = asyncio.create_task(_speak(h, text="tarda", phrase_id=None))
    await asyncio.sleep(0.03)
    await h.service.on_floor(floor(holder="owner", generation=8))
    with pytest.raises(FloorMismatch):
        await task
    assert h.player.calls == []


async def test_piso_cambia_mientras_go2rtc_arranca_se_corta(h: Harness) -> None:
    h.player.on_play = asyncio.Event()
    h.player.release_play = asyncio.Event()
    await h.service.on_floor(floor(generation=7))
    task = asyncio.create_task(_speak(h))
    await h.player.on_play.wait()
    await h.service.on_floor(floor(holder="owner", generation=8))
    h.player.release_play.set()
    with pytest.raises(FloorMismatch):
        await task
    assert h.player.actions() == [("play", "porton_out"), ("stop", "porton_out")]
    assert h.service.playing("porton") is None


async def test_stop_corta_y_olvida(h: Harness) -> None:
    await h.service.on_floor(floor())
    await _speak(h)
    await h.service.stop("porton")
    assert h.player.actions() == [("play", "porton_out"), ("stop", "porton_out")]
    assert h.service.playing("porton") is None
    await h.service.stop("porton")
    assert h.player.actions()[-1] == ("stop", "porton_out")


async def test_fallo_de_go2rtc_no_deja_reproduccion_registrada(h: Harness) -> None:
    await h.service.on_floor(floor())
    h.player.fail_play = True
    with pytest.raises(PlaybackError):
        await _speak(h)
    assert h.service.playing("porton") is None


async def test_rate_limit_por_camara(config_dir: Path, tmp_path: Path) -> None:
    h = Harness(config_dir, tmp_path / "audio", rate_max=2)
    await h.service.on_floor(floor())
    await _speak(h)
    await _speak(h)
    with pytest.raises(RateLimited):
        await _speak(h)
    assert len(h.player.calls) == 2
    h.clock[0] = 60.0
    await _speak(h)
    await h.service.on_floor(floor(camera="patio", generation=8))
    await _speak(h, camera="patio", generation=8)


async def test_generacion_vieja_no_consume_rate_limit(config_dir: Path, tmp_path: Path) -> None:
    h = Harness(config_dir, tmp_path / "audio", rate_max=1)
    await h.service.on_floor(floor(generation=7))
    for _ in range(5):
        with pytest.raises(FloorMismatch):
            await _speak(h, generation=6)
    await _speak(h)


async def test_los_logs_no_llevan_el_texto(h: Harness, caplog: pytest.LogCaptureFixture) -> None:
    secreto = "La clave del portón es 4821"
    caplog.set_level(logging.DEBUG)
    await h.service.presynthesize()
    await h.service.on_floor(floor())
    await _speak(h, text=secreto, phrase_id=None)
    await _speak(h)
    dumped = "\n".join(f"{r.getMessage()} {r.__dict__!r}" for r in caplog.records)
    assert "4821" not in dumped
    assert secreto not in dumped
    assert FRASE not in dumped
    speak = [r for r in caplog.records if r.getMessage() == "speak"]
    assert len(speak) == 2
    assert speak[0].__dict__["text_len"] == len(secreto)
    assert len(speak[0].__dict__["text_sha256"]) == 16
    assert speak[0].__dict__["camera"] == "porton"
    assert speak[0].__dict__["generation"] == 7


async def test_presintesis_que_falla_no_marca_listo(
    h: Harness, monkeypatch: pytest.MonkeyPatch
) -> None:
    def boom(text: str) -> object:
        raise RuntimeError("modelo roto")

    monkeypatch.setattr(h.engine, "synthesize", boom)
    await h.service.presynthesize()
    assert h.service.ready is False
````

**`services/voice/tests/test_api.py`**

````python
from __future__ import annotations

import json
import logging
from collections.abc import AsyncIterator
from pathlib import Path

import httpx
import pytest

from conftest import TOKEN
from sentinel_voice.api import create_app
from voice_fakes import Harness, floor

AUTH = {"Authorization": f"Bearer {TOKEN}"}
BODY: dict[str, object] = {
    "camera": "porton",
    "phrase_id": "paquete",
    "holder": "bot",
    "generation": 7,
}


@pytest.fixture
def h(config_dir: Path, tmp_path: Path) -> Harness:
    return Harness(config_dir, tmp_path / "audio", rate_max=3)


@pytest.fixture
async def client(h: Harness) -> AsyncIterator[httpx.AsyncClient]:
    transport = httpx.ASGITransport(app=create_app(h.service, TOKEN))
    async with httpx.AsyncClient(transport=transport, base_url="http://voice:8081") as http:
        yield http


async def test_health_sin_token(client: httpx.AsyncClient, h: Harness) -> None:
    response = await client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok", "ready": False, "floor_known": False}
    await h.service.presynthesize()
    await h.service.on_floor(floor())
    assert (await client.get("/health")).json() == {
        "status": "ok",
        "ready": True,
        "floor_known": True,
    }


@pytest.mark.parametrize(
    "headers",
    [
        {},
        {"Authorization": "Bearer " + "x" * 40},
        {"Authorization": f"Basic {TOKEN}"},
        {"Authorization": TOKEN},
        {"Authorization": f"Bearer {TOKEN}x"},
        {"Authorization": "Bearer "},
    ],
)
@pytest.mark.parametrize("path", ["/speak", "/stop"])
async def test_sin_bearer_valido_401(
    client: httpx.AsyncClient, h: Harness, headers: dict[str, str], path: str
) -> None:
    await h.service.on_floor(floor())
    response = await client.post(path, json=BODY, headers=headers)
    assert response.status_code == 401
    assert h.player.calls == []


async def test_speak_202_con_el_cuerpo_del_contrato(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.presynthesize()
    await h.service.on_floor(floor())
    response = await client.post("/speak", json=BODY, headers=AUTH)
    assert response.status_code == 202
    data = response.json()
    assert set(data) == {"utterance_id", "cached", "synth_ms"}
    assert len(data["utterance_id"]) == 32
    assert data["cached"] is True
    assert data["synth_ms"] == 0
    assert h.player.actions() == [("play", "porton_out")]


async def test_texto_libre_202_no_cacheado(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor(holder="owner", generation=9))
    body = {"camera": "porton", "text": "Ya voy", "holder": "owner_tts", "generation": 9}
    response = await client.post("/speak", json=body, headers=AUTH)
    assert response.status_code == 202
    assert response.json()["cached"] is False
    assert isinstance(response.json()["synth_ms"], int)


async def test_generacion_vieja_409(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor(generation=8))
    response = await client.post("/speak", json=BODY, headers=AUTH)
    assert response.status_code == 409
    assert h.player.calls == []


async def test_sin_piso_409(client: httpx.AsyncClient) -> None:
    assert (await client.post("/speak", json=BODY, headers=AUTH)).status_code == 409


async def test_bot_con_piso_owner_409(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor(holder="owner"))
    assert (await client.post("/speak", json=BODY, headers=AUTH)).status_code == 409


async def test_barge_in_y_despues_409(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor(generation=7))
    assert (await client.post("/speak", json=BODY, headers=AUTH)).status_code == 202
    await h.service.on_floor(floor(holder="owner", generation=8))
    assert h.player.actions() == [("play", "porton_out"), ("stop", "porton_out")]
    assert (await client.post("/speak", json=BODY, headers=AUTH)).status_code == 409


@pytest.mark.parametrize("camera", ["fantasma", "muda"])
async def test_sink_desconocido_404(client: httpx.AsyncClient, h: Harness, camera: str) -> None:
    await h.service.on_floor(floor(camera=camera))
    response = await client.post("/speak", json={**BODY, "camera": camera}, headers=AUTH)
    assert response.status_code == 404
    assert (await client.post("/stop", json={"camera": camera}, headers=AUTH)).status_code == 404
    assert h.player.calls == []


async def test_frase_desconocida_404(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor())
    response = await client.post("/speak", json={**BODY, "phrase_id": "nada"}, headers=AUTH)
    assert response.status_code == 404


def _text(text: object) -> dict[str, object]:
    return {"camera": "porton", "text": text, "holder": "bot", "generation": 7}


@pytest.mark.parametrize(
    "body",
    [
        _text(""),
        _text("   "),
        _text("a" * 201),
        _text("hola\nmundo"),
        _text("hola\x00"),
        _text("hola\x1b[31m"),
        _text("hola‮oculto"),
        _text("hola​cero"),
        _text(5),
        {**BODY, "text": "ambos"},
        {"camera": "porton", "holder": "bot", "generation": 7},
        {**BODY, "camera": "Porton"},
        {**BODY, "camera": "../etc"},
        {**BODY, "camera": "a" * 33},
        {**BODY, "holder": "owner"},
        {**BODY, "holder": "idle"},
        {**BODY, "generation": "7"},
        {**BODY, "generation": -1},
        {**BODY, "generation": 7.5},
        {**BODY, "phrase_id": "con espacio"},
        {**BODY, "audio_sink": "otro_parlante"},
        {**BODY, "dst": "rtsp://evil.example/x"},
        {k: v for k, v in BODY.items() if k != "generation"},
    ],
)
async def test_cuerpo_invalido_422(
    client: httpx.AsyncClient, h: Harness, body: dict[str, object]
) -> None:
    await h.service.on_floor(floor())
    response = await client.post("/speak", json=body, headers=AUTH)
    assert response.status_code == 422
    assert h.player.calls == []
    assert h.engine.calls == 0


async def test_texto_de_200_caracteres_y_tildes_es_valido(
    client: httpx.AsyncClient, h: Harness
) -> None:
    await h.service.on_floor(floor())
    text = ("¿Quién es? Señor, espere un momento ñandú. " * 10)[:200]
    assert len(text) == 200
    assert (await client.post("/speak", json=_text(text), headers=AUTH)).status_code == 202
    assert (await client.post("/speak", json=_text("a"), headers=AUTH)).status_code == 202


async def test_el_422_no_devuelve_ni_registra_el_texto(
    client: httpx.AsyncClient, h: Harness, caplog: pytest.LogCaptureFixture
) -> None:
    caplog.set_level(logging.DEBUG)
    await h.service.on_floor(floor())
    response = await client.post("/speak", json=_text("clave 4821\n"), headers=AUTH)
    assert response.status_code == 422
    assert "4821" not in response.text
    assert "4821" not in "\n".join(f"{r.getMessage()} {r.__dict__!r}" for r in caplog.records)


async def test_json_roto_422(client: httpx.AsyncClient) -> None:
    response = await client.post(
        "/speak", content=b"{no json", headers={**AUTH, "Content-Type": "application/json"}
    )
    assert response.status_code == 422


async def test_cuerpo_grande_413(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor())
    body = json.dumps({**BODY, "relleno": "x" * 5000}).encode("utf-8")
    response = await client.post(
        "/speak", content=body, headers={**AUTH, "Content-Type": "application/json"}
    )
    assert response.status_code == 413
    assert h.player.calls == []


async def test_rate_limit_429(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor())
    codes = [(await client.post("/speak", json=BODY, headers=AUTH)).status_code for _ in range(4)]
    assert codes == [202, 202, 202, 429]


async def test_go2rtc_caido_502(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor())
    h.player.fail_play = True
    response = await client.post("/speak", json=BODY, headers=AUTH)
    assert response.status_code == 502
    assert "500" not in response.text


async def test_stop_200(client: httpx.AsyncClient, h: Harness) -> None:
    await h.service.on_floor(floor())
    await client.post("/speak", json=BODY, headers=AUTH)
    response = await client.post("/stop", json={"camera": "porton"}, headers=AUTH)
    assert response.status_code == 200
    assert response.json() == {"ok": True}
    assert h.player.actions() == [("play", "porton_out"), ("stop", "porton_out")]
    bad = await client.post("/stop", json={"camera": "porton", "sink": "x"}, headers=AUTH)
    assert bad.status_code == 422


async def test_sin_documentacion_publica(client: httpx.AsyncClient) -> None:
    for path in ("/docs", "/redoc", "/openapi.json"):
        assert (await client.get(path)).status_code == 404
````

**Código de referencia:**

**`services/voice/src/sentinel_voice/service.py`**

````python
from __future__ import annotations

import asyncio
import hashlib
import logging
import uuid
from collections.abc import Callable
from dataclasses import dataclass
from datetime import UTC, datetime
from typing import Literal

from sentinel_voice.cache import CacheResult, Kind, SynthCache
from sentinel_voice.catalog import Catalog
from sentinel_voice.floor import Floor
from sentinel_voice.player import PlaybackError, Player
from sentinel_voice.ratelimit import RateLimiter

log = logging.getLogger("sentinel_voice.service")

Holder = Literal["bot", "owner_tts"]
_FLOOR_HOLDER: dict[str, str] = {"bot": "bot", "owner_tts": "owner"}


class UnknownCamera(Exception):
    """La camara no existe en cameras.yml o no tiene audio_sink."""


class UnknownPhrase(Exception):
    """phrase_id ausente de phrases.yml."""


class FloorMismatch(Exception):
    """La generacion o el titular no coinciden con el piso vigente."""


class RateLimited(Exception):
    """Tope de solicitudes por camara."""


@dataclass(frozen=True)
class SpeakResult:
    utterance_id: str
    cached: bool
    synth_ms: int


@dataclass(frozen=True)
class _Playing:
    utterance_id: str
    generation: int
    sink: str


def _utcnow() -> datetime:
    return datetime.now(UTC)


class VoiceService:
    def __init__(
        self,
        *,
        catalog: Catalog,
        cache: SynthCache,
        player: Player,
        limiter: RateLimiter,
        now: Callable[[], datetime] = _utcnow,
    ) -> None:
        self._catalog = catalog
        self._cache = cache
        self._player = player
        self._limiter = limiter
        self._now = now
        self._floor: Floor | None = None
        self._playing: dict[str, _Playing] = {}
        self._camera_locks: dict[str, asyncio.Lock] = {}
        self._synth_lock = asyncio.Lock()
        self.ready = False

    @property
    def floor_known(self) -> bool:
        return self._floor is not None

    def playing(self, camera: str) -> str | None:
        current = self._playing.get(camera)
        return current.utterance_id if current else None

    def _floor_allows(self, camera: str, holder: Holder, generation: int) -> bool:
        floor = self._floor
        if floor is None or floor.generation != generation:
            return False
        if floor.holder != _FLOOR_HOLDER[holder] or floor.camera != camera:
            return False
        return floor.expires_at is None or floor.expires_at > self._now()

    async def _synthesize(self, text: str, kind: Kind) -> CacheResult:
        async with self._synth_lock:
            return await asyncio.to_thread(self._cache.get_or_synthesize, text, kind)

    async def presynthesize(self) -> None:
        """Deja todas las frases de phrases.yml en cache y borra las de otra voz."""
        try:
            texts = list(self._catalog.phrases.values())
            await asyncio.to_thread(self._cache.prune_phrases, texts)
            for phrase_id, text in self._catalog.phrases.items():
                result = await self._synthesize(text, "phrases")
                log.info(
                    "frase lista",
                    extra={
                        "phrase_id": phrase_id,
                        "cached": result.cached,
                        "synth_ms": result.synth_ms,
                    },
                )
        except Exception:
            log.exception("fallo la pre-sintesis de frases")
            return
        self.ready = True

    async def speak(
        self,
        *,
        camera: str,
        holder: Holder,
        generation: int,
        text: str | None,
        phrase_id: str | None,
    ) -> SpeakResult:
        sink = self._catalog.sinks.get(camera)
        if sink is None:
            raise UnknownCamera(camera)
        kind: Kind = "free"
        if phrase_id is not None:
            if phrase_id not in self._catalog.phrases:
                raise UnknownPhrase(phrase_id)
            text = self._catalog.phrases[phrase_id]
            kind = "phrases"
        if text is None:
            raise ValueError("falta text o phrase_id")
        if not self._floor_allows(camera, holder, generation):
            raise FloorMismatch
        if not self._limiter.allow(camera):
            raise RateLimited
        result = await self._synthesize(text, kind)
        utterance_id = uuid.uuid4().hex
        lock = self._camera_locks.setdefault(camera, asyncio.Lock())
        async with lock:
            if not self._floor_allows(camera, holder, generation):
                raise FloorMismatch
            await self._player.play(sink, result.relative)
            if not self._floor_allows(camera, holder, generation):
                await self._stop_sink(sink)
                raise FloorMismatch
            self._playing[camera] = _Playing(utterance_id, generation, sink)
        log.info(
            "speak",
            extra={
                "camera": camera,
                "holder": holder,
                "generation": generation,
                "utterance_id": utterance_id,
                "text_len": len(text),
                "text_sha256": hashlib.sha256(text.encode("utf-8")).hexdigest()[:16],
                "cached": result.cached,
                "synth_ms": result.synth_ms,
            },
        )
        return SpeakResult(utterance_id, result.cached, result.synth_ms)

    async def stop(self, camera: str) -> None:
        sink = self._catalog.sinks.get(camera)
        if sink is None:
            raise UnknownCamera(camera)
        self._playing.pop(camera, None)
        await self._player.stop(sink)
        log.info("stop", extra={"camera": camera})

    async def _stop_sink(self, sink: str) -> None:
        try:
            await self._player.stop(sink)
        except PlaybackError as exc:
            log.warning("no se pudo cortar", extra={"sink": sink, "error": str(exc)})

    async def on_floor(self, floor: Floor | None) -> None:
        """Piso nuevo (o None si se perdio MQTT o llego basura): corta lo que ya no es suyo."""
        self._floor = floor
        stale = [
            camera
            for camera, item in self._playing.items()
            if floor is None or item.generation != floor.generation
        ]
        sinks = [self._playing.pop(camera).sink for camera in stale]
        if sinks:
            await asyncio.gather(*(self._stop_sink(sink) for sink in sinks))
            log.info("barge-in", extra={"cut": len(sinks)})
````

**`services/voice/src/sentinel_voice/api.py`**

````python
from __future__ import annotations

import hmac
import unicodedata
from typing import Literal, Self

from fastapi import Depends, FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from pydantic import BaseModel, ConfigDict, Field, field_validator, model_validator
from starlette.middleware.base import BaseHTTPMiddleware, RequestResponseEndpoint
from starlette.responses import Response

from sentinel_voice.catalog import ID_PATTERN, MAX_TEXT_CHARS
from sentinel_voice.player import PlaybackError
from sentinel_voice.service import (
    FloorMismatch,
    RateLimited,
    UnknownCamera,
    UnknownPhrase,
    VoiceService,
)

MAX_BODY_BYTES = 4096


class SpeakRequest(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)

    camera: str = Field(pattern=ID_PATTERN)
    text: str | None = Field(default=None, min_length=1, max_length=MAX_TEXT_CHARS)
    phrase_id: str | None = Field(default=None, pattern=ID_PATTERN)
    holder: Literal["bot", "owner_tts"]
    generation: int = Field(ge=0)

    @field_validator("text")
    @classmethod
    def _texto_limpio(cls, value: str | None) -> str | None:
        if value is None:
            return value
        if not value.strip():
            raise ValueError("texto vacio")
        if any(unicodedata.category(ch).startswith("C") for ch in value):
            raise ValueError("texto con caracteres de control")
        return value

    @model_validator(mode="after")
    def _uno_solo(self) -> Self:
        if (self.text is None) == (self.phrase_id is None):
            raise ValueError("se exige exactamente uno de text o phrase_id")
        return self


class StopRequest(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)

    camera: str = Field(pattern=ID_PATTERN)


class _Unauthorized(Exception):
    pass


_ERRORS: dict[type[Exception], tuple[int, str]] = {
    UnknownCamera: (404, "camara desconocida o sin audio_sink"),
    UnknownPhrase: (404, "frase desconocida"),
    FloorMismatch: (409, "la generacion o el titular no coinciden con el piso vigente"),
    RateLimited: (429, "demasiadas solicitudes para esta camara"),
    PlaybackError: (502, "go2rtc no pudo reproducir"),
}


async def _limit_body(request: Request, call_next: RequestResponseEndpoint) -> Response:
    if request.method == "POST":
        length = request.headers.get("content-length", "")
        if not length.isdigit():
            return JSONResponse({"detail": "content-length requerido"}, status_code=411)
        if int(length) > MAX_BODY_BYTES:
            return JSONResponse({"detail": "cuerpo demasiado grande"}, status_code=413)
    return await call_next(request)


async def _unauthorized(_: Request, __: Exception) -> JSONResponse:
    return JSONResponse(
        {"detail": "no autorizado"}, status_code=401, headers={"WWW-Authenticate": "Bearer"}
    )


async def _invalid(_: Request, exc: Exception) -> JSONResponse:
    """422 sin eco del valor recibido: solo donde y que tipo de error."""
    assert isinstance(exc, RequestValidationError)  # noqa: S101
    errors = [
        {"loc": [str(part) for part in error.get("loc", ())], "type": str(error.get("type", ""))}
        for error in exc.errors()
    ]
    return JSONResponse({"detail": errors}, status_code=422)


async def _domain_error(_: Request, exc: Exception) -> JSONResponse:
    status, detail = _ERRORS[type(exc)]
    return JSONResponse({"detail": detail}, status_code=status)


def _install_handlers(app: FastAPI) -> None:
    app.add_middleware(BaseHTTPMiddleware, dispatch=_limit_body)
    app.add_exception_handler(_Unauthorized, _unauthorized)
    app.add_exception_handler(RequestValidationError, _invalid)
    for error in _ERRORS:
        app.add_exception_handler(error, _domain_error)


def create_app(service: VoiceService, token: str) -> FastAPI:
    app = FastAPI(title="sentinel-voice", docs_url=None, redoc_url=None, openapi_url=None)
    _install_handlers(app)
    expected = token.encode("utf-8")

    def require_bearer(request: Request) -> None:
        scheme, _, given = request.headers.get("authorization", "").partition(" ")
        if scheme.lower() != "bearer" or not hmac.compare_digest(given.encode("utf-8"), expected):
            raise _Unauthorized

    @app.get("/health")
    async def health() -> dict[str, object]:
        return {"status": "ok", "ready": service.ready, "floor_known": service.floor_known}

    @app.post("/speak", status_code=202, dependencies=[Depends(require_bearer)])
    async def speak(body: SpeakRequest) -> dict[str, object]:
        result = await service.speak(
            camera=body.camera,
            holder=body.holder,
            generation=body.generation,
            text=body.text,
            phrase_id=body.phrase_id,
        )
        return {
            "utterance_id": result.utterance_id,
            "cached": result.cached,
            "synth_ms": result.synth_ms,
        }

    @app.post("/stop", dependencies=[Depends(require_bearer)])
    async def stop(body: StopRequest) -> dict[str, bool]:
        await service.stop(body.camera)
        return {"ok": True}

    return app
````

**Verificación** (desde la raíz del worktree, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):

1. Rojo, con los tests ya escritos y **antes** de escribir el código de esta tarea (falla por `ModuleNotFoundError`/`FileNotFoundError`; `verificar.sh --rojo` sale 0):

```bash
bash $S/verificar.sh voice 4 --rojo 'cd services/voice && uv run --extra dev pytest -q tests/test_service.py tests/test_api.py'
```

2. Verde, con el código escrito (sale 0; pytest termina en `N passed`, ruff en `All checks passed!`, mypy en `Success: no issues found`):

```bash
bash $S/verificar.sh voice 4 'cd services/voice && uv sync --extra dev -q && uv run --extra dev pytest -q tests/test_service.py tests/test_api.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
```

**Criterios de aceptación.** 83 tests en verde, entre ellos: generación vieja → 409 sin tocar go2rtc ni
el motor; `bot` con piso `owner` → 409; `owner_tts` solo con piso `owner`; barge-in manda el corte en
< 200 ms y después todo `/speak` con la generación anterior es 409; cámara desconocida o sin
`audio_sink` → 404; texto inválido → 422; segunda reproducción en la misma cámara reemplaza a la
primera; el texto no aparece en ningún registro de log ni en el cuerpo del 422.

## Tarea 5 — Escucha MQTT del piso, adaptador XTTS-v2, logs y arranque

**Archivos (nuevos):** `services/voice/src/sentinel_voice/mqtt.py`, `xtts.py`, `logs.py`, `main.py`;
`services/voice/tests/test_mqtt.py`, `test_xtts.py`, `test_main.py`.

**Contratos.**

- `consume_floor(factory, on_floor)`: una conexión; cada payload válido → `on_floor(Floor)`; uno
  inválido → `on_floor(None)` (falla cerrado) y sigue.
- `run_floor_listener(factory, on_floor, *, sleep=asyncio.sleep, max_backoff_s=10.0)`: bucle eterno;
  ante `FeedError` (o fin del flujo) llama `on_floor(None)` y reintenta con espera 1, 2, 4… hasta el
  tope, volviendo a 1 s si la conexión llegó a entregar algún piso. Otras excepciones **no** se tragan.
- `aiomqtt_factory(settings) -> FeedFactory`: importa `aiomqtt` dentro; usuario/clave de `Settings`;
  suscribe `sentinel/audio/floor` con QoS 1; traduce `aiomqtt.MqttError` a `FeedError`.
- `XttsEngine(*, models_dir, samples_dir, store, fingerprint, language)`: importa `torch` y `TTS`
  dentro de `__init__`; exige `config.json`, `model.pth` y `vocab.json` en `models_dir`
  (`FileNotFoundError` si falta alguno, **sin** intentar descargar) y al menos una muestra
  (`VoiceSamplesError`); latentes vía `LatentStore`; `engine_id == f"xtts-v2-{language}"`;
  `synthesize` convierte `out["wav"]` (floats en [-1, 1], se recorta) a PCM16 mono 24 kHz.
- `JsonFormatter`/`configure_logging()`: una línea JSON con `at`, `level`, `logger`, `event` y los
  campos de `extra`.
- `build_engine(settings, fingerprint) -> TtsEngine` y `build_app(settings, *, engine=None,
  feed_factory=None, go2rtc_transport=None) -> FastAPI`: el `lifespan` lanza la escucha del piso y la
  pre-síntesis como tareas, y al cerrar las cancela y cierra el cliente httpx. `app.state.service`
  expone el servicio. `run()` arranca uvicorn en `0.0.0.0:VOICE_PORT` (red interna de docker; el puerto
  no se publica) sin access log.

**Tests (escribir primero):**

**`services/voice/tests/test_mqtt.py`**

````python
from __future__ import annotations

import asyncio
import json
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

import pytest

from sentinel_voice.floor import Floor
from sentinel_voice.mqtt import FeedError, FloorFeed, consume_floor, run_floor_listener


def _payload(generation: int, holder: str = "bot") -> bytes:
    return json.dumps(
        {"holder": holder, "generation": generation, "camera": "porton", "expires_at": None}
    ).encode("utf-8")


class ScriptedFeed:
    def __init__(self, items: list[bytes | Exception]) -> None:
        self._items = items

    async def payloads(self) -> AsyncIterator[bytes]:
        for item in self._items:
            if isinstance(item, Exception):
                raise item
            yield item


class Recorder:
    def __init__(self) -> None:
        self.seen: list[Floor | None] = []

    async def __call__(self, floor: Floor | None) -> None:
        self.seen.append(floor)

    def generations(self) -> list[int | None]:
        return [None if f is None else f.generation for f in self.seen]


def _factory(scripts: list[list[bytes | Exception] | Exception]):  # type: ignore[no-untyped-def]  # noqa: ANN202
    remaining = list(scripts)

    @asynccontextmanager
    async def connect() -> AsyncIterator[FloorFeed]:
        script = remaining.pop(0)
        if isinstance(script, Exception):
            raise script
        yield ScriptedFeed(script)

    return connect


async def test_reenvia_cada_piso_valido() -> None:
    recorder = Recorder()
    await consume_floor(_factory([[_payload(7), _payload(8, "owner")]]), recorder)
    assert recorder.generations() == [7, 8]
    assert recorder.seen[1] is not None
    assert recorder.seen[1].holder == "owner"


async def test_payload_invalido_cuenta_como_piso_desconocido() -> None:
    recorder = Recorder()
    await consume_floor(_factory([[_payload(7), b"basura", _payload(8)]]), recorder)
    assert recorder.generations() == [7, None, 8]


async def test_al_caerse_mqtt_el_piso_pasa_a_desconocido_y_reconecta() -> None:
    recorder = Recorder()
    sleeps: list[float] = []

    async def fake_sleep(seconds: float) -> None:
        sleeps.append(seconds)
        if len(sleeps) == 4:
            raise asyncio.CancelledError

    scripts: list[list[bytes | Exception] | Exception] = [
        [_payload(7), FeedError("corte")],
        FeedError("sin broker"),
        FeedError("sin broker"),
        [_payload(9), FeedError("corte")],
    ]
    with pytest.raises(asyncio.CancelledError):
        await run_floor_listener(_factory(scripts), recorder, sleep=fake_sleep, max_backoff_s=3.0)
    assert recorder.generations() == [7, None, None, None, 9, None]
    assert sleeps == [1.0, 2.0, 3.0, 1.0]


async def test_errores_ajenos_a_mqtt_no_se_tragan() -> None:
    recorder = Recorder()

    async def fake_sleep(seconds: float) -> None:
        raise AssertionError("no deberia reintentar")

    with pytest.raises(RuntimeError):
        await run_floor_listener(_factory([[RuntimeError("bug")]]), recorder, sleep=fake_sleep)
````

**`services/voice/tests/test_xtts.py`**

````python
from __future__ import annotations

import io
import json
import sys
import types
import wave
from pathlib import Path
from typing import Any

import pytest

from sentinel_voice.voiceprint import LatentStore, VoiceSamplesError, voice_fingerprint

CALLS: dict[str, list[Any]] = {}


class _FakeConfig:
    def load_json(self, path: str) -> None:
        CALLS.setdefault("load_json", []).append(path)


class _FakeXtts:
    def __init__(self, config: _FakeConfig) -> None:
        self.config = config

    def load_checkpoint(self, config: _FakeConfig, **kwargs: Any) -> None:
        CALLS.setdefault("load_checkpoint", []).append(kwargs)

    def cpu(self) -> _FakeXtts:
        CALLS.setdefault("cpu", []).append(True)
        return self

    def get_conditioning_latents(self, **kwargs: Any) -> tuple[list[float], list[float]]:
        CALLS.setdefault("latents", []).append(kwargs)
        return [0.1, 0.2], [0.3]

    def inference(self, *args: Any, **kwargs: Any) -> dict[str, list[float]]:
        CALLS.setdefault("inference", []).append((args, kwargs))
        return {"wav": [0.0, 0.5, -0.5, 2.0, -2.0]}


def _fake_save(obj: Any, handle: io.BytesIO) -> None:
    handle.write(json.dumps(obj).encode("utf-8"))


def _fake_load(handle: io.BytesIO, **kwargs: Any) -> Any:
    CALLS.setdefault("torch_load", []).append(kwargs)
    return json.loads(handle.read().decode("utf-8"))


@pytest.fixture
def fake_tts(monkeypatch: pytest.MonkeyPatch) -> None:
    CALLS.clear()
    torch = types.ModuleType("torch")
    torch.save = _fake_save  # type: ignore[attr-defined]
    torch.load = _fake_load  # type: ignore[attr-defined]
    config_mod = types.ModuleType("TTS.tts.configs.xtts_config")
    config_mod.XttsConfig = _FakeConfig  # type: ignore[attr-defined]
    model_mod = types.ModuleType("TTS.tts.models.xtts")
    model_mod.Xtts = _FakeXtts  # type: ignore[attr-defined]
    modules = {
        "torch": torch,
        "TTS": types.ModuleType("TTS"),
        "TTS.tts": types.ModuleType("TTS.tts"),
        "TTS.tts.configs": types.ModuleType("TTS.tts.configs"),
        "TTS.tts.configs.xtts_config": config_mod,
        "TTS.tts.models": types.ModuleType("TTS.tts.models"),
        "TTS.tts.models.xtts": model_mod,
    }
    for name, module in modules.items():
        monkeypatch.setitem(sys.modules, name, module)


@pytest.fixture
def models_dir(tmp_path: Path) -> Path:
    path = tmp_path / "models" / "xtts_v2"
    path.mkdir(parents=True)
    for name in ("config.json", "model.pth", "vocab.json"):
        (path / name).write_bytes(b"{}")
    return path


def _engine(models_dir: Path, samples_dir: Path, data_dir: Path) -> Any:
    from sentinel_voice.xtts import XttsEngine

    return XttsEngine(
        models_dir=models_dir,
        samples_dir=samples_dir,
        store=LatentStore(data_dir),
        fingerprint=voice_fingerprint(samples_dir),
        language="es",
    )


def test_el_paquete_no_importa_torch_ni_tts_al_cargar() -> None:
    import subprocess

    code = (
        "import sys, sentinel_voice.main, sentinel_voice.xtts\n"
        "bad = [m for m in sys.modules if m == 'torch' or m == 'TTS' or m.startswith('TTS.')]\n"
        "raise SystemExit(1 if bad else 0)\n"
    )
    assert subprocess.run([sys.executable, "-c", code], check=False).returncode == 0  # noqa: S603


def test_carga_desde_disco_y_clona_con_las_muestras(
    fake_tts: None, models_dir: Path, samples_dir: Path, tmp_path: Path
) -> None:
    engine = _engine(models_dir, samples_dir, tmp_path / "data")
    assert CALLS["load_json"] == [str(models_dir / "config.json")]
    assert CALLS["load_checkpoint"] == [{"checkpoint_dir": str(models_dir), "use_deepspeed": False}]
    assert CALLS["latents"] == [
        {"audio_path": [str(samples_dir / "a.wav"), str(samples_dir / "b.wav")]}
    ]
    assert CALLS["torch_load"][0]["weights_only"] is True
    assert engine.engine_id == "xtts-v2-es"


def test_synthesize_usa_latentes_e_idioma_y_entrega_pcm16(
    fake_tts: None, models_dir: Path, samples_dir: Path, tmp_path: Path
) -> None:
    engine = _engine(models_dir, samples_dir, tmp_path / "data")
    result = engine.synthesize("Hola")
    (args, kwargs) = CALLS["inference"][0]
    assert args == ("Hola", "es", [0.1, 0.2], [0.3])
    assert kwargs == {}
    assert result.sample_rate == 24000
    with wave.open(io.BytesIO(result.wav), "rb") as wav:
        assert (wav.getnchannels(), wav.getsampwidth(), wav.getframerate()) == (1, 2, 24000)
        frames = wav.readframes(wav.getnframes())
    samples = [int.from_bytes(frames[i : i + 2], "little", signed=True) for i in range(0, 10, 2)]
    assert samples == [0, 16383, -16383, 32767, -32767]


def test_latentes_se_calculan_una_sola_vez_entre_arranques(
    fake_tts: None, models_dir: Path, samples_dir: Path, tmp_path: Path
) -> None:
    _engine(models_dir, samples_dir, tmp_path / "data")
    _engine(models_dir, samples_dir, tmp_path / "data")
    assert len(CALLS["latents"]) == 1
    (samples_dir / "a.wav").write_bytes(b"voz regrabada")
    _engine(models_dir, samples_dir, tmp_path / "data")
    assert len(CALLS["latents"]) == 2
    assert len(list((tmp_path / "data" / "latents").glob("*.bin"))) == 1


def test_sin_modelo_en_disco_falla_sin_descargar(
    fake_tts: None, models_dir: Path, samples_dir: Path, tmp_path: Path
) -> None:
    (models_dir / "model.pth").unlink()
    with pytest.raises(FileNotFoundError):
        _engine(models_dir, samples_dir, tmp_path / "data")
    assert "load_checkpoint" not in CALLS


def test_sin_muestras_falla(fake_tts: None, models_dir: Path, tmp_path: Path) -> None:
    empty = tmp_path / "vacio"
    empty.mkdir()
    with pytest.raises(VoiceSamplesError):
        _engine(models_dir, empty, tmp_path / "data")
````

**`services/voice/tests/test_main.py`**

````python
from __future__ import annotations

import asyncio
import json
import logging
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from pathlib import Path

import httpx
import pytest

from conftest import TOKEN
from sentinel_voice.config import Settings
from sentinel_voice.logs import JsonFormatter
from sentinel_voice.main import build_app, build_engine
from sentinel_voice.mqtt import FloorFeed

AUTH = {"Authorization": f"Bearer {TOKEN}"}


class QueueFeed:
    def __init__(self, queue: asyncio.Queue[bytes]) -> None:
        self._queue = queue

    async def payloads(self) -> AsyncIterator[bytes]:
        while True:
            yield await self._queue.get()


def _floor(generation: int, holder: str = "bot") -> bytes:
    return json.dumps(
        {"holder": holder, "generation": generation, "camera": "porton", "expires_at": None}
    ).encode("utf-8")


async def _until(predicate, timeout: float = 2.0) -> None:  # type: ignore[no-untyped-def]  # noqa: ANN001
    async with asyncio.timeout(timeout):
        while not predicate():
            await asyncio.sleep(0.005)


async def test_arranque_presintetiza_escucha_el_piso_y_corta(
    base_env: dict[str, str], tmp_path: Path
) -> None:
    queue: asyncio.Queue[bytes] = asyncio.Queue()
    go2rtc: list[httpx.Request] = []

    @asynccontextmanager
    async def feed_factory() -> AsyncIterator[FloorFeed]:
        yield QueueFeed(queue)

    def handler(request: httpx.Request) -> httpx.Response:
        go2rtc.append(request)
        return httpx.Response(200, json={})

    settings = Settings()  # type: ignore[call-arg]
    app = build_app(
        settings, feed_factory=feed_factory, go2rtc_transport=httpx.MockTransport(handler)
    )
    service = app.state.service
    async with app.router.lifespan_context(app):
        await _until(lambda: service.ready)
        wavs = sorted((tmp_path / "audio" / "phrases").glob("*.wav"))
        assert len(wavs) == 2
        transport = httpx.ASGITransport(app=app)
        async with httpx.AsyncClient(transport=transport, base_url="http://voice:8081") as http:
            body = {"camera": "porton", "phrase_id": "paquete", "holder": "bot", "generation": 7}
            assert (await http.post("/speak", json=body, headers=AUTH)).status_code == 409
            await queue.put(_floor(7))
            await _until(lambda: service.floor_known)
            response = await http.post("/speak", json=body, headers=AUTH)
            assert response.status_code == 202
            assert response.json()["cached"] is True
            assert go2rtc[0].url.host == "go2rtc"
            assert go2rtc[0].url.params["dst"] == "porton_out"
            src = go2rtc[0].url.params["src"]
            assert src.startswith("ffmpeg:/audio/phrases/")
            assert src.endswith(".wav#audio=pcma#input=file")
            assert Path(src.removeprefix("ffmpeg:/audio/").split("#")[0]).name in {
                w.name for w in wavs
            }
            await queue.put(_floor(8, "owner"))
            await _until(lambda: len(go2rtc) == 2)
            assert go2rtc[1].url.query == b"dst=porton_out&src="
            assert (await http.post("/speak", json=body, headers=AUTH)).status_code == 409


async def test_segundo_arranque_no_vuelve_a_sintetizar(base_env: dict[str, str]) -> None:
    from sentinel_voice.engine import FakeEngine

    @asynccontextmanager
    async def feed_factory() -> AsyncIterator[FloorFeed]:
        yield QueueFeed(asyncio.Queue())

    settings = Settings()  # type: ignore[call-arg]
    for expected_calls in (2, 0):
        engine = FakeEngine()
        app = build_app(settings, engine=engine, feed_factory=feed_factory)
        async with app.router.lifespan_context(app):
            await _until(lambda: app.state.service.ready)  # noqa: B023
        assert engine.calls == expected_calls


async def test_cambiar_las_muestras_resintetiza_las_frases(
    base_env: dict[str, str], tmp_path: Path, samples_dir: Path
) -> None:
    from sentinel_voice.engine import FakeEngine

    @asynccontextmanager
    async def feed_factory() -> AsyncIterator[FloorFeed]:
        yield QueueFeed(asyncio.Queue())

    settings = Settings()  # type: ignore[call-arg]
    names: list[set[str]] = []
    for _ in range(2):
        engine = FakeEngine()
        app = build_app(settings, engine=engine, feed_factory=feed_factory)
        async with app.router.lifespan_context(app):
            await _until(lambda: app.state.service.ready)  # noqa: B023
        assert engine.calls == 2
        names.append({p.name for p in (tmp_path / "audio" / "phrases").glob("*.wav")})
        (samples_dir / "a.wav").write_bytes(b"voz regrabada")
    assert len(names[0]) == len(names[1]) == 2
    assert names[0].isdisjoint(names[1])


def test_motor_fake_por_configuracion(base_env: dict[str, str]) -> None:
    settings = Settings()  # type: ignore[call-arg]
    assert build_engine(settings, "f" * 64).engine_id == "fake-1"


def test_motor_xtts_sin_el_extra_falla_con_import_error(
    base_env: dict[str, str], monkeypatch: pytest.MonkeyPatch
) -> None:
    monkeypatch.setenv("VOICE_ENGINE", "xtts")
    settings = Settings()  # type: ignore[call-arg]
    with pytest.raises(ImportError):
        build_engine(settings, "f" * 64)


def test_formato_json_de_logs_incluye_extras() -> None:
    record = logging.LogRecord("sentinel_voice.service", logging.INFO, "x.py", 1, "speak", (), None)
    record.__dict__.update({"camera": "porton", "text_len": 12})
    data = json.loads(JsonFormatter().format(record))
    assert data["event"] == "speak"
    assert data["level"] == "INFO"
    assert data["camera"] == "porton"
    assert data["text_len"] == 12
    assert data["at"].endswith("+00:00")
````

**Código de referencia:**

**`services/voice/src/sentinel_voice/mqtt.py`**

````python
from __future__ import annotations

import asyncio
import logging
from collections.abc import AsyncIterator, Awaitable, Callable
from contextlib import AbstractAsyncContextManager
from typing import Protocol

from pydantic import ValidationError

from sentinel_voice.config import Settings
from sentinel_voice.floor import FLOOR_TOPIC, Floor, parse_floor

log = logging.getLogger("sentinel_voice.mqtt")

OnFloor = Callable[[Floor | None], Awaitable[None]]


class FloorFeed(Protocol):
    """Conexion MQTT ya suscrita: entrega los payloads de sentinel/audio/floor."""

    def payloads(self) -> AsyncIterator[bytes]: ...


FeedFactory = Callable[[], AbstractAsyncContextManager[FloorFeed]]


class FeedError(Exception):
    """La conexion MQTT se cayo o no se pudo abrir."""


async def consume_floor(factory: FeedFactory, on_floor: OnFloor) -> None:
    """Una conexion: reenvia cada piso valido; lo invalido cuenta como piso desconocido."""
    async with factory() as feed:
        async for payload in feed.payloads():
            try:
                floor = parse_floor(payload)
            except (ValidationError, ValueError):
                log.warning("piso invalido", extra={"payload_len": len(payload)})
                await on_floor(None)
                continue
            await on_floor(floor)


async def run_floor_listener(
    factory: FeedFactory,
    on_floor: OnFloor,
    *,
    sleep: Callable[[float], Awaitable[None]] = asyncio.sleep,
    max_backoff_s: float = 10.0,
) -> None:
    """Bucle eterno: al caerse MQTT el piso pasa a desconocido (se corta todo) y reintenta."""
    backoff = 1.0
    delivered = False

    async def forward(floor: Floor | None) -> None:
        nonlocal delivered
        delivered = True
        await on_floor(floor)

    while True:
        delivered = False
        try:
            await consume_floor(factory, forward)
        except FeedError as exc:
            log.warning("mqtt caido", extra={"error": type(exc.__cause__ or exc).__name__})
        if delivered:
            backoff = 1.0
        await on_floor(None)
        await sleep(backoff)
        backoff = min(backoff * 2, max_backoff_s)


def aiomqtt_factory(settings: Settings) -> FeedFactory:
    """Adaptador real sobre aiomqtt (suscripcion QoS 1 al tema retenido)."""
    import aiomqtt

    class _Feed:
        def __init__(self, client: aiomqtt.Client) -> None:
            self._client = client

        async def payloads(self) -> AsyncIterator[bytes]:
            try:
                async for message in self._client.messages:
                    payload = message.payload
                    if isinstance(payload, bytes | bytearray):
                        yield bytes(payload)
                    elif isinstance(payload, str):
                        yield payload.encode("utf-8")
            except aiomqtt.MqttError as exc:
                raise FeedError("mqtt") from exc

    class _Connection:
        def __init__(self) -> None:
            self._client = aiomqtt.Client(
                hostname=settings.mqtt_host,
                port=settings.mqtt_port,
                username=settings.mqtt_username,
                password=settings.mqtt_password.get_secret_value(),
                identifier="sentinel-voice",
                timeout=5.0,
            )

        async def __aenter__(self) -> FloorFeed:
            try:
                await self._client.__aenter__()
                await self._client.subscribe(FLOOR_TOPIC, qos=1)
            except aiomqtt.MqttError as exc:
                raise FeedError("mqtt") from exc
            return _Feed(self._client)

        async def __aexit__(self, *exc_info: object) -> None:
            try:
                await self._client.__aexit__(None, None, None)
            except aiomqtt.MqttError:
                log.debug("cierre mqtt con error")

    return _Connection
````

**`services/voice/src/sentinel_voice/xtts.py`**

````python
from __future__ import annotations

import io
from array import array
from pathlib import Path
from typing import Any

from sentinel_voice.engine import Synthesis, pcm16_wav
from sentinel_voice.voiceprint import LatentStore, VoiceSamplesError, list_samples

XTTS_SAMPLE_RATE = 24000
REQUIRED_MODEL_FILES = ("config.json", "model.pth", "vocab.json")


class XttsEngine:
    """XTTS-v2 con coqui-tts (fork idiap). Modelo desde disco: nunca descarga.

    API verificada en https://coqui-tts.readthedocs.io/en/latest/models/xtts.html
    (Xtts.init_from_config no se usa: Xtts(config) + load_checkpoint(checkpoint_dir=...),
    get_conditioning_latents(audio_path=[...]) e inference(text, language, gpt, spk)).
    """

    def __init__(
        self,
        *,
        models_dir: Path,
        samples_dir: Path,
        store: LatentStore,
        fingerprint: str,
        language: str,
    ) -> None:
        import torch
        from TTS.tts.configs.xtts_config import XttsConfig
        from TTS.tts.models.xtts import Xtts

        missing = [name for name in REQUIRED_MODEL_FILES if not (models_dir / name).is_file()]
        if missing:
            raise FileNotFoundError(f"faltan archivos del modelo en {models_dir}: {missing}")
        samples = list_samples(samples_dir)
        if not samples:
            raise VoiceSamplesError("no hay muestras .wav en el directorio de voz")
        config = XttsConfig()
        config.load_json(str(models_dir / "config.json"))
        model = Xtts(config)
        model.load_checkpoint(config, checkpoint_dir=str(models_dir), use_deepspeed=False)
        model.cpu()
        self._model: Any = model
        self._language = language

        def compute() -> bytes:
            gpt, speaker = model.get_conditioning_latents(audio_path=[str(p) for p in samples])
            buffer = io.BytesIO()
            torch.save({"gpt_cond_latent": gpt, "speaker_embedding": speaker}, buffer)
            return buffer.getvalue()

        blob = store.load_or_compute(fingerprint, compute)
        latents = torch.load(io.BytesIO(blob), map_location="cpu", weights_only=True)
        self._gpt: Any = latents["gpt_cond_latent"]
        self._speaker: Any = latents["speaker_embedding"]

    @property
    def engine_id(self) -> str:
        return f"xtts-v2-{self._language}"

    def synthesize(self, text: str) -> Synthesis:
        out = self._model.inference(text, self._language, self._gpt, self._speaker)
        samples = array(
            "h", (int(max(-1.0, min(1.0, float(value))) * 32767) for value in out["wav"])
        )
        return Synthesis(wav=pcm16_wav(samples, XTTS_SAMPLE_RATE), sample_rate=XTTS_SAMPLE_RATE)
````

**`services/voice/src/sentinel_voice/logs.py`**

````python
from __future__ import annotations

import json
import logging
from datetime import UTC, datetime

_STANDARD = frozenset(logging.LogRecord("", 0, "", 0, "", (), None).__dict__) | {
    "message",
    "asctime",
    "taskName",
    "color_message",
}


class JsonFormatter(logging.Formatter):
    """Una linea JSON por registro, con los campos de `extra`."""

    def format(self, record: logging.LogRecord) -> str:
        data: dict[str, object] = {
            "at": datetime.fromtimestamp(record.created, UTC).isoformat(timespec="milliseconds"),
            "level": record.levelname,
            "logger": record.name,
            "event": record.getMessage(),
        }
        for key, value in record.__dict__.items():
            if key not in _STANDARD and not key.startswith("_"):
                data[key] = value
        if record.exc_info:
            data["exc"] = self.formatException(record.exc_info)
        return json.dumps(data, ensure_ascii=False, default=str)


def configure_logging() -> None:
    handler = logging.StreamHandler()
    handler.setFormatter(JsonFormatter())
    root = logging.getLogger()
    root.handlers[:] = [handler]
    root.setLevel(logging.INFO)
    logging.getLogger("httpx").setLevel(logging.WARNING)
````

**`services/voice/src/sentinel_voice/main.py`**

````python
from __future__ import annotations

import asyncio
import contextlib
import logging
import time
from collections.abc import AsyncIterator

import httpx
from fastapi import FastAPI

from sentinel_voice.api import create_app
from sentinel_voice.cache import SynthCache
from sentinel_voice.catalog import load_catalog
from sentinel_voice.config import Settings, get_settings
from sentinel_voice.engine import FakeEngine, TtsEngine
from sentinel_voice.logs import configure_logging
from sentinel_voice.mqtt import FeedFactory, aiomqtt_factory, run_floor_listener
from sentinel_voice.player import Go2rtcPlayer, make_go2rtc_client
from sentinel_voice.ratelimit import RateLimiter
from sentinel_voice.service import VoiceService
from sentinel_voice.voiceprint import LatentStore, voice_fingerprint

log = logging.getLogger("sentinel_voice.main")


def build_engine(settings: Settings, fingerprint: str) -> TtsEngine:
    if settings.voice_engine == "fake":
        return FakeEngine()
    from sentinel_voice.xtts import XttsEngine

    return XttsEngine(
        models_dir=settings.voice_models_dir,
        samples_dir=settings.voice_samples_dir,
        store=LatentStore(settings.voice_data_dir),
        fingerprint=fingerprint,
        language=settings.voice_language,
    )


def build_app(
    settings: Settings,
    *,
    engine: TtsEngine | None = None,
    feed_factory: FeedFactory | None = None,
    go2rtc_transport: httpx.AsyncBaseTransport | None = None,
) -> FastAPI:
    catalog = load_catalog(settings.config_dir)
    fingerprint = voice_fingerprint(settings.voice_samples_dir)
    client = make_go2rtc_client(settings.go2rtc_url, go2rtc_transport)
    holder: dict[str, VoiceService] = {}

    @contextlib.asynccontextmanager
    async def lifespan(_: FastAPI) -> AsyncIterator[None]:
        service = holder["service"]
        factory = feed_factory or aiomqtt_factory(settings)
        tasks = [
            asyncio.create_task(run_floor_listener(factory, service.on_floor)),
            asyncio.create_task(service.presynthesize()),
        ]
        try:
            yield
        finally:
            for task in tasks:
                task.cancel()
            await asyncio.gather(*tasks, return_exceptions=True)
            await client.aclose()

    real_engine = engine or build_engine(settings, fingerprint)
    service = VoiceService(
        catalog=catalog,
        cache=SynthCache(
            settings.voice_audio_dir, real_engine, fingerprint, settings.voice_free_cache_max
        ),
        player=Go2rtcPlayer(client, settings.voice_go2rtc_audio_dir, settings.voice_audio_codec),
        limiter=RateLimiter(settings.voice_rate_max, settings.voice_rate_window_s, time.monotonic),
    )
    holder["service"] = service
    app = create_app(service, settings.sentinel_internal_token.get_secret_value())
    app.router.lifespan_context = lifespan
    app.state.service = service
    return app


def run() -> None:
    import uvicorn

    configure_logging()
    settings = get_settings()
    uvicorn.run(
        build_app(settings),
        host="0.0.0.0",  # noqa: S104 - red interna docker `sentinel`; el puerto no se publica
        port=settings.voice_port,
        proxy_headers=False,
        access_log=False,
        log_config=None,
    )
````

**Verificación** (desde la raíz del worktree, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):

1. Rojo, con los tests ya escritos y **antes** de escribir el código de esta tarea (falla por `ModuleNotFoundError`/`FileNotFoundError`; `verificar.sh --rojo` sale 0):

```bash
bash $S/verificar.sh voice 5 --rojo 'cd services/voice && uv run --extra dev pytest -q tests/test_mqtt.py tests/test_xtts.py tests/test_main.py'
```

2. Verde, con el código escrito (sale 0; pytest termina en `N passed`, ruff en `All checks passed!`, mypy en `Success: no issues found`):

```bash
bash $S/verificar.sh voice 5 'cd services/voice && uv sync --extra dev -q && uv run --extra dev pytest -q tests/test_mqtt.py tests/test_xtts.py tests/test_main.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
```

**Criterios de aceptación.** 16 tests en verde: el arranque pre-sintetiza las frases, un segundo
arranque no vuelve a sintetizar, cambiar las muestras re-sintetiza con nombres nuevos y borra los
viejos; un piso nuevo llegado por el doble de MQTT corta en go2rtc con `src=` vacío; importar
`sentinel_voice.main` y `sentinel_voice.xtts` no carga `torch` ni `TTS`; con `VOICE_ENGINE=xtts` y sin
el extra, `build_engine` falla con `ImportError` (no degrada en silencio al motor falso).

## Tarea 6 — Imagen Docker (uid 10001, modelos montados) y humo

**Archivos (nuevos):** `services/voice/Dockerfile`, `services/voice/.dockerignore`,
`services/voice/scripts/smoke-docker.sh` (ejecutable, `chmod +x`), `services/voice/tests/test_dockerfile.py`.

**Contratos.**

- Imágenes con etiqueta fija. Usuario `sentinel` uid/gid 10001 con shell `nologin` (el grupo **no** se
  puede llamar `voice`: ya existe en Debian y `groupadd` sale 9). `chown` de `/data` y `/audio` antes
  de `VOLUME`.
- El build instala **solo** lo del `uv.lock` (`uv sync --frozen`); no baja modelos ni acepta la licencia
  de Coqui por el usuario: los pesos de XTTS-v2 se montan en `/models/xtts_v2` (solo lectura) y
  `HF_HUB_OFFLINE=1`/`TRANSFORMERS_OFFLINE=1` impiden descargas en ejecución.
- `ARG VOICE_EXTRAS="--extra xtts"` (imagen real); con `--build-arg VOICE_EXTRAS=` sale la imagen de
  humo sin torch.
- Compatible con `read_only: true` + `tmpfs /tmp`, `cap_drop: [ALL]` y `no-new-privileges` (así la
  arranca el humo). `HOME`, `NUMBA_CACHE_DIR` y `MPLCONFIGDIR` apuntan a `/tmp`.

**Tests (escribir primero):**

**`services/voice/tests/test_dockerfile.py`**

````python
from __future__ import annotations

import re
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
DOCKERFILE = (ROOT / "Dockerfile").read_text(encoding="utf-8")
INSTRUCTIONS = [
    line.strip() for line in DOCKERFILE.splitlines() if line.strip() and not line.startswith("#")
]


def test_imagenes_base_con_etiqueta_fija() -> None:
    images = re.findall(r"^FROM\s+(\S+)", DOCKERFILE, flags=re.MULTILINE)
    images += re.findall(r"--from=(\S+/\S+)", DOCKERFILE)
    assert len(images) >= 3
    for image in images:
        tag = image.rsplit(":", 1)[1] if ":" in image else ""
        assert re.fullmatch(r"\d+\.\d+\.\d+(-[a-z0-9-]+)?", tag), image


def test_corre_como_uid_10001() -> None:
    users = [line for line in INSTRUCTIONS if line.startswith("USER ")]
    assert users == ["USER 10001:10001"]
    assert INSTRUCTIONS.index("USER 10001:10001") > max(
        i for i, line in enumerate(INSTRUCTIONS) if line.startswith(("RUN ", "COPY "))
    )
    assert "--uid 10001" in DOCKERFILE
    assert "/usr/sbin/nologin" in DOCKERFILE


def test_no_baja_modelos_ni_usa_red_fuera_del_lock() -> None:
    lowered = DOCKERFILE.lower()
    for forbidden in (
        "huggingface.co",
        "hf_hub_download",
        "snapshot_download",
        "tts --model_name",
        "curl ",
        "wget ",
        "git clone",
        "pip install",
        "coqui_tos_agreed",
    ):
        assert forbidden not in lowered, forbidden
    assert DOCKERFILE.count("uv sync --frozen") == 2
    assert "HF_HUB_OFFLINE=1" in DOCKERFILE
    assert "TRANSFORMERS_OFFLINE=1" in DOCKERFILE
    assert not re.search(r"^(COPY|ADD)\s+.*(models|\.pth|voice_samples)", DOCKERFILE, re.MULTILINE)


def test_volumenes_y_salud() -> None:
    assert 'VOLUME ["/data", "/audio"]' in DOCKERFILE
    assert DOCKERFILE.index("chown 10001:10001 /data /audio") < DOCKERFILE.index("VOLUME")
    assert "HEALTHCHECK" in DOCKERFILE
    assert "http://127.0.0.1:8081/health" in DOCKERFILE
    assert "EXPOSE 8081" in DOCKERFILE
    assert 'CMD ["sentinel-voice"]' in DOCKERFILE


def test_dockerignore_solo_deja_pasar_el_codigo() -> None:
    lines = (ROOT / ".dockerignore").read_text(encoding="utf-8").split()
    assert lines[0] == "*"
    assert {"!pyproject.toml", "!uv.lock", "!src"} <= set(lines)
    assert not any(".env" in line or "secrets" in line for line in lines if line.startswith("!"))
````

**Archivos de referencia:**

**`services/voice/Dockerfile`**

````dockerfile
# sentinel-voice. Los modelos NO se bajan aqui: se montan en /models (solo lectura).
FROM python:3.12.16-slim-bookworm AS build
COPY --from=ghcr.io/astral-sh/uv:0.13.5 /uv /usr/local/bin/uv
ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never \
    UV_PROJECT_ENVIRONMENT=/opt/venv
WORKDIR /app
# Vacio ("") construye la imagen de humo sin torch; por defecto lleva el motor real.
ARG VOICE_EXTRAS="--extra xtts"
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-install-project ${VOICE_EXTRAS}
COPY src ./src
RUN uv sync --frozen --no-editable ${VOICE_EXTRAS}

FROM python:3.12.16-slim-bookworm
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH=/opt/venv/bin:$PATH \
    HOME=/tmp \
    NUMBA_CACHE_DIR=/tmp/numba \
    MPLCONFIGDIR=/tmp/matplotlib \
    HF_HUB_OFFLINE=1 \
    TRANSFORMERS_OFFLINE=1
# torchcodec (E/S de audio de coqui-tts desde torch 2.9) carga las bibliotecas de FFmpeg del sistema.
RUN apt-get update \
    && apt-get install -y --no-install-recommends ffmpeg \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --gid 10001 sentinel \
    && useradd --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin sentinel \
    && mkdir -p /data /audio /models /config /secrets/voice_samples \
    && chown 10001:10001 /data /audio
COPY --from=build /opt/venv /opt/venv
USER 10001:10001
VOLUME ["/data", "/audio"]
EXPOSE 8081
HEALTHCHECK --interval=30s --timeout=3s --start-period=180s --retries=3 \
    CMD ["python", "-c", "import sys, urllib.request; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8081/health', timeout=2).status == 200 else 1)"]
CMD ["sentinel-voice"]
````

**`services/voice/.dockerignore`**

````text
*
!pyproject.toml
!uv.lock
!src
!src/**
**/__pycache__
````

**`services/voice/scripts/smoke-docker.sh`**

````bash
#!/usr/bin/env bash
# Humo de la imagen SIN torch ni modelo: construye con VOICE_EXTRAS vacio, arranca con el motor
# falso, sin red y endurecida, y comprueba uid 10001, /health y la pre-sintesis de frases.
set -euo pipefail

cd "$(dirname "$0")/.."
image="sentinel-voice:smoke-$$"
name="sentinel-voice-smoke-$$"
config="$(mktemp -d)"
cleanup() {
  docker rm -f "$name" >/dev/null 2>&1 || true
  docker rmi -f "$image" >/dev/null 2>&1 || true
  rm -f "$config/cameras.yml" "$config/phrases.yml"
  rmdir "$config" 2>/dev/null || true
}
trap cleanup EXIT

chmod 755 "$config"
printf 'cameras:\n  porton:\n    name: "Porton"\n    audio_sink: porton\n' >"$config/cameras.yml"
printf 'phrases:\n  paquete: "Hola, deja el paquete en la reja, gracias."\n' >"$config/phrases.yml"
chmod 644 "$config/cameras.yml" "$config/phrases.yml"

docker build -q --build-arg VOICE_EXTRAS= -t "$image" . >/dev/null
docker run -d --name "$name" --network none --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges:true \
  -e SENTINEL_INTERNAL_TOKEN="$(printf 'x%.0s' $(seq 40))" \
  -e MQTT_PASSWORD=inerte -e VOICE_ENGINE=fake \
  -v "$config:/config:ro" "$image" >/dev/null

uid="$(docker exec "$name" id -u)"
[[ "$uid" == "10001" ]] || { echo "uid inesperado: $uid" >&2; exit 1; }

probe='import json,urllib.request;d=json.load(urllib.request.urlopen("http://127.0.0.1:8081/health",timeout=2));raise SystemExit(0 if d["status"]=="ok" and d["ready"] else 1)'
for _ in $(seq 1 30); do
  if docker exec "$name" python -c "$probe" 2>/dev/null; then
    wavs="$(docker exec "$name" sh -c 'ls /audio/phrases/*.wav | wc -l')"
    [[ "$wavs" == "1" ]] || { echo "frases pre-sintetizadas: $wavs" >&2; exit 1; }
    if docker exec "$name" python -c 'import torch' 2>/dev/null; then
      echo "la imagen de humo no debe traer torch" >&2
      exit 1
    fi
    echo "SMOKE_OK uid=$uid frases=$wavs"
    exit 0
  fi
  sleep 1
done
docker logs "$name" >&2 || true
echo "la imagen no quedo lista" >&2
exit 1
````

**Verificación** (desde la raíz del worktree, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):

1. Rojo, con los tests ya escritos y **antes** de escribir el código de esta tarea (falla por `ModuleNotFoundError`/`FileNotFoundError`; `verificar.sh --rojo` sale 0):

```bash
bash $S/verificar.sh voice 6 --rojo 'cd services/voice && uv run --extra dev pytest -q tests/test_dockerfile.py'
```

2. Verde, con el código escrito (sale 0; pytest termina en `N passed`, ruff en `All checks passed!`, mypy en `Success: no issues found`):

```bash
bash $S/verificar.sh voice 6 'cd services/voice && uv sync --extra dev -q && uv run --extra dev pytest -q tests/test_dockerfile.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
```

3. Humo de la imagen (construye sin torch, arranca sin red con el motor falso; sale 0 y la última línea
   es `SMOKE_OK uid=10001 frases=1`):

```bash
bash $S/verificar.sh voice 6 'bash services/voice/scripts/smoke-docker.sh'
```

**Criterios de aceptación.** 5 tests en verde; el humo imprime `SMOKE_OK uid=10001 frases=1`; el
Dockerfile no contiene descargas de modelos ni `pip install`. La imagen con el extra `xtts` (varios
GB) **no** se construye en la verificación: el arquitecto ya comprobó en el prototipo que construye y
que dentro de ella importan `torch`, `torchaudio`, `torchcodec` y `TTS.tts.models.xtts`.

## Verificación final

Desde la raíz del worktree, cada comando registrado con `verificar.sh voice final` y todos con salida 0:

```bash
bash $S/verificar.sh voice final 'cd services/voice && uv lock --check && uv sync --extra dev -q && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'
bash $S/verificar.sh voice final 'bash services/voice/scripts/smoke-docker.sh'
bash $S/verificar.sh voice final 'red-team-fuzzer .'
bash $S/verificar.sh voice final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: `173 passed`; `All checks passed!`; `Success: no issues found in 31 source files`;
`SMOKE_OK uid=10001 frases=1`; los dos escáneres con `0 ALTO` (salida 1 = hallazgo alto: se corrige).
Además `git status --porcelain` no debe listar nada fuera de `.superpowers/` y
`git diff --name-only 87b36c2..HEAD` solo debe listar rutas bajo `services/voice/`.

## Fuera de alcance

- Compose, volúmenes y red (`deploy/`), `config/*.yml` reales y ACL de Mosquitto: carril infra. Este
  carril solo fija qué necesita (ver «Decisiones de diseño» 1 y las variables de `.env.example`).
- Descargar o versionar los pesos de XTTS-v2 y las muestras de voz; construir/publicar la imagen con el
  extra `xtts`; prueba con el modelo real y medición de latencia en la CPU del Xeon (pendiente de que
  César coloque los pesos en `/models` y las muestras en `secrets/voice_samples/`).
- Prueba contra un go2rtc y una cámara reales (modelo de cámara desconocido; el códec se ajusta con
  `VOICE_AUDIO_CODEC`).
- Pedir o liberar el piso en sentinel-core: voice solo lo lee por MQTT.
- El anuncio «Asistente automático de la casa» (lo emite sentinel-agent) y el streaming por trozos de
  XTTS.
- Cualquier cambio en `docs/` (los huecos del contrato se reportan al arquitecto, no se editan).
- Push, PR y despliegue.

PLAN_LISTO
