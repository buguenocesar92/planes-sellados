# Plan: sentinel-core, contrato v2 (carril `icore`, slug `icore`)

Rama `feature/icore`, worktree `/home/cesar/Dev/worktrees/hhs-icore`. Solo se toca `services/core/`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos corren desde la raíz del worktree.

## Diagnóstico

El código de core ya está aprobado en `develop` (364 tests verdes). Este plan implementa solo el lado core de
«Contrato v2» (`docs/contracts/contratos.md:114-164`), más la corrección del arquitecto a B (abajo).

**B. Acceso a la PWA** (`contratos.md:124-135`):
- Hoy hay una sola app y un solo puerto: `app.py:127-147` registra `/api`, `/pwa`, `/`, `/live` y el comodín
  estático en la misma `FastAPI`, y `main.py:23-32` la sirve con `uvicorn.run(..., port=8080)`.
- `identidad.py:17-24` acepta `Tailscale-User-Login` de cualquier origen: cualquier contenedor de la red
  `sentinel` puede falsificarla contra `core:8080`.
- `middleware.py:26` manda `Permissions-Policy: microphone=(self), camera=(), geolocation=()`; el contrato fija
  `microphone=(self), camera=()`.
- Ya cumplen y solo se fijan con tests: canje `?t=` con 303 a la URL sin token (`pwa.py:137-145`) y cookie
  `sentinel_csrf` sin `HttpOnly`, `Secure`, `SameSite=Lax` al servir `/` y `/live/{camera}` (`pwa.py:177-189`).
- **Corrección del arquitecto a B (manda):** separar puertos no basta, porque cualquier contenedor también
  alcanza `core:8443`. Con `PWA_TRUST_TAILSCALE_HEADER=true` la cabecera se acepta SOLO si además la IP del par
  TCP (`request.client.host`, uvicorn con `proxy_headers=False`) está en la nueva lista `PWA_TRUSTED_PEER_IPS`
  (vacía por defecto: la cabecera nunca se acepta aunque trust sea true). En 8080 la cabecera se ignora siempre
  (las rutas de la PWA no existen ahí).

**C. Piso de audio** (`contratos.md:137-147`):
- `config.py:53` trae `owner_tts_floor_ttl_s` con defecto 30 (contrato: 20) y `actions.py:71-82` suelta el piso
  si voice falla (contrato: nadie lo suelta, vence solo).
- Nadie se suscribe a `sentinel/agent/status`: `core.py:70` solo suscribe `frigate/events`.
- No existe `POST /pwa/audio/floor/handback` (`pwa.py:98-109` solo tiene acquire y release).

**D. MQTT** (`contratos.md:149-153`): `bus.py:16,104,116` ya publica y suscribe todo con QoS 1 (se fija con
test). `sentinel/alerts/update` sale sin `event_id` ni `camera` en `actions.py:143-146` y `alerts.py:172-175`.

**E. Nombres** (`contratos.md:155-157`): `tests/conftest.py:25-35` usa la cámara `porton` con la zona `porton`
(Frigate no lo admite). Pasan a cámaras `entrada` y `trasera`, zonas `porton`, `antejardin`, `patio`.

**Empaquetado:** `Dockerfile:25,28-29` expone y vigila solo 8080.

**Decisión de los dos listeners (prototipada y verificada fuera del repo el 22-nov, uvicorn 0.54.0):** un
proceso, un bucle, dos `uvicorn.Server` con `asyncio.create_task(server.serve())`, cada uno con su propia app
`FastAPI`; las dos apps comparten el mismo `Core`. No son dos procesos (SQLite y el árbitro del piso son estado
en memoria de un solo dueño) ni una app con filtro por puerto (una ruta que no está registrada no puede
filtrarse por un fallo del filtro). Verificado con sockets reales:
- `GET :8080/pwa/state`, `/`, `/live/entrada` con login válido → 404; `GET :8443/api/state` con Bearer → 404.
- SIGTERM: `Server.serve()` (`uvicorn/server.py:89-91,332-349`) instala su manejador con `signal.signal`,
  restaura el anterior al salir y re-emite la señal: el segundo servidor la recibe primero, termina y la señal
  cae en el primero. Los dos cerraron en 0,3 s, salida por SIGTERM.
- Puerto ocupado en cualquiera de los dos: uvicorn hace `sys.exit` y el proceso muere con código 3 (no queda un
  listener solo). Esto se comprobó a mano con un subproceso; no va en la suite (un `SystemExit` dentro de una
  tarea rompe el bucle de pytest).
- El `lifespan` (mantenimiento y MQTT) cuelga solo de la app interna (`lifespan="on"`); la de la PWA va con
  `lifespan="off"`, así corre una sola vez.

Versiones: no cambia ninguna dependencia ni `uv.lock` (fastapi 0.165.0, starlette 1.10.0, uvicorn 0.54.0,
aiomqtt 2.5.1, httpx 0.28.1, las del lock). `httpx.ASGITransport(app=..., client=(ip, puerto))` existe en 0.28.1
y es lo que usan los tests para fijar la IP del par.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son arreglos de causa sobre módulos que ya existen: dos
  registros de rutas en vez de uno, una condición más en la identidad, un método en el árbitro y un manejador
  MQTT. No hay tres casos que justifiquen una abstracción nueva.

## Tarea 1: E, D y TTL de frases (fixtures, `alerts/update`, sin release)

**Archivos:** `services/core/tests/test_v2_fixtures_mqtt.py` (nuevo), `tests/conftest.py`,
`tests/test_{actions,alert_rules,config,correccion,floor,http_base,packaging,pwa,static,webrtc_proxy}.py`,
`src/sentinel_core/{actions,alerts,config}.py`, `.env.example`.

**Test nuevo, completo (`tests/test_v2_fixtures_mqtt.py`):**

