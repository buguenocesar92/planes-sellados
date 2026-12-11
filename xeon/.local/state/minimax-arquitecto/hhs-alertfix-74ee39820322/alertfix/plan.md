# Plan alertfix: una alerta real no se pierde porque Telegram o el broker fallen unos segundos

## Diagnóstico

Auditoría del 23-nov (18:30) sobre develop `feffa42`:

- `services/bot/src/sentinel_bot/alerts.py:123-141` (`AlertNotifier._nueva`): si ningún chat recibió la alerta
  (tres intentos con esperas de 0,5 s y 1 s en `_mandar_alerta`), la saca de `_alerts` y confía en que el broker la
  reentregue. **Eso no pasa**: aiomqtt 2.5.1 no tiene `manual_ack` y paho manda el PUBACK al recibir el mensaje,
  antes de que el bot lo procese. Un corte de Telegram de unos 2 s pierde la alerta; solo queda un `log.error`.
  `services/bot/tests/test_alerts.py:576-590` (`test_alerta_sin_entregar_se_reintenta_en_la_reentrega`) simula una
  reentrega que el broker no hace.
- `services/core/src/sentinel_core/alerts.py:98-121,183-187` (`_evaluar`, `_publicar`): primero inserta la alerta
  en SQLite y después publica `sentinel/alerts/new`; si el bus lanza `BusUnavailable` queda solo un warning. Los
  `update` siguientes del mismo evento se descartan (`_califica`: ya hay alerta del evento, y cooldown), y nada la
  republica: si Mosquitto se reinicia justo cuando entra una persona, no llega nada a Telegram.
- `services/core/src/sentinel_core/store.py:12-26`: tabla `alerts` sin columna que diga si se publicó; el esquema
  se crea con `CREATE TABLE IF NOT EXISTS` (no hay migraciones), así que una columna nueva necesita `ALTER TABLE`
  para bases ya existentes.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una cola de reintentos acotada en el bot y una bandera de
  «publicada» con barrido en el `tick` de core (bandeja de salida mínima, sin abstracción nueva).

## Tarea 1: el bot reintenta la alerta no entregada durante unos minutos

Archivos: `services/bot/src/sentinel_bot/alerts.py`, `services/bot/tests/test_alerts.py`.

Contrato:
- `REENTREGA_ESPERAS_S: Final = (5.0, 15.0, 30.0, 60.0, 120.0)` (unos 4 minutos en total).
- Si `_enviar_alerta` no entregó a ningún chat, la alerta **sigue** en `_alerts` y se lanza una tarea
  `_reentregar(tracked)` (referencia guardada en un `set` de tareas para que no la recoja el GC; se descarta al
  terminar). La tarea espera cada plazo con `self._sleep` y vuelve a llamar a `_enviar_alerta`; para al primer
  chat entregado. Si se agotan los plazos: `_LOG.error("alerta %s sin entregar tras reintentos", alert_id)` y la
  saca de `_alerts`.
- Mientras reintenta, un `new` repetido del mismo `alert_id` no lanza otra tarea (ya está en `_alerts`).
- `tracked.done` se marca al terminar el primer intento, como hoy (los `update` no esperan los reintentos).
- Si el notificador tiene un cierre (`aclose` o similar, buscar en `main.py`), cancela las tareas pendientes; si no
  lo tiene, no agregarlo.
- Reemplazar `test_alerta_sin_entregar_se_reintenta_en_la_reentrega` por los tests de abajo (el comportamiento que
  fijaba no existe en el broker real; dejarlo dicho en el commit).

Tests (aserciones obligatorias; usar `h`, `notifier`, `raw`, `ALERT`, `NEW` y `h.tg.fail_times` del archivo):

```python
async def test_alerta_sin_entregar_se_reintenta_sola(h: Harness, notifier: AlertNotifier) -> None:
    esperas: list[float] = []

    async def dormir(s: float) -> None:
        esperas.append(s)

    notifier._sleep = dormir
    h.tg.fail_times("sendMessage", 6, status=502)  # 3 intentos x 2 chats del primer intento
    alerta = {**ALERT, "has_snapshot": False}
    await notifier.handle(NEW, raw(alerta))  # una sola vez: el broker no la reentrega
    await wait_for_tasks(notifier)  # helper del test: espera las tareas de reentrega
    assert len([c for c in h.tg.sent("sendMessage") if c.result]) == 2
    assert 5.0 in esperas


async def test_reintentos_agotados_registran_error_y_olvidan(
    h: Harness, notifier: AlertNotifier, caplog: pytest.LogCaptureFixture
) -> None:
    async def dormir(_s: float) -> None:
        return None

    notifier._sleep = dormir
    h.tg.fail("sendMessage", status=502)  # o fail_times con un número que cubra todos los intentos
    alerta = {**ALERT, "has_snapshot": False}
    await notifier.handle(NEW, raw(alerta))
    await wait_for_tasks(notifier)
    assert alerta["alert_id"] not in notifier._alerts
    assert any("tras reintentos" in r.getMessage() for r in caplog.records)


async def test_new_repetido_durante_los_reintentos_no_duplica(h: Harness, notifier: AlertNotifier) -> None:
    # primer intento falla; antes de correr la reentrega llega el mismo NEW; al final hay exactamente
    # un mensaje entregado por chat
    ...
```

