# Plan secred: la red plana `sentinel` se separa por propósito

## Diagnóstico

Pendiente de la auditoría post-release (anotado como fuera de alcance en secrtsp):

- `deploy/docker-compose.yml:18-26` (`x-common`): los siete servicios están en una sola red `sentinel`
  (`:286-296`, bridge con salida a internet, subred fija 10.213.87.0/24). Consecuencias:
  - go2rtc, que habla con las cámaras de la LAN y parsea su RTSP, alcanza a mosquitto (`:1883`) y al bot, que
    tiene el token de Telegram.
  - mosquitto y frigate tienen salida a internet sin necesitarla. Frigate usa el modelo empaquetado
    (`config/frigate.yml.example:29-35`, `/openvino-model/...`) y no se le configuró ninguna función en la nube.
- `deploy/tests/test_compose.py:150-155` (`test_una_sola_red_sentinel`) fija la red plana como contrato.
- `deploy/docker-compose.smoke.yml:42-48` renombra `sentinel` y cambia su subred para el proyecto `hhs-smoke`.
- Quién habla con quién (verificado con grep de URLs y hosts en `services/*/src`, `config/` y `deploy/smoke.sh`):
  - **MQTT** (`mosquitto:1883`): frigate, core, bot, voice y agent.
  - **API de go2rtc** (`go2rtc:1984`): core y voice.
  - **RTSP de go2rtc** (`go2rtc:8554`): frigate y agent.
  - **API de core** (`core:8080`): bot.
  - **voice** (`voice:8081`): core, bot y agent.
  - **frigate** (`frigate:5000`): bot.
  - **Salida a internet:** bot (Telegram); go2rtc (las cámaras de la LAN); agent (descarga el modelo whisper,
    `services/agent/src/sentinel_agent/ml.py:48,66`); voice (modelo XTTS).
  - **Puerto publicado de core** (`127.0.0.1:8443`): llega por el gateway de `sentinel`, que es la IP que va en
    `PWA_TRUSTED_PEER_IPS` (`deploy/docker-compose.yml:150-162`, `deploy/.env.example:9-14`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es configuración de redes de Docker Compose.

## Tarea 1: cinco redes con propósito y contrato en los tests

Archivos: `deploy/docker-compose.yml`, `deploy/docker-compose.smoke.yml`, `deploy/tests/test_compose.py`,
`deploy/smoke.sh`, `docs/contracts/contratos.md` (sección de infraestructura o despliegue) y los comentarios de
cabecera del compose que hablan de «la red `sentinel`».

Contrato de redes (claves exactas de `networks:` en el compose):

| Red | `internal` | Miembros | Por qué |
|---|---|---|---|
| `sentinel` | no (conserva `name: sentinel`, la subred y el gateway fijos de hoy) | core, bot | puerto publicado de la PWA y salida del bot a Telegram |
| `camaras` | no | go2rtc | salida de go2rtc a las cámaras |
| `modelos` | no | voice, agent | descarga de modelos |
| `interna` | **sí** | mosquitto, frigate, core, bot, voice, agent | MQTT, API de core, voice y frigate |
| `video` | **sí** | go2rtc, frigate, core, voice, agent | API y RTSP de go2rtc |

- `x-common` deja de fijar `networks`; cada servicio declara la lista de la tabla.
- `camaras`, `modelos`, `interna` y `video` no llevan `name:` (Compose les antepone el nombre del proyecto, así
  el smoke queda aislado solo). Tampoco llevan subred fija.
- core y bot tienen como única red no interna a `sentinel`: es su único gateway, así que el tráfico publicado
  sigue llegando desde 10.213.87.1 y `PWA_TRUSTED_PEER_IPS` no cambia. Dejarlo dicho en el comentario de core.
- `docker-compose.smoke.yml` conserva la sobrescritura de `sentinel` (nombre `hhs-smoke_sentinel`, subred
  10.213.88.0/24) y no agrega nada para las otras.

Tests (en `deploy/tests/test_compose.py`, reemplazando `test_una_sola_red_sentinel`; aserciones obligatorias):

```python
REDES = {
    "sentinel": {"core", "bot"},
    "camaras": {"go2rtc"},
    "modelos": {"voice", "agent"},
    "interna": {"mosquitto", "frigate", "core", "bot", "voice", "agent"},
    "video": {"go2rtc", "frigate", "core", "voice", "agent"},
}
INTERNAS = {"interna", "video"}


def test_redes_por_proposito(raw: dict[str, Any], services: dict[str, dict[str, Any]]) -> None:
    assert set(raw["networks"]) == set(REDES)
    for red, miembros in REDES.items():
        reales = {n for n, s in services.items() if red in (s.get("networks") or [])}
        assert reales == miembros, red
        assert bool(raw["networks"][red].get("internal", False)) == (red in INTERNAS), red
        assert not raw["networks"][red].get("external", False), red


def test_sentinel_conserva_nombre_y_subred(raw: dict[str, Any]) -> None:
    red = raw["networks"]["sentinel"]
    assert red["name"] == "sentinel"
    assert red["ipam"]["config"] == [{"subnet": "10.213.87.0/24", "gateway": "10.213.87.1"}]


def test_core_y_bot_salen_solo_por_sentinel(raw: dict[str, Any], services: dict[str, dict[str, Any]]) -> None:
    for nombre in ("core", "bot"):
        externas = [r for r in services[nombre]["networks"] if r not in INTERNAS]
        assert externas == ["sentinel"], nombre


def test_mosquitto_y_frigate_sin_salida(services: dict[str, dict[str, Any]]) -> None:
    for nombre in ("mosquitto", "frigate"):
        assert set(services[nombre]["networks"]) <= INTERNAS, nombre


def test_go2rtc_no_comparte_red_con_mosquitto_ni_bot(services: dict[str, dict[str, Any]]) -> None:
    g = set(services["go2rtc"]["networks"])
    assert not g & set(services["mosquitto"]["networks"])
    assert not g & set(services["bot"]["networks"])
```

(`raw` y `services` son los fixtures que ya usa ese archivo; si `services` entrega `networks` como dict en vez de
lista, normalizar a sus claves en un helper, no en cada test. `test_docker_compose_config_valida_con_un_env_inerte`
debe seguir pasando: es la prueba de que `docker compose config` acepta el archivo.)

`deploy/smoke.sh`: agregar el paso «redes separadas» después de los de go2rtc, con sondas efímeras que usan la
imagen de voice ya construida (`docker run --rm --network <red del proyecto> --entrypoint python <imagen de voice>
-c ...`). El nombre real de cada red se obtiene con `docker network ls`/`dc config`, nunca escrito a mano. Las
sondas no llevan credenciales ni montan nada:
- conectada **solo** a `video`: resuelve `go2rtc` y **no** resuelve `mosquitto` (`socket.gethostbyname`).
- conectada **solo** a `interna`: resuelve `mosquitto` y **no** puede abrir TCP a `1.1.1.1:443` en 3 s.
- control positivo, conectada a `modelos`: sí abre TCP a `1.1.1.1:443`. Si este falla (equipo sin internet), el
  paso imprime «sin internet en el equipo: omito la prueba de salida» y omite solo la verificación de salida, no las
  de nombres.
- `docker inspect` de core: las redes de su contenedor son exactamente las del proyecto para `sentinel`,
  `interna` y `video`.

Todos los pasos existentes del smoke deben seguir pasando: voice sigue alcanzando `core:8080` y `go2rtc` por
`interna` y `video`, y el agente sigue leyendo el RTSP por `video`.

Verificación:
- Rojo: `bash $S/verificar.sh secred 1 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_compose.py'`
- Verde: `bash $S/verificar.sh secred 1 'cd deploy && uv run --extra dev pytest -q'`

## Verificación final

- `bash $S/verificar.sh secred final 'cd deploy && uv run --extra dev pytest -q && bash smoke.sh'` (necesita Docker
  en el equipo; debe terminar en `SMOKE OK`).
- `bash $S/verificar.sh secred final 'red-team-fuzzer .'`
- `bash $S/verificar.sh secred final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Autenticación del puerto 5000 de Frigate (no la trae Frigate).
- Reglas de firewall del host, nftables o la tailnet.
- Código de los servicios (core, bot, voice, agent, web). El enlace `?t=` va en el carril secenlace.

PLAN_LISTO