```python
"""Contrato v2, D y E, y la parte de C que es solo TTL: fixtures, `alerts/update`, QoS y frases."""

from __future__ import annotations

import json
from types import SimpleNamespace
from typing import Any

import aiomqtt
import httpx
import pytest
from fastapi import FastAPI

from conftest import AUTH, EVENT_ID, FakeBus, FakeClock, Upstream, frigate_event
from sentinel_core.app import create_app
from sentinel_core.bus import MqttBus
from sentinel_core.config import Settings

EVENTS = "frigate/events"
NEW = "sentinel/alerts/new"
UPDATE = "sentinel/alerts/update"
FLOOR = "sentinel/audio/floor"


@pytest.fixture
async def alerta(client: httpx.AsyncClient, bus: FakeBus) -> dict[str, Any]:
    await client.put("/api/mode", headers=AUTH, json={"mode": "night"})
    await bus.deliver(EVENTS, frigate_event())
    creada = bus.on(NEW)[0]
    bus.published.clear()
    return creada


# --- E: cámaras y zonas con nombres distintos ----------------------------------------------


def test_los_fixtures_no_repiten_nombre_entre_camara_y_zona(app: FastAPI) -> None:
    camaras = app.state.core.house.cameras
    assert set(camaras) == {"entrada", "trasera"}
    assert camaras["entrada"].alert_zones == frozenset({"porton", "antejardin"})
    assert camaras["trasera"].alert_zones == frozenset({"patio"})
    zonas = set().union(*(camara.alert_zones for camara in camaras.values()))
    assert zonas.isdisjoint(camaras)


# --- D: alerts/update con event_id y camera ------------------------------------------------


async def test_update_de_una_accion_lleva_event_id_y_camera(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    ruta = f"/api/alerts/{alerta['alert_id']}/action"
    assert (await client.post(ruta, headers=AUTH, json={"action": "dismiss"})).status_code == 200
    assert bus.on(UPDATE) == [
        {
            "alert_id": alerta["alert_id"],
            "event_id": EVENT_ID,
            "camera": "entrada",
            "status": "dismissed",
            "clip_ready": False,
        }
    ]


async def test_update_de_clip_listo_lleva_event_id_y_camera(
    bus: FakeBus, alerta: dict[str, Any]
) -> None:
    await bus.deliver(EVENTS, frigate_event("end", has_clip=True))
    assert bus.on(UPDATE) == [
        {
            "alert_id": alerta["alert_id"],
            "event_id": EVENT_ID,
            "camera": "entrada",
            "status": "open",
            "clip_ready": True,
        }
    ]


# --- D: QoS 1 en publicación y suscripción -------------------------------------------------


class _Corte(Exception):
    """Corta el bucle infinito de `MqttBus.run()` desde el doble de sleep."""


class _ClienteMqtt:
    """Doble de `aiomqtt.Client`: anota el QoS de cada suscripción y publicación."""

    def __init__(self, mensajes: list[Any]) -> None:
        self._mensajes = mensajes
        self.suscripciones: dict[str, int] = {}
        self.publicados: list[tuple[str, int]] = []

    async def __aenter__(self) -> _ClienteMqtt:
        return self

    async def __aexit__(self, *exc: object) -> None:
        return None

    async def subscribe(self, topic: str, qos: int = 0) -> None:
        self.suscripciones[topic] = qos

    async def publish(self, topic: str, payload: str, qos: int = 0, retain: bool = False) -> None:
        self.publicados.append((topic, qos))

    @property
    def messages(self) -> Any:
        return self._iterar()

    async def _iterar(self) -> Any:
        for mensaje in self._mensajes:
            yield mensaje
        raise aiomqtt.MqttError("conexion perdida")


async def correr_bus_real(
    settings: Settings, clock: FakeClock, mensajes: list[Any]
) -> _ClienteMqtt:
    """Arma el núcleo sobre un `MqttBus` real con cliente doble y corre una conexión completa."""
    cliente = _ClienteMqtt(mensajes)

    async def dormir(_: float) -> None:
        raise _Corte

    bus = MqttBus(
        hostname="mosquitto",
        port=1883,
        username="core",
        password="clave",
        client_factory=lambda: cliente,
        sleep=dormir,
    )
    app = create_app(settings, bus=bus, clock=clock)
    try:
        await app.state.core.cambiar_modo("night", "api")
        with pytest.raises(_Corte):
            await bus.run()
    finally:
        await app.state.core.aclose()
    return cliente


async def test_qos_1_en_toda_suscripcion_y_publicacion(
    settings: Settings, clock: FakeClock
) -> None:
    evento = SimpleNamespace(topic=EVENTS, payload=json.dumps(frigate_event()).encode())
    cierre = SimpleNamespace(
        topic=EVENTS,
        payload=json.dumps(frigate_event("end", has_clip=True)).encode(),
    )
    cliente = await correr_bus_real(settings, clock, [evento, cierre])
    assert cliente.suscripciones[EVENTS] == 1
    assert set(cliente.suscripciones.values()) == {1}
    temas = {tema for tema, _ in cliente.publicados}
    assert {NEW, UPDATE, FLOOR, "sentinel/mode"} <= temas
    assert {qos for _, qos in cliente.publicados} == {1}


# --- C: la frase de César toma el piso con TTL y nadie lo suelta ---------------------------


def test_ttl_de_frase_por_defecto_20(settings: Settings) -> None:
    assert settings.owner_tts_floor_ttl_s == 20


async def test_la_frase_toma_el_piso_20_s_y_no_lo_suelta(
    client: httpx.AsyncClient, bus: FakeBus, alerta: dict[str, Any]
) -> None:
    ruta = f"/api/alerts/{alerta['alert_id']}/action"
    respuesta = await client.post(
        ruta, headers=AUTH, json={"action": "phrase", "phrase_id": "paquete"}
    )
    assert respuesta.status_code == 200
    pisos = bus.on(FLOOR)
    assert [p["holder"] for p in pisos] == ["owner"]
    assert pisos[0]["expires_at"] == "2026-11-22T03:10:20Z"


@pytest.mark.parametrize("estado_voice", [409, 500])
async def test_si_voice_falla_el_piso_tampoco_se_suelta_y_vence_solo(
    client: httpx.AsyncClient,
    app: FastAPI,
    bus: FakeBus,
    clock: FakeClock,
    upstream: Upstream,
    alerta: dict[str, Any],
    estado_voice: int,
) -> None:
    upstream.voice_status = estado_voice
    ruta = f"/api/alerts/{alerta['alert_id']}/action"
    respuesta = await client.post(
        ruta, headers=AUTH, json={"action": "phrase", "phrase_id": "paquete"}
    )
    assert respuesta.status_code == (409 if estado_voice == 409 else 502)
    assert [p["holder"] for p in bus.on(FLOOR)] == ["owner"]
    clock.advance(19)
    await app.state.core.tick()
    assert bus.on(FLOOR)[-1]["holder"] == "owner"
    clock.advance(1)
    await app.state.core.tick()
    assert bus.on(FLOOR)[-1]["holder"] == "idle"
```

**Código:**
- `config.py`: `owner_tts_floor_ttl_s` con `default=20`. `.env.example`: `OWNER_TTS_FLOOR_TTL_S=20`.
- `actions.py` `hablar()`: se quita el `try/except FallaDeVoz` que soltaba el piso (y el import de `FallaDeVoz`
  si queda sin uso). El piso `owner` se toma con `owner_tts_floor_ttl_s` y nadie lo suelta: vence solo, también
  si voice falla (soltarlo cambia la generación y cortaría una frase en curso). La excepción sigue subiendo.
- `actions.py` `_marcar()` publica `{"alert_id", "event_id": str(alerta["event_id"]), "camera":
  str(alerta["camera"]), "status", "clip_ready"}`. `alerts.py` `_cerrar_clip()` publica las mismas cinco claves
  (`event_id` del evento, `camera` de la fila de la alerta).

**Tests existentes que se ajustan (ninguno se borra ni se debilita; el contrato v2 cambia lo que afirman):**
1. `tests/conftest.py`: `CAMERAS_YML` pasa a
   `entrada: {name: "Entrada", audio_sink: entrada, alert_zones: [porton, antejardin]}` y
   `trasera: {name: "Patio trasero", audio_sink: parlante_patio, alert_zones: [patio]}` (misma forma YAML de
   bloque que hoy); en `frigate_event` solo cambia `"camera": "entrada"` (las zonas siguen `["porton"]`).
   Función nueva, antes del fixture `config_dir`:
   ```python
   def actualizacion(alerta: Mapping[str, Any], status: str, clip_ready: bool) -> dict[str, Any]:
       """Cuerpo de `sentinel/alerts/update` del contrato v2 (D): lleva `event_id` y `camera`."""
       return {
           "alert_id": alerta["alert_id"],
           "event_id": alerta["event_id"],
           "camera": alerta["camera"],
           "status": status,
           "clip_ready": clip_ready,
       }
   ```
2. Renombrado mecánico de cámara (E) en los archivos donde `porton`/`patio` son siempre cámara. Desde
   `services/core/tests`:
   `sed -i -E 's/porton/entrada/g; s/(["\/=])patio([^_a-zA-Z0-9])/\1trasera\2/g' test_correccion.py test_http_base.py test_floor.py test_packaging.py test_actions.py test_pwa.py test_static.py test_webrtc_proxy.py`
   (no toca `luz_patio`, `parlante_patio`, `del_patio` ni `200.1-patio`). Después, a mano:
   - `test_actions.py`: en `frigate_event(id="200.1-patio", camera="trasera", current_zones=["trasera"])` la zona
     vuelve a `["patio"]`.
   - `test_http_base.py::test_estado_inicial`: nombres `"Entrada"` y `"Patio trasero"`.
   - `test_webrtc_proxy.py`: los ids inválidos `"PORTON", "por-ton"` pasan a `"ENTRADA", "entra-da"`.
