# Plan: sentinel-core (carril `core`, slug `core`)

Rama `feature/core`, worktree `/home/cesar/Dev/worktrees/hhs-core`. Todo el trabajo vive en
`services/core/` (paquete `src/sentinel_core`). Nada fuera de ese directorio se toca (ni `docs/`, ni
`web/`, ni `deploy/`, ni `config/`, ni el `.gitignore` de la raíz).

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

**Repo nuevo.** El único commit (`87b36c2`) trae `README.md`, `.gitignore`, el diseño y los contratos.
`services/core/` no existe: se crea entero en este carril.

**Qué se implementa (lado core de los contratos, que mandan):**

- `docs/contracts/contratos.md:6-17`: core escucha en `core:8080`, publicado solo en `127.0.0.1:8080`;
  go2rtc en `go2rtc:1984`, voice en `voice:8081`, Mosquitto en `mosquitto:1883`.
- `docs/contracts/contratos.md:19-21`: regex de ids (cámara y relé `^[a-z0-9_]{1,32}$`, evento Frigate
  `^[0-9]+\.[0-9]+-[a-z0-9]+$`, alerta `^[0-9a-f]{32}$`).
- `docs/contracts/contratos.md:25-27`: Bearer interno ≥ 32 caracteres en tiempo constante, 401 sin él,
  `/health` sin auth; usuario MQTT `core`.
- `docs/contracts/contratos.md:29-51`: `cameras.yml`, `relays.yml`, `phrases.yml` montados en `/config`.
- `docs/contracts/contratos.md:53-64`: temas MQTT. Core publica `sentinel/mode` (retenido),
  `sentinel/alerts/new`, `sentinel/alerts/update`, `sentinel/audio/floor` (retenido),
  `sentinel/agent/control` y `casa/relay/<id>/set`; se suscribe a `frigate/events`.
- `docs/contracts/contratos.md:66-71`: forma de `Alert`.
- `docs/contracts/contratos.md:73-90`: HTTP interno (`/api/*`) y de la PWA (`/pwa/*`, `/`, `/live/{camera}`),
  proxy WebRTC y CSRF de doble envío.
- `docs/contracts/contratos.md:92-96`: reglas de alerta.
- `docs/contracts/contratos.md:98-104`: `POST /speak` de voice (core es cliente).
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:65-68`: core es el único dueño del estado
  (SQLite) y árbitro del piso (`owner` siempre expropia a `bot`, cada cambio sube la generación).
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:79-85`: identidad PWA por
  `Tailscale-User-Login`, enlaces HMAC de un solo uso, relés solo declarados, SSRF con hosts fijos.

**APIs externas verificadas (22-nov, documentación oficial, no de memoria):**

