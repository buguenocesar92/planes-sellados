# Plan — carril infra de hefesto-home-sentinel (slug `infra`)

Entidad: Hefesto / personal. Rama `feature/infra`, worktree `/home/cesar/Dev/worktrees/hhs-infra`.
El constructor solo toca `deploy/` y `config/` (más `.superpowers/minimax/infra/`). Nada en `docs/`,
`services/`, `web/` ni en la raíz. Sin push.

## Diagnóstico

Repo nuevo: el commit base solo trae `README.md`, `.gitignore`, el diseño y los contratos. No existe
`deploy/` ni `config/`. Este carril entrega el despliegue (compose, go2rtc, Frigate, Mosquitto con
ACL, guiones auxiliares) y sus tests de contrato; los Dockerfile de `services/<x>` los hace cada carril.

Qué contrato se implementa (manda `docs/contracts/contratos.md`):

- `docs/contracts/contratos.md:6` — tabla de hosts y puertos de la red docker `sentinel`. Solo se
  publican dos cosas en el host: core en `127.0.0.1:8080` y el WebRTC de go2rtc (8555 UDP/TCP) ligado
  a la IP de Tailscale (`docs/contracts/contratos.md:12`). go2rtc API/RTSP, Frigate, Mosquitto, voice y
  agent no se publican.
- `docs/contracts/contratos.md:27` — MQTT con un usuario por servicio (`core`, `bot`, `voice`, `agent`,
  `frigate`, `relays`) y clave en el entorno.
- `docs/contracts/contratos.md:29` — configuración compartida montada solo lectura en `/config`, con el
  esquema de `cameras.yml`, `relays.yml` y `phrases.yml`.
- `docs/contracts/contratos.md:53` — tabla MQTT (tema, quién publica): de ahí sale la ACL.
- `docs/contracts/contratos.md:85` — core sirve `web/` montado en `/app/web`.
- `docs/contracts/contratos.md:26` — `/health` no pide Bearer: los healthchecks lo usan.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:34` — el compose debe servir igual en
  Docker rootless: sin `privileged`, sin `network_mode: host`, sin capacidades extra, puertos explícitos.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:72` — exposición: todo en `127.0.0.1`
  salvo el WebRTC de go2rtc; la PWA entra por `tailscale serve`.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:89` — retención: eventos 7 días,
  snapshots 14.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:92` — muestras de voz en
  `secrets/voice_samples/`, solo lectura en voice.

Herramientas comprobadas en este Xeon (22-nov): `uv 0.13.5`, `python3`, `docker` 29.8.1 con
`docker compose` v5.5.1, `shellcheck`, `red-team-fuzzer`, `universal-pattern-detector`, `tailscale` 1.104.6.

Versiones verificadas (22-nov, contra el registro, no de memoria):

| Qué | Versión fijada | Dónde se verificó |
|---|---|---|
| go2rtc (variante CPU: etiqueta base, sin `-hardware` ni `-rockchip`) | `alexxit/go2rtc:1.9.15` | Docker Hub y release `v1.9.15` (25-oct-2026) |
| Frigate (imagen base = CPU/OpenVINO; no existe una variante «openvino» aparte, las otras son `-tensorrt`, `-rocm`, `-standard-arm64`) | `ghcr.io/blakeblackshear/frigate:0.18.3` | GHCR y release `v0.18.3` (19-nov-2026) |
| Mosquitto | `eclipse-mosquitto:2.0.23` | Docker Hub (17-nov-2026) |
| pytest / PyYAML / jsonschema / ruff / mypy | 9.2.0 / 6.0.4 / 4.26.0 / 0.17.6 / 2.4.1 | PyPI |
| types-PyYAML / types-jsonschema | 6.0.12.x / 4.26.0.x | PyPI |

Los digest `sha256` que van en el compose son los `RepoDigests` de las tres imágenes descargadas en este
Xeon el 22-nov.

Documentación oficial consultada:

- go2rtc 1.9.15: https://github.com/AlexxIT/go2rtc/blob/v1.9.15/README.md (seguridad, puertos),
  https://github.com/AlexxIT/go2rtc/blob/v1.9.15/internal/app/README.md (variables de entorno en el YAML),
  https://github.com/AlexxIT/go2rtc/blob/v1.9.15/internal/webrtc/README.md (`candidates`, `ice_servers`),
  https://github.com/AlexxIT/go2rtc/blob/v1.9.15/internal/streams/README.md (reproducir audio en la cámara).
- Frigate 0.18.3: https://github.com/blakeblackshear/frigate/blob/v0.18.3/docs/docs/frigate/installation.md
  (puertos 5000/8971, `shm_size`, `/tmp/cache`, límite de procesos),
  https://github.com/blakeblackshear/frigate/blob/v0.18.3/docs/docs/configuration/object_detectors.md (OpenVINO),
  https://github.com/blakeblackshear/frigate/blob/v0.18.3/docs/docs/configuration/record.md,
  https://github.com/blakeblackshear/frigate/blob/v0.18.3/docs/docs/configuration/snapshots.md,
  https://github.com/blakeblackshear/frigate/blob/v0.18.3/docs/docs/configuration/zones.md,
  https://github.com/blakeblackshear/frigate/blob/v0.18.3/docs/docs/configuration/object_filters.md,
  https://github.com/blakeblackshear/frigate/blob/v0.18.3/docs/docs/configuration/config.md (sustitución `FRIGATE_*`).
- Mosquitto 2.0: https://mosquitto.org/man/mosquitto-conf-5.html y https://mosquitto.org/man/mosquitto_passwd-1.html.
- Tailscale: `tailscale serve --help` de la 1.104.6 instalada.

Lo que el arquitecto ya ejecutó con las imágenes reales (el constructor NO lo repite: ningún test levanta
contenedores). Todo el contenido de configuración de este plan salió de esa prueba:

1. Mosquitto 2.0.23 con `user 1883:1883`, `cap_drop ALL`, raíz de solo lectura y el `mosquitto.conf`, la
   ACL y un passwd generado con el formato de la Tarea 2: arranca, el healthcheck `nc -z` pasa, rechaza
   anónimos y claves malas, `core` publica `sentinel/mode` retenido, `bot` lo lee, la escritura de `bot` se
   descarta y `voice` no lo recibe. Mosquitto 2.0 solo **avisa** de que el passwd y la ACL son legibles por
   todos y no son del usuario mosquitto («Future versions will refuse»): por eso la versión queda fija en
   2.0.x (ver «Fuera de alcance»).
2. go2rtc 1.9.15 con `user 10001:10001`, `cap_drop ALL` y raíz de solo lectura: carga el YAML, sustituye
   las variables y responde `/api` y `/api/streams`; con `allow_paths` las demás rutas dan 404.
3. Frigate 0.18.3: `python3 -m frigate --validate-config` acepta `frigate.yml.example`; arranca sano con
   `no-new-privileges`, `cap_drop ALL` más cinco capacidades, 4 GiB, `shm_size` 256 MiB y el config montado
   solo lectura; carga el modelo OpenVINO en CPU en este Xeon y se conecta a Mosquitto como `frigate`.
   Consumo en reposo: ~1 GiB y ~430 procesos.
4. **Frigate rechaza una zona con el mismo nombre que una cámara** («Zones cannot share names with
   cameras»). El ejemplo literal del contrato (cámara `porton` con zona `porton`) no arranca en Frigate.
   El contrato no se toca: los ejemplos de este carril usan las cámaras `entrada` y `trasera` con las zonas
   `porton`, `antejardin` y `patio`, que cumplen el mismo esquema. Queda anotado para el arquitecto.

Decisiones de este carril que el contrato no fija (quedan anotadas para integración):

- Variables de entorno que el compose inyecta: `MQTT_HOST`, `MQTT_PORT`, `MQTT_USERNAME`, `MQTT_PASSWORD`,
  `CONFIG_DIR`, `CORE_URL`, `VOICE_URL`, `AGENT_URL`, `GO2RTC_URL`, `FRIGATE_URL`, `GO2RTC_RTSP_URL`,
  `DATA_DIR`, `WEB_DIR`, `LIVE_LINK_SECRET`, `TELEGRAM_BOT_TOKEN`; y para voice las de su carril
  (`VOICE_SAMPLES_DIR`, `VOICE_DATA_DIR`, `VOICE_MODELS_DIR`, `VOICE_AUDIO_DIR`, `VOICE_GO2RTC_AUDIO_DIR`).
- Los healthchecks de core, voice y agent usan `python -c` contra `/health`: suponen una imagen con
  `python` en el PATH. bot no tiene puerto en el contrato y queda sin healthcheck.
- Quién **lee** cada tema MQTT (el contrato solo dice quién publica): core lee `frigate/events` y
  `sentinel/#`; bot lee modo, alertas, piso y transcripciones; voice lee el piso; agent lee control y piso;
  relays lee `casa/relay/+/set`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es configuración declarativa (compose, YAML, ACL), dos
  guiones cortos y tests que leen archivos: no hay jerarquías, variantes de comportamiento ni acoplamiento
  que un patrón resuelva, y no existen tres casos concretos que lo justifiquen.

## Reglas para todas las tareas

- TDD: primero el test (rojo registrado con `--rojo`), luego lo mínimo, luego verde.
- Los comandos se corren desde la raíz del worktree con `verificar.sh`, tal cual están escritos.
- Commit local por tarea, en español, sin ninguna atribución a IA (nada de `Co-Authored-By`):
  `git add -- <rutas> && git commit --only -m "<mensaje>" -- <rutas>`. Sin push.
- Los archivos de configuración de este plan se copian **tal cual** (están validados contra las imágenes
  reales). Los tests se copian tal cual. Si un test parece estar mal, no se edita: se deja `bloqueo.md`.
- Ningún test levanta contenedores ni usa la red. `docker compose config` solo interpola y valida.
- Nunca se imprime ni se escribe una clave real: los valores de prueba son inertes.
- Los guiones `.sh` se commitean con el bit de ejecución (`chmod +x`).

## Tarea 1 — Proyecto de tests y ejemplos de la configuración compartida

Archivos (todos nuevos): `deploy/pyproject.toml`, `deploy/uv.lock` (generado con `cd deploy && uv lock`,
versionado), `deploy/.gitignore`, `deploy/tests/__init__.py` (vacío), `deploy/tests/conftest.py`,
`deploy/tests/test_config_contrato.py`, `config/.gitignore`, `config/cameras.yml.example`,
`config/relays.yml.example`, `config/phrases.yml.example`.

Contrato: esquema de `docs/contracts/contratos.md:29`. Ids `^[a-z0-9_]{1,32}$`; relé `kind` `toggle` o
`pulse` (`pulse_s` obligatorio solo en `pulse`); tema del relé siempre `casa/relay/<id>/set`; frases de 1
a 200 caracteres (el tope de `/speak`). Las cámaras de ejemplo son `entrada` y `trasera` (ver punto 4 del
diagnóstico).

Primero el proyecto y los tests:

`deploy/pyproject.toml`:

````toml
[project]
name = "sentinel-deploy"
version = "0.1.0"
description = "Tests de contrato del despliegue de hefesto-home-sentinel (compose, MQTT, configuracion)"
requires-python = ">=3.12,<3.13"
dependencies = []

[project.optional-dependencies]
dev = [
    "pytest>=9.2,<10",
    "pyyaml>=6.0.4,<7",
    "jsonschema>=4.26,<5",
    "ruff>=0.17,<0.18",
    "mypy>=2.4,<3",
    "types-PyYAML>=6.0.12,<7",
    "types-jsonschema>=4.26,<5",
]

[tool.uv]
package = false

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q --strict-markers"

[tool.ruff]
line-length = 120
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "S", "PTH", "RUF"]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101", "S104", "S105", "S108", "S603", "S607"]

[tool.mypy]
python_version = "3.12"
strict = true
````
`deploy/.gitignore`:

````text
.env
mosquitto/
.venv/
.pytest_cache/
.mypy_cache/
.ruff_cache/
__pycache__/
````
`deploy/tests/conftest.py`:

````python
"""Rutas y utilidades comunes de los tests de contrato del despliegue."""

from __future__ import annotations