3. `test_alert_rules.py` y `test_config.py` (aquí `porton`/`patio` son a veces zona; a mano): toda cámara
   `porton` → `entrada` y cámara `patio` → `trasera` (`camera="patio"`, `alerta["camera"] == "porton"`,
   `{"camera": "../porton"}`, `[("patio", ["patio"])]` → `[("trasera", ["patio"])]`, `["porton", "patio"]` →
   `["entrada", "trasera"]`, `set(house.cameras)`, `house.cameras["porton"]` → `["entrada"]` con nombre
   `"Entrada"`, `house.cameras["patio"]` → `["trasera"]`). Las zonas (`current_zones`, `alert_zones`, `zones`)
   no cambian. Las líneas 37-38 de `test_config.py` (YAML inválido propio) no se tocan.
4. `alerts/update` (D): las seis comparaciones exactas del cuerpo usan `actualizacion(alerta, status, clip)` de
   `conftest`: `test_actions.py` (acción bot, dismiss, y las dos de `test_el_estado_de_la_alerta_viaja_con_clip_ready`)
   y `test_alert_rules.py` (`test_end_con_clip_publica_clip_ready_una_sola_vez` y
   `test_las_alertas_y_el_dedupe_sobreviven_al_reinicio`).
5. TTL y release (C), en `test_actions.py`:
   - `test_accion_frase_toma_el_piso_como_owner_y_llama_a_voice`: `expires_at` pasa a `"2026-11-22T03:10:20Z"`.
   - `test_accion_frase_si_voice_falla_devuelve_el_piso` se renombra a
     `test_accion_frase_si_voice_falla_el_piso_no_se_suelta` y, igual que
     `test_accion_frase_si_voice_no_responde_502`, afirma `[m["holder"] for m in bus.on(FLOOR)] == ["owner"]`
     (antes `["owner", "idle"]`). Los códigos HTTP esperados no cambian.
6. Al final `ruff format tests` (reacomoda una línea larga).

**Verificación:**
1. Rojo: `bash $S/verificar.sh icore 1 --rojo 'cd services/core && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q tests/test_v2_fixtures_mqtt.py'`
   → fallan los tests de fixtures, `update` y TTL; `verificar.sh` sale 0.
2. Verde: `bash $S/verificar.sh icore 1 'cd services/core && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff format --check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev mypy'`
   → `372 passed` (364 + 8), ruff y mypy sin hallazgos.

**Aceptación:** ninguna cámara de los fixtures se llama como una zona; `alerts/update` lleva las cinco claves en
los dos sitios; toda publicación y suscripción del bus real va con QoS 1; la frase toma el piso 20 s y no se
suelta ni cuando voice falla. Commit: `git commit --only -- services/core`.

## Tarea 2: B, dos apps y quién entra a la PWA

**Archivos:** `tests/test_v2_acceso_pwa.py` (nuevo), `tests/conftest.py`, `tests/test_pwa.py`,
`src/sentinel_core/{app,config,identidad,middleware}.py`, `.env.example`.

**Test nuevo, completo (`tests/test_v2_acceso_pwa.py`):**

