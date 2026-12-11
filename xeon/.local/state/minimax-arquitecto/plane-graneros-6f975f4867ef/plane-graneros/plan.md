# Plan: plane-graneros — Plane CE municipal en el Xeon (solo Tailscale)

Entidad: **Municipalidad de Graneros (muni)**. Repo local nuevo `/home/cesar/Dev/muni/plane-graneros`
(rama `develop`, sin remoto). Instancia aislada de Hefesto: ningún secreto, marca, volumen, red ni contenedor
compartido. El diseño de Hefesto (`~/Dev/personal/infra-contabo`, rama `feature/claude-plane-personal`) se usó solo
como referencia técnica pública (versión, digests de imágenes públicas, topes); no se copia nada más.

Constructor: Claude headless **sonnet** (tareas 1-4 son transcripción con criterio menor; la 3 tiene HTTP y
seguridad). Tarea 5 la ejecuta el arquitecto (DESPLIEGUE). Todos los comandos se corren desde la raíz del repo.

## Diagnóstico

Hechos verificados el 2026-11-26 (no inventados):

- **Versión de Plane CE:** `gh api repos/makeplane/plane/releases` → `v1.5.1` publicada 2026-11-25T12:05:55Z
  (`prerelease=false`); anterior estable `v1.5.0` (2026-11-16). Se usa **v1.5.1**.
- **Compose oficial v1.5.1** (`deployments/cli/community/docker-compose.yml?ref=v1.5.1`, copia en el scratchpad
  del arquitecto): servicios `web`, `space`, `admin`, `live`, `api`, `worker`, `beat-worker`, `migrator`,
  `plane-db` (`postgres:15.7-alpine`, línea 183, `max_connections=1000` en 184), `plane-redis`
  (`valkey/valkey:7.2.11-alpine`, 195), `plane-mq` (`rabbitmq:3.13.6-management-alpine`, 204), `plane-minio`
  (`pgsty/silo:RELEASE.2026-09-16…`, 216), `proxy` (229, publica 80 y 443 en todas las interfaces, 236-244).
  Usa `:${APP_RELEASE:-stable}` (tag flotante, línea 73) y `TRUSTED_PROXIES` por defecto `0.0.0.0/0` (línea 40;
  `variables.env:53`), secretos placeholder `change-this-key-on-deployment` (`variables.env:67,100`). Nada de eso
  sirve tal cual: se reescribe.
- **Digests resueltos hoy** con `docker buildx imagetools inspect` (solo lectura al registro); coinciden con los
  que fijó Hefesto en `docs/plantillas/plane/docker-compose.yml` (rama citada):
  - `makeplane/plane-frontend:v1.5.1@sha256:dc47b71df2f6099b71e0493cac94e2e5bf3a9ceef9abbe808fc55cb40d078eae`
  - `makeplane/plane-space:v1.5.1@sha256:981bb738cdd5771d7d0e93f1835064ab6439237b4a1f1f3cd56a80f066265ab3`
  - `makeplane/plane-admin:v1.5.1@sha256:ffa3e414cdc1465f20fd445479d583015ce309e1f9fa2a293c86bb9144a6e004`
  - `makeplane/plane-live:v1.5.1@sha256:a48ff2cf146d5f3e247ee9260b81fe22c7afee18e286f7b0f0d5e584966a06aa`
  - `makeplane/plane-backend:v1.5.1@sha256:d7b76302e6e3f9b79cde7fc55deb2731cab7f9d1bb699df85ac5710ab2c75ae0`
  - `makeplane/plane-proxy:v1.5.1@sha256:277b5a0a99c3050c69d48c75cb197dc37159210701cdae7e771e5f7d80574789`
  - `postgres:15.7-alpine@sha256:468d34fefd6338031787c7b8e94078975b3aaf4d66c7ead25c39cd3ba46a15c6`
  - `valkey/valkey:7.2.11-alpine@sha256:10328d00120dc14fbc87b2ed61b7677ddbb0d011e705361b4788329a0ec69a93`
  - `rabbitmq:3.13.6-management-alpine@sha256:611107e29cce05c2acd968325d5dcbde7e2fee404970f1ead75fdb22be2821b3`
  - `pgsty/silo:RELEASE.2026-11-12T00-00-00Z@sha256:c20d112390b9a9ce8c11b8af95ad35bcaa62f4759663c09c936cd8d2b511f329`
    (más nueva que la del compose oficial; misma que aceptó Hefesto tras escaneo).
- **Lecciones técnicas de la referencia Hefesto** (misma rama, `docs/plantillas/plane/docker-compose.yml`):
  el entrypoint del worker no fija `--concurrency` y Celery abre un proceso por CPU (líneas 86-93; en el Xeon
  serían 72 procesos) → se fija `--concurrency=1`; RabbitMQ necesita `pids_limit: 512` (línea 153);
  `TRUSTED_PROXIES` explícito (191).
- **Red Docker:** `/etc/docker/daemon.json` no define `default-address-pools` y los pools por defecto están
  agotados (172.17-31/16 y 192.168.16-240/20 ocupados, `docker network ls` = 43 redes). El patrón que ya funciona
  en el Xeon es **subred explícita**: `/home/cesar/Dev/muni/inventario-graneros/docker-compose.override.yml:5`
  (`subnet: 10.213.21.0/24`). En 10.213.0.0/16 solo están usadas 10.213.21.0/24 y 10.213.77.0/28; `ip -4 route` no
  tiene rutas de LAN/VPN en 10.213/16 (VPNs en 10.8/24, 10.77/24, 10.78/24, 10.99.37/24). **Decisión:** red propia
  `interna` con `10.213.90.0/27` (32 direcciones, 13 contenedores). No se reutiliza `municipio_servicios`
  (10.250.120.0/24) porque ahí viven keycloak/vaultwarden: compartir red rompería el aislamiento.
- **Exposición:** IP Tailscale `100.88.136.51/32` en `tailscale0`; tailscale 1.104.7 con `tailscale serve` disponible
  pero sin configuración ("No serve config"). Los demás servicios del Xeon publican con bind explícito a
  `100.88.136.51:<puerto>` (`ss -ltn`: 3001, 8011, 8020, 8090…). **Decisión:** bind fijo en el compose
  `100.88.136.51:8290:80` (8290 libre hoy), HTTP dentro de la tailnet (WireGuard cifra el tramo). `tailscale serve`
  queda fuera: es estado global del nodo compartido con otras sesiones y exige activar certificados HTTPS del tailnet.
- **Memoria:** el total de Hefesto suma 6080 MiB (no cabe). Presupuesto municipal ≤ 4096 MiB (`mem_limit` =
  `memswap_limit` para que zram no lo estire): web 128, space 192, admin 128, live 192, api 704, worker 576,
  beat-worker 256, migrator 448, plane-db 512, plane-redis 160, plane-mq 384, plane-minio 256, proxy 96 = **4032 MiB**.
- **API REST de Plane CE (v1, context7 `/makeplane/developer-docs`):** `X-API-Key`;
  `GET/POST /api/v1/workspaces/{slug}/projects/` (body `name`, `identifier` requeridos; crear proyecto crea estados
  por defecto Backlog/Todo/In Progress/Done/Cancelled); `GET/POST …/projects/{id}/states/` (`name`, `color`, `group` ∈
  backlog|unstarted|started|completed|cancelled|triage); `GET/POST …/projects/{id}/labels/` (`name`, `color`). La API
  v1 **no documenta crear workspaces**: `graneros` se crea en la UI durante el despliegue. Forma de las listas: no
  confirmada para v1.5.1 (puede ser lista o paginada `{"results", "next_cursor", "next_page_results"}`) → el cliente
  acepta ambas. El identificador de proyecto no admite guion (runbook Hefesto, paso 8): nombre `MUNI-OPS` /
  identificador `MUNIOPS`; `MUNI-SEC` / `MUNISEC`.
- **Respaldo:** `~/respaldos` es de root; no hay convención municipal previa en el Xeon. Destino por defecto
  `$HOME/respaldos-muni/plane-graneros` (0700), en el disco local (`/` 311 GB libres).
- **Herramientas verificadas:** `docker compose` v5.8.0 (`config --format json` no necesita demonio; `mem_limit`
  sale en bytes como string, `ports[].host_ip`, `networks.<n>.ipam.config[].subnet`), `bats`, `shellcheck`, `jq`,
  `python3 -m pytest` (pytest 9.0.2, Python 3.14; solo stdlib en el código), `red-team-fuzzer`,
  `universal-pattern-detector`.

## Patrones de diseño (Refactoring Guru)

No. Es configuración declarativa más tres scripts pequeños y un cliente HTTP de una sola implementación; no hay
tres variantes ni acoplamiento probado que justifique un patrón.

## Tarea 1 — compose.yaml + .env.example + tests estáticos

