# Plan iedge: contrato v2 en voice, agent y bot

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando corre desde la raíz del worktree
`/home/cesar/Dev/worktrees/hhs-iedge` (rama `feature/iedge`). Slug: `iedge`.

## Diagnóstico

El código de los tres servicios ya está aprobado en `develop`. Este carril implementa solo lo que la
sección «Contrato v2» de `docs/contracts/contratos.md:114` pide a voice, agent y bot (puntos C, D y E:
`docs/contracts/contratos.md:137`, `docs/contracts/contratos.md:150`, `docs/contracts/contratos.md:156`).
Línea base medida hoy: voice 173 tests, agent 154, bot 207, todos en verde.

**voice (C).** `/speak` responde `utterance_id`, `cached` y `synth_ms`, sin duración:
`services/voice/src/sentinel_voice/api.py:141`. La duración ya se calcula y se descarta:
`assert_pcm16_mono` devuelve `(sample_rate, duracion_s)` en `services/voice/src/sentinel_voice/engine.py:38`
y la caché ignora el resultado en `services/voice/src/sentinel_voice/cache.py:45`. Con la frase en caché
ni siquiera se lee el WAV (`services/voice/src/sentinel_voice/cache.py:38`). `SpeakResult` y su `return`
están en `services/voice/src/sentinel_voice/service.py:41` y `services/voice/src/sentinel_voice/service.py:169`.
El motor falso produce `2400 + 240 * len(text)` muestras a 24000 Hz
(`services/voice/src/sentinel_voice/engine.py:69`), es decir `100 + 10 * len(text)` ms exactos.

**agent (C).** La ventana de eco se estima por caracteres: `PlaybackGate.end(text)` en
`services/agent/src/sentinel_agent/playback.py:27`, llamada desde `services/agent/src/sentinel_agent/session.py:162`.
El cliente de voice descarta el cuerpo del 202 (`services/agent/src/sentinel_agent/voice.py`, método
`speak`, línea 22). voice responde 202 cuando go2rtc aceptó la reproducción, así que «ahora + duración»
es el fin real de la locución.

**agent (C y D).** Ninguna sesión avisa que terminó: el bloque `finally` de
`services/agent/src/sentinel_agent/session.py:112` solo llama a `on_end`. Los motivos internos son
`expired` (línea 96), `floor_lost` (409 de voice, línea 98), `capture_ended` (ffmpeg terminó: cámara
caída, línea 94), `error` (línea 86) y los que pasa el servicio a
`stop()`: `barge_in`, `control_stop`, `replaced`, `shutdown`, `bus_down`
(`services/agent/src/sentinel_agent/service.py:89`, `services/agent/src/sentinel_agent/service.py:97`,
`services/agent/src/sentinel_agent/service.py:110`, líneas 68 y 73 del mismo archivo). El contrato solo
admite `timeout`, `preempted`, `voice_409` y `error`.
La publicación MQTT sale con QoS 0 (`services/agent/src/sentinel_agent/mqtt.py:59`); las suscripciones a
piso y control ya van con QoS 1 (líneas 38 y 39 del mismo archivo). Los temas están en
`services/agent/src/sentinel_agent/bus.py:9`.

**bot (C).** `owner_say` toma el piso con TTL 30, habla y lo suelta en un `finally`
(`services/bot/src/sentinel_bot/speech.py:28`, constante en la línea 10). Ese `release` corta la frase:
voice responde 202 al empezar a sonar. La usan `/decir` y las frases del menú
(`services/bot/src/sentinel_bot/bot.py:113` y `services/bot/src/sentinel_bot/bot.py:305`).

**bot (D).** `AlertUpdate` no tiene `event_id` ni `camera` (`services/bot/src/sentinel_bot/contracts.py:53`)
y un update de una alerta que el bot no recuerda (reinicio, más de 200 alertas) se descarta sin clip
(`services/bot/src/sentinel_bot/alerts.py:149`); el clip se baja con el evento de la memoria
(`services/bot/src/sentinel_bot/alerts.py:178`). Las suscripciones ya usan QoS 1
(`services/bot/src/sentinel_bot/mqtt.py`, línea 92) y `test_fuente_mqtt_se_suscribe_reconecta_y_marca_salud` de
`services/bot/tests/test_runtime.py` ya lo fija: en el bot el punto de QoS no requiere cambios.

**E.** Los fixtures usan cámaras `porton` y `patio`, que chocan con los nombres de zona:
`services/bot/tests/fakes.py:29`, `services/voice/tests/conftest.py` (línea 11),
`services/agent/tests/support.py` (línea 25) y el script `services/voice/scripts/smoke-docker.sh`
(línea 19). El código de `src/` no nombra cámaras.

Herramientas comprobadas en este Xeon: `uv`, `python3`, `docker`, `red-team-fuzzer`,
`universal-pattern-detector`. No se agrega ni se sube ninguna dependencia (`uv.lock` no cambia).
`aiomqtt` 2.5.1 (la del `uv.lock`) acepta `publish(topic, payload, qos, retain, ..., timeout=...)`;
comprobado en el código instalado, `aiomqtt/client.py`, método `publish`.
Los tests nuevos, el renombrado y la implementación de este plan se ejecutaron completos en una copia
fuera del repo: voice 178, agent 182 y bot 224 en verde, con `ruff` y `mypy` limpios.

**Decisiones tomadas (y por qué):**

1. `duration_ms` = `max(1, round(duracion_s * 1000))`, medido sobre el WAV que se reproduce. Con la frase en
   caché se lee el archivo; si está dañado se vuelve a sintetizar en vez de responder un dato falso.
2. agent acepta `duration_ms` solo si es entero (no booleano) en `(0, 60000]`; cualquier otra cosa cae a la
   estimación por caracteres. El tope evita que un valor absurdo deje sordo al agente toda la sesión.
3. Motivos: `expired`→`timeout`; `floor_lost`→`voice_409`; `barge_in`, `control_stop`, `replaced`→
   `preempted`; todo lo demás (`capture_ended`, `error`, `shutdown`, `bus_down`, cualquier otro)→`error`.
   Los motivos internos, los logs y `end_reason` no cambian.
4. El aviso `ended` se publica en el `finally` de la sesión, después de matar ffmpeg y antes de `on_end`,
   de mejor esfuerzo: si la publicación falla se registra solo el tipo del error y la sesión termina igual.
5. agent publica todo con QoS 1 y `timeout=2.0` s (los dos temas que publica, transcript y status, son
   QoS 1 por contrato). El plazo acota la espera del PUBACK para no frenar el corte por barge-in.
6. bot: `OWNER_TTL_S` pasa de 30 a 20 (defecto de `OWNER_TTS_FLOOR_TTL_S`), porque ahora el TTL es lo que
   dura el bloqueo. No se suelta el piso tampoco si `/speak` falla: el contrato dice «nadie lo suelta».
   `CoreClient.release_floor` se conserva (sin uso en el bot): el endpoint sigue en el contrato.
7. bot: `event_id` y `camera` del update son opcionales en el modelo. Si vienen los dos, mandan; si no,
   se usa la memoria; si tampoco hay memoria, no se hace nada. El control de «ya mandé este clip» pasa de
   la alerta recordada a un conjunto acotado de `alert_id` (200), para cubrir alertas no recordadas.
   El modo `home` sigue impidiendo que el clip salga (minimización, Ley 21.719).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son campos nuevos en contratos existentes, una tabla
  de traducción de cinco motivos y una rama más en un manejador; no hay tres casos concretos ni un
  acoplamiento probado que justifique una abstracción nueva.