```python
"""Contrato v2, B: quién entra a la PWA y qué rutas existen en cada puerto."""

from __future__ import annotations

from collections.abc import AsyncIterator, Callable
from contextlib import asynccontextmanager
from http.cookies import SimpleCookie
from pathlib import Path
from typing import Any
from urllib.parse import urlsplit

import httpx
import pytest
from fastapi import FastAPI
from pydantic import ValidationError

from conftest import AUTH, OWNER, FakeBus, FakeClock, make_settings
from sentinel_core.app import create_app
from sentinel_core.config import Settings

GATEWAY = "172.30.0.1"
VECINO = "172.30.0.7"
RUTAS_PWA = ["/", "/live/entrada", "/pwa/state", "/assets/app.js", "/manifest.webmanifest"]

Fabrica = Callable[..., Any]


@pytest.fixture
def levantar(tmp_path: Path, config_dir: Path, web_dir: Path, clock: FakeClock) -> Fabrica:
    """Arma un núcleo con los ajustes pedidos y da un cliente por puerto y por IP de origen."""

    @asynccontextmanager
    async def _levantar(**ajustes: Any) -> AsyncIterator[Callable[..., httpx.AsyncClient]]:
        app = create_app(
            make_settings(tmp_path, config_dir, web_dir, **ajustes), bus=FakeBus(), clock=clock
        )
        abiertos: list[httpx.AsyncClient] = []

        def cliente(puerto: int, par: str = GATEWAY) -> httpx.AsyncClient:
            asgi: FastAPI = app if puerto == 8080 else app.state.pwa
            transporte = httpx.ASGITransport(app=asgi, client=(par, 40000))
            http = httpx.AsyncClient(transport=transporte, base_url="https://core.test")
            abiertos.append(http)
            return http

        try:
            yield cliente
        finally:
            for http in abiertos:
                await http.aclose()
            await app.state.core.aclose()

    return _levantar


def cookies_puestas(respuesta: httpx.Response) -> dict[str, Any]:
    galletas: dict[str, Any] = {}
    for cruda in respuesta.headers.get_list("set-cookie"):
        jarra: SimpleCookie = SimpleCookie()
        jarra.load(cruda)
        galletas.update(jarra)
    return galletas


async def enlace(api: httpx.AsyncClient, camera: str = "entrada") -> str:
    respuesta = await api.post("/api/live-links", headers=AUTH, json={"camera": camera})
    partes = urlsplit(respuesta.json()["url"])
    return f"{partes.path}?{partes.query}"


# --- los valores por defecto son los seguros -----------------------------------------------


def test_por_defecto_la_cabecera_no_se_cree_y_no_hay_pares() -> None:
    assert Settings.model_fields["pwa_trust_tailscale_header"].default is False
    assert Settings.model_fields["pwa_trusted_peer_ips"].default == ""


def test_la_lista_de_pares_se_normaliza(tmp_path: Path, config_dir: Path, web_dir: Path) -> None:
    ajustes = make_settings(
        tmp_path, config_dir, web_dir, pwa_trusted_peer_ips=" 172.30.0.1 , ,FD00::1 "
    )
    assert ajustes.trusted_peer_ips == frozenset({"172.30.0.1", "fd00::1"})


@pytest.mark.parametrize("valor", ["172.30.0.0/16", "gateway", "*", "172.30.0.1;172.30.0.2"])
def test_la_lista_de_pares_solo_admite_ip_literales(
    tmp_path: Path, config_dir: Path, web_dir: Path, valor: str
) -> None:
    with pytest.raises(ValidationError):
        make_settings(tmp_path, config_dir, web_dir, pwa_trusted_peer_ips=valor)


# --- 8443: la cabecera sola no abre la PWA -------------------------------------------------


@pytest.mark.parametrize("ruta", RUTAS_PWA)
@pytest.mark.parametrize(
    ("ajustes", "par"),
    [
        ({"pwa_trust_tailscale_header": False, "pwa_trusted_peer_ips": ""}, GATEWAY),
        ({"pwa_trust_tailscale_header": False, "pwa_trusted_peer_ips": GATEWAY}, GATEWAY),
        ({"pwa_trust_tailscale_header": True, "pwa_trusted_peer_ips": ""}, GATEWAY),
        ({"pwa_trust_tailscale_header": True, "pwa_trusted_peer_ips": ""}, "127.0.0.1"),
        ({"pwa_trust_tailscale_header": True, "pwa_trusted_peer_ips": GATEWAY}, VECINO),
    ],
)
async def test_la_cabecera_sola_no_entra_por_8443(
    levantar: Fabrica, ajustes: dict[str, Any], par: str, ruta: str
) -> None:
    async with levantar(**ajustes) as cliente:
        respuesta = await cliente(8443, par).get(ruta, headers=OWNER)
        assert respuesta.status_code in (401, 403)
        assert "Mi Casa" not in respuesta.text


async def test_un_vecino_no_falsea_el_par_con_cabeceras_de_proxy(levantar: Fabrica) -> None:
    ajustes = {"pwa_trust_tailscale_header": True, "pwa_trusted_peer_ips": GATEWAY}
    falsas = {
        **OWNER,
        "X-Forwarded-For": GATEWAY,
        "Forwarded": f"for={GATEWAY}",
        "X-Real-IP": GATEWAY,
    }
    async with levantar(**ajustes) as cliente:
        respuesta = await cliente(8443, VECINO).get("/pwa/state", headers=falsas)
        assert respuesta.status_code == 401


async def test_la_mutacion_con_cabecera_sola_no_cambia_nada(levantar: Fabrica) -> None:
    async with levantar(pwa_trust_tailscale_header=False) as cliente:
        pwa = cliente(8443)
        respuesta = await pwa.put(
            "/pwa/mode", headers={**OWNER, "X-Sentinel-CSRF": "x"}, json={"mode": "night"}
        )
        assert respuesta.status_code in (401, 403)
        estado = await cliente(8080).get("/api/state", headers=AUTH)
        assert estado.json()["mode"] == "home"


@pytest.mark.parametrize("login", ["cesar@example.com", "CESAR@Example.com"])
async def test_con_confianza_par_declarado_y_login_permitido_entra(
    levantar: Fabrica, login: str
) -> None:
    ajustes = {"pwa_trust_tailscale_header": True, "pwa_trusted_peer_ips": f"10.9.9.9,{GATEWAY}"}
    async with levantar(**ajustes) as cliente:
        pwa = cliente(8443, GATEWAY)
        cabecera = {"Tailscale-User-Login": login}
        assert (await pwa.get("/pwa/state", headers=cabecera)).status_code == 200
        assert (await pwa.get("/", headers=cabecera)).status_code == 200
        intruso = {"Tailscale-User-Login": "intruso@example.com"}
        assert (await pwa.get("/pwa/state", headers=intruso)).status_code == 403
        assert (await pwa.get("/pwa/state")).status_code == 401


# --- 8443 con el defecto: solo la sesión del enlace firmado --------------------------------


async def test_el_enlace_firmado_abre_la_pwa_con_el_defecto(levantar: Fabrica) -> None:
    async with levantar(pwa_trust_tailscale_header=False, pwa_trusted_peer_ips="") as cliente:
        pwa = cliente(8443, VECINO)
        ruta = await enlace(cliente(8080))
        canje = await pwa.get(ruta)
        assert canje.status_code == 303
        assert canje.headers["location"] == "/live/entrada"
        assert "t=" not in canje.headers["location"]
        galletas = cookies_puestas(canje)
        assert galletas["sentinel_session"]["httponly"] is True
        pagina = await pwa.get("/live/entrada")
        assert pagina.status_code == 200
        assert (await pwa.get("/pwa/state")).status_code == 200
        cabeceras = {"X-Sentinel-CSRF": pwa.cookies["sentinel_csrf"]}
        cambio = await pwa.put("/pwa/mode", headers=cabeceras, json={"mode": "night"})
        assert cambio.status_code == 200


@pytest.mark.parametrize("ruta", ["/", "/live/entrada"])
async def test_la_cookie_csrf_sale_con_los_atributos_exactos(levantar: Fabrica, ruta: str) -> None:
    async with levantar(pwa_trust_tailscale_header=False) as cliente:
        pwa = cliente(8443)
        assert (await pwa.get(await enlace(cliente(8080)))).status_code == 303
        del pwa.cookies["sentinel_csrf"]
        respuesta = await pwa.get(ruta)
        assert respuesta.status_code == 200
        (cruda,) = [c for c in respuesta.headers.get_list("set-cookie") if "sentinel_csrf" in c]
        atributos = {parte.strip().lower() for parte in cruda.split(";")[1:]}
        assert atributos == {"path=/", "samesite=lax", "secure"}
        assert "httponly" not in cruda.lower()


# --- cada ruta existe en un solo puerto ----------------------------------------------------


@pytest.mark.parametrize(
    ("metodo", "ruta"),
    [
        ("GET", "/pwa/state"),
        ("PUT", "/pwa/mode"),
        ("POST", "/pwa/relays/sirena"),
        ("POST", "/pwa/phrases/paquete?camera=entrada"),
        ("POST", "/pwa/audio/floor/acquire"),
        ("POST", "/pwa/audio/floor/release"),
        ("POST", "/pwa/audio/floor/handback"),
        ("POST", "/pwa/live/entrada/webrtc"),
        ("GET", "/"),
        ("GET", "/live/entrada"),
        ("GET", "/live/entrada?t=abc"),
        ("GET", "/assets/app.js"),
        ("GET", "/manifest.webmanifest"),
    ],
)
async def test_en_8080_no_existe_la_pwa_ni_con_login_valido(
    levantar: Fabrica, metodo: str, ruta: str
) -> None:
    ajustes = {"pwa_trust_tailscale_header": True, "pwa_trusted_peer_ips": GATEWAY}
    async with levantar(**ajustes) as cliente:
        cabeceras = {**OWNER, **AUTH, "X-Sentinel-CSRF": "x"}
        respuesta = await cliente(8080, GATEWAY).request(metodo, ruta, headers=cabeceras)
        assert respuesta.status_code == 404
        assert "Mi Casa" not in respuesta.text


@pytest.mark.parametrize(
    ("metodo", "ruta"),
    [
        ("GET", "/api"),
        ("GET", "/api/"),
        ("GET", "/api/state"),
        ("PUT", "/api/mode"),
        ("POST", "/api/live-links"),
        ("POST", "/api/audio/floor/acquire"),
        ("POST", "/api/relays/sirena"),
        ("DELETE", "/api/state"),
        ("GET", "/api/no-existe"),
    ],
)
async def test_en_8443_no_existe_la_api_ni_con_bearer_ni_con_sesion(
    levantar: Fabrica, metodo: str, ruta: str
) -> None:
    async with levantar() as cliente:
        pwa = cliente(8443)
        assert (await pwa.get(await enlace(cliente(8080)))).status_code == 303
        cuerpo = {"camera": "entrada", "mode": "night"}
        respuesta = await pwa.request(metodo, ruta, headers={**AUTH, **OWNER}, json=cuerpo)
        assert respuesta.status_code == 404
        estado = await cliente(8080).get("/api/state", headers=AUTH)
        assert estado.json()["mode"] == "home"


async def test_ready_solo_en_8080_y_health_en_los_dos(levantar: Fabrica) -> None:
    async with levantar() as cliente:
        assert (await cliente(8080).get("/health")).json() == {"status": "ok"}
        assert (await cliente(8443).get("/health")).json() == {"status": "ok"}
        assert (await cliente(8080).get("/ready")).status_code == 200
        negado = await cliente(8443).get("/ready")
        assert negado.status_code in (401, 404)
        assert "mqtt" not in negado.text


# --- cabeceras ------------------------------------------------------------------------------


@pytest.mark.parametrize(("puerto", "ruta"), [(8443, "/health"), (8443, "/"), (8080, "/health")])
async def test_permissions_policy_del_contrato(levantar: Fabrica, puerto: int, ruta: str) -> None:
    async with levantar() as cliente:
        respuesta = await cliente(puerto).get(ruta)
        assert respuesta.headers["permissions-policy"] == "microphone=(self), camera=()"
```

**Código:**
- `config.py` (`Settings`, tras `pwa_allowed_logins`; `import ipaddress`):
  ```python
  pwa_trust_tailscale_header: bool = False
  pwa_trusted_peer_ips: str = ""

  @field_validator("pwa_trusted_peer_ips")
  @classmethod
  def _validar_pares(cls, valor: str) -> str:
      """Lista de IP literales separadas por coma, ya normalizada. Sin redes ni nombres."""
      try:
          pares = [str(ipaddress.ip_address(p.strip())) for p in valor.split(",") if p.strip()]
      except ValueError as exc:
          raise ValueError("pwa_trusted_peer_ips solo admite direcciones IP literales") from exc
      return ",".join(pares)

  @property
  def trusted_peer_ips(self) -> frozenset[str]:
      return frozenset(parte for parte in self.pwa_trusted_peer_ips.split(",") if parte)
  ```