**Archivos:** `compose.yaml`, `.env.example`, `tests/test_compose.py`, `tests/test_no_secrets.py`.

**Contrato:**
- Proyecto `name: plane-graneros`; 13 servicios exactos; ninguno con `container_name` (evita choque con
  `plane-db` de Hefesto); solo `proxy` publica, exactamente `100.88.136.51:8290:80`.
- Todos: `mem_limit` = `memswap_limit` (tabla del diagnóstico), `cpus`, `pids_limit`, `security_opt:
  no-new-privileges:true`, `cap_drop: [ALL]`, `restart: unless-stopped` (migrator `"no"`), red única `interna`
  con `ipam.config: [{subnet: 10.213.90.0/27}]`, solo volúmenes nombrados
  (`pgdata, redisdata, rabbitmq_data, uploads, proxy_config, proxy_data`), imágenes `repo:tag@sha256:…` de la lista.
- Variables requeridas con `${VAR:?}`: `WEB_URL SECRET_KEY LIVE_SERVER_SECRET_KEY DB_PASSWORD REDIS_PASSWORD
  MQ_PASSWORD MINIO_USER MINIO_PASSWORD`. `.env.example` tiene exactamente esas claves con valor vacío y comentarios.
- `TRUSTED_PROXIES: 127.0.0.1/32`; worker con `--concurrency=1`; postgres `max_connections=100` y
  `shared_buffers=128MB`; valkey `--maxmemory 96mb --maxmemory-policy noeviction`.

Referencia de `compose.yaml` (transcribir; los tests mandan si hay discrepancia):

```yaml
# Plane CE v1.5.1 — instancia MUNICIPAL (Municipalidad de Graneros) en el Xeon.
# Solo por Tailscale: 100.88.136.51:8290. Nunca 0.0.0.0. Secretos en .env (0600, bin/gen-env).
name: plane-graneros

x-base: &base
  restart: unless-stopped
  security_opt: ["no-new-privileges:true"]
  cap_drop: [ALL]
  cap_add: [CHOWN, DAC_OVERRIDE, FOWNER, SETGID, SETUID]
  pids_limit: 200
  networks: [interna]
  logging: {driver: json-file, options: {max-size: "10m", max-file: "3"}}

x-app-env: &app-env
  WEB_URL: ${WEB_URL:?}
  CORS_ALLOWED_ORIGINS: ${WEB_URL:?}
  DEBUG: "0"
  GUNICORN_WORKERS: "1"
  USE_MINIO: "1"
  MINIO_ENDPOINT_SSL: "0"
  SECRET_KEY: ${SECRET_KEY:?}
  LIVE_SERVER_SECRET_KEY: ${LIVE_SERVER_SECRET_KEY:?}
  DATABASE_URL: postgresql://plane:${DB_PASSWORD:?}@plane-db:5432/plane
  REDIS_URL: redis://:${REDIS_PASSWORD:?}@plane-redis:6379/
  AMQP_URL: amqp://plane:${MQ_PASSWORD:?}@plane-mq:5672/plane
  AWS_REGION: ""
  AWS_ACCESS_KEY_ID: ${MINIO_USER:?}
  AWS_SECRET_ACCESS_KEY: ${MINIO_PASSWORD:?}
  AWS_S3_ENDPOINT_URL: http://plane-minio:9000
  AWS_S3_BUCKET_NAME: uploads
  FILE_SIZE_LIMIT: "5242880"
  API_KEY_RATE_LIMIT: 60/minute
  AUTHENTICATION_RATE_LIMIT: 10/minute

x-backend-image: &backend makeplane/plane-backend:v1.5.1@sha256:d7b76302e6e3f9b79cde7fc55deb2731cab7f9d1bb699df85ac5710ab2c75ae0

services:
  web:
    <<: *base
    image: makeplane/plane-frontend:v1.5.1@sha256:dc47b71df2f6099b71e0493cac94e2e5bf3a9ceef9abbe808fc55cb40d078eae
    depends_on: [api]
    mem_limit: 128m
    memswap_limit: 128m
    cpus: 0.5
  space:
    <<: *base
    image: makeplane/plane-space:v1.5.1@sha256:981bb738cdd5771d7d0e93f1835064ab6439237b4a1f1f3cd56a80f066265ab3
    depends_on: [api]
    mem_limit: 192m
    memswap_limit: 192m
    cpus: 0.5
  admin:
    <<: *base
    image: makeplane/plane-admin:v1.5.1@sha256:ffa3e414cdc1465f20fd445479d583015ce309e1f9fa2a293c86bb9144a6e004
    depends_on: [api]
    mem_limit: 128m
    memswap_limit: 128m
    cpus: 0.5
  live:
    <<: *base
    image: makeplane/plane-live:v1.5.1@sha256:a48ff2cf146d5f3e247ee9260b81fe22c7afee18e286f7b0f0d5e584966a06aa
    environment:
      API_BASE_URL: http://api:8000
      LIVE_SERVER_SECRET_KEY: ${LIVE_SERVER_SECRET_KEY:?}
      REDIS_URL: redis://:${REDIS_PASSWORD:?}@plane-redis:6379/
    depends_on: [api]
    mem_limit: 192m
    memswap_limit: 192m
    cpus: 0.5
  api:
    <<: *base
    image: *backend
    command: ./bin/docker-entrypoint-api.sh
    environment: *app-env
    depends_on: &datos
      plane-db: {condition: service_healthy}
      plane-redis: {condition: service_healthy}
      plane-mq: {condition: service_healthy}
      plane-minio: {condition: service_started}
    healthcheck:
      test: ["CMD", "python", "-c", "import socket; socket.create_connection(('127.0.0.1', 8000), 3).close()"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 180s
    mem_limit: 704m
    memswap_limit: 704m
    cpus: 1.0
  worker:
    <<: *base
    image: *backend
    # El entrypoint oficial no fija --concurrency: Celery abriría un proceso por CPU (72 en el Xeon).
    # Mismos pasos que bin/docker-entrypoint-worker.sh de v1.5.1; compararlo en cada actualización.
    command:
      - sh
      - -c
      - >-
        python manage.py wait_for_db && python manage.py wait_for_migrations &&
        exec celery -A plane worker -l info --concurrency=1
    environment: *app-env
    depends_on: *datos
    mem_limit: 576m
    memswap_limit: 576m
    cpus: 1.0
  beat-worker:
    <<: *base
    image: *backend
    command: ./bin/docker-entrypoint-beat.sh
    environment: *app-env
    depends_on: *datos
    mem_limit: 256m
    memswap_limit: 256m
    cpus: 0.5
  migrator:
    <<: *base
    restart: "no"
    image: *backend
    command: ./bin/docker-entrypoint-migrator.sh
    environment: *app-env
    depends_on: *datos
    mem_limit: 448m
    memswap_limit: 448m
    cpus: 1.0
  plane-db:
    <<: *base
    image: postgres:15.7-alpine@sha256:468d34fefd6338031787c7b8e94078975b3aaf4d66c7ead25c39cd3ba46a15c6
    command: postgres -c max_connections=100 -c shared_buffers=128MB
    environment:
      POSTGRES_USER: plane
      POSTGRES_PASSWORD: ${DB_PASSWORD:?}
      POSTGRES_DB: plane
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck: {test: ["CMD-SHELL", "pg_isready -U plane -d plane"], interval: 10s, timeout: 5s, retries: 10}
    mem_limit: 512m
    memswap_limit: 512m
    cpus: 1.0
  plane-redis:
    <<: *base
    image: valkey/valkey:7.2.11-alpine@sha256:10328d00120dc14fbc87b2ed61b7677ddbb0d011e705361b4788329a0ec69a93
    environment:
      REDISCLI_AUTH: ${REDIS_PASSWORD:?}
    command:
      - sh
      - -c
      - >-
        exec valkey-server --requirepass "$$REDISCLI_AUTH"
        --maxmemory 96mb --maxmemory-policy noeviction
    volumes: ["redisdata:/data"]
    healthcheck: {test: ["CMD-SHELL", "valkey-cli ping | grep -q PONG"], interval: 10s, timeout: 5s, retries: 10}
    mem_limit: 160m
    memswap_limit: 160m
    cpus: 0.5
  plane-mq:
    <<: *base
    image: rabbitmq:3.13.6-management-alpine@sha256:611107e29cce05c2acd968325d5dcbde7e2fee404970f1ead75fdb22be2821b3
    hostname: plane-mq
    # Erlang abre cientos de hilos: con 200 el healthcheck aborta.
    pids_limit: 512
    environment:
      RABBITMQ_DEFAULT_USER: plane
      RABBITMQ_DEFAULT_PASS: ${MQ_PASSWORD:?}
      RABBITMQ_DEFAULT_VHOST: plane
    volumes: ["rabbitmq_data:/var/lib/rabbitmq"]
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 30s
      timeout: 20s
      retries: 5
      start_period: 180s
    mem_limit: 384m
    memswap_limit: 384m
    cpus: 1.0
  plane-minio:
    <<: *base
    cap_add: []
    image: pgsty/silo:RELEASE.2026-11-12T00-00-00Z@sha256:c20d112390b9a9ce8c11b8af95ad35bcaa62f4759663c09c936cd8d2b511f329
    command: server /export --console-address ":9090"
    environment:
      MINIO_ROOT_USER: ${MINIO_USER:?}
      MINIO_ROOT_PASSWORD: ${MINIO_PASSWORD:?}
    volumes: ["uploads:/export"]
    mem_limit: 256m
    memswap_limit: 256m
    cpus: 0.5
  proxy:
    <<: *base
    image: makeplane/plane-proxy:v1.5.1@sha256:277b5a0a99c3050c69d48c75cb197dc37159210701cdae7e771e5f7d80574789
    cap_add: [NET_BIND_SERVICE]
    environment:
      SITE_ADDRESS: ":80"
      FILE_SIZE_LIMIT: "5242880"
      BUCKET_NAME: uploads
      TRUSTED_PROXIES: 127.0.0.1/32
    ports: ["100.88.136.51:8290:80"]
    volumes: ["proxy_config:/config", "proxy_data:/data"]
    depends_on: [web, space, admin, live, api, plane-minio]
    mem_limit: 96m
    memswap_limit: 96m
    cpus: 0.5

networks:
  interna:
    ipam:
      config:
        - subnet: 10.213.90.0/27

volumes:
  pgdata:
  redisdata:
  rabbitmq_data:
  uploads:
  proxy_config:
  proxy_data:
```