from pathlib import Path
from typing import Any

import pytest
import yaml

DEPLOY = Path(__file__).resolve().parent.parent
REPO = DEPLOY.parent
CONFIG = REPO / "config"

ID_RE = r"^[a-z0-9_]{1,32}$"


def load_yaml(path: Path) -> Any:
    with path.open(encoding="utf-8") as fh:
        return yaml.safe_load(fh)


@pytest.fixture(scope="session")
def cameras() -> dict[str, Any]:
    data = load_yaml(CONFIG / "cameras.yml.example")
    assert isinstance(data, dict)
    return data


@pytest.fixture(scope="session")
def relays() -> dict[str, Any]:
    data = load_yaml(CONFIG / "relays.yml.example")
    assert isinstance(data, dict)
    return data


@pytest.fixture(scope="session")
def phrases() -> dict[str, Any]:
    data = load_yaml(CONFIG / "phrases.yml.example")
    assert isinstance(data, dict)
    return data
````
`deploy/tests/test_config_contrato.py`:

````python
"""Los ejemplos de config/ cumplen el esquema de docs/contracts/contratos.md."""

from __future__ import annotations

import re
from typing import Any

import pytest
from jsonschema import Draft202012Validator

from .conftest import CONFIG, ID_RE

ID_PATTERN = ID_RE

CAMERAS_SCHEMA: dict[str, Any] = {
    "type": "object",
    "additionalProperties": False,
    "required": ["cameras"],
    "properties": {
        "cameras": {
            "type": "object",
            "minProperties": 1,
            "propertyNames": {"pattern": ID_PATTERN},
            "additionalProperties": {
                "type": "object",
                "additionalProperties": False,
                "required": ["name", "audio_sink", "alert_zones"],
                "properties": {
                    "name": {"type": "string", "minLength": 1, "maxLength": 64},
                    "audio_sink": {"type": "string", "pattern": ID_PATTERN},
                    "alert_zones": {
                        "type": "array",
                        "minItems": 1,
                        "uniqueItems": True,
                        "items": {"type": "string", "pattern": ID_PATTERN},
                    },
                },
            },
        }
    },
}

RELAYS_SCHEMA: dict[str, Any] = {
    "type": "object",
    "additionalProperties": False,
    "required": ["relays"],
    "properties": {
        "relays": {
            "type": "object",
            "minProperties": 1,
            "propertyNames": {"pattern": ID_PATTERN},
            "additionalProperties": {
                "type": "object",
                "additionalProperties": False,
                "required": ["name", "topic", "kind"],
                "properties": {
                    "name": {"type": "string", "minLength": 1, "maxLength": 64},
                    "topic": {"type": "string", "pattern": r"^casa/relay/[a-z0-9_]{1,32}/set$"},
                    "kind": {"enum": ["toggle", "pulse"]},
                    "pulse_s": {"type": "integer", "minimum": 1, "maximum": 600},
                },
                "allOf": [
                    {
                        "if": {"properties": {"kind": {"const": "pulse"}}},
                        "then": {"required": ["pulse_s"]},
                        "else": {"not": {"required": ["pulse_s"]}},
                    }
                ],
            },
        }
    },
}

PHRASES_SCHEMA: dict[str, Any] = {
    "type": "object",
    "additionalProperties": False,
    "required": ["phrases"],
    "properties": {
        "phrases": {
            "type": "object",
            "minProperties": 1,
            "propertyNames": {"pattern": ID_PATTERN},
            "additionalProperties": {"type": "string", "minLength": 1, "maxLength": 200},
        }
    },
}


def _errors(schema: dict[str, Any], data: Any) -> list[str]:
    Draft202012Validator.check_schema(schema)
    return [e.message for e in Draft202012Validator(schema).iter_errors(data)]


def test_los_tres_ejemplos_existen() -> None:
    for name in ("cameras.yml.example", "relays.yml.example", "phrases.yml.example"):
        assert (CONFIG / name).is_file(), name


def test_cameras_cumple_el_esquema(cameras: dict[str, Any]) -> None:
    assert _errors(CAMERAS_SCHEMA, cameras) == []


def test_el_esquema_acepta_el_ejemplo_literal_del_contrato() -> None:
    literal = {
        "cameras": {"porton": {"name": "Portón", "audio_sink": "porton", "alert_zones": ["porton", "antejardin"]}}
    }
    assert _errors(CAMERAS_SCHEMA, literal) == []


def test_ninguna_camara_se_llama_como_una_zona(cameras: dict[str, Any]) -> None:
    # Frigate 0.18 rechaza la config si una zona comparte nombre con una cámara.
    zonas = {z for cam in cameras["cameras"].values() for z in cam["alert_zones"]}
    assert not zonas & set(cameras["cameras"])


def test_las_zonas_de_alerta_cubren_las_tres_zonas(cameras: dict[str, Any]) -> None:
    zonas = {z for cam in cameras["cameras"].values() for z in cam["alert_zones"]}
    assert zonas == {"porton", "antejardin", "patio"}


def test_relays_cumple_el_esquema(relays: dict[str, Any]) -> None:
    assert _errors(RELAYS_SCHEMA, relays) == []


def test_el_tema_de_cada_rele_lleva_su_propio_id(relays: dict[str, Any]) -> None:
    for relay_id, relay in relays["relays"].items():
        assert relay["topic"] == f"casa/relay/{relay_id}/set"


def test_relays_incluye_los_ejemplos_del_contrato(relays: dict[str, Any]) -> None:
    assert relays["relays"]["luz_patio"] == {
        "name": "Luz patio",
        "topic": "casa/relay/luz_patio/set",
        "kind": "toggle",
    }
    assert relays["relays"]["sirena"] == {
        "name": "Sirena",
        "topic": "casa/relay/sirena/set",
        "kind": "pulse",
        "pulse_s": 30,
    }


def test_phrases_cumple_el_esquema(phrases: dict[str, Any]) -> None:
    assert _errors(PHRASES_SCHEMA, phrases) == []


def test_phrases_incluye_las_del_contrato(phrases: dict[str, Any]) -> None:
    assert {"paquete", "retirese", "saliendo"} <= set(phrases["phrases"])


@pytest.mark.parametrize(
    ("schema", "malo"),
    [
        (CAMERAS_SCHEMA, {"cameras": {"Porton": {"name": "x", "audio_sink": "porton", "alert_zones": ["a"]}}}),
        (CAMERAS_SCHEMA, {"cameras": {"porton": {"name": "x", "audio_sink": "porton"}}}),
        (CAMERAS_SCHEMA, {"cameras": {"porton": {"name": "x", "audio_sink": "../x", "alert_zones": ["a"]}}}),
        (RELAYS_SCHEMA, {"relays": {"luz": {"name": "x", "topic": "otra/cosa", "kind": "toggle"}}}),
        (RELAYS_SCHEMA, {"relays": {"luz": {"name": "x", "topic": "casa/relay/luz/set", "kind": "pulse"}}}),
        (RELAYS_SCHEMA, {"relays": {"luz": {"name": "x", "topic": "casa/relay/+/set", "kind": "toggle"}}}),
        (PHRASES_SCHEMA, {"phrases": {"larga": "x" * 201}}),
        (PHRASES_SCHEMA, {"phrases": {"vacia": ""}}),
    ],
)
def test_los_esquemas_rechazan_lo_invalido(schema: dict[str, Any], malo: dict[str, Any]) -> None:
    assert _errors(schema, malo) != []


def test_ningun_ejemplo_trae_credenciales() -> None:
    patron = re.compile(r"://[^/\s:@]+:[^/\s@]+@")
    for path in sorted(CONFIG.rglob("*")):
        if path.is_file():
            assert not patron.search(path.read_text(encoding="utf-8")), path.name
````

