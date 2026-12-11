# Plan secbot: el bot no pierde alertas y solo acepta chats privados

## Diagnóstico

Auditoría de seguridad post-release 0.1.0 (develop `f04581c`), servicio `services/bot`:

- `src/sentinel_bot/mqtt.py:84-90`: `client_factory(...)` no pasa `clean_session`. Con aiomqtt 2.5.1 y MQTT 3.1.1
  eso es sesión limpia: con `identifier=CLIENT_ID` fijo, el broker (`persistence true`, `max_queued_messages`)
  igual descarta lo publicado con QoS 1 mientras el bot está desconectado (reinicio, `reconnect_delay_s`).
  Las alertas de ese hueco no llegan nunca.
- `src/sentinel_bot/alerts.py:138-158` (`_mandar_alerta`): atrapa `TelegramError` (incluye `NetworkError`,
  `TimedOut`, `RetryAfter`), registra un aviso sin `alert_id` y devuelve `None`; sin reintento. Y
  `alerts.py:100-104` (`_nueva`) registra el `alert_id` en `self._alerts` antes de enviar, así que una
  reentrega del broker se ignora en `alerts.py:100-101`. Un corte de red de segundos pierde la alerta en silencio.
- `src/sentinel_bot/config.py:40-53`: `telegram_allowed_chat_ids` acepta enteros negativos (grupos y
  supergrupos). `.env.example` dice «ids de chats PRIVADOS». El guardia autoriza por chat: en un grupo,
  cualquier miembro controlaría la casa.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son un argumento de conexión, un bucle de reintento acotado
  y una validación. Un Decorator/Retry genérico sería más código que el bucle de tres intentos.

## Tarea 1: sesión MQTT persistente

Archivos: `src/sentinel_bot/mqtt.py`, `tests/test_runtime.py` (o el archivo de tests de mqtt existente que ya use
`client_factory`; agregar al final, sin tocar otros tests).

Cambio: en la llamada a `client_factory(...)` agregar `clean_session=False`. `identifier=CLIENT_ID` se mantiene.

Test (adaptar sólo el nombre de los fixtures/fakes existentes; las aserciones son obligatorias):

```python
async def test_mqtt_pide_sesion_persistente_para_no_perder_alertas(settings: Settings) -> None:
    capturado: dict[str, object] = {}

    class Cliente:
        def __init__(self, **kwargs: object) -> None:
            capturado.update(kwargs)
        async def __aenter__(self) -> "Cliente":
            raise aiomqtt.MqttError("corte")  # basta con haber construido el cliente
        async def __aexit__(self, *_: object) -> None:
            return None

    fuente = mqtt_source(settings, Health(), client_factory=Cliente, reconnect_delay_s=0)
    tarea = asyncio.create_task(anext(fuente))
    await asyncio.sleep(0.05)
    tarea.cancel()
    with contextlib.suppress(asyncio.CancelledError, StopAsyncIteration):
        await tarea
    assert capturado["clean_session"] is False
    assert capturado["identifier"] == CLIENT_ID
```

Verificación:
- Rojo: `bash $S/verificar.sh secbot 1 --rojo 'cd services/bot && uv run --extra dev pytest -q -k sesion_persistente'`
- Verde: `bash $S/verificar.sh secbot 1 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Tarea 2: reintento acotado y la alerta no se pierde

Archivos: `src/sentinel_bot/alerts.py`, `tests/fakes.py`, `tests/test_alerts.py` (agregar al final).

Contrato:
- `_mandar_alerta` reintenta **solo** errores transitorios: `telegram.error.NetworkError` (incluye `TimedOut`) y
  `telegram.error.RetryAfter`. `BadRequest`/`Forbidden` no se reintentan (el respaldo foto→texto actual sigue igual).
- Máximo 3 intentos por chat; espera entre intentos `0.5 s` y `1.0 s`; con `RetryAfter` espera
  `min(retry_after, 5.0)` segundos. La espera va por un atributo inyectable `self._sleep = asyncio.sleep` para
  que los tests no esperen de verdad.
- Si **ningún** chat recibió la alerta, `_nueva` la quita de `self._alerts` (para que la reentrega del broker,
  QoS 1 con la Tarea 1, la vuelva a intentar) y registra `_LOG.error("alerta %s sin entregar", alert_id)`.
- Todo aviso de fallo de envío incluye el `alert_id` (nunca el caption ni datos del evento).

`tests/fakes.py`: agregar a `FakeTelegram` el método
`fail_times(method: str, times: int, status: int = 502, description: str = "Bad Gateway", retry_after: int | None = None)`
que hace fallar las próximas `times` llamadas a `method` y luego responde normal. Con `retry_after`, la respuesta
de error es `{"ok": false, "error_code": 429, "description": "Too Many Requests", "parameters": {"retry_after": N}}`.
`fail()` sigue igual (fallo permanente 400).

Tests (aserciones obligatorias; `notifier._sleep` se reemplaza por un fake que registra las esperas):

```python
async def test_fallo_transitorio_de_telegram_se_reintenta(h: Harness, notifier: AlertNotifier) -> None:
    esperas: list[float] = []
    async def dormir(s: float) -> None:
        esperas.append(s)
    notifier._sleep = dormir
    mock_snapshot(h)
    h.tg.fail_times("sendPhoto", 1, status=502)
    await notifier.handle(NEW, raw(ALERT))
    entregadas = [c for c in h.tg.sent("sendPhoto") if c.result]
    assert sorted(c.chat_id for c in entregadas) == [1001, 1002]
    assert esperas and esperas[0] == 0.5

