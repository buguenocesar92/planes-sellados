# Plan secactor: core registra quién hizo cada cambio en la casa

## Diagnóstico

Pendiente anotado en la auditoría de seguridad post-release (develop `6daedd1`): core no deja constancia de
**quién** cambió el modo, movió un relé, tomó el piso de audio o actuó sobre una alerta.

- `services/bot/src/sentinel_bot/clients.py:128-214` (`CoreClient.set_mode`, `alert_action`, `relay`,
  `acquire_floor`, `release_floor`, `live_link`): todas las llamadas que cambian algo usan solo el Bearer interno
  (`_bearer`, `:80`). Core no sabe qué usuario de Telegram pulsó el botón; con varios chats permitidos
  (`TELEGRAM_ALLOWED_CHAT_IDS`) no hay trazabilidad (Ley 21.719: trazabilidad de quién activa la cámara y el audio).
- Llamadores en el bot: `services/bot/src/sentinel_bot/bot.py:85-117` (`/decir`), `:177-225` (`dispatch_alert`),
  `:227-300` (`dispatch_menu`). El usuario está en `query.from_user` (botones) y `update.effective_user` (`/decir`).
- `services/core/src/sentinel_core/api.py:45-145`: rutas internas que mutan estado; ninguna registra al actor.
- `services/core/src/sentinel_core/pwa.py:72-128`: rutas de la PWA que mutan estado; `identidad.py:13-30`
  (`exigir_identidad`) valida el login de Tailscale o la cookie de sesión pero no lo deja disponible para registrar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una cabecera, una dependencia de FastAPI y una línea de log.

## Tarea 1: core registra al actor de cada cambio

Archivos: `services/core/src/sentinel_core/api.py`, `pwa.py`, `identidad.py`, un módulo nuevo
`services/core/src/sentinel_core/auditoria.py`, `docs/contracts/contratos.md` (documentar la cabecera),
`services/core/tests/test_auditoria.py` (nuevo).

Contrato:
- `auditoria.py`:
  - `ACTOR_RE = re.compile(r"^telegram:[1-9][0-9]{0,19}$")`.
  - `def actor_interno(request: Request) -> str`: lee `X-Sentinel-Actor`. Sin cabecera → `"api"`. Con cabecera que
    cumple `ACTOR_RE` → ese valor. Cualquier otro valor → `HTTPException(422, "actor inválido")`.
  - `def registrar(accion: str, actor: str, objetivo: str) -> None`: logger `sentinel_core.auditoria`, nivel INFO,
    mensaje exacto `"auditoria accion=%s actor=%s objetivo=%s"`. `objetivo` ya viene validado por los modelos
    (ids `^[a-z0-9_]{1,32}$`, modos literales), pero igual pasa por `_ruta_para_log` de `middleware.py` (escape de
    caracteres de control) antes de registrar; `actor` también.
- `/api/*` (`api.py`): cada ruta que muta (modo, piso acquire/release, relé, live-links, acción de alerta) declara
  `actor: str = Depends(actor_interno)` y, **solo si la operación terminó bien** (después de la llamada al núcleo,
  antes del `return`), llama `registrar(...)` con: `accion` ∈ `modo`, `piso_tomar`, `piso_soltar`, `rele`,
  `enlace_vivo`, `alerta_<action>`; `objetivo` = el modo, la cámara, la generación, el relé, la cámara, el
  `alert_id` respectivamente. `GET /api/state` no registra.
- PWA (`identidad.py` + `pwa.py`): `exigir_identidad` deja `request.state.actor` en `"pwa:<login>"` (login en
  minúsculas, ya validado contra `allowed_logins`) o `"pwa:enlace"` si entró por cookie de sesión. Cada ruta que
  muta en `pwa.py` registra con las mismas acciones (`frase` y `piso_devolver` para las dos propias de la PWA).
- `docs/contracts/contratos.md`: sección de la API interna documenta `X-Sentinel-Actor` (opcional, formato,
  422 si es inválido) y que core registra una línea `auditoria` por cambio.

Tests (archivo nuevo `services/core/tests/test_auditoria.py`, con los fixtures de `conftest.py`; aserciones
obligatorias; adaptar el nombre del fixture de cliente autenticado si difiere):

