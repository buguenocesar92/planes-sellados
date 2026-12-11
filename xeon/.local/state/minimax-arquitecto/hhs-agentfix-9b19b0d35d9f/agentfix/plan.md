# Plan agentfix: una sesión del agente siempre se cierra entera

## Diagnóstico

Auditoría del 23-nov (18:30) sobre develop `feffa42`; los dos primeros puntos se reprodujeron con un test temporal.

- `services/agent/src/sentinel_agent/session.py:99-130` (`Session._run`): si `_pump` (`:148-153`) muere con una
  excepción (p. ej. el VAD Silero/onnx lanza `RuntimeError` en `Segmenter.feed`), `_converse` (`:160`) queda
  esperando en `self._queue.get()` para siempre (nadie ofrece `None`) hasta que vence `agent_max_session_s`
  (180 s). En el `finally`, `await pump` relanza esa excepción porque el `suppress` solo cubre `CancelledError`:
  se saltan `self._capture.aclose()`, `_publish_ended()` y `self._on_end(...)`. Resultado: ffmpeg queda vivo con el
  RTSP abierto, core nunca recibe `ended` y el piso `bot` queda tomado; la sesión muerta queda registrada y un
  `start` con la misma generación se ignora.
- `services/agent/src/sentinel_agent/mqtt.py:40,92-99` (`AiomqttBus._pender`): el estado pendiente se guarda con
  clave **tema** (`self._pendiente[topic] = payload`). Ante un corte del broker, todas las sesiones terminan a la
  vez; con dos cámaras activas solo sobrevive el último `ended` y core no suelta el piso de la otra.
- `services/agent/src/sentinel_agent/capture.py:78-86` (`FfmpegCapture.frames`): `readexactly` no tiene plazo y
  el argv de ffmpeg (`:33-53`) no lleva timeout de lectura. Si go2rtc deja de mandar audio sin cerrar la conexión,
  la sesión espera hasta los 180 s con el piso tomado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres arreglos de manejo de errores y plazos dentro de clases
  que ya existen.

## Tarea 1: si la captura o el VAD fallan, la sesión termina al tiro y limpia todo

Archivos: `services/agent/src/sentinel_agent/session.py`, `services/agent/tests/test_session.py` (o un archivo
nuevo `tests/test_agentfix.py` que reutilice `_Harness`, `ACCEPTED` y `VOICE_URL` de `test_session.py`).

Contrato:
- `_pump` atrapa `Exception` (no `BaseException`): registra `log.error("captura_error camara=%s tipo=%s", ...)`
  (solo el tipo, nunca el mensaje), guarda que hubo error y ofrece `None` a la cola, así `_converse` termina.
- `_run`: si la conversación terminó porque la bomba falló, el motivo es `"error"` (no `"capture_ended"`).
- En el `finally`, esperar a `pump` no puede relanzar nada: `suppress(asyncio.CancelledError, Exception)`. Con eso
  `aclose()`, `_publish_ended()` y `on_end` corren siempre.

Tests (aserciones obligatorias):

```python
class BoomVad:
    def process(self, frame: bytes) -> bool:
        raise RuntimeError("onnx")


@respx.mock
async def test_vad_que_falla_cierra_la_sesion_al_tiro(tmp_path: Path) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    async with httpx.AsyncClient() as client:
        h = _Harness(tmp_path, client, agent_max_session_s=30.0)
        h.session._segmenter._vad = BoomVad()  # o inyectar BoomVad por el constructor de _Harness
        h.session.start()
        await wait_until(lambda: bool(h.ended), timeout=5.0)  # mucho antes de los 30 s
        assert h.ended == ["error"]
        assert h.ffmpeg_dead()
        estados = [json.loads(p) for t, p in h.bus.published if t == TOPIC_STATUS]
        assert estados[-1]["state"] == "ended" and estados[-1]["reason"] == "error"
```

(Adaptar el nombre del atributo que guarda las publicaciones en `InMemoryBus` y la firma real de `process` en
`ScriptedVad`; si `_Harness` no permite inyectar el VAD, agregar un parámetro `vad=` sin cambiar los tests que ya
existen.)

Verificación:
- Rojo: `bash $S/verificar.sh agentfix 1 --rojo 'cd services/agent && uv run --extra dev pytest -q tests -k "vad_que_falla"'`
- Verde: `bash $S/verificar.sh agentfix 1 'cd services/agent && uv run --extra dev pytest -q'`

## Tarea 2: un `ended` pendiente por cámara

Archivos: `services/agent/src/sentinel_agent/mqtt.py`, `services/agent/tests/test_mqtt.py`.

