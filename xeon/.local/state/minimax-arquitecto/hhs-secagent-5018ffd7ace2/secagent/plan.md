# Plan secagent: no escuchar sin avisar, el fin de sesión llega y el LLM no sale del equipo

## Diagnóstico

Auditoría de seguridad post-release 0.1.0 (develop `f04581c`), `services/agent`:

- `src/sentinel_agent/session.py:94-102` (`_run`) llama `await self._say(ANNOUNCEMENT, None)` y
  `session.py:174-183` (`_say`) se traga cualquier `VoiceError` que no sea el 409 (`FloorLostError`). Si voice
  responde 5xx/429 o está caído, el aviso «Asistente automático» nunca suena, pero igual se abre la captura RTSP
  (hasta `agent_max_session_s`) y se transcribe y publica al visitante. Es tratamiento de voz de un tercero sin
  informarle (Ley 21.719, transparencia). El test `tests/test_session.py:199-215`
  (`test_un_fallo_de_voice_distinto_de_409_no_termina_la_sesion`) fija hoy ese comportamiento para el anuncio.
- `src/sentinel_agent/mqtt.py:55-59` (`AiomqttBus.publish`): sin cliente conectado descarta el mensaje. El
  `state:"ended"` de `sentinel/agent/status` (contrato `docs/contracts/contratos.md:144`) se pierde si la sesión
  termina durante una reconexión, y core no suelta el piso `bot` hasta su TTL.
- `src/sentinel_agent/config.py:44,54-61`: `llm_base_url` acepta cualquier `http(s)://` público. César fijó
  (22-nov) que el agente usa solo reglas fijas; si alguien configura un proveedor externo, las transcripciones
  salen del equipo sin seudonimizar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una condición de corte, un búfer de un elemento por tema y una
  validación de configuración.

## Tarea 1: si el aviso no suena, la sesión termina sin abrir la cámara

Archivos: `src/sentinel_agent/session.py`, `tests/test_session.py`.

Cambio: el anuncio inicial no usa el camino tolerante de `_say`. Cualquier `VoiceError` en el anuncio termina la
sesión antes de `self._capture.start()`: el 409 sigue dando `floor_lost` (test existente de la línea 143 sin
cambios); cualquier otro `VoiceError` termina con motivo interno `"error"` (que se publica como `"error"` según el
contrato). Las respuestas posteriores al anuncio conservan el comportamiento tolerante actual.

Reemplazar **solo** el test `test_un_fallo_de_voice_distinto_de_409_no_termina_la_sesion` por estos dos:

```python
@respx.mock
async def test_si_el_anuncio_falla_no_se_abre_la_camara_ni_se_transcribe(tmp_path: Path) -> None:
    route = respx.post(VOICE_URL).mock(return_value=httpx.Response(503))
    async with httpx.AsyncClient() as client:
        h = _Harness(tmp_path, client)
        h.session.start()
        await wait_until(lambda: h.ended == ["error"])
        await asyncio.sleep(0.2)
    assert route.call_count == 1
    assert spawns(tmp_path) == []
    assert h.bus.turns() == []
    assert h.stt.calls == 0
    assert h.session.end_reason == "error"


@respx.mock
async def test_un_fallo_de_voice_en_una_respuesta_no_termina_la_sesion(tmp_path: Path) -> None:
    def flaky(_request: httpx.Request) -> httpx.Response:
        return httpx.Response(500) if route.call_count == 2 else ACCEPTED

    route = respx.post(VOICE_URL).mock(side_effect=flaky)
    async with httpx.AsyncClient() as client:
        h = _Harness(tmp_path, client)
        h.session.start()
        await wait_until(lambda: route.call_count >= 3)
        assert h.ended == []
        await h.session.stop("test")
    turns = h.bus.turns()
    assert turns[0]["speaker"] == "bot"
    assert turns[0]["text"] == ANNOUNCEMENT
```