## Tarea 1: voice — cámaras del contrato v2 en los fixtures y `duration_ms` en `/speak`

**Paso 1 (E, mecánico).** Crear el script de renombrado fuera del repo y aplicarlo a voice:

```bash
cat > "${TMPDIR:-/tmp}/iedge-renombrar.py" <<'PY'
"""Contrato v2 (E): camaras entrada/trasera; las zonas porton/antejardin/patio no cambian."""
import pathlib
import re
import sys

PROTEGIDO = re.compile(
    r'alert_zones: \[[^\]]*\]|"zones": \[[^\]]*\]|"porton, antejardin"|Luz patio'
)
REGLAS = [
    (re.compile(r"\bporton_out\b"), "entrada_out"),
    (re.compile(r"\bpatio_out\b"), "trasera_out"),
    (re.compile(r"\bporton\b"), "entrada"),
    (re.compile(r"\bpatio\b"), "trasera"),
    (re.compile(r"\bPort[oó]n\b"), "Entrada"),
    (re.compile(r"\bPatio\b"), "Trasera"),
]


def renombrar(texto: str) -> str:
    guardados: list[str] = []

    def guardar(match: re.Match[str]) -> str:
        guardados.append(match.group(0))
        return f"\x00{len(guardados) - 1}\x00"

    texto = PROTEGIDO.sub(guardar, texto)
    for patron, nuevo in REGLAS:
        texto = patron.sub(nuevo, texto)
    return re.sub(r"\x00(\d+)\x00", lambda m: guardados[int(m.group(1))], texto)


for raiz in sys.argv[1:]:
    ruta = pathlib.Path(raiz)
    archivos = sorted(ruta.rglob("*.py")) + sorted(ruta.rglob("*.sh")) if ruta.is_dir() else [ruta]
    for archivo in archivos:
        antes = archivo.read_text(encoding="utf-8")
        despues = renombrar(antes)
        if despues != antes:
            archivo.write_text(despues, encoding="utf-8")
            print(archivo)
PY
python3 "${TMPDIR:-/tmp}/iedge-renombrar.py" services/voice/tests services/voice/scripts
(cd services/voice && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-voice" && uv run --extra dev ruff format tests)
```

El script cambia las cámaras (`porton`→`entrada`, `patio`→`trasera`, `porton_out`→`entrada_out`,
`patio_out`→`trasera_out`, `Portón`/`Porton`→`Entrada`, `Patio`→`Trasera`) y protege las zonas
(`alert_zones: [...]`, `"zones": [...]`, `"porton, antejardin"`) y el relé `Luz patio`. Debe listar
exactamente 11 archivos: `conftest.py`, `test_api.py`, `test_catalog.py`, `test_floor.py`,
`test_main.py`, `test_mqtt.py`, `test_player.py`, `test_ratelimit.py`, `test_service.py`,
`voice_fakes.py` y `scripts/smoke-docker.sh`. Ningún test cambia de lógica: solo el nombre de la cámara.
Verificación: `bash $S/verificar.sh iedge 1 'cd services/voice && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-voice" && uv run --extra dev pytest -q'` → `173 passed`.
Commit: «Usa las cámaras entrada y trasera en los fixtures de voice».

**Paso 2 (C).** Archivo nuevo `services/voice/tests/test_v2_duration.py`:

```python
"""Contrato v2 (C): /speak devuelve duration_ms, la duracion del WAV que se reproduce."""

from __future__ import annotations

import io
import wave
from collections.abc import AsyncIterator
from pathlib import Path

import httpx
import pytest

from conftest import PHRASES_YML, TOKEN
from sentinel_voice.api import create_app
from sentinel_voice.cache import SynthCache
from sentinel_voice.catalog import load_catalog
from sentinel_voice.engine import FakeEngine, wav_duration_ms
from voice_fakes import Harness, floor

AUTH = {"Authorization": f"Bearer {TOKEN}"}
PAQUETE = "Hola, deja el paquete en la reja, gracias."


def _wav_ms(wav: bytes) -> int:
    with wave.open(io.BytesIO(wav), "rb") as src:
        return round(src.getnframes() * 1000 / src.getframerate())


def _fake_ms(text: str) -> int:
    """FakeEngine: 24000 Hz y 2400 + 240 * len(text) muestras."""
    return 100 + 10 * len(text)


@pytest.fixture
def h(config_dir: Path, tmp_path: Path) -> Harness:
    return Harness(config_dir, tmp_path / "audio")


@pytest.fixture
async def client(h: Harness) -> AsyncIterator[httpx.AsyncClient]:
    transport = httpx.ASGITransport(app=create_app(h.service, TOKEN))
    async with httpx.AsyncClient(transport=transport, base_url="http://voice:8081") as http:
        yield http


def test_los_fixtures_usan_las_camaras_del_contrato_v2(config_dir: Path) -> None:
    assert PAQUETE in PHRASES_YML
    assert load_catalog(config_dir).sinks == {"entrada": "entrada_out", "trasera": "trasera_out"}
    assert floor().camera == "entrada"


def test_wav_duration_ms_mide_el_wav_del_motor_falso() -> None:
    for text in ("a", "hola", "x" * 200):
        wav = FakeEngine().synthesize(text).wav
        assert wav_duration_ms(wav) == _wav_ms(wav) == _fake_ms(text)
    with pytest.raises(ValueError, match="WAV"):
        wav_duration_ms(b"esto no es un wav")


async def test_speak_de_frase_en_cache_devuelve_la_duracion_del_wav_reproducido(
    client: httpx.AsyncClient, h: Harness
) -> None:
    await h.service.presynthesize()
    await h.service.on_floor(floor())
    body = {"camera": "entrada", "phrase_id": "paquete", "holder": "bot", "generation": 7}
    response = await client.post("/speak", json=body, headers=AUTH)
    assert response.status_code == 202
    data = response.json()
    assert set(data) == {"utterance_id", "cached", "synth_ms", "duration_ms"}
    assert data["cached"] is True
    assert type(data["duration_ms"]) is int
    _, sink, relative, _ = h.player.calls[-1]
    assert sink == "entrada_out"
    assert data["duration_ms"] == _wav_ms((h.audio_dir / relative).read_bytes())
    assert data["duration_ms"] == _fake_ms(PAQUETE)


async def test_speak_de_texto_libre_devuelve_la_duracion_recien_sintetizada_y_en_cache(
    client: httpx.AsyncClient, h: Harness
) -> None:
    await h.service.on_floor(floor(holder="owner"))
    text = "Ya voy saliendo."
    body = {"camera": "entrada", "text": text, "holder": "owner_tts", "generation": 7}
    first = (await client.post("/speak", json=body, headers=AUTH)).json()
    second = (await client.post("/speak", json=body, headers=AUTH)).json()
    assert (first["cached"], second["cached"]) == (False, True)
    assert first["duration_ms"] == second["duration_ms"] == _fake_ms(text)
    assert h.engine.calls == 1


def test_un_wav_danado_en_cache_se_vuelve_a_sintetizar(tmp_path: Path) -> None:
    engine = FakeEngine()
    cache = SynthCache(tmp_path, engine, "f" * 64, 10)
    first = cache.get_or_synthesize("hola", "free")
    assert (first.cached, first.duration_ms) == (False, _fake_ms("hola"))
    (tmp_path / first.relative).write_bytes(b"danado")
    again = cache.get_or_synthesize("hola", "free")
    assert (again.cached, again.duration_ms) == (False, _fake_ms("hola"))
    assert engine.calls == 2
    assert _wav_ms((tmp_path / again.relative).read_bytes()) == _fake_ms("hola")
    third = cache.get_or_synthesize("hola", "free")
    assert (third.cached, third.synth_ms, third.duration_ms) == (True, 0, _fake_ms("hola"))
```