async def test_retry_after_respeta_el_plazo_con_tope(h: Harness, notifier: AlertNotifier) -> None:
    esperas: list[float] = []
    async def dormir(s: float) -> None:
        esperas.append(s)
    notifier._sleep = dormir
    mock_snapshot(h)
    h.tg.fail_times("sendPhoto", 1, retry_after=30)
    await notifier.handle(NEW, raw(ALERT))
    assert 5.0 in esperas
    assert len([c for c in h.tg.sent("sendPhoto") if c.result]) == 2

async def test_alerta_sin_entregar_se_reintenta_en_la_reentrega(
    h: Harness, notifier: AlertNotifier, caplog: pytest.LogCaptureFixture
) -> None:
    async def dormir(_s: float) -> None:
        return None
    notifier._sleep = dormir
    h.tg.fail_times("sendMessage", 6, status=502)   # 3 intentos x 2 chats
    alerta = {**ALERT, "has_snapshot": False}
    await notifier.handle(NEW, raw(alerta))
    assert [c for c in h.tg.sent("sendMessage") if c.result] == []
    assert any(alerta["alert_id"] in r.getMessage() for r in caplog.records)
    await notifier.handle(NEW, raw(alerta))          # reentrega del broker
    assert len([c for c in h.tg.sent("sendMessage") if c.result]) == 2

async def test_bad_request_no_se_reintenta(h: Harness, notifier: AlertNotifier) -> None:
    async def dormir(_s: float) -> None:
        raise AssertionError("no debe esperar")
    notifier._sleep = dormir
    h.tg.fail("sendMessage")
    await notifier.handle(NEW, raw({**ALERT, "has_snapshot": False}))
    assert len(h.tg.sent("sendMessage")) == 2      # un intento por chat
```

(`c.result` es `None` en una llamada que falló; si el fake no lo deja así, ajustarlo en `fakes.py`.)
Si `ALERT` no tiene `has_snapshot` o `alert_id` con esos nombres, usar los campos reales del contrato.

Verificación:
- Rojo: `bash $S/verificar.sh secbot 2 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_alerts.py'`
- Verde: `bash $S/verificar.sh secbot 2 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

Criterio: la suite completa del bot sigue verde (224 tests previos), incluida `test_alerta_repetida_se_manda_una_sola_vez`.

## Tarea 3: solo chats privados

Archivos: `src/sentinel_bot/config.py`, `.env.example` (sólo el comentario si hace falta), `tests/test_config.py`.

Cambio: el validador `_chat_ids_not_empty` (o uno nuevo) rechaza cualquier id `<= 0` con
`ValueError("TELEGRAM_ALLOWED_CHAT_IDS solo admite chats privados (ids positivos)")`.

Test:

```python
@pytest.mark.parametrize("valor", ["-1001234", "1001,-42", "0"])
def test_ids_de_grupo_se_rechazan(valor: str, monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("TELEGRAM_ALLOWED_CHAT_IDS", valor)
    with pytest.raises(ValidationError, match="chats privados"):
        Settings()
```

(adaptar la construcción de `Settings` al patrón de `tests/test_config.py`).

Verificación:
- Rojo: `bash $S/verificar.sh secbot 3 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_config.py'`
- Verde: `bash $S/verificar.sh secbot 3 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Verificación final

- `bash $S/verificar.sh secbot final 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev mypy'`
- `bash $S/verificar.sh secbot final 'red-team-fuzzer .'`
- `bash $S/verificar.sh secbot final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Registrar en core el `user_id` de quien actuó (requiere cambio de contrato).
- core, voice, agent, web, deploy.
- La latencia objetivo < 3 s se conserva en el caso sin fallos: no se agrega ninguna espera al camino feliz.

PLAN_LISTO