- `identidad.py`: `exigir_identidad` queda: sesión válida → entra; si no `_par_de_confianza(request, nucleo)` →
  401 «identidad requerida» (aunque venga la cabecera); si sí, la lógica actual de la cabecera (401 sin login,
  403 login no permitido).
  ```python
  def _par_de_confianza(request: Request, nucleo: Core) -> bool:
      if not nucleo.settings.pwa_trust_tailscale_header or request.client is None:
          return False
      try:
          par = str(ipaddress.ip_address(request.client.host))
      except ValueError:
          return False
      return par in nucleo.settings.trusted_peer_ips
  ```
  Nunca se lee `X-Forwarded-For`, `Forwarded` ni `X-Real-IP`.
- `middleware.py`: `("permissions-policy", "microphone=(self), camera=()")`.
- `app.py`: `create_app(...)` conserva la firma y devuelve la **app interna** (8080). Construye dos
  `AppEndurecida`: `api` (con `lifespan=lifespan`) y `pwa` (sin lifespan); a las dos les pone
  `state.core = nucleo` y `_registrar_errores`; además `api.state.pwa = pwa`. `_registrar_rutas` se parte en:
  ```python
  TODOS_LOS_METODOS = ["GET", "HEAD", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"]

  def _registrar_rutas_api(app: FastAPI) -> None:      # 8080
      app.include_router(router_api, prefix="/api")
      app.add_api_route("/health", _health, methods=["GET"])
      # y `/ready`, igual que hoy. Nada más: lo demás es 404.

  def _registrar_rutas_pwa(app: FastAPI) -> None:      # 8443
      app.include_router(router_pwa)
      app.include_router(router_webrtc, prefix="/pwa")
      app.include_router(router_web)
      app.add_api_route("/health", _health, methods=["GET"])

      @app.api_route("/api", methods=TODOS_LOS_METODOS)
      @app.api_route("/api/{resto:path}", methods=TODOS_LOS_METODOS)
      async def sin_api() -> None:
          raise HTTPException(status_code=404, detail="Not Found")

      app.include_router(router_static)                # el comodín, siempre al final
  ```
  El 404 explícito de `/api` va antes del comodín estático: sin él, el comodín respondería 401 o 405. `/ready`
  no se registra en la PWA (cae al comodín: 401 sin sesión, nunca muestra el estado de MQTT).
- `.env.example`: bajo `PWA_ALLOWED_LOGINS` se agregan `PWA_TRUST_TAILSCALE_HEADER=false` y
  `PWA_TRUSTED_PEER_IPS=` (vacía), con comentario: «IP literales separadas por coma; debe ser la IP del gateway
  de la red docker por la que entra el puerto publicado 127.0.0.1:8443. Vacía: la cabecera no se acepta nunca,
  aunque PWA_TRUST_TAILSCALE_HEADER sea true».
- `main.py` no cambia en esta tarea (sigue sirviendo solo la app interna; la Tarea 3 agrega el 8443).

**Tests existentes que se ajustan:**
1. `tests/conftest.py`, `make_settings`: agrega `"pwa_trust_tailscale_header": True` y
   `"pwa_trusted_peer_ips": "127.0.0.1"` (la IP de par por defecto de `httpx.ASGITransport`), con el comentario
   «la suite anterior al contrato v2 ejercita el modo con cabecera; el defecto y la separación por puerto se
   prueban en tests/test_v2_*.py». Así `test_pwa.py`, `test_static.py`, `test_webrtc_proxy.py` y
   `test_correccion.py` siguen probando lo mismo que hoy sin tocarse.
2. `tests/conftest.py`: el fixture `client` pasa a hablar con las dos apps como «alguien que alcanza los dos
   puertos», y se agregan `api_client` y `pwa_client` (un solo puerto):
   ```python
   class DosPuertos:
       """`/api*` y `/ready` van a la app interna (8080); el resto a la de la PWA (8443)."""

       def __init__(self, api: FastAPI) -> None:
           self.api = api
           self.pwa: FastAPI = api.state.pwa

       async def __call__(self, scope: Any, receive: Any, send: Any) -> None:
           ruta = str(scope.get("path", ""))
           interna = ruta == "/ready" or ruta == "/api" or ruta.startswith("/api/")
           await (self.api if interna else self.pwa)(scope, receive, send)


   def cliente_http(asgi: Any) -> httpx.AsyncClient:
       return httpx.AsyncClient(transport=httpx.ASGITransport(app=asgi), base_url="https://core.test")
   ```
   `client` usa `cliente_http(DosPuertos(app))`, `api_client` usa `cliente_http(app)` y `pwa_client` usa
   `cliente_http(app.state.pwa)` (los tres como fixtures `async` con `async with ... as http: yield http`).
3. `tests/test_pwa.py::test_lista_vacia_no_deja_entrar_a_nadie`: el transporte pasa a
   `httpx.ASGITransport(app=app.state.pwa)` (la PWA ya no vive en la app que devuelve `create_app`).

**Verificación:**
1. Rojo: `bash $S/verificar.sh icore 2 --rojo 'cd services/core && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q tests/test_v2_acceso_pwa.py'`
2. Verde: `bash $S/verificar.sh icore 2 'cd services/core && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff format --check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev mypy'`
   → `436 passed` (372 + 64).

**Aceptación (seguridad):** con los valores por defecto la cabecera sola da 401 en 8443; con trust=true y lista
vacía, o par fuera de la lista, o cabeceras de proxy falsas, también; con trust=true + par en la lista + login
permitido, 200; por 8080 ninguna ruta de la PWA existe (404) ni con login válido; por 8443 `/api/*` es 404 en
todo método, ni con Bearer ni con sesión. Commit: `git commit --only -- services/core`.

## Tarea 3: B, los dos listeners y la imagen

**Archivos:** `tests/test_v2_puertos.py` (nuevo), `tests/test_packaging.py`, `src/sentinel_core/main.py`,
`Dockerfile`.

**Test nuevo, completo (`tests/test_v2_puertos.py`; sockets reales solo en `127.0.0.1`, puertos efímeros):**

