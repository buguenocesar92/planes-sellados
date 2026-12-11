# Plan transcripcion: lo que dice un visitante no queda en el disco del broker

## Diagnóstico

Auditoría del 23-nov (18:30), revisada sobre develop `6833826`:

- `services/agent/src/sentinel_agent/mqtt.py:26,92`: el agente publica todo con `PUBLISH_QOS = 1`, también
  `sentinel/agent/transcript` (`session.py:228`). El bot se suscribe con QoS 1 y sesión persistente
  (`services/bot/src/sentinel_bot/mqtt.py:96`, `clean_session=False` desde secbot).
- `config/mosquitto/mosquitto.conf:8-10`: `persistence true` con `autosave_interval 300`. Con el bot desconectado,
  Mosquitto encola los mensajes QoS 1 de su sesión y los guarda en `mosquitto.db` (volumen `mosquitto_data`). Las
  transcripciones son lo que dijo un tercero en la puerta: el diseño
  (`docs/superpowers/specs/2026-11-22-home-sentinel-design.md`, «Seguridad y legal») dice que no se guardan en disco
  salvo en Telegram (Ley 21.719, minimización).
- `docs/contracts/contratos.md:202-203` (sección D) fija QoS 1 para `sentinel/agent/transcript`, y
  `services/agent/tests/test_v2_eco_qos.py:149` (`test_mqtt_publica_la_transcripcion_con_qos_1`) lo prueba.

Decisión del arquitecto (a informar a César): la transcripción pasa a QoS 0. Si el bot está caído en ese momento, la
línea no le llega (el agente ya trata una transcripción perdida como perdida, `mqtt.py`, docstring de `_pender`), a
cambio de que nunca quede encolada en el disco del broker. La persistencia de Mosquitto se mantiene para lo demás
(estado retenido, sesiones de alertas y control).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un QoS por tema y una directiva del broker.

## Tarea 1: la transcripción sale con QoS 0 y el broker no encola QoS 0

Archivos: `services/agent/src/sentinel_agent/mqtt.py`, `services/agent/tests/test_v2_eco_qos.py`,
`config/mosquitto/mosquitto.conf`, `deploy/tests/test_mosquitto.py`, `docs/contracts/contratos.md` (sección D y la
fila de `sentinel/agent/transcript` de la tabla de temas: QoS 0 y por qué).

Contrato:
- `mqtt.py`: `TRANSCRIPT_QOS: Final = 0`. `AiomqttBus.publish` usa QoS 0 para `TOPIC_TRANSCRIPT` y `PUBLISH_QOS`
  (1) para todo lo demás. Nada más cambia en el agente.
- El bot **no** cambia (su suscripción en QoS 1 queda; el QoS efectivo es el menor).
- `mosquitto.conf`: agrega `queue_qos0_messages false` (es el valor por defecto de Mosquitto 2.0; queda escrito para
  que nadie lo active sin ver el test), con un comentario de por qué.
- `contratos.md`: QoS 1 para `alerts/new`, `alerts/update`, `agent/control`, `agent/status`; QoS 0 para
  `agent/transcript`, con la razón en una línea.

Tests (aserciones obligatorias):

```python
# services/agent/tests/test_v2_eco_qos.py: reemplaza test_mqtt_publica_la_transcripcion_con_qos_1
async def test_mqtt_publica_la_transcripcion_con_qos_0_y_el_estado_con_qos_1(...) -> None:
    # con el cliente grabador que ya usa el archivo: publicar un TOPIC_TRANSCRIPT y un TOPIC_STATUS
    # assert qos del transcript == 0 y del status == 1; ninguno retenido


# deploy/tests/test_mosquitto.py
def test_conf_no_encola_qos0_para_clientes_desconectados() -> None:
    directives = {d[0]: d[1:] for d in conf_directives() if d[0] != "log_type"}
    assert directives["queue_qos0_messages"] == ["false"]
```

Verificación:
- Rojo: `bash $S/verificar.sh transcripcion 1 --rojo 'cd services/agent && uv run --extra dev pytest -q tests/test_v2_eco_qos.py && cd ../../deploy && uv run --extra dev pytest -q tests/test_mosquitto.py'`
- Verde: `bash $S/verificar.sh transcripcion 1 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src && cd ../../deploy && uv run --extra dev pytest -q'`

## Verificación final

- `bash $S/verificar.sh transcripcion final 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev mypy src && cd ../bot && uv run --extra dev pytest -q && cd ../../deploy && uv run --extra dev pytest -q'`
- `bash $S/verificar.sh transcripcion final 'red-team-fuzzer .'`
- `bash $S/verificar.sh transcripcion final 'universal-pattern-detector --with-semgrep .'`

Commits con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Desactivar la persistencia de Mosquitto.
- QoS de los demás temas, el bot, core, voice, web.
- Borrar un `mosquitto.db` ya existente en un despliegue (no hay despliegue todavía).

PLAN_LISTO