Rojo (los ejemplos todavía no existen):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 1 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_config_contrato.py'
```

Salida esperada: pytest falla (faltan `config/*.example`); `verificar.sh` sale 0.

Después, los ejemplos:

`config/.gitignore`:

````text
# La configuración real del sitio no se versiona: solo los *.example.
cameras.yml
relays.yml
phrases.yml
go2rtc.yaml
frigate.yml
````
`config/cameras.yml.example`:

````yaml
# Copiar a config/cameras.yml. Esquema: docs/contracts/contratos.md («Configuración compartida»).
# id de cámara: ^[a-z0-9_]{1,32}$; debe existir como stream en go2rtc.yaml y como cámara en frigate.yml.
# Una cámara NO puede llamarse igual que una zona: Frigate lo rechaza al arrancar.
cameras:
  entrada:
    name: "Entrada"
    audio_sink: entrada       # stream go2rtc que recibe el audio (backchannel de la cámara o parlante)
    alert_zones: [porton, antejardin]
  trasera:
    name: "Patio trasero"
    audio_sink: trasera
    alert_zones: [patio]
````
`config/relays.yml.example`:

````yaml
# Copiar a config/relays.yml. El tema siempre es casa/relay/<id>/set (lo único que la ACL deja publicar a core).
relays:
  luz_patio: {name: "Luz patio", topic: "casa/relay/luz_patio/set", kind: toggle}
  sirena:    {name: "Sirena",    topic: "casa/relay/sirena/set",    kind: pulse, pulse_s: 30}
````
`config/phrases.yml.example`:

````yaml
# Copiar a config/phrases.yml. Frases rápidas (1..200 caracteres): voice las pre-genera y cachea.
phrases:
  paquete: "Hola, deja el paquete en la reja, gracias."
  retirese: "Propiedad monitoreada, por favor retírese."
  saliendo: "Ya voy saliendo."
````

Verde:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 1 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy tests'
```

Salida esperada: `19 passed`, `All checks passed!`, formato sin cambios y `Success: no issues found`; exit 0.

Criterios de aceptación: los tres ejemplos cumplen el esquema; los esquemas rechazan ids con mayúsculas,
temas de relé fuera de `casa/relay/<id>/set`, `pulse` sin `pulse_s` y frases vacías o de más de 200
caracteres; ninguna cámara se llama como una zona; ningún archivo de `config/` trae credenciales en una URL;
`uv.lock` queda versionado.

Commit: `Tests de contrato y ejemplos de la configuración compartida`.

## Tarea 2 — Mosquitto: configuración, ACL por usuario y generador del passwd

Archivos (nuevos): `config/mosquitto/mosquitto.conf`, `config/mosquitto/acl`, `deploy/mqtt-passwd.sh`
(ejecutable), `deploy/mqtt_passwd.py`, `deploy/tests/test_mosquitto.py`, `deploy/tests/test_mqtt_passwd.py`.

Primero los tests:

`deploy/tests/test_mosquitto.py`:

````python
"""mosquitto.conf y la ACL cumplen la tabla MQTT de docs/contracts/contratos.md."""

from __future__ import annotations

import pytest

from .conftest import CONFIG

CONF = CONFIG / "mosquitto" / "mosquitto.conf"
ACL = CONFIG / "mosquitto" / "acl"

USERS = {"core", "bot", "voice", "agent", "frigate", "relays"}

# Tema de ejemplo -> único usuario que lo publica (columna «Publica» del contrato).
PUBLISHERS: dict[str, str] = {
    "frigate/events": "frigate",
    "sentinel/mode": "core",
    "sentinel/alerts/new": "core",
    "sentinel/alerts/update": "core",
    "sentinel/audio/floor": "core",
    "sentinel/agent/control": "core",
    "sentinel/agent/transcript": "agent",
    "casa/relay/luz_patio/set": "core",
    "casa/relay/sirena/set": "core",
}

# Tema de ejemplo -> usuarios que lo leen (quién consume cada tema según el contrato y el diseño).
READERS: dict[str, set[str]] = {
    "frigate/events": {"frigate", "core"},
    "sentinel/mode": {"core", "bot"},
    "sentinel/alerts/new": {"core", "bot"},
    "sentinel/alerts/update": {"core", "bot"},
    "sentinel/audio/floor": {"core", "bot", "voice", "agent"},
    "sentinel/agent/control": {"core", "agent"},
    "sentinel/agent/transcript": {"core", "bot"},
    "casa/relay/luz_patio/set": {"relays"},
    "casa/relay/sirena/set": {"relays"},
}

FOREIGN_TOPICS = ("$SYS/broker/version", "otra/cosa", "casa/relay/luz_patio/state", "casa/otro/luz_patio/set")

Rule = tuple[str, str]  # (acceso, filtro)


def conf_directives() -> list[list[str]]:
    lines = [ln.strip() for ln in CONF.read_text(encoding="utf-8").splitlines()]
    return [ln.split() for ln in lines if ln and not ln.startswith("#")]


def parse_acl() -> dict[str, list[Rule]]:
    """Parser estricto: solo `user <u>` y `topic <read|write|readwrite> <filtro>`."""
    rules: dict[str, list[Rule]] = {}
    current: str | None = None
    for number, raw in enumerate(ACL.read_text(encoding="utf-8").splitlines(), start=1):
        line = raw.strip()
        if not line or line.startswith("#"):
            continue
        parts = line.split()
        if parts[0] == "user" and len(parts) == 2:
            current = parts[1]
            assert current not in rules, f"línea {number}: usuario repetido"
            rules[current] = []
        elif parts[0] == "topic" and len(parts) == 3 and parts[1] in {"read", "write", "readwrite"}:
            assert current is not None, f"línea {number}: regla global (sin `user` antes)"
            rules[current].append((parts[1], parts[2]))
        else:
            pytest.fail(f"línea {number}: directiva no permitida: {line!r}")
    return rules


def matches(topic_filter: str, topic: str) -> bool:
    """Coincidencia de filtros MQTT (`+`, `#`); `$SYS` no casa con comodines iniciales."""
    f_parts = topic_filter.split("/")
    t_parts = topic.split("/")
    if topic.startswith("$") and f_parts[0] in {"+", "#"}:
        return False
    for index, part in enumerate(f_parts):
        if part == "#":
            return index == len(f_parts) - 1
        if index >= len(t_parts):
            return False
        if part not in {"+", t_parts[index]}:
            return False
    return len(f_parts) == len(t_parts)


def allowed(rules: dict[str, list[Rule]], user: str, access: str, topic: str) -> bool:
    return any(acc in {access, "readwrite"} and matches(flt, topic) for acc, flt in rules.get(user, []))


@pytest.mark.parametrize(
    ("topic_filter", "topic", "expected"),
    [
        ("a/b", "a/b", True),
        ("a/+", "a/b", True),
        ("a/+", "a/b/c", False),
        ("a/#", "a/b/c", True),
        ("a/#", "a", True),
        ("a/+/set", "a/x/set", True),
        ("a/+/set", "a/x/y/set", False),
        ("#", "$SYS/x", False),
        ("a/b", "a", False),
    ],
)
def test_el_comparador_de_filtros_es_correcto(topic_filter: str, topic: str, expected: bool) -> None:
    assert matches(topic_filter, topic) is expected


def test_conf_exige_autenticacion_y_acl() -> None:
    directives = conf_directives()
    assert ["allow_anonymous", "false"] in directives
    assert ["password_file", "/mosquitto/config/passwd"] in directives
    assert ["acl_file", "/mosquitto/config/acl"] in directives
    assert ["per_listener_settings", "false"] in directives
    assert not any(d[0] == "allow_anonymous" and d[1:] != ["false"] for d in directives)


def test_conf_un_solo_listener_sin_websockets_ni_puentes() -> None:
    directives = conf_directives()
    listeners = [d for d in directives if d[0] == "listener"]
    assert listeners == [["listener", "1883", "0.0.0.0"]]
    prohibidas = {"protocol", "connection", "address", "include_dir", "plugin", "auth_plugin", "port"}
    assert not [d for d in directives if d[0] in prohibidas]


def test_conf_persiste_los_retenidos_y_acota_tamanos() -> None:
    directives = {d[0]: d[1:] for d in conf_directives() if d[0] != "log_type"}
    assert directives["persistence"] == ["true"]
    assert directives["persistence_location"] == ["/mosquitto/data/"]
    assert directives["log_dest"] == ["stdout"]
    assert 0 < int(directives["max_packet_size"][0]) <= 1_048_576
    assert 0 < int(directives["max_connections"][0]) <= 256


def test_acl_tiene_exactamente_los_usuarios_del_contrato() -> None:
    assert set(parse_acl()) == USERS


def test_acl_sin_filtros_demasiado_amplios() -> None:
    for user, user_rules in parse_acl().items():
        for _access, topic_filter in user_rules:
            assert topic_filter.split("/")[0] in {"frigate", "sentinel", "casa"}, (user, topic_filter)
            assert not topic_filter.startswith(("#", "+", "$")), (user, topic_filter)


@pytest.mark.parametrize(("topic", "publisher"), sorted(PUBLISHERS.items()))
def test_cada_tema_lo_publica_solo_quien_dice_el_contrato(topic: str, publisher: str) -> None:
    rules = parse_acl()
    assert {u for u in USERS if allowed(rules, u, "write", topic)} == {publisher}


@pytest.mark.parametrize(("topic", "readers"), sorted(READERS.items()))
def test_cada_tema_lo_leen_solo_sus_consumidores(topic: str, readers: set[str]) -> None:
    rules = parse_acl()
    assert {u for u in USERS if allowed(rules, u, "read", topic)} == readers


@pytest.mark.parametrize("topic", FOREIGN_TOPICS)
def test_nadie_toca_temas_fuera_del_contrato(topic: str) -> None:
    rules = parse_acl()
    for user in USERS:
        assert not allowed(rules, user, "write", topic), (user, topic)
        assert not allowed(rules, user, "read", topic), (user, topic)


def test_frigate_queda_encerrado_en_su_prefijo() -> None:
    assert parse_acl()["frigate"] == [("readwrite", "frigate/#")]


def test_los_reles_de_ejemplo_estan_cubiertos_por_la_acl(relays: dict[str, dict[str, dict[str, str]]]) -> None:
    rules = parse_acl()
    for relay in relays["relays"].values():
        assert allowed(rules, "core", "write", relay["topic"])
        assert allowed(rules, "relays", "read", relay["topic"])
        assert not allowed(rules, "relays", "write", relay["topic"])
````
`deploy/tests/test_mqtt_passwd.py`:

````python
"""deploy/mqtt-passwd.sh genera el passwd de Mosquitto sin imprimir ni filtrar claves."""

from __future__ import annotations

import base64
import hashlib
import os
import stat
import subprocess
from pathlib import Path

import pytest

from .conftest import DEPLOY

SCRIPT = DEPLOY / "mqtt-passwd.sh"
USERS = ("core", "bot", "voice", "agent", "frigate", "relays")


def passwords() -> dict[str, str]:
    # Valores inertes y deterministas, distintos por usuario (32 caracteres).
    return {user: hashlib.sha256(f"inerte-{user}".encode()).hexdigest()[:32] for user in USERS}


def base_env(extra: dict[str, str]) -> dict[str, str]:
    return {"PATH": os.environ["PATH"], "LANG": "C.UTF-8", **extra}


def run(args: list[str], env: dict[str, str]) -> subprocess.CompletedProcess[str]:
    return subprocess.run([str(SCRIPT), *args], env=env, capture_output=True, text=True, timeout=30, check=False)


def as_env(pw: dict[str, str]) -> dict[str, str]:
    return {f"MQTT_PASSWORD_{user.upper()}": value for user, value in pw.items()}


def verify(line: str, clave: str) -> bool:
    _user, _, encoded = line.partition(":")
    empty, kind, iterations, salt_b64, hash_b64 = encoded.split("$")
    assert (empty, kind) == ("", "7")
    salt = base64.b64decode(salt_b64, validate=True)
    expected = base64.b64decode(hash_b64, validate=True)
    assert len(salt) == 12
    assert len(expected) == 64
    assert int(iterations) >= 101
    return hashlib.pbkdf2_hmac("sha512", clave.encode(), salt, int(iterations), dklen=64) == expected


def test_el_script_es_ejecutable() -> None:
    assert SCRIPT.is_file()
    assert os.access(SCRIPT, os.X_OK)


def test_genera_una_linea_verificable_por_usuario(tmp_path: Path) -> None:
    pw = passwords()
    out = tmp_path / "auth" / "passwd"
    result = run(["--out", str(out)], base_env(as_env(pw)))
    assert result.returncode == 0, result.stderr
    lines = out.read_text(encoding="utf-8").splitlines()
    assert [ln.split(":", 1)[0] for ln in lines] == list(USERS)
    for line in lines:
        user = line.split(":", 1)[0]
        assert verify(line, pw[user])
        assert not verify(line, pw[user] + "x")


def test_no_imprime_ni_guarda_ninguna_clave(tmp_path: Path) -> None:
    pw = passwords()
    out = tmp_path / "auth" / "passwd"
    result = run(["--out", str(out)], base_env(as_env(pw)))
    assert result.returncode == 0
    for value in pw.values():
        assert value not in result.stdout
        assert value not in result.stderr
        assert value not in out.read_text(encoding="utf-8")


def test_permisos_del_directorio_y_del_archivo(tmp_path: Path) -> None:
    out = tmp_path / "auth" / "passwd"
    assert run(["--out", str(out)], base_env(as_env(passwords()))).returncode == 0
    # Directorio 0700 (el host no lo lista); archivo 0644 para que lo lea el uid 1883 del contenedor.
    assert stat.S_IMODE(out.parent.stat().st_mode) == 0o700
    assert stat.S_IMODE(out.stat().st_mode) == 0o644


def test_regenerar_conserva_el_inodo_y_cambia_la_sal(tmp_path: Path) -> None:
    out = tmp_path / "auth" / "passwd"
    env = base_env(as_env(passwords()))
    assert run(["--out", str(out)], env).returncode == 0
    inode, first = out.stat().st_ino, out.read_text(encoding="utf-8")
    assert run(["--out", str(out)], env).returncode == 0
    assert out.stat().st_ino == inode
    assert out.read_text(encoding="utf-8") != first


def test_lee_las_claves_de_un_env_file_sin_evaluarlo(tmp_path: Path) -> None:
    pw = passwords()
    marker = tmp_path / "ejecutado"
    env_file = tmp_path / "prueba.env"
    lines = [f"MQTT_PASSWORD_{user.upper()}={value}" for user, value in pw.items()]
    lines += ["# comentario", "", f"OTRA=$(touch {marker})", 'CON_COMILLAS="valor"']
    env_file.write_text("\n".join(lines) + "\n", encoding="utf-8")
    out = tmp_path / "auth" / "passwd"
    result = run(["--env-file", str(env_file), "--out", str(out)], base_env({}))
    assert result.returncode == 0, result.stderr
    assert not marker.exists()
    for line in out.read_text(encoding="utf-8").splitlines():
        assert verify(line, pw[line.split(":", 1)[0]])


def test_el_entorno_manda_sobre_el_env_file(tmp_path: Path) -> None:
    pw = passwords()
    env_file = tmp_path / "prueba.env"
    env_file.write_text(
        "".join(f"MQTT_PASSWORD_{user.upper()}={value}\n" for user, value in pw.items()), encoding="utf-8"
    )
    nueva = "n" * 31 + "1"
    out = tmp_path / "auth" / "passwd"
    result = run(["--env-file", str(env_file), "--out", str(out)], base_env({"MQTT_PASSWORD_CORE": nueva}))
    assert result.returncode == 0, result.stderr
    core_line = out.read_text(encoding="utf-8").splitlines()[0]
    assert verify(core_line, nueva)


@pytest.mark.parametrize(
    ("override", "fragmento"),
    [
        ({"MQTT_PASSWORD_VOICE": ""}, "MQTT_PASSWORD_VOICE"),
        ({"MQTT_PASSWORD_BOT": "corta-de-23-caracteres!"}, "MQTT_PASSWORD_BOT"),
        ({"MQTT_PASSWORD_AGENT": "con espacio " + "a" * 24}, "MQTT_PASSWORD_AGENT"),
        ({"MQTT_PASSWORD_RELAYS": hashlib.sha256(b"inerte-core").hexdigest()[:32]}, "repetidas"),
    ],
)
def test_rechaza_claves_invalidas_sin_escribir_ni_mostrarlas(
    tmp_path: Path, override: dict[str, str], fragmento: str
) -> None:
    out = tmp_path / "auth" / "passwd"
    env = as_env(passwords()) | override
    result = run(["--out", str(out)], base_env(env))
    assert result.returncode == 2
    assert fragmento in result.stderr
    assert not out.exists()
    for value in env.values():
        if value:
            assert value not in result.stdout + result.stderr


def test_falla_si_falta_todo(tmp_path: Path) -> None:
    result = run(["--out", str(tmp_path / "auth" / "passwd")], base_env({}))
    assert result.returncode == 2
    for user in USERS:
        assert f"MQTT_PASSWORD_{user.upper()}" in result.stderr
````

Rojo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 2 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_mosquitto.py tests/test_mqtt_passwd.py'
```

Después, la configuración (copiar tal cual):

`config/mosquitto/mosquitto.conf`:

````text
# Mosquitto 2.0.23 para la red docker `sentinel`. El compose NO publica el 1883 en el host.
per_listener_settings false
listener 1883 0.0.0.0
allow_anonymous false
password_file /mosquitto/config/passwd
acl_file /mosquitto/config/acl

persistence true
persistence_location /mosquitto/data/
autosave_interval 300

max_connections 64
max_packet_size 1048576
max_queued_messages 1000

log_dest stdout
log_type error
log_type warning
log_type notice
connection_messages true
````
`config/mosquitto/acl`:

````text
# ACL por usuario según la tabla MQTT de docs/contracts/contratos.md.
# Sin reglas globales ni `pattern`: lo que no está aquí queda denegado.

user frigate
topic readwrite frigate/#

user core
topic read frigate/events
topic read sentinel/#
topic write sentinel/mode
topic write sentinel/alerts/new
topic write sentinel/alerts/update
topic write sentinel/audio/floor
topic write sentinel/agent/control
topic write casa/relay/+/set

user bot
topic read sentinel/mode
topic read sentinel/alerts/new
topic read sentinel/alerts/update
topic read sentinel/audio/floor
topic read sentinel/agent/transcript

user voice
topic read sentinel/audio/floor

user agent
topic read sentinel/agent/control
topic read sentinel/audio/floor
topic write sentinel/agent/transcript

user relays
topic read casa/relay/+/set
````
`deploy/mqtt-passwd.sh`:

````bash
#!/usr/bin/env bash
# Genera deploy/mosquitto/passwd a partir de MQTT_PASSWORD_<USUARIO> (entorno o --env-file deploy/.env).
# Nunca imprime una clave ni la pasa por argv. Tras regenerar:
#   docker compose -f deploy/docker-compose.yml up -d --force-recreate mosquitto
set -euo pipefail
dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
exec python3 -I "$dir/mqtt_passwd.py" "$@"
````

`deploy/mqtt_passwd.py` (lo escribe el constructor; solo biblioteca estándar, `mypy --strict` limpio):

- CLI: `--env-file RUTA` (opcional) y `--out RUTA` (por defecto `deploy/mosquitto/passwd`, junto al guion).
- Usuarios, en este orden: `core`, `bot`, `voice`, `agent`, `frigate`, `relays`. La clave de cada uno se
  lee de la variable `MQTT_PASSWORD_<USUARIO en mayúsculas>`.
- Origen de las claves: primero el archivo de `--env-file`, que se **parsea** línea a línea como
  `NOMBRE=valor` (se ignoran líneas vacías, comentarios `#` y líneas sin `=`; se quitan comillas simples o
  dobles que envuelvan el valor) y **nunca se evalúa** con un shell; después las variables
  `MQTT_PASSWORD_*` del entorno, que mandan sobre el archivo.
- Validación (se juntan todos los problemas y se sale con código 2 sin escribir nada): variable ausente o
  vacía; menos de 24 caracteres; espacios o caracteres no imprimibles; dos usuarios con la misma clave (el
  mensaje contiene la palabra `repetidas`). Cada mensaje nombra la **variable**, nunca su valor.
- Formato de cada línea: `usuario:$7$101$<sal en base64>$<hash en base64>`, con sal aleatoria de 12 bytes
  (`secrets.token_bytes`) y hash `hashlib.pbkdf2_hmac("sha512", clave, sal, 101, dklen=64)`. Es el formato
  de `mosquitto_passwd` 2.0 y está comprobado contra el broker real.
- Escritura: crea el directorio padre con modo `0700` (y lo fuerza a `0700` si ya existía); escribe el
  archivo **sobre el mismo inodo** (`os.open` con `O_WRONLY|O_CREAT|O_TRUNC`, nunca archivo temporal más
  `rename`: el compose monta el archivo suelto y un reemplazo dejaría montado el viejo) y lo deja en `0644`
  para que lo lea el uid 1883 del contenedor; la protección en el host es el directorio `0700`.
- Salida: en éxito, una línea en stdout con la cantidad de usuarios y la ruta, código 0. En error, una
  línea en stderr con prefijo `mqtt-passwd:` y código 2. Ninguna clave aparece jamás en stdout, stderr ni
  argv; las excepciones de E/S se reportan con `strerror`, sin traza.

Verde:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 2 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests && shellcheck mqtt-passwd.sh'
```

Salida esperada: `69 passed`, `All checks passed!`, `Success: no issues found`; `shellcheck` sin salida; exit 0.

Criterios de aceptación: `allow_anonymous false`, un solo listener 1883 sin websockets ni puentes,
persistencia de retenidos en `/mosquitto/data/`; la ACL tiene exactamente los seis usuarios, sin reglas
globales ni `pattern`; cada tema de la tabla del contrato lo puede **publicar solo** el usuario de la
columna «Publica»; nadie lee ni escribe fuera de `frigate/`, `sentinel/` y `casa/relay/+/set`; el generador
produce hashes verificables, no filtra claves, no evalúa el `--env-file` y rechaza claves cortas o repetidas.

Commit: `Mosquitto con ACL por usuario y generador del passwd sin exponer claves`.

## Tarea 3 — Ejemplos de go2rtc y Frigate

Archivos (nuevos): `config/go2rtc.yaml.example`, `config/frigate.yml.example`,
`deploy/tests/test_go2rtc_frigate.py`.

Primero el test:

`deploy/tests/test_go2rtc_frigate.py`:

````python
"""Los ejemplos de go2rtc y Frigate son coherentes entre sí y con config/cameras.yml.example."""

from __future__ import annotations

import re
from typing import Any

import pytest

from .conftest import CONFIG, load_yaml

ZONES = {"porton", "antejardin", "patio"}


@pytest.fixture(scope="module")
def go2rtc() -> dict[str, Any]:
    data = load_yaml(CONFIG / "go2rtc.yaml.example")
    assert isinstance(data, dict)
    return data


@pytest.fixture(scope="module")
def frigate() -> dict[str, Any]:
    data = load_yaml(CONFIG / "frigate.yml.example")
    assert isinstance(data, dict)
    return data


# --- go2rtc ---------------------------------------------------------------------------------


def test_go2rtc_un_stream_por_camara_con_rtsp_desde_el_entorno(go2rtc: dict[str, Any], cameras: dict[str, Any]) -> None:
    assert set(go2rtc["streams"]) == set(cameras["cameras"])
    for camera_id, source in go2rtc["streams"].items():
        assert source == f"${{CAM_{camera_id.upper()}_RTSP_URL}}"


def test_go2rtc_cada_audio_sink_es_un_stream(go2rtc: dict[str, Any], cameras: dict[str, Any]) -> None:
    for camera in cameras["cameras"].values():
        assert camera["audio_sink"] in go2rtc["streams"]


def test_go2rtc_puertos_del_contrato(go2rtc: dict[str, Any]) -> None:
    assert go2rtc["api"]["listen"] == ":1984"
    assert go2rtc["rtsp"]["listen"] == ":8554"
    assert go2rtc["webrtc"]["listen"] == ":8555"


def test_go2rtc_webrtc_solo_anuncia_la_ip_de_tailscale(go2rtc: dict[str, Any]) -> None:
    assert go2rtc["webrtc"]["candidates"] == ["${TAILSCALE_IP}:8555"]
    # Sin STUN/TURN públicos: Telegram es el único canal saliente a internet.
    assert go2rtc["webrtc"]["ice_servers"] == []


def test_go2rtc_api_acotada(go2rtc: dict[str, Any]) -> None:
    assert set(go2rtc["app"]["modules"]) == {"api", "rtsp", "webrtc", "exec", "ffmpeg"}
    assert set(go2rtc["api"]["allow_paths"]) == {"/api", "/api/streams", "/api/webrtc"}
    assert go2rtc["exec"]["allow_paths"] == ["ffmpeg"]
    assert go2rtc["api"].get("origin", "") == ""
    for section in ("api", "rtsp"):
        assert "username" not in go2rtc[section]
        assert "password" not in go2rtc[section]


# --- Frigate --------------------------------------------------------------------------------


def test_frigate_version_de_config_fija(frigate: dict[str, Any]) -> None:
    # El archivo se monta solo lectura: si la versión no coincide, Frigate no puede migrarlo.
    assert frigate["version"] == "0.18-0"


def test_frigate_mqtt_con_usuario_propio_y_clave_desde_el_entorno(frigate: dict[str, Any]) -> None:
    mqtt = frigate["mqtt"]
    assert mqtt["enabled"] is True
    assert (mqtt["host"], mqtt["port"], mqtt["user"]) == ("mosquitto", 1883, "frigate")
    assert mqtt["password"] == "{FRIGATE_MQTT_PASSWORD}"
    assert mqtt["topic_prefix"] == "frigate"


def test_frigate_detector_openvino_en_cpu(frigate: dict[str, Any]) -> None:
    detectors = frigate["detectors"]
    assert len(detectors) == 1
    (detector,) = detectors.values()
    assert detector == {"type": "openvino", "device": "CPU"}
    assert frigate["model"]["path"] == "/openvino-model/ssdlite_mobilenet_v2.xml"
    assert frigate["model"]["labelmap_path"] == "/openvino-model/coco_91cl_bkgr.txt"
    assert frigate["ffmpeg"]["hwaccel_args"] == []


def test_frigate_camaras_desde_go2rtc(frigate: dict[str, Any], cameras: dict[str, Any]) -> None:
    assert set(frigate["cameras"]) == set(cameras["cameras"])
    for camera_id, camera in frigate["cameras"].items():
        inputs = camera["ffmpeg"]["inputs"]
        assert [i["path"] for i in inputs] == [f"rtsp://go2rtc:8554/{camera_id}"]
        assert set(inputs[0]["roles"]) == {"detect", "record"}


def test_frigate_zonas(frigate: dict[str, Any], cameras: dict[str, Any]) -> None:
    by_camera = {cid: set(cam.get("zones", {})) for cid, cam in frigate["cameras"].items()}
    assert set().union(*by_camera.values()) == ZONES
    # Frigate 0.18 rechaza la config si una zona se llama igual que una cámara.
    assert not ZONES & set(frigate["cameras"])
    for camera_id, camera in cameras["cameras"].items():
        assert set(camera["alert_zones"]) <= by_camera[camera_id]


def test_frigate_coordenadas_de_zona_relativas(frigate: dict[str, Any]) -> None:
    for camera in frigate["cameras"].values():
        for zone in camera["zones"].values():
            values = [float(v) for v in str(zone["coordinates"]).split(",")]
            assert len(values) >= 6
            assert len(values) % 2 == 0
            assert all(0.0 <= v <= 1.0 for v in values)


def test_frigate_solo_sigue_personas_y_autos_con_filtros(frigate: dict[str, Any]) -> None:
    objects = frigate["objects"]
    assert objects["track"] == ["person", "car"]
    for label in ("person", "car"):
        flt = objects["filters"][label]
        assert 0.4 <= flt["min_score"] <= flt["threshold"] <= 0.9
        assert flt["threshold"] >= 0.7
        assert flt["min_area"] >= 1000


def test_frigate_retencion_del_diseno(frigate: dict[str, Any]) -> None:
    record = frigate["record"]
    assert record["enabled"] is True
    assert record["continuous"]["days"] == 0
    assert record["motion"]["days"] == 0
    assert record["alerts"]["retain"]["days"] == 7
    assert record["detections"]["retain"]["days"] == 7
    snapshots = frigate["snapshots"]
    assert snapshots["enabled"] is True
    assert snapshots["retain"]["default"] == 14
    assert all(days <= 14 for days in snapshots["retain"].get("objects", {}).values())


def test_frigate_estado_en_el_volumen_y_sin_tls_propio(frigate: dict[str, Any]) -> None:
    assert frigate["database"]["path"] == "/config/frigate.db"
    assert frigate["tls"]["enabled"] is False


def test_ningun_ejemplo_fija_hosts_fuera_del_contrato() -> None:
    texto = (CONFIG / "frigate.yml.example").read_text(encoding="utf-8")
    hosts = set(re.findall(r"rtsp://([^/:\s]+)", texto))
    assert hosts == {"go2rtc"}
````

Rojo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 3 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_go2rtc_frigate.py'
```

Después, los ejemplos (copiar tal cual: están validados con go2rtc 1.9.15 y con
`python3 -m frigate --validate-config` de Frigate 0.18.3):

`config/go2rtc.yaml.example`:

````yaml
# Copiar a config/go2rtc.yaml (go2rtc 1.9.15). Sin secretos: go2rtc reemplaza ${VAR} con el entorno
# del contenedor (https://github.com/AlexxIT/go2rtc/blob/v1.9.15/internal/app/README.md).
# Un stream por cámara de config/cameras.yml; la URL RTSP completa (con credenciales) vive en deploy/.env.
streams:
  entrada: ${CAM_ENTRADA_RTSP_URL}
  trasera: ${CAM_TRASERA_RTSP_URL}

app:
  # solo los módulos necesarios (sin echo, expr, hass, homekit, onvif, rtmp, webtorrent...)
  modules: [api, rtsp, webrtc, exec, ffmpeg]

api:
  listen: ":1984"            # solo red docker `sentinel`: el compose NO publica este puerto
  origin: ""                 # sin CORS: la señalización la proxifica core
  allow_paths: [/api, /api/streams, /api/webrtc]

exec:
  allow_paths: [ffmpeg]

rtsp:
  listen: ":8554"            # solo red docker `sentinel`: el compose NO publica este puerto

webrtc:
  listen: ":8555"            # TCP y UDP; el compose lo publica solo en ${TAILSCALE_IP}
  candidates:
    - ${TAILSCALE_IP}:8555
  ice_servers: []            # sin STUN/TURN públicos: nada sale de la tailnet

log:
  level: info
  format: text
````
`config/frigate.yml.example`:

````yaml
# Copiar a config/frigate.yml (Frigate 0.18.3; el compose lo monta solo lectura en /config/config.yml).
# Sin secretos: Frigate reemplaza {FRIGATE_*} con el entorno del contenedor.
# `version` debe quedar igual a la del binario: el archivo es de solo lectura y Frigate no puede migrarlo.
version: 0.18-0

mqtt:
  enabled: true
  host: mosquitto
  port: 1883
  topic_prefix: frigate
  client_id: frigate
  user: frigate
  password: "{FRIGATE_MQTT_PASSWORD}"

database:
  path: /config/frigate.db

# La API interna (frigate:5000) no tiene autenticación y el compose no publica ningún puerto.
tls:
  enabled: false

detectors:
  ov:
    type: openvino
    device: CPU

model:
  width: 300
  height: 300
  input_tensor: nhwc
  input_pixel_format: bgr
  path: /openvino-model/ssdlite_mobilenet_v2.xml
  labelmap_path: /openvino-model/coco_91cl_bkgr.txt

ffmpeg:
  hwaccel_args: []            # solo CPU: sin /dev/dri ni privilegios

detect:
  enabled: true
  width: 1280
  height: 720
  fps: 5

objects:
  track: [person, car]
  filters:
    person:
      min_score: 0.5
      threshold: 0.7
      min_area: 2500
    car:
      min_score: 0.5
      threshold: 0.75
      min_area: 8000

# Retención (Ley 21.719, diseño «Seguridad y legal»): eventos 7 días, snapshots 14. Sin grabación continua.
record:
  enabled: true
  continuous:
    days: 0
  motion:
    days: 0
  alerts:
    retain:
      days: 7
      mode: motion
  detections:
    retain:
      days: 7
      mode: motion

snapshots:
  enabled: true
  retain:
    default: 14

# Un stream por cámara, siempre desde go2rtc (una sola conexión a la cámara física).
# Frigate rechaza una zona con el mismo nombre que una cámara («Zones cannot share names with cameras»):
# por eso las cámaras se llaman entrada/trasera y las zonas porton/antejardin/patio.
# Las coordenadas de las zonas son de ejemplo (relativas 0..1): se ajustan con la cámara real.
cameras:
  entrada:
    ffmpeg:
      inputs:
        - path: rtsp://go2rtc:8554/entrada
          input_args: preset-rtsp-restream
          roles: [detect, record]
    zones:
      porton:
        coordinates: 0.0,0.55,0.45,0.55,0.45,1.0,0.0,1.0
        objects: [person, car]
      antejardin:
        coordinates: 0.45,0.4,1.0,0.4,1.0,1.0,0.45,1.0
        objects: [person]
    review:
      alerts:
        labels: [person, car]
        required_zones: [porton, antejardin]
  trasera:
    ffmpeg:
      inputs:
        - path: rtsp://go2rtc:8554/trasera
          input_args: preset-rtsp-restream
          roles: [detect, record]
    zones:
      patio:
        coordinates: 0.0,0.3,1.0,0.3,1.0,1.0,0.0,1.0
        objects: [person]
    review:
      alerts:
        labels: [person]
        required_zones: [patio]
````

Verde:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 3 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests'
```

Salida esperada: `84 passed`, `All checks passed!`, `Success: no issues found`; exit 0.

Criterios de aceptación: un stream go2rtc por cámara con la URL RTSP completa desde el entorno; API 1984 y
RTSP 8554 sin credenciales en el archivo y sin publicar; WebRTC anuncia solo la IP de Tailscale y no usa
STUN/TURN públicos; módulos y rutas de la API acotados; Frigate con un único detector OpenVINO en CPU,
cámaras desde `rtsp://go2rtc:8554/<cam>`, zonas `porton`, `antejardin` y `patio`, seguimiento de `person` y
`car` con `min_score`, `threshold` y `min_area`, grabación de alertas y detecciones 7 días sin grabación
continua, snapshots 14 días, MQTT con usuario `frigate` y clave desde `FRIGATE_MQTT_PASSWORD`.

Commit: `Ejemplos de go2rtc y Frigate (OpenVINO en CPU, zonas y retención)`.

## Tarea 4 — docker-compose, `.env.example` y tests de contrato del compose

Archivos (nuevos): `deploy/docker-compose.yml`, `deploy/.env.example`, `deploy/tests/test_compose.py`.

Primero el test:

`deploy/tests/test_compose.py`:

````python
"""Contrato del compose: exposición, privilegios, límites, imágenes, volúmenes y secretos.

Ningún test levanta contenedores: se lee el YAML y se usa `docker compose config`, que solo
interpola y valida (no habla con el daemon).
"""

from __future__ import annotations

import json
import os
import re
import subprocess
from pathlib import Path
from typing import Any

import pytest

from .conftest import DEPLOY, REPO, load_yaml

COMPOSE = DEPLOY / "docker-compose.yml"
ENV_EXAMPLE = DEPLOY / ".env.example"

APP_SERVICES = {"core", "bot", "voice", "agent"}
IMAGE_SERVICES = {"go2rtc", "frigate", "mosquitto"}
ALL_SERVICES = APP_SERVICES | IMAGE_SERVICES
MQTT_CLIENTS = APP_SERVICES | {"frigate"}

TEST_TAILSCALE_IP = "100.64.0.1"
GIB = 1024**3
SECRET_NAME = re.compile(r"PASSWORD|TOKEN|SECRET")
REQUIRED_REF = re.compile(r"^\$\{([A-Z0-9_]+):\?[^}]*\}$")
ANY_REF = re.compile(r"\$\{([A-Z0-9_]+)")
PINNED_IMAGE = re.compile(r"^(?P<repo>[a-z0-9./-]+):(?P<tag>\d+\.\d+\.\d+)@sha256:[0-9a-f]{64}$")
IMAGE_REPOS = {
    "go2rtc": "alexxit/go2rtc",
    "frigate": "ghcr.io/blakeblackshear/frigate",
    "mosquitto": "eclipse-mosquitto",
}
FRIGATE_CAPS = {"CHOWN", "DAC_OVERRIDE", "FOWNER", "SETGID", "SETUID"}


def inert_env() -> dict[str, str]:
    """Valores inertes para interpolar: ninguno sirve contra un servicio real."""
    env = {
        "TAILSCALE_IP": TEST_TAILSCALE_IP,
        "PWA_HOST": "equipo.ejemplo.ts.net",
        "PWA_ALLOWED_LOGINS": "usuario@ejemplo.com",
        "CAM_ENTRADA_RTSP_URL": "rtsp://192.0.2.10:554/stream1",
        "CAM_TRASERA_RTSP_URL": "rtsp://192.0.2.11:554/stream1",
        "TELEGRAM_ALLOWED_CHAT_IDS": "0",
    }
    for name in ("SENTINEL_INTERNAL_TOKEN", "LIVE_LINK_SECRET", "TELEGRAM_BOT_TOKEN"):
        env[name] = "inerte-" + "0" * 32
    for user in ("CORE", "BOT", "VOICE", "AGENT", "FRIGATE", "RELAYS"):
        env[f"MQTT_PASSWORD_{user}"] = f"inerte-{user.lower()}-" + "0" * 24
    return env


def write_env(path: Path, env: dict[str, str]) -> Path:
    path.write_text("".join(f"{k}={v}\n" for k, v in env.items()), encoding="utf-8")
    return path


def compose_config(env_file: Path, *extra: str) -> subprocess.CompletedProcess[str]:
    cmd = ["docker", "compose", "--env-file", str(env_file), "-f", "deploy/docker-compose.yml", "config", *extra]
    # Entorno mínimo: las variables del host no pueden colarse en la interpolación.
    env = {"PATH": os.environ["PATH"], "HOME": os.environ.get("HOME", "/nonexistent")}
    return subprocess.run(cmd, cwd=REPO, env=env, capture_output=True, text=True, timeout=60, check=False)


@pytest.fixture(scope="module")
def raw() -> dict[str, Any]:
    data = load_yaml(COMPOSE)
    assert isinstance(data, dict)
    return data


@pytest.fixture(scope="module")
def services(raw: dict[str, Any]) -> dict[str, dict[str, Any]]:
    result: dict[str, dict[str, Any]] = raw["services"]
    return result


@pytest.fixture(scope="module")
def resolved(tmp_path_factory: pytest.TempPathFactory) -> dict[str, Any]:
    env_file = write_env(tmp_path_factory.mktemp("env") / "inerte.env", inert_env())
    result = compose_config(env_file, "--format", "json")
    assert result.returncode == 0, result.stderr
    data: dict[str, Any] = json.loads(result.stdout)
    return data


def mounts(service: dict[str, Any]) -> list[dict[str, Any]]:
    """Volúmenes en forma normalizada: {source, target, read_only, type}."""
    out: list[dict[str, Any]] = []
    for entry in service.get("volumes", []):
        if isinstance(entry, str):
            parts = entry.split(":")
            source, target = parts[0], parts[1]
            mode = parts[2] if len(parts) > 2 else "rw"
            kind = "bind" if source.startswith((".", "/", "~")) else "volume"
            out.append({"source": source, "target": target, "read_only": "ro" in mode.split(","), "type": kind})
        else:
            out.append(
                {
                    "source": entry.get("source", ""),
                    "target": entry["target"],
                    "read_only": bool(entry.get("read_only", False)),
                    "type": entry["type"],
                }
            )
    return out


# --- validez y servicios --------------------------------------------------------------------


def test_docker_compose_config_valida_con_un_env_inerte(tmp_path: Path) -> None:
    result = compose_config(write_env(tmp_path / "inerte.env", inert_env()), "-q")
    assert result.returncode == 0, result.stderr


@pytest.mark.parametrize(
    "missing", ["TAILSCALE_IP", "SENTINEL_INTERNAL_TOKEN", "MQTT_PASSWORD_FRIGATE", "TELEGRAM_BOT_TOKEN"]
)
def test_sin_una_variable_obligatoria_no_valida(tmp_path: Path, missing: str) -> None:
    env = inert_env()
    del env[missing]
    result = compose_config(write_env(tmp_path / "incompleto.env", env), "-q")
    assert result.returncode != 0
    assert missing in result.stderr


def test_los_siete_servicios(services: dict[str, dict[str, Any]]) -> None:
    assert set(services) == ALL_SERVICES


def test_una_sola_red_sentinel(raw: dict[str, Any], services: dict[str, dict[str, Any]]) -> None:
    assert set(raw["networks"]) == {"sentinel"}
    assert not raw["networks"]["sentinel"].get("external", False)
    for name, service in services.items():
        assert service["networks"] == ["sentinel"], name


# --- exposición -----------------------------------------------------------------------------


def test_puertos_publicados_solo_los_del_contrato(resolved: dict[str, Any]) -> None:
    published = {
        (name, port["host_ip"], str(port["published"]), port["target"], port["protocol"])
        for name, service in resolved["services"].items()
        for port in service.get("ports", [])
    }
    assert published == {
        ("core", "127.0.0.1", "8080", 8080, "tcp"),
        ("go2rtc", TEST_TAILSCALE_IP, "8555", 8555, "tcp"),
        ("go2rtc", TEST_TAILSCALE_IP, "8555", 8555, "udp"),
    }


def test_el_webrtc_exige_tailscale_ip_en_el_yaml(services: dict[str, dict[str, Any]]) -> None:
    for entry in services["go2rtc"]["ports"]:
        assert re.match(r"^\$\{TAILSCALE_IP:\?[^}]*\}:8555:8555/(tcp|udp)$", entry), entry


def test_ningun_puerto_sin_ip_de_host(services: dict[str, dict[str, Any]]) -> None:
    for name, service in services.items():
        for entry in service.get("ports", []):
            assert isinstance(entry, str), name
            assert entry.startswith(("127.0.0.1:", "${TAILSCALE_IP:?")), (name, entry)
        assert "expose" not in service, name


# --- privilegios (compatible con Docker rootless) -------------------------------------------


def test_sin_privilegios_ni_espacios_del_host(services: dict[str, dict[str, Any]]) -> None:
    prohibidas = ("privileged", "network_mode", "pid", "ipc", "userns_mode", "devices", "device_cgroup_rules")
    for name, service in services.items():
        for key in prohibidas:
            assert key not in service, (name, key)
        assert "no-new-privileges:true" in service["security_opt"], name
        assert all("unconfined" not in opt for opt in service["security_opt"]), name


def test_capacidades(services: dict[str, dict[str, Any]]) -> None:
    for name, service in services.items():
        assert service["cap_drop"] == ["ALL"], name
        if name == "frigate":
            assert set(service["cap_add"]) == FRIGATE_CAPS
        else:
            assert "cap_add" not in service, name


def test_usuarios_sin_root_y_raiz_de_solo_lectura(services: dict[str, dict[str, Any]]) -> None:
    for name in APP_SERVICES | {"go2rtc"}:
        assert services[name]["user"] == "10001:10001", name
    assert services["mosquitto"]["user"] == "1883:1883"
    for name in ALL_SERVICES - {"frigate"}:
        assert services[name]["read_only"] is True, name


def test_nadie_monta_el_socket_de_docker_ni_rutas_del_sistema(services: dict[str, dict[str, Any]]) -> None:
    for name, service in services.items():
        for mount in mounts(service):
            if mount["type"] == "bind":
                assert mount["source"].startswith(
                    ("../config", "../web", "../secrets/voice_samples", "./mosquitto/")
                ), (
                    name,
                    mount["source"],
                )
                assert mount["read_only"] is True, (name, mount["source"])


# --- recursos -------------------------------------------------------------------------------


def test_limites_por_servicio_y_suma_de_memoria(resolved: dict[str, Any]) -> None:
    total = 0
    for name, service in resolved["services"].items():
        mem = int(service["mem_limit"])
        assert mem >= 64 * 1024**2, name
        assert 0 < float(service["cpus"]) <= 4, name
        assert 0 < int(service["pids_limit"]) <= 2048, name
        total += mem
    assert total <= 12 * GIB


def test_frigate_tiene_shm_y_cache_en_tmpfs(resolved: dict[str, Any]) -> None:
    frigate = resolved["services"]["frigate"]
    assert 128 * 1024**2 <= int(frigate["shm_size"]) <= GIB
    cache = [v for v in frigate["volumes"] if v["type"] == "tmpfs" and v["target"] == "/tmp/cache"]
    assert len(cache) == 1
    assert 0 < int(cache[0]["tmpfs"]["size"]) <= GIB


# --- imágenes -------------------------------------------------------------------------------


def test_imagenes_con_etiqueta_y_digest_fijos(services: dict[str, dict[str, Any]]) -> None:
    for name, repo in IMAGE_REPOS.items():
        match = PINNED_IMAGE.match(services[name]["image"])
        assert match, services[name]["image"]
        # Variante CPU/OpenVINO: la etiqueta base, sin sufijos -hardware, -tensorrt, -rocm...
        assert match["repo"] == repo
        assert "build" not in services[name]


def test_los_servicios_propios_se_construyen_desde_su_carril(services: dict[str, dict[str, Any]]) -> None:
    for name in APP_SERVICES:
        assert services[name]["build"]["context"] == f"../services/{name}"
        assert "latest" not in str(services[name].get("image", ""))


def test_nunca_latest(raw: dict[str, Any]) -> None:
    text = COMPOSE.read_text(encoding="utf-8")
    for line in text.splitlines():
        if line.strip().startswith("image:"):
            assert not re.search(r":(latest|stable|master|main|edge)\b", line), line
    assert raw["name"] == "sentinel"


# --- healthchecks y arranque ----------------------------------------------------------------


def test_healthchecks(services: dict[str, dict[str, Any]]) -> None:
    # El contrato no define puerto ni /health para bot: es el único sin healthcheck.
    for name in ALL_SERVICES - {"bot"}:
        health = services[name]["healthcheck"]
        assert health["test"][0] in {"CMD", "CMD-SHELL"}, name
        assert "127.0.0.1" in " ".join(health["test"]), name
        for key in ("interval", "timeout", "retries"):
            assert key in health, (name, key)
    for name, port in {"core": "8080", "voice": "8081", "agent": "8082"}.items():
        assert f"http://127.0.0.1:{port}/health" in " ".join(services[name]["healthcheck"]["test"])
    assert "healthcheck" not in services["bot"]


def test_dependencias_esperan_al_healthcheck(services: dict[str, dict[str, Any]]) -> None:
    expected = {
        "frigate": {"mosquitto", "go2rtc"},
        "core": {"mosquitto"},
        "bot": {"mosquitto", "core"},
        "voice": {"mosquitto", "go2rtc", "core"},
        "agent": {"mosquitto", "go2rtc", "core", "voice"},
    }
    for name, deps in expected.items():
        assert set(services[name]["depends_on"]) == deps, name
        for dep in services[name]["depends_on"].values():
            assert dep == {"condition": "service_healthy"}, name
    for name in ALL_SERVICES:
        assert services[name]["restart"] == "unless-stopped", name
        assert services[name]["logging"]["options"]["max-size"], name


# --- volúmenes ------------------------------------------------------------------------------


def test_config_solo_lectura_en_todos(services: dict[str, dict[str, Any]]) -> None:
    for name in APP_SERVICES:
        config = [m for m in mounts(services[name]) if m["target"] == "/config"]
        assert config == [{"source": "../config", "target": "/config", "read_only": True, "type": "bind"}], name
    targets = {
        "go2rtc": ("../config/go2rtc.yaml", "/config/go2rtc.yaml"),
        "frigate": ("../config/frigate.yml", "/config/config.yml"),
        "mosquitto": ("../config/mosquitto/mosquitto.conf", "/mosquitto/config/mosquitto.conf"),
    }
    for name, (source, target) in targets.items():
        found = [m for m in mounts(services[name]) if m["source"] == source]
        assert found == [{"source": source, "target": target, "read_only": True, "type": "bind"}], name


def test_mosquitto_monta_acl_y_passwd_solo_lectura(services: dict[str, dict[str, Any]]) -> None:
    by_target = {m["target"]: m for m in mounts(services["mosquitto"])}
    assert by_target["/mosquitto/config/acl"]["source"] == "../config/mosquitto/acl"
    assert by_target["/mosquitto/config/passwd"]["source"] == "./mosquitto/passwd"
    assert by_target["/mosquitto/data"]["type"] == "volume"


def test_voice_muestras_solo_lectura_y_audio_compartido_con_go2rtc(services: dict[str, dict[str, Any]]) -> None:
    voice = {m["target"]: m for m in mounts(services["voice"])}
    assert voice["/secrets/voice_samples"] == {
        "source": "../secrets/voice_samples",
        "target": "/secrets/voice_samples",
        "read_only": True,
        "type": "bind",
    }
    assert voice["/audio"] == {"source": "voice_audio", "target": "/audio", "read_only": False, "type": "volume"}
    go2rtc = {m["target"]: m for m in mounts(services["go2rtc"])}
    assert go2rtc["/audio"] == {"source": "voice_audio", "target": "/audio", "read_only": True, "type": "volume"}
    # Las muestras de voz no llegan a ningún otro servicio.
    for name in ALL_SERVICES - {"voice"}:
        assert all("voice_samples" not in m["source"] for m in mounts(services[name])), name


def test_frigate_media_y_estado_en_volumenes(raw: dict[str, Any], services: dict[str, dict[str, Any]]) -> None:
    frigate = {m["target"]: m for m in mounts(services["frigate"])}
    assert frigate["/media/frigate"]["source"] == "frigate_media"
    assert frigate["/config"]["source"] == "frigate_config"
    used = {m["source"] for s in services.values() for m in mounts(s) if m["type"] == "volume"}
    assert used == set(raw["volumes"])


def test_core_sirve_la_pwa_desde_web(services: dict[str, dict[str, Any]]) -> None:
    core = {m["target"]: m for m in mounts(services["core"])}
    assert core["/app/web"] == {"source": "../web", "target": "/app/web", "read_only": True, "type": "bind"}


# --- secretos y entorno ---------------------------------------------------------------------


def test_los_secretos_solo_llegan_como_referencia_obligatoria(services: dict[str, dict[str, Any]]) -> None:
    for name, service in services.items():
        env = service.get("environment", {})
        assert isinstance(env, dict), name
        assert "env_file" not in service, name
        for key, value in env.items():
            if SECRET_NAME.search(key):
                assert REQUIRED_REF.match(str(value)), (name, key)


def test_cada_cliente_mqtt_recibe_solo_su_clave(services: dict[str, dict[str, Any]]) -> None:
    for name in APP_SERVICES:
        env = services[name]["environment"]
        assert env["MQTT_HOST"] == "mosquitto"
        assert env["MQTT_USERNAME"] == name
        match = REQUIRED_REF.match(env["MQTT_PASSWORD"])
        assert match
        assert match[1] == f"MQTT_PASSWORD_{name.upper()}"
    frigate_ref = REQUIRED_REF.match(services["frigate"]["environment"]["FRIGATE_MQTT_PASSWORD"])
    assert frigate_ref
    assert frigate_ref[1] == "MQTT_PASSWORD_FRIGATE"
    for name, service in services.items():
        refs = set(ANY_REF.findall(json.dumps(service)))
        own = {f"MQTT_PASSWORD_{name.upper()}"} if name in MQTT_CLIENTS else set()
        assert {r for r in refs if r.startswith("MQTT_PASSWORD_")} == own, name


def test_solo_bot_recibe_el_token_de_telegram(services: dict[str, dict[str, Any]]) -> None:
    for name, service in services.items():
        refs = set(ANY_REF.findall(json.dumps(service)))
        assert ("TELEGRAM_BOT_TOKEN" in refs) is (name == "bot"), name
        assert ("LIVE_LINK_SECRET" in refs) is (name == "core"), name
        assert ("SENTINEL_INTERNAL_TOKEN" in refs) is (name in APP_SERVICES), name


def test_hosts_internos_fijos_del_contrato(services: dict[str, dict[str, Any]]) -> None:
    allowed = {
        "http://core:8080",
        "http://voice:8081",
        "http://agent:8082",
        "http://go2rtc:1984",
        "http://frigate:5000",
        "rtsp://go2rtc:8554",
    }
    for name in APP_SERVICES:
        for key, value in services[name]["environment"].items():
            if key.endswith("_URL"):
                assert value in allowed, (name, key, value)


def test_go2rtc_recibe_el_rtsp_de_cada_camara(services: dict[str, dict[str, Any]], cameras: dict[str, Any]) -> None:
    env = services["go2rtc"]["environment"]
    for camera_id in cameras["cameras"]:
        ref = REQUIRED_REF.match(env[f"CAM_{camera_id.upper()}_RTSP_URL"])
        assert ref
        assert ref[1] == f"CAM_{camera_id.upper()}_RTSP_URL"
    assert REQUIRED_REF.match(env["TAILSCALE_IP"])


# --- .env.example ---------------------------------------------------------------------------


def env_example() -> dict[str, str]:
    values: dict[str, str] = {}
    for line in ENV_EXAMPLE.read_text(encoding="utf-8").splitlines():
        if line.strip() and not line.startswith("#"):
            key, _, value = line.partition("=")
            values[key] = value
    return values


def test_env_example_define_todo_lo_que_usa_el_compose() -> None:
    referenced = set(ANY_REF.findall(COMPOSE.read_text(encoding="utf-8")))
    example = env_example()
    assert referenced <= set(example)
    assert "MQTT_PASSWORD_RELAYS" in example


def test_env_example_solo_trae_valores_inertes() -> None:
    example = env_example()
    for key, value in example.items():
        if SECRET_NAME.search(key):
            assert value == "changeme", key
    text = ENV_EXAMPLE.read_text(encoding="utf-8")
    assert not re.search(r"://[^/\s:@]+:[^/\s@]+@", text)
    assert example["TAILSCALE_IP"] == TEST_TAILSCALE_IP
    assert example["TELEGRAM_ALLOWED_CHAT_IDS"] == "0"


def test_el_env_example_no_sirve_para_generar_claves_mqtt(tmp_path: Path) -> None:
    # `changeme` es más corto que el mínimo: nadie levanta el broker con los valores de ejemplo.
    result = subprocess.run(
        [str(DEPLOY / "mqtt-passwd.sh"), "--env-file", str(ENV_EXAMPLE), "--out", str(tmp_path / "auth" / "passwd")],
        env={"PATH": os.environ["PATH"]},
        capture_output=True,
        text=True,
        timeout=30,
        check=False,
    )
    assert result.returncode == 2
    assert not (tmp_path / "auth" / "passwd").exists()


def test_el_passwd_y_el_env_quedan_fuera_de_git() -> None:
    ignored = (DEPLOY / ".gitignore").read_text(encoding="utf-8").splitlines()
    assert ".env" in ignored
    assert "mosquitto/" in ignored
````

Rojo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 4 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_compose.py'
```

Después, el compose y el ejemplo de entorno (copiar tal cual; las etiquetas, los digest, los usuarios, las
capacidades de Frigate y los healthchecks están comprobados con las imágenes reales):

`deploy/docker-compose.yml`:

````yaml
# hefesto-home-sentinel — despliegue local (Hefesto/personal). Contratos: docs/contracts/contratos.md.
#
# Compatible con Docker rootless: sin `privileged`, sin `network_mode: host`, sin dispositivos.
# Puesta en marcha (desde la raíz del repo):
#   1. cp deploy/.env.example deploy/.env  y completar (chmod 600 deploy/.env)
#   2. cp config/<x>.example config/<x>  para cameras.yml, relays.yml, phrases.yml, go2rtc.yaml y frigate.yml
#   3. deploy/mqtt-passwd.sh --env-file deploy/.env
#   4. docker compose -f deploy/docker-compose.yml up -d --build
#   5. deploy/tailscale-serve.sh   (imprime los comandos para publicar la PWA solo en la tailnet)
#
# Únicos puertos publicados: core en 127.0.0.1:8080 y el WebRTC de go2rtc (8555 tcp/udp) en ${TAILSCALE_IP}.
# Memoria: la suma de mem_limit es 11 648 MiB (tope del contrato de infraestructura: 12 GiB).
name: sentinel

x-common: &common
  restart: unless-stopped
  networks: [sentinel]
  security_opt:
    - no-new-privileges:true
  logging:
    driver: json-file
    options: {max-size: "10m", max-file: "3"}

x-app: &app
  <<: *common
  user: "10001:10001"
  cap_drop: [ALL]
  read_only: true
  tmpfs:
    - /tmp:size=64m,mode=1777

x-app-healthcheck: &app-healthcheck
  interval: 15s
  timeout: 5s
  retries: 3
  start_period: 30s

services:
  mosquitto:
    <<: *common
    image: eclipse-mosquitto:2.0.23@sha256:6a332cc7a8dbe011cbc076180cbb76b37c6f0f55809682ea08e7980ef0112ad9
    user: "1883:1883"
    cap_drop: [ALL]
    read_only: true
    mem_limit: 128m
    cpus: 0.5
    pids_limit: 64
    volumes:
      - ../config/mosquitto/mosquitto.conf:/mosquitto/config/mosquitto.conf:ro
      - ../config/mosquitto/acl:/mosquitto/config/acl:ro
      - type: bind
        source: ./mosquitto/passwd
        target: /mosquitto/config/passwd
        read_only: true
      - mosquitto_data:/mosquitto/data
    healthcheck:
      test: ["CMD-SHELL", "nc -z 127.0.0.1 1883"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 10s

  go2rtc:
    <<: *common
    image: alexxit/go2rtc:1.9.15@sha256:e098de5c2f8040dc3d4784ed2d5cfdac3b0979f9349afe587ef6a670a14b9f4d
    user: "10001:10001"
    cap_drop: [ALL]
    read_only: true
    mem_limit: 512m
    cpus: 2.0
    pids_limit: 256
    environment:
      TAILSCALE_IP: ${TAILSCALE_IP:?definir TAILSCALE_IP en deploy/.env}
      CAM_ENTRADA_RTSP_URL: ${CAM_ENTRADA_RTSP_URL:?definir CAM_ENTRADA_RTSP_URL en deploy/.env}
      CAM_TRASERA_RTSP_URL: ${CAM_TRASERA_RTSP_URL:?definir CAM_TRASERA_RTSP_URL en deploy/.env}
    ports:
      - "${TAILSCALE_IP:?definir TAILSCALE_IP en deploy/.env}:8555:8555/tcp"
      - "${TAILSCALE_IP:?definir TAILSCALE_IP en deploy/.env}:8555:8555/udp"
    volumes:
      - ../config/go2rtc.yaml:/config/go2rtc.yaml:ro
      - voice_audio:/audio:ro
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS -o /dev/null http://127.0.0.1:1984/api"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 10s

  frigate:
    <<: *common
    image: ghcr.io/blakeblackshear/frigate:0.18.3@sha256:d1a3e0008557bb3f3314d442ecd4ba68e9b16ab7872d64612649f7a6e5156635
    # La imagen arranca como root (s6 + nginx): no admite usuario 10001 ni raíz de solo lectura.
    # Se le quitan todas las capacidades salvo las que su arranque necesita (verificado con 0.18.3).
    cap_drop: [ALL]
    cap_add: [CHOWN, DAC_OVERRIDE, FOWNER, SETGID, SETUID]
    mem_limit: 4g
    cpus: 4.0
    pids_limit: 2048
    shm_size: 256m
    stop_grace_period: 30s
    environment:
      FRIGATE_MQTT_PASSWORD: ${MQTT_PASSWORD_FRIGATE:?definir MQTT_PASSWORD_FRIGATE en deploy/.env}
      TZ: ${TZ:-America/Santiago}
    volumes:
      - frigate_config:/config
      - ../config/frigate.yml:/config/config.yml:ro
      - frigate_media:/media/frigate
      - type: tmpfs
        target: /tmp/cache
        tmpfs:
          size: 536870912
    depends_on:
      mosquitto: {condition: service_healthy}
      go2rtc: {condition: service_healthy}
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS -o /dev/null http://127.0.0.1:5000/api/version"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 120s

  core:
    <<: *app
    build:
      context: ../services/core
    mem_limit: 512m
    cpus: 1.0
    pids_limit: 256
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      SENTINEL_INTERNAL_TOKEN: ${SENTINEL_INTERNAL_TOKEN:?definir SENTINEL_INTERNAL_TOKEN en deploy/.env}
      LIVE_LINK_SECRET: ${LIVE_LINK_SECRET:?definir LIVE_LINK_SECRET en deploy/.env}
      PWA_HOST: ${PWA_HOST:?definir PWA_HOST en deploy/.env}
      PWA_ALLOWED_LOGINS: ${PWA_ALLOWED_LOGINS:?definir PWA_ALLOWED_LOGINS en deploy/.env}
      ALERT_LABELS: ${ALERT_LABELS:-person,car}
      ALERT_MIN_SCORE: ${ALERT_MIN_SCORE:-0.7}
      ALERT_COOLDOWN_S: ${ALERT_COOLDOWN_S:-60}
      MQTT_HOST: mosquitto
      MQTT_PORT: "1883"
      MQTT_USERNAME: core
      MQTT_PASSWORD: ${MQTT_PASSWORD_CORE:?definir MQTT_PASSWORD_CORE en deploy/.env}
      GO2RTC_URL: http://go2rtc:1984
      FRIGATE_URL: http://frigate:5000
      VOICE_URL: http://voice:8081
      AGENT_URL: http://agent:8082
      CONFIG_DIR: /config
      DATA_DIR: /data
      WEB_DIR: /app/web
      TZ: ${TZ:-America/Santiago}
    volumes:
      - ../config:/config:ro
      - ../web:/app/web:ro
      - core_data:/data
    depends_on:
      mosquitto: {condition: service_healthy}
    healthcheck:
      <<: *app-healthcheck
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=3)"]

  bot:
    <<: *app
    build:
      context: ../services/bot
    mem_limit: 256m
    cpus: 0.5
    pids_limit: 128
    environment:
      TELEGRAM_BOT_TOKEN: ${TELEGRAM_BOT_TOKEN:?definir TELEGRAM_BOT_TOKEN en deploy/.env}
      TELEGRAM_ALLOWED_CHAT_IDS: ${TELEGRAM_ALLOWED_CHAT_IDS:?definir TELEGRAM_ALLOWED_CHAT_IDS en deploy/.env}
      SENTINEL_INTERNAL_TOKEN: ${SENTINEL_INTERNAL_TOKEN:?definir SENTINEL_INTERNAL_TOKEN en deploy/.env}
      MQTT_HOST: mosquitto
      MQTT_PORT: "1883"
      MQTT_USERNAME: bot
      MQTT_PASSWORD: ${MQTT_PASSWORD_BOT:?definir MQTT_PASSWORD_BOT en deploy/.env}
      CORE_URL: http://core:8080
      VOICE_URL: http://voice:8081
      FRIGATE_URL: http://frigate:5000
      CONFIG_DIR: /config
      TZ: ${TZ:-America/Santiago}
    volumes:
      - ../config:/config:ro
    depends_on:
      mosquitto: {condition: service_healthy}
      core: {condition: service_healthy}

  voice:
    <<: *app
    build:
      context: ../services/voice
    mem_limit: 4g
    cpus: 4.0
    pids_limit: 512
    environment:
      SENTINEL_INTERNAL_TOKEN: ${SENTINEL_INTERNAL_TOKEN:?definir SENTINEL_INTERNAL_TOKEN en deploy/.env}
      MQTT_HOST: mosquitto
      MQTT_PORT: "1883"
      MQTT_USERNAME: voice
      MQTT_PASSWORD: ${MQTT_PASSWORD_VOICE:?definir MQTT_PASSWORD_VOICE en deploy/.env}
      CORE_URL: http://core:8080
      GO2RTC_URL: http://go2rtc:1984
      CONFIG_DIR: /config
      VOICE_SAMPLES_DIR: /secrets/voice_samples
      VOICE_DATA_DIR: /data
      VOICE_MODELS_DIR: /models/xtts_v2
      VOICE_AUDIO_DIR: /audio            # donde voice escribe los WAV
      VOICE_GO2RTC_AUDIO_DIR: /audio     # la misma ruta vista desde go2rtc (volumen voice_audio)
      TZ: ${TZ:-America/Santiago}
    volumes:
      - ../config:/config:ro
      - ../secrets/voice_samples:/secrets/voice_samples:ro
      - voice_audio:/audio
      - voice_data:/data
      - voice_models:/models
    depends_on:
      mosquitto: {condition: service_healthy}
      go2rtc: {condition: service_healthy}
      core: {condition: service_healthy}
    healthcheck:
      <<: *app-healthcheck
      start_period: 180s
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8081/health', timeout=3)"]

  agent:
    <<: *app
    build:
      context: ../services/agent
    mem_limit: 2g
    cpus: 2.0
    pids_limit: 256
    environment:
      SENTINEL_INTERNAL_TOKEN: ${SENTINEL_INTERNAL_TOKEN:?definir SENTINEL_INTERNAL_TOKEN en deploy/.env}
      AGENT_MAX_SESSION_S: ${AGENT_MAX_SESSION_S:-180}
      MQTT_HOST: mosquitto
      MQTT_PORT: "1883"
      MQTT_USERNAME: agent
      MQTT_PASSWORD: ${MQTT_PASSWORD_AGENT:?definir MQTT_PASSWORD_AGENT en deploy/.env}
      CORE_URL: http://core:8080
      VOICE_URL: http://voice:8081
      GO2RTC_RTSP_URL: rtsp://go2rtc:8554
      CONFIG_DIR: /config
      DATA_DIR: /data
      TZ: ${TZ:-America/Santiago}
    volumes:
      - ../config:/config:ro
      - agent_data:/data
    depends_on:
      mosquitto: {condition: service_healthy}
      go2rtc: {condition: service_healthy}
      core: {condition: service_healthy}
      voice: {condition: service_healthy}
    healthcheck:
      <<: *app-healthcheck
      start_period: 120s
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8082/health', timeout=3)"]

networks:
  sentinel:
    name: sentinel
    driver: bridge

volumes:
  mosquitto_data:
  frigate_config:
  frigate_media:
  core_data:
  voice_audio:
  voice_data:
  voice_models:
  agent_data:
````
`deploy/.env.example`:

````text
# Copiar a deploy/.env (chmod 600). Valores inertes: reemplazar todos antes de levantar.
# Generar cada secreto con: openssl rand -hex 32

# IPv4 de este equipo en la tailnet (`tailscale ip -4`). Único destino del WebRTC de go2rtc (8555 tcp/udp).
TAILSCALE_IP=100.64.0.1
# Nombre MagicDNS que publica `tailscale serve` (lo usan los enlaces en vivo que firma core).
PWA_HOST=equipo.ejemplo.ts.net
# Logins de Tailscale autorizados en la PWA, separados por coma.
PWA_ALLOWED_LOGINS=usuario@ejemplo.com
TZ=America/Santiago

# RTSP de cada cámara (stream principal). Las credenciales van dentro de la URL,
# con la forma usuario, dos puntos, clave y arroba antes del host. Nunca se versionan.
CAM_ENTRADA_RTSP_URL=rtsp://192.0.2.10:554/stream1
CAM_TRASERA_RTSP_URL=rtsp://192.0.2.11:554/stream1

# HTTP interno entre servicios (Bearer, 32 caracteres o más).
SENTINEL_INTERNAL_TOKEN=changeme
# Llave HMAC de los enlaces en vivo de un solo uso (32 caracteres o más).
LIVE_LINK_SECRET=changeme

# Telegram: único canal saliente a internet.
TELEGRAM_BOT_TOKEN=changeme
TELEGRAM_ALLOWED_CHAT_IDS=0

# MQTT: una clave distinta por usuario (24 caracteres o más, sin espacios). Las lee deploy/mqtt-passwd.sh.
MQTT_PASSWORD_CORE=changeme
MQTT_PASSWORD_BOT=changeme
MQTT_PASSWORD_VOICE=changeme
MQTT_PASSWORD_AGENT=changeme
MQTT_PASSWORD_FRIGATE=changeme
MQTT_PASSWORD_RELAYS=changeme

# Reglas de alerta de core (valores por defecto del contrato).
ALERT_LABELS=person,car
ALERT_MIN_SCORE=0.7
ALERT_COOLDOWN_S=60
AGENT_MAX_SESSION_S=180
````

Verde:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 4 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 4 'docker compose --env-file deploy/.env.example -f deploy/docker-compose.yml config -q'
```

Salida esperada: `119 passed`, `All checks passed!`, `Success: no issues found`; el segundo comando no
imprime nada; ambos exit 0.

Criterios de aceptación: siete servicios en la red `sentinel`; únicos puertos publicados
`127.0.0.1:8080` (core) y 8555 tcp/udp en la IP de Tailscale (obligatoria: sin ella el compose no valida);
sin `privileged`, `network_mode`, `pid`, `ipc`, dispositivos ni socket de Docker; `no-new-privileges` y
`cap_drop: [ALL]` en todos (Frigate añade solo `CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETGID`, `SETUID`);
usuario 10001 y raíz de solo lectura en core, bot, voice, agent y go2rtc; `mem_limit`, `cpus` y
`pids_limit` en todos con suma de memoria de 11 648 MiB (tope 12 GiB); Frigate con `shm_size` y `/tmp/cache`
en tmpfs; imágenes con etiqueta semver y digest, nunca `latest`; `config/` solo lectura en todos;
`secrets/voice_samples` solo en voice y solo lectura; volumen `voice_audio` lectura-escritura en voice y
solo lectura en go2rtc; cada servicio recibe únicamente su clave MQTT, y los secretos entran solo como
referencias obligatorias al entorno; `.env.example` define todas las variables con valores inertes.

Commit: `Compose endurecido con límites, healthchecks y tests de contrato`.

## Tarea 5 — Guion que imprime los comandos de `tailscale serve`

Archivos (nuevos): `deploy/tailscale-serve.sh` (ejecutable), `deploy/tests/test_tailscale_serve.py`.

Primero el test:

`deploy/tests/test_tailscale_serve.py`:

````python
"""deploy/tailscale-serve.sh solo imprime los comandos: nunca ejecuta tailscale."""

from __future__ import annotations

import os
import subprocess
from pathlib import Path

from .conftest import DEPLOY

SCRIPT = DEPLOY / "tailscale-serve.sh"


def run_with_fake_tailscale(tmp_path: Path) -> tuple[subprocess.CompletedProcess[str], Path]:
    marker = tmp_path / "tailscale-ejecutado"
    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    fake = fake_bin / "tailscale"
    fake.write_text(f"#!/bin/sh\necho llamado >> '{marker}'\n", encoding="utf-8")
    fake.chmod(0o755)
    env = {"PATH": f"{fake_bin}:{os.environ['PATH']}", "LANG": "C.UTF-8"}
    result = subprocess.run([str(SCRIPT)], env=env, capture_output=True, text=True, timeout=30, check=False)
    return result, marker


def commands(output: str) -> list[str]:
    return [ln.strip() for ln in output.splitlines() if ln.strip() and not ln.strip().startswith("#")]


def test_es_ejecutable() -> None:
    assert SCRIPT.is_file()
    assert os.access(SCRIPT, os.X_OK)


def test_imprime_y_no_ejecuta(tmp_path: Path) -> None:
    result, marker = run_with_fake_tailscale(tmp_path)
    assert result.returncode == 0, result.stderr
    assert not marker.exists()
    assert commands(result.stdout)


def test_publica_solo_core_en_loopback_y_solo_en_la_tailnet(tmp_path: Path) -> None:
    result, _marker = run_with_fake_tailscale(tmp_path)
    cmds = commands(result.stdout)
    assert "tailscale serve --bg --https=443 http://127.0.0.1:8080" in cmds
    assert "tailscale serve status" in cmds
    for cmd in cmds:
        assert cmd.startswith("tailscale serve "), cmd
        assert "funnel" not in cmd
    targets = [part for cmd in cmds for part in cmd.split() if "://" in part]
    assert targets == ["http://127.0.0.1:8080"]


def test_no_menciona_otros_puertos_del_contrato(tmp_path: Path) -> None:
    result, _marker = run_with_fake_tailscale(tmp_path)
    for port in ("1984", "8554", "8555", "5000", "1883", "8081", "8082"):
        assert port not in "\n".join(commands(result.stdout))
````

Rojo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 5 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_tailscale_serve.py'
```

Después, el guion (copiar tal cual; la sintaxis es la de `tailscale serve --help` 1.104.6):

`deploy/tailscale-serve.sh`:

````bash
#!/usr/bin/env bash
# Imprime (NO ejecuta) los comandos para publicar la PWA de core solo dentro de la tailnet.
# core escucha en 127.0.0.1:8080; `tailscale serve` le pone HTTPS de la tailnet y agrega la
# cabecera Tailscale-User-Login. Nunca usar `tailscale funnel`: eso publica a internet.
set -euo pipefail

target="http://127.0.0.1:8080"

cat <<TXT
# Ejecutar a mano, revisando cada línea:

# 1. Publicar core por HTTPS (puerto 443) solo en la tailnet, en segundo plano:
tailscale serve --bg --https=443 ${target}

# 2. Comprobar qué quedó publicado (debe decir "tailnet only"):
tailscale serve status

# 3. Para retirar la publicación:
tailscale serve --https=443 off
TXT
````

Verde:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra 5 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests && shellcheck tailscale-serve.sh mqtt-passwd.sh'
```

Salida esperada: `123 passed`, `All checks passed!`, `Success: no issues found`; `shellcheck` sin salida; exit 0.

Criterios de aceptación: el guion solo imprime (con un `tailscale` falso en el PATH, no lo invoca); publica
únicamente `http://127.0.0.1:8080` con `tailscale serve`, nunca `funnel`, y no menciona ningún otro puerto.

Commit: `Guion que imprime los comandos de tailscale serve para la PWA`.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra final 'cd deploy && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy mqtt_passwd.py tests && shellcheck mqtt-passwd.sh tailscale-serve.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra final 'docker compose --env-file deploy/.env.example -f deploy/docker-compose.yml config -q'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra final 'git status --porcelain -- deploy config'
```

Salida esperada: `123 passed` y linters limpios; `config -q` sin salida; los dos escáneres con exit 0 (un
exit 1 es un hallazgo alto: se corrige, no se silencia); `git status` sin salida (todo commiteado, y
`deploy/.venv`, las cachés, `deploy/.env` y `deploy/mosquitto/` ignorados).

Comprobación extra del constructor al cerrar: `git diff --name-only 87b36c2..HEAD` solo lista rutas bajo
`deploy/` y `config/`.

## Fuera de alcance

- Los Dockerfile y el código de `services/core`, `services/bot`, `services/voice`, `services/agent` y `web/`.
- Levantar contenedores, descargar imágenes o probar con cámaras reales (marca y modelo aún desconocidos).
- Ejecutar `tailscale serve`, generar el passwd real o crear `deploy/.env`: lo hace César al desplegar.
- Editar `docs/`, el `.gitignore` de la raíz o el `README.md`.
- Subir Mosquitto a 2.1: esa línea rechaza un passwd legible por todos; exigiría poblar un volumen con
  dueño 1883 y modo 0600. Queda como trabajo aparte.
- Publicar Mosquitto en la red local para relés físicos: el contrato dice que no se publica.
- Aceleración por GPU, substreams de detección y ajuste fino de zonas: dependen de las cámaras reales.
- Push, PR y merge.

PLAN_LISTO