```python
"""Contrato v2, B: los dos listeners de verdad, en un proceso y un bucle, sobre loopback."""

from __future__ import annotations

import asyncio
import re
from collections.abc import AsyncIterator
from pathlib import Path

import httpx
import pytest
import uvicorn
from fastapi import FastAPI

from conftest import AUTH, OWNER, FakeBus, FakeClock
from sentinel_core import main
from sentinel_core.app import create_app
from sentinel_core.config import Settings

RAIZ = Path(__file__).resolve().parents[1]


def _puerto(servidor: uvicorn.Server) -> int:
    return int(servidor.servers[0].sockets[0].getsockname()[1])


async def _esperar(condicion: object, tarea: asyncio.Task[None]) -> None:
    for _ in range(500):
        if condicion():  # type: ignore[operator]
            return
        assert not tarea.done(), "los servidores terminaron antes de tiempo"
        await asyncio.sleep(0.01)
    raise AssertionError("los servidores no arrancaron")


@pytest.fixture
async def servidores(
    settings: Settings, clock: FakeClock
) -> AsyncIterator[tuple[FastAPI, int, int, asyncio.Task[None]]]:
    """Levanta la API y la PWA en puertos efímeros de 127.0.0.1 con `main.servir`."""
    app = create_app(settings, bus=FakeBus(), clock=clock, tick_interval_s=0.01)
    par = main.construir_servidores(app, host="127.0.0.1", puerto_api=0, puerto_pwa=0)
    tarea = asyncio.create_task(main.servir(par))
    await _esperar(lambda: all(servidor.started for servidor in par), tarea)
    try:
        yield app, _puerto(par[0]), _puerto(par[1]), tarea
    finally:
        for servidor in par:
            servidor.should_exit = True
        await asyncio.wait_for(tarea, timeout=10)


def _http(puerto: int) -> httpx.AsyncClient:
    return httpx.AsyncClient(base_url=f"http://127.0.0.1:{puerto}", trust_env=False, timeout=5)


async def test_los_dos_puertos_sirven_cosas_distintas_en_el_mismo_proceso(
    servidores: tuple[FastAPI, int, int, asyncio.Task[None]],
) -> None:
    _, puerto_api, puerto_pwa, _ = servidores
    assert puerto_api != puerto_pwa
    async with _http(puerto_api) as api, _http(puerto_pwa) as pwa:
        assert (await api.get("/health")).status_code == 200
        assert (await pwa.get("/health")).status_code == 200
        assert (await api.get("/api/state", headers=AUTH)).status_code == 200
        assert (await api.get("/ready")).status_code == 200
        # Por 8080, con login válido (y el par 127.0.0.1 declarado en los ajustes de prueba) y
        # sin sesión, la PWA no existe.
        for ruta in ("/pwa/state", "/", "/live/entrada", "/assets/app.js"):
            assert (await api.get(ruta, headers=OWNER)).status_code == 404
        # Por 8443 la API interna no existe, ni con el Bearer correcto.
        assert (await pwa.get("/api/state", headers=AUTH)).status_code == 404
        cuerpo = {"mode": "night"}
        assert (await pwa.put("/api/mode", headers=AUTH, json=cuerpo)).status_code == 404
        assert (await pwa.get("/pwa/state")).status_code == 401
        assert (await pwa.get("/pwa/state", headers=OWNER)).status_code == 200
        assert "server" not in (await pwa.get("/health")).headers
        assert "server" not in (await api.get("/health")).headers


async def test_el_lifespan_corre_una_sola_vez_y_cierra_al_parar(
    settings: Settings, clock: FakeClock, monkeypatch: pytest.MonkeyPatch
) -> None:
    app = create_app(settings, bus=FakeBus(), clock=clock, tick_interval_s=0.01)
    nucleo = app.state.core
    vueltas = 0
    original = nucleo.tick

    async def contar() -> None:
        nonlocal vueltas
        vueltas += 1
        await original()

    monkeypatch.setattr(nucleo, "tick", contar)
    par = main.construir_servidores(app, host="127.0.0.1", puerto_api=0, puerto_pwa=0)
    tarea = asyncio.create_task(main.servir(par))
    await _esperar(lambda: all(servidor.started for servidor in par) and vueltas >= 2, tarea)
    assert nucleo.store.ping() is True
    # Parar uno solo (lo que hace la señal con el último que arrancó) arrastra al otro.
    par[1].should_exit = True
    await asyncio.wait_for(tarea, timeout=10)
    assert all(servidor.should_exit for servidor in par)
    assert nucleo.store.ping() is False
    paradas = vueltas
    await asyncio.sleep(0.05)
    assert vueltas == paradas


def test_dockerfile_expone_y_vigila_los_dos_puertos() -> None:
    texto = (RAIZ / "Dockerfile").read_text(encoding="utf-8")
    assert re.search(r"^EXPOSE\s+8080\s+8443\s*$", texto, flags=re.MULTILINE)
    salud = texto[texto.index("HEALTHCHECK") :]
    assert "127.0.0.1:8080/ready" in salud
    assert "127.0.0.1:8443/health" in salud
    assert "curl" not in texto and "wget" not in texto
```

**Código (`main.py`, completo salvo imports y `create_production_app`, que no cambia):**
```python
PUERTO_API = 8080
PUERTO_PWA = 8443
ANFITRION = "0.0.0.0"  # noqa: S104 - dentro del contenedor; compose publica solo 127.0.0.1:8443


def _config(
    app: FastAPI, *, host: str, port: int, lifespan: Literal["on", "off"]
) -> uvicorn.Config:
    return uvicorn.Config(
        app, host=host, port=port, lifespan=lifespan,
        workers=1, access_log=False, proxy_headers=False, server_header=False,
    )


def construir_servidores(
    api: FastAPI, *, host: str = ANFITRION, puerto_api: int = PUERTO_API, puerto_pwa: int = PUERTO_PWA
) -> tuple[uvicorn.Server, uvicorn.Server]:
    """La API interna (con lifespan) y la PWA (`api.state.pwa`, sin lifespan)."""
    interno = _config(api, host=host, port=puerto_api, lifespan="on")
    publico = _config(api.state.pwa, host=host, port=puerto_pwa, lifespan="off")
    return uvicorn.Server(interno), uvicorn.Server(publico)


async def servir(servidores: tuple[uvicorn.Server, uvicorn.Server]) -> None:
    """Los dos servidores en el mismo bucle; si uno termina, el otro también."""
    tareas = [asyncio.create_task(servidor.serve()) for servidor in servidores]
    try:
        await asyncio.wait(tareas, return_when=asyncio.FIRST_COMPLETED)
    finally:
        for servidor in servidores:
            servidor.should_exit = True
        await asyncio.gather(*tareas, return_exceptions=True)
    for tarea in tareas:
        tarea.result()


def run() -> None:
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s %(message)s")
    asyncio.run(servir(construir_servidores(create_production_app())))
```
(`ruff format` decide los saltos de línea.) No se sobreescriben los manejadores de señal de uvicorn.

**`Dockerfile`:** `EXPOSE 8080 8443` y el `HEALTHCHECK` exige los dos puertos:
`CMD ["python", "-c", "import sys, urllib.request; sys.exit(0 if all(urllib.request.urlopen(u, timeout=3).status == 200 for u in ('http://127.0.0.1:8080/ready', 'http://127.0.0.1:8443/health')) else 1)"]`

**Tests existentes que se ajustan (`tests/test_packaging.py`):**
1. `test_dockerfile_*` (el que hoy afirma `^EXPOSE\s+8080\s*$`): el patrón pasa a `^EXPOSE\s+8080\s+8443\s*$` y
   se agrega `assert "127.0.0.1:8443/health" in salud` (se conserva la de `8080/ready`).
2. `test_uvicorn_arranca_sin_access_log_ni_cabeceras_de_proxy`: ya no existe una llamada a `uvicorn.run`. Mismo
   nombre, nuevo cuerpo, afirma lo mismo y más sobre los dos servidores:
   ```python
   def test_uvicorn_arranca_sin_access_log_ni_cabeceras_de_proxy(
       monkeypatch: pytest.MonkeyPatch, settings: Settings
   ) -> None:
       """Contrato v2 (B): ya no hay un `uvicorn.run`; son dos servidores, 8080 y 8443."""
       from sentinel_core import main

       app = create_app(settings, bus=FakeBus())
       vistos: list[Any] = []

       async def servir_falso(servidores: Any) -> None:
           vistos.extend(servidores)

       monkeypatch.setattr(main, "create_production_app", lambda: app)
       monkeypatch.setattr(main, "servir", servir_falso)
       try:
           main.run()
       finally:
           asyncio.run(app.state.core.aclose())
       interno, publico = (servidor.config for servidor in vistos)
       assert (interno.app, interno.port, interno.lifespan) == (app, 8080, "on")
       assert (publico.app, publico.port, publico.lifespan) == (app.state.pwa, 8443, "off")
       for config in (interno, publico):
           assert config.workers == 1
           assert config.access_log is False
           assert config.proxy_headers is False
           assert config.server_header is False
   ```

**Verificación:**
1. Rojo: `bash $S/verificar.sh icore 3 --rojo 'cd services/core && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q tests/test_v2_puertos.py'`
2. Verde: `bash $S/verificar.sh icore 3 'cd services/core && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff format --check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev mypy'`
   → `439 passed` (436 + 3).