Contrato:
- `_pendiente` pasa a tener como clave la **cámara** del payload de estado (`json.loads(payload)["camera"]`); si el
  payload no se puede leer o no trae `camera` str, la clave es el tema (comportamiento de hoy).
- Un publish exitoso de un estado borra solo la clave de **esa** cámara.
- `_publicar_pendientes` republica todos, cada uno con su tema `TOPIC_STATUS`.
- Siguen sin reintentarse las transcripciones.

Tests (aserciones obligatorias; usar `make_bus_con_cliente_grabador`, `publicaciones` y el patrón de
`test_status_publicado_sin_conexion_sale_al_reconectar`):

```python
async def test_dos_camaras_sin_conexion_guardan_dos_ended(tmp_path: Path) -> None:
    bus = AiomqttBus(make_settings(tmp_path))
    await bus.publish(TOPIC_STATUS, b'{"camera":"entrada","state":"ended"}')
    await bus.publish(TOPIC_STATUS, b'{"camera":"trasera","state":"ended"}')
    await bus.publish(TOPIC_STATUS, b'{"camera":"entrada","state":"ended","generation":9}')
    assert len(bus._pendiente) == 2  # el último de cada cámara


async def test_al_reconectar_salen_los_ended_de_cada_camara(tmp_path: Path) -> None:
    # sin conexión publicar ended de entrada y de trasera; conectar con el cliente grabador
    # y esperar que publicaciones(bus) tenga dos TOPIC_STATUS, uno por cámara
    ...
```

Verificación:
- Rojo: `bash $S/verificar.sh agentfix 2 --rojo 'cd services/agent && uv run --extra dev pytest -q tests/test_mqtt.py'`
- Verde: `bash $S/verificar.sh agentfix 2 'cd services/agent && uv run --extra dev pytest -q'`

## Tarea 3: una cámara muda termina la sesión

Archivos: `services/agent/src/sentinel_agent/config.py`, `capture.py`, `session.py` (pasa el plazo al construir
`FfmpegCapture`), `services/agent/.env.example`, tests.

Contrato:
- `Settings.agent_capture_read_timeout_s: float = Field(default=5.0, gt=0, le=60)` (variable de entorno con el
  prefijo que ya usa el archivo; agregarla al `.env.example`).
- `FfmpegCapture(..., read_timeout_s: float = 5.0)` (keyword); `frames()` envuelve cada `readexactly` en
  `asyncio.timeout(read_timeout_s)` y, si vence, registra `log.warning("captura_muda camara=%s", ...)` y termina
  el iterador como fin de stream. La sesión termina con motivo `"capture_ended"`, ffmpeg cerrado y `ended`
  publicado.
- No se agregan opciones de timeout al argv de ffmpeg (dependen de la versión de ffmpeg).

Tests:

```python
@respx.mock
async def test_camara_muda_termina_la_sesion(tmp_path: Path) -> None:
    respx.post(VOICE_URL).mock(return_value=ACCEPTED)
    async with httpx.AsyncClient() as client:
        ffmpeg = make_fake_ffmpeg(tmp_path, frames=5, hang=True)  # emite 5 tramas y se queda mudo
        h = _Harness(tmp_path, client, ffmpeg_bin=ffmpeg, agent_max_session_s=30.0,
                     agent_capture_read_timeout_s=0.5)
        h.session.start()
        await wait_until(lambda: bool(h.ended), timeout=5.0)
        assert h.ended == ["capture_ended"]
        assert h.ffmpeg_dead()


def test_plazo_de_lectura_tiene_limites(tmp_path: Path) -> None:
    with pytest.raises(ValidationError):
        make_settings(tmp_path, agent_capture_read_timeout_s=0)
    with pytest.raises(ValidationError):
        make_settings(tmp_path, agent_capture_read_timeout_s=61)
```

Verificación:
- Rojo: `bash $S/verificar.sh agentfix 3 --rojo 'cd services/agent && uv run --extra dev pytest -q tests -k "muda or plazo_de_lectura"'`
- Verde: `bash $S/verificar.sh agentfix 3 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src'`

## Verificación final

- `bash $S/verificar.sh agentfix final 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src'`
- `bash $S/verificar.sh agentfix final 'red-team-fuzzer .'`
- `bash $S/verificar.sh agentfix final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Hilos de Whisper que siguen corriendo tras cancelar una sesión (`asyncio.to_thread` no se cancela).
- voice, core, bot, deploy, web.
- Contrato MQTT de `agent/status` (no cambia).

PLAN_LISTO