- go2rtc `v1.9.15`, `internal/webrtc/server.go`
  (<https://github.com/AlexxIT/go2rtc/blob/master/internal/webrtc/server.go>) y
  `internal/webrtc/README.md` (<https://github.com/AlexxIT/go2rtc/blob/master/internal/webrtc/README.md>):
  `POST /api/webrtc?src=<stream>` con `Content-Type: application/sdp` y la oferta SDP cruda en el cuerpo
  (modo WHEP) responde **`201 Created`** con `Content-Type: application/sdp` y la respuesta SDP en el
  cuerpo; stream inexistente → 404; error → 500. Otros `Content-Type` cambian el formato (JSON o
  base64), por eso el proxy fija `application/sdp` y acepta 200 o 201.
- Frigate, `frigate/events` (<https://docs.frigate.video/integrations/mqtt/#frigateevents>): JSON con
  `type` (`new`/`update`/`end`), `before` y `after`; `after` trae `id`, `camera`, `label`, `score`,
  `false_positive`, `current_zones`, `has_snapshot`, `has_clip`, entre otros.
- aiomqtt `2.5.1` (<https://github.com/empicano/aiomqtt/blob/v2.5.1/aiomqtt/client.py>):
  `aiomqtt.Client(hostname, port=1883, *, username, password, identifier, timeout, keepalive, ...)` como
  gestor de contexto asíncrono; `await client.subscribe(topic, qos=)`;
  `await client.publish(topic, payload, qos=, retain=)`; `async for message in client.messages`
  (`message.topic`, `message.payload: bytes`); los fallos de conexión levantan `aiomqtt.MqttError`. No
  reconecta solo: el bucle de reconexión es de este servicio. Depende de `paho-mqtt>=2.1,<3`.

**Versiones verificadas en PyPI / Docker Hub / GHCR (22-nov):** fastapi 0.165.0 (starlette 1.10.0),
uvicorn 0.54.0, aiomqtt 2.5.1, httpx 0.28.1, pydantic 2.14.4, pydantic-settings 2.16.3, PyYAML 6.0.4,
pytest 9.2.0, pytest-asyncio 1.5.0, ruff 0.17.6, mypy 2.4.1, types-PyYAML 6.0.12.20261122,
hatchling 1.33.0; imagen `python:3.12.16-slim` (existe en Docker Hub) y `ghcr.io/astral-sh/uv:0.13.5`
(la misma versión de `uv` que tiene el Xeon). Los límites están en el `pyproject.toml` de la Tarea 1.

**Herramientas comprobadas en el Xeon:** `uv 0.13.5` (`/home/cesar/.local/bin/uv`), Python del sistema
3.12.3 (`requires-python >=3.12,<3.13` lo acepta), `docker`, `red-team-fuzzer`,
`universal-pattern-detector`. `uv run` avisa «`VIRTUAL_ENV=... does not match`»: es inofensivo.

**Los tests de este plan ya se ejecutaron.** El arquitecto los corrió contra una implementación de
referencia desechable fuera del repo: 351 tests en verde, `ruff check`, `ruff format --check` y
`mypy --strict` limpios, los dos escáneres con salida 0 y `docker build` correcto con el Dockerfile de
la Tarea 6. Además se mutó la referencia en 20 puntos (enfriamiento, modo, zonas, expropiación,
generación vieja, un solo uso, firma, CSRF, lista de logins, lista de cámaras, tope de cuerpo, salida
del directorio web, Bearer, apagado programado, piso antes de voice, query en el log): 19 mutantes
mueren y el restante es equivalente (lo cubre el `UNIQUE` de `event_id`). Por tanto **los tests son
satisfacibles tal como están escritos: no se modifican**. Si un test parece imposible, el defecto está
en la implementación; si de verdad lo fuera, se escribe `bloqueo.md` y se detiene, no se toca el test.
Con el Xeon cargado la suite completa tarda entre 1 y 4 minutos (el `fsync` de SQLite): no es un cuelgue.

### Decisiones cerradas por el arquitecto (huecos del contrato; el constructor no las reabre)

1. **`GET /api/state`**: `mode` es la cadena (`"night"`); `PUT /api/mode` devuelve el objeto completo
   `{"mode","changed_at","by"}` (el mismo payload de `sentinel/mode`). `by` es opcional, defecto `"api"`.
2. **Modo inicial** `home` (`DEFAULT_MODE`). Cualquier modo pasa a cualquier otro. Poner el modo que
   ya está no cambia `changed_at` ni `by`, pero republica el retenido.
3. **Piso:** *todo* cambio (tomar, soltar, vencer por TTL, arrancar el proceso) sube la generación en
   exactamente 1. Tomar siempre sube, aunque el titular y la cámara no cambien. Al arrancar, el piso
   queda `idle` con la generación persistida + 1 (quien hablara con la generación vieja se corta).
   `bot` pide con `owner` vigente → 409. `owner` toma siempre; si le quita el piso a `bot`, además
   publica `sentinel/agent/control` `{"action":"stop","camera":<cámara que tenía el bot>,
   "alert_id":null,"generation":<nueva>}`. Soltar exige titular y generación vigentes, si no 409
   (también 409 si el piso está `idle` o ya venció).
4. **Fechas:** ISO8601 UTC con segundos y `Z` (`2026-11-22T03:10:00Z`).
5. **Alertas:** `zones` es la intersección ordenada de `after.current_zones` con las `alert_zones` de la
   cámara; `false_positive` debe ser exactamente `false` (ausente o `null` no alerta); `score` es
   `after.score` numérico (no booleano) `>= ALERT_MIN_SCORE`. Las reglas se evalúan en cada mensaje
   `new`/`update`: un evento que no calificaba (o que frenó el enfriamiento) alerta en un `update`
   posterior si entonces califica. Enfriamiento: hay alerta previa de esa cámara con
   `created_ts > ahora - ALERT_COOLDOWN_S` (a los 60 s exactos ya se permite).
   `clip_ready`: al llegar `type:"end"` con `after.has_clip` exactamente `true` de un evento con
   alerta, se publica `sentinel/alerts/update` una sola vez, con el `status` vigente.
6. **Estado de la alerta:** `open` → `dismissed` con `dismiss`; `handled` con `bot`, `phrase`,
   `takeover` o `relay`. Cada acción exitosa publica `sentinel/alerts/update`. Una acción que falla no
   cambia el estado ni publica el update.
7. **Acciones:** `bot` → toma el piso como `bot` (TTL `BOT_FLOOR_TTL_S`=180) y publica
   `agent/control` `start`; si `owner` tiene el piso → **409** (código que el contrato no lista).
   `phrase` → toma el piso como `owner` (TTL `OWNER_TTS_FLOOR_TTL_S`=30) y llama a voice
   `POST /speak` con `{"camera","phrase_id","holder":"owner_tts","generation"}`; voice 202 = éxito,
   voice 409 → 409, cualquier otra cosa o fallo de red → 502, y en ambos fallos core suelta el piso
   que acababa de tomar. `takeover` → toma el piso como `owner` (TTL `OWNER_LIVE_FLOOR_TTL_S`=300) y
   devuelve `live_url`. `relay` → relé de pulso: pulso; relé `toggle`: `{"state":"on"}`.
   `phrase_id`/`relay_id` ausente o no declarado → 422. MQTT caído cuando hay que publicar algo no
   retenido → 503.
8. **Relés:** `{"state":"on"|"off"}` vale para cualquier relé; `{}` solo para los `pulse` (422 en un
   `toggle`). Pulso = publicar `{"pulse_s":N}` **y** programar en SQLite un `{"state":"off"}` para
   `ahora + N` (sobrevive a reinicios; lo ejecuta el ciclo de mantenimiento). `off` manual cancela el
   apagado programado; un segundo pulso lo reprograma.
9. **Enlaces:** token `b64url(camera.exp.nonce) + "." + b64url(HMAC-SHA256)`, un solo uso registrado en
   SQLite, TTL 300 s fijo. Se canjea en `GET /live/{camera}?t=`: 303 a `/live/{camera}` (sin el
   token) con cookie `sentinel_session` (firmada, `HttpOnly; Secure; SameSite=Lax; Path=/;
   Max-Age=SESSION_TTL_S`) y cookie `sentinel_csrf`. Canje fallido (vencido, reusado, firma o cámara
   distinta) → 403 sin cookies. `SameSite=Lax` y no `Strict` a propósito: el enlace llega desde
   Telegram (navegación entre sitios) y con `Strict` la redirección llegaría sin la cookie.
10. **Identidad PWA:** entra quien trae `Tailscale-User-Login` (sin espacios, en minúsculas) dentro de
    `PWA_ALLOWED_LOGINS`, **o** una cookie de sesión válida. Sin ninguna de las dos: 403 si vino un
    login (no permitido), 401 si no vino. Todo lo de la PWA lo exige, incluidos los estáticos.
11. **CSRF:** la cookie `sentinel_csrf` (`Secure; SameSite=Lax; Path=/`, legible por JS) es
    `nonce.firma` con HMAC del servidor; se entrega si falta o no es válida en `GET /`,
    `GET /live/{camera}` y `GET /pwa/state`. Toda mutación `/pwa/*` exige `X-Sentinel-CSRF` idéntica a
    la cookie (tiempo constante) **y** firma válida, si no 403 `{"detail":"csrf"}`. Primero identidad
    (401/403), después CSRF.
12. **PWA y piso:** `/pwa/audio/floor/*` solo acepta `holder:"owner"` (422 con `bot`).
    `PUT /pwa/mode` no acepta `by` (siempre firma `pwa`).
13. **Proxy WebRTC:** devuelve **200** con `application/sdp` (go2rtc da 201); no reenvía `Location` ni
    ninguna cabecera del cliente; errores: cámara no listada 404, tipo distinto de `application/sdp`
    415, cuerpo > 64 KiB 413, vacío 422, go2rtc ≠ 200/201 o respuesta > 64 KiB 502, timeout 504.
14. **Tope de cuerpo global:** 64 KiB para toda petición (413), por `Content-Length` y contando bytes
    cuando llega en trozos.
15. **Persistencia:** `sqlite3` de la biblioteca estándar (operaciones de microsegundos, un solo
    proceso, un solo worker). Sin SQLAlchemy ni Alembic: el esquema se crea con
    `CREATE TABLE IF NOT EXISTS` al abrir.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: el árbitro del piso tiene tres estados pero una sola guarda distinta entre ellos (`bot` no expropia a `owner`); el resto es reemplazar el titular y sumar uno a la generación, así que una clase por estado sería código sin comportamiento propio.
- Razón: se evaluó State (`bash $S/claude-arquitecto.sh patron state`), cuya ficha lo reserva para objetos que se comportan distinto según el estado con código por estado que cambia a menudo; aquí no hay comportamiento por estado, solo un `if`. El protocolo `Bus` con su doble en memoria es una costura de pruebas (inversión de dependencia), no un patrón nuevo, y las cinco acciones de alerta son un `if/elif` de cinco líneas cada una que no justifica Command ni Strategy.
- Guía de tamaño para no provocar olores: ningún módulo de más de ~350 líneas ni función de más de ~50; repartir las rutas en módulos (`api interna`, `pwa`, `sitio estático`, `middleware`) en vez de un único `app.py` gigante.

## Tarea 1: Esqueleto, configuración, SQLite, bus MQTT, endurecimiento HTTP y modo

**Archivos (crear):**

- `services/core/pyproject.toml` (exacto, abajo), `services/core/uv.lock` (generado con `uv lock`),
  `services/core/.gitignore` (exacto, abajo).
- `services/core/src/sentinel_core/__init__.py` y los módulos que el constructor decida. Superficie
  pública **obligatoria** (la usan los tests): `sentinel_core.config`, `sentinel_core.bus`,
  `sentinel_core.app`, `sentinel_core.main`.
- `services/core/tests/conftest.py`, `tests/test_config.py`, `tests/test_bus.py`,
  `tests/test_http_base.py` (exactos, abajo; no se modifican).

`services/core/pyproject.toml`:

```toml
[project]
name = "sentinel-core"
version = "0.1.0"
description = "Nucleo de hefesto-home-sentinel: modos, alertas, reles, piso de audio, API y PWA"
requires-python = ">=3.12,<3.13"
dependencies = [
    "fastapi>=0.165,<0.166",
    "uvicorn>=0.54,<0.55",
    "aiomqtt>=2.5.1,<3",
    "httpx>=0.28.1,<0.29",
    "pydantic>=2.14,<3",
    "pydantic-settings>=2.16,<3",
    "pyyaml>=6.0.4,<7",
]

[project.optional-dependencies]
dev = [
    "pytest>=9.2,<10",
    "pytest-asyncio>=1.5,<2",
    "ruff>=0.17,<0.18",
    "mypy>=2.4,<3",
    "types-pyyaml>=6.0.12,<7",
]

[project.scripts]
sentinel-core = "sentinel_core.main:run"

[build-system]
requires = ["hatchling>=1.27,<2"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/sentinel_core"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
testpaths = ["tests"]
pythonpath = ["src", "tests"]

[tool.ruff]
line-length = 100
target-version = "py312"
src = ["src", "tests"]

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM", "S"]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101", "S105", "S106"]

[tool.mypy]
python_version = "3.12"
strict = true
files = ["src"]
```

`services/core/.gitignore`:

```gitignore
.venv/
__pycache__/
.pytest_cache/
.mypy_cache/
.ruff_cache/
*.sqlite3
*.sqlite3-*
*.sqlite3.*
.env
.env.*
!.env.example
```

**Contratos y firmas:**

`sentinel_core.config`

- `class Settings(pydantic_settings.BaseSettings)` con
  `model_config = SettingsConfigDict(env_file=None, extra="ignore")` (nunca lee `.env`; el entorno lo
  inyecta compose). Campos **exactos** (el nombre de la variable de entorno es el campo en mayúsculas;
  la Tarea 6 comprueba que `.env.example` los cataloga uno a uno, así que no se agregan ni quitan):

  | Campo | Tipo y validación | Defecto |
  |---|---|---|
  | `sentinel_internal_token` | `str`, `min_length=32` | obligatorio |
  | `sentinel_link_secret` | `str`, `min_length=32` | obligatorio |
  | `pwa_host` | `str`; host en minúsculas sin esquema, puerto ni ruta (regex abajo) | obligatorio |
  | `pwa_allowed_logins` | `str` separado por comas | `""` |
  | `mqtt_host` | `str` | `"mosquitto"` |
  | `mqtt_port` | `int` 1..65535 | `1883` |
  | `mqtt_username` | `str` | `"core"` |
  | `mqtt_password` | `str`, `min_length=1` | obligatorio |
  | `go2rtc_url` | `str`; exactamente `http(s)://host[:puerto]`, sin ruta ni query | `"http://go2rtc:1984"` |
  | `voice_url` | igual que `go2rtc_url` | `"http://voice:8081"` |
  | `config_dir` | `Path` | `/config` |
  | `web_dir` | `Path` | `/app/web` |
  | `db_path` | `Path` | `/data/core.sqlite3` |
  | `alert_labels` | `str` separado por comas | `"person,car"` |
  | `alert_min_score` | `float` 0..1 | `0.7` |
  | `alert_cooldown_s` | `int` 0..86400 | `60` |
  | `default_mode` | `Literal["armed_away","night","home"]` | `"home"` |
  | `bot_floor_ttl_s` | `int` 1..600 | `180` |
  | `owner_tts_floor_ttl_s` | `int` 1..600 | `30` |
  | `owner_live_floor_ttl_s` | `int` 1..600 | `300` |
  | `session_ttl_s` | `int` 60..86400 | `3600` |

  Propiedades derivadas (no son campos): `allowed_logins -> frozenset[str]` (recortados, en minúsculas,
  sin vacíos) y `labels -> frozenset[str]` (recortadas, sin vacías).
  Regex: host `^(?=.{1,253}$)[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?(\.[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?)*$`;
  URL interna `https?://[a-z0-9.-]+(:[0-9]{1,5})?` con `fullmatch`.
- `class ConfigError(ValueError)`.
- `load_house_config(config_dir: Path) -> HouseConfig`, con `yaml.safe_load` y tope de 64 KiB por
  archivo. `HouseConfig.cameras: dict[str, Camera]` (`Camera.id`, `.name`, `.audio_sink`,
  `.alert_zones: frozenset[str]`), `HouseConfig.relays: dict[str, Relay]` (`Relay.id`, `.name`,
  `.topic`, `.kind` en `toggle`/`pulse`, `.pulse_s: int | None`), `HouseConfig.phrases: dict[str, str]`;
  los tres conservan el orden del YAML. Levanta `ConfigError` si: falta `cameras.yml`, no hay cámaras,
  el YAML no parsea o no trae el mapa raíz, un id no cumple `^[a-z0-9_]{1,32}$`, `audio_sink` no
  cumple esa misma regex (defecto: el id de la cámara), `alert_zones` no es lista de cadenas, `topic`
  del relé no es **exactamente** `casa/relay/<id>/set`, `kind` no es `toggle`/`pulse`, un `pulse` no
  trae `pulse_s` entero 1..3600, o una frase no tiene 1..200 caracteres. `relays.yml` y `phrases.yml`
  son opcionales (mapa vacío).

`sentinel_core.bus`

- `class BusUnavailable(RuntimeError)`.
- Protocolo `Bus`: propiedad `connected: bool`;
  `async publish(topic: str, payload: Mapping[str, Any], *, retain: bool = False) -> None` (levanta
  `BusUnavailable` si no hay conexión o el broker rechaza); `subscribe(topic, handler)` con
  `handler: Callable[[bytes], Awaitable[None]]`; `on_connect(hook)` con
  `hook: Callable[[], Awaitable[None]]`.
- `class MqttBus` (cumple `Bus`), constructor solo con palabras clave:
  `MqttBus(*, hostname, port, username, password, client_factory=None, sleep=asyncio.sleep,
  backoff_initial_s=1.0, backoff_max_s=30.0)`. `client_factory` es un invocable sin argumentos que
  devuelve un gestor de contexto asíncrono con la interfaz de `aiomqtt.Client`; por defecto crea un
  `aiomqtt.Client` con el host, el puerto, el usuario y la clave recibidos, más
  `identifier="sentinel-core"`, `timeout=10.0` y `keepalive=30`.
- `async MqttBus.run() -> None`, bucle infinito, en este orden por vuelta: entrar al cliente →
  `subscribe(topic, qos=1)` por cada tema registrado → marcar `connected = True` y reiniciar la
  espera a `backoff_initial_s` → `await` de cada `on_connect` en orden de registro → iterar
  `client.messages` entregando `message.payload` al manejador del tema exacto. `aiomqtt.MqttError`
  (al entrar o al iterar) se captura y se registra **sin** datos del broker; siempre (también al
  cancelar) `connected` vuelve a `False`; después `await sleep(espera)` y la espera se duplica hasta
  `backoff_max_s`. Con las esperas 1, 2, 4 (tope 4) y una conexión exitosa en medio, la secuencia
  observada es `[1, 2, 4, 4, 1, 2]`.
- Entrega: se ignora el mensaje si no hay manejador para el tema, si el payload no es
  `bytes`/`bytearray` o si supera 256 KiB. Una excepción del manejador se registra y **no** corta el
  bucle.
- `publish` serializa con `json.dumps(payload, ensure_ascii=False, separators=(",", ":"))`, publica con
  `qos=1` y traduce `aiomqtt.MqttError` a `BusUnavailable`.

`sentinel_core.app`

- `create_app(settings: Settings, *, bus: Bus | None = None, clock: Callable[[], datetime] | None = None,
  http_transport: httpx.AsyncBaseTransport | None = None, tick_interval_s: float = 1.0) -> FastAPI`.
  Construye **todo** de forma inmediata (abre SQLite, carga `/config`, registra suscripciones); no
  depende del `lifespan` para atender peticiones (los tests usan `httpx.ASGITransport`, que no lo
  corre). `bus=None` → crea un `MqttBus` desde `settings`. `clock=None` → `datetime.now(UTC)`.
  `http_transport` se pasa a los clientes `httpx` salientes (Tareas 4 y 5).
- `FastAPI(docs_url=None, redoc_url=None, openapi_url=None)`.
- `app.state.core`: objeto con `settings`, `bus`, `store` (con `ping() -> bool`, que da `False` tras
  cerrar), `async tick() -> None` (ciclo de mantenimiento; en esta tarea puede no hacer nada) y
  `async aclose() -> None` **idempotente** (cierra SQLite y los clientes HTTP).
- `lifespan`: arranca una tarea que cada `tick_interval_s` segundos llama `core.tick()` capturando y
  registrando cualquier excepción (el ciclo no muere), y, solo si el bus lo creó `create_app`,
  una tarea con `MqttBus.run()`. Al salir cancela las tareas, las espera y llama `core.aclose()`.
- Al construir: `bus.on_connect(...)` con un gancho que republica el estado retenido (modo ahora;
  piso desde la Tarea 2).
- Middleware ASGI puro (no `BaseHTTPMiddleware`), el más externo de la app:
  - tope de cuerpo de 64 KiB: `Content-Length` no numérico o mayor → 413 inmediato; sin
    `Content-Length`, envolver `receive` y contar bytes, levantando una subclase de
    `fastapi.HTTPException` con `status_code=413` al pasarse (tiene que ser `HTTPException`: FastAPI
    convierte cualquier otra excepción al leer el cuerpo en un 400);
  - en **toda** respuesta (incluidas 401, 404, 413 y 422): quitar la cabecera `server` y poner, si
    no vienen ya,
    `Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'self'; media-src 'self'; manifest-src 'self'; worker-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'`
    (texto exacto), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`,
    `X-Frame-Options: DENY`, `Permissions-Policy: microphone=(self), camera=(), geolocation=()` y
    `Cache-Control: no-store`;
  - una línea `INFO` por petición en el logger `sentinel_core.http` con método, **ruta sin query**,
    estado y milisegundos. Nunca query string, cabeceras, cookies ni cuerpos.
- `GET /health` → 200 `{"status":"ok"}`, sin auth. `GET /ready` → 200
  `{"status":"ready","db":true,"mqtt":true}` o 503 `{"status":"not_ready","db":...,"mqtt":...}`, sin auth.
- Dependencia Bearer para todo `/api/*`: compara la cabecera `Authorization` completa con
  `"Bearer " + token` usando `hmac.compare_digest` sobre **bytes** (`.encode()`; con `str` no ASCII
  `compare_digest` levanta `TypeError`). Si no coincide → 401 con `WWW-Authenticate: Bearer`.
- `GET /api/state` → `{"mode": <cadena>, "cameras":[{"id","name"}], "relays":[{"id","name","kind"}],
  "phrases":[{"id","text"}]}` en el orden del YAML (la Tarea 2 le agrega `"floor"`).
- `PUT /api/mode`, cuerpo `{"mode": "armed_away"|"night"|"home", "by"?: "telegram"|"pwa"|"api"}` con
  `extra="forbid"` (422 si sobra o falta algo). Persiste en SQLite, publica `sentinel/mode` retenido
  con `{"mode","changed_at","by"}` y devuelve ese objeto. Si MQTT está caído se guarda igual y
  responde 200; el gancho de reconexión lo republica.

`sentinel_core.main`

- `create_production_app() -> FastAPI` = `create_app(Settings())`.
- `run() -> None`: configura `logging` y llama
  `uvicorn.run("sentinel_core.main:create_production_app", factory=True, host="0.0.0.0", port=8080,
  workers=1, access_log=False, proxy_headers=False, server_header=False)`. `access_log=False` es
  obligatorio: el access log de uvicorn escribe la query string, y ahí viaja el token del enlace.
  El `0.0.0.0` es dentro del contenedor (compose publica solo en `127.0.0.1`): lleva
  `# noqa: S104` con ese motivo.

**SQLite (fragmento crítico; `PRAGMA journal_mode=WAL`, `busy_timeout=5000`, conexión en autocommit):**

```sql
CREATE TABLE IF NOT EXISTS kv (key TEXT PRIMARY KEY, value TEXT NOT NULL);
CREATE TABLE IF NOT EXISTS alerts (
    alert_id TEXT PRIMARY KEY,
    event_id TEXT NOT NULL UNIQUE,
    camera TEXT NOT NULL,
    label TEXT NOT NULL,
    zones TEXT NOT NULL,
    score REAL NOT NULL,
    mode TEXT NOT NULL,
    created_at TEXT NOT NULL,
    created_ts REAL NOT NULL,
    has_snapshot INTEGER NOT NULL,
    status TEXT NOT NULL DEFAULT 'open',
    clip_ready INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS alerts_camera_ts ON alerts (camera, created_ts);
CREATE TABLE IF NOT EXISTS link_tokens (
    nonce TEXT PRIMARY KEY,
    expires_ts REAL NOT NULL,
    used INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE IF NOT EXISTS relay_offs (relay_id TEXT PRIMARY KEY, off_ts REAL NOT NULL);
```

Siempre con parámetros `?`; nunca se interpola texto en SQL. `kv` guarda el modo (`mode`) y la
generación del piso (`floor_generation`).

**Tests (escribirlos primero, exactos):**

`services/core/tests/conftest.py`:

```python
"""Dobles compartidos: reloj, bus MQTT en memoria y servicios HTTP vecinos."""

from __future__ import annotations

import json
from collections.abc import AsyncIterator, Awaitable, Callable, Mapping
from datetime import UTC, datetime, timedelta
from pathlib import Path
from typing import Any

import httpx
import pytest
from fastapi import FastAPI

from sentinel_core.app import create_app
from sentinel_core.bus import BusUnavailable
from sentinel_core.config import Settings

INTERNO = "interno-" + "a" * 40
CLAVE_ENLACES = "enlaces-" + "b" * 40
AUTH = {"Authorization": f"Bearer {INTERNO}"}
OWNER = {"Tailscale-User-Login": "cesar@example.com"}
EVENT_ID = "1607123955.475377-mxklsc"

CAMERAS_YML = """
cameras:
  porton:
    name: "Portón"
    audio_sink: porton
    alert_zones: [porton, antejardin]
  patio:
    name: "Patio"
    audio_sink: parlante_patio
    alert_zones: [patio]
"""
RELAYS_YML = """
relays:
  luz_patio: {name: "Luz patio", topic: "casa/relay/luz_patio/set", kind: toggle}
  sirena:    {name: "Sirena",    topic: "casa/relay/sirena/set",    kind: pulse, pulse_s: 30}
"""
PHRASES_YML = """
phrases:
  paquete: "Hola, deja el paquete en la reja, gracias."
  retirese: "Propiedad monitoreada, por favor retírese."
"""


class FakeClock:
    def __init__(self) -> None:
        self.now = datetime(2026, 11, 22, 3, 10, 0, tzinfo=UTC)

    def __call__(self) -> datetime:
        return self.now

    def advance(self, seconds: float) -> None:
        self.now += timedelta(seconds=seconds)


class FakeBus:
    """Broker en memoria: guarda lo publicado y entrega mensajes a los suscriptores."""

    def __init__(self) -> None:
        self.connected = True
        self.published: list[tuple[str, dict[str, Any], bool]] = []
        self.failing: set[str] = set()
        self._handlers: dict[str, Callable[[bytes], Awaitable[None]]] = {}
        self._hooks: list[Callable[[], Awaitable[None]]] = []

    async def publish(
        self, topic: str, payload: Mapping[str, Any], *, retain: bool = False
    ) -> None:
        if not self.connected or topic in self.failing:
            raise BusUnavailable("doble desconectado")
        self.published.append((topic, json.loads(json.dumps(payload)), retain))

    def subscribe(self, topic: str, handler: Callable[[bytes], Awaitable[None]]) -> None:
        self._handlers[topic] = handler

    def on_connect(self, hook: Callable[[], Awaitable[None]]) -> None:
        self._hooks.append(hook)

    async def deliver(self, topic: str, payload: Any) -> None:
        raw = payload if isinstance(payload, bytes) else json.dumps(payload).encode()
        await self._handlers[topic](raw)

    async def reconnect(self) -> None:
        self.connected = True
        for hook in self._hooks:
            await hook()

    def on(self, topic: str) -> list[dict[str, Any]]:
        return [payload for name, payload, _ in self.published if name == topic]

    def retained(self, topic: str) -> list[bool]:
        return [retain for name, _, retain in self.published if name == topic]


class Upstream:
    """Doble de voice y go2rtc detrás de httpx.MockTransport."""

    def __init__(self) -> None:
        self.requests: list[httpx.Request] = []
        self.voice_status = 202
        self.go2rtc_status = 201
        self.go2rtc_answer = b"v=0\r\no=- 1 1 IN IP4 0.0.0.0\r\ns=answer\r\n"
        self.error: Exception | None = None

    def handler(self, request: httpx.Request) -> httpx.Response:
        self.requests.append(request)
        if self.error is not None:
            raise self.error
        if request.url.host == "voice":
            return httpx.Response(
                self.voice_status, json={"utterance_id": "u1", "cached": True, "synth_ms": 0}
            )
        if request.url.host == "go2rtc":
            return httpx.Response(
                self.go2rtc_status,
                content=self.go2rtc_answer,
                headers={"Content-Type": "application/sdp"},
            )
        return httpx.Response(599)


def frigate_event(kind: str = "new", **after: Any) -> dict[str, Any]:
    """Mensaje de frigate/events con la forma oficial, recortado a lo que mira el núcleo."""
    body: dict[str, Any] = {
        "id": EVENT_ID,
        "camera": "porton",
        "label": "person",
        "sub_label": None,
        "score": 0.87,
        "top_score": 0.95,
        "false_positive": False,
        "start_time": 1607123955.475377,
        "end_time": None,
        "current_zones": ["porton"],
        "entered_zones": ["porton"],
        "has_snapshot": True,
        "has_clip": False,
        "stationary": False,
    }
    body.update(after)
    return {"type": kind, "before": dict(body), "after": body}


@pytest.fixture
def config_dir(tmp_path: Path) -> Path:
    path = tmp_path / "config"
    path.mkdir()
    (path / "cameras.yml").write_text(CAMERAS_YML, encoding="utf-8")
    (path / "relays.yml").write_text(RELAYS_YML, encoding="utf-8")
    (path / "phrases.yml").write_text(PHRASES_YML, encoding="utf-8")
    return path


@pytest.fixture
def web_dir(tmp_path: Path) -> Path:
    path = tmp_path / "web"
    (path / "assets").mkdir(parents=True)
    (path / "index.html").write_text("<!doctype html><title>Mi Casa</title>", encoding="utf-8")
    (path / "live.html").write_text("<!doctype html><title>En vivo</title>", encoding="utf-8")
    (path / "assets" / "app.js").write_text("console.log('ok');", encoding="utf-8")
    (path / "manifest.webmanifest").write_text('{"name":"Mi Casa"}', encoding="utf-8")
    (path / ".secreto").write_text("no servir", encoding="utf-8")
    (tmp_path / "fuera.txt").write_text("fuera de web", encoding="utf-8")
    return path


def make_settings(tmp_path: Path, config_dir: Path, web_dir: Path, **extra: Any) -> Settings:
    values: dict[str, Any] = {
        "sentinel_internal_token": INTERNO,
        "sentinel_link_secret": CLAVE_ENLACES,
        "pwa_host": "xeon-x99.tail1234.ts.net",
        "pwa_allowed_logins": "cesar@example.com, Otra@Example.com",
        "mqtt_password": "clave-de-prueba",
        "config_dir": config_dir,
        "web_dir": web_dir,
        "db_path": tmp_path / "core.sqlite3",
    }
    values.update(extra)
    return Settings(**values)


@pytest.fixture
def settings(tmp_path: Path, config_dir: Path, web_dir: Path) -> Settings:
    return make_settings(tmp_path, config_dir, web_dir)


@pytest.fixture
def clock() -> FakeClock:
    return FakeClock()


@pytest.fixture
def bus() -> FakeBus:
    return FakeBus()


@pytest.fixture
def upstream() -> Upstream:
    return Upstream()


@pytest.fixture
async def app(
    settings: Settings, bus: FakeBus, clock: FakeClock, upstream: Upstream
) -> AsyncIterator[FastAPI]:
    application = create_app(
        settings, bus=bus, clock=clock, http_transport=httpx.MockTransport(upstream.handler)
    )
    yield application
    await application.state.core.aclose()


@pytest.fixture
async def client(app: FastAPI) -> AsyncIterator[httpx.AsyncClient]:
    transport = httpx.ASGITransport(app=app)
    async with httpx.AsyncClient(transport=transport, base_url="https://core.test") as http:
        yield http
```

`services/core/tests/test_config.py`:

```python
from __future__ import annotations

from pathlib import Path

import pytest
from pydantic import ValidationError

from conftest import make_settings
from sentinel_core.config import ConfigError, Settings, load_house_config


def test_carga_camaras_reles_y_frases(config_dir: Path) -> None:
    house = load_house_config(config_dir)
    assert set(house.cameras) == {"porton", "patio"}
    assert house.cameras["porton"].name == "Portón"
    assert house.cameras["porton"].alert_zones == frozenset({"porton", "antejardin"})
    assert house.cameras["patio"].audio_sink == "parlante_patio"
    assert house.relays["sirena"].kind == "pulse"
    assert house.relays["sirena"].pulse_s == 30
    assert house.relays["luz_patio"].topic == "casa/relay/luz_patio/set"
    assert house.phrases["paquete"].startswith("Hola")


def test_reles_y_frases_son_opcionales(config_dir: Path) -> None:
    (config_dir / "relays.yml").unlink()
    (config_dir / "phrases.yml").unlink()
    house = load_house_config(config_dir)
    assert house.relays == {}
    assert house.phrases == {}


@pytest.mark.parametrize(
    ("archivo", "contenido"),
    [
        ("cameras.yml", "cameras: {}"),
        ("cameras.yml", "cameras:\n  'Portón Malo': {name: x, alert_zones: []}"),
        ("cameras.yml", "cameras:\n  porton: {name: x, alert_zones: nada}"),
        ("cameras.yml", "cameras:\n  porton: {name: x, audio_sink: '../otro'}"),
        ("cameras.yml", "esto: [no, es, el, mapa"),
        ("relays.yml", "relays:\n  luz: {name: Luz, topic: 'casa/relay/otro/set', kind: toggle}"),
        ("relays.yml", "relays:\n  luz: {name: Luz, topic: 'casa/#', kind: toggle}"),
        ("relays.yml", "relays:\n  luz: {name: Luz, topic: 'casa/relay/luz/set', kind: laser}"),
        ("relays.yml", "relays:\n  sir: {name: S, topic: 'casa/relay/sir/set', kind: pulse}"),
        (
            "relays.yml",
            "relays:\n  sir: {name: S, topic: 'casa/relay/sir/set', kind: pulse, pulse_s: 99999}",
        ),
        ("phrases.yml", "phrases:\n  larga: '" + "x" * 201 + "'"),
        ("phrases.yml", "phrases:\n  'ID MALO': 'hola'"),
    ],
)
def test_configuracion_invalida_se_rechaza(config_dir: Path, archivo: str, contenido: str) -> None:
    (config_dir / archivo).write_text(contenido, encoding="utf-8")
    with pytest.raises(ConfigError):
        load_house_config(config_dir)


def test_falta_cameras_yml(tmp_path: Path) -> None:
    with pytest.raises(ConfigError):
        load_house_config(tmp_path)


def test_settings_derivados(tmp_path: Path, config_dir: Path, web_dir: Path) -> None:
    settings = make_settings(tmp_path, config_dir, web_dir)
    assert settings.allowed_logins == frozenset({"cesar@example.com", "otra@example.com"})
    assert settings.labels == frozenset({"person", "car"})
    assert settings.alert_min_score == 0.7
    assert settings.alert_cooldown_s == 60
    assert settings.default_mode == "home"
    assert settings.go2rtc_url == "http://go2rtc:1984"
    assert settings.voice_url == "http://voice:8081"


@pytest.mark.parametrize(
    "cambio",
    [
        {"sentinel_internal_token": "corto"},
        {"sentinel_link_secret": "x" * 31},
        {"pwa_host": "https://casa.example"},
        {"pwa_host": "casa.example/ruta"},
        {"go2rtc_url": "http://go2rtc:1984/api?x=1"},
        {"voice_url": "voice:8081"},
        {"default_mode": "vacaciones"},
        {"alert_min_score": 1.5},
        {"mqtt_password": ""},
    ],
)
def test_settings_invalidos(
    tmp_path: Path, config_dir: Path, web_dir: Path, cambio: dict[str, str]
) -> None:
    with pytest.raises(ValidationError):
        make_settings(tmp_path, config_dir, web_dir, **cambio)


def test_settings_lee_solo_el_entorno(monkeypatch: pytest.MonkeyPatch, tmp_path: Path) -> None:
    monkeypatch.chdir(tmp_path)
    (tmp_path / ".env").write_text("PWA_HOST=desde-archivo.example\n", encoding="utf-8")
    monkeypatch.setenv("SENTINEL_INTERNAL_TOKEN", "e" * 32)
    monkeypatch.setenv("SENTINEL_LINK_SECRET", "f" * 32)
    monkeypatch.setenv("MQTT_PASSWORD", "clave")
    monkeypatch.delenv("PWA_HOST", raising=False)
    with pytest.raises(ValidationError):
        Settings()  # type: ignore[call-arg]
    monkeypatch.setenv("PWA_HOST", "casa.example")
    assert Settings().pwa_host == "casa.example"  # type: ignore[call-arg]
```

`services/core/tests/test_bus.py`:

```python
from __future__ import annotations

import asyncio
import json
from collections.abc import AsyncIterator
from types import SimpleNamespace
from typing import Any

import aiomqtt
import pytest

from sentinel_core.bus import BusUnavailable, MqttBus


class Detener(Exception):
    """Corta el bucle infinito de MqttBus.run() desde el doble de sleep."""


class ClienteFalso:
    def __init__(self, mensajes: list[Any], *, falla_al_entrar: bool = False) -> None:
        self._mensajes = mensajes
        self._falla_al_entrar = falla_al_entrar
        self.suscripciones: list[tuple[str, int]] = []
        self.publicados: list[tuple[str, str, int, bool]] = []
        self.falla_al_publicar = False

    async def __aenter__(self) -> ClienteFalso:
        if self._falla_al_entrar:
            raise aiomqtt.MqttError("broker caido")
        return self

    async def __aexit__(self, *exc: object) -> None:
        return None

    async def subscribe(self, topic: str, qos: int = 0) -> None:
        self.suscripciones.append((topic, qos))

    async def publish(self, topic: str, payload: str, qos: int = 0, retain: bool = False) -> None:
        if self.falla_al_publicar:
            raise aiomqtt.MqttError("sin conexion")
        self.publicados.append((topic, payload, qos, retain))

    @property
    def messages(self) -> AsyncIterator[Any]:
        return self._iterar()

    async def _iterar(self) -> AsyncIterator[Any]:
        for mensaje in self._mensajes:
            yield mensaje
        raise aiomqtt.MqttError("conexion perdida")


def mensaje(topic: str, payload: Any) -> SimpleNamespace:
    return SimpleNamespace(topic=topic, payload=payload)


def bus_con(clientes: list[ClienteFalso], esperas: list[float], tope: int) -> MqttBus:
    pendientes = iter(clientes)

    async def dormir(segundos: float) -> None:
        esperas.append(segundos)
        if len(esperas) >= tope:
            raise Detener

    return MqttBus(
        hostname="mosquitto",
        port=1883,
        username="core",
        password="clave",
        client_factory=lambda: next(pendientes),
        sleep=dormir,
        backoff_initial_s=1.0,
        backoff_max_s=4.0,
    )


async def test_publicar_sin_conexion_falla() -> None:
    bus = bus_con([], [], 1)
    assert bus.connected is False
    with pytest.raises(BusUnavailable):
        await bus.publish("sentinel/mode", {"mode": "home"}, retain=True)


async def test_conecta_suscribe_avisa_y_entrega() -> None:
    recibidos: list[bytes] = []
    vistos: list[bool] = []
    cliente = ClienteFalso(
        [
            mensaje("frigate/events", b'{"type":"new"}'),
            mensaje("otro/tema", b"ignorado"),
            mensaje("frigate/events", "texto, no bytes"),
            mensaje("frigate/events", b"x" * (256 * 1024 + 1)),
        ]
    )
    esperas: list[float] = []
    bus = bus_con([cliente], esperas, 1)

    async def manejador(raw: bytes) -> None:
        recibidos.append(raw)
        await bus.publish("sentinel/alerts/new", {"camara": "portón"})

    async def al_conectar() -> None:
        vistos.append(bus.connected)
        await bus.publish("sentinel/mode", {"mode": "home"}, retain=True)

    bus.subscribe("frigate/events", manejador)
    bus.on_connect(al_conectar)
    with pytest.raises(Detener):
        await bus.run()

    assert cliente.suscripciones == [("frigate/events", 1)]
    assert vistos == [True]
    assert recibidos == [b'{"type":"new"}']
    assert cliente.publicados[0] == ("sentinel/mode", '{"mode":"home"}', 1, True)
    topic, cuerpo, qos, retenido = cliente.publicados[1]
    assert (topic, qos, retenido) == ("sentinel/alerts/new", 1, False)
    assert json.loads(cuerpo) == {"camara": "portón"}
    assert bus.connected is False


async def test_reconecta_con_espera_creciente_y_tope() -> None:
    clientes = [
        ClienteFalso([], falla_al_entrar=True),
        ClienteFalso([], falla_al_entrar=True),
        ClienteFalso([], falla_al_entrar=True),
        ClienteFalso([], falla_al_entrar=True),
        ClienteFalso([mensaje("frigate/events", b"{}")]),
        ClienteFalso([], falla_al_entrar=True),
    ]
    esperas: list[float] = []
    recibidos: list[bytes] = []
    bus = bus_con(clientes, esperas, 6)

    async def manejador(raw: bytes) -> None:
        recibidos.append(raw)

    bus.subscribe("frigate/events", manejador)
    with pytest.raises(Detener):
        await bus.run()

    assert esperas == [1.0, 2.0, 4.0, 4.0, 1.0, 2.0]
    assert recibidos == [b"{}"]
    assert clientes[4].suscripciones == [("frigate/events", 1)]


async def test_un_manejador_que_falla_no_tumba_el_bucle() -> None:
    cliente = ClienteFalso([mensaje("frigate/events", b"1"), mensaje("frigate/events", b"2")])
    vistos: list[bytes] = []
    bus = bus_con([cliente], [], 1)

    async def manejador(raw: bytes) -> None:
        vistos.append(raw)
        raise RuntimeError("defecto del manejador")

    bus.subscribe("frigate/events", manejador)
    with pytest.raises(Detener):
        await bus.run()
    assert vistos == [b"1", b"2"]


async def test_error_del_broker_al_publicar_es_bus_unavailable() -> None:
    cliente = ClienteFalso([mensaje("frigate/events", b"1")])
    cliente.falla_al_publicar = True
    errores: list[type[Exception]] = []
    bus = bus_con([cliente], [], 1)

    async def manejador(_: bytes) -> None:
        try:
            await bus.publish("sentinel/alerts/new", {})
        except BusUnavailable as exc:
            errores.append(type(exc))

    bus.subscribe("frigate/events", manejador)
    with pytest.raises(Detener):
        await bus.run()
    assert errores == [BusUnavailable]


async def test_cancelar_run_deja_el_bus_desconectado() -> None:
    entrado = asyncio.Event()

    class ClienteEterno(ClienteFalso):
        async def _iterar(self) -> AsyncIterator[Any]:
            entrado.set()
            await asyncio.Event().wait()
            yield None

    bus = bus_con([ClienteEterno([])], [], 1)
    tarea = asyncio.create_task(bus.run())
    await asyncio.wait_for(entrado.wait(), timeout=2)
    assert bus.connected is True
    tarea.cancel()
    with pytest.raises(asyncio.CancelledError):
        await tarea
    assert bus.connected is False
```

`services/core/tests/test_http_base.py`:

```python
from __future__ import annotations

from collections.abc import AsyncIterator

import httpx
import pytest
from fastapi import FastAPI

from conftest import AUTH, INTERNO, FakeBus, FakeClock

CSP = (
    "default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; "
    "font-src 'self'; connect-src 'self'; media-src 'self'; manifest-src 'self'; "
    "worker-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'"
)


async def test_health_sin_credenciales(client: httpx.AsyncClient) -> None:
    respuesta = await client.get("/health")
    assert respuesta.status_code == 200
    assert respuesta.json() == {"status": "ok"}


async def test_ready_refleja_mqtt(client: httpx.AsyncClient, bus: FakeBus) -> None:
    listo = await client.get("/ready")
    assert listo.status_code == 200
    assert listo.json() == {"status": "ready", "db": True, "mqtt": True}
    bus.connected = False
    caido = await client.get("/ready")
    assert caido.status_code == 503
    assert caido.json() == {"status": "not_ready", "db": True, "mqtt": False}


@pytest.mark.parametrize("ruta", ["/health", "/ready", "/api/state", "/no-existe"])
async def test_cabeceras_de_seguridad_en_toda_respuesta(
    client: httpx.AsyncClient, ruta: str
) -> None:
    respuesta = await client.get(ruta)
    assert respuesta.headers["content-security-policy"] == CSP
    assert "unsafe-inline" not in respuesta.headers["content-security-policy"]
    assert respuesta.headers["x-content-type-options"] == "nosniff"
    assert respuesta.headers["referrer-policy"] == "no-referrer"
    assert respuesta.headers["x-frame-options"] == "DENY"
    assert respuesta.headers["cache-control"] == "no-store"
    assert "server" not in respuesta.headers


@pytest.mark.parametrize("ruta", ["/docs", "/redoc", "/openapi.json"])
async def test_openapi_apagado(client: httpx.AsyncClient, ruta: str) -> None:
    respuesta = await client.get(ruta, headers=AUTH)
    assert respuesta.status_code in (401, 404)
    assert "swagger" not in respuesta.text.lower()
    assert "openapi" not in respuesta.text.lower()


@pytest.mark.parametrize(
    "cabeceras",
    [
        {},
        {"Authorization": INTERNO},
        {"Authorization": f"Basic {INTERNO}"},
        {"Authorization": f"Bearer {INTERNO}x"},
        {"Authorization": f"Bearer {INTERNO[:-1]}"},
        {"Authorization": "Bearer "},
        {"Authorization": f"bearer {INTERNO}"},
        {"Authorization": "Bearer ñandú-no-ascii"},
    ],
)
async def test_api_interna_exige_bearer(
    client: httpx.AsyncClient, cabeceras: dict[str, str]
) -> None:
    crudas = [(k.encode(), v.encode("utf-8")) for k, v in cabeceras.items()]
    for metodo, ruta in [("GET", "/api/state"), ("PUT", "/api/mode")]:
        respuesta = await client.request(metodo, ruta, headers=crudas, json={"mode": "night"})
        assert respuesta.status_code == 401, (metodo, ruta, cabeceras)
        assert respuesta.headers["www-authenticate"] == "Bearer"


async def test_estado_inicial(client: httpx.AsyncClient) -> None:
    respuesta = await client.get("/api/state", headers=AUTH)
    assert respuesta.status_code == 200
    cuerpo = respuesta.json()
    assert cuerpo["mode"] == "home"
    assert cuerpo["cameras"] == [
        {"id": "porton", "name": "Portón"},
        {"id": "patio", "name": "Patio"},
    ]
    assert cuerpo["relays"] == [
        {"id": "luz_patio", "name": "Luz patio", "kind": "toggle"},
        {"id": "sirena", "name": "Sirena", "kind": "pulse"},
    ]
    assert cuerpo["phrases"][0] == {
        "id": "paquete",
        "text": "Hola, deja el paquete en la reja, gracias.",
    }


async def test_cambiar_modo_persiste_y_publica_retenido(
    client: httpx.AsyncClient, bus: FakeBus, clock: FakeClock
) -> None:
    clock.advance(5)
    respuesta = await client.put(
        "/api/mode", headers=AUTH, json={"mode": "night", "by": "telegram"}
    )
    assert respuesta.status_code == 200
    esperado = {"mode": "night", "changed_at": "2026-11-22T03:10:05Z", "by": "telegram"}
    assert respuesta.json() == esperado
    assert bus.on("sentinel/mode") == [esperado]
    assert bus.retained("sentinel/mode") == [True]
    estado = await client.get("/api/state", headers=AUTH)
    assert estado.json()["mode"] == "night"


async def test_by_por_defecto_es_api_y_todos_los_modos_valen(client: httpx.AsyncClient) -> None:
    for modo in ("armed_away", "night", "home", "armed_away"):
        respuesta = await client.put("/api/mode", headers=AUTH, json={"mode": modo})
        assert respuesta.status_code == 200
        assert respuesta.json()["mode"] == modo
        assert respuesta.json()["by"] == "api"


async def test_mismo_modo_no_cambia_la_marca_de_tiempo(
    client: httpx.AsyncClient, clock: FakeClock
) -> None:
    primera = await client.put("/api/mode", headers=AUTH, json={"mode": "night", "by": "pwa"})
    clock.advance(120)
    segunda = await client.put("/api/mode", headers=AUTH, json={"mode": "night", "by": "telegram"})
    assert segunda.json() == primera.json()


@pytest.mark.parametrize(
    "cuerpo",
    [
        {"mode": "vacaciones"},
        {"mode": "night", "by": "intruso"},
        {"mode": "night", "extra": 1},
        {"by": "api"},
        {},
    ],
)
async def test_modo_invalido_422(
    client: httpx.AsyncClient, bus: FakeBus, cuerpo: dict[str, object]
) -> None:
    respuesta = await client.put("/api/mode", headers=AUTH, json=cuerpo)
    assert respuesta.status_code == 422
    assert bus.on("sentinel/mode") == []


async def test_modo_se_guarda_aunque_mqtt_este_caido_y_se_republica_al_reconectar(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    bus.connected = False
    respuesta = await client.put("/api/mode", headers=AUTH, json={"mode": "armed_away"})
    assert respuesta.status_code == 200
    assert bus.on("sentinel/mode") == []
    await bus.reconnect()
    assert [m["mode"] for m in bus.on("sentinel/mode")] == ["armed_away"]
    assert bus.retained("sentinel/mode") == [True]


async def test_el_modo_sobrevive_al_reinicio(
    client: httpx.AsyncClient, app: FastAPI, bus: FakeBus, clock: FakeClock
) -> None:
    from sentinel_core.app import create_app

    await client.put("/api/mode", headers=AUTH, json={"mode": "night"})
    otra = create_app(app.state.core.settings, bus=FakeBus(), clock=clock)
    try:
        transporte = httpx.ASGITransport(app=otra)
        async with httpx.AsyncClient(transport=transporte, base_url="https://core.test") as http:
            estado = await http.get("/api/state", headers=AUTH)
        assert estado.json()["mode"] == "night"
    finally:
        await otra.state.core.aclose()


async def test_cuerpo_declarado_grande_413(client: httpx.AsyncClient) -> None:
    respuesta = await client.put(
        "/api/mode", headers=AUTH, content=b'{"mode":"night","x":"' + b"a" * 70000 + b'"}'
    )
    assert respuesta.status_code == 413
    assert respuesta.headers["x-content-type-options"] == "nosniff"


async def test_cuerpo_en_trozos_grande_413(client: httpx.AsyncClient) -> None:
    async def trozos() -> AsyncIterator[bytes]:
        yield b'{"mode":"night","x":"'
        for _ in range(70):
            yield b"a" * 1024
        yield b'"}'

    respuesta = await client.put(
        "/api/mode", headers={**AUTH, "Content-Type": "application/json"}, content=trozos()
    )
    assert respuesta.status_code == 413


async def test_content_length_no_numerico_413(app: FastAPI) -> None:
    enviados: list[dict[str, object]] = []

    async def recibir() -> dict[str, object]:
        return {"type": "http.request", "body": b"", "more_body": False}

    async def enviar(mensaje: dict[str, object]) -> None:
        enviados.append(mensaje)

    alcance = {
        "type": "http",
        "asgi": {"version": "3.0"},
        "http_version": "1.1",
        "method": "PUT",
        "scheme": "https",
        "path": "/api/mode",
        "raw_path": b"/api/mode",
        "query_string": b"",
        "root_path": "",
        "headers": [(b"content-length", b"abc")],
        "client": ("127.0.0.1", 1),
        "server": ("core.test", 443),
    }
    await app(alcance, recibir, enviar)
    assert enviados[0]["status"] == 413
```

**Verificación (desde la raíz del worktree):**

1. Tras crear `pyproject.toml`, `.gitignore` y los cuatro archivos de tests, y correr
   `cd services/core && uv lock`, el rojo:
   `bash $S/verificar.sh core 1 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_config.py tests/test_bus.py tests/test_http_base.py'`
   → falla al importar `sentinel_core.app` (`ModuleNotFoundError`); `verificar.sh` sale 0.
2. Verde:
   `bash $S/verificar.sh core 1 'cd services/core && uv lock --check && uv run --extra dev pytest -q tests/test_config.py tests/test_bus.py tests/test_http_base.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
   → `63 passed`, `All checks passed!`, `... files already formatted`,
   `Success: no issues found in N source files`; salida 0.

**Criterios de aceptación:** los 63 tests pasan sin tocarlos; `uv.lock` versionado y coherente
(`uv lock --check`); `mypy --strict` y `ruff` limpios; ningún secreto ni `.env` en el repo.

**Commit:** `git add -- services/core && git commit --only -m "Agrega el esqueleto de sentinel-core: configuración, SQLite, bus MQTT y modo" -- services/core`

## Tarea 2: Árbitro del piso de audio

**Archivos:** módulo(s) nuevos en `services/core/src/sentinel_core/` para el árbitro; se amplían la
app y `core`; `services/core/tests/test_floor.py` (exacto, abajo).

**Contratos:**

- Estado `{"holder":"idle"|"bot"|"owner","generation":int,"camera":str|null,"expires_at":"<ISO8601Z>"|null}`.
  `app.state.core.floor.snapshot() -> dict` devuelve exactamente ese diccionario.
- Todas las operaciones del piso corren bajo **un mismo `asyncio.Lock`** y, antes de decidir, aplican
  el vencimiento si `ahora >= expires_at`. Reglas de la decisión 3 del diagnóstico. Orden dentro del
  candado al tomar: comprobar vencimiento → guarda `bot` contra `owner` (levanta el conflicto sin
  cambiar ni publicar nada) → nuevo titular, cámara, `expires_at = ahora + ttl_s` → generación + 1
  persistida en `kv` → publicar `sentinel/audio/floor` retenido → si el anterior era `bot` y el nuevo
  es `owner`, publicar `sentinel/agent/control` `stop` (no retenido).
- La publicación del piso y del `stop` es de mejor esfuerzo: `BusUnavailable` se traga (el estado
  queda guardado y el gancho de reconexión republica el piso retenido).
- `core.tick()` aplica el vencimiento: piso → `idle`, cámara y `expires_at` `null`, generación + 1,
  publicado retenido. Un piso ya `idle` no vuelve a subir la generación.
- Arranque: `generation = (persistida o 0) + 1`, titular `idle`. El gancho `on_connect` publica modo
  y piso.
- `POST /api/audio/floor/acquire` (Bearer), cuerpo `{"holder":"bot"|"owner","camera":<regex de id>,
  "ttl_s":1..600}` con `extra="forbid"`; cámara no declarada en `cameras.yml` → 422; → 200 `<floor>`
  o 409.
- `POST /api/audio/floor/release` (Bearer), cuerpo `{"holder":"bot"|"owner","generation":int>=0}`
  con `extra="forbid"` → 200 `<floor>` o 409.
- `GET /api/state` incluye `"floor": <floor>`.

**Test (escribirlo primero, exacto)** — `services/core/tests/test_floor.py`:

```python
from __future__ import annotations

import asyncio
from typing import Any

import httpx
import pytest
from fastapi import FastAPI

from conftest import AUTH, FakeBus, FakeClock

ACQUIRE = "/api/audio/floor/acquire"
RELEASE = "/api/audio/floor/release"
FLOOR = "sentinel/audio/floor"
CONTROL = "sentinel/agent/control"


async def tomar(
    client: httpx.AsyncClient, holder: str, camera: str = "porton", ttl_s: int = 60
) -> httpx.Response:
    return await client.post(
        ACQUIRE, headers=AUTH, json={"holder": holder, "camera": camera, "ttl_s": ttl_s}
    )


async def soltar(client: httpx.AsyncClient, holder: str, generation: int) -> httpx.Response:
    return await client.post(
        RELEASE, headers=AUTH, json={"holder": holder, "generation": generation}
    )


async def piso(client: httpx.AsyncClient) -> dict[str, Any]:
    estado = await client.get("/api/state", headers=AUTH)
    cuerpo: dict[str, Any] = estado.json()["floor"]
    return cuerpo


async def test_piso_inicial_idle(client: httpx.AsyncClient) -> None:
    inicial = await piso(client)
    assert inicial["holder"] == "idle"
    assert inicial["camera"] is None
    assert inicial["expires_at"] is None
    assert isinstance(inicial["generation"], int)
    assert inicial["generation"] >= 1


async def test_idle_a_bot_publica_retenido(client: httpx.AsyncClient, bus: FakeBus) -> None:
    g0 = (await piso(client))["generation"]
    respuesta = await tomar(client, "bot", ttl_s=60)
    assert respuesta.status_code == 200
    esperado = {
        "holder": "bot",
        "generation": g0 + 1,
        "camera": "porton",
        "expires_at": "2026-11-22T03:11:00Z",
    }
    assert respuesta.json() == esperado
    assert bus.on(FLOOR) == [esperado]
    assert bus.retained(FLOOR) == [True]
    assert await piso(client) == esperado
    assert bus.on(CONTROL) == []


async def test_idle_a_owner(client: httpx.AsyncClient, bus: FakeBus) -> None:
    g0 = (await piso(client))["generation"]
    respuesta = await tomar(client, "owner", camera="patio", ttl_s=600)
    assert respuesta.status_code == 200
    assert respuesta.json()["holder"] == "owner"
    assert respuesta.json()["camera"] == "patio"
    assert respuesta.json()["generation"] == g0 + 1
    assert respuesta.json()["expires_at"] == "2026-11-22T03:20:00Z"
    assert bus.on(CONTROL) == []


async def test_owner_expropia_a_bot_sube_generacion_y_para_al_agente(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    del_bot = (await tomar(client, "bot", camera="patio")).json()
    del_dueno = await tomar(client, "owner", camera="porton")
    assert del_dueno.status_code == 200
    assert del_dueno.json()["holder"] == "owner"
    assert del_dueno.json()["generation"] == del_bot["generation"] + 1
    assert bus.on(CONTROL) == [
        {
            "action": "stop",
            "camera": "patio",
            "alert_id": None,
            "generation": del_dueno.json()["generation"],
        }
    ]
    assert [m["holder"] for m in bus.on(FLOOR)] == ["bot", "owner"]


async def test_bot_no_expropia_a_owner_409(client: httpx.AsyncClient, bus: FakeBus) -> None:
    del_dueno = (await tomar(client, "owner")).json()
    publicados = len(bus.published)
    rechazo = await tomar(client, "bot")
    assert rechazo.status_code == 409
    assert await piso(client) == del_dueno
    assert len(bus.published) == publicados


async def test_bot_sobre_bot_y_owner_sobre_owner_suben_generacion(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    b1 = (await tomar(client, "bot", camera="porton")).json()
    b2 = (await tomar(client, "bot", camera="patio")).json()
    assert b2["generation"] == b1["generation"] + 1
    assert b2["camera"] == "patio"
    o1 = (await tomar(client, "owner")).json()
    o2 = (await tomar(client, "owner", ttl_s=120)).json()
    assert o2["generation"] == o1["generation"] + 1
    assert o2["expires_at"] == "2026-11-22T03:12:00Z"
    assert len(bus.on(CONTROL)) == 1


async def test_soltar_con_generacion_vigente(client: httpx.AsyncClient, bus: FakeBus) -> None:
    tomado = (await tomar(client, "bot")).json()
    respuesta = await soltar(client, "bot", tomado["generation"])
    assert respuesta.status_code == 200
    esperado = {
        "holder": "idle",
        "generation": tomado["generation"] + 1,
        "camera": None,
        "expires_at": None,
    }
    assert respuesta.json() == esperado
    assert bus.on(FLOOR)[-1] == esperado
    assert bus.retained(FLOOR) == [True, True]


async def test_soltar_con_generacion_vieja_409(client: httpx.AsyncClient, bus: FakeBus) -> None:
    del_bot = (await tomar(client, "bot")).json()
    del_dueno = (await tomar(client, "owner")).json()
    publicados = len(bus.published)
    rechazo = await soltar(client, "bot", del_bot["generation"])
    assert rechazo.status_code == 409
    assert await piso(client) == del_dueno
    assert len(bus.published) == publicados


async def test_soltar_con_generacion_futura_o_titular_ajeno_409(client: httpx.AsyncClient) -> None:
    del_dueno = (await tomar(client, "owner")).json()
    assert (await soltar(client, "owner", del_dueno["generation"] + 1)).status_code == 409
    assert (await soltar(client, "bot", del_dueno["generation"])).status_code == 409
    assert await piso(client) == del_dueno


async def test_soltar_estando_idle_409(client: httpx.AsyncClient) -> None:
    inicial = await piso(client)
    assert (await soltar(client, "owner", inicial["generation"])).status_code == 409
    assert (await soltar(client, "bot", inicial["generation"])).status_code == 409
    assert await piso(client) == inicial


async def test_no_se_suelta_dos_veces(client: httpx.AsyncClient) -> None:
    tomado = (await tomar(client, "owner")).json()
    assert (await soltar(client, "owner", tomado["generation"])).status_code == 200
    assert (await soltar(client, "owner", tomado["generation"])).status_code == 409


async def test_vence_por_ttl_en_el_ciclo_de_mantenimiento(
    client: httpx.AsyncClient, app: FastAPI, bus: FakeBus, clock: FakeClock
) -> None:
    tomado = (await tomar(client, "owner", ttl_s=30)).json()
    clock.advance(29)
    await app.state.core.tick()
    assert (await piso(client))["holder"] == "owner"
    clock.advance(1)
    await app.state.core.tick()
    vencido = {
        "holder": "idle",
        "generation": tomado["generation"] + 1,
        "camera": None,
        "expires_at": None,
    }
    assert await piso(client) == vencido
    assert bus.on(FLOOR)[-1] == vencido
    await app.state.core.tick()
    assert (await piso(client))["generation"] == vencido["generation"]


async def test_owner_vencido_ya_no_bloquea_al_bot(
    client: httpx.AsyncClient, clock: FakeClock
) -> None:
    del_dueno = (await tomar(client, "owner", ttl_s=10)).json()
    clock.advance(10)
    respuesta = await tomar(client, "bot")
    assert respuesta.status_code == 200
    assert respuesta.json()["holder"] == "bot"
    assert respuesta.json()["generation"] == del_dueno["generation"] + 2


async def test_soltar_un_piso_vencido_409(client: httpx.AsyncClient, clock: FakeClock) -> None:
    tomado = (await tomar(client, "bot", ttl_s=5)).json()
    clock.advance(6)
    assert (await soltar(client, "bot", tomado["generation"])).status_code == 409
    assert (await piso(client))["holder"] == "idle"


async def test_carrera_owner_y_bot_el_dueno_siempre_queda(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    for ronda in range(20):
        orden = ["bot", "owner"] if ronda % 2 else ["owner", "bot"]
        antes = (await piso(client))["generation"]
        respuestas = await asyncio.gather(*(tomar(client, quien) for quien in orden))
        codigos = dict(zip(orden, (r.status_code for r in respuestas), strict=True))
        final = await piso(client)
        assert codigos["owner"] == 200
        assert codigos["bot"] in (200, 409)
        assert final["holder"] == "owner"
        assert final["generation"] == antes + (2 if codigos["bot"] == 200 else 1)
        assert (await soltar(client, "owner", final["generation"])).status_code == 200
    generaciones = [m["generation"] for m in bus.on(FLOOR)]
    assert generaciones == sorted(set(generaciones))


async def test_muchas_tomas_concurrentes_generacion_estrictamente_creciente(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    antes = (await piso(client))["generation"]
    respuestas = await asyncio.gather(*(tomar(client, "owner") for _ in range(25)))
    assert sorted(r.json()["generation"] for r in respuestas) == list(range(antes + 1, antes + 26))
    generaciones = [m["generation"] for m in bus.on(FLOOR)]
    assert generaciones == list(range(antes + 1, antes + 26))


async def test_la_generacion_no_retrocede_tras_reiniciar(
    client: httpx.AsyncClient, app: FastAPI, clock: FakeClock
) -> None:
    from sentinel_core.app import create_app

    tomado = (await tomar(client, "owner")).json()
    otro_bus = FakeBus()
    otra = create_app(app.state.core.settings, bus=otro_bus, clock=clock)
    try:
        reiniciado = otra.state.core.floor.snapshot()
        assert reiniciado["holder"] == "idle"
        assert reiniciado["generation"] > tomado["generation"]
        await otro_bus.reconnect()
        assert otro_bus.on(FLOOR) == [reiniciado]
        assert otro_bus.retained(FLOOR) == [True]
    finally:
        await otra.state.core.aclose()


async def test_piso_se_actualiza_aunque_mqtt_este_caido(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    bus.connected = False
    respuesta = await tomar(client, "owner")
    assert respuesta.status_code == 200
    assert bus.on(FLOOR) == []
    await bus.reconnect()
    assert bus.on(FLOOR) == [respuesta.json()]


@pytest.mark.parametrize(
    "cuerpo",
    [
        {"holder": "idle", "camera": "porton", "ttl_s": 10},
        {"holder": "owner_tts", "camera": "porton", "ttl_s": 10},
        {"holder": "bot", "camera": "garage", "ttl_s": 10},
        {"holder": "bot", "camera": "../porton", "ttl_s": 10},
        {"holder": "bot", "camera": "porton", "ttl_s": 0},
        {"holder": "bot", "camera": "porton", "ttl_s": 601},
        {"holder": "bot", "camera": "porton"},
        {"holder": "bot", "camera": "porton", "ttl_s": 10, "generation": 99},
    ],
)
async def test_tomar_invalido_422(
    client: httpx.AsyncClient, bus: FakeBus, cuerpo: dict[str, object]
) -> None:
    respuesta = await client.post(ACQUIRE, headers=AUTH, json=cuerpo)
    assert respuesta.status_code == 422
    assert bus.published == []


@pytest.mark.parametrize(
    "cuerpo",
    [{"holder": "idle", "generation": 1}, {"holder": "bot"}, {"holder": "bot", "generation": "x"}],
)
async def test_soltar_invalido_422(client: httpx.AsyncClient, cuerpo: dict[str, object]) -> None:
    respuesta = await client.post(RELEASE, headers=AUTH, json=cuerpo)
    assert respuesta.status_code == 422


async def test_piso_exige_bearer(client: httpx.AsyncClient) -> None:
    cuerpo = {"holder": "owner", "camera": "porton", "ttl_s": 10}
    assert (await client.post(ACQUIRE, json=cuerpo)).status_code == 401
    assert (
        await client.post(RELEASE, json={"holder": "owner", "generation": 1})
    ).status_code == 401
```

**Verificación:**

1. Rojo: `bash $S/verificar.sh core 2 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_floor.py'`
   → fallan (404 en `/api/audio/floor/acquire`, `KeyError: 'floor'`).
2. Verde: `bash $S/verificar.sh core 2 'cd services/core && uv run --extra dev pytest -q tests/test_floor.py tests/test_http_base.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
   → `61 passed` (30 del piso + 31 de la base), salida 0.

**Criterios de aceptación:** todas las transiciones (idle→bot, idle→owner, bot→owner con `stop`,
owner→bot 409, mismo titular, soltar vigente/viejo/futuro/ajeno/idle/doble, vencimiento por TTL) y la
carrera owner/bot quedan cubiertas y en verde; la generación publicada es estrictamente creciente y
no retrocede tras reiniciar.

**Commit:** `git add -- services/core && git commit --only -m "Agrega el árbitro del piso de audio con generación monótona" -- services/core`

## Tarea 3: Reglas de alerta sobre frigate/events

**Archivos:** módulo(s) nuevos para el motor de alertas; se amplía `core` (suscripción);
`services/core/tests/test_alert_rules.py` (exacto, abajo).

**Contratos:**

- Al construir la app: `bus.subscribe("frigate/events", <manejador>)`.
- El manejador recibe `bytes` y **nunca levanta por datos malos**: JSON inválido, no-objeto, `type`
  fuera de `new`/`update`/`end`, `after` que no es objeto, `after.id` que no cumple la regex de evento
  o `after.camera` que no cumple la regex de id o no está en `cameras.yml` → se ignora (a lo sumo un
  `warning` sin contenido del mensaje).
- `type == "end"`: si existe alerta para ese `event_id`, `after.has_clip is True` y la alerta aún no
  tenía `clip_ready` (UPDATE condicional `... AND clip_ready = 0`, `rowcount == 1`) → publica
  `sentinel/alerts/update` `{"alert_id","status":<vigente>,"clip_ready":true}`. Nunca crea alerta.
- `type` `new`/`update`: se crea alerta solo si **todo** se cumple: no existe alerta con ese
  `event_id`; `after.false_positive is False`; `after.label` es `str` y está en `settings.labels`;
  `after.score` es `int`/`float` (no `bool`) y `>= alert_min_score`; `after.current_zones` es lista y
  su intersección con las `alert_zones` de **esa** cámara no es vacía; el modo es `armed_away` o
  `night`; no hay alerta de esa cámara con `created_ts > ahora - alert_cooldown_s`.
- Alerta creada: `alert_id = uuid.uuid4().hex`; `INSERT` (el `UNIQUE` de `event_id` es la segunda
  barrera del «máximo una»: si el `INSERT` choca no se publica); después publica
  `sentinel/alerts/new` (no retenido) con exactamente las claves `alert_id`, `event_id`, `camera`,
  `label`, `zones` (intersección ordenada), `score` (`float`), `mode`, `created_at` (ISO8601Z del
  reloj inyectado), `has_snapshot` (`after.has_snapshot is True`).
- Etiquetas, umbral y enfriamiento salen de `Settings` (`ALERT_LABELS`, `ALERT_MIN_SCORE`,
  `ALERT_COOLDOWN_S`).

**Test (escribirlo primero, exacto)** — `services/core/tests/test_alert_rules.py`:

```python
from __future__ import annotations

import re
from pathlib import Path
from typing import Any

import httpx
import pytest
from fastapi import FastAPI

from conftest import AUTH, EVENT_ID, FakeBus, FakeClock, frigate_event, make_settings

EVENTS = "frigate/events"
NEW = "sentinel/alerts/new"
UPDATE = "sentinel/alerts/update"


async def modo(client: httpx.AsyncClient, valor: str) -> None:
    respuesta = await client.put("/api/mode", headers=AUTH, json={"mode": valor})
    assert respuesta.status_code == 200


@pytest.fixture
async def armado(client: httpx.AsyncClient) -> None:
    await modo(client, "night")


async def test_evento_valido_crea_alerta_con_la_forma_del_contrato(
    armado: None, bus: FakeBus
) -> None:
    await bus.deliver(EVENTS, frigate_event(current_zones=["calle", "porton", "antejardin"]))
    alertas = bus.on(NEW)
    assert len(alertas) == 1
    alerta = alertas[0]
    assert set(alerta) == {
        "alert_id",
        "event_id",
        "camera",
        "label",
        "zones",
        "score",
        "mode",
        "created_at",
        "has_snapshot",
    }
    assert re.fullmatch(r"[0-9a-f]{32}", alerta["alert_id"])
    assert alerta["event_id"] == EVENT_ID
    assert alerta["camera"] == "porton"
    assert alerta["label"] == "person"
    assert alerta["zones"] == ["antejardin", "porton"]
    assert alerta["score"] == 0.87
    assert alerta["mode"] == "night"
    assert alerta["created_at"] == "2026-11-22T03:10:00Z"
    assert alerta["has_snapshot"] is True
    assert bus.retained(NEW) == [False]


@pytest.mark.parametrize("valor", ["armed_away", "night"])
async def test_modos_armados_alertan(client: httpx.AsyncClient, bus: FakeBus, valor: str) -> None:
    await modo(client, valor)
    await bus.deliver(EVENTS, frigate_event())
    assert [a["mode"] for a in bus.on(NEW)] == [valor]


async def test_modo_home_no_alerta(client: httpx.AsyncClient, bus: FakeBus) -> None:
    await modo(client, "home")
    await bus.deliver(EVENTS, frigate_event())
    assert bus.on(NEW) == []


async def test_tipo_update_tambien_alerta(armado: None, bus: FakeBus) -> None:
    await bus.deliver(EVENTS, frigate_event("update", label="car"))
    assert [a["label"] for a in bus.on(NEW)] == ["car"]


@pytest.mark.parametrize(
    "cambio",
    [
        {"false_positive": True},
        {"false_positive": None},
        {"false_positive": "false"},
        {"label": "dog"},
        {"label": None},
        {"score": 0.69},
        {"score": None},
        {"score": "0.9"},
        {"score": True},
        {"current_zones": []},
        {"current_zones": ["calle"]},
        {"current_zones": ["patio"]},
        {"current_zones": None},
        {"current_zones": "porton"},
        {"camera": "garage"},
        {"camera": "../porton"},
        {"camera": None},
        {"id": "no-es-un-id-de-frigate"},
        {"id": "1607123955.475377-MAYUS"},
        {"id": None},
    ],
)
async def test_cada_condicion_impide_la_alerta(
    armado: None, bus: FakeBus, cambio: dict[str, Any]
) -> None:
    await bus.deliver(EVENTS, frigate_event(**cambio))
    assert bus.on(NEW) == []
    await bus.deliver(EVENTS, frigate_event())
    assert len(bus.on(NEW)) == 1, "el caso valido de control debe alertar"


@pytest.mark.parametrize(
    "clave", ["false_positive", "label", "score", "current_zones", "camera", "id"]
)
async def test_campo_ausente_impide_la_alerta(armado: None, bus: FakeBus, clave: str) -> None:
    evento = frigate_event()
    del evento["after"][clave]
    await bus.deliver(EVENTS, evento)
    assert bus.on(NEW) == []


async def test_puntaje_en_el_umbral_alerta(armado: None, bus: FakeBus) -> None:
    await bus.deliver(EVENTS, frigate_event(score=0.7))
    assert [a["score"] for a in bus.on(NEW)] == [0.7]


async def test_la_zona_se_cruza_con_las_de_esa_camara(armado: None, bus: FakeBus) -> None:
    await bus.deliver(EVENTS, frigate_event(camera="patio", current_zones=["porton"]))
    assert bus.on(NEW) == []
    await bus.deliver(EVENTS, frigate_event(camera="patio", current_zones=["patio"]))
    assert [(a["camera"], a["zones"]) for a in bus.on(NEW)] == [("patio", ["patio"])]


async def test_tipo_end_o_desconocido_no_crea_alerta(armado: None, bus: FakeBus) -> None:
    await bus.deliver(EVENTS, frigate_event("end", has_clip=True))
    await bus.deliver(EVENTS, frigate_event("delete"))
    assert bus.published == [m for m in bus.published if m[0] == "sentinel/mode"]


@pytest.mark.parametrize(
    "crudo",
    [
        b"",
        b"no es json",
        b"\xff\xfe",
        b"[]",
        b'"texto"',
        b"null",
        b'{"type":"new"}',
        b'{"type":"new","after":null}',
        b'{"type":"new","after":[1,2]}',
        b'{"after":{}}',
    ],
)
async def test_mensajes_malformados_se_ignoran_sin_romper(
    armado: None, bus: FakeBus, crudo: bytes
) -> None:
    await bus.deliver(EVENTS, crudo)
    assert bus.on(NEW) == []
    await bus.deliver(EVENTS, frigate_event())
    assert len(bus.on(NEW)) == 1


async def test_un_event_id_genera_como_maximo_una_alerta(
    armado: None, bus: FakeBus, clock: FakeClock
) -> None:
    await bus.deliver(EVENTS, frigate_event("new"))
    await bus.deliver(EVENTS, frigate_event("update", score=0.99))
    clock.advance(3600)
    await bus.deliver(EVENTS, frigate_event("update", current_zones=["antejardin"]))
    await bus.deliver(EVENTS, frigate_event("new"))
    assert len(bus.on(NEW)) == 1


async def test_evento_que_no_calificaba_alerta_cuando_luego_califica(
    armado: None, bus: FakeBus
) -> None:
    await bus.deliver(EVENTS, frigate_event("new", score=0.4, current_zones=[]))
    assert bus.on(NEW) == []
    await bus.deliver(EVENTS, frigate_event("update", score=0.9, current_zones=["porton"]))
    assert len(bus.on(NEW)) == 1


async def test_enfriamiento_por_camara(armado: None, bus: FakeBus, clock: FakeClock) -> None:
    await bus.deliver(EVENTS, frigate_event(id="100.1-aaa"))
    clock.advance(59)
    await bus.deliver(EVENTS, frigate_event(id="100.2-bbb"))
    assert [a["event_id"] for a in bus.on(NEW)] == ["100.1-aaa"]
    await bus.deliver(
        EVENTS, frigate_event(id="100.3-ccc", camera="patio", current_zones=["patio"])
    )
    assert [a["camera"] for a in bus.on(NEW)] == ["porton", "patio"]
    clock.advance(1)
    await bus.deliver(EVENTS, frigate_event(id="100.4-ddd"))
    assert [a["event_id"] for a in bus.on(NEW)] == ["100.1-aaa", "100.3-ccc", "100.4-ddd"]


async def test_evento_frenado_por_enfriamiento_alerta_si_sigue_tras_el_plazo(
    armado: None, bus: FakeBus, clock: FakeClock
) -> None:
    await bus.deliver(EVENTS, frigate_event(id="100.1-aaa"))
    clock.advance(10)
    await bus.deliver(EVENTS, frigate_event(id="100.2-bbb"))
    clock.advance(50)
    await bus.deliver(EVENTS, frigate_event("update", id="100.2-bbb"))
    assert [a["event_id"] for a in bus.on(NEW)] == ["100.1-aaa", "100.2-bbb"]


async def test_etiquetas_umbral_y_enfriamiento_configurables(
    tmp_path: Path, config_dir: Path, web_dir: Path, clock: FakeClock
) -> None:
    from sentinel_core.app import create_app

    bus = FakeBus()
    ajustes = make_settings(
        tmp_path,
        config_dir,
        web_dir,
        alert_labels="dog, cat",
        alert_min_score=0.5,
        alert_cooldown_s=0,
        default_mode="armed_away",
    )
    app = create_app(ajustes, bus=bus, clock=clock)
    try:
        await bus.deliver(EVENTS, frigate_event(id="1.1-a", label="person"))
        await bus.deliver(EVENTS, frigate_event(id="1.2-b", label="dog", score=0.5))
        await bus.deliver(EVENTS, frigate_event(id="1.3-c", label="cat", score=0.49))
        await bus.deliver(EVENTS, frigate_event(id="1.4-d", label="cat", score=0.6))
        assert [(a["event_id"], a["mode"]) for a in bus.on(NEW)] == [
            ("1.2-b", "armed_away"),
            ("1.4-d", "armed_away"),
        ]
    finally:
        await app.state.core.aclose()


async def test_end_con_clip_publica_clip_ready_una_sola_vez(armado: None, bus: FakeBus) -> None:
    await bus.deliver(EVENTS, frigate_event("new"))
    alerta = bus.on(NEW)[0]
    await bus.deliver(EVENTS, frigate_event("update", has_clip=True))
    assert bus.on(UPDATE) == []
    await bus.deliver(EVENTS, frigate_event("end", has_clip=True, end_time=1607123999.0))
    assert bus.on(UPDATE) == [
        {"alert_id": alerta["alert_id"], "status": "open", "clip_ready": True}
    ]
    assert bus.retained(UPDATE) == [False]
    await bus.deliver(EVENTS, frigate_event("end", has_clip=True))
    assert len(bus.on(UPDATE)) == 1


@pytest.mark.parametrize("has_clip", [False, None, "true", 1])
async def test_end_sin_clip_no_publica(armado: None, bus: FakeBus, has_clip: Any) -> None:
    await bus.deliver(EVENTS, frigate_event("new"))
    await bus.deliver(EVENTS, frigate_event("end", has_clip=has_clip))
    assert bus.on(UPDATE) == []


async def test_end_de_evento_sin_alerta_no_publica(armado: None, bus: FakeBus) -> None:
    await bus.deliver(EVENTS, frigate_event("new", label="dog"))
    await bus.deliver(EVENTS, frigate_event("end", label="dog", has_clip=True))
    assert bus.on(NEW) == []
    assert bus.on(UPDATE) == []


async def test_end_llega_aunque_el_modo_ya_sea_home(
    client: httpx.AsyncClient, armado: None, bus: FakeBus
) -> None:
    await bus.deliver(EVENTS, frigate_event("new"))
    await modo(client, "home")
    await bus.deliver(EVENTS, frigate_event("end", has_clip=True))
    assert [u["clip_ready"] for u in bus.on(UPDATE)] == [True]


async def test_las_alertas_y_el_dedupe_sobreviven_al_reinicio(
    armado: None, app: FastAPI, bus: FakeBus, clock: FakeClock
) -> None:
    from sentinel_core.app import create_app

    await bus.deliver(EVENTS, frigate_event("new"))
    alerta = bus.on(NEW)[0]
    otro_bus = FakeBus()
    otra = create_app(app.state.core.settings, bus=otro_bus, clock=clock)
    try:
        clock.advance(3600)
        await otro_bus.deliver(EVENTS, frigate_event("update"))
        assert otro_bus.on(NEW) == []
        await otro_bus.deliver(EVENTS, frigate_event("end", has_clip=True))
        assert otro_bus.on(UPDATE) == [
            {"alert_id": alerta["alert_id"], "status": "open", "clip_ready": True}
        ]
    finally:
        await otra.state.core.aclose()
```

**Verificación:**

1. Rojo: `bash $S/verificar.sh core 3 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_alert_rules.py'`
   → fallan (`KeyError: 'frigate/events'` en el doble del bus).
2. Verde: `bash $S/verificar.sh core 3 'cd services/core && uv run --extra dev pytest -q tests/test_alert_rules.py tests/test_floor.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
   → `87 passed` (57 de alertas + 30 del piso), salida 0.

**Criterios de aceptación:** cada condición del contrato tiene su caso que impide la alerta y un
caso de control que sí alerta; un `event_id` nunca produce dos alertas, ni tras reiniciar;
`clip_ready` se publica una sola vez.

**Commit:** `git add -- services/core && git commit --only -m "Agrega las reglas de alerta sobre frigate/events" -- services/core`

## Tarea 4: Relés, enlaces firmados, cliente de voice y acciones de alerta

**Archivos:** módulos nuevos para relés, firmador de enlaces, cliente de voice y acciones; se amplían
app y `core`; `services/core/tests/test_relays.py` y `tests/test_actions.py` (exactos, abajo).

**Contratos:**

- `POST /api/relays/{relay_id}` (Bearer), cuerpo `{"state"?: "on"|"off"}` con `extra="forbid"`
  (cualquier otra clave, incluida `topic` o `pulse_s`, → 422). `relay_id` que no esté en `relays.yml`
  → 404. El tema MQTT sale **solo** de la configuración. Reglas de la decisión 8. Si el bus no acepta
  la publicación → 503 y **no** queda apagado programado (publicar primero, programar después).
  Éxito → 200 `{"ok": true}`.
- `core.tick()` además: publica `{"state":"off"}` en el tema de cada relé con apagado vencido
  (`off_ts <= ahora`) y borra la fila; si el bus está caído deja la fila para el siguiente ciclo.
  También purga `link_tokens` vencidos.
- `POST /api/live-links` (Bearer), cuerpo `{"camera"}` con `extra="forbid"`; cámara no declarada →
  422; → 200 `{"url": "https://<PWA_HOST>/live/<camera>?t=<token>", "expires_at": <ISO8601Z, ahora + 300 s>}`.
- Token (fragmento crítico):
  `payload = b64url_sin_relleno(f"{camera}.{int(exp_ts)}.{nonce}")`, `nonce = secrets.token_urlsafe(16)`,
  `firma = b64url_sin_relleno(HMAC_SHA256(clave=SENTINEL_LINK_SECRET, msg=b"link:" + payload))`,
  y el valor final es `payload + "." + firma` (la firma ocupa 43 caracteres). Al emitir se inserta
  `(nonce, expires_ts)` en `link_tokens`. El mismo firmador, con prefijos de dominio distintos
  (`session:`, `csrf:`), sirve a la Tarea 5; nunca se reutiliza una firma entre propósitos.
- Cliente de voice: `httpx.AsyncClient(base_url=settings.voice_url, transport=http_transport,
  timeout=httpx.Timeout(10.0, connect=3.0), trust_env=False, follow_redirects=False)` con
  `Authorization: Bearer <SENTINEL_INTERNAL_TOKEN>`. `POST /speak` con JSON
  `{"camera","phrase_id","holder":"owner_tts","generation"}`. Solo 202 es éxito.
- `POST /api/alerts/{alert_id}/action` (Bearer), cuerpo
  `{"action":"bot"|"phrase"|"takeover"|"relay"|"dismiss","phrase_id"?,"relay_id"?}` con
  `extra="forbid"`; `phrase_id` y `relay_id` con la regex de id. `alert_id` que no cumple
  `^[0-9a-f]{32}$` o no existe → 404. La cámara es **siempre la de la alerta guardada**. Reglas de
  las decisiones 6 y 7. Respuesta 200 `{"ok": true}` y, solo en `takeover`, además `"live_url"`.
  Orden de `bot`: tomar piso → publicar `agent/control` `start`
  `{"action":"start","camera","alert_id","generation"}`; si esa publicación falla, soltar el piso
  recién tomado y responder 503.
- Mapeo de errores (manejadores de excepción de la app): conflicto de piso → 409; `BusUnavailable` →
  503; fallo de voice → 409 si voice dijo 409, si no 502. Los cuerpos de error no incluyen el texto
  de la excepción de red.

**Tests (escribirlos primero, exactos):**

`services/core/tests/test_relays.py`:

```python
from __future__ import annotations

import httpx
import pytest
from fastapi import FastAPI

from conftest import AUTH, FakeBus, FakeClock

LUZ = "casa/relay/luz_patio/set"
SIRENA = "casa/relay/sirena/set"


@pytest.mark.parametrize("estado", ["on", "off"])
async def test_rele_toggle_publica_el_estado(
    client: httpx.AsyncClient, bus: FakeBus, estado: str
) -> None:
    respuesta = await client.post("/api/relays/luz_patio", headers=AUTH, json={"state": estado})
    assert respuesta.status_code == 200
    assert bus.published == [(LUZ, {"state": estado}, False)]


async def test_pulso_publica_pulse_s_y_programa_el_apagado(
    client: httpx.AsyncClient, app: FastAPI, bus: FakeBus, clock: FakeClock
) -> None:
    respuesta = await client.post("/api/relays/sirena", headers=AUTH, json={})
    assert respuesta.status_code == 200
    assert bus.published == [(SIRENA, {"pulse_s": 30}, False)]
    clock.advance(29)
    await app.state.core.tick()
    assert len(bus.published) == 1
    clock.advance(1)
    await app.state.core.tick()
    assert bus.published[1:] == [(SIRENA, {"state": "off"}, False)]
    clock.advance(60)
    await app.state.core.tick()
    assert len(bus.published) == 2


async def test_un_segundo_pulso_reprograma_el_apagado(
    client: httpx.AsyncClient, app: FastAPI, bus: FakeBus, clock: FakeClock
) -> None:
    await client.post("/api/relays/sirena", headers=AUTH, json={})
    clock.advance(20)
    await client.post("/api/relays/sirena", headers=AUTH, json={})
    clock.advance(15)
    await app.state.core.tick()
    assert bus.on(SIRENA) == [{"pulse_s": 30}, {"pulse_s": 30}]
    clock.advance(15)
    await app.state.core.tick()
    assert bus.on(SIRENA)[-1] == {"state": "off"}


async def test_apagar_a_mano_cancela_el_apagado_programado(
    client: httpx.AsyncClient, app: FastAPI, bus: FakeBus, clock: FakeClock
) -> None:
    await client.post("/api/relays/sirena", headers=AUTH, json={})
    respuesta = await client.post("/api/relays/sirena", headers=AUTH, json={"state": "off"})
    assert respuesta.status_code == 200
    clock.advance(120)
    await app.state.core.tick()
    assert bus.on(SIRENA) == [{"pulse_s": 30}, {"state": "off"}]


async def test_el_apagado_programado_sobrevive_al_reinicio(
    client: httpx.AsyncClient, app: FastAPI, clock: FakeClock
) -> None:
    from sentinel_core.app import create_app

    await client.post("/api/relays/sirena", headers=AUTH, json={})
    otro_bus = FakeBus()
    otra = create_app(app.state.core.settings, bus=otro_bus, clock=clock)
    try:
        clock.advance(31)
        await otra.state.core.tick()
        assert otro_bus.on(SIRENA) == [{"state": "off"}]
    finally:
        await otra.state.core.aclose()


async def test_apagado_pendiente_se_reintenta_si_mqtt_estaba_caido(
    client: httpx.AsyncClient, app: FastAPI, bus: FakeBus, clock: FakeClock
) -> None:
    await client.post("/api/relays/sirena", headers=AUTH, json={})
    clock.advance(30)
    bus.connected = False
    await app.state.core.tick()
    assert bus.on(SIRENA) == [{"pulse_s": 30}]
    bus.connected = True
    await app.state.core.tick()
    assert bus.on(SIRENA) == [{"pulse_s": 30}, {"state": "off"}]


async def test_cuerpo_vacio_en_rele_toggle_422(client: httpx.AsyncClient, bus: FakeBus) -> None:
    respuesta = await client.post("/api/relays/luz_patio", headers=AUTH, json={})
    assert respuesta.status_code == 422
    assert bus.published == []


@pytest.mark.parametrize(
    "relay_id",
    ["garage", "LUZ_PATIO", "luz-patio", "sirena.set", "%2e%2e", "x" * 33, "casa.relay.sirena"],
)
async def test_rele_no_declarado_404(
    client: httpx.AsyncClient, bus: FakeBus, relay_id: str
) -> None:
    respuesta = await client.post(f"/api/relays/{relay_id}", headers=AUTH, json={"state": "on"})
    assert respuesta.status_code == 404
    assert bus.published == []


@pytest.mark.parametrize(
    "cuerpo",
    [
        {"state": "toggle"},
        {"state": 1},
        {"pulse_s": 9999},
        {"state": "on", "topic": "casa/relay/otro/set"},
        {"topic": "frigate/events"},
    ],
)
async def test_el_cliente_no_elige_tema_ni_duracion(
    client: httpx.AsyncClient, bus: FakeBus, cuerpo: dict[str, object]
) -> None:
    respuesta = await client.post("/api/relays/sirena", headers=AUTH, json=cuerpo)
    assert respuesta.status_code == 422
    assert bus.published == []


async def test_rele_sin_bearer_401(client: httpx.AsyncClient, bus: FakeBus) -> None:
    respuesta = await client.post("/api/relays/sirena", json={})
    assert respuesta.status_code == 401
    assert bus.published == []


async def test_rele_con_mqtt_caido_503_y_sin_apagado_fantasma(
    client: httpx.AsyncClient, app: FastAPI, bus: FakeBus, clock: FakeClock
) -> None:
    bus.connected = False
    respuesta = await client.post("/api/relays/sirena", headers=AUTH, json={})
    assert respuesta.status_code == 503
    bus.connected = True
    clock.advance(60)
    await app.state.core.tick()
    assert bus.published == []
```

`services/core/tests/test_actions.py`:

```python
from __future__ import annotations

import json
import re
from typing import Any
from urllib.parse import parse_qs, urlsplit

import httpx
import pytest

from conftest import AUTH, INTERNO, FakeBus, FakeClock, Upstream, frigate_event

EVENTS = "frigate/events"
NEW = "sentinel/alerts/new"
UPDATE = "sentinel/alerts/update"
FLOOR = "sentinel/audio/floor"
CONTROL = "sentinel/agent/control"


@pytest.fixture
async def alerta(client: httpx.AsyncClient, bus: FakeBus) -> dict[str, Any]:
    await client.put("/api/mode", headers=AUTH, json={"mode": "night"})
    await bus.deliver(EVENTS, frigate_event())
    creada = bus.on(NEW)[0]
    bus.published.clear()
    return creada


async def accion(
    client: httpx.AsyncClient, alerta: dict[str, Any], **cuerpo: Any
) -> httpx.Response:
    return await client.post(f"/api/alerts/{alerta['alert_id']}/action", headers=AUTH, json=cuerpo)


async def test_enlace_en_vivo_tiene_la_forma_del_contrato(client: httpx.AsyncClient) -> None:
    respuesta = await client.post("/api/live-links", headers=AUTH, json={"camera": "porton"})
    assert respuesta.status_code == 200
    cuerpo = respuesta.json()
    assert set(cuerpo) == {"url", "expires_at"}
    assert cuerpo["expires_at"] == "2026-11-22T03:15:00Z"
    partes = urlsplit(cuerpo["url"])
    assert (partes.scheme, partes.netloc, partes.path) == (
        "https",
        "xeon-x99.tail1234.ts.net",
        "/live/porton",
    )
    ficha = parse_qs(partes.query)["t"][0]
    assert re.fullmatch(r"[A-Za-z0-9_-]+\.[A-Za-z0-9_-]{43}", ficha)
    otra = await client.post("/api/live-links", headers=AUTH, json={"camera": "porton"})
    assert otra.json()["url"] != cuerpo["url"]


@pytest.mark.parametrize(
    "cuerpo", [{"camera": "garage"}, {"camera": "../porton"}, {}, {"camera": "porton", "host": "x"}]
)
async def test_enlace_para_camara_no_declarada_422(
    client: httpx.AsyncClient, cuerpo: dict[str, str]
) -> None:
    assert (await client.post("/api/live-links", headers=AUTH, json=cuerpo)).status_code == 422


async def test_enlace_exige_bearer(client: httpx.AsyncClient) -> None:
    assert (await client.post("/api/live-links", json={"camera": "porton"})).status_code == 401


async def test_accion_bot_toma_el_piso_y_arranca_al_agente(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    respuesta = await accion(client, alerta, action="bot")
    assert respuesta.status_code == 200
    assert respuesta.json() == {"ok": True}
    piso = bus.on(FLOOR)[0]
    assert piso["holder"] == "bot"
    assert piso["camera"] == "porton"
    assert piso["expires_at"] == "2026-11-22T03:13:00Z"
    assert bus.on(CONTROL) == [
        {
            "action": "start",
            "camera": "porton",
            "alert_id": alerta["alert_id"],
            "generation": piso["generation"],
        }
    ]
    assert bus.retained(CONTROL) == [False]
    assert bus.on(UPDATE) == [
        {"alert_id": alerta["alert_id"], "status": "handled", "clip_ready": False}
    ]
    orden = [tema for tema, _, _ in bus.published]
    assert orden.index(FLOOR) < orden.index(CONTROL)


async def test_accion_bot_con_el_dueno_hablando_409(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    await client.post(
        "/api/audio/floor/acquire",
        headers=AUTH,
        json={"holder": "owner", "camera": "porton", "ttl_s": 60},
    )
    bus.published.clear()
    respuesta = await accion(client, alerta, action="bot")
    assert respuesta.status_code == 409
    assert bus.published == []


async def test_accion_bot_devuelve_el_piso_si_no_pudo_avisar_al_agente(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    bus.failing.add(CONTROL)
    respuesta = await accion(client, alerta, action="bot")
    assert respuesta.status_code == 503
    assert [m["holder"] for m in bus.on(FLOOR)] == ["bot", "idle"]
    assert bus.on(UPDATE) == []


async def test_accion_frase_toma_el_piso_como_owner_y_llama_a_voice(
    client: httpx.AsyncClient, bus: FakeBus, upstream: Upstream, alerta: dict[str, Any]
) -> None:
    respuesta = await accion(client, alerta, action="phrase", phrase_id="retirese")
    assert respuesta.status_code == 200
    assert respuesta.json() == {"ok": True}
    piso = bus.on(FLOOR)[0]
    assert piso["holder"] == "owner"
    assert piso["camera"] == "porton"
    assert piso["expires_at"] == "2026-11-22T03:10:30Z"
    assert len(upstream.requests) == 1
    pedido = upstream.requests[0]
    assert pedido.method == "POST"
    assert str(pedido.url) == "http://voice:8081/speak"
    assert pedido.headers["authorization"] == f"Bearer {INTERNO}"
    assert json.loads(pedido.content) == {
        "camera": "porton",
        "phrase_id": "retirese",
        "holder": "owner_tts",
        "generation": piso["generation"],
    }
    assert bus.on(UPDATE)[0]["status"] == "handled"


async def test_accion_frase_expropia_al_bot_y_lo_para(
    client: httpx.AsyncClient, bus: FakeBus, upstream: Upstream, alerta: dict[str, Any]
) -> None:
    await accion(client, alerta, action="bot")
    bus.published.clear()
    respuesta = await accion(client, alerta, action="phrase", phrase_id="paquete")
    assert respuesta.status_code == 200
    piso = bus.on(FLOOR)[0]
    assert piso["holder"] == "owner"
    assert bus.on(CONTROL) == [
        {"action": "stop", "camera": "porton", "alert_id": None, "generation": piso["generation"]}
    ]
    assert json.loads(upstream.requests[0].content)["generation"] == piso["generation"]


@pytest.mark.parametrize("extra", [{}, {"phrase_id": "inexistente"}, {"phrase_id": "../x"}])
async def test_accion_frase_sin_frase_declarada_422(
    client: httpx.AsyncClient,
    bus: FakeBus,
    upstream: Upstream,
    alerta: dict[str, Any],
    extra: dict[str, str],
) -> None:
    respuesta = await accion(client, alerta, action="phrase", **extra)
    assert respuesta.status_code == 422
    assert bus.published == []
    assert upstream.requests == []


@pytest.mark.parametrize(
    ("estado_voice", "esperado"), [(409, 409), (500, 502), (422, 502), (200, 502)]
)
async def test_accion_frase_si_voice_falla_devuelve_el_piso(
    client: httpx.AsyncClient,
    bus: FakeBus,
    upstream: Upstream,
    alerta: dict[str, Any],
    estado_voice: int,
    esperado: int,
) -> None:
    upstream.voice_status = estado_voice
    respuesta = await accion(client, alerta, action="phrase", phrase_id="paquete")
    assert respuesta.status_code == esperado
    assert [m["holder"] for m in bus.on(FLOOR)] == ["owner", "idle"]
    assert bus.on(UPDATE) == []


async def test_accion_frase_si_voice_no_responde_502(
    client: httpx.AsyncClient, bus: FakeBus, upstream: Upstream, alerta: dict[str, Any]
) -> None:
    upstream.error = httpx.ConnectTimeout("sin respuesta")
    respuesta = await accion(client, alerta, action="phrase", phrase_id="paquete")
    assert respuesta.status_code == 502
    assert [m["holder"] for m in bus.on(FLOOR)] == ["owner", "idle"]


async def test_accion_takeover_expropia_al_bot_y_devuelve_enlace_firmado(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    await accion(client, alerta, action="bot")
    del_bot = bus.on(FLOOR)[0]
    bus.published.clear()
    respuesta = await accion(client, alerta, action="takeover")
    assert respuesta.status_code == 200
    cuerpo = respuesta.json()
    assert cuerpo["ok"] is True
    assert cuerpo["live_url"].startswith("https://xeon-x99.tail1234.ts.net/live/porton?t=")
    piso = bus.on(FLOOR)[0]
    assert piso["holder"] == "owner"
    assert piso["camera"] == "porton"
    assert piso["generation"] == del_bot["generation"] + 1
    assert piso["expires_at"] == "2026-11-22T03:15:00Z"
    assert bus.on(CONTROL) == [
        {"action": "stop", "camera": "porton", "alert_id": None, "generation": piso["generation"]}
    ]
    assert bus.on(UPDATE)[0]["status"] == "handled"


async def test_accion_rele_de_pulso_y_de_estado(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    sirena = await accion(client, alerta, action="relay", relay_id="sirena")
    assert sirena.status_code == 200
    assert bus.on("casa/relay/sirena/set") == [{"pulse_s": 30}]
    luz = await accion(client, alerta, action="relay", relay_id="luz_patio")
    assert luz.status_code == 200
    assert bus.on("casa/relay/luz_patio/set") == [{"state": "on"}]
    assert [u["status"] for u in bus.on(UPDATE)] == ["handled", "handled"]


@pytest.mark.parametrize("extra", [{}, {"relay_id": "garage"}, {"relay_id": "casa/relay/x/set"}])
async def test_accion_rele_no_declarado_422(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any], extra: dict[str, str]
) -> None:
    respuesta = await accion(client, alerta, action="relay", **extra)
    assert respuesta.status_code == 422
    assert bus.published == []


async def test_accion_dismiss(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    respuesta = await accion(client, alerta, action="dismiss")
    assert respuesta.status_code == 200
    assert respuesta.json() == {"ok": True}
    assert bus.published == [
        (
            UPDATE,
            {"alert_id": alerta["alert_id"], "status": "dismissed", "clip_ready": False},
            False,
        )
    ]


async def test_el_estado_de_la_alerta_viaja_con_clip_ready(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    await accion(client, alerta, action="dismiss")
    await bus.deliver(EVENTS, frigate_event("end", has_clip=True))
    assert bus.on(UPDATE)[-1] == {
        "alert_id": alerta["alert_id"],
        "status": "dismissed",
        "clip_ready": True,
    }
    await accion(client, alerta, action="relay", relay_id="luz_patio")
    assert bus.on(UPDATE)[-1] == {
        "alert_id": alerta["alert_id"],
        "status": "handled",
        "clip_ready": True,
    }


@pytest.mark.parametrize(
    "alert_id", ["0" * 32, "no-es-hex", "A" * 32, "0" * 31, "%2e%2e", "0" * 33]
)
async def test_alerta_inexistente_404(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any], alert_id: str
) -> None:
    respuesta = await client.post(
        f"/api/alerts/{alert_id}/action", headers=AUTH, json={"action": "dismiss"}
    )
    assert respuesta.status_code == 404
    assert bus.published == []


@pytest.mark.parametrize(
    "cuerpo",
    [
        {},
        {"action": "explotar"},
        {"action": "dismiss", "camera": "patio"},
        {"action": "takeover", "live_url": "https://malo.example"},
        {"action": "relay", "relay_id": "sirena", "topic": "x"},
    ],
)
async def test_accion_invalida_422(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any], cuerpo: dict[str, Any]
) -> None:
    respuesta = await accion(client, alerta, **cuerpo)
    assert respuesta.status_code == 422
    assert bus.published == []


async def test_accion_exige_bearer(client: httpx.AsyncClient, alerta: dict[str, Any]) -> None:
    respuesta = await client.post(
        f"/api/alerts/{alerta['alert_id']}/action", json={"action": "dismiss"}
    )
    assert respuesta.status_code == 401


async def test_la_camara_de_la_accion_es_la_de_la_alerta_no_la_del_cliente(
    client: httpx.AsyncClient, bus: FakeBus, upstream: Upstream, clock: FakeClock
) -> None:
    await client.put("/api/mode", headers=AUTH, json={"mode": "night"})
    await bus.deliver(
        EVENTS, frigate_event(id="200.1-patio", camera="patio", current_zones=["patio"])
    )
    del_patio = bus.on(NEW)[0]
    await accion(client, del_patio, action="phrase", phrase_id="paquete")
    assert json.loads(upstream.requests[0].content)["camera"] == "patio"
    assert bus.on(FLOOR)[-1]["camera"] == "patio"
```

**Verificación:**

1. Rojo: `bash $S/verificar.sh core 4 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_relays.py tests/test_actions.py'`
   → fallan (404 en `/api/relays/...`, `/api/live-links` y `/api/alerts/...`).
2. Verde: `bash $S/verificar.sh core 4 'cd services/core && uv run --extra dev pytest -q tests/test_relays.py tests/test_actions.py tests/test_alert_rules.py tests/test_floor.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
   → `148 passed` (22 de relés + 39 de acciones + 57 + 30), salida 0.

**Criterios de aceptación:** relé no declarado 404 y sin publicación; el cliente no puede elegir tema
ni duración; el pulso se apaga solo, también tras reiniciar; cada acción hace exactamente lo que dice
el contrato y deja el piso coherente cuando un paso intermedio falla.

**Commit:** `git add -- services/core && git commit --only -m "Agrega relés, enlaces firmados y acciones de alerta" -- services/core`

## Tarea 5: PWA: identidad, sesión por enlace, CSRF, proxy WebRTC y estáticos

**Archivos:** módulos nuevos para las rutas `/pwa/*` y el sitio estático; se amplía la app;
`services/core/tests/test_pwa.py`, `tests/test_webrtc_proxy.py`, `tests/test_static.py` (exactos, abajo).

**Contratos:**

- Dependencia de identidad PWA (decisión 10) aplicada a todo `/pwa/*`, `GET /`, `GET /live/{camera}`
  (sin `t`) y los estáticos. El Bearer interno **no** abre la PWA ni el login abre `/api/*`.
- Sesión: valor `"<exp_ts>.<nonce>.<firma>"` con `firma = b64url(HMAC(clave, b"session:" + exp.nonce))`;
  válida si la firma coincide (tiempo constante) y `exp_ts > ahora`. CSRF: `"<nonce>.<firma>"` con
  prefijo `csrf:`. Valores de más de 512 caracteres o no ASCII se rechazan sin calcular nada.
- `GET /live/{camera}`: cámara que no cumple la regex o no está declarada → 404 (antes de mirar `t`).
  Con `t` (máx. 512 caracteres; más → 422): canje atómico
  `UPDATE link_tokens SET used = 1 WHERE nonce = ? AND used = 0 AND expires_ts > ?` y `rowcount == 1`,
  después de verificar firma, cámara del token == cámara de la ruta y vencimiento. Éxito → 303
  `Location: /live/{camera}` con las dos cookies (decisión 9). Fallo → 403 sin `Set-Cookie`. Un token
  alterado no quema el original. Sin `t`: exige identidad y sirve `live.html` si existe en `web_dir`,
  si no `index.html`.
- `GET /` → `index.html`. `GET /{ruta}` → archivo bajo `web_dir`: se rechaza con 404 cualquier
  segmento vacío o que empiece por `.`, y todo destino cuyo `Path.resolve()` no quede dentro de
  `web_dir.resolve()` (`is_relative_to`) o no sea archivo regular (cubre `..`, `%2e%2e`, dobles barras
  y enlaces simbólicos que salen). Solo `GET`. Tipo por extensión, registrando
  `application/manifest+json` para `.webmanifest`. Estáticos con `Cache-Control: no-cache`; las
  cabeceras de seguridad de la Tarea 1 también aplican.
- `GET /pwa/state` → igual que `GET /api/state`; entrega la cookie CSRF si falta o es inválida.
- `PUT /pwa/mode` `{"mode"}` (`extra="forbid"`; `by` no se acepta) → como la interna con `by="pwa"`.
- `POST /pwa/relays/{id}` → como la interna.
- `POST /pwa/phrases/{phrase_id}?camera=<id>`: frase no declarada → 404; `camera` ausente, con formato
  inválido o no declarada → 422; si no, toma el piso como `owner` (TTL `OWNER_TTS_FLOOR_TTL_S`) y
  llama a voice (misma lógica que la acción `phrase`); 200 `{"ok": true}`.
- `POST /pwa/audio/floor/acquire|release` → como las internas pero solo `holder:"owner"` (422 si no).
- `POST /pwa/live/{camera}/webrtc` (identidad + CSRF), en este orden: cámara 404 → `Content-Type`
  (parte antes de `;`, sin espacios, en minúsculas) distinto de `application/sdp` → 415 → leer el
  cuerpo en streaming bajo el tope global (413) → vacío 422 → reenviar con un `httpx.AsyncClient`
  propio (`base_url=settings.go2rtc_url`, `transport=http_transport`,
  `timeout=httpx.Timeout(10.0, connect=3.0)`, `trust_env=False`, `follow_redirects=False`), expuesto
  como `app.state.core.go2rtc`: `POST /api/webrtc`, `params={"src": camera}`, cuerpo intacto,
  **única** cabecera propia `Content-Type: application/sdp`. La URL de destino se arma solo con
  `settings.go2rtc_url` y el id ya validado: ninguna query, cabecera (`Host`, `X-Forwarded-*`,
  `Forwarded`) ni cuerpo del cliente influye en host, puerto, ruta o `src`. Respuesta leída en
  streaming con tope de 64 KiB. Códigos de la decisión 13. Los errores no devuelven el cuerpo ni el
  mensaje de go2rtc.
- El token del enlace y el valor de la cookie de sesión no aparecen en ningún log del servicio.

**Tests (escribirlos primero, exactos):**

`services/core/tests/test_pwa.py`:

```python
from __future__ import annotations

import json
import logging
from http.cookies import SimpleCookie
from typing import Any
from urllib.parse import urlsplit

import httpx
import pytest

from conftest import AUTH, OWNER, FakeBus, FakeClock, Upstream

FLOOR = "sentinel/audio/floor"
CONTROL = "sentinel/agent/control"


def cookies_puestas(respuesta: httpx.Response) -> dict[str, Any]:
    galletas: dict[str, Any] = {}
    for cruda in respuesta.headers.get_list("set-cookie"):
        jarra: SimpleCookie = SimpleCookie()
        jarra.load(cruda)
        galletas.update(jarra)
    return galletas


async def enlace(client: httpx.AsyncClient, camera: str = "porton") -> str:
    respuesta = await client.post("/api/live-links", headers=AUTH, json={"camera": camera})
    partes = urlsplit(respuesta.json()["url"])
    return f"{partes.path}?{partes.query}"


async def csrf(client: httpx.AsyncClient) -> dict[str, str]:
    """Carga el estado como dueño (deja la cookie CSRF en el cliente) y arma las cabeceras."""
    respuesta = await client.get("/pwa/state", headers=OWNER)
    assert respuesta.status_code == 200
    return {**OWNER, "X-Sentinel-CSRF": client.cookies["sentinel_csrf"]}


# --- identidad -----------------------------------------------------------------------------


@pytest.mark.parametrize(
    "ruta", ["/", "/live/porton", "/pwa/state", "/assets/app.js", "/manifest.webmanifest"]
)
async def test_sin_identidad_401(client: httpx.AsyncClient, ruta: str) -> None:
    assert (await client.get(ruta)).status_code == 401


@pytest.mark.parametrize("login", ["intruso@example.com", "cesar@example.com.evil.test", "*"])
@pytest.mark.parametrize("ruta", ["/", "/live/porton", "/pwa/state", "/assets/app.js"])
async def test_login_fuera_de_la_lista_403(
    client: httpx.AsyncClient, ruta: str, login: str
) -> None:
    respuesta = await client.get(ruta, headers={"Tailscale-User-Login": login})
    assert respuesta.status_code == 403


async def test_login_vacio_es_sin_identidad(client: httpx.AsyncClient) -> None:
    respuesta = await client.get("/pwa/state", headers={"Tailscale-User-Login": "  "})
    assert respuesta.status_code == 401


@pytest.mark.parametrize("login", ["cesar@example.com", "CESAR@Example.com", "otra@example.com"])
async def test_login_permitido_entra(client: httpx.AsyncClient, login: str) -> None:
    respuesta = await client.get("/pwa/state", headers={"Tailscale-User-Login": login})
    assert respuesta.status_code == 200
    interno = await client.get("/api/state", headers=AUTH)
    assert respuesta.json() == interno.json()


async def test_el_bearer_interno_no_abre_la_pwa_ni_el_login_la_api(
    client: httpx.AsyncClient,
) -> None:
    assert (await client.get("/pwa/state", headers=AUTH)).status_code == 401
    assert (await client.get("/api/state", headers=OWNER)).status_code == 401


async def test_lista_vacia_no_deja_entrar_a_nadie(
    tmp_path: Any, config_dir: Any, web_dir: Any, clock: FakeClock
) -> None:
    from conftest import make_settings
    from sentinel_core.app import create_app

    ajustes = make_settings(tmp_path, config_dir, web_dir, pwa_allowed_logins="")
    app = create_app(ajustes, bus=FakeBus(), clock=clock)
    try:
        transporte = httpx.ASGITransport(app=app)
        async with httpx.AsyncClient(transport=transporte, base_url="https://core.test") as http:
            assert (await http.get("/pwa/state", headers=OWNER)).status_code == 403
            assert (await http.get("/pwa/state")).status_code == 401
    finally:
        await app.state.core.aclose()


# --- enlaces de un solo uso y sesión -------------------------------------------------------


async def test_canjear_enlace_crea_sesion_y_redirige_sin_el_token(
    client: httpx.AsyncClient,
) -> None:
    respuesta = await client.get(await enlace(client))
    assert respuesta.status_code == 303
    assert respuesta.headers["location"] == "/live/porton"
    assert respuesta.headers["cache-control"] == "no-store"
    assert respuesta.headers["referrer-policy"] == "no-referrer"
    galletas = cookies_puestas(respuesta)
    sesion = galletas["sentinel_session"]
    assert sesion["httponly"] is True
    assert sesion["secure"] is True
    assert sesion["samesite"].lower() == "lax"
    assert sesion["path"] == "/"
    assert sesion["max-age"] == "3600"
    token_csrf = galletas["sentinel_csrf"]
    assert token_csrf["httponly"] == ""
    assert token_csrf["secure"] is True
    assert token_csrf["samesite"].lower() == "lax"

    pagina = await client.get("/live/porton")
    assert pagina.status_code == 200
    assert "En vivo" in pagina.text
    assert (await client.get("/pwa/state")).status_code == 200
    assert (await client.get("/")).status_code == 200


async def test_enlace_reusado_403(client: httpx.AsyncClient) -> None:
    ruta = await enlace(client)
    assert (await client.get(ruta)).status_code == 303
    client.cookies.clear()
    segunda = await client.get(ruta)
    assert segunda.status_code == 403
    assert cookies_puestas(segunda) == {}
    assert (await client.get("/pwa/state")).status_code == 401


async def test_enlace_reusado_403_aunque_ya_haya_sesion(client: httpx.AsyncClient) -> None:
    ruta = await enlace(client)
    assert (await client.get(ruta)).status_code == 303
    assert (await client.get(ruta)).status_code == 403


async def test_enlace_vencido_403(client: httpx.AsyncClient, clock: FakeClock) -> None:
    ruta = await enlace(client)
    clock.advance(300)
    respuesta = await client.get(ruta)
    assert respuesta.status_code == 403
    assert cookies_puestas(respuesta) == {}


async def test_enlace_justo_antes_de_vencer_vale(
    client: httpx.AsyncClient, clock: FakeClock
) -> None:
    ruta = await enlace(client)
    clock.advance(299)
    assert (await client.get(ruta)).status_code == 303


async def test_enlace_vencido_se_purga_y_sigue_sin_valer(
    client: httpx.AsyncClient, app: Any, clock: FakeClock
) -> None:
    ruta = await enlace(client)
    clock.advance(301)
    await app.state.core.tick()
    clock.advance(-200)
    assert (await client.get(ruta)).status_code == 403


def _alterar(ruta: str, donde: str) -> str:
    base, ficha = ruta.split("?t=")
    carga, firma = ficha.split(".")
    if donde == "firma":
        firma = ("A" if firma[0] != "A" else "B") + firma[1:]
    elif donde == "carga":
        carga = ("A" if carga[0] != "A" else "B") + carga[1:]
    elif donde == "sin_firma":
        return f"{base}?t={carga}"
    elif donde == "firma_vacia":
        firma = ""
    return f"{base}?t={carga}.{firma}"


@pytest.mark.parametrize("donde", ["firma", "carga", "sin_firma", "firma_vacia"])
async def test_enlace_con_firma_alterada_403_y_no_quema_el_original(
    client: httpx.AsyncClient, donde: str
) -> None:
    ruta = await enlace(client)
    alterado = await client.get(_alterar(ruta, donde))
    assert alterado.status_code == 403
    assert cookies_puestas(alterado) == {}
    assert (await client.get(ruta)).status_code == 303


@pytest.mark.parametrize("ficha", ["", "x", "a.b", "ñ.ñ", "A" * 513, "%00.%00"])
async def test_token_basura_no_entra(client: httpx.AsyncClient, ficha: str) -> None:
    respuesta = await client.get(f"/live/porton?t={ficha}")
    assert respuesta.status_code in (403, 422)
    assert cookies_puestas(respuesta) == {}


async def test_enlace_de_una_camara_no_sirve_para_otra(client: httpx.AsyncClient) -> None:
    ruta = await enlace(client, "porton")
    assert (await client.get(ruta.replace("/live/porton", "/live/patio"))).status_code == 403
    assert (await client.get(ruta)).status_code == 303


async def test_enlace_firmado_con_otro_secreto_403(
    client: httpx.AsyncClient, tmp_path: Any, config_dir: Any, web_dir: Any, clock: FakeClock
) -> None:
    from conftest import make_settings
    from sentinel_core.app import create_app

    cambio = {"sentinel_link_secret": "z" * 40, "db_path": tmp_path / "otra.sqlite3"}
    ajustes = make_settings(tmp_path, config_dir, web_dir, **cambio)
    ajena = create_app(ajustes, bus=FakeBus(), clock=clock)
    try:
        transporte = httpx.ASGITransport(app=ajena)
        async with httpx.AsyncClient(transport=transporte, base_url="https://core.test") as http:
            ruta_ajena = await enlace(http)
    finally:
        await ajena.state.core.aclose()
    assert (await client.get(ruta_ajena)).status_code == 403


async def test_camara_no_declarada_en_live_404(client: httpx.AsyncClient) -> None:
    assert (await client.get("/live/garage", headers=OWNER)).status_code == 404
    assert (await client.get("/live/garage?t=abc.def")).status_code == 404
    assert (await client.get("/live/POR-TON", headers=OWNER)).status_code == 404


async def test_la_sesion_vence(client: httpx.AsyncClient, clock: FakeClock) -> None:
    assert (await client.get(await enlace(client))).status_code == 303
    clock.advance(3599)
    assert (await client.get("/pwa/state")).status_code == 200
    clock.advance(1)
    assert (await client.get("/pwa/state")).status_code == 401


@pytest.mark.parametrize("valor", ["", "x", "9999999999.abc.firma", "9999999999.abc."])
async def test_cookie_de_sesion_falsa_no_entra(client: httpx.AsyncClient, valor: str) -> None:
    client.cookies.set("sentinel_session", valor)
    assert (await client.get("/pwa/state")).status_code == 401


async def test_cookie_de_sesion_alterada_no_entra(client: httpx.AsyncClient) -> None:
    assert (await client.get(await enlace(client))).status_code == 303
    buena = client.cookies["sentinel_session"]
    vence, nonce, firma = buena.split(".")
    client.cookies.clear()
    client.cookies.set("sentinel_session", f"{int(vence) + 86400}.{nonce}.{firma}")
    assert (await client.get("/pwa/state")).status_code == 401


async def test_sesion_valida_entra_aunque_el_login_no_este_en_la_lista(
    client: httpx.AsyncClient,
) -> None:
    assert (await client.get(await enlace(client))).status_code == 303
    respuesta = await client.get("/pwa/state", headers={"Tailscale-User-Login": "otro@x.test"})
    assert respuesta.status_code == 200


async def test_el_token_del_enlace_no_llega_al_log(
    client: httpx.AsyncClient, caplog: pytest.LogCaptureFixture
) -> None:
    ruta = await enlace(client)
    ficha = ruta.split("?t=")[1]
    with caplog.at_level(logging.DEBUG):
        assert (await client.get(ruta)).status_code == 303
        assert (await client.get(ruta)).status_code == 403
    volcado = "\n".join(
        registro.getMessage() for registro in caplog.records if registro.name != "httpx"
    )
    assert "/live/porton" in volcado
    assert ficha not in volcado
    assert ficha.split(".")[0] not in volcado
    assert client.cookies["sentinel_session"] not in volcado


# --- CSRF de doble envío -------------------------------------------------------------------

MUTACIONES: list[tuple[str, str, dict[str, Any] | None]] = [
    ("PUT", "/pwa/mode", {"mode": "night"}),
    ("POST", "/pwa/relays/luz_patio", {"state": "on"}),
    ("POST", "/pwa/phrases/paquete?camera=porton", None),
    ("POST", "/pwa/audio/floor/acquire", {"holder": "owner", "camera": "porton", "ttl_s": 30}),
    ("POST", "/pwa/audio/floor/release", {"holder": "owner", "generation": 1}),
    ("POST", "/pwa/live/porton/webrtc", None),
]


async def test_la_primera_carga_entrega_la_cookie_csrf(client: httpx.AsyncClient) -> None:
    for ruta in ("/pwa/state", "/", "/live/porton"):
        client.cookies.clear()
        respuesta = await client.get(ruta, headers=OWNER)
        galleta = cookies_puestas(respuesta)["sentinel_csrf"]
        assert galleta["httponly"] == ""
        assert galleta["secure"] is True
        assert galleta["samesite"].lower() == "lax"
        assert len(galleta.value) >= 40
        repetida = await client.get(ruta, headers=OWNER)
        assert "sentinel_csrf" not in cookies_puestas(repetida)


@pytest.mark.parametrize(("metodo", "ruta", "cuerpo"), MUTACIONES)
async def test_mutacion_sin_cabecera_csrf_403(
    client: httpx.AsyncClient,
    bus: FakeBus,
    upstream: Upstream,
    metodo: str,
    ruta: str,
    cuerpo: dict[str, Any] | None,
) -> None:
    await csrf(client)
    respuesta = await client.request(metodo, ruta, headers=OWNER, json=cuerpo)
    assert respuesta.status_code == 403
    assert respuesta.json() == {"detail": "csrf"}
    assert bus.published == []
    assert upstream.requests == []


@pytest.mark.parametrize(("metodo", "ruta", "cuerpo"), MUTACIONES)
async def test_mutacion_con_cabecera_distinta_de_la_cookie_403(
    client: httpx.AsyncClient,
    bus: FakeBus,
    upstream: Upstream,
    metodo: str,
    ruta: str,
    cuerpo: dict[str, Any] | None,
) -> None:
    cabeceras = await csrf(client)
    cabeceras["X-Sentinel-CSRF"] = cabeceras["X-Sentinel-CSRF"][:-1] + "x"
    respuesta = await client.request(metodo, ruta, headers=cabeceras, json=cuerpo)
    assert respuesta.status_code == 403
    assert bus.published == []
    assert upstream.requests == []


async def test_cabecera_csrf_sin_cookie_403(client: httpx.AsyncClient, bus: FakeBus) -> None:
    cabeceras = await csrf(client)
    client.cookies.clear()
    respuesta = await client.put("/pwa/mode", headers=cabeceras, json={"mode": "night"})
    assert respuesta.status_code == 403
    assert bus.published == []


@pytest.mark.parametrize("valor", ["", "adivinado", "a.b", "ñ"])
async def test_par_cookie_cabecera_no_emitido_por_el_nucleo_403(
    client: httpx.AsyncClient, bus: FakeBus, valor: str
) -> None:
    client.cookies.set("sentinel_csrf", valor)
    crudas = [
        (b"tailscale-user-login", b"cesar@example.com"),
        (b"x-sentinel-csrf", valor.encode()),
        (b"content-type", b"application/json"),
    ]
    respuesta = await client.put("/pwa/mode", headers=crudas, content=b'{"mode":"night"}')
    assert respuesta.status_code == 403
    assert bus.published == []


async def test_mutacion_sin_identidad_es_401_antes_que_csrf(client: httpx.AsyncClient) -> None:
    cabeceras = await csrf(client)
    respuesta = await client.put(
        "/pwa/mode",
        headers={"X-Sentinel-CSRF": cabeceras["X-Sentinel-CSRF"]},
        json={"mode": "night"},
    )
    assert respuesta.status_code == 401


async def test_csrf_tambien_rige_con_sesion_de_enlace(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    assert (await client.get(await enlace(client))).status_code == 303
    sin = await client.put("/pwa/mode", json={"mode": "night"})
    assert sin.status_code == 403
    con = await client.put(
        "/pwa/mode",
        headers={"X-Sentinel-CSRF": client.cookies["sentinel_csrf"]},
        json={"mode": "night"},
    )
    assert con.status_code == 200
    assert bus.on("sentinel/mode")[0]["by"] == "pwa"


# --- operaciones de la PWA -----------------------------------------------------------------


async def test_pwa_cambia_el_modo_y_firma_como_pwa(client: httpx.AsyncClient, bus: FakeBus) -> None:
    cabeceras = await csrf(client)
    respuesta = await client.put("/pwa/mode", headers=cabeceras, json={"mode": "armed_away"})
    assert respuesta.status_code == 200
    assert respuesta.json()["by"] == "pwa"
    assert bus.on("sentinel/mode")[0]["mode"] == "armed_away"
    suplantado = await client.put(
        "/pwa/mode", headers=cabeceras, json={"mode": "home", "by": "telegram"}
    )
    assert suplantado.status_code == 422


async def test_pwa_reles(client: httpx.AsyncClient, bus: FakeBus) -> None:
    cabeceras = await csrf(client)
    assert (await client.post("/pwa/relays/sirena", headers=cabeceras, json={})).status_code == 200
    assert bus.on("casa/relay/sirena/set") == [{"pulse_s": 30}]
    desconocido = await client.post("/pwa/relays/garage", headers=cabeceras, json={"state": "on"})
    assert desconocido.status_code == 404
    assert (
        await client.post("/pwa/relays/luz_patio", headers=cabeceras, json={})
    ).status_code == 422


async def test_pwa_frase_toma_el_piso_y_llama_a_voice(
    client: httpx.AsyncClient, bus: FakeBus, upstream: Upstream
) -> None:
    cabeceras = await csrf(client)
    respuesta = await client.post("/pwa/phrases/paquete?camera=patio", headers=cabeceras)
    assert respuesta.status_code == 200
    piso = bus.on(FLOOR)[0]
    assert (piso["holder"], piso["camera"]) == ("owner", "patio")
    assert str(upstream.requests[0].url) == "http://voice:8081/speak"
    assert json.loads(upstream.requests[0].content) == {
        "camera": "patio",
        "phrase_id": "paquete",
        "holder": "owner_tts",
        "generation": piso["generation"],
    }


@pytest.mark.parametrize(
    ("ruta", "esperado"),
    [
        ("/pwa/phrases/inexistente?camera=porton", 404),
        ("/pwa/phrases/paquete?camera=garage", 422),
        ("/pwa/phrases/paquete?camera=..%2Fx", 422),
        ("/pwa/phrases/paquete", 422),
    ],
)
async def test_pwa_frase_invalida(
    client: httpx.AsyncClient, bus: FakeBus, upstream: Upstream, ruta: str, esperado: int
) -> None:
    cabeceras = await csrf(client)
    assert (await client.post(ruta, headers=cabeceras)).status_code == esperado
    assert bus.published == []
    assert upstream.requests == []


async def test_pwa_toma_y_suelta_el_piso_solo_como_owner(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    cabeceras = await csrf(client)
    await client.post(
        "/api/audio/floor/acquire",
        headers=AUTH,
        json={"holder": "bot", "camera": "porton", "ttl_s": 60},
    )
    tomado = await client.post(
        "/pwa/audio/floor/acquire",
        headers=cabeceras,
        json={"holder": "owner", "camera": "porton", "ttl_s": 120},
    )
    assert tomado.status_code == 200
    assert tomado.json()["holder"] == "owner"
    assert [c["action"] for c in bus.on(CONTROL)] == ["stop"]
    como_bot = await client.post(
        "/pwa/audio/floor/acquire",
        headers=cabeceras,
        json={"holder": "bot", "camera": "porton", "ttl_s": 120},
    )
    assert como_bot.status_code == 422
    suelta_bot = await client.post(
        "/pwa/audio/floor/release",
        headers=cabeceras,
        json={"holder": "bot", "generation": tomado.json()["generation"]},
    )
    assert suelta_bot.status_code == 422
    vieja = await client.post(
        "/pwa/audio/floor/release",
        headers=cabeceras,
        json={"holder": "owner", "generation": tomado.json()["generation"] - 1},
    )
    assert vieja.status_code == 409
    suelto = await client.post(
        "/pwa/audio/floor/release",
        headers=cabeceras,
        json={"holder": "owner", "generation": tomado.json()["generation"]},
    )
    assert suelto.status_code == 200
    assert suelto.json()["holder"] == "idle"
```

`services/core/tests/test_webrtc_proxy.py`:

```python
from __future__ import annotations

from collections.abc import AsyncIterator

import httpx
import pytest

from conftest import OWNER, Upstream

OFERTA = (
    b"v=0\r\no=- 46117317 2 IN IP4 127.0.0.1\r\ns=-\r\nt=0 0\r\nm=audio 9 UDP/TLS/RTP/SAVPF 111\r\n"
)
SDP = {"Content-Type": "application/sdp"}


@pytest.fixture
async def cabeceras(client: httpx.AsyncClient) -> dict[str, str]:
    respuesta = await client.get("/pwa/state", headers=OWNER)
    assert respuesta.status_code == 200
    return {**OWNER, **SDP, "X-Sentinel-CSRF": client.cookies["sentinel_csrf"]}


async def test_reenvia_la_oferta_a_go2rtc_y_devuelve_la_respuesta(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str]
) -> None:
    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=OFERTA)
    assert respuesta.status_code == 200
    assert respuesta.headers["content-type"].split(";")[0] == "application/sdp"
    assert respuesta.content == upstream.go2rtc_answer
    assert respuesta.headers["cache-control"] == "no-store"
    assert "location" not in respuesta.headers
    assert len(upstream.requests) == 1
    pedido = upstream.requests[0]
    assert pedido.method == "POST"
    assert str(pedido.url) == "http://go2rtc:1984/api/webrtc?src=porton"
    assert pedido.headers["content-type"] == "application/sdp"
    assert pedido.content == OFERTA
    for prohibida in ("authorization", "cookie", "tailscale-user-login", "x-sentinel-csrf"):
        assert prohibida not in pedido.headers


async def test_acepta_charset_en_el_content_type_y_200_de_go2rtc(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str]
) -> None:
    upstream.go2rtc_status = 200
    cabeceras["Content-Type"] = "Application/SDP; charset=utf-8"
    respuesta = await client.post("/pwa/live/patio/webrtc", headers=cabeceras, content=OFERTA)
    assert respuesta.status_code == 200
    assert str(upstream.requests[0].url) == "http://go2rtc:1984/api/webrtc?src=patio"


@pytest.mark.parametrize(
    "camara", ["garage", "PORTON", "por-ton", "porton.evil", "%2e%2e", "x" * 33, "go2rtc:1984"]
)
async def test_camara_no_listada_404(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str], camara: str
) -> None:
    respuesta = await client.post(f"/pwa/live/{camara}/webrtc", headers=cabeceras, content=OFERTA)
    assert respuesta.status_code == 404
    assert upstream.requests == []


@pytest.mark.parametrize(
    "ruta",
    [
        "/pwa/live/porton/webrtc?src=otra",
        "/pwa/live/porton/webrtc?dst=porton",
        "/pwa/live/porton/webrtc?url=http://169.254.169.254/",
        "/pwa/live/porton/webrtc?host=evil.example&port=22",
    ],
)
async def test_el_host_y_el_stream_nunca_vienen_del_cliente(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str], ruta: str
) -> None:
    cabeceras.update(
        {
            "X-Forwarded-Host": "evil.example",
            "Forwarded": "host=evil.example",
            "X-Original-URL": "http://evil.example/",
        }
    )
    respuesta = await client.post(ruta, headers=cabeceras, content=OFERTA)
    assert respuesta.status_code == 200
    assert str(upstream.requests[0].url) == "http://go2rtc:1984/api/webrtc?src=porton"
    assert "x-forwarded-host" not in upstream.requests[0].headers
    assert "forwarded" not in upstream.requests[0].headers


async def test_cuerpo_justo_en_el_tope_pasa(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str]
) -> None:
    oferta = b"v" * (64 * 1024)
    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=oferta)
    assert respuesta.status_code == 200
    assert len(upstream.requests[0].content) == 64 * 1024


async def test_cuerpo_grande_413(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str]
) -> None:
    oferta = b"v" * (64 * 1024 + 1)
    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=oferta)
    assert respuesta.status_code == 413
    assert upstream.requests == []


async def test_cuerpo_grande_en_trozos_sin_content_length_413(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str]
) -> None:
    async def trozos() -> AsyncIterator[bytes]:
        for _ in range(65):
            yield b"v" * 1024

    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=trozos())
    assert respuesta.status_code == 413
    assert upstream.requests == []


@pytest.mark.parametrize(
    "tipo", ["application/json", "text/plain", "application/x-www-form-urlencoded", ""]
)
async def test_solo_application_sdp_415(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str], tipo: str
) -> None:
    cabeceras["Content-Type"] = tipo
    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=OFERTA)
    assert respuesta.status_code == 415
    assert upstream.requests == []


async def test_oferta_vacia_422(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str]
) -> None:
    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=b"")
    assert respuesta.status_code == 422
    assert upstream.requests == []


@pytest.mark.parametrize("estado", [301, 302, 400, 404, 500])
async def test_go2rtc_rechaza_502_sin_seguir_redirecciones(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str], estado: int
) -> None:
    upstream.go2rtc_status = estado
    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=OFERTA)
    assert respuesta.status_code == 502
    assert len(upstream.requests) == 1
    assert upstream.go2rtc_answer not in respuesta.content


async def test_respuesta_de_go2rtc_demasiado_grande_502(
    client: httpx.AsyncClient, upstream: Upstream, cabeceras: dict[str, str]
) -> None:
    upstream.go2rtc_answer = b"a" * (64 * 1024 + 1)
    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=OFERTA)
    assert respuesta.status_code == 502


@pytest.mark.parametrize(
    ("error", "esperado"),
    [
        (httpx.ConnectTimeout("t"), 504),
        (httpx.ReadTimeout("t"), 504),
        (httpx.ConnectError("caido"), 502),
    ],
)
async def test_go2rtc_no_responde(
    client: httpx.AsyncClient,
    upstream: Upstream,
    cabeceras: dict[str, str],
    error: Exception,
    esperado: int,
) -> None:
    upstream.error = error
    respuesta = await client.post("/pwa/live/porton/webrtc", headers=cabeceras, content=OFERTA)
    assert respuesta.status_code == esperado
    assert "caido" not in respuesta.text


async def test_el_cliente_http_tiene_plazo_y_no_usa_proxy_del_entorno(app: object) -> None:
    cliente: httpx.AsyncClient = app.state.core.go2rtc  # type: ignore[attr-defined]
    assert cliente.timeout.connect is not None and cliente.timeout.connect <= 5
    assert cliente.timeout.read is not None and cliente.timeout.read <= 15
    assert cliente.follow_redirects is False
    assert cliente.trust_env is False
    assert str(cliente.base_url).rstrip("/") == "http://go2rtc:1984"


async def test_sin_identidad_401_y_login_ajeno_403(
    client: httpx.AsyncClient, upstream: Upstream
) -> None:
    assert (
        await client.post("/pwa/live/porton/webrtc", headers=SDP, content=OFERTA)
    ).status_code == 401
    ajeno = {**SDP, "Tailscale-User-Login": "intruso@example.com"}
    assert (
        await client.post("/pwa/live/porton/webrtc", headers=ajeno, content=OFERTA)
    ).status_code == 403
    assert upstream.requests == []
```

`services/core/tests/test_static.py`:

```python
from __future__ import annotations

import os
from pathlib import Path

import httpx
import pytest

from conftest import OWNER

CSP_SIN_INLINE = ("script-src 'self'", "style-src 'self'", "default-src 'none'")


async def test_raiz_sirve_index(client: httpx.AsyncClient) -> None:
    respuesta = await client.get("/", headers=OWNER)
    assert respuesta.status_code == 200
    assert "Mi Casa" in respuesta.text
    assert respuesta.headers["content-type"].startswith("text/html")
    for trozo in CSP_SIN_INLINE:
        assert trozo in respuesta.headers["content-security-policy"]
    assert "unsafe" not in respuesta.headers["content-security-policy"]
    assert respuesta.headers["x-content-type-options"] == "nosniff"
    assert respuesta.headers["referrer-policy"] == "no-referrer"
    assert respuesta.headers["cache-control"] == "no-cache"


async def test_live_sirve_live_html_y_cae_a_index_si_no_existe(
    client: httpx.AsyncClient, web_dir: Path
) -> None:
    respuesta = await client.get("/live/porton", headers=OWNER)
    assert respuesta.status_code == 200
    assert "En vivo" in respuesta.text
    (web_dir / "live.html").unlink()
    respaldo = await client.get("/live/patio", headers=OWNER)
    assert respaldo.status_code == 200
    assert "Mi Casa" in respaldo.text


@pytest.mark.parametrize(
    ("ruta", "tipo"),
    [
        ("/assets/app.js", "javascript"),
        ("/manifest.webmanifest", "application/manifest+json"),
        ("/index.html", "text/html"),
    ],
)
async def test_estaticos_con_su_tipo(client: httpx.AsyncClient, ruta: str, tipo: str) -> None:
    respuesta = await client.get(ruta, headers=OWNER)
    assert respuesta.status_code == 200
    assert tipo in respuesta.headers["content-type"]
    assert respuesta.headers["x-content-type-options"] == "nosniff"


@pytest.mark.parametrize(
    "ruta",
    [
        "/no-existe.js",
        "/assets",
        "/assets/",
        "/.secreto",
        "/assets/../.secreto",
        "/%2e%2e/fuera.txt",
        "/..%2ffuera.txt",
        "/assets/%2e%2e/%2e%2e/fuera.txt",
        "/%2e%2e/%2e%2e/%2e%2e/%2e%2e/etc/passwd",
        "//etc/passwd",
        "/assets//app.js",
        "/pwa/no-existe",
        "/api/no-existe",
    ],
)
async def test_fuera_de_web_o_inexistente_404(client: httpx.AsyncClient, ruta: str) -> None:
    respuesta = await client.get(ruta, headers=OWNER)
    assert respuesta.status_code in (401, 404)
    assert "fuera de web" not in respuesta.text
    assert "no servir" not in respuesta.text
    assert "root:" not in respuesta.text


async def test_enlace_simbolico_que_sale_de_web_404(
    client: httpx.AsyncClient, web_dir: Path, tmp_path: Path
) -> None:
    os.symlink(tmp_path / "fuera.txt", web_dir / "escape.txt")
    respuesta = await client.get("/escape.txt", headers=OWNER)
    assert respuesta.status_code == 404
    assert "fuera de web" not in respuesta.text


async def test_solo_get_en_estaticos(client: httpx.AsyncClient) -> None:
    for metodo in ("POST", "PUT", "DELETE", "PATCH"):
        respuesta = await client.request(metodo, "/index.html", headers=OWNER)
        assert respuesta.status_code == 405
```

**Verificación:**

1. Rojo: `bash $S/verificar.sh core 5 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_pwa.py tests/test_webrtc_proxy.py tests/test_static.py'`
   → fallan (404 en `/pwa/state`, `/` y `/live/porton`).
2. Verde: `bash $S/verificar.sh core 5 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
   → `341 passed` (suite completa hasta aquí), salida 0.

**Criterios de aceptación:** sin identidad 401; login fuera de la lista 403; enlace vencido, reusado
o con firma alterada 403; mutación sin CSRF 403 y sin efectos (ni MQTT ni HTTP saliente); cámara no
listada 404; cuerpo grande 413; el destino del proxy es siempre `http://go2rtc:1984/api/webrtc?src=<cámara>`;
nada fuera de `web_dir` se sirve.

**Commit:** `git add -- services/core && git commit --only -m "Agrega la PWA: identidad, sesión por enlace, CSRF, proxy WebRTC y estáticos" -- services/core`

## Tarea 6: Imagen Docker, `.env.example` y candados de empaquetado

**Archivos (crear):** `services/core/Dockerfile`, `services/core/.dockerignore`,
`services/core/.env.example`, `services/core/tests/test_packaging.py` (exactos, abajo).

`services/core/Dockerfile`:

```dockerfile
FROM python:3.12.16-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_COMPILE_BYTECODE=0 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    PATH="/opt/venv/bin:${PATH}"

COPY --from=ghcr.io/astral-sh/uv:0.13.5 /uv /usr/local/bin/uv

RUN groupadd --gid 10001 sentinel \
    && useradd --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin sentinel \
    && mkdir -p /app/web /data /config \
    && chown 10001:10001 /data

WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project
COPY src ./src
RUN uv sync --frozen --no-dev --no-editable

VOLUME ["/data"]
EXPOSE 8080
USER 10001:10001

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
    CMD ["python", "-c", "import sys, urllib.request; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8080/ready', timeout=3).status == 200 else 1)"]

CMD ["sentinel-core"]
```

`services/core/.dockerignore`:

```
.venv/
__pycache__/
.pytest_cache/
.mypy_cache/
.ruff_cache/
tests/
*.sqlite3*
.env
.env.*
```

`services/core/.env.example` (solo nombres y valores inertes; los tres secretos van vacíos):

```dotenv
# sentinel-core: solo nombres y valores inertes. Los secretos reales van en el entorno
# (compose / secrets), nunca en este archivo ni en git.

# Secretos (obligatorios; >= 32 caracteres los dos primeros). Generar: openssl rand -hex 32
SENTINEL_INTERNAL_TOKEN=
SENTINEL_LINK_SECRET=
MQTT_PASSWORD=

# PWA: host de `tailscale serve` (sin esquema ni puerto) y logins de Tailscale permitidos
PWA_HOST=equipo.tailnet-ejemplo.ts.net
PWA_ALLOWED_LOGINS=persona@example.com

# MQTT
MQTT_HOST=mosquitto
MQTT_PORT=1883
MQTT_USERNAME=core

# Destinos internos fijos (nunca los decide el cliente)
GO2RTC_URL=http://go2rtc:1984
VOICE_URL=http://voice:8081

# Rutas dentro del contenedor
CONFIG_DIR=/config
WEB_DIR=/app/web
DB_PATH=/data/core.sqlite3

# Reglas de alerta
ALERT_LABELS=person,car
ALERT_MIN_SCORE=0.7
ALERT_COOLDOWN_S=60
DEFAULT_MODE=home

# Piso de audio y sesión de la PWA (segundos)
BOT_FLOOR_TTL_S=180
OWNER_TTS_FLOOR_TTL_S=30
OWNER_LIVE_FLOOR_TTL_S=300
SESSION_TTL_S=3600
```

**Contratos:** contexto de build = `services/core`; `web/` y `config/` no entran a la imagen (los
monta el carril infra en `/app/web` y `/config`, solo lectura; `/data` es el volumen de SQLite, del
uid 10001). El `HEALTHCHECK` consulta `/ready` (base de datos y MQTT), no la mera existencia del
proceso. Un solo worker (el árbitro del piso vive en memoria del proceso).

**Test (escribirlo primero, exacto)** — `services/core/tests/test_packaging.py`:

```python
from __future__ import annotations

import asyncio
import re
from pathlib import Path
from typing import Any

import httpx
import pytest

from conftest import AUTH, CLAVE_ENLACES, INTERNO, FakeBus, FakeClock
from sentinel_core.app import create_app
from sentinel_core.bus import MqttBus
from sentinel_core.config import Settings

RAIZ = Path(__file__).resolve().parents[1]
SECRETOS = {"SENTINEL_INTERNAL_TOKEN", "SENTINEL_LINK_SECRET", "MQTT_PASSWORD"}


def _env_example() -> dict[str, str]:
    pares: dict[str, str] = {}
    for linea in (RAIZ / ".env.example").read_text(encoding="utf-8").splitlines():
        if linea.strip() and not linea.startswith("#"):
            clave, _, valor = linea.partition("=")
            assert clave not in pares, f"{clave} repetida"
            pares[clave] = valor
    return pares


def test_env_example_cataloga_exactamente_los_settings() -> None:
    assert set(_env_example()) == {nombre.upper() for nombre in Settings.model_fields}


def test_env_example_no_trae_secretos() -> None:
    pares = _env_example()
    for clave in SECRETOS:
        assert pares[clave] == "", f"{clave} debe ir vacía"
    texto = (RAIZ / ".env.example").read_text(encoding="utf-8")
    assert INTERNO not in texto
    assert CLAVE_ENLACES not in texto
    assert not re.search(r"[0-9a-f]{32,}", texto)


def test_env_example_con_secretos_puestos_es_un_entorno_valido(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    for clave, valor in _env_example().items():
        monkeypatch.setenv(clave, "s" * 40 if clave in SECRETOS else valor)
    ajustes = Settings()  # type: ignore[call-arg]
    assert ajustes.default_mode == "home"
    assert ajustes.labels == frozenset({"person", "car"})


def test_dockerfile_cumple_el_contrato_de_despliegue() -> None:
    texto = (RAIZ / "Dockerfile").read_text(encoding="utf-8")
    desde = re.findall(r"^FROM\s+(\S+)", texto, flags=re.MULTILINE)
    assert len(desde) >= 1
    for imagen in desde:
        assert re.fullmatch(r"python:3\.12\.\d+-slim(@sha256:[0-9a-f]{64})?", imagen), imagen
    for origen in re.findall(r"--from=(\S+)", texto):
        assert re.search(r":\d+\.\d+\.\d+", origen), f"{origen} sin etiqueta fija"
    assert "latest" not in texto
    assert re.search(r"^USER\s+10001(:10001)?\s*$", texto, flags=re.MULTILINE)
    assert texto.rindex("USER 10001") > texto.rindex("RUN ")
    assert re.search(r"^EXPOSE\s+8080\s*$", texto, flags=re.MULTILINE)
    assert re.search(r"^HEALTHCHECK\s+(?!NONE)", texto, flags=re.MULTILINE)
    salud = texto[texto.index("HEALTHCHECK") :]
    assert "urllib" in salud and "127.0.0.1:8080/ready" in salud
    assert "curl" not in texto and "wget" not in texto
    assert "--frozen" in texto
    assert "uv.lock" in texto
    assert not re.search(r"^ADD\s", texto, flags=re.MULTILINE)
    assert not re.search(r"(INTERNO|SECRET|PASSWORD)\s*=", texto)
    assert re.search(r'^CMD\s+\["sentinel-core"\]\s*$', texto, flags=re.MULTILINE)


def test_dockerignore_deja_fuera_secretos_y_bases() -> None:
    lineas = (RAIZ / ".dockerignore").read_text(encoding="utf-8").split()
    for patron in (".env", ".env.*", ".venv/", "*.sqlite3*", "tests/"):
        assert patron in lineas


def test_uv_lock_versionado_y_dependencias_con_tope() -> None:
    import tomllib

    assert (RAIZ / "uv.lock").is_file()
    proyecto = tomllib.loads((RAIZ / "pyproject.toml").read_text(encoding="utf-8"))["project"]
    todas = proyecto["dependencies"] + proyecto["optional-dependencies"]["dev"]
    for requisito in todas:
        assert ">=" in requisito and "<" in requisito, f"{requisito} sin tope superior"
    pesadas = {"torch", "onnxruntime", "faster-whisper", "coqui-tts", "celery", "sqlalchemy"}
    nombres = {re.split(r"[<>=\[ ]", r, maxsplit=1)[0].lower() for r in todas}
    assert nombres.isdisjoint(pesadas)


def test_fabrica_de_produccion_lee_el_entorno_y_no_conecta_al_importar(
    monkeypatch: pytest.MonkeyPatch, tmp_path: Path, config_dir: Path, web_dir: Path
) -> None:
    from sentinel_core.main import create_production_app

    entorno = {
        "SENTINEL_INTERNAL_TOKEN": INTERNO,
        "SENTINEL_LINK_SECRET": CLAVE_ENLACES,
        "MQTT_PASSWORD": "clave-de-prueba",
        "PWA_HOST": "casa.example",
        "CONFIG_DIR": str(config_dir),
        "WEB_DIR": str(web_dir),
        "DB_PATH": str(tmp_path / "prod.sqlite3"),
    }
    for clave, valor in entorno.items():
        monkeypatch.setenv(clave, valor)
    app = create_production_app()
    try:
        nucleo = app.state.core
        assert isinstance(nucleo.bus, MqttBus)
        assert nucleo.bus.connected is False
        assert (tmp_path / "prod.sqlite3").is_file()
    finally:
        asyncio.run(nucleo.aclose())


def test_uvicorn_arranca_sin_access_log_ni_cabeceras_de_proxy(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    import uvicorn

    from sentinel_core import main

    llamadas: list[tuple[tuple[Any, ...], dict[str, Any]]] = []
    monkeypatch.setattr(uvicorn, "run", lambda *a, **k: llamadas.append((a, k)))
    main.run()
    ((posicionales, opciones),) = llamadas
    assert posicionales == ("sentinel_core.main:create_production_app",)
    assert opciones["factory"] is True
    assert opciones["port"] == 8080
    assert opciones["workers"] == 1
    assert opciones["access_log"] is False
    assert opciones["proxy_headers"] is False
    assert opciones["server_header"] is False


async def test_el_ciclo_de_vida_corre_el_mantenimiento_y_cierra_todo(
    settings: Settings, clock: FakeClock
) -> None:
    bus = FakeBus()
    app = create_app(settings, bus=bus, clock=clock, tick_interval_s=0.01)
    transporte = httpx.ASGITransport(app=app)
    http = httpx.AsyncClient(transport=transporte, base_url="https://core.test")
    async with app.router.lifespan_context(app):
        tomado = await http.post(
            "/api/audio/floor/acquire",
            headers=AUTH,
            json={"holder": "owner", "camera": "porton", "ttl_s": 5},
        )
        assert tomado.status_code == 200
        clock.advance(6)
        for _ in range(200):
            await asyncio.sleep(0.01)
            if bus.on("sentinel/audio/floor")[-1]["holder"] == "idle":
                break
        assert bus.on("sentinel/audio/floor")[-1]["holder"] == "idle"
    await http.aclose()
    assert app.state.core.store.ping() is False
    await app.state.core.aclose()


async def test_un_fallo_del_mantenimiento_no_mata_el_ciclo(
    settings: Settings, clock: FakeClock, monkeypatch: pytest.MonkeyPatch
) -> None:
    bus = FakeBus()
    app = create_app(settings, bus=bus, clock=clock, tick_interval_s=0.01)
    nucleo = app.state.core
    original = nucleo.tick
    vueltas = 0

    async def tick_fragil() -> None:
        nonlocal vueltas
        vueltas += 1
        if vueltas == 1:
            raise RuntimeError("fallo transitorio")
        await original()

    monkeypatch.setattr(nucleo, "tick", tick_fragil)
    async with app.router.lifespan_context(app):
        for _ in range(200):
            await asyncio.sleep(0.01)
            if vueltas >= 3:
                break
    assert vueltas >= 3
```

**Verificación:**

1. Rojo: `bash $S/verificar.sh core 6 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_packaging.py'`
   → fallan (`FileNotFoundError` de `.env.example` y `Dockerfile`).
2. Verde: `bash $S/verificar.sh core 6 'cd services/core && uv run --extra dev pytest -q tests/test_packaging.py && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
   → `10 passed`, salida 0.
3. Imagen (necesita red para bajar la base):
   `bash $S/verificar.sh core 6 'docker build -q -t sentinel-core:verificacion services/core && docker run --rm --entrypoint python sentinel-core:verificacion -c "import os, sentinel_core.main; assert os.getuid() == 10001" && docker image rm sentinel-core:verificacion'`
   → imprime el `sha256:` de la imagen y sale 0.

**Criterios de aceptación:** imagen con base de versión fija, usuario 10001, `HEALTHCHECK` real,
instalación desde `uv.lock` (`--frozen`); `.env.example` cataloga exactamente los campos de
`Settings` y no trae secretos; uvicorn arranca sin access log ni cabeceras de proxy.

**Commit:** `git add -- services/core && git commit --only -m "Agrega la imagen Docker y el catálogo de entorno de sentinel-core" -- services/core`

## Verificación final

Desde la raíz del worktree, los tres con `verificar.sh core final`:

- `bash $S/verificar.sh core final 'cd services/core && uv lock --check && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`
  → `351 passed`, `All checks passed!`, `Success: no issues found`; salida 0.
- `bash $S/verificar.sh core final 'red-team-fuzzer .'` → `0 ALTO`; salida 0.
- `bash $S/verificar.sh core final 'universal-pattern-detector --with-semgrep .'` → salida 0 (los
  hallazgos `BAJO` de tamaño no bloquean, pero la guía de tamaño de la sección de patrones los evita).

Antes de entregar: `git status --short` sin cambios pendientes bajo `services/core`, y
`git diff --name-only 87b36c2..HEAD` solo con rutas de `services/core/` (más
`.superpowers/minimax/core/`).

## Reglas para el constructor

- TDD por tarea: tests exactos del plan → rojo registrado → implementación mínima → verde registrado →
  commit local. Los archivos de `tests/` no se editan después de copiarlos; `pyproject.toml`,
  `Dockerfile`, `.dockerignore`, `.env.example` y `.gitignore` van tal cual.
- Commits en español, sin ninguna atribución a IA (`Co-Authored-By` prohibido), siempre con
  `git commit --only -- <rutas>`. Nada de `push`, ni de tocar otras ramas.
- Sin red en los tests: MQTT con el doble en memoria de `conftest.py`, HTTP con `httpx.MockTransport`.
  No se agregan dependencias (ni `respx`, ni `amqtt`, ni `aiosqlite`, ni SQLAlchemy).
- Secretos solo por entorno. Nada de tokens, cookies, query strings, cuerpos ni PII en logs ni en
  mensajes de error.
- No tocar los scripts de la skill ni nada fuera de `services/core/` y `.superpowers/minimax/core/`.

## Fuera de alcance

- `deploy/` y `config/` (compose, Mosquitto y sus ACL, `tailscale serve`, montajes): carril infra.
- `web/` (la PWA en sí): carril web. Core solo sirve lo que encuentre en `/app/web`.
- `services/bot`, `services/voice`, `services/agent`.
- Cambios a `docs/` o al contrato (los defectos del contrato van en el informe del arquitecto).
- Endpoint de listado o consulta de alertas, multiusuario, sesiones revocables, TURN/ICE propio,
  cierre de sesiones WebRTC (`DELETE`), métricas, migraciones con Alembic.
- `push`, PR, despliegue y prueba con cámaras reales.

PLAN_LISTO