**Aceptación:** un proceso y un bucle sirven 8080 y 8443 con apps distintas (probado por socket); el lifespan
corre una vez; parar un servidor para el otro y cierra el núcleo; la imagen expone y vigila los dos puertos.
Commit: `git commit --only -- services/core`.

## Tarea 4: C, fin de sesión del agente y «Devolver al Bot»

**Archivos:** `tests/test_v2_piso.py` (nuevo), `src/sentinel_core/{floor,actions,core,pwa}.py`.

**Test nuevo, completo (`tests/test_v2_piso.py`):**

```python
"""Contrato v2, C: fin de sesión del agente y «Devolver al Bot» desde la PWA."""

from __future__ import annotations

from typing import Any

import httpx
import pytest

from conftest import AUTH, OWNER, FakeBus, FakeClock

FLOOR = "sentinel/audio/floor"
CONTROL = "sentinel/agent/control"
STATUS = "sentinel/agent/status"
HANDBACK = "/pwa/audio/floor/handback"


async def tomar(
    client: httpx.AsyncClient, holder: str, camera: str = "entrada", ttl_s: int = 120
) -> dict[str, Any]:
    respuesta = await client.post(
        "/api/audio/floor/acquire",
        headers=AUTH,
        json={"holder": holder, "camera": camera, "ttl_s": ttl_s},
    )
    assert respuesta.status_code == 200
    cuerpo: dict[str, Any] = respuesta.json()
    return cuerpo


async def piso(client: httpx.AsyncClient) -> dict[str, Any]:
    cuerpo: dict[str, Any] = (await client.get("/api/state", headers=AUTH)).json()["floor"]
    return cuerpo


def fin(generation: Any, camera: Any = "entrada", **extra: Any) -> dict[str, Any]:
    return {
        "camera": camera,
        "state": "ended",
        "reason": "timeout",
        "generation": generation,
        **extra,
    }


async def csrf(client: httpx.AsyncClient) -> dict[str, str]:
    assert (await client.get("/pwa/state", headers=OWNER)).status_code == 200
    return {**OWNER, "X-Sentinel-CSRF": client.cookies["sentinel_csrf"]}


# --- sentinel/agent/status -----------------------------------------------------------------


@pytest.mark.parametrize("razon", ["timeout", "preempted", "voice_409", "error"])
async def test_fin_del_agente_con_generacion_vigente_suelta_el_piso(
    client: httpx.AsyncClient, bus: FakeBus, razon: str
) -> None:
    del_bot = await tomar(client, "bot")
    bus.published.clear()
    await bus.deliver(STATUS, fin(del_bot["generation"], reason=razon))
    assert bus.on(FLOOR) == [
        {
            "holder": "idle",
            "generation": del_bot["generation"] + 1,
            "camera": None,
            "expires_at": None,
        }
    ]
    assert bus.retained(FLOOR) == [True]
    assert bus.on(CONTROL) == []


async def test_fin_del_agente_con_generacion_vieja_no_suelta_el_piso(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    viejo = await tomar(client, "bot")
    assert (
        await client.post(
            "/api/audio/floor/release",
            headers=AUTH,
            json={"holder": "bot", "generation": viejo["generation"]},
        )
    ).status_code == 200
    nuevo = await tomar(client, "bot")
    bus.published.clear()
    await bus.deliver(STATUS, fin(viejo["generation"]))
    await bus.deliver(STATUS, fin(nuevo["generation"] + 1))
    assert bus.published == []
    assert await piso(client) == nuevo


async def test_fin_del_agente_no_le_quita_el_piso_al_dueno(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    del_bot = await tomar(client, "bot")
    del_dueno = await tomar(client, "owner")
    bus.published.clear()
    await bus.deliver(STATUS, fin(del_bot["generation"]))
    await bus.deliver(STATUS, fin(del_dueno["generation"]))
    assert bus.published == []
    assert await piso(client) == del_dueno


@pytest.mark.parametrize(
    "mensaje",
    [
        b"no es json",
        b"[]",
        b'"ended"',
        {"camera": "entrada", "state": "ended", "reason": "timeout"},
        {"camera": "entrada", "state": "started", "generation": "G"},
        {"camera": "entrada", "state": "ended", "generation": "G-texto"},
        {"camera": "entrada", "state": "ended", "generation": True},
        {"camera": "entrada", "state": "ended", "generation": 1.5},
        {"camera": "trasera", "state": "ended", "generation": "G"},
        {"camera": None, "state": "ended", "generation": "G"},
        {"state": "ended", "generation": "G"},
    ],
)
async def test_un_aviso_mal_formado_no_toca_el_piso(
    client: httpx.AsyncClient, bus: FakeBus, mensaje: Any
) -> None:
    del_bot = await tomar(client, "bot")
    bus.published.clear()
    if isinstance(mensaje, dict):
        vigente = del_bot["generation"]
        mensaje = {
            clave: (vigente if valor == "G" else str(vigente) if valor == "G-texto" else valor)
            for clave, valor in mensaje.items()
        }
    await bus.deliver(STATUS, mensaje)
    assert bus.published == []
    assert await piso(client) == del_bot


# --- POST /pwa/audio/floor/handback --------------------------------------------------------


async def test_handback_cede_el_piso_al_bot_y_arranca_al_agente(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    cabeceras = await csrf(client)
    del_dueno = await tomar(client, "owner", ttl_s=300)
    bus.published.clear()
    respuesta = await client.post(
        HANDBACK,
        headers=cabeceras,
        json={"camera": "entrada", "generation": del_dueno["generation"]},
    )
    assert respuesta.status_code == 200
    nuevo = respuesta.json()
    assert nuevo == {
        "holder": "bot",
        "generation": del_dueno["generation"] + 1,
        "camera": "entrada",
        "expires_at": "2026-11-22T03:13:00Z",
    }
    assert bus.published == [
        (FLOOR, nuevo, True),
        (
            CONTROL,
            {
                "action": "start",
                "camera": "entrada",
                "alert_id": None,
                "generation": nuevo["generation"],
            },
            False,
        ),
    ]
    assert await piso(client) == nuevo


async def test_handback_con_generacion_vieja_409(client: httpx.AsyncClient, bus: FakeBus) -> None:
    cabeceras = await csrf(client)
    viejo = await tomar(client, "owner")
    vigente = await tomar(client, "owner")
    bus.published.clear()
    for generacion in (viejo["generation"], vigente["generation"] + 1, 0):
        respuesta = await client.post(
            HANDBACK, headers=cabeceras, json={"camera": "entrada", "generation": generacion}
        )
        assert respuesta.status_code == 409
    assert bus.published == []
    assert await piso(client) == vigente


async def test_handback_sin_ser_el_dueno_o_con_otra_camara_409(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    cabeceras = await csrf(client)
    inicial = await piso(client)
    idle = await client.post(
        HANDBACK, headers=cabeceras, json={"camera": "entrada", "generation": inicial["generation"]}
    )
    assert idle.status_code == 409
    del_bot = await tomar(client, "bot")
    bot = await client.post(
        HANDBACK, headers=cabeceras, json={"camera": "entrada", "generation": del_bot["generation"]}
    )
    assert bot.status_code == 409
    del_dueno = await tomar(client, "owner", camera="entrada")
    bus.published.clear()
    otra = await client.post(
        HANDBACK,
        headers=cabeceras,
        json={"camera": "trasera", "generation": del_dueno["generation"]},
    )
    assert otra.status_code == 409
    assert bus.published == []
    assert await piso(client) == del_dueno


async def test_handback_de_un_piso_vencido_409(client: httpx.AsyncClient, clock: FakeClock) -> None:
    cabeceras = await csrf(client)
    del_dueno = await tomar(client, "owner", ttl_s=10)
    clock.advance(11)
    respuesta = await client.post(
        HANDBACK,
        headers=cabeceras,
        json={"camera": "entrada", "generation": del_dueno["generation"]},
    )
    assert respuesta.status_code == 409
    assert (await piso(client))["holder"] == "idle"


async def test_handback_si_no_se_puede_avisar_al_agente_503_y_piso_libre(
    client: httpx.AsyncClient, bus: FakeBus
) -> None:
    cabeceras = await csrf(client)
    del_dueno = await tomar(client, "owner")
    bus.failing.add(CONTROL)
    respuesta = await client.post(
        HANDBACK,
        headers=cabeceras,
        json={"camera": "entrada", "generation": del_dueno["generation"]},
    )
    assert respuesta.status_code == 503
    assert [p["holder"] for p in bus.on(FLOOR)][-2:] == ["bot", "idle"]
    assert (await piso(client))["holder"] == "idle"


@pytest.mark.parametrize(
    "cuerpo",
    [
        {},
        {"camera": "entrada"},
        {"generation": 1},
        {"camera": "garage", "generation": 1},
        {"camera": "../entrada", "generation": 1},
        {"camera": "entrada", "generation": -1},
        {"camera": "entrada", "generation": "1x"},
        {"camera": "entrada", "generation": 1, "holder": "bot"},
        {"camera": "entrada", "generation": 1, "ttl_s": 600},
    ],
)
async def test_handback_invalido_422(
    client: httpx.AsyncClient, bus: FakeBus, cuerpo: dict[str, Any]
) -> None:
    cabeceras = await csrf(client)
    await tomar(client, "owner")
    bus.published.clear()
    respuesta = await client.post(HANDBACK, headers=cabeceras, json=cuerpo)
    assert respuesta.status_code == 422
    assert bus.published == []


async def test_handback_exige_identidad_y_csrf(client: httpx.AsyncClient, bus: FakeBus) -> None:
    del_dueno = await tomar(client, "owner")
    cuerpo = {"camera": "entrada", "generation": del_dueno["generation"]}
    bus.published.clear()
    assert (await client.post(HANDBACK, json=cuerpo)).status_code == 401
    assert (await client.post(HANDBACK, headers=AUTH, json=cuerpo)).status_code == 401
    assert (await client.post(HANDBACK, headers=OWNER, json=cuerpo)).status_code == 403
    await client.get("/pwa/state", headers=OWNER)
    falso = {**OWNER, "X-Sentinel-CSRF": "x" * 40}
    assert (await client.post(HANDBACK, headers=falso, json=cuerpo)).status_code == 403
    assert bus.published == []
    assert await piso(client) == del_dueno


async def test_el_bus_real_se_suscribe_a_agent_status_con_qos_1(
    settings: Any, clock: FakeClock
) -> None:
    from test_v2_fixtures_mqtt import correr_bus_real

    cliente = await correr_bus_real(settings, clock, [])
    assert cliente.suscripciones[STATUS] == 1
```

