# Plan corefix: alertas con plazo, botones viejos sin efecto y estado guardado antes de avisar

## Diagnóstico

Auditoría del 23-nov (18:30), revisada sobre develop `e743250` (ya con alertfix):

- `services/core/src/sentinel_core/store.py` y `core.py` (`Core.tick`): la tabla `alerts` nunca se purga; `tick` solo
  purga tokens. El diseño (`docs/superpowers/specs/2026-11-22-home-sentinel-design.md`, «Seguridad y legal») fija
  7 días de retención para eventos de terceros (Ley 21.719, minimización).
- `services/core/src/sentinel_core/actions.py:51-74` (`AccionesAlerta.ejecutar`) y `api.py:153-167`
  (`accion_alerta`): ninguna acción mira la antigüedad de la alerta. El botón «Bot» o «Tomar» de un mensaje de
  Telegram de hace una semana todavía arranca el agente en el portón o emite un enlace en vivo.
- `actions.py:156-173` (`_marcar`): publica `sentinel/alerts/update` **antes** de guardar el estado. Si el publish
  falla, la API responde 503 aunque el efecto ya ocurrió (el piso quedó en `bot` y el agente arrancó, o la frase ya
  sonó), el estado no se guarda y la auditoría (`registrar` en `api.py:166`) no se escribe. César reintenta, la
  generación sube y el agente se reinicia y vuelve a anunciarse. En `_takeover` (`:128-141`) ese mismo fallo
  suelta el piso del dueño.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un borrado periódico, una guarda de antigüedad y un cambio de
  orden.

## Tarea 1: las alertas se borran a los 7 días

Archivos: `store.py`, `core.py`, `config.py`, `services/core/.env.example`, `docs/contracts/contratos.md` (una
línea en la sección de alertas), tests en `services/core/tests/test_corefix.py` (nuevo).

Contrato:
- `Settings.alert_retention_s: int = Field(default=604800, ge=3600, le=7776000)`.
- Índice nuevo en el esquema: `CREATE INDEX IF NOT EXISTS alerts_created_ts ON alerts (created_ts)`.
- `Store.purgar_alertas(antes_ts: float) -> int`: `DELETE FROM alerts WHERE created_ts < ?`; devuelve cuántas.
- `Core.tick()` llama a `purgar_alertas(ahora - alert_retention_s)` como mucho una vez cada 300 s (guardar el último
  instante en memoria; el primer `tick` sí purga). Si borró alguna, `logger.info("alertas vencidas borradas: %d")`
  (solo la cantidad).

Tests (aserciones obligatorias; fixtures de `conftest.py`: `client`, `bus`, `clock`, `frigate_event` y el `core`
que exponga `tick` como en `tests/test_alertfix.py`):

```python
async def test_alerta_de_hace_8_dias_se_borra(armado, bus, clock, core) -> None:
    await bus.deliver("frigate/events", frigate_event("new"))
    alert_id = bus.on("sentinel/alerts/new")[0]["alert_id"]
    clock.advance(8 * 86400)
    await core.tick()
    assert core.buscar_alerta(alert_id) is None


async def test_alerta_de_hace_6_dias_se_conserva(armado, bus, clock, core) -> None:
    await bus.deliver("frigate/events", frigate_event("new"))
    alert_id = bus.on("sentinel/alerts/new")[0]["alert_id"]
    clock.advance(6 * 86400)
    await core.tick()
    assert core.buscar_alerta(alert_id) is not None
```

Verificación:
- Rojo: `bash $S/verificar.sh corefix 1 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_corefix.py'`
- Verde: `bash $S/verificar.sh corefix 1 'cd services/core && uv run --extra dev pytest -q'`

## Tarea 2: un botón de una alerta vieja no hace nada

Archivos: `actions.py`, `api.py`, `config.py`, `services/core/.env.example`, `docs/contracts/contratos.md` (el 410
en la tabla de respuestas de `POST /api/alerts/{id}/action`), `services/bot/` **solo** si el bot trata los códigos
de error de esa ruta uno por uno (buscar con grep); si los trata en general, no tocarlo. Tests en
`test_corefix.py`.