`.env.example`:

```dotenv
# Plane municipal (plane-graneros). NO poner valores aquí: el .env real lo genera bin/gen-env (0600, no versionado).
# URL pública dentro de la tailnet (bind fijo en compose.yaml: 100.88.136.51:8290).
WEB_URL=
# Alfanuméricos de 48+ caracteres (van dentro de URLs).
SECRET_KEY=
LIVE_SERVER_SECRET_KEY=
DB_PASSWORD=
REDIS_PASSWORD=
MQ_PASSWORD=
MINIO_USER=
MINIO_PASSWORD=
```

**Test primero** — `tests/test_compose.py`:

```python
"""Validación estática del compose de Plane municipal (docker compose config; sin demonio ni red)."""
from __future__ import annotations

import ipaddress
import json
import os
import re
import subprocess
from pathlib import Path

import pytest

ROOT = Path(__file__).resolve().parents[1]
COMPOSE = ROOT / "compose.yaml"
ENV_EXAMPLE = ROOT / ".env.example"

REQUIRED_KEYS = {
    "WEB_URL", "SECRET_KEY", "LIVE_SERVER_SECRET_KEY", "DB_PASSWORD",
    "REDIS_PASSWORD", "MQ_PASSWORD", "MINIO_USER", "MINIO_PASSWORD",
}
EXPECTED_SERVICES = {
    "web", "space", "admin", "live", "api", "worker", "beat-worker", "migrator",
    "plane-db", "plane-redis", "plane-mq", "plane-minio", "proxy",
}
EXPECTED_VOLUMES = {"pgdata", "redisdata", "rabbitmq_data", "uploads", "proxy_config", "proxy_data"}
TAILSCALE_IP = "100.88.136.51"
PUBLISHED_PORT = "8290"
SUBNET = "10.213.90.0/27"
MEM_BUDGET = 4 * 1024**3
PLANE_VERSION = "v1.5.1"
PINNED = re.compile(r"^[a-z0-9][a-z0-9./_-]*:[A-Za-z0-9._-]+@sha256:[0-9a-f]{64}$")


def dummy_env() -> dict[str, str]:
    env = {k: f"dummy{k.lower().replace('_', '')}" for k in REQUIRED_KEYS}
    env["WEB_URL"] = f"http://{TAILSCALE_IP}:{PUBLISHED_PORT}"
    return env


def write_env(path: Path, env: dict[str, str]) -> Path:
    path.write_text("".join(f"{k}={v}\n" for k, v in env.items()))
    return path


def run_config(env_file: Path, *extra: str) -> subprocess.CompletedProcess[str]:
    clean = {k: v for k, v in os.environ.items() if k not in REQUIRED_KEYS}
    return subprocess.run(
        ["docker", "compose", "-f", str(COMPOSE), "--env-file", str(env_file), "config", *extra],
        capture_output=True, text=True, env=clean, cwd=ROOT, check=False,
    )


@pytest.fixture(scope="module")
def cfg(tmp_path_factory: pytest.TempPathFactory) -> dict:
    env_file = write_env(tmp_path_factory.mktemp("env") / "test.env", dummy_env())
    res = run_config(env_file, "--format", "json")
    assert res.returncode == 0, res.stderr
    return json.loads(res.stdout)


def test_project_name(cfg: dict) -> None:
    assert cfg["name"] == "plane-graneros"


def test_services_exact(cfg: dict) -> None:
    assert set(cfg["services"]) == EXPECTED_SERVICES


def test_no_container_name(cfg: dict) -> None:
    assert [s for s, d in cfg["services"].items() if "container_name" in d] == []


def test_only_proxy_publishes_on_tailscale(cfg: dict) -> None:
    publishing = {s for s, d in cfg["services"].items() if d.get("ports")}
    assert publishing == {"proxy"}
    ports = cfg["services"]["proxy"]["ports"]
    assert len(ports) == 1
    port = ports[0]
    assert port["host_ip"] == TAILSCALE_IP
    assert str(port["published"]) == PUBLISHED_PORT
    assert int(port["target"]) == 80


def test_no_port_on_all_interfaces(cfg: dict) -> None:
    for name, svc in cfg["services"].items():
        for port in svc.get("ports", []):
            host_ip = port.get("host_ip") or ""
            assert host_ip not in ("", "0.0.0.0", "::"), f"{name} publica en todas las interfaces"
            assert host_ip in (TAILSCALE_IP, "127.0.0.1"), f"{name}: {host_ip}"


def test_no_host_network_or_privileged(cfg: dict) -> None:
    for name, svc in cfg["services"].items():
        assert "network_mode" not in svc, name
        assert not svc.get("privileged", False), name
        assert "pid" not in svc, name


def test_every_service_has_memory_limit_without_swap(cfg: dict) -> None:
    for name, svc in cfg["services"].items():
        assert "mem_limit" in svc, f"{name} sin mem_limit"
        assert int(svc["memswap_limit"]) == int(svc["mem_limit"]), name


def test_total_memory_within_4gib(cfg: dict) -> None:
    total = sum(int(svc["mem_limit"]) for svc in cfg["services"].values())
    assert total <= MEM_BUDGET, f"{total / 1024**2:.0f} MiB > 4096 MiB"


def test_every_service_has_cpu_and_pid_limits(cfg: dict) -> None:
    for name, svc in cfg["services"].items():
        assert float(svc["cpus"]) > 0, name
        assert int(svc["pids_limit"]) > 0, name


def test_images_pinned_by_tag_and_digest(cfg: dict) -> None:
    for name, svc in cfg["services"].items():
        image = svc["image"]
        assert PINNED.match(image), f"{name}: {image}"
        tag = image.split("@", 1)[0].rsplit(":", 1)[1]
        assert tag not in ("latest", "stable"), name
        if image.startswith("makeplane/"):
            assert tag == PLANE_VERSION, f"{name}: {tag}"


def test_backend_services_share_one_image(cfg: dict) -> None:
    images = {cfg["services"][s]["image"] for s in ("api", "worker", "beat-worker", "migrator")}
    assert len(images) == 1
    assert next(iter(images)).startswith("makeplane/plane-backend:")


def test_single_network_with_explicit_small_subnet(cfg: dict) -> None:
    nets = cfg["networks"]
    assert list(nets) == ["interna"]
    assert not nets["interna"].get("external", False)
    subnets = [c["subnet"] for c in nets["interna"]["ipam"]["config"]]
    assert subnets == [SUBNET]
    assert ipaddress.ip_network(SUBNET).num_addresses >= len(EXPECTED_SERVICES) + 3
    for name, svc in cfg["services"].items():
        assert set(svc.get("networks", {})) == {"interna"}, name


def test_only_named_volumes(cfg: dict) -> None:
    assert set(cfg.get("volumes", {})) == EXPECTED_VOLUMES
    for name, svc in cfg["services"].items():
        for vol in svc.get("volumes", []):
            assert vol["type"] == "volume", f"{name} monta {vol}"


def test_hardening(cfg: dict) -> None:
    for name, svc in cfg["services"].items():
        assert "no-new-privileges:true" in svc.get("security_opt", []), name
        assert "ALL" in svc.get("cap_drop", []), name


def test_restart_policies(cfg: dict) -> None:
    for name, svc in cfg["services"].items():
        expected = "no" if name == "migrator" else "unless-stopped"
        assert svc.get("restart") == expected, name


def test_trusted_proxies_not_open(cfg: dict) -> None:
    trusted = cfg["services"]["proxy"]["environment"]["TRUSTED_PROXIES"]
    assert "0.0.0.0/0" not in trusted


def test_worker_concurrency_capped(cfg: dict) -> None:
    cmd = cfg["services"]["worker"]["command"]
    text = cmd if isinstance(cmd, str) else " ".join(cmd)
    assert "--concurrency=1" in text


def test_db_has_healthcheck(cfg: dict) -> None:
    assert "pg_isready" in " ".join(cfg["services"]["plane-db"]["healthcheck"]["test"])


def test_env_example_has_exact_keys_and_no_values() -> None:
    keys: dict[str, str] = {}
    for line in ENV_EXAMPLE.read_text().splitlines():
        stripped = line.strip()
        if not stripped or stripped.startswith("#"):
            continue
        key, sep, value = stripped.partition("=")
        assert sep == "=", line
        keys[key] = value
    assert set(keys) == REQUIRED_KEYS
    assert all(v == "" for v in keys.values())


def test_missing_secret_makes_config_fail(tmp_path: Path) -> None:
    env = dummy_env()
    env.pop("DB_PASSWORD")
    res = run_config(write_env(tmp_path / "partial.env", env), "-q")
    assert res.returncode != 0
    assert "DB_PASSWORD" in res.stderr


def test_env_example_alone_is_rejected() -> None:
    res = run_config(ENV_EXAMPLE, "-q")
    assert res.returncode != 0
```