Verificación:
- Rojo: `bash $S/verificar.sh secagent 1 --rojo 'cd services/agent && uv run --extra dev pytest -q tests/test_session.py'`
- Verde: `bash $S/verificar.sh secagent 1 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

(Si el proyecto no usa `--extra dev`, usar el mismo comando que `.github/workflows/ci.yml` corre para `agent`.)

## Tarea 2: el último estado se republica al reconectar

Archivos: `src/sentinel_agent/mqtt.py`, `tests/test_mqtt.py` (agregar al final).

Contrato:
- `AiomqttBus` guarda `self._pendiente: dict[str, bytes]`. Si `publish` no tiene cliente, o el `client.publish`
  lanza `aiomqtt.MqttError`, y el tema es `TOPIC_STATUS`, guarda `self._pendiente[TOPIC_STATUS] = payload`
  (solo el último; se sobrescribe). Otros temas (transcripciones) se siguen descartando con el log actual.
- En `events()`, justo después de suscribirse y fijar `self._client`, publica cada pendiente con el mismo QoS y
  timeout y lo borra del dict si salió bien.
- Una publicación exitosa de `TOPIC_STATUS` borra el pendiente de ese tema.

Test (usar `RecordingMqttClient` de `tests/support.py`; adaptar cómo se inyecta la fábrica del cliente al
patrón de `tests/test_mqtt.py`, agregando un parámetro `client_factory` al constructor de `AiomqttBus` si no
existe, con `aiomqtt.Client` por defecto):

```python
async def test_status_publicado_sin_conexion_sale_al_reconectar(tmp_path: Path) -> None:
    bus = make_bus_con_cliente_grabador(tmp_path)          # helper local del test
    await bus.publish(TOPIC_STATUS, b'{"state":"ended"}')    # sin conexión: queda pendiente
    await bus.publish(TOPIC_TRANSCRIPT, b'{"x":1}')          # éste se descarta
    eventos = bus.events()
    tarea = asyncio.create_task(anext(eventos))
    await wait_until(lambda: cliente_grabador_publico(bus))
    tarea.cancel()
    with contextlib.suppress(asyncio.CancelledError, StopAsyncIteration):
        await tarea
    publicados = publicaciones(bus)                         # [(tema, payload), ...]
    assert (TOPIC_STATUS, b'{"state":"ended"}') in publicados
    assert all(t != TOPIC_TRANSCRIPT for t, _ in publicados)
```

Los tres helpers (`make_bus_con_cliente_grabador`, `cliente_grabador_publico`, `publicaciones`) los escribe el
constructor en el mismo archivo de test sobre `RecordingMqttClient`; las tres aserciones son obligatorias.

Verificación:
- Rojo: `bash $S/verificar.sh secagent 2 --rojo 'cd services/agent && uv run --extra dev pytest -q tests/test_mqtt.py'`
- Verde: `bash $S/verificar.sh secagent 2 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Tarea 3: el LLM opcional solo puede apuntar a la red interna

Archivos: `src/sentinel_agent/config.py`, `.env.example` (comentario de `LLM_BASE_URL`), `tests/test_config.py`.

Contrato: `llm_base_url`, si no es vacío, exige que el host sea:
- un nombre sin punto (servicio de la red docker, p. ej. `aegis-llm`), o terminado en `.internal`, o
- una IP literal privada/loopback (`ipaddress.ip_address(host).is_private` o `.is_loopback`).
En otro caso: `ValueError("LLM_BASE_URL debe ser un host interno: las transcripciones no salen del equipo")`.
Sin bandera para saltarlo (si César quiere un proveedor externo, será una decisión nueva con seudonimización).

Test:

```python
@pytest.mark.parametrize("url", ["https://api.externo.example", "http://8.8.8.8:8080", "https://llm.ejemplo.com/v1"])
def test_llm_externo_se_rechaza(url: str, tmp_path: Path) -> None:
    with pytest.raises(ValidationError, match="host interno"):
        make_settings(tmp_path, llm_base_url=url)

@pytest.mark.parametrize("url", ["http://aegis-llm:8000", "http://10.213.87.50:8000", "http://llm.internal", "http://127.0.0.1:11434"])
def test_llm_interno_se_acepta(url: str, tmp_path: Path) -> None:
    assert make_settings(tmp_path, llm_base_url=url).llm_base_url == url
```

Verificación:
- Rojo: `bash $S/verificar.sh secagent 3 --rojo 'cd services/agent && uv run --extra dev pytest -q tests/test_config.py'`
- Verde: `bash $S/verificar.sh secagent 3 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Verificación final

- `bash $S/verificar.sh secagent final 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev mypy'`
- `bash $S/verificar.sh secagent final 'red-team-fuzzer .'`
- `bash $S/verificar.sh secagent final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Rechazar `start` con el piso desconocido: el tema del piso no es retenido (contrato), y bloquearía arranques
  legítimos tras reconectar.
- core, voice, bot, web, deploy; retención de transcripciones en core.

PLAN_LISTO