Contrato:
- `Settings.alert_action_max_age_s: int = Field(default=1800, ge=60, le=86400)`.
- Excepción nueva `AlertaVencida(Exception)` en `actions.py`. `ejecutar` la lanza, antes de tocar piso, bus, voice
  o relés, para `bot`, `phrase`, `takeover` y `relay` cuando `ahora - created_ts > alert_action_max_age_s`. La hora
  sale del reloj del núcleo (el mismo que usa `Core.ahora()`; pasarlo al constructor de `AccionesAlerta`).
- `dismiss` siempre se permite.
- `api.accion_alerta`: `AlertaVencida` → `HTTPException(410, detail="la alerta venció")`. No se registra auditoría
  de una acción rechazada.

Tests:

```python
async def test_boton_bot_de_una_alerta_vieja_da_410_sin_arrancar_el_agente(client, bus, clock, alerta) -> None:
    clock.advance(1801)
    r = await accion(client, alerta, action="bot")
    assert r.status_code == 410
    assert bus.on("sentinel/agent/control") == []


async def test_takeover_de_una_alerta_vieja_da_410_sin_enlace(client, bus, clock, alerta) -> None:
    clock.advance(1801)
    r = await accion(client, alerta, action="takeover")
    assert r.status_code == 410
    assert "live_url" not in r.text


async def test_dismiss_de_una_alerta_vieja_se_permite(client, clock, alerta) -> None:
    clock.advance(1801)
    assert (await accion(client, alerta, action="dismiss")).status_code == 200
```

(`accion` y `alerta` son los ayudantes de `tests/test_actions.py`; importarlos o copiarlos.)

Verificación:
- Rojo: `bash $S/verificar.sh corefix 2 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_corefix.py'`
- Verde: `bash $S/verificar.sh corefix 2 'cd services/core && uv run --extra dev pytest -q'`

## Tarea 3: el estado se guarda antes de avisar y un aviso fallido no deshace la acción

Archivos: `actions.py`, tests (`test_corefix.py`; ajustar en `test_actions.py` solo los tests que fijaban el orden
viejo, sin debilitar sus aserciones de contenido).

Contrato:
- `_marcar`: primero `self._store.actualizar_estado(alert_id, estado)`, después publica el `update`. Si el publish
  lanza `BusUnavailable`, `logger.warning("no se pudo publicar el estado de la alerta %s", alert_id)` y la acción
  responde 200 igual (el `update` solo refresca los botones del mensaje).
- `_takeover`: ya no suelta el piso por un `BusUnavailable` del `update` (el `live_url` se devuelve igual). Sigue
  soltándolo si falla algo antes de tener el enlace.
- `_bot` y `_arrancar_agente`: sin cambios (si no puede avisar al agente, devuelve el piso y falla como hoy).

Tests:

```python
async def test_accion_bot_con_el_update_caido_responde_200_y_guarda(client, bus, alerta, core) -> None:
    bus.failing.add("sentinel/alerts/update")
    r = await accion(client, alerta, action="bot")
    assert r.status_code == 200
    assert core.buscar_alerta(alerta["alert_id"])["status"] == "handled"
    assert len(bus.on("sentinel/agent/control")) == 1


async def test_takeover_con_el_update_caido_devuelve_el_enlace_y_conserva_el_piso(client, bus, alerta, core) -> None:
    bus.failing.add("sentinel/alerts/update")
    r = await accion(client, alerta, action="takeover")
    assert r.status_code == 200 and "live_url" in r.json()
    assert core.floor.snapshot()["holder"] == "owner"
```

(Adaptar `core.floor.snapshot()` al acceso real del árbitro del piso.)

Verificación:
- Rojo: `bash $S/verificar.sh corefix 3 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_corefix.py'`
- Verde: `bash $S/verificar.sh corefix 3 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Verificación final

- `bash $S/verificar.sh corefix final 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev mypy'`
- `bash $S/verificar.sh corefix final 'cd services/bot && uv run --extra dev pytest -q'`
- `bash $S/verificar.sh corefix final 'red-team-fuzzer .'`
- `bash $S/verificar.sh corefix final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- El candado del piso durante esperas de red (`floor.py`).
- `has_snapshot` congelado en el primer evento.
- Retención de Frigate (ya cumple en `config/frigate.yml.example`).
- voice, agent, web, deploy.

PLAN_LISTO