`tests/test_no_secrets.py`:

```python
"""Ningún secreto en el repo: .env fuera de git y sin valores literales en config y scripts."""
from __future__ import annotations

import re
import subprocess
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
SCANNED_DIRS = ("bin", "deploy")
SCANNED_FILES = ("compose.yaml", ".env.example")
SECRET_ASSIGN = re.compile(
    r"\b[A-Za-z0-9_]*(PASSWORD|SECRET|TOKEN|API_KEY|ACCESS_KEY)[A-Za-z0-9_]*\s*[:=]\s*['\"]?([^\s'\"#]*)"
)
URL_CREDENTIAL = re.compile(r"://[^/\s:@]+:([^@\s/]+)@")
ALLOWED_VALUE = re.compile(r"^(\$.*|dummy[a-z0-9]*|)$")
PRIVATE_KEY = re.compile(r"-----BEGIN [A-Z ]*PRIVATE KEY-----")


def repo_files() -> list[Path]:
    out = subprocess.run(
        ["git", "ls-files", "--cached", "--others", "--exclude-standard", "-z"],
        cwd=ROOT, capture_output=True, text=True, check=True,
    ).stdout
    return [ROOT / p for p in out.split("\0") if p]


def scanned_files() -> list[Path]:
    result = []
    for path in repo_files():
        rel = path.relative_to(ROOT).as_posix()
        if rel in SCANNED_FILES or rel.split("/", 1)[0] in SCANNED_DIRS:
            result.append(path)
    return result


def test_env_and_dumps_not_in_repo() -> None:
    names = {p.relative_to(ROOT).as_posix() for p in repo_files()}
    assert ".env" not in names
    assert not any(n.endswith((".dump", ".partial")) for n in names)


def test_gitignore_ignores_env_but_not_example() -> None:
    assert subprocess.run(["git", "check-ignore", "-q", ".env"], cwd=ROOT).returncode == 0
    assert subprocess.run(["git", "check-ignore", "-q", ".env.example"], cwd=ROOT).returncode == 1


def test_compose_is_scanned() -> None:
    assert ROOT / "compose.yaml" in scanned_files()


def test_no_literal_secrets_in_config_or_scripts() -> None:
    offenders = []
    for path in scanned_files():
        if not path.is_file():
            continue
        try:
            text = path.read_text()
        except UnicodeDecodeError:
            continue
        for n, line in enumerate(text.splitlines(), 1):
            if PRIVATE_KEY.search(line):
                offenders.append(f"{path}:{n}: clave privada")
            for m in SECRET_ASSIGN.finditer(line):
                if not ALLOWED_VALUE.match(m.group(2)):
                    offenders.append(f"{path}:{n}: {m.group(1)}")
            for m in URL_CREDENTIAL.finditer(line):
                if not m.group(1).startswith("$"):
                    offenders.append(f"{path}:{n}: credencial en URL")
    assert offenders == []
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros 1 'python3 -m pytest -q tests/test_compose.py tests/test_no_secrets.py'`
Salida esperada: `25 passed` (0 failed). Rojo previo: sin `compose.yaml` falla `cfg`.

**Criterios:** los 25 tests en verde; `git status` sin `.env`; commit `git commit --only -- compose.yaml .env.example tests/test_compose.py tests/test_no_secrets.py`.

## Tarea 2 — bin/gen-env, bin/up, bin/check + bats

**Archivos:** `bin/gen-env`, `bin/up`, `bin/check` (bash, `set -euo pipefail`, ejecutables, pasan `shellcheck`),
`tests/bats/scripts.bats`.

**Contratos:**
- `bin/gen-env [ruta]` (por defecto `<repo>/.env`): si la ruta existe → mensaje a stderr y salida 1 sin tocarla.
  Con `umask 077` escribe a un temporal en el mismo directorio y lo mueve (`mv`) a la ruta; permisos finales 0600.
  Claves: `WEB_URL=http://100.88.136.51:8290`; `SECRET_KEY LIVE_SERVER_SECRET_KEY DB_PASSWORD REDIS_PASSWORD
  MQ_PASSWORD MINIO_PASSWORD` = `openssl rand -hex 32` (64 hex, alfanumérico); `MINIO_USER=plane$(openssl rand -hex 6)`.
  Stdout: solo `creado <ruta> (0600)`. Nunca imprime valores.
- `bin/up`: `ENV_FILE=${PLANE_ENV_FILE:-<repo>/.env}`. Si no existe → salida 2. Si `stat -c %a` ≠ `600` o el dueño
  ≠ `id -u` → salida 2 con mensaje que contiene `0600`. Luego, en este orden y con `docker` del PATH:
  `docker compose -p plane-graneros -f <repo>/compose.yaml --env-file <ENV_FILE> config -q` y, solo si sale 0,
  `docker compose -p plane-graneros -f <repo>/compose.yaml --env-file <ENV_FILE> up -d`. Propaga el código de salida.
- `bin/check`: validación estática, sin demonio. `COMPOSE_FILE_PATH=${PLANE_COMPOSE_FILE:-<repo>/compose.yaml}`;
  si `${PLANE_ENV_FILE:-<repo>/.env}` existe y no es 0600 → salida 2. Genera un env temporal (`mktemp`, `trap` que
  lo borra) con cada clave de `.env.example` = `dummy<clave en minúsculas sin _>` y `WEB_URL=http://127.0.0.1:8290`;
  corre `docker compose -f <compose> --env-file <tmp> config -q` y luego `config --format json | jq -e` que exige:
  todo `host_ip` publicado ∈ {`100.88.136.51`, `127.0.0.1`}, todo servicio con `mem_limit`, suma ≤ 4294967296,
  toda imagen con `@sha256:`. Si todo pasa imprime `compose OK` y sale 0; si no, salida 1 con el motivo.

**Test primero** — `tests/bats/scripts.bats`:

```bash
#!/usr/bin/env bats

setup() {
  ROOT="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  TMP="$(mktemp -d)"
  mkdir -p "$TMP/fakebin"
  cat > "$TMP/fakebin/docker" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_DOCKER_LOG"
exit "${FAKE_DOCKER_EXIT:-0}"
EOF
  chmod +x "$TMP/fakebin/docker"
  export FAKE_DOCKER_LOG="$TMP/docker.log"
  KEYS="WEB_URL SECRET_KEY LIVE_SERVER_SECRET_KEY DB_PASSWORD REDIS_PASSWORD MQ_PASSWORD MINIO_USER MINIO_PASSWORD"
}

teardown() {
  rm -rf "$TMP"
}

@test "gen-env crea el archivo 0600 con todas las claves" {
  run "$ROOT/bin/gen-env" "$TMP/app.env"
  [ "$status" -eq 0 ]
  [ "$(stat -c %a "$TMP/app.env")" = "600" ]
  for k in $KEYS; do
    grep -Eq "^${k}=.+" "$TMP/app.env"
  done
  grep -qx 'WEB_URL=http://100.88.136.51:8290' "$TMP/app.env"
}

@test "gen-env genera secretos alfanuméricos largos y distintos" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  vals="$(grep -E '^(SECRET_KEY|LIVE_SERVER_SECRET_KEY|DB_PASSWORD|REDIS_PASSWORD|MQ_PASSWORD|MINIO_PASSWORD)=' "$TMP/app.env" | cut -d= -f2-)"
  [ "$(printf '%s\n' "$vals" | sort -u | wc -l)" -eq 6 ]
  while read -r v; do
    [[ "$v" =~ ^[A-Za-z0-9]{48,}$ ]]
  done <<< "$vals"
}

@test "gen-env no imprime ningún secreto" {
  run "$ROOT/bin/gen-env" "$TMP/app.env"
  [ "$status" -eq 0 ]
  for k in SECRET_KEY DB_PASSWORD MINIO_PASSWORD; do
    secret="$(grep "^${k}=" "$TMP/app.env" | cut -d= -f2-)"
    [[ "$output" != *"$secret"* ]]
  done
  [[ "$output" == *"0600"* ]]
}

@test "gen-env no sobrescribe un archivo existente" {
  echo 'X=1' > "$TMP/app.env"
  run "$ROOT/bin/gen-env" "$TMP/app.env"
  [ "$status" -ne 0 ]
  [ "$(cat "$TMP/app.env")" = "X=1" ]
}

@test "up se niega si falta el .env y no llama a docker" {
  run env PATH="$TMP/fakebin:$PATH" PLANE_ENV_FILE="$TMP/nada.env" "$ROOT/bin/up"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "up se niega si el .env no es 0600" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  chmod 644 "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 2 ]
  [[ "$output" == *"0600"* ]]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "up valida con config -q y después levanta el proyecto plane-graneros" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 0 ]
  [ "$(sed -n 1p "$FAKE_DOCKER_LOG")" = "compose -p plane-graneros -f $ROOT/compose.yaml --env-file $TMP/app.env config -q" ]
  [ "$(sed -n 2p "$FAKE_DOCKER_LOG")" = "compose -p plane-graneros -f $ROOT/compose.yaml --env-file $TMP/app.env up -d" ]
  [ "$(wc -l < "$FAKE_DOCKER_LOG")" -eq 2 ]
}

@test "up no levanta si config -q falla" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_DOCKER_EXIT=1 PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -ne 0 ]
  [ "$(wc -l < "$FAKE_DOCKER_LOG")" -eq 1 ]
}

@test "check valida el compose real con valores ficticios" {
  run env PLANE_ENV_FILE="$TMP/nada.env" "$ROOT/bin/check"
  [ "$status" -eq 0 ]
  [[ "$output" == *"compose OK"* ]]
}

@test "check falla si el .env real tiene permisos abiertos" {
  echo 'X=1' > "$TMP/app.env"
  chmod 644 "$TMP/app.env"
  run env PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/check"
  [ "$status" -eq 2 ]
}

@test "check rechaza un compose que publica en 0.0.0.0" {
  sed 's/100\.88\.136\.51:8290:80/0.0.0.0:8290:80/' "$ROOT/compose.yaml" > "$TMP/compose.yaml"
  run env PLANE_ENV_FILE="$TMP/nada.env" PLANE_COMPOSE_FILE="$TMP/compose.yaml" "$ROOT/bin/check"
  [ "$status" -ne 0 ]
  [[ "$output" != *"compose OK"* ]]
}

@test "check rechaza un compose que pasa de 4 GiB" {
  sed 's/mem_limit: 704m/mem_limit: 2g/' "$ROOT/compose.yaml" > "$TMP/compose.yaml"
  run env PLANE_ENV_FILE="$TMP/nada.env" PLANE_COMPOSE_FILE="$TMP/compose.yaml" "$ROOT/bin/check"
  [ "$status" -ne 0 ]
}

@test "check rechaza una imagen sin digest" {
  sed 's#makeplane/plane-proxy:v1.5.1@sha256:[0-9a-f]*#makeplane/plane-proxy:v1.5.1#' "$ROOT/compose.yaml" > "$TMP/compose.yaml"
  run env PLANE_ENV_FILE="$TMP/nada.env" PLANE_COMPOSE_FILE="$TMP/compose.yaml" "$ROOT/bin/check"
  [ "$status" -ne 0 ]
}
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros 2 'bats tests/bats/scripts.bats && shellcheck bin/gen-env bin/up bin/check && python3 -m pytest -q tests/test_no_secrets.py'`
Salida esperada: `13 tests, 0 failures`, shellcheck sin salida, `4 passed`.

**Criterios:** ningún script imprime secretos; `bin/up` nunca se ejecuta contra el docker real en tests (siempre
`fakebin`). Commit `git commit --only -- bin/gen-env bin/up bin/check tests/bats/scripts.bats`.

## Tarea 3 — seed idempotente vía API REST (seed/plane_seed.py) + fake HTTP

**Archivos:** `seed/plane_seed.py` (solo stdlib), `tests/test_seed.py`.

**Contrato (`seed/plane_seed.py`):**
- Constantes: `WORKSPACE = "graneros"` (fijo, no configurable: evita sembrar el workspace de otra entidad);
  `ALLOWED_HOSTS = frozenset({"100.88.136.51", "127.0.0.1", "localhost", "xeon-x99.tail864b6d.ts.net"})`;
  `DEFAULT_URL = "http://100.88.136.51:8290"`; `DEFAULT_KEY_FILE = "~/.config/plane-graneros/api.key"`;
  `MAX_RETRIES = 3`; `TIMEOUT = 15`;
  `PROJECTS = (("MUNI-OPS", "MUNIOPS", "Operación de sistemas municipales"), ("MUNI-SEC", "MUNISEC", "Seguridad: CVE e incidentes"))`;
  `STATES = (("Backlog", "backlog", "#A3A3A3"), ("Todo", "unstarted", "#3A3A3A"), ("In Progress", "started", "#F59E0B"), ("In Review", "started", "#8B5CF6"), ("Done", "completed", "#16A34A"))`;
  `LABELS = (("SLA-BREACH", "#DC2626"), ("cve", "#EA580C"), ("incidente", "#B91C1C"))`.
- Excepciones: `SeedConfigError(Exception)`, `WorkspaceNotFound(Exception)`, `PlaneHTTPError(Exception)` con
  atributos `status: int`, `path: str` (mensaje `HTTP <status> en <path>`, nunca la clave ni cabeceras).
- `validate_base_url(url: str) -> str`: `urllib.parse.urlsplit`; esquema ∈ {http, https}; sin usuario/clave;
  `hostname` ∈ `ALLOWED_HOSTS`; devuelve la URL sin `/` final. Si no, `SeedConfigError`.
- `load_api_key(path: Path) -> str`: no existe → `SeedConfigError`; `st_mode & 0o077 != 0` →
  `SeedConfigError` con texto que contiene `0600`; contenido `.strip()` vacío → `SeedConfigError`.
- `class PlaneClient(base_url: str, api_key: str)`: opener `urllib.request.build_opener(ProxyHandler({}),
  _NoRedirect())` donde `_NoRedirect(HTTPRedirectHandler).redirect_request` devuelve `None` (no reenviar
  `X-API-Key` a otro host; no usar `http_proxy`). Cabeceras `X-API-Key`, `Accept: application/json`,
  `Content-Type: application/json`.
  - `request(method, path, payload=None) -> Any`: en `HTTPError` 429 duerme con `time.sleep(retry_after)`
    (`Retry-After` entero, tope 60; inválido → 5) y reintenta hasta `MAX_RETRIES` reintentos; agotado o cualquier
    otro `HTTPError` (incluidos 3xx) → `PlaneHTTPError`. `URLError` → `PlaneHTTPError(status=0, …)`.
  - `get_all(path) -> list[dict]`: si la respuesta es lista la devuelve; si es dict, acumula `results` y mientras
    `next_page_results` sea verdadero pide `path?cursor=<next_cursor>` (codificado con `urllib.parse.quote`).
  - `post(path, payload) -> dict`.
- `seed(client: PlaneClient) -> list[str]`: base `/api/v1/workspaces/graneros/projects/`. Un 404 en el primer
  `get_all` → `WorkspaceNotFound`. Proyectos por `identifier` (mayúsculas); crea los que faltan con
  `{"name", "identifier", "description"}`. Por proyecto: estados por nombre (`casefold`), crea los faltantes con
  `{"name", "group", "color"}`; etiquetas por nombre (`casefold`), crea las faltantes con `{"name", "color"}`. No
  borra ni modifica nada existente. Devuelve líneas `+ proyecto MUNIOPS`, `= proyecto MUNIOPS`,
  `+ estado MUNIOPS/In Review`, `= estado …`, `+ etiqueta MUNISEC/cve`, `= etiqueta …`.