(`wait_for_tasks` lo define el test con `asyncio.gather` sobre el `set` de tareas del notificador; adaptar
`h.tg.fail`/`fail_times` a la API real del doble de Telegram.)

Verificación:
- Rojo: `bash $S/verificar.sh alertfix 1 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_alerts.py'`
- Verde: `bash $S/verificar.sh alertfix 1 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Tarea 2: core republica la alerta que no pudo publicar

Archivos: `services/core/src/sentinel_core/store.py`, `alerts.py`, `core.py` (el `tick`), `config.py`,
`docs/contracts/contratos.md` (una línea: core reintenta `alerts/new` hasta `ALERT_REPUBLISH_WINDOW_S`), tests en
`services/core/tests/` (archivo nuevo `test_alertfix.py`).

Contrato:
- Esquema: columna `published INTEGER NOT NULL DEFAULT 1` en `alerts`. En el arranque de `Store`, si la columna no
  existe (`PRAGMA table_info(alerts)`), `ALTER TABLE alerts ADD COLUMN published INTEGER NOT NULL DEFAULT 1` (las
  alertas viejas cuentan como publicadas). Las nuevas se insertan con `published = 0`.
- `Store.marcar_publicada(alert_id)`, `Store.alertas_sin_publicar(desde_ts) -> list[Row]` (las de
  `published = 0` con `created_ts >= desde_ts`, en orden de `created_ts`) y `Store.abandonar_sin_publicar(antes_ts)
  -> int` (pasa a `published = 2` las de `published = 0` con `created_ts < antes_ts`; devuelve cuántas).
- `_evaluar`: tras publicar con éxito `alerts/new`, `marcar_publicada`. `_publicar` devuelve `bool` (éxito).
- `Settings.alert_republish_window_s: int = Field(default=300, ge=10, le=3600)`.
- `AlertEngine` (o la clase real de `alerts.py`) gana `async def republicar_pendientes()`: si el bus no está
  conectado no hace nada; si lo está, publica `alerts/new` con **el mismo payload** que habría salido (mismo
  `alert_id`, `event_id` y campos de `publicado()`; reconstruirlo desde la fila) para cada alerta sin publicar dentro
  de la ventana y la marca; las más viejas que la ventana se abandonan con un `logger.error` con la cantidad (sin
  datos de la alerta). Se llama desde `Core.tick()` y desde el gancho `on_connect` del bus.
- Ningún cambio en el contrato MQTT: el bot ya ignora un `alert_id` repetido.

Tests (aserciones obligatorias; fixtures `client`, `bus`, `clock`, `armado`, `frigate_event` de `conftest.py`):

```python
async def test_alerta_que_no_se_pudo_publicar_sale_al_reconectar(armado: None, bus: FakeBus, core) -> None:
    bus.failing.add("sentinel/alerts/new")
    await bus.deliver("frigate/events", frigate_event("new"))
    assert bus.on("sentinel/alerts/new") == []
    bus.failing.clear()
    await bus.reconnect()
    nuevas = bus.on("sentinel/alerts/new")
    assert len(nuevas) == 1
    await core.tick()
    assert len(bus.on("sentinel/alerts/new")) == 1  # no se repite


async def test_alerta_sin_publicar_fuera_de_ventana_se_abandona(armado: None, bus: FakeBus, clock, core) -> None:
    bus.failing.add("sentinel/alerts/new")
    await bus.deliver("frigate/events", frigate_event("new"))
    clock.advance(301)
    bus.failing.clear()
    await core.tick()
    assert bus.on("sentinel/alerts/new") == []


def test_base_vieja_sin_columna_published_se_migra(tmp_path: Path) -> None:
    # crear alerts con el esquema de develop feffa42 (sin published) e insertar una fila; abrir Store;
    # la columna existe y la fila vieja tiene published = 1
    ...
```

(`core` es el objeto que expone `tick()`; si el fixture no existe, obtenerlo de la app como lo hacen los tests de
relés o del piso.)

Verificación:
- Rojo: `bash $S/verificar.sh alertfix 2 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_alertfix.py'`
- Verde: `bash $S/verificar.sh alertfix 2 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Verificación final

- `bash $S/verificar.sh alertfix final 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev mypy'`
- `bash $S/verificar.sh alertfix final 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev mypy'`
- `bash $S/verificar.sh alertfix final 'red-team-fuzzer .'`
- `bash $S/verificar.sh alertfix final 'universal-pattern-detector --with-semgrep .'`

Si `mypy` sin argumentos no es el comando del servicio, usar el que declare su `pyproject.toml`.

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Retención de la tabla `alerts`, acciones sobre alertas viejas y orden de `_marcar` (carril corefix).
- `has_snapshot` congelado en el primer evento.
- voice, agent, web, deploy.

PLAN_LISTO