Rojo: `bash $S/verificar.sh iedge 1 --rojo 'cd services/voice && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-voice" && uv run --extra dev pytest -q tests/test_v2_duration.py'`
→ `ImportError: cannot import name 'wav_duration_ms'`.

Implementación (solo estos archivos de `services/voice/src/sentinel_voice/`):

- `engine.py`: función nueva, antes de `FakeEngine`:
  ```python
  def wav_duration_ms(wav: bytes) -> int:
      """Duracion en milisegundos de un WAV PCM16 mono (minimo 1)."""
      _, seconds = assert_pcm16_mono(wav)
      return max(1, round(seconds * 1000))
  ```
- `cache.py`: `CacheResult` gana el campo `duration_ms: int` (cuarto, después de `synth_ms`).
  `get_or_synthesize`: el acierto de caché deja de ser `target.is_file()` y pasa a ser «el WAV se puede
  medir»; si no existe o está dañado se sigue a la síntesis, que lo reescribe:
  ```python
  cached_ms = self._cached_duration_ms(target)
  if cached_ms is not None:
      if kind == "free":
          os.utime(target)
      return CacheResult(relative, True, 0, cached_ms)
  ...
  duration_ms = wav_duration_ms(result.wav)   # reemplaza a assert_pcm16_mono(result.wav)
  ...
  return CacheResult(relative, False, synth_ms, duration_ms)

  @staticmethod
  def _cached_duration_ms(target: Path) -> int | None:
      try:
          return wav_duration_ms(target.read_bytes())
      except (OSError, ValueError):
          return None
  ```
  El import pasa a `from sentinel_voice.engine import TtsEngine, wav_duration_ms`.
- `service.py`: `SpeakResult` gana `duration_ms: int` (cuarto campo); `speak` devuelve
  `SpeakResult(utterance_id, result.cached, result.synth_ms, result.duration_ms)` y agrega
  `"duration_ms": result.duration_ms` al `extra` del log `speak`.
- `api.py`: el 202 agrega `"duration_ms": result.duration_ms`.

Único ajuste a un test existente (el contrato v2 agrega una clave al 202): en
`services/voice/tests/test_api.py`, `test_speak_202_con_el_cuerpo_del_contrato`, la línea
`assert set(data) == {"utterance_id", "cached", "synth_ms"}` pasa a
`assert set(data) == {"utterance_id", "cached", "synth_ms", "duration_ms"}`.