- `main(argv: list[str] | None = None) -> int`: argparse `--url` (por defecto env `PLANE_URL` o `DEFAULT_URL`),
  `--key-file` (por defecto env `PLANE_API_KEY_FILE` o `DEFAULT_KEY_FILE`, con `expanduser`). Imprime las líneas a
  stdout. Códigos: 0 ok; 2 `SeedConfigError` (sin ninguna petición HTTP); 3 `WorkspaceNotFound` (stderr menciona
  `graneros` y que se crea en la UI); 1 `PlaneHTTPError`. Errores a stderr, nunca la clave.
  `if __name__ == "__main__": sys.exit(main())`.

**Test primero** — `tests/test_seed.py`:

```python
"""Seed de Plane municipal contra un Plane falso en 127.0.0.1 (sin red externa)."""
from __future__ import annotations

import io
import json
import sys
import threading
import uuid
from contextlib import redirect_stderr, redirect_stdout
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
from urllib.parse import parse_qs, urlparse

import pytest

ROOT = Path(__file__).resolve().parents[1]
sys.path.insert(0, str(ROOT / "seed"))
import plane_seed  # noqa: E402

API_KEY = "plane_api_dummytesttoken0123456789"
PROJECTS_PATH = "/api/v1/workspaces/graneros/projects/"
DEFAULT_STATES = [
    ("Backlog", "backlog"), ("Todo", "unstarted"), ("In Progress", "started"),
    ("Done", "completed"), ("Cancelled", "cancelled"),
]


class FakePlane:
    def __init__(self, workspace: str = "graneros", page_size: int = 1) -> None:
        self.workspace = workspace
        self.page_size = page_size
        self.projects: list[dict] = []
        self.states: dict[str, list[dict]] = {}
        self.labels: dict[str, list[dict]] = {}
        self.requests: list[tuple[str, str, str | None]] = []
        self.fail_next: list[tuple[int, dict[str, str]]] = []
        self.url = ""

    def add_project(self, name: str, identifier: str) -> str:
        pid = str(uuid.uuid4())
        self.projects.append({"id": pid, "name": name, "identifier": identifier})
        self.states[pid] = [{"id": str(uuid.uuid4()), "name": n, "group": g} for n, g in DEFAULT_STATES]
        self.labels[pid] = []
        return pid


def make_handler(fake: FakePlane) -> type[BaseHTTPRequestHandler]:
    class Handler(BaseHTTPRequestHandler):
        def log_message(self, *args: object) -> None:
            pass

        def _send(self, status: int, body: object = None, headers: dict[str, str] | None = None) -> None:
            data = b"" if body is None else json.dumps(body).encode()
            self.send_response(status)
            for key, value in (headers or {}).items():
                self.send_header(key, value)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(data)))
            self.end_headers()
            self.wfile.write(data)

        def _route(self, method: str) -> None:
            url = urlparse(self.path)
            fake.requests.append((method, url.path, self.headers.get("X-API-Key")))
            length = int(self.headers.get("Content-Length") or 0)
            raw = self.rfile.read(length) if length else b""
            if fake.fail_next:
                status, headers = fake.fail_next.pop(0)
                return self._send(status, {"error": "fake"}, headers)
            if self.headers.get("X-API-Key") != API_KEY:
                return self._send(401, {"error": "unauthorized"})
            parts = [p for p in url.path.split("/") if p]
            if parts[:3] != ["api", "v1", "workspaces"] or len(parts) < 5 or parts[4] != "projects":
                return self._send(404, {"error": "not found"})
            if parts[3] != fake.workspace:
                return self._send(404, {"error": "workspace not found"})
            payload = json.loads(raw or b"{}")
            if len(parts) == 5:
                if method == "GET":
                    start = int(parse_qs(url.query).get("cursor", ["0"])[0])
                    page = fake.projects[start:start + fake.page_size]
                    more = start + fake.page_size < len(fake.projects)
                    return self._send(200, {
                        "results": page,
                        "next_cursor": str(start + fake.page_size),
                        "next_page_results": more,
                    })
                pid = fake.add_project(payload["name"], payload["identifier"])
                return self._send(201, next(p for p in fake.projects if p["id"] == pid))
            pid = parts[5]
            kind = parts[6] if len(parts) > 6 else ""
            if pid not in fake.states or kind not in ("states", "labels"):
                return self._send(404, {"error": "not found"})
            store = fake.states[pid] if kind == "states" else fake.labels[pid]
            if method == "GET":
                # estados como dict paginado y etiquetas como lista: el cliente debe aceptar ambas formas
                body = {"results": store, "next_page_results": False} if kind == "states" else store
                return self._send(200, body)
            item = {"id": str(uuid.uuid4()), **payload}
            store.append(item)
            return self._send(201, item)

        def do_GET(self) -> None:  # noqa: N802
            self._route("GET")

        def do_POST(self) -> None:  # noqa: N802
            self._route("POST")

    return Handler


def start(fake: FakePlane) -> ThreadingHTTPServer:
    server = ThreadingHTTPServer(("127.0.0.1", 0), make_handler(fake))
    threading.Thread(target=server.serve_forever, daemon=True).start()
    fake.url = f"http://127.0.0.1:{server.server_address[1]}"
    return server


@pytest.fixture
def fake():
    plane = FakePlane()
    server = start(plane)
    yield plane
    server.shutdown()
    server.server_close()


@pytest.fixture
def key_file(tmp_path: Path) -> Path:
    path = tmp_path / "api.key"
    path.write_text(API_KEY + "\n")
    path.chmod(0o600)
    return path


def run_main(*args: str) -> tuple[int, str, str]:
    out, err = io.StringIO(), io.StringIO()
    with redirect_stdout(out), redirect_stderr(err):
        code = plane_seed.main(list(args))
    return code, out.getvalue(), err.getvalue()


def seed_args(fake: FakePlane, key_file: Path) -> list[str]:
    return ["--url", fake.url, "--key-file", str(key_file)]


def posts(fake: FakePlane) -> list[tuple[str, str]]:
    return [(m, p) for m, p, _ in fake.requests if m == "POST"]


def test_first_run_creates_projects_missing_state_and_labels(fake: FakePlane, key_file: Path) -> None:
    code, out, err = run_main(*seed_args(fake, key_file))
    assert code == 0, err
    assert sorted(p["identifier"] for p in fake.projects) == ["MUNIOPS", "MUNISEC"]
    assert {p["name"] for p in fake.projects} == {"MUNI-OPS", "MUNI-SEC"}
    for pid in fake.states:
        names = [s["name"] for s in fake.states[pid]]
        for name in ("Backlog", "Todo", "In Progress", "In Review", "Done"):
            assert names.count(name) == 1, name
        review = next(s for s in fake.states[pid] if s["name"] == "In Review")
        assert review["group"] == "started"
        assert review["color"].startswith("#")
        assert sorted(lbl["name"] for lbl in fake.labels[pid]) == sorted(["SLA-BREACH", "cve", "incidente"])
    # 2 proyectos + 2 estados "In Review" + 6 etiquetas
    assert len(posts(fake)) == 10
    assert "+ proyecto MUNIOPS" in out.splitlines()


def test_second_run_is_idempotent(fake: FakePlane, key_file: Path) -> None:
    assert run_main(*seed_args(fake, key_file))[0] == 0
    before = len(posts(fake))
    code, out, _ = run_main(*seed_args(fake, key_file))
    assert code == 0
    assert len(posts(fake)) == before
    assert not [line for line in out.splitlines() if line.startswith("+ ")]
    assert "= proyecto MUNISEC" in out.splitlines()


def test_existing_project_is_reused_by_identifier(fake: FakePlane, key_file: Path) -> None:
    fake.add_project("Ops antiguo", "MUNIOPS")
    assert run_main(*seed_args(fake, key_file))[0] == 0
    assert [p["identifier"] for p in fake.projects].count("MUNIOPS") == 1


def test_label_match_is_case_insensitive(fake: FakePlane, key_file: Path) -> None:
    pid = fake.add_project("MUNI-OPS", "MUNIOPS")
    fake.labels[pid].append({"id": "x", "name": "CVE"})
    assert run_main(*seed_args(fake, key_file))[0] == 0
    assert [lbl["name"].lower() for lbl in fake.labels[pid]].count("cve") == 1


def test_project_pagination_is_followed(fake: FakePlane, key_file: Path) -> None:
    fake.add_project("MUNI-OPS", "MUNIOPS")
    fake.add_project("MUNI-SEC", "MUNISEC")
    assert run_main(*seed_args(fake, key_file))[0] == 0
    assert len(fake.projects) == 2
    assert ("POST", PROJECTS_PATH) not in posts(fake)


def test_api_key_is_sent_and_never_printed(fake: FakePlane, key_file: Path) -> None:
    code, out, err = run_main(*seed_args(fake, key_file))
    assert code == 0
    assert fake.requests and all(key == API_KEY for _, _, key in fake.requests)
    assert API_KEY not in out and API_KEY not in err


def test_unknown_workspace_exits_3(fake: FakePlane, key_file: Path) -> None:
    fake.workspace = "otro"
    code, _, err = run_main(*seed_args(fake, key_file))
    assert code == 3
    assert "graneros" in err
    assert posts(fake) == []


def test_key_file_with_open_permissions_is_rejected(fake: FakePlane, key_file: Path) -> None:
    key_file.chmod(0o644)
    code, _, err = run_main(*seed_args(fake, key_file))
    assert code == 2
    assert "0600" in err
    assert fake.requests == []


def test_missing_key_file_is_rejected(fake: FakePlane, tmp_path: Path) -> None:
    code, _, _ = run_main("--url", fake.url, "--key-file", str(tmp_path / "nada.key"))
    assert code == 2
    assert fake.requests == []


def test_empty_key_file_is_rejected(fake: FakePlane, tmp_path: Path) -> None:
    path = tmp_path / "vacia.key"
    path.write_text("\n")
    path.chmod(0o600)
    code, _, _ = run_main("--url", fake.url, "--key-file", str(path))
    assert code == 2
    assert fake.requests == []


@pytest.mark.parametrize("url", [
    "http://evil.example:8290",
    "http://100.88.136.51.evil.example",
    "file:///etc/passwd",
    "ftp://127.0.0.1",
    "http://user:pw@127.0.0.1:1",
])
def test_disallowed_base_url_is_rejected(fake: FakePlane, key_file: Path, url: str) -> None:
    code, _, _ = run_main("--url", url, "--key-file", str(key_file))
    assert code == 2
    assert fake.requests == []


def test_validate_base_url_accepts_tailscale_and_strips_slash() -> None:
    assert plane_seed.validate_base_url("http://100.88.136.51:8290/") == "http://100.88.136.51:8290"
    assert plane_seed.validate_base_url("https://xeon-x99.tail864b6d.ts.net") == "https://xeon-x99.tail864b6d.ts.net"


def test_retries_on_429_honoring_retry_after(fake: FakePlane, key_file: Path, monkeypatch: pytest.MonkeyPatch) -> None:
    slept: list[float] = []
    monkeypatch.setattr(plane_seed.time, "sleep", lambda s: slept.append(s))
    fake.fail_next = [(429, {"Retry-After": "2"})]
    code, _, err = run_main(*seed_args(fake, key_file))
    assert code == 0, err
    assert slept == [2]


def test_gives_up_after_three_retries(fake: FakePlane, key_file: Path, monkeypatch: pytest.MonkeyPatch) -> None:
    slept: list[float] = []
    monkeypatch.setattr(plane_seed.time, "sleep", lambda s: slept.append(s))
    fake.fail_next = [(429, {"Retry-After": "1"})] * 4
    code, _, err = run_main(*seed_args(fake, key_file))
    assert code == 1
    assert len(slept) == 3
    assert "429" in err


def test_server_error_exits_1_without_leaking_key(fake: FakePlane, key_file: Path) -> None:
    fake.fail_next = [(500, {})]
    code, out, err = run_main(*seed_args(fake, key_file))
    assert code == 1
    assert "500" in err
    assert API_KEY not in out and API_KEY not in err


def test_redirect_is_not_followed(fake: FakePlane, key_file: Path) -> None:
    other = FakePlane()
    server = start(other)
    try:
        fake.fail_next = [(302, {"Location": other.url + PROJECTS_PATH})]
        code, _, _ = run_main(*seed_args(fake, key_file))
        assert code == 1
        assert other.requests == []
    finally:
        server.shutdown()
        server.server_close()


def test_proxy_environment_is_ignored(fake: FakePlane, key_file: Path, monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("http_proxy", "http://127.0.0.1:9")
    monkeypatch.setenv("HTTP_PROXY", "http://127.0.0.1:9")
    monkeypatch.delenv("no_proxy", raising=False)
    monkeypatch.delenv("NO_PROXY", raising=False)
    code, _, err = run_main(*seed_args(fake, key_file))
    assert code == 0, err
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros 3 'python3 -m pytest -q tests/test_seed.py'`
Salida esperada: `21 passed`.