**Código:**
- `floor.py`, método nuevo de `ArbitroPiso` (una sola transición bajo el candado, una sola generación nueva):
  ```python
  async def ceder_al_bot(self, camera: str, generation: int, ttl_s: int) -> dict[str, Any]:
      async with self._candado:
          await self._aplicar_vencimiento()
          actual = self._estado
          if actual.holder != "owner" or actual.generation != generation or actual.camera != camera:
              raise ConflictoDePiso("el piso ya no es de ese titular")
          self._estado = _Estado("bot", actual.generation + 1, camera, self._ahora() + timedelta(seconds=ttl_s))
          self._persistir()
          await self._publicar_piso()
          return self.snapshot()
  ```
- `actions.py`: se extrae de `_bot()` el aviso al agente y se reutiliza:
  ```python
  async def devolver_al_bot(self, camera: str, generation: int) -> dict[str, Any]:
      piso = await self._floor.ceder_al_bot(camera, generation, self._settings.bot_floor_ttl_s)
      await self._arrancar_agente(camera, None, int(piso["generation"]))
      return self._floor.snapshot()

  async def _arrancar_agente(self, camera: str, alert_id: str | None, generation: int) -> None:
      """Publica `agent/control start`; si no puede avisar, devuelve el piso del bot y relanza."""
  ```
  (`_bot()` llama a `_arrancar_agente(camera, str(alerta["alert_id"]), generación)`; su comportamiento no cambia.)
- `core.py`: `bus.subscribe("sentinel/agent/status", self.fin_del_agente)` junto a la de `frigate/events`, y:
  ```python
  async def fin_del_agente(self, raw: bytes) -> None:
      try:
          dato = json.loads(raw)
      except ValueError:
          return
      if not isinstance(dato, dict) or dato.get("state") != "ended":
          return
      generacion = dato.get("generation")
      if isinstance(generacion, bool) or not isinstance(generacion, int):
          return
      if dato.get("camera") != self.floor.snapshot()["camera"]:
          return
      try:
          await self.floor.soltar("bot", generacion)
      except ConflictoDePiso:
          logger.info("fin de sesión del agente con generación vieja: se ignora")
  ```
  `soltar("bot", g)` ya exige titular `bot` y generación vigente bajo el candado (`floor.py:73-82`); no se
  registra el contenido del mensaje.
- `pwa.py`: cuerpo `CuerpoDevolverPwa` (`extra="forbid"`, `camera` con `^[a-z0-9_]{1,32}$`, `generation` `ge=0`)
  y `@router.post("/audio/floor/handback", dependencies=[Depends(exigir_csrf)])` → 422 si la cámara no está
  declarada; si no, `await nucleo.acciones.devolver_al_bot(cuerpo.camera, cuerpo.generation)`. `ConflictoDePiso`
  ya se traduce a 409 y `BusUnavailable` a 503 (`app.py:153-159`).

**Verificación:**
1. Rojo: `bash $S/verificar.sh icore 4 --rojo 'cd services/core && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q tests/test_v2_piso.py'`
2. Verde: `bash $S/verificar.sh icore 4 'cd services/core && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff format --check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev mypy'`
   → `472 passed` (439 + 33).

**Aceptación:** `agent/status` `ended` con generación vigente y `holder=bot` deja el piso `idle`; con generación
vieja, piso del dueño o mensaje mal formado no cambia nada; handback con generación vieja, otra cámara, piso
ajeno o vencido da 409 sin publicar; el válido deja `bot` con una generación nueva y publica
`agent/control start`; exige identidad y CSRF. Commit: `git commit --only -- services/core`.

## Verificación final

`bash $S/verificar.sh icore final 'cd services/core && uv lock --check && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev pytest -q && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev ruff format --check . && UV_PROJECT_ENVIRONMENT="${TMPDIR:-/tmp}/venv-icore" uv run --extra dev mypy && cd ../.. && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
→ `472 passed`, ruff/mypy limpios, los dos escáneres sin hallazgo alto (salida 0).

## Reglas para el constructor

- Commits en español, sin atribución a IA (`Co-Authored-By` prohibido), `git commit --only -- services/core`,
  uno por tarea. Sin push.
- No tocar `docs/`, `deploy/`, `config/`, `web/`, `uv.lock`, `pyproject.toml` ni la skill del arquitecto.
- Los tests `test_v2_*.py` se copian tal cual. Ningún test existente se borra, se salta ni se relaja fuera de los
  ajustes listados en cada tarea.
- No crear `.venv` dentro del worktree: usar siempre el `UV_PROJECT_ENVIRONMENT` de los comandos.

## Fuera de alcance

- `deploy/` (otro carril): publicar `127.0.0.1:8443:8443` y dejar de publicar 8080, healthcheck del compose,
  `tailscale-serve.sh` apuntando a 8443, `PWA_TRUST_TAILSCALE_HEADER`/`PWA_TRUSTED_PEER_IPS` en `environment`,
  y la ACL de Mosquitto para `sentinel/agent/status`.
- A (nombres de variables en el compose), `duration_ms` de voice, y los lados bot, agent, voice y web de C.
- F del contrato (parlante aparte, relés físicos, push a la PWA).
- Rangos CIDR o nombres de host en `PWA_TRUSTED_PEER_IPS`: solo IP literales.

PLAN_LISTO