Verde: `bash $S/verificar.sh iedge 1 'cd services/voice && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-voice" && uv lock --check && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
→ `178 passed`, `All checks passed!`, `Success: no issues found`.

Criterios de aceptación: el 202 trae `duration_ms` entero igual a la duración del WAV reproducido, con y
sin caché; un WAV dañado en caché se regenera; el resto de la suite sigue igual.
Commit: «Devuelve duration_ms en el 202 de /speak».

## Tarea 2: agent — cámaras v2, ventana de eco con `duration_ms` y QoS 1 al publicar

**Paso 1 (E, mecánico).** Con el script de la Tarea 1 (si ya no existe, se vuelve a crear con su bloque):

```bash
python3 "${TMPDIR:-/tmp}/iedge-renombrar.py" services/agent/tests
(cd services/agent && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-agent" && uv run --extra dev ruff format tests)
```

Debe listar 6 archivos: `support.py`, `test_api.py`, `test_audio.py`, `test_config.py`,
`test_service.py`, `test_session.py`. `ruff format` reparte en varias líneas la lista de ids inválidos de
`test_audio.py` (queda de 101 columnas). Solo cambia el nombre de la cámara.
Verificación: `bash $S/verificar.sh iedge 2 'cd services/agent && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-agent" && uv run --extra dev pytest -q'` → `154 passed`.
Commit: «Usa las cámaras entrada y trasera en los fixtures de agent».

**Paso 2 (C y D).** Agregar al final de `services/agent/tests/support.py` (doble compartido):

```python
class RecordingMqttClient:
    """Sustituye a aiomqtt.Client: se conecta, no entrega mensajes y anota lo publicado."""

    instances: list[RecordingMqttClient] = []

    def __init__(self, **kwargs: object) -> None:
        self.kwargs = kwargs
        self.subscribed: list[tuple[str, int]] = []
        self.published: list[tuple[str, bytes, int, bool, float | None]] = []
        RecordingMqttClient.instances.append(self)

    async def __aenter__(self) -> RecordingMqttClient:
        return self

    async def __aexit__(self, *_exc: object) -> None:
        return None

    async def subscribe(self, topic: str, qos: int = 0) -> None:
        self.subscribed.append((topic, qos))

    async def publish(
        self,
        topic: str,
        payload: bytes,
        qos: int = 0,
        retain: bool = False,
        timeout: float | None = None,
    ) -> None:
        self.published.append((topic, payload, qos, retain, timeout))

    @property
    async def messages(self) -> AsyncIterator[object]:
        return
        yield  # pragma: no cover
```

Archivo nuevo `services/agent/tests/test_v2_eco_qos.py`:

```python
"""Contrato v2 (C y D): ventana de eco con duration_ms de voice y QoS 1 en MQTT."""

from __future__ import annotations

import asyncio
from pathlib import Path

import httpx
import pytest
import respx

from sentinel_agent import mqtt
from sentinel_agent.bus import TOPIC_TRANSCRIPT
from sentinel_agent.intent import RuleResponder
from sentinel_agent.playback import PlaybackGate
from sentinel_agent.session import Session
from sentinel_agent.voice import MAX_DURATION_MS, VoiceClient
from support import (
    TOKEN,
    VOICE_URL,
    FakeStt,
    InMemoryBus,
    RecordingMqttClient,
    ScriptedVad,
    make_fake_ffmpeg,
    make_settings,
    wait_until,
)


def _accepted(**extra: object) -> httpx.Response:
    body = {"utterance_id": "u1", "cached": False, "synth_ms": 5, **extra}
    return httpx.Response(202, json=body)


class _Harness:
    def __init__(self, tmp_path: Path, client: httpx.AsyncClient, **overrides: object) -> None:
        overrides["ffmpeg_bin"] = make_fake_ffmpeg(tmp_path)
        settings = make_settings(tmp_path, **overrides)
        self.bus = InMemoryBus()
        self.vad = ScriptedVad()
        self.stt = FakeStt()
        self.session = Session(
            camera="entrada",
            generation=7,
            settings=settings,
            vad=self.vad,
            stt=self.stt,
            responder=RuleResponder(),
            voice=VoiceClient(settings.voice_base_url, TOKEN, client),
            bus=self.bus,
            on_end=lambda _session, _reason: None,
        )


def test_los_fixtures_usan_las_camaras_del_contrato_v2(tmp_path: Path) -> None:
    text = make_settings(tmp_path).cameras_file.read_text(encoding="utf-8")
    assert "  entrada:\n" in text and "  trasera:\n" in text
    assert "alert_zones: [porton]" in text and "alert_zones: [patio]" in text


@respx.mock
async def test_voice_client_devuelve_duration_ms_del_202() -> None:
    respx.post(VOICE_URL).mock(return_value=_accepted(duration_ms=1840))
    async with httpx.AsyncClient() as client:
        voice = VoiceClient("http://voice:8081", TOKEN, client)
        assert await voice.speak("entrada", "Hola.", 7) == 1840
        respx.post(VOICE_URL).mock(return_value=_accepted(duration_ms=MAX_DURATION_MS))
        assert await voice.speak("entrada", "Hola.", 7) == 60_000


@pytest.mark.parametrize(
    "response",
    [
        _accepted(),
        _accepted(duration_ms=None),
        _accepted(duration_ms=True),
        _accepted(duration_ms="1840"),
        _accepted(duration_ms=1840.5),
        _accepted(duration_ms=0),
        _accepted(duration_ms=-5),
        _accepted(duration_ms=MAX_DURATION_MS + 1),
        httpx.Response(202, json=[1840]),
        httpx.Response(202, content=b"no es json"),
    ],
)
@respx.mock
async def test_voice_client_sin_duration_ms_valido_devuelve_none(response: httpx.Response) -> None:
    respx.post(VOICE_URL).mock(return_value=response)
    async with httpx.AsyncClient() as client:
        voice = VoiceClient("http://voice:8081", TOKEN, client)
        assert await voice.speak("entrada", "Hola.", 7) is None


def test_la_ventana_de_eco_usa_la_duracion_real_y_no_la_estimacion() -> None:
    now = [10.0]
    gate = PlaybackGate(s_per_char=1.0, tail_s=0.5, clock=lambda: now[0])
    gate.begin()
    now[0] = 11.0
    gate.end("x" * 100, 2000)  # 11 + 2 s reales + 0.5 de cola = 13.5 (la estimación daría 111.5)
    assert gate.overlaps(13.0, 13.4)
    assert gate.overlaps(13.5, 14.0)
    assert not gate.overlaps(13.6, 14.0)


def test_sin_duracion_la_ventana_conserva_la_estimacion_por_caracteres() -> None:
    now = [10.0]
    gate = PlaybackGate(s_per_char=1.0, tail_s=0.5, clock=lambda: now[0])
    gate.begin()
    now[0] = 11.0
    gate.end("x" * 100)  # 11 + 100 estimados + 0.5 de cola = 111.5
    assert gate.overlaps(111.0, 111.4)
    assert not gate.overlaps(111.6, 112.0)
    gate.begin()
    gate.end("x" * 100, None)
    assert gate.overlaps(111.0, 111.4)


@respx.mock
async def test_la_sesion_descarta_segmentos_durante_la_duracion_que_informa_voice(
    tmp_path: Path,
) -> None:
    route = respx.post(VOICE_URL).mock(return_value=_accepted(duration_ms=60_000))
    async with httpx.AsyncClient() as client:
        h = _Harness(tmp_path, client, agent_tts_s_per_char=0.0)
        h.session.start()
        await wait_until(lambda: h.vad.segments >= 4)
        await asyncio.sleep(0.1)
        await h.session.stop("test")
    assert h.stt.calls == 0
    assert route.call_count == 1


@respx.mock
async def test_la_sesion_no_usa_la_estimacion_cuando_voice_informa_la_duracion(
    tmp_path: Path,
) -> None:
    # La estimación (1 s por carácter) taparía más de 30 s; voice dice 1 ms: se sigue oyendo.
    route = respx.post(VOICE_URL).mock(return_value=_accepted(duration_ms=1))
    async with httpx.AsyncClient() as client:
        h = _Harness(tmp_path, client, agent_tts_s_per_char=1.0)
        h.session.start()
        await wait_until(lambda: route.call_count >= 2, timeout=10.0)
        await h.session.stop("test")
    assert h.stt.calls >= 1
    assert [t["speaker"] for t in h.bus.turns()][:2] == ["bot", "visitor"]


async def test_mqtt_publica_la_transcripcion_con_qos_1(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    client = RecordingMqttClient()
    bus = mqtt.AiomqttBus(make_settings(tmp_path))
    monkeypatch.setattr(bus, "_client", client)
    await bus.publish(TOPIC_TRANSCRIPT, b"{}")
    assert client.published == [(TOPIC_TRANSCRIPT, b"{}", 1, False, mqtt.PUBLISH_TIMEOUT_S)]
    assert mqtt.PUBLISH_QOS == 1
    assert 0 < mqtt.PUBLISH_TIMEOUT_S <= 5
```

Rojo: `bash $S/verificar.sh iedge 2 --rojo 'cd services/agent && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-agent" && uv run --extra dev pytest -q tests/test_v2_eco_qos.py'`
→ `ImportError: cannot import name 'MAX_DURATION_MS'`.

Implementación (en `services/agent/src/sentinel_agent/`):

- `voice.py`: constante `MAX_DURATION_MS: Final = 60_000`. `VoiceClient.speak` pasa a devolver
  `int | None`: tras validar el 202 devuelve `_duration_ms(response)`. Los errores (409, otros estados,
  red) no cambian.
  ```python
  def _duration_ms(response: httpx.Response) -> int | None:
      try:
          body = response.json()
      except ValueError:
          return None
      value = body.get("duration_ms") if isinstance(body, dict) else None
      if type(value) is not int or not 0 < value <= MAX_DURATION_MS:
          return None
      return value
  ```
- `playback.py`: `PlaybackGate.end(self, text: str, duration_ms: int | None = None)`. Con duración:
  `until = clock() + duration_ms / 1000 + tail_s`. Sin ella: la estimación actual
  (`len(text) * s_per_char`), que queda solo como respaldo.
- `session.py`, método `_say`: `duration_ms = await self._voice.speak(...)` y
  `self._gate.end(text, duration_ms)`. Nada más.
- `mqtt.py`: constantes `PUBLISH_QOS: Final = 1` y `PUBLISH_TIMEOUT_S: Final = 2.0`; `publish` llama a
  `client.publish(topic, payload, qos=PUBLISH_QOS, retain=False, timeout=PUBLISH_TIMEOUT_S)`.
  Las suscripciones no cambian (ya son QoS 1).

Ajustes a tests existentes, solo en `services/agent/tests/test_mqtt.py` (el contrato v2 sube el QoS):

- `_FakeClient.publish` acepta además `timeout: float | None = None` (el doble debe aceptar el argumento
  nuevo; sigue registrando `(topic, payload, qos, retain)`).
- `test_publica_solo_conectado_sin_retener`: lo esperado pasa de
  `("sentinel/agent/transcript", b"durante", 0, False)` a `("sentinel/agent/transcript", b"durante", 1, False)`.

Verde: `bash $S/verificar.sh iedge 2 'cd services/agent && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-agent" && uv lock --check && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src'`
→ `171 passed`, `All checks passed!`, `Success: no issues found`.

Criterios de aceptación: con `duration_ms` válido la ventana de eco dura lo que dice voice y no lo
estimado; sin él (o inválido) se usa la estimación; toda publicación sale con QoS 1 y sin retener
(la suscripción con QoS 1 a control y piso ya la fija `test_se_conecta_con_settings_se_suscribe_y_reconecta`).
Commit: «Usa duration_ms de voice para la ventana de eco y publica con QoS 1».

## Tarea 3: agent — `sentinel/agent/status` `ended` en todo fin de sesión

Archivo nuevo `services/agent/tests/test_v2_status.py` (usa el doble de `support.py` de la Tarea 2):

```python
"""Contrato v2 (C y D): todo fin de sesión publica sentinel/agent/status «ended»."""

from __future__ import annotations

import asyncio
import contextlib
from collections.abc import AsyncIterator
from pathlib import Path

import httpx
import pytest
import respx

from sentinel_agent import main, mqtt
from sentinel_agent.bus import TOPIC_CONTROL, TOPIC_FLOOR, TOPIC_STATUS
from sentinel_agent.service import AgentService
from sentinel_agent.session import STATUS_REASONS
from support import (
    VOICE_URL,
    FakeStt,
    InMemoryBus,
    RecordingMqttClient,
    ScriptedVad,
    make_fake_ffmpeg,
    make_settings,
    pid_alive,
    spawns,
    wait_until,
)

ACCEPTED = httpx.Response(
    202, json={"utterance_id": "u1", "cached": True, "synth_ms": 0, "duration_ms": 1}
)
START = {"action": "start", "camera": "entrada", "alert_id": "a" * 32, "generation": 7}


def _floor(holder: str, generation: int) -> dict[str, object]:
    return {"holder": holder, "generation": generation, "camera": "entrada", "expires_at": None}


def _ended(reason: str, generation: int = 7, camera: str = "entrada") -> dict[str, object]:
    return {"camera": camera, "state": "ended", "reason": reason, "generation": generation}


def _statuses(bus: InMemoryBus) -> list[dict[str, object]]:
    return [body for topic, body in bus.published if topic == TOPIC_STATUS]


class _FailingStatusBus(InMemoryBus):
    async def publish(self, topic: str, payload: bytes) -> None:
        if topic == TOPIC_STATUS:
            raise RuntimeError("broker caído")
        await super().publish(topic, payload)


@contextlib.asynccontextmanager
async def _running(
    tmp_path: Path, bus: InMemoryBus | None = None, **overrides: object
) -> AsyncIterator[tuple[AgentService, InMemoryBus]]:
    if "ffmpeg_bin" not in overrides:
        overrides["ffmpeg_bin"] = make_fake_ffmpeg(tmp_path)
    settings = make_settings(tmp_path, **overrides)
    bus = bus or InMemoryBus()
    async with httpx.AsyncClient() as client:
        service = main.build_service(settings, bus, ScriptedVad, FakeStt(), client)
        task = asyncio.create_task(service.run())
        try:
            yield service, bus
        finally:
            task.cancel()
            with contextlib.suppress(asyncio.CancelledError):
                await task


async def _start(service: AgentService, bus: InMemoryBus) -> None:
    bus.inject(TOPIC_FLOOR, _floor("bot", 7))
    bus.inject(TOPIC_CONTROL, START)
    await wait_until(lambda: len(service.status()) == 1)


def test_el_tema_y_los_motivos_son_los_del_contrato() -> None:
    assert TOPIC_STATUS == "sentinel/agent/status"
    assert STATUS_REASONS == {
        "expired": "timeout",
        "floor_lost": "voice_409",
        "barge_in": "preempted",
        "control_stop": "preempted",
        "replaced": "preempted",
    }
    assert set(STATUS_REASONS.values()) | {"error"} == {
        "timeout",
        "preempted",
        "voice_409",
        "error",
    }


@respx.mock
async def test_vencimiento_publica_ended_timeout(tmp_path: Path) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    async with _running(tmp_path, agent_max_session_s=0.5) as (service, bus):
        await _start(service, bus)
        await wait_until(lambda: service.status() == [])
        assert _statuses(bus) == [_ended("timeout")]
        await asyncio.sleep(0.2)
        assert _statuses(bus) == [_ended("timeout")]


@respx.mock
async def test_el_dueno_toma_el_piso_publica_ended_preempted(tmp_path: Path) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    async with _running(tmp_path) as (service, bus):
        await _start(service, bus)
        bus.inject(TOPIC_FLOOR, _floor("owner", 8))
        await wait_until(lambda: service.status() == [])
        assert _statuses(bus) == [_ended("preempted", generation=7)]


@respx.mock
async def test_control_stop_publica_ended_preempted(tmp_path: Path) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    async with _running(tmp_path) as (service, bus):
        await _start(service, bus)
        bus.inject(TOPIC_CONTROL, {**START, "action": "stop"})
        await wait_until(lambda: service.status() == [])
        assert _statuses(bus) == [_ended("preempted")]


@respx.mock
async def test_un_start_nuevo_publica_ended_preempted_de_la_sesion_reemplazada(
    tmp_path: Path,
) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    async with _running(tmp_path) as (service, bus):
        await _start(service, bus)
        bus.inject(TOPIC_CONTROL, {**START, "camera": "trasera", "generation": 9})
        await wait_until(lambda: [s.camera for s in service.status()] == ["trasera"])
        assert _statuses(bus) == [_ended("preempted", generation=7, camera="entrada")]


@respx.mock
async def test_409_de_voice_publica_ended_voice_409(tmp_path: Path) -> None:
    respx.post(VOICE_URL).mock(return_value=httpx.Response(409))
    async with _running(tmp_path) as (service, bus):
        bus.inject(TOPIC_FLOOR, _floor("bot", 7))
        bus.inject(TOPIC_CONTROL, START)
        await wait_until(lambda: _statuses(bus) != [])
        await wait_until(lambda: service.status() == [])
        assert _statuses(bus) == [_ended("voice_409")]
        assert spawns(tmp_path) == []


@respx.mock
async def test_camara_caida_publica_ended_error(tmp_path: Path) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    ffmpeg = make_fake_ffmpeg(tmp_path, frames=3, hang=False)
    async with _running(tmp_path, ffmpeg_bin=ffmpeg) as (service, bus):
        bus.inject(TOPIC_FLOOR, _floor("bot", 7))
        bus.inject(TOPIC_CONTROL, START)
        await wait_until(lambda: _statuses(bus) != [])
        await wait_until(lambda: service.status() == [])
        assert _statuses(bus) == [_ended("error")]


@respx.mock
async def test_un_error_interno_publica_ended_error(tmp_path: Path) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    missing = str(tmp_path / "no-existe-ffmpeg")
    async with _running(tmp_path, ffmpeg_bin=missing) as (service, bus):
        bus.inject(TOPIC_FLOOR, _floor("bot", 7))
        bus.inject(TOPIC_CONTROL, START)
        await wait_until(lambda: _statuses(bus) != [])
        await wait_until(lambda: service.status() == [])
        assert _statuses(bus) == [_ended("error")]


@respx.mock
async def test_el_estado_tiene_solo_las_claves_del_contrato_y_sale_tras_matar_ffmpeg(
    tmp_path: Path,
) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    async with _running(tmp_path) as (service, bus):
        await _start(service, bus)
        await wait_until(lambda: len(spawns(tmp_path)) == 1)
        bus.inject(TOPIC_FLOOR, _floor("idle", 8))
        await wait_until(lambda: _statuses(bus) != [])
        assert all(not pid_alive(pid) for pid, _argv in spawns(tmp_path))
        (status,) = _statuses(bus)
        assert list(status) == ["camera", "state", "reason", "generation"]
        assert type(status["generation"]) is int


@respx.mock
async def test_si_falla_la_publicacion_la_sesion_termina_igual(
    tmp_path: Path, caplog: pytest.LogCaptureFixture
) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    async with _running(tmp_path, bus=_FailingStatusBus()) as (service, bus):
        await _start(service, bus)
        await wait_until(lambda: len(spawns(tmp_path)) == 1)
        bus.inject(TOPIC_FLOOR, _floor("owner", 8))
        await wait_until(lambda: service.status() == [])
        assert all(not pid_alive(pid) for pid, _argv in spawns(tmp_path))
        assert _statuses(bus) == []
    assert "status_error camara=entrada tipo=RuntimeError" in caplog.text
    assert "broker caído" not in caplog.text


async def test_el_estado_se_publica_con_qos_1_y_sin_retener(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    client = RecordingMqttClient()
    bus = mqtt.AiomqttBus(make_settings(tmp_path))
    monkeypatch.setattr(bus, "_client", client)
    await bus.publish(TOPIC_STATUS, b"{}")
    assert client.published == [(TOPIC_STATUS, b"{}", 1, False, mqtt.PUBLISH_TIMEOUT_S)]
```

Rojo: `bash $S/verificar.sh iedge 3 --rojo 'cd services/agent && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-agent" && uv run --extra dev pytest -q tests/test_v2_status.py'`
→ `ImportError: cannot import name 'TOPIC_STATUS'`.

Implementación (en `services/agent/src/sentinel_agent/`):

- `bus.py`: `TOPIC_STATUS: Final = "sentinel/agent/status"`.
- `session.py`: constante de módulo y aviso en el `finally` de `_run`:
  ```python
  # Motivo interno -> `reason` del contrato v2; cualquier otro fin se informa como "error".
  STATUS_REASONS: Final[dict[str, str]] = {
      "expired": "timeout",
      "floor_lost": "voice_409",
      "barge_in": "preempted",
      "control_stop": "preempted",
      "replaced": "preempted",
  }
  ```
  ```python
              self.end_reason = reason
              log.info("sesion_fin camara=%s generacion=%d motivo=%s", *self._ident(), reason)
              try:
                  await self._publish_ended(reason)
              finally:
                  self._on_end(self, reason)

      async def _publish_ended(self, reason: str) -> None:
          payload = {
              "camera": self.camera,
              "state": "ended",
              "reason": STATUS_REASONS.get(reason, "error"),
              "generation": self.generation,
          }
          try:
              await self._bus.publish(TOPIC_STATUS, json.dumps(payload).encode("utf-8"))
          except Exception as error:  # el aviso es de mejor esfuerzo: el fin de sesión no se frena
              log.warning("status_error camara=%s tipo=%s", self.camera, type(error).__name__)
  ```
  `_publish_ended` no pasa por `_publish` (que calla cuando la sesión ya está detenida). El orden del
  payload es el del contrato: `camera`, `state`, `reason`, `generation`. No se toca `service.py`.

No se ajusta ningún test existente: los de sesión miran `turns()` (solo transcript) y el conteo de
publicaciones después de `on_end`, que ya incluye el aviso.

Verde: `bash $S/verificar.sh iedge 3 'cd services/agent && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-agent" && uv lock --check && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src'`
→ `182 passed`, `All checks passed!`, `Success: no issues found`.

Criterios de aceptación: una sesión que termina por vencimiento, por pérdida del piso / stop / reemplazo,
por 409 de voice o por error (cámara caída incluida) publica exactamente un `ended` con el `reason` del
contrato y su propia `generation`, después de matar ffmpeg; un fallo al publicar no deja la sesión viva.
Límite conocido: al apagar el servicio o al caerse MQTT el cliente ya no existe y el aviso se descarta
(queda el log `mqtt_publicacion_descartada`); core suelta ese piso por TTL.
Commit: «Publica sentinel/agent/status ended en todo fin de sesión».

## Tarea 4: bot — cámaras v2, piso que vence solo y clip por `event_id`

**Paso 1 (E, mecánico).** Con el script de la Tarea 1 (si ya no existe, se vuelve a crear con su bloque):

```bash
python3 "${TMPDIR:-/tmp}/iedge-renombrar.py" services/bot/tests
(cd services/bot && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-bot" && uv run --extra dev ruff format tests)
```

Debe listar 7 archivos: `fakes.py`, `test_alerts.py`, `test_clients.py`, `test_contracts.py`,
`test_menu.py`, `test_regresiones.py`, `test_speech.py`. Las zonas `["porton", "antejardin"]`, el texto
`"porton, antejardin"` y los relés `luz_patio` / `Luz patio` / `porton_auto` quedan igual.
Verificación: `bash $S/verificar.sh iedge 4 'cd services/bot && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-bot" && uv run --extra dev pytest -q'` → `207 passed`.
Commit: «Usa las cámaras entrada y trasera en los fixtures del bot».

**Paso 2 (C y D).** Archivo nuevo `services/bot/tests/test_v2_contrato.py`:

```python
"""Contrato v2: piso que vence solo (C), clip por event_id (D) y cámaras nuevas (E)."""

from __future__ import annotations

import json
from collections.abc import AsyncIterator
from typing import Any

import pytest
import respx

from sentinel_bot.alerts import AlertNotifier
from sentinel_bot.callbacks import encode_menu
from sentinel_bot.config import Settings
from sentinel_bot.contracts import AlertUpdate
from sentinel_bot.speech import OWNER_TTL_S
from tests.fakes import ALERT, ALERT_ID, EVENT_ID, FLOOR, STATE, Harness, harness, mock_state

NEW = "sentinel/alerts/new"
UPDATE = "sentinel/alerts/update"
RELEASE = "POST /api/audio/floor/release"
OTRA_ALERTA = "f" * 32
OTRO_EVENTO = "1763781999.000001-zzz999"
MP4 = b"\x00\x00\x00\x18ftypmp42clip"
JPEG = b"\xff\xd8\xff\xe0foto"
SPOKEN = {"utterance_id": "u1", "cached": False, "synth_ms": 1840, "duration_ms": 2100}


@pytest.fixture
async def h(settings: Settings) -> AsyncIterator[Harness]:
    async with harness(settings) as built:
        yield built


@pytest.fixture
def notifier(h: Harness) -> AlertNotifier:
    return AlertNotifier(h.app.bot, h.settings, h.services)


def raw(data: Any) -> bytes:
    return json.dumps(data).encode()


def mock_voz(h: Harness, speak_status: int = 202) -> tuple[respx.Route, respx.Route]:
    acquire = h.router.post("http://core:8080/api/audio/floor/acquire").respond(200, json=FLOOR)
    h.router.post("http://voice:8081/speak").respond(speak_status, json=SPOKEN)
    release = h.router.post("http://core:8080/api/audio/floor/release").respond(200, json=FLOOR)
    return acquire, release


def mock_clip(h: Harness, event_id: str = EVENT_ID) -> respx.Route:
    return h.router.get(f"http://frigate:5000/api/events/{event_id}/clip.mp4").respond(
        200, content=MP4, headers={"content-type": "video/mp4"}
    )


def update(alert_id: str = OTRA_ALERTA, **extra: Any) -> bytes:
    return raw({"alert_id": alert_id, "status": "open", "clip_ready": True, **extra})


# --- E: fixtures -------------------------------------------------------------------


def test_los_fixtures_usan_las_camaras_y_zonas_del_contrato_v2() -> None:
    assert [c["id"] for c in STATE["cameras"]] == ["entrada", "trasera"]
    assert ALERT["camera"] == "entrada" and FLOOR["camera"] == "entrada"
    assert ALERT["zones"] == ["porton", "antejardin"]


# --- C: el piso vence solo ---------------------------------------------------------


async def test_decir_no_llama_a_release_tras_speak(h: Harness) -> None:
    mock_state(h.router)
    acquire, release = mock_voz(h)
    await h.message("/decir entrada Ya voy saliendo")
    assert h.http_paths() == ["GET /api/state", "POST /api/audio/floor/acquire", "POST /speak"]
    assert release.call_count == 0 and RELEASE not in h.http_paths()
    assert h.json_of(acquire) == {"holder": "owner", "camera": "entrada", "ttl_s": 20}
    assert OWNER_TTL_S == 20
    (respuesta,) = h.tg.sent("sendMessage")
    assert "1840" in respuesta.params["text"]


async def test_frase_del_menu_no_llama_a_release_tras_speak(h: Harness) -> None:
    mock_state(h.router)
    acquire, release = mock_voz(h)
    await h.press(encode_menu("pc", "trasera"))
    await h.press(encode_menu("pp", "retirese"))
    assert h.http_paths()[-2:] == ["POST /api/audio/floor/acquire", "POST /speak"]
    assert release.call_count == 0 and RELEASE not in h.http_paths()
    assert h.json_of(acquire) == {"holder": "owner", "camera": "trasera", "ttl_s": 20}


@pytest.mark.parametrize("estado", [409, 500, 502])
async def test_si_speak_falla_tampoco_se_llama_a_release(h: Harness, estado: int) -> None:
    mock_state(h.router)
    _, release = mock_voz(h, speak_status=estado)
    await h.message("/decir entrada hola")
    assert h.http_paths()[-1] == "POST /speak"
    assert release.call_count == 0 and RELEASE not in h.http_paths()
    assert len(h.tg.sent("sendMessage")) == 1


# --- D: sentinel/alerts/update trae event_id y camera ------------------------------


def test_alert_update_acepta_event_id_y_camera_y_siguen_siendo_opcionales() -> None:
    completo = AlertUpdate.model_validate(
        {
            "alert_id": ALERT_ID,
            "status": "open",
            "clip_ready": True,
            "event_id": EVENT_ID,
            "camera": "entrada",
        }
    )
    assert (completo.event_id, completo.camera) == (EVENT_ID, "entrada")
    viejo = AlertUpdate.model_validate({"alert_id": ALERT_ID, "status": "open", "clip_ready": True})
    assert (viejo.event_id, viejo.camera) == (None, None)


async def test_clip_de_alerta_que_no_esta_en_memoria_sale_con_el_event_id_del_update(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_state(h.router)
    clip = mock_clip(h)
    await notifier.handle(UPDATE, update(event_id=EVENT_ID, camera="entrada"))
    assert clip.call_count == 1
    assert "authorization" not in clip.calls.last.request.headers
    videos = h.tg.sent("sendVideo")
    assert [c.chat_id for c in videos] == [1001, 1002]
    for call in videos:
        assert call.files["video"] == MP4
        assert "Entrada" in call.params["caption"]
        assert "reply_parameters" not in call.params
    assert h.tg.sent("sendPhoto") == []


async def test_clip_de_alerta_desconocida_no_se_repite_con_otro_update(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_state(h.router)
    clip = mock_clip(h)
    for _ in range(2):
        await notifier.handle(UPDATE, update(event_id=EVENT_ID, camera="entrada"))
    assert clip.call_count == 1
    assert len(h.tg.sent("sendVideo")) == 2


async def test_clip_de_alerta_desconocida_no_sale_con_la_casa_en_modo_home(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_state(h.router, mode="home")
    clip = mock_clip(h)
    await notifier.handle(UPDATE, update(event_id=EVENT_ID, camera="entrada"))
    assert clip.call_count == 0
    assert h.tg.calls == []


@pytest.mark.parametrize(
    "extra",
    [
        {},
        {"event_id": EVENT_ID},
        {"camera": "entrada"},
        {"event_id": "../../etc/passwd", "camera": "entrada"},
        {"event_id": EVENT_ID, "camera": "Entrada; rm -rf"},
    ],
)
async def test_update_desconocido_incompleto_o_fuera_de_contrato_no_baja_nada(
    h: Harness, notifier: AlertNotifier, extra: dict[str, str]
) -> None:
    mock_state(h.router)
    clip = mock_clip(h)
    await notifier.handle(UPDATE, update(**extra))
    assert clip.call_count == 0
    assert h.tg.calls == [] and h.router.calls.call_count == 0


async def test_alerta_en_memoria_usa_el_event_id_del_update_y_responde_a_la_alerta(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_state(h.router)
    h.router.get(f"http://frigate:5000/api/events/{EVENT_ID}/snapshot.jpg").respond(
        200, content=JPEG, headers={"content-type": "image/jpeg"}
    )
    viejo = mock_clip(h)
    nuevo = mock_clip(h, OTRO_EVENTO)
    await notifier.handle(NEW, raw(ALERT))
    alertas = {c.chat_id: c.result["message_id"] for c in h.tg.sent("sendPhoto")}
    await notifier.handle(UPDATE, update(ALERT_ID, event_id=OTRO_EVENTO, camera="entrada"))
    assert (viejo.call_count, nuevo.call_count) == (0, 1)
    videos = h.tg.sent("sendVideo")
    assert [c.chat_id for c in videos] == [1001, 1002]
    for call in videos:
        assert call.params["reply_parameters"]["message_id"] == alertas[call.chat_id]
        assert "person" in call.params["caption"]


async def test_alerta_en_memoria_sin_event_id_en_el_update_usa_la_memoria_de_respaldo(
    h: Harness, notifier: AlertNotifier
) -> None:
    mock_state(h.router)
    h.router.get(f"http://frigate:5000/api/events/{EVENT_ID}/snapshot.jpg").respond(
        200, content=JPEG, headers={"content-type": "image/jpeg"}
    )
    clip = mock_clip(h)
    await notifier.handle(NEW, raw(ALERT))
    await notifier.handle(UPDATE, update(ALERT_ID))
    await notifier.handle(UPDATE, update(ALERT_ID, event_id=EVENT_ID, camera="entrada"))
    assert clip.call_count == 1
    assert len(h.tg.sent("sendVideo")) == 2
```

Rojo: `bash $S/verificar.sh iedge 4 --rojo 'cd services/bot && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-bot" && uv run --extra dev pytest -q tests/test_v2_contrato.py'`
→ `9 failed, 8 passed` (los 8 que pasan fijan lo que ya se cumple: fixtures, descartes y respaldo).

Implementación (en `services/bot/src/sentinel_bot/`):

- `speech.py`: `OWNER_TTL_S = 20`; `owner_say` queda en `acquire_floor` + `voice.speak` y devuelve el
  resultado. Se eliminan el `try/finally`, la llamada a `release_floor`, el logger y el import de
  `UpstreamError`. El docstring explica que el piso vence solo (contrato v2, C).
- `contracts.py`, `AlertUpdate`: `event_id: EventId | None = None` y `camera: CameraId | None = None`.
- `ui.py`: función nueva junto a `alert_caption`:
  ```python
  def clip_caption(camera_id: str, state: State | None) -> str:
      """El pie del clip de una alerta que el bot ya no recuerda (p. ej. tras reiniciarse)."""
      camera = camera_id
      if state is not None:
          encontrada = state.camera(camera_id)
          if encontrada is not None:
              camera = encontrada.name
      return f"🎞️ Clip de la alerta\nCámara: {camera}"
  ```
- `alerts.py`: se quita `clip_requested` de `_Tracked`; `AlertNotifier.__init__` agrega
  `self._clips: OrderedDict[str, None] = OrderedDict()`; `_actualizada` queda así:
  ```python
  tracked = self._alerts.get(update.alert_id)
  if update.status == "dismissed":
      if tracked is not None:
          await self._quitar_teclado(tracked)
      return
  if not update.clip_ready or update.alert_id in self._clips:
      return
  # Contrato v2: el evento y la cámara vienen en el update; la memoria es el respaldo.
  if update.event_id is not None and update.camera is not None:
      event_id, camera = update.event_id, update.camera
  elif tracked is not None:
      event_id, camera = tracked.alert.event_id, tracked.alert.camera
  else:
      return
  self._clips[update.alert_id] = None
  while len(self._clips) > MAX_TRACKED_ALERTS:
      self._clips.popitem(last=False)
  await self._mandar_clip(event_id, camera, tracked)
  ```
  `_mandar_clip(self, event_id: str, camera: str, tracked: _Tracked | None)`: la espera de
  `tracked.done` solo corre si hay `tracked`; la consulta del modo (`home` no manda nada) y los avisos
  de error no cambian; baja `frigate.clip(event_id)`; con `tracked` el pie es `alert_caption(...)` y
  se responde a `tracked.message_ids`; sin `tracked` el pie es `clip_caption(camera, last_state)` y no
  se responde a ningún mensaje (`reply_to_message_id=None`).
  Seguridad: `event_id` y `camera` llegan validados por el modelo (regex del contrato) y
  `FrigateClient` vuelve a validar el id antes de armar la URL; el host de Frigate sale de `Settings`.

Ajustes a tests existentes, solo en `services/bot/tests/test_speech.py` (el contrato v2 quita el `release`
y fija el TTL en 20); `mock_voz` no cambia y sigue registrando la ruta de `release`:

- `SECUENCIA`: se quita `"POST /api/audio/floor/release"`.
- `test_decir_sigue_la_secuencia_acquire_speak_release` → se renombra a
  `test_decir_sigue_la_secuencia_acquire_speak_sin_release`; `"ttl_s": 30` → `"ttl_s": 20`; el
  `assert h.json_of(release) == ...` pasa a `assert release.call_count == 0`.
- `test_si_voice_falla_el_piso_se_suelta_igual` → `test_si_voice_falla_el_piso_tampoco_se_suelta`; el
  `assert h.json_of(release) == ...` pasa a `assert release.call_count == 0` (la secuencia y el aviso
  «ocupado» se siguen comprobando).
- `test_release_caido_no_tapa_el_exito`: se agrega `assert release.call_count == 0` después del mensaje.
- `test_frases_con_varias_camaras_pide_camara_y_luego_frase`: `"ttl_s": 30` → `"ttl_s": 20`; el
  `assert h.json_of(release) == ...` pasa a `assert release.call_count == 0`; `h.http_paths()[-3:]` →
  `h.http_paths()[-2:]`.

`test_clients.py` no se toca: `CoreClient.acquire_floor` conserva su defecto de 30 y `release_floor` sigue
existiendo.

Verde: `bash $S/verificar.sh iedge 4 'cd services/bot && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-bot" && uv lock --check && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
→ `224 passed`, `All checks passed!`, `Success: no issues found`.

Criterios de aceptación: ni `/decir` ni las frases llaman a `/api/audio/floor/release`, tampoco si
`/speak` falla; un `alerts/update` con `clip_ready` de una alerta que no está en memoria manda el clip
del `event_id` recibido, una sola vez y nunca en modo `home`; sin `event_id` se usa la memoria.
Commit: «Deja vencer el piso tras /speak y manda el clip con el event_id del update».

## Verificación final

Desde la raíz del worktree, todo con `verificar.sh iedge final`:

- `bash $S/verificar.sh iedge final 'cd services/voice && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-voice" && uv lock --check && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'` → `178 passed`.
- `bash $S/verificar.sh iedge final 'cd services/agent && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-agent" && uv lock --check && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src'` → `182 passed`.
- `bash $S/verificar.sh iedge final 'cd services/bot && export UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-iedge-bot" && uv lock --check && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'` → `224 passed`.
- `bash $S/verificar.sh iedge final 'red-team-fuzzer .'` → `0 ALTO`; salida 0.
- `bash $S/verificar.sh iedge final 'universal-pattern-detector --with-semgrep .'` → salida 0.
- `bash $S/verificar.sh iedge final 'test -z "$(git status --porcelain -- services | grep -v _cache/)" && ! find services -name .venv -prune -print | grep -q .'`
  → salida 0 (nada sin commitear, salvo las cachés de pytest/ruff/mypy, y ningún `.venv` en el worktree).

## Reglas para el constructor (valen en las cuatro tareas)

- TDD: test del plan copiado tal cual → rojo registrado → implementación mínima → verde registrado →
  commit local `git commit --only -- <rutas>`, mensaje en español, sin ninguna atribución a IA. Sin `push`.
- Los archivos `tests/test_v2_*.py` no se editan después de copiarlos. De los tests existentes solo se
  toca lo que cada tarea lista, y nada se borra ni se debilita.
- Solo se toca `services/voice/`, `services/agent/`, `services/bot/` y `.superpowers/minimax/iedge/`.
  No se toca `pyproject.toml`, `uv.lock`, `Dockerfile`, `.env.example`, `docs/`, `deploy/`, `config/`,
  `services/core/`, `web/` ni los scripts de la skill.
- Sin red ni modelos en los tests. Nada de claves, cuerpos, transcripciones ni PII en logs.
- Los comandos fijan `UV_PROJECT_ENVIRONMENT` fuera del repo: no debe quedar ningún `.venv` en el worktree.

## Fuera de alcance

- `services/core/` (suelta el piso al recibir `ended`, `OWNER_TTS_FLOOR_TTL_S`, `handback`, agrega
  `event_id` y `camera` al update), `deploy/`, `config/` (ACL de Mosquitto para `sentinel/agent/status`),
  `web/` y `docs/`: otros carriles. Puntos A, B y F del contrato v2.
- Sesión MQTT persistente (`clean_session=False`) y reintento de publicaciones: el contrato solo pide QoS 1.
- Quitar `CoreClient.release_floor`, cambiar su TTL por defecto o agregar `duration_ms` al `SpeakResult`
  del bot (no lo usa).
- Renombrar cámaras en `config/*.example` o en los docs.
- Dependencias nuevas, cambios de `pyproject.toml`, `uv.lock` o imágenes Docker; `push`, PR y despliegue.

PLAN_LISTO