**Criterios:** solo stdlib; ninguna petición antes de validar URL y clave; la clave nunca en stdout/stderr ni en
mensajes de excepción. Commit `git commit --only -- seed/plane_seed.py tests/test_seed.py`.

## Tarea 4 — respaldo pg_dump diario (bin/backup-db + unidades systemd --user)

**Archivos:** `bin/backup-db`, `deploy/systemd/plane-graneros-backup.service`,
`deploy/systemd/plane-graneros-backup.timer`, `tests/bats/backup.bats`.

**Contrato `bin/backup-db`** (bash, `set -euo pipefail`, pasa shellcheck):
- `DIR=${PLANE_BACKUP_DIR:-$HOME/respaldos-muni/plane-graneros}`. Si `DIR` (en minúsculas) contiene `hefesto` o
  `/personal/` → salida 2 sin llamar a docker (no mezclar entidades).
- `RET=${PLANE_BACKUP_RETENTION_DAYS:-14}`: entero 1..365, si no → salida 2.
- `CONTAINER=${PLANE_DB_CONTAINER:-plane-graneros-plane-db-1}`.
- `umask 077`; `mkdir -p "$DIR"`; `chmod 700 "$DIR"`.
- `out="$DIR/plane-graneros-$(date +%Y%m%d-%H%M%S).dump"`, `tmp="$out.partial"`; `trap` que borra `tmp` al salir.
- `docker exec "$CONTAINER" pg_dump -U plane -d plane -Fc > "$tmp"`; si falla → salida 1.
- Si `tmp` está vacío o sus 5 primeros bytes no son `PGDMP` → salida 1.
- `mv "$tmp" "$out"`; `chmod 600 "$out"`. Solo entonces retención:
  `find "$DIR" -maxdepth 1 -type f -name 'plane-graneros-*.dump' -mtime +"$RET" -delete`.
- Stdout: `respaldo OK <ruta> <bytes>`. Nada de credenciales (pg_dump va por socket local del contenedor).

**`deploy/systemd/plane-graneros-backup.service`:**

```ini
[Unit]
Description=Respaldo diario pg_dump de Plane municipal (plane-graneros)

[Service]
Type=oneshot
ExecStart=%h/Dev/muni/plane-graneros/bin/backup-db
Nice=10
IOSchedulingClass=idle
```

**`deploy/systemd/plane-graneros-backup.timer`:**

```ini
[Unit]
Description=Respaldo diario de Plane municipal

[Timer]
OnCalendar=*-*-* 03:30:00
RandomizedDelaySec=600
Persistent=true
Unit=plane-graneros-backup.service

[Install]
WantedBy=timers.target
```

**Test primero** — `tests/bats/backup.bats`:

```bash
#!/usr/bin/env bats

setup() {
  ROOT="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  TMP="$(mktemp -d)"
  mkdir -p "$TMP/fakebin" "$TMP/home"
  cat > "$TMP/fakebin/docker" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_DOCKER_LOG"
case "${FAKE_DOCKER_MODE:-ok}" in
  ok) printf 'PGDMP\001\016\000fake-dump-body' ;;
  garbage) printf 'not a dump' ;;
  empty) : ;;
  fail) printf 'PGDMP partial'; exit 1 ;;
esac
EOF
  chmod +x "$TMP/fakebin/docker"
  export FAKE_DOCKER_LOG="$TMP/docker.log"
  export PATH="$TMP/fakebin:$PATH"
  export PLANE_BACKUP_DIR="$TMP/respaldos-muni/plane-graneros"
}

teardown() {
  rm -rf "$TMP"
}

dumps() {
  find "$PLANE_BACKUP_DIR" -maxdepth 1 -name 'plane-graneros-*.dump' | sort
}

@test "crea un dump 0600 válido en un directorio 0700" {
  run "$ROOT/bin/backup-db"
  [ "$status" -eq 0 ]
  [ "$(stat -c %a "$PLANE_BACKUP_DIR")" = "700" ]
  [ "$(dumps | wc -l)" -eq 1 ]
  f="$(dumps)"
  [ "$(stat -c %a "$f")" = "600" ]
  [ "$(head -c 5 "$f")" = "PGDMP" ]
  [ -z "$(find "$PLANE_BACKUP_DIR" -name '*.partial')" ]
  [[ "$output" == *"respaldo OK"* ]]
}

@test "usa pg_dump en formato custom dentro del contenedor municipal" {
  run "$ROOT/bin/backup-db"
  [ "$status" -eq 0 ]
  [ "$(cat "$FAKE_DOCKER_LOG")" = "exec plane-graneros-plane-db-1 pg_dump -U plane -d plane -Fc" ]
}

@test "si pg_dump falla no deja dump ni parcial" {
  run env FAKE_DOCKER_MODE=fail "$ROOT/bin/backup-db"
  [ "$status" -ne 0 ]
  [ -z "$(find "$PLANE_BACKUP_DIR" -type f)" ]
}

@test "rechaza una salida que no es un dump de PostgreSQL" {
  run env FAKE_DOCKER_MODE=garbage "$ROOT/bin/backup-db"
  [ "$status" -ne 0 ]
  [ -z "$(find "$PLANE_BACKUP_DIR" -type f)" ]
}

@test "rechaza un dump vacío" {
  run env FAKE_DOCKER_MODE=empty "$ROOT/bin/backup-db"
  [ "$status" -ne 0 ]
  [ -z "$(find "$PLANE_BACKUP_DIR" -type f)" ]
}

@test "retención borra solo dumps propios más viejos que el plazo" {
  mkdir -p "$PLANE_BACKUP_DIR"
  touch -d '20 days ago' "$PLANE_BACKUP_DIR/plane-graneros-20260101-000000.dump"
  touch -d '2 days ago' "$PLANE_BACKUP_DIR/plane-graneros-20261124-000000.dump"
  touch -d '20 days ago' "$PLANE_BACKUP_DIR/otro.dump"
  run "$ROOT/bin/backup-db"
  [ "$status" -eq 0 ]
  [ ! -e "$PLANE_BACKUP_DIR/plane-graneros-20260101-000000.dump" ]
  [ -e "$PLANE_BACKUP_DIR/plane-graneros-20261124-000000.dump" ]
  [ -e "$PLANE_BACKUP_DIR/otro.dump" ]
  [ "$(dumps | wc -l)" -eq 2 ]
}

@test "si el respaldo falla no aplica retención" {
  mkdir -p "$PLANE_BACKUP_DIR"
  touch -d '20 days ago' "$PLANE_BACKUP_DIR/plane-graneros-20260101-000000.dump"
  run env FAKE_DOCKER_MODE=fail "$ROOT/bin/backup-db"
  [ "$status" -ne 0 ]
  [ -e "$PLANE_BACKUP_DIR/plane-graneros-20260101-000000.dump" ]
}

@test "se niega a respaldar en un directorio de otra entidad" {
  run env PLANE_BACKUP_DIR="$TMP/personal/plane" "$ROOT/bin/backup-db"
  [ "$status" -eq 2 ]
  run env PLANE_BACKUP_DIR="$TMP/Hefesto-respaldos" "$ROOT/bin/backup-db"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "rechaza una retención inválida" {
  run env PLANE_BACKUP_RETENTION_DAYS=abc "$ROOT/bin/backup-db"
  [ "$status" -eq 2 ]
  run env PLANE_BACKUP_RETENTION_DAYS=0 "$ROOT/bin/backup-db"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "por defecto respalda en HOME/respaldos-muni/plane-graneros" {
  run env -u PLANE_BACKUP_DIR HOME="$TMP/home" "$ROOT/bin/backup-db"
  [ "$status" -eq 0 ]
  [ "$(find "$TMP/home/respaldos-muni/plane-graneros" -name 'plane-graneros-*.dump' | wc -l)" -eq 1 ]
}

@test "las unidades systemd ejecutan el script a diario" {
  svc="$ROOT/deploy/systemd/plane-graneros-backup.service"
  tmr="$ROOT/deploy/systemd/plane-graneros-backup.timer"
  grep -qx 'Type=oneshot' "$svc"
  grep -qx 'ExecStart=%h/Dev/muni/plane-graneros/bin/backup-db' "$svc"
  grep -qx 'OnCalendar=\*-\*-\* 03:30:00' "$tmr"
  grep -qx 'Persistent=true' "$tmr"
  grep -qx 'Unit=plane-graneros-backup.service' "$tmr"
}
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros 4 'bats tests/bats/backup.bats && shellcheck bin/backup-db && python3 -m pytest -q tests/test_no_secrets.py'`
Salida esperada: `11 tests, 0 failures`, shellcheck sin salida, `4 passed`.

**Criterios:** el script nunca toca otro archivo que `plane-graneros-*.dump`/`.partial` de su directorio; no
instala el timer (eso es la Tarea 5). Commit
`git commit --only -- bin/backup-db deploy/systemd/plane-graneros-backup.service deploy/systemd/plane-graneros-backup.timer tests/bats/backup.bats`.

## Tarea 5 — DESPLIEGUE (la ejecuta el arquitecto, NO el constructor)

El constructor **no** corre nada de esta tarea ni `bin/up`, `docker compose up/pull`, `systemctl` o `tailscale`.
Pasos para el arquitecto tras `revisar` con salida 0:

1. Compuertas: `ss -ltnH | grep -c '100.88.136.51:8290 '` = 0; `docker network ls -q | xargs docker network inspect
   -f '{{range .IPAM.Config}}{{.Subnet}}{{end}}' | grep -c '^10\.213\.90\.'` = 0; `free -g` con ≥ 6 GiB disponibles.
2. `bin/gen-env` (crea `.env` 0600) y `bin/check` → `compose OK`.
3. `docker compose -p plane-graneros -f compose.yaml --env-file .env pull`; luego `bin/up`. Esperar `migrator` en
   `Exited (0)` y 12 servicios arriba (`docker compose -p plane-graneros ps -a`).
4. `docker stats --no-stream $(docker compose -p plane-graneros ps -q)`: ninguno > 85 % de su tope; `OOMKilled=false`.
   Si alguno lo pasa: `docker compose -p plane-graneros stop`, ajustar el tope en el repo (nueva ronda), nunca a mano.
5. **De inmediato** abrir `http://100.88.136.51:8290/god-mode/` y crear el administrador (hasta entonces cualquiera
   en la tailnet puede reclamar la instancia). Desactivar registro abierto y telemetría. Sin SMTP.
6. Crear en la UI el workspace `graneros`; crear token API de un usuario con acceso solo a ese workspace y guardarlo
   en `~/.config/plane-graneros/api.key` (0600, vía archivo temporal + `shred`, nunca por argumento ni chat).
7. `python3 seed/plane_seed.py` dos veces: la primera crea; la segunda sin líneas `+ `.
8. Prueba de adjunto: subir un archivo ≤ 5 MB a una tarjeta desechable, descargarlo y comparar `sha256sum`.
9. Respaldo: `mkdir -p ~/.config/systemd/user && cp deploy/systemd/plane-graneros-backup.* ~/.config/systemd/user/`,
   `systemctl --user daemon-reload && systemctl --user enable --now plane-graneros-backup.timer`;
   `bin/backup-db` a mano y prueba de restauración en un postgres desechable de la misma imagen con
   `--network none --memory 512m --tmpfs /var/lib/postgresql/data` (`pg_restore --exit-on-error`, comparar
   `SELECT count(*) FROM issues`).
10. Añadir `plane-graneros-*` a la lista de contenedores conservados del podador del Xeon si aplica
    (`xeon-poda-contenedores`), para que la poda horaria no lo detenga.

Verificación de esta tarea (manual, del arquitecto): `curl -s -o /dev/null -w '%{http_code}' http://100.88.136.51:8290/`
→ `200`; `curl -m 5 http://192.168.1.3:8290/` → falla de conexión (no expuesto en la LAN).

## Verificación final

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros final 'bin/check && python3 -m pytest -q tests && bats tests/bats && shellcheck bin/gen-env bin/up bin/check bin/backup-db && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Salida esperada: `compose OK`; pytest `46 passed` (21 compose + 4 no_secrets + 21 seed); bats
`24 tests, 0 failures` (13 + 11); shellcheck sin salida; ambos escáneres con salida 0.

## Fuera de alcance

- Arrancar contenedores, `pull`, instalar el timer, `tailscale serve`, crear el workspace o el token (Tarea 5, arquitecto).
- HTTPS / certificados del tailnet y `tailscale serve` (decisión: bind directo por Tailscale).
- Respaldo del volumen `uploads` (adjuntos MinIO) y de Redis/RabbitMQ; solo pg_dump. Copia fuera del Xeon.
- Integraciones (ai-core, bitácora SLA, Tech Radar → Plane); proyecto PERSONAL-INFRA (es de Hefesto, en Contabo).
- Remoto en GitHub, CI del Xeon, release/gitflow (repo local sin remoto por ahora).
- Actualizaciones de versión de Plane y escaneo Trivy de imágenes (se hace en el despliegue si César lo pide).
- Cualquier cambio en `~/Dev/personal/infra-contabo` u otro repo.

PLAN_LISTO
