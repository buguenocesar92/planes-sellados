# Plan seccore: el log de acceso no se puede falsificar y core no pierde mensajes al reconectar

## Diagnóstico

Auditoría de seguridad post-release 0.1.0 (develop `f04581c`), `services/core`:

- `src/sentinel_core/middleware.py:97-101` (`_registrar`): escribe `scope["path"]` tal cual. Uvicorn (y el
  `ASGITransport` de httpx en los tests) decodifica `%0a`/`%0d`, así que `GET /x%0aFALSO POST /pwa/mode 200`
  produce en el log una segunda línea que parece un cambio de modo real. El middleware registra antes de
  exigir identidad: cualquiera que llegue a 8443 (o a 8080 desde la red interna) puede hacerlo. Daña la
  trazabilidad de qué pasó en la casa.
- `src/sentinel_core/bus.py:148-157` (`_cliente_por_defecto`): `aiomqtt.Client(...)` sin `clean_session`, con
  `identifier="sentinel-core"` fijo. Con MQTT 3.1.1 eso es sesión limpia: lo publicado con QoS 1 (contrato v2,
  p. ej. `sentinel/agent/status ended`) mientras core reconecta se pierde.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un escape de caracteres de control y un argumento de conexión.

## Tarea 1: la ruta del log va sin caracteres de control

Archivos: `src/sentinel_core/middleware.py`, `tests/test_correccion.py` (agregar al final; es donde ya se prueba
el logger `sentinel_core.http`).

Cambio: antes de registrar, la ruta pasa por una función pura
`_ruta_para_log(ruta: str) -> str` que reemplaza todo carácter con `unicodedata.category(c)[0] == "C"`
(control, formato, no asignado, incluye `\n`, `\r`, `\t`, `\x00`, `\x1b`, ` `) por su escape
`\\x{ord:02x}` / `\\u{ord:04x}`, y trunca a 512 caracteres agregando `…` si se cortó. El resto de la línea
(método, estado, ms) no cambia de formato.

Test (adaptar el nombre del fixture de cliente al que use `tests/test_correccion.py`; aserciones obligatorias):

```python
async def test_ruta_con_saltos_no_forja_lineas_en_el_log(
    client: httpx.AsyncClient, caplog: pytest.LogCaptureFixture
) -> None:
    caplog.set_level("INFO", logger="sentinel_core.http")
    await client.get("/x%0aFALSO%20POST%20/pwa/mode%20200%0d%1b[31m")
    registros = [r.getMessage() for r in caplog.records if r.name == "sentinel_core.http"]
    assert registros, "la petición tiene que quedar registrada"
    for mensaje in registros:
        assert "\n" not in mensaje and "\r" not in mensaje and "\x1b" not in mensaje
    assert any("\\x0a" in m for m in registros)


def test_ruta_para_log_trunca_y_escapa() -> None:
    assert _ruta_para_log("/a b") == "/a\\u2028b"
    largo = _ruta_para_log("/" + "a" * 2000)
    assert len(largo) <= 513 and largo.endswith("…")
    assert _ruta_para_log("/pwa/mode") == "/pwa/mode"
```

Verificación:
- Rojo: `bash $S/verificar.sh seccore 1 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_correccion.py'`
- Verde: `bash $S/verificar.sh seccore 1 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

(Si core no usa `--extra dev`, usar el mismo comando que `.github/workflows/ci.yml` corre para `core`.)

## Tarea 2: sesión MQTT persistente

Archivos: `src/sentinel_core/bus.py`, el archivo de tests del bus que ya exista (`tests/test_bus*.py`; agregar al final).

Cambio: `_cliente_por_defecto` pasa `clean_session=False`. `identifier="sentinel-core"` se mantiene.

Test:

```python
def test_core_pide_sesion_mqtt_persistente(monkeypatch: pytest.MonkeyPatch, settings: Settings) -> None:
    capturado: dict[str, object] = {}

    def falso(*args: object, **kwargs: object) -> object:
        capturado.update(kwargs)
        return object()

    monkeypatch.setattr("sentinel_core.bus.aiomqtt.Client", falso)
    bus = <construir el bus real con settings, como en los tests existentes>
    bus._cliente_por_defecto()
    assert capturado["clean_session"] is False
    assert capturado["identifier"] == "sentinel-core"
```

Verificación:
- Rojo: `bash $S/verificar.sh seccore 2 --rojo 'cd services/core && uv run --extra dev pytest -q -k sesion_mqtt_persistente'`
- Verde: `bash $S/verificar.sh seccore 2 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Verificación final

- `bash $S/verificar.sh seccore final 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev mypy'`
- `bash $S/verificar.sh seccore final 'red-team-fuzzer .'`
- `bash $S/verificar.sh seccore final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Autenticación de go2rtc (carril secdeploy), bot, voice, agent, web.
- Cambiar el formato del log o pasar a JSON.

PLAN_LISTO