```python
async def test_modo_por_telegram_queda_registrado_con_el_usuario(
    client: httpx.AsyncClient, caplog: pytest.LogCaptureFixture
) -> None:
    caplog.set_level(logging.INFO, logger="sentinel_core.auditoria")
    r = await client.put(
        "/api/mode",
        json={"mode": "night", "by": "telegram"},
        headers={**BEARER, "X-Sentinel-Actor": "telegram:123456789"},
    )
    assert r.status_code == 200
    lineas = [x.getMessage() for x in caplog.records if x.name == "sentinel_core.auditoria"]
    assert lineas == ["auditoria accion=modo actor=telegram:123456789 objetivo=night"]


async def test_sin_cabecera_el_actor_es_api(client, caplog) -> None:
    ...  # misma petición sin X-Sentinel-Actor → una línea con actor=api


@pytest.mark.parametrize("valor", ["telegram:0", "telegram:-5", "pwa:yo", "telegram:12\nFALSO", "x" * 300])
async def test_actor_invalido_da_422_y_no_registra(client, caplog, valor: str) -> None:
    ...  # status 422, ninguna línea de sentinel_core.auditoria, y el modo NO cambió (GET /api/state)


async def test_una_operacion_rechazada_no_se_registra(client, caplog) -> None:
    ...  # POST /api/relays/no_existe con actor válido → 404 y cero líneas de auditoría


async def test_la_pwa_registra_el_login(...) -> None:
    ...  # con el patrón de tests/test_v2_acceso_pwa.py (par de confianza + Tailscale-User-Login permitido + CSRF):
    # PUT /pwa/mode → una línea "auditoria accion=modo actor=pwa:<login> objetivo=<modo>"
```

Verificación:
- Rojo: `bash $S/verificar.sh secactor 1 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_auditoria.py'`
- Verde: `bash $S/verificar.sh secactor 1 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Tarea 2: el bot dice qué usuario de Telegram actuó

Archivos: `services/bot/src/sentinel_bot/clients.py`, `services/bot/src/sentinel_bot/bot.py`,
`services/bot/tests/test_clients.py` y el test de handlers que ya cubra `dispatch_menu`/`dispatch_alert`.

Contrato:
- `CoreClient.set_mode`, `alert_action`, `relay`, `acquire_floor`, `release_floor`, `live_link` reciben un
  argumento **keyword-only obligatorio** `actor: int` y mandan, además del Bearer, `X-Sentinel-Actor: telegram:<actor>`.
  Si `actor <= 0` → `ValueError` sin hacer la petición. `state()` no cambia.
- `bot.py`: cada llamada pasa `actor=query.from_user.id` (botones) o `actor=update.effective_user.id` (`/decir`).
  Si no hay `from_user`/`effective_user`, la acción no se ejecuta (botones: `Reply(INVALID)`; `/decir`: return).
- El id de Telegram **no** se escribe en logs del bot (lo registra core).

Tests (aserciones obligatorias; usar el `router` respx de `tests/test_clients.py`):

```python
async def test_set_mode_manda_el_actor(services: Services, router: respx.MockRouter) -> None:
    ruta = router.put(f"{CORE}/api/mode").mock(return_value=httpx.Response(200, json={"mode": "night"}))
    await services.core.set_mode("night", actor=42)
    assert ruta.calls.last.request.headers["x-sentinel-actor"] == "telegram:42"
    assert ruta.calls.last.request.headers["authorization"].startswith("Bearer ")


@pytest.mark.parametrize("metodo", ["relay", "acquire_floor", "release_floor", "live_link", "alert_action"])
async def test_todas_las_mutaciones_mandan_el_actor(...) -> None:
    ...  # cada método con argumentos válidos y actor=42 → cabecera "telegram:42"


async def test_actor_no_positivo_no_hace_la_peticion(services, router) -> None:
    ruta = router.put(f"{CORE}/api/mode")
    with pytest.raises(ValueError):
        await services.core.set_mode("night", actor=0)
    assert not ruta.called


async def test_el_boton_de_modo_pasa_el_usuario_que_pulso(...) -> None:
    ...  # con el patrón de los tests de handlers existentes: una pulsación de un usuario con id 777 → core
    # recibe X-Sentinel-Actor: telegram:777
```

(`CORE` es la URL base de core que ya usan esos tests; adaptar el nombre.)

Verificación:
- Rojo: `bash $S/verificar.sh secactor 2 --rojo 'cd services/bot && uv run --extra dev pytest -q tests/test_clients.py'`
- Verde: `bash $S/verificar.sh secactor 2 'cd services/bot && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Verificación final

- `bash $S/verificar.sh secactor final 'for s in core bot; do (cd services/$s && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev mypy) || exit 1; done'`
- `bash $S/verificar.sh secactor final 'red-team-fuzzer .'`
- `bash $S/verificar.sh secactor final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Atar la sesión por enlace (`?t=`) al usuario de Telegram que la pidió.
- Persistir la auditoría en base de datos o enviarla fuera del equipo.
- voice, agent, deploy, web; RTSP de go2rtc (carril secrtsp).

PLAN_LISTO
